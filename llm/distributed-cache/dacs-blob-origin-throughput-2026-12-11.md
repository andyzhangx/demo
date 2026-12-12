# DACS + RunAI Streamer: 3.37 GiB/s from Azure Blob origin — Qwen3 30B loading results

**Test observed:** 2026-12-11 (UTC). **Report published:** 2026-12-12.

## Key result: Blob-origin throughput, not an NVMe cache hit

> **Qwen/Qwen3-Coder-30B-A3B-Instruct streamed 56.87 GiB of weights in 16.90 seconds: 3.37 GiB/s of logical model-weight throughput.**
>
> **This was Azure Blob origin fetching through the DACS Blob SDK provider (Blob 回源), not a local NVMe or peer-cache read.** All **7,538 / 7,538 recorded source requests** used `RemoteClient`; `RemoteCache`, `PrefetchCache`, and `ZeroCopy` were all **0**. Runtime logs identify the provider as `SdkBlobClient (azure-sdk-for-cpp)`.

The complete model-loading phase took **23.43 seconds**, equivalent to **2.43 GiB/s** when normalized by the same weight-file size. This second number includes model-loading work and is **not pure storage I/O bandwidth**.

The GPU node did have a real NVMe-backed DACS CacheServer configuration, but the observed CacheServer started **after** this weight load had finished. Its presence after startup must not be used to label this result an NVMe warm-cache benchmark.

## 1. Throughput and measurement definition

| Metric | Observed result |
|---|---:|
| Model | `Qwen/Qwen3-Coder-30B-A3B-Instruct` |
| Weight files | 16 safetensors shards |
| Total weight-file bytes | **61,066,575,656 bytes** |
| Total weight-file size | **56.872680463 GiB** |
| RunAI CPU streaming time | **16.90 s** |
| **Logical weight-streaming throughput** | **3.365247 GiB/s ≈ 3.37 GiB/s** |
| Decimal equivalent | **3.613407 GB/s ≈ 3.61 GB/s** |
| Complete model-loading time | **23.425124 s** |
| Effective full-model-loading rate | **2.427850 GiB/s ≈ 2.43 GiB/s** |
| Recorded Blob-provider source requests | **7,538 / 7,538 (100%)** |
| Recorded CacheServer / prefetch / zero-copy source requests | **0 / 0 / 0** |

```text
Weight bytes = sum of Content-Length from HEAD requests for all 16 shards
             = final EngineCore requested bytes
             = final EngineCore serviced bytes
             = 61,066,575,656

Streaming throughput = 61,066,575,656 / 2^30 / 16.90
                     = 3.365247 GiB/s

Full-model-loading effective rate = 61,066,575,656 / 2^30 / 23.425124
                                 = 2.427850 GiB/s
```

These are **application-level logical throughput** figures, not measured NIC bandwidth, physical disk bandwidth, or an Azure Storage service limit. `GiB` uses `2^30` bytes; `GB` uses `10^9` bytes. The streaming log reports time as `16.9` seconds, so the extra calculation digits do not imply higher timing precision.

The vLLM message `Model loading took 56.93 GiB memory` describes model memory usage. **It is not the weight-file byte denominator** used above.

## 2. Why this is a Blob-origin result

The actual observed payload path was:

```text
Azure Blob Storage
  → DACS SdkBlobClient (azure-sdk-for-cpp)
  → RunAI Streamer CPU streaming
  → vLLM model loading / GPU weights

DACS CacheServer / local NVMe / remote peer: no recorded read hits in this load
```

The path is established by runtime provider logs and final per-source counters, not inferred merely from a Blob URL or from cache configuration.

### Provider and source evidence

Selected runtime log fragments, with environment-specific endpoint details omitted:

```text
RemoteClientProvider.cpp:GetRemoteClient:
  Initializing remote client ... type=blob
  Using SdkBlobClient (azure-sdk-for-cpp)

ConnectionManager.cpp:ConnectionManager:
  Cache client will start with empty server list and rely on background discovery.

StreamingClient.cpp:ProbeCacheServerWithRetry:
  ... ignore and continue blob download
```

Final **EngineCore PID 203** statistics at approximately **15:40:00.279 UTC**:

