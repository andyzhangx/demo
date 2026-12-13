# DACS + RunAI Streamer: Qwen3 30B cold-fill versus warm NVMe-cache throughput

**Observed startups:** 2026-12-12 (UTC), at 07:48:49, 08:56:47, and 09:43:57. **Latest read-only recheck:** 11:28 UTC on 2026-12-12.

This report includes only DACS startup observations in which the CacheServer was available. The earlier cache-unavailable observation and comparisons derived from it have been removed. Repeated inspections of one Pod instance are not counted as independent benchmark repetitions.

## 1. Results at a glance

| DACS startup | Actual weight path | Streaming | **Logical throughput** | Full model loading |
|---|---|---:|---:|---:|
| **07:48:49 — cold cache** | Blob-dominant reads **plus full-model fill** into a same-node NVMe-backed CacheServer | **116.75 s** | **0.487132 GiB/s** | **123.309685 s** |
| **08:56:47 — warm cache A** | **All recorded reads from the same-node NVMe-backed CacheServer; no Blob payload reads recorded** | **87.89 s** | **0.647089 GiB/s** | **94.425638 s** |
| **09:43:57 — warm cache B (current)** | **All recorded reads from the same-node NVMe-backed CacheServer; no Blob payload reads recorded** | **89.62 s** | **0.634598 GiB/s** | **95.914332 s** |

All three startups read the same **61,066,575,656 bytes = 56.872680463 GiB**, comprising 16 safetensors shards for `Qwen/Qwen3-Coder-30B-A3B-Instruct`.

**Warm A took 24.72% less streaming time and achieved 32.84% higher throughput than cold fill. Warm B took 1.97% longer than warm A**, remaining in the same performance range. None of these startups used a cross-node cache peer. Both warm runs still have substantial cache-service overhead; the evidence below supports the constrained cache read path as a bottleneck candidate, not a physical NVMe bandwidth ceiling.

The inspections requested at **09:56 and 11:28** examined **the same warm B Pod and startup**, not two independent benchmark repetitions. The 11:28 recheck verified unchanged identities, zero restarts, and identical server upload/download payload counters.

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

All three Pods ran on the same GPU node with the same immutable main-container image digest. The 11:28 inspection reverified **vLLM 0.34.0**, **RunAI Streamer core/azure 0.17.1**, and **PyTorch 2.14.0+cu130**. Main-container specs differed only in the generated Kubernetes ServiceAccount volume name. Unset OpenMP variables do not establish the actual thread count.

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

## 4. Warm cache A (08:56:47): all weight reads served by same-node cache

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

### 4.4 Warm cache B (09:43:57): latest startup and 11:28 recheck

A second warm-cache Pod was created at **09:43:57 UTC**, its main container started at **09:44:09**, and it became Ready at **09:49:10**. It had a different UID from warm A. The inspections requested at 09:56 and 11:28 confirmed the **same warm B UID/container identities and zero restarts**, with the same continuously running CacheServer.

```text
09:46:23.703508534Z [RunAI Streamer]
  Overall time to stream 56.9 GiB of all files to cpu: 89.62s, 649.8 MiB/s

09:46:23.706288037Z (EngineCore pid=203), final counters:
  ReadChunk: ChunkSize=8388608 Total=7538
    PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
  ReadFile requested: TotalReads=7538 TotalBytes=61066575656
  ReadFile serviced:  TotalReads=7538 TotalBytes=61066575656
  GetProperties: Total=7538 CacheHit=7538 CacheMiss=0

09:46:25.421930286Z
  Model loading took 56.93 GiB memory and 95.914332 seconds
```

Fresh HEAD-only metadata again matched the final model-read byte totals:

```text
Warm B streaming throughput = 61,066,575,656 / 2^30 / 89.62
                            = 0.634598 GiB/s = 649.83 MiB/s
```

**All 7,538 recorded reads came from the same-node CacheServer, with zero recorded Blob payload reads.** CacheSize was already the complete **61,066,575,656 bytes at 09:43:50**, before this Pod was created, and remained unchanged through the load. The real mount remained `/dev/nvme0n1[/ssd0]`, ext4; discovery/EndpointSlices still identified only the colocated CacheServer, not a cross-node peer.

The **11:28 recheck** found these server payload counters unchanged from the 09:56-request inspection:

| Server counter | At both inspections |
|---|---:|
| Successful download count | **15,344** |
| Download payload bytes | **123,698,023,728** |
| Successful upload count | **7,300** |
| Upload payload bytes | **61,066,575,656** |

This supports that no additional cache upload/download payload was served between those snapshots. It is not a new throughput measurement. Fresh file metadata again showed **7,284 payload files / 61,066,575,656 bytes**. The separate `snapshot/current.snapshot` metadata file is excluded from payload-size accounting.

For context, the previously captured **warm A post-load snapshot → warm B post-load snapshot** interval of the same CacheServer showed:

| Interval metric | Change |
|---|---:|
| Download count | **+7,554** |
| Download payload | **+61,168,739,416 bytes** |
| Upload count / payload | **0 / 0** |
| NVMe physical reads | **+55.492371 GiB** |
| CPU usage | **+90.119042 CPU-seconds** |
| System share of added CPU time | **99.373%** |
| CPU throttled periods | **+895** |

These values support another substantial NVMe-backed cache read, with no model refill, and repeat the evidence of CPU/kernel pressure. The cache configuration remained **1 CPU / 2 GiB / 8 workers**. The approximately 90 CPU-seconds are close to the 89.62-second stream, supporting a CPU-constrained read-service hypothesis; the interval is broader than the exact load window, so this is not an isolated causal measurement. Server counts again contain 16 more downloads than the model's 7,538; those extra requests are not independently attributed.

The client `ZeroCopy=7032` count overlaps its cache-read count. The inspected server configuration was **`CACHESERVER_USE_ZEROCOPY=0`**. Neither the client count nor the same-node placement establishes server zero-copy, RDMA, or GPU Direct.

Warm B streamed **1.97% longer than warm A**. The two warm startups are in the same performance range; the 11:28 reinspection adds verification, not a third warm test. The observed rate must not be presented as a raw NVMe bandwidth limit.

## 5. Throughput comparison with Racer

