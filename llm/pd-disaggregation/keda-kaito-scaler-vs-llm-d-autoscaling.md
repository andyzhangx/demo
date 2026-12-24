# keda-kaito-scaler 能否实现 llm-d 式 P/D 扩缩容？

分析日期：2026-12-24。

## 1. 结论与证据范围

**可以在 keda-kaito-scaler 的基础上实现 llm-d 式扩缩容，但所检查版本还不能直接等价替代。**

- 如果目标是 **Prefill、Decode 根据不同指标独立扩缩容**，现有框架大部分可以复用，主要需要补齐角色接入、指标归属和 replicas 所有权管理。
- 如果要求复现 llm-d 的 **token-aware / uncached-concurrency** 策略，还需要对齐指标计算、容量校准、HPA 指标语义和副本决策算法。
- 如果目标是预测式 SLO 优化或共享 GPU 预算下的 P/D 联合规划，则不能由上述能力直接推导出来，需要另外设计和验证。

本文基于源码、官方指南与示例进行静态对照，**未部署集群、未执行扩缩容 e2e 或性能测试，不构成生产可用性验证**。本文不修改 scaler 或 KAITO 的运行时实现。

| 项目 | 固定版本 | 检查范围 |
| --- | --- | --- |
| keda-kaito-scaler | `a85699d6a580f7a1af04ead790efa77a78cb1058` | 分析时核对的远端 HEAD；自动配置、指标采集与聚合、KEDA/HPA 策略 |
| llm-d | `b47cd4652ad74b44184abc66682cd346ee5fffcf` | 此固定版本的 token-aware P/D manifests 和 uncached-concurrency 指南；不声称代表所有 llm-d 部署路径或最新发布版本 |

注意：**llm-d 不是只有一种统一的“SLO-aware autoscaler”**。token-aware、uncached-concurrency 等路径应分别比较，不能把 P/D 独立伸缩直接等同于预测式 SLO 优化。

相关文档：[OSS P/D autoscaling 对比](oss-autoscaling-comparison.md)、[Dynamo 与 llm-d autoscaling 分析](dynamo-llm-d-autoscaling-analysis.md)。

## 2. 已有能力：无需重写整个 scaler

| 能力 | keda-kaito-scaler 所检查版本 | 边界 |
| --- | --- | --- |
| KEDA → HPA 驱动扩缩容 | 已有 | 自动生成的目标是 InferenceSet |
| 请求排队、KV cache 等指标驱动 | 已有相应采集和阈值配置机制 | 需要实际 endpoint 暴露指标，并核对单位、范围、聚合语义 |
| 直接读取模型服务与 EPP 指标 | 已有 | 不必强制引入 Prometheus；EPP 发现遵循 KAITO 标签约定 |
| Gauge 聚合 | `avg`、`sum` | 跨采集端点聚合，不能自动理解角色或每个副本的物理容量 |
| Histogram 窗口统计 | `windowed-avg` | 窗口内 `_sum` / `_count` 增量的平均值，不是 P95/P99 |
| 不同扩缩容阈值、稳定窗口与速率限制 | 已有 | 自动生成策略有特定的决策与限速行为 |
| 每个 InferenceSet 独立策略 | 已有 | 不等于 MRI 角色已自动接入 |
| MRI 下 P/D 角色自动接入 | 当前自动配置事件路径跳过 MRI 子 InferenceSet | 不能仅靠给子对象添加 annotations 就认为自动配置已打通 |
| llm-d 具体策略原样复现 | 尚不完整 | 需补齐角色、指标和决策语义 |

因此，**“已有 LLM 指标驱动的 autoscaler”成立；“已经有完整的 MRI P/D autoscaler”还不成立。**

## 3. 差距一：P/D 扩缩容对象与控制权

### 3.1 llm-d 的角色目标

token-aware P/D 示例分别创建两个 ScaledObject：

```text
Prefill ScaledObject → KEDA-managed HPA → Prefill DisaggregatedSetRoleScaler
Decode  ScaledObject → KEDA-managed HPA → Decode  DisaggregatedSetRoleScaler
```

P/D 有不同的伸缩目标，因此可以只增加某一侧的容量，而不强制维持固定比例。

### 3.2 KAITO 可以复用角色 InferenceSet

建议的 KAITO 结构是：

