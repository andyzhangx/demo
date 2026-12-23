# OSS 项目的 Prefill/Decode 分离 Autoscaling 对比

调研日期：**2026-12-14**；AIBrix 与官方示例索引补充于 **2026-12-15**；KAITO PR #2503 的 CRD field / annotation 详细分析补充于 **2026-12-16**；P/D 固定比例与动态配比的研究及公开测试补充于 **2026-12-17**。

**公开 P/D benchmark 的节点数、GPU 配置与证据边界补充于 2026-12-23，见第 15 节。**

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

**固定比例还是按 role 扩缩？** 建议按角色负载分别计算容量需求，并以协调逻辑约束执行，而非默认锁死 P:D 或让两个 HPA 完全互不感知。固定比例仍是稳定 workload 下值得保留的简单基线。公开实验支持这一设计方向，但尚不足以从本文所核对的资料中推出“动态比例 autoscaler 一定优于固定比例 autoscaler”或通用节省比例。实验与证据边界见第 11.6–11.9 节，策略选择、指标及 KAITO 实施建议见第 11.10–11.12 节。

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

### 3.1 哪些是固定比例 autoscaling，哪些是角色级 autoscaling？

**分类补充日期：2026-12-17。** 以下限定于第 2 节记录的版本及本文检查的模式/示例，不按项目名称一刀切，也不代表本文已部署验证。

| 项目 / 模式 | 分类 | P/D 如何变化 | 详细依据 |
| --- | --- | --- | --- |
| **KServe LLMInferenceService** | **角色级 autoscaler** | P、D 分别配置 scaling，交给各自的 KEDA/HPA；不强制维持比例 | 第 4 节 API 与 P/D 独立伸缩 e2e 测试源码 |
| **llm-d 的 token-aware P/D 示例** | **角色级 autoscaler** | 两个独立 ScaledObject；P 看 token backlog，D 看 KV cache 占用，各自调整副本 | 第 5 节官方指南与两个 ScaledObject manifests |
| **NVIDIA Dynamo Planner** | **统一协调的角色级伸缩** | 一个 Planner 分别给出 P、D 目标副本数，可以只扩一侧；不是固定比例，也不是两个独立 HPA | 第 7 节 Planner、配置参考与 component scaling adapter |
| **AIBrix StormService：Pooled** | **角色级 autoscaler** | P、D 各自 PodAutoscaler，通过 KPA/APA 修改对应 role 的 replicas | 第 8.1–8.2 节控制路径与 Pooled 示例 |
| **AIBrix StormService：Replica** | **固定组成、成组 autoscaling** | 调整整个 RoleSet 的副本数；组内 P/D 配置不变时，总 P:D 保持不变 | 第 8.1 节 `workload_scale.go` 的实际写入字段 |
| **DisaggregatedSet：External role scaling** | **提供角色级伸缩入口，不是指标决策算法** | 外部 HPA/KEDA 通过 RoleScaler 调整某个 role；所检查路径要求 `spec.slices: 1` | 第 6.2 节 RoleScaler 与 autoscaling 文档 |
| **独立 LeaderWorkerSet** | **不能直接归为 P/D 固定比例或角色级算法** | 按 leader-worker group 伸缩；Leader/Worker 不等于 Prefill/Decode，具体策略由外部 autoscaler 决定 | 第 6.1 节 LWS 伸缩单位与外部 HPA 入口 |

### 3.2 固定比例的明确例子：AIBrix Replica 模式

这里扩的是**完整 RoleSet**，不是单独修改某个角色的副本数。假设模板内固定包含 1 个 P 实例和 2 个 D 实例：

```text
RoleSet replicas = 1 → 1P + 2D
RoleSet replicas = 2 → 2P + 4D
RoleSet replicas = 3 → 3P + 6D
```

这是机制示意，不是实测配置。只要每个 RoleSet 的角色组成不变，期望总容量的 **P:D 始终为 1:2**；rollout、故障或就绪速度差异期间，实际 Ready 容量不一定瞬时符合该比例。这里的实例单位沿用第 11.2 节定义，不应直接等同于单 Pod 或 GPU。

即使提供 `subTargetSelector.roleName`，该模式实际写入的仍是 `StormService.spec.replicas`。因此，**指标来自某个 role，不等于伸缩目标就是该 role**。不要为 P、D 配置两个实际上争写这一字段的 autoscaler。对应固定版本源码见第 8 节来源中的 `workload_scale.go`。

### 3.3 角色级不等于独立决策，统一决策也不等于固定比例

KServe、llm-d 与 AIBrix Pooled 的所检查路径允许以下容量变化，而不要求同步增加另一侧：

```text
初始           → 2P + 2D
P 压力增加后   → 3P + 2D
D 压力增加后   → 3P + 4D
```

这些数字只是说明可独立调整的目标状态，不是实际策略在任意负载下保证采取的动作。三者的决策器分别是 KEDA/HPA、KEDA/HPA 和 AIBrix KPA/APA；角色级控制本身不保证已经协调共享 GPU 预算或联合优化端到端 SLO。

Dynamo 则应单独归为**协调式角色级伸缩**：

```text
P/D 负载 + 所选优化目标 + 资源约束
                  ↓
               Planner
                  ↓
        分别给出 P、D 目标副本数
```

**统一的是决策框架，不是强制维持 P:D 比例。** 具体行为仍取决于 Planner 模式；并非所有模式都使用 SLA 性能模型，`advisory` 模式也不实际执行伸缩，详见第 7.3.2 节。

**分类结论：**本文主要 P/D autoscaling 路径都允许角色级调整；明确的固定组成成组扩缩例子是 **AIBrix Replica 模式**。第 11 节讨论的“固定比例 autoscaler”主要是值得保留的比较基线，不代表 KServe、llm-d 或 Dynamo 默认采用这种策略。LWS 的 group 伸缩是工作负载执行单位，不能因“成组”二字就把它等同于固定 P:D 比例。以上是实现/示例的分类，不是性能优劣排名或运行验证结果。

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

**Planner 的作用可以理解为 P/D 的容量协调器：决定 prefill 和 decode 各需要多少副本，而不是固定两者的比例。**

- **对 prefill：**根据 prefill 排队负载调整容量；SLA 模式还结合性能模型与 TTFT（首 token 延迟）目标，缓解 prompt 处理和首 token 等待的瓶颈。
- **对 decode：**根据 decode KV cache 利用率等负载调整容量；SLA 模式还考虑 ITL（相邻 token 延迟）目标，缓解并发生成阶段的压力。
- **对两者的关系：**可只扩 prefill、只扩 decode，或分别调整两者；P/D 比例随负载变化，并受副本下限与共享 GPU 预算等约束。增加 prefill 不必然增加 decode，也不保证端到端延迟一定改善。

例如，长 prompt 导致 prefill 排队时，可能需要更多 prefill；长输出或并发生成增加时，可能需要更多 decode。具体动作由所选优化模式决定：`throughput`/`latency`/`load` 使用负载阈值，`sla` 才使用 TTFT/ITL 目标；`advisory` 模式只给建议，不实际伸缩。Planner 管容量，逐请求路由和安全 drain 仍是不同职责。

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

### 7.3 与其他项目的 P/D autoscaling：决策架构对比

**核心区别不是能否分别扩 P/D，而是谁协调两个角色、以什么目标作决策。** 本文检查的多数方案为每个角色配置独立控制回路；Dynamo 提供统一 Planner，可结合所选优化模式、性能模型和共享 GPU 预算协调容量。不能概括为“Dynamo 都在智能预测，其他项目只看 CPU”。本节限定于第 2 节版本和已检查路径，不代表各项目所有能力。

| 维度 | Dynamo Planner | 常见角色级 autoscaling 路径 |
| --- | --- | --- |
| 决策组织 | 一个 Planner 分别给出 P/D 目标副本数 | P/D 各有独立 policy / 控制回路 |
| 决策问题 | 在负载、目标延迟和资源约束下如何配置整体容量 | 本角色指标是否超标、需要多少副本 |
| 输入 | 排队负载、KV 利用率；SLA 模式进一步使用性能模型与 TTFT/ITL | 各角色的 token backlog、KV 利用率、队列长度等，不限于 CPU |
| P/D 比例 | 可由统一决策框架调整 | 随两个控制回路各自的结果变化，不一定联合优化 |
| 资源约束 | 角色副本下限、共享 GPU budget 等 | 通常分别配置 min/max；共享预算需要额外协调 |
| 执行 | 经 component scaling adapter 调整目标，不要求 HPA 再计算一次 | KEDA/HPA 或项目自有 autoscaler，落到角色工作负载 |
| 运维取舍 | SLA 路径需要性能模型、可靠指标和更多诊断 | 阈值策略通常更容易解释，但仍需校准容量、聚合方式和稳定窗口 |

**各项目的具体边界：**

- **llm-d（第 5 节）：**所检查 token-aware 示例由两套 KEDA/HPA 分别消费 prefill token backlog 和 decode KV 利用率。它已具备推理负载感知，但示例没有统一决定“有限 GPU 应优先分给 P 还是 D”的共享决策层。
- **KServe（第 4 节）：**角色级 typed scaling API 提供校验和控制器集成，所检查路径交给 KEDA/HPA 决策。存在 `scaling` 字段不等于存在联合 P/D 优化器。
- **AIBrix（第 8 节）：**Pooled 模式可用角色级 PodAutoscaler，通过 KPA/APA 决策，不能统称为原生 HPA 包装。所检查 P/D 示例仍是角色独立策略；另有 GPU optimizer，但所检查示例针对 Deployment，不能据此宣称已提供可运行的 P/D 联合预算优化配方。
- **LWS / DisaggregatedSet（第 6 节）：**主要提供工作负载、group 伸缩单位和稳定入口，解决“怎么执行伸缩”，不是独立决定“何时伸缩”的 Planner 算法。

#### 7.3.1 统一预算有什么实际影响？

假设 P/D 共享有限 GPU，prefill 排队增长，同时 decode 也接近容量上限：

