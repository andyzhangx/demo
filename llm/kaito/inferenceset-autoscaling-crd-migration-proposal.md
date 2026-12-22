# InferenceSet Autoscaling：从 Annotations 迁移到 CRD Fields

> 状态：设计提案，尚未实现。下文的新字段和 YAML 示例不是当前版本已支持的 API。
>
> 源码核对基线：`keda-kaito-scaler@a85699d`、`kaito@7c85957`。本文区分现有行为与建议设计；后续代码变化应重新核对。

## 1. 目标与结论

在 `InferenceSet.spec` 下新增可选的 `autoscaling` 对象，将 `scaledobject.kaito.sh/*` 中的用户伸缩配置升级为有类型、可校验、可发现的 CRD 字段。

第一阶段只迁移配置入口，不重写伸缩算法、不改变节点预算优先级，保持现有控制链：

```text
InferenceSet.spec.autoscaling
          |
          v
keda-kaito-scaler auto-provision controller
          |
          v
KEDA ScaledObject -> KEDA / HPA -> InferenceSet /scale
                                      |
                                      v
                            InferenceSet.spec.replicas
                                      |
                                      v
                             Workspace replicas
```

收益：

- 使用 `kubectl explain`、OpenAPI、IDE 补全发现配置，不再把 metrics YAML 放进 annotation 字符串。
- API Server admission 阶段尽早拒绝不合法的参数，避免创建 ScaledObject/HPA 后才失败。
- 明确区分普通副本扩缩容与 scale-to-zero 的配置。
- 兼容旧 annotations，允许渐进迁移。

非目标：第一阶段不新增 polling interval、自定义扩缩容步长、OR 普通伸缩策略、任意 KEDA trigger 或自定义公式。

## 2. 字段数量与统计口径

当前实现有 **13 个用户配置 annotation**，其中 `metrics` 是列表，每个 metric 有 **9 个成员**。

| 统计口径 | 数量 |
| --- | ---: |
| 需要迁移的 annotation 配置项 | 13 |
| 每个 metric 的属性定义 | 9 |
| 展开后的标量配置路径，不计对象和数组容器 | 21 = 12 + 9 |
| 将 `metrics` 数组字段本身也计入的配置路径 | 22 = 13 + 9 |

因此可以概括为：**新增一个 `spec.autoscaling` 对象，覆盖 13 项配置能力，其中 metrics 包含 9 种属性。** 分组对象 `scaleUp`、`scaleDown`、`scaleToZero` 不作为独立配置能力计数；metrics 列表中的条目数量也不影响字段定义数量。

不计入迁移字段的内容：

- `scaledobject.kaito.sh/managed-by`：控制器生成的 ScaledObject 管理标记，不是用户配置。
- `spec.replicas`、`spec.nodeCountLimit`：InferenceSet 已有字段。
- scaler 地址、认证、内部 readiness gate、replica-count trigger 和 scaling formula：保持为实现细节。
- `pollingInterval`：当前固定为 15 秒，没有对应用户 annotation，开放该字段属于额外 API 扩展。

## 3. 推荐 API 结构

不把所有字段平铺到 `InferenceSet.spec`，也不直接暴露整个 KEDA `ScaledObjectSpec`。使用 KAITO 自有类型，避免 KAITO 公共 API 与 KEDA API 强耦合。

### 3.1 全局配置映射

下表旧 annotation 省略 `scaledobject.kaito.sh/` 前缀；新路径均相对于 `spec.autoscaling`。

| 旧 annotation | 建议 CRD 字段 | 类型 | 默认值或规则 |
| --- | --- | --- | --- |
| `auto-provision` | `enabled` | bool | `false` |
| `min-replicas` | `minReplicas` | int32，可选 | `1`；允许显式 `0` |
| `max-replicas` | `maxReplicas` | int32，可选 | 不设置默认值；结合已有 `nodeCountLimit` 解析有效上限 |
| `metrics` | `metrics` | Metric 数组 | 启用时非空 |
| `combinepolicy` | `combinePolicy` | enum | `AND`，第一阶段只允许 AND |
| `scaleupstabilizationwindow` | `scaleUp.stabilizationWindowSeconds` | int32，可选 | `60` |
| `scaleupcooldown` | `scaleUp.periodSeconds` | int32，可选 | `900` |
| `scaleuptolerance` | `scaleUp.tolerance` | Quantity，可选 | `"0.1"` |
| `scaledownstabilizationwindow` | `scaleDown.stabilizationWindowSeconds` | int32，可选 | `1800` |
| `scaledowncooldown` | `scaleDown.periodSeconds` | int32，可选 | `1800` |
| `scaledowntolerance` | `scaleDown.tolerance` | Quantity，可选 | `"0.1"` |
| `cooldownperiod` | `scaleToZero.cooldownPeriodSeconds` | int32，可选 | `1800`；仅 `minReplicas=0` |
| `initialcooldownperiod` | `scaleToZero.initialCooldownPeriodSeconds` | int32，可选 | `1800`；仅 `minReplicas=0` |

