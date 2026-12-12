# DACS + RunAI Streamer: Qwen3 30B cold-fill versus warm NVMe-cache throughput

**Observed startups:** 2026-12-12 (UTC). **Report updated:** 2026-12-12.

This report includes only DACS startup observations in which the CacheServer was available. The earlier cache-unavailable observation and comparisons derived from it have been removed. Repeated inspections of one Pod instance are not counted as independent benchmark repetitions.

## 1. Results at a glance

| DACS startup | Actual weight path | Streaming | **Logical throughput** | Full model loading |
|---|---|---:|---:|---:|
| **07:48:49 — cold cache** | Blob-dominant reads **plus full-model fill** into a same-node NVMe-backed CacheServer | **116.75 s** | **0.487132 GiB/s** | **123.309685 s** |
| **08:56:47 — warm cache** | **All recorded reads from the same-node NVMe-backed CacheServer; no Blob payload reads recorded** | **87.89 s** | **0.647089 GiB/s** | **94.425638 s** |

Both startups read the same **61,066,575,656 bytes = 56.872680463 GiB**, comprising 16 safetensors shards for `Qwen/Qwen3-Coder-30B-A3B-Instruct`.

**Warm-cache streaming took 24.72% less time and achieved 32.84% higher throughput than cold fill.** Neither startup used a cross-node cache peer. The warm run still has substantial cache-service overhead; the resource and latency evidence below supports the constrained cache read path as a bottleneck candidate, not a physical NVMe bandwidth ceiling.

## 2. Environment and measurement scope

| Setting | Observed configuration |
|---|---|
| Model | `Qwen/Qwen3-Coder-30B-A3B-Instruct` |
| GPU / VM | 1 × NVIDIA A100 80GB PCIe; `Standard_NC24ads_A100_v4` |
| Model dtype / tensor parallelism | bfloat16 / TP=1 |
| vLLM / PyTorch | 0.34.0 / 2.14.0+cu130 |
| RunAI core / Azure extension | 0.17.1 / 0.17.1 |
| DACS client image | `mcr.microsoft.com/dacs/runai-dacs-client:v0.1.0` |
| Load format / DACS chunk size | `runai_streamer` / 8 MiB |
| GPU memory utilization / effective max sequence length | 0.92 / 4096 |
| Model container resources | One GPU; no explicit CPU or memory limit |
| CacheServer topology | One replica, colocated with the model on the same GPU node |
| CacheServer resources | **1 CPU limit / 2 GiB memory limit / 8 worker threads** |
| Cache capacity / backing | 100 GiB / real NVMe-backed hostPath |
| `OMP_NUM_THREADS` / `OMP_WAIT_POLICY` | Unset in the inspected main and EngineCore processes |

The two Pods ran on the same GPU node with the same immutable main-container image digest. Main-container specs differed only in the generated Kubernetes ServiceAccount volume name. Unset OpenMP variables do not establish the actual thread count.

Read-only mount inspection verified:

```text
/var/lib/ssd/cacheserver → /dev/nvme0n1[/ssd0] → ext4
```

LMCache is a separate inference **KV-cache** component, not this safetensors weight cache.

The denominator is the sum of HEAD `Content-Length` values for all 16 shards, independently matched by the final EngineCore requested/serviced byte counters. The log's `56.93 GiB memory` is model memory usage, not file size.

```text
Cold logical throughput = 61,066,575,656 / 2^30 / 116.75
                        = 0.487132 GiB/s = 498.82 MiB/s

Warm logical throughput = 61,066,575,656 / 2^30 / 87.89
                        = 0.647089 GiB/s = 662.62 MiB/s

Warm full-model-loading effective rate
                        = 56.872680463 / 94.425638
                        = 0.602301 GiB/s
```

These are application-level logical throughput figures, not measured NIC bandwidth, raw NVMe bandwidth, Azure Storage limits, or token-generation throughput.

## 3. Cold-cache startup: Blob origin plus complete cache fill

The first Pod was created at **07:48:49 UTC**, its main container started at **07:49:00**, and it became Ready at **07:54:32**. Inspections requested at 08:01 and 08:39 verified the same instance and zero restarts; they were not separate test executions.

### 3.1 Timing and actual read sources