```text
MultiRoleInference
  ├─ Prefill InferenceSet ← Prefill HPA ← Prefill ScaledObject
  └─ Decode  InferenceSet ← Decode  HPA ← Decode  ScaledObject
```

**不一定要新增一个与 llm-d 完全一样的 RoleScaler CRD。** 现有角色 InferenceSet 可以承担角色级伸缩入口，但必须核对其 `/scale`、状态反馈和 controller 的实际所有权行为。

当前 `auto_provision_controller.go` 的 Create/Update predicate 调用 `isMultiRoleInferenceChild()`，并跳过 controller owner 为 MultiRoleInference 的子 InferenceSet。自动生成的 ScaledObject 则固定以 InferenceSet 为 `scaleTargetRef`。

这说明当前自动接入链路存在明确缺口；**不代表已经证明所有手工配置路径都不可行**。手工创建 ScaledObject 也不能自动解决 MRI controller 争写 replicas、EPP 指标发现等问题。

需要补齐：

1. MRI 将角色级 autoscaling 配置传递到下游。
2. 由明确的 controller 为启用 autoscaling 的角色创建并维护独立 ScaledObject，避免两套自动配置逻辑竞争。
3. 启用后，MRI controller 不再持续覆盖角色 InferenceSet 的 `spec.replicas`，把运行期副本控制权交给 autoscaler。
4. 明确固定 `replicas` 与 autoscaling 的互斥、启用/禁用切换、初始值和清理行为。
5. 明确“一个副本”代表一个推理实例/Workspace 或其他执行单元，而不是假设等于一个 Pod 或一张 GPU。

期望支持的状态变化示意：

```text
初始：         2P + 2D
P 压力增加：   3P + 2D
D 压力增加：   3P + 3D
```

这些数字只是角色独立可伸缩的示意，不是实际策略在任意流量下保证采取的动作。

## 4. 差距二：能读取指标，不等于具有相同指标语义

### 4.1 token-aware 的基本信号可以复用现有机制

llm-d 固定版本的 token-aware P/D 示例使用：

| 角色 | 信号 | 示例目标 |
| --- | --- | --- |
| Prefill | `sum(llm_d_epp_inflight_tokens) / peakPrefillThroughput` | 每副本 backlog 时间目标 `1.5` 秒 |
| Decode | `sum(vllm:kv_cache_usage_perc)`，结合 HPA `AverageValue` | 每副本 KV cache 占用目标 `0.8` |

这些是示例值，不是所有模型、GPU 或 workload 的推荐默认值。吞吐量校准应覆盖实际 P/D 路径与 KV transfer。

KAITO 已具备读取指标与求和的基础。对于固定的吞吐量校准常量，简单比较可以代数换算：

```text
inflight_tokens / throughput > backlog_time_target

等价于：

inflight_tokens > throughput × backlog_time_target
```

因此，**做一个 token backlog 阈值策略，不必为这一个除法引入完整查询引擎**。

但以上仅说明同一统计范围下的阈值比较可以换算，**不意味着已经复现 HPA 的容量计算**。若左侧是整个 pool 的总 token 数，而目标是每个推理副本的容量，还必须正确处理当前副本数、伸缩单位和 `AverageValue` 语义。

### 4.2 EPP Pod 发现与指标标签过滤是两件事

当前 EPP source 根据 namespace 和 `inferencepool=<InferenceSet name>` 查找 Pod，并直接抓取各 Pod 的 `/metrics`。

这依赖 KAITO 的部署约定，不能直接推导为任意 llm-d 或共享 EPP 拓扑都可用。MRI 共享网关场景需要明确角色 InferenceSet 如何定位正确的 EPP。

此外，`parseFamilies()` 会：

- 对同一非 histogram metric family 的不同 label series 求和；
- 对同一 histogram family 的不同 label series 合并 bucket、count 和 sum。

因此，**Pod selector 选对 EPP，不代表还能按指标的 model、role 等 label 隔离数据**。如果一个 endpoint 暴露多个模型或角色的同名指标，当前合并逻辑可能混合统计。

对齐更丰富的策略时，需要保留必要的指标标签，并提供明确的过滤和聚合维度。

### 4.3 更复杂的 uncached-concurrency 不是换一个 metric name

该路径涉及未缓存输入 token 工作量、decode 并发及相应的窗口统计、组合计算。接入时必须逐项映射所用指南的指标与公式，不能将所有策略统称为 queue length autoscaling。