```text
ReadChunk stats:
  ChunkSize=8388608 Total=7538
  PrefetchCache=0 RemoteCache=0 RemoteClient=7538 ZeroCopy=0 SubChunk=361

ReadFile requested stats:
  TotalReads=7538 TotalBytes=61066575656 MaxReadBytes=8388608

ReadFile serviced stats:
  TotalReads=7538 TotalBytes=61066575656 MaxReadBytes=8388608

GetProperties stats:
  Total=7538 CacheHit=0 CacheMiss=7538
```

- `RemoteClient=7538` means the Blob provider in **this runtime**, because provider initialization explicitly identifies `SdkBlobClient`.
- **100% refers to recorded source-request counts.** All recorded sources are Blob and the serviced-byte total equals the complete model size, supporting the conclusion that the recorded full weight read used the Blob path. Request percentages must not generally be treated as byte percentages in mixed-source runs.
- `SubChunk` is an additional classification, not another source to add to `Total`.
- `GetProperties` counters describe metadata, not weight-payload cache hits.
- The EngineCore logged 7,529 probe warnings that explicitly continued Blob download. That count is not a measurement of independent retries or their total latency.
- This does not rule out caching inside Azure Storage; it establishes that there were **no recorded DACS cache-read hits**.

The proprietary DACS C++ implementation was not independently source-audited. Source-path interpretation here uses the running binary's provider messages, source-located log statements, and final statistics.

## 3. NVMe existed, but the CacheServer was too late for this load

All times below are on **2026-12-11 UTC**.

| Time | Event |
|---|---|
| 15:39:43.204 | Client discovery failed; DACS started with an empty server list. |
| 15:39:43.207 | Blob provider initialized as `SdkBlobClient`. |
| **15:40:00.052** | **RunAI CPU streaming finished: 16.90 s.** |
| 15:40:00.279 | Final source counters: Blob 7,538; other sources 0. |
| **15:40:02.005** | **Complete model loading finished: 23.425124 s.** |
| 15:40:47 | Observed CacheServer Pod was scheduled. |
| **15:40:50** | **CacheServer started / became Ready, after the weight load.** |

The post-load read-only inspection confirmed:

- One CacheServer replica, on the **same GPU node** as the model Pod.
- Non-ephemeral hostPath `/var/lib/ssd/cacheserver` and **100 GiB** configured capacity (`107374182400` bytes).
- A real NVMe-backed mount: **`/dev/nvme0n1[/ssd0]`, ext4**, verified from mount/device metadata rather than assumed from the directory name.
- CacheServer startup reported an empty cache. Later inspection still found **0 payload files, 0 payload bytes**, and `CacheSize: 0`.

**A configured NVMe cache is not evidence that a particular load used it.** Here, the final client counters and the service timeline establish Blob origin fetching. The empty post-load cache is supporting evidence, not a substitute for those historical counters.

If a future load hits this colocated server, the appropriate description would be **same-node DACS cache backed by NVMe via RPC**, not a cross-node peer hit or direct zero-copy. Even a future `RemoteCache` hit alone would not distinguish physical NVMe reads from the server's OS page cache.

## 4. Historical throughput comparison — not a controlled benchmark

All rows use the same **56.872680463 GiB** logical weight-size denominator.

| Observed scenario | Streaming time | **Throughput (GiB/s)** | Full model loading | Current throughput / historical throughput |
|---|---:|---:|---:|---:|
| **This DACS run: Blob SDK origin, zero cache hits** | **16.90 s** | **3.365** | **23.425 s** | — |
| Racer §34: Blob origin-fill dominant | 40.70 s | 1.397 | 47.805 s | **2.41×** |
| Racer §31: local warm NVMe + memory | 18.78 s | 3.028 | 25.077 s | 1.11× |
| Racer §29: mostly remote warm peer | 26.79 s | 2.123 | 33.027 s | 1.59× |
| Previous DACS observation: Blob-dominant, small OS-disk cache | 51.47 s | 1.105 | 62.002 s | **3.05×** |