```text
07:51:42.986Z [RunAI Streamer]
  Overall time to stream 56.9 GiB of all files to cpu: 116.75s, 498.8 MiB/s

07:51:43.159Z (EngineCore pid=204), final counters:
  ReadChunk: ChunkSize=8388608 Total=7538
    PrefetchCache=0 RemoteCache=236 RemoteClient=7302 ZeroCopy=0 SubChunk=361
  ReadFile requested: TotalReads=7538 TotalBytes=61066575656
  ReadFile serviced:  TotalReads=7538 TotalBytes=61066575656
  GetProperties: Total=7538 CacheHit=7522 CacheMiss=16

07:51:44.946Z
  Model loading took 56.93 GiB memory and 123.309685 seconds
```

Provider initialization explicitly selected **`SdkBlobClient (azure-sdk-for-cpp)`**, establishing that `RemoteClient` was the Blob provider in this runtime.

- **7,302 / 7,538 = 96.87%** of source requests used Blob; **236 / 7,538 = 3.13%** used CacheServer.
- These are **request-count shares, not exact byte shares**.
- Discovery, EndpointSlice targets, and Pod node identities establish that the cache hits were **same-node RPC reads**, not cross-node peer reads.
- `GetProperties CacheHit` describes metadata reuse, not weight-payload hits.
- `SubChunk` is an overlapping classification, not an additional source count.

### 3.2 Cache population occurred during loading

| UTC time | CacheSize | Interpretation |
|---|---:|---|
| **07:48:50** | **0 bytes** | Cache was cold before weight loading. |
| 07:49:50 | 2.109375 GiB | Fill underway. |
| 07:50:50 | 31.804073 GiB | Fill continued during streaming. |
| 07:51:50 | **56.872680 GiB** | Aggregate size equals the model. |

The server recorded **7,300 successful uploads / 61,066,575,656 payload bytes**, confirming complete model-sized cache-fill traffic. File metadata later showed **7,284 payload files totaling the same bytes**. Aggregate size does not independently verify every chunk mapping, file contents, or fsync durability.

```text
Cold load:
  Azure Blob → DACS client → RunAI / model loading
                    └→ same-node CacheServer → NVMe-backed cache fill
```

This diagram illustrates observed traffic, not a source-level proof of synchronous upload ordering or the client's exact backpressure mechanism.

The post-cold-load server upload latency sum was **900,593 ms / 7,300 requests**, or **123.37 ms/request**. A simplified eight-concurrent-request estimate gives **0.505202 GiB/s**, close to the observed **0.487132 GiB/s**. This supports a constrained fill-service hypothesis, but overlapping request times are not wall-clock time and the server counters were cumulative rather than captured immediately before that load.

The post-cold-load cgroup snapshot also showed CPU throttling and memory-limit pressure (`memory.events max`), with no OOM kills. These do not isolate the respective contributions of CPU copies, memory reclaim, networking, and disk writeback.

## 4. Warm-cache startup: all weight reads served by same-node cache

A **new Pod instance** was created at **08:56:47 UTC**, its main container started at **08:56:58**, and it became Ready at **09:01:59**. Its identity and zero restarts were verified before and after the 09:37 inspection. It is not the earlier cold-load instance despite having the same Pod name.

### 4.1 Direct timing and source evidence

```text
08:59:12.103Z [RunAI Streamer]
  Overall time to stream 56.9 GiB of all files to cpu: 87.89s, 662.6 MiB/s

08:59:12.113Z (EngineCore pid=203), final counters:
  ReadChunk: ChunkSize=8388608 Total=7538
    PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
  ReadFile requested: TotalReads=7538 TotalBytes=61066575656
  ReadFile serviced:  TotalReads=7538 TotalBytes=61066575656
  GetProperties: Total=7538 CacheHit=7522 CacheMiss=16

08:59:13.798Z
  Model loading took 56.93 GiB memory and 94.425638 seconds
```

**All 7,538 recorded weight-read requests used CacheServer; none used the Blob provider.** Blob-provider initialization in the logs does not contradict this: constructing a provider does not mean it served payload. The inspection's HEAD-only metadata requests are also not model-payload downloads.

`ZeroCopy=7032` overlaps the cache-read count; it is not another 7,032 requests to add to `Total`. It does not by itself prove cross-node RDMA, GPU Direct, or the absence of CPU/kernel overhead.

