# Racer model-load observation and DACS hot-cache comparison — 2026-11-30

## Summary

On 2026-11-30, the current KAITO `racer-model-0` instance successfully loaded **Qwen/Qwen3-Coder-30B-A3B-Instruct** through RunAI Model Streamer with the Racer cache provider enabled.

- **Weight streaming to CPU:** 50.06 seconds for 61,066,575,656 bytes (56.872680 GiB), or **1.136 GiB/s** (1.220 GB/s).
- **vLLM model-loading phase:** 57.731292 seconds. This is a broader phase than file streaming.
- **Pod creation to Ready:** 312 seconds, including startup work and the built-in benchmark; not a model-download measurement.
- **Observed pod health:** Ready, zero inference-container restarts at collection time.
- **Cache verification after the load:** 16 small reads, one per weight shard, produced **16 disk hits and zero origin fills**.
- **Important attribution limit:** there was no Racer metrics snapshot immediately before this load. The load is consistent with reuse of an already populated cache, but **a 100% cache-hit ratio for the entire historical load is not proven**.

Compared with the latest same-model DACS warm-cache pair in [dacs-test-result.md](./dacs-test-result.md), the recorded DACS throughput was **1.98× this Racer observation for the host-local case** and **1.60× for the cross-node case**, using normalized bytes/time rather than rounded log rates. This is a historical observational comparison, **not a controlled product benchmark**.

## 1. Scope and environment

This investigation inspected an existing successful startup. It did **not** restart the inference pod, flush caches, reload the full model, run a new inference benchmark, or change cluster configuration. The additional validation consisted of read-only inspection, a Blob listing for file sizes, and 256 bytes of sampled reads through Racer.

| Item | Observation |
|---|---|
| Collection date | 2026-11-30 UTC |
| Inference workload | `default/racer-model-0` |
| Model | `Qwen/Qwen3-Coder-30B-A3B-Instruct` |
| Physical weight files | 16 `.safetensors` shards |
| Exact combined weight size | 61,066,575,656 bytes, confirmed by Blob object listing |
| GPU node SKU | `Standard_NC24ads_A100_v4`, verified from the live node label |
| GPU allocation | One GPU |
| Inference image tag | `andyzhangx/kaito-vllm-racer:0.13.0-racer` |
| Actual inference image digest | `sha256:e2cacd97a9b06bc00f5b57d4f0dcb81881f9ce3b51782de6cbe685329ca1b4a7` |
| LMCache sidecar base | `mcr.microsoft.com/aks/kaito/kaito-base:0.7.1` |
| Racer dataplane | `ghcr.io/azure/racer:v0.27.0` |
| Racer object sidecar | `ghcr.io/azure/racer-object@sha256:5c43d6c4dd2a18998568be84252040f88f6be7b93ec2e55fdf0ddeb8a92663ba` |
| Cache locality | Inference pod and Racer dataplane on the same GPU node |
| Racer backend | Local NVMe raw-device cache; no active RDMA rails reported |

The runtime tag had been reused, so the **actual image digest**, not just the tag, was checked. A fresh tag or immutable digest remains preferable for subsequent deployments.

Do not confuse the 16 physical weight files with tensor counts or the much larger `ReadFile`/`ReadChunk` operation counts in loader diagnostics.

## 2. Timing and effective throughput

### Observed startup timeline

All timestamps below are UTC on 2026-11-30.

| Event | Timestamp or duration |
|---|---|
| Pod created | 03:19:16 |
| vLLM begins model loading | 03:20:34.124 |
| Model initialization | 5.387553 seconds |
| RunAI reports completed streaming | 03:21:29.987; 50.06 seconds |
| vLLM reports completed model loading | 03:21:31.597; 57.731292 seconds |
| Pod Ready | 03:24:28 |

Relevant application log excerpts:

```text
[RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 50.06s, 1.1 GiB/s
Model loading took 56.93 GiB memory and 57.731292 seconds
```

The logged `56.93 GiB memory` is memory consumption during model loading, **not the exact file-byte denominator**.

