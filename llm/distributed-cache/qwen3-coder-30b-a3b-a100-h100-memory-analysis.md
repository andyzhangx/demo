# Qwen3-Coder-30B-A3B: A100 / H100 GPU, CPU and KV-cache memory analysis

**Observation date: December 11, 2026 (UTC).** Model: **`Qwen/Qwen3-Coder-30B-A3B-Instruct`**, BF16, mixture of experts (approximately 30B total parameters / 3B active per token).

## TL;DR

- Both deployments load approximately **56.93 GiB of model weights onto one GPU**. The 3B active-parameter designation does **not** mean only 3B parameters need to reside in memory.
- A100 80GB: **74.210 GiB device-used**, **5.040 GiB free**, and **14.55 GiB GPU KV allocation**. H100 NVL: **86.894 GiB device-used**, **6.193 GiB free**, and **25.22 GiB GPU KV allocation**. Current device usage and historical startup allocation are different measurements.
- CPU RAM is dominated by **LMCache's pinned host-memory KV pool**, not a retained CPU copy of the model. A100 has a **105.4375 GiB allocated pool containing 40.2891 GiB of KV objects**; H100 has **153.4375 GiB containing 111.5625 GiB**. Unoccupied pool capacity still consumes host RAM.
- A100 has demonstrably **stored KV**, but its sampled cumulative LMCache counters show **zero hit tokens and no exposed read/retrieve series**. H100 shows both storage and readback. **Pool occupancy is not cache hit rate.** These LMCache counters do not measure vLLM's separate GPU prefix-cache hit rate.
- Neither LMCache instance has a lower-tier adapter or enabled P2P. There is **no configured NVMe KV tier or observed cross-node KV reuse** in these deployments.
- The separate **4 GiB DACS cache is a model-weight disk cache on a remote CPU node's OS disk**, not CPU KV or local NVMe. Startup weight loading was overwhelmingly Blob-direct by request count.
- This is a read-only analysis of existing runs, **not a new benchmark or a controlled A100-versus-H100 performance comparison**.

## 1. Method, timing and evidence boundaries

The primary evidence is existing pod/node metadata, container startup logs, `nvidia-smi`, cgroup v2/proc measurements, Kubernetes metrics, and LMCache `/status` and `/metrics`. Later read-only checks of the mounted inference configuration, installed package versions, allowlisted environment variables and runtime integration source corroborated the parameter table. No restart, cache clearing, model-payload download, inference workload or configuration change was performed for this report.

| Observation | A100 | H100 |
|---|---|---|
| GPU / VM | NVIDIA A100 80GB PCIe / `Standard_NC24ads_A100_v4` | NVIDIA H100 NVL / `Standard_NC40ads_H100_v5` |
| Historical startup | December 10, pod created 14:34:53; engine initialized at 14:35:42 | December 11, main started 04:34:40; engine initialized at 04:35:09 |
| GPU snapshot | December 11, 08:16:19 | December 11, approximately 08:08:57 |
| cgroup / process snapshot | 08:16:37 | 08:08:56–57 |
| metrics-server working-set sample | 08:15:42 | 08:10:50; separate `kubectl top` sample also retained |
| LMCache status | 08:20:22 | 08:13:22; metrics collected at 08:11:12 |
| Container state at inspection | Main and sidecar Ready; zero restarts | Main and sidecar Ready; zero restarts |

**These are not RAM snapshots at the instant the pods became Ready.** Startup GPU profiling comes from historical logs; current RAM/GPU samples are hours later; `memory.peak` covers each container's lifetime. Even the current data sources are not perfectly simultaneous. The pods have different request histories and hardware-dependent scheduler defaults.

Units: **GiB = 2^30 bytes**, MiB = 2^20 bytes. Raw driver memory values are MiB. Values rounded by different tools need not reconcile to the last MiB.

## 2. Model and runtime parameters

### Model identity and common effective settings

The checkpoint has **16 safetensors files totaling 61,066,575,656 bytes = 56.8727 GiB**. This file-size denominator is distinct from the **56.93 GiB** memory increment reported during model loading.