还要区分两个基数：

- EPP 指标的采集端点数量；
- 被扩缩的推理副本数量。

**按 EPP Pod 取平均，不自动等于按推理副本取平均。** 对 EPP 指标求和也必须确认每个 EPP 报的是互不重叠的局部值，还是重复的全局值，避免漏计或重复计数。

## 5. 差距三：决策算法不等价

### 5.1 当前自动生成的是 AND 阈值策略

所检查版本仅注册 `and` combine policy。常规 1↔N 分支的行为是：

- 扩容：readiness gate 通过，且所有参与扩容判断的指标都超过各自上阈值。
- 缩容：所有参与缩容判断的指标都低于各自下阈值。
- 自动生成的 HPA behavior：每个配置周期最多增加一个副本、最多减少一个副本。

自动生成路径将 external triggers 组合成一个 `Value` 类型的 composite metric，而不是把每个业务指标直接作为独立的 HPA 容量建议。

以下是控制意图示意，不是源码公式的逐字转录：

```text
扩容条件 = ready AND metric_1_high AND metric_2_high ...
缩容条件 = metric_1_low AND metric_2_low ...
```

注意：**AND 结论针对常规扩缩容，不应套用到全部 scale-to-zero 分支。** 当前零副本激活采用相应 activation 条件的 OR，停用采用相应 deactivation 条件的 AND。

### 5.2 AND 不等于多个独立容量建议取最大值

多个独立 HPA 指标在正常可用时通常以各自副本建议的最大值作为候选目标：

```text
desiredReplicas = max(metric_1_desired, metric_2_desired, ...)
```

实际执行仍受指标错误处理、稳定窗口、限速和副本上下限约束。不能把这个原则泛化成所有 llm-d 示例都使用多个指标；token-aware P/D 示例本身可以是每个角色一个主要业务信号。

例如，同一角色同时配置队列长度与 KV 占用率：

```text
队列已经很长，但 KV 占用还低
```

当前 AND 策略可能不扩容；按独立指标建议取最大值的策略则可能扩容。

**新增布尔 OR 只能改变“是否扩容”的判定，不等于实现“应扩到多少副本”的 max-of-recommendations 算法。**

### 5.3 聚合、目标类型与副本单位需要一起设计

应整体核对：

```text
metric 的物理单位
  + 标签过滤范围
  + sum / avg 聚合
  + Value / AverageValue
  + 推理副本的实际容量
  + HPA 的最终副本计算
```

不能直接把 pool 的 sum 当作单副本百分比，也不能仅把 `metricType` 从 `Value` 改为 `AverageValue` 就声称完成对齐。

### 5.4 平均延迟不等于尾延迟 SLO

当前 histogram 缓存路径计算窗口内平均观测值，即基于 `_sum` 与 `_count` 增量的平均数，而不是 P95/P99 quantile。

因此，若希望根据 P95 TTFT、P99 ITL 等信号决策，需要增加相应统计能力或接入外部计算结果。即便加入尾延迟指标，也仍然只是一个反馈信号，不能自动等同于性能建模、瓶颈归因或预测式 SLO 优化。

## 6. 推荐实施路径

### 阶段一：实现 MRI 角色级独立扩缩容

优先复用现有组件，打通：

```text
角色级 autoscaling 配置
  → 角色 InferenceSet
  → 独立 ScaledObject / HPA
  → 角色 replicas
```

重点包括：

1. MRI 配置传递与自动配置 controller 职责划分。
2. replicas 单一有效写入者及启停转换。
3. 角色指标与 EPP 的正确发现和归属。
4. 各角色独立的上下限、阈值、稳定窗口与限速。

这一阶段的目标是 **P/D 可独立伸缩**，不声称已经完整复刻 llm-d 算法，也不要求引入全局 Planner。

### 阶段二：按需要对齐 llm-d 的具体策略

- 保留指标标签，支持必要的 model/role 过滤。
- 增加 token workload、容量校准及所需窗口计算。
- 支持按指标计算副本建议后取最大值的策略，而不只是布尔 OR。
- 对齐 `sum`、每副本平均值以及 `Value` / `AverageValue` 的容量语义。
- 对比 llm-d 所选示例的稳定窗口与限速，避免沿用默认值却声称行为等价。
- 如需尾延迟控制，再加入相应 quantile 或外部计算指标。

### 阶段三：运行安全与端到端验证