```text
独立控制回路：P 判断需要扩容；D 也判断需要扩容。
             若无额外协调，两者可能同时申请资源，最终受容量与调度结果限制。

统一 Planner：在共享预算和所选目标下，分别计算 P/D 容量；
              SLA 模式还可结合性能模型判断配置对 TTFT/ITL 的影响。
```

这是架构示意，不是实测动作序列。Planner 不保证一定能解决容量不足，也不保证每次获得全局最优解；独立 autoscaler 也可以由额外协调层补上共享预算能力。

#### 7.3.2 并非所有 Planner 模式都使用性能模型优化

| v1.7.1 `optimization_target` | 主要决策方式 |
| --- | --- |
| `throughput`（默认） | 排队深度、KV cache 利用率阈值；不要求 SLA 目标或 profiling |
| `latency` | 更积极的阈值，提前扩容、减少容忍的排队 |
| `load` | 用户指定 prefill queue token / decode KV 利用率阈值 |
| `sla` | 结合性能模型，以 TTFT/ITL 为目标；支持预测式与反应式路径 |

前三种更接近角色指标驱动的 autoscaling；**`sla` 才体现性能模型与延迟目标驱动的主要差异**。`advisory` 是另一个控制开关：只输出建议，不实际改变副本数。不同模式不能混为“默认都在预测并保证 SLA”。

#### 7.3.3 对 KAITO 的启示

先把角色独立伸缩做正确：指标、单一副本写入者、上下限、稳定窗口和安全缩容；有共享 GPU 预算、联合容量分配或 TTFT/ITL 优化需求时，再评估 Planner 层。接入新决策器时须明确转交 ownership，不能与原有 autoscaler 同时写同一目标。

**`CRD field vs annotation` 是配置接口问题；`Planner vs 独立 autoscaler` 是决策架构问题。** 选择 typed `scaling` 既不等于实现了 Planner，也不妨碍未来引入统一决策层。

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

