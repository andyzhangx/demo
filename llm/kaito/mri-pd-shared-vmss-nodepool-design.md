# KAITO P/D 共享 VMSS 节点池：自动创建与扩容设计

**状态：源码调研与设计建议。尚未实现共享池容量控制器，未进行 AKS/GPU 部署、InfiniBand 连通或性能验证。**

核对日期：2026-12-25。

- KAITO 当前实现基线：[`ef0ca5cc66d561582d99e166ad0b7d416ef85e4c`](https://github.com/kaito-project/kaito/tree/ef0ca5cc66d561582d99e166ad0b7d416ef85e4c)。
- 上一轮配置核对基线：KAITO v0.13.1 [`a7f7ce218d1b69ed2384182b26dcb74cd216f05d`](https://github.com/kaito-project/kaito/tree/a7f7ce218d1b69ed2384182b26dcb74cd216f05d)。托管 add-on 不一定提供相同版本、CRD 或 Helm 配置入口。
- Azure GPU Provisioner 基线：[`ede0c19d68ae25efb26538e4d0855fc50615a682`](https://github.com/Azure/gpu-provisioner/tree/ede0c19d68ae25efb26538e4d0855fc50615a682)。

这些是可复查的源码快照，不表示新增设计已成为已发布能力。实施前应重新核对实际安装版本和 Azure 支持边界。

## 1. 目标与核心结论

目标：**KAITO 为 Prefill/Decode 增加容量、创建新节点时，两侧 InferenceSet 管理的所有推理 Workspace/Pod 都使用同一个 AKS VMSS 型节点池；容量不足时扩容这个池，而不是为每个 Workspace 再创建一个池。** Gateway、EPP 等非 GPU 路由组件不要求放在该池。

结论分两层：

1. **复用已存在的节点池**：独立 InferenceSet 可使用 BYO provisioner，加上 `spec.template.resource.labelSelector` 限定到同一池。
2. **自动创建和扩容共享池**：现有默认“一 NodeClaim 一 agent pool”的模型不能直接满足。需要池级容量协调能力，汇总 P/D 两侧需求，并统一管理一个 AKS agent pool。

**相同 GPU SKU、相同标签、同一个 MRI，不等于相同 VMSS。调度约束解决“放在哪里”，容量管理解决“节点从哪里来”。**

本文与 [MRI 单节点自动供给与 P/D 共置设计](mri-single-node-provisioning-design.md) 的区别：该方案要求所有工作负载共置于一台节点；本文允许在同一个 VMSS 中增加多台节点。它也不替代 [MRI P/D autoscaling POC 计划](mri-pd-autoscaling-poc-implementation-plan.md) 中关于角色副本数所有权与扩缩容策略的设计。

## 2. 为什么默认自动供给不会共享一个 VMSS？

当前 Azure GPU Provisioner 的映射为：

```text
一个 NodeClaim
    ↓ 使用 NodeClaim.name 作为 agent pool 名称
一个 AKS agent pool / VMSS
    ↓ Count = 1
一个 GPU 节点
```

源码事实：

- [`Create`](https://github.com/Azure/gpu-provisioner/blob/ede0c19d68ae25efb26538e4d0855fc50615a682/pkg/providers/instance/instance.go#L76-L150) 使用 NodeClaim 名称创建 agent pool。
- [`newAgentPoolObject`](https://github.com/Azure/gpu-provisioner/blob/ede0c19d68ae25efb26538e4d0855fc50615a682/pkg/providers/instance/instance.go#L321-L368) 使用 VMSS 类型，节点数固定为 1。
- [`Delete`](https://github.com/Azure/gpu-provisioner/blob/ede0c19d68ae25efb26538e4d0855fc50615a682/pkg/providers/instance/instance.go#L178-L186) 删除整个对应 agent pool。

因此，Prefill 和 Decode 各自生成的多个 NodeClaim 不会自动进入同一个共享 VMSS。**不能仅把 `apName` 固定为一个公共名字，或只把 `Count` 从 1 改大**：实例/NodeClaim 对应关系、并发请求、providerID、删除和垃圾回收都需要重新设计，否则删除一个需求可能误删整个共享池。

## 3. 推荐架构：一个共享池，两个容量需求来源

```text
MultiRoleInference
├── Prefill InferenceSet
│   └── Prefill Workspaces ──┐
└── Decode InferenceSet     │
    └── Decode Workspaces ──┤
                            ▼
                 Shared-pool capacity controller
                 汇总 P + D 的目标容量与已有容量
                            │
                 创建一次 / 扩容同一个 AKS pool
                            ▼
                      h100pd node pool
                        一个 VMSS
                    ├── H100 node 1
                    ├── H100 node 2
                    ├── H100 node 3
                    └── 新增 H100 nodes
```

**Shared-pool capacity controller 是本文建议新增的组件/能力，不是当前 KAITO 已有的 CRD、Helm 开关或已验证的部署方案。**

建议先将职责解耦：

| 组件 | 职责 |
| --- | --- |
| MRI / InferenceSet | 管理角色及 Workspace 的目标副本数；保留明确的副本数写入权威 |
| KAITO workspace controller，BYO 模式 | 生成工作负载并限定到目标池，不为每个 Workspace 再创建节点 |
| 共享池容量控制器 | 汇总两侧的容量需求，创建一次共享 AKS pool，并负责扩容与安全缩容 |
| Kubernetes scheduler | 在满足硬约束、GPU 请求和设备分配条件的节点上放置 Pod |
| Azure / AKS | 按受支持的 agent pool API 管理底层节点与 VMSS |

## 4. 现有配置能完成的部分：BYO + 显式节点选择器

### 4.1 选择 BYO provisioner

在对应版本的 workspace controller Helm values 中设置：

```yaml
nodeProvisioner: byo
```

该值生成 `--node-provisioner=byo`。这是 **controller 级设置，不是单个 InferenceSet 的开关**；在已有集群中切换前，应评估其他 Workspace 及既有 NodeClaim 的生命周期，不能默认无影响迁移。

不要只设置 `featureGates.disableNodeAutoProvisioning=true`。在核对的 v0.13.1 中，[启动逻辑](https://github.com/kaito-project/kaito/blob/a7f7ce218d1b69ed2384182b26dcb74cd216f05d/cmd/workspace/main.go#L188-L201) 会根据实际 provisioner 类型重新设置内部开关。

### 4.2 两侧 InferenceSet 使用同一个池选择器

以下是**已有独立 InferenceSet 的配置片段，不是完整的可直接部署的 P/D manifest**。两侧均使用相同 pool selector，但保留各自模型、运行时、GPU/TP 配置与工作负载标签。

```yaml
spec:
  template:
    resource:
      instanceType: Standard_ND96isr_H100_v5
      labelSelector:
        matchLabels:
          kubernetes.azure.com/agentpool: h100pd
```

选择器区别：

- `spec.labelSelector`：选择 InferenceSet 管理的子 Workspace。
- `spec.template.resource.labelSelector`：子 Workspace 使用的节点选择器。
- BYO 模式需要显式填写后者；不能依赖顶层 selector 的自动供给兼容回退。
- InferenceSet 的 resource 模板没有 `preferredNodes` 字段，不能直接照搬 Workspace 的字段。

参考 [InferenceSet 节点选择器传播逻辑](https://github.com/kaito-project/kaito/blob/a7f7ce218d1b69ed2384182b26dcb74cd216f05d/pkg/utils/inferenceset/inferenceset.go#L165-L210)。

### 4.3 MRI 还需要补充 selector 透传

核对的 MRI role API 未暴露完整的资源节点选择器；[MRI controller](https://github.com/kaito-project/kaito/blob/ef0ca5cc66d561582d99e166ad0b7d416ef85e4c/internal/controller/multiroleinference/controller.go) 会重新构造子 InferenceSet 的 `template.resource`，仅填入角色的 `instanceType`。

因此，手工 patch MRI 管理的子 InferenceSet 不能作为持久方案，后续 reconcile 会覆盖。需要通过 API review 增加共享 placement 或 role-level resource selector，并传播到子 InferenceSet/Workspace。**具体新增字段尚未定义，本文不提供伪装成现有 API 的 YAML。**

## 5. 新节点如何始终创建在同一个池里？

共享池控制器需要持久记录同一个 AKS agent pool 的资源 ID，而不是每次从 Workspace 名称生成新 pool。

建议的基本 reconcile 流程：

1. 识别被授权管理的 MRI/共享池对象及其 UID，确认两侧 InferenceSet 和 Workspace 的归属。不能只凭用户可修改的标签管理云资源。
2. 根据明确的策略创建或绑定共享池；已有用户池的采用必须显式授权，不能仅凭同名自动接管。
3. 汇总两侧期望容量、已分配容量、创建中节点和升级/故障余量；创建中的容量不能再次重复申请。
4. 通过 AKS agent pool API 增加**同一个池**的目标节点数，不直接修改 AKS 管理的 VMSS。
5. 等待节点注册、GPU 设备与所需驱动就绪；新节点继承公共池标签，进入两侧 Workspace 的候选节点集合。
6. 校验实际 Pod 放置、节点归属，以及要求的 IB/RDMA 路径，再报告容量可用。

### 5.1 容量计算例子

仅在**每个 Workspace 独占一个 8-GPU H100 节点**的配置下：

```text
Prefill：2 个 Workspace
Decode ：4 个 Workspace
余量   ：1 个节点

目标节点数 = 2 + 4 + 1 = 7
```

Decode 增至 6 个 Workspace 时，目标节点数变为 `2 + 6 + 1 = 9`。仍扩容同一个 `h100pd` 池。

对应的人工操作示意：

```bash
# 仅演示扩容已有池；不是创建共享池控制器，也未在本文中实际执行。
# 前提：已明确该池的扩缩容控制权，不能与另一个目标容量写入者竞争。
az aks nodepool scale \
  --resource-group "$RG" \
  --cluster-name "$AKS" \
  --name h100pd \
  --node-count 9
```

GPU 分区、单节点多个 Workspace、跨节点 TP、gang placement 或角色专用节点的场景，必须按实际请求和拓扑装箱，不能机械地累加 Workspace 数量。原始 GPU 总数相同，也不代表存在满足单 Pod/模型并行要求的可调度布局。

### 5.2 公共池标签与 P/D 角色不要混淆

池级标签应该表达公共属性，如 `workload=pd`。不要把整个共享池固定标成 `role=prefill` 或 `role=decode`。

- 首先以工作负载区分角色，并由 GPU requests 保证设备分配。
- 若需要专用 P/D 节点，再由角色分配逻辑维护节点标签、taint/toleration 和资源释放流程。
- 节点扩容、替换和升级后，需要自动维护这些角色信息，不能只手工标记一次初始节点。
- 同一个节点满足多个 Workspace 的 selector，不代表它可以被重复计为各 Workspace 的专属容量。

## 6. 为什么不能直接承诺 BYO + Cluster Autoscaler 就可以？

当前 [BYO provisioner](https://github.com/kaito-project/kaito/blob/ef0ca5cc66d561582d99e166ad0b7d416ef85e4c/internal/nodeprovision/byo-provisioner/byo_provisioner.go) 的 `ProvisionNodes` 和 `DeleteNodes` 是 no-op。Workspace controller [先检查节点是否 Ready，再继续创建推理工作负载](https://github.com/kaito-project/kaito/blob/ef0ca5cc66d561582d99e166ad0b7d416ef85e4c/internal/controller/workspace/workspace_controller.go#L415-L466)。

因此，尤其从零启动时，可能形成：

```text
KAITO 等待匹配节点 Ready
          ↓
尚未创建推理 Pod，没有相应的 Pending Pod 需求
          ↓
Cluster Autoscaler 没有该工作负载的扩容触发信号
          ↓
目标节点仍未创建
```

这不是说 CA 在所有非零容量场景都不工作，而是**不能将“有 BYO selector + 开启 CA”视为完整的容量自动化证明**。

可选路径：

- **本文首选**：共享池控制器直接根据 InferenceSet/Workspace 的需求协调容量，不依赖推理 Pending Pod。
- **以 CA 为容量权威**：需要确保真实需求能以 CA 可理解的待调度资源请求暴露，必要时修改 KAITO 创建顺序或设计容量请求机制，再验证初始化与 scale-from-zero。此路径也需要额外设计，不能仅开启一个开关。

同一个池必须有清晰的目标容量写入权威，不能让自定义控制器、CA 和手工操作长期竞争写入节点数。配额、容量不足或 ARM operation-in-progress 时应报告可观测状态并退避重试。

## 7. 需要新增或调整的代码能力

| 能力 | 必须处理的语义 |
| --- | --- |
| 共享池身份与配置 | P/D 使用同一个持久 pool reference；固定 SKU、区域/区、镜像和设备栈等兼容条件 |
| MRI API/传播 | 将共享 placement 或角色 selector 传到子 InferenceSet，而不是靠手工 patch |
| 容量协调 | 对两侧期望需求做幂等汇总，处理已就绪、创建中、删除中和故障替换容量 |
| 并发与恢复 | 针对同一池串行协调 Azure 长操作；多副本控制器和重启不能重复扩容 |
| 节点/设备分配 | 明确共享或独占契约，避免相同空闲容量被多个 Workspace 同时预留 |
| 扩缩容所有权 | 角色副本数与池节点数分别有明确权威，兼容既有 HPA/KEDA/MRI 策略 |
| 缩容 | 先停止接入新请求、完成推理/缓存交接并 drain，再按受支持的 AKS 操作缩容；不能任意减少 count 就认为安全 |
| 删除与 GC | 删除一个 Workspace/角色只释放其需求，不得删除仍被另一侧使用的共享池 |
| 资源所有权 | 池由独立共享对象或明确的上层资源管理，不归某一个子 Workspace 独占所有 |
| 故障状态 | 区分云容量不足、节点未注册、GPU 未就绪、调度失败和 IB 未连通，避免统一报告为扩容成功 |

可以在现有 [NodeProvisioner 抽象](https://github.com/kaito-project/kaito/blob/ef0ca5cc66d561582d99e166ad0b7d416ef85e4c/internal/nodeprovision/provisioner.go) 上设计共享池实现，也可以先使用 BYO 配合独立控制器。前者需要进一步界定 Workspace 级接口与池级资源所有权，不能沿用默认 provisioner 删除整个 agent pool 的行为。

**建议第一版只做单个显式选择的 MRI、一个固定 H100 池、scale-up-only 和受控清理。验证归属、幂等和容量计算后，再增加自动缩容、多 MRI 共享和在线迁移。**

## 8. InfiniBand 支持、性能参数与验收

### 8.1 AKS VMSS node pool 创建 H100/H200 节点时是否支持 IB？

**支持具备 InfiniBand 能力的具体 SKU，但不能仅凭“H100/H200 GPU”这个名称判断，也不能把 VM 的 IB 能力等同于 Pod 已经能使用 RDMA。** 本节明确讨论：

- H100：`Standard_ND96isr_H100_v5`。
- H200：`Standard_ND96isr_H200_v5`。

[ND H100 v5 官方规格](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/ndh100v5-series)和 [ND H200 v5 官方规格](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/nd-h200-v5-series)均明确说明：每个 GPU 有专用的 400 Gbps InfiniBand 连接；同一个 VMSS 内的 VM 之间自动配置这些连接，并支持 GPUDirect RDMA。

同时，[Azure InfiniBand cluster configuration options](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/high-performance-compute/setup-infiniband#cluster-configuration-options)对 VMSS 明确要求：

> In a virtual machine scale set, ensure that you limit the deployment to a single placement group for InfiniBand communication within the scale set.

即需要 `singlePlacementGroup=true`。这是 VMSS 层面的 placement 条件，不是 Kubernetes Pod affinity 或普通网络配置。

| 部署情况 | 判断 |
| --- | --- |
| 同一 VMSS node pool，使用上述 ND H100/H200 SKU，且 `singlePlacementGroup=true` | 具备文档要求的节点间 IB 基础设施条件；仍需验证驱动、设备分配及实际通信 |
| 同一 VMSS，但 `singlePlacementGroup=false` | 不满足上述官方要求，不能据此保证 IB 可用 |
| 不同 node pool / 不同 VMSS | 标准部署中以 VMSS 为 IB 隔离边界，不能通过普通配置跨池使用 IB；H100 跨池 Ethernet 预算见 8.3 节 |
| 只知道 GPU 是 H100/H200，未确认具体 VM SKU | 信息不足；不能把该系列结论套用到所有使用相同 GPU 的 VM |

[AKS 维护者在 2022-04-13 的公开说明](https://github.com/Azure/AKS/issues/2725#issuecomment-1098191709)表示：`SPG is now on automatically on for infiniband-capable SKUs`。这是 AKS 会为 IB-capable SKU 自动开启 SPG 的历史证据，**不是本次对某个 H100/H200 节点池的实时检查，也不是对任意新 SKU/配置的无条件保证**。创建和扩容后应检查实际 VMSS 属性；不要直接修改 AKS 管理的 VMSS 来强行开启 SPG。

该设计采用一个共享的同构 H100 池，或一个共享的同构 H200 池，再用调度约束划分 P/D 逻辑角色；并不假设可以在同一个普通 VMSS 池里混用 H100 与 H200。两个独立池即使使用相同 SKU，也不能仅凭普通 AKS 网络配置、managed DRANET 或 `hostNetwork` 获得跨 VMSS 的 IB 保证。区域容量、配额和受支持的 SPG/节点池规模上限仍需单独确认，不能从 SKU 页面“扩展到数千 GPU”的描述推导出单个 AKS 池可无限扩容。

### 8.2 H100 与 H200 的 InfiniBand 性能参数

以下是上述两个 **ND 系列 SKU 的官方链路规格**，不是本文测得的应用吞吐。

| 参数 | ND H100 v5 | ND H200 v5 |
| --- | --- | --- |
| VM SKU | `Standard_ND96isr_H100_v5` | `Standard_ND96isr_H200_v5` |
| 每 VM GPU 数量 | 8 × NVIDIA H100 | 8 × NVIDIA H200 |
| IB 网络/适配器 | NVIDIA Quantum-2 / ConnectX-7（CX7） | NVIDIA Quantum-2 / ConnectX-7（CX7） |
| 每 GPU 专用 IB 连接 | **400 Gbit/s** | **400 Gbit/s** |
| 每 VM IB 带宽合计 | **3.2 Tbit/s** | **3.2 Tbit/s** |
| 每连接理论字节速率 | **50 GB/s** | **50 GB/s** |
| 每 VM 理论聚合字节速率 | **400 GB/s** | **400 GB/s** |
| GPUDirect RDMA | 支持 | 支持 |

理解这些数字时必须区分：

- `3.2 Tbit/s = 8 × 400 Gbit/s`，是整台 VM 多条连接的聚合规格，**不是单 GPU、单连接就能达到 400 GB/s**。GB/s 使用十进制单位，由 bit/s 除以 8 换算，未扣除协议和软件开销。
- H200 的计算和显存优势不表示该 SKU 的节点间 IB 比 H100 更快：这里两者都是 **3.2 Tbit/s/VM**。
- [Azure IB 网络说明](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/high-performance-compute/setup-infiniband)描述的是 non-blocking、full fat-tree、bisectionally symmetric 网络；上述页面没有给出可以直接承诺的固定端到端延迟数字。
- **NVLink 是节点内部 GPU 间互联，不是节点间 IB。** 例如 H200 页面中的 900 GB/s NVLink，不能作为跨节点网络带宽使用。
- IB 是独立于普通 Azure Ethernet 的 RDMA 网络；普通 Pod TCP 通信不会因 VM 配有 IB 而自动获得上述带宽。NCCL、KV-cache transfer 或其他应用的吞吐取决于消息大小、通信模式、多连接利用率、GPU/NIC 拓扑、驱动和 transport 实现。

对本方案进行 P/D 带宽预算时，可以用每 GPU 400 Gbit/s、每 8-GPU 节点聚合 3.2 Tbit/s 作为硬件规格基线；**最终容量规划必须使用实测的 KV-transfer goodput、延迟和并发争用结果**。

### 8.3 两个独立 H100 node pool：IB 隔离与跨池 Ethernet 带宽

**如果两个 AKS VMSS node pool 都使用 `Standard_ND96isr_H100_v5`，但实际对应两个不同 VMSS，普通部署方式下不支持两池之间的 InfiniBand 通信。跨池应按普通 Ethernet/TCP 路径规划。** 同一池内的节点仍可在满足 8.1 节条件后使用 IB。

[Azure InfiniBand cluster configuration options](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/high-performance-compute/setup-infiniband#cluster-configuration-options)明确说明：

> Also, VMSS serves as the isolation boundary between workloads within the same cluster, ensuring that instances in different VMSSs remain isolated from each other to guarantee security.

```text
Pool-P / VMSS-P                     Pool-D / VMSS-D
├── H100 node P1                    ├── H100 node D1
└── H100 node P2                    └── H100 node D2

P1 <-> P2：池内 IB，需满足 SPG、驱动和设备配置等条件
D1 <-> D2：池内 IB，需满足 SPG、驱动和设备配置等条件
P1 <-> D1：跨 VMSS，按 Ethernet/TCP 规划，不使用池内 IB 带宽预算
```

同一个 AKS cluster、VNet、subnet、可用区，或两个 VMSS 各自设置 `singlePlacementGroup=true`，都不会把它们合并成一个 IB 通信域。普通 VNet 的互通与 IB fabric 的互通是两回事。

#### H100 普通网络规格：80 Gbit/s / VM

[ND H100 v5 官方规格的 Network 表](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/ndh100v5-series#tab/sizenetwork)列出了以下参数：

| 项目 | `Standard_ND96isr_H100_v5` |
| --- | --- |
| 最大普通网络 NIC 数量 | 8 |
| 普通网络带宽规格 | **80,000 Mbps = 80 Gbit/s / VM** |
| 理论字节速率 | **10 GB/s / VM**，十进制换算，未扣除开销 |
| 对比：同 VMSS 内 IB 聚合规格 | **3.2 Tbit/s = 400 GB/s / VM** |

必须按 [Azure VM network throughput 的限制语义](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-machine-network-throughput)理解这张表：

- **80 Gbit/s 是一台 VM 所有普通网络 NIC、所有目的地的聚合出站带宽预算**，不是每 NIC、每 GPU 或每对节点各自拥有 80 Gbit/s。8 个 NIC 不代表可以得到 `8 × 80 Gbit/s`。
- 例如 P1 同时向 D1、D2 发送时，两路流量加上 P1 的其他普通网络出站流量，共享 P1 的预算。Azure 文档不直接按同样方式限制入站，但接收端 CPU、网络路径和应用处理能力仍可能成为瓶颈。
- **10 GB/s 是规格换算，不是 Pod 或单条 TCP 连接的实际吞吐保证。** 单流性能、并发连接、CNI/封装、协议开销、CPU、路由及其他业务流量都会影响结果。Accelerated Networking 可帮助接近规格，但不提高 VM 的带宽上限。
- **整个池不是被统一限制在 80 Gbit/s。** 多个发送节点可以并行贡献各自的出站预算，但不能提高某一台节点的上限，也不能把各节点规格简单相加后视为已保证的跨池应用吞吐。
- Azure 对这里的 RDMA-capable VM 说明 RDMA 通过 IB 网络提供，而不是普通 Ethernet；不能假定跨池 Ethernet 路径自动提供与 IB 相同的 GPUDirect RDMA 能力。

#### 对 P/D KV-cache 传输的影响

| P/D 部署 | 跨节点通信的规格预算基线 |
| --- | --- |
| 同一 H100 VMSS 池，实际启用 IB/RDMA | 每 GPU 400 Gbit/s；每 VM 聚合 3.2 Tbit/s |
| 两个独立 H100 VMSS 池 | 普通网络每 VM 聚合出站 **80 Gbit/s** |

整机规格数字 `3,200 / 80 = 40`，但 **40 倍只是两个聚合带宽规格之比，不是 P/D 应用吞吐、延迟或成本收益的实测结论**。单 GPU/单连接传输不能直接套用整机 3.2 Tbit/s，应用也不一定能充分利用所有 IB 连接。

因此，如果拆池只是为了逻辑上区分 Prefill 与 Decode，同时又希望 KV-cache 传输使用 IB，推荐仍采用 **一个物理 VMSS node pool，通过节点标签和硬调度约束划分 P/D 逻辑角色**。如果选择两个物理池，则应按 80 Gbit/s/发送 VM 的普通网络预算重新评估 KV 大小、并发传输和瓶颈，并实测跨池 TCP 与实际 KV-transfer goodput；本文未执行这些性能测试。

### 8.4 从“节点支持 IB”到“Pod 实际使用 RDMA”

创建成功的 node pool 只是第一步，至少还要验证：

1. **节点驱动**：GPU 驱动及兼容的 IB/RDMA 驱动就绪。Azure 的 [Enable InfiniBand 文档](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/enable-infiniband)明确要求合适的驱动；不能把 AKS 安装 GPU 驱动等同于完整的 RDMA 软件栈已就绪，也不应照搬普通 VM 的扩展安装命令去修改 AKS 管理资源。
2. **设备暴露与分配**：Pod 按所选设备插件/网络方案获得 RDMA 设备，容器可访问必要的 `/dev/infiniband` 设备。仅申请 `nvidia.com/gpu` 不能证明已获得 RDMA 能力。
3. **应用通信路径**：NCCL、UCX 或推理传输组件实际使用 IB/GPUDirect RDMA，而非回退到 Ethernet Socket/TCP；设备存在并不等于应用使用了它。
4. **分层验证**：检查 `rdma link` / `ibstat` 的设备与端口状态，再用 perftest 验证链路、NCCL tests 验证 GPU 通信，最终以实际 P/D KV 传输验证该应用路径。单独通过其中一项不能替代其他层的验收。

新增节点、节点替换、升级和扩容之后都应重新检查，不能仅凭首批节点测试成功就假定后续节点满足相同条件。

### 8.5 最低验收清单与只读检查

相关背景见 [P/D 拓扑与性能文档第 15 节](../pd-disaggregation/pd-topology-and-performance-benchmarks.md)。

最低验收清单：

- [ ] P/D 各新增一个 Workspace，只扩容同一个目标 agent pool，不产生新的独立 GPU pool。
- [ ] 所有目标 GPU 节点的实际 `spec.providerID` 指向同一个预期 VMSS；不只检查 node pool 标签。
- [ ] 确认实际 VM SKU 为预期的 IB-capable 型号，并检查该 VMSS 的 `singlePlacementGroup=true`；记录区域、配额和规模限制。
- [ ] 多个并发扩容请求、controller 重启和 Azure 长操作重试不会重复申请容量。
- [ ] 一侧缩容或删除不会破坏另一侧正在运行的工作负载；清理不会删除未授权采用的用户资源。
- [ ] 池为空、容量不足、节点替换和升级时，都能报告准确状态并按设计恢复。
- [ ] 验证 Pod 的 GPU requests、taint/toleration、硬调度约束和实际 RDMA 设备分配。
- [ ] 新旧节点之间进行 RDMA/实际 KV-cache 传输测试，确认没有静默回退 Socket/TCP。
- [ ] 并发 KV 传输与 TP/EP 等流量争用下测试延迟和 goodput，而不只看单连接峰值。

只读检查示例：

```bash
kubectl get nodes \
  -l kubernetes.azure.com/agentpool=h100pd \
  -o custom-columns='NAME:.metadata.name,SKU:.metadata.labels.node\.kubernetes\.io/instance-type,PROVIDER:.spec.providerID'

kubectl get pods -A -o wide

# 从目标节点的 providerID 确认 subscription、node resource group 和 VMSS 名称。
# 下面只读查询实际 placement 属性，不直接修改 AKS 管理的 VMSS。
az vmss show \
  --subscription "<subscription-id>" \
  --resource-group "<aks-node-resource-group>" \
  --name "<actual-vmss-name>" \
  --query '{name:name,sku:sku.name,orchestrationMode:orchestrationMode,singlePlacementGroup:singlePlacementGroup}' \
  -o json
```

**最终建议：先完成“BYO + 共享池容量控制器 + MRI selector 透传”，把工作负载管理与 AKS 节点池容量管理分开；再以真实扩容、删除和 RDMA 测试证明它，而不是把同名 selector 当作共享 VMSS 或 IB 连通的证据。**