这里将普通 cooldown 改名为 `periodSeconds`，是因为当前实现实际写入 HPA 的 `behavior.scaleUp/scaleDown.policies[].periodSeconds`，并固定 `type: Pods, value: 1`。它表示限制副本变化速率的策略时间窗口，不是 KEDA 控制 `1 -> 0` 的 cooldown，也不是简单的“每次伸缩后 sleep”。

### 3.2 每个 metric 的 9 个成员

| 旧 metrics 成员 | 建议字段 | 类型与规则 |
| --- | --- | --- |
| `name` | `name` | string，必填，Prometheus metric 名 |
| `type` | `type` | enum，必填：`gauge`、`histogram` |
| `source` | `source` | enum：`modelpod`、`epp`；默认 `modelpod` |
| `upthreshold` | `upThreshold` | 可选数值字符串 |
| `downthreshold` | `downThreshold` | 可选数值字符串 |
| `activationthreshold` | `activationThreshold` | 可选数值字符串，用于 `0 -> 1` |
| `deactivationthreshold` | `deactivationThreshold` | 可选数值字符串，参与 `1 -> 0` |
| `aggregation` | `aggregation` | enum：`sum`、`service-avg`、`windowed-avg` |
| `metriccachewindow` | `cacheWindowSeconds` | int32，可选；histogram 默认 `300` |

阈值建议使用 `*string` 表示十进制数，例如 `"0"`、`"0.5"`、`"10"`，通过 webhook 解析并检查有限数值。这样区分未设置与显式零，同时避免直接在公共 Go API 使用浮点字段。旧 metrics YAML 中的数值由兼容转换器转成同一内部数值表示。这不是把整个 metrics 再编码成字符串。

新 API 应对阈值接受的十进制/指数格式给出明确约束，不把任意表达式、Quantity 单位后缀或 `NaN`/`Inf` 当作阈值。该类型选择属于建议设计，并非现有 annotation 的类型。

聚合默认值保持现状：

- `modelpod + gauge`：`service-avg`。
- `epp + gauge`：`sum`。
- `histogram`：`windowed-avg`。

只允许 histogram 使用 `windowed-avg`；gauge 只能使用 `sum` 或 `service-avg`。`cacheWindowSeconds` 只适用于 histogram，必须大于零。

### 3.3 Go 类型轮廓

以下是类型轮廓，实际实现需补充注释、kubebuilder markers、enum 类型和校验。

```go
// InferenceSetSpec 中新增：
// +optional
Autoscaling *InferenceSetAutoscalingSpec `json:"autoscaling,omitempty"`

type InferenceSetAutoscalingSpec struct {
    Enabled       bool                           `json:"enabled"`
    MinReplicas   *int32                         `json:"minReplicas,omitempty"`
    MaxReplicas   *int32                         `json:"maxReplicas,omitempty"`
    CombinePolicy string                         `json:"combinePolicy,omitempty"`
    Metrics       []InferenceSetScalingMetric     `json:"metrics,omitempty"`
    ScaleUp       *InferenceSetScalingDirection   `json:"scaleUp,omitempty"`
    ScaleDown     *InferenceSetScalingDirection   `json:"scaleDown,omitempty"`
    ScaleToZero   *InferenceSetScaleToZero         `json:"scaleToZero,omitempty"`
}

type InferenceSetScalingDirection struct {
    StabilizationWindowSeconds *int32             `json:"stabilizationWindowSeconds,omitempty"`
    PeriodSeconds              *int32             `json:"periodSeconds,omitempty"`
    Tolerance                  *resource.Quantity `json:"tolerance,omitempty"`
}

type InferenceSetScaleToZero struct {
    CooldownPeriodSeconds        *int32 `json:"cooldownPeriodSeconds,omitempty"`
    InitialCooldownPeriodSeconds *int32 `json:"initialCooldownPeriodSeconds,omitempty"`
}

type InferenceSetScalingMetric struct {
    Name                  string  `json:"name"`
    Type                  string  `json:"type"`
    Source                string  `json:"source,omitempty"`
    UpThreshold           *string `json:"upThreshold,omitempty"`
    DownThreshold         *string `json:"downThreshold,omitempty"`
    ActivationThreshold   *string `json:"activationThreshold,omitempty"`
    DeactivationThreshold *string `json:"deactivationThreshold,omitempty"`
    Aggregation           string  `json:"aggregation,omitempty"`
    CacheWindowSeconds    *int32  `json:"cacheWindowSeconds,omitempty"`
}
```

