# Racer test results: model loading, NVMe cache verification, and DACS comparison

## Summary

On 2026-11-30, two startups of KAITO `racer-model-0` successfully loaded **Qwen/Qwen3-Coder-30B-A3B-Instruct** through RunAI Model Streamer with the Racer cache provider enabled. Both used the same actual inference image digest and GPU node.

| Observation | First load | Second load after user restart |
|---|---:|---:|
| Exact weight bytes | 61,066,575,656 | 61,066,575,656 |
| Weight streaming to CPU | 50.06 s | **49.05 s** |
| Effective streaming throughput | 1.136 GiB/s | **1.159 GiB/s** |
| vLLM model-loading phase | 57.731292 s | **56.270165 s** |
| Pod creation to Ready, including startup work/benchmark | 312 s | **302 s** |

- **First-load attribution:** no pre-load metrics baseline was captured; the initial post-load test showed 16 disk hits for 16 sampled headers, but did not prove the historical full-load hit ratio.
- **Second-load attribution:** same-daemon metrics across the broader interval showed **zero new origin fills** and a delivered-byte increment exactly equal to all model weights plus the earlier 256-byte sample. This strongly supports cache reuse, without proving an exclusively NVMe-served full load or an exact per-load byte-hit percentage.
- **Direct NVMe/content validation:** the running Racer process opened `/dev/nvme0n1`; 4-KiB midpoint reads from all 16 shards produced **16 disk hits, zero memory hits, and zero origin fills**. All 16 sample SHA-256 values matched independent reads of the same ranges from Blob. This is a per-shard sample audit, not a full-file checksum.
- **Slab-directory clarification:** the 258-MiB allocation under `/var/lib/racer/slabs` is not the active raw NVMe cache's model size. See section 9.2 for logical versus allocated file size and metadata caveats.

**Throughput comparison — the same 56.872680-GiB model:**

| Observation | Locality / cache evidence | Weight streaming time | Effective throughput (GiB/s) | Throughput / second Racer load |
|---|---|---:|---:|---:|
| Racer, first load — 2026-11-30 | Same-node; full-load cache attribution incomplete | 50.06 s | **1.136** | 0.98× |
| Racer, second load — 2026-11-30 | Same-node; existing-cache reuse strongly supported | 49.05 s | **1.159** | **1.00×** |
| DACS `zcbc2-0` — 2026-09-12 | Host-local warm; weight-data `RemoteClient=0` | 25.26 s | **2.251** | **1.94×** |
| DACS `9gvk7-0` — 2026-09-12 | Cross-node warm; weight-data `RemoteClient=0` | 31.21 s | **1.822** | **1.57×** |

DACS values are the latest historical same-model warm pair in [dacs-test-result.md](./dacs-test-result.md). Rates use exact weight bytes divided by streaming time; ratios use `49.05 / row_stream_seconds`, not rounded throughput labels. These historical DACS records do not independently restate the VM SKU for each node, and runtime/cache-tier settings were not held constant. This is **not a controlled product benchmark**; see sections 5 and 8.3.

**Current Racer node VM SKU — network bandwidth reference, not a measured cache result:**

| VM SKU | Maximum NIC count | Published aggregate VM network bandwidth | Decimal byte-rate equivalent | Binary byte-rate equivalent |
|---|---:|---:|---:|---:|
| `Standard_NC24ads_A100_v4` | 2 | **20,000 Mbps = 20 Gbps** | **2.500 GB/s** | **2.328 GiB/s** |

