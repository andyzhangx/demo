# RunAI Streamer 性能分析：Qwen3-Coder-30B-A3B-Instruct Blob 直读

> 观测日期：2026-12-08（全部时间为 UTC）。目标 Pod：`qwen3-coder-30b-a3b-instruct-raw-qxjm9-0`。
> 本文记录三次同名 Pod 重建后的真实启动，只读采集，不是受控 A/B benchmark。对照报告：[Racer test results](racer-test-result.md)、[Racer / DACS / 原生 Blob 路径分析](racer-vs-dacs-for-kaito-model-download.md)。
> 文中引用的 JSON / 日志文件属于私有调查证据包，并未随本文上传；关键日志、计数器和计算方法在正文中列出。

## 最新结论与 Throughput 对比（第三次，08:22 UTC 采集）

**本轮是新 Pod 的第三次加载：原生 RunAI Azure Blob 直读，throughput 为 1.392232 GiB/s（1425.646 MiB/s），streaming 40.85 s，完整模型加载 47.780554 s。不是本机 NVMe 或 peer 权重缓存。**

统一计算口径：`throughput = 61,066,575,656 bytes / 2^30 / CPU streaming seconds`。这是权重流入 CPU 阶段的逻辑有效吞吐，包含 loader 等待/处理开销，**不是 NIC、NVMe 或 Blob 服务端物理带宽，也不是推理 tokens/s**。

| 场景 | Throughput（GiB/s） | 相对本轮吞吐（该行 / 第三次） |
|---|---:|---:|
| **本轮原生 Blob：第三次（08:08 创建，0.32/0.16 栈）** | 1.392232 | 1.000× |
| 第二次原生 Blob（07:24 创建，同节点同镜像） | 1.461271 | 1.050× |
| 首次原生 Blob（06:55 创建，同节点同镜像） | 0.775466 | 0.557× |
| Racer §34：origin-fill-dominant | 1.397363 | 1.004× |
| Racer §31：本机 warm NVMe + memory | 3.028364 | 2.175× |
| Racer §29：peer-dominant | 2.122907 | 1.525× |
| DACS 历史本机 warm | 2.251492 | 1.617× |
| DACS 历史跨节点 warm | 1.822258 | 1.309× |
| DACS 历史 partial-cold（混合缓存/Blob） | 0.270925 | 0.195× |
| 另存历史：较新栈原生 Blob（不同节点） | 4.033523 | 2.897× |

**最重要的吞吐结论：**

- **同节点、同镜像三次原生 Blob：0.775466 → 1.461271 → 1.392232 GiB/s。** 本轮相较第二次吞吐 **下降 4.72%**，streaming 耗时 **增加 4.96%**；相较首次吞吐仍 **提高 79.53%**，耗时 **下降 44.30%**。吞吐变化与耗时变化百分比不可混用。
- **对 Racer origin-fill：本轮 1.392232 vs 1.397363 GiB/s，吞吐低 0.37%，几乎处于同一量级。** Streaming 40.85 vs 40.70 s 仅差 0.15 s；不同栈、节点和回源填充成本，不构成受控性能优劣结论，也不能根据时间相似推断来源路径相同。
- **Racer 本机 warm / peer 吞吐分别为本轮的 2.175× / 1.525×。** 换方向表述，本轮吞吐分别低 54.03% / 34.42%；不同缓存场景不应直接归因到某个组件。
- 较新栈原生 Blob 的历史观测 **4.033523 GiB/s，是本轮的 2.897×**。该条来自已保存的历史证据，不是此次新测，也不是 Racer 报告某节新增的数据。说明仅用“没有 NVMe”不足以解释所有吞吐差异。
- 最近两次同节点同镜像的 native 结果为 **38.92 / 40.85 s，约 1.4 GiB/s**；不是受控重复实验，尚无加载期间 CPU/网络/Blob profile 来解释首次偏慢或后两次的波动。
- DACS partial-cold 是历史约 30% cache / 70% Blob-direct 的 **chunk 数**混合场景，不是纯无缓存基准。表内所有跨产品/版本比值只是观测比值，不是因果结论。