Using the actual object sizes:

```text
B = 61,066,575,656 bytes
B / 2^30 = 56.8726804629 GiB
T_stream = 50.06 seconds

Effective throughput = B / T_stream
                     = 1.136090 GiB/s
                     = 1,163.356 MiB/s
                     = 1.219868 GB/s
```

This is **application-level streaming throughput into CPU memory**, including the read/processing path. It is not an isolated NVMe benchmark, NIC benchmark, or GPU inference token rate. The startup benchmark observed in the logs was already part of the application lifecycle; its token throughput is not used in the cache comparison.

## 3. Where the Racer cache is stored

The active cache data backend is a **raw local NVMe block device on the GPU node**, not a normal directory containing model files:

```text
Device: /dev/nvme0n1
Stable by-id basename:
  nvme-Microsoft_NVMe_Direct_Disk_415cc461df0700000001

Node block-device selector:
  ^nvme-Microsoft_NVMe_Direct_Disk_[0-9a-fA-F]+$
```

Racer's hardware diagnostics confirmed this device in `claimed_disks`. Startup logs after the prior authorized restart reported:

```text
raw-device storage devices=1 workers=16 segments=894 segment_bytes=1073741824
```

The cache contents are managed by Racer inside that device; there is no ordinary per-model filesystem path to browse. `/var/lib/racer/slabs` was the **previous file-backed fallback location** and should not be mistaken for the active raw-device weight cache. Control/checkpoint metadata may still use separate filesystem paths; that does not change where the active raw cache stores data.

This local cache is disposable node-local storage, not the durable source of truth. Blob Storage remains the model origin. Device names and serials are observations for this node, not portable installation settings or permission to reuse another node's disk.

## 4. Cache versus Blob: evidence and limits

### 4.1 The running model uses the Racer provider

The inference container had the Racer/RunAI cache environment configured, and the live EngineCore process had `libkaito_racer_cache.so` mapped. The configured path is:

```text
RunAI Streamer
  -> KAITO Racer cache provider
  -> pod-local racer-object sidecar
  -> same-node Racer dataplane
  -> memory/NVMe hit, or Azure Blob origin fill on a miss
```

Being configured to use Racer alone does not prove a cache hit: a miss can still fetch from Blob through Racer.

### 4.2 Cumulative dataplane metrics show an already populated cache

The Racer process had been running since 2026-11-29, before this inference startup. The following values were captured **before the additional sample-read test**, but after the full model load:

| Metric | Cumulative value |
|---|---:|
| `racer_requests_total` | 3,253,102 |
| `racer_request_errors_total` | 1 |
| `racer_memory_hits_total` | 1,753,155 |
| `racer_disk_hits_total` | 629,013 |
| `racer_origin_fills_total` | 3,649 |
| `racer_cache_disk_resident_bytes{cache="kaito-model-cache"}` | 61,066,575,656 |
| `racer_delivery_bytes_total` | 10,503,455,673,656 |

The disk-resident byte count equals the total weight-file byte count, consistent with a fully populated model cache. The large delivery and hit counts demonstrate prior cache use.

However, these counters cover **multiple earlier reads and model loads**. They cannot be divided or subtracted without a load-window baseline to produce this particular load's hit ratio. Request, hit, and fill counters also need not represent identical units of work; they are not automatically byte-hit percentages.

### 4.3 Controlled post-load sample: disk hits, no origin fills

After startup, a small diagnostic read requested `Range: bytes=0-15` for each of the 16 actual weight shards through the current pod's Racer endpoint. All requests returned HTTP 206 with 16 bytes.

The immediate before/after metric deltas were:

| Metric | Delta |
|---|---:|
| Requests | +16 |
| Disk hits | +16 |
| Memory hits | +0 |
| Origin fills | +0 |
| Request errors | +0 |
| Delivered bytes | +256 |
| Encryption-success bytes | +0 |

**These sampled reads were served from Racer's disk-cache path without origin fills.** This is a result for those samples, not a retrospective measurement of every byte read during startup. Sampled headers also do not independently verify the content or availability of every range in every file.