注意：

- 不给外层 `autoscaling` 自动默认 `{}`。外层对象是否存在决定是否回退旧 annotations。
- 可选数字和阈值使用指针，保留 absent 与 zero 的差别。
- `scaleUp` 与 `scaleDown` 共用类型，但方向默认值不同；默认逻辑应在父对象中按方向处理。
- 聚合、histogram 缓存窗口和 scale-to-zero cooldown 依赖上下文，不能无条件 schema default。
- 可以将 metrics 定义为按 `name` 唯一的 list-map；即使如此仍需校验名称转换后的公式变量冲突。
- `enabled: false` 时允许省略 metrics 和副本上限，保证只设置禁用开关即可退出自动伸缩。已提供字段的结构/类型仍需合法。

## 4. 用户配置示例

以下均为新 API 的设计示例，只展示已有 InferenceSet 的 spec 片段，不能直接应用到尚未升级的集群。

### 4.1 常规扩缩容

```yaml
spec:
  autoscaling:
    enabled: true
    minReplicas: 1
    maxReplicas: 8
    combinePolicy: AND
    metrics:
      - name: vllm:num_requests_waiting
        type: gauge
        source: modelpod
        aggregation: service-avg
        upThreshold: "10"
        downThreshold: "2"
    scaleUp:
      stabilizationWindowSeconds: 60
      periodSeconds: 900
      tolerance: "0.1"
    scaleDown:
      stabilizationWindowSeconds: 1800
      periodSeconds: 1800
      tolerance: "0.1"
```

使用默认行为时，最小配置可缩减为：

```yaml
spec:
  autoscaling:
    enabled: true
    maxReplicas: 8
    metrics:
      - name: vllm:num_requests_waiting
        type: gauge
        upThreshold: "10"
        downThreshold: "2"
```

阈值仅用于说明结构，不是所有模型或流量下的推荐生产配置。

### 4.2 缩容到零

在配置中设置：

```yaml
spec:
  autoscaling:
    enabled: true
    minReplicas: 0
    maxReplicas: 8
    scaleToZero:
      cooldownPeriodSeconds: 1800
      initialCooldownPeriodSeconds: 1800
    # metrics 必须另行配置，满足下面的 EPP 激活和 modelpod 安全缩容条件。
```

上面的片段刻意省略 metrics，因此不是完整有效的启用配置。仅修改 `minReplicas: 0` 不足以实现安全的零副本伸缩，还需要：

- 至少一个 EPP metric 提供成对的 activation/deactivation threshold，零副本时仍能观察激活信号。
- 至少一个 modelpod metric 提供 deactivation threshold，确保后端未完成工作参与缩到零判断。
- EPP 指标名称与其语义应以实际部署暴露的指标为准，不能假定任意 gauge 都适合作为唤醒信号。

## 5. 必须保留的行为和校验

### 5.1 最大副本数与节点预算

当前实现的优先级是：

```text
如果 spec.nodeCountLimit != 0：
    从 Workspace 中找到第一个非零 status.targetNodeCount
    未找到时等待并重试
    effectiveMax = floor(nodeCountLimit / targetNodeCount)
    将结果限制到 [1, MaxInt32]
否则：
    使用 max-replicas
```

启用时必须提供 `maxReplicas` 或可用于推导的 `nodeCountLimit`。现有 controller 的配置校验会拒绝两者都没有的情况；不能把内部 helper 的 fallback=1 当成对用户的默认承诺。

**现有行为是 nodeCountLimit 优先，不是取两个上限的最小值。** 两者同时存在时，annotation 上限仍会被校验，但最终有效上限由节点预算决定。

第一阶段保持现状：

- `maxReplicas >= 1`；存在时不得小于 `minReplicas`。
- 动态推导的 `effectiveMax` 也不得小于 `minReplicas`。
- API admission 校验静态关系；依赖 Workspace status 的有效上限仍由 reconciler 校验。
- 不为 `maxReplicas` 默认填入 `1`。
- 将来若改成 `min(maxReplicas, 节点预算推导值)`，必须作为独立行为变更。

