# KAITO MRI 单节点自动供给与 P/D 共置设计

**状态：设计方案，尚未实现；没有完成 GPU 部署、同节点 KV transfer 或性能验证。**

分析日期：2026-12-18。源码核查基线：[KAITO `45a07b2067bd57eb234c10979fec3a18a977fa5f`](https://github.com/kaito-project/kaito/tree/45a07b2067bd57eb234c10979fec3a18a977fa5f)。本文描述该快照中的现有行为和建议改造，不表示任何已发布版本已支持新 API；实施前需要重新核对目标分支、CRD 和实际使用的 provisioner。

## 1. 目标与非目标

目标是：**一个 MultiRoleInference（MRI）自动新建一台多卡 GPU 节点，MRI 下所有 P/D InferenceSet 的所有 Workspace 都运行在这台节点上，各实例申请不同的完整 GPU。**

```text
MultiRoleInference
├── 统一申请并管理一台新 GPU Node
├── Prefill InferenceSet
│   └── Prefill Workspace(s) ──────┐
└── Decode InferenceSet           ├── 同一台新建 GPU Node
    └── Decode Workspace(s) ──────┘
```

这里的“所有 InferenceSet 跑在一台节点上”，准确地说，是这些 InferenceSet 管理的推理 Workspace / Pod 共置。MRI、InferenceSet 是 API 对象；Gateway、EPP 等路由组件不要求运行在该 GPU 节点上。

约束：

- 保留自动供给，不要求用户预先创建 BYO 节点，也不复用碰巧匹配标签的现有节点。
- SingleNode 模式是一台节点的容量和生命周期契约，不只是调度偏好。
- 配置或扩容超过单机容量时，明确报告容量不足，不能静默创建第二台节点。
- 每个 Workspace 独立加载模型和维护 KV cache；不承诺模型权重或显存自动共享。
- 不实现单张 GPU 的 time-slicing、MPS 或 MIG；不保证 GPU 拓扑最优，也不承诺性能提升。
- 第一版不支持跨节点模型并行、独立子 InferenceSet HPA、无额外容量的 surge 升级或在线切换节点 SKU。
- 原有 MRI 默认行为保持不变，只有显式选择新模式才启用本设计。

## 2. 当前实现为什么不能直接满足

[官方 P/D 文档](https://kaito-project.github.io/kaito.sh/prefill-decode-disaggregation/)描述了 MRI 自动生成两个 role 的 InferenceSet，并配置 P/D 路由的使用方式。但在本次源码快照中，节点分配仍以 Workspace 为管理单位。

| 层面 | 已核查的现有行为 | 对单节点 MRI 的影响 |
| --- | --- | --- |
| MRI API | role 提供 instanceType、replicas、runtimeConfig，未暴露 partition 或共享节点分配 | 不能直接表达单节点共享资源 |
| MRI controller | reconcile 子 InferenceSet 时，重新构造 Resource，当前只填 InstanceType | 手工 patch 子资源不是持久方案 |
| 自动供给 | NodeClaim / NodePool 的选择、命名或标签关联 Workspace | 多个 Workspace 会分别管理节点 |
| 节点查询与放置 | WorkspaceNodeSelector 合并用户 selector 和 provisioner 的 Workspace 归属条件 | 共用一个用户标签不足以共享节点 |
| accelerator partition | Workspace / InferenceSet 已有按完整 GPU 数分配的基础能力，但当前校验限制在 BYO 路径 | 可复用资源生成逻辑，不能直接套用到自动供给 |
| Workspace GC | 删除 Workspace 时调用 provisioner.DeleteNodes | 共用节点后，子资源删除可能误删其他角色的容量 |

因此，修改 tensor-parallel-size、gpu-memory-utilization、node selector 或只给 MRI 增加 partition 透传，都不能单独解决这个需求。

关键源码：

- [MRI API](https://github.com/kaito-project/kaito/blob/45a07b2067bd57eb234c10979fec3a18a977fa5f/api/v1alpha1/multiroleinference_types.go)
- [MRI controller：子资源生成与 GC](https://github.com/kaito-project/kaito/blob/45a07b2067bd57eb234c10979fec3a18a977fa5f/internal/controller/multiroleinference/controller.go)
- [NodeProvisioner 接口](https://github.com/kaito-project/kaito/blob/45a07b2067bd57eb234c10979fec3a18a977fa5f/internal/nodeprovision/provisioner.go)
- [Workspace 节点 selector](https://github.com/kaito-project/kaito/blob/45a07b2067bd57eb234c10979fec3a18a977fa5f/internal/nodeprovision/nodes.go)
- [Workspace GC](https://github.com/kaito-project/kaito/blob/45a07b2067bd57eb234c10979fec3a18a977fa5f/internal/controller/workspace/workspace_gc_finalizer.go)

## 3. 建议 API：SingleNode placement

**以下是拟新增 API 示例，不是当前可直接 apply 的配置。** 字段命名和默认值需要在实现时经过 API review；模型、secret 和 runtime ConfigMap 也需实际存在。

```yaml
apiVersion: kaito.sh/v1alpha1
kind: MultiRoleInference
metadata:
  name: pd-single-node
spec:
  labelSelector:
    matchLabels:
      app: pd-single-node
  model:
    name: meta-llama/Llama-3.1-8B-Instruct
    modelAccessSecret: hf-token
  placement:
    mode: SingleNode
    instanceType: <8-GPU-SKU>
  roles:
    - type: prefill
      replicas: 1
      partition:
        mode: accelerator
        count: 2
      runtimeConfig: prefill-config
    - type: decode
      replicas: 2
      partition:
        mode: accelerator
        count: 2
      runtimeConfig: decode-config
```

对应布局：

```text
新建的 8-GPU Node
├── Prefill Workspace 0：2 GPU
├── Decode  Workspace 0：2 GPU
├── Decode  Workspace 1：2 GPU
└── 剩余：2 GPU（尚未承诺用于升级或其他实例）
```

建议校验规则：

1. placement 未设置时，使用原有行为，不隐式改变现有 MRI 的节点归属。
2. SingleNode 必须指定 GPU SKU，由 placement.instanceType 统一决定；拒绝 role 级 instanceType，避免双重配置来源。
3. 每个 role 显式指定正整数 replicas，以及 mode=accelerator、正整数 count；count 表示每个 Workspace 的 GPU 数。
4. 第一版要求节点自动供给和 accelerator 能力已启用；BYO provisioner 或尚未适配的后端返回明确的不支持错误，不能静默退化。
5. 所有实例必须在一台节点内运行。模型需要跨节点并行，或者 runtime 配置与分配的 GPU 数不兼容时，返回明确错误。
6. placement 模式、SKU、GPU partition 在分配建立后先按不可变处理；需要改变时重建 MRI。replicas 可在统一预算内修改。

placement 与 P/D autoscaling policy 是两个独立维度。将来即使接入 Coordinated scaling，SingleNode 的容量上限也不能被 scaler 绕过。

## 4. 管理单位从 Workspace 提升到 MRI

### 4.1 新的职责划分

```text
现有：MRI → InferenceSet → Workspace → 为自己管理节点

建议：MRI ─────────────────────────→ 管理共享节点分配
       └→ InferenceSet → Workspace → 消费共享节点上的 GPU
```

MRI 是共享节点目标状态的唯一写入者。底层 provisioner 仍负责与云资源交互，但不能让每个子 Workspace 各自驱动同一份共享容量。

建议提取与 Workspace 解耦的共享节点请求 / 接口，包含 owner namespace/name/UID、allocation identity、SKU、目标节点数（固定为 1）和后端配置。不要创建一个假的 Workspace 来复用旧接口，也不要把其中一个真实 P/D Workspace 选为节点 owner。

第一版可以将 allocation 状态保存在 MRI status 中，不强制引入新 CRD；但仍需独立的 allocation 标识，使节点替换、控制器重启和同名 MRI 重建可以被区分。若后续抽象独立 allocation CRD，应另行评审，不能只为第一版扩大范围。

### 4.2 两种后端

| 后端 | 建议 SingleNode 行为 |
| --- | --- |
| Azure GPU provisioner | 为 MRI allocation 幂等管理一个有效 NodeClaim，不再按每个 Workspace 创建 |
| Karpenter | 为 MRI allocation 管理一个 static NodePool，replicas=1，而不是每个 Workspace 一个 NodePool |

创建操作需要确定性身份、UID 核对、冲突重试和创建期去重；仅靠 list 后判断数量不能防止并发重复创建。不能把部分 GPU 请求直接当作节点物理配置，也不能复用现有“匹配 BYO 节点抵扣供给数量”的路径。

后端实现必须显式配置或处理 drift、过期与替换行为。单独把 NodePool.replicas 设为 1，并不自动证明任意故障或维护期间只存在一个物理节点。

源码参考：[Azure GPU provisioner](https://github.com/kaito-project/kaito/blob/45a07b2067bd57eb234c10979fec3a18a977fa5f/internal/nodeprovision/gpu-provisioner/gpu_provisioner.go)、[Karpenter provisioner](https://github.com/kaito-project/kaito/blob/45a07b2067bd57eb234c10979fec3a18a977fa5f/internal/nodeprovision/karpenter/provisioner.go)、[Karpenter NodePool 构造](https://github.com/kaito-project/kaito/blob/45a07b2067bd57eb234c10979fec3a18a977fa5f/internal/nodeprovision/karpenter/nodepool.go)。

### 4.3 正常 reconcile

```text
校验 MRI 配置与目标容量
  → 确保 allocation identity 已持久化
  → 确保共享节点资源存在且归属正确
  → 等待 Node Ready、device plugin 和 GPU allocatable 就绪
  → 创建/更新子 InferenceSet，透传共享分配引用和每副本 GPU 配额
  → Workspace 生成推理工作负载
  → 汇总节点、角色和 MRI readiness
```

这是逻辑流程，等待必须通过状态和 watch/requeue 实现，不能在 reconcile 中长时间阻塞。

建议状态至少区分配置无效、容量不足、节点供给中、节点未就绪和推理未就绪；记录活动 allocation 标识、NodeClaim/NodePool 引用及节点引用。字段和 condition 名称均需实现时定义，不能将节点 Ready 等同于模型或 P/D 请求 Ready。

## 5. 子资源引用、selector 与隔离

### 5.1 受控共享分配引用

在 InferenceSet.template.resource 和 Workspace.resource 中增加共享分配引用，随父子链路传递。建议包含 MRI 名称、MRI UID 和 allocation 标识；引用只能解析到同 namespace 的父 MRI。

必须核对实际 ownerReferences、UID 和 allocation 状态，不能仅凭用户添加标签就授予共享模式。引用的写入权限与 admission 校验需要纳入设计，避免无关工作负载借用其他 MRI 的节点。

子 Workspace 在受管共享模式下：

- 不运行自己的节点创建、删除、缩容、drift 或替换操作。
- 从共享分配读取有效 SKU、节点就绪状态和放置约束。
- 仍管理自己的模型、StatefulSet、Service 和推理健康状态。
- 每个 Workspace 使用一个节点，不应将“运行需要一个节点”再次解释为“为自己创建一个节点”。

因此，node estimator、TargetNodeCount、NodeCountLimit 和相关状态统计都需要审核：同一个共享节点不能按 Workspace 数重复计费或重复触发供给。

### 5.2 节点身份与 role 标签分离

建议节点使用 role-neutral 标签，例如以下**拟新增标签**：

```yaml
kaito.sh/node-allocation-uid: <allocation-id>
```

所有消费该 allocation 的工作负载使用同一放置约束，替代原有 Workspace 独占节点条件。该选择逻辑必须同时用于 Pod 放置、节点列表查询、readiness 和状态汇总。

Prefill/Decode 标签仍保留在 Pod / Workspace 上供路由发现使用，不能复制成共享节点身份：同一个节点无法在同一标签键上同时具有 prefill 与 decode 两个值。

InferenceSet 的 workload selector 与 node selector 必须显式分离，避免原有自动供给路径把 role-specific selector 回退成节点条件。必要时为节点添加 allocation 专属 taint，并给子 Pod 添加对应 toleration；系统 DaemonSet 所需容忍也要验证。这是调度隔离，不应被描述为对具有任意 toleration/节点修改权限的租户提供安全边界。

## 6. GPU 配额与运行时

复用现有 accelerator partition 的资源生成与 GPU 配置缩放能力，但将允许条件从“仅 BYO”扩展为：

```text
BYO + accelerator partition
或
已验证的 MRI SingleNode 共享分配 + accelerator partition
```

不能全局删除 BYO 限制，也不能连带放开所有 MIG / 普通 Workspace 的自动供给行为。

创建前应根据指定 SKU 做静态校验，不能要求新节点已经存在才能通过 admission。节点创建后再检查实际 GPU allocatable、设备类型和容量；不匹配时报告错误，不扩出第二台节点补足。

例如 count=2 的推理容器应请求：

```yaml
resources:
  requests:
    nvidia.com/gpu: 2
  limits:
    nvidia.com/gpu: 2
```

scheduler 和 device plugin 分配实际设备，无需给 P/D 手工设置 GPU 编号。该语义以独立完整 GPU 的设备暴露方式为前提，不能在启用 time-slicing 的节点上把逻辑资源数量误当作独立物理 GPU 数。

GPU 配额还必须同步进入模型容量估算、有效 GPUConfig 和 runtime 并行度配置；用户的 TP/PP 配置应校验兼容性，不能只改 Pod 的 GPU limit。每个实例需要分别容纳模型权重、运行时开销和 KV cache，不能仅检查节点总显存。

参考：[accelerator 示例](https://github.com/kaito-project/kaito/blob/45a07b2067bd57eb234c10979fec3a18a977fa5f/examples/inference/kaito_workspace_accelerator.yaml)、[Workspace validation](https://github.com/kaito-project/kaito/blob/45a07b2067bd57eb234c10979fec3a18a977fa5f/api/v1beta1/workspace_validation.go)、[推理配置生成](https://github.com/kaito-project/kaito/blob/45a07b2067bd57eb234c10979fec3a18a977fa5f/internal/inference/preset_inferences.go)。

## 7. 全局容量与扩缩容

设 role i 的目标副本数为 r_i，每个 Workspace 的 GPU 数为 g_i，节点可供该 allocation 使用的完整 GPU 数为 G：

```text
目标 GPU 需求 D = Σ(r_i × g_i)
有效配置要求 D ≤ G
```

示例：P=1、D=2，各实例 2 GPU，则目标需求为 1×2 + 2×2 = 6 GPU。若将 decode 扩为 4 个实例，则需要 10 GPU，不能放入 8-GPU 节点。

此外要检查 CPU、内存、Pod 数、存储及系统 DaemonSet 开销。剩余 GPU 不代表所有其他资源也充足。

第一版建议由 MRI 唯一管理两个 role 的 replicas：

- 显式设置 replicas，不启用 nil 表示的外部 replica ownership。
- 不支持子 InferenceSet 独立 HPA、KEDA 或绕过 MRI 的 /scale 写入；受管字段变更应在相关 admission 路径校验，不能仅等父控制器之后覆盖。
- 扩容前统一检查所有 role 的预算，并串行协调影响容量的执行。
- 达到容量上限时保持已有健康实例，记录容量不足原因，不自动改变 P:D 比例、不新建第二台节点。

只在单个对象 admission 时读取兄弟对象并计算一次总数，不能保证并发正确性。allocation owner 必须统一管理目标和执行，控制器重启后可从持久状态与实际工作负载恢复。

还要区分：目标需求、已提交但尚未运行的实例、运行中的实例，以及正在终止但尚未释放 GPU 的实例。即使目标总量不变，从 P 侧释放 GPU 再给 D 侧使用，也必须等旧 Pod 真正退出。更新写入不是原子跨对象事务，不能把已请求删除视为资源已回收。

## 8. 升级、故障恢复与删除

### 8.1 升级

当前 InferenceSet 支持 surge 升级，先让新 Workspace Ready 再删除旧实例。满配单节点无法容纳该重叠，可能永久 Pending。

第一版只支持受控的无额外副本 / in-place 升级，明确接受模型重载期间的可用性下降。并发 role 更新也应由 allocation owner 协调。若以后支持 surge，需要显式预留并全局核算 headroom，而不是仅看期望 replicas 的 GPU 总数。

### 8.2 节点替换

共享节点是共同故障域，一次节点故障会同时影响 P 和 D，不能承诺高可用。

第一版采用 break-before-make：停止旧分配接流量并完成必要 fencing/退出，确认旧节点资源按后端语义清理后，再创建并启用新分配。旧节点失联时，仅删除 Kubernetes Node 对象不等于旧 VM 已停止；需要后端生命周期证据或明确的人工恢复状态。

使用新 allocation generation/identity 隔离替换前后的资源。后端 drift、过期、自动修复和节点 selector 必须服从这一流程，不能由各 Workspace 独立发起替换，也不能让两批 P/D 同时落在新旧两台活动节点上。

### 8.3 删除

删除单个 Workspace 或缩容某个 role：只清理对应工作负载，不删除共享节点。

删除 MRI：

```text
停止新请求并执行有界 drain
  → 删除子 InferenceSet / Workspace
  → 等待所有消费 allocation 的 Pod 终止
  → 删除 MRI-scoped NodePool / NodeClaim，并等待后端清理完成
  → 移除 MRI finalizer
```

不能只等待 InferenceSet 对象消失就认为 GPU 已释放；需验证实际消费者已退出。drain 超时和不可达节点应报告明确状态，不能以无限等待或静默强制删除替代策略。

MRI 是 namespaced 资源，NodeClaim / NodePool 是 cluster-scoped 资源，不能直接给后者设置指向 MRI 的 ownerReference 来依赖 GC。应使用 UID 归属标签、显式 finalizer 和 watch/event 映射，并审核 RBAC。清理前必须核对完整归属和 UID，避免同名 MRI 重建或延迟清理误删新分配。

## 9. P/D 路由与兼容性

P/D role 标签、runtime ConfigMap、NIXL 配置、decode routing sidecar、InferencePool 和 EPP 发现路径仍保留。仅实现共置，不要求重写 EPP 选路算法，也不引入固定 P/D 实例配对。

但是“同节点”不等于 NIXL 会自动选择某种 NVLink / CUDA IPC 零拷贝路径。必须验证实际容器网络、设备隔离、传输后端和 vLLM 版本的兼容性，分别测试实际发生 prefill→decode KV transfer 的请求。

现有的多节点 MRI、独立 Workspace、BYO accelerator 和 MIG 行为应有回归测试。SingleNode 退出、SKU 修改和分配迁移第一版按重建处理，不尝试无停机自动迁移。

## 10. 建议代码修改清单

| 位置 | 修改内容 |
| --- | --- |
| api/v1alpha1/multiroleinference_types.go 及 admission | 新增 placement、role partition、状态与模式校验 |
| internal/controller/multiroleinference/controller.go | 单节点供给、预算、子资源投影、watch、替换与 GC |
| api/v1beta1/inferenceset_types.go、workspace_types.go | 新增受管共享分配引用，并在父子创建链路透传 |
| api/v1beta1/workspace_validation.go | 受控放开 managed SingleNode 的 accelerator 路径 |
| internal/controller/inferenceset/ | 审核共享引用透传、副本写入、升级与节点数量语义 |
| internal/controller/workspace/ | 跳过子级节点生命周期，使用共享节点状态，修正 finalizer |
| internal/nodeprovision/ | 提取 allocation-scoped 接口，适配 Azure/Karpenter 及 selector/status |
| internal/estimator/、internal/inference/ | 校验单机估算与每实例 GPU 配额、runtime 配置一致 |
| CRD、Helm、RBAC、controller wiring | 同步字段、权限、后端注入与事件处理 |
| 单元、envtest、E2E | 新模式验证及现有路径回归 |

推荐分步实施：先完成 API 与后端无关的 allocation 契约，再实现目标部署实际使用的一个 provisioner；未实现的后端明确拒绝。另一后端完成相同验收前，不宣传通用支持。

## 11. 验收清单

以下是**待执行的测试要求，不是已经通过的结果**。

| 场景 | 必须验证的结果 |
| --- | --- |
| 创建一个 MRI | 自动新建一台节点；不复用原有节点；两个 InferenceSet 的所有推理 Pod 位于同一 nodeName |
| 并发 reconcile / 控制器重启 | 不重复创建 NodeClaim / NodePool，不丢失 allocation identity |
| GPU 分配 | 各 Pod request/limit 等于 role.count；正常独立设备模式下设备集合不重叠 |
| selector | role 标签不变成互斥节点条件；readiness 与 Pod 放置使用相同 allocation |
| GPU 数足够但模型放不下 | 明确报模型/运行时容量问题，不按整台节点显存误判可用 |
| 超容量配置或扩容 | 明确失败或阻止执行；已有健康实例不受破坏；不创建第二台节点 |
| 并发 role 调整 / /scale 写入 | 唯一预算写入者有效，不超发配额，不出现父子抢写 |
| 终止中的旧 Pod | GPU 释放前不把其预算转给新实例 |
| 升级 | 无 surge headroom 时不进入永久 Pending，不借第二台节点 |
| 删除一个 Workspace / 缩容 | 只清理该消费者，共享节点和其他 role 保留 |
| 删除 MRI | 消费者退出后回收节点；finalizer 与云资源无泄漏 |
| 节点故障 / drift / 同名 MRI 重建 | 无双重活动分配；旧 UID 的事件和清理不影响新对象 |
| 实际 P/D 请求 | Prefill→Decode KV transfer 与生成正常；不能仅用 Pod Ready 代替 |
| 回归 | 默认多节点、独立 Workspace、BYO accelerator、MIG 行为不变 |

## 12. 结论

**将 SingleNode 定义成 MRI 级共享节点分配与生命周期模式，而不是 node affinity 选项。**

最小可交付范围是：指定一个 GPU SKU，MRI 自动新建并独占管理一台节点，所有 role 的 Workspace 按明确 GPU 配额运行，MRI 统一控制副本数和容量，禁止无预算 surge，并统一执行节点替换和回收。

已有 accelerator partition 可以减少资源生成方面的工作，但 Workspace 级节点归属、readiness、升级、drift 和 GC 不能原样复用。完成代码和真实 GPU 验证之前，本方案只是一份设计，不能视为已支持功能或性能结论。