Racer values are pinned to [the historical report at commit `600d8ea`](https://github.com/andyzhangx/demo/blob/600d8ea7133eef9be81df8c3013e1dec9bbcf7a7/llm/distributed-cache/racer-test-result.md), sections 34, 31, and 29 respectively. The previous DACS row is the separate 2026-12-11 pre-migration observation, not the 2026-12-10 result in the older DACS report.

Relative to the Racer Blob-origin historical observation, this run's streaming time was **58.48% lower** and logical throughput was **2.41× higher**. Relative to the previous DACS observation, streaming time was **67.17% lower**, corresponding to **3.05× throughput**.

**These ratios describe separate observations; they do not establish a product ranking or a causal NVMe speedup.** The runs differ in time, node, provider/image, cache state, cache population/upload behavior, and possibly network conditions and resource contention. In particular:

- The Racer Blob case included origin-fill/cache activity; it was not identical to this DACS run with an empty server list.
- The earlier DACS run had 7,495 Blob requests and 43 cache requests against a remote **4 GiB OS-disk cache**, with full-cache upload failures/retries. This run did not follow that same upload/cache path.
- The current run being faster than one historical local-warm observation **does not prove Blob is generally faster than NVMe**.
- Neither NVMe reads nor the removal of upload retries can be assigned the entire performance difference from this single observation.

## 5. Test environment and startup boundaries

| Setting | Observed configuration |
|---|---|
| GPU / VM | 1 × NVIDIA A100 80GB PCIe; `Standard_NC24ads_A100_v4` |
| Model / dtype / tensor parallelism | Qwen3-Coder-30B-A3B-Instruct; bfloat16; TP=1 |
| vLLM | 0.34.0 |
| PyTorch | 2.14.0+cu130 |
| RunAI core / Azure extension | 0.17.1 / 0.17.1 |
| DACS client metadata version | 0.1.0 |
| DACS client image | `mcr.microsoft.com/dacs/runai-dacs-client:v0.1.0` |
| Load format | `runai_streamer` |
| DACS chunk size | 8 MiB |
| GPU memory utilization / effective max sequence length | 0.92 / 4096 |
| `OMP_NUM_THREADS` / `OMP_WAIT_POLICY` | **Both unset** in inspected main and EngineCore processes |
| Model container resources | One GPU; no explicit CPU or memory limit |

Unset OpenMP variables do not establish the actual thread count. No `OMP_NUM_THREADS=1` or `OMP_WAIT_POLICY=PASSIVE` setting is inferred for this run.

The LMCache sidecar is a **separate inference KV-cache component**, not the safetensors weight cache. Its readiness or memory allocation is not evidence of DACS/NVMe weight-cache hits.

| Startup phase | Duration | Interpretation |
|---|---:|---|
| Weight streaming | **16.90 s** | Included in model loading; throughput headline. |
| Complete model loading | **23.425124 s** | Includes streaming and other model-loading work. |
| Subsequent engine initialization | 83.74 s | Includes profiling, KV-cache setup, compilation, and graph warmup. |
| Model loading + engine initialization | 107.165124 s | Do not add streaming again. |
| Existing automatic startup benchmark/drain | About 70.8 s | Separate startup work; not the weight-throughput measurement. |
| Main container start → Ready | 222 s | Includes initialization, startup benchmark, and readiness work. |
| Pod creation → Ready | 324 s | Includes pre-container startup and image pulling. |

**3.37 GiB/s describes weight streaming, not token-generation throughput and not a 16.90-second Pod-ready time.**

## 6. Scope and next validation

This report documents an **existing startup**, using previously collected read-only evidence: container logs, Kubernetes timestamps, runtime settings, mount/file metadata, and HEAD metadata for the 16 weight shards. Model and cache identities were rechecked at the end of that inspection. The inspection did not download weight payloads, restart workloads, clear/prewarm caches, or trigger new inference or benchmarks. Publication itself made no cluster changes.

To measure NVMe-cache benefits separately, a future authorized test should:

1. Ensure the CacheServer and discovery endpoints are Ready **before** model loading and that the client discovers a server.
2. Populate and verify the full model in the cache before labeling a run warm.
3. Repeat Blob-origin, same-node warm, and cross-node warm tests under matched hardware/image/resource settings.
4. Record per-source counters/bytes and cache-fill work; collect NIC and disk metrics if claiming physical bandwidth.

**Bottom line: the measured result is 3.37 GiB/s for Azure Blob-origin weight streaming through DACS + RunAI Streamer, with zero recorded DACS cache-read hits. NVMe was configured but did not serve this load.**

Related documentation: [DACS setup and NVMe migration](./dacs.md), [earlier DACS observations](./dacs-test-result.md), and [A100/H100 memory analysis](./qwen3-coder-30b-a3b-a100-h100-memory-analysis.md).