还需要回归验证从零恢复时 Workspace 节点数信息的可用性；第一阶段不以字段迁移名义悄悄更换推导算法。

### 5.2 普通伸缩与零副本规则

| 场景 | 校验或行为 |
| --- | --- |
| `minReplicas >= 1` | 每个 metric 必须有成对的 up/down threshold；拒绝 activation/deactivation 字段和 scaleToZero 配置 |
| `minReplicas = 0` | up/down 可以不配，但不能只配一个 |
| activation threshold | 只能配置在 EPP 来源上，并且同一 metric 必须配置 deactivation threshold |
| 全局激活条件 | 至少一个带 activation threshold 的 EPP metric |
| 全局安全缩容条件 | 至少一个带 deactivation threshold 的 modelpod metric |
| 阈值顺序 | `downThreshold <= upThreshold`；成对时 `deactivationThreshold <= activationThreshold` |

保留现有组合语义：

- 普通 scale-up：readiness gate 就绪，并且所有参与普通扩缩容的 metrics 严格高于 up threshold。
- 普通 scale-down：所有参与普通扩缩容的 metrics 严格低于 down threshold；当前实现并不由 readiness gate 阻止普通缩容。
- 从零激活：activation 条件使用 **OR**，比较为严格 `>`。
- 缩到零：deactivation 条件使用 **AND**，比较为 `<=`。
- 在零副本模式中，deactivation 分支优先于普通伸缩分支。
- `combinePolicy: AND` 不意味着把上述激活 OR 改为 AND。
- 普通公式的 grow/shrink/hold 比率保持 `2.0 / 0.5 / 1.0`，HPA 策略保持每个窗口最多增减一个副本。

### 5.3 Admission 校验

建议使用 OpenAPI/CEL 处理结构、enum 和简单跨字段关系，webhook 处理字符串数值解析、条件默认值和复杂关联校验。

| 字段或约束 | 规则 |
| --- | --- |
| `minReplicas` | 非负 int32 |
| `maxReplicas` | 正 int32；有效上限不小于 minimum |
| stabilization window | 0–3600 秒 |
| HPA `periodSeconds` | **1–1800 秒** |
| KEDA scale-to-zero cooldown | 非负 int32，不套用 HPA 的 1800 秒上限 |
| tolerance | 非负合法 Quantity；与目标 Kubernetes 的按方向 tolerance 支持情况匹配 |
| thresholds | 有限数值；拒绝 NaN、Inf 和任意表达式 |
| cache window | 仅 histogram；大于零 |
| metric identity | 名称非空；转换为公式变量后不能重复或占用内部保留名称 |
| aggregation | 与 source/type 的支持矩阵一致 |

现有代码的普通 cooldown parser 仅检查非负 int32，没有完整约束 HPA policy 的 1–1800 秒范围。新 API 应补齐这个校验，避免 InferenceSet 已接受、HPA 却无法创建。

旧 annotation 解析兼容逻辑不应顺便被全面重写。例如非法 min-replicas 在旧实现中有 fallback 行为，新 API 可以严格拒绝，但应明确区分新 API 校验与旧配置兼容。

## 6. 配置来源与兼容策略

采用“整个对象优先”，不要逐字段混合：

```text
如果 spec.autoscaling != nil：
    只使用 spec.autoscaling
否则：
    解析旧 scaledobject.kaito.sh/* annotations
```

特别是：

```yaml
spec:
  autoscaling:
    enabled: false
```

必须覆盖旧的 `auto-provision: "true"`，触发现有的自动伸缩清理逻辑。只删除本控制器拥有的 ScaledObject，不能删除用户手工创建的对象。

推荐：

1. 两种配置同时存在时记录 Event/日志，说明新对象整体优先；不合并旧字段补全新字段。
2. 当新对象存在时，不因已忽略的旧 annotations 无效而阻止新配置生效。
3. 禁用后保留当前副本数，不隐式恢复某个历史固定值；如要固定数量，由用户显式设置 `spec.replicas`。
4. 旧 annotations 至少保留一个明确的弃用窗口；移除时间单独公告。
5. 不自动回写 annotations，也不要求用户在第一次升级时立刻删除旧配置。
6. 提醒用户：删除 `spec.autoscaling` 会重新启用 annotation fallback；迁移完成后应移除旧 autoscaling annotations，避免意外重新激活。