### 4.2 Warm before loading, not another fill

At **08:55:50 and 08:56:50**, before the client discovered the cache at approximately **08:57:44**, CacheSize was already **61,066,575,656 bytes**. It remained unchanged through the load. The CacheServer was the same continuously running instance used for the earlier cold load.

The later inspection still found **7,284 payload files totaling the complete model size**. Discovery found only the same-node CacheServer; there was no cross-node peer target.

```text
Warm load:
  NVMe-backed cache / OS page cache
    → same-node CacheServer RPC → DACS client → RunAI / model loading

  No recorded Blob payload reads; no new cache upload payload.
```

### 4.3 Physical NVMe reads corroborate the cached path

The earlier follow-up retained cgroup/device counters and server metrics, allowing a comparison against the warm-load inspection of the **same CacheServer instance**:

| Counter | Earlier snapshot | After warm load | Interval change |
|---|---:|---:|---:|
| Successful uploads | 7,300 | 7,300 | **0** |
| Upload payload bytes | 61,066,575,656 | 61,066,575,656 | **0** |
| Successful downloads | 236 | 7,790 | **7,554** |
| Download payload bytes | 1,360,544,896 | 62,529,284,312 | **61,168,739,416 ≈ 56.967828 GiB** |
| NVMe device read bytes | 610,254,848 | 61,181,489,152 | **60,571,234,304 ≈ 56.411358 GiB** |
| NVMe device write bytes | 61,095,071,744 | 61,111,652,352 | **16,580,608 ≈ 15.81 MiB** |

This is strong corroboration of **substantial physical NVMe reads**, not an entirely memory-only warm load. There was **no additional upload payload or model-sized refill**; the small device-write increment must not be reported as zero writes.

The interval spans two inspections, not exact load-start/load-end samples. Server totals include **16 more download requests than the model client's 7,538**, and slightly more payload than the model size. Those extra operations are not independently attributed. Thus the device and server deltas are supporting interval evidence, not exact per-model-request accounting. Some data may still have been served by OS page cache.

## 5. Throughput comparison with Racer

