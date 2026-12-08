# RunAI Streamer 性能分析：Qwen3-Coder-30B-A3B-Instruct Blob 直读

## Summary

**六次均为同一节点、同一组模型对象的原生 Azure Blob 读取；没有客户端 NVMe / peer 权重缓存参与的证据。主要对比指标是 CPU streaming 有效 throughput。** 所有创建时间均为 **2026-12-08 UTC**，模型文件总大小均为 **61,066,575,656 bytes**。

| 测试 / Pod 创建时间 | 镜像与软件组合 | `OMP_NUM_THREADS`（声明值） | Throughput（GiB/s） | 折算逻辑速率（Gbps，非实测 RX） | 相对前一次吞吐 |
|---|---|---|---:|---:|---:|
| 第一次 · 06:55:44 | MCR：vLLM 0.32 / RunAI 0.16 | 未显式设置 | **0.775466** | 6.661 | — |
| 第二次 · 07:24:37 | 同一 MCR 旧镜像 | 未显式设置 | **1.461271** | 12.552 | 1.884× |
| 第三次 · 08:08:30 | 同一 MCR 旧镜像 | 未显式设置 | **1.392232** | 11.959 | 0.953× |
| 第四次 · 08:41:31 | andyzhangx：vLLM 0.34 / RunAI 0.17.1 | 未显式设置 | **4.094505** | 35.172 | 2.941× |
| 第五次 · 09:13:58 | 同一 andyzhangx 新镜像 | 未显式设置 | **4.130187** | 35.478 | 1.009× |
| **第六次 · 12:08:14（最新）** | **换回 MCR 旧镜像** | **1** | **2.502098** | 21.493 | 0.606× |

- **最新第六次：22.73 s / 2.502098 GiB/s，完整加载 29.581620 s。** 相比同 MCR 镜像的第三次，吞吐 **1.797×（+79.72%）**；相比第五次新镜像，吞吐 **下降 39.42%**。不是一直升级的连续优化曲线：本轮配置已回到旧镜像，同时新增 OMP 环境变量。
- **具体参数边界：**第三→第四次仅显式更换两个 image，带来整套软件栈变化；第四→第五次完整规范化 Pod spec / effective engine config 相同；第五→第六次变化为 **两个 image 换回 MCR + 主容器新增 `OMP_NUM_THREADS=1`**。与第三次比较，完整规范化 Pod spec **仅新增这一 OMP env**。详见 §9、§10、§12。
- OMP 是候选影响因素，但仅凭一次跨时间观测不能证明全部提速由它造成；**声明 OMP=1 不等于已测得所有线程或 RunAI I/O 并发为 1**。PID1 可见 OMP=1，EngineCore 环境快照未见该值的限制见 §12.3。
- 20 Gbps 是 NC24ads_A100_v4 的 VM 聚合出站分配带宽，不是同数值的下载入站硬上限；本轮折算 **21.493 Gbps** 及历史约 35.478 Gbps 均不是 NIC 实测值。官方依据与验证方法保留在 §11。
- 六次不是受控 A/B：未固定时间/负载，保留首次较慢结果，不以其作为唯一基线。没有新 benchmark、模型重载或网络测试由本次调查触发。

> 观测日期：2026-12-08（全部时间为 UTC）。目标 Pod：`qwen3-coder-30b-a3b-instruct-raw-qxjm9-0`。
> 本文记录六次同名 Pod 重建后的真实启动，只读采集，不是受控 A/B benchmark。对照报告：[Racer test results](racer-test-result.md)、[Racer / DACS / 原生 Blob 路径分析](racer-vs-dacs-for-kaito-model-download.md)。
> 文中引用的 JSON / 日志文件属于私有调查证据包，并未随本文上传；关键日志、计数器和计算方法在正文中列出。

## 最新结论与 Throughput 对比（第六次，13:11 UTC 采集）

**新 Pod 换回 MCR 旧软件栈并设置 OMP_NUM_THREADS=1，streaming 22.73 s / 2.502098 GiB/s；完整模型加载 29.581620 s。实际仍走 native RunAI Azure Blob，不是本机 NVMe 或 peer 权重缓存。**

统一计算口径：`throughput = 61,066,575,656 bytes / 2^30 / CPU streaming seconds`。这是 loader 的逻辑有效吞吐，包含读取、等待与处理，不是 NIC/NVMe/Blob 服务端物理带宽或推理 tokens/s。

| 场景 | Throughput（GiB/s） | 相对本轮吞吐（该行 / 第六次） |
|---|---:|---:|
| **当前：第六次 MCR 旧镜像 + OMP=1** | 2.502098 | 1.000× |
| 第五次 andyzhangx 新镜像，OMP 未显式设置 | 4.130187 | 1.651× |
| 第四次同新镜像，OMP 未显式设置 | 4.094505 | 1.636× |
| 第三次 MCR 旧镜像，OMP 未显式设置 | 1.392232 | 0.556× |
| 第二次同旧镜像，OMP 未显式设置 | 1.461271 | 0.584× |
| 首次同旧镜像，OMP 未显式设置 | 0.775466 | 0.310× |
| Racer §34：origin-fill-dominant | 1.397363 | 0.558× |
| Racer §31：本机 warm NVMe + memory | 3.028364 | 1.210× |
| Racer §29：peer-dominant | 2.122907 | 0.848× |
| DACS 历史本机 warm | 2.251492 | 0.900× |
| DACS 历史跨节点 warm | 1.822258 | 0.728× |
| DACS 历史 partial-cold（混合缓存/Blob） | 0.270925 | 0.108× |
| 另存历史：较新栈 native Blob（不同节点） | 4.033523 | 1.612× |