至少验证：

- P-only 和 D-only 压力上升时，目标角色能独立伸缩。
- MRI reconcile、重启、配置变更不会把 HPA 的 replicas 改回去。
- 多模型、共享 EPP、多 EPP 副本下不会交叉污染、漏计或重复计数。
- 指标缺失、采集失败、counter reset、冷启动和未就绪时的行为符合预期。
- 缩容对进行中的请求、流式输出和 KV transfer 的处理足够安全。
- GPU 节点不足时不会把 desired replicas 增加误报为实际容量已经增加。
- 相同模型、GPU 预算、输入/输出分布与 SLO 下，对比扩容响应、成本、尾延迟和错误率。

llm-d token-aware 指南的单 EPP accounting 前提、endpoint 移除后的指标清理要求，以及示例 `minReplicaCount: 1` 都应单独核对。**不能因为 KEDA 或 KAITO 存在 scale-to-zero 能力，就认为该 P/D 方案的零副本激活与请求保留已经验证。**

## 7. 最终判断

**keda-kaito-scaler 是合适的 KAITO P/D autoscaling 基础。**

- 对齐 llm-d 的“角色独立扩缩容”：主要补角色接入、指标归属和控制权管理。
- 对齐 llm-d 的“具体负载算法”：还需扩展指标处理与副本决策层。
- 实现跨角色 SLO/资源预算协调：需要额外的协调设计，不能由两个独立 HPA 自动获得。

**仅将 annotations 搬进 CRD，能改进配置 API，但不会自动补齐上述运行时能力。**

## 8. 固定版本来源

### keda-kaito-scaler

- [README 与配置说明](https://github.com/kaito-project/keda-kaito-scaler/blob/a85699d6a580f7a1af04ead790efa77a78cb1058/README.md)
- [自动配置 controller：MRI 子对象过滤](https://github.com/kaito-project/keda-kaito-scaler/blob/a85699d6a580f7a1af04ead790efa77a78cb1058/pkg/controllers/autoprovision/auto_provision_controller.go)
- [ScaledObject builder：目标、combine policy、公式与 HPA behavior](https://github.com/kaito-project/keda-kaito-scaler/blob/a85699d6a580f7a1af04ead790efa77a78cb1058/pkg/scaledobject/provisioner.go)
- [EPP source：Pod 发现与直接抓取](https://github.com/kaito-project/keda-kaito-scaler/blob/a85699d6a580f7a1af04ead790efa77a78cb1058/pkg/metricsource/epp_source.go)
- [指标解析：label series 合并](https://github.com/kaito-project/keda-kaito-scaler/blob/a85699d6a580f7a1af04ead790efa77a78cb1058/pkg/metricsource/parse.go)
- [Sum aggregator](https://github.com/kaito-project/keda-kaito-scaler/blob/a85699d6a580f7a1af04ead790efa77a78cb1058/pkg/aggregator/service_sum_aggregator.go)
- [Average aggregator](https://github.com/kaito-project/keda-kaito-scaler/blob/a85699d6a580f7a1af04ead790efa77a78cb1058/pkg/aggregator/service_avg_aggregator.go)
- [Histogram 窗口平均值与缓存](https://github.com/kaito-project/keda-kaito-scaler/blob/a85699d6a580f7a1af04ead790efa77a78cb1058/pkg/scaler/metric_cache.go)

### llm-d

- [Token-aware autoscaling 指南](https://github.com/llm-d/llm-d/blob/b47cd4652ad74b44184abc66682cd346ee5fffcf/guides/workload-autoscaling/keda-epp-token-aware/README.md)
- [Prefill ScaledObject](https://github.com/llm-d/llm-d/blob/b47cd4652ad74b44184abc66682cd346ee5fffcf/guides/workload-autoscaling/keda-epp-token-aware/pd-disaggregation/base/prefill-scaledobject.yaml)
- [Decode ScaledObject](https://github.com/llm-d/llm-d/blob/b47cd4652ad74b44184abc66682cd346ee5fffcf/guides/workload-autoscaling/keda-epp-token-aware/pd-disaggregation/base/decode-scaledobject.yaml)
- [Uncached-concurrency autoscaling 指南](https://github.com/llm-d/llm-d/blob/b47cd4652ad74b44184abc66682cd346ee5fffcf/guides/workload-autoscaling/keda-epp-uncached-concurrency/README.md)