本轮对照报告固定在 [`f4b26c7` 的 racer-test-result.md](https://github.com/andyzhangx/demo/blob/f4b26c7d99d84f9fadf7e33d85148cf4d853c2f6/llm/distributed-cache/racer-test-result.md)（报告 blob `e9ae6ef771ac203546aed994c11ec910905d8c0d`，与上次一致，已重新获取并校验）；Racer §34/31/29 使用 vLLM 0.34 / RunAI 0.17.1 / CUDA13，而三次 raw 均为 vLLM 0.32 / RunAI 0.16 / CUDA12.9。历史比较的模型大小与数据来源限定见下文。

**来源证据更新：fresh inventory 仍没有 live Racer dataplane；旧远端 dataplane 已于 07:22:31 被驱逐，早于第二、第三次 Pod 创建。不能沿用首次零计数差分；本轮 cache counter delta 是不可用（null），不是 0。** Blob 路径判断依据当前原生 Azure loader、库映射、无权重缓存挂载/本地权重/provider，以及加载前缓存进程已终止的事件时序。物理 NVMe 存在和 LMCache KV-cache sidecar 都不是模型权重缓存命中证据。第三次详细数据见 §8；§7 保留第二次的原始观测。

## 历史首次观测说明（以下 §1–§6 仅对应 07:11 采集）

> 为保留可追溯性，以下历史正文中的“本次”“当前”和零计数差分均仅指 **06:55:44 创建、UID `45d5d5b0-…` 的首次观测**，不是上方 40.85 s 的第三次加载。第二次 38.92 s 及计数证据变化见 §7，第三次最新结果见 §8。

### 历史结论

**本次成功加载是原生 RunAI Azure Blob 直读路径，不是本机 NVMe cache，也不是 peer cache。** CPU streaming **73.34 秒，0.775466 GiB/s（794.077 MiB/s）**；完整模型加载 **80.288190 秒**。不能把节点存在 NVMe、LMCache sidecar 或远端 Racer 已缓存模型，等同于此 Pod 命中了模型文件缓存。

本次只读采集主要窗口 **2026-12-08 07:11:01–07:11:10 UTC**，补充读取 loader 源码/文件列表；没有修改集群、重启、清缓存、触发重载或 benchmark，也没有下载权重 payload。16 个 Blob HEAD 仅验证元数据。已有自动 startup-probe benchmark 的日志不代表调查主动运行了 benchmark。

## 1. 身份、成功加载和启动阶段

- Namespace `default`；Pod UID **`45d5d5b0-838e-4047-bb65-39b19d7c2056`**。
- 节点 `aks-ws74ac8a072-23569052-vmss000000`，**Standard_NC24ads_A100_v4**，**1× NVIDIA A100 80GB PCIe**，driver **580.159.04**。
- 主容器和 restartable-init `lmcache-mp-server` 均 Ready，**重启 0**；采集前后 UID、spec、containerID 不变。日志只有一次成功 CPU stream / full model load，非旧容器或上一次重启的耗时。
- 两容器均为 `mcr.microsoft.com/aks/kaito/kaito-base:0.7.1`，实际不可变 imageID：
  `sha256:af847d5096a22dad21b7c7873b64a71ec94cde06524d757803e5e1256f817d43`。

| 阶段（UTC） | 时间/时长 | 解释 |
|---|---:|---|
| Pod 创建/调度 | 06:55:44 | 当前 Pod，不是历史 Racer model0 |
| LMCache sidecar 启动 | 06:58:10 | 镜像拉取事件耗时 144.688 s，约 5.21 GB 镜像 |
| 主容器启动 | 06:58:25 | 创建至主启动 **161 s**，不能计为权重加载 |
| `Loading model from scratch` | 06:59:08.229645 | 模型初始化开始日志 |
| RunAI CPU stream 完成 | 07:00:26.431909 / **73.34 s** | 约 06:59:13.092 起，开始点由完成点减计时推算 |
| vLLM full model load 完成 | 07:00:28.173971 / **80.288190 s** | 包括 CPU stream，不能相加；GPU 模型内存 56.93 GiB |
| torch.compile | **47.84 s** | 07:00:29.216 开始，07:01:17.059 完成 |
| engine profile/KV cache/warmup 完成 | 07:02:05.412717 / **97.21 s** | **包含** compile；还包括 graph capture 等，非另一次加载 |
| 既有 startup-probe benchmark | 07:02:20.111–07:03:25.521 | 请求窗口 65.4 s；日志整个 benchmark phase 70.3 s |
| Ready=True | **07:03:26** | 主启动至 Ready **301 s（5m01s）**；创建至 Ready **462 s（7m42s）** |

Ready 延迟还包含镜像拉取、Python/引擎启动、compile/warmup 和自动 benchmark；不应把 462 s 称为下载模型耗时。full-load 起始日志与计时边界约有 0.34 s 的实现差异，以日志报告的 80.288190 s 为准。初始 `Invalid HF URI hf://az://...` 是 wrapper 获取模型大小的 warning，之后确实成功加载、Ready，不能误判为加载失败。

证据：`pod.json`、`pod-final.json`、`events.json`、`logs-qwen3-coder-30b-a3b-instruct-raw-qxjm9.txt`、`gpu.txt`。

### 关键原始日志与计算口径

```text
2026-12-08T07:00:26.431908615Z [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 73.34s, 794.0 MiB/s
2026-12-08T07:00:28.173970526Z Model loading took 56.93 GiB memory and 80.288190 seconds
2026-12-08T07:01:17.058773508Z [backbone] torch.compile took 47.84 s in total
2026-12-08T07:02:05.412717343Z init engine (profile, create kv cache, warmup model) took 97.21 s (compilation: 47.84 s)
```

```text
文件总大小 = sum(16 个 Blob HEAD 的 Content-Length) = 61,066,575,656 bytes
有效吞吐 = 61,066,575,656 / 2^30 / 73.34 = 0.775466 GiB/s
         = 61,066,575,656 / 2^20 / 73.34 = 794.077 MiB/s
```

这里是 loader 将文件流入 CPU 阶段的有效吞吐，包含该实现的读取、等待与处理开销，不能直接当作 Blob 服务端吞吐或 NIC 线速。日志的 `56.93 GiB memory` 是模型内存用量，与 HEAD 权重文件大小不是同一指标。

## 2. 实际模型与软件路径

- 主进程参数模型 URI：`az://pvc-1daa875b-f1a8-48cf-8d3b-e92f14dae096/Qwen/Qwen3-Coder-30B-A3B-Instruct`；`--load-format=runai_streamer`、BF16、TP=1。这里的 `pvc-...` 是 **Blob container 名称**，不是挂载的 PVC。
- 实际 vLLM **0.32.0+cu129**，PyTorch **2.13.0+cu129**，RunAI core/Azure **0.16.0 / 0.16.0**，LMCache **0.5.6**。不是报告最新 Racer 使用的 vLLM 0.34.0 / RunAI 0.17.1 / CUDA13 栈。
- Engine 显示的 `/root/.cache/vllm/assets/model_streamer/6f4ecadf` 是元数据/配置/tokenizer 目录；完整列表只有 README、index、config、tokenizer 等，**没有 `.safetensors` 权重文件**。读取已安装 loader 源码可见对象存储 URI走 `list_safetensors` + RunAI iterator，而非必须先把整模型落到该本地目录。
- 16 分片 HEAD：总字节 **61,066,575,656 = 56.872680463 GiB**；18,867 tensors。index 的 `metadata.total_size=61,064,245,248` 是 tensor 数据，不含全部 safetensors 文件头，因此吞吐使用 HEAD 总文件大小。16 个名称、size、ETag、last_modified 与先前证据完全一致；不是完整 payload hash 验证。
- PID 1/EngineCore 203 映射原生 `libstreamer.so` 和 `libstreamerazure.so`，**没有 Racer/DACS provider 映射**；`/opt/kaito/racer/*` 无文件。Pod 及选取的进程环境没有 `RUNAI_STREAMER_EXPERIMENTAL_AZURE_CACHE_ENABLED/LIB`、`KAITO_RACER_*`、`DACS_*`；原生 streamer concurrency/chunk/memory env 无显式覆盖，不能臆测为 Racer provider concurrency=16。
- OMP/SPT_NOENV 亦未显式配置；主容器 GPU request/limit=1，无 CPU/memory request/limit，cgroup `cpu.max=max 100000`、`memory.max=max`；采集到的 cgroup 计数没有显示 throttling/OOM，但未采样加载期间的 CPU profile。`/proc/environ` 不保证捕获进程启动后的 setenv 更改，因此这些环境读数与 Pod 配置、库映射、源码联合使用，不单独证明所有运行时默认值。
- LMCache sidecar 用于 KV-cache 服务，不证明权重文件缓存。Pod 没有权重 PVC、hostPath NVMe/cache volume 或 Racer object sidecar；只有配置、dshm、lmcache-runtime emptyDir 与身份投射卷。

证据：`runtime-inspection.json`、`loader-inspection.json`、`inspect-runtime.py`（仅 HEAD）、`inspect-loader.py`。

## 3. Cache 来源：启动前后同一进程计数差分

### 本机

全局 Pod inventory 中，目标节点**没有 Racer dataplane、DACS 或 csi-local-node Pod**；已有 csi-blob-node 是普通节点插件，不等于此 workload 正使用缓存。sysfs 确有 `Microsoft NVMe Direct Disk`，但此 Pod 不挂载它，也不载入缓存 provider。**磁盘存在 ≠ 本次权重来自 NVMe。**

### 远端

唯一 Racer dataplane 位于另一节点 `aks-wscc96b27fa-65999116-vmss000000`。硬件诊断报告 claim `259:1` 的 Microsoft NVMe，PID1 有 **17 个指向 `/host/dev/nvme0n1` 的 open FD**；因此远端确有真实 raw NVMe 后端，不是凭 emptyDir 猜测。但其存在与本次 Pod 是否读取是两个问题。

找到并核对历史 pre-snapshot：
- **pre 03:37:45.561687**（历史 `racer-model0-analysis-20261208-0337`，本目录复制留档）；
- **post 07:11:07.928210**（本次 live）；
- 两端 dataplane UID 均 **`c250e461-40f2-4a14-b27b-9a05251e1698`**；containerID 均 `containerd://8e0b6991e7dc72bdbf5ffa71fe73ee6b08f1cf1faccf3ac5b973f5b5a02d4687`；startedAt **01:45:24**，restart=0。
- 该窗口覆盖目标 Pod 的创建、模型加载及 Ready，同一进程未重置。

| Racer 单调计数器 | pre | post | Δ |
|---|---:|---:|---:|
| memory hits | 77 | 77 | **0** |
| disk hits | 114 | 114 | **0** |
| peer hits | 0 | 0 | **0** |
| origin fills | 3,672 | 3,672 | **0** |
| delivered payload bytes | 64,656,899,880 | 64,656,899,880 | **0** |
| owned disk-read bytes | 1,912,602,624 | 1,912,602,624 | **0** |
| nonowned disk-read bytes | 0 | 0 | **0** |

额外核验 disk published payload / dirty-discard counters 同样零增量。远端的 3,672 origin fills、114 disk hits 属于历史累计活动，**绝不能归因给本次 raw Pod**。没有目标节点 cache process，远端也没有任何新的 delivery，这与无 provider 的原生 Azure loader 相互印证：**高置信 Blob 直读，而非本机/peer 权重缓存**。

边界：这是宽窗口零增量证据，不是精确 73.34 s 的 packet trace；没有 Blob 服务端/NIC逐字节追踪，也不宣称物理流量恰好等于模型字节或“100%网络字节来自某层”。零 Racer origin delta 只意味着没有经过 Racer 的新 fill，**并不表示没有原生 Blob 访问**。本调查的 HEAD 也属于独立 Blob metadata 请求。

证据：`all-pods.json`、`cache-targets.json`、`cache-diagnostics.json`、`remote-dataplane-{pod,final}.json`、`remote-filesystem.txt`、`node-local-sysfs.txt`、`historical-pre-{cache-diagnostics,dataplane}.json`。

## 4. 对照 Racer 测试报告

锁定 GitHub master **`c931793ce9c550661b23c909bd57346a5b857a6f`**（commit 时间 2026-12-08 03:53:51 UTC），以下对照值来自该固定版本，后续 master 更新不改变本次基准。链接：
https://github.com/andyzhangx/demo/blob/c931793ce9c550661b23c909bd57346a5b857a6f/llm/distributed-cache/racer-test-result.md

| 观测 | CPU stream | GiB/s | 本次 raw 耗时 / 该观测 |
|---|---:|---:|---:|
| **本次原生 Blob，0.32/0.16 栈** | **73.34 s** | **0.775466** | 1.000× |
| §34 最新 Racer origin-fill-dominant，12/8 02:26 startup | 40.70 s | 1.397363 | **1.802×** |
| §31 Racer 本机 warm NVMe+memory | 18.78 s | 3.028364 | **3.905×** |
| §29 Racer peer-dominant | 26.79 s | 2.122907 | **2.738×** |
| DACS 历史本机 warm | 25.26 s | 2.251492 | **2.903×** |
| DACS 历史跨节点 warm | 31.21 s | 1.822258 | **2.350×** |
| DACS 7/31 partial-cold | 209.92 s | 0.270926 | **0.349×** |

- 完整模型加载：本次 **80.288190 s**，§34 **47.805247 s**，§31 **25.076916 s**，§29 **33.026847 s**。stream/full/engine/Ready 是不同指标，不能混用。
- 最新 Racer 三场景使用 vLLM **0.34.0**、RunAI **0.17.1**、PyTorch **2.14.0+cu130**、LMCache **0.5.9+kaito.1**，有 Racer provider（concurrency 16）及 `SPT_NOENV=1`。本次是旧 base **0.7.1**、0.32/0.16/CUDA12.9，provider 不存在。虽同 NC24ads_A100_v4/A100 80GB 硬件类别，**不是同一节点、同一镜像或受控软件配置**。
- §34 含 Blob origin-fill 后的缓存写入/加密/部分持久化；本次直接 Blob 不承担同一 cache-fill 路径。§31/§29 是 warm local/peer 源；不能把本次称为 cache 性能回退。
- DACS partial-cold 是约 30% cache / 70% Blob-direct **按 chunk 数**的旧混合场景，非严格无缓存基准；本次 2.862× 的数值吞吐比也不等于产品因果结论。
- 另有本地历史证据 `racer-model0-analysis-20261208-0337`：同日 03:09 启动、Racer disabled 的较新 0.34/0.17/CUDA13 原生 Blob 路径 **14.10 s / full 20.487954 s**。**作为对照的固定版本 `racer-test-result.md` 未收录该条**，这里只作额外排查线索：本次 73.34 s 是其 **5.201×**，更提示要核对 loader/image/native path/节点与时段条件，不能把差异自动归于“没有 NVMe”或 CUDA 单一版本。未重跑 A/B，不断言根因。

以上吞吐均为 **完整文件字节 / CPU streaming time** 的逻辑有效吞吐，非实际 NVMe/NIC/RDMA 带宽。

## 5. 可复核结果与限制

- `summary.json`：身份、版本、字节数、时序、原始 pre/post 计数及差分、对照值。
- `validation.json`：**PASS**；`analyze-validate.py` 可离线重算/核验。
- `reference.md` + `reference-meta.json`：固定 master 内容/commit。
- `evidence-sha256.json`：证据文件校验（不包含 kubeconfig）。
- 授权 kubeconfig 与完整诊断输出保留在私有证据包中；本文不包含 kubeconfig、凭据、访问令牌或其下载链接。
- 未收集网络包/Blob服务端计费日志、未采样 load 时 CPU profile；所以能够确定实际来源路径、观测耗时和差异，但不作每字节来源百分比或单因素性能因果结论。

## 6. 性能差异如何继续定位

当前证据回答了“读什么、从哪里读、用了多久”，还没有定位 73.34 s 相对另一原生 Blob 观测 14.10 s 的单一性能根因。建议按下面顺序做后续受控验证；**本次未执行这些实验**：

1. **先对齐镜像和软件栈。** 在同一节点、相同模型对象、身份、GPU、资源配置与原生 Blob 模式下，对比当前 MCR base（vLLM 0.32 / RunAI 0.16）和此前较新栈（0.34 / 0.17.1）。这可以先判断差异是否随软件组合变化；一次同时升级多个组件，仍不能归因到某一个包。
2. **记录 native loader 的实际并发、chunk 与缓冲设置。** 本次没有显式覆盖这些环境变量，不等于已经证明其有效默认值；也不能照搬 Racer provider 的 concurrency=16。应核对对应版本源码/运行时设置后再一次只改变一个参数。
3. **同步采样加载期间的 CPU、GPU、网络和 Blob 请求。** 核对 CPU 解码/拷贝、GPU 传输与 tensor 装载是否成为瓶颈，并检查请求延迟、重试、限流、有效并发及其他工作负载争用。只看启动后的空闲指标不足以解释当时的瓶颈。
4. **把缓存实验与 native baseline 分开。** 再比较明确的本机 warm、peer warm、origin-fill 场景；每次在加载前后采集同一 dataplane 进程的计数器，并固定模型字节数和源对象版本。重复多次，报告中位数及波动，而非只看单次最优值。
5. **分开优化下载时间与 Ready 时间。** 若目标是缩短部署到可服务的时间，还需单独评估镜像预拉取、compile/warmup 与现有自动 startup benchmark；它们不属于权重 streaming 的 73.34 s。

**最终判断：本次是原生 Azure Blob 直读，未使用本机 NVMe 或 peer 权重缓存；观测到 73.34 s / 0.775 GiB/s。不同软件栈下已有更快的原生 Blob 观测，因此不能仅用“缺少 NVMe 缓存”解释本次性能，也不能从本次非受控对比断言 Racer、DACS 或某个 CUDA 版本必然更快。**

## 7. 第二次加载详细证据（07:24 创建，07:35 采集）

### 7.1 新加载身份与一致性

- Pod：`default/qwen3-coder-30b-a3b-instruct-raw-qxjm9-0`，新 UID **`74820c01-38d5-4187-874f-63cb8723bed0`**，不是前次 UID 的容器重启。
- 创建 **07:24:37**，主容器启动 **07:24:58**，Ready **07:29:19**；主容器及 LMCache sidecar 均 Ready，重启次数均为 **0**，两个 containerID 都与前次不同。采集窗口 **07:35:15.396–07:35:22.087 UTC**。
- 同一节点 `aks-ws74ac8a072-23569052-vmss000000`，节点 UID/bootID 未变，规格 NC24ads_A100_v4 / A100 80GB；CPU 为 AMD EPYC 7V13，capacity 24 vCPU、allocatable 23.660 CPU。
- 两容器镜像仍为 `mcr.microsoft.com/aks/kaito/kaito-base:0.7.1`，相同 digest `sha256:af847d5096a22dad21b7c7873b64a71ec94cde06524d757803e5e1256f817d43`。
- 版本未变化：vLLM **0.32.0+cu129**、RunAI core/Azure **0.16.0**、PyTorch **2.13.0+cu129**、LMCache **0.5.6**。因此吞吐改善不能归因于本轮升级了这些软件。
- 16 个模型对象再次仅做 HEAD，名称/size/ETag/last_modified 与首次全部一致，总字节 **61,066,575,656**。没有权重 payload GET 或完整内容 hash 检查。

### 7.2 原始日志与阶段耗时

```text
2026-12-08T07:26:23.898869012Z [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 38.92s, 1.5 GiB/s
2026-12-08T07:26:25.623828151Z Model loading took 56.93 GiB memory and 45.678739 seconds
2026-12-08T07:27:14.918366535Z [backbone] torch.compile took 48.25 s in total
2026-12-08T07:28:03.997536348Z init engine (profile, create kv cache, warmup model) took 98.34 s (compilation: 48.25 s)
```

日志吞吐 `1.5 GiB/s` 是舍入值；根据精确 HEAD 文件总字节和计时重算为 **1.461271 GiB/s**。

| 指标 | 首次 | 本轮 | 说明 |
|---|---:|---:|---|
| CPU streaming | 73.34 s | **38.92 s** | 耗时 −46.93%，throughput +88.44% |
| Full model load | 80.288190 s | **45.678739 s** | 耗时 −43.11%，包含 streaming |
| torch.compile | 47.84 s | 48.25 s | 基本不变 |
| Engine init | 97.21 s | 98.34 s | 包含 compile，不可重复相加 |
| 自动启动 benchmark phase | 70.3 s | 70.2 s | 已有应用自动行为，本次调查未触发 |
| 创建 → main | 161 s | **21 s** | 本轮镜像已在节点，无新拉取 |
| main → Ready | 301 s | **261 s** | 减少 40 s |
| 创建 → Ready | 462 s | **282 s** | 减少 180 s，不全是权重加载提速 |

本轮事件明确两个镜像均 `already present on machine`。创建至 main 减少的 140 s 与无需重新拉取镜像相符；**镜像缓存不是模型权重缓存，不能用它解释 streaming 从 73.34 → 38.92 s**。加载阶段没有同步 CPU/网络/Blob profile，不能断言提速根因；当前 cgroup 无 CPU quota throttling/OOM，也不能排除加载期间的 CPU 饱和或争用。

### 7.3 本轮来源证据：Blob 直读，缓存计数不可跨进程复用

本轮命令仍是 `az://.../Qwen/Qwen3-Coder-30B-A3B-Instruct` + `runai_streamer`；EngineCore PID 203 映射原生 `libstreamer.so` 和 `libstreamerazure.so`。无 Racer/DACS provider/相关配置、无权重 PVC/NVMe/hostPath 挂载，本地 model_streamer 目录没有 `.safetensors`。LMCache 是 KV-cache 服务，不是权重缓存。目标节点有 NVMe 设备，但没有本机 Racer/DACS dataplane；设备存在不构成命中证明。

本轮优先取前次 07:11:07 的 Racer 快照作为候选基线，但事件与当前 inventory 显示：

| UTC 时间 | 可核对事件 |
|---|---|
| 07:11:07 | 前次 Racer dataplane UID `c250e461-40f2-4a14-b27b-9a05251e1698` 尚存，有历史 metrics |
| **07:22:31** | 同一 UID 出现 `Killing: Stopping container dataplane`、`Evicted: Forceful Termination` |
| **07:23:59** | 该远端节点 `aks-wscc96b27fa-65999116-vmss000000` 被移除 |
| **07:24:37** | 本轮目标 Pod 创建，后续 07:25–07:26 执行模型加载 |
| 07:35 采集 | 无 live Racer dataplane；诊断 `targets={}`，相关缓存 DS desired/ready 为 0/0 |

所以 **没有同一缓存进程的 post snapshot，本轮 delta=null，而不是 delta=0**。§3 的 03:37→07:11 零增量仅覆盖首次观测，不能挪作本轮证明；也不能把消失的计数当 0 去做减法。原来的 peer 在本轮加载之前已终止，联合当前原生 Azure loader 和无客户端权重缓存链路，支持高置信 **Blob 直读而非 NVMe/peer** 的路径判断。

未采集 packet trace 或 Blob 服务端逐请求记录，不声称每个物理字节来源比例、Azure 内部缓存状态，或确定 Blob/CPU/网络某一项导致了此次吞吐提升。同节点同镜像的两次真实启动仍有时间、集群拓扑及其它负载差异，不能当作完全受控 A/B。

### 7.4 验证范围与最终判断

本轮私有证据包为 `qwen3-raw-load-analysis-20261208-0731`，含身份/日志/runtime/HEAD 元数据/事件/全局 inventory、`summary.json`、`validation.json` 和校验 hash。独立复核了新旧 UID、镜像、原始计时、精确字节与吞吐计算、同一旧 dataplane UID 的驱逐时间；结果为 **PASS_WITH_LIMITATIONS**（缺少 live cache post-metrics 和逐包流量证据）。原始凭据、kubeconfig 与完整私有诊断不随本文发布。

**本轮最终结论：38.92 s / 1.461271 GiB/s 的原生 Blob 权重读取，相比首次吞吐提高 88.44%，与报告 Racer origin-fill 的 1.397363 GiB/s 接近；没有证据表明客户端 NVMe/peer 权重缓存参与。相同软件和节点上的明显波动说明需要重复、受控的 native baseline，不能仅按“有无缓存”解释吞吐。** 本次只是补录已完成的只读调查，没有修改运行时、重启、清缓存、触发新 benchmark 或重新下载模型。

## 8. 第三次加载详细证据（08:08 创建，08:22 采集）

### 8.1 新加载身份与三次对比

目标仍为 `default/qwen3-coder-30b-a3b-instruct-raw-qxjm9-0`，但 Pod UID 和两个 containerID 均已变化，不是读取同一轮旧日志。主容器与 LMCache restartable-init 均 Ready、restartCount=0；采集前后 UID/spec/containerID/restart 稳定。主要采集窗口为 **08:22:40.725–08:22:47.828 UTC**，随后补采 loader、CPU、全局节点/Pod/事件。

| 项目 | 首次（§1–§6） | 第二次（§7） | 第三次（本节） |
|---|---|---|---|
| Pod UID | `45d5d5b0-838e-4047-bb65-39b19d7c2056` | `74820c01-38d5-4187-874f-63cb8723bed0` | **`5c3c1139-974f-4c95-a3f6-daa0e539b44b`** |
| 创建 UTC | 06:55:44 | 07:24:37 | **08:08:30** |
| 主容器启动 UTC | 06:58:25 | 07:24:58 | **08:08:46** |
| Ready UTC | 07:03:26 | 07:29:19 | **08:13:12** |
| CPU streaming | 73.34 s | 38.92 s | **40.85 s** |
| Throughput | 0.775466 GiB/s | 1.461271 GiB/s | **1.392232 GiB/s** |
| Full model load | 80.288190 s | 45.678739 s | **47.780554 s** |
| torch.compile | 47.84 s | 48.25 s | **48.27 s** |
| Engine init（包含 compile） | 97.21 s | 98.34 s | **98.63 s** |
| 创建 → main | 161 s | 21 s | **16 s** |
| main → Ready | 301 s | 261 s | **266 s** |
| 创建 → Ready | 462 s | 282 s | **282 s** |

本轮相较第二次 streaming 增加 **1.93 s / 4.96%**，完整模型加载增加 **2.101815 s / 4.60%**。main→Ready 多 5 s，但 pre-main 少 5 s，故创建→Ready 仍为 282 s；不能把全部 Ready 时差归为权重读取回退。

### 8.2 原始计时、运行时和对象一致性

```text
2026-12-08T08:10:15.099051476Z [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 40.85s, 1.4 GiB/s
2026-12-08T08:10:16.878120327Z Model loading took 56.93 GiB memory and 47.780554 seconds
2026-12-08T08:11:06.189757288Z [backbone] torch.compile took 48.27 s in total
2026-12-08T08:11:55.544193881Z init engine (profile, create kv cache, warmup model) took 98.63 s (compilation: 48.27 s)
```

日志 `1.4 GiB/s` 是舍入值：`61,066,575,656 / 2^30 / 40.85 = 1.392232 GiB/s`。Full model load 包含 streaming，engine init 包含 compile，不能重复相加。模型内存用量 56.93 GiB 不是 HEAD 权重文件大小。

- 节点仍为 `aks-ws74ac8a072-23569052-vmss000000`，节点 UID/bootID 未变；NC24ads_A100_v4 / A100 80GB PCIe，24 vCPU，AMD EPYC 7V13。
- 两容器仍为 `mcr.microsoft.com/aks/kaito/kaito-base:0.7.1`，相同 digest `sha256:af847d5096a22dad21b7c7873b64a71ec94cde06524d757803e5e1256f817d43`。版本仍为 vLLM **0.32.0+cu129**、RunAI core/Azure **0.16.0**、PyTorch **2.13.0+cu129**、LMCache **0.5.6**。不是升级测试。
- 重新执行 **16 次 HEAD**，对象名称/size/ETag/last_modified 与前次全部一致，总字节 **61,066,575,656**。没有权重 payload GET 或内容 hash 校验；index 中 tensor payload 的 total_size 不替代文件总大小计算吞吐。
- 两镜像事件均为 **already present on machine**，本轮没有新镜像下载耗时，16 s pre-main 不能当作下载时间。已有 startup 自动 benchmark 请求窗口约 **65.5 s**、phase 总计 **70.4 s**；本次调查没有触发它，也没有发送推理请求。
- 当前 cgroup 无 CPU quota throttling/OOM；没有加载阶段 CPU、网络或 Blob 请求 profile，因此无法给吞吐波动指定单一原因。线程 override 未设置也不等于已确认实际线程数或默认并发。

### 8.3 当前数据来源及不能复用的缓存指标

实际命令仍是 `az://.../Qwen/Qwen3-Coder-30B-A3B-Instruct` + `--load-format=runai_streamer`。EngineCore **PID 209** 映射原生 `libstreamer.so` 和 `libstreamerazure.so`；没有 Racer/DACS provider 映射或对应配置。进程环境不一定包含启动后 setenv，因此路径判断同时核对命令、源码、maps、mount 和本地文件，不只依赖单个环境开关。

- 本地 model_streamer 目录只有 config/tokenizer/index 等，没有 `.safetensors` 权重；没有权重 PVC/hostPath/NVMe 挂载。URI 中的 `pvc-...` 是 Blob container 名，不代表 PVC 数据路径。
- sysfs 仍见 `nvme0n1` / `259:1` / `Microsoft NVMe Direct Disk`，但这是物理盘存在，**不是权重缓存命中**。LMCache sidecar 服务 KV cache，不是模型文件缓存。
- 本轮前后 fresh 全局 Pod inventory 都没有 live Racer dataplane；相关 `racer`、`csi-local-node`、`dacs-prereq` DaemonSet desired/ready 为 **0/0**。只存在 DACS manager 控制组件，不能将其当作 payload dataplane。
- `cache-diagnostics.json.targets={}` 表示无可查询目标。历史 dataplane UID `c250e461-40f2-4a14-b27b-9a05251e1698` 在 **07:22:31 Evicted: Forceful Termination**；旧节点 **07:23:59** 移除，均早于第三次 **08:08:30** 创建。当前没有新 dataplane 替代它。

因此 **本次 cache source/delivery/disk-read counter deltas=null，不是 0**。不能沿用首次 03:37→07:11 零差分，也不能把消失的进程累计值拿来计算第三次来源量。联合当前 native Azure loader、无客户端权重缓存链路和无 live dataplane，**高置信判断为原生 Azure Blob 直读，而非本机 NVMe 或 peer 权重缓存**。

没有 packet trace 或 Blob 服务端逐字节审计，不声称物理字节来源比例、网络重传量或 Azure 内部缓存状态。与 Racer origin-fill 耗时近似不改变这个路径判断。

### 8.4 验证与结论边界

私有证据包 `qwen3-raw-load-analysis-20261208-0820` 包含当前日志/身份/runtime/HEAD 元数据/全局 inventory/事件、`summary.json`、`validation.json` 和非凭据证据 hash。独立复核了新 UID、未变镜像/节点、原始计时、字节与吞吐计算、原生 Azure 映射及 Ready 时间；结果 **PASS_WITH_LIMITATIONS**。原始 kubeconfig、凭据和完整私有诊断不随本文发布。

**第三次结论：40.85 s / 1.392232 GiB/s 的原生 Blob 直读。相较第二次吞吐下降 4.72%，相较首次提高 79.53%；与报告 Racer origin-fill 仅差约 0.37%，但不同软件栈、节点和缓存场景不是受控 A/B。最近两次约 1.4 GiB/s 的结果没有客户端 NVMe/peer 权重缓存参与证据。**

本文仅补录既有只读调查，未修改运行时、重启、清缓存、触发新 benchmark 或重新下载模型。
