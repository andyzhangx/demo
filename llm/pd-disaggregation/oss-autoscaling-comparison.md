# OSS 项目的 Prefill/Decode 分离 Autoscaling 对比

调研日期：**2026-12-14**；AIBrix 与官方示例索引补充于 **2026-12-15**。

本文对比 KServe、llm-d、Kubernetes LeaderWorkerSet/DisaggregatedSet、NVIDIA Dynamo 和 AIBrix 的 P/D autoscaling API、指标、伸缩目标与控制权，并讨论对 KAITO MultiRoleInference（MRI）的参考意义。

**范围：**依据官方 API、文档、示例和测试进行静态调研，未部署这些项目或执行性能测试。示例中的阈值不是通用建议；主分支能力不等于所有已发布版本都支持。本文不修改 KAITO 的运行时实现。

## 1. 结论

“其他项目都按 role 配置 scaling，而不是使用顶层 annotations”在强调 **P/D 独立伸缩**时方向正确，但不是精确的通用 API 描述：

- **KServe** 有 typed scaling 配置，并明确校验 `replicas` 与 `scaling` 互斥；但 decode 的策略位于 `spec.scaling`，prefill 位于 `spec.prefill.scaling`，不是统一的 `roles[]`。
- **llm-d** 当前 P/D 示例为两个角色配置独立的 KEDA `ScaledObject`；策略不一定嵌入工作负载的 role 对象。
- **LWS** 本身不是推理 autoscaler。它提供成组工作负载和 `/scale`，由 HPA/KEDA 等外部组件提供策略。Leader/Worker **不等于** Prefill/Decode。
- **Dynamo** 将 P/D 建模为独立 components，但专用 Planner 可以在共享 GPU 预算下统一决策，并非所有策略都放在每个 role 内。
- **AIBrix** 使用独立 `PodAutoscaler` 选择 StormService 的 prefill/decode role；Pooled 模式下由 KPA/APA 分别控制角色副本。它同时使用 typed spec 和行为 annotations，不能用来证明“所有项目都不用 annotations”。

它们的共同点是：**P/D 容量可独立寻址、伸缩单位明确、需要保证只有一个有效副本写入者。** API 布局、策略表达和底层控制器并不相同。

## 2. 版本与证据范围

| 项目 | 本次检查版本 | 注意事项 |
| --- | --- | --- |
| KServe | master `3fe2d16592cd72a5f4db2905b5fbf1e95b821822`，`LLMInferenceService` v1alpha2 | 不应套用到所有旧版 InferenceService/LLMInferenceService |
| llm-d | main `b47cd4652ad74b44184abc66682cd346ee5fffcf` | 以下重点是 token-aware P/D autoscaling 指南，不代表所有部署路径 |
| LWS/DisaggregatedSet | main `1765cbdad4d7a4ee11e1ec72d473c2833c7ee625` | 区分独立 LWS 与 DisaggregatedSet 生成的 child LWS |
| llm-d modelservice chart | `0c1143908a1fc0e04e74ae0d151496710d7d795f` | role-local Helm 开关与完整 autoscaling policy 是两件事 |
| NVIDIA Dynamo | **v1.7.1** | 使用该发布版本的 Planner、DGD 和 scaling adapter 定义 |
| AIBrix | main `da73ea088257c295ac994ebdd8d9699e7ee5b7e6`，`PodAutoscaler` / `StormService` v1alpha1 | 主分支静态检查；示例、文档与控制器限制需交叉核对，不等于已发布版本的完整 P/D 配方 |

下文链接固定到这些提交或 tag，避免后续主分支变化改变本文引用的含义。

## 3. 总览

| 项目 | P/D 配置入口 | 谁决定扩缩容 | 伸缩目标 / 单位 |
| --- | --- | --- | --- |
| KServe LLMInferenceService | decode `spec.scaling`；prefill `spec.prefill.scaling` | 所检查路径使用 KEDA/HPA | 每个 role 的工作负载；已有 LWS 目标测试 |
| llm-d 当前 P/D 示例 | 角色工作负载 + 每个角色独立的 ScaledObject | KEDA/HPA，消费 Prometheus 指标 | 每个角色的 DisaggregatedSetRoleScaler；最终调整 LWS groups |
| 独立 LeaderWorkerSet | LWS `spec.replicas`；策略位于独立 HPA/KEDA | 外部 autoscaler | 一个 leader-worker group，而非任意单个 worker Pod |
| NVIDIA Dynamo | DGD prefill/decode components；Planner 包含角色参数和全局约束 | 专用 Planner；也提供外部 autoscaler 接口 | 每个 component 的 scaling adapter，落到相应工作负载 |
| AIBrix | 每个角色独立 PodAutoscaler，`scaleTargetRef` + `subTargetSelector.roleName` | 角色级使用 AIBrix KPA/APA；通用目标另有原生 HPA 包装路径 | Pooled：StormService 模板中对应 role 的 replicas；Replica：整个 StormService 的 RoleSet 副本 |

## 4. KServe：Typed Scaling 和互斥校验

### 4.1 API 按角色区分，但不是 roles 数组