### 4.4 What can and cannot be concluded

- **Confirmed:** the running workload uses the Racer provider; NVMe is active; current sampled weight reads hit the disk cache without Blob fills.
- **Supported inference:** this startup likely reused an already populated cache.
- **Not established:** the exact cache-hit byte fraction, memory-versus-disk split, or absence of all origin fills during the 50.06-second full-load interval.
- **Separate control operations:** model listing and some metadata/configuration access can still use Azure SDK/Blob even when weight-content reads hit cache. The listing used to measure file sizes in this investigation is not evidence of weight-download fallback.

## 5. Comparison with DACS hot-cache results for the same model

### 5.1 Source and comparison method

Reference: [DACS test result](./dacs-test-result.md), as recorded at repository commit [`e47a4b1911dda1a43113d2967fbc5794553a0ccb`](https://github.com/andyzhangx/demo/blob/e47a4b1911dda1a43113d2967fbc5794553a0ccb/llm/distributed-cache/dacs-test-result.md).

Only **Qwen/Qwen3-Coder-30B-A3B-Instruct** warm-cache observations are used below. Phi-4, cold/partial-cold runs, prewarm durations, and the separate `Standard_NC48ads_A100_v4` observation are not substituted for this model's warm-load result.

Throughput is normalized using the same reported weight size:

```text
normalized GiB/s = 61,066,575,656 / 2^30 / RunAI stream seconds
DACS/Racer throughput ratio = 50.06 / DACS stream seconds
```

This avoids calculating ratios from rounded labels such as `1.1` or `2.3 GiB/s`. The reference's `ReadFile` byte totals confirm the same 61,066,575,656-byte model in the detailed host-local and latest warm-pair records. Same name and size do not independently establish identical file hashes across all historical runs.

### 5.2 Latest DACS warm pair, plus explicitly same-SKU references

| Observation | Date | Locality / attribution | RunAI stream time | Normalized GiB/s | Throughput / Racer |
|---|---|---|---:|---:|---:|
| **Racer `racer-model-0`** | 2026-11-30 | Same-node NVMe; full-load warm attribution incomplete | **50.06 s** | **1.136** | **1.00×** |
| DACS `zcbc2-0` | 2026-09-12 | **Host-local warm**, `RemoteClient=0` | 25.26 s | 2.251 | **1.98×** |
| DACS `9gvk7-0` | 2026-09-12 | **Cross-node warm**, `RemoteClient=0` | 31.21 s | 1.822 | **1.60×** |
| DACS `lskhj-0` | 2026-08-09 | Warm cache; source explicitly states `Standard_NC24ads_A100_v4` | 25.92 s | 2.194 | **1.93×** |
| DACS `q8tp4-0` | 2026-08-09 | Warm cache; source explicitly states `Standard_NC24ads_A100_v4` | 26.45 s | 2.150 | **1.89×** |

The September section explicitly establishes locality, but does not independently restate each node's VM SKU. Do not silently treat the latest pair as a verified same-SKU controlled comparison. The August 9 section does explicitly state the SKU, and records `RemoteCache=19787`, `RemoteClient=0` for both warm loads.

The latest pair's data-path evidence is stronger than configuration alone:

```text
DACS zcbc2-0:
  Total=38333 PrefetchCache=170 RemoteCache=38163 RemoteClient=0
  TotalBytes=61066575656
  RunAI stream: 25.26s, 2.3 GiB/s

DACS 9gvk7-0:
  Total=38333 PrefetchCache=132 RemoteCache=38201 RemoteClient=0
  TotalBytes=61066575656
  RunAI stream: 31.21s, 1.8 GiB/s
```

In DACS terminology, `RemoteCache` identifies the cache-server path; it does **not by itself mean the cache server is on a different node**. Placement distinguishes host-local from cross-node access. `RemoteClient=0` is weight-data-path evidence, not proof that every control-plane/metadata operation avoided Blob.

Relative to the latest pair, Racer's observed throughput is **49.5% lower than host-local DACS** and **37.7% lower than cross-node DACS**. Those are throughput differences, not percentages of extra elapsed time.

### 5.3 Historical spread: avoid presenting one result as a product ceiling

Other proven same-model warm observations in the same DACS document span a wider range:

| DACS observation | Date | Locality | Stream time | Normalized GiB/s | Throughput / Racer |
|---|---|---|---:|---:|---:|
| `8jdxx-0`, warm reboot | 2026-07-31 | Host-local | 16.11 s | 3.530 | 3.11× |
| `nw6lw-0` | 2026-08-04 | Cross-node | 45.19 s | 1.259 | 1.11× |
| `cx64z-0` | 2026-08-04 | Cross-node | 46.39 s | 1.226 | 1.08× |

All three records report weight-data `RemoteClient=0`. These are selected context points, not an exhaustive list of trials or a statistical distribution. Historical DACS warm observations vary substantially, so neither its best nor its slowest record should be treated as a universal performance figure.

### 5.4 What the comparison does not control

- Measurements were taken on different dates and not as a simultaneous A/B test.
- Racer's current SKU is verified; only explicitly documented DACS SKU assertions are used.
- Runtime/base-image digest, vLLM/Streamer version, concurrency, chunking, CPU placement, cache capacity and backing tier were not held constant across all records.
- A DACS warm-cache hit is not necessarily a direct physical SSD read; its storage/cache tier may differ from Racer's explicitly sampled raw-device disk-hit path.
- Same-node and cross-node paths have different constraints.
- Racer has no whole-load before/after counter delta for this observation, unlike the DACS client summaries attached to those specific historical loads.

Therefore, the observed gap is real in the recorded numbers, but **its cause has not been isolated**. It does not establish a fundamental Racer limit or justify attributing the gap to Azure network bandwidth, NVMe speed, RDMA, encryption, or provider overhead without further measurement.

## 6. Network bandwidth context

Microsoft's [NC_A100_v4 specification](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/nca100v4-series#network), checked on 2026-11-30, lists `Standard_NC24ads_A100_v4` with up to **20,000 Mbps** and **2 NICs**:

```text
20 Gbps = 2.5 GB/s = approximately 2.328 GiB/s
```

This is an expected maximum aggregated **per-VM** bandwidth across NICs, not 20 Gbps per NIC and not a guaranteed application throughput. The separate remote-managed-disk throughput specification is not the local NVMe bandwidth specification.

A same-node cache hit does not fetch the weight content from Blob over the external network. Consequently, the 1.136 GiB/s application-level Racer observation cannot be interpreted as a NIC utilization measurement. Likewise, historical same-host DACS streaming above 2.328 GiB/s does not, by itself, contradict the external-network specification.

## 7. Follow-up needed for a controlled result

No following experiment was run as part of this report. To establish a rigorous full-load comparison:

1. Fix the model revision/file hashes, exact runtime digests, loader settings, GPU SKU and client concurrency.
2. Prepare an explicitly warm cache for each implementation, without destructive disk operations or silently substituting a cold run.
3. Snapshot per-cache/per-client counters immediately before and after one isolated full load; retain the counters and timestamps alongside the application logs.
4. Record memory hits, disk hits and origin activity separately. Verify counter semantics before deriving a byte-hit ratio.
5. Measure host-local and cross-node cases separately and repeat trials; report medians and variation rather than one best run.
6. Profile the application/provider/sidecar/dataplane path if the throughput gap persists.

## Bottom line

**Observed Racer weight streaming: 56.87 GiB in 50.06 seconds, approximately 1.14 GiB/s.** The workload is healthy, the same-node raw NVMe backend is active, and a post-load 16-shard sample was entirely served as disk-cache hits with no origin fills.

**The latest recorded DACS same-model warm pair is faster: approximately 2.25 GiB/s host-local and 1.82 GiB/s cross-node.** These historical results provide useful reference points, but the current Racer full-load cache attribution and the unmatched test environments prevent a strict hot-cache-to-hot-cache product ranking.