建议内部数据流：

```text
spec.autoscaling ---------------------+
                                    |
旧 annotations -> Legacy adapter ----+--> EffectiveAutoscalingConfig
                                             |
                                             v
                                     Validate / Resolve
                                             |
                                             v
                                      ScaledObject Builder
```

API 类型放在 KAITO，scaler 依赖升级后的 KAITO API。KAITO admission 不应反向依赖整个 scaler repo，避免循环依赖；校验归属需要明确，必要时将可复用部分放在 KAITO API 附近的轻量包。

## 7. 代码改动范围

### 7.1 KAITO API 与 CRD

重点位置：

- `api/v1beta1/inferenceset_types.go`：增加 `Autoscaling` 以及相关类型。
- `api/v1beta1/inferenceset_validation.go`：Create 和 Update 均执行 autoscaling 校验。
- `api/v1beta1/inferenceset_default.go`：只对已存在的 autoscaling 对象做所需默认处理。
- `api/v1alpha1/`：同步对应字段或实现明确的无损转换。
- `config/crd/bases/kaito.sh_inferencesets.yaml`。
- `charts/kaito/workspace/templates/kaito.sh_inferencesets.yaml`。
- DeepCopy 生成文件、API 测试和示例。

当前 v1alpha1 与 v1beta1 均 served，v1beta1 为 storage。只更新 v1beta1 而忽略旧版本读写，存在配置丢失风险；建议两版保持该新增子结构一致，并增加 round-trip 测试。

使用仓库现有生成流程：

```sh
make generate manifests
```

### 7.2 Scaler controller 与 builder

重点位置：

- `pkg/controllers/autoprovision/auto_provision_controller.go`：解析配置来源、启用判断、副本上限、更新事件过滤和清理。
- `pkg/scaledobject/provisioner.go`：从统一配置生成 ScaledObject，而不是让 builder 只接受 annotations。
- `pkg/constants/constants.go`：保留兼容期需要的旧 key，不新增替代 annotation。
- `go.mod` / `go.sum`：升级 KAITO API 依赖到包含新字段的版本。
- 原有 annotation、builder、controller tests：增加两种输入的等价性测试。

Update predicate 必须检测 `spec.autoscaling` 的语义变化。仅监听原来的 annotation 前缀和 `nodeCountLimit` 会漏掉新配置更新。可显式比较 autoscaling 子对象，避免仅依赖 generation 导致每次 HPA 更新 replicas 都做不必要的配置同步。

### 7.3 现有控制器的交互

- InferenceSet 已经有 scale subresource，无需新建副本控制通道。
- GitOps/用户管理 `spec.autoscaling`；KEDA/HPA 管理动态 `spec.replicas`。避免 GitOps 持续将 replicas 改回固定值。
- 当前 `ComputeInferenceSetHash` 对整个 spec 求 hash。新增 autoscaling 后，仅调整伸缩策略也会改变该 hash；需要审视 ControllerRevision 的用途，避免不必要的 revision churn，并测试不会触发模型重建。是否排除该字段应作为明确实现决定，不能直接假定现有 hash 只包含 template。
- MultiRoleInference 当前在 role.replicas 非 nil 时会写子 InferenceSet 的 replicas。使用自动伸缩时需避免这个固定副本值与 HPA 竞争。
- 若将来要从 MultiRoleInference 声明每个角色的 autoscaling，属于父 API 的额外透传设计，不计入本提案的 13 项迁移能力。

## 8. 实施与发布顺序

建议拆分为三个阶段：

### 阶段一：KAITO API

- 增加新类型、schema、defaults、Create/Update 校验与双版本支持。
- 更新 CRD/Helm/DeepCopy 与 API 测试。
- 发布包含新字段的 KAITO API 版本。
- 保持未配置 autoscaling 的现有对象行为不变。

### 阶段二：Scaler 双读

- 升级 KAITO API 依赖。
- 新 API 与旧 annotations 统一到内部配置。
- 更新 predicate、builder、事件和清理逻辑。
- 确认等价输入生成等价 ScaledObject。

### 阶段三：用户迁移

- 提供新旧配置对照、默认值、优先级和弃用说明。
- 先部署支持新字段的 KAITO CRD/API，再部署双读 scaler，确认两个组件均支持后才写入新字段。
- 分批迁移 workload；观察 HPA、ScaledObject 和 InferenceSet 副本变化。
- 新配置验证成功后移除旧 autoscaling annotations。