The SKU was rechecked against the running workload's node label. Microsoft's [NC_A100_v4 network specification](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/nca100v4-series#tab/sizenetwork), rechecked on 2026-11-30, defines this as the expected maximum **per-VM aggregate across all NICs**, not 20 Gbps per NIC or guaranteed application throughput. Conversion: `20,000,000,000 / 8 / 2^30 = 2.328306 GiB/s`.

**Use the VM bandwidth only as network context.** Same-node NVMe cache reads do not fetch cached weights over the external network, so 2.328 GiB/s is **not a local NVMe throughput ceiling**, and the Racer/DACS streaming rates must not be presented as NIC utilization percentages. No independent local-NVMe bandwidth benchmark was performed; see section 6.

**Reading guide:** sections 1–7 preserve the original first-load measurements and historical comparison, with their original evidence limits. Section 8 adds the second load; section 9 records the stronger live NVMe/content verification. All measurements are from 2026-11-30 unless another date is explicitly shown.

## 1. Scope and environment

The initial investigation inspected an existing successful startup. It did **not** restart the inference pod, flush caches, reload the full model, run a new inference benchmark, or change cluster configuration. That initial validation consisted of read-only inspection, a Blob listing for file sizes, and 256 bytes of sampled reads through Racer. Later, the user restarted the inference pod; the observer inspected that second startup and performed the additional read-only sampling documented in sections 8–9. No further restart or full reload was initiated by the observer.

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

### First observed startup timeline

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

### 4.4 What can and cannot be concluded about the first load

- **Confirmed:** the running workload uses the Racer provider; NVMe is active; current sampled weight reads hit the disk cache without Blob fills.
- **Supported inference:** this startup likely reused an already populated cache.
- **Not established:** the exact cache-hit byte fraction, memory-versus-disk split, or absence of all origin fills during the 50.06-second full-load interval.
- **Separate control operations:** model listing and some metadata/configuration access can still use Azure SDK/Blob even when weight-content reads hit cache. The listing used to measure file sizes in this investigation is not evidence of weight-download fallback.

## 5. Comparison with DACS hot-cache results for the same model

The ratios in this section retain the **first Racer load (50.06 seconds)** as their baseline. Section 8.3 separately recalculates the latest warm-pair comparison against the second load.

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
- The first Racer load has no whole-load before/after counter delta, unlike the DACS client summaries attached to those specific historical loads. Section 8 adds a broader same-daemon interval spanning the second load, not a dedicated per-client whole-load trace.

Therefore, the observed gap is real in the recorded numbers, but **its cause has not been isolated**. It does not establish a fundamental Racer limit or justify attributing the gap to Azure network bandwidth, NVMe speed, RDMA, encryption, or provider overhead without further measurement.

## 6. Network bandwidth context

Microsoft's [NC_A100_v4 specification](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/nca100v4-series#network), checked on 2026-11-30, lists `Standard_NC24ads_A100_v4` with up to **20,000 Mbps** and **2 NICs**:

```text
20 Gbps = 2.5 GB/s = approximately 2.328 GiB/s
```

This is an expected maximum aggregated **per-VM** bandwidth across NICs, not 20 Gbps per NIC and not a guaranteed application throughput. The separate remote-managed-disk throughput specification is not the local NVMe bandwidth specification.

A same-node cache hit does not fetch the weight content from Blob over the external network. Consequently, the 1.136 GiB/s application-level Racer observation cannot be interpreted as a NIC utilization measurement. Likewise, historical same-host DACS streaming above 2.328 GiB/s does not, by itself, contradict the external-network specification.

## 7. Follow-up needed for a controlled result

The following controlled comparative experiments remain future work; the user-triggered second startup and targeted read-only checks in sections 8–9 do not replace them. To establish a rigorous full-load comparison:

1. Fix the model revision/file hashes, exact runtime digests, loader settings, GPU SKU and client concurrency.
2. Prepare an explicitly warm cache for each implementation, without destructive disk operations or silently substituting a cold run.
3. Snapshot per-cache/per-client counters immediately before and after one isolated full load; retain the counters and timestamps alongside the application logs.
4. Record memory hits, disk hits and origin activity separately. Verify counter semantics before deriving a byte-hit ratio.
5. Measure host-local and cross-node cases separately and repeat trials; report medians and variation rather than one best run.
6. Profile the application/provider/sidecar/dataplane path if the throughput gap persists.

## 8. Second model load after the user restarted the inference pod

### 8.1 Scope and timing

The user restarted the inference pod and requested a second inspection. The observer did **not** initiate another restart or full reload. The new `default/racer-model-0` had a different pod UID, remained on the same GPU node, and used the **same actual inference image digest** listed in section 1. At inspection it was Ready with zero inference-container restarts; zero restarts here describes the **new pod**, not an absence of a user-initiated pod replacement.

The same Racer dataplane pod was still running, with the same UID and zero container restarts since 2026-11-29 08:04:10 UTC. Restarting the inference pod had not restarted the cache daemon or cleared its storage.

All timestamps below are UTC on 2026-11-30:

| Event | First load | Second load |
|---|---|---|
| Pod created | 03:19:16 | 04:06:50 |
| vLLM begins model loading | 03:20:34.124 | 04:08:06.257 |
| Model initialization duration | 5.387553 s | 4.912965 s |
| RunAI reports completed streaming | 03:21:29.987 | 04:09:00.650 |
| RunAI streaming duration | 50.06 s | **49.05 s** |
| vLLM reports completed model loading | 03:21:31.597 | 04:09:02.252 |
| vLLM model-loading duration | 57.731292 s | **56.270165 s** |
| Pod Ready | 03:24:28 | 04:11:52 |
| Pod creation to Ready | 312 s | **302 s** |

Second-load application log excerpts:

```text
2026-11-30T04:09:00.650372809Z
[RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 49.05s, 1.2 GiB/s

2026-11-30T04:09:02.252187944Z
Model loading took 56.93 GiB memory and 56.270165 seconds
```

Using the exact combined shard size rather than rounded log labels:

```text
B = 61,066,575,656 bytes = 56.8726804629 GiB
Second-load throughput = B / 49.05 s
                       = 1.159484 GiB/s
                       = 1.244986 GB/s

Streaming time reduction = 50.06 - 49.05 = 1.01 seconds
Throughput increase       = (50.06 / 49.05 - 1) * 100 = 2.0591%
```

The two observations are close: approximately **1.14–1.16 GiB/s**, not evidence of a statistically significant improvement. The difference between the rounded log rates `1.1` and `1.2 GiB/s` must not be interpreted as a 9% improvement.

The 302-second Ready interval includes engine startup, compilation, CUDA graph/warm-up work, and the application's existing startup benchmark. It is **not** 302 seconds of weight download. That built-in benchmark reported a 65.2-second measurement window, 414,763.32 total tokens/minute, 5,027.32 ms average TTFT and 108.38 ms average TPOT. Total token throughput includes input and output tokens and is not a decode-only rate or a cache-read bandwidth measurement.

### 8.2 Stronger cache attribution across the second load

The first inspection had retained a metrics snapshot. Comparing it with the snapshot taken after the second load provides a continuous same-daemon observation window:

| Metric | Earlier snapshot after first load, before its 256-byte sample | Snapshot after second load | Delta |
|---|---:|---:|---:|
| `racer_requests_total` | 3,253,102 | 3,272,031 | +18,929 |
| `racer_request_errors_total` | 1 | 1 | 0 |
| `racer_memory_hits_total` | 1,753,155 | 1,763,323 | +10,168 |
| `racer_disk_hits_total` | 629,013 | 632,691 | +3,678 |
| `racer_origin_fills_total` | 3,649 | 3,649 | **0** |
| `racer_delivery_bytes_total` | 10,503,455,673,656 | 10,564,522,249,568 | **+61,066,575,912** |
| Disk-resident bytes, `kaito-model-cache` | 61,066,575,656 | 61,066,575,656 | 0 |

The delivered-byte delta reconciles exactly:

```text
61,066,575,912 = 61,066,575,656 bytes of model weights
              +           256 bytes from the first post-load sample
```

With the same daemon continuously running, **zero new origin fills** and an exact full-model-sized delivery increment strongly support that the second load reused the existing cache rather than refilling weights from Blob. This is stronger evidence than the first load's post hoc cumulative counters alone.

The snapshot interval is broader than the exact 49.05-second load window and includes the earlier 256-byte diagnostic read. It is not a per-client tracing record. Both memory and disk hits increased, so do **not** describe the full second load as exclusively physical NVMe reads or calculate a byte-hit percentage from these event counts. Listing, metadata/configuration operations and other direct Azure SDK requests remain separate from Racer origin-fill accounting.

### 8.3 DACS comparison using the second result

The historical observations and caveats in section 5 remain unchanged. For readers comparing against the latest Racer result, the ratios become:

| Observation | RunAI time | Normalized GiB/s | Throughput / second Racer load |
|---|---:|---:|---:|
| **Racer, second load** | **49.05 s** | **1.159** | **1.00×** |
| DACS `zcbc2-0`, host-local warm, 2026-09-12 | 25.26 s | 2.251 | **1.94×** |
| DACS `9gvk7-0`, cross-node warm, 2026-09-12 | 31.21 s | 1.822 | **1.57×** |

Ratios use `49.05 / DACS_stream_seconds`. Stronger evidence of Racer cache reuse does not eliminate the unmatched runtime, historical hardware/locality documentation, cache-tier and experimental-design limitations. These results still do not isolate the cause of the throughput gap.

## 9. Live proof that the NVMe cache contains this model's weight data

The user asked for stronger proof than a configured device or a resident-byte count. The following live, read-only investigation tied the **actual model shard names and bytes** to the disk-cache path. No cache flush, `drop_caches`, daemon restart, mount, format, or direct raw-device write was performed. Ordinary cache reads update normal hit/request statistics and may change in-memory cache residency.

### 9.1 Actual open device, not just intended configuration

Inside the running Racer dataplane container:

```text
/proc/1/exe -> /unbounded/bin/racer

/proc/1/fd/12 -> /host/dev/nvme0n1
/proc/1/fd/27 -> /host/dev/nvme0n1
/proc/1/fd/32 -> /host/dev/nvme0n1
... 17 descriptors pointing to the same NVMe device in total
```

The pod's hostPath mounts node `/dev` at container `/host/dev`. Device inspection showed:

```text
/host/dev/disk/by-id/nvme-Microsoft_NVMe_Direct_Disk_415cc461df0700000001
  -> ../../nvme0n1

Block device major:minor = 259:1
/proc/1/fdinfo/12 flags  = 02140002  (octal; includes O_DIRECT)
```

Live `/debug/hardware` reported this same device as the single claimed cache disk. At the time of inspection, the process had **no open `worker-*-slab-0.dat` descriptors**. This ties the active cache process to the actual raw device, rather than relying only on deployment settings. Descriptor numbers are observations, not stable API identifiers.

### 9.2 Why the slab directory occupies only 258 MiB

The user-provided node directory listing showed 16 `worker-*-slab-0.dat` files under `/var/lib/racer/slabs`, each with a logical size of 4,294,967,296 bytes (4 GiB), plus two small checkpoint files. The user's `du -sh /var/lib/racer/slabs` output reported only **258 MiB**, and the subsequent live inspection independently confirmed that allocation. The per-file sizes and modification times below come from the supplied listing, not a separately captured live `stat` inventory.

These are different measurements:

- `ls -l` reports logical file length: approximately **64 GiB** across the 16 slab files.
- `du -sh` reports allocated filesystem space: approximately **258 MiB** for the directory.
- The large difference is consistent with sparse slab files whose logical capacity is not fully backed by allocated blocks; neither number measures current NVMe raw-cache occupancy.

The supplied listing showed slab-file modification times of Nov 29 04:06–06:16 (in the context of this 2026-11-30 investigation), before the current daemon started its raw-device backend at 08:04 UTC on 2026-11-29, assuming the listing uses the node's UTC timezone. Together with the earlier file-fallback configuration and lack of open slab descriptors, this supports that they are remnants of the earlier file-backed cache phase, **not the current backing files for the 56.87 GiB model**.

`checkpoint.0` and `checkpoint.1` are cache checkpoint/metadata files, not complete model weights. Raw-device data storage does not imply that every filesystem-based metadata file is obsolete. Their mere presence is not a reason to delete the directory; safe cleanup or restart recovery behavior was not tested.

Read-only commands to distinguish logical size from allocation on a node:

```bash
du -sh /var/lib/racer/slabs
du -sh --apparent-size /var/lib/racer/slabs
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,MODEL,SERIAL
```

Do **not** format or attempt to mount the raw cache disk to search for named model files. Racer stores managed data blocks there, not a browsable model directory.

### 9.3 Sampling method: real tensor payload from all 16 shards

1. Read the actual `model.safetensors.index.json` in the running inference pod and enumerate its 16 distinct shard names.
2. Independently list the corresponding Blob objects to obtain their exact sizes; the sum was again **61,066,575,656 bytes**.
3. For each shard, choose a 4-KiB-aligned position near its midpoint: `offset = floor(file_size / 2 / 4096) * 4096`.
4. Read 4,096 bytes from that offset through the existing pod-local Racer object sidecar, using an HTTP Range GET.
5. Check HTTP 206, response length and the total file size in `Content-Range`. All 16 passed. These are samples inside the weight-data region, not just cached file headers.
6. Snapshot Racer metrics and NVMe block statistics immediately before and after these **16 cache reads**, before any independent origin payload comparison.
7. After closing that measurement window, read the same 16 ranges directly from Azure Blob using the existing workload identity and compare SHA-256 values.

Total payload delivered by Racer: **16 × 4,096 = 65,536 bytes**. The independent origin verification later read another **65,536 bytes directly from Blob**. Blob listing and those explicit verification reads must not be misrepresented as zero Blob access throughout the investigation; the zero-origin-fill result below applies to the Racer sample window.

### 9.4 Immediate sample-window metrics: all disk hits, no origin fill

| Metric | Before | After | Delta |
|---|---:|---:|---:|
| `racer_requests_total` | 3,272,031 | 3,272,047 | **+16** |
| `racer_disk_hits_total` | 632,691 | 632,707 | **+16** |
| `racer_memory_hits_total` | 1,763,323 | 1,763,323 | **0** |
| `racer_origin_fills_total` | 3,649 | 3,649 | **0** |
| `racer_request_errors_total` | 1 | 1 | **0** |
| `racer_delivery_bytes_total` | 10,564,522,249,568 | 10,564,522,315,104 | **+65,536** |
| Disk-resident bytes, `kaito-model-cache` | 61,066,575,656 | 61,066,575,656 | 0 |

All 16 requests were accounted for as disk hits, with no memory hits, new origin fills or request errors during this window.

The corresponding `/sys/block/nvme0n1/stat` deltas were:

| Block statistic | Delta |
|---|---:|
| Completed reads | +208 |
| Sectors read, using Linux's 512-byte accounting unit | +524,544 |
| Read bytes represented by those sectors | **268,566,528 bytes = 256.125 MiB** |
| Completed writes | 0 |
| Sectors written | 0 |

The counters are **device-wide**, not a per-request trace, so they are corroborating evidence rather than exclusive attribution of every block operation. Underlying cache-block reads can be much larger than a 4-KiB application range; the observed 256.125 MiB does not mean the application received that much payload, and this test does not establish a general read-amplification factor.

### 9.5 Independent origin-byte comparison

For **every one of the 16 shards**, the SHA-256 of the Racer-returned midpoint sample equaled the SHA-256 of the same range read directly from Blob.

| Shard | Sample offset (bytes) | Length (bytes) | Cache / origin SHA-256 |
|---|---:|---:|---|
| `model-00001-of-00016.safetensors` | 1,999,446,016 | 4,096 | Match |
| `model-00002-of-00016.safetensors` | 1,999,986,688 | 4,096 | Match |
| `model-00003-of-00016.safetensors` | 1,998,680,064 | 4,096 | Match |
| `model-00004-of-00016.safetensors` | 1,999,986,688 | 4,096 | Match |
| `model-00005-of-00016.safetensors` | 1,999,986,688 | 4,096 | Match |
| `model-00006-of-00016.safetensors` | 1,999,986,688 | 4,096 | Match |
| `model-00007-of-00016.safetensors` | 1,999,986,688 | 4,096 | Match |
| `model-00008-of-00016.safetensors` | 1,998,680,064 | 4,096 | Match |
| `model-00009-of-00016.safetensors` | 1,999,986,688 | 4,096 | Match |
| `model-00010-of-00016.safetensors` | 1,999,986,688 | 4,096 | Match |
| `model-00011-of-00016.safetensors` | 1,999,986,688 | 4,096 | Match |
| `model-00012-of-00016.safetensors` | 1,993,961,472 | 4,096 | Match |
| `model-00013-of-00016.safetensors` | 1,999,986,688 | 4,096 | Match |
| `model-00014-of-00016.safetensors` | 1,999,986,688 | 4,096 | Match |
| `model-00015-of-00016.safetensors` | 1,999,986,688 | 4,096 | Match |
| `model-00016-of-00016.safetensors` | 542,650,368 | 4,096 | Match |

Each row represents 4,096 bytes, not a whole-file checksum. For the first shard, both paths produced:

```text
File:   model-00001-of-00016.safetensors
Range:  bytes 1999446016-1999450111/3998893112
SHA256: 2f5dcbcd37b8a974470b82e93d82e7422810e92887562b25ed5bb6b00df152f1
```

### 9.6 What the evidence proves, and what it does not

The combined evidence chain is:

```text
Actual model index -> 16 named weight shards -> midpoint tensor-data reads
  -> 16 disk hits, zero memory hits, zero origin fills
  -> running Racer process opens /dev/nvme0n1 through its hostPath
  -> correlated NVMe reads
  -> returned bytes match independent Blob-origin samples for all 16 shards
```

This establishes that **sampled weight payloads from all 16 model shards were served from the active NVMe-backed disk cache**. They were not served solely from DRAM, newly filled from the origin during the sample, or backed by the 258-MiB slab directory.

It does **not** constitute a complete 56.87-GiB byte-for-byte audit or prove that every range will survive every future daemon/node restart. Together with the second full load's exact delivered-byte reconciliation and zero new origin fills, it provides strong operational evidence that the existing model cache was reused. Blob remains the durable source of truth; the local NVMe cache is disposable.

The local investigation retained application logs, pod snapshots, open-FD and FD-info output, hardware diagnostics, before/after metrics, per-shard offsets and hashes, block statistics, and the probe script. Credentials and origin account/container identifiers are intentionally not reproduced in this document.

## Bottom line

**Racer streamed 56.87 GiB in 50.06 seconds on the first observation and 49.05 seconds after the user restarted the inference pod: approximately 1.14–1.16 GiB/s.** The second full load's broader counter window strongly supports cache reuse with no new Racer origin fills.

**The raw NVMe cache is verified beyond configuration alone:** the process opened the NVMe device, all 16 midpoint weight samples hit disk rather than memory or origin, and every sample matched the corresponding Blob-origin bytes. The 258-MiB slab directory is not the active model-data backing store. This is strong sampled and operational evidence, not a full 56.87-GiB checksum or a durability guarantee.

**The latest historical DACS same-model warm pair remains faster in these records:** approximately 2.25 GiB/s host-local and 1.82 GiB/s cross-node. Stronger Racer cache attribution does not make these unmatched historical environments a controlled hot-cache-to-hot-cache product ranking or establish the cause of the difference.
