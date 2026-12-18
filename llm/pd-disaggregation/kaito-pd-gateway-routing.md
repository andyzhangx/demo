# KAITO 多 Prefill / 多 Decode 场景下的 Gateway 请求路由

更新日期：2026-12-18。

本文解释 [KAITO Prefill/Decode Disaggregation 文档](https://kaito-project.github.io/kaito.sh/prefill-decode-disaggregation/)对应场景中，请求如何从 Gateway 到达多个 P/D 副本。以 KAITO 固定提交 `e840aefe87e4bf6ff5061c0ac742c0cf77bcc04d` 及其配置的 llm-d-router v0.9.0 源码为依据；在线文档、不同 release 和集群中的自定义配置可能不同。

**核心结论：Gateway 不是直接在多个 InferenceSet 之间做负载均衡，而是 HTTPRoute 先选 InferencePool，再由 Endpoint Picker（EPP）从池内选具体的 Decode endpoint，并在需要时选一个 Prefill endpoint。**

本文是源码分析，不是集群实测；不证明每个请求一定进行了独立 Prefill 或 KV transfer。

## 1. 多个 P、多个 D，不等于多个 P/D InferenceSet

以一个名为 `my-model` 的 MultiRoleInference（MRI）、3 个 Prefill 副本和 4 个 Decode 副本为例：

```text
MultiRoleInference: my-model
│
├─ InferenceSet: my-model-prefill
│    ├─ Workspace P1
│    ├─ Workspace P2
│    └─ Workspace P3
│
├─ InferenceSet: my-model-decode
│    ├─ Workspace D1
│    ├─ Workspace D2
│    ├─ Workspace D3
│    └─ Workspace D4
│
└─ InferencePool: my-model-inferencepool
     同时发现这些 Workspace 的 serving leader Pod endpoints
```

MRI controller 按 `<MRI 名>-<role>` 创建 child InferenceSet；Pool 名称由 `<MRI 名>-inferencepool` 生成。把 Prefill replicas 从 1 改成 3，增加的是同一个 InferenceSet 下的 Workspace，不是新增 3 个 InferenceSet。

一个 Workspace 可能使用多个 GPU/节点；请求入口只选择其 leader Pod，而不是把每个 tensor/pipeline parallel worker 都作为独立服务副本。

## 2. 第一层：HTTPRoute 选择 InferencePool

下面是路由规则片段，不是完整部署文件：

```yaml
spec:
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - group: inference.networking.k8s.io
      kind: InferencePool
      name: my-model-inferencepool
```

该结构与 KAITO 仓库的 HTTPRoute 示例一致；示例本身未填写 backend port。应引用实际生成的 Pool，不能把 MRI 名称或旧文档端口直接当成通用默认值。

```text
请求 → Gateway 匹配 HTTPRoute → 指定 InferencePool → 对应 EPP 选择 endpoints
```

在本文固定版本中，MRI controller 传给 InferencePool chart 的 Pod selector 是：

```yaml
multiroleinference.kaito.sh/created-by: my-model
apps.kubernetes.io/pod-index: "0"
```

它把该 MRI 下两种角色的 leader Pod 都纳入候选范围。EPP 再用角色标签区分：

```yaml
kaito.sh/inference-role: prefill   # Decode 候选为 decode
```

这里的职责边界是：

- **InferenceSet**：管理角色的 Workspace 副本。
- **InferencePool**：定义请求调度的 endpoint 集合及 EPP 关联。
- **EPP**：对一次请求过滤候选、评分和选择目标。
- **Gateway**：根据路由规则及 EPP 结果转发请求。

## 3. 第二层：EPP 从多个 P / D endpoints 中选择

KAITO 在 `defaultPDPluginsConfigTemplate` 中定义两个 scheduling profiles：

| Profile | 角色过滤器 | Scorers 与权重 | Picker |
| --- | --- | --- | --- |
| `prefill` | `kaito.sh/inference-role: prefill` | `load-aware-scorer: 10`，`kv-cache-utilization-scorer: 5` | `max-score-picker` |
| `decode` | `kaito.sh/inference-role: decode` | `load-aware-scorer: 10`，`kv-cache-utilization-scorer: 5` | `max-score-picker` |

因此，这个版本的默认配置不是 round-robin，也不是只挑最短队列：

- `load-aware-scorer` 偏好较短的 waiting queue；KAITO 配置 `threshold: 10`。
- `kv-cache-utilization-scorer` 偏好较低的 KV cache 使用率。
- `max-score-picker` 按综合分数选择最高分候选；同分时先 shuffle，因此是随机打破平局，不是固定选同一个地址。

按对应 llm-d-router 源码，在指标有效、waiting queue 非负且 KV 使用率以 0–1 表示时，可以写成：

```text
queueScore = 0.5 × (1 − min(waitingRequests, 10) / 10)
kvScore    = 1 − kvCacheUsage
score      = 10 × queueScore + 5 × kvScore
```

调度框架还会约束单项 score 的范围。权重本身不能解读成严格的流量比例，也不能只看 `10:5` 就认定两个信号的实际影响总是 2:1，因为 scorer 输出范围不同。这里没有 GPU utilization scorer。

默认还配置了 `approx-prefix-cache-producer`，用于提供近似的 prefix-cache 信息，但**这个固定版本没有在两个 profile 中添加独立的 prefix-cache scorer**。应区分“生成 prefix 信息”“按 prefix 打分”和“用 prefix 决定是否独立 Prefill”三件事。

用户可以通过 MRI 的 **`spec.eppPluginsConfig`** 引用同 namespace 下的 ConfigMap，以其中的 **`config.yaml`** 替换默认 EPP 配置。因此生产环境应以最终部署的 ConfigMap 为准，不能只根据默认模板推断路由行为。

## 4. 决策顺序：先选 D，再判断是否需要 P

`disagg-profile-handler` 的流程是：

```text
① 执行 decode profile，从 D1/D2/D3/D4 中选出 D3
                       ↓
② prefix-based-pd-decider 判断该请求是否需要独立 Prefill
                       ↓
③ 若需要，执行 prefill profile，从 P1/P2/P3 中选出 P2
                       ↓
④ 返回结果：primary endpoint 是 D3，附带可选的 P2 地址
```

这意味着：

- 默认不是先选 P 再绑定 D。
- 不会对所有 `P × D` 组合做一遍端到端成本优化；代码是先执行 Decode profile，再按 decider 结果执行 Prefill profile。
- “先选 Decode”是**调度顺序**，不是模型先执行 Decode、后执行 Prefill。

### 4.1 默认 decider 阈值

KAITO 固定版本配置：

```yaml
- type: prefix-based-pd-decider
  parameters:
    nonCachedTokens: 4
```

llm-d-router v0.9.0 的决策核心是：

```text
如果 nonCachedTokens 配置为 0：禁用独立 Prefill，返回 false。

否则，在输入 token 数和所选 D 的 prefix 信息可用时：
  uncachedTokens = inputTokens − cachedBlockCount × blockSizeTokens
  uncachedTokens >= 配置阈值 → 选择独立 Prefill
  uncachedTokens <  配置阈值 → 仅使用 Decode profile
```

默认阈值是 4，所以不应表述为“只要有 1 个未缓存 token 就一定走独立 Prefill”。跳过独立 P 也不意味着请求不需要任何 prompt 处理，而是没有把这一阶段分派给专用 P endpoint。

### 4.2 数据可用性限制

这段逻辑依赖实际请求管线提供 token/cache 数据，不能仅凭 YAML 就断言分流生效：

- decider 从 `request.Body.TokenizedPrompt` 读取 token 数；该字段不存在时，对应 helper 返回 0。
- input token 数小于正阈值时，不会触发独立 Prefill；缺少有效 prefix 数据时，也返回 false。
- KAITO 默认使用近似 prefix producer，且 controller 明确没有配置 tokenizer sidecar。本文检查的 producer `Produce` 路径负责写 endpoint prefix 属性，并不写 `TokenizedPrompt`。

因此，**真实部署还需要检查请求解析/其他 producer 是否填充所需字段，以及 EPP 的实际 P/D decision、请求 header 和 sidecar 行为**。这里指出的是需要验证的集成依赖，不将其直接断言为所有部署都有的故障，也不声称已经实测默认配置的独立 Prefill 命中率。

## 5. 选好 P2、D3 后，数据路径怎么走？

handler 将 Decode profile 标记为 primary，并把选中的 Prefill host:port 写入请求 header，供 routing sidecar 使用：

```text
Client
  │
  ▼
Gateway ── EPP：选择 D3，必要时选择 P2
  │
  ▼
D3 routing sidecar
  │
  ├── 向 P2 发起 Prefill 请求
  │      └── 经 NIXL 在 P/D 引擎之间进行 KV transfer
  │
  └── 协调 D3 的 vLLM 执行 Decode
         │
         ▼
     流式响应返回 Client
```

这是普通 P/D 路径的逻辑示意；具体 dispatch 并行性和 KV 传输细节取决于 connector 配置，不应把图解释为所有实现都严格串行，也不是通过 HTTP header 搬运 KV 数据。

本文固定的 KAITO controller 使用：

- Prefill：vLLM 监听 `5000`。
- Decode：routing sidecar 监听 `5000`，转发本地 vLLM `5001`。
- Pool target port 和 EPP metrics port 都使用 `5000`；Decode sidecar 代理 `/metrics`。

外部 Gateway listener 端口与这些 Pod 内部端口是不同层次，应按实际部署核对。

## 6. P/D 不固定配对，也不要求等量副本

当独立 Prefill 被启用并且各端点满足服务条件时，不同请求可以形成不同组合：

```text
请求 A → P2 + D3
请求 B → P1 + D3
请求 C → P2 + D1
请求 D → D2（没有选择独立 P）
```

这些是路由组合示例，不是实测。配置并不要求 `P1 ↔ D1` 这样的静态绑定，也不要求 P 与 D 数量相等。

评分和候选状态决定流量去向，因此 3P/4D 不代表每个 P 固定获得 1/3 流量、每个 D 固定获得 1/4 流量。新副本进入有效候选集合后可以参与选择，不能把 desired replicas 增加等同于可用路由容量已经增加。

## 7. 如果有多个 MRI / 多组 InferenceSet 呢？

一个 Gateway 可以通过不同 HTTPRoute 匹配规则指向不同 Pool；若配置多个 backend，具体分流遵循所用 Gateway 的支持能力和 backend 配置：

```text
Gateway / HTTPRoute
  ├─ Pool A → A 的 Prefill / Decode endpoints → EPP A 选择目标
  └─ Pool B → B 的 Prefill / Decode endpoints → EPP B 选择目标
```

默认不会跨不同 MRI，遍历所有 InferenceSet 后选一组“最空闲”的 P/D。跨 Pool 的路由与 Pool 内的 endpoint selection 是两层独立配置。

## 8. 与 Coordinated autoscaling 的区别

| 机制 | 回答的问题 | 控制对象 |
| --- | --- | --- |
| HTTPRoute / Gateway | 请求进入哪一个 Pool？ | 路由匹配及 backend |
| EPP / P/D routing sidecar | 这次请求用哪一个 D，是否需要 P，用哪一个 P？ | 请求与具体 endpoints |
| InferenceSet controller | 如何维护指定的角色副本数？ | Workspaces |
| Coordinated autoscaler 提案 | 应该维持多少个 P、多少个 D，何时扩缩？ | 两个角色的 desired replicas |

请求路由与扩缩容不能互相替代。Coordinated autoscaling 尚为提案，也不能把它的未来协调能力当成当前 EPP 的特性。

## 9. 核对默认值时容易混淆的地方

本文件对早先口头分析中的默认值做了源码复核和修正，后续引用以固定版本为准：

- 两个角色的默认评分均为 **queue 10 + KV-cache utilization 5**，不是 queue/KV/prefix 的 `1/1/2` 配置。
- `nonCachedTokens` 为 **4**；llm-d-router v0.9.0 中 **0 表示禁用独立 Prefill**，不是“任何非零未缓存后缀都触发”。
- Pool 名称带 **`-inferencepool`** 后缀；selector 使用 **`multiroleinference.kaito.sh/created-by`** 和 **`apps.kubernetes.io/pod-index: "0"`**。
- 自定义入口是 **`spec.eppPluginsConfig` → ConfigMap `config.yaml`**，不是 `spec.endpointPicker.config`。
- 当前 controller 的 Pod target port 为 **5000**，不能把旧示例的 8000 当成通用默认端口。

## 10. 固定版本代码依据

KAITO：`e840aefe87e4bf6ff5061c0ac742c0cf77bcc04d`；llm-d-router v0.9.0：`5f4e762f341a5196393ce79f8a57c3e1900c4a6b`。下列链接均固定到提交，不随 main 或 release tag 移动：

1. [MRI controller：child 命名、默认 EPP profiles、Pool selectors、端口及 ConfigMap 覆盖](https://github.com/kaito-project/kaito/blob/e840aefe87e4bf6ff5061c0ac742c0cf77bcc04d/internal/controller/multiroleinference/controller.go)
2. [MRI API：eppPluginsConfig](https://github.com/kaito-project/kaito/blob/e840aefe87e4bf6ff5061c0ac742c0cf77bcc04d/api/v1alpha1/multiroleinference_types.go)；[标签定义](https://github.com/kaito-project/kaito/blob/e840aefe87e4bf6ff5061c0ac742c0cf77bcc04d/api/v1alpha1/labels.go)
3. [Pool 命名](https://github.com/kaito-project/kaito/blob/e840aefe87e4bf6ff5061c0ac742c0cf77bcc04d/internal/manifests/names.go)；[EPP/chart 版本](https://github.com/kaito-project/kaito/blob/e840aefe87e4bf6ff5061c0ac742c0cf77bcc04d/internal/manifests/manifests.go)；[HTTPRoute 示例](https://github.com/kaito-project/kaito/blob/e840aefe87e4bf6ff5061c0ac742c0cf77bcc04d/examples/gateway-api-inference-extension/httproute.yaml)
4. [Disagg handler：先选 Decode，再决定 Prefill；primary 与 header](https://github.com/llm-d/llm-d-router/blob/5f4e762f341a5196393ce79f8a57c3e1900c4a6b/pkg/epp/framework/plugins/scheduling/profilehandler/disagg/disagg_profile_handler.go)
5. [Prefix-based P/D decider：阈值、零值语义和数据依赖](https://github.com/llm-d/llm-d-router/blob/5f4e762f341a5196393ce79f8a57c3e1900c4a6b/pkg/epp/framework/plugins/scheduling/profilehandler/disagg/prefix_based_pd_decider.go)
6. [Approximate prefix producer](https://github.com/llm-d/llm-d-router/blob/5f4e762f341a5196393ce79f8a57c3e1900c4a6b/pkg/epp/framework/plugins/requestcontrol/dataproducer/approximateprefix/plugin.go)
7. [Load-aware scorer](https://github.com/llm-d/llm-d-router/blob/5f4e762f341a5196393ce79f8a57c3e1900c4a6b/pkg/epp/framework/plugins/scheduling/scorer/loadaware/load_aware.go)；[KV-cache utilization scorer](https://github.com/llm-d/llm-d-router/blob/5f4e762f341a5196393ce79f8a57c3e1900c4a6b/pkg/epp/framework/plugins/scheduling/scorer/kvcacheutilization/kvcache_utilization.go)
8. [Profile 加权评分](https://github.com/llm-d/llm-d-router/blob/5f4e762f341a5196393ce79f8a57c3e1900c4a6b/pkg/epp/scheduling/scheduler_profile.go)；[Max-score picker 与同分随机处理](https://github.com/llm-d/llm-d-router/blob/5f4e762f341a5196393ce79f8a57c3e1900c4a6b/pkg/epp/framework/plugins/scheduling/picker/maxscore/picker.go)
9. [Routing sidecar NIXL v2 路径](https://github.com/llm-d/llm-d-router/blob/5f4e762f341a5196393ce79f8a57c3e1900c4a6b/pkg/sidecar/proxy/connector_nixlv2.go)
