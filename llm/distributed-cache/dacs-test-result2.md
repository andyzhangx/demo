# DACS + RunAI Streamer: Qwen3 30B throughput — Blob reads versus cold NVMe-cache fill

**Startup observations:** 2026-12-11 and 2026-12-12 (UTC). **Report updated:** 2026-12-12.

## Results at a glance

| Observed startup | Actual path | Weight streaming | Logical throughput | Full model loading |
|---|---|---:|---:|---:|
| **December 11** | Blob SDK origin; CacheServer not yet available; no cache-read hits | **16.90 s** | **3.365 GiB/s** | **23.425 s** |
| **December 12** | Blob-dominant reads **plus full-model cold-cache fill** into a same-node NVMe-backed CacheServer | **116.75 s** | **0.487 GiB/s** | **123.310 s** |

Both startups read the same **61,066,575,656 bytes / 56.87 GiB** of weights on the same GPU node and immutable main-container image. The December 12 stream took **6.91× as long**, with **85.52% lower throughput**. They are **not equivalent Blob-only workloads**: the later run also uploaded an entire model's worth of data to the cache.

**Leading explanation, not an isolated causal proof:** the added cold-fill path is constrained by the cache service. Its **8-worker / 1-CPU / 2-GiB** configuration, measured upload service times, and cumulative resource-pressure counters support this interpretation. See [the December 12 comparison and analysis](#7-december-12-startup-blob-dominant-reads-with-cold-cache-fill). These observations do not prove a Blob-service regression or a physical NVMe throughput limit.

The original December 11 results are preserved in sections 1–6 below. The repeated December 12 inspections examined **one startup**, not multiple benchmark repetitions.

## December 11 key result: Blob-origin throughput, not an NVMe cache hit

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

**December 11 bottom line: the measured result was 3.37 GiB/s for Azure Blob-origin weight streaming through DACS + RunAI Streamer, with zero recorded DACS cache-read hits. NVMe was configured but did not serve that load. This statement does not describe the December 12 cold-fill run below.**

Related documentation: [DACS setup and NVMe migration](./dacs.md), [earlier DACS observations](./dacs-test-result.md), and [A100/H100 memory analysis](./qwen3-coder-30b-a3b-a100-h100-memory-analysis.md).


## 7. December 12 startup: Blob-dominant reads with cold-cache fill

The same-named model Pod was recreated on **2026-12-12 at 07:48:49 UTC**. Its main container started at **07:49:00** and became Ready at **07:54:32**. The December 12 inspections requested at 08:01 and 08:39 verified the **same Pod UID, container identities, start times, and zero restarts**. This is one observed load, not two independent performance samples. It is a different Pod instance from December 11, despite the unchanged name.

Fresh HEAD-only metadata for all 16 safetensors shards still totals **61,066,575,656 bytes**. The final EngineCore requested/serviced byte counters independently match that size.

```text
2026-12-12T07:51:42.986Z [RunAI Streamer]
  Overall time to stream 56.9 GiB of all files to cpu: 116.75s, 498.8 MiB/s

2026-12-12T07:51:44.946Z (EngineCore pid=204)
  Model loading took 56.93 GiB memory and 123.309685 seconds
```

```text
Logical streaming throughput = 61,066,575,656 / 2^30 / 116.75
                             = 0.487132167 GiB/s
                             = 498.823339 MiB/s

Full-model-loading effective rate = 56.872680463 / 123.309685
                                 = 0.461218277 GiB/s
```

These are application-level logical rates, not physical Blob/NIC/NVMe bandwidth. The model-memory figure is not the file-size denominator.

### 7.1 Actual read sources: mostly Blob, a small same-node cache contribution

The final **EngineCore PID 204** counters at **07:51:43.159 UTC** were:

```text
ReadChunk stats:
  ChunkSize=8388608 Total=7538
  PrefetchCache=0 RemoteCache=236 RemoteClient=7302 ZeroCopy=0 SubChunk=361

ReadFile requested stats:
  TotalReads=7538 TotalBytes=61066575656 MaxReadBytes=8388608

ReadFile serviced stats:
  TotalReads=7538 TotalBytes=61066575656 MaxReadBytes=8388608

GetProperties stats:
  Total=7538 CacheHit=7522 CacheMiss=16
```

- Provider initialization explicitly selected **`SdkBlobClient (azure-sdk-for-cpp)`**. Thus the 7,302 `RemoteClient` requests used the Azure Blob path.
- **96.87% Blob / 3.13% CacheServer are request-count shares**, not exact payload-byte shares.
- Discovery identified one CacheServer. EndpointSlice targets and Pod node identities place it on the **same GPU node** as the model. The 236 `RemoteCache` hits are therefore **same-node cache reads over RPC**, not cross-node peer hits.
- `GetProperties CacheHit=7522` is **metadata reuse**, not 7,522 weight-payload cache hits.
- `SubChunk` is an additional classification, not another source to add to `Total`.
- The fresh server metrics separately report **236 successful downloads / 1,360,544,896 payload bytes (1.267106 GiB)**. This corroborates the small cache contribution, but these are server-lifetime counters without a pre-load metric snapshot; they are not presented as exact per-load source-byte deltas.
- No EngineCore DACS WARN/ERROR entries or CacheServer WARN/ERROR entries were found in the inspected loading window. The December 11 discovery-failure warning counts must not be carried over to this run.

### 7.2 NVMe-backed, but cold before loading

The CacheServer was already running before this startup; it was the same server instance started on December 11 at 15:40:50. Read-only mount inspection again confirmed **`/dev/nvme0n1[/ssd0]`, ext4**, backing the cache hostPath. Configured cache capacity was **100 GiB**.

| December 12 UTC time | Server CacheSize | Interpretation |
|---|---:|---|
| **07:48:50** | **0 bytes** | Before weight loading: cold cache. |
| 07:49:46 | — | Model client discovered the CacheServer. |
| 07:49:50 | 2.109375 GiB | Fill underway. |
| 07:50:50 | 31.804073 GiB | Fill continued during streaming. |
| 07:51:42.986 | — | Weight streaming completed. |
| 07:51:50 | **56.872680 GiB** | Aggregate size equals the model. |
| 08:39:50 | **56.872680 GiB** | Still populated at the later inspection. |

File metadata showed **7,284 payload files totaling 61,066,575,656 bytes** under the actual `_cache` directory. Aggregate size and server metrics agree. This does not verify every chunk-to-shard mapping, file content, or fsync durability, and it does not guarantee a 100% hit rate on a future load.

**The cache is populated now because this startup filled it; it was not a prewarmed NVMe load.** Some of the 236 same-node hits may have been served from OS page cache, so they must not all be counted as physical NVMe reads. LMCache remains the separate inference KV-cache component, not this weight cache.

## 8. Throughput comparison with Racer and the previous DACS startup

The December 12 recheck fetched `master` at **`e1d6e18ac224de4f9907952ba5ea4d79738b7bf9`**. The relevant [Racer reference](https://github.com/andyzhangx/demo/blob/e1d6e18ac224de4f9907952ba5ea4d79738b7bf9/llm/distributed-cache/racer-test-result.md) values remained sections 34 (Blob origin-fill), 31 (local warm), and 29 (mostly remote warm peer).

All throughput figures below use **56.872680463 GiB** of complete-file bytes.

| Scenario | Streaming | **Throughput** | Full model loading | December 12 stream time / reference |
|---|---:|---:|---:|---:|
| **December 12 DACS: Blob-dominant + same-node cold-cache fill** | **116.75 s** | **0.487132 GiB/s** | **123.309685 s** | — |
| Racer §34: Blob origin-fill dominant | 40.70 s | 1.397363 GiB/s | 47.805247 s | **2.87×** |
| Racer §31: local warm NVMe + memory | 18.78 s | 3.028364 GiB/s | 25.076916 s | **6.22×** |
| Racer §29: mostly remote warm peer | 26.79 s | 2.122907 GiB/s | 33.026847 s | **4.36×** |
| December 11 DACS: Blob path, CacheServer unavailable during loading | 16.90 s | 3.365247 GiB/s | 23.425124 s | **6.91×** |

The current stream has **65.14% lower throughput than the Racer Blob-origin observation**, and **85.52% lower throughput than the December 11 DACS observation**.

These are **historical observations, not a controlled product benchmark**. Racer's local/peer cases were warm. Its section 34 origin-fill case ended with resident/publication payload of about **90.06%** of the model, whereas this DACS run populated an entire model-sized cache. Provider implementations, images, cache population, resource contention, and timing differ.

## 9. Why did DACS throughput fall from 3.365 to 0.487 GiB/s?

### 9.1 The additional time is almost entirely in streaming

| Timing | December 11 | December 12 | Increase |
|---|---:|---:|---:|
| Streaming | 16.90 s | 116.75 s | **99.85 s** |
| Full model loading | 23.425124 s | 123.309685 s | **99.884561 s** |
| Full loading minus streaming | 6.525124 s | 6.559685 s | **0.034561 s** |

The final row is a difference between nested timers, not an independently instrumented copy phase. Nevertheless, the near-identical non-streaming remainder shows that compilation, later engine initialization, and the automatic startup benchmark do not explain the streaming-rate gap.

The two DACS startups used the **same GPU node and immutable main/LMCache container image digest**. Main-container specs differed only in the generated Kubernetes ServiceAccount volume name. Model sizes, observed runtime versions, and the mapped DACS library were consistent. There is no observed model-size, GPU, or image-version change explaining the gap.

### 9.2 Both use Blob origin, but only the later run fills the cache

```text
December 11:
  Blob → DACS Blob SDK → RunAI / model loading
  CacheServer unavailable during the weight load; no cache fill observed.

December 12:
  Blob → DACS client → RunAI / model loading
                └→ CacheServer RPC → filesystem / NVMe-backed cache fill
  Cold cache grows from zero to the complete model's aggregate size.
```

This illustrates the observed data paths, not a source-level proof of synchronous upload ordering. The proprietary client was not independently audited for whether each upload blocks the corresponding read, shares bounded buffers, or applies another form of backpressure.

**Blob-dominant source counters do not mean the two runs performed the same amount of work.** The later run also sent an entire model's worth of payload to the cache service.

### 9.3 Measured cache upload service rate is close to the observed throughput

The follow-up read-only inspection of the CacheServer metrics endpoint reported:

| Service metric | Observed value |
|---|---:|
| Worker pool | **8 threads**; configuration and startup log agree |
| CPU limit | **1 CPU**; `cpu.max=100000 100000` |
| Memory limit | **2 GiB** |
| Successful uploads | **7,300** |
| Uploaded payload | **61,066,575,656 bytes = 56.872680 GiB** |
| Successful upload latency sum | **900,593 ms** |
| Mean successful upload service time | **123.37 ms/request** |
| Successful cache downloads | **236** |
| Downloaded payload | **1.267106 GiB** |
| Mean successful download service time | **91.68 ms/request** |

A simple **eight-concurrent-request capacity estimate** gives:

```text
Mean upload service time = 900,593 ms / 7,300 = 123.3689 ms

Estimated upload throughput at 8 concurrent requests
  = 8 × 56.872680463 GiB / 900.593 s
  = 0.505202 GiB/s

Observed model streaming throughput = 0.487132 GiB/s
```

This close match **supports the cache-fill service as a limiting stage**. It is not a formal queueing measurement or proof that all workers were continuously occupied. Request latencies overlap: their 900.593-second sum is **not** 900 seconds of wall-clock startup delay. The metrics are server-lifetime totals, with no immediately pre-load metric baseline; their full-model upload size and download count align with the independently observed fill and client counters.

The server also reported zero upload `NetworkError`/`InternalError` counters and zero listen overflow/drop counters. It reported 7,828 download `InvalidTransition` statuses, but their protocol meaning was not independently source-verified; they must not be labeled as 7,828 network failures, retries, or the proven root cause.

### 9.4 Resource-pressure evidence strengthens the fill-path hypothesis

Fresh container and process counters showed:

| Counter | Value | What it establishes |
|---|---:|---|
| CPU usage | 132.07 CPU-seconds | Cumulative CPU work, not a loading-window average. |
| System CPU | 126.15 CPU-seconds, **95.51%** of total | Most recorded CPU work was kernel-side. |
| CPU throttled periods | **1,163** | The CPU quota has throttled this container. |
| Accumulated throttled time | **609.90 s** | Aggregate cgroup accounting, **not extra wall-clock model-load time**. |
| `memory.events: max` | **851,203** | Memory-limit pressure events; not a count of OOM kills. |
| `oom` / `oom_kill` | **0 / 0** | No recorded OOM or OOM kill. |
| NVMe device-accounted writes | **56.90 GiB** | Actual backing-device write accounting, beyond directory-size growth. |
| NVMe device-accounted reads | **0.568 GiB** | Physical reads were small compared with logical model bytes. |

These counters accumulate over the server/container lifetime, not just the 116.75-second load. They demonstrate that quota/memory pressure occurred but do not precisely attribute its duration to this startup. They also do not establish disk saturation, write latency, or durable fsync completion.

The server's upload log explicitly reported **Ethernet zero-copy disabled** and **upload fsync disabled**. Additional network, copy, filesystem/page-cache, and writeback work is plausible; a claim that per-chunk fsync caused the slowdown is not supported.

Client serviced-byte progress advanced by roughly **4.3–5.2 GiB per 10-second interval**, consistent with a persistently limited streaming pipeline rather than a single long pause visible in the sampled counters.

### 9.5 Supported conclusion versus unresolved causality

**Strongest supported explanation:** the benchmark path changed from Blob reads with no available cache service to Blob reads plus full cold-cache fill. The tightly provisioned cache service's measured request-processing capacity is close to the observed throughput, and its resource counters show CPU throttling and memory-limit pressure. Cache-fill processing/backpressure is therefore the leading bottleneck hypothesis.

**Not established by these observations:**

- That Azure Blob itself slowed to 0.487 GiB/s.
- That the NVMe device has a physical bandwidth ceiling of approximately 0.5 GiB/s.
- That the 1-CPU limit alone explains the entire 6.91× elapsed-time change.
- The separate latency contributions of client waiting, server queueing, CPU copies, memory reclaim, networking, and disk writeback.
- The speed or hit rate of a future warm-cache load.

## 10. Startup boundaries and a controlled next test

For this December 12 startup:

- **Streaming:** 116.75 s, included in model loading.
- **Full model loading:** 123.309685 s.
- **Engine initialization:** 86.79 s, including 34.67 s compilation.
- **Model loading + engine initialization:** 210.099685 s; do not add streaming/compilation again.
- **Existing automatic startup benchmark phase:** approximately 71 s; not triggered by this inspection.
- **Main container start → Ready:** 332 s.
- **Pod creation → Ready:** 343 s.

To isolate the throughput gap, a separately authorized test should hold the model, image, GPU node, and client settings constant and compare:

1. **Blob baseline with the cache path bypassed.**
2. **Cold-cache fill with the current 1-CPU / 2-GiB server.**
3. **Cold-cache fill with increased CPU/memory**, changing one variable at a time.
4. **Warm same-node cache loading**, after verifying the cache can serve the model.

Collect loading-window deltas for CPU usage/throttling, memory pressure, server request latency, client read/upload stages, NIC traffic, and disk throughput/latency. Repeat measurements rather than treating repeated inspections of one startup as repetitions.

**No such intervention was performed for this report.** All follow-up work was read-only: existing logs/objects, process/runtime and file metadata, shard HEAD requests, cgroup/device counters, and the local CacheServer metrics endpoint. No workload restart, cache clear/prewarm, model-payload download, inference request, new benchmark, resource-limit change, or other cluster mutation was initiated.

**Overall takeaway:** December 11 demonstrated **3.365 GiB/s Blob-origin streaming without cache service participation**. December 12 observed **0.487 GiB/s Blob-dominant streaming while filling a same-node NVMe-backed cache**. The added, resource-constrained cache-fill path is the best-supported explanation for the gap, but controlled profiling is still required to quantify the precise bottleneck.