三种输入方案、CRD field 与 annotation 的取舍及当前 defaulting/controller 证据，详见[第 12 节](#12-kaito-pr-2503typed-crd-field-与-annotation-的详细取舍)。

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

**工程实现依据：**[llm-d 官方 Token-Aware Autoscaling 示例（How it works，固定提交）](https://github.com/llm-d/llm-d/blob/b47cd4652ad74b44184abc66682cd346ee5fffcf/guides/workload-autoscaling/keda-epp-token-aware/README.md#how-it-works)为 P/D 分离部署配置各自的 KEDA `ScaledObject`，使 Prefill 和 Decode 独立扩缩容。其 Prefill 信号是 EPP 的未完成预填充、未缓存输入 token 积压量 `llm_d_epp_inflight_tokens`，除以实测 `peakPrefillThroughput` 后按可容忍的积压时间扩缩；Decode 信号则是 vLLM 的 KV cache 占用率 `vllm:kv_cache_usage_perc`。这支持“按两阶段各自的工作量与容量压力调整资源”的工程方向，**不是分别按输入/输出 token 速率直接扩缩，也不是仅凭单次请求长度决定副本数**。该示例不证明上表 `2:1`、`4:1`、`1:2`、`1:4` 等候选比例最优，也不意味着输入偏重必然 `P>D`、输出偏重必然 `D>P`。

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

### 11.5 固定比例还是动态比例：区分三种策略

**补充调研日期：2026-12-17。以下引用的是论文和项目公布的实验，不是本文作者执行的新测试。**

“固定部署”“固定比例扩缩容”和“动态比例扩缩容”不是同一件事：

| 策略 | 总容量是否变化 | P:D 是否变化 | 适用定位 |
| --- | --- | --- | --- |
| 固定 P、D 副本数 | 否 | 否 | 静态性能基线 |
| 固定比例、成组扩缩容 | 是 | 否，或因整数取整近似保持 | 请求分布稳定、主要只有 RPS 变化时的简单基线 |
| P、D 分别扩缩容 | 是 | 可以变化，但不要求每次变化 | ISL/OSL 分布、缓存命中率或阶段瓶颈变化时更灵活 |

建议把 `P(t)`、`D(t)` 作为两个受约束的整数控制变量，P:D 是两者的结果，而不是所有负载下必须保持的常量。固定比例仍可作为特定模型、硬件、请求分布及 SLO 下经过 profiling 的合理基线；**动态比例并不保证在所有场景下更优**，启动延迟、模型重载、缓存损失和控制振荡可能抵消收益。

“分别伸缩”也不等于互不协调：必须同时考虑共享 GPU 预算、Ready 容量、KV transfer、在途请求与安全缩容。实现上不必一开始就增加复杂的最优比例求解器；角色级负载信号即可使比例随需求变化，性能模型优化可作为后续阶段。

### 11.6 Dynamo：公开的固定配置与动态 Planner 对照测试

**来源：**[Dynamo v1.7.1 SLA Planner Load Test（固定提交）](https://github.com/ai-dynamo/dynamo/blob/c3420db28514c60335e7bb1dc514f084bf2c51c3/components/src/dynamo/planner/tests/manual/README.md#instructions-for-end-to-end-perf-tests)。该 README 同时提供部署 YAML、负载生成和 AIPerf 命令。

#### 11.6.1 性能测试配置与项目公布的结果

模型为 `nvidia/Llama-3.1-8B-Instruct-FP8`，硬件为 H200；对照包括：

| 配置 | 原文定位 |
| --- | --- |
| 固定 `3P1D`，各角色 TP1，共 4 GPU | Inefficient P/D ratio |
| 固定 `2P2D`，各角色 TP1，共 4 GPU | Best static deployment，限该测试场景 |
| 固定 `1P1D`，各角色 TP2，共 4 GPU | Inefficient parallelization mapping |
| SLA Planner | 运行时调整 P、D 副本数，总 GPU 使用量可以变化 |

文档中的负载生成命令设置 ISL/OSL 为 `3000/300` tokens，请求速率在 `5–45 requests/s` 间周期变化，周期 `600s`，总时长 `1800s`。AIPerf goodput 门槛为 TTFT `200ms`、ITL `10ms`。

**项目公布：相对该场景的最佳静态部署 `2P2D`，Planner 的 goodput 提高 52%，goodput/GPU 提高 29%。** 原文结果表对应行：

> Best static deployment | 52% | 29%

这里 goodput 指满足指定延迟要求的有效吞吐，不是只统计完成请求数的总吞吐；`goodput/GPU` 沿用项目指标名称，不据此推导云账单节省比例。

**证据边界：**该对比同时包含总容量伸缩和角色容量分配的变化；ISL/OSL 固定，主要变化的是 RPS。它支持“动态容量管理可以优于固定部署”，但**不是固定比例成组 autoscaler 与动态比例 autoscaler 的隔离对照**，不能把 52%/29% 全部归因于 P:D 比例变化，也不能把 `2P2D` 当作其他模型或负载的通用最佳比例。

#### 11.6.2 单独验证比例变化的 E2E 测试

同一文档的 [Scaling Tests](https://github.com/ai-dynamo/dynamo/blob/c3420db28514c60335e7bb1dc514f084bf2c51c3/components/src/dynamo/planner/tests/manual/README.md#scaling-tests) 另外定义了一个 Prefill 瓶颈场景：

```text
硬件：H200；ISL/OSL：4000/150 tokens
阶段 1：8 requests/s，90s，保持 1P1D
阶段 2：18 requests/s，120s，验证扩到 2P1D
阶段之间设有 30s transition delay
```

这是“仅扩 Prefill，而不同比例扩 Decode”的功能性 E2E 测试场景，不是动态比例收益的性能对照结果。不要将其参数与上一节的性能实验混用。

**可靠性限制：**该版本 README 还注明，Planner 缩容时部分请求可能报错并导致 AIPerf 卡住；不能只引用性能收益而省略缩容可靠性问题。以上均为项目公开资料，本文未在自己的集群复现或验证当前版本是否仍存在该问题。

### 11.7 Splitwise：工作负载改变后的弹性 P/D 资源调配

**来源：**[Splitwise: Efficient Generative LLM Inference Using Phase Splitting](https://arxiv.org/abs/2311.18677)（ISCA 2024）；以下具体机制及数字引用 [arXiv v1 正文 §IV、§V-A、§V-E / Figure 19](https://arxiv.org/html/2311.18677v1)，避免混用论文版本。

Splitwise 除了 Prompt/Prefill pool 和 Token/Decode pool，还维护可以承担两种阶段任务的 mixed pool。原文说明该池：

> “grows and shrinks dynamically ... based on the request rates and distributions of input and output tokens.”

即调整依据不仅包括 RPS，也包括输入和输出长度分布。§V-E / Figure 19 将**对话负载放到为代码负载优化的集群上**，测试配置与工作负载不匹配时的表现：

- 同构的 Splitwise-AA、Splitwise-HH，通过 mixed-pool 调度适应新负载；论文报告未出现吞吐或延迟影响。
- 使用异构硬件或不同功率配置的 Splitwise-HA、Splitwise-HHcap，相比为对话负载专门优化的配置，出现约 **7% 吞吐下降**。

这支持“特定 workload 下选好的资源配比不一定适用于另一个 workload，弹性角色调配可缓解不匹配”，但不是“动态 Kubernetes autoscaler 普遍优于固定比例”的直接证明。

**实验与执行边界：**论文有 DGX-A100/H100 实机测量，但上述集群级设计评估使用实机性能数据驱动的离散事件仿真，不能写成大规模 Kubernetes 在线扩缩容实测。Mixed pool 主要是已加载模型的资源之间进行任务调配，不等同于启动新 Pod/节点；正式重新分配机器角色可能涉及不同 TP/PP 配置下的模型重载，论文举例可能需要约 5 分钟，因此这类操作较少执行。不能把 mixed-pool 切换的低延迟推广成 GPU 扩容没有冷启动成本。

### 11.8 DistServe：按工作负载和 SLO 选择两阶段配置

**来源：**[DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving（OSDI 2024）](https://www.usenix.org/conference/osdi24/presentation/zhong-yinmin)；机制和实验可参阅 [arXiv v1 正文 §4、§6](https://arxiv.org/html/2401.09670v1)。

DistServe 根据请求负载、TTFT/TPOT SLO 和网络条件，分别配置 Prefill/Decode 的资源与模型并行方式，以优化每 GPU 的 goodput；实验覆盖 chatbot、code completion、summarization 等场景。

它适合支持第 11.1–11.3 节的“按给定模型、硬件、负载与 SLO 做 profiling 和配置搜索”，**不能把相对 colocated serving 的收益解释成动态比例相对固定比例 autoscaling 的收益**。离线选配比、在线请求调度和在线扩缩容是三个不同层次。

### 11.9 建议的公平对照测试：隔离动态比例的收益

以下是建议用于 KAITO 的实验设计，**不是已经执行或验证的结果**：

| 组别 | 策略 | 回答的问题 |
| --- | --- | --- |
| A | 固定 P、D 副本数 | 静态部署基线 |
| B | 固定 P:D 比例，但总容量可扩缩 | 普通成组 autoscaling 有多少收益？ |
| C | P、D 分别扩缩，允许比例变化 | 动态配比相对 B 是否有额外收益？ |

**B 对 C 才最直接回答“固定比例还是动态比例”。** 对 B 应先在明确的校准负载上选择合理比例，再用独立测试 trace 评估；不要故意选择失衡比例，也不要使用测试未来信息替某个方案选最优配置。各组保持相同模型、精度、各角色硬件/TP 配置、路由、SLO 与最大 GPU 预算，并记录实际 GPU 使用量随时间的变化；B/C 的观测窗口、启动条件、伸缩速率限制和缩容稳定窗口应尽量一致。

建议至少覆盖：

1. **RPS 不变，ISL/OSL 分布切换：**从长输入短输出切换到短输入长输出，观察容量是否从 P 向 D 调整。这最直接暴露固定比例对 workload mix 的适应问题。
2. **ISL/OSL 分布不变，RPS 阶梯或周期变化：**区分总容量伸缩与比例变化的收益。
3. **Prefix-cache 命中率变化：**在路由和缓存条件可解释的情况下，验证原始输入长度与实际 Prefill 计算量的差异。
4. **缩容时仍有长输出请求：**验证 drain、在途请求完成、错误率及 KV 状态处理，不只验证副本数下降。

记录 TTFT/ITL 的 P95/P99、SLO 达标率、goodput、**每 GPU-hour 完成的 SLO 合格请求数**、错误/拒绝率、扩容至 Ready 的耗时、伸缩次数与振荡。每个场景应重复运行并报告离散程度，不能仅以一次峰值或平均吞吐作结论。还可补充一个**固定总 GPU 数、只改变 P/D 分配**的实验，以进一步隔离角色资源分配的影响；如果 P/D 每副本 GPU 数不同，要按实际资源占用约束，而不是固定 `P + D`。

**综合结论：**固定比例适合稳定负载下经过 profiling 的简单基线，动态比例适合负载组成和阶段瓶颈会变化的场景。现有论文与开源测试支持“不锁死比例、允许角色容量独立调整”的设计方向，但不提供跨模型、硬件和负载通用的收益保证；应以 B/C 对照和安全缩容测试决定是否值得引入更复杂的控制逻辑。

### 11.10 策略选择：按角色计算需求，协调执行，而非两个盲目的 HPA

**补充分析日期：2026-12-17。** 以下为结合第 11.6–11.9 节证据的工程建议，不是新增实测结果。

| 策略 | 适用情况 | 主要风险或代价 |
| --- | --- | --- |
| 固定 P:D 比例，成组扩缩 | 输入/输出长度分布、缓存命中率稳定，主要只有 RPS 变化；比例已按模型、硬件和 SLO 校准 | 只缺 P 时仍扩 D，反之亦然，可能浪费 GPU；比例越复杂，整数副本的扩缩步长也可能越大 |
| 各 role 根据自己的指标扩缩，完全不协调 | 可作为最小功能原型，但不宜把角色独立误当作端到端安全保证 | 可能错误归因、争用共享容量或反复伸缩；上游扩容可能把压力转移到下游 |
| **角色级需求 + 协调逻辑** | workload mix、缓存或阶段瓶颈会变化，希望兼顾 SLO、资源效率与可靠性 | 需要额外状态与控制约束；不必一开始就引入预测模型或全局最优化求解器 |

P/D 负载不会总是同比例变化：

- **长输入、短输出请求增加：**Prefill 计算需求可能增大，主要需要加 P，而非机械地同步加 D。
- **短输入、长输出请求增加：**Decode 服务时间和活跃序列占用可能增加，主要需要加 D。
- **Prefix-cache 命中率提高：**在其他条件相同的情况下，P 的实际计算需求可能下降，D 的生成需求却不同比例下降；缓存命中也不意味着 Prefill 成本归零。

因此，应把 `P(t)`、`D(t)` 的容量作为控制变量，**比例是需求和约束共同作用的结果**。这些例子用于说明机制，不给出未经 profiling 的固定阈值或最优比例。负载稳定时，经过校准的固定比例方案可能已经足够，甚至因控制更简单而更稳。

### 11.11 角色指标：容量信号用于决策，延迟指标用于校验和归因

下面是候选观测信号，不是要求 Phase 1 同时支持所有指标，也不是可以直接部署的统一策略：

| Role | 候选容量信号 | 校验与诊断信号 | 使用注意事项 |
| --- | --- | --- | --- |
| Prefill | 排队的 Prefill 工作量、排队时间；优先体现实际未缓存计算需求 | TTFT、Prefill 执行时间 | 相同请求数可能对应完全不同的 token 工作量；未缓存 token 数也只是成本代理，需要按模型、长度分布和缓存状态校准 |
| Decode | 活跃序列数、KV cache 压力，结合模型 profiling 判断容量 | ITL/TPOT、Decode 排队或接纳等待 | 单独的序列数或 KV 占用并不等于剩余吞吐；需结合上下文长度、batching 与引擎指标语义 |

信号选择可参考第 11.4 节固定版本的 llm-d token-aware 指南和 Dynamo Planner 文档，但表中的组合是本文建议，**不表示所有项目已提供全部指标或自动实现上述归因**。

**不要把两个角色都简化成同一个 GPU utilization 阈值。** Prefill 与 Decode 的计算、内存带宽和容量瓶颈不同，同样的利用率不代表同样的剩余服务容量；GPU utilization 更适合作为辅助诊断信息，而非唯一通用触发器。

**也不要把 TTFT 升高直接等同于必须扩 P。** 首 token 变慢还可能来自 KV transfer、网络、Decode 接纳能力或启动中的容量未就绪。ITL/TPOT 也应按引擎和压测工具的定义解释，不能把平均 TPOT 与逐 token 间隔尾延迟混为一谈。扩容决策应先核对瓶颈与指标覆盖，避免扩非瓶颈角色。

协调约束至少应覆盖：

1. **容量状态：**区分 desired、启动中和 Ready 容量，避免把尚未就绪的副本算成可服务容量，也避免忽略在途扩容而重复加副本。
2. **上下游关系：**观察 Decode 接纳能力和 KV transfer/backpressure，避免仅扩 P 后把请求更快地堆到 D。
3. **控制稳定性：**角色上下限、指标新鲜度和覆盖率、稳定窗口、扩缩速率限制；不能因短时低利用率或缺失指标误缩容。
4. **安全缩容：**先停止给目标副本分配新请求，完成在途推理及 KV transfer，再释放资源；无法确认安全 drain 时阻止缩容。
5. **资源仲裁与 ownership：**若存在共享 GPU 预算，应明确优先级和仲裁方式；始终保持每个 scale target 只有一个有效副本写入者。P/D 每副本 GPU 数不同时，不能用 `P + D` 代替实际 GPU 用量。

### 11.12 对 KAITO 的实施结论与验证门槛

建议分阶段实施，**以下为本文建议，不是在宣称 KAITO 已实现统一 Planner，也不扩展第 12 节输入适配器的范围**：

- **Phase 1：把角色级扩缩做正确。** 每个 role 使用受支持的单一指标策略和独立 bounds，落实指标有效性、单一副本写入者、稳定窗口和安全缩容；不锁死 P:D。第 11.11 节列出的是候选观测集合，不要求新增用户可配置多指标 API。运行时缺少必要安全能力时，应阻止相关缩容，而不是靠输入格式掩盖问题。
- **Phase 2：按需要增强统一协调。** 结合内部 workload/readiness 信号识别阶段瓶颈；确有共享 GPU 预算、联合容量分配或端到端 SLO 优化需求时，再评估统一 Planner。新决策器必须与现有 HPA/Scaler 明确交接 ownership，不能同时写同一目标。
- **保留固定比例 autoscaler 作为对照。** 不应只对比动态方案和固定副本部署。按第 11.9 节做 B/C 对照，在相同硬件、预算与启动条件下，优先测试“RPS 不变，长输入短输出切换为短输入长输出”，再覆盖 RPS、缓存和安全缩容变化。

上线判断应同时看 **P95/P99 TTFT/ITL、SLO 达标率、每 GPU-hour 的 SLO 合格请求数、错误率、扩容至 Ready 时间与伸缩振荡**，而不是只看平均吞吐或最终副本数。

**证据结论：**Dynamo 的 goodput +52% / goodput/GPU +29% 是相对静态部署的项目公布结果，不能归因成动态比例相对固定比例 autoscaling 的独立收益；Splitwise 支持适应 workload 变化的角色资源调配，但相关集群结果来自仿真；DistServe 支持按负载与 SLO 分别配置两阶段，而非这两种 autoscaler 的直接对照。本文核对的资料支持“角色级需求 + 协调”的设计方向，但不足以给出跨模型、硬件和负载的通用收益保证。本文未复现这些实验，也未新增 GPU 测试。

## 12. KAITO PR #2503：Typed CRD Field 与 Annotation 的详细取舍

### 12.1 调研范围与结论

**补充日期：2026-12-16。** 本节检查 [KAITO PR #2503](https://github.com/kaito-project/kaito/pull/2503) 的 head `ff847a914529b0a1a37c5b2667df1abb1d0a648c`、该版本的 MRI API/defaulting/controller 和提案讨论。**该 PR 当前只新增 proposal，尚未实现所提议的 autoscaling 配置入口。** 以下区分已检查的代码事实、提案要求和工程建议；没有部署、执行扩缩容测试或修改 KAITO 代码。

**建议：对用户暴露 typed `spec.roles[].scaling`，内部继续转换为现有 child InferenceSet annotations，即 Option #3。** 这是用户配置接口与执行接口分层，不是重写 autoscaler，也不要求 KEDA 直接读取 MRI typed fields。

### 12.2 三种方案的真正区别

| 方案 | MRI 用户配置位置 | 需要修改 MRI CRD 吗？ | 核心特征 |
| --- | --- | --- | --- |
| **Option #1** | 顶层 `metadata.annotations`；gate + 按角色索引的 序列化 YAML role map | 不新增 policy spec 字段；共同的 defaulting/admission/兼容性工作仍不能跳过 | 入口轻量，但策略藏在字符串中，且与 role spec 分离 |
| **Option #2** | `spec.roles[].annotations` | **需要**，新增 role 字段 | 策略靠近 role，但 bounds/metrics 仍采用 annotation 字符串协议 |
| **Option #3** | Typed `spec.roles[].scaling` | **需要**，新增结构化 API | 角色级、类型明确；存在合法 policy 即表示启用 |

**Option #2 不是“不改 CRD”的 annotation 方案**；它同样需要更新 API types、CRD 和生成代码，只是新增的是字符串 map，而不是 typed scaling policy。

所有方案的执行链一致：

```text
MRI 上选定的唯一 policy 输入
  → MRI controller 校验、按 role 规范化
  → child InferenceSet.metadata.annotations 中的 scaledobject.kaito.sh/*
  → 现有 kaito scaler → ScaledObject → HPA
  → child InferenceSet /scale → Workspaces
```

Option #1 不能把父 gate 或完整 role map 原样广播给所有 children；必须只为列出的角色生成各自的启用标记、bounds 和 metrics。Option #3 也只生成现有 child annotations：**不新增 InferenceSet typed scaling 字段，不增加新的 scaler policy reader，不要求修改上游 KEDA API/controller。**

### 12.3 Typed Field 与顶层 Annotation 的优劣

| 维度 | Typed CRD field：Option #3 | 顶层 annotations：Option #1 |
| --- | --- | --- |
| 用户体验 | 标准结构化 YAML，字段和数值类型明确，policy 与 role 相邻 | annotation 字符串中嵌套 YAML 策略，bounds 使用字符串，容易出现 key 拼写和嵌套缩进错误 |
| 发现性 | OpenAPI schema、`kubectl explain`、IDE 补全可描述字段 | 自定义 annotation value 的结构主要依赖外部文档 |
| 校验 | 可组合 schema、CEL、webhook，尽早拒绝不完整 policy、越界参数和互斥字段 | 也能严格校验，但 序列化策略 value 通常需要 admission/controller 自定义解析；不会因为放入 metadata 就自动获得业务校验 |
| 更新检测 | spec 修改推进 generation，适合标准 reconcile 与 observedGeneration 模式 | annotation-only 修改通常不推进 generation，需要显式覆盖相应事件与策略收敛确认 |
| GitOps / diff | 结构化字段通常更易读、审查和比较 | 序列化 YAML role map 的局部修改仍是替换一个字符串；文本 diff 能看变化，但 Kubernetes 不理解内部字段 |
| Server-Side Apply | 可实现字段级管理，但细粒度取决于结构化 schema、map/list 定义 | 不同 annotation key 可以分别管理；同一 role-map key 内没有字段级 ownership |
| 初期开发与发布 | 需要更新 types、CRD、代码生成、admission、controller 和文档 | 输入入口更轻；仍需实现 parser、validation、watch、projection 和 ownership |
| 长期兼容性 | 正式 API 契约更明确，但需要版本演进、弃用和迁移设计 | 初期灵活；一旦公开并被使用，key、序列化结构和含义同样成为兼容性契约 |
| 现有 scaler 复用 | 增加 typed → annotation 的确定性转换层 | 更接近现有表示，但角色映射和 child 投射仍不可省略 |
| 性能与运行安全 | 字段形式本身不提升扩缩容性能，也不自动提供安全 drain | 同样如此；主要区别是配置可靠性、可维护性和发布成本 |

**不能过度推导的几点：**

- Annotations 不是“无法校验”，而是其字符串内部缺乏原生 typed schema 的便利；typed API 也不是仅声明 struct 就完成所有校验。
- Typed fields 不自动提供精细 SSA ownership。所检查 MRI 的 `roles` 类型没有声明按 `type` 分组的 list-map 标记；不能直接承诺不同 manager 已可无冲突地分别拥有两个角色。若需要此能力，应另行评估 schema 与迁移兼容性。
- 两种配置形式均**不自动获得字段级 RBAC 隔离**。允许 update/patch MRI 的权限通常不能简单按 `scaling` 与其他字段划分；有此需求应增加 admission/policy 控制。
- 不能把“annotation 不新增 spec policy 字段”说成“不需要升级 controller/admission”或“旧版一定能正确执行新策略”。

### 12.4 为什么本场景更适合 typed scaling？

**A. 策略属于核心期望状态。** 它决定每个角色的 Workspace 数量、GPU 容量上限及相关成本、指标阈值和副本控制权，不只是附加标签。让 policy 与 role 同处 spec，语义比顶层序列化 role map 更直接。

下面是 **Option #3 的拟议结构摘录，不是当前可直接部署的完整 manifest**；其他必需角色和工作负载字段已省略，阈值只是提案例子：

```yaml
spec:
  roles:
    - type: prefill
      scaling:
        minReplicas: 1
        maxReplicas: 8
        metric:
          type: Gauge
          name: vllm:num_requests_waiting
          scaleUpThreshold: 8
          scaleDownThreshold: 1
      # 自动扩缩容时省略 replicas
```

存在合法 `scaling` 即表示启用，不另加 `enabled`，可减少“enabled=false 却有完整 policy”或“enabled=true 却没有 policy”的歧义状态。但仍需拒绝空对象、不完整 policy、非法类型和 bounds。

**B. `replicas` 与 `scaling` 更容易互斥。** 同一 role 应选择固定 `replicas`，或选择自动伸缩 `scaling`；不能把两者同时出现解释为“一个是初始值”，也不能静默忽略其中之一。Typed policy 与 `replicas` 位于同一对象，便于校验。Option #1 也能实现，但要关联 metadata 中解析出的 role 与 spec 中的副本配置。

**C. 策略更新与状态确认更自然。** 例如只把 prefill 上阈值从 8 改到 12：typed field 修改推进 generation；顶层 annotation 修改通常只推进 resourceVersion。若实现使用 generation-only predicate，后者可能被过滤；仅用 `status.observedGeneration` 也不足以确认最新 annotation policy 已投射。Option #1 必须检测相关 annotation 变化，并用适当的状态/策略版本机制确认收敛。**这里是设计与测试要求，不是在断言所检查 controller 已存在 generation-filter bug。** Option #2 的 annotations 位于 spec，因此具备 generation 更新优势，但仍保留字符串格式的弱点。

### 12.5 两种形式都必须解决的代码与运行时问题

#### 12.5.1 省略 replicas 不等于控制权已交给 HPA

当前 `MultiRoleInference.SetDefaults` 会把 nil 填为 1：

```go
if m.Spec.Roles[i].Replicas == nil {
    one := int32(1)
    m.Spec.Roles[i].Replicas = &one
}
```

MRI controller 则在 role replicas 非 nil 时写入 child：

```go
if role.Replicas != nil {
    desired.Spec.Replicas = role.Replicas
}
```

因此，**若 admission 调用该 defaulting 路径，仅在用户 YAML 省略 replicas，仍可能持久化成 1，使父 controller 与 HPA 争写副本数。** 这是基于源码的风险分析，本文未通过集群实验复现。所检查 base CRD 的 role replicas schema 本身未设置 `default: 1`；不要把具体问题误写成该 schema 当前已存在无条件默认值。实际升级仍需一起核对 base/Helm schema 和 admission。

不论选择哪个输入方案，都需要 policy/ownership-aware defaulting：

- 新的普通固定副本角色保留兼容的默认值。
- 管理式 autoscaling 或已识别的 external ownership 下，省略的 replicas 必须在 API 持久化后仍保持 nil。
- 开启自动伸缩时先释放固定副本写入；关闭时先协调旧 autoscaler/HPA 退出，再以明确目标副本数接管，不能因 policy 被删就注入默认一副本。
- 不接管手动创建的 autoscaler；冲突应拒绝或报告，不静默选择“谁最后写谁生效”。

#### 12.5.2 必须投射到 child metadata，而不是 workload template

提案指定的 scaler 输入是 **`child InferenceSet.metadata.annotations`**。当前 MRI controller 另有把父 annotations 复制到 `desired.Spec.Template.Annotations` 的通用路径；代码说明 InferenceSet controller 会继续将其复制到 Workspace。

**这条模板传播路径不等于 autoscaling 策略投射。** 不能直接把 parent role map/gate 扔进模板、传播到 Workspace/Pod，再声称 scaler 已正确配置。应按 role 校验、生成 child metadata 中支持的 keys，更新和删除时保持角色隔离，并保留无关 metadata。

#### 12.5.3 Child annotation 不等于现有 scaler 已支持 MRI child

提案明确把“当前文档记录的 MRI-child exclusion”列为集成前提。必须核实选定 scaler 版本是否会 watch/reconcile 这些 children，并在不破坏 standalone InferenceSet 行为的情况下接通。本文未独立跑通这条链，不能宣称 annotations 一写入就能自动伸缩。

#### 12.5.4 输入格式不会替代指标和安全缩容能力

无论选 typed field 还是 annotation，都必须检查：

- 指标新鲜度、Workspace 覆盖率和 readiness；缺失/无效指标不能导致误缩容。
- 稳定窗口、扩缩容速率、bounds 与既有 Gauge/Histogram 聚合语义。
- 删除 Workspace 前停止新分配，确认在途请求与 KV transfer 完成，再复核是否仍需缩容；无法确认 drain 时保持运行。
- 现有运行时如果缺少必要安全能力，应阻止 downscale 并单独追踪，而不是扩大 MRI 输入适配器范围、顺便发明新算法。

### 12.6 Option #2 的定位：折中方案，但不是默认首选

`spec.roles[].annotations` 的优点是 role-local、spec 更新推进 generation、易于复用现有 keys；如果 KAITO 明确需要通用的角色级 metadata 扩展接口，它有独立价值。

但若唯一需求是暴露 autoscaling，它**已经承担 CRD/API 演进成本，却仍保留字符串 bounds、序列化 YAML metric 和自定义解析**，没有获得完整 typed policy 的发现性与结构化校验收益。通用 annotation 透传也需要明确支持范围与 ownership，不能默认为任意 key 都安全。

因此，不建议仅为了回避设计 `scaling` 就新增一个不加约束的 annotations map。

### 12.7 推荐实施边界与验证清单

**长期正式入口：Option #3；短期实验且明确暂不承诺 spec policy API 时，才优先考虑 Option #1。** 两者都必须实现完整校验和控制权处理；annotation 不是省略这些工作的捷径。

Option #3 的建议边界：

1. **只有一个 MRI policy 来源。** 选定 typed policy 后拒绝竞争的 MRI annotation policy，不实现两套入口的优先级；standalone InferenceSet 的旧 annotation API 继续保留。
2. **小范围 typed 语义。** 完整 bounds、一个受支持的 metric，`scaling` 与显式 replicas 互斥。按提案校验 `1 <= minReplicas <= maxReplicas`、有限非负阈值且 down < up；不承诺 scale-to-zero。
3. **确定性转换。** Typed `Gauge`/`Histogram` 转为既有 `gauge`/`histogram`；数值转为已有 annotation 需要的表示；`metricCacheWindow` 转为 `metriccachewindow`。Histogram 窗口若提供，须为正整数秒；Gauge 拒绝窗口；省略窗口时保留现有 scaler 默认行为。
4. **不增加第二套决策语义。** 不在本适配器中引入多指标、percentile、聚合覆盖或共享预算 Planner；不新增 InferenceSet typed field、MRI `/scale` 或 KEDA API。
5. **升级与回滚有序。** 配套升级 MRI CRD/admission/controller，再启用新字段。降级前，在兼容 controller 仍运行时先释放 autoscaler/external ownership 并持久化明确固定副本；不能把 external ownership 当作对旧默认值行为安全的降级终点。
6. **状态可诊断。** 按角色报告 ownership、policy convergence、scaling readiness 和 blocked drain；输入无效时不能部分应用或隐式关闭 autoscaling。

建议测试至少覆盖：

- Base/Helm 安装下 API-server 持久化后的 nil/default 行为，固定角色兼容性与已识别外部 ownership。
- `replicas + scaling`、空 policy、非法角色/bounds/metric/window 等拒绝路径；完整策略验证成功后才投射。
- 只修改一个 role 时另一个 role 不受影响；policy 更新/移除、无关 metadata 保留、annotation-only 事件路径（若选 Option #1）。
- Typed 输入与等价的现有 InferenceSet annotations 产生相同下游策略，包括类型大小写、数值转换和窗口省略/defaulting。
- 固定/自动/外部管理间的单一副本写入者交接，不抢占手动 autoscaler。
- MRI child scaler 集成与 standalone InferenceSet 回归；指标不完整和 drain 不可确认时不误缩容。

**最终判断：typed CRD field 更适合稳定的用户接口；annotation 适合继续作为与现有 scaler 兼容的内部接口。采用这两层并不矛盾，也不要求重写现有 autoscaling。**

### 12.8 固定版本依据

- [PR #2503 提案：选项、共同要求、实现边界](https://github.com/kaito-project/kaito/blob/ff847a914529b0a1a37c5b2667df1abb1d0a648c/docs/proposals/20261103-role-aware-pd-autoscaling.md)
- [MRI API：roles、replicas 类型与 nil 注释](https://github.com/kaito-project/kaito/blob/ff847a914529b0a1a37c5b2667df1abb1d0a648c/api/v1alpha1/multiroleinference_types.go)
- [MRI SetDefaults：nil replicas 填为 1](https://github.com/kaito-project/kaito/blob/ff847a914529b0a1a37c5b2667df1abb1d0a648c/api/v1alpha1/multiroleinference_default.go)
- [MRI controller：非 nil replicas 写入与模板 annotations 传播](https://github.com/kaito-project/kaito/blob/ff847a914529b0a1a37c5b2667df1abb1d0a648c/internal/controller/multiroleinference/controller.go#L433-L477)
- [Base MRI CRD：与 defaulting/admission 区分核对](https://github.com/kaito-project/kaito/blob/ff847a914529b0a1a37c5b2667df1abb1d0a648c/config/crd/bases/kaito.sh_multiroleinferences.yaml)

上述结论限定于记录的版本。前文其他项目的 typed API、独立策略资源与 Planner 说明的是多种设计选择，并不构成“所有 OSS 项目必须使用同一种 API 布局”的证据。

## 13. KAITO PR #2503：Coordinated 模式与实现路径

### 13.1 范围与核心结论

**补充日期：2026-12-18。** 本节基于 [PR #2503](https://github.com/kaito-project/kaito/pull/2503) 的固定 head [`0201c89701bedd811ad6c06513d68598d723a66c`](https://github.com/andyzhangx/kaito/blob/0201c89701bedd811ad6c06513d68598d723a66c/docs/proposals/20261103-role-aware-pd-autoscaling.md#phase-2-coordinated-scaling)，补充第 11.10–11.12 节的协调式角色扩缩容建议。第 12 节保留其原有版本依据，本节不将两个版本混为同一代码快照。

**该 PR 在本次检查时仍是仅修改文档的设计提案；Coordinated 是 Phase 2 follow-up，不是已经实现或发布的功能。** 以下架构、约束和安全要求来自提案；第 13.8 节的开发拆分属于实施建议。具体副本计算公式、步长、时间参数和 status 字段仍需设计与测试。本文没有部署 controller、执行 GPU/扩缩容测试或修改 KAITO 运行时代码。

**Coordinated 的核心：P/D 仍然可以分别扩缩容，但由一个 coordinator 联合决定两边的目标副本数，再由唯一的 scaling executor 执行。** 它不是固定 P:D 比例，也不是让两个 HPA 各自运行后再由第三个控制器修正副本数。

```text
Independent：两套角色级控制环
  Prefill 指标 → Prefill HPA → P replicas
  Decode  指标 → Decode  HPA → D replicas

Coordinated：同一套角色策略 + 跨角色决策层 + 唯一执行器
  P/D 指标与运行状态 → coordinator → (targetP, targetD)
                                  → scaling executor → 两个 child /scale
```

一个 replica 是一个 **Workspace**，可能跨多个 GPU/节点；不能直接按单 Pod 或单 GPU 解释。

### 13.2 为什么要协调，而不是只运行两个独立 HPA？

P/D 是有上下游依赖的推理链：`请求 → Prefill → KV transfer → Decode → 输出 token`。某个角色的指标变差，并不总能通过增加该角色解决：

- Prefill 排队可能来自自身算力不足，也可能来自 Decode 接收能力不足、路由、admission 或 KV transfer 的影响；TTFT/queue time 单独不能完成瓶颈归因。
- 上次新增的 Workspace 可能仍在启动；若只看持续高负载，每次轮询继续增加 desired，会重复申请尚未生效的容量。
- 两边同时看到短暂低负载并一起缩容，可能使整条链的容量下降过快。

Coordinated 在每个 role 的本地建议之上，加入跨角色约束、等待和执行顺序。

| 对比项 | Independent | Coordinated |
| --- | --- | --- |
| 决策范围 | 每个 role 独立决策 | 同时观察 P/D 候选和运行状态 |
| 用户策略 | 各自的 `roles[].scaling` | 复用相同的 role 策略，不另造顶层策略 |
| 副本写入者 | 各自的 HPA | 对两个 child 负责的唯一 executor |
| 跨角色处理 | 没有统一的成对决策路径 | 结合 readiness、Pending、有效的反压信号及在途操作约束候选 |
| P:D 比例 | 不固定 | **同样不固定**，不要求成对等比例扩容 |

例如 `(P=2,D=4) → (3,4)` 是合法决策，不必变成 `(3,6)`。这是状态处理示例，不是推荐比例、默认扩容步长或性能测试结果。

### 13.3 用户配置：只增加模式选择，复用角色策略

下面是**提案中的结构片段，不是当前可直接部署的完整 manifest**；其他工作负载必需字段省略，阈值仅为示意，不是推荐默认值：

```yaml
spec:
  scaling:
    mode: Coordinated
  roles:
  - type: prefill
    scaling:
      minReplicas: 1
      maxReplicas: 8
      metric:
        name: vllm:num_requests_waiting
        type: Gauge
        scaleUpThreshold: 8
        scaleDownThreshold: 1
  - type: decode
    scaling:
      minReplicas: 2
      maxReplicas: 16
      metric:
        name: vllm:num_requests_running
        type: Gauge
        scaleUpThreshold: 24
        scaleDownThreshold: 4
```

配置约束：

- 顶层 `spec.scaling` 只选择 `Independent | Coordinated`；bounds、metric、threshold 和 window 仍全部来自 `roles[].scaling`，不增加第二套配置来源或优先级。
- 初版要求恰好支持的 Prefill/Decode pair，两个角色都具有完整合法 policy，且都省略 `replicas`；不能一边 Coordinated，另一边固定副本或独立 HPA。
- 两种模式均要求 autoscaled role 的 `replicas` 在 admission/defaulting 和持久化后仍为 nil；MRI workload reconciler 不得覆盖自动伸缩目标。
- mode 省略或为 `Independent` 时保持 Phase 1 行为。mode 本身不会给没有 policy 的 role 开启自动伸缩；仅删除 mode 也不等于关闭 role autoscaling。
- bounds 必须满足 `1 <= minReplicas <= maxReplicas`；每个 role 一个受支持的 Gauge/Histogram metric，有限非负阈值且 down < up。Histogram window 若提供，必须是正整数秒；Gauge 拒绝 window。
- 不完整 P/D policy、显式 replicas、竞争的 MRI annotation policy 或外部副本写入者应在可检测时拒绝 admission，否则阻塞激活并报告冲突，不能静默回退或抢占。

### 13.4 实现分层：采集、快照、决策与执行

```text
MRI role policies + P/D child identities
  → 共享只读 collection / cache / aggregation
  → 校验后的 P/D snapshot + readiness / Pending / 在途操作
  → coordinator：本地候选 → 协调后的 (targetP, targetD) plan
  → scaling executor：ownership / bounds / readiness / drain 检查
  → P、D child InferenceSet /scale
  → Workspaces
```

**A. 复用采集聚合，不复用两个活跃 HPA。** 现有 `keda-kaito-scaler` 的 `pkg/metricsource`、`MetricCache`、`pkg/aggregator` 是可复用基础，但不是已经稳定的跨控制器 API。可抽取为有版本定义的只读共享接口，或定义独立只读 collector 服务的 snapshot contract。需要解除采集生命周期和发现机制对 ScaledObject 存在性的依赖：Coordinated 激活后，相应 managed ScaledObject/HPA 不存在时仍必须持续采集。

仅有 KEDA `GetMetrics` 返回值不足以表达完整协调快照，不能为了拿指标而保留仍可写副本数的 HPA。Independent 路径继续使用既有 child annotation → ScaledObject/KEDA/HPA；Coordinated 使用 parent role policy 与绑定的 child identity 进行只读采集，不增加 InferenceSet policy schema 或上游 KEDA API。

**B. 保持指标含义，不暗中替换用户策略。** Gauge 保留现有聚合方式；Histogram 使用有效窗口内的 **`Δsum / Δcount`**，不是 P95/P99。省略 `metricCacheWindow` 时保留现有默认行为，提案记录当前为 300 秒。必须显式处理 counter reset、无观测、贡献者缺失及不完整窗口。

**C. 快照不仅是两个数。** 应绑定 MRI UID/generation、两个 child UID、metric policy revision 和观测时间，并包含窗口起止、成功/预期 Workspace 覆盖率、desired/Ready/Pending 和在途 action 标识。限制新鲜度与 P/D 采样时间差；策略或数据源变化时丢弃不兼容缓存，重新积累有效窗口，重启后不能把不完整窗口解释成低负载。

初版遵循 **all-or-hold**：任一角色所需快照无效、过期或不完整，不生成新的 scaling plan。缺失值是 unknown，不是零。已经开始的 drain 必须由其执行状态机完成或安全中止，不能因为暂停新决策而遗忘。额外的反压/归因信号也必须明确来源和有效性，不能伪造缺失信号。

### 13.5 coordinator 如何形成联合决策？

先根据每个 role 自己的 policy 生成候选，再做跨角色协调：

```text
超过上阈值                         → expansion candidate
持续低于下阈值，且满足稳定窗口       → contraction candidate
其他情况                           → hold

两个本地候选 + readiness / Pending / 有效反压 / 在途操作
  → 约束、推迟或安排候选顺序
  → 有界且会过期的联合计划，或报告 hold 原因
```

| 场景 | 提案要求的协调行为 |
| --- | --- |
| P 有扩容候选，D 有余量，且无待完成的 P 扩容 | 可以只扩 P，不强制按固定比例扩 D |
| P 排队高，但有效信号表明瓶颈是 D admission/backpressure | 暂缓 P；只有 D 自身配置指标也支持扩容时，才安排先扩 D |
| P desired=3、Ready=2，上次新增容量仍 Pending | 不因同一个持续排队信号就继续请求第 4、5 个副本 |
| P/D 都产生缩容候选 | 初版避免同时缩两边，分步执行并重新评估 |
| 一边扩、一边缩 | 明确定义冲突处理规则，不机械同时执行两条建议 |

跨角色信号只能约束、推迟或排序候选，不能忽略用户配置的 metric，替换成硬编码指标。

**复用 collector 和阈值，不等于自动复现 HPA 算法。** 具体目标副本计算、归一化、步长上限、迟滞、稳定窗口和速率限制，需要抽取或明确规定并测试。相同观测与 policy 应产生相同本地候选；协调器是最终计划发生差异的显式来源。候选不保证立即执行，必须说明为什么被 hold 或限制。

### 13.6 executor：单一写入者、部分失败恢复与安全缩容

coordinator 只决策，不直接写副本；MRI workload reconciler 也不能同时写这些 child 的 desired。即便部署在同一个 controller 进程里，也应保持调谐、决策、执行分层。

**计划的逻辑内容**包括 plan ID、MRI UID/generation、policy revision、两个 child UID、观测到的 desired、目标 `(targetP,targetD)`、原因和过期时间；这些不是已经定义好的 CRD status 字段。应在 status 中保存足够执行状态以支持重启恢复，不把运行观测写进 spec。

executor 在每次写入前重新检查 ownership、identity、计划新鲜度、bounds、action state 和相应安全条件。请求容量只有 Ready 后才算可用；unschedulable 必须可见，不能无界增加 desired。

**两个 child 的 `/scale` 写入不是原子事务。** 若 P 成功而 D 失败，要记录部分完成、幂等调谐，并在执行剩余动作前重新评估条件。不能重放过期计划，也不能盲目回滚已经承载流量的容量。generation、policy、child identity 或 ownership 变化都应使旧计划失效；即使用户把 max 调到低于当前 desired，也必须安全缩容，而不是直接删除。

**安全缩容必须保证“被 drain 的就是最终被删除的 Workspace”：**

```text
选定 Workspace
  → Router / Endpoint Picker 停止给它分配新请求
  → 确认已有请求及 KV transfer 完成
  → 复核缩容仍然需要
  → 与 InferenceSet controller 协作，删除这个已排空的 Workspace
```

仅把 `/scale` 从 4 改为 3，并不保证底层删除的是刚才排空的对象。若无法强制关联 target selection、drain 和 removal，就必须阻塞 downscale 并报告原因；unknown、stale 或 timeout 不是 drain 成功。Router / Endpoint Picker 不写副本数。

executor 不直接创建/删除节点、供应 GPU、改变 tensor/pipeline parallelism，也不接管外部 autoscaler 资源；基础设施扩容仍由其他机制满足调度需求。

### 13.7 模式切换必须是可验证的 ownership 交接

**Independent → Coordinated：**

1. 校验两边 policy 和 controller 兼容性。
2. 阻止 MRI/scaler 在切换期间自动创建或重建 managed ScaledObject/HPA；不保留活跃的 MRI-managed auto-provision gate。
3. 只退役该 MRI 拥有的 managed policy/resources，确认旧 HPA 副本写入路径已停止；保留无关 metadata，不删除或接管 manual/external autoscaler。
4. 保留当前副本数，获取 executor 对两个 child 的 ownership；不要重置到 minReplicas。
5. 只读快照有效后才开始协调；无法确认旧写入者停止或 ownership 时，保持激活阻塞。

**Coordinated → Independent：**停止新计划，等待在途写入停止，完成或安全取消 drain，先释放 executor ownership，再按相同 `roles[].scaling` 恢复 annotation projection 和 managed HPA。目标策略/controller 不可用时报告阻塞并保留安全容量，不同时启用两个写入者，也不虚构固定副本数。

**Leader election/lease 本身不能阻止 HPA 写入；修改 mode 也不等于完成交接。** 需要可验证、可重启恢复的状态协议。降级到不支持 Coordinated 的版本前，必须由兼容 controller 完成交接到 Independent 或显式固定副本；依赖未知字段被裁剪不是安全降级。

### 13.8 建议的开发拆分与验证清单

以下是基于提案的**实施建议，不是已完成的开发进度**：

1. **先完成 Phase 1 基础。** 实现 typed role policy、ownership-aware defaulting、child metadata annotation 投射及 MRI-child scaler 集成，保留 standalone 行为。
2. **抽取只读指标层。** 明确 snapshot contract 和生命周期；回归验证同样输入下 Independent/Coordinated 的 Gauge/Histogram 聚合一致。
3. **实现可独立测试的决策模块。** 输入有效快照，输出本地候选和联合计划；不直接操作 Kubernetes API。明确步长、稳定窗口、速率限制、计划时效及 Pending 失败/超时处理。
4. **实现 executor 与交接状态机。** 覆盖唯一写入者、计划失效、Pending 去重、两次写入部分成功、冲突重试和重启恢复；状态区分 target、scheduled、Ready，并给出 hold/blocked 原因。
5. **先验证扩容，再开放缩容。** targeted drain/removal 未打通或验证前保持 downscale 阻塞，不能用普通 `/scale` 降值代替安全排空证明。
6. **做同策略对比测试。** Independent/Coordinated 使用同样 role policy、硬件和 workload，覆盖非对称压力、下游反压、慢启动、采样丢失、counter reset、过期计划、在途策略修改、控制器重启及双向模式切换。

建议最终联合观测 TTFT/ITL 分位数、SLO 达标率、错误率、GPU-hour、扩容至 Ready 时间及伸缩振荡；Histogram policy 的窗口均值不等于这些分位数。API 设计本身不能证明性能提升，本文也未得到 Coordinated 相对 Independent 的实测收益。

**总结：Independent 是两套角色级控制环；Coordinated 是相同角色策略上的跨角色决策层与唯一执行器。新增工程工作主要是联合决策、可验证的控制权交接和可恢复的安全执行，而不只是增加一个 YAML mode。**

### 13.9 固定版本依据

- [KAITO PR #2503，Coordinated Phase 2 提案（固定 head `0201c897`）](https://github.com/andyzhangx/kaito/blob/0201c89701bedd811ad6c06513d68598d723a66c/docs/proposals/20261103-role-aware-pd-autoscaling.md#phase-2-coordinated-scaling)
- [提案引用的 scaler metricsource（`a85699d6`）](https://github.com/kaito-project/keda-kaito-scaler/tree/a85699d6a580f7a1af04ead790efa77a78cb1058/pkg/metricsource)
- [提案引用的 MetricCache（`a85699d6`）](https://github.com/kaito-project/keda-kaito-scaler/blob/a85699d6a580f7a1af04ead790efa77a78cb1058/pkg/scaler/metric_cache.go)
- [提案引用的 aggregator（`a85699d6`）](https://github.com/kaito-project/keda-kaito-scaler/tree/a85699d6a580f7a1af04ead790efa77a78cb1058/pkg/aggregator)

以上 scaler 链接是提案给出的实现参考，不代表已完成共享接口抽取或 Coordinated 集成。

## 14. Coordinated 固定 P:D 比例扩缩容设计

### 14.1 范围与核心模型

**设计日期：2026-12-18。** 本节是基于前述 Coordinated 架构的新增设计建议，**不是已经实现的功能，也不是 PR #2503 已有的 ratio API**。本次检查的 PR head 为 [`31d90297`](https://github.com/andyzhangx/kaito/blob/31d90297bb6b76da6c4bb077f169c1c6c63124b3/docs/proposals/20261103-role-aware-pd-autoscaling.md#phase-2-coordinated-scaling)。第 13 节继续保留其固定版本分析；本节提出对顶层 scaling schema 的扩展，不将原提案“顶层仅选择 mode”误述为已经包含比例字段。本文未部署或测试扩缩容 controller。

**固定比例模式把二维副本决策变为一维组数决策：coordinator 决定多少组 P/D 容量，executor 将其展开为两个 InferenceSet 的目标。**

设约分后的比例为 `p:d`，组数为整数 `m`：

```text
1 scaling unit = p 个 Prefill Workspace + d 个 Decode Workspace
P desired = p × m
D desired = d × m
```

例如 `1:2` 下，合法计划可以是 `(1,2) → (2,4) → (3,6)`。这固定的是 **Workspace 数量比例**；若两个角色每个 Workspace 使用不同数量的 GPU，不能把它直接解释为 GPU 数量比例。

### 14.2 精简 API：用 ratio 的存在表达固定比例约束

建议不增加 `strategy: FixedRatio`，只增加一个可选的结构化比例：

```yaml
spec:
  scaling:
    mode: Coordinated
    ratio:
      prefill: 1
      decode: 2
```

这是建议的配置片段，不是当前可直接部署的 manifest。两个角色继续使用既有 `roles[].scaling`，省略 `replicas`；metric、threshold、window、min/max 都不在顶层重复定义。

| 配置 | 行为 |
| --- | --- |
| mode 省略或为 `Independent`，没有 ratio | 保持 Phase 1 行为；有 role policy 才开启相应自动扩缩容 |
| `mode: Coordinated`，没有 ratio | 协调式角色扩缩容，允许 P:D 比例变化 |
| `mode: Coordinated`，提供 ratio | 同一协调/执行框架下，限制目标副本为固定比例的整数倍 |
| 非 Coordinated 或省略 mode，却提供 ratio | 拒绝配置，不隐式切换模式 |

`ratio` 同时表达约束及具体数值，因此无需额外的 strategy 字段。不建议进一步压成 `ratio: "1:2"`：具名整数更明确，也更容易使用 CRD schema 校验。

校验要求：

- ratio 可选；一旦提供，`prefill`、`decode` 必须同时存在且为正整数，不能用空对象、零或缺失字段表达默认比例。
- 初版仍要求完整的 Prefill/Decode pair、合法 role policies、持久化后 replicas 为 nil，并保持唯一写入者约束。
- `2:4` 与 `1:2` 等价，内部按最大公约数约分。比例不是步长；不能把 `2:4` 解释为每次必须增加两个 `1:2` unit。
- 两边 bounds 与比例必须存在合法整数解；计算中应检查整型范围及乘法溢出。
- 增加、删除或修改 ratio 属于 policy revision 变化，应使旧计划失效，进入安全调谐，而不是重置副本数。

### 14.3 从 role bounds 推导组数边界

保留各角色自己的 min/max，不另增加一套顶层 bounds。按比例推导：

```text
minUnits = max(ceil(P.minReplicas / p), ceil(D.minReplicas / d))
maxUnits = min(floor(P.maxReplicas / p), floor(D.maxReplicas / d))
```

例如：

```text
ratio = 1:2
P bounds = [1, 8]
D bounds = [3, 11]

minUnits = max(1, 2) = 2
maxUnits = min(8, 5) = 5
合法目标 = (2,4)、(3,6)、(4,8)、(5,10)
```

若 `minUnits > maxUnits`，admission 应拒绝，因为不存在同时满足比例和两边 bounds 的目标。

**先 clamp 组数，再展开 P/D；不能分别 clamp P、D 后声称比例仍然成立。** bounds 不必都是比例分量的整数倍，取整后可能留下一部分不可用的上限额度。到达 maxUnits 后继续高负载，应报告容量上限阻塞，不能突破角色上限或偷偷放弃比例。

### 14.4 初版决策：任一侧触发扩容，两侧共同允许缩容

建议第一版每次最多增加或减少一个 unit。它是实现默认策略，不在本轮新增用户步长字段；稳定窗口、速率限制及 Pending 超时仍需明确规定并测试。

在 ownership 已激活、当前 desired 已收敛到合法组数、两边快照有效的正常决策阶段：

```text
快照无效、正在交接，或存在未解决的在途操作：
    hold，不生成新计划

否则，任一角色的配置指标超过上阈值：
    若扩容速率/稳定性/安全约束允许：
        targetUnits = min(currentUnits + 1, maxUnits)
    否则 hold

否则，两侧都持续低于各自下阈值，满足缩容稳定窗口和安全条件：
    targetUnits = max(currentUnits - 1, minUnits)

否则：
    hold
```

该伪代码不覆盖激活、改比例和收紧 bounds 时的收敛动作；这些情况走执行状态机。已有 drain 也不能因为新决策 hold 而被遗忘。

| 当前状态 | 指标/运行条件 | 候选与处理 |
| --- | --- | --- |
| `(2,4)`，ratio `1:2` | P 高于上阈值，D 正常，无在途操作 | 增加一组到 `(3,6)`，即使 D 暂时有余量 |
| `(2,4)` | P 正常，D 高于上阈值 | 同样增加一组到 `(3,6)` |
| `(3,6)` | 两侧持续低于下阈值，安全条件满足 | 排空并减少一组到 `(2,4)` |
| `(3,6)` | 只有 P 低负载，D 尚不允许缩容 | hold，不能只缩 P |
| desired `(3,6)`，Ready `(2,5)` | 上次扩容仍 Pending | 等待或处理超时/失败，不重复加组 |
| 任意状态 | 一边快照缺失、过期或窗口无效 | all-or-hold，缺失不视为零 |

**固定比例是一个明确的耦合约束：某侧自身没有扩容压力，也可能作为整组的一部分随另一侧扩容。** 这不同于无 ratio 时要求各角色按本地候选独立证明增加容量的策略，必须在实现和状态原因中体现。真实反压、readiness 和容量限制仍可使整组候选被推迟，但不能在固定比例模式里只执行非比例目标。

不要把两个“每次减 1 副本”的独立建议直接取整拼接：当前 `(3,6)` 若得到 `(2,5)`，再计算 `max(ceil(2/1), ceil(5/2)) = 3`，就可能始终无法缩容。正确做法是直接判断是否允许移除一个完整 unit；更复杂的容量估算必须明确转换语义并测试取整边界。

### 14.5 executor：目标比例严格，执行与 Ready 状态最终收敛

| 层次 | 比例保证 |
| --- | --- |
| coordinator 输出的计划目标 | 严格满足 `P=p×m`、`D=d×m` |
| 两个 InferenceSet 的 desired | 两次写入完成后满足；部分执行时可能暂时不满足 |
| 实际 Ready Workspace 数量 | 启动、故障、调度和排空期间不能保证瞬时比例 |

例如扩容 `(2,4) → (3,6)`，若先写 D，可能暂时出现 desired `(2,6)`、Ready `(2,5)`。这不是另一个策略目标，而是联合计划的部分完成状态。两个 `/scale` 不是原子事务；不要为追求瞬时比例盲目回滚已服务的容量。

沿用 Coordinated 的唯一 executor、owner fencing、身份/generation/policy revision 检查及状态恢复机制；计划额外包含规范化 ratio 和 targetUnits，或具有同等可验证性的派生目标。逐步写入前重新检查前置条件，记录部分完成、Pending、失败和过期状态；重启后幂等恢复并重新评估剩余动作。分别暴露目标、desired、Ready 及阻塞原因，不把 desired 当作实际容量。

**按组缩容不等于同时删除整组。** 对 ratio `1:2`，减少一个 unit 需要安全移除 1 个 P 和 2 个 D，可以按明确的安全顺序逐个执行；每个被删除的 Workspace 都必须是已选定、停止新流量并完成请求/KV transfer 排空的对象。底层不支持 targeted drain/removal 时阻塞缩容，不能用两次普通 `/scale` 降值代替排空证明。收紧 max 也不绕过该流程。

若要求“新增的一组全部 Ready 后才统一接流量”，需要额外的路由准入/readiness gate；这不属于第一版固定 desired 比例设计。工作负载故障也可能随时破坏 Ready 比例，不能承诺严格瞬时可用比例。

### 14.6 激活、修改比例与模式切换

**从非比例状态激活：**优先采用不减少当前 desired 的向上对齐，避免启用比例时隐式缩掉正在服务的容量：

```text
m = max(ceil(currentP / p), ceil(currentD / d), minUnits)

若 m <= maxUnits：计划对齐到 (p×m, d×m)
否则：阻塞激活，要求明确调整 bounds/容量，不静默缩容
```

例如 `(3,4)` 切入 `1:2`，目标为 `(3,6)`，不是静默缩成 `(2,4)`。这里使用当前 desired 确定容量下界；已有 Ready、Pending 和在途操作还必须在交接状态机中核对，不能重复创建一个等价扩容计划。

- **Independent → 固定比例 Coordinated：**先按第 13.7 节退役 MRI-managed HPA、阻止重建并取得单一写入权，再做对齐和有效快照检查。不能通过两个独立 HPA 恰好具有相同倍率来保证比例。
- **无 ratio → 有 ratio，或修改 ratio：**先停止旧计划；对部分写入和 drain 进行可恢复的协调，再按新比例计算安全目标。无法向上对齐到合法范围时显式阻塞；不要盲目套用新的倍率重写副本数。
- **删除 ratio，仍为 Coordinated：**保留现有容量，安全结束旧比例计划后恢复允许比例变化的策略，不回到 minReplicas。
- **切回 Independent 或固定副本：**遵循既有写入权交接；固定副本必须有显式目标，删除 ratio 本身不是关闭 autoscaling。
- **降级到不支持 ratio 的版本：**先由兼容 controller 移除比例约束并完成交接；不能依赖未知字段被裁剪后继续声称固定比例保证。

### 14.7 不修改 Gateway/EPP，也不绑定 P/D 实例

一个 unit 只是容量记账单位，不是流量隔离单位。继续保持两个 child InferenceSet、一个 MRI InferencePool 和原来的 EPP：

```text
ratio 决策 → targetUnits → 两个 InferenceSet 的目标副本

HTTPRoute → 同一个 InferencePool
          → EPP 先选择 D，再按实际 decider 条件决定是否选择 P
          → 请求可使用任意符合条件的 P/D 组合
```

无需每组创建一个 Pool，也无需把 `P1` 固定绑定到 `D1/D2`。如果按组隔离路由，那是在增加另一种部署拓扑，而不只是固定比例扩缩容。实际请求路径和默认 EPP 参数见 [KAITO 多 P/D Gateway 路由分析](kaito-pd-gateway-routing.md)；固定容量比例不表示每个请求一定经过独立 Prefill，更不保证请求量或计算量按相同比例分配。

### 14.8 实施与验证建议

1. **Schema/admission：**新增可选 ratio，验证模式组合、完整正整数、约分、合法组数区间及溢出；生成 base/Helm CRD 和代码，保留 role policy 的唯一配置来源。
2. **纯决策模块：**输入有效 P/D 快照、policy、ratio 和执行状态，输出组数计划或 hold 原因；测试扩容 OR、缩容 AND、阈值边界、稳定窗口、速率限制和上下限饱和。
3. **Executor 集成：**测试部分写入、Pending 去重、调度失败、超时、restart、child 重建及修改 policy/ratio 使旧计划失效；验证每次缩容都删除已 drain 的对象。
4. **切换与回归：**测试非比例状态激活、对齐超出上限、动态/固定比例互转、HPA 重建竞争、external writer 冲突及降级；确保 Independent 和 standalone 行为不受影响。
5. **性质测试：**所有合法计划满足正整数组数、精确比例和两边 bounds；不能要求所有执行中间态或故障后的 Ready 数也满足这一性质。对不整除的 bounds 和原先 `(3,6) → (2,5)` 的缩容取整陷阱单独回归。
6. **效果验证：**在相同硬件、role policies、workload 和预算约束下，对比 Independent、Coordinated 无 ratio、Coordinated 固定 ratio 的 SLO、GPU-hour、到 Ready 延迟与振荡；尤其观察瓶颈变化时固定比例引入的闲置容量。本文不预设固定比例比动态比例性能更好。

**推荐初版：`mode: Coordinated` 加可选 `ratio`，一次一组，任一侧触发扩容、两侧共同允许缩容；严格约束计划目标，允许执行和 Ready 状态安全收敛。** 这样简化的是决策维度和用户 API，不是削弱 single-writer、drain 或失败恢复要求。


## 15. 公开 P/D Benchmark：节点规模、GPU 配置与结果边界

**补充日期：2026-12-23。** 以下整理官方公开测试，不是本文作者执行的 benchmark。重点区分物理节点数、GPU 总数、角色实例数与每实例并行度；不能用 GPU 数直接推算节点数，也不能把服务性能测试当作动态 autoscaling 对固定比例 autoscaling 的直接验证。

### 15.1 三组有明确硬件与配置说明的官方测试

| 项目 / 模型 | 节点与 GPU | Aggregated / P/D 配置 | 公开结果 | 证据范围 |
| --- | --- | --- | --- | --- |
| **llm-d：Llama-Scout** | **2 节点 × 8 H200 = 16 GPU**，InfiniBand | Aggregated：**4 replicas × TP4**；P/D：**4P × TP2 + 2D × TP4**，两者均使用 16 GPU | 中等并发、尤其 **64–128 个并发请求**时，P/D 的每 GPU 吞吐更高；正文没有给出一个统一提升倍数 | **同 GPU 预算、明确双节点的 P/D vs aggregated 对比**；不能从曲线自行概括成所有并发下的固定倍数 |
| **NVIDIA Dynamo 0.4：DeepSeek-R1 671B** | **GB200 NVL72 平台上使用 64 GPU**；文章未明确物理节点数 | TensorRT-LLM；相同 GPU 预算下比较 aggregated 与 disaggregated serving；文章提供 64-GPU 复现脚本链接 | 官方报告 **2.5× throughput（tokens/sec/GPU）** | 是具体模型与配置下的官方性能结果；**64 GPU 不应写成 64 节点，也不能按整架 72 GPU 改写测试规模** |
| **llm-d：gpt-oss-120b 拓扑优化** | **2 个 GKE A3 Ultra（a3-ultragpu-8g）节点 × 8 H200 = 16 GPU** | **8P × TP1 + 2D × TP4**；每节点 4 个 P worker 和 1 个 D worker | 已验证 RDMA、默认路由时 mean TTFT **1.157 s**；原型 topology-scored pairing 为 **0.33 s**，约 **3.5×** 改善，吞吐均约 **44 requests/s** | **P/D 内部拓扑与配对优化**，不是 P/D vs aggregated；不能把 3.5× 写成分离本身的收益 |

来源：

1. [llm-d v0.2: Our First Well-Lit Paths（2025-07-29）](https://llm-d.ai/blog/llm-d-v0.2-our-first-well-lit-paths)：Llama-Scout 的双节点 H200 配置、Pareto 曲线及并发范围。
2. [Dynamo 0.4 Delivers 4x Faster Performance, SLO-Based Autoscaling, and Real-Time Observability（2025-08-13）](https://developer.nvidia.com/blog/dynamo-0-4-delivers-4x-faster-performance-slo-based-autoscaling-and-real-time-observability/)：DeepSeek-R1 671B 的 2.5× throughput 及复现入口。
3. [Topology as an End-to-End Contract](https://llm-d.ai/blog/topology-as-an-end-to-end-contract)：gpt-oss-120b 的部署、传输与路由优化实验。

### 15.2 llm-d 双节点拓扑测试的工作负载与复现限制

第三组测试使用：

- Serving image：`vllm/vllm-openai:v0.23.0`。
- 固定 **5,000 input tokens / 250 output tokens**。
- Offered load：**45 QPS，持续 120 秒，共 5,400 个请求**；随后 drain，客户端 timeout 为 300 秒。
- 压测入口：`inference-perf`，通过 `llm-d-benchmark` harness 执行。
- 每个配置是一轮 120 秒测试，最高两档使用同一个 deployment；公开指南可复现其余步骤，**prototype scorer 不包含在该复现路径中**。

因此，这组结果适合说明 **GPU/NIC 对齐、实际 RDMA 通道和 P/D 路由配对会影响 TTFT**，而不是证明一个通用 autoscaling 策略优于另一策略。文章强制 TCP fallback 的对照中，5,400 个请求有 436 个超时，也说明仅看服务“仍能接收请求”不足以判断跨节点 KV 传输是否健康。

### 15.3 不应混用的性能数字

- **Dynamo 0.4 的 gpt-oss-120b：8 B200、最高 4× interactivity**：它与 DeepSeek 的 2.5× throughput 是不同模型、指标和配置；8 GPU 本身不能证明是多节点测试。
- **Dynamo 官网的最高 50× MoE throughput**：对比的是 **GB300 NVL72 + Dynamo 与 Hopper-based systems**，涉及硬件代际和完整软件栈，**不是相同硬件下仅打开 P/D 的 50× 收益**。来源：[Dynamo 官方概览](https://developer.nvidia.com/dynamo)。
- 阅读其他 NVIDIA 发布材料时，必须保留其 **projected performance / simulation** 标签：例如发布期 DeepSeek 30× 的 projected 结果，以及架构文章中的 6× MoE / 3× dense 仿真结果，不能归为实机测量。
- 论文中的真实硬件微基准、模拟的大集群结果、服务吞吐以及 autoscaler 的资源节省分别回答不同问题；不能仅因为都涉及 P/D 就放在同一个“性能提升倍数”列里排名。

### 15.4 对 KAITO 验证方案的启示

1. **双节点基线优先参考 llm-d Llama-Scout**：其节点数、GPU 型号、并行度与等预算 baseline 都有明确说明。可借鉴测试结构，但不是承诺 KAITO 会获得相同收益。
2. 同时报告 **P/D 实例数、TP/PP/EP、各角色 GPU 数、节点放置与互联**；例如 `4P × TP2 + 2D × TP4` 的实例比例是 2:1，GPU 分配却是 8:8，不能只写一个 P:D 比例。
3. 对比 aggregated 与 P/D 时固定模型、精度、输入/输出长度分布、GPU 预算及 SLO，并单列 prefix caching、speculative decoding、EP 与通信后端，避免把叠加优化全部归因于 P/D。
4. 对比第 14 节的固定比例与动态角色容量时，还需加入随时间变化的负载，记录 **SLO 达标吞吐、TTFT、ITL、GPU-hour、扩容至 Ready 延迟、振荡和 drain 安全性**。上述静态容量 benchmark 不能替代这一步。

**引用建议：**要说明“明确双节点、相同 GPU 预算下 P/D 的收益”，引用 llm-d Llama-Scout；要引用有量化倍数及复现入口的大 GPU 配置，引用 Dynamo DeepSeek-R1 671B；要说明跨节点 P/D 的网络与路由优化空间，引用 llm-d gpt-oss-120b 拓扑测试，并保留其原型与单轮测试限制。
