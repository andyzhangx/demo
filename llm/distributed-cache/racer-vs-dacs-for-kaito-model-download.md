# Racer vs DACS：KAITO 下载模型服务该选哪个

## 结论

**如果 KAITO 的“下载模型服务”主要面向 HuggingFace 或通用 HTTP 对象下载，优先选 Racer。**  
**如果模型源已经收敛到 Azure Blob / ADLS，且希望尽量复用现成 Azure 存储客户端与拦截层，才更适合选 DACS。**

一句话判断：

> **默认选 Racer。除非你已经决定把模型源统一收敛到 Azure Blob，并且希望围绕 Blob 读路径做缓存加速，那才选 DACS。**

---

## 背景

这两个项目都在解决“多个节点/Pod 重复拉取大对象”带来的问题，但设计中心并不一样：

- **Racer** 更像一个面向大对象分发的**通用分布式 read-through cache**。
- **DACS** 更像一个面向 **Kubernetes + Azure object storage** 的**分布式缓存/存储访问加速层**。

而 KAITO 当前 custom model 场景里，文档明确说明模型是在**服务启动时从 HuggingFace 动态下载**。这点会直接影响选型。

---

## 一、Racer 和 DACS 的本质区别

### 1. 设计目标不同

#### Racer

Racer 的核心目标是：

- 很多节点同时读取相同的大文件
- 降低源站重复读取
- 利用节点间共享缓存提升冷启动与扩缩容效率

典型对象包括：

- container image layers
- model weights
- datasets

它本质上是一个**通用对象读取加速层**，比较贴近“模型权重分发”问题本身。

#### DACS

DACS 的核心目标是：

- 在 Kubernetes 中为数据密集型 workload 提供高吞吐缓存
- 在应用和远端对象存储之间增加一层 node-local cache
- 通过客户端、Python adapter、StorageIntercept 等方式加速远端对象访问

从公开文档来看，DACS 当前主路径明显偏向：

- Azure Blob Storage
- ADLS / Azure 存储访问
- 与 Azure 存储客户端生态集成

它更像是**面向 Azure 对象存储访问的缓存层**。

---

### 2. 接入方式不同

#### Racer 的接入方式

Racer 由两部分组成：

- `racer-controller`
- `racer-dataplane`（DaemonSet）

每个 cache 在节点上提供两个 Unix socket：

- client socket：应用通过它读取对象
- origin socket：本地 origin 通过它响应 cache miss

Racer 的 miss 处理路径是：

1. 应用从本地 dataplane 读
2. 本地 miss 后，先尝试从其他 owner 节点拉 page
3. 如果 owner 都没有，再由 owner 调用本地 origin
4. origin 再去真正访问源站对象存储

这意味着：

- **优点**：抽象比较干净，源站类型理论上不受限
- **代价**：需要你实现或适配一个 origin，才能让它对接 KAITO 的模型下载源

#### DACS 的接入方式

DACS 的数据面一般通过以下方式接入：

- CacheClient
- Python client
- blobfile/boostedblob adapter
- StorageIntercept

DACS 的典型路径是：

1. 应用通过 DACS client 或 interception 发起读取
2. 访问某个 CacheServer
3. cache miss 时走 backing storage 路径读取远端对象
4. 再 best-effort 回填缓存

这意味着：

- **优点**：如果应用本来就在读 Azure Blob，接入可能更顺手
- **代价**：如果当前下载链路是 HuggingFace HTTP 下载，就不一定天然匹配

---

### 2.1 当前 KAITO POC 的 client 通信方式对比（2026-12-07 补充）

**范围限定：** 以下比较的是已核查的 Racer native-streaming POC，与本仓库 [DACS client 配置](./dacs.md)、[DACS 接入 KAITO](./enable-dacs-in-kaito-workspace.md) 记录的 RunAI + native client 接入方式。不是声称所有 DACS/Racer 版本都只有这一种通信实现，也不是重新对 DACS 集群做了一次现场协议抓包。两条路径都可消费已镜像到 Azure Blob 的模型；本文对 HuggingFace 下载服务的选型建议不能替代这两条实际 POC 路径的部署说明。