`LLMInferenceService` 将 decode 的 `WorkloadSpec` 嵌入主 `spec`，prefill 则使用 `spec.prefill`。以下是**结构摘录，不是完整可部署资源**；省略了模型、工作负载、metric/backend 配置。

```yaml
spec:
  # Decode workload
  scaling:
    minReplicas: 1
    maxReplicas: 8
  # Prefill workload
  prefill:
    scaling:
      minReplicas: 1
      maxReplicas: 4
```

因此它是语义上的 role-local scaling，但 decode 字段在 YAML 层级上位于顶层 `spec`。更准确的表述是“各角色拥有自己的 policy”，而不是“不能有 top-level scaling 字段”。

### 4.2 replicas 与 scaling 明确互斥

KServe 在 `WorkloadSpec` 上定义 CEL 校验：

```text
!(has(self.replicas) && has(self.scaling))
```

错误消息为：

```text
replicas and scaling are mutually exclusive;
use scaling for autoscaled deployments or replicas for static deployments
```

这是 KAITO typed `roles[].scaling` 最直接的参考：固定副本用 `replicas`，自动伸缩用 `scaling`，同时填写时拒绝，而不是静默忽略固定副本或把它解释为初始值。

### 4.3 下游实现

所检查版本的 typed `ScalingSpec` 包括 `minReplicas`、`maxReplicas`、`metrics`、可选 HPA `behavior` 和 `backend.keda.scaledObjectOverride`。

P/D e2e 测试分别创建 prefill/decode ScaledObject，检查目标为各自的 LWS，并分别验证扩容。该证据说明这不是仅配置两个静态 replica 数；不过测试源码本身不代表本文独立执行并验证了它。

来源：