The latest reference fetched for this analysis was `master` at **`d95ce9d2ad84d6c4e6a769d1c609716ebc065923`**. The [Racer report](https://github.com/andyzhangx/demo/blob/d95ce9d2ad84d6c4e6a769d1c609716ebc065923/llm/distributed-cache/racer-test-result.md) values below are sections 31, 29, and 34 respectively.

All rates use the same **56.872680463 GiB** complete-file denominator.

| Scenario | Streaming | **Throughput** | Full model loading | DACS warm elapsed / reference |
|---|---:|---:|---:|---:|
| **DACS warm: same-node NVMe-backed cache** | **87.89 s** | **0.647089 GiB/s** | **94.425638 s** | — |
| DACS cold: Blob-dominant + full cache fill | 116.75 s | 0.487132 GiB/s | 123.309685 s | **0.753×** |
| Racer §31: local warm NVMe + memory | 18.78 s | 3.028364 GiB/s | 25.076916 s | **4.68×** |
| Racer §29: mostly remote warm peer | 26.79 s | 2.122907 GiB/s | 33.026847 s | **3.28×** |
| Racer §34: Blob origin-fill dominant | 40.70 s | 1.397363 GiB/s | 47.805247 s | **2.16×** |

These are **historical observations, not a controlled product benchmark**. Racer's local-warm case includes memory hits, so it is not equivalent to every byte being read from NVMe. Its origin-fill case ended with resident/publication payload of about 90.06% of the model, whereas the DACS cold case filled an entire model-sized cache. Provider implementations, images, resource limits, contention, and timing differ.

## 6. Why is warm-cache throughput still limited?

### 6.1 The current warm run is not bottlenecked by a new full-model upload

Unlike cold loading, **Upload count and payload did not increase**. The earlier fill-path hypothesis cannot simply be reused to explain this warm run. The relevant candidate is now the **same-node cache read/serve path**, including CPU/kernel work, RPC, filesystem/page cache, and disk reads.

### 6.2 Resource deltas support a CPU-constrained cache-service hypothesis

The same-instance resource counter differences were:

| Resource counter | Interval change |
|---|---:|
| CPU usage | **88.863762 CPU-seconds** |
| System CPU | **88.068663 CPU-seconds** |
| User CPU | 0.795099 CPU-seconds |
| Throttled periods | **878** |
| Accumulated throttled time | **289.075956 seconds** |
| `memory.events max` | 833 |
| OOM / OOM kill counts | No increase; both zero |

The cache has a **1-CPU quota**, and the CPU-time increment is close to the **87.89-second** streaming duration, with approximately **99.11%** of that CPU work in kernel mode. Together with throttling, this supports CPU/quota and kernel-side processing as important bottleneck candidates.

However, these are **interval deltas**, not a time-aligned utilization trace. They include activity outside the exact loading window. Accumulated throttled time can reflect concurrent accounting and must not be interpreted as 289 additional seconds of startup delay. Memory `max` events are not OOM kills.

### 6.3 Download service capacity is consistent with observed throughput

The successful-download latency counter changed from **21,637 ms to 719,831 ms** while the download count increased by **7,554**:

```text
Interval download latency sum = 719,831 - 21,637 = 698,194 ms
Mean successful request latency = 698,194 / 7,554 = 92.4271 ms

Eight-concurrent-request capacity estimate
  = 8 × 56.967827879 GiB / 698.194 s
  = 0.652745 GiB/s

Observed weight-streaming throughput = 0.647089 GiB/s
```

The close match is consistent with the eight-worker cache service limiting the pipeline. It does **not** prove constant worker saturation, the exact client scheduling mechanism, or that each disk read took 92.43 ms. Request times overlap and their sum is not wall-clock duration. The extra server operations and broader sampling interval also limit precision.

These interval figures were recalculated from the saved raw counters for publication. In particular, the download mean is **92.43 ms**, and backing-device writes increased slightly rather than being exactly zero.

### 6.4 What remains unproven

The evidence does not establish:

- A physical NVMe bandwidth ceiling of approximately 0.65 GiB/s.
- That the CPU limit alone explains the entire performance gap to Racer.
- Exact latency contributions from queueing, kernel copies, memory pressure, RPC, filesystem work, or device I/O.
- A cross-node peer or Blob bottleneck in this warm run: its client source counters show neither path serving payload.

A controlled follow-up should hold model, image, GPU node, and cache content fixed, repeat the warm load while varying cache CPU/memory limits one at a time, and collect aligned client/server latency, CPU throttling, memory pressure, NIC, and disk metrics. Such tests require separate authorization and were **not performed** for this report.

## 7. Startup boundaries

| Phase | Cold startup | Warm startup |
|---|---:|---:|
| Weight streaming | 116.75 s | 87.89 s |
| Complete model loading | 123.309685 s | 94.425638 s |
| Subsequent engine initialization | 86.79 s | 85.57 s |
| Model loading + engine initialization | 210.099685 s | 179.995638 s |
| Existing automatic benchmark phase | Approximately 71 s | Approximately 70.7 s |
| Main container start → Ready | 332 s | 301 s |
| Pod creation → Ready | 343 s | 312 s |

Streaming is included in complete model loading; compilation is included in engine initialization. Do not add those nested timers twice. The existing automatic benchmark was workload startup behavior, not triggered by the inspection.

## 8. Evidence and read-only scope

The inspections used existing Kubernetes objects/logs, runtime/process settings, mount and file metadata, HEAD-only shard metadata, the CacheServer metrics endpoint, and cgroup/device counters. Pod and CacheServer identities were checked before and after collection.

No workload restart, new inference/benchmark, cache clear/prewarm, model-payload download, resource-limit change, or other cluster mutation was initiated. Runtime provider/source counters were inspected; the proprietary DACS implementation was not independently source-audited.

**Bottom line:** with CacheServer available, cold Blob-origin loading plus cache fill achieved **0.487 GiB/s**; the later **100%-recorded-cache-hit**, same-node NVMe-backed load achieved **0.647 GiB/s**. The warm run avoided Blob payload reads and model-sized refill, but the constrained cache read service still appears to limit throughput. Physical NVMe reads are corroborated; the precise bottleneck requires controlled profiling.

Related documentation: [DACS setup](./dacs.md), [earlier DACS report](./dacs-test-result.md), [Racer results](./racer-test-result.md), and [A100/H100 memory analysis](./qwen3-coder-30b-a3b-a100-h100-memory-analysis.md).