**核心区别：Racer POC 先连同 Pod 的 HTTP sidecar，再经同节点 Unix domain socket（UDS）访问 dataplane；DACS native client 在应用进程内按 locator 选择缓存服务器，通过 TCP 网络 RPC 访问。** 本仓库实际 DACS 注入示例使用 OCI ImageVolume 提供动态库，而非 hostPath socket；不要把“库挂载”和“通信端点”混为一谈。

#### Racer：本地 HTTP sidecar → 同节点 UDS → dataplane

```text
vLLM / RunAI Streamer
  │ 进程内加载 /opt/kaito/racer/libkaito_racer_cache.so
  ▼
HTTP：http://127.0.0.1:18080
  ▼
同 Pod 的 racer-object sidecar
  │ Unix domain socket
  │ /run/racer/kaito-model-cache/client/socket
  ▼
同节点 Racer dataplane（unbounded-system namespace）
  ├─ 本地 memory / NVMe 或其他配置的磁盘缓存
  ├─ 远端 peer
  └─ cache miss → origin → Azure Blob
```

当前 provider 配置为 `KAITO_RACER_ENDPOINT=http://127.0.0.1:18080`；`racer-object` 以 `sidecar --api=azure --cache=kaito-model-cache --listen=127.0.0.1:18080` 启动。HTTP 地址是 Pod 内的 loopback，不是跨节点的 Racer server 地址。peer 访问和 origin 回源在此接口之后的 Racer 缓存路径处理。

Racer DaemonSet 挂载宿主机 `/run/racer`，模型 Pod 的 sidecar 仅挂载对应 cache 的 client 子目录：

```yaml
# Pod volumes 中的片段
- name: racer-client
  hostPath:
    path: /run/racer/kaito-model-cache/client
    type: Directory

# racer-object 的 volumeMounts 中的片段
- name: racer-client
  mountPath: /run/racer/kaito-model-cache/client
  readOnly: true
```

`racer-client` 只是 volume 名称，不是独立服务或 client 进程。两个 namespace 下的 Pod 看到同一节点的同一宿主机 socket，因此不需要通过 Kubernetes Service DNS/ClusterIP 寻找对方。目录本身不保存模型权重；模型 sidecar 也不直接挂载 NVMe 设备。现场核查与完整说明见 [Racer + KAITO 设计文档 §6.2.1](./racer-kaito-design.md)。

#### DACS：进程内 native client → locator → 网络缓存服务

```text
vLLM / RunAI Streamer
  │ 进程内加载 libStorageDirect.so
  ▼
DACS native client
  ├─ locator / 配置确定 server 列表并选择目标
  │    │ TCP 网络 RPC
  │    ▼
  │  本机或远端 DACS server
  │
  └─ cache miss → 根据当前 client 策略访问 Blob
                  └─ 按配置触发 populate / 回填
```

本仓库实际 DACS 文档记录的是 discovery Service 加 server 端口，而不是固定的 `21212` 地址列表：

```yaml
# 来自 dacs.md 的连接配置示例；不是本次对当前 DACS 集群的查询
- name: CACHE_DISCOVERY_URL
  value: cache-sample-discovery.dacs-cache-system.svc.cluster.local
- name: CACHE_SERVER_PORT
  value: "9065"
```

client 从 discovery 服务引导获取 server 列表，再访问发现的 CacheServer，例如 `cache-sample-0.cache-sample.dacs-cache-system.svc:9065`。另一份接入记录使用 `cacheserver-discovery` 作为 Service 名称，具体名称由部署决定。文档记录了 TCP 端口及 `Download` / `Upload` RPC；**仅凭这些记录不能进一步断言这条模型权重链路一定是 gRPC**，也不能把 KV connector 的配置直接当作模型加载配置。