**本轮 / 参考的比较：**

- 与同 MCR 旧镜像第二、第三次比较：throughput 分别 **+71.23% / +79.72%**；streaming 耗时分别 **−41.60% / −44.36%**。与第三次的规范化 Pod spec 只差 OMP env；这是关联线索，不是随机交替、多轮统计或加载期 CPU profile 证明。
- 与第五次新镜像比较：throughput **−39.42%**，streaming 耗时 **+65.07%**，full load **+45.40%**。此对比同时改变 image/软件栈和 OMP，不能归因于单一因素。
- 与 Racer origin-fill / 本机 warm / peer 比较：本轮 throughput 分别 **1.791× / 0.826× / 1.179×**。不同栈/provider/节点/cache 情况，不是受控性能优劣结论。
- DACS partial-cold 为约 30% cache / 70% Blob-direct 的历史 **chunk 数**混合场景，不是纯无缓存基准；另存 14.10 s native 是其它节点历史，不是本轮新测。

本轮重新获取 [`2dcd8e1` 的 racer-test-result.md](https://github.com/andyzhangx/demo/blob/2dcd8e17229d8c175c978c93d06b86256cbbd5f9/llm/distributed-cache/racer-test-result.md)，报告 blob 仍为 `e9ae6ef771ac203546aed994c11ec910905d8c0d`。Fresh inventory 无 live Racer DP，source counter delta **null，不是 0**；历史驱逐事件不当作本次实时结果。最新参数/来源证据详见 §12，§1–§11 保留已有记录与带宽说明。

## 历史首次观测说明（以下 §1–§6 仅对应 07:11 采集）

> 为保留可追溯性，以下历史正文中的“本次”“当前”和零计数差分均仅指 **06:55:44 创建、UID `45d5d5b0-…` 的首次观测**，不是上方 22.73 s 的第六次加载。第二次 38.92 s 见 §7，第三次 40.85 s 见 §8，第四次 13.89 s 及镜像升级见 §9，第五次 13.77 s 见 §10，第六次最新结果及 OMP 参数变化见 §12。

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

## 9. 第四次加载：新镜像及具体参数变化（08:41 创建，08:55 采集）

### 9.1 身份与性能结果

新 Pod `default/qwen3-coder-30b-a3b-instruct-raw-qxjm9-0` UID **`91065900-7987-43b0-aacf-848c0b4f9e71`**，主容器及 sidecar 均为新 containerID、restartCount=0、Ready；采集前后身份稳定。创建 **08:41:31**、main 启动 **08:42:59**、Ready **08:46:44**。主要采集窗口 **08:55:20.933–08:55:27.751 UTC**。

| 指标 | 第三次（旧镜像） | 第四次（新镜像） | 变化 |
|---|---:|---:|---|
| CPU streaming | 40.85 s | **13.89 s** | −66.00% |
| Throughput | 1.392232 GiB/s | **4.094505 GiB/s** | **2.941× / +194.10%** |
| Full model load | 47.780554 s | **20.327758 s** | −57.46%，包含 streaming |
| torch.compile | 48.27 s | **34.57 s** | 减少 13.70 s |
| Engine init | 98.63 s | **86.77 s** | 包含 compile，不可重复相加 |
| 创建 → main | 16 s | **88 s** | 新镜像首次拉取增加前置等待 |
| main → Ready | 266 s | **225 s** | 减少 41 s |
| 创建 → Ready | 282 s | **313 s** | 增加 31 s，不代表模型下载变慢 |

```text
2026-12-08T08:43:59.151186459Z [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 13.89s, 4.1 GiB/s
2026-12-08T08:44:00.800033952Z Model loading took 56.93 GiB memory and 20.327758 seconds
2026-12-08T08:44:36.460643003Z [backbone] torch.compile took 34.57 s in total
2026-12-08T08:45:27.602866304Z init engine (profile, create kv cache, warmup model) took 86.77 s (compilation: 34.57 s)
```

日志 `4.1 GiB/s` 是舍入值；精确 HEAD 总字节计算为 **4.094505 GiB/s**。模型内存用量与文件总大小是不同指标。事件显示本次新镜像下载耗时 **74.995 s**，随后另一容器使用节点已有镜像；已有自动 startup benchmark 窗口约 **70.9 s**、phase 约 **71.0 s**。这不是本次调查主动触发的测试，也不计入权重 streaming。

### 9.2 显式改变了什么：仅两个容器 image 字段

离线递归比较第三次和第四次的完整 `pod-final.json.spec`，**只将自动生成的 `kube-api-access-<suffix>` volume 名称归一化**，不忽略 command/env/resources 等字段。得到且仅得到两个差异路径：

```text
/spec/containers/0/image
/spec/initContainers/0/image
```

| 参数 / 组件 | 第三次 | 第四次 |
|---|---|---|
| 主容器 image | `mcr.microsoft.com/aks/kaito/kaito-base:0.7.1` | **`andyzhangx/kaito-base:0.7.1`** |
| `lmcache-mp-server` image | `mcr.microsoft.com/aks/kaito/kaito-base:0.7.1` | **`andyzhangx/kaito-base:0.7.1`** |
| 两容器实际 image digest | `sha256:af847d5096a22dad21b7c7873b64a71ec94cde06524d757803e5e1256f817d43` | **`sha256:f4888f818f5c0a17a178e397bb8d715894914731e9c7ad7747483e5acbecb8a6`** |
| vLLM | `0.32.0+cu129` | **`0.34.0`** |
| RunAI core / Azure | `0.16.0` / `0.16.0` | **`0.17.1` / `0.17.1`** |
| PyTorch / CUDA build | `2.13.0+cu129` | **`2.14.0+cu130`** |
| LMCache | `0.5.6` | **`0.5.9+kaito.1`** |
| torchvision | `0.28.0+cu129` | `0.29.0+cu130` |
| torchaudio | `2.11.0+cu129` | `2.11.0+cu130` |
| torchcodec | `0.16.0+cu129` | `1.0.0+cu130` |
| LMCache server 启动协议 | 日志明确 **ZMQ**，`127.0.0.1:5555` | 日志明确 **gRPC**，`127.0.0.1:5555` |

包版本来自实际容器内 metadata，协议来自对应 sidecar 日志。两个 image tag 都叫 `0.7.1` **不代表内容相同**。这里是主容器和 sidecar **一起换为匹配的新镜像**，不是旧 client 配新 sidecar 的协议兼容性实验；两次均成功 Ready。LMCache 是 KV-cache 服务，协议变化不能直接解释权重下载吞吐。

### 9.3 没有改变的具体输入参数

整个 Pod spec 的上述比较证明两次 container command/args/env/resources/probes/mounts（除自动生成名称）一致；另行比较容器内挂载配置与运行日志。下表列出与本次性能解读相关的相同参数，不公布身份凭据：

| 配置项 | 第三次 = 第四次 |
|---|---|
| 节点 / GPU | `aks-ws74ac8a072-23569052-vmss000000`，节点 UID/bootID 相同；NC24ads_A100_v4 / A100 80GB PCIe |
| CPU | 24 vCPU，AMD EPYC 7V13；没有在 Pod 中设置 CPU/memory request/limit |
| 主容器 GPU request / limit | `nvidia.com/gpu: 1` / `1` |
| Model URI | 相同 `az://pvc-1daa875b-f1a8-48cf-8d3b-e92f14dae096/Qwen/Qwen3-Coder-30B-A3B-Instruct` |
| `--load-format` | `runai_streamer` |
| `--dtype` | `bfloat16` |
| `--tensor-parallel-size` | `1` |
| `--gpu-memory-utilization` | `0.92` |
| `--max-model-len` CLI | `auto`，两次 CLI 本身完全一致 |
| `/mnt/config/inference_config.yaml` | 两次内容均为 `vllm: {max-model-len: 4096}`；日志最终 `max_seq_len=4096` |
| `--compilation-config.pass_config.fuse_allreduce_rms` | `False` |
| `--config_format` / `--tokenizer_mode` | `auto` / `auto` |
| `--reasoning-parser` / `--tool-call-parser` | `qwen3` / `qwen3_xml` |
| `--enable-auto-tool-choice` / `--trust-remote-code` | 两次均启用 |
| `--kv-events-config` | `{"enable_kv_cache_events":true}` |
| `--shutdown-timeout` | `50` |
| `--served-model-name` | `qwen3-coder-30b-a3b-instruct-raw` |
| `VLLM_USE_FLASHINFER_SAMPLER` / `VLLM_USE_DEEP_GEMM` | `0` / `0` |
| `VLLM_WSL2_ENABLE_PIN_MEMORY` | `1` |
| `KAITO_PROCESSOR` | `Qwen/Qwen3-Coder-30B-A3B-Instruct` |
| `KAITO_LMCACHE_DEPLOYMENT_MODE` | `sidecar` |
| LMCache sidecar command | `python3 /workspace/vllm/lmcache_server.py` |
| LMCache sidecar args | `--isolated-ipc --tensor-parallel-size=1 --config-file=/mnt/config/inference_config.yaml` |
| Model HEAD metadata | 16 个对象名称/size/ETag/last_modified 相同，总 **61,066,575,656 bytes** |

此外，两次所采集的 PID 1 / EngineCore 环境均未设置 `OMP_NUM_THREADS`、`MKL_NUM_THREADS`、`OPENBLAS_NUM_THREADS`、`TORCH_NUM_THREADS`、`SPT_NOENV`，也未显式设置 `RUNAI_STREAMER_CONCURRENCY`、`RUNAI_STREAMER_CHUNK_BYTESIZE`、`RUNAI_STREAMER_MEMORY_LIMIT` 或实验性 Azure cache 开关/library override。**未设置不代表实际默认并发/线程数是 1、16 或其它已知值；进程环境快照也不保证反映启动后的所有 setenv。** 本次不能声称提高并发、调整 chunk 或 pin-memory 参数导致提速，更不能套用 Racer provider 的 concurrency=16。

### 9.4 运行时解析出的配置：哪些相同，哪些随版本变了

同一组 CLI 在不同 vLLM/RunAI 镜像中可能走不同内部实现，因此不能把“Pod spec 仅改 image”误写成“全部运行行为完全相同”。从实际 engine config / backend 日志可核对：

| 运行时项 | 第三次 | 第四次 | 解读 |
|---|---|---|---|
| TP / PP / DP | `1 / 1 / 1` | `1 / 1 / 1` | 未改并行拓扑 |
| dtype / quantization | `bfloat16` / `None` | `bfloat16` / `None` | 未改精度或量化 |
| attention / MoE backend | `FLASH_ATTN` / `TRITON` | `FLASH_ATTN` / `TRITON` | 后端选择相同，不保证实现版本相同 |
| prefix caching / chunked prefill | `True / True` | `True / True` | 推理配置，不等同权重文件缓存 |
| `enforce_eager` | `False` | `False` | 未禁用编译/图执行 |
| compilation mode / backend | `VLLM_COMPILE` / `inductor` | 相同 | 未显式切换编译模式 |
| `cudagraph_mode` | **`FULL_AND_PIECEWISE`** | **`FULL_AND_PIECEWISE`** | **没有切到 `FULL_DECODE_ONLY`** |
| `cudagraph_num_of_warmups` | `1` | `1` | 未改 |
| `cudagraph_capture_sizes` / `max_cudagraph_capture_size` | 同一列表，最大 `512` | 同一列表，最大 `512` | 已逐项比较 |
| `compile_ranges_endpoints` | `[2048]` | `[2048]` | 未改 |
| 新版本独立 prefill/decode graph 字段 | 旧 config 日志未列出 | prefill token sizes 最大 `512`；decode request sizes 最大 `256`；`max_decode_cudagraph_capture_tokens=None` | 新版配置字段/默认值可见，不据缺失断言旧版行为相反 |
| 其它新版 graph 字段 | 旧 config 日志未列出 | `use_breakable_cudagraph=False`；`encoder_cudagraph_max_token_budget=5120` | 未作为显式 CLI 改动，不能直接归因为提速原因 |

两次都能看到 PIECEWISE 及 FULL graph capture 日志。新版本还增加部分内部 splitting ops / kernel-config 字段，属于镜像内部实现及默认值变化；没有证据量化它们对该模型的影响。尤其 **compile / CUDA graph 阶段发生在权重 streaming 结束之后**，不能用 compile 从 48.27 → 34.57 s 解释已先发生的 streaming 从 40.85 → 13.89 s。

### 9.5 来源证据与限制

本轮进程仍为 `az://` + `runai_streamer`。EngineCore PID **208** 映射原生 `libstreamer.so` 和 `libstreamerazure.so`，没有 Racer/DACS provider/相关配置；无模型权重 PVC/hostPath/NVMe 挂载，本地 metadata 目录无 `.safetensors`。再次 16 次 HEAD 仅核对对象元数据，不进行 payload GET 或内容 hash 下载。

Fresh 全局 inventory 没有 live Racer dataplane，相关 DS desired/ready=0；`cache-diagnostics.json.targets={}`。节点仍有 NVMe 设备，但存在不等于读取；LMCache 是 KV cache，不是模型文件缓存。因此 **高置信为原生 Azure Blob 直读，不是本机 NVMe 或 peer 权重缓存**。

旧 dataplane UID `c250e461-40f2-4a14-b27b-9a05251e1698` 在 07:22:31 被驱逐、旧节点 07:23:59 移除的事件，来自明确保存的 **08:23 历史事件快照**；这些事件已不在本次 fresh events 中，不声称本次实时再次读到它们。没有当前同进程 post-metrics，故 **counter deltas=null，不是 0**；不能复用首次零差分。无逐包/Blob 服务端审计，不能提供物理来源百分比或断言 Azure 内部缓存状态。

### 9.6 验证与最终判断

原始证据目录 `qwen3-raw-load-analysis-20261208-0852` 含日志、Pod/runtime/HEAD 元数据、inventory、历史事件引用、summary/validation 与非凭据文件 hash；报告更新时又离线复核了与第三次的完整规范化 Pod spec、挂载配置、版本/参数和 engine config。只提交本文，不提交 kubeconfig、凭据或完整私有诊断。

**当前可支持的结论：在同一节点和相同模型/显式输入参数下，同时更换主容器与 sidecar 镜像后，观测到 throughput 1.392232 → 4.094505 GiB/s（2.941×）。这是整套镜像变化的关联证据，不是已隔离出的 RunAI-only、CUDA-only 或 LMCache-only 性能结论。** 仍需同时间条件下重复/交替运行，并固定其余组件做单变量实验，才能进一步归因；本次没有执行此类实验。

本次文档更新没有修改集群、重启、清缓存、触发新 benchmark 或重新下载模型。

## 10. 第五次加载：相同镜像和运行参数的复现（09:13 创建，09:45 采集）

### 10.1 新加载身份、时序与吞吐

新 Pod `default/qwen3-coder-30b-a3b-instruct-raw-qxjm9-0` UID **`0bce0d39-5998-44ae-8dc4-697ecae8be9a`**，不是第四次日志重读。两容器 ID 更新、restartCount=0、均 Ready；采集前后身份/spec/容器 ID 稳定。主要采集 **09:45:21–09:45:28 UTC**，补采完成 **09:46:15**。

| 项目 | 第四次 | 第五次 | 差异 |
|---|---|---|---|
| Pod UID | `91065900-7987-43b0-aacf-848c0b4f9e71` | `0bce0d39-5998-44ae-8dc4-697ecae8be9a` | 新 Pod |
| 创建 UTC | 08:41:31 | **09:13:58** | 新启动 |
| main 启动 UTC | 08:42:59 | **09:14:09** | 新启动 |
| Ready UTC | 08:46:44 | **09:17:51** | 两容器均健康 |
| CPU streaming | 13.89 s | **13.77 s** | −0.12 s / −0.86% |
| Throughput | 4.094505 GiB/s | **4.130187 GiB/s** | +0.87% |
| Full model load | 20.327758 s | **20.344515 s** | +0.016757 s / +0.08% |
| torch.compile | 34.57 s | **34.87 s** | +0.30 s |
| Engine init（含 compile） | 86.77 s | **86.67 s** | −0.10 s |
| 创建→main | 88 s | **11 s** | −77 s |
| main→Ready | 225 s | **222 s** | −3 s |
| 创建→Ready | 313 s | **233 s** | −80 s |

```text
2026-12-08T09:15:09.236797068Z [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 13.77s, 4.1 GiB/s
2026-12-08T09:15:10.928888804Z Model loading took 56.93 GiB memory and 20.344515 seconds
2026-12-08T09:15:46.928206395Z [backbone] torch.compile took 34.87 s in total
2026-12-08T09:16:37.638046362Z init engine (profile, create kv cache, warmup model) took 86.67 s (compilation: 34.87 s)
```

精确吞吐：`61,066,575,656 / 2^30 / 13.77 = 4.130187 GiB/s`。Full-load 包含 streaming，engine init 包含 compile，不重复相加。模型内存用量 56.93 GiB 不是文件总大小。

两个镜像事件均为 **already present on machine**，本轮没有新下载计时，不能编造镜像 pull 秒数。第四次曾下载 74.995 s，本轮省掉的主要是容器启动前等待，不是权重 NVMe 命中。既有 startup 自动 benchmark 请求窗口约 **65.6 s**，benchmark_done **70.9 s**、含 drain phase **71.0 s**；调查未触发 benchmark/推理/重载。

### 10.2 运行参数区别：第四次→第五次没有变化

为避免把“新 Pod”误写成“参数优化”，对照了完整证据，而非只看镜像 tag：

1. 仅归一化自动生成的 `kube-api-access-*` 卷名，**完整 Pod spec 完全相同，diff 为空**。没有忽略命令、env、资源、probes、挂载等字段。
2. 提取启动日志 `Initializing a V1 LLM engine ... with config:` 的完整配置部分，去掉日志时间/PID前缀后，**effective engine config 完全相同，diff 为空**。
3. 镜像 digest、运行包版本、容器内挂载配置、共同采样的 PID1 env、节点 UID/bootID 和 16 个模型对象元数据也一致。

| 运行参数 / 条件 | 第四次 | 第五次 | 结论 |
|---|---|---|---|
| 主容器、LMCache sidecar image | `andyzhangx/kaito-base:0.7.1` | 相同 | 未更换 |
| 两容器 digest | `sha256:f4888f818f5c0a17a178e397bb8d715894914731e9c7ad7747483e5acbecb8a6` | 相同 | 不只比较 tag |
| vLLM / RunAI core+Azure | `0.34.0` / `0.17.1` | 相同 | 未升级 |
| PyTorch / CUDA / LMCache | `2.14.0+cu130` / `0.5.9+kaito.1` | 相同 | 未升级 |
| LMCache server | gRPC、sidecar 模式 | 相同 | 不是权重缓存 |
| 节点 / GPU | `aks-ws74ac8a072-23569052-vmss000000` / A100 80GB | 同节点 UID/bootID | 无节点切换 |
| GPU request / limit | `1 / 1` | 相同 | 无扩容 |
| CPU / memory request、limit | 未设置 | 相同 | 未改资源限制 |
| Model URI、load-format | 同一 `az://.../Qwen/Qwen3-Coder-30B-A3B-Instruct`、`runai_streamer` | 相同 | 都是 native Blob 路径 |
| dtype / tensor-parallel-size | `bfloat16 / 1` | 相同 | 未改精度/TP |
| gpu-memory-utilization | `0.92` | 相同 | 未调整 |
| max-model-len | CLI `auto`，挂载配置/effective `4096` | 相同 | 不把 CLI 与最终值混用 |
| config_format / tokenizer_mode | `auto / auto` | 相同 | 未调整 |
| reasoning-parser / tool-call-parser | `qwen3 / qwen3_xml` | 相同 | 未调整 |
| fuse_allreduce_rms | `False` | 相同 | 未调整 |
| compilation mode / backend | `VLLM_COMPILE / inductor` | 相同 | 未调整 |
| CUDA Graph mode | **`FULL_AND_PIECEWISE`** | **相同** | **未切 `FULL_DECODE_ONLY`** |
| graph capture sizes / warmups / compile ranges | 完整 effective 配置中的列表和值 | 逐字相同 | 无图参数变化 |
| `VLLM_WSL2_ENABLE_PIN_MEMORY` | `1` | `1` | 未调整 |
| `VLLM_USE_DEEP_GEMM` | `0` | `0` | 未调整 |
| `VLLM_USE_FLASHINFER_SAMPLER` | `0` | `0` | 未调整 |
| OMP/MKL/OpenBLAS/Torch thread overrides | 所采样覆盖项未设置 | 相同 | 不是证明实际线程数相同的性能 profile |
| RunAI concurrency/chunk/memory overrides | 无显式覆盖 | 相同 | 不声称使用 Racer concurrency=16 |
| Model objects | 16 个，共 61,066,575,656 bytes | 名称/大小/ETag/修改时间一致 | 仅 HEAD，不下载 payload |

更完整的 CLI、env 和容器参数见 §9.3，它们同样适用于第五次。实际进程环境可能不显示启动后 setenv 或受进程标题修改影响；本次使用 Podspec、PID1、engine config、maps 交叉核对。第四次 selected-env JSON 未覆盖上述三个 `VLLM_*` 项，不能把缺键当成旧值 unset；第四次 Podspec 已明确为相同值。

**与前三次的区别仍然是 §9 描述的整套镜像升级，而不是第五次新增了参数变化。** 第三→第四次仅两个 Pod image 字段改变、同时带来 vLLM/RunAI/Torch/CUDA/LMCache 更新；第四→第五次连这两个字段也没有变化。两次新镜像约 14 秒的观测不等于已隔离出某一个包的性能贡献。

### 10.3 来源：原生 Blob，仍无客户端权重缓存证据

实际 EngineCore PID **203** 映射 native `libstreamer.so` 和 `libstreamerazure.so`，无 Racer/DACS provider/相关配置。本地 model_streamer 目录仅有 config/index/tokenizer 等，无 `.safetensors` 权重；无权重 PVC/hostPath/NVMe 挂载。URI 中的 `pvc-...` 是 Blob container 名，不代表 PVC 数据来源。LMCache sidecar 是 KV cache，不是模型文件缓存。

Fresh 采集前后全局 inventory 没有 Racer payload dataplane；相关 DS desired/ready=0/0。物理 `Microsoft NVMe Direct Disk` 存在，但并非模型读取命中证据。`cache-diagnostics.json.targets={}` 是没有可查目标，**不是读到了零指标**。

旧 DP 07:22:31 驱逐、旧节点 07:23:59 移除的记录来自明确标记的 `historical-0823-cluster-events.json`，本轮 fresh events 没有这些旧事件。没有同一 DP 进程且覆盖本轮加载的前后 metrics，因此 **counter deltas=null，不是0**，不能使用首次零差分或累计命中去分摊第五次来源量。

这些证据共同支持 **native RunAI Azure Blob 直读，不是本机 NVMe 或 peer 权重缓存**。post-load inventory 不是整个加载窗口的连续历史，无 packet trace/服务端逐字节审计，不声称精确物理来源百分比或 Azure 内部缓存状态。

### 10.4 验证与结论边界

私有证据包为 `qwen3-raw-load-analysis-20261208-0942`，含 `configuration-comparison.json`、两个空 diff、Pod/runtime/HEAD/log/inventory/事件、`summary.json`、`validation.json` 及非凭据文件 SHA256。报告更新时独立复核了新 UID、相同规范化 spec/engine config、镜像/版本/模型元数据、原始计时、吞吐计算、native 映射和镜像已存在事件。

**第五次复现了第四次的约 14 秒 streaming / 20 秒完整加载，运行参数没有变化。Throughput 小幅 +0.87% 不应称为显著优化；Ready 减少 80 秒主要来自容器镜像已缓存，不是模型权重缓存加速。** 与旧栈或 Racer/DACS 的跨场景比较仍是非受控观测；缺少加载期 CPU/网络/Blob profile，不能作单变量因果结论。

只提交本文，保留前四次记录；不提交 kubeconfig、凭据或私有原始诊断。本次文档更新没有修改集群、重启、清缓存、触发新 benchmark 或重新下载模型。

## 11. 为什么 4.130 GiB/s 能超过 NC24ads_A100_v4 标称 20 Gbps？

### 11.1 官方规格与带宽方向

Microsoft Learn 的 [NC_A100_v4 网络规格](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/nca100v4-series#network)列出：

| VM SKU | 最大 NIC 数 | Max Network Bandwidth（Mbps） |
|---|---:|---:|
| `Standard_NC24ads_A100_v4` | 2 | **20,000** |
| `Standard_NC48ads_A100_v4` | 4 | 40,000 |
| `Standard_NC96ads_A100_v4` | 8 | 80,000 |

关键在于 Azure 的 [Virtual machine network throughput](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-machine-network-throughput) 说明：

> The network bandwidth allocated to each virtual machine is measured on egress (outbound) traffic from the virtual machine.

> Ingress isn't measured or limited directly. However, there are other factors, such as CPU and storage limits, which can impact a virtual machine's ability to process incoming data.

也就是 **20 Gbps 对应 VM 分配带宽的出站计量/限额，不是同数值的下载入站硬上限**。此处“入站不直接计量”是该限额机制的文档描述，不代表无法用 NIC RX counters 测量流量。模型下载方向如下：

```text
VM → Blob：请求及 TCP ACK 等出站流量，计入 VM 出站分配带宽。
Blob → VM：大部分模型权重 payload 为入站，不直接受同一 20 Gbps 出站限额约束。
```

入站不是无限带宽，也不是保证能达到 35 Gbps：物理网络、CPU、协议栈、连接数、Blob 服务端和应用处理能力都会影响结果。官方也说明分配带宽是每台 VM 的预期上限，实际性能不能保证。

### 11.2 单位换算：确实超过 20 Gbps，而非单位误会

```text
20,000 Mbps = 20 Gbps = 2.5 GB/s ≈ 2.328306 GiB/s

第四次：61,066,575,656 bytes / 13.89 s
      = 4.094505 GiB/s ≈ 35.171534 Gbps

第五次：61,066,575,656 bytes / 13.77 s
      = 4.130187 GiB/s ≈ 35.478040 Gbps
```

`Gbps` 采用十进制 bits/s，`GiB/s` 采用 2^30 bytes/s，每 byte 是 8 bits。因此最新 loader 吞吐折算后确实高于 20 Gbps，不能仅用 GB/GiB 的区别解释。但由于下载是入站，这本身不构成违反该出站规格的证据。

假设入站也有严格 20 Gbps 上限，且所有文件字节都必须在同一计时窗口内穿过该受限链路，则仅 payload 传输的理论最低时间为：

```text
61,066,575,656 × 8 / 20,000,000,000 = 24.426630 秒
```

**这个假设不能直接套用到本 VM 的 Blob 下载**：Azure 文档未将 20 Gbps 出站限额同样应用于入站。因此不能拿 24.43 秒否定 13.77 秒的 loader 观测，也不能凭此推断发生了 NVMe/peer 命中。

### 11.3 不是多 NIC 叠加，也不是 Accelerated Networking 绕过限额

同一网络吞吐文档明确：分配带宽针对 **整台 VM 汇总**，所有 NIC 的出站流量一起计算；增加 NIC 不会增加分配带宽。因此 **2 个 NIC 不等于 2 × 20 Gbps**。

Accelerated Networking 可改善达到分配带宽时的效率和开销，但官方明确它**不改变分配给 VM 的带宽**。本次不能将约 35 Gbps 的逻辑下载速率解释成它“突破出站限流”。

### 11.4 当前测到了什么、还没测到什么

本报告的 throughput 定义一直是：

```text
16 个模型文件的 HEAD 总字节数 / RunAI 报告的 CPU streaming 耗时
```

它是 **loader 的逻辑有效吞吐**，包含该实现的读取、等待和处理开销。未在这些加载窗口同步采集 NIC RX 字节差分，也没有 Blob 服务端逐请求字节审计，所以必须区分：

| 表述 | 是否得到本次证据支持 |
|---|---|
| 第五次 loader 有效吞吐是 4.130187 GiB/s，折算 35.478040 Gbps | **是**：精确文件大小与原始计时日志 |
| 该值超过标称 20 Gbps，不必然与 Azure 网络规格冲突 | **是**：官方出站限额/入站说明 |
| 当前模型读取路径是 native Azure Blob，而非客户端 NVMe/peer 权重缓存 | **高置信**：实际 loader/maps、无权重挂载或本地权重、缓存 inventory，详见 §10.3 |
| VM 网卡在相同窗口内持续实收 35.478040 Gbps | **尚未测量，不能声称** |
| 下载全程完全没有 Azure 服务内部缓存或网络重传 | **没有证据，不能声称** |
| 单凭吞吐超过 20 Gbps，就证明命中了本机或 peer cache | **不成立** |

因此这里给出的解释是“**为什么结果在规格上并非不可能**”，不是已用网络 counters 验证“真实线上速率就是这个数字”。

### 11.5 如需实测网络吞吐，下一次应如何验证

下面只是后续建议，**本次未触发新加载或网络 benchmark**：

1. 在加载前建立基线，并在覆盖整个加载及前后余量的窗口内，采集 NIC/Pod RX bytes、TX bytes 和准确时间；同时记录 RunAI streaming 起止时刻，检查计时窗口与网络读取阶段是否一致。
2. 选定明确的网络统计层：宿主机 NIC 可反映整机流量但混有其它负载；Pod netns 可更好归属应用，但要核对网络路径。**不要把物理网卡、VF、bridge 和 veth 上同一份数据重复累加。**
3. 计算 `ΔRX_bytes × 8 / Δtime`，并扣除/解释其它工作负载、协议开销、重试、metadata 请求等影响；必要时结合 Blob 服务端请求日志核对。
4. 在相同镜像、节点、模型对象与显式参数下重复观测，并同步采集 CPU/网络利用率。一次采样不能证明稳定可达带宽，也不能隔离某个组件的性能贡献。

**结论：NC24ads_A100_v4 的 20 Gbps 不是可直接套用的 Blob 下载入站硬上限；最新 4.130187 GiB/s 的 loader 结果因此并非规格矛盾。真实 NIC 接收吞吐仍待同窗口测量，不能混同于本报告的逻辑吞吐。**

## 12. 第六次加载：换回 MCR 旧栈并新增 OMP=1（12:08 创建，13:11 采集）

### 12.1 新加载身份与时间

目标仍为 `default/qwen3-coder-30b-a3b-instruct-raw-qxjm9-0`，新 UID **`19c36e8e-d6f7-4852-9f0f-505845205d75`**。主容器/LMCache sidecar 均为新 containerID、restartCount=0、Ready；采集前后身份稳定。创建 **12:08:14**、main 启动 **12:08:35**、Ready **12:12:37 UTC**。仍是同节点 `aks-ws74ac8a072-23569052-vmss000000`，节点 UID/bootID 未变，NC24ads_A100_v4 / A100 80GB。

```text
2026-12-08T12:09:45.357126630Z [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 22.73s, 2.5 GiB/s
2026-12-08T12:09:47.090057653Z Model loading took 56.93 GiB memory and 29.581620 seconds
2026-12-08T12:10:35.635042532Z [backbone] torch.compile took 47.52 s in total
2026-12-08T12:11:25.011915561Z init engine (profile, create kv cache, warmup model) took 97.89 s (compilation: 47.52 s)
```

16 次 HEAD 的文件名/size/ETag/修改时间与此前相同，总 **61,066,575,656 bytes**；`/2^30/22.73 = 2.502098 GiB/s`，折算 **21.492855 Gbps**，不是实测 NIC RX。仅 metadata HEAD，没有下载模型 payload 或内容 hash 校验。

| 阶段 | 第五次（新栈、OMP未设） | 第六次（旧栈、OMP=1） |
|---|---:|---:|
| CPU streaming | 13.77 s | **22.73 s** |
| 完整模型加载（含 streaming） | 20.344515 s | **29.581620 s** |
| torch.compile | 34.87 s | **47.52 s** |
| Engine init（含 compile） | 86.67 s | **97.89 s** |
| 创建→main | 11 s | **21 s** |
| main→Ready | 222 s | **242 s** |
| 创建→Ready | 233 s | **263 s** |

包含关系不可重复相加。已有自动 startup benchmark 请求窗口约 **65.4 s**、phase约 **70.2 s**；本次调查未触发。**Fresh events 中没有保留 Pulled 记录，无法确定本次镜像拉取耗时或是否命中镜像缓存。** 不能因历史用过 MCR 镜像或 pre-main 仅21秒，就编造 `already present`/零下载结论；采集时服务Ready、0重启，残留startup probe事件不代表仍在失败。

### 12.2 显式参数变化：相对第五次三项，相对第三次仅 OMP

对完整 Pod spec 递归比较，只归一化自动生成的 `kube-api-access-*` 卷名，不忽略 env/命令/resources：

| 参数 | 第五次 | 第六次 |
|---|---|---|
| 主容器 image | `andyzhangx/kaito-base:0.7.1` | **`mcr.microsoft.com/aks/kaito/kaito-base:0.7.1`** |
| LMCache sidecar image | `andyzhangx/kaito-base:0.7.1` | **`mcr.microsoft.com/aks/kaito/kaito-base:0.7.1`** |
| 主容器 `OMP_NUM_THREADS` | 未声明 | **`"1"`** |

除此三项，规范化 spec 相同；与**第三次同 MCR 镜像**比较，则**仅新增 `OMP_NUM_THREADS=1`**。可用下面的 env 片段理解本轮新增的输入（此处不是本次调查执行的 patch）：

```yaml
env:
  - name: OMP_NUM_THREADS
    value: "1"
```

镜像带来的实际运行包变化：

| 组件 | 第五次 | 第六次（与前三次旧镜像一致） |
|---|---|---|
| 两容器 image digest | `sha256:f4888f818f5c0a17a178e397bb8d715894914731e9c7ad7747483e5acbecb8a6` | **`sha256:af847d5096a22dad21b7c7873b64a71ec94cde06524d757803e5e1256f817d43`** |
| vLLM | `0.34.0` | **`0.32.0+cu129`** |
| RunAI core / Azure | `0.17.1 / 0.17.1` | **`0.16.0 / 0.16.0`** |
| PyTorch / CUDA build | `2.14.0+cu130` | **`2.13.0+cu129`** |
| LMCache | `0.5.9+kaito.1` | **`0.5.6`** |

未改变的声明参数：command/args、其余 Pod env、resources/probes/mounts、模型 URI、配置文件；仍为 TP1、BF16、gpu-memory-utilization=0.92、有效max-model-len=4096。Graph 模式仍是 **FULL_AND_PIECEWISE，不是 FULL_DECODE_ONLY**，pin-memory=1、deep-gemm=0、FlashInfer sampler=0。完整 effective engine config 与第五次并不相同：回到旧 vLLM 后，部分新版本 prefill/decode graph/kernel 字段不再出现在日志中，属于版本 schema/实现变化，不是新增显式 CLI 开关；缺失不等于已证明旧行为相反。

### 12.3 OMP 设定的证据与归因限制

- Pod spec 确认主容器新增 **OMP_NUM_THREADS="1"**，实际 PID1 的环境也确认为 **1**。
- EngineCore PID **111** 的 `/proc/.../environ` 快照未列出该值；进程标题修改及启动后 setenv 可能影响环境快照。**不能因此断言 OMP 未生效，也不能断言所有计算线程实际只有1个。**
- 这不是 RunAI 的 I/O concurrency 参数，不能据 OMP=1 推断下载连接数或 reader 并发为1。没有新增 RunAI concurrency/chunk/memory override 的证据。
- 与同旧镜像第三次相比：stream **40.85→22.73 s**、throughput **1.392232→2.502098 GiB/s（+79.72%）**；与第二次相比 throughput **+71.23%**。这是值得后续验证的关联线索。
- 但旧镜像未设 OMP 的三次结果已在 **73.34/38.92/40.85 s** 间波动；不同时间、集群负载和存储服务状态未固定。**不能把本次全部提速直接归于 OMP=1。** “限制 CPU 并行可能减小线程争用”只能作为假设，需要加载期间实际线程数、CPU利用率/调度、网络/Blob请求profile及多次交替实验验证。
- 与第五次相比同时改变了镜像和 OMP，不能做 OMP-only 比较；本次也没有执行任何新 A/B、benchmark 或线程 profiling。

### 12.4 模型来源仍为 native Blob

EngineCore PID111 映射原生 `libstreamer.so` 和 `libstreamerazure.so`，模型仍为 `az://...` + `runai_streamer`；没有 Racer/DACS provider/相关配置、没有本地 `.safetensors` 权重、没有权重 PVC/hostPath/NVMe 挂载。物理 `Microsoft NVMe Direct Disk` 的存在不代表缓存命中，LMCache sidecar是KV缓存，不是模型文件缓存。

Fresh 全局 inventory 没有 live Racer dataplane，相关DSdesired/ready=0；`cache-diagnostics.json.targets={}`。历史DP驱逐/旧节点移除来自明确归档的08:23事件，不在本轮fresh事件中。没有覆盖本次加载且属于同一进程的前后metrics，故 **counter delta=null，不是0**。不能沿用首次零增量或用累计命中分摊本轮。

因此高置信为 **原生 RunAI Azure Blob 直读，而非本机NVMe/peer权重缓存**。post-load inventory不是连续流量历史；无packettrace或Blob服务端逐字节审计，不声称精确物理来源百分比或Azure内部cache状态。

### 12.5 验证与最终判断

私有证据包 `qwen3-raw-load-analysis-20261208-1306` 包含 Pod/runtime/HEAD/log/inventory、`configuration-comparison.json`、`summary.json`、`validation.json`、`parent-validation.json` 和非凭据文件hash。独立复核了vs第五次的两个image+OMP变更、vs第三次仅OMP变更、原始计时、UID/digest/模型大小、native maps和鲜活事件限制。

**第六次：旧镜像 + OMP=1，22.73 s / 2.502098 GiB/s，比之前旧镜像快，但仍慢于新镜像约14秒的两次观测。** 运行参数差异已明确，不把一次非受控观测写成OMP因果结论，也不把逻辑吞吐当NIC实测速率。本次只补录只读调查，未修改集群、重启、清缓存、触发新加载/benchmark、下载模型payload或上传凭据。