The latest reference fetched at the 11:28 recheck was `master` at **`b29611e126565e4e4d01ebda2a11fa4302964527`**. The [Racer report](https://github.com/andyzhangx/demo/blob/b29611e126565e4e4d01ebda2a11fa4302964527/llm/distributed-cache/racer-test-result.md) was unchanged from the previous inspection; values below are sections 31, 29, and 34 respectively.

All rates use the same **56.872680463 GiB** complete-file denominator.

| Scenario | Streaming | **Throughput** | Full model loading | Current warm B elapsed / reference |
|---|---:|---:|---:|---:|
| **DACS warm B (current): same-node NVMe-backed cache** | **89.62 s** | **0.634598 GiB/s** | **95.914332 s** | — |
| DACS warm A: same-node NVMe-backed cache | 87.89 s | 0.647089 GiB/s | 94.425638 s | **1.020×** |
| DACS cold: Blob-dominant + full cache fill | 116.75 s | 0.487132 GiB/s | 123.309685 s | **0.768×** |
| Racer §31: local warm NVMe + memory | 18.78 s | 3.028364 GiB/s | 25.076916 s | **4.77×** |
| Racer §29: mostly remote warm peer | 26.79 s | 2.122907 GiB/s | 33.026847 s | **3.35×** |
| Racer §34: Blob origin-fill dominant | 40.70 s | 1.397363 GiB/s | 47.805247 s | **2.20×** |

These are **historical observations, not a controlled product benchmark**. Racer's local-warm case includes memory hits, so it is not equivalent to every byte being read from NVMe. Its origin-fill case ended with resident/publication payload of about 90.06% of the model, whereas the DACS cold case filled an entire model-sized cache. Provider implementations, images, resource limits, contention, and timing differ.

## 6. Why is warm-cache throughput still limited?

The detailed counter differences in sections 6.2–6.3 describe **warm A**, not a new measurement of warm B. Warm B's separately captured deltas are in section 4.4 above.

### 6.1 Neither warm run requires a new full-model upload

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

| Phase | Cold startup | Warm A | Warm B (current) |
|---|---:|---:|---:|
| Weight streaming | 116.75 s | 87.89 s | 89.62 s |
| Complete model loading | 123.309685 s | 94.425638 s | 95.914332 s |
| Subsequent engine initialization | 86.79 s | 85.57 s | 85.25 s |
| Model loading + engine initialization | 210.099685 s | 179.995638 s | 181.164332 s |
| Existing automatic benchmark phase | Approximately 71 s | Approximately 70.7 s | Approximately 70.9 s |
| Main container start → Ready | 332 s | 301 s | 301 s |
| Pod creation → Ready | 343 s | 312 s | 313 s |

Streaming is included in complete model loading; compilation is included in engine initialization. Do not add those nested timers twice. The existing automatic benchmark was workload startup behavior, not triggered by the inspection.

## 8. Evidence and read-only scope

The inspections used existing Kubernetes objects/logs, runtime/process settings, mount and file metadata, HEAD-only shard metadata, the CacheServer metrics endpoint, and cgroup/device counters. Pod and CacheServer identities were checked before and after collection.

No workload restart, new inference/benchmark, cache clear/prewarm, model-payload download, resource-limit change, or other cluster mutation was initiated. Runtime provider/source counters were inspected; the proprietary DACS implementation was not independently source-audited.

**Bottom line:** with CacheServer available, cold Blob-origin loading plus cache fill achieved **0.487 GiB/s**. Two distinct **100%-recorded-cache-hit**, same-node NVMe-backed startups achieved **0.647 GiB/s (warm A)** and **0.635 GiB/s (warm B, current)**. Both avoided Blob payload reads and model-sized refill, but the constrained cache read service still appears to limit throughput. Physical NVMe reads are corroborated; the precise bottleneck requires controlled profiling. The 11:28 recheck confirmed warm B's existing results, not another benchmark execution.

Related documentation: [DACS setup](./dacs.md), [earlier DACS report](./dacs-test-result.md), [Racer results](./racer-test-result.md), and [A100/H100 memory analysis](./qwen3-coder-30b-a3b-a100-h100-memory-analysis.md).


## 9. Follow-up: CacheServer CPU scaling (2026-12-12)

Updated on **2026-12-13** with the **16/16 and 32/32 CPU-limit / worker** trials.

The table below adds the subsequently authorized CPU/worker-scaling experiments. Sections 1–8 above retain the historical inspection results and their read-only scope; that scope does not apply to these later experiments, which changed the CacheServer CPU limit (and workers for the 16/16 and 32/32 trials) and rolled the model workload to measure a fresh startup.

All rows use the same **56.872680463 GiB** model. CPU values are CacheServer **limits**, not reserved cores; the CPU request remained **250m**. CacheServer memory remained **2 GiB**, with the same image and GPU node, and persisted same-node NVMe-backed cache payload. The first three rows used **8 workers**; the subsequent trials used **16** and **32 workers**, respectively.

| CacheServer CPU limit / workers | Weight streaming | Streaming throughput | Complete model loading | Container start → Ready |
|---|---:|---:|---:|---:|
| 1 / 8 (warm B) | 89.62 s | 0.635 GiB/s | 95.91 s | 301 s |
| 4 / 8 | 26.79 s | 2.123 GiB/s | 33.49 s | 231 s |
| 8 / 8 | 22.82 s | 2.492 GiB/s | 29.24 s | 231 s |
| 16 / 16 | 21.08 s | 2.698 GiB/s | 27.49 s | 231 s |
| **32 / 32 (24-vCPU node)** | **20.77 s** | **2.738 GiB/s** | **27.30 s** | **231 s** |

**8 versus 4 CPU (both 8 workers):** streaming throughput improved **17.4%**, streaming time fell by **3.97 seconds (14.8%)**, and complete model loading fell by **4.25 seconds**.

**16 CPU / 16 workers versus 8 CPU / 8 workers:** streaming throughput improved **8.25%**, streaming time fell by **1.74 seconds (7.62%)**, and complete model loading fell by **1.75 seconds**. Container-to-Ready time stayed at **231 seconds** across the 4/8, 8/8, 16/16, and 32/32 observations; engine initialization and the workload's existing automatic startup benchmark still contributed substantially to startup time.

**32 CPU / 32 workers versus 16 CPU / 16 workers:** observed streaming throughput increased by **1.49%**, streaming time fell by **0.31 seconds**, and complete model loading fell by **0.19 seconds**. A difference this small in single trials does not establish a stable performance benefit.

**Node-capacity limitation:** the node has **24 vCPU capacity / 23.66 allocatable CPU**. The 32-CPU limit was admitted and the effective quota and 32-worker thread pool were verified, but this is **not a test on a 32-core node**. CPU requests, node SKU, and scheduling were unchanged; no new resources were created. The configured limit does not provide 32 available cores, and the capacity limitation alone does not prove node CPU saturation.

In the 8/8, 16/16, and 32/32 runs, all **7,538** recorded model reads were `RemoteCache`, with **0** `RemoteClient` reads. Each measured server interval had **no new uploads** and **no CPU throttling**. Thus, the later gains must not be described as removing a CPU-quota bottleneck present at 8/8 or 16/16. Physical NVMe reads were corroborated; these are same-node cache results, not cross-node peer throughput or raw NVMe bandwidth measurements.

For each of the 16/16 and 32/32 trials, the Cache CR's `cpuLimit` and `serverThreads` fields were changed, and the effective CPU quota and running thread pool were verified. The persisted cache retained **7,284 files / 61,066,575,656 bytes**. Only one model rolling restart was initiated per trial, with no cache clear/prewarm or additional manual inference/benchmark. The 32/32 measurement recorded **no OOM events**.

These are single-run comparisons, not randomized repeated trials. CacheServer restarts retained model payload but did not guarantee identical page-cache state: measured backing-device reads were approximately **55.08 GiB at 4/8**, **53.14 GiB at 8/8**, **49.24 GiB at 16/16**, and **49.32 GiB at 32/32**. Similar physical-read volumes in the latest two trials do not establish identical page-cache state. The 16/16 and 32/32 trials changed CPU and workers simultaneously, so they cannot isolate either parameter's contribution. The gains cannot be precisely attributed to CPU quota alone, and the remaining bottleneck was not isolated by profiling.

**Practical takeaway:** 32 CPU / 32 workers provided the fastest single observed weight load, but saved only **0.31 seconds** over 16/16, with no observed improvement in overall Ready time. Performance has effectively plateaued in these observations; the 1.49% difference is not evidence of a robust scaling benefit. A 4-CPU / 8-worker configuration remains a reasonable balance if overall startup time and resource headroom matter more than the final few seconds of weight loading. **The latest experiment ended with the 32-CPU limit and 32 workers retained**, not rolled back; both the model and CacheServer were Ready with zero container restarts.