| Parameter | Verified setting / interpretation |
|---|---|
| Model / architecture | `Qwen/Qwen3-Coder-30B-A3B-Instruct`; `Qwen3MoeForCausalLM` / `qwen3_moe` |
| Model structure | 48 layers; hidden size 2048; 32 attention heads; 4 KV heads; head dimension 128; 128 experts / 8 selected per token |
| Model source | `az://<model-container>/Qwen/Qwen3-Coder-30B-A3B-Instruct` (container identifier redacted; no signed URL) |
| Local metadata / tokenizer path | `/root/.cache/vllm/assets/model_streamer/602c4cba`; this path is not evidence that all weights remain cached on local disk |
| Served model name | A100: `qwen3-coder-30b-a3b-instruct`; H100: `qwen3-coder-30b-a3b-instruct-h100` |
| Model/tokenizer revision | `None` in engine configuration; no immutable model revision was captured |
| Tokenizer / trust | `tokenizer_mode=auto`; `skip_tokenizer_init=False`; `trust_remote_code=True` |
| Dtype / quantization | `torch.bfloat16`; `quantization=None`; `quantization_config=None` |
| KV dtype | `auto`, resolved to `torch.bfloat16` in registered KV layout |
| Device / parallelism | CUDA; TP=1, PP=1, DP=1, decode-context parallelism=1; `dcp_comm_backend=ag_rs` |
| Context limit | **4096 tokens** (`max-model-len` in mounted inference config and `max_seq_len` in engine log) |
| Weight loader | `load_format=runai_streamer`; `download_dir=None` |
| GPU memory utilization | **0.92**, explicitly supplied by pod command |
| Prefix caching / chunked prefill | Both enabled in effective engine configuration |
| GPU KV block size | **64 tokens**, from LMCache's registered engine layout; distinct from the 256-token CPU cache chunk |
| KV bytes per token | **98,304 bytes** across all 48 layers: `48 × 2 (K,V) × 4 heads × 128 × 2 bytes` |
| Attention / MoE backend | `FLASH_ATTN`; unquantized TRITON / `TritonExperts`, selected by runtime |
| Compilation | `CompilationMode.VLLM_COMPILE` (3), `inductor`; `enforce_eager=False` |
| CUDA graphs | `FULL_AND_PIECEWISE`; one warmup; max capture size 512; decoder replay enabled |
| Seed / speculative decoding | Engine seed=0; `speculative_config=None` |
| Structured output | Backend `auto`; reasoning parser `qwen3`; `enable_in_reasoning=False` |
| Other engine flags | `disable_custom_all_reduce=False`; no pooler; routed-expert output disabled |
| Sampling | No deployment-wide temperature/top-p/top-k/output-token limit was fixed in the captured launch/config evidence. These are per-request/model-generation defaults, not inferred from memory measurements. Engine seed=0 is not a complete request sampling policy. |

### Hardware-dependent effective scheduler settings

| Setting | A100 | H100 |
|---|---:|---:|
| `max_num_seqs` | **256** | **1024** |
| `max_num_batched_tokens` | **2048** | **8192** |
| Compilation range endpoint | 2048 | 8192 |
| Maximum decode CUDA-graph capture requests | 256 | 512 |
| GPU KV blocks | 2482 | 4303 |
| GPU KV token capacity | 158,848 | 275,392 |