- [LLMInferenceService API、WorkloadSpec 和互斥校验](https://github.com/kserve/kserve/blob/3fe2d16592cd72a5f4db2905b5fbf1e95b821822/pkg/apis/serving/v1alpha2/llm_inference_service_types.go)
- [Prefill 独立伸缩 e2e 测试](https://github.com/kserve/kserve/blob/3fe2d16592cd72a5f4db2905b5fbf1e95b821822/test/e2e/llmisvc/test_llm_autoscaling_prefill_scaling.py)

## 5. llm-d：独立的角色策略与不同指标

### 5.1 两个 ScaledObject，而不只是两个 replicas

当前 token-aware P/D 示例部署两个独立的 ScaledObject：

```text
Prefill ScaledObject → KEDA-managed HPA → Prefill RoleScaler
Decode  ScaledObject → KEDA-managed HPA → Decode  RoleScaler
```

真实 prefill manifest 的结构摘录如下，省略 triggers、authentication 和 HPA behavior，**不能单独部署**：

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: pd-disagg-vllm-prefill-token-aware
spec:
  scaleTargetRef:
    apiVersion: disaggregatedset.x-k8s.io/v1
    kind: DisaggregatedSetRoleScaler
    name: pd-disagg-vllm-prefill
  minReplicaCount: 1
  maxReplicaCount: 10
```

Decode ScaledObject 指向独立的 `pd-disagg-vllm-decode`。KEDA 创建并拥有 HPA，不应再为同一个目标安装另一个竞争的 HPA。

### 5.2 Prefill 与 decode 的信号不同

| 角色 | Token-aware 示例信号 | 示例阈值 / 含义 |
| --- | --- | --- |
| Prefill | `sum(llm_d_epp_inflight_tokens)` ÷ 校准的 `peakPrefillThroughput` | `1.5` 秒：每副本允许承担的 prefill backlog 时间 |
| Decode | `sum(vllm:kv_cache_usage_perc)`，配合 `AverageValue` 语义 | `0.8`：以 KV cache 容量占用为伸缩信号 |

Prefill 更接近待处理计算工作量，decode 更接近 KV 容量和并发压力。聚合函数、`metricType` 和阈值必须作为一个整体理解，不能把 pool 的 sum 直接当作单 Pod 百分比。

示例还配置了扩缩容速率与稳定窗口：最多每 180 秒增加一个副本、每 300 秒减少一个副本，以及 300 秒缩容稳定窗口。这些都是特定示例值，不是对所有模型的推荐默认值。

校准必须经过实际服务的 P/D 路径，包括 KV transfer；不同硬件、模型、输入长度和 prefix cache 命中率会改变有效容量。llm-d 另有 uncached-concurrency 路径，进一步区分未缓存输入 token 工作量与 decode 并发，但它是另一套策略，不应混入 token-aware 示例的参数含义。

### 5.3 Helm autoscaling 开关不等于完整 autoscaler

llm-d modelservice chart 提供如下 role-local 开关：

```yaml
prefill:
  autoscaling:
    enabled: true
decode:
  autoscaling:
    enabled: true
```

所检查模板的作用是：开启后不再向生成的工作负载写入 `spec.replicas`，避免与外部 autoscaler 争用。

**这个开关本身不创建完整 HPA/KEDA 策略，也不定义指标、阈值和副本上下限。** 使用者仍需安装并配置相应 autoscaling 资源。

### 5.4 运行边界

- Token-aware 指南要求文中 accounting 路径使用单 EPP 实例，不能直接当作任意多 EPP 高可用拓扑的配方。
- 指南要求正确清理已移除 endpoint 的 token 指标；旧 Router 版本可能残留指标导致无法缩容。部署时需要核对所用镜像是否包含文中修复。
- 示例 PromQL 必须限定 namespace 和 role，否则共享 Prometheus 可能把其他租户或角色的负载聚合进来。
- 当前 P/D 示例的最小副本是 1；不要由 KEDA 的通用能力推断这份示例已验证 scale-to-zero。
- desired replicas 增长不保证 GPU 节点有空闲容量，也不保证新实例及时 Ready。

来源：

- [Token-aware autoscaling 指南](https://github.com/llm-d/llm-d/blob/b47cd4652ad74b44184abc66682cd346ee5fffcf/guides/workload-autoscaling/keda-epp-token-aware/README.md)
- [Prefill ScaledObject 完整 manifest](https://github.com/llm-d/llm-d/blob/b47cd4652ad74b44184abc66682cd346ee5fffcf/guides/workload-autoscaling/keda-epp-token-aware/pd-disaggregation/base/prefill-scaledobject.yaml)
- [Decode ScaledObject 完整 manifest](https://github.com/llm-d/llm-d/blob/b47cd4652ad74b44184abc66682cd346ee5fffcf/guides/workload-autoscaling/keda-epp-token-aware/pd-disaggregation/base/decode-scaledobject.yaml)
- [Uncached-concurrency autoscaling 指南](https://github.com/llm-d/llm-d/blob/b47cd4652ad74b44184abc66682cd346ee5fffcf/guides/workload-autoscaling/keda-epp-uncached-concurrency/README.md)
- [Modelservice Helm values](https://github.com/llm-d-incubation/llm-d-modelservice/blob/0c1143908a1fc0e04e74ae0d151496710d7d795f/charts/llm-d-modelservice/values.yaml)
- [Prefill LWS 模板中的 replicas 控制](https://github.com/llm-d-incubation/llm-d-modelservice/blob/0c1143908a1fc0e04e74ae0d151496710d7d795f/charts/llm-d-modelservice/templates/prefill-lws.yaml)

## 6. LeaderWorkerSet / DisaggregatedSet：伸缩单位与父子控制权

### 6.1 Leader/Worker 不等于 Prefill/Decode

一个 prefill 服务实例可以是一个完整 LWS group；一个 decode 服务实例也可以是另一个完整 LWS group。每个 group 内部可以通过多个 Pod 实现模型并行。

独立 LWS 可以被外部 HPA 直接寻址，以下只是 HPA target 摘录：

```yaml
spec:
  scaleTargetRef:
    apiVersion: leaderworkerset.x-k8s.io/v1
    kind: LeaderWorkerSet
    name: prefill
```

LWS 的 `spec.replicas` 计数单位是 **leader-worker group**。缩容删除的是一个 group，不是随机减少一个 worker。官方资源指标示例基于 leader selector，因此也不能把 leader CPU 使用率默认理解为整个多 Pod group 的推理容量。

### 6.2 DisaggregatedSet 管理的 child LWS

当前 llm-d P/D 指南使用 DisaggregatedSet 组织各 role 的 LWS，并通过稳定的 `DisaggregatedSetRoleScaler` 暴露角色级 `/scale`：

```text
HPA
  → DisaggregatedSetRoleScaler /scale
  → DisaggregatedSet controller
  → 对应 role 的 LWS groups
```

不要绕过父控制器直接 autoscale 它生成的 child LWS，否则其 replicas 可能被父控制器重写。角色 scaler 还能保持稳定的伸缩入口，而 child LWS 名称可能随 rollout revision 改变。

所检查路径的 external role scaling 要求 `spec.slices: 1`。顶层 `scalingPolicy` 管理的是 rollout 期间如何应用伸缩，不是 inference metric/min/max policy；不能因为名称包含 scaling 就把两者混为一谈。

来源：

- [独立 LWS autoscaling 示例](https://github.com/kubernetes-sigs/lws/blob/1765cbdad4d7a4ee11e1ec72d473c2833c7ee625/site/content/en/docs/examples/leaderworkerset/autoscaling/_index.md)
- [DisaggregatedSet autoscaling 示例](https://github.com/kubernetes-sigs/lws/blob/1765cbdad4d7a4ee11e1ec72d473c2833c7ee625/site/content/en/docs/examples/disaggregatedset/autoscaling/_index.md)
- [Role scaler 概念与限制](https://github.com/kubernetes-sigs/lws/blob/1765cbdad4d7a4ee11e1ec72d473c2833c7ee625/site/content/en/docs/concepts/disaggregatedset/role-scaler/_index.md)
- [llm-d DisaggregatedSet 操作说明](https://github.com/llm-d/llm-d/blob/b47cd4652ad74b44184abc66682cd346ee5fffcf/docs/operations/disaggregation/disaggregatedset.md)

## 7. NVIDIA Dynamo：角色独立执行，Planner 统一优化

DynamoGraphDeployment（DGD）将 prefill、decode 和 Planner 建模为不同 components：

```text
DynamoGraphDeployment
  ├── prefill component
  ├── decode component
  └── Planner component
```

Component 可以通过 `scalingAdapter` 接入 `DynamoGraphDeploymentScalingAdapter`。该 adapter 的 API 提供：

- `spec.replicas`；
- `spec.dgdRef.name` 和 `spec.dgdRef.componentName`，定位具体 component；
- `/scale`，可由 Planner 或 HPA/KEDA 等外部 autoscaler 使用。

Planner 路径不要求再由 HPA 计算同一目标的副本数。不要让 Planner 和另一个 autoscaler 同时控制同一 component。

### 7.1 与两套普通 HPA 的区别

Planner 可以结合当前 engine load、TTFT/ITL 目标、性能模型和工作负载预测，分别计算 P/D 容量，并受全局资源约束限制。

所检查 v1.7.1 配置包括：

| 参数 | 作用 |
| --- | --- |
| `prefill_min_endpoint` | Prefill 副本下限 |
| `decode_min_endpoint` | Decode 副本下限 |
| `max_gpu_budget` | Planner 可使用的总 GPU 预算上限 |
| `ttft_ms` / `itl_ms` | SLA 优化路径使用的响应开始/生成 token 延迟目标 |

该版本的 Planner reference 明确说明没有独立的 per-component maximum endpoint 字段；扩容受 GPU/power budget、全局分配和集群容量等约束。不要把这个模型描述成简单的“每个 role 都配置相同 min/max + HPA”。

**P/D 独立执行不意味着必须独立决策。** 一个 Planner 可以在共享预算内调整 P/D 比例。因此，Dynamo 也不是“所有 policy 都嵌入 role 对象”的例子。

### 7.2 运行边界

性能模型需要 bootstrap 或从运行指标收敛，配置目标不等于每个请求都满足延迟保证。不同 optimization target 对参数的解释不同，不应把 SLA 预测路径与纯 load-based 路径混用。

Autoscaling 决策、workload rollout 与请求 drain 是不同能力。部署时必须分别核对该版本的缩容行为和在途请求/KV transfer 安全性，不能因为存在 Planner 或 `/scale` 就认为缩容一定无损。

来源：

- [Dynamo v1.7.1 P/D + Planner 示例](https://github.com/ai-dynamo/dynamo/blob/v1.7.1/examples/backends/vllm/deploy/disagg_planner.yaml)
- [Planner 指南](https://github.com/ai-dynamo/dynamo/blob/v1.7.1/docs/fern/pages/developer-guide/knowledge-base/modular-components/planner/planner-guide.md)
- [Planner 配置参考](https://github.com/ai-dynamo/dynamo/blob/v1.7.1/docs/fern/pages/reference/components/planner-configuration.mdx)
- [Component scaling adapter API](https://github.com/ai-dynamo/dynamo/blob/v1.7.1/deploy/operator/api/v1beta1/dynamographdeploymentscalingadapter_types.go)
- [Component scalingAdapter 类型](https://github.com/ai-dynamo/dynamo/blob/v1.7.1/deploy/operator/api/v1beta1/common.go)

## 8. AIBrix：独立 PodAutoscaler 与 StormService 角色伸缩

### 8.1 API 与控制路径

AIBrix 的 `autoscaling.aibrix.ai/v1alpha1` **PodAutoscaler** 是独立策略资源，不是把完整 policy 嵌入 `roles[]`。其 typed spec 包括 `scaleTargetRef`、`subTargetSelector.roleName`、`minReplicas`、`maxReplicas`、`scalingStrategy` 和 `metricsSources`；稳定窗口等部分行为仍使用 `autoscaling.aibrix.ai/*` annotations。

官方 Pooled 示例为同一个 StormService 创建两份 PodAutoscaler，分别选择 `prefill` 和 `decode`。以下是**结构摘录，不可单独部署**；省略 workload 和 metricsSources：

```yaml
apiVersion: autoscaling.aibrix.ai/v1alpha1
kind: PodAutoscaler
metadata:
  name: ss-pool-prefill
spec:
  scaleTargetRef:
    apiVersion: orchestration.aibrix.ai/v1alpha1
    kind: StormService
    name: ss-pool
  subTargetSelector:
    roleName: prefill
  scalingStrategy: APA
  minReplicas: 2
  maxReplicas: 20
```

对应控制链为：

```text
Prefill / Decode PodAutoscaler（各自的指标和上下限）
  → AIBrix KPA / APA 算法
  → patch StormService.spec.template.spec.roles[对应角色].replicas
  → StormService / RoleSet controllers → 角色实例
```

**必须区分模式和伸缩单位：**

- `StormService.spec.mode: Pooled`：修改所选 role 的副本数，支持 P/D 独立伸缩。`podGroupSize` 表示一个最小角色实例包含的 Pod 数，不能把 role replica 一律当作单 Pod/GPU。
- `spec.mode: Replica`：即使提供 role selector，写入的仍是 **StormService.spec.replicas**，即整个 RoleSet 的副本数；不是独立改变 P:D 比例。不要为不同 role 安装多个实际上争写这一字段的 autoscaler。
- 显式声明 `spec.mode`，不要靠 `replicas: 1` 推断模式。旧 `autoscaling.aibrix.ai/storm-service-mode` annotation 仅为兼容回退；未声明模式时，Replica 缩到 1 后可能被推断成 Pooled。
- 此角色路径直接 patch 父资源，并非通过每个 role 的独立 `/scale` adapter。不要绕过父控制器去改它管理的 child 副本；GitOps/其他 autoscaler 也不能持续重写同一 replicas 字段。

### 8.2 策略与指标：不要把通用能力当作已验证的 P/D 配方

| 路径 | 决策与指标 | 本文确认的边界 |
| --- | --- | --- |
| HPA | PodAutoscaler 创建/管理原生 Kubernetes HPA；自定义 Pod 指标需要相应 metrics API/adapter | 控制器明确拒绝 `HPA` + 非空 `subTargetSelector.roleName`，不能用于这里的角色级入口 |
| KPA | AIBrix 内的 Knative 风格 stable/panic 窗口算法 | 不意味着必须安装 Knative Serving；角色级可用，指标采集依所选 source 配置 |
| APA | AIBrix 指标比例算法，加容忍区间和速率等约束 | Pooled P/D 示例采用 APA；不等于一个自动优化 P:D 比例的全局 Planner |
| GPU optimizer | 离线 profiling + 请求长度分布 + SLO/成本优化，输出外部指标给 PodAutoscaler | 所检查官方示例目标是 Deployment；不能据此宣称已提供 StormService P/D 联合预算优化配方 |

Pooled 示例的 prefill 使用 `prefill_queue_length`，target `10`、副本 `2–20`；decode 使用 `decode_batch_utilization`，target `70`、副本 `3–30`。**这些是示例中的指标名称和阈值，不是已确认可由任意 vLLM 镜像直接提供的标准指标，更不能把 `70` 不经单位核对就解释成通用 70% 配方。** 必须验证 exporter、role selector、聚合方式和实际单位。

作为更具体的通用 serving 示例，官方 model-serving-signals 指南使用 `gen_ai_server_request_queued`，分别对 vLLM Deployment 使用 KPA、对 SGLang Deployment 使用 APA；提供 Prometheus Adapter 与直接 Pod exporter scraping 两条路径。该指南有准备、施压和观察步骤，但**不是 P/D 分离示例**。

### 8.3 文档与示例的限制（以此提交的代码为准）

- Role-level 文档泛称支持 HPA/KPA/APA，但控制器的 `validateScalingStrategy` 明确拒绝 role selector + HPA；这里按实现限制记录，而不照抄概述。
- API 注释提到 StormService/RoleSet，但 `validateRoleScaling` 实际只接受 **StormService**。不能仅凭注释声称可直接 target RoleSet 的 role。
- `stormservice-pool.yaml` 省略模型、GPU 和 P/D engine/KV-transfer 配置；其中 decode 的 `spec.behavior` **不在所检查 PodAutoscalerSpec 中**。不能把它视为保证可直接 apply 的完整推理部署，或声称其中 600 秒窗口已经生效。缩容窗口应核对该版本支持的 `autoscaling.aibrix.ai/scale-down-cooldown-window` annotation。
- 示例与控制器源码证明有角色级伸缩实现，但本文未运行部署/压测，未验证 scale-to-zero、无损 drain、KV transfer 或端到端 SLO。预测/optimizer 功能也不能替代这些验证。

来源：

- [PodAutoscaler typed API](https://github.com/vllm-project/aibrix/blob/da73ea088257c295ac994ebdd8d9699e7ee5b7e6/api/autoscaling/v1alpha1/podautoscaler_types.go)
- [策略校验与 HPA / 自有控制器分流](https://github.com/vllm-project/aibrix/blob/da73ea088257c295ac994ebdd8d9699e7ee5b7e6/pkg/controller/podautoscaler/podautoscaler_controller.go)
- [StormService 模式解析、role 校验及实际写入字段](https://github.com/vllm-project/aibrix/blob/da73ea088257c295ac994ebdd8d9699e7ee5b7e6/pkg/controller/podautoscaler/workload_scale.go)
- [RoleSpec：replicas 与 podGroupSize](https://github.com/vllm-project/aibrix/blob/da73ea088257c295ac994ebdd8d9699e7ee5b7e6/api/orchestration/v1alpha1/roleset_types.go)
- [Metric-based autoscaling 官方文档](https://github.com/vllm-project/aibrix/blob/da73ea088257c295ac994ebdd8d9699e7ee5b7e6/docs/source/features/scaling-performance/autoscaling/metric-based-autoscaling.rst)
- [官方 Pooled P/D PodAutoscaler 示例（有上述限制）](https://github.com/vllm-project/aibrix/blob/da73ea088257c295ac994ebdd8d9699e7ee5b7e6/samples/autoscaling/stormservice-pool.yaml)
- [GPU optimizer 文档](https://github.com/vllm-project/aibrix/blob/da73ea088257c295ac994ebdd8d9699e7ee5b7e6/docs/source/features/scaling-performance/autoscaling/optimizer-based-autoscaling.rst) / [Deployment 策略示例](https://github.com/vllm-project/aibrix/blob/da73ea088257c295ac994ebdd8d9699e7ee5b7e6/samples/autoscaling/optimizer-kpa.yaml)

## 9. 官方 Autoscaling 示例索引：从哪里开始

下列入口均固定到第 2 节的版本。**“官方示例”不等于本文已部署验证**；特别区分完整操作指南、测试 fixture、通用 autoscaling 和 P/D 结构示意。

| 项目 / 路径 | 具体官方入口 | 示例性质与使用前提 |
| --- | --- | --- |
| KServe LLMInferenceService P/D | [独立 P/D 伸缩 e2e](https://github.com/kserve/kserve/blob/3fe2d16592cd72a5f4db2905b5fbf1e95b821822/test/e2e/llmisvc/test_llm_autoscaling_prefill_scaling.py)、[实际配置 fragments](https://github.com/kserve/kserve/blob/3fe2d16592cd72a5f4db2905b5fbf1e95b821822/test/e2e/llmisvc/fixtures.py#L1717-L1754)、[测试说明](https://github.com/kserve/kserve/blob/3fe2d16592cd72a5f4db2905b5fbf1e95b821822/test/e2e/llmisvc/README.md) | 测试通过 `scaling-prefill-direct-keda` / `scaling-decode-direct-keda` 组合配置，各自 min=1/max=3，按 role Pod 的 `vllm:num_requests_running` 触发；需匹配版本的 KServe、KEDA、Prometheus、router 和 simulator 测试环境。是源码测试示例，不是独立 YAML 快速安装包；fixture 与 typed API 的差异需在目标版本验证 |
| llm-d P/D | [Token-aware 操作指南](https://github.com/llm-d/llm-d/blob/b47cd4652ad74b44184abc66682cd346ee5fffcf/guides/workload-autoscaling/keda-epp-token-aware/README.md)、[Prefill ScaledObject](https://github.com/llm-d/llm-d/blob/b47cd4652ad74b44184abc66682cd346ee5fffcf/guides/workload-autoscaling/keda-epp-token-aware/pd-disaggregation/base/prefill-scaledobject.yaml)、[Decode ScaledObject](https://github.com/llm-d/llm-d/blob/b47cd4652ad74b44184abc66682cd346ee5fffcf/guides/workload-autoscaling/keda-epp-token-aware/pd-disaggregation/base/decode-scaledobject.yaml) | P/D autoscaling 指南 + 具体 KEDA manifests；按指南准备 Prometheus、KEDA、角色 scaler、EPP 指标及 prefill 吞吐校准，不能仅 apply 两份 ScaledObject 就得到完整服务 |
| 独立 LeaderWorkerSet | [Autoscaling 指南](https://github.com/kubernetes-sigs/lws/blob/1765cbdad4d7a4ee11e1ec72d473c2833c7ee625/site/content/en/docs/examples/leaderworkerset/autoscaling/_index.md)、[vLLM + HPA YAML](https://github.com/kubernetes-sigs/lws/blob/1765cbdad4d7a4ee11e1ec72d473c2833c7ee625/docs/examples/leaderworkerset/autoscaling/vllm.yaml)、[Nginx memory HPA](https://github.com/kubernetes-sigs/lws/blob/1765cbdad4d7a4ee11e1ec72d473c2833c7ee625/docs/examples/leaderworkerset/autoscaling/nginx-memory-hpa.yaml) | 展示 LWS group 的外部 HPA；不是 P/D 联合策略。需要 LWS controller、指标链路以及对应工作负载资源 |
| DisaggregatedSet | [角色 autoscaling 指南](https://github.com/kubernetes-sigs/lws/blob/1765cbdad4d7a4ee11e1ec72d473c2833c7ee625/site/content/en/docs/examples/disaggregatedset/autoscaling/_index.md)、[vLLM YAML](https://github.com/kubernetes-sigs/lws/blob/1765cbdad4d7a4ee11e1ec72d473c2833c7ee625/docs/examples/disaggregatedset/autoscaling/vllm.yaml)、[SGLang YAML](https://github.com/kubernetes-sigs/lws/blob/1765cbdad4d7a4ee11e1ec72d473c2833c7ee625/docs/examples/disaggregatedset/autoscaling/sglang.yaml) | P/D 工作负载中演示 **prefill role** 的 HPA（leader CPU 70%，2–8 groups），不是两角色均配置策略；需 metrics-server，`slices: 1`，角色 `scaling.mode: External` |
| NVIDIA Dynamo | [P/D + Planner DGD YAML](https://github.com/ai-dynamo/dynamo/blob/v1.7.1/examples/backends/vllm/deploy/disagg_planner.yaml)、[Planner 指南](https://github.com/ai-dynamo/dynamo/blob/v1.7.1/docs/fern/pages/developer-guide/knowledge-base/modular-components/planner/planner-guide.md) | 具体 prefill/decode + Planner 部署；该 YAML 启用 SLA throughput/load scaling，需匹配版本的 Dynamo 平台/operator、GPU 与模型访问等前置条件，不是两套独立 HPA |
| AIBrix P/D | [Pooled StormService + 两份 PodAutoscaler](https://github.com/vllm-project/aibrix/blob/da73ea088257c295ac994ebdd8d9699e7ee5b7e6/samples/autoscaling/stormservice-pool.yaml)、[Replica 模式对照](https://github.com/vllm-project/aibrix/blob/da73ea088257c295ac994ebdd8d9699e7ee5b7e6/samples/autoscaling/stormservice-replica.yaml) | Pooled 展示独立 role 策略；Replica 伸缩整个 RoleSet。**结构示意，不是开箱即用的完整 P/D 推理配方**；指标、缺失 engine 配置及不支持的 behavior 字段见 8.3 |
| AIBrix 通用 serving | [model-serving-signals 完整步骤](https://github.com/vllm-project/aibrix/blob/da73ea088257c295ac994ebdd8d9699e7ee5b7e6/samples/autoscaling/model-serving-signals/README.md)、[vLLM KPA direct-scrape YAML](https://github.com/vllm-project/aibrix/blob/da73ea088257c295ac994ebdd8d9699e7ee5b7e6/samples/autoscaling/model-serving-signals/kpa-pod.yaml)、[SGLang APA direct-scrape YAML](https://github.com/vllm-project/aibrix/blob/da73ea088257c295ac994ebdd8d9699e7ee5b7e6/samples/autoscaling/model-serving-signals/apa-pod.yaml) | 明确给出 exporter/adapter 前提、负载与验证步骤；目标是 Deployment，**不是 P/D**。需要匹配版本的 controller、exporter、GPU 和网络可达性 |

## 10. 对 KAITO MRI Option #3 的建议

### 10.1 可以直接借鉴的设计

1. **Typed、role-local 的用户 API。** KServe 的 role workload scaling 是直接参考。
2. **`scaling` 与显式 `replicas` 互斥。** 拒绝歧义配置，不静默忽略一个字段。
3. **每个角色独立的 scale target。** KAITO 可继续使用各 child InferenceSet 的 `/scale`；AIBrix 的父资源 + role selector 则说明独立寻址也可以有不同实现。
4. **只有一个有效 replica writer。** MRI 不应在 autoscaling 已启用时重新写入固定副本数；关闭 autoscaling 也需要安全交接。
5. **明确计数单位。** KAITO 的一副本是 Workspace，可能包含多个 Pod/GPU；metric 聚合要对应这个单位。
6. **用户配置与内部表示分离。** 对外 typed API 不要求立刻替换已有 InferenceSet autoscaling annotations。

因此，当前建议的 KAITO 结构仍然合理：

```text
MRI spec.roles[].scaling
  → MRI controller 校验和转换
  → 现有 child InferenceSet annotations
  → 现有 scaler → ScaledObject → HPA
  → child InferenceSet /scale → Workspaces
```

这是 KAITO 的兼容性设计选择，**不是声称 KServe 或 Dynamo 内部也使用 KAITO annotations**。无需为了跟随其他项目而新增 `InferenceSet.spec.scaling` 或改写现有 autoscaling 功能。

MRI 侧还需要避免 schema/admission 在存在 scaling 时自动填入 `replicas: 1`。删除 scaling 返回固定副本时，应指定目标副本数并先释放旧 autoscaler 的控制权，不能因字段消失而突然回到默认一副本。已有外部管理意图也不能被默认值覆盖。

### 10.2 不应直接照搬的部分

- 不复制 llm-d 示例的 `1.5`、`0.8`、吞吐量常数或稳定窗口到所有 KAITO 模型。
- 不把 group、Pod、GPU、Workspace 当作同一个 replica 单位。
- 不把静态 role replicas、Helm autoscaling 开关或 AIBrix 的 P/D 结构示意视为完整可运行的自动伸缩部署。
- 不把 KEDA 能力泛化为每个 P/D 路径都验证了 scale-to-zero。
- 不把独立 role 策略当成安全缩容、无损 KV transfer 或节点容量管理的替代品。
- 不因使用了 role API 就绕过父资源 reconcile/ownership 约束。

### 10.3 适合设计文档引用的准确表述

> KServe provides typed scaling configuration for its prefill and decode workloads, while llm-d and AIBrix use separate role-scoped autoscaling resources (with AIBrix role-level scaling limited to its supported StormService mode and strategies). These designs support independently addressable P/D capacity and explicit replica ownership, although their API layouts and autoscaling implementations differ.

这比“所有 OSS 项目都不用顶层配置、全部把 scaling 放进 role”更准确，也能支持 KAITO 当前的 role-local typed API，而不过度推导其内部实现。

## 11. P/D 比例：压测起点，不是固定配方

### 11.1 没有适用于所有模型和负载的通用比例

**以下比例是本文的工程压测建议，不是行业部署统计、来源已证明的最优比例，也不是 NVIDIA 或其他项目规定的默认值。** `1P:1D` 可作为功能验证和首轮对照基线，但不代表容量已经平衡。

| 工作负载特征 | 建议纳入压测的 P:D 候选 | 验证重点 |
| --- | --- | --- |
| 尚未掌握真实负载 | `1:1` 基线 | 先定位排队和延迟瓶颈 |
| 输出偏重，例如长文本生成 | 在基线外测试 `1:2`、`1:4` | Decode 吞吐、ITL 和 KV cache 容量是否受限 |
| 输入偏重，例如长文档理解、短输出 | 在基线外测试 `2:1`、`4:1` | Prefill backlog 和 TTFT 是否受限 |

这些只是扩大候选搜索范围的方向性建议。输入/输出 token 数的比例不能直接换算成 P/D 副本比例；高 prefix-cache 命中率也可能让“长输入”不再对应高 prefill 计算量。

### 11.2 先统一计数单位：完整副本 / 并行组，不是 Pod 或 GPU

这里 `P:D` 指能完成对应阶段的**完整服务副本（模型并行组）数量**，与第 6 节的 group 语义一致。一个副本可能包含多个 Pod/GPU；P、D 还可以使用不同的 tensor parallelism（TP）配置。

例如，仅使用 TP、每个 TP rank 占一张 GPU，且不计其他组件时：

```text
Prefill：1 个副本 × TP4 = 4 张 GPU
Decode ：2 个副本 × TP8 = 16 张 GPU
副本 P:D = 1:2；GPU P:D = 4:16 = 1:4
```

存在 pipeline parallelism、其他并行维度或不同 Pod 布局时，应按实际每副本资源占用另算，不能从上述比例推断 Pod 数。

### 11.3 用满足 SLO 的有效吞吐估算，再做端到端验证

固定模型、精度、各角色的硬件/并行配置，以及**同一份请求分布和同一套 TTFT/ITL 延迟 SLO**，压测得到：

- `qP`：每个完整 prefill 副本可持续处理的请求数/秒；
- `qD`：每个完整 decode 副本可持续处理的请求数/秒。

这里应通过并发扫描、确保另一侧不成为测量瓶颈，估计各阶段容量；不是直接拿稳定流水线中两侧相等的实际请求通过率当作容量。也不要混用 prefill 输入 tokens/s 和 decode 输出 tokens/s。

在请求都经过 P、D 两阶段、流量均衡且容量近似线性扩展的简化条件下，两侧容量平衡意味着：

```text
P × qP ≈ D × qD
D / P ≈ qP / qD
```

**纯演算示例，非实测：**若 `qP = 20 requests/s`、`qD = 5 requests/s`，则 `D/P ≈ 4`，可把 `P:D = 1:4` 纳入验证。实际部署仍需整数取整、容量余量和端到端压测；这不是自动伸缩控制公式，也不保证最优 GPU 成本。

**不要用单请求的 prefill/decode 耗时比代替容量比。** Decode 的 continuous batching 会让多个请求并发推进，单请求生成时间长不意味着必须按相同比例增加 decode 副本。

压测应覆盖真实 ISL/OSL（输入/输出长度）分布及其长尾、prefix-cache 冷热状态/复用率、KV transfer 带宽与传输延迟、KV cache 容量、batching 参数和流量突发；按目标分位数检查 TTFT/ITL，而不只看平均长度和平均吞吐。扩容后路由、缓存命中与传输争用都会变化，`qP`、`qD` 也需要重新评估。

### 11.4 Autoscaling 不应锁死比例，但必须协调瓶颈

P/D 独立伸缩的价值正是可以随负载改变容量配比，而非永远保持 `1:1` 或 `1:4`。实践中结合 prefill backlog/TTFT 与 decode KV 占用/ITL 等信号调整各角色，同时协调共享 GPU 预算、KV transfer 和 Ready 容量：只扩非瓶颈侧可能增加成本，甚至把更多请求压向瓶颈侧。仍需遵守前文“每个 scale target 只有一个有效 replica writer”的约束。

**官方来源及支持边界：**

- [NVIDIA Dynamo v1.7.1 Profiler](https://github.com/ai-dynamo/dynamo/blob/v1.7.1/docs/fern/pages/developer-guide/knowledge-base/modular-components/profiler/overview.md)：说明以 ISL/OSL、TTFT/ITL 目标进行 profiling，并分别优化 prefill/decode 的 TP 配置；**不为本文列出的 `1:1`、`1:2`、`1:4`、`2:1`、`4:1` 候选比例背书**。
- [NVIDIA Dynamo v1.7.1 Planner Guide](https://github.com/ai-dynamo/dynamo/blob/v1.7.1/docs/fern/pages/developer-guide/knowledge-base/modular-components/planner/planner-guide.md)：说明运行时调整 P/D replica counts、使用不同角色的负载/性能信号并受 GPU 预算约束，支持“不锁死比例、协调容量”的设计；不是上述简化容量公式或数字示例的出处。
- [llm-d token-aware autoscaling 指南（固定提交）](https://github.com/llm-d/llm-d/blob/b47cd4652ad74b44184abc66682cd346ee5fffcf/guides/workload-autoscaling/keda-epp-token-aware/README.md)：说明未缓存 prompt tokens 的 prefill 信号、decode KV cache 占用信号，以及必须沿真实 P/D 路径（含 KV transfer）校准吞吐；不提供通用最优 P:D 比例。

上述候选比例、容量平衡推导及压测清单是基于这些机制的工程建议；本文未执行性能测试，不能把它们当作已验证的性能结论。