DACS 动态库的实际注入示例是 **OCI ImageVolume**：

```yaml
spec:
  volumes:
    - name: cache-client
      image:
        reference: <dacs-client-image>
        pullPolicy: IfNotPresent
  containers:
    - name: model
      volumeMounts:
        - name: cache-client
          mountPath: /opt/cache-client
          readOnly: true
      env:
        - name: RUNAI_STREAMER_EXPERIMENTAL_AZURE_CACHE_LIB
          value: /opt/cache-client/usr/local/lib/python3.10/dist-packages/dacs_client/libStorageDirect.so
```

这是将库文件提供给应用 `dlopen`，不是把 socket 暴露给应用，也不是一个负责转发数据的 sidecar 容器。动态库也可打包进兼容的 runtime 镜像，取决于集成方案；这些库分发方式本身不要求缓存 server 与 client 同节点。库 ABI、`LD_LIBRARY_PATH`、Kubernetes ImageVolume 支持与发现配置需要独立验证。

#### 逐项对比

| 维度 | 当前 Racer POC | 本仓库记录的 DACS native-client 集成 |
|---|---|---|
| 应用内加载库 | `libkaito_racer_cache.so` | `libStorageDirect.so` |
| client 首先连接的组件 | 同 Pod 的 HTTP `racer-object` sidecar | locator 选定的 DACS server |
| client 到缓存服务的关键入口 | sidecar → 同节点 UDS | native client → TCP 网络 RPC |
| 挂载的内容 / 用途 | hostPath 暴露 cache-specific 通信 socket | OCI ImageVolume 提供 native library；不是 hostPath socket |
| 是否要求本节点有可用缓存 daemon | 当前接入方式要求有本地 dataplane/socket | 网络访问远端 server 不天然要求同节点；库/配置仍须可用 |
| 缓存路由 / peer 选择 | 本地 dataplane 后的 Racer 缓存路径 | client 的 locator/路由层选择缓存 server |
| 跨 namespace 连接条件 | 同节点共享 socket 路径、文件系统及容器安全权限 | discovery Service/DNS、server 地址/端口可达及相应安全策略 |
| 典型 miss 回源责任 | Racer 的服务侧 origin 路径 | 所述 client 模式在客户端访问 backing store，并按策略回填 |

**回源责任不是仅仅换个传输协议。** [DACS server-side read-through 文档](./dacs-server-readthrough-proposal.md) 正是在提议将更多 miss 回源和合并责任移到 server；它是方案文档，不能据此把现有 client-direct 模式写成已经实现服务侧 read-through。实际 `DirectReadOnMiss`、populate 或 backoff 行为仍需依据所部署版本和配置核查。

#### 部署、安全和性能上的含义

- **Racer 更依赖节点级入口准备。** DaemonSet/cache placement 必须覆盖工作负载节点。`type: Directory` 不创建目录；改成 `DirectoryOrCreate` 只能创建空目录，不能产生可用 listener。目录/socket 存在也不等于服务已经就绪，需要连接重试与就绪诊断。
- **DACS 更依赖 client 配置和网络可达性。** native library、discovery/locator、server 列表、路由、端口和网络策略需要匹配。库文件挂载成功不是缓存服务连通证明。
- **namespace 不是两种路径的自动隔离墙。** Racer 的本地 UDS 通常不受标准 Kubernetes NetworkPolicy 控制，应限制 hostPath 挂载能力、cache-specific 路径和 Unix/SELinux/AppArmor 权限；DACS 网络路径需要核对相应网络与服务安全控制。两者完整的信任边界仍见本文第三节，不能由传输协议推出多租户隔离能力。
- **Racer 的只读挂载不等于只读协议。** `readOnly: true` 限制目录文件系统修改；Linux 上在权限允许时，仍能连接 socket 并双向发送/接收。主容器不需要因此获得整棵 `/run/racer` 或宿主机块设备访问权。
- **不能仅数通信层就断言性能高低。** 当前 Racer adapter 增加了 HTTP sidecar 这一层；DACS native client 的图示路径没有这层 adapter sidecar。但实际还取决于数据拷贝、请求粒度、并发、线程行为、缓存命中与回源策略。UDS 不自动等于全链路零拷贝，网络 RPC 也不自动代表更慢。
- **已有吞吐测试不是通信协议的单变量 A/B。** [测试报告](./racer-test-result.md) 中存在运行时、节点、热/冷缓存和持久化状态差异，不能把吞吐比率全部归因于 HTTP/UDS 或 RPC 的选择，也不能把 CPU streaming 吞吐当作物理链路带宽。