`max_num_seqs` is corroborated by the rate-limit guard log (and A100's exported `kaito_max_concurrent_requests=256`). H100 logs the 8192 batched-token setting explicitly. A100's 2048 is supported by its compile range and the installed vLLM 0.34.0 API-server default-selection source for A100; it is **not an explicit operator override**. The mounted config contains only `vllm: {max-model-len: 4096}`. CUDA-graph capture limits are not the scheduler's sequence limit. These different batch defaults matter when interpreting the activation-memory difference.

### Versions, images and container resources

Both main and LMCache sidecar use the same image tag and resolved digest:

```text
Image tag (registry redacted): <registry>/kaito-base:1ea0b2b32985cb0b
Image digest: sha256:e8d8090e6ff45fd42a0ea93b6798f8845c7c0df6a4d239d112a17f9472015572
vLLM: 0.34.0
PyTorch: 2.14.0+cu130
RunAI model streamer: 0.17.1
LMCache: 0.5.9+kaito.2
```

| Container resource | Both deployments |
|---|---|
| Main GPU request / limit | `nvidia.com/gpu: 1` / `1` |
| Main CPU / RAM request / limit | **Not explicitly set** in captured pod spec |
| LMCache sidecar CPU / RAM request / limit | **Not explicitly set** (`resources: {}`) |
| LMCache lifecycle | Restartable init-container sidecar (`restartPolicy: Always`) |

Node CPU/RAM capacity is not a pod resource limit. Lack of explicit container RAM limits is especially relevant with a 105–153 GiB pinned allocation.

### Safe launch/configuration inventory

The following is a readable normalized inventory, **not a dump of credentials or all automatically generated compiler internals**. Registry/account/discovery endpoints are intentionally redacted. Common settings apply to both pods unless stated otherwise.

```yaml
inference_config:
  vllm:
    max-model-len: 4096
main_launch:
  entrypoint: python3 /workspace/vllm/inference_api.py
  compilation-config.pass_config.fuse_allreduce_rms: false
  config_format: auto
  dtype: bfloat16
  enable-auto-tool-choice: true
  gpu-memory-utilization: 0.92
  kaito-config-file: /mnt/config/inference_config.yaml
  kv-events-config:
    enable_kv_cache_events: true
  load-format: runai_streamer
  max-model-len: auto  # Resolved with the mounted config to 4096.
  model: az://<model-container>/Qwen/Qwen3-Coder-30B-A3B-Instruct
  reasoning-parser: qwen3
  served-model-name:
    A100: qwen3-coder-30b-a3b-instruct
    H100: qwen3-coder-30b-a3b-instruct-h100
  shutdown-timeout: 50
  tensor-parallel-size: 1
  tokenizer_mode: auto
  tool-call-parser: qwen3_xml
  trust-remote-code: true
integration_settings:  # Effective integration/defaults, not extra explicit pod command flags.
  API-port: 5000
  kv-cache-cpu-offload: true
  lmcache-cpu-memory-utilization: 0.5
  lmcache-cpu-offload-init-size-gb: 1
safe_environment:
  KAITO_PROCESSOR: Qwen/Qwen3-Coder-30B-A3B-Instruct
  KAITO_LMCACHE_DEPLOYMENT_MODE: sidecar
  VLLM_USE_FLASHINFER_SAMPLER: "0"
  VLLM_USE_DEEP_GEMM: "0"
  VLLM_WSL2_ENABLE_PIN_MEMORY: "1"
  RUNAI_STREAMER_EXPERIMENTAL_AZURE_CACHE_ENABLED: "1"
  RUNAI_STREAMER_EXPERIMENTAL_AZURE_CACHE_LIB: /opt/cache-client/usr/local/lib/python3.10/dist-packages/py_dacs_client/libStorageDirect.so
  RUNAI_STREAMER_CHUNK_BYTESIZE: "8388608"
  SI_streamingChunkSize: "8388608"
  CACHE_SERVER_PORT: "9065"
  CACHE_DISCOVERY_URL: <internal-discovery-endpoint-redacted>
  OMP_NUM_THREADS: unset
  RUNAI_STREAMER_CONCURRENCY: unset
  RUNAI_STREAMER_MEMORY_LIMIT: unset
  SI_streamer_config: unset
kv_transfer_config:
  kv_connector: LMCacheMPConnector
  kv_connector_module_path: lmcache.integration.vllm.lmcache_mp_connector
  kv_role: kv_both
  kv_connector_extra_config:
    lmcache.mp.host: grpc://127.0.0.1
    lmcache.mp.port: 5555
    lmcache.mp.isolated_ipc: true
lmcache_server:
  entrypoint: lmcache server
  transport: grpc
  host: 127.0.0.1
  port: 5555
  http-port: 8080
  chunk-size: 256
  isolated-ipc: true
  l1-use-lazy: true
  l1-init-size-gb: 1
  l1-size-gb:
    A100: 105.4240608215332
    H100: 153.3755168914795
  eviction-policy: LRU
```

The `kv_both` integration defaults were checked in the installed KAITO source; actual connector selection and registered layouts are corroborated by logs/status. `OMP_NUM_THREADS` and native streamer concurrency/memory overrides were absent from the pod environment and allowlisted API/EngineCore environment checks. **Unset does not establish a numeric effective thread count or native I/O concurrency**; neither is guessed here. The CPU ring is directly logged as **18 slots × approximately 2.1 GiB = 37.3 GiB**; the printed slot size is rounded, so multiplying 18 by the printed 2.1 will not reproduce the total exactly. Streamer read chunks are **8 MiB**, not the ring-slot size or LMCache chunk size.

Other effective LMCache settings from `/status`: DRAM backend; `MPCacheServer`; BLAKE3 hashing; LRU trigger watermark **0.8**, eviction ratio **0.2**; prefetch inflight watermark **0.5**; write/read lock TTL fields **600 / 300 seconds** (not a promise that cached data expire after those times); **zero L2 adapters**; **P2P disabled**, zero peers; KV events enabled (log capacity 32768); worker-liveness tracking enabled (reap timeout 120 seconds, registration grace 3600 seconds). At sampling, no active prefetch/P2P lookup jobs or staging bytes were reported.

Automatically selected compiler/operator lists and kernel tuning options are not manually pinned. This inventory records key verified settings; it does not claim that every framework default or every historical request's sampling parameters was captured.

## 3. GPU memory: current usage versus startup allocation

| Current `nvidia-smi` measurement | A100 | H100 |
|---|---:|---:|
| Physical total | 81,920 MiB = **80.000 GiB** | 95,830 MiB = **93.584 GiB** |
| Driver reserved | 769 MiB = **0.751 GiB** | 511 MiB = **0.499 GiB** |
| Device used | 75,991 MiB = **74.210 GiB** | 88,979 MiB = **86.894 GiB** |
| Device free | 5,161 MiB = **5.040 GiB** | 6,342 MiB = **6.193 GiB** |
| EngineCore process GPU memory | 75,204 MiB = **73.441 GiB** | 87,948 MiB = **85.887 GiB** |

Use the driver's **free** field, not `total - used`: reserved memory is a separate category. A100's rounded fields differ by 1 MiB when summed. BAR1 is an address-mapping aperture, not additional GPU memory to add to these numbers.

| Historical startup profile | A100 | H100 |
|---|---:|---:|
| Model loading memory increment | **56.93 GiB** | **56.93 GiB** |
| Weights + non-PyTorch memory | **57.29 GiB** | **58.28 GiB** |
| Peak activation profiling | **1.07 GiB** | **2.14 GiB** |
| Final actual CUDA-graph pool | **0.35 GiB** | **0.47 GiB** |
| Reported GPU KV allocation | **14.55 GiB** | **25.22 GiB** |
| Token capacity | **158,848** | **275,392** |

Weights are already included in “weights + non-PyTorch.” Activation peaks are not steady-state resident usage. Earlier graph estimates/capture messages are not additional allocations to sum with the final pool. Consequently these rows are **not an exact decomposition of the later device-used figure**.

The registered layout yields `2482 × 64 × 98,304 = 15,615,393,792 bytes` (**14.5430 GiB**) on A100 and `4303 × 64 × 98,304 = 27,072,135,168 bytes` (**25.2129 GiB**) on H100. These concrete block capacities differ slightly from the logged rounded allocation/budget figures; both are retained rather than silently equated.

H100 has approximately **13.584 GiB more physical GPU memory** and **116,544 more KV-token slots**. A100's KV-token capacity is approximately **42.3% lower**. This is a capacity comparison, not a throughput or latency benchmark. The A100 log's suggested 14.05 GiB setting for a target budget was **not applied**; the observed allocation remains 14.55 GiB.

## 4. CPU RAM: container accounting and allocation lifetime

| Measurement, GiB | A100 main | A100 LMCache | H100 main | H100 LMCache |
|---|---:|---:|---:|---:|
| `kubectl top` working set, rounded | **3.438** | **106.126** | **3.28** | **154.27** |
| cgroup `memory.current` | **3.622** | **106.157** | **3.475** | **154.303** |
| cgroup lifetime `memory.peak` | **61.031** | **106.175** | **61.798** | **154.317** |

Combined working set is approximately **109.563 GiB on A100** and **157.55 GiB on H100**. The H100 raw metrics-server sample totals approximately 157.551 GiB; its separately collected integer-MiB `top` output totals approximately 157.549 GiB. This small difference is sampling/rounding, not a separate allocation.

- Main-container current usage is only approximately **3.4–3.6 GiB**, not 56.9 GiB. The model weights are resident on GPU; the large CPU ring used during streaming is temporary staging.
- Main-container lifetime peaks of approximately **61–62 GiB** are consistent with substantial loading-time allocations, but cannot be attributed entirely to the ring or identified as the Ready-time working set.
- The sidecar's anonymous pinned-memory allocation dominates CPU RAM. LMCache's lazy mode in this build expands the backing pool in the background to its final size; it is **not** a guarantee that only occupied KV pages consume RAM. A100 reached 107,968 MiB at 14:35:46 on December 10; H100 reached 157,120 MiB at 04:35:21 on December 11.
- The KAITO sizing formula uses approximately `(psutil.memory.total - memory.used) / 2^30 × 0.5 / TP` at startup. The configured 0.5 is **not half of GPU memory or half of a pod RAM limit**. Different available host memory explains different final pool targets.
- Process RSS must not be blindly summed: API and EngineCore share mappings. PSS apportions shared mappings but is not identical to cgroup charging. Neither process memory nor node memory should be added to container totals.
- CUDA host registration/pinning is supported by allocator/source evidence even where `VmLck=0`; `VmLck` alone is not a sufficient test for this CUDA allocation path. The H100 pool is predominantly anonymous RAM, not an additional 153 GiB tmpfs allocation; its sidecar `/dev/shm` was essentially unused.

## 5. Allocated CPU pool versus actual KV contents

| LMCache CPU DRAM measurement | A100 | H100 |
|---|---:|---:|
| Configured final capacity | **105.4241 GiB** | **153.3755 GiB** |
| Allocator backing capacity | **105.4375 GiB** | **153.4375 GiB** |
| Actual resident KV objects | **40.2890625 GiB** | **111.5625 GiB** |
| Object count | **1719 chunks** | **4760 chunks** |
| Occupancy: objects / backing pool | **38.2113%** | **72.7088%** |
| Unoccupied capacity inside allocated pool | **65.1484375 GiB** | **41.875 GiB** |

One LMCache chunk is `256 × 98,304 = 25,165,824 bytes = 24 MiB`. Thus `1719 × 24 MiB = 40.2890625 GiB` and `4760 × 24 MiB = 111.5625 GiB`, independently matching `/status` and metrics. The respective raw object bytes are **43,260,051,456** and **119,789,322,240**.

The backing pool is slightly larger than its configured target because of allocator expansion/alignment granularity. **KV object bytes are already inside the pool: do not add them again to pool size, RSS or cgroup usage.** The 65.15 / 41.875 GiB of unoccupied capacity has not been returned to the OS. Occupancy describes stored contents, not useful reuse or cache-hit benefit.

### Writes and reuse: cumulative counters at the sampled times

| LMCache counter | A100 | H100 |
|---|---:|---:|
| Lookup requests | 216 | 597 |
| Lookup requested tokens | 442,368 | 1,221,376 |
| CPU-tier (internal L1) hit tokens | **0** | **2816** |
| Internal L2 hit tokens | 0 | 0 |
| Cumulative chunk writes | 1719 | 4760 |
| GPU→CPU store observations | 425 | 711 |
| Chunk reads | **Series not exposed** | **11** |
| CPU→GPU retrieve observations | **Series not exposed** | **4** |

A100 has real writes and resident KV, but no observed LMCache reuse in these counters. An absent series is not rewritten as an explicitly sampled zero. H100's `11 × 256 = 2816` read tokens agree with its hit-token total. Its cumulative CPU-hit-token fraction is `2816 / 1,221,376 ≈ 0.2306%`, **not 72.71%**. Request, token, chunk and transfer counts use different denominators; store/retrieve observations are not numbers of chunks.

These are process-lifetime counters, not a fixed-duration benchmark window. Different traffic and cache history prevent attributing the occupancy/hit difference to GPU type. A zero **LMCache CPU-tier** hit count does not establish a zero **vLLM GPU prefix-cache** hit rate. No latency benefit is quantified by these measurements alone.

## 6. Cache layers: do not mix weights with inference KV

| Layer / component | What it stores | Observed location and state |
|---|---|---|
| GPU model weights | BF16 parameters | Approximately 56.93 GiB model-loading increment on each GPU |
| GPU KV cache | Active/reusable attention KV | vLLM allocation: approximately 14.55 / 25.22 GiB |
| CPU KV cache | Historical request KV | LMCache pinned DRAM pool, approximately 105.44 / 153.44 GiB |
| Optional disk/NVMe KV tier | KV spilled to a configured backend | **Not configured:** zero LMCache L2 adapters |
| Optional peer KV transfer | KV retrieved from another worker | **Disabled:** P2P off, zero peers |
| RunAI CPU ring | Weight-loading staging buffers | Approximately 37.3 GiB during startup; not a retained full-model CPU cache |
| DACS disk cache | Model-weight ranges/chunks | **4 GiB quota**, remote CPU node, OS-disk-backed `emptyDir` with 9 GiB size limit |
| Azure Blob source | Model checkpoint | Source for nearly all recorded startup weight-read requests |

**Terminology trap:** in this LMCache multiprocess implementation, internal **L0 is GPU KV**, **L1 is host DRAM**, and **L2 means further storage adapters**. In the conventional GPU → CPU → NVMe hierarchy, that internal L1 is the **second/CPU tier**. “L2 adapters = 0” does not mean CPU KV caching is disabled.

DACS was inspected separately: `/var/lib/ssd/cacheserver` was backed by `/dev/root` on ext4, despite the directory name containing `ssd`. It was on a different CPU node, not the A100/H100 worker's NVMe. The 4 GiB cache quota and 9 GiB volume size limit are disk quantities; the DACS container's sampled RAM was only approximately **48.16 MiB cgroup current**, with a **2 GiB RAM limit**. Do not label its 4 GiB quota as CPU RAM KV capacity.

## 7. Weight loading is a separate path from KV caching

| Historical weight-loading measurement | A100 | H100 |
|---|---:|---:|
| Stream all checkpoint weights to CPU | **39.60 s** | **39.64 s** |
| Effective model-file throughput | **1.43618 GiB/s** | **1.43473 GiB/s** |
| Full vLLM model-loading phase | **50.375542 s** | **49.284171 s** |
| Blob-direct data requests | **7496 / 7538** | **7494 / 7538** |
| Cache-path data requests | **42 / 7538** | **44 / 7538** |

Throughput is `61,066,575,656 / 2^30 / streaming_seconds`. It is **logical model-file throughput**, not physical network bandwidth and not full initialization/Ready throughput. Blob-direct shares are approximately **99.44% / 99.42% by request count**, not verified byte shares. These records support **Blob-dominant loading**, not a full-model warm-DACS-cache claim. A 4 GiB disk quota is also much smaller than the 56.87 GiB checkpoint.

The weight source path is Blob/DACS → temporary CPU staging → GPU model parameters. Inference KV follows GPU ↔ local LMCache CPU DRAM. The remote DACS weight path does **not** imply cross-node KV transfer.

Related context: [DACS test results](./dacs-test-result.md), [DACS setup and locality notes](./enable-dacs-in-kaito-workspace.md), and [Racer test results](./racer-test-result.md). Those documents contain historical runs with other settings; their throughput numbers must not be treated as controlled comparisons with this memory snapshot.

## 8. Recommendations and evidence limitations

1. **Start with a single-node KV-cache baseline** to reduce network/distributed-system variables. Separate cold prefill, GPU-prefix hits, CPU-KV hits and cold misses; record TTFT, throughput, transfer bytes and cache counters over an explicit window. A multi-node deployment does not inherently transfer KV: these instances have P2P disabled.
2. **Size CPU KV pools from measured reuse and host headroom**, not occupancy alone. A100 currently retains approximately 65.15 GiB of unoccupied backing capacity without observed CPU-hit tokens. Any reduction should be a separately approved configuration experiment, not an inference that all unoccupied space is unnecessary under future traffic. Consider explicit CPU/RAM requests and limits with adequate pinned-memory/startup headroom.
3. **Fix parameters for an A100/H100 comparison**, including scheduler batch/sequence limits, model revision, image digest, request mix, sampling, concurrency, prefix reuse and cache history. The present 2048/8192 batch defaults and different histories confound a hardware-only claim.
4. **Longer prompts do not automatically exercise NVMe.** The current context limit is 4096, and no KV disk backend is configured. To test a third tier, explicitly configure that backend, choose a working set exceeding the intended GPU/CPU capacity, force and observe eviction/spill, then replay reusable prompts and measure actual disk reads and latency. Do not merely send unique long prompts and assume a useful cache test occurred.
5. **Test model-weight loading separately.** State whether the full model fits the selected disk cache, distinguish cache-request share from byte share, and fix cold/warm/local/remote conditions. Neither LMCache occupancy nor a model mirror's readiness establishes a warm weight cache.

Limitations: no synchronized Ready-time RAM sample; no newly executed benchmark; no fixed request-level sampling trace; no immutable model revision/file hashes captured here; no exact per-load cache-hit byte accounting; and no claim that lifetime peaks occurred at the same instant across containers. Hardware capacities, driver totals, allocation profiles, container working sets, process RSS/PSS and node memory are different accounting scopes.

## 9. Evidence provenance and reproducible read-only checks

Local evidence bundles (retained privately, **not committed**):

- `qwen-a100-memory-analysis-20261211-0813`: `pod.json`, `node.json`, `main.log`, `lmcache.log`, `lmcache-status.json`, `lmcache-metrics.txt`, `main-memory.json`, `lmcache-memory.json`, `gpu-memory-detail.txt`, `pod-metrics.json`, and mounted inference config.
- `qwen-h100-memory-analysis-20261211-0805`: corresponding GPU, cgroup, LMCache, runtime-source and DACS backing-store evidence.
- `qwen-h100-load-analysis-20261211-0527`: earlier loading analysis, model metadata/runtime versions and source-attribution records.

Representative safe checks, using operator-selected local credentials and pod/container placeholders:

```bash
# Do not publish raw pod JSON, complete environments or authentication material.
kubectl -n <namespace> exec <pod> -c <main> -- nvidia-smi -q -d MEMORY
kubectl -n <namespace> exec <pod> -c <main> -- cat /sys/fs/cgroup/memory.current
kubectl -n <namespace> exec <pod> -c <main> -- cat /sys/fs/cgroup/memory.peak
kubectl -n <namespace> exec <pod> -c <lmcache-sidecar> -- cat /sys/fs/cgroup/memory.current
kubectl -n <namespace> exec <pod> -c <main> -- cat /mnt/config/inference_config.yaml
kubectl -n <namespace> top pod <pod> --containers
# Query these loopback HTTP endpoints inside the pod using an available HTTP client:
# http://127.0.0.1:8080/status
# http://127.0.0.1:8080/metrics
```

Safe startup excerpts corroborating the interpretation:

```text
A100: Model loading took 56.93 GiB memory and 50.375542 seconds
H100: Model loading took 56.93 GiB memory and 49.284171 seconds
RunAI: CPU ring 18 x 2.1 GiB = 37.3 GiB for 56.9 GiB in 16 file(s)
A100: GPU KV cache size: 158,848 tokens
H100: GPU KV cache size: 275,392 tokens
A100: Rate limit guard active: threshold 256
H100: Rate limit guard active: threshold 1024
```

Publication intentionally excludes kubeconfigs, raw environment dumps, account identities, private discovery addresses, signed URLs and tokens. Only this analysis document is added; existing reports remain unchanged.

## Appendix: retained effective engine configuration

These are startup engine configuration transcriptions, not newly generated benchmark settings. Runtime IDs are omitted; autogenerated local model paths are retained for provenance.

<details>
<summary>A100: complete configuration emitted by the engine</summary>

```text
model='/root/.cache/vllm/assets/model_streamer/602c4cba', speculative_config=None, tokenizer='/root/.cache/vllm/assets/model_streamer/602c4cba', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=True, dtype=torch.bfloat16, max_seq_len=4096, download_dir=None, load_format=runai_streamer, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=1, decode_context_parallel_size=1, dcp_comm_backend=ag_rs, disable_custom_all_reduce=False, quantization=None, quantization_config=None, enforce_eager=False, aux_output_config=AuxOutputConfig(enable_return_routed_experts=False, max_bytes=None), kv_cache_dtype=auto, device_config=cuda, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='qwen3', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, per_request_spec_decode_metrics='none', kv_cache_metrics=False, kv_cache_metrics_sample=0.01, custom_histogram_buckets=None, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False, enable_mfu_metrics=False, enable_mm_processor_stats=False, enable_logging_iteration_details=False, jit_monitor_mode='warn', jit_monitor_verbose=False), seed=0, served_model_name=qwen3-coder-30b-a3b-instruct, enable_prefix_caching=True, enable_chunked_prefill=True, pooler_config=None, compilation_config={'mode': <CompilationMode.VLLM_COMPILE: 3>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'inductor', 'custom_ops': ['none'], 'ir_enable_torch_wrap': True, 'splitting_ops': ['vllm::unified_attention_with_output', 'vllm::unified_mla_attention_with_output', 'vllm::mamba_mixer2', 'vllm::mamba_mixer', 'vllm::short_conv', 'vllm::zaya_cca', 'vllm::qwen4_exp_ple_short_conv', 'vllm::qwen4_exp_qsa_with_output', 'vllm::qwen4_exp_qsa_prepare_with_output', 'vllm::linear_attention', 'vllm::qwen_gdn_attention_core', 'vllm::qwen_gdn_attention_core_fused_norm_packed', 'vllm::gdn_attention_core_xpu', 'vllm::olmo_hybrid_gdn_full_forward', 'vllm::sparse_attn_indexer', 'vllm::rocm_aiter_sparse_attn_indexer', 'vllm::deepseek_v4_attention', 'vllm::hpc_rope_norm_forward', 'vllm::step5_csa_attention', 'vllm::unified_kv_cache_update', 'vllm::unified_mla_kv_cache_update'], 'compile_mm_encoder': False, 'cudagraph_mm_encoder': False, 'encoder_cudagraph_token_budgets': [], 'encoder_cudagraph_max_token_budget': 5120, 'encoder_cudagraph_max_vision_items_per_batch': 0, 'encoder_cudagraph_max_frames_per_batch': None, 'cudagraph_decoder_replay': True, 'decoder_replay_cudagraph_capture_sizes': [], 'decoder_replay_trim_threshold': 768, 'compile_sizes': [], 'compile_ranges_endpoints': [2048], 'inductor_compile_config': {'enable_auto_functionalized_v2': False, 'combo_kernels': True, 'benchmark_combo_kernel': True}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.FULL_AND_PIECEWISE: (2, 1)>, 'use_breakable_cudagraph': False, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [1, 2, 4, 8, 16, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128, 136, 144, 152, 160, 168, 176, 184, 192, 200, 208, 216, 224, 232, 240, 248, 256, 272, 288, 304, 320, 336, 352, 368, 384, 400, 416, 432, 448, 464, 480, 496, 512], 'prefill_cudagraph_capture_token_sizes': [1, 2, 4, 8, 16, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128, 136, 144, 152, 160, 168, 176, 184, 192, 200, 208, 216, 224, 232, 240, 248, 256, 272, 288, 304, 320, 336, 352, 368, 384, 400, 416, 432, 448, 464, 480, 496, 512], 'max_prefill_cudagraph_capture_tokens': 512, 'decode_cudagraph_capture_request_sizes': [1, 2, 4, 8, 16, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128, 136, 144, 152, 160, 168, 176, 184, 192, 200, 208, 216, 224, 232, 240, 248, 256], 'max_decode_cudagraph_capture_requests': 256, 'max_decode_cudagraph_capture_tokens': None, 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': False, 'fuse_act_quant': False, 'fuse_attn_quant': False, 'fuse_allreduce_rms': False, 'enable_qk_norm_rope_fusion': False, 'fuse_rope_kvcache_cat_mla': False, 'fuse_act_padding': False, 'fuse_qk_norm_rope_kvcache': False}, 'max_cudagraph_capture_size': 512, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False, 'assume_32_bit_indexing': False}, 'local_cache_dir': None, 'fast_moe_cold_start': False, 'static_all_moe_layers': []}, kernel_config=KernelConfig(ir_op_priority=IrOpPriorityConfig(rms_norm=['native'], fused_add_rms_norm=['native'], gelu_and_mul_sparse=['triton', 'native']), enable_flashinfer_autotune=True, enable_rocm_segmented_attn_autotune=False, enable_rocm_aiter_gemm_warmup=False, enable_cutedsl_warmup=True, enable_jit_warmup=True, monokernel=False, moe_backend='auto', sparse_indexer_topk_backend='auto', linear_backend='auto', linear_backend_per_quant=None, rdna_hybrid_w4a16_prefill_dequant='disable')
```

</details>

<details>
<summary>H100: complete configuration emitted by the engine</summary>

```text
model='/root/.cache/vllm/assets/model_streamer/602c4cba', speculative_config=None, tokenizer='/root/.cache/vllm/assets/model_streamer/602c4cba', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=True, dtype=torch.bfloat16, max_seq_len=4096, download_dir=None, load_format=runai_streamer, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=1, decode_context_parallel_size=1, dcp_comm_backend=ag_rs, disable_custom_all_reduce=False, quantization=None, quantization_config=None, enforce_eager=False, aux_output_config=AuxOutputConfig(enable_return_routed_experts=False, max_bytes=None), kv_cache_dtype=auto, device_config=cuda, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='qwen3', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, per_request_spec_decode_metrics='none', kv_cache_metrics=False, kv_cache_metrics_sample=0.01, custom_histogram_buckets=None, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False, enable_mfu_metrics=False, enable_mm_processor_stats=False, enable_logging_iteration_details=False, jit_monitor_mode='warn', jit_monitor_verbose=False), seed=0, served_model_name=qwen3-coder-30b-a3b-instruct-h100, enable_prefix_caching=True, enable_chunked_prefill=True, pooler_config=None, compilation_config={'mode': <CompilationMode.VLLM_COMPILE: 3>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'inductor', 'custom_ops': ['none'], 'ir_enable_torch_wrap': True, 'splitting_ops': ['vllm::unified_attention_with_output', 'vllm::unified_mla_attention_with_output', 'vllm::mamba_mixer2', 'vllm::mamba_mixer', 'vllm::short_conv', 'vllm::zaya_cca', 'vllm::qwen4_exp_ple_short_conv', 'vllm::qwen4_exp_qsa_with_output', 'vllm::qwen4_exp_qsa_prepare_with_output', 'vllm::linear_attention', 'vllm::qwen_gdn_attention_core', 'vllm::qwen_gdn_attention_core_fused_norm_packed', 'vllm::gdn_attention_core_xpu', 'vllm::olmo_hybrid_gdn_full_forward', 'vllm::sparse_attn_indexer', 'vllm::rocm_aiter_sparse_attn_indexer', 'vllm::deepseek_v4_attention', 'vllm::hpc_rope_norm_forward', 'vllm::step5_csa_attention', 'vllm::unified_kv_cache_update', 'vllm::unified_mla_kv_cache_update'], 'compile_mm_encoder': False, 'cudagraph_mm_encoder': False, 'encoder_cudagraph_token_budgets': [], 'encoder_cudagraph_max_token_budget': 5120, 'encoder_cudagraph_max_vision_items_per_batch': 0, 'encoder_cudagraph_max_frames_per_batch': None, 'cudagraph_decoder_replay': True, 'decoder_replay_cudagraph_capture_sizes': [], 'decoder_replay_trim_threshold': 768, 'compile_sizes': [], 'compile_ranges_endpoints': [8192], 'inductor_compile_config': {'enable_auto_functionalized_v2': False, 'combo_kernels': True, 'benchmark_combo_kernel': True}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.FULL_AND_PIECEWISE: (2, 1)>, 'use_breakable_cudagraph': False, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [1, 2, 4, 8, 16, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128, 136, 144, 152, 160, 168, 176, 184, 192, 200, 208, 216, 224, 232, 240, 248, 256, 272, 288, 304, 320, 336, 352, 368, 384, 400, 416, 432, 448, 464, 480, 496, 512], 'prefill_cudagraph_capture_token_sizes': [1, 2, 4, 8, 16, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128, 136, 144, 152, 160, 168, 176, 184, 192, 200, 208, 216, 224, 232, 240, 248, 256, 272, 288, 304, 320, 336, 352, 368, 384, 400, 416, 432, 448, 464, 480, 496, 512], 'max_prefill_cudagraph_capture_tokens': 512, 'decode_cudagraph_capture_request_sizes': [1, 2, 4, 8, 16, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128, 136, 144, 152, 160, 168, 176, 184, 192, 200, 208, 216, 224, 232, 240, 248, 256, 272, 288, 304, 320, 336, 352, 368, 384, 400, 416, 432, 448, 464, 480, 496, 512], 'max_decode_cudagraph_capture_requests': 512, 'max_decode_cudagraph_capture_tokens': None, 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': False, 'fuse_act_quant': False, 'fuse_attn_quant': False, 'fuse_allreduce_rms': False, 'enable_qk_norm_rope_fusion': False, 'fuse_rope_kvcache_cat_mla': False, 'fuse_act_padding': False, 'fuse_qk_norm_rope_kvcache': False}, 'max_cudagraph_capture_size': 512, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False, 'assume_32_bit_indexing': False}, 'local_cache_dir': None, 'fast_moe_cold_start': False, 'static_all_moe_layers': []}, kernel_config=KernelConfig(ir_op_priority=IrOpPriorityConfig(rms_norm=['native'], fused_add_rms_norm=['native'], gelu_and_mul_sparse=['triton', 'native']), enable_flashinfer_autotune=True, enable_rocm_segmented_attn_autotune=False, enable_rocm_aiter_gemm_warmup=False, enable_cutedsl_warmup=True, enable_jit_warmup=True, monokernel=False, moe_backend='auto', sparse_indexer_topk_backend='auto', linear_backend='auto', linear_backend_per_quant=None, rdna_hybrid_w4a16_prefill_dequant='disable')
```

</details>
