# Agent 平台对比：Substrate、OpenSandbox、CetiRun 与 SIG Apps Agent Sandbox

> 本文从 [Agent Substrate](https://github.com/agent-substrate/substrate) 的架构与选型出发，比较 [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox)、[CetiRun](https://github.com/Azure/cetirun) 和 [SIG Apps Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox) 的产品层次、运行机制、安全边界与适用场景。项目事实依据为文末固定版本的上游文档；选型建议和容量示例是工程分析，不是项目的性能承诺。本文未进行实际部署或性能测试。部署前应核对所选版本的实际支持范围。

**阅读路线：** 第一至九章介绍 Substrate 及其选型；第十至十一章比较 OpenSandbox；第十二章比较 CetiRun；第十三章给出三方判断；第十四章介绍 SIG Apps Agent Sandbox 的架构与实际集成；第十五章给出完整四方对照和选型指南。企业 Agent 托管、可编程沙箱、Kubernetes 工作负载 API 和有状态执行基础设施不是同一层问题。

**一句话概括：Agent Substrate 是运行在 Kubernetes 上的、有状态 Agent 沙箱运行平台。它希望用少量预热好的计算资源，承载大量“大部分时间不活跃、需要隔离、又希望保留执行状态”的 Agent。**

它解决的是 Agent **怎么运行、隔离、休眠、恢复和访问外部服务**，不是 Agent 如何规划任务、选择工具或推理。

## 一、为什么需要这个项目？

假设要开发一个 AI 编程平台：

- 每个用户拥有独立的 Agent 和代码目录。
- 环境中有 Python、安装的依赖、临时文件和运行中的进程。
- Agent 可以运行用户代码、执行 shell、访问代码托管服务和模型 API。
- 用户可能几分钟交互一次，也可能几个小时后才回来。

最直接的实现是：

```text
一个用户 → 一个长期运行的 Pod → Agent 进程 + 工作目录 + 执行环境
```

这种方式简单，但规模扩大后有三个主要问题。

### 1. 大量环境空闲，却持续占用资源

即使没有任务，解释器、进程和执行环境仍可能占用内存。假设每个环境实际使用 1 GiB，10 万个常驻环境的内存需求约为 100 TiB，但同时执行任务的可能只有一小部分。

这里的数字只是说明数量级，不是项目基准测试结果。实际成本还取决于资源预留、节点利用率和扩缩容能力。

### 2. 删除再创建，会失去状态并增加启动成本

需要时重新创建 Pod，要经历调度、镜像准备、容器启动、依赖初始化和工作目录恢复。普通重启不能自然保留进程中的变量、中间计算结果和已初始化环境。

“从镜像启动”不一定等于“继续上一次执行”。

### 3. Agent 执行的代码不一定可信

用户程序、模型生成的命令、第三方仓库的构建脚本和依赖安装过程，都可能具有风险。普通容器共享宿主机内核，“每个用户一个 Pod”并不自动等于满足不可信代码的隔离要求。

**Agent Substrate 把资源利用率、有状态恢复和不可信代码隔离放在一起处理。**

## 二、核心思想：逻辑 Agent 不必一直占用物理计算资源

项目的两个核心概念是：

- **Actor**：有身份和状态的逻辑运行实例，是休眠和恢复的单位。
- **Worker**：提供实际执行能力的工作单元，运行在 Kubernetes Pod 中。

这里的 Actor 不要求应用采用某种 Actor 编程框架，也不一定是 AI Agent。项目同样可以承载其它符合生命周期和沙箱约束的工作负载。

```text
大量逻辑 Actor
 ├─ 用户 A 的编程环境：休眠
 ├─ 用户 B 的分析环境：运行
 ├─ 用户 C 的编程环境：休眠
 ├─ 用户 D 的工具沙箱：运行
 └─ ……
              ↓ 按需分配
少量预热 Worker Pod
 ├─ Worker 1：多个彼此隔离的运行中 Actor
 ├─ Worker 2：多个彼此隔离的运行中 Actor
 └─ Worker 3：预留容量
              ↓
节点上的 CPU、内存和存储
```

**不是一个 Actor 永远对应一个 Pod。** 一个 Worker 可以同时承载多个独立沙箱，更多 Actor 在不同时间复用这批 Worker。

### 典型生命周期

```text
创建 Actor
    ↓
登记状态、模板和快照引用；初始处于休眠状态
    ↓
请求到达网关，或显式调用恢复 API
    ↓
分配有容量的 Worker
    ↓
从可用快照恢复，必要时冷启动
    ↓
处理请求
    ↓
上层系统在合适时机调用 SuspendActor
    ↓
生成快照，释放运行资源
```

请求到来时，路由层可以按需唤醒 Actor。Actor 移动到其它 Worker 后，仍通过其逻辑身份定位，而不是让客户端依赖固定的 Pod IP。

**休眠策略不能想当然。** 当前架构文档明确描述由显式 `SuspendActor` 调用触发休眠。不能理解为任何程序部署进去后，平台就能自动识别所有等待状态，并在任意时刻安全休眠。

尤其要区分：

- 用户离开、没有请求在处理；
- 进程正在等待模型 API 响应；
- 进程持有事务、锁或长连接。

何时可以休眠，以及如何处理未完成操作，需要上层应用或调度系统配合。

## 三、如何保存状态？与普通重启有什么不同？

### 1. 三个快照层次

| 快照层次 | 保存内容 | 恢复行为 |
| --- | --- | --- |
| `VOLUMES` | 支持快照的卷数据，目前主要为 `DurableDir` | 恢复目录数据，进程重新启动 |
| `ROOTFS` | 卷数据和容器根文件系统的修改 | 保留文件系统变化，进程重新启动 |
| `MEMORY` | 卷、根文件系统和进程内存 | 在支持的条件下恢复内存状态 |

例如，一个 Python 分析环境已经加载大型数据集并完成昂贵的预处理。普通重启往往需要重新加载、计算；内存快照则有机会保留这些变量和中间状态。

模板还可以生成 **Golden Snapshot**：从预初始化环境创建的共享初始快照，用于启动新的 Actor。具体 Actor 后续休眠产生自己的最近状态快照。

### 2. 内存恢复不是无条件保证

模板的 `preferredFidelity` 是快照保真度上限，文档明确其为 best effort。模板变化、运行时版本和可用 Worker 等条件可能导致恢复降级或冷启动。

因此，不应把快照作为重要业务数据唯一的持久化机制，也不应假设所有恢复都能继续原来的进程指令流。

### 3. 内存恢复不等于外部世界也被暂停

外部连接可能已关闭，租约可能已过期，服务端状态也可能已经改变。网络文档明确说明休眠会关闭相关连接，WebSocket 客户端需要处理重连。

应用仍需处理数据库重连、超时、令牌过期、锁续约和失败重试。

### 4. 异步休眠返回，不等于最新状态已经上传

默认异步休眠在本地 checkpoint 完成后返回，由节点组件后台上传快照。上传完成前如果节点故障，最新状态存在丢失风险。

同步休眠会等待上传完成，提供不同的持久性确认语义，但需要承担上传延迟。应根据业务 RPO/RTO 选择，而不是只比较休眠 API 的返回速度。

### 5. 快照不是业务事务

它不会自动保证：

- 付款或资源创建只发生一次；
- 消息恰好消费一次；
- 恢复后不重复调用外部工具；
- 内存状态与外部数据库始终处于一致的事务点。

幂等性、事务、补偿和业务恢复逻辑仍属于应用职责。

## 四、架构组件与 Kubernetes 的分工

Agent Substrate 可以理解成 Kubernetes 上的一层 Actor 控制面和沙箱运行时。

| 组件或概念 | 职责 |
| --- | --- |
| `ActorTemplate` | 定义镜像、执行环境和快照配置 |
| `Actor` | 从模板创建的具体运行实例 |
| `Atespace` | Actor、模板等资源的逻辑分组和身份作用域，不等于 Kubernetes namespace |
| `WorkerPool` | 声明预热 Worker 容量，由 Kubernetes CRD 管理 |
| `SandboxConfig` | 配置 gVisor 或 microVM 运行时相关版本和资源 |
| `ate-api-server` | 管理 Actor 生命周期、分配 Worker、协调快照 |
| `atecontroller` | 协调 Kubernetes CRD，例如把 WorkerPool 转为 Deployment |
| `atelet` | 节点级管理组件，处理镜像、沙箱生命周期和快照传输 |
| `ateworker` | Worker Pod 内的执行协调组件，通过所选沙箱运行时运行 Actor |
| `atenet-router` | 定位 Actor、按需恢复并路由入站请求 |
| `atenet-egress` | 对外访问策略执行与凭证注入 |
| 状态数据库和对象存储 | 分别保存控制面记录和持久快照 |

**Actor 和 ActorTemplate 不都是 Kubernetes CRD。** 文档说明它们通过 Substrate API 管理并保存在控制面数据库中；WorkerPool、SandboxConfig 等才是 Kubernetes CRD。

这使高频 Actor 激活、休眠不必都转换成 Kubernetes Pod 创建和删除操作。

```text
Kubernetes
  节点、Pod、Worker 容量和基础设施生命周期

Agent Substrate
  Actor 身份、Actor 调度、沙箱、快照、恢复和流量路由

Agent 框架与业务应用
  用户会话、任务规划、工具调用、审批和业务状态
```

### 容量不足时会发生什么？

路由层的 Request Parking 可以在暂时没有 Worker 容量或控制面短暂不可用时，有限度地等待和重试，而不是立即拒绝所有请求。

但队列容量和等待预算都有边界，耗尽后仍可能返回错误。**请求等待不是无限容量，也不替代扩缩容和峰值规划。** 同样，预热 Worker 不意味着它们背后的节点可以免费常驻。

## 五、安全：解决什么，不解决什么？

### 1. 强沙箱边界

项目支持 gVisor 和 microVM 路径，其设计不把普通 Linux 容器作为足够的 Actor 隔离边界。实际安全性仍取决于运行时、节点配置、补丁和平台策略。

### 2. 默认限制网络访问

Actor 通过受控入口接收调用，通过出口网关访问允许的目标。不应默认拥有其它 Actor、Kubernetes API、Substrate 控制面或任意互联网目标的访问能力。

### 3. 身份与凭证在沙箱外处理

Actor 可以具有平台管理的密码学身份，但不等于应把身份私钥或外部服务秘密交给沙箱代码。项目设计通过沙箱外组件处理身份和目标凭证，按策略为获准请求注入凭证。

```text
Actor 发起请求
    ↓
出口网关检查 Actor 身份和目标策略
    ↓
在沙箱外注入目标服务凭证
    ↓
目标 API
```

这减少了不可信代码直接读取 API key 或云令牌的机会。但如果应用自行将秘密写入环境变量、文件或工具响应，不能期待平台自动消除所有泄漏风险。

### 4. 沙箱不能替代业务安全

即使隔离完好，一个拥有合法权限的 Agent 仍可能：

- 删除它有权删除的数据；
- 因 prompt injection 调用错误工具；
- 向获准访问的服务发送敏感内容；
- 重复执行昂贵或有副作用的操作。

应用仍需负责用户到 Actor 的认证授权、工具权限、敏感操作审批、数据边界、幂等性和业务审计。不能把上层用户提供的 Actor 标识直接当成授权结果。

### 5. 区分设计目标和已完成能力

参考版本的安全文档仍将部分能力标为 Future 或 In Progress，包括 Actor 间内置授权、综合配额与抗 DoS、部分存储安全能力等。

不能仅凭 “zero trust” 宣传语，就认定所有多租户或合规要求已经满足。应逐项核对威胁模型、实现状态和实际配置。

## 六、哪些场景适合使用？

### 1. 大规模、多用户、有状态的 AI 编程环境

每个用户或任务有独立代码环境，会执行不可信代码，需要保留依赖、文件甚至进程状态，且用户交互间隔较长。

价值在于：**强隔离、执行环境保留、按需恢复，以及减少空闲资源占用。**

### 2. Notebook、数据分析和代码解释器

用户上传数据，Agent 安装依赖、运行 Python、产生中间文件，并通过多轮交互持续修改分析结果。

如果需要大量长期存在、但间歇使用的环境，值得评估。具体数据分析库、系统调用和连接行为仍需验证。

### 3. Agent 工具执行平台

不必把完整 Agent 主进程放入 Substrate，也可以只隔离不可信执行部分：

```text
常驻 Agent 服务
 ├─ 调用模型
 ├─ 维护任务、会话和审批逻辑
 └─ 把不可信代码交给 Substrate Actor 执行
```

适合用户脚本执行、第三方仓库测试、隔离工具环境等。只迁移最需要隔离的部分，是较稳妥的渐进式接入方式。

### 4. 大量低活跃度的专属 Agent

每个客户或用户拥有长期存在的执行环境，但同时活跃的只是少数，且重建环境成本较高。

这类负载更容易从快照和计算复用中获益，而不是仅仅因为“Agent 总数很多”。

### 5. 环境克隆、评测和试验平台

预初始化快照可作为独立实验的起点，适合作为代码评测、Agent benchmark 或重复试验的执行底座候选。

它不提供完整的评分、训练或试验管理逻辑；外部副作用隔离、评测数据与结果管理仍需额外实现。模板快照也不能错误地共享本应属于单个用户的秘密或身份状态。

## 七、哪些场景不需要或不适合？

| 场景 | 为什么通常不需要 | 优先考虑 |
| --- | --- | --- |
| 普通聊天机器人、RAG API | 状态可放数据库，不需要独立执行环境 | Deployment、数据库、队列 |
| 少量可信内部 Agent | 固定平台成本可能高于收益 | 普通服务或 Job |
| 一次性批处理 | 完成即退出，不需要长期进程状态 | Job、任务队列，必要时加沙箱 |
| 长时间等待人工审批 | 等待点通常可序列化，不必保存整个进程 | 持久化工作流、应用 checkpoint |
| 只需要保存文件 | 文件持久化与进程休眠不是一回事 | PVC、对象存储、按需环境 |
| 长期持续计算 | 可休眠时间少，资源复用收益有限 | 常驻计算工作负载 |
| GPU 推理或训练本身 | 不是该项目核心问题，不能推导出任意 GPU 状态可透明快照 | 专门的推理或训练平台 |
| 特殊网络协议或不可中断长连接 | 协议边界与休眠重连可能不符合应用要求 | 常驻服务或其它网络模型 |
| 极低且稳定的尾延迟 | 快照恢复和容量等待增加延迟变量 | 常驻并预留容量 |

### 不要混淆“等待”和“复杂状态”

如果等待审批时只需保存“当前步骤、参数和恢复入口”，数据库记录就可能足够。等待时间长，并不自动意味着需要保存整个沙箱。

### 不要把协议兼容性想当然

参考文档中 HTTP(S) 是主要网络路径；WebSocket 有明确生命周期约束，TLS passthrough 有单独策略条件，普通任意 TCP 并非默认支持，非 DNS UDP 被阻断。

依赖特殊协议、持续连接或外部会话的应用，应先验证而不是上线后再适配。

### 不要把宣传指标当 SLA

恢复时间和密度受工作负载、快照大小、本地缓存、对象存储、并发和节点竞争影响。项目展示的亚秒级恢复或高复用倍数不等于你的生产保证。

## 八、与 Agent 框架、Kubernetes 和持久化工作流的关系

```text
用户与业务应用
        ↓
Agent 框架 / 任务编排
  ├─ 会话、规划、审批、工具选择
  ├─ 模型 API 调用
  ├─ 数据库 / 持久化工作流
  └─ 需要隔离的有状态执行
          ↓
      Agent Substrate
          ↓
      沙箱 / Worker / 快照 / 安全网关
          ↓
      Kubernetes 和节点基础设施
```

- **不是 Agent SDK**：不负责推理策略、提示词和工具选择，可以承载不同框架的执行环境。
- **不是 Kubernetes 替代品**：依赖 Kubernetes 管理基础设施和 Worker Pod。
- **不是持久化工作流替代品**：内存和文件快照不能替代业务步骤、事务和外部副作用管理。
- **不是通用 GPU checkpoint 平台**：进程恢复能力不能推导出对任意设备、驱动或 GPU 状态的支持。
- **不要求整套应用都放进去**：业务服务常驻，只把需要隔离的工具环境交给它也可以。

### 在 AKS 或其它 Kubernetes 平台上部署的注意事项

“基于标准 Kubernetes”不等于所有云平台依赖均已开箱即用。至少要验证：

- 选定沙箱运行时的内核、节点和设备要求；
- microVM 路径的虚拟化能力；
- 节点权限、网络策略、出口代理与企业策略的兼容性；
- 身份、对象存储和快照传输的接入；
- 节点升级、缩容、驱逐和故障时的恢复行为。

参考文档明确列出的快照对象存储为 GCS/S3，README 提供 GKE 快速入门。因此，不能仅凭 Kubernetes 兼容性就假定 Azure Blob 或 AKS 的全部适配已经完成；应以拟部署版本和实际验证结果为准。

## 九、如何判断值不值得引入？

判断标准不是“系统里有没有 Agent”，而是：

> 主要问题是否是大量执行环境需要隔离、保留状态、按需恢复，而让它们一直运行又太贵。

建议从需求匹配、替代方案、经济收益、安全兼容性和实际验证五个方面评估。

### 9.1 先明确需要保存什么

| 状态类型 | 示例 | 通常优先考虑 |
| --- | --- | --- |
| 对话状态 | 聊天记录、用户偏好、工具调用历史 | 数据库、对象存储 |
| 流程状态 | 当前步骤、等待审批、下一步动作 | 持久化工作流、应用 checkpoint |
| 工作目录 | 代码、下载的数据、结果文件 | PVC、对象存储、文件同步 |
| 执行环境 | 安装的依赖、修改后的 rootfs、临时工具 | 镜像、持久卷、沙箱快照 |
| 进程内存 | Python 变量、解释器、中间计算状态 | 进程 checkpoint 或内存快照平台 |

只有前两类状态时，通常不需要保存完整执行沙箱。例如，报告生成任务把中间结果写入数据库，等待审批后由另一个进程继续执行即可。

如果希望上午安装依赖、运行一半分析，下午回来继续使用同一执行上下文，才更接近 Substrate 的目标。

即使如此，也应先问：**只保存工作目录、恢复时重新启动进程，是否已经足够？** 足够时，未必需要最高成本的内存快照。

### 9.2 判断隔离要求，而不是只看是否多租户

多租户 RAG 服务可以通过应用授权、数据库权限和数据过滤实现隔离，不一定需要每用户一个沙箱。

更需要独立沙箱的情况包括：

- 用户上传代码或 Agent 执行生成的命令；
- 运行第三方仓库安装和构建脚本；
- 不同租户的依赖、文件、进程不能共享；
- 外部服务凭证不能直接交给执行代码。

但需要强隔离，不等于需要完整 Substrate 平台。一次性任务可以先评估“队列 + 沙箱化 Job”。

当强隔离、长期环境状态、大量间歇活跃实例和快速恢复同时存在时，Substrate 的综合价值更明显。

### 9.3 衡量活跃比例，而不只看实例总数

应统计：

| 指标 | 含义 |
| --- | --- |
| `N` | 需要保留的逻辑 Actor 总数 |
| `A(t)` | 某时刻实际运行的 Actor 数 |
| 活跃比例 | `A(t) / N` |
| 单次活跃时长 | 每次恢复后运行多久 |
| 空闲间隔 | 两次活跃之间等待多久 |
| 并发峰值 | 高峰需要同时运行多少 Actor |
| 恢复频率 | 每个 Actor 每小时或每天恢复几次 |

假设有 10,000 个环境，平均 200 个活跃，高峰 1,000 个活跃，且都需要独立状态，就存在明显的资源复用空间。

但不能只按平均 200 个配置容量，还要计算峰值、恢复开销、快照资源消耗、预热余量和节点故障余量，并明确允许排队多久。

反之，如果 10,000 个 Actor 中 8,000 个长期运行，可释放资源有限，休眠收益可能不足以覆盖平台成本。以上数字仅用于说明方法，不是推荐规模或性能保证。

### 9.4 判断空闲期是否值得做一次休眠

每次休眠与恢复都可能产生以下成本：

```text
生成 checkpoint
  + 写本地快照
  + 按策略上传
  + 恢复时读取状态
  + 恢复进程和网络
```

运行几秒、等待一秒、再运行几秒的负载，频繁快照可能得不偿失。运行几分钟、等待用户几十分钟或数小时，更值得评估。

一个粗略判断式是：

```text
空闲期间可避免的资源成本 > 本次休眠与恢复的增量成本
```

同时必须满足：

```text
恢复延迟 ≤ 业务可接受的等待时间
```

CPU 低不代表可以安全休眠：进程可能在等待模型响应、持有事务、维持长连接、等待子进程或持有租约。最好由应用明确休眠边界，而不是只使用 CPU 阈值。

### 9.5 比较完整成本，不只算省下的内存

不用 Substrate 的可行方案可能包括服务、任务队列、Job、持久化状态、沙箱和安全网关。使用 Substrate 后也有固定成本：控制面、数据库、网关、预热 Worker、快照存储与传输、监控以及工程投入。

```text
总成本
  = 活跃计算
  + 空闲 / 预热容量
  + 控制面
  + 状态存储与传输
  + 运维和集成
```

**释放 Actor 内存不等于马上减少云账单。** 如果 Worker 资源预留不变、节点不减少、空闲容量没有用于其它任务，收益可能只是容量增加，而非当前账单下降。

真正的收益通常来自：

1. 用更少节点承载相同数量的执行环境；
2. 避免未来扩容；
3. 让释放容量运行其它任务；
4. 低峰期确实缩减节点。

成本验证必须覆盖 Actor → Worker → 节点整条资源管理链路，并把存储、网络和人工成本计入。

### 9.6 用最简单的可行方案作基线

不要只拿“每个 Agent 永远独占一个大 Pod”作对照，这可能本来就是低效设计。

| 需求 | 公平的候选基线 |
| --- | --- |
| 无状态 API 调用 | Deployment + 自动扩缩容 |
| 一次性不可信代码 | 队列 + 沙箱化 Job |
| 等待审批 | 持久化工作流 |
| 只保留文件 | PVC/对象存储 + 按需环境 |
| 快速启动 | 预构建镜像、预热 Pod、环境池 |
| 复杂有状态沙箱 | Substrate 或同类生命周期平台 |

如果简单方案已经满足安全、延迟、恢复和成本目标，就没有必要增加平台层。

反之，如果团队已经自行实现环境池、每用户沙箱、快照恢复、请求唤醒、跨节点恢复、出口策略和凭证代理，应认真评估 Substrate，避免长期维护另一套同类基础设施。

### 9.7 先检查硬性不兼容项

**运行时兼容性：** 系统调用、内核能力、特权需求、设备访问，以及实际工具链能否在所选沙箱运行。

**状态兼容性：** 是否必须恢复内存，是否允许冷启动，连接和租约失效如何处理，升级模板和运行时如何迁移。

**网络兼容性：** 所需协议是否支持，是否接受连接中断，出口策略能否覆盖所有合法目标。

**安全与合规：** 快照是否含敏感数据，加密、删除、保留期、审计、配额和滥用防护是否满足要求。

**平台兼容性：** 节点虚拟化、权限、存储、身份、网络和升级维护策略是否匹配。

存在无法接受的硬性不兼容项时，应先停止选型或解决适配，不能用资源节省抵消数据正确性和安全要求。

### 9.8 用分阶段 PoC 验证

#### 第一阶段：功能正确性

用真实、有代表性的工作负载验证：

- 创建、运行、休眠、恢复；
- 文件与业务状态正确性；
- 实际依赖与工具链兼容性；
- 出口策略与凭证处理；
- 连接中断后的恢复；
- 快照降级或冷启动后的应用行为。

计数器示例成功，不足以证明复杂编程环境能够正确恢复。

#### 第二阶段：故障与安全边界

至少测试 Worker 重启、节点故障、上传前节点丢失、对象存储故障、Worker 容量耗尽、控制面重启、失控 Actor 和未授权访问。

记录：

- 是否丢状态、最多丢多少；
- 能否自动恢复、需要多久；
- 是否需要人工干预；
- 是否重复执行外部操作；
- 一个租户是否能拖垮其它租户或控制面。

#### 第三阶段：性能与成本

| 类别 | 指标 |
| --- | --- |
| 启动 | 首次启动、预初始化恢复、本地快照恢复、跨节点恢复 |
| 延迟 | 请求端到端 P50/P95/P99，而非只看内部 restore 时间 |
| 状态 | 快照大小、生成时间、上传完成时间 |
| 容量 | 安全并发上限、耗尽后的排队和失败行为 |
| 稳定性 | 长时间反复休眠恢复的成功率 |
| 成本 | 固定业务量下的节点小时数、存储和网络费用 |
| 运维 | 告警量、人工恢复频率、排障时间 |

测试前明确验收目标，例如允许的 P99 恢复延迟、最大状态丢失窗口、错误率和成本改善幅度。不要测完再选择有利指标。

### 9.9 形成明确的决策流程

```text
是否需要独立执行环境？
  ├─ 否 → 普通应用服务通常足够
  └─ 是
      ↓
是否需要强隔离，或保留复杂执行状态？
  ├─ 否 → Pod / Job / 环境池通常足够
  └─ 是
      ↓
是否需要休眠恢复、快速重用或大量环境生命周期管理？
  ├─ 否 → 先评估独立沙箱方案
  └─ 是
      ↓
运行时、网络、安全和状态语义是否兼容？
  ├─ 否 → 不采用，或先解决适配
  └─ 是
      ↓
相对最简单的可行方案，PoC 是否证明明确收益？
  ├─ 否 → 保留简单方案
  └─ 是 → 小范围上线，再逐步扩大
```

这些条件不是机械的评分表。即使计算成本节省不大，统一执行隔离和生命周期管理也可能具有工程价值。但必须说明：**为了什么引入、收益如何衡量、新增复杂度由谁承担。**

### 9.10 选型结论与评审清单

- 普通 Agent 应用：先用服务、数据库和队列。
- 只需要执行不可信代码：先评估沙箱化 Job 或独立执行服务。
- 大量间歇活跃、有复杂状态且需要隔离的环境：将 Substrate 纳入候选，并做真实工作负载 PoC。
- 已自行维护大量同类生命周期能力：评估整合价值，而不只比较 CPU 和内存。

上线评审前，至少能回答：

- [ ] 必须保留的状态及允许的恢复降级已定义。
- [ ] 活跃比例、峰值、空闲间隔和恢复频率已测量。
- [ ] 安全休眠边界、外部副作用和重试语义已明确。
- [ ] 运行时、协议、平台和安全要求不存在未处理的阻断项。
- [ ] 同步/异步持久化选择满足 RPO/RTO。
- [ ] 相对简单基线的收益已经验证，而不是仅引用项目宣传。
- [ ] 快照存储、预热容量和节点扩缩容的成本已计入。
- [ ] 容量耗尽、节点故障、升级和数据恢复都有操作方案。
- [ ] 指定了平台维护责任人，以及不达目标时的退出或回退路径。

**最终判断标准不是“这是一个先进的 Agent 项目”，而是“它是否比简单方案，更可靠、更安全或更经济地解决真实的执行环境问题”。**

## 十、与 OpenSandbox 的区别

[OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) 与 Agent Substrate 有很大交集，但出发点和抽象层次不同：

- **Agent Substrate** 更偏向 Kubernetes 上的有状态 Actor 运行基础设施，核心是强隔离、Actor 身份、计算资源复用、快照与恢复。
- **OpenSandbox** 更偏向面向应用开发者的通用沙箱平台，提供代码、命令、文件、终端和生命周期 API，并适配多种运行后端。
- **OpenSandbox + Fast Sandbox** 进一步进入高密度、有状态 microVM 运行平台领域，与 Substrate 形成直接竞争。

**不能简单概括为“OpenSandbox 无状态，Substrate 有状态”。** 参考版本的 OpenSandbox 已具备预热 microVM 池、内存和磁盘 checkpoint、跨节点恢复、可选自动休眠与访问唤醒能力，但这些能力依赖具体后端与配置，不属于所有部署的统一保证。

本节比较的是文末固定提交对应的架构，不是两个默认安装的性能实测，也不保证所有能力都已进入同一个发布版本。

### 10.1 核心抽象：Actor 基础设施与沙箱 API

Substrate 首先考虑：如何让大量逻辑上长期存在的 Actor 安全复用较少计算资源，并在需要时恢复？

```text
应用 / Agent 框架
       ↓
ActorTemplate → Actor
       ↓
Actor 生命周期、身份、请求路由
       ↓
WorkerPool / Worker
       ↓
gVisor 或 microVM
```

OpenSandbox 首先考虑：应用如何通过统一 API 获得可操作的隔离环境，不必自行实现不同后端的执行和文件管理？

```text
应用 / Agent / SDK / CLI / MCP
       ↓
统一沙箱 API
 ├─ 创建、暂停、恢复、删除
 ├─ 执行命令和代码
 ├─ 文件读写
 ├─ Shell / PTY
 └─ 访问浏览器、桌面或服务端口
       ↓
Docker / Kubernetes 容器 / Fast Sandbox microVM
```

简化理解：Substrate 更强调“管理大量有身份、有状态的执行实例”；OpenSandbox 更强调“把沙箱能力作为易用 API 提供给应用”。

### 10.2 整体能力对照

| 维度 | Agent Substrate | OpenSandbox |
| --- | --- | --- |
| 核心抽象 | Actor、ActorTemplate、WorkerPool | Sandbox、执行 API、可替换后端 |
| 平台定位 | 有状态沙箱运行基础设施 | 通用沙箱服务和开发者工具平台 |
| 本地起步 | 主要围绕 Kubernetes | 可从 Docker 单机开始 |
| 开发接口 | Actor 生命周期、gRPC、`kubectl-ate`、服务路由 | 多语言 SDK、REST/OpenAPI、CLI、MCP |
| 内置执行接口 | 不是主要产品抽象，具体工作负载提供自身能力 | 命令、文件、代码解释器、PTY 等 |
| 隔离机制 | gVisor 或 microVM，不提供普通容器 Actor 路径 | 普通容器或更强隔离运行时，依赖配置 |
| 有状态恢复 | 核心能力，支持不同快照保真度 | 支持，但依赖具体后端 |
| 高密度资源池 | 多 Actor 复用 Worker | 容器池；Fast Sandbox 多 microVM 复用 Fastlet |
| 访问唤醒 | Actor 路由的重要部分 | Fast Sandbox 可配置 wake-on-access |
| 自动休眠 | 架构明确由上层显式调用休眠 API | Fast Sandbox 可配置 idle auto-pause |
| 凭证保护 | Actor 身份和出口凭证处理是核心设计 | Credential Vault，依赖后端和配置 |
| 运维成本 | 从一开始就是集群运行平台 | Docker 起步较轻，完整 Fast Sandbox 同样复杂 |

OpenSandbox 的优势不是“永远更轻”，而是可以从较轻后端起步。启用完整集群、网络和 microVM 能力后，同样需要认真运维。

### 10.3 pause/resume 不等价：必须区分后端

Substrate 支持 `VOLUMES`、`ROOTFS` 和 `MEMORY` 快照，具体恢复保真度、同步/异步持久化和降级语义见第三节。

OpenSandbox 在同一生命周期 API 下有不同实现：

| 后端 | 暂停/恢复的主要语义 | 进程内存 | 运行资源回收 |
| --- | --- | --- | --- |
| Docker | 容器 pause/unpause | 原进程内存仍驻留 | 通常不释放驻留内存 |
| Kubernetes BatchSandbox 普通路径 | 将 rootfs 提交为镜像，删除并重建工作负载 | 通常不保存进程内存 | 释放原工作负载资源 |
| 配置 QEMU 状态契约的路径 | 对应 VM 状态 checkpoint/restore | 按该契约的支持范围 | 依实现和配置验证 |
| Fast Sandbox | Firecracker rootfs、VM 状态和 guest memory checkpoint | 支持对应内存恢复 | 暂停完成后释放 Fastlet 容量 |

**Docker pause 只是冻结进程，不等于保存内存到远端并释放计算容量。** Kubernetes 的 rootfs 快照也不等于内存快照。其它 provider 的具体支持范围应单独核对，不能由统一 API 推导。

更直接的对照是 Substrate 与 OpenSandbox 的 Fast Sandbox 后端。后者可以生成完整 microVM checkpoint，并在不同 Fastlet 上恢复，也能发布可复用状态供新环境创建。

两者的关键契约差异包括：

- Fast Sandbox 的 pause API 返回 `202 Accepted`，只表示请求已接受，**不表示暂停或上传完成**；只有完整 artifact 集合进入 store 后，状态才报告暂停完成。
- Substrate 默认异步休眠可以在本地 checkpoint 完成后返回，随后上传；需要区分本地完成与远端持久化完成。
- Fast Sandbox 恢复后更新路由代次，客户端应重新解析 endpoint，不能继续假设旧路由有效。
- Substrate 通过 Actor 逻辑身份和路由层定位当前 Worker，但同样不保证原来的外部连接持续有效。
- 两者都不能用内存恢复替代业务事务、幂等性和外部连接恢复。

这些差异会影响延迟、RPO/RTO、客户端集成和故障处理，比“都支持暂停恢复”这个标签更重要。

### 10.4 控制面：数据库中的 Actor 与 CRD 驱动的 Sandbox

Substrate 的 Actor、ActorTemplate 通过自己的 API 管理，保存在控制面数据库中；Kubernetes 管理 WorkerPool、Worker Pod 等基础设施。

```text
Kubernetes：WorkerPool / Worker Pod
Substrate 数据库：Actor / ActorTemplate / 生命周期记录
```

OpenSandbox 的普通 Kubernetes 路径可以使用自身 BatchSandbox provider，也可以集成 `kubernetes-sigs/agent-sandbox` provider。

Fast Sandbox 则是由 OpenSandbox 集成的[独立平台项目](https://github.com/opensandbox-group/fast-sandbox)：

```text
OpenSandbox API → FastPath → 预热 Fastlet Pod → 多个 Firecracker microVM
```

其特点是：

- FastPath 处理运行时操作与快速分配；
- 持久化意图和状态保存在 `sandbox.fast.io` CRD；
- 创建沙箱不必每次重新经历 Pod 调度、watch 传播和 kubelet 启动路径；
- 但不意味着完全绕过 Kubernetes 持久化写入；
- 每个 Fastlet 承载多个沙箱，复用出口和 DNS 等服务。

因此，两者都在减少“每个实例新建一个 Pod”的成本，但控制面状态模型不同。

不能由此直接判断谁规模更大。应测试生命周期吞吐、数据库或 Kubernetes API 压力、状态一致性、控制面恢复和峰值尾延迟。

### 10.5 开发接入：OpenSandbox 更偏开箱即用

如果应用需要立即获得命令、文件和代码执行能力，OpenSandbox 提供更直接的现成接口：

```python
# 仅展示接口风格，不是完整可运行程序。
sandbox = await Sandbox.create("alpine")
execution = await sandbox.commands.run("echo hello")
# 还可通过 sandbox.files 管理文件。
await sandbox.destroy()
```

它提供 Python、TypeScript/JavaScript、Java/Kotlin、Go 和 C# SDK，以及代码解释器、Shell session、PTY、CLI、MCP 和浏览器/桌面/IDE 示例。各语言的具体功能和最低版本仍需核对。

浏览器或桌面示例不表示平台替代了全部浏览器操作工具，通常还需要相应镜像和工作负载。

Substrate 更偏向准备应用镜像与模板、创建 Actor、调用 Actor 内应用的服务接口，再管理其运行与休眠。

所以，应用团队希望快速获得代码执行服务，OpenSandbox 通常更容易开始；平台团队希望统一管理长期 Actor，Substrate 的抽象更贴近该目标。这不意味着另一方无法实现对应场景，而是现成接口和责任边界不同。

### 10.6 安全：都有凭证代理，但默认与后端边界不同

Substrate 将沙箱、Actor 身份、受控 ingress/egress 和沙箱外凭证处理作为统一设计。但安全文档仍列出尚未完成项，不能视为所有安全要求已经满足。

OpenSandbox 可以运行普通容器，也可以选择 gVisor、Kata 或 Fast Sandbox 的 microVM。**“运行在 OpenSandbox 中”本身不能说明隔离强度。** 还要检查 runtime、capability、节点权限、API/endpoint 认证、网络策略和凭证配置。

例如，参考版本的部署文档说明 FastPath 系统认证与 TLS 需要显式配置，默认兼容路径不自动启用。这里说的是 FastPath 组件间的系统认证，不等于 OpenSandbox 的全部 API 都没有认证；两者必须分别审查。

OpenSandbox 的 Credential Vault 也能让沙箱内工具使用空值或占位凭证，由出口代理为获准请求注入真实秘密。因此，不能说凭证注入是 Substrate 独有能力。

其具体约束包括：

- 容器侧 Credential Vault 要求合适的 egress 模式，不能只依赖 DNS 过滤；
- 同一网络命名空间中额外的透明 service-mesh sidecar 可能与其拦截机制不兼容；
- 容器侧 Kubernetes pause 重建 Pod 后，Vault 可能需要由可信控制端重新配置；
- Fast Sandbox 的共享 egress 和 Vault 持久化/恢复语义与容器侧不同，需要单独审计其可信存储面；
- 部分 Fast Sandbox 凭证拦截模式明确标为实验性。

**安全比较应针对具体部署组合，而不是按项目名称排名。** 无论采用哪一个，应用层授权、审批、数据边界和副作用控制仍不可省略。

### 10.7 自动休眠与访问唤醒

Substrate 当前架构明确由上层调用 `SuspendActor` 触发休眠，请求路由可唤醒 Actor。应用或上层框架需要确定安全休眠时机。

OpenSandbox Fast Sandbox 提供可选自动化流程：

```text
一段时间没有新的 ingress 请求
    ↓
根据 idlePolicy 自动暂停
    ↓
新请求到达
    ↓
网关等待恢复，然后转发
```

但需要注意：

- 适用于相应 Fast Sandbox 路径，不是所有后端；
- server、ingress 和单个 sandbox 都必须明确启用，默认关闭；
- 活跃度主要通过入口请求观察；
- 自动暂停的活跃记录依赖 Redis；唤醒本身不依赖 Redis；
- 有限的等待预算和队列不构成无限容量保证。

后台任务没有新入口请求，不代表空闲。`activeProbe` 可以由应用明确报告仍在工作，以避免错误暂停。

已建立的 WebSocket/SSE 帧也不算新的入口请求。应按实际需求使用探测、新 HTTP 请求或不启用自动暂停，不能假设 WebSocket ping 会自动维持活跃状态。

OpenSandbox 提供了更现成的自动化入口，但正确的业务休眠语义仍需应用配合。

### 10.8 性能与成本：不能直接比较 README 数字

参考版本中 OpenSandbox Fast Sandbox 部分创建指标明确是 `t_api_ack`，即 API 确认时间，不等于环境完成恢复、应用就绪或第一条命令成功。

同样，Firecracker 进程的 PSS 不等于整个沙箱成本，还需要计入 guest 内存的实际驻留、文件缓存、共享服务和节点组件。

两者应在相同镜像、任务、安全等级和并发下比较：

1. 首次创建到应用可用；
2. 本地恢复和跨节点恢复；
3. 请求端到端 P95/P99；
4. 峰值并发下的失败率；
5. 固定任务量的节点小时数；
6. 快照存储、传输和后台组件成本；
7. 故障恢复和人工维护成本。

不能把“几十毫秒 API ack”与“几百毫秒恢复到可用”直接相比，得出数倍性能差距。缺少同条件实测时，只能判断架构适配性，不能宣布性能胜负。

## 十一、Substrate 与 OpenSandbox 的选型总结

两者不是“高级版与简化版”的关系。OpenSandbox 的优势更偏开发者接口、工具集成和后端选择；Substrate 更偏围绕有状态 Actor 建立统一运行基础设施。随着 Fast Sandbox 接入，两者在高密度、有状态 microVM 生命周期领域已经明显重叠。

应根据主要需求、具体后端行为和验证结果选择，而不是只比较功能列表。

### 11.1 快速给 Agent 加上代码执行能力：优先评估 OpenSandbox

如果已有 Agent 应用，只缺隔离环境来执行 Python/shell、读写文件、安装依赖、获取流式输出或操作终端，主要问题是：

> 如何以较少集成代码，把一个可操作的沙箱交给应用？

OpenSandbox 的 SDK、执行 API、CLI 和 MCP 更直接覆盖这些需求。可以先用 Docker 验证工作流，再决定是否需要 Kubernetes、强隔离 runtime 或 Fast Sandbox。

没有必要一开始就为整个应用引入 Actor 平台。但 Docker 上功能验证成功，不代表生产隔离、安全、持久化和恢复已验证。

### 11.2 建设长期多租户 Actor 平台：优先评估 Substrate

如果每个用户或业务实体拥有稳定逻辑身份和复杂执行状态，不活跃时休眠，请求到达后恢复，并由平台统一管理路由、网络和凭证，那么问题已不只是执行一条命令，而是：

> 如何管理大量有状态实例的完整生命周期，并将逻辑身份与物理资源解耦？

Substrate 的 Actor、ActorTemplate、WorkerPool 和路由模型更直接表达这些需求。如果系统准备围绕 Actor 生命周期组织，应把它列入首批候选。

这不保证性能更好或运维更简单，而是抽象可能更适合平台设计，减少自行拼装生命周期逻辑。

### 11.3 大规模有状态沙箱：比较具体组合

面对“大量实例 + 不可信代码 + 复杂状态 + 空闲释放内存 + 快速恢复”，正确比较对象是：

> **Agent Substrate vs OpenSandbox + Fast Sandbox**

不能拿 Substrate 与默认 Docker 配置直接比较。统一 API 下的暂停语义差异很大，必须对齐条件：

| 条件 | 必须明确的问题 |
| --- | --- |
| 隔离等级 | 普通容器、gVisor 还是 microVM？ |
| 状态保留 | 只保留文件，还是必须保留内存？ |
| 持久化完成点 | API 已接受、本地完成，还是远端持久化完成？ |
| 故障恢复 | 原节点消失后，能恢复什么、多久恢复？ |
| 网络行为 | 是否需要重连、重新获取 endpoint？ |
| 计算释放 | 暂停完成后究竟释放哪些资源？ |
| 安全配置 | 认证、策略与凭证保护是否采用同等要求？ |

这些条件一致后，性能和成本数据才具有可比性。

### 11.4 不只看功能数量，还要看减少多少自建工作

OpenSandbox 更可能减少多语言客户端、命令执行、文件操作、PTY、代码解释器和不同后端适配的工作。

Substrate 更可能减少 Actor 身份与实例管理、逻辑到物理分配、快照协调、按身份路由和围绕 Actor 建立安全边界的工作。

这只是方向，不是绝对分界；Fast Sandbox 同样覆盖大量生命周期能力。最有效的问题是：

> 不用这个项目，我们需要实现并长期维护什么？采用之后，还剩什么必须自己做？

不仅统计首次接入节省的代码，也要计算升级、故障排查、数据迁移、安全维护和退出成本。

### 11.5 安全不能按项目名称排名

不能直接得出“Substrate 一定更安全”“有 microVM 就默认安全”或“有凭证代理就不会泄漏秘密”。

```text
实际安全性
  = runtime 隔离
  + 节点权限
  + 控制面认证授权
  + 网络边界
  + 出口策略
  + 凭证管理
  + 资源限制
  + 审计、补丁与升级
```

Substrate 的安全模型更集中，但仍需核对实现状态；OpenSandbox 运行路径更多，必须核对所选后端的保证和默认值。

对外多租户服务应先完成威胁模型和隔离验证，再比较启动速度。性能收益不能抵消不可接受的数据泄漏或越权风险。

### 11.6 不根据宣传数字决定胜负

使用相同镜像、任务、并发和安全条件，测量请求到实际执行、本地/跨节点恢复、P95/P99、容量耗尽、反复恢复后的正确性，以及固定业务量的完整成本。

没有这样的测试，最多能判断“架构更匹配”，不能判断“性能一定更好、成本一定更低”。测试必须包含节点故障与升级，而不是只测理想情况下的创建速度。

### 11.7 有些场景两者都不需要

如果 Agent 只是读取会话、调用模型与可信 API，再把结果写回数据库，普通服务、数据库和队列通常足够。

少量一次性任务可先使用 Job 或轻量执行服务；等待审批但状态易于序列化时，持久化工作流往往比保存进程更合适。

不要因为应用叫 Agent 就引入沙箱平台，也不要为尚未出现的未来规模提前承担全部复杂度。

### 11.8 实用选择顺序

| 当前主要需求 | 建议起点 |
| --- | --- |
| 普通聊天、RAG、可信 API 编排 | 暂不引入两者 |
| 快速获得命令、文件和代码执行接口 | 优先评估 OpenSandbox |
| 单机验证，后续迁移集群 | 评估 OpenSandbox 的分阶段接入 |
| 长期存在、有身份和复杂状态的大量 Actor | 优先评估 Substrate |
| 高密度、可释放内存的有状态沙箱 | 对比 Substrate 与 OpenSandbox + Fast Sandbox |
| 严格多租户或合规要求 | 先做安全与兼容性评审 |
| 已有成熟执行平台 | 先评估迁移收益，不默认替换 |

“优先评估”只是决定 PoC 顺序，不是跳过测试直接选定。

### 11.9 最终结论应该可验证

好的选型结论可以是：

> 选择 OpenSandbox，因为主要需求是统一代码、命令和文件接口，不要求保存进程内存；所选后端通过了隔离验证，集成与运维成本低于自行实现。

或者：

> 选择 Agent Substrate，因为业务需要大量长期存在的有状态 Actor，身份与恢复模型匹配；真实负载验证了状态正确性、恢复延迟和资源收益。

或者：

> 暂不引入两者，因为业务状态可以保存到数据库，按需任务环境已满足安全、性能和成本目标。

不应把“更先进”“宣传启动更快”或“都支持 microVM”作为充分依据。

**一句话总结：想优先解决“应用如何方便地使用沙箱”，从 OpenSandbox 开始看；想优先解决“大量有状态 Actor 如何统一运行和管理”，从 Substrate 开始看；进入高密度、有状态 microVM 场景后，把 Substrate 与 OpenSandbox + Fast Sandbox 放在同等条件下验证，再做决定。**

## 十二、CetiRun 与前两个项目有什么不同？

[Azure/cetirun](https://github.com/Azure/cetirun) 更接近“给企业员工直接使用的 Agent 托管与治理平台”，而不是单纯的沙箱运行平台。

- **Agent Substrate**：如何运行、隔离、休眠和恢复大量有状态 Actor？
- **OpenSandbox**：如何通过统一 API，让应用使用命令、代码、文件和终端等沙箱能力？
- **CetiRun**：如何让企业员工拥有自己的 Agent，并集中管理登录、模型、预算、技能、外部账户和运行环境？

三者不是一条已经接通的上下游产品链。参考版本的 CetiRun 架构描述的是自己的 Kubernetes Operator、Agent Helm chart 和 Kata/容器运行路径，不能理解为它默认建立在 Substrate 或 OpenSandbox 上。

本节依据文末固定提交对应的 CetiRun 文档。项目命名、CRD 字段和 roadmap 不能替代对实际支持范围的检查；本文没有进行部署或性能实测。

### 12.1 产品层次：执行基础设施、沙箱服务与员工 Agent 平台

```text
Agent Substrate
  大量逻辑 Actor
    → 身份、路由、调度、休眠、恢复
    → 预热 Worker
    → gVisor / microVM

OpenSandbox
  应用 / Agent 框架
    → SDK / API
    → 命令、文件、代码解释器、终端
    → Docker / Kubernetes / Fast Sandbox

CetiRun
  员工登录 Portal
    → 创建自己的 Hermes / OpenClaw / 获准 Custom Agent
    → 模型、预算、技能、外部连接、HOME 和访问控制
    → Operator + Kubernetes + 隔离运行环境
```

CetiRun 用户不一定需要编写 SDK 调用，就能创建、访问和管理自己的 Agent。它不只是“给沙箱加一个网页”，而是把 Agent 应用、企业身份与平台治理组合起来。

### 12.2 三方能力对照

| 维度 | Agent Substrate | OpenSandbox | CetiRun |
| --- | --- | --- | --- |
| 核心对象 | Actor | Sandbox | Agent、Team、AgentPolicy、Sandbox |
| 主要服务对象 | 平台工程师 | 应用与 Agent 开发者 | 企业员工、平台管理员 |
| 核心目标 | 有状态实例隔离与资源复用 | 统一沙箱操作接口 | 多用户 Agent 托管与治理 |
| 完整 Agent 应用 | 用户提供工作负载 | 用户提供应用或工具镜像 | 支持 Hermes、OpenClaw、获准 Custom |
| 员工自助 Portal | 不是主要产品抽象 | 主要强调 SDK/API | 核心组成部分 |
| 企业登录 | 需要上层接入 | 结合部署与应用接入 | 集成 Microsoft Entra ID |
| 模型和预算 | 不是主要产品范围 | 不是主要产品范围 | AI Gateway、每 Agent key、模型和预算管理 |
| 技能管理 | 应用或平台集成 | 应用集成 | Team skills、可选 Skill Marketplace |
| 外部账户 | 受控网络与凭证机制 | Credential Vault 等 | Identity Broker + Connections MCP |
| 计算模式 | 多 Actor 复用 Worker | 依后端，容器或 microVM 池 | 每 Agent 管理独立工作负载和 HOME |
| 状态恢复重点 | 卷、文件系统、内存快照 | 依后端，Fast Sandbox 支持内存 checkpoint | 持久 HOME 和应用自行保存的状态 |
| 部署取向 | Kubernetes | Docker 到 Kubernetes 多路径 | 当前重点为 AKS 和 Azure 服务 |

CetiRun 的 `Sandbox` CRD 是自己的运行配置对象，用于描述隔离类型、CPU、内存和 HOME 存储等约束。它不是 OpenSandbox 服务，也不是 Substrate 的 Actor。三个项目都出现 Sandbox 这个词，不代表资源模型兼容。

### 12.3 CetiRun 的暂停恢复不等于进程内存快照

当前用户文档描述的生命周期是：

```text
Suspend Agent
    ↓
停止 Agent，保留持久 HOME 和 AI Gateway key
    ↓
Resume Agent
    ↓
重新启动工作负载
    ↓
从 HOME 和其它持久存储恢复应用状态
```

保留的是 HOME 中的文件、已落盘配置、Agent 写入存储的会话和记忆等，不是任意运行中的进程状态。

| 行为 | CetiRun | Substrate / OpenSandbox Fast Sandbox |
| --- | --- | --- |
| 保留工作目录 | 持久 HOME | 对应卷、文件系统或快照机制 |
| 保留 Agent 应用记忆 | 应用写入 HOME 等存储的记录 | 应用持久化或对应快照 |
| 保留 Python 变量等进程内存 | 当前生命周期文档没有该保证 | 在支持的运行时与配置下提供 |
| 恢复方式 | 重新启动工作负载 | 可能从进程或 VM checkpoint 恢复 |
| 主要场景 | 员工重新打开自己的 Agent | 继续复杂执行环境，减少重新初始化 |

**CetiRun 的 Agent memory 与 Substrate 的 `MEMORY` snapshot 不是同一概念。** “保留记忆”不能推导出保留内存、子进程、连接和中间计算状态。

文档还明确说明：暂停会移除 Agent 的 GitHub Copilot 登录，恢复后需要重新登录。暂停要求 HOME 使用适当的持久存储；停止工作负载也不保证云节点立即缩容或停止计费。

如果只要求下午回来还能看到上午的文件和对话，CetiRun 的持久化模型可能足够。如果必须保留大型内存对象或运行中的分析环境，应另行评估真正的 checkpoint 能力。

### 12.4 CetiRun 增加的是企业使用 Agent 所需的上层能力

#### 登录和 Agent 所有权

Entra ID 与入口网关共同处理员工登录和 Agent 所有权检查，保护 Agent UI、Chat、Terminal 和 Desktop 等入口。

这解决“员工 A 能否进入员工 B 的 Agent”，与底层沙箱防止进程逃逸不同。Actor 身份或沙箱 API token 不能自动替代企业员工到 Agent 的授权体系。入口控制还依赖文档要求的身份唯一性、代理配置和受保护的内部接口。

#### 模型访问和预算

基于 LiteLLM 的 AI Gateway 为 Agent 配置独立 virtual key，管理模型访问、预算以及在对应策略下的速率限制等。

这解决“谁可以用哪些模型、费用归到哪里、可以花多少钱”。安全代理模型凭证不等于完整模型治理产品；标准 Agent 与策略管理的 Agent 也不能混为一谈，见 12.7。

#### Agent 类型、镜像和技能

CetiRun 支持 Hermes、OpenClaw 与 Custom 类型，以及 Team skills 和可选 Skill Marketplace。

Custom 不等于任意上传镜像即可运行：管理员需要批准具体不可变镜像 digest，镜像还要满足所选执行路径的 Agent Harness 契约。schema 接受配置与获得实际运行授权是两个步骤。

#### 外部账户与身份

```text
Agent → Connections MCP → Agent Identity Broker → 外部服务
```

Broker 保存连接凭证，Connections MCP 使用对应短期令牌访问用户授权的服务。平台还可配置 Microsoft Entra Agent Identity。

价值在于账户授权、令牌处理和用户体验的整合，而不只是为某次 HTTP 请求增加 Header。它也不能阻止 Agent 在已获权限范围内做出错误操作。

#### 运维和可观测性

CetiRun 包括 Operator、Portal 管理页面、状态与事件、模型网关、日志和指标采集、Azure Data Explorer 集成、Agent chart 升级及 CetiAdmin 运维 Agent。

这些能力扩大了覆盖范围，同时增加数据库、身份服务、网关、存储、网络和管理权限的运维责任。不能把它与单机 Docker 沙箱当作同等复杂度的部署。

### 12.5 它不是以海量空闲实例的内存复用为核心设计

Substrate 和 OpenSandbox Fast Sandbox 关注大量逻辑实例按需使用较少预热计算单元。

CetiRun 当前架构更接近：

```text
一个 Agent
    ↓
独立 namespace
    ↓
对应工作负载、HOME、Secrets、路由和模型 key
```

它强调个人长期 Agent 和组织治理，不是把每个个人 Agent 自动转换为可迁移的内存快照。

停止 Agent 不等于保存整个进程，也不能据此宣称已有基于内存快照的访问唤醒或高密度 Actor 复用。

参考 roadmap 中的 **Shared agent pools** 是计划项，描述的是无头队列任务、可互换副本和临时 HOME，不是已经交付的“私人持久 HOME Agent 共享池”。更多自管理 Kubernetes/KVM/Firecracker 执行目标也是 roadmap 方向，不能作为当前通用后端支持来宣传。

### 12.6 隔离能力必须看实际执行路径

标准 Agent 默认使用 Kata 相关运行配置；策略管理的 Sandbox 有自己的隔离和执行契约。

文档明确区分：

- `Sandbox.spec.type` 可表达 `kata`、`gvisor`、`container`；
- 当前 Sandbox execution 实际支持 `kata` 和 `container`；
- `gvisor` 配置不会因此获得可运行支持，相应 Sandbox 不会 Ready；
- `container` 共享节点内核，不等于 Kata VM 隔离。

所以，CRD 接受字段值不等于后端已经实现该能力。

Substrate 的强沙箱基础、OpenSandbox 的可选运行后端和 CetiRun 的 AgentPolicy/Sandbox 模型各有边界，不能因为都使用 VM 或 Sandbox 一词就认为提供相同保证。

### 12.7 企业治理的现有边界

这些约束直接影响选型，不能只写“支持 Team、Policy 和预算”就省略。

#### Team 不是成员访问边界

当前文档说明 Team 没有成员列表，登录用户可以选择任意 Team 或不选 Team。Agent Policy 只约束绑定了对应策略的 Agent。

因此，不能把 Team 当作“只有特定部门员工才能得到这些权限”的授权机制。严格部门隔离、强制策略和组织级预算要求，需要额外检查入口授权与平台控制。

#### 标准 Agent 不受 Team AgentPolicy 统一约束

标准 Agent 不选择策略管理的 Team/Sandbox，其配置与治理路径不同。

安全文档指出，标准 Agent 的网络配置允许访问公共 IPv4。如果用户自行提供其它模型服务凭证，工具可能绕过 AI Gateway 调用模型。

“配置了模型网关”不等于“所有模型调用被网络强制经过网关”，更不能直接等同于全组织不可绕过的消费上限。

#### Admission 与执行开关不是同一个控制

参考部署文档说明 `make deploy` 安装并强制 Sandbox admission，但默认不开启 Sandbox execution。执行能力需要配置平台注册、存储和相应开关。

部署了 webhook 不代表策略沙箱已能运行，也不代表所有标准 Agent 自动转为受策略治理的 Agent。

#### 敏感数据保留需要单独管理

安全文档警告，对话内容可能保存在 AI Gateway 数据库、容器日志和 Agent memory notes，默认不自动脱敏。

上线前必须明确读取权限、数据保留、删除、备份、外部接收方与合规要求。

#### CetiAdmin 是高权限信任边界

参考文档中的默认 CetiAdmin 能在标准 Agent namespace 中读取 Secrets、执行 `kubectl exec` 和删除 Pod。其 owner 和配置必须严格审核，不能把“运维 Agent”视为普通低权限助手。

roadmap 中“对 CetiAdmin 每次变更进行平台管理员批准”的流程仍是计划项，不能把它当作当前默认已实现的逐次人工审批。

**CetiRun 提供治理机制，不等于严格企业安全要求已全部默认满足。** prompt injection、合法权限滥用、集群管理员访问和外部服务的数据使用仍需独立控制。

### 12.8 可以组合，但不是现成兼容

#### 方向 A：保留 Agent 托管，隔离危险工具执行

```text
员工 → CetiRun Portal + Agent
                    ↓ 工具调用
        OpenSandbox 或基于 Substrate 的执行服务
                    ↓
              运行不可信代码
```

个人 Agent 仍由 CetiRun 托管，高风险代码交给外部沙箱。需要自行适配工具接口、身份映射、文件传输、网络策略和生命周期。

这是架构建议，不是本文确认的 CetiRun 内置集成。

#### 方向 B：替换底层 Agent 运行后端

将 CetiRun 的用户、策略与预算层接到 Substrate Actor 或 OpenSandbox Fast Sandbox，需要改造 Operator 资源模型、HOME、endpoint、入口路由、暂停恢复、凭证、策略映射、日志、终端和健康检查。

不是替换一个镜像或 RuntimeClass 就能完成。特别要核对两个系统的身份、策略和凭证代理是否冲突，不能把所有上层权限直接转交给新执行环境。

如果只是偶尔执行不可信代码，方向 A 通常比替换整个托管后端更容易控制范围。是否采用仍需 PoC 验证。

### 12.9 场景化选择

| 目标 | 优先考虑 |
| --- | --- |
| 员工自助创建 Hermes/OpenClaw，统一登录、模型、预算和技能 | CetiRun |
| 给已有 Agent 增加命令、文件、代码和终端能力 | OpenSandbox |
| 大量长期存在、可休眠恢复的有状态 Actor | Agent Substrate |
| 高密度 microVM、内存 checkpoint 和跨节点恢复 | Substrate 与 OpenSandbox + Fast Sandbox 同条件对比 |
| 已使用 CetiRun，仅需隔离高风险工具 | 评估工具层接入沙箱服务 |
| 普通聊天、RAG、可信 API 调用 | 通常不需要完整执行平台 |
| 单用户本地 Agent | 直接运行 Agent 软件可能更简单 |

CetiRun 对 Azure/AKS、Entra ID、Istio、Kata、Cilium、存储与可观测性服务有较明确的技术取向。部署前应核对所选版本的 Kubernetes、节点、权限和云服务前提，而不是假设任意 Kubernetes 集群直接可用。

## 十三、三方最终判断

### 13.1 先确定要管理的对象

- **管理执行实例的状态与资源**：优先看 Agent Substrate。
- **给开发者提供可编程沙箱能力**：优先看 OpenSandbox。
- **让企业员工使用自己的 Agent 并集中治理**：优先看 CetiRun。

三者不是简单的三选一，但也不是默认集成的三层产品。应明确哪一个负责用户入口、执行状态、安全策略和生命周期，避免同时存在互相争用的控制器或重复的凭证与网络代理。

### 13.2 三个不能混淆的边界

1. **持久 HOME 不等于内存 checkpoint。** 能恢复文件和对话，不代表恢复变量、进程和连接。
2. **组织治理不等于沙箱隔离。** 企业登录、模型预算与防止容器逃逸解决不同问题；任何一层都不能替代其它层。
3. **可设计组合不等于开箱即用集成。** 架构建议必须通过接口、身份、数据和故障恢复验证。

另外，共享池 roadmap、schema 中的运行时选项和已经稳定可用的后端必须分开描述。

### 13.3 以相同需求进行验收

企业员工平台重点验证登录与所有权、强制策略边界、模型与预算可绕过性、数据保留和高权限管理员控制。

沙箱 API 平台重点验证 SDK/工具接口、镜像与协议兼容性、执行隔离和应用集成成本。

有状态执行基础设施重点验证快照正确性、持久化完成点、恢复降级、跨节点故障、容量复用和端到端尾延迟。

组合方案则必须额外验证身份映射、文件与秘密流向、重复重试的副作用，以及谁最终负责暂停、恢复和删除。

**如果目标是“企业内部 Agent 服务”，CetiRun 更接近交付给员工的产品形态；如果目标是“通用沙箱或高密度有状态运行平台”，Substrate 和 OpenSandbox 更接近应当评估的基础设施。最终选型仍应以实际需求、安全与状态契约，以及可验证的工程收益为准。**

## 十四、Kubernetes SIG Apps Agent Sandbox 的架构与关联

[kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) 是 Kubernetes SIG Apps 社区维护的沙箱编排项目。它通过 CRD 和 Controller 管理单实例、有状态、可隔离的执行环境。

它不是会规划任务的 AI Agent，也不自行实现 gVisor/Kata 等底层隔离运行时，而是把“一个沙箱执行环境”变成 Kubernetes 可以声明、管理、预热和回收的资源。

**与前三个项目最明确的关联是：OpenSandbox 已提供其实际后端集成。** 不能因为 Substrate 或 CetiRun 也使用 Sandbox 概念，就认定它们依赖此项目或可以直接互换资源。

以下事实对应文末固定提交；参考代码采用 `agents.x-k8s.io/v1beta1`。API、默认值和 roadmap 均应与实际部署版本一起核对。

### 14.1 为什么已有 Pod，还需要 Sandbox？

独立执行环境通常不只有一个 Pod，还需要稳定资源身份、持久目录、访问入口、到期回收、暂停保留数据、模板、安全默认值和预热分配。

```text
原生资源拼装：
Pod + PVC + Service + RuntimeClass + NetworkPolicy + 自建生命周期管理

Agent Sandbox：
Sandbox CRD → Controller → Pod + 持久卷 + 可选 Service + 生命周期管理
```

Deployment 侧重可替换副本，StatefulSet 侧重带稳定编号的一组实例，Sandbox 则侧重独立执行环境及其申请、预热和生命周期。它也可承载开发、代码解释器、构建等非 AI 专属场景。

### 14.2 核心架构与五类组件

```text
用户 / 应用 / SDK
        ├─ 直接创建 Sandbox
        └─ 创建 SandboxClaim
                     ↓
          SandboxTemplate + SandboxWarmPool
                     ↓
          Agent Sandbox Controller
                     ↓
          Kubernetes API / Scheduler
                     ↓
          Pod + PVC + 可选 Service
           ↓
      RuntimeClass → gVisor / Kata / 配置的运行时

数据访问：客户端 → Ingress/Gateway → 可选 Sandbox Router → Sandbox Pod
```

#### Sandbox：执行环境资源

核心资源包含 `podTemplate`、持久卷模板、可选 Service、运行状态意图和到期策略。Controller 管理实际 Pod 与关联资源。

稳定资源名、UID、标签和服务入口有助于定位实例，但不等于 Substrate 的密码学 Actor 身份，也不构成用户授权。

#### SandboxTemplate：复用环境配置

模板定义镜像、资源、运行时、卷和安全配置。适合标准化 Python、浏览器、构建环境，避免每个用户自行拼装 Pod。

平台仍需通过 RBAC/admission 限制谁能选择、修改或绕过模板，不能把模板默认值当成不可绕过的安全控制。

#### SandboxWarmPool：预热池

提前准备可分配的 Sandbox/Pod，把调度、镜像准备和初始化成本前移：

```text
冷创建：请求 → 创建资源 → 调度 → 拉镜像 → 启动 → 可用
预热：  提前创建与启动 → 请求到来 → 分配已有环境 → 可用
```

预热不消除成本。未分配环境仍可能消耗 CPU、内存和存储；池过小导致冷启动，过大增加空闲成本。

#### SandboxClaim：声明式申请

应用申请符合模板要求的执行环境，由 Controller 匹配预热候选，必要时走冷创建路径，再通过状态返回分配结果。

这更像“我要一个符合要求的环境”，而不是“我要手动创建所有 Pod 配置”。分配过程的身份绑定、权限和数据清理仍需验证，不能假定用过的环境可以直接安全转交另一租户。

#### Sandbox Router：可选访问代理

Router 为 SDK 和外部客户端提供到 Sandbox 的 HTTP 代理路径及相应连接升级能力。它不是完整企业登录和租户授权产品；入口认证、authorizer、限流和网络边界仍需配置。

### 14.3 暂停是保留卷后重建，不是内存 checkpoint

当前 API 的状态意图为：

```yaml
# 字段片段，不是可直接 apply 的完整资源。
spec:
  operatingMode: Running
```

或将其设为 `Suspended`。对应过程：

```text
Suspended → 终止并销毁 Pod → 保留 Sandbox 对象和其持久卷
Running   → 根据当前 podTemplate 创建新 Pod → 重挂持久卷 → 应用重新启动
```

| 状态 | 暂停与恢复语义 |
| --- | --- |
| Sandbox 对象、元数据 | 保留 |
| 对应 PVC 中的数据 | 暂停时保留，恢复时重新挂载 |
| Python 变量、进程、子进程 | 不保留 |
| 未写入持久卷的 rootfs 修改 | 不应作为持久状态依赖 |
| 连接和会话句柄 | 需要应用重建 |

这是“保留持久数据后重建进程”，不是“把进程冻结并原样恢复”。与 CetiRun 的持久 HOME 思路相近，但不意味着存在代码依赖；与 Substrate/Fast Sandbox 的内存 checkpoint 能力有实质差别。

`shutdownTime` 控制到期时间，`shutdownPolicy` 控制到期后保留还是删除 Sandbox 对象。暂停不会取消到期；删除对象还会影响所属 PVC，最终存储数据处理受回收策略约束。

**Suspend、过期 Retain 和 Delete 不等价。** 必须区分保留 CR、保留卷、保留进程和保留底层磁盘的不同含义。

### 14.4 WarmPool 与高密度 Worker 模型不同

| 维度 | SIG Apps Agent Sandbox | Agent Substrate | OpenSandbox Fast Sandbox |
| --- | --- | --- | --- |
| 主要对象 | Kubernetes Sandbox CRD | Actor | Sandbox + Fast Sandbox 后端 |
| 当前主要运行模型 | 一个 Sandbox 对应一个 backing Pod | 多 Actor 复用 Worker | 多 microVM 复用 Fastlet |
| 预热重点 | Sandbox/Pod 环境 | Worker 与模板/快照能力 | Fastlet 与相关运行资源 |
| 暂停恢复 | 删除 Pod，保留卷后重建 | 不同保真度的快照 | microVM checkpoint |
| 生命周期状态 | Kubernetes CRD 与协调循环 | 独立控制面数据库和调度 | FastPath + CRD 持久化 |

参考 roadmap 仍将 Multi-Sandbox per Pod、自动按活跃度暂停与访问恢复等列为计划方向。不能把未来方向当作默认已实现能力。

一沙箱一 Pod 也不能直接推导性能差。预热、缓存、API 与控制器调优、CNI、镜像和实际负载都会影响表现，应测量完整路径，而不是只按架构标签排名。

### 14.5 安全职责：编排隔离，而不是自动提供全部隔离

#### RuntimeClass 与节点运行时

节点必须安装相应运行时，模板也必须使用正确的 `runtimeClassName`。仅创建 Sandbox CRD 不会自动获得 gVisor 或 Kata 隔离。普通容器路径不能宣称具备与 VM 相同的边界。

#### 模板默认值与直接创建路径

参考安全文档说明，通过 SandboxTemplate 创建时，未指定的 `automountServiceAccountToken` 默认设为 `false`；Managed NetworkPolicy 默认模式限制入口，并阻止部分内部网络和云 metadata 访问。

这些配置依赖可执行 NetworkPolicy 的网络实现，且“允许公共互联网出口”不是严格的目标域名白名单。

裸 Sandbox CRD 不应被假定具有与模板路径相同的全部默认保护。管理员仍应通过 admission、RBAC、资源限额和网络策略强制约束。

#### Router 的默认授权边界

参考 threat model 明确说明 Router 默认 authorizer 为 `AllowAll`。IP 格式和地址类别校验不能替代租户授权。

知道 Sandbox ID 不等于拥有访问权限。生产入口需要认证、合适的 authorizer、限流、连接控制和阻止绕过代理的网络配置。WebSocket 等长连接也应单独审查资源限制。

### 14.6 与 OpenSandbox：已有 provider，但不是全部能力自动互通

```text
应用 → OpenSandbox SDK/API → OpenSandbox Server
                               ↓
                    agent-sandbox workload provider
                               ↓
                    SIG Apps Sandbox CRD / Controller
                               ↓
                         Pod / PVC / Service
```

该链路中，OpenSandbox 提供开发者执行接口，SIG Apps 项目负责 Kubernetes 编排，底层 runtime 提供实际隔离。

参考集成配置使用 `workload_provider = "agent-sandbox"`，并有以下边界：

- provider 使用 `agents.x-k8s.io/v1beta1`，没有 `v1alpha1` fallback；旧 CRD/controller 必须按兼容迁移流程升级。
- pause/resume 通过 patch `spec.operatingMode` 实现，销毁并重建 Pod，不保存内存或未持久化 rootfs 修改。
- 当前 provider 明确拒绝 `poolRef`。上游有 SandboxClaim/WarmPool，不代表此适配完整暴露这些能力。
- provider 为新资源设置 `spec.service: true`，因为 ingress 使用 `status.serviceFQDN`。
- 当前上游 API 未指定 `service` 时不一定为新资源自动创建 Service。升级时不能把旧示例默认值套用到新资源；provider 也不会自动重写所有已有资源。

**同一个 OpenSandbox pause API，在 Docker、SIG Apps provider、Fast Sandbox 下可以有完全不同的状态与资源回收语义。**

### 14.7 与 Substrate：目标重叠，不是默认依赖

SIG Apps 路径以 Sandbox CRD、Controller、Pod、PVC、RuntimeClass 和 NetworkPolicy 为中心；Substrate 以 Actor API、独立状态数据库、Worker 调度、快照和身份路由为中心。

不能把 SIG Apps 项目当作 Substrate 的默认底座，也不能把 Substrate 当作它的 UI。参考架构没有给出这种默认依赖。

- 需要 Kubernetes 原生单 Pod 环境管理：先评估 SIG Apps Agent Sandbox。
- 需要复杂内存状态恢复、多实例复用 Worker 与 Actor 路由：先评估 Substrate。
- 只需要持久工作目录：不必因为“有状态”就直接选内存快照平台。

若要组合，应明确 Actor 与 Sandbox 的生命周期、身份、存储和后端映射，而不是同时让两个控制器管理同一个 Pod。

### 14.8 与 CetiRun：潜在执行层，不是已接通的依赖

CetiRun 提供员工 Portal、模型/预算/技能、连接和 Agent Operator；SIG Apps 项目提供执行环境资源管理。

可以设计让 CetiRun Operator 创建 SIG Apps Sandbox，以复用模板、预热与生命周期能力，但需要适配 HOME、PVC、路由、暂停恢复、策略、终端、桌面、日志和健康检查。这是候选集成方案，不是已确认的开箱即用能力。

CetiRun 自己的 Sandbox CRD 与 `agents.x-k8s.io` 下的 Sandbox 不是同一种资源，不能直接互换 YAML。

## 十五、四个项目放在一起，应该怎样理解？

最常见的误区是：都有 Agent、Sandbox 和 Kubernetes，所以是四种可直接替换的实现。正确做法是先按职责分层，再看具体后端，最后区分真实集成与架构候选。

### 15.1 先分四类问题，不要先比较项目名称

| 层次 | 核心问题 | 典型能力 |
| --- | --- | --- |
| 用户与治理 | 谁能使用哪个 Agent，以及哪些模型、预算和账户？ | 登录、所有权、策略、模型网关、技能、审计 |
| 应用与工具接口 | 应用如何得到可操作的执行环境？ | 创建沙箱、命令、文件、代码解释器、终端 |
| 执行环境管理 | 环境如何创建、分配、暂停、恢复和回收？ | 模板、预热、生命周期、持久状态、路由 |
| 隔离运行时 | 不可信代码如何与节点和其它租户隔离？ | gVisor、Kata、Firecracker 与宿主机配置 |

CetiRun 重心是用户治理并管理完整 Agent 部署；OpenSandbox 重心是接口和后端适配；SIG Apps 项目重心是 Kubernetes 执行环境管理；Substrate 重心是有状态 Actor 调度、身份与恢复。

这些是职责重心，不是互不重叠的层。不能画成 `CetiRun → OpenSandbox → Substrate → SIG Apps Agent Sandbox` 并声称是现成依赖链，也不需要为了一个 Agent 同时安装四套平台。

### 15.2 看主要管理对象

| 项目 | 主要对象 | 日常操作 |
| --- | --- | --- |
| SIG Apps Agent Sandbox | Kubernetes 执行环境 | 提交 CRD、申请模板、分配预热实例、暂停回收 |
| Agent Substrate | 有身份和状态的 Actor | 创建 Actor、路由、分配 Worker、快照恢复 |
| OpenSandbox | 可通过 API 操作的沙箱 | 创建环境、运行代码、命令、文件操作 |
| CetiRun | 属于员工的完整 Agent | 创建个人 Agent、模型、技能、连接和预算 |

同样提供 Python 环境，SIG Apps 首先关心模板/PVC/RuntimeClass/Claim，Substrate 关心 Actor 和恢复状态，OpenSandbox 关心 SDK 操作，CetiRun 关心员工如何拥有并使用 Agent。

### 15.3 真实关系图与平行后端

```text
OpenSandbox API
    ├─ Docker
    ├─ 自身 Kubernetes 后端
    ├─ SIG Apps Agent Sandbox   ← 已有 provider，有明确适配限制
    └─ Fast Sandbox            ← 另一条独立后端

应用 → Substrate API → Actor 控制面 → WorkerPool → 沙箱/快照

员工 → CetiRun Portal/治理 → Agent Operator → 工作负载/持久 HOME
```

SIG Apps Agent Sandbox、OpenSandbox BatchSandbox、Fast Sandbox 和 CetiRun Sandbox 属于不同资源模型。

选择一个 OpenSandbox 后端，不要求安装其它后端。“可以调用 API 组合”与“项目已提供受支持的集成”必须分开描述。尤其不能由 SIG Apps 的某项能力推导出 OpenSandbox provider 已完整支持它。

### 15.4 有状态至少有三种含义

1. **应用数据状态**：对话、任务记录、文件和记忆笔记；通常可用数据库、对象存储或持久卷。
2. **执行环境状态**：依赖、rootfs 修改、工作目录和工具初始化结果；可用镜像、卷或文件系统快照保存。
3. **进程状态**：变量、内存对象、解释器和中间计算；通常需要进程或 VM checkpoint。

| 项目或路径 | 主要状态语义 |
| --- | --- |
| SIG Apps 暂停 | 销毁 Pod，保留 CR 与对应持久卷 |
| CetiRun 暂停 | 停止工作负载，保留 HOME 等应用状态 |
| OpenSandbox Docker pause | 冻结进程，内存仍驻留 |
| OpenSandbox agent-sandbox provider | 上游 Pod 重建与持久卷语义 |
| OpenSandbox Fast Sandbox | 对应 microVM 磁盘、VM 状态、内存 checkpoint |
| Substrate | 按配置和实际支持范围提供卷、rootfs、内存快照 |

相同的 pause/resume 或“记忆”表述不构成相同恢复保证。内存恢复也不自动恢复外部事务、锁、连接和副作用的一致性。

### 15.5 预热、密度与资源释放是三件事

必须区分：

1. 提前准备环境，减少请求等待；
2. 多个执行实例复用一个工作单元，提高密度；
3. 不活跃实例释放资源，需要时从状态恢复。

SIG Apps WarmPool 主要提前准备 Sandbox/Pod；Substrate 通过 Worker 承载 Actor 并协调状态；Fast Sandbox 通过 Fastlet 承载 microVM；CetiRun 的个人 Agent 托管不能直接当作高密度内存恢复池。

**预热启动快不等于空闲成本低，暂停不等于释放内存，释放内存不等于节点账单下降。**

应分别测量分配延迟、应用就绪时间、活跃密度、预热空闲成本、暂停资源回收和节点实际缩容。

### 15.6 身份与安全需要拆开

| 身份 | 回答的问题 |
| --- | --- |
| 用户身份 | 谁在访问平台？ |
| 执行实例身份 | 请求来自哪个 Sandbox 或 Actor？ |
| 外部服务身份 | 实例能代表谁访问代码仓库、云和其它 API？ |

CetiRun 强调员工与外部账户，Substrate 强调 Actor 身份与边界，OpenSandbox 提供 API 和后端相关凭证保护，SIG Apps 依托 Kubernetes RBAC、模板和运行时编排。

资源 UID、标签和 Service 名称不是完整认证方案。入口登录不等于运行时隔离，使用 Kata 也不等于租户授权正确。

还要分别验证模板是否能被绕过、公共出口是否允许凭证外传、路由是否检查所有权，以及高权限管理员能访问哪些数据。不能只检查某一层就宣称整个系统安全。

### 15.7 组合前明确生命周期控制权

一个需要防止的设计问题是：上层要求 Agent Running，下层因空闲暂停，上层发现 Pod 缺失又重新创建，两个系统反复协调。这是集成风险示例，不是已确认发生的产品缺陷。

| 职责 | 必须确定的责任方或协议 |
| --- | --- |
| 创建和删除 | 谁最终决定实例存在？ |
| 暂停和恢复 | 谁判断空闲，谁执行，谁更新状态？ |
| 到期回收 | 上层租期与下层 TTL 如何对应？ |
| 持久数据 | 谁拥有卷、快照和删除权限？ |
| 用户授权 | 谁验证用户与实例的关系？ |
| 外部凭证 | 谁保存、注入、撤销与轮换？ |
| 故障重试 | 如何避免重复创建和外部副作用？ |
| 路由 | 恢复或迁移后谁刷新 endpoint？ |

通常由上层表达业务意图，下层负责执行，通过明确接口同步状态，而不是多个 Controller 直接争用相同 Pod。删除尤其需要端到端定义，不能只删除上层记录却遗留秘密、卷或快照。

### 15.8 从工具层集成，比立刻替换托管层更可控

```text
用户 / 企业 Agent 平台
    ↓
常驻 Agent
    ├─ 对话、规划、审批、模型调用
    └─ 代码执行工具
             ↓
       沙箱执行服务
             ↓
       隔离执行环境
```

已有 CetiRun 或自建 Agent 服务时，可以把高风险执行交给 OpenSandbox，或封装 Substrate/SIG Apps 的执行服务，而不立即迁移整个 Agent。

优点包括：主会话和治理保持不变、按风险逐步迁移、任务输入输出更明确、容易建立独立权限边界。

代价是仍需适配工具协议、文件传输、身份映射和清理。不能把主 Agent 的整个 HOME、所有 token 和权限原样复制到不可信环境。

只有整个 Agent 的资源、复杂状态或恢复成为主要瓶颈时，才值得进一步评估替换完整托管后端。

### 15.9 按真实目标决定 PoC 起点

| 主要目标 | 建议起点 | 重点验证 |
| --- | --- | --- |
| Kubernetes 原生单实例环境 | SIG Apps Agent Sandbox | CRD、RuntimeClass、PVC、模板、预热与回收 |
| 快速接入命令、文件和代码 | OpenSandbox | SDK、镜像、工具协议、后端状态语义 |
| 大量有状态 Actor | Substrate | 快照、路由、Worker 复用、故障恢复 |
| 高密度 microVM 与内存恢复 | Substrate 对比 OpenSandbox Fast Sandbox | 正确性、端到端延迟、完整成本 |
| 员工自助使用完整 Agent | CetiRun | 登录、所有权、策略、预算、连接和数据保留 |
| 已有平台，仅缺危险代码隔离 | 外接沙箱服务 | 工具接口、数据传递、最小权限和清理 |
| 普通聊天/RAG/可信 API | 暂不引入完整沙箱平台 | 现有应用与数据权限是否足够 |

建议起点只是 PoC 顺序，不是跳过安全、可靠性和成本测试后的最终决定。

### 15.10 选最少需要补齐的，而不是功能最多的

最终回答四个问题：

1. 核心抽象是否匹配业务对象：员工 Agent、可调用沙箱、Kubernetes 环境，还是 Actor？
2. 状态和安全契约是否足够：文件还是内存、什么隔离、何种身份与凭证边界？
3. 还需自建多少关键能力：一个适配器，还是完整授权、快照、路由、预算和故障恢复？
4. 复杂度是否被真实收益覆盖：减少开发维护、降低成本，还是提高隔离和恢复能力？

好的结论应是：项目覆盖当前最重要的需求，剩余适配可控，并且真实负载验证了安全、状态正确性和成本收益。

不能仅凭 Agent、Sandbox、microVM、Kubernetes 等标签选型。执行平台还需要明确维护者、升级兼容性、数据迁移、故障排查和退出路径。

**最终总结：SIG Apps Agent Sandbox 是 Kubernetes 沙箱工作负载 API；Substrate 是有状态 Actor 执行平台；OpenSandbox 是面向应用的沙箱接口与后端适配平台；CetiRun 是面向员工的 Agent 托管与治理产品。它们有交集也可组合，但只有明确职责、状态语义和控制权，组合才有价值。**

## 参考资料

本文技术描述参考以下上游资料；为便于复核，文档链接固定到调研时的提交：Agent Substrate `081ef6dc657e0bc0307367c0fd84080438e730d8`，OpenSandbox `4d808c9802f0e8e6aac091da5158467fd5c49b3d`，CetiRun `f5aa2f58631181653e265702fb99f3a925550c3b`，SIG Apps Agent Sandbox `bc731ac9751bcf5cf204ffa611cdc14916f85330`。这些是主分支调研快照，不等于某个发布版本的统一功能承诺。部署时请另外核对所选版本，避免把历史文档当作最新能力清单。

1. [项目 README](https://github.com/agent-substrate/substrate/blob/081ef6dc657e0bc0307367c0fd84080438e730d8/README.md)
2. [Architecture：组件、调度与生命周期](https://github.com/agent-substrate/substrate/blob/081ef6dc657e0bc0307367c0fd84080438e730d8/docs/concepts/architecture.md)
3. [Glossary：Actor、Worker 与快照术语](https://github.com/agent-substrate/substrate/blob/081ef6dc657e0bc0307367c0fd84080438e730d8/docs/reference/glossary.md)
4. [Security Overview：边界、原则与实现状态](https://github.com/agent-substrate/substrate/blob/081ef6dc657e0bc0307367c0fd84080438e730d8/docs/security/security.md)
5. [Egress Traffic：出口协议及连接限制](https://github.com/agent-substrate/substrate/blob/081ef6dc657e0bc0307367c0fd84080438e730d8/docs/guides/egress-traffic.md)
6. [Request Parking：暂时容量不足时的请求等待](https://github.com/agent-substrate/substrate/blob/081ef6dc657e0bc0307367c0fd84080438e730d8/docs/concepts/request-parking.md)
7. [OpenSandbox README](https://github.com/opensandbox-group/OpenSandbox/blob/4d808c9802f0e8e6aac091da5158467fd5c49b3d/README.md)
8. [OpenSandbox Architecture：接口、后端与组件](https://github.com/opensandbox-group/OpenSandbox/blob/4d808c9802f0e8e6aac091da5158467fd5c49b3d/docs/architecture/index.md)
9. [Fast Sandbox Integration：FastPath、Fastlet 与 CRD](https://github.com/opensandbox-group/OpenSandbox/blob/4d808c9802f0e8e6aac091da5158467fd5c49b3d/docs/architecture/fast-sandbox/index.md)
10. [Fast Sandbox Checkpoints：暂停、恢复和快照](https://github.com/opensandbox-group/OpenSandbox/blob/4d808c9802f0e8e6aac091da5158467fd5c49b3d/docs/architecture/fast-sandbox/checkpoints.md)
11. [Auto-Pause and Wake-on-Access：自动休眠与访问唤醒](https://github.com/opensandbox-group/OpenSandbox/blob/4d808c9802f0e8e6aac091da5158467fd5c49b3d/docs/guides/auto-pause-wake.md)
12. [Credential Vault：凭证注入与恢复约束](https://github.com/opensandbox-group/OpenSandbox/blob/4d808c9802f0e8e6aac091da5158467fd5c49b3d/docs/guides/credential-vault.md)
13. [Secure Container Runtime：隔离后端](https://github.com/opensandbox-group/OpenSandbox/blob/4d808c9802f0e8e6aac091da5158467fd5c49b3d/docs/guides/secure-container.md)
14. [Kubernetes Deployment：部署、认证与组件限制](https://github.com/opensandbox-group/OpenSandbox/blob/4d808c9802f0e8e6aac091da5158467fd5c49b3d/docs/deployment/index.md)
15. [CetiRun Overview：企业 Agent 平台能力](https://github.com/Azure/cetirun/blob/f5aa2f58631181653e265702fb99f3a925550c3b/site/content/en/docs/overview/_index.md)
16. [CetiRun Architecture：组件与资源模型](https://github.com/Azure/cetirun/blob/f5aa2f58631181653e265702fb99f3a925550c3b/site/content/en/docs/concepts/architecture.md)
17. [CetiRun Glossary：Sandbox、Team 与隔离类型](https://github.com/Azure/cetirun/blob/f5aa2f58631181653e265702fb99f3a925550c3b/site/content/en/docs/concepts/glossary.md)
18. [CetiRun Agent Lifecycle：暂停与 HOME 保留](https://github.com/Azure/cetirun/blob/f5aa2f58631181653e265702fb99f3a925550c3b/site/content/en/docs/guides/lifecycle.md)
19. [CetiRun Policy-bound Teams：策略范围与执行前提](https://github.com/Azure/cetirun/blob/f5aa2f58631181653e265702fb99f3a925550c3b/site/content/en/docs/operations/policy-teams.md)
20. [CetiRun Security：身份、数据和运维权限边界](https://github.com/Azure/cetirun/blob/f5aa2f58631181653e265702fb99f3a925550c3b/site/content/en/docs/security/_index.md)
21. [CetiRun Roadmap：计划而非已交付能力](https://github.com/Azure/cetirun/blob/f5aa2f58631181653e265702fb99f3a925550c3b/site/content/en/docs/overview/roadmap.md)
22. [CetiRun Agent Harness：Custom 镜像与运行契约](https://github.com/Azure/cetirun/blob/f5aa2f58631181653e265702fb99f3a925550c3b/site/content/en/docs/reference/agent-harness.md)
23. [SIG Apps Agent Sandbox README：架构与资源](https://github.com/kubernetes-sigs/agent-sandbox/blob/bc731ac9751bcf5cf204ffa611cdc14916f85330/README.md)
24. [Sandbox v1beta1 API：暂停、持久卷、Service 和到期语义](https://github.com/kubernetes-sigs/agent-sandbox/blob/bc731ac9751bcf5cf204ffa611cdc14916f85330/api/v1beta1/sandbox_types.go)
25. [Agent Sandbox Threat Model：模板默认值与 Router 授权](https://github.com/kubernetes-sigs/agent-sandbox/blob/bc731ac9751bcf5cf204ffa611cdc14916f85330/docs/security/threat_model.md)
26. [Agent Sandbox Roadmap：区分计划与已实现能力](https://github.com/kubernetes-sigs/agent-sandbox/blob/bc731ac9751bcf5cf204ffa611cdc14916f85330/roadmap.md)
27. [Agent Sandbox Configuration：控制器、WarmPool 和性能配置](https://github.com/kubernetes-sigs/agent-sandbox/blob/bc731ac9751bcf5cf204ffa611cdc14916f85330/docs/configuration.md)
28. [Sandbox Router：访问数据面](https://github.com/kubernetes-sigs/agent-sandbox/blob/bc731ac9751bcf5cf204ffa611cdc14916f85330/sandbox-router/README.md)
29. [OpenSandbox Agent Sandbox Integration：兼容性与生命周期](https://github.com/opensandbox-group/OpenSandbox/blob/4d808c9802f0e8e6aac091da5158467fd5c49b3d/docs/examples/agent-sandbox.md)
30. [OpenSandbox agent-sandbox provider：实际接口与限制](https://github.com/opensandbox-group/OpenSandbox/blob/4d808c9802f0e8e6aac091da5158467fd5c49b3d/server/opensandbox_server/services/k8s/agent_sandbox_provider.py)