---

### 3. 对源站适配的自然程度不同

这点对 KAITO 最关键。

#### KAITO 当前事实

KAITO custom model 文档和 AKS 文档都说明：

- 模型支持**从 HuggingFace registry 动态下载**
- 当前 custom model 的用户路径是运行时下载模型权重
- 并不是“先把模型放进 Azure Blob，再由推理容器读取”这个默认模式

#### 这对选型的影响

如果模型源是：

- HuggingFace
- 通用 HTTP 下载站点
- 未来可能扩展为更多对象源

那么：

### **Racer 更自然**

因为 Racer 的 origin 机制本来就是为“任意对象源站接入”设计的。

反过来，DACS 当前公开文档的主实现路径明显偏向：

- Azure Blob
- Azure 身份认证
- Azure 存储客户端与 interception

所以：

### **如果不先把模型镜像到 Azure Blob，DACS 并不算特别顺手**

你最终往往需要二选一：

1. 改造 KAITO 下载服务，让它优先从 Azure Blob 读
2. 再为 DACS 补一层 HuggingFace 适配

这会让 DACS 的落地优势被削弱。

---

## 二、架构风格差异

### Racer 更像“模型分发层”

Racer 的几个关键特征：

- 对对象做固定 page 切分（文档中为 16 MiB pages）
- 节点间共享缓存页
- owner-based page placement
- 同节点同页请求合并
- 内存 + 本地盘双层缓存
- 同 Site 可使用 RDMA 加速节点间传输

对模型下载场景，这些特征很有价值：

- 多个 Pod / 节点同时拉同一模型时，不必每个节点都命中源站
- 可以显著降低 HuggingFace/对象源的瞬时压力
- 对扩容、滚动升级、冷启动都友好

所以从架构气质上看，Racer 更接近：

> **一个面向大模型权重分发的集群级缓存平面**

### Racer 缓存的模型权重保存在哪里？

**保存在运行 `racer-dataplane` 的参与节点上：内存 + 节点本地磁盘，并可通过网络复用其他节点的缓存页。** 不是打包进 `kaito-base` 镜像，也不是由每个 `racer-object` sidecar 各维护一份持久化的完整模型副本。

需要把模型源、分布式页缓存和最终消费数据分开：

| 层次 | 保存位置 | 作用 |
|---|---|---|
| 模型源文件 | 原始 HuggingFace/HTTP 源，或已经镜像到 Azure Blob 的完整对象 | 持久化模型供应与回源依据；具体取决于实际接入路径 |
| Racer 缓存 | Racer 节点的内存和本地磁盘 | 按需保存对象数据页并跨节点复用，可被淘汰，不保证每节点都有完整权重 |
| 消费端 | 普通下载流程的模型目录，或 streaming 推理进程的主机内存/GPU 显存 | 由下载或加载方式决定，不等同于 Racer 缓存 |