回滚需要谨慎：旧 scaler 不读取新字段；旧 CRD 可能删除未知字段。回滚前应先生成对应旧 annotations，并按配置来源优先级切换回旧入口，再降级组件。不能仅降级镜像并假定新配置继续生效。

## 9. 验证与验收清单

本文是设计文档；以下为后续实现的验收要求，不代表已完成实现测试。

### API 校验

- [ ] `kubectl explain inferenceset.spec.autoscaling` 可用。
- [ ] Create/Update 对非法副本范围、时间窗口、阈值组合、source/type/aggregation 组合均拒绝。
- [ ] absent 与显式零区分正确；minReplicas=0、threshold=0 不被默认覆盖。
- [ ] 禁用对象允许只设置 `enabled: false`。
- [ ] v1alpha1/v1beta1 round-trip 不丢新字段。
- [ ] schema/defaulting 不自动创建外层 autoscaling 对象。

### Controller 与兼容

- [ ] 同一语义的新字段和旧 annotations 生成等价 ScaledObject。
- [ ] 单独修改 metric、threshold、时间窗口或 enabled 能触发 reconcile。
- [ ] 新字段整体优先，不从旧 annotation 补齐缺项。
- [ ] 显式 disabled 覆盖旧 enabled annotation，并只清理 controller-owned ScaledObject。
- [ ] nodeCountLimit 优先级、动态上限与 min/max 校验不变。
- [ ] 无可用 targetNodeCount 时按预期等待和恢复。
- [ ] 只改 autoscaling 不重建模型 Workspace；revision/hash 行为可解释。
- [ ] MRI/GitOps 不与 HPA 持续争抢 replicas。

### 伸缩行为

- [ ] 常规 scale-up/scale-down 保留 AND 组合与各自边界比较。
- [ ] scale-up readiness gate 行为不变。
- [ ] 零副本激活为 OR，安全缩到零为 AND。
- [ ] 无 EPP activation 或无 modelpod deactivation 时拒绝零副本配置。
- [ ] 保留 HPA 每策略窗口最多变化一个副本的限制。
- [ ] 实际目标 Kubernetes/KEDA 版本支持所使用的 HPA tolerance 字段。

## 10. 源码参考

以下链接固定到本次核对版本，避免未来 master 变化导致提案依据漂移。

- [用户 annotation 常量](https://github.com/kaito-project/keda-kaito-scaler/blob/a85699d/pkg/constants/constants.go#L18-L65)
- [Metric 输入结构](https://github.com/kaito-project/keda-kaito-scaler/blob/a85699d/pkg/scaledobject/provisioner.go#L318-L346)
- [默认值、解析、校验、公式与 ScaledObject 构造](https://github.com/kaito-project/keda-kaito-scaler/blob/a85699d/pkg/scaledobject/provisioner.go)
- [Auto-provision controller、副本上限与配置校验](https://github.com/kaito-project/keda-kaito-scaler/blob/a85699d/pkg/controllers/autoprovision/auto_provision_controller.go)
- [InferenceSet v1beta1 API 和 scale subresource](https://github.com/kaito-project/kaito/blob/7c85957/api/v1beta1/inferenceset_types.go)
- [InferenceSet 现有 admission 校验](https://github.com/kaito-project/kaito/blob/7c85957/api/v1beta1/inferenceset_validation.go)
- [InferenceSet 双版本 CRD](https://github.com/kaito-project/kaito/blob/7c85957/config/crd/bases/kaito.sh_inferencesets.yaml)
- [InferenceSet spec hash](https://github.com/kaito-project/kaito/blob/7c85957/internal/inferenceset/inferenceset.go#L203-L228)
- [MultiRoleInference 子资源协调](https://github.com/kaito-project/kaito/blob/7c85957/internal/controller/multiroleinference/controller.go)
- [Kubernetes HPA 时间窗口校验](https://github.com/kubernetes/kubernetes/blob/v1.36.6/pkg/apis/autoscaling/validation/validation.go)

## 11. 最终建议

第一版完整承接现有 **13 项 annotation 能力**，通过一个 `spec.autoscaling` 子对象和每个 metric 的 **9 个成员**提供结构化 API。重点是类型、默认值、admission 校验、双版本支持与 annotation 兼容迁移。

不要在同一次迁移中更换伸缩算法、改变 nodeCountLimit 优先级或开放任意 KEDA 配置。先建立稳定的 API 边界，再单独讨论 polling interval、自定义步长和其他组合策略。