当前 [Racer 官方默认配置](https://unbounded-cloud.io/reference/racer/)中，文件型磁盘缓存位于节点上的：

```text
/var/lib/racer/slabs      # 默认 slab/checkpoint 目录，由 hostPath 提供给 dataplane
RACER_SLAB_DIRECTORY     # 对应配置项
```

这个目录保存 Racer 的 slab 缓存文件和 checkpoint，**不是一个能直接按模型名查找完整 `.safetensors` 文件的模型下载目录**。实际路径和介质应以部署版本的配置、节点挂载为准：

- 默认目录不意味着默认使用 NVMe；它可能位于 OS 盘或另一个挂载盘上。使用 SSD/NVMe 必须确认底层存储布局。
- 也可显式配置专用裸块设备保存缓存。Racer 会写入/覆盖所选设备的缓存区域，只能使用已确认可擦写的专用缓存盘；设备模式下 slab 目录仍用于 checkpoint。
- `/var/lib/racer/identity` 是节点身份状态，不是模型数据。
- `/run/racer/<cache>/client/socket` 和 `origin/socket` 是通信 socket，不是存储目录。例如 `/run/racer/models/client/socket` 只是 POC 客户端访问 dataplane 的入口。

对已有 Azure Blob Model Mirror 的 KAITO native streaming POC，读取关系是：

```text
Model Streamer → provider → racer-object sidecar → Racer dataplane
                                                ├─ 本地内存 / 磁盘缓存
                                                ├─ 其他节点的缓存页
                                                └─ miss → origin → Azure Blob
```

这里的持久模型源是 Azure Blob；它与本文讨论的传统 HuggingFace 下载入口是不同的接入场景，详见 [KAITO + Racer 设计文档](racer-kaito-design.md)。HuggingFace/通用 HTTP 入口仍需要相应 origin 适配，不能因缓存具有通用抽象就视为已接通。

**下载加速不等于取消本地模型文件。** 如果最终消费者仍使用普通下载方式，它可以在读取缓存后额外写出完整模型；native streaming 则不要求先在每个推理 Pod 落一份完整权重。Pod 重建可以复用仍可用的节点/跨节点缓存，但缓存淘汰、节点丢失或版本/身份变化都可能使其变冷。Racer 不提供模型持久性保证，也不是 PV/PVC；必须保留可靠的源文件，不能把缓存当备份。

上述路径是上游默认行为，**不是实际集群的磁盘布局或命中率验证结果**。本节没有推断 DACS 的磁盘目录；不能把 Racer 的路径配置直接套用到 DACS。

### DACS 更像“存储访问加速层”

DACS 的几个关键特征：

- 客户端通过 discovery service 拿到 CacheServer 列表
- 按 key hash 选择 cache server
- cache miss 时客户端继续访问 backing store
- 之后再 best-effort populate cache
- 提供 Python client、blobfile adapter、StorageIntercept

这更像：

> **一个面向对象存储读路径的加速层**

它非常适合“应用正在读 Azure Blob 文件”的场景，但不一定天然就是“模型下载分发服务”的最佳形态。

---

## 三、安全和信任边界

### DACS

DACS README 和 security model 写得很直接：

- 当前属于 **pre-release**
- 假设 **整个 Kubernetes 集群是单一 trust domain**
- **不适合 multi-tenant clusters**
- Reachability 在现阶段基本等价于 authorization

因此：

- 如果是单租户、受控 AKS 集群，可以评估
- 如果想把它作为强隔离的多租户缓存层，目前并不合适

### Racer

Racer 在安全设计上更完整一些，文档提到：

- controller 向 dataplane 签发短期证书
- 每 cache 独立加密 key，并周期轮换
- 节点间请求签名
- 节点间与落盘都做加密

但 Racer 也明确说明：

- cache hit **不会重新做调用者授权**
- cache 的访问边界主要仍然依赖 socket 挂载和文件系统权限
- 因此同一个 cache 的消费者原则上应属于同一信任域

所以这里不要误解成：

- Racer 适合严格多租户
- DACS 不适合

更准确的表述是：

- **DACS 公开声明自己当前是 cluster-wide single trust domain**
- **Racer 安全机制更细，但也不是一个细粒度多租户鉴权缓存系统**

对 KAITO 的模型下载缓存场景，如果 cache 仅在同一 workload/同一业务域内共享，这通常不是第一优先级问题。

---

## 四、对 KAITO 下载模型服务的建议

## 推荐方案：优先选 Racer

### 适用条件

如果你的目标是：

- 服务 KAITO 当前的 HuggingFace 动态下载模型路径
- 减少多个节点重复下载模型权重
- 降低源站压力和冷启动时间
- 未来保留对其他对象源的兼容性

那么更合适的选择是：

## **Racer**

### 原因

1. **更贴近 KAITO 当前模型来源现实**  
   KAITO 当前 BYO/custom model 主要是从 HuggingFace 动态下载，而不是从 Azure Blob 原生读取。

2. **源站抽象更通用**  
   Racer 的 origin 模型更适合承接 HuggingFace、HTTP、未来其他对象源。

3. **更像模型内容分发平面**  
   Racer 面向大对象共享、去重、跨节点复用，和模型权重分发的需求天然一致。

4. **避免被 Azure Blob 路径绑定**  
   如果后面模型源变化，不需要把整条下载链路重新绑死到 Azure 存储语义上。

---

## 五、什么情况下 DACS 反而更合适

只有在以下条件大部分都成立时，我才会优先考虑 DACS：

- 模型已经或准备统一**镜像到 Azure Blob / ADLS**
- 你更想复用 Azure 存储客户端能力，而不是自己设计一个通用 origin
- 部署环境是**单租户或强信任 AKS 集群**
- 可以接受 DACS 当前仍处于 **pre-release** 阶段
- 希望以最少业务改动复用 StorageIntercept / Python client / blob adapter

换句话说：

> **DACS 更适合“企业内部模型仓库已经是 Azure Blob”的场景。**

此时它的优势会更明显：

- 与 Azure 存储认证和客户端链路更一致
- 与现有 Blob 访问模式更贴合
- 可能比自研 origin 更快接入

---

## 六、建议的落地方向

### 方案 A：KAITO 原生 HuggingFace 下载加速

**建议选 Racer。**

思路：

- 在 KAITO 下载链路前接入 Racer
- 为 HuggingFace / HTTP 源实现一个 origin adapter
- 用模型文件 digest、repo+revision+filename 等构造稳定 key
- 利用节点间 page 共享能力避免重复拉取同一模型文件

这个方案最贴合当前问题本质：

> **解决模型权重下载的集群级去重与加速。**

### 方案 B：企业内模型仓库统一到 Azure Blob

**建议选 DACS。**

思路：

- 先把模型镜像/同步到 Azure Blob
- 下载服务改为优先从 Blob 读取
- 用 DACS client / interception 做缓存与吞吐加速

这个方案更像：

> **解决企业内部对象存储访问加速问题。**

---

## 最终建议

对“KAITO 下载模型服务”这个具体问题，我的推荐是：

## **优先选 Racer**

因为当前更核心的问题是：

- 模型来自 HuggingFace
- 多节点重复下载大权重文件
- 需要一个更通用、更偏内容分发的缓存层

而不是：

- Azure Blob 读路径已经稳定存在
- 只差一个对象存储缓存加速层

所以最终结论可以总结为：

- **HuggingFace / 通用模型下载源：选 Racer**
- **Azure Blob / ADLS 统一模型仓：选 DACS**
- **KAITO 当前默认场景：更适合 Racer**

---

## 参考依据

- Racer 文档：<https://unbounded-cloud.io/concepts/racer/>
- Racer 节点存储与配置参考：<https://unbounded-cloud.io/reference/racer/>
- Racer Azure Blob 接入指南：<https://unbounded-cloud.io/guides/azure-blob-cache/>
- DACS 仓库：<https://github.com/Azure/dacs>
- KAITO 仓库：<https://github.com/kaito-project/kaito>
- KAITO custom model 文档：<https://kaito-project.github.io/kaito/docs/custom-model/>
- AKS KAITO custom model 文档：<https://learn.microsoft.com/en-us/azure/aks/kaito-custom-inference-model>
