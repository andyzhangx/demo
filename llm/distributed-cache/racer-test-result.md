# Racer test results: model loading, NVMe cache verification, and DACS comparison

## Summary

### Racer vs DACS: three cache scenarios

**Racer test runtime:** all three selected Racer observations below use **vLLM 0.34.0, CUDA 13.0 (PyTorch `2.14.0+cu130`) and RunAI 0.17.1**, but are separate startups, not a controlled three-scenario experiment. The origin-fill row uses the **December 8, 02:26 startup / 40.70-second stream**. Earlier origin-fill results (**December 7: 41.68 s; December 2: 0.48 GiB/s**) remain in the historical table and sections 33/32 respectively.

**DACS baseline (updated December 18, 2026):** the **new-configuration averages** in [`dacs-test-result2.md`, section 1](dacs-test-result2.md#1-results-at-a-glance), using CacheServer **24-CPU limit / 24 workers, unlimited memory (`memoryLimitMB: 0`) and server zero-copy configured (`CACHESERVER_USE_ZEROCOPY=1`)**. Cold cache averages **3 December 15–17 startups** (sections 22, 30 and 36); same-node warm cache averages **17 December 15–17 startups** (sections 23–29, 31 and 37–45); cross-node warm cache averages **4 December 16 startups** (sections 32–35). The December 12–14 configuration-cohort rows, including the first historical 1-CPU / 8-worker startup, are **not included**. Racer selections remain unchanged: **40.70 s / 18.78 s / 26.79 s** streaming, respectively.

| Scenario | Racer throughput | DACS mean throughput | Racer / DACS throughput | Racer throughput vs. DACS mean |
|---|---:|---:|---:|---:|
| **1. Cold cache / origin-fill-dominant first-start scenario** | **1.40 GiB/s** | **1.29 GiB/s** | **1.084×** | **+8.38%** |
| **2. Same-node warm cache / inference restart scenario** | **3.03 GiB/s** | **3.38 GiB/s** | **0.896×** | **−10.38%** |
| **3. Cross-node warm cache / another inference pod on another node** | **2.12 GiB/s** | **2.21 GiB/s** | **0.961×** | **−3.94%** |

**Calculation:** each distinct DACS startup receives equal weight. For the common model size `B = 61,066,575,656 bytes` and logged streaming durations `t_i`, calculate `DACS mean rate = sum(B / 2^30 / t_i) / n`, using the source's logged durations rather than its already-rounded per-startup throughput values. The unrounded means are approximately **1.289354050806 / 3.379132177398 / 2.209935209237 GiB/s**, respectively; the table rounds them half up to two decimals. Ratios and percentage differences use the full-precision means and Racer's normalized rates (`B / 2^30 / streaming seconds`), not the displayed two-decimal values: `ratio = Racer rate / DACS mean rate`; `throughput difference = (ratio - 1) × 100%`. Ratios are rounded to three decimal places and percentages to two; a negative percentage means the selected Racer rate is lower than the DACS mean.

An arithmetic mean of per-startup rates is **not** total bytes divided by total streaming time. For example, the DACS same-node warm arithmetic mean is **3.38 GiB/s**, versus **3.23 GiB/s** for aggregate bytes/time. The comparison uses the former, as the source does; the percentage column is **not an elapsed-time reduction**. Repeated inspections of one Pod UID are counted once. The same-node warm mean weights **7 + 1 + 9 startups across three retained CacheServer instances**, not the three servers equally; no fast or slow startup is discarded.

**Comparison boundary:** these compare one selected Racer startup per scenario with multiple DACS startup observations, not matched repetitions or a controlled product benchmark. All three DACS cold startups are **same-node, Blob-dominant fills into initially empty caches**, with limited cache hits; the Racer origin-fill observation had small local reuse and only partial durable cache persistence. Thus the first row is **not a matched 100%-miss, equal-persistence test**. DACS warm observations have cache-served recorded model reads, including one client-prefetch hit in the latest same-node startup, whereas Racer's cross-node result was peer-dominant with some local reuse. The DACS warm figures include substantial page-cache participation behind NVMe backing and are **logical application-level throughput, not pure physical NVMe or wire bandwidth**. Dates, software/configurations, placement, cache persistence and page residency differ; repeat loads sharing a cache are not independent controlled trials. The averages do not isolate the effect of unlimited memory or server zero-copy, and the cold startups recorded client `ZeroCopy=0`. No new benchmark or cluster change was performed for this update.

See [section 34](#34-december-8-model0-startup-4070-second-origin-fill-dominant-streaming) for the selected Racer origin-fill result and partial-persistence caveat, [section 31](#31-model0-0208-load-historical-recheck-at-0344-2026-12-07) for same-node warm evidence, and [section 29](#29-runai-0171-model2-on-a-new-node--remote-warm-nvme-peer-2679-second-streaming-2026-12-06) for cross-node evidence. [Section 33](#33-model0-new-node-origin-fill-4168-second-streaming-2026-12-07), [section 32](#32-racer-vs-dacs-three-cache-scenarios) and section 34.6 retain earlier comparison snapshots. Their July/September or December 12–14 DACS baselines and ratios are **superseded for this Summary** by the December 15–17 new-configuration averages above. Detailed historical records, including their original comparison wording and numbers, remain unchanged.

### Detailed historical results

**Model:** Qwen/Qwen3-Coder-30B-A3B-Instruct, **56.87 GiB** of weights; all 16 object sizes and ETags rechecked for the latest historical-load inspection.

| Test | Cache locality | Streaming time | Throughput | vs. same-node reference |
|---|---|---:|---:|---:|
| **Racer model0 — latest origin-fill-dominant, Dec 8, 2026, 02:26 startup ([§34](#34-december-8-model0-startup-4070-second-origin-fill-dominant-streaming)); vLLM 0.34.0 / RunAI 0.17.1 / OMP unset / provider concurrency 16** | Blob origin fill + small local reuse; raw NVMe partially persisted | **40.70 s** | **1.397363 GiB/s** | **0.48×** |
| **Racer model0 — preceding origin-fill-dominant, Dec 7, 2026, 09:27 startup ([§33](#33-model0-new-node-origin-fill-4168-second-streaming-2026-12-07)); vLLM 0.34.0 / RunAI 0.17.1 / OMP unset / provider concurrency 16** | Blob origin fill + small local disk/memory reuse; raw NVMe partially persisted | **41.68 s** | **1.364508 GiB/s** | **0.47×** |
| **Racer model0 — latest same-node warm, Dec 7, 2026, 02:08 load (02:07 startup; latest historical recheck at 08:25 UTC, not a new test; [§31](#31-model0-0208-load-historical-recheck-at-0344-2026-12-07)); vLLM 0.34.0; RunAI core/Azure 0.17.1; `OMP_NUM_THREADS` unset; `SPT_NOENV=1`; provider `KAITO_RACER_MAX_CONCURRENCY=16`; 1× A100 80GB; no main CPU/memory limits** | Local warm raw NVMe + memory | **18.78 s** | **3.028364 GiB/s** | **1.04×** |
| Racer — first, Nov 30 | Same-node | 50.06 s | **1.136 GiB/s** | 0.39× |
| Racer — second, Nov 30 | Same-node | 49.05 s | **1.159 GiB/s** | 0.40× |
| Racer — Dec 1, 01:55 startup | Same-node | 35.59 s | **1.598 GiB/s** | 0.55× |
| Racer — Dec 1, 02:31 startup | Same-node | 36.58 s | **1.555 GiB/s** | 0.54× |
| Racer — Dec 1, 03:31 (CPU request/limit 100m/8, concurrency 64, pages 64) | Same-node | 35.18 s | **1.617 GiB/s** | 0.56× |
| Racer — Dec 1, 08:40 (CPU request/limit 4/8, concurrency 64, pages 64) | Same-node | 41.57 s | **1.368 GiB/s** | 0.47× |
| Racer — Dec 1, 09:00 (CPU request/limit 4/8, concurrency 64, pages 256) | Same-node | 44.34 s | **1.283 GiB/s** | 0.44× |
| Racer — Dec 1, 09:27 (CPU request/limit 4/8, concurrency 64, pages 64) | Same-node | 45.76 s | **1.243 GiB/s** | 0.43× |
| Racer — Dec 1, 12:03 (CPU request/limit 4/8, concurrency 64, pages 64) | Same-node | 42.61 s | **1.335 GiB/s** | 0.46× |
| Racer — Dec 2, 02:18 (origin-fill observation) | Same-node, origin fill | 119.43 s | **0.476 GiB/s** | 0.16× |
| **DACS — historical, Jul 31, 2026, 15:26 UTC (partial cold; see caveats below)** | Same-node; cache filling during load; ~30% cache / ~70% Blob-direct by chunk count | **209.92 s** | **0.271 GiB/s (277.4 MiB/s logged)** | **0.09×** |
| Racer — Dec 4, 01:32 (OMP threads 1, CPU request/limit 4/8, concurrency 64, pages 64) | Same-node, populated disk cache | 20.36 s | **2.793 GiB/s** | 0.96× |
| **Racer — historical same-node reference, Dec 4, 02:20 (OMP threads 1, CPU request/limit 4/8, concurrency 64, pages 64)** | Same-node, populated disk cache | 19.60 s | **2.902 GiB/s** | 1.00× |
| **Racer model2 — Dec 5, 02:29 startup (reinspected at 05:18)** | Peer-dominant; both nodes raw NVMe, target partially populated | **29.27 s** | **1.943 GiB/s** | **0.67×** |
| **Racer model2 — historical, Dec 5, 09:17 startup (inspected at 09:30)** | Peer-dominant; new target node, both nodes raw NVMe, target partially populated | **30.22 s** | **1.882 GiB/s** | **0.65×** |
| **Racer model0 — previous same-node, Dec 7, 2026, 01:07 startup ([§30](#30-model0-local-warm-cache-repeat-2026-12-07)); vLLM 0.34.0; RunAI core/Azure 0.17.1; `OMP_NUM_THREADS` unset; `SPT_NOENV=1`; provider `KAITO_RACER_MAX_CONCURRENCY=16`** | Local warm raw NVMe + memory | **18.69 s** | **3.042947 GiB/s** | **1.05×** |
| DACS — historical warm cache | Host-local | 25.26 s | **2.251 GiB/s** | 0.78× |
| DACS — historical warm cache | Cross-node | 31.21 s | **1.822 GiB/s** | 0.63× |

**Latest origin-fill result (December 8, 02:26 startup; read-only capture 02:48–02:49 UTC):** CPU streaming **40.70 s / 1.397363 GiB/s**, full model loading **47.805247 s**. Evidence strongly supports **Blob origin-fill dominant**, not a fully warm NVMe or peer load: dataplane-lifetime origin **3,672**, disk **114**, memory **77**, peer **0**; recorded owned disk reads total only **1.78125 GiB**. Raw NVMe is verified in use, with resident/publication payload **51.2190 GiB (~90.06% of model bytes)** and **389 memory-pressure dirty discards**. These are lifetime/post-load observations, not exact per-load source fractions or proof of complete per-object persistence. Runtime/images/provider match the preceding observations; this is not a new base-only image deployment. See [section 34](#34-december-8-model0-startup-4070-second-origin-fill-dominant-streaming).

**Preceding origin-fill result (December 7, 09:27 startup; read-only capture 09:47–09:48 UTC):** a new Pod on a new node streamed in **41.68 s / 1.364508 GiB/s**, with full model loading **48.225934 s**. New-dataplane lifetime counters support predominantly **Blob origin fill**, not the earlier local-warm load: origin **3,676**, disk **117**, memory **75**, peer **0**. Published/resident payload was **50.5133 GiB (~88.82% of model bytes)**, with **434 memory-pressure dirty discards**; complete persistence and a fully warm next restart are not established. This is **2.865×** the historical December 2 origin-fill throughput, not proof of a CUDA-only gain. See [section 33](#33-model0-new-node-origin-fill-4168-second-streaming-2026-12-07).

**Latest same-node warm result (December 7, 2026, 02:08 load; latest historical recheck at 08:25 UTC): vLLM 0.34.0 / RunAI core+Azure 0.17.1 / OMP unset / provider concurrency 16 / `SPT_NOENV=1`**, with **1× A100 80GB PCIe** and no explicit main-container CPU/memory requests or limits. Streaming took **18.78 s / 3.028364 GiB/s**; full vLLM model loading took **25.076916 s**, engine initialization **81.85 s** (including **32.84 s** compilation), main-start-to-Ready **220 s**, and creation-to-Ready **232 s**. This is **one 02:07 startup, not new tests at 02:12, 02:55, 03:44 or 08:25**. All normalized Pod settings, actual imageIDs and provider hash match section 30's **18.69 s** model0 run: **0.09 s / 0.482% longer**, not evidence of a meaningful regression. Source evidence supports **local warm raw NVMe plus memory**, not section 29's peer-dominant model2 path or a new recorded Blob origin fill; broad-window counters do not prove exact per-load byte attribution. The actual runtime remains **LMCache 0.5.9+kaito.1**, not the separately prepared kaito.2/OTel changes. See [section 31](#31-model0-0208-load-historical-recheck-at-0344-2026-12-07).

**Historical warm-load read-only verification (December 7, 08:25:52–08:26:02 UTC):** the Pod UID, container identities and complete Pod specification match section 31's earlier inspection; all three containers are Ready with zero restarts. The same **61,066,575,656-byte** model and **18.78-second** startup log yield **3.028364 GiB/s**. Selected payload/source counters are unchanged since the earlier post-load observations: compared with the same-process pre-load baseline, disk hits are **+3,791**, memory hits **+64**, peer hits **0** and origin fills **0**. Hardware claims, raw-device logs and **17 open FDs to `/host/dev/nvme0n1`** confirm local raw-NVMe use. This supports the table's **local warm NVMe + memory** classification, not a new peer download or recorded Blob origin fill. The extended baseline-to-recheck interval is **409.49 minutes**, not an isolated load trace or exact per-load byte attribution; zero origin-fill delta does not exclude Blob metadata requests (the inspection performed 16 HEADs). **No restart, cache flush, model reload or new benchmark was triggered.**

**Table conventions:** throughput is complete model bytes divided by CPU streaming time, **not physical disk/network bandwidth or full model-loading speed**. The final column retains the **December 4, 19.60-second reference** so historical ratios remain unchanged. Provider concurrency 16 is **not** RunAI's native streamer concurrency; the latter is unset. Version/parameter labels apply only to their labeled rows, not to unlabeled historical rows.

**Historical DACS partial-cold context (July 31, 2026, 15:26 UTC):**

Source: [`dacs-test-result.md`, “2026-07-31 15:26 UTC — qwen3-coder-30b-a3b-instruct-66nj8-0, partial cold”](dacs-test-result.md#2026-07-31-1526-utc--qwen3-coder-30b-a3b-instruct-66nj8-0-partial-cold-cache-empty-after-restart). This imports an existing historical observation; **no new DACS benchmark was run**.

- **Same model:** Qwen3-Coder-30B-A3B-Instruct, approximately **56.87 GiB** of weights (the source RunAI log rounds this to 56.9 GiB).
- **Cache state and locality:** the workload and `cache-sample-0` were on the **same node**. The cache had restarted at **15:08 UTC with an empty snapshot** and was filling while the workload loaded. This is **partial cold / mixed cache and Blob-direct**, not a fully warm local-cache result or a sustained 100% Blob-only measurement.
- **CPU streaming:** **209.92 s**, with **277.4 MiB/s** logged by RunAI (**approximately 0.271 GiB/s**). Full vLLM model loading took **211.007970 s (211.01 s)**; it is a separate timing from CPU streaming.
- **Source counters:** `ReadChunk Total=20729`, `PrefetchCache=17`, `RemoteCache=6169`, `RemoteClient=14543`, `ZeroCopy=0`. Cache categories total **6,186 chunks (29.84%)**, versus **14,543 Blob-direct chunks (70.16%)**. These percentages are **chunk counts, not measured byte shares**; `RemoteCache` is the DACS category name and does not imply a cross-node peer in this co-located test.
- **Latency observations:** cache P50 **1 ms**, Blob-direct P50 **483 ms**, each from **1,000 latency samples** in the historical log.
- **Comparison boundary:** this row supplies historical context beside Racer's **December 2 origin-fill observation (119.43 s / 0.476 GiB/s)**. Racer's observed effective streaming throughput is approximately **1.76×** this DACS result, but the dates, software/configurations, and cache states differ. **This is not a controlled cold-cache A/B benchmark or evidence of an intrinsic product-level speedup.** The table's final column instead remains relative to the existing **December 4 same-node reference**, as for all other rows.
- **Do not substitute cache-fill bandwidth:** the DACS document separately estimates Blob-to-cache background filling at about **300 MB/s**. That is a different observation and metric, not this run's end-to-end model CPU-streaming throughput.

**Historical same-node reference:** **19.60 s / 2.901667 GiB/s (3.115642 GB/s)** in a new **December 4, 2026, 02:20 startup**, inspected read-only at **02:31:35–02:31:40 UTC**. RunAI logs **2.9 GiB/s**. Compared with the preceding **20.36-second** run, streaming time is **3.73% lower** and effective throughput **3.88% higher**. Actual EngineCore still has **`OMP_NUM_THREADS=1`**, with the same container configuration, image, provider and model metadata. This repeats the approximately 20-second result after the operator-identified OpenMP tuning; it is not another parameter change or a controlled causal experiment. See section 19.

**Historical December 4 cross-node observation:** `racer-model2-0` streamed the same weights in **124.74 s / 0.455930 GiB/s** during its **08:32 startup**, with peer-cache-dominant counters and partial local OS-disk cache. The **13:43–13:44 inspection did not trigger a new run**. This differs from the full-model same-node raw-NVMe reference and is **not a controlled measurement of cross-node overhead**. See section 20, **Cross-node model weights download**.

**Previous model2 result (December 5, 02:29 startup):** **29.27 s / 1.943036 GiB/s (2.086320 GB/s)**, with vLLM model loading **36.346277 s** and creation-to-Ready **272 s**. Fresh **05:18 UTC** inspection examined the existing **02:29 startup**, not a new experiment. Same-process broad-interval deltas show **3,649 peer hits, 30 disk hits, 8 memory hits and zero origin fills**. Both nodes now actively use **raw NVMe**, unlike the older model2 node in section 20; model2 retains only **38.58 GiB** of the **56.87 GiB** model. This is a peer-cache-dominant load, not a full local-NVMe hit or a new Blob weight-payload fill. Its **4.262×** throughput relative to the older model2 observation is not a controlled single-variable gain. See section 21.

**Historical model2 result (December 5, 09:17 startup):** **30.22 s / 1.881955 GiB/s (2.020734 GB/s)**; vLLM model loading **37.044343 s**. The **09:30 UTC** inspection verified a new Pod and new requesting node/dataplane, not the earlier 02:29 startup. Evidence again supports **peer-dominant cache reuse with no recorded new Blob origin fills**, with raw NVMe active on both nodes; target residency is only **36.28 GiB / 63.80%** of model bytes. Creation-to-Ready increased to **427 s**, primarily before main-container startup (**179 s**, including a **133.881 s** LMCache image pull); main-start-to-Ready improved to **248 s**. Streaming itself was only **0.95 s / 3.25% longer** than the previous model2 run. Current requester counters are new-process lifetime totals, not deltas from the old node. The continuing peer candidate has **zero delivery-byte delta** across 05:18–09:30; its separate owned disk-read payload counter increased **60,278,046,504 bytes**. No exact per-load byte attribution or single-variable performance cause is established. See section 23.

**Parameter chronology:** section 14 changed CPU limit **2 → 8** and concurrency **16 → 64**; 08:40 changed the sidecar CPU request **100m → 4** while pages remained **64**; 09:00 changed effective pages **64 → 256**; 09:27 restored **256 → 64**; 12:03 retained the same settings. At fixed CPU request/limit 4/8 and provider concurrency 64, the observed **64 → 256 → 64 → 64** sequence took **41.57 → 44.34 → 45.76 → 42.61 s**. Same-settings variation prevents attributing those December 1 differences solely to page-cache capacity. **The December 4 run adds `OMP_NUM_THREADS=1` on vLLM**, while keeping provider pages/concurrency at 64; do not label that initial OMP change an all-settings-unchanged repeat. The subsequent **02:20 startup repeats the 01:32 settings**, producing **19.60 s versus 20.36 s**.

- **Same-node reference startup:** model loading took **26.913631 s**, subsequent engine initialization **95.45 s** (including **44.73 s** compilation), creation-to-Ready **278 s**, and inference-container-start-to-Ready **262 s**. The main container's **startup probe automatically runs a benchmark**, which accounts for most of the roughly **85-second engine-complete-to-Ready gap**. The 19.60-second stream is not end-to-end startup.

- **Verification:** the image's page-cache provider passed **10 ABI tests in each of five configurations** during the earlier verification; these tests were not rerun or automatically executed by the Dockerfile for these later startups.
- **Cache/comparison limits:** the two December 4 inspections share the same dataplane UID with zero restarts; their broad-interval delta records **3,679 disk hits, zero origin fills and zero request errors**. This is not an isolated loading-window measurement or physical NVMe throughput. Do not difference these counters against the different December 2 02:18 dataplane UID. Historical DACS and older Racer observations remain **uncontrolled comparisons**.
- **VM network reference:** `Standard_NC24ads_A100_v4`: **20 Gbps = 2.500 GB/s ≈ 2.328 GiB/s**, aggregate across NICs ([Azure specification](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/nca100v4-series#tab/sizenetwork)); **not an NVMe ceiling or a measured network rate**.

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

## 10. December 1 load: page-cache provider deployed

### 10.1 Scope and environment

This inspection observed another existing startup of `default/racer-model-0`; it did **not** restart the pod, flush/prewarm caches, reload model weights, or initiate a production benchmark. Reads were limited to logs/status, diagnostic metrics, runtime metadata, and Blob **HEAD/get-properties** requests. The benchmark below was already part of the application startup lifecycle.

| Item | Observation |
|---|---|
| Observation date | 2026-12-01 UTC |
| Model / shards | Same Qwen3-Coder-30B-A3B-Instruct, 16 safetensors files |
| Current combined file bytes | **61,066,575,656 bytes = 56.872680 GiB**, freshly verified from all 16 object metadata records |
| Placement | Inference and Racer dataplane share a `Standard_NC24ads_A100_v4` node |
| Inference image tag | `andyzhangx/kaito-vllm-racer:0.13.0-racer` |
| Actual image digest | `sha256:e5173229168d85c07cce769fca5e33dfac6b5f84ee7faa405bdc310257e9e777` |
| Actual runtime versions | vLLM `0.32.0+cu129`; RunAI Model Streamer `0.16.0`; PyTorch `2.13.0+cu129`; LMCache `0.5.6` |
| Pod lifecycle | Created `01:55:31`; inference container started `01:55:54`; Ready `02:00:23`; zero container restarts |
| Provider settings | Cache ABI enabled; `KAITO_RACER_MAX_CONCURRENCY=16`; page-cache size not explicitly overridden |

The reused image tag is **not** a vLLM version guarantee. This digest differs from the November 30 report. The current Racer dataplane also has a newer process lifetime, beginning November 30 at `18:46:06 UTC`, before this model load, with zero restarts.

The index's `metadata.total_size` is **61,064,245,248 tensor bytes**, not the complete safetensors file size. The throughput denominator remains the **61,066,575,656 file bytes** above. Matching sizes do not constitute a fresh full-file checksum comparison.

### 10.2 Loading and startup timing

Relevant existing logs:

```text
2026-12-01 01:57:31 UTC
[RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 35.59s, 1.6 GiB/s

2026-12-01 01:57:32 UTC
Model loading took 56.93 GiB memory and 43.153926 seconds

2026-12-01 01:59:08 UTC
init engine (profile, create kv cache, warmup model) took 96.10 s (compilation: 45.03 s)
```

```text
CPU-stream throughput = 61,066,575,656 / 2^30 / 35.59
                      = 1.597996 GiB/s = 1.715835 GB/s

Throughput improvement over previous Racer = 49.05 / 35.59 - 1 = 37.82%
Streaming-time reduction                  = 1 - 35.59 / 49.05 = 27.44%
```

| Measurement | Duration | Scope |
|---|---:|---|
| RunAI streaming into CPU memory | **35.59 s** | Main throughput comparison metric |
| vLLM model loading | **43.153926 s** | Includes streaming and model-loading work; do not add these two timers |
| Subsequent engine initialization | **96.10 s** | Profiling, KV cache allocation, compilation and warmup |
| `torch.compile` | **45.03 s** | Included in engine initialization, not an additional 45 seconds |
| Automatic benchmark/drain phase | **70.1 s** | Its measured request window was 65.2 s, despite a 60 s configured duration |
| Container started → Ready | **269 s** | `01:55:54` → `02:00:23` |
| Pod created → Ready | **292 s** | `01:55:31` → `02:00:23`, including earlier startup overhead |

The broader model-loading timer improved from **56.270165 s to 43.153926 s (23.3% shorter)**. Streaming accounts for only **12.2%** of creation-to-Ready time. End-to-end startup improvements also require examining compilation, warmup and the automatic benchmark/readiness lifecycle; nested timers must not be added together.

The logged `56.93 GiB memory` is **not** the file-byte denominator. These rates are application-level CPU streaming, not physical NVMe bandwidth, NIC utilization, GPU-only copy speed or inference token throughput.

### 10.3 Current cache evidence

Hardware diagnostics still show an active **raw Microsoft NVMe Direct Disk** backend and no active RDMA rails. Model-cache disk residency is **61,066,575,656 bytes**, matching the freshly verified weight-file total. EngineCore PID 210 maps the provider library verified in section 11.

| Post-load cumulative metric | Value |
|---|---:|
| `racer_memory_hits_total` | 65,899 |
| `racer_disk_hits_total` | 99,243 |
| `racer_peer_hits_total` | 0 |
| `racer_origin_fills_total` | 0 |
| `racer_request_errors_total` | 0 |
| `racer_delivery_bytes_total` | 1,736,539,328,600 |

These observations support an already populated same-node cache path, with **no origin fills recorded in the current dataplane counter lifetime**. However, there was **no pre-load snapshot**: these are not deltas for this single load. Do not divide cumulative delivery bytes by 35.59 s or infer its exact memory/disk hit split. A disk-cache hit is also not a direct measurement of physical SSD I/O.

Unlike the earlier November 30 validation, this round did **not** perform new weight-range sampling or Blob payload comparisons. Blob metadata requests are separate from weight-content origin fills and do not establish download fallback.

### 10.4 Comparison and attribution

The latest result is still **29.0% lower in throughput** than historical DACS host-local and **12.3% lower** than historical cross-node; equivalently, those DACS rates are **1.41× / 1.14×** the current Racer rate. Earlier sections retain their original comparison baselines.

**The 37.8% increase is an observed post-deployment improvement, not an isolated PR #2 effect.** Image digest, runtime stack, dataplane lifetime and cache conditions were not held constant. No provider-local page-hit counter was available to quantify its individual contribution.

A follow-up controlled experiment would hold image/model/node and backing-cache conditions constant, compare `KAITO_RACER_PAGE_CACHE_PAGES=0` against `64`, capture per-load counter deltas, and repeat multiple times. **No production reload or such A/B experiment was performed in this round.**

## 11. Verification of the deployed provider and both port commits

The commits under examination are:

- [`4f5cd3d`](https://github.com/andyzhangx/kaito/commit/4f5cd3d380399f4dc5047f435289f45b3affd080): `feat: add page-aligned reads with LRU cache to racer provider`.
- [`54eef8b`](https://github.com/andyzhangx/kaito/commit/54eef8bb75a1be2a6265f16f75bef0255ef732c8): `test: cover racer ABI with page cache enabled and disabled`.

### 11.1 Actual image and loaded library

The Docker Hub tag digest and running pod digest both match the December 1 digest in section 10. The image was created at **2026-12-01 01:52:07 UTC**.

| Evidence | Observation |
|---|---|
| Mapped provider | `/opt/kaito/racer/libkaito_racer_cache.so`, EngineCore PID 210 |
| Provider SHA256 | `60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d` |
| Go build info | Go `1.26.10`, linux/amd64, CGO enabled, `c-shared`, `trimpath` |
| Cache symbols | `pageCache.acquire`, `release`, `evictLocked`, `dropLocked`, `clear`, and `provider.readPages` |
| Cache configuration | Page-count override unset; the ported implementation defaults to **64 × 16 MiB**, approximately **1 GiB** |

The page-cache implementation is present in the actual mapped library. Default-mode ABI testing below also verifies caching behavior. However, the image has **no Git revision label**, and the Go build information has **no VCS revision**. This confirms functionality, **not an exact source-checkout SHA or reproducible-build attestation**.

### 11.2 Tests against the actual image library

The runtime `.so` was copied out read-only and tested locally using the **exact `test_abi.py` from `54eef8b`**, with its loopback mock HTTP server. This did not send model reads to production Racer or Blob and did not rebuild the tested library.

| Page-cache configuration | Actual-image ABI result |
|---|---:|
| Environment unset: default behavior | 10/10 passed |
| `KAITO_RACER_PAGE_CACHE_PAGES=0` | 10/10 passed |
| `KAITO_RACER_PAGE_CACHE_PAGES=1` | 10/10 passed |
| `KAITO_RACER_PAGE_CACHE_PAGES=2` | 10/10 passed |
| `KAITO_RACER_PAGE_CACHE_PAGES=64` | 10/10 passed |

**All 50 test executions passed.** Coverage includes ABI version, aligned cross-page reads, cached rereads when both pages fit, exact ranges with caching disabled, returned bytes, errors, concurrent C callers, shutdown and reload. These are isolated functional checks, **not** a new model benchmark, exhaustive LRU/concurrency proof, or a race-detector run on the image binary.

### 11.3 Why the test-only commit is different

`54eef8b` changes only the Python test harness; it does not change production Go behavior. The [Dockerfile at that commit](https://github.com/andyzhangx/kaito/blob/54eef8bb75a1be2a6265f16f75bef0255ef732c8/docker/racer-streaming/Dockerfile) runs `go test ./...` and builds the provider in a builder stage, then copies only the `.so` and `check_runtime.py` into the final image and runs the latter's smoke checks.

**The Dockerfile does not run `test_abi.py`, and the final runtime does not package it via those build steps.** Consequently:

- **Feature commit:** new page-cache functionality is present, mapped and functionally verified.
- **Test commit:** its updated tests now pass against the actual image library; this does **not** establish that the image build previously ran them or included that exact test commit in its source checkout.
- Image history matches the final library-copy/runtime-check steps, but no builder logs or exact revision attestation were available.

This round changed no cluster configuration, image, model cache, or source code. Local evidence includes startup logs, object metadata, runtime/image metadata, extracted-library hash/build information and five ABI test logs. Credentials and origin account/container identifiers are excluded from this report.

## 12. December 1 repeat: same image, new 02:31 startup

### 12.1 Identity and measurement controls

This is a **new inference pod**, created at **2026-12-01 02:31:04 UTC**, not a reread of the 01:55 startup. Its inference container started at `02:31:26`; Ready transitioned at `02:35:56`. Final inspection confirmed the same new Pod UID, Ready, and **zero container restarts**.

The following matched the preceding December 1 observation:

- GPU node / SKU: same node, `Standard_NC24ads_A100_v4`.
- Inference image digest: `sha256:e5173229168d85c07cce769fca5e33dfac6b5f84ee7faa405bdc310257e9e777`.
- Mapped provider SHA256: `60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d`.
- Runtime: vLLM `0.32.0+cu129`, RunAI Model Streamer `0.16.0`, PyTorch `2.13.0+cu129`, LMCache `0.5.6`.
- Provider configuration: cache ABI enabled, `KAITO_RACER_MAX_CONCURRENCY=16`, page-count override unset.
- Racer dataplane: same Pod UID and process lifetime, zero restarts; it was not restarted with the inference pod.

Fresh Blob HEAD/property reads confirmed the same **16 shard names, sizes, ETags and last-modified timestamps**, totaling **61,066,575,656 bytes = 56.872680 GiB**. This did not download weight contents or perform new full-file checksum comparisons.

### 12.2 Performance and startup timing

Existing startup logs:

```text
2026-12-01 02:33:02 UTC
[RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 36.58s, 1.6 GiB/s

2026-12-01 02:33:03 UTC
Model loading took 56.93 GiB memory and 43.886516 seconds

2026-12-01 02:34:40 UTC
init engine (profile, create kv cache, warmup model) took 96.36 s (compilation: 44.70 s)
```

```text
Effective CPU-stream throughput = 61,066,575,656 / 2^30 / 36.58
                                = 1.554748 GiB/s = 1.669398 GB/s

vs. previous 35.59 s: +0.99 s, +2.78% streaming time, -2.71% throughput
vs. older 49.05 s:    -25.42% streaming time, +34.09% throughput
```

| Measurement | Previous 01:55 startup | Latest 02:31 startup |
|---|---:|---:|
| RunAI CPU streaming | 35.59 s | **36.58 s** |
| vLLM model loading, including streaming | 43.153926 s | **43.886516 s** |
| Subsequent engine initialization | 96.10 s | **96.36 s** |
| `torch.compile`, included in engine initialization | 45.03 s | **44.70 s** |
| Automatic benchmark/drain phase | 70.1 s | **70.4 s** |
| Container started → Ready | 269 s | **270 s** |
| Pod created → Ready | 292 s | **292 s** |

The latest benchmark's measured request window was **65.5 s**, within its **70.4 s** phase. All benchmark activity was initiated by the application's existing startup lifecycle, not this inspection. The table contains nested timers and must not be summed indiscriminately.

The two same-image runs remain near **1.55–1.60 GiB/s**. The latest 2.71% throughput difference alone does not establish a regression. Relative to historical DACS, latest Racer throughput is **30.95% lower than host-local** and **14.68% lower than cross-node**; these historical comparisons remain uncontrolled.

### 12.3 Cache evidence: deltas across the two inspections

The dataplane retained the **same UID and zero restarts**, allowing its counters to be compared with the earlier post-load snapshot:

| Counter | Increase between snapshots |
|---|---:|
| `racer_requests_total` | 3,609 |
| `racer_delivery_bytes_total` | **61,569,892,136** |
| `racer_disk_hits_total` | **3,678** |
| `racer_memory_hits_total` | 1 |
| `racer_origin_fills_total` | **0** |
| `racer_peer_hits_total` | 0 |
| `racer_request_errors_total` | **0** |

Model payload residency remains **61,066,575,656 bytes** on the NVMe-backed cache. Delivered bytes increased by **1.008242×** one model's file size: an excess of **480 MiB**, or **30 × 16 MiB pages / approximately 0.824%**. This is compatible with a full cached model load plus a small amount of additional range/page traffic; the exact cause of the excess is not proven.

**These deltas cover the interval between inspections, not an isolated 36.58-second loading window.** Other diagnostic pods exist on the node. They support warm same-node cache reuse and no recorded new origin fills, but do not establish a precise per-load hit ratio, physical SSD bandwidth, or attribution of every extra byte. Do not divide the aggregate delivery delta by 36.58 s as a measured bandwidth.

### 12.4 Interpretation and limits

- The **provider-local page cache is per process**: rebuilding the inference pod does not preserve it. Its default approximately **1 GiB** capacity also cannot retain the whole **56.87 GiB** model. Local reuse of overlapping reads is different from the persistent-on-node Racer NVMe cache, which survived this restart.
- A second inference startup therefore should not be assumed to load the entire model from the previous process's RAM. Disk-hit increases support continued use of the backing-cache path.
- Startup remains **292 s**; compilation still took **44.70 s** and the benchmark/drain phase **70.4 s**. The pod has no dedicated persistent mount at `/root/.cache/vllm`; the logs confirm compilation work occurred again, but do not explain every second of startup.
- This comparison holds image/library/provider settings constant, unlike the earlier old/new-image comparison. It still lacks repeated controlled runs, isolated counter windows and a page-cache-disabled control, so it does not prove the optimization's causal contribution or a statistically significant regression.
- This inspection initiated **no pod restart, cache flush/prewarm, weight-range probe, model reload, new inference benchmark or cluster configuration change**. Existing state/logs/diagnostics and Blob metadata only were read. No new actual-image ABI tests were run in this repeat; section 11 retains the earlier verification.

## 13. Performance tuning procedure: 8-CPU / 64-concurrency configuration

**Status: procedure retained; the combined configuration has now been observed once (section 14), not validated as a repeatable improvement.** The 35.59 s and 36.58 s results used a **2-CPU sidecar limit and provider concurrency 16**; the later 35.18 s result used **8 CPU and `KAITO_RACER_MAX_CONCURRENCY=64`**. This report update itself does not modify KAITO source, rebuild an image, roll a pod, or run a benchmark.

### 13.1 Exact code changes and where they take effect

Both generated settings are in [`internal/inference/modelstreaming/racer.go`](https://github.com/andyzhangx/kaito/blob/54eef8bb75a1be2a6265f16f75bef0255ef732c8/internal/inference/modelstreaming/racer.go#L175-L208), verified against the pinned PoC revision `54eef8b`.

**Provider concurrency: change the injected value at line 182 from `"16"` to `"64"`:**

```go
"KAITO_RACER_MAX_CONCURRENCY": "64",
```

This environment variable belongs to the **main inference container**, not the Racer sidecar. The controller removes and replaces this owned variable, so adding a competing value elsewhere does not reliably override it. The provider already [accepts 1–64 and uses the value for its request limit and HTTP connections](https://github.com/andyzhangx/kaito/blob/54eef8bb75a1be2a6265f16f75bef0255ef732c8/tools/racer-cache-provider/provider.go#L80-L95). There is no need to change its validation ceiling or rebuild the provider `.so` merely to use 64. Its standalone fallback of 16 can remain unchanged when the controller explicitly injects 64.

**Sidecar CPU: change only `Limits` CPU at line 205 from `"2"` to `"8"`:**

```go
Limits: corev1.ResourceList{
    corev1.ResourceCPU:    resource.MustParse("8"),
    corev1.ResourceMemory: resource.MustParse("512Mi"),
},
```

This is the **`racer-object` restartable init sidecar**, under `spec.initContainers`, not the inference container's CPU limit. Leave the existing CPU request `100m`, memory request `128Mi`, and memory limit `512Mi` unchanged for this two-setting experiment. Raising CPU limit allows more CPU but **does not reserve eight cores**; under contention, separately evaluate a higher CPU request and node capacity. Do not silently combine that scheduling change with the first measurement.

The relevant generated Pod template fields are:

```text
spec.template.spec.initContainers[name=racer-object].resources.limits.cpu = "8"
spec.template.spec.containers[name=racer-model].env[name=KAITO_RACER_MAX_CONCURRENCY].value = "64"
```

The bracket notation above describes fields; it is **not** JSON Patch or a complete manifest. `racer-model` is the container name in this test workload; identify the main container if applying the method elsewhere.

**Making this effective:** update/review the generator and its tests, build and deploy the changed KAITO workspace controller, then verify the reconciled workload template. Inspect its update strategy and perform any required rollout only in an approved test window. Environment changes do not alter an already initialized provider process. Manually patching a managed StatefulSet may be reverted by reconciliation; changing the inference image alone does not change these controller-generated settings. Keep the inference image digest fixed for the initial A/B comparison.

### 13.2 Secondary knobs: change independently

| Knob | Current evidence / valid range | Suggested experiment | Important distinction |
|---|---|---|---|
| `racer-object` CPU limit | Baseline **2 CPU**; section 14 observed **8 CPU** | Repeat 8 CPU; 4 is an optional intermediate step | Inspect CPU usage/throttling during loading; a higher limit helps only if CPU availability is limiting |
| `KAITO_RACER_MAX_CONCURRENCY` | Baseline **16**; section 14 observed **64**; accepts **1–64** | Repeat 64, optionally test 32 separately | Governs provider request admission plus `MaxConnsPerHost` and idle connection capacity |
| `RUNAI_STREAMER_CONCURRENCY` | Not explicitly set in the observed Pod environment | Explicit **32 or 64** after checking the effective loader configuration | Upstream producer concurrency is separate from the provider ceiling; the Pod environment alone may not reveal runtime loader overrides |
| `KAITO_RACER_PAGE_CACHE_PAGES` | Default **64**; accepts **0–1024** | **128**, then **256**; 500 is an optional capacity comparison | 64/128/256 pages correspond to 1/2/4 GiB; 500 pages equal 8000 MiB, but do not reproduce DACS's policy or per-file limit |
| `RUNAI_STREAMER_CHUNK_BYTESIZE` | Not explicitly set; recognized by the installed core/Azure native libraries | Separate **3, 16, 32 MiB** trials if warranted | Verify actual request sizes and counts; this is not Racer's fixed storage-page size and larger is not necessarily faster |

Current vLLM accepts `concurrency` in its model-loader extra configuration, for example:

```text
--model-loader-extra-config '{"concurrency":64}'
```

This sets `RUNAI_STREAMER_CONCURRENCY`; merge it with existing extra-config fields rather than replacing them blindly. Keep the effective upstream setting constant while first isolating sidecar/provider changes.

Do **not** change [`racerPageBytes = 16 << 20`](https://github.com/andyzhangx/kaito/blob/54eef8bb75a1be2a6265f16f75bef0255ef732c8/tools/racer-cache-provider/pagecache.go#L22-L31) as a casual tuning knob: it corresponds to Racer's backend page granularity. Complete interior pages already read directly into the caller buffer; partial boundary pages use the local cache. Increasing local capacity does not automatically accelerate every byte of the 56.87 GiB model.

`RUNAI_STREAMER_MEMORY_LIMIT` is a separate Streamer buffer budget, not the page cache. The inspected package's normal limited-buffer default is **40,000,000,000 bytes**; loader/distributed modes can override it. Do not increase it, set it to unlimited, or expand the page cache without checking total memory headroom. Timeout/retry increases are error-handling changes, not a normal-path throughput optimization. Shortening startup benchmarks or changing CUDA graph behavior must be evaluated separately from weight-read throughput.

### 13.3 Controlled experiment matrix

The combined 8/64 configuration was observed once in section 14; intermediate runs and repetitions are still needed to identify which change helps. Suggested sequence:

| Run | Sidecar CPU limit | Provider concurrency | Page-cache pages | Upstream Streamer setting | Purpose |
|---|---:|---:|---:|---|---|
| Baseline | 2 | 16 | 64 | Record and hold current effective value | Reproduce the original 2/16 configuration |
| CPU-only | 8 | 16 | 64 | Same as baseline | Isolate sidecar CPU effect |
| Requested target | 8 | 64 | 64 | Same as baseline | Isolate provider concurrency after CPU change |
| Producer alignment, if needed | 8 | 64 | 64 | Explicit 64 | Check whether upstream concurrency is limiting |
| Capacity trial | Hold prior settings | Hold prior settings | 128, then 256 | Hold prior settings | Isolate additional page-cache capacity |

For each configuration, run at least **three controlled repetitions**, preferably interleaving baseline and candidate runs. Keep the same inference image digest, model object versions, GPU node, resource placement and backing-cache state. A fresh inference process resets its local page cache, while the Racer dataplane/cache should remain alive for an equivalent warm-backing-cache comparison. Record any other traffic; do not silently mix cold-cache and warm-cache results.

Capture the following **immediately before and after each load**, not just at arbitrary inspection times:

- Pod UID, image digest, provider hash, effective variables/resources and dataplane identity/restart count.
- RunAI CPU-stream time and exact file-byte denominator; report individual runs, median and spread. Keep model-load and creation-to-Ready timings separate.
- Racer request/delivery-byte deltas, disk/memory hits, origin fills and errors. Isolate other traffic before attributing these deltas to one load.
- Sidecar and inference CPU usage, CPU throttling, memory peak/OOMs, node pressure and available NVMe I/O metrics. A post-startup idle `kubectl top` snapshot does not measure loading-time utilization.
- Actual HTTP Range/request sizes, effective concurrency and read latency where instrumentation permits. A concurrency ceiling of 64 does not prove 64 reads were active.

Verify the **new** Pod has CPU limit 8 on `racer-object` and provider concurrency 64 in the main container, rather than only checking edited source. Increasing concurrency/capacity may increase transient memory or contention; stop and investigate errors, OOMs, heavy throttling or regressions, and restore the baseline through the same controlled deployment process. Do not bypass cache integrity, endpoint/authentication restrictions, health checks or other safeguards to improve timing.

**No numerical gain is promised for 8 CPU / 64 concurrency.** Accept the change only after repeated measurements improve the intended metric without unacceptable errors, memory growth or resource contention.

## 14. December 1 tuned run: CPU limit 2 → 8, provider concurrency 16 → 64

### 14.1 Confirmed configuration and unchanged controls

Read-only evidence collected around **2026-12-01 03:40 UTC** captured a new `racer-model-0` pod created at **03:31:41 UTC**. The inference container started at **03:31:57**, and the pod became Ready at **03:36:39**, with **zero inference-container restarts** at inspection. These are historical startup observations, not a new benchmark run during report publication.

| Setting | Original value (01:55 and 02:31 runs) | Tuned value (03:31 run) |
|---|---|---|
| `racer-object` CPU limit, `spec.initContainers[].resources.limits.cpu` | **2 CPU** | **8 CPU** |
| Main-container `KAITO_RACER_MAX_CONCURRENCY` | **16** | **64** |
| `racer-object` CPU request | `100m` | `100m` (unchanged) |
| `racer-object` memory request / limit | `128Mi` / `512Mi` | `128Mi` / `512Mi` (unchanged) |
| Main-container CPU / memory requests | Not set | Not set (unchanged) |
| Main-container CPU / memory limits | Not set | Not set (unchanged) |
| Main-container GPU request / limit | 1 / 1 | 1 / 1 (unchanged) |
| `KAITO_RACER_PAGE_CACHE_PAGES` | Unset (provider default 64 pages) | Unset (unchanged) |

The main container's Pod environment and the loaded EngineCore process both showed **`KAITO_RACER_MAX_CONCURRENCY=64`**. The sidecar limit was verified on the actual pod, not inferred from source. An 8-CPU limit is a ceiling, not an eight-core reservation; the CPU request remains `100m`. A concurrency ceiling of 64 does not establish that 64 reads were simultaneously active.

**Correction to the preliminary interpretation:** the main container's former **20 CPU / 64 GiB requests were already absent in both earlier December 1 pod snapshots**. Their absence is **not a new change in this 03:31 run** and must not be presented as an additional difference from the 35.59 s / 36.58 s baselines.

The GPU node and SKU (`Standard_NC24ads_A100_v4`), inference image digest (`sha256:e5173229168d85c07cce769fca5e33dfac6b5f84ee7faa405bdc310257e9e777`), mapped provider SHA256 (`60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d`), and runtime versions matched section 12. The Racer dataplane retained the same Pod UID and zero restarts. Fresh Blob metadata checks matched all **16 shard names, sizes, ETags and last-modified timestamps**, totaling **61,066,575,656 bytes**; no full weight-content checksum was performed.

### 14.2 Measured loading and startup performance

Existing startup logs:

```text
2026-12-01 03:33:33 UTC
[RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 35.18s, 1.6 GiB/s

2026-12-01 03:33:35 UTC
Model loading took 56.93 GiB memory and 42.666688 seconds

2026-12-01 03:35:11 UTC
init engine (profile, create kv cache, warmup model) took 96.88 s (compilation: 45.20 s)
```

| Measurement | 01:55 baseline (2 / 16) | 02:31 baseline (2 / 16) | 03:31 tuned (8 / 64) |
|---|---:|---:|---:|
| RunAI streaming into CPU memory | 35.59 s | 36.58 s | **35.18 s** |
| Effective CPU-stream throughput | 1.598 GiB/s | 1.555 GiB/s | **1.617 GiB/s** |
| vLLM model loading, including streaming | 43.153926 s | 43.886516 s | **42.666688 s** |
| Subsequent engine initialization | 96.10 s | 96.36 s | **96.88 s** |
| Compilation, included in engine initialization | 45.03 s | 44.70 s | **45.20 s** |
| Container started → Ready | 269 s | 270 s | **282 s** |
| Pod created → Ready | 292 s | 292 s | **298 s** |

```text
Effective CPU-stream throughput = 61,066,575,656 / 2^30 / 35.18
                                = 1.616620 GiB/s = 1.735832 GB/s
vs. 36.58 s baseline: 1.40 s less streaming time; throughput +3.98%
vs. 35.59 s baseline: 0.41 s less streaming time; throughput +1.17%
```

The `56.93 GiB memory` line describes memory consumption, not the file-byte denominator. These are nested timers: do not add streaming to model-loading time, or compilation to engine-initialization time. The small streaming reduction did **not** shorten creation-to-Ready, which increased by **6 seconds**; this observation does not isolate the cause of the startup difference.

### 14.3 Cache evidence and comparison limits

Between the section 12 and section 14 inspection snapshots, the same dataplane's counters increased as follows:

| Counter | Increase between snapshots |
|---|---:|
| `racer_requests_total` | 3,609 |
| `racer_delivery_bytes_total` | **61,569,892,136** |
| `racer_disk_hits_total` | **3,679** |
| `racer_memory_hits_total` | 0 |
| `racer_origin_fills_total` | **0** |
| `racer_request_errors_total` | **0** |

The cache still reported **61,066,575,656 bytes** resident. Delivery increased by one model's file size plus **480 MiB**. These are **broad inspection-interval deltas, not an isolated 35.18-second load window**; other traffic may be included. They support reuse of the populated same-node cache with no recorded new origin fills, but do not prove a precise per-load hit ratio or physical NVMe bandwidth. Metadata HEAD requests to Blob are separate from Racer origin-fill counters.

**Interpretation:** the combined 8-CPU / 64-concurrency setting produced **35.18 s**, versus **35.59–36.58 s** for the two 2-CPU / 16-concurrency observations. There is no demonstrated large step-change, and a single tuned run cannot establish statistical significance or separate CPU-limit effects from concurrency effects. No controlled CPU-only run or loading-window CPU/throttling trace was captured. Use the repeated, interleaved experiments in section 13 before attributing a causal gain.

Historical DACS remains **2.251 GiB/s host-local / 1.822 GiB/s cross-node**, approximately **1.39× / 1.13×** this tuned Racer rate. Those observations are not controlled product comparisons. This inspection/publication initiated **no pod restart, model reload, cache flush/prewarm, new inference benchmark, or cluster configuration change**, and did not rerun the earlier ABI tests.

## 15. December 1 follow-up: CPU request 100m → 4, then page cache 64 → 256

These are observations of existing successful startups, not new benchmarks initiated by this investigation. Inspection was read-only: no Pod restart, model reload, cache warm-up/flush, or cluster configuration change. The two follow-ups below separate the **sidecar CPU request change** from the later **effective provider page-cache change**.

### 15.1 Actual parameter changes

| Setting | 03:31 startup (§14) | 08:40 startup | 09:00 startup |
|---|---|---|---|
| `racer-object` CPU request | 100m | **4** | 4 |
| `racer-object` CPU limit | 8 | 8 | 8 |
| `racer-object` memory request / limit | 128Mi / 512Mi | 128Mi / 512Mi | 128Mi / 512Mi |
| `KAITO_RACER_MAX_CONCURRENCY` | 64 | 64 | 64 |
| `KAITO_RACER_PAGE_CACHE_PAGES`, Pod and EngineCore | Unset: fallback 64 | **Unset: fallback 64, not 256** | **256, explicitly set** |
| Nominal provider page-cache capacity, 16 MiB/page | 1 GiB | 1 GiB | **4 GiB** |
| Main-container CPU/memory requests and limits | Unset | Unset | Unset |

The earlier **CPU limit 2 → 8 / concurrency 16 → 64** change belongs to section 14; it was not changed again in these follow-ups. The 08:40 run only shows the CPU request increase among the listed tuning parameters. Despite a controller-source change to inject 256 pages, the variable was still absent from both the Pod and actual EngineCore environment at 08:40. **Do not label that run a 256-page experiment.** At 09:00, both environments explicitly contained `KAITO_RACER_PAGE_CACHE_PAGES=256`. Compared with 08:40, resources matched for every container and this was the only container-environment difference.

The inference image digest remained `sha256:e5173229168d85c07cce769fca5e33dfac6b5f84ee7faa405bdc310257e9e777`; the mapped provider library SHA256 remained `60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d`. The same binary supports the environment override, so an unchanged hash does not mean the override was ineffective. The GPU node/SKU (`Standard_NC24ads_A100_v4`) and runtime versions were unchanged. All 16 model object sizes, ETags, and last-modified timestamps matched across these inspections; metadata equality is not a full-content checksum.

Nominal page-cache capacity is per process, not an RSS limit or proof that every page slot was occupied. The main container's absent CPU/memory requests were already documented before section 14, not newly removed in either follow-up.

### 15.2 Measured loading and startup performance

All startup timestamps are UTC on December 1, 2026. Throughput uses **61,066,575,656 bytes / 2^30 = 56.872680463 GiB**, not the tensor-only index size or the model-loading memory-consumption figure.

| Measurement | 03:31 startup | 08:40 startup | 09:00 startup |
|---|---:|---:|---:|
| RunAI streaming into CPU memory | 35.18 s | **41.57 s** | **44.34 s** |
| Effective CPU-stream throughput | 1.616620 GiB/s | **1.368118 GiB/s** | **1.282650 GiB/s** |
| Decimal throughput | 1.735832 GB/s | 1.469006 GB/s | 1.377234 GB/s |
| vLLM model loading, includes streaming | 42.666688 s | 48.915964 s | 51.890448 s |
| Subsequent engine initialization | 96.88 s | 98.21 s | 97.21 s |
| Compilation, included in engine initialization | 45.20 s | 45.97 s | 45.40 s |
| Pod created | 03:31:41 | 08:40:54 | 09:00:10 |
| Inference container started | 03:31:57 | 08:41:16 | 09:00:32 |
| Pod Ready | 03:36:39 | 08:45:57 | 09:05:12 |
| Creation-to-Ready | 298 s | 303 s | 302 s |
| Container-to-Ready | 282 s | 281 s | 280 s |

Both follow-up Pods were Ready with zero inference-container restarts at their inspections. Nested timers must not be added as independent startup phases.

- **08:40 versus 03:31:** streaming took **6.39 s / 18.16% longer** and effective throughput was **15.37% lower**. The increased CPU request does not establish a causal slowdown; requests affect placement/admission and CPU weight under competition, not a guaranteed speedup.
- **09:00 versus 08:40 (closest parameter comparison):** streaming took **2.77 s / 6.66% longer** and throughput was **6.25% lower** after the effective page count changed 64 → 256. vLLM loading increased by **2.974484 s**, but creation-to-Ready decreased by one second. Streaming performance alone does not determine total startup time.
- **09:00 versus 03:31:** streaming took **9.16 s / 26.04% longer**, and throughput was **20.66% lower**. This comparison also changes the CPU request and is less closely matched.
- Historical DACS host-local/cross-node rates are **1.76× / 1.42×** the 09:00 Racer rate. These historical observations are not controlled product benchmarks.

### 15.3 Cache and resource evidence

The Racer dataplane kept the same Pod UID and zero restarts across the three inspections. Its reported resident model bytes stayed **61,066,575,656**.

| Counter increase | 03:40 → 08:46 inspection interval | 08:46 → 09:08 inspection interval |
|---|---:|---:|
| Requests | 3,610 | 3,607 |
| Delivery bytes | 61,586,669,352 | 61,536,337,704 |
| Delivery above one model's file size | 496 MiB | 448 MiB |
| Disk hits | 3,679 | 3,677 |
| Memory hits | 1 | 0 |
| Origin fills | **0** | **0** |
| Request errors | **0** | **0** |

These **broad inspection-interval deltas are not isolated 41.57-second or 44.34-second loading windows**. They support reuse of the populated local cache without recorded origin fills, but cannot establish a precise per-load hit ratio, disk-only service, physical NVMe bandwidth, or exclusive attribution of additional traffic. They are backend/dataplane counters, **not provider-local page-cache hit metrics**. There is no demonstrated large backend-request reduction, but nonisolated intervals prevent exact attribution. Diagnostic Blob HEAD requests were metadata-only and separate from origin-fill counters.

At the captured cAdvisor snapshots, `racer-object` had **zero CPU-throttled periods and zero throttled seconds** (333 CFS periods for 08:40; 360 for 09:00). The main container had no CPU quota and no recorded cgroup OOM events. These are cumulative snapshots, not load-window traces, and do not rule out transient CPU scheduling or I/O contention.

The main-container cgroup lifetime memory peak increased **41.404 → 44.461 GiB**, approximately **+3.057 GiB**. This is consistent with the direction and scale of the configured cache expansion, but includes loading, initialization and the existing startup benchmark. It is **not exact provider-cache allocation, an isolated loading peak, or GPU memory usage**.

### 15.4 Interpretation and next experiment

**The 256-page setting reached the workload, and this single observed load did not improve.** Do not conclude that a larger cache universally causes slower loading: there were no randomized/interleaved repeats or isolated loading-window traces. The 08:40 slowdown occurred while the provider still used 64 pages and must not be attributed to the 256-page setting.

Before increasing memory further, compare **64 → 256 → 64 pages**, with at least three observations per setting, keeping CPU request/limit **4/8**, provider concurrency **64**, image/model/node, and backend cache state fixed. Record provider page-cache hits/misses/evictions, backend request/byte deltas, CPU/allocation/GC behavior, and NVMe latency/throughput specifically during each loading window. No rollback or deployment was performed by this inspection.

The earlier ABI-test results remain historical; no ABI tests were rerun in these follow-ups. Raw Pod specifications, runtime inspection files and credentials remain local and are not published with this report.

## 16. December 1 latest startup: page cache restored from 256 to 64

### 16.1 Scope and finding

Read-only live inspection found a **new 09:27 startup**, not the previously inspected 09:00 Pod. The current Pod was created at **09:27:11 UTC**, inference container started **09:27:32**, and Ready transitioned at **09:32:13**. Creation-to-Ready was **302 s**; inference-container-to-Ready **281 s**. Initial and final snapshots agree on Pod identity, Ready=True and zero restarts for all three containers. The new startup happened before inspection; this analysis did not trigger it.

**The page-cache override has been removed: actual EngineCore PID 210 has `KAITO_RACER_PAGE_CACHE_PAGES` unset, so the verified unchanged provider uses its default 64 pages (nominal 1 GiB), not the preceding 256 pages (4 GiB). CPU stream time is 45.76 s, slower than both prior observations.**

No restart, model reload, prewarm, cache flush, benchmark invocation, or cluster modification was performed. Existing startup benchmark output was read only. Raw infrastructure evidence and credentials are not published.

### 16.2 Exact current configuration and comparison

| Setting | Earlier 03:31 run | 08:40 run | 09:00 run | Current 09:27 run |
|---|---|---|---|---|
| `racer-object` CPU request / limit | 100m / 8 | 4 / 8 | 4 / 8 | **4 / 8** |
| `racer-object` memory request / limit | 128Mi / 512Mi | 128Mi / 512Mi | 128Mi / 512Mi | **128Mi / 512Mi** |
| Provider max concurrency | 64 | 64 | 64 | **64** |
| Page-cache environment in Pod/EngineCore | Unset | Unset | 256 | **Unset** |
| Effective provider cache capacity | 64 pages / 1 GiB | 64 pages / 1 GiB | 256 pages / 4 GiB | **64 pages / 1 GiB** |

Across 09:00 and 09:27, all container resources, images, commands and arguments match; the only container environment change is removal of `KAITO_RACER_PAGE_CACHE_PAGES=256`. Main-container CPU/memory requests and limits remain unset, with one GPU requested/limited. EngineCore has `KAITO_RACER_MAX_CONCURRENCY=64`, Azure cache provider enabled, and the expected mapped provider library. `RUNAI_STREAMER_CONCURRENCY`, `RUNAI_STREAMER_CHUNK_BYTESIZE`, and `RUNAI_STREAMER_MEMORY_LIMIT` are all unset; provider concurrency 64 must not be mislabeled as an explicit RunAI concurrency override.

Same GPU node and SKU (`Standard_NC24ads_A100_v4`), inference image digest `sha256:e5173229168d85c07cce769fca5e33dfac6b5f84ee7faa405bdc310257e9e777`, and provider SHA256 `60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d`. Versions match: vLLM 0.32.0+cu129, RunAI Model Streamer 0.16.0, PyTorch 2.13.0+cu129, LMCache 0.5.6. Controls matching does not prove isolation from other node/storage activity.

### 16.3 Model denominator, timings and normalized comparison

Blob HEAD-only checks reconfirmed all 16 model shard names, sizes, ETags and last-modified timestamps against the preceding inspection. Total **61,066,575,656 bytes = 56.8726804629 GiB**; 18,867 weights. This is metadata identity, not a full-content checksum. The index's tensor-only total of 61,064,245,248 bytes omits safetensors headers and is not the selected file-byte denominator. The vLLM **56.93 GiB memory** figure is memory consumption, not file size.

```text
2026-12-01T09:29:18.683481695Z [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 45.76s, 1.2 GiB/s
2026-12-01T09:29:20.317255145Z Model loading took 56.93 GiB memory and 53.005187 seconds
2026-12-01T09:30:58.337148394Z init engine (profile, create kv cache, warmup model) took 97.99 s (compilation: 45.81 s)
```

Normalized effective stream throughput = `61,066,575,656 / 2^30 / 45.76` = **1.242847 GiB/s = 1.334497 GB/s**. RunAI streaming is nested within model loading; compilation is nested within subsequent engine initialization. Do not add these nested timers as independent phases.

| Observation | CPU stream | Effective GiB/s | vLLM model loading | Subsequent engine init |
|---|---:|---:|---:|---:|
| Earlier Dec 1 03:31, 64 pages, request 100m | 35.18 s | 1.617 | 42.666688 s | 96.88 s |
| Dec 1 08:40, 64 pages, request 4 | 41.57 s | 1.368 | 48.915964 s | 98.21 s |
| Dec 1 09:00, 256 pages, request 4 | 44.34 s | 1.283 | 51.890448 s | 97.21 s |
| **Dec 1 09:27, 64 pages, request 4** | **45.76 s** | **1.243** | **53.005187 s** | **97.99 s** |
| Historical DACS host-local | 25.26 s | 2.251 | — | — |
| Historical DACS cross-node | 31.21 s | 1.822 | — | — |

- Versus 09:00: **+1.42 s / +3.20%** streaming time; **-3.10%** throughput. Model loading +1.114739 s. Creation-to-Ready remains 302 s.
- Versus same-settings 08:40 observation: **+4.19 s / +10.08%** streaming time; **-9.16%** throughput.
- Versus the earlier 35.18 s run: **+10.58 s / +30.07%** streaming time; **-23.12%** throughput. Sidecar CPU request differs (100m versus 4), so this is not a one-variable comparison.
- Historical DACS host-local/cross-node effective throughput is **1.812× / 1.466×** current Racer. Historical DACS comparisons are not controlled product benchmarks.

### 16.4 Cache and CPU/memory evidence

The Racer dataplane Pod retains the same UID and zero restarts across 09:08 and this inspection. Backend counters over that broad inspection interval changed as follows:

| Counter | Delta |
|---|---:|
| Requests | 3,609 |
| Delivery bytes | 61,569,892,136 |
| Disk hits | 3,679 |
| Memory hits | 0 |
| Origin fills | **0** |
| Request errors | **0** |

Disk-resident cache payload remains **61,066,575,656 bytes**. Delivery grew by one model plus **480 MiB**. These support reuse of the populated local cache without recorded origin fills/errors. They are **not an isolated 45.76-second load window**, a precise cache-hit ratio, provider-local cache metrics, or measured physical NVMe bandwidth. Counters operate at different granularities; disk hits exceeding request count is not a valid hit-ratio formula. Do not divide broad-interval delivered bytes by the stream timer as measured bandwidth.

Main-container lifetime cgroup peak is **44,474,335,232 bytes = 41.419952 GiB**, down from **44.460995 GiB** in the 256-page Pod (about **3.041 GiB** lower), close to the prior 64-page run's 41.404 GiB. This direction/scale is consistent with the nominal cache-capacity reduction, not a direct measurement of provider occupancy. Peaks include initialization and the workload's existing startup benchmark, not only weight loading; they are host/container memory, not GPU memory. No OOM events.

Current sidecar cumulative cAdvisor values are **385 CFS periods, zero throttled periods, zero throttled seconds**, and 17.680728 CPU-seconds used. These are lifetime snapshots, not load-window traces. Main-container cgroup has unlimited CPU quota (`max 100000`), CPU weight 1, and no throttling recorded. Absence of quota throttling does not exclude CPU scheduling contention, low share under contention, memcpy/GC, storage latency, or other node activity. No load-window node CPU trace was collected, so neither CPU nor NVMe/NIC is established as the bottleneck.

### 16.5 Interpretation

The observed sequence at sidecar CPU request/limit 4/8 and provider concurrency 64 is **64 pages → 256 pages → 64 pages**, with stream times **41.57 → 44.34 → 45.76 s**. Returning to 64 pages did **not** restore the earlier time. Therefore the earlier slowdown cannot responsibly be attributed solely to the 256-page cache. Sequential drift/run-to-run variation or another uncontrolled factor is plausible, but not diagnosed. There is only one 256-page observation and two sequential 64-page observations; this is not a replicated randomized experiment or evidence of statistical significance.

Before further tuning, obtain multiple interleaved repetitions with fixed image/model/node, requests/limits, provider concurrency and backend cache state, capturing aligned provider cache hit/miss/eviction, backend requests/bytes, CPU utilization/throttling/scheduling, and NVMe latency/throughput. No such experiment or rollback was performed here.

## 17. December 1, 12:03 startup: unchanged settings, 42.61-second streaming

This read-only inspection, completed at **12:24:36 UTC on December 1, 2026**, observed a **new Pod created at 12:03:52**, not another inspection of the 09:27 startup. CPU streaming took **42.61 s**, or **1.334726 GiB/s / 1.433151 GB/s** using the HEAD-verified **61,066,575,656-byte** model size. No cluster changes, restarts, reloads, cache warmup/flush, new benchmarks, or weight-payload reads were performed; weight-object checks used HEAD metadata only. The existing startup was observed, not triggered.

### 17.1 Startup timeline

| Event | UTC time or duration |
|---|---|
| Pod created | 12:03:52 |
| Inference container started | 12:04:08 |
| RunAI CPU stream completed | 12:05:52.422515501; **42.61 s** |
| vLLM model loading completed | 12:05:54.144009273; **49.910578 s** |
| Subsequent engine initialization completed | 12:07:31.370367580; **97.19 s** |
| Compilation, nested in engine initialization | **45.49 s** |
| Pod Ready | 12:08:50 |
| Creation-to-Ready | **298 s** |
| Inference-container-start-to-Ready | **282 s** |

Initial and final Pod identities agree; Ready=True and all three containers have zero restarts. Relative to 09:27, model loading is 3.094609 s shorter, engine initialization 0.80 s shorter, and creation-to-Ready 4 s shorter. Container-start-to-Ready is 1 s longer (282 versus 281), because time before the inference container started differs (16 versus 21 s). Streaming is nested inside model loading, and compilation is nested inside engine initialization; do not sum nested timers.

Exact relevant log excerpts:

```text
2026-12-01T12:05:52.422515501Z [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 42.61s, 1.3 GiB/s
2026-12-01T12:05:54.144009273Z Model loading took 56.93 GiB memory and 49.910578 seconds
2026-12-01T12:07:31.370367580Z init engine (profile, create kv cache, warmup model) took 97.19 s (compilation: 45.49 s)
```

### 17.2 Current runtime and baseline controls

- Actual EngineCore **PID 210** maps `/opt/kaito/racer/libkaito_racer_cache.so`; SHA256 **60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d**, identical to the previously verified 64-page-default provider.
- `KAITO_RACER_PAGE_CACHE_PAGES` is **unset** in the Pod and actual EngineCore environment: effective capacity is the unchanged provider's **64-page default**, not 256.
- `KAITO_RACER_MAX_CONCURRENCY=64`; Azure cache enabled and library path correct. `RUNAI_STREAMER_CONCURRENCY`, `RUNAI_STREAMER_CHUNK_BYTESIZE`, and `RUNAI_STREAMER_MEMORY_LIMIT` are all unset. Provider concurrency must not be presented as an explicit RunAI concurrency override.
- `racer-object` CPU request/limit **4/8**, memory request/limit **128Mi/512Mi**. Main-container CPU/memory requests and limits are unset; GPU request/limit is one.
- All three containers' image, resources, command, arguments and environment match the 09:27 Pod.
- Same GPU node, SKU **Standard_NC24ads_A100_v4**, and inference image digest **sha256:e5173229168d85c07cce769fca5e33dfac6b5f84ee7faa405bdc310257e9e777**.
- Runtime versions unchanged: **vLLM 0.32.0+cu129; RunAI Model Streamer 0.16.0; PyTorch 2.13.0+cu129; LMCache 0.5.6**.
- Sixteen shard names, object sizes, ETags and last-modified timestamps match the previous inspection. Total **61,066,575,656 bytes = 56.8726804629 GiB**; index has **18,867 weights**. Metadata identity is not a full-content checksum. The index's tensor-only total (61,064,245,248 bytes) excludes headers; vLLM's 56.93 GiB memory is not file size.

### 17.3 Comparison with fresh master report

Reference: https://github.com/andyzhangx/demo/blob/master/llm/distributed-cache/racer-test-result.md

At collection time, the reference report blob was `c63dd5a8ccb68c03f748f494732a5419850322c2`, whose summary and sections 15–16 included the 09:27 startup as latest. The comparison below uses that baseline; this section now records the 12:03 observation.

| Startup / configuration | CPU streaming | Exact-denominator GiB/s | Current time change |
|---|---:|---:|---:|
| Dec 1 03:31; request 100m, limit 8, concurrency 64, pages 64 | 35.18 s | 1.617 | +21.12% |
| Dec 1 08:40; request 4, limit 8, concurrency 64, pages 64 | 41.57 s | 1.368 | +2.50% |
| Dec 1 09:00; request 4, limit 8, concurrency 64, pages 256 | 44.34 s | 1.283 | -3.90% |
| Dec 1 09:27; request 4, limit 8, concurrency 64, pages 64 | 45.76 s | 1.243 | **-6.88%** |
| **Dec 1 12:03; request 4, limit 8, concurrency 64, pages 64** | **42.61 s** | **1.335** | — |
| Historical DACS host-local | 25.26 s | 2.251 | +68.69% |
| Historical DACS cross-node | 31.21 s | 1.822 | +36.53% |

Closest previous configuration is 09:27: unchanged settings, new Pod, and 42.61 versus 45.76 s. The same-settings 08:40 run was still **1.04 s / 2.50% faster in elapsed streaming time** (current throughput 2.44% lower). Relative to 03:31, current time is **7.43 s / 21.12% longer** and throughput **17.44% lower**; CPU request differs, so it is not a one-variable comparison. Historical DACS host-local/cross-node effective throughput is **1.687× / 1.365×** current Racer, not a controlled product benchmark.

### 17.4 Cache evidence and limits

The Racer dataplane retains the same UID and zero restarts since the 09:38 inspection, and remains colocated on the inference GPU node. Hardware diagnostics still show one claimed local NVMe raw device and no active RDMA rails.

Across the broad interval between that prior inspection and this capture:

| Counter | Delta |
|---|---:|
| Requests | 3,609 |
| Delivery bytes | 61,569,892,136 |
| Disk hits | 3,679 |
| Memory hits | 0 |
| Origin fills | **0** |
| Request errors | **0** |

Disk-resident cache payload remains **61,066,575,656 bytes**, exactly the model file-byte denominator. Delivery increased by one complete model plus **480 MiB**. These counters support reuse of populated disk cache without recorded origin fills/errors. They are **not aligned to the 42.61-second load window**, not provider-local page-cache counters, not a precise cache-hit ratio, and not measured physical NVMe throughput. Disk hits and requests have different granularity; disk hits exceeding requests does not imply a valid >100% ratio. Do not divide broad-window delivery bytes by streaming time as a bandwidth measurement.

### 17.5 CPU and memory evidence

- Main-container lifetime cgroup memory peak: **44,479,283,200 bytes = 41.424561 GiB**; comparable to 09:27's **41.419952 GiB**. This is host/container memory, not GPU memory or measured provider occupancy. It spans startup and the existing workload, not just weight streaming. No OOM events.
- Main cgroup: CPU quota `max 100000`, CPU weight **1**, zero recorded throttled periods/time.
- Sidecar lifetime cAdvisor: **390 CFS periods**, **zero throttled periods**, **zero throttled seconds**, **17.936519 CPU-seconds**, memory max **35,786,752 bytes = 34.128906 MiB**.
- These are cumulative snapshots, not load-window utilization traces. No quota throttling does not exclude CPU contention/scheduling, memcpy, GC, storage latency, or other node activity. The sidecar's 4-CPU request does not reserve CPU exclusively for the main EngineCore process. No specific CPU/NVMe/network bottleneck is established.

### 17.6 Interpretation

At fixed sidecar request/limit 4/8 and provider concurrency 64, observed page counts and stream times are now **64 → 256 → 64 → 64** and **41.57 → 44.34 → 45.76 → 42.61 s**. The latest run is faster than 09:27 with no observed parameter change, but slower than 08:40 with the same settings. This reinforces the need to distinguish run-to-run variation or uncontrolled activity from an effect of page-cache capacity. There is only one observed 256-page run, and these sequential observations are neither randomized nor statistically conclusive.

A future authorized experiment would need repeated interleaved runs with fixed image/model/node/resources/cache state and aligned CPU, provider page-cache, backend request/byte, and storage telemetry. No such experiment was performed.

## 18. December 4, 01:32 startup: OMP_NUM_THREADS=1, 20.36-second streaming from populated cache

This read-only observation inspected `default/racer-model-0` using the existing successful startup. Collection ran **01:44:59–01:45:10 UTC on December 4, 2026**. The Pod identity and startup logs were rechecked live before publication. No restart, cache flush/warmup, inference request, benchmark, model-weight GET, or cluster mutation was initiated. Model-object validation used HEAD metadata only; credentials and raw collection artifacts are not published.

### 18.1 Exact throughput logs and denominator

```text
2026-12-04T01:33:41.907487878Z INFO 12-04 01:33:41 file_streamer.py:69] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 20.36s, 2.8 GiB/s
2026-12-04T01:33:43.655084298Z (EngineCore pid=118) INFO 12-04 01:33:43 [model_runner.py:424] Model loading took 56.93 GiB memory and 27.646318 seconds
2026-12-04T01:35:18.081206912Z (EngineCore pid=118) INFO 12-04 01:35:18 [core.py:395] init engine (profile, create kv cache, warmup model) took 94.39 s (compilation: 44.22 s)
```

Sixteen safetensors objects total **61,066,575,656 bytes = 56.8726804629 GiB**, with **18,867 weights**. Names, sizes, ETags and last-modified timestamps match the December 2 collection. This verifies metadata identity, not full-content checksums. The **56.93 GiB memory** log is not the file-byte denominator.

```text
Effective CPU-stream throughput
  = 61,066,575,656 / 2^30 / 20.36
  = 2.793354 GiB/s
  = 2.999341 GB/s
```

This agrees with RunAI's rounded **2.8 GiB/s**. It is effective application streaming throughput, **not physical NVMe throughput, NIC traffic, GPU transfer bandwidth, or inference tokens/s**. A local cached path can exceed the VM's nominal network rate without contradicting the NIC specification. Streaming is nested in model loading; compilation is nested in engine initialization. Do not sum nested timers.

### 18.2 Verified startup timeline

| Event | UTC time or duration |
|---|---|
| Pod created | **01:32:05** |
| Inference container started | **01:32:21** |
| RunAI CPU stream completed | **01:33:41.907487878; 20.36 s** |
| vLLM model loading completed | **01:33:43.655084298; 27.646318 s** |
| Subsequent engine initialization completed | **01:35:18.081206912; 94.39 s** |
| Compilation, nested in engine initialization | **44.22 s** |
| Pod Ready | **01:36:42** |
| Creation-to-Ready | **277 s** |
| Inference-container-start-to-Ready | **261 s** |

Pod identity agrees across captures, Ready=True, and containers have zero restarts. Ready occurs about **84 seconds after engine initialization completes**. The existing workload logs include startup benchmark activity during this broader interval; no new benchmark was initiated by this inspection. Do not attribute the entire gap to compilation or weight I/O, or identify its exact cause without inspecting readiness/startup behavior. CPU streaming is only **7.8%** of container-start-to-Ready time.

### 18.3 Runtime controls and resource evidence

**Key tuning change: `OMP_NUM_THREADS=1` on the main vLLM inference container.** The test operator confirmed this change as the reason for the improvement; the inspection verified the explicit Pod environment entry and the value `1` in the running EngineCore PID 118. The archived December 2 Pod had no explicit `OMP_NUM_THREADS` entry; that absence alone does not establish its effective process value or OpenMP thread count.

```yaml
# Environment entry on the main vLLM inference container, not racer-object.
env:
  - name: OMP_NUM_THREADS
    value: "1"
```

This configures the default OpenMP parallel-team size to one unless overridden by the application/runtime. It can avoid excessive CPU parallelism, scheduling overhead and contention during CPU-side model loading. This is the operator-identified explanation for the observed gain; no CPU profiler trace or repeated OpenMP-only A/B experiment was collected to quantify that mechanism. It does **not** make the whole vLLM process single-threaded, change Racer provider concurrency64, or explicitly set RunAI streamer concurrency.

- GPU node SKU **Standard_NC24ads_A100_v4**; one GPU. Inference image digest remains **sha256:e5173229168d85c07cce769fca5e33dfac6b5f84ee7faa405bdc310257e9e777**.
- Actual EngineCore **PID 118** maps the provider, SHA256 **60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d**. `KAITO_RACER_PAGE_CACHE_PAGES` is unset, selecting the unchanged provider's verified **64-page / 1-GiB nominal default**, not 16 or 256 pages.
- `KAITO_RACER_MAX_CONCURRENCY=64`; Azure cache integration enabled. `RUNAI_STREAMER_CONCURRENCY`, `RUNAI_STREAMER_CHUNK_BYTESIZE`, and `RUNAI_STREAMER_MEMORY_LIMIT` are unset. Provider concurrency is not an explicit RunAI concurrency override.
- vLLM **0.32.0+cu129**, RunAI Model Streamer **0.16.0**, PyTorch **2.13.0+cu129**, LMCache **0.5.6**, matching December 2.
- **`racer-object`**, not the main container or `lmcache-mp-server`, has CPU request/limit **4/8** and memory request/limit **128Mi/512Mi**. Main resources specify only one GPU, with no CPU/memory request or limit.
- Main cgroup CPU quota `max 100000`, CPU weight 1, zero recorded quota throttling, and no OOM events. Lifetime host/container memory peak **44,456,222,720 bytes = 41.403084 GiB**. These snapshots include existing workload activity and do not establish load-window CPU utilization, absence of contention, GPU memory use, or provider occupancy.

### 18.4 Cache evidence: lifetime totals, not a per-load delta

The colocated dataplane was created **December 2 at 20:14:08 UTC**, started at **20:14:09**, and has zero restarts. It predates this startup by more than a day and has a different UID from the December 2 02:18 observation. Its inspection-time totals include substantial earlier traffic:

| Lifetime counter / current gauge | Value |
|---|---:|
| Requests | 87,141 |
| Disk hits | 88,523 |
| Memory hits | 158 |
| Peer hits | 0 |
| Origin fills | **0** |
| Successful encryption bytes | **0** |
| Successful decryption bytes | 1,484,136,639,424 |
| Delivered bytes | 1,484,136,639,424 |
| Request errors | **0** |
| Resident disk-cache payload | **61,066,575,656 bytes** |

These support reuse of populated local cache without recorded origin fills, **not a cold origin download**. The large delivery totals must not be described as bytes transferred by this one startup, divided by 20.36 seconds as bandwidth, or used to calculate a per-load hit ratio. Disk/page/request counters have different granularity. There is no aligned before/after metrics pair for this loading window, and no measurement separating physical NVMe reads from OS page-cache service. Do not subtract counters across different dataplane UIDs.

### 18.5 Historical comparison, including December 2 origin fill

The prior published report was master commit `ab1873de25944149a6d8faed8a38738d9b8fc17b`, whose latest observation was **December 1 12:03**, with **64 default pages**, not 16. All rates below use the same file-byte denominator.

| Observation | CPU streaming | Effective GiB/s | Interpretation |
|---|---:|---:|---|
| Dec 1 03:31 | 35.18 s | 1.617 | Earlier populated-cache observation; sidecar CPU request 100m |
| Dec 1 12:03 | 42.61 s | 1.335 | Previous published latest; sidecar CPU request 4, pages 64 |
| Dec 2 02:18 | 119.43 s | 0.476 | Origin-fill/cache-population observation |
| **Dec 4 01:32** | **20.36 s** | **2.793** | **vLLM `OMP_NUM_THREADS=1`**; populated cache; sidecar CPU request 4, pages 64 |

- Versus December 1 12:03: streaming time **52.22% lower**, effective throughput **2.093×**. Both use 64 default provider pages; the operator identifies **adding `OMP_NUM_THREADS=1` on vLLM** as the improvement, **not a 16-to-64-page change**. The earlier run's effective OpenMP thread count was not captured.
- Versus December 1 03:31: streaming time **42.13% lower**, throughput **1.728×**; CPU request differs.
- Versus December 2: streaming time **82.95% lower**, throughput **5.866×**. Cache conditions differ, so this is not a controlled software speedup.
- Historical DACS host-local/cross-node times of **25.26/31.21 s** correspond to **2.251/1.822 GiB/s**. The current Racer observation is faster numerically, but these are **not controlled product benchmarks**.

The earlier December 2 logs were:

```text
2026-12-02T02:21:55.809363116Z INFO 12-02 02:21:55 file_streamer.py:69] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 119.43s, 487.6 MiB/s
2026-12-02T02:21:57.501038691Z (EngineCore pid=368) INFO 12-02 02:21:57 [model_runner.py:424] Model loading took 56.93 GiB memory and 126.700019 seconds
```

That dataplane's lifetime counters showed **3,649 origin fills**, **3,649 successful encryptions and disk publications**, and **61,066,575,656 encrypted bytes**, exactly one model. Only **30 disk hits / 480 MiB decrypted** were recorded; delivered bytes were one model plus 480 MiB. This strongly supports a full-model origin-fill/cache-persist lifecycle, not a demonstrated regression of warm-cache loading. These were also lifetime snapshots, not an isolated load-window delta. Why the earlier disk entries were not reused was **not established**; a dataplane restart does not inherently invalidate persistent cache.

### 18.6 Interpretation and next steps

This is a successful **20.36-second / 2.793-GiB/s** CPU-stream observation after **adding `OMP_NUM_THREADS=1` to vLLM**, which the test operator identifies as the cause of the improvement over earlier populated-cache runs. The setting is verified in the running EngineCore; provider pages/concurrency remain 64. Avoiding excessive OpenMP parallelism is the expected mechanism, not a measured CPU-profile conclusion. Separately, the December 2 comparison also changes origin-fill versus populated-cache conditions, so its entire 5.866× difference must not be attributed to OpenMP tuning alone.

For end-to-end startup, prioritize profiling the **94.39-second engine initialization** (including **44.22-second compilation**) and the **approximately 84-second engine-complete-to-Ready interval**, rather than assuming weight loading explains the full **261-second** container startup. To independently quantify the OpenMP tuning benefit, use repeated interleaved runs varying only `OMP_NUM_THREADS`, with fixed image/model/node/resources/cache state and aligned CPU/provider/backend/storage telemetry. No such experiment was run here.

## 19. December 4, 02:20 startup: OMP_NUM_THREADS=1 repeated, 19.60-second streaming

Fresh read-only collection ran **02:31:35–02:31:40 UTC on December 4, 2026**, against reference report commit `0d1309836983e12bd2dc1bbc23a09de31d61de35`. This is a **new inference Pod**, not a reinspection of the 01:32 startup. Initial/final Pod identities match, Ready=True and container restarts are zero. No cluster modification, restart, cache warmup/flush, inference request, new benchmark, or weight-payload read was initiated; object checks used HEAD metadata only. Credentials and raw collection artifacts remain private.

### 19.1 Original throughput logs

```text
2026-12-04T02:21:40.603231674Z INFO 12-04 02:21:40 file_streamer.py:69] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 19.6s, 2.9 GiB/s
2026-12-04T02:21:42.261627932Z (EngineCore pid=119) INFO 12-04 02:21:42 [model_runner.py:424] Model loading took 56.93 GiB memory and 26.913631 seconds
2026-12-04T02:23:17.740426687Z (EngineCore pid=119) INFO 12-04 02:23:17 [core.py:395] init engine (profile, create kv cache, warmup model) took 95.45 s (compilation: 44.73 s)
```

Sixteen safetensors objects still total **61,066,575,656 bytes = 56.8726804629 GiB**, with **18,867 weights**. Names, sizes, ETags and last-modified timestamps match the prior inspection; this is metadata identity, not a full-content checksum.

Effective CPU-stream throughput = `61,066,575,656 / 2^30 / 19.6` = **2.901667 GiB/s / 3.115642 GB/s**, consistent with the log's rounded **2.9 GiB/s**. It is not physical NVMe/NIC/GPU bandwidth or inference tokens/s. Streaming is nested in model loading, and compilation is nested in engine initialization; do not add nested timers.

### 19.2 Same-settings comparison and runtime verification

| Metric | Dec 4 01:32 startup | Dec 4 02:20 startup |
|---|---:|---:|
| RunAI CPU stream | 20.36 s | **19.60 s** |
| Effective throughput | 2.793354 GiB/s | **2.901667 GiB/s** |
| vLLM model loading | 27.646318 s | **26.913631 s** |
| Subsequent engine initialization | 94.39 s | 95.45 s |
| Compilation, included above | 44.22 s | 44.73 s |
| Pod creation-to-Ready | 277 s | **278 s** |
| Main-container-start-to-Ready | 261 s | **262 s** |

Streaming is **0.76 s / 3.73% shorter**, with **3.88% higher** effective throughput. This is a second approximately 20-second observation with `OMP_NUM_THREADS=1`, not evidence of an additional tuning change. End-to-end readiness is essentially unchanged.

- Actual mapped provider process **EngineCore PID 119** has **`OMP_NUM_THREADS=1`**, provider concurrency **64**, and `KAITO_RACER_PAGE_CACHE_PAGES` unset, selecting the verified **64-page default**. The Pod explicitly sets OMP to `"1"` as well.
- `MKL_NUM_THREADS`, `OPENBLAS_NUM_THREADS`, `TORCH_NUM_THREADS`, and RunAI concurrency/chunk-size/memory overrides are unset. OMP does not constrain all vLLM threads or set Racer/RunAI concurrency to one.
- All containers' **image, resources, command, arguments and environment** match the prior Pod. Same GPU node, inference image digest, provider SHA and software versions as section 18; all model object metadata matches.
- Main resources remain GPU-only. The **`racer-object`** sidecar retains CPU request/limit **4/8**, memory **128Mi/512Mi**. Main host/container memory peak is **44,471,353,344 bytes = 41.417175 GiB**, with no OOM events or recorded CPU quota throttling. These lifetime snapshots do not exclude load-window scheduling contention.

Compared with the earlier **42.61-second** baseline, effective throughput is **2.174×**. The operator attributes the approximately 20-second regime to adding OMP=1; two observations support repeatability, but do not replace an interleaved OpenMP-only control. The December 2 **119.43-second** origin-fill observation remains a different cache condition, not a pure OpenMP comparison.

### 19.3 Populated-cache evidence: same-UID broad-interval deltas

The dataplane UID is unchanged from the preceding inspection and has zero restarts, permitting subtraction of counters between approximately **01:45 and 02:31 UTC**:

| Counter | Broad-interval delta |
|---|---:|
| Requests | 3,609 |
| Disk hits | 3,679 |
| Memory / peer hits | 0 / 0 |
| Origin fills | **0** |
| Request errors | **0** |
| Delivered bytes | **61,569,892,136** |

Delivery increased by exactly one model plus **480 MiB**; resident disk-cache payload remains **61,066,575,656 bytes**. This supports reuse of populated cache without recorded new origin fills/errors. These are **not aligned to the 19.60-second load window**, not an exact per-load cache-hit ratio, and not measured physical NVMe bandwidth; OS page-cache service is not separated. Current lifetime delivery totals include much earlier traffic and must not be labeled bytes for this one startup.

### 19.4 Why Ready still takes more than four minutes

The main container's actual startup probe executes an existing benchmark entrypoint:

```yaml
startupProbe:
  exec:
    command:
      - python3
      - /workspace/vllm/benchmark_entrypoint.py
  timeoutSeconds: 600
  periodSeconds: 10
```

The readiness probe checks HTTP `/health` on port 5000 every 10 seconds. The startup probe runs automatically as part of this workload; **the inspection did not trigger the benchmark**.

| Event | UTC time or duration |
|---|---|
| Pod created | **02:20:05** |
| Main container started | **02:20:21** |
| RunAI CPU stream completed | **02:21:40.603** |
| vLLM model loading completed | **02:21:42.262** |
| Engine initialization completed | **02:23:17.740** |
| Existing benchmark measurement started | **02:23:31.068** |
| Benchmark measurement ended | **02:24:42.116** |
| Benchmark phase and drain completed | **02:24:42.166** |
| Pod Ready | **02:24:43** |
| Creation-to-Ready / main-start-to-Ready | **278 s / 262 s** |

Relevant existing workload logs:

```text
2026-12-04T02:23:31.067939990Z KAITO_BENCHMARK 2026-12-04T02:23:31Z benchmark_start epoch=1796351011.1 t0_gen=0 t0_prompt=0
2026-12-04T02:24:42.115935358Z KAITO_BENCHMARK 2026-12-04T02:24:42Z benchmark_window elapsed_sec=71.0 delta_gen=48784 delta_prompt=419424
2026-12-04T02:24:42.117697357Z KAITO_BENCHMARK 2026-12-04T02:24:42Z benchmark_done elapsed=75.8s
2026-12-04T02:24:42.165827801Z KAITO_BENCHMARK 2026-12-04T02:24:42Z drain_done elapsed=0.0s total_phase_elapsed=75.9s
```

The measured benchmark window is **71.0 s**; its broader phase is **75.9 s**, not an additional independent timer. It accounts for most of the approximately **85.26-second engine-complete-to-Ready interval**, with Ready following completion by about one second. Logged benchmark settings are duration60s, input2048 tokens, output256 tokens and max concurrency68. These benchmark timings/token counts are distinct from model-weight streaming throughput. Thus **278 seconds is not model-download time**; it includes initialization and a deliberate startup benchmark.

## 20. Cross-node model weights download (December 4, 08:32 startup)

This observation examines **`racer-model2-0`**, whose weight reads are supported predominantly by **peer-cache hits**, unlike the same-node, populated raw-NVMe reference in section 19. The title describes the weight-read path; it does **not** mean all bytes were fetched from another node, or that a new download was initiated during inspection.

Fresh read-only collection ran **13:43:28–13:44:01 UTC on December 4, 2026**, against report commit `6482643f661c3dc3ec6aa59ea8dbe1b1d2bb1036`. This is a **reinspection of the existing 08:32 startup, not a new run**. The inference Pod UID is unchanged from the 11:30–11:31 inspection, all three containers are ready with zero restarts, and both workloads' StatefulSet specifications are unchanged. No restart, cache flush/warmup, weight-payload GET, inference request, or additional benchmark was initiated. Model-object checks used HEAD metadata only; credentials and raw collection artifacts remain private.

### 20.1 Weight-loading result and same-node comparison

Sixteen safetensors shards still total **61,066,575,656 bytes = 56.8726804629 GiB**. Using this same file-byte denominator:

| Metric | Cross-node/peer-dominant model2, 08:32 startup | Same-node raw-NVMe reference, 02:20 startup |
|---|---:|---:|
| RunAI CPU streaming | **124.74 s** | **19.60 s** |
| Effective file-byte throughput | **0.455930 GiB/s** | **2.901667 GiB/s** |
| vLLM model loading | 131.822698 s | 26.913631 s |
| Subsequent engine initialization | 93.96 s | 95.45 s |
| Compilation, included in engine initialization | 44.50 s | 44.73 s |
| Pod creation-to-Ready | 378 s | 278 s |

Relevant original logs from the model2 startup:

```text
2026-12-04T08:35:36.607892869Z INFO 12-04 08:35:36 file_streamer.py:69] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 124.74s, 466.9 MiB/s
2026-12-04T08:35:38.181860886Z (EngineCore pid=118) INFO 12-04 08:35:38 [model_runner.py:424] Model loading took 56.93 GiB memory and 131.822698 seconds
```

The observed streaming time is **6.364×** the same-node reference, with **84.29% lower effective throughput**. The difference is concentrated in weight loading; engine initialization and compilation are similar. The **378-second readiness time is not download time**: the existing startup probe also runs an automatic benchmark phase of approximately **75.9 seconds**. Streaming is nested inside model loading, and compilation is nested inside engine initialization; do not add nested timers.

This is **not a controlled measurement of cross-node overhead**. Cache backend, cache residency, node and read path differ. The effective rate is model-file bytes divided by the RunAI CPU-stream timer, not measured physical NIC/NVMe bandwidth or a byte-accurate peer-transfer rate.

### 20.2 Where the active caches are stored

The inspection checked `/debug/hardware`, cache metrics, mount information, sysfs device mapping, and the dataplane process's **actual open file descriptors**:

| Evidence at inspection time | Model2 node | Same-node reference/peer-candidate node |
|---|---|---|
| Block-device selector | `null` | Matches `Microsoft NVMe Direct Disk` |
| Claimed raw cache devices | None (`[]`) | NVMe device `259:1` |
| Actual open cache descriptors | `/var/lib/racer/slabs/worker-*-slab-0.dat` | `/host/dev/nvme0n1` |
| Active cache backend | Files on the node's OS/root filesystem | Raw NVMe |
| `kaito-model-cache` resident payload | **29,360,066,888 bytes = 27.343693 GiB** | **61,066,575,656 bytes = 56.872680 GiB** |

On the model2 node, `/var/lib/racer/slabs` is backed by **ext4 `/dev/root`, device `8:1`**, which sysfs resolves to **`sda1` on a Virtual Disk**. Thus the OS/root-disk conclusion is based on actual device mapping, not merely the presence of file-backed slabs. NVMe hardware exists on the node, but the dataplane is **not claiming it**.

Model2 has **16 × 4 GiB = 64 GiB** of logical slab-file capacity. That is not equivalent to a fully populated local model cache: the cache namespace's actual resident payload is only **27.34 GiB**, less than the **56.87 GiB** model. Conversely, the peer-candidate node's resident payload equals the exact full-model byte count. Residual slab files on that node must not be mistaken for its active backend: the claimed device and process descriptors identify raw NVMe.

### 20.3 Peer-cache versus local-cache evidence

The model2 dataplane UID is unchanged across the compared snapshots. Its current counters are:

| Counter | Lifetime snapshot at 13:43 | Delta since the 11:31 inspection |
|---|---:|---:|
| Peer hits | **6,653** | **0** |
| Local disk hits | 711 | 0 |
| Local memory hits | 69 | 0 |
| Origin fills | **0** | **0** |
| Request errors | 2 | 0 |
| Dirty discards attributed to memory pressure | 4,722 | 0 |

Both dataplanes' key request, hit, delivery and origin-fill counters are unchanged since the preceding inspection. Combined with the unchanged inference Pod and original startup logs, this provides **no evidence of an additional weight-loading run** between the inspections.

A same-dataplane comparison against the **08:22 snapshot**, spanning the 08:32 startup, records:

| Counter | Broad-interval delta |
|---|---:|
| Peer hits | **+2,997** |
| Local disk hits | +686 |
| Local memory hits | +27 |
| Origin fills / request errors | **0 / 0** |
| Memory-pressure dirty discards | +1,713 |

This strongly supports **peer-cache reuse with some local-cache service**, rather than a demonstrated successful origin-fill cycle on the model2 node during that interval. However, the interval is **not aligned to the 124.74-second load window**. Internal hit counts are not interchangeable with model-byte percentages; neither the lifetime totals nor these broad-window deltas establish an exact per-load hit ratio. Historical memory-pressure discards do not by themselves prove current pressure or the cause of the slower stream.

### 20.4 Which peer, and where the data originally came from

The cluster currently has two Racer dataplane Pods. The other dataplane is colocated with **`racer-model-0`**, has an active raw-NVMe cache, and reports a resident payload equal to the full model. It is therefore a **strong candidate for the remote cache serving model2**. Its lifetime counters show **98,779 disk hits, 291 memory hits, zero peer hits and zero origin fills**, unchanged since the preceding inspection.

The available snapshots and logs do **not** include per-request peer attribution. Therefore, this inspection cannot prove that every peer hit came from that specific node, or assign all of that node's lifetime disk hits to model2. Both dataplanes report **no active RDMA rails**; the hardware's advertised NIC speed is not proof of the transport used or the actual transfer rate.

Also distinguish **immediate read source** from **initial cache population**:

- The model2 observation supports reads from existing peer cache plus some local memory/disk cache.
- `origin_fills=0` means no recorded origin fills in the current dataplane process's lifetime. It does **not** mean the cached data never originally came from Blob/origin storage.
- Earlier sections document a full-model origin-fill/persist observation on December 2. That history is not a complete provenance/recovery chain for every currently resident cache page.

These are **Racer model-weight caches**, not LMCache's inference KV cache.

### 20.5 Interpretation and follow-up

Model2 still has effective **`OMP_NUM_THREADS=1`** and provider concurrency **64**. Its provider SHA-256 remains `60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d`; observed versions are vLLM `0.32.0+cu129`, RunAI model streamer `0.16.0`, PyTorch `2.13.0+cu129`, and LMCache `0.5.6`. Main-container and `racer-object` snapshots show no recorded CPU-quota throttling or OOM; that does not exclude other load-window CPU, memory, or I/O contention.

**The established difference is cache topology:** model2 uses **OS-disk file slabs plus peer reads**, whereas the 19.60-second reference has a **full-model, same-node raw-NVMe cache**. This is a useful diagnostic contrast, not proof that OS-disk I/O or networking alone caused the 6.364× elapsed-time difference.

The next investigation should first establish why the two nodes have different Racer cache-device configuration. Any causal performance experiment should then hold the model, images and loader settings fixed, capture both dataplanes immediately before and after the load, and measure peer latency, network traffic and disk I/O. No cache-device claim/formatting, configuration change or restart was performed for this observation.

## 21. December 5 model2: 29.27-second peer-cache load with raw NVMe on both nodes

### 21.1. Scope and identity

Fresh Pod/log/runtime capture 05:18:39–05:18:47 UTC; cache diagnostics 05:18:47 UTC. Latest reference master resolved to `1c3aa5e8ae3569a1e5bb5b266b59bcfd66c8728b`, file blob `7ea60f9538d48a9bec4cd6020f05093d8a308876`.

This is reinspection of the existing 02:29 startup, not a new performance run. Pod UID `d2102b1a-3222-488b-8127-f26447e0b7df`, node `aks-wscf5d8e5dd-13590631-vmss000000`; main and two sidecars Ready with zero restarts. No cluster modification, restart, cache warmup/flush, inference request, benchmark initiation or model-weight GET. Object checks used HEAD only. Raw artifacts and kubeconfig remain private.

### 21.2. Weight-loading speed and startup timeline

Qwen3-Coder-30B-A3B-Instruct, 16 safetensors shards, 18,867 weights; total 61,066,575,656 bytes = 56.872680463 GiB. Object names, sizes, ETags and modification times equal the archived December 4 inspection (metadata identity, not full-content checksum).

- RunAI CPU streaming: **29.27 s**, effective **1.943036 GiB/s = 2.086320 GB/s**.
- vLLM model loading: **36.346277 s**, including streaming, not an additional independent timer.
- Subsequent engine initialization: **93.82 s**, including compilation **44.46 s**.
- Pod creation 02:29:48; main start 02:30:04; stream complete 02:31:30.784; model-load complete 02:31:32.404; engine complete 02:33:06.256; Ready 02:34:20.
- Creation-to-Ready **272 s**, main-start-to-Ready **256 s**.
- Existing automatic startupProbe benchmark: measurement window **65.4 s**, broader phase **70.1 s**, complete 02:34:19.273. Inspection did not initiate it.

Original log excerpts:

```text
2026-12-05T02:31:30.784155314Z INFO 12-05 02:31:30 file_streamer.py:69] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 29.27s, 1.9 GiB/s
2026-12-05T02:31:32.404295714Z (EngineCore pid=118) INFO 12-05 02:31:32 [model_runner.py:424] Model loading took 56.93 GiB memory and 36.346277 seconds
2026-12-05T02:33:06.256076823Z (EngineCore pid=118) INFO 12-05 02:33:06 [core.py:395] init engine (profile, create kv cache, warmup model) took 93.82 s (compilation: 44.46 s)
```

Effective file-byte throughput is not measured NVMe, NIC or peer-wire bandwidth.

### 21.3. Weight source: peer-dominant, not a Blob cold load

Model2 dataplane `racer-7wxsl`, UID `c5ab72b1-52be-42f1-8493-7c3e41e464f5`, same container ID and zero restarts across baseline/current snapshots. Comparing archived ~01:07 metrics with current 05:18 metrics (a broad interval encompassing startup):

| Counter | Baseline | Current | Delta |
|---|---:|---:|---:|
| Peer hits | 0 | 3,649 | +3,649 |
| Disk hits | 0 | 30 | +30 |
| Memory hits | 0 | 8 | +8 |
| Origin fills | 0 | 0 | 0 |
| Passthrough local origin fills | 0 | 0 | 0 |
| Delivery bytes | 0 | 61,687,332,649 | +61,687,332,649 |
| Model-cache disk resident bytes | 0 | 41,429,531,144 | +41,429,531,144 |

Evidence strongly supports peer-cache reuse with a small number of local cache hits, not a new weight-payload Blob origin-fill cycle. Provider native logs explicitly show libkaito_racer_cache.so loaded/enabled. az:// naming and 'Azure backend initialized' are not proof of payload reads from Blob.

The earlier interval includes a historical one-byte diagnostic read and other traffic. Hits count internal operations/pages, not unique model-byte fractions. Delivery is 57.451 GiB, larger than unique model bytes. Do not convert hit counts into exact per-load byte percentages. Key hit/delivery/origin/residency counters are unchanged from the previous ~02:50 snapshot; no evidence of another full weight load since then.

Other dataplane `racer-hmjnb`, colocated with racer-model-0 on `aks-wsd335e5573-24772546-vmss000000`, same UID/container ID and zero restarts across snapshots. Across the broad interval, its disk hits increased **3,605**, memory hits **48**, origin fills **0**, and owned-class disk payload reads **60,328,378,152 bytes**. Its `racer_delivery_bytes_total` increased by only **1 byte**; that counter must not be presented as approximately 61 GB of peer traffic. The disk-read delta is also not an exact per-load peer-wire byte count. It holds 61,066,575,656 bytes in the model cache, equal to the model size. With two observed Racer dataplanes, it is the strong peer-source candidate. No per-request peer tracing is available; exclusive peer identity and byte attribution are not proven.

### 21.4. Active raw-NVMe backends versus cache residency

Both current dataplanes have a matching Microsoft NVMe Direct Disk selector, a claimed raw device (259:1) and actual open process descriptors `/host/dev/nvme0n1`. These establish **raw NVMe as their active disk cache backend**. The old reference section 20 described a different node/Pod with OS-disk slab files; that historical backend must not be carried forward to the current model2 node.

Model2 NVMe resident payload is only **38.584258 GiB**, approximately **67.84%** of the model-size denominator; it was zero in the archived pre-load baseline. This is a residency comparison, not the fraction of this load served locally. There were **1,185 dirty discards attributed to memory_pressure**, with no increase since ~02:50. These do not prove a present memory problem or the cause of the 29.27-second duration. A fully warm local NVMe reload is not established; a future restart cannot be assumed to read the whole model locally.

Both report empty active RDMA rails. Do not infer active RDMA from advertised 100Gb NIC hardware.

Probable path: peer's populated NVMe-backed cache -> peer transfer -> model2 local Racer -> RunAI CPU tensors -> vLLM; some pages served locally and some received content persisted on model2's own NVMe. The configured model object namespace remains Azure Blob (`az://.../Qwen/Qwen3-Coder-30B-A3B-Instruct`). Zero origin fills now does not mean the cache contents never came from Blob. Small metadata/config/tokenizer access is outside the weight-payload claim. Racer weight cache is separate from LMCache KV cache.

### 21.5. Comparison, runtime controls and limits

| Observation | Stream seconds | GiB/s | vLLM model load seconds |
|---|---:|---:|---:|
| Current model2, Dec 5 02:29, peer-dominant | 29.27 | 1.943036 | 36.346277 |
| Reference section 19 model-0, Dec 4 02:20, populated local raw NVMe | 19.60 | 2.901667 | 26.913631 |
| Reference section 20 model2, Dec 4 08:32, peer-dominant with local OS-disk slabs | 124.74 | 0.455930 | 131.822698 |

Current effective throughput is **4.262×** the older section 20 observation; streaming time is **76.54% lower**. Relative to section 19 it takes **9.67 s / 49.34% longer**, at **33.04% lower throughput**. Conditions differ; neither comparison isolates network overhead or a single tuning improvement.

Current actual EngineCore **PID 118** environment: `OMP_NUM_THREADS=1`, `SPT_NOENV=1`, `VLLM_WORKER_MULTIPROC_METHOD=spawn`, `KAITO_RACER_MAX_CONCURRENCY=16`. `KAITO_RACER_PAGE_CACHE_PAGES` is unset. Current `racer-object` CPU request/limit is **100m/2**; reference section 19 has provider concurrency **64** and sidecar CPU request/limit **4/8**. Cache residency, node, backend and resource settings differ. Current library SHA256 `60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d`; versions: vLLM **0.32.0+cu129**, RunAI **0.16.0**, torch **2.13.0+cu129**, LMCache **0.5.6**. No single-variable performance attribution is justified.

Follow-up, only with separate authorization: isolate local warm-cache versus peer-dominant loads; sample same-process counters immediately before/after each run and ensure full local residency; then test concurrency **16 -> 64** independently. Investigate dirty-discard policy/budgets before assuming warm full-model retention. End-to-end Ready optimization should also address engine initialization and intentional startup benchmark, not just streaming.

Validation used the archived Pod JSON, original startup logs, actual EngineCore environment, model-object HEAD metadata, same-container dataplane metrics, hardware discovery and open cache-device descriptors. Exact quoted logs, timestamp differences and dataplane identity continuity were checked before publication. Raw evidence and credentials are not included in this repository.

## Bottom line

**Same-node reference: 56.87 GiB streamed in 19.60 seconds, or 2.902 GiB/s (3.116 GB/s)**; RunAI logs **2.9 GiB/s** directly. Actual vLLM EngineCore retains **`OMP_NUM_THREADS=1`**, provider pages/concurrency remain64, and checked container settings match the preceding **20.36-second** run. The operator-identified OpenMP tuning result is now observed in two approximately20-second startups; the additional **3.73%** elapsed-time improvement is not evidence of another optimization or statistical significance.

**Full startup remains 278 seconds from Pod creation, or 262 seconds from main-container start, to Ready.** Model loading is **26.913631 seconds**; subsequent engine initialization is **95.45 seconds**, including **44.73 seconds** compilation. The **startup probe's automatic benchmark** accounts for most of the remaining approximately85-second gap before Ready. Do not equate weight streaming with service readiness.

Same-dataplane broad-interval deltas show **3,679 disk hits, zero origin fills and zero request errors**, supporting populated-cache reuse without claiming exact per-load hit rate or physical NVMe throughput. No cluster modification, restart, cache flush/warmup, or new benchmark was initiated during these inspections.

**Historical December 4 cross-node/peer-dominant observation:** model2 streamed the same **56.87 GiB in 124.74 seconds (0.456 GiB/s)**, with **378 seconds** from creation to Ready. At that inspection, its active local cache used OS-disk slab files, while the other node had a full-model raw-NVMe cache and is a strong peer candidate. Peer/local hit counts support that mixed path, but do not prove exact per-load byte attribution or isolate the reason for the **6.364×** streaming-time difference. The 13:43 inspection confirmed the existing startup, not a new experiment.

**Previous model2 observation (December 5, 02:29 startup): 56.87 GiB streamed in 29.27 seconds, or 1.943 GiB/s**, with **36.346277 seconds** for model loading and **272 seconds** from Pod creation to Ready. Current model2 and the peer candidate both use actual raw-NVMe devices; the former OS-disk-backend conclusion applies only to the older node/startup. **3,649 peer hits versus 30 disk hits and 8 memory hits, with zero origin fills**, support peer-dominant cache reuse rather than a new Blob weight-payload download. The peer candidate's populated NVMe-backed cache is the likely upstream source, not a proven exclusive per-request source. Target NVMe residency is only **38.58 GiB**, so a fully warm local reload is not established. The **4.262×** gain over old model2 and **33.04% lower throughput** than the same-node reference remain uncontrolled comparisons, including concurrency/resource and cache-state differences. The 05:18 inspection did not trigger a new load or benchmark.

**Latest model2 observation (December 5, 09:17 startup): 56.87 GiB streamed in 30.22 seconds, or 1.882 GiB/s**, on a new node with peer-dominant cache evidence and raw NVMe confirmed on both nodes. The **427-second** creation-to-Ready duration is primarily longer because of pre-main startup work, including the **133.881-second** LMCache image pull, not a large weight-streaming regression; main-start-to-Ready is **248 seconds**. Local residency is **36.28 GiB (63.80%)**, not the whole model. The actual current process environment no longer contains `VLLM_WORKER_MULTIPROC_METHOD=spawn`; other checked versions/provider hash and OMP/concurrency settings match the prior model2 observation. Neither this environment difference nor the **0.95-second** streaming difference proves causation. Section 23 separates new-process totals from legitimate same-peer counter deltas and preserves the limits on source attribution. The inspection itself did not initiate a load or benchmark.

## 22. Peer-cache verification: procedure, evidence and result

This section documents how the **December 5, 02:29 model2 startup** was verified using the archived **approximately 01:07 baseline** and **05:18 post-startup inspection**. It does not describe a new benchmark or a new loading run. The observer did not restart either workload, flush/warm caches, read model-weight payloads, or change the cluster to perform this verification. Object identity checks used HEAD metadata only.

### 22.1 Map the workload to its local dataplane and check process continuity

First, locate `racer-model2-0` and `racer-model-0`, then find the Racer DaemonSet Pod on each workload's node. Do not assume that an inference Pod's sidecar is the node-level cache server.

| Role | Inference Pod | Racer dataplane Pod | Dataplane UID |
|---|---|---|---|
| Requesting node | `default/racer-model2-0` | `unbounded-system/racer-7wxsl` | `c5ab72b1-52be-42f1-8493-7c3e41e464f5` |
| Peer candidate | `default/racer-model-0` | `unbounded-system/racer-hmjnb` | `7f7ee7b8-7e1d-4ee0-b8b9-5530e127d4d7` |

Both dataplanes retained the **same UID and container ID, with zero restarts**, across the compared snapshots. That permits counter subtraction. The inference Pod identity and original log timestamps were also checked to ensure that the 29.27-second result belonged to the existing 02:29 startup, not another run.

Read-only discovery commands, using an authorized local kubeconfig:

```bash
kubectl -n default get pod racer-model2-0 racer-model-0 -o wide
kubectl -n unbounded-system get pods -o wide
kubectl -n unbounded-system get pod racer-7wxsl racer-hmjnb \
  -o 'custom-columns=NAME:.metadata.name,UID:.metadata.uid,NODE:.spec.nodeName,CONTAINER:.status.containerStatuses[*].containerID,RESTARTS:.status.containerStatuses[*].restartCount'
```

Names above identify this observation; rediscover them for later runs. A changed UID/container ID or a counter reset invalidates a simple before/after subtraction.

### 22.2 Read diagnostics without downloading model data

The collection read each dataplane's **`/metrics`** and **`/debug/hardware`** on port **9090** from the inference container. These diagnostic requests do not read model-weight payloads. Diagnostic/request counters may increase during inspection; that must not be confused with a new model load.

The following reproduces the diagnostic collection pattern for one snapshot. Run it for each dataplane after rediscovering the names. Keep outputs private, and record Pod identity immediately before and after collection.

```bash
umask 077
DP=racer-7wxsl                       # repeat with the peer candidate
DP_IP=$(kubectl -n unbounded-system get pod "$DP" -o jsonpath='{.status.podIP}')
kubectl -n default exec -i racer-model2-0 -c racer-model2 -- \
  python3 - "$DP_IP" > "$DP-diagnostics.json" <<'PY'
import datetime
import json
import sys
import urllib.request

result = {"captured_at": datetime.datetime.now(datetime.timezone.utc).isoformat()}
for path in ("/metrics", "/debug/hardware"):
    with urllib.request.urlopen("http://" + sys.argv[1] + ":9090" + path, timeout=10) as response:
        result[path] = response.read().decode()
print(json.dumps(result, indent=2))
PY
```

For a future controlled test, capture these metrics immediately before and after a **separately authorized** load. For this observation, use the already archived baseline and post-startup files; a new snapshot cannot recreate the old baseline. Subtract only matching metric names and labels from the same dataplane process. Do not subtract a lifetime total from a different Pod or label all lifetime traffic as this one load.

### 22.3 Observed counter changes

The following changes span the broad approximately **01:07–05:18** interval, which includes the startup and other diagnostic activity. They are **not isolated to the 29.27-second streaming window**.

| Metric | Requesting node delta | Peer-candidate delta |
|---|---:|---:|
| `racer_peer_hits_total` | **+3,649** | 0 |
| `racer_disk_hits_total` | **+30** | **+3,605** |
| `racer_memory_hits_total` | **+8** | **+48** |
| `racer_origin_fills_total` | **0** | **0** |
| `racer_passthrough_local_origin_fills_total` | **0** | **0** |
| `racer_disk_class_read_payload_bytes_total{classification="owned"}` | +503,316,480 | **+60,328,378,152** |
| `racer_delivery_bytes_total` | **+61,687,332,649** | **+1** |

Interpretation:

1. **Requester peer hits dominate the recorded cache-hit operations.** There are some local disk/memory hits, so this is a mixed path, not proof that every byte came from a peer.
2. **The peer candidate reads its existing disk cache.** Its disk-hit and owned-class disk-read increases, together with its full-model-sized cache residency, are consistent with providing the remote cached data. The two observed Racer dataplanes make it the strong source candidate, not a proven exclusive source without per-request tracing.
3. **Neither dataplane records a new origin fill.** This supports cache reuse rather than a Blob weight-payload cold load. It does not exclude HEAD/config/tokenizer requests, or mean that the cached objects never originally came from Blob.
4. **Do not equate delivery bytes with peer-wire traffic.** The peer candidate's delivery counter increased by only **1 byte**, not approximately 61 GB. Its approximately 60.33 GB disk-read delta is a separate metric and is not an exact network byte count. The requester delivery delta also exceeds unique model bytes and includes other activity, including a historical one-byte diagnostic read.
5. Requester peer/disk/memory hits, delivery, origin fills and model-cache residency were unchanged between the prior approximately **02:50** snapshot and **05:18**. There is no evidence in those counters of an additional full weight load during that later interval.

### 22.4 Verify the active disk backend, not just the presence of NVMe hardware

`/debug/hardware` reported a `Microsoft NVMe Direct Disk` selector and a claimed device **259:1** on each node. The inspection then checked the dataplane process's **actual open file descriptors**, along with mount information and sysfs mapping. A device merely existing on the node, or an old slab file remaining on disk, is not sufficient proof of the active backend.

A read-only open-descriptor check used the following pattern for each dataplane:

```bash
kubectl -n unbounded-system exec "$DP" -c dataplane -- sh -c '
  for process in /proc/[0-9]*; do
    for fd in "$process"/fd/*; do
      target=$(readlink "$fd" 2>/dev/null)
      case "$target" in
        *slab*|*/nvme*) printf "%s -> %s\n" "$fd" "$target" ;;
      esac
    done
  done
'
```

**Result:** both processes had actual open cache descriptors pointing to **`/host/dev/nvme0n1`**. Thus both active disk backends are raw NVMe. This supersedes the old model2 node's OS-disk slab observation for the current node, without changing that historical result.

| Cache state | Requesting node | Peer candidate |
|---|---:|---:|
| Model-cache resident payload before the interval | 0 bytes | 61,066,575,656 bytes |
| Model-cache resident payload at 05:18 | **41,429,531,144 bytes / 38.584 GiB** | **61,066,575,656 bytes / 56.873 GiB** |
| `memory_pressure` dirty-discard increase | **+1,185** | 0 |

The requesting node retains only approximately **67.84% of the model-size denominator**. That is a residency comparison, not this load's local-hit byte percentage. NVMe is in use, but full-model local residency is not established; a subsequent reload cannot be assumed to avoid peers. Dirty discards were recorded, but these cumulative counters do not prove the cause of the loading duration or a present memory-pressure problem. Both dataplanes also reported empty active RDMA rails; NIC capability alone does not prove RDMA transport was used.

### 22.5 Verification result and remaining limits

**Verified conclusion:** the observed **29.27-second / 1.943 GiB/s** model2 load is supported predominantly by **peer-cache hits**, with some local hits and **no recorded new Blob origin fills**. Both nodes use raw NVMe, and the likely upstream source is the other node's populated NVMe-backed cache. The model2 node accumulates a partial local NVMe cache while serving the workload.

**Not established:** exact per-load peer/local byte percentages, exclusive peer identity for every request, physical NVMe/NIC bandwidth, RDMA use, full local model residency, or a single causal explanation for performance differences. Proving these would require a separately authorized controlled run with immediately adjacent counter snapshots and per-request/peer plus network/disk telemetry. No such new run was performed for this documentation update.

## 23. December 5, 09:17 model2 startup: 30.22-second peer-cache load on a new raw-NVMe node

Read-only inspection at **09:30:14–09:30:31 UTC** verified a **new startup**, not the 02:29 startup described in sections 21–22. Cache counters were captured at **09:30:27 UTC**. The reference document was master commit `3d5ca0931b8f93d413904442c0dd3541a9816743` (including section 22). Original Pod identities, events, logs, actual process environment, hardware discovery, open cache-device descriptors and integer counters were checked; all 16 model objects were checked using **HEAD/property requests only**.

**Result:** **61,066,575,656 bytes / 56.872680463 GiB streamed to CPU in 30.22 seconds**, or **1.881955 GiB/s / 2.020734 GB/s**. Evidence supports **predominantly peer-cache service with some local hits and no recorded new Blob origin fills**. Both active cache backends are raw NVMe, but the requesting node retains only part of the model. No exclusive per-request peer identity, precise local/peer byte fraction, or physical disk/network bandwidth is established.

No cluster configuration changes, restarts, cache flush/warmup, model-weight payload GETs, inference requests or new benchmarks were initiated by this inspection. The automatic startup-probe benchmark had already run as part of the application's startup. Raw evidence and credentials are not included in this repository.

### 23.1 Identity and startup timeline

Current inference Pod:

- `default/racer-model2-0`, UID **6b2aaa35-db0b-4e06-b739-66b42d1daa95**.
- Node `aks-ws9b0b084db-41606696-vmss000000`, **Standard_NC24ads_A100_v4**, 24 CPU, one NVIDIA GPU.
- Created **09:17:35**; racer-object started **09:17:53**; LMCache sidecar started **09:20:08**; main started **09:20:34**; Ready **09:24:42**. All current containers/sidecars restartCount=0.
- Main container ID `containerd://d3f09f8792ff0a566353b6d35eea358c50e48aa44ae79d4ecf3051611a6f9d6f`.
- Pod and both dataplane identities unchanged across before/after collection.

Prior 05:18 inference UID was `d2102b1a-3222-488b-8127-f26447e0b7df`, created 02:29:48 on **another node**, `aks-wscf5d8e5dd-13590631-vmss000000`. Name-filtered events include old Pods: the 08:58:25 forceful-termination eviction belongs to that prior UID; 09:05:45–09:16:01 mount failures belong to intermediate UID `d04bd2bb-d2cb-4793-b4a7-cd550da88421`, **not current startup**. The reason/operator behind these changes is not established.

Current-UID event evidence:

- 09:17:35–09:17:43 `FailedMount`: `/run/racer/kaito-model-cache/client is not a directory` (transient before local dataplane became ready).
- 09:17:53–09:20:07: LMCache `mcr.microsoft.com/aks/kaito/kaito-base:0.7.1` image pull **2m13.881s**.
- 09:20:26–09:20:33: main image pull **7.029s**.

| Measurement | Prior 02:29 run (05:18 inspection) | NEW 09:17 run |
|---|---:|---:|
| RunAI CPU stream | 29.27 s | **30.22 s** |
| Effective file-byte rate | 1.943036 GiB/s | **1.881955 GiB/s** |
| vLLM model loading, includes stream | 36.346277 s | **37.044343 s** |
| Subsequent engine init, includes compile | 93.82 s | **92.76 s** |
| Compilation within engine init | 44.46 s | **45.00 s** |
| Pod creation→main start | 16 s | **179 s** |
| Main start→Ready | 256 s | **248 s** |
| Pod creation→Ready | 272 s | **427 s** |
| Automatic startup benchmark measurement/phase | 65.4 / 70.1 s | **65.4 / 70.1 s** |

Exact raw log excerpts (`logs-racer-model2.txt`):

```text
2026-12-05T09:21:51.575473989Z INFO 12-05 09:21:51 file_streamer.py:69] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 30.22s, 1.9 GiB/s
2026-12-05T09:21:53.365210743Z (EngineCore pid=117) INFO 12-05 09:21:53 [model_runner.py:424] Model loading took 56.93 GiB memory and 37.044343 seconds
2026-12-05T09:23:26.157677432Z (EngineCore pid=117) INFO 12-05 09:23:26 [core.py:395] init engine (profile, create kv cache, warmup model) took 92.76 s (compilation: 45.00 s)
2026-12-05T09:24:41.746059740Z KAITO_BENCHMARK 2026-12-05T09:24:41Z benchmark_window elapsed_sec=65.4 delta_gen=37502 delta_prompt=411200
2026-12-05T09:24:41.794495599Z KAITO_BENCHMARK 2026-12-05T09:24:41Z drain_done elapsed=0.0s total_phase_elapsed=70.1s
```

Existing startupProbe is `python3 /workspace/vllm/benchmark_entrypoint.py`; its automatic benchmark explains much of engine-complete→Ready (~75.84 s). It happened before inspection; **we did not initiate it**. Timers overlap: stream belongs inside model-loading time and compile belongs inside engine-init time; do not sum all of these independently.

### 23.2 Model identity and runtime

All 16 shard names, sizes, ETags and modification times equal the 05:18 HEAD metadata. **61,066,575,656 bytes** includes safetensors headers. Index tensor-only total **61,064,245,248 bytes**, **18,867 weights**; neither tensor-only bytes nor the 56.93 GiB GPU-memory figure is the selected file-byte throughput denominator. Metadata identity is not a new full-content checksum.

- Model: Qwen/Qwen3-Coder-30B-A3B-Instruct; RunAI streamer path.
- Image digest unchanged: `sha256:e5173229168d85c07cce769fca5e33dfac6b5f84ee7faa405bdc310257e9e777`.
- Mapped provider SHA256 unchanged: `60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d`.
- Versions unchanged: RunAI **0.16.0**, vLLM **0.32.0+cu129**, torch **2.13.0+cu129**, LMCache **0.5.6**.
- Actual EngineCore PID117: **OMP_NUM_THREADS=1**, **SPT_NOENV=1**, provider concurrency **16**; Azure cache enabled, provider `.so` mapped.
- **Changed actual environment:** `VLLM_WORKER_MULTIPROC_METHOD` is **absent** in both current PID1 and PID117; prior actual PID1/PID118 had **spawn**. Do not describe the runtime as wholly identical. Absence in `/proc/.../environ` does not establish the library's selected/default multiprocessing method or its performance effect.
- `MKL_NUM_THREADS`, `OPENBLAS_NUM_THREADS`, `TORCH_NUM_THREADS`, `KAITO_RACER_PAGE_CACHE_PAGES` and RunAI stream concurrency/chunk/memory overrides are not set in current inspected process environment. Do not invent explicit values/defaults. Provider hash continuity supports same implementation, not proof of every effective default.
- Main CPU/memory resource requests and limits remain absent (only GPU request/limit); cgroup `cpu.max=max 100000`, weight=1, zero throttling and no OOM events recorded in this container. This does not exclude node contention or earlier cache memory pressure.

### 23.3 Immediate weight source: identity-gated evidence

#### Requesting node — NEW dataplane, no old counter subtraction

Current `unbounded-system/racer-6kp6m`, UID **131ca7af-3e39-4575-b1a8-39085c9a8e2a**, created 09:17:42/main started **09:17:47**, zero restarts. Container ID `containerd://1f1e3cfb5727a122eb785595c005e357995ff797d12d1ba83de2e98009b0d320`.

Prior `racer-7wxsl` UID `c5ab72b1-52be-42f1-8493-7c3e41e464f5` is a **different process on a different node**. Therefore current totals below must NOT be subtracted from the 05:18 requester counters or presented as old-to-new deltas.

| New process lifetime counter (09:17:47→~09:30:27) | Current |
|---|---:|
| Peer hits | **3,649** |
| Disk hits | **30** |
| Memory hits | **10** |
| Origin fills | **0** |
| Passthrough local-origin fills | **0** |
| Delivery bytes | **61,737,664,296** |
| Owned-class disk-read payload bytes | **503,316,480** |
| Cache resident payload | **38,960,597,400** |
| Dirty discards, memory_pressure | **1,346** |

Peer hits account for ~98.92% of the sum of these three **operation counters**, not 98.92% of bytes. Totals cover the new process's lifetime including startup, not immediately adjacent stream-window snapshots. Delivery equals model bytes +640 MiB but must not be equated to unique weight bytes or peer-wire traffic. Some local hits can be newly cached/repeated reads during the same startup; they do not prove a preexisting full local cache.

#### Strong peer candidate — SAME process, legitimate broad-window delta

`unbounded-system/racer-hmjnb`, UID **7f7ee7b8-7e1d-4ee0-b8b9-5530e127d4d7**, container ID `containerd://12db1a22d305538a322d63f660fb1867519de9fedcd123158f067cc1423f04bf`, started Dec 2 20:14:09; **same UID/container and zero restarts at 05:18 and 09:30**.

Window **05:18:49.226403→09:30:27.133892 UTC**, not isolated to 30.22 s:

| Metric | Before | After | Delta |
|---|---:|---:|---:|
| Disk hits | 102,384 | 105,986 | **+3,602** |
| Memory hits | 339 | 385 | **+46** |
| Peer hits | 0 | 0 | **0** |
| Origin/passthrough fills | 0 / 0 | 0 / 0 | **0 / 0** |
| Owned-class disk-read payload | 1,713,452,840,400 | 1,773,730,886,904 | **+60,278,046,504** |
| Delivery bytes | 1,545,706,531,817 | 1,545,706,531,817 | **0** |
| Cache resident payload | 61,066,575,656 | 61,066,575,656 | **0** |

Important correction preserved: **the peer candidate's delivery delta is ZERO for this interval**, not ~60 GB. Disk-read payload is a distinct counter. The older section-22 interval had delivery +1 byte; that is not this interval.

The new requester's peer hits plus this candidate's ~60.278 GB disk-read growth and full-model cache residency strongly support the path:

**peer's NVMe-backed Racer cache → peer transport → model2's local Racer/provider → RunAI CPU stream → model load**, with some model2 local-cache hits and local cache population.

There are two Racer dataplane Pods in the captured cluster inventory, but no per-request peer trace, so exclusive peer identity and byte attribution remain unproven. Zero recorded origin fills argues against a new Blob weight-payload cold load; it does **not** mean no HEAD/config/tokenizer/auth activity, nor that cached data never originated in Blob.

### 23.4 Actual NVMe backend, residency, and RDMA limits

Both `/debug/hardware` outputs report selector `^nvme-Microsoft_NVMe_Direct_Disk_[0-9a-fA-F]+$`, claimed device **259:1**. Sysfs identifies Microsoft NVMe Direct Disk. **Actual cache process `/proc/1/fd/*` descriptors on BOTH nodes point to `/host/dev/nvme0n1`**. Thus active raw-NVMe backing is confirmed, not inferred merely from available hardware or stale slab files. Current target startup logs also show `raw-device storage devices=1 workers=16 segments=894 segment_bytes=1073741824`.

- Current model2 residency: **38,960,597,400 bytes = 36.284884 GiB = 63.8002%** of model bytes.
- Prior model2 residency was 41,429,531,144 bytes / 38.584258 GiB (~67.84%). **These are different nodes/caches; do not call the difference an eviction delta.**
- Peer residency unchanged at all model-file bytes / 56.872680 GiB.
- Current requester lifetime `memory_pressure` dirty discards **1,346**, vs prior different-process count 1,185. Not a +161 same-cache delta, not proof of present pressure, and not established cause of load timing. Pending disk payload is zero at snapshot.
- Both report **empty active RDMA rails**; current startup logs show `stage=rdma-discover ... skipped=gid errno=22`. NIC capability does not establish RDMA use. Transport mode/bandwidth and physical NVMe throughput are not measured here.

### 23.5 Comparison against prior observations

| Historical/reference run | Stream time | Effective GiB/s | Interpretation |
|---|---:|---:|---|
| **NEW Dec 5 09:17 model2** | **30.22 s** | **1.881955** | New node/process; peer-dominant, raw NVMe on both nodes |
| Sections 21–22 Dec 5 02:29 model2 | 29.27 s | 1.943036 | Prior peer-dominant/raw-NVMe run, not current Pod |
| Section 19 Dec 4 same-node model-0 | 19.60 s | 2.901667 | Fully populated local raw-NVMe reference |
| Section 20 Dec 4 historical model2 | 124.74 s | 0.455930 | Older peer-dominant plus OS-disk slab backend |

Current stream vs 29.27 s: **0.95 s / 3.2456% longer**, effective throughput **3.1436% lower**. Vs 19.60 s: **54.1837% longer**, throughput **35.1423% lower**. Vs old 124.74 s: **4.12773× the effective throughput**. These are uncontrolled observational comparisons, not statistical regressions or causal attribution. Resource/concurrency/cache topology/history and process-env differences remain confounders. The historical OS-disk conclusion does not apply to this current raw-NVMe node.

### 23.6 Limits and next-step boundary

Not established: exact stream-window peer/local byte percentages, exclusive source peer for each request, physical disk/NIC bandwidth, RDMA transport, full local model residency, exact cause of the 0.95 s stream-time difference or forceful eviction. The ~05:18–09:30 peer delta can include unrelated activity. No pre-load snapshot exists for the newly created requester, so current lifetime totals cannot be retroactively made into a controlled per-load delta.

A controlled follow-up would need separate authorization for a load/restart and adjacent counter snapshots plus per-peer/request and disk/network telemetry. **No such controlled follow-up was executed for this inspection.**

## 24. December 6, 03:56 model-0 startup: concurrency 16 → 64, 35.67-second local warm-cache streaming

### Result and collection scope

The latest observed `racer-model-0` startup streamed **Qwen3-Coder-30B-A3B-Instruct** weights to CPU in **35.67 seconds**, with **1.594412 GiB/s** effective file-byte throughput. Full vLLM model loading took **42.153112 seconds**. Evidence strongly supports a **populated same-node, raw-NVMe-backed Racer cache**, not a new origin fill or observed peer-cache hit.

Read-only collection ran on **December 6, 2026, 05:19:45–05:20:15 UTC**, inspecting an already-running Pod created at **03:56:16 UTC**. This inspection did **not** restart or modify the workload, download model payload, generate inference traffic, or initiate a benchmark. The benchmark described below was already part of the workload's startup probe.

- Current Pod UID: `afcdef02-6566-44bd-9b72-cf8aae7f170b`; Ready=True; all container restart counts zero.
- Immediate previous Pod UID: `6dc9071a-232f-433f-bbd4-8098e1615809`; its independently captured stream completed at **03:22:56 UTC** in **39.79 seconds**.
- Both observations use the same GPU node, **Standard_NC24ads_A100_v4**, with **NVIDIA A100 80GB PCIe**.
- Published historical comparisons below use [the freshly retrieved reference at commit `a0fb72490114f9a14becbf8eadfb15f90b5dde7c`](https://github.com/andyzhangx/demo/blob/a0fb72490114f9a14becbf8eadfb15f90b5dde7c/llm/distributed-cache/racer-test-result.md), which ends at section 23. The 39.79-second observation is separate archived live evidence, not a section in that pinned reference.

### PARAMETER CHANGES: immediate previous Pod versus this startup

**The verified workload-configuration change is `KAITO_RACER_MAX_CONCURRENCY=16 → 64`.** It is present both in the main container's Pod environment and in the running provider-mapped EngineCore process. Comparing the complete Pod specs also found regenerated service-account projected-volume names; these are Pod-specific names, not a performance-tuning change.

The comparison includes **`spec.initContainers`**, not only `spec.containers`: both `racer-object` and `lmcache-mp-server` are restartable init-container sidecars (`restartPolicy: Always`). Their resource settings did **not** change between these two Pods.

| Setting / observed runtime | Previous 03:21 Pod | Current 03:56 Pod | Change |
|---|---|---|---|
| Provider `KAITO_RACER_MAX_CONCURRENCY` | **16** | **64** | **Changed: 4× configured concurrency** |
| `OMP_NUM_THREADS` in mapped EngineCore | Unset | Unset | Unchanged |
| `MKL_NUM_THREADS` / `OPENBLAS_NUM_THREADS` / `TORCH_NUM_THREADS` | Unset / unset / unset | Unset / unset / unset | Unchanged |
| `KAITO_RACER_PAGE_CACHE_PAGES` | Unset | Unset | Unchanged; no page-count tuning change |
| RunAI concurrency / chunk-size / memory overrides | Unset | Unset | Unchanged |
| `SPT_NOENV` / Azure cache enabled | `1` / `1` | `1` / `1` | Unchanged |
| Actual vLLM package | `0.34.0` | `0.34.0` | Unchanged |
| Actual PyTorch package | `2.14.0+cu130` | `2.14.0+cu130` | Unchanged |
| Actual LMCache package | `0.5.9+kaito.1` | `0.5.9+kaito.1` | Unchanged |
| Actual RunAI Model Streamer package | `0.16.0` | `0.16.0` | Unchanged |
| Main container resources | GPU request/limit `1/1`; no CPU/memory request or limit | Same | Unchanged |
| `racer-object` CPU request / limit | **`100m / 2`** | **`100m / 2`** | **Unchanged since immediate previous Pod** |
| `racer-object` memory request / limit | `128Mi / 512Mi` | `128Mi / 512Mi` | Unchanged |
| `lmcache-mp-server` resources | `{}`: no requests/limits | `{}`: no requests/limits | Unchanged |
| All containers' image, command and arguments | Same as current | Same as previous | Unchanged |

Immutable identities, verified unchanged between the two Pods:

- Main image: `docker.io/andyzhangx/kaito-vllm-racer@sha256:b5520a18933524ed6d25e2414ee66e8d498e99e8400cd780dab864ad94e3fa0b`.
- `racer-object`: `ghcr.io/azure/racer-object@sha256:5c43d6c4dd2a18998568be84252040f88f6be7b93ec2e55fdf0ddeb8a92663ba`.
- `lmcache-mp-server`: `docker.io/andyzhangx/kaito-base@sha256:1b4809cb41c7887d70cc0a697fe378b5eab19d051e625d822b8985a18a7f7a39`.
- Mapped provider library `/opt/kaito/racer/libkaito_racer_cache.so`, SHA256 `60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d`.

The main image's tag is `0.13.0-racer`; that tag is **not** the installed vLLM version. Main-container and LMCache-sidecar package metadata report the versions above. `racer-object` has no `python3`, so no Python-package inventory was obtained there; its immutable image digest was checked instead. No software was installed for inspection.

**Different comparison boundary — versus section 19:** that December 4 local warm-cache reference used **external `OMP_NUM_THREADS=1`**, provider concurrency **64**, `racer-object` CPU request/limit **4/8**, vLLM **0.32.0+cu129**, Torch **2.13.0+cu129**, and LMCache **0.5.6**. Its main image digest was `sha256:e5173229168d85c07cce769fca5e33dfac6b5f84ee7faa405bdc310257e9e777`; RunAI **0.16.0** and provider SHA matched this observation. Thus the sidecar CPU reduction and software/image differences are **historical-reference differences**, not new changes between the two December 6 Pods.

The current log explicitly reduces Torch threads **after model loading**:

```text
2026-12-06T03:57:48.812474742Z (EngineCore pid=203) INFO 12-06 03:57:48 [torch_utils.py:301] Reducing Torch threads from 24 to 1 for serving. Set OMP_NUM_THREADS in the external environment to override.
```

This does not establish equivalence to setting `OMP_NUM_THREADS=1` **before loading**, and does not prove every loading operation used 24 threads. The previous Pod has the same 24-to-1 serving transition. Current main-container cgroup snapshots show `cpu.max=max 100000`, CPU weight 1, zero recorded quota throttling and no OOM events; these lifetime observations do not exclude load-window CPU contention.

### Exact timing evidence and effective throughput

The following full timestamped lines were checked against the captured current log:

```text
2026-12-06T03:57:46.857624303Z INFO 12-06 03:57:46 file_streamer.py:69] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 35.67s, 1.6 GiB/s
2026-12-06T03:57:48.778352733Z (EngineCore pid=203) INFO 12-06 03:57:48 [model_runner.py:441] Model loading took 56.93 GiB memory and 42.153112 seconds
2026-12-06T03:58:22.093085803Z (EngineCore pid=203) INFO 12-06 03:58:22 [monitor.py:62] [backbone] torch.compile took 32.29 s in total
2026-12-06T03:59:09.489781521Z (EngineCore pid=203) INFO 12-06 03:59:09 [core.py:451] init engine (profile, create kv cache, warmup model) took 80.68 s (compilation: 32.29 s)
```

Read-only Blob HEAD metadata confirms **16 safetensors objects totaling 61,066,575,656 bytes = 56.872680463 GiB**. These are full file sizes, rather than the index's tensor-only byte total or vLLM's 56.93-GiB memory figure.

```text
Effective CPU-stream throughput
  = 61,066,575,656 / 2^30 / 35.67
  = 1.594412 GiB/s = 1.711987 GB/s
```

This is logical file bytes divided by the reported CPU-stream duration, **not physical NVMe, network or GPU bandwidth, and not inference tokens/s**. CPU streaming is nested within model loading; compilation is nested within engine initialization. Do not sum all four timers.

| UTC milestone | Current startup |
|---|---|
| Pod created | 03:56:16 |
| Main container started | 03:56:27 |
| CPU stream completed | 03:57:46.857624303; **35.67 s** |
| Model loading completed | 03:57:48.778352733; **42.153112 s** |
| Compilation timing emitted | 03:58:22.093085803; **32.29 s** |
| Engine initialization completed | 03:59:09.489781521; **80.68 s**, including compilation |
| vLLM server-start log | 03:59:10.444526647 |
| Existing startup benchmark measurement window | 03:59:22.575462816–04:00:27.897762427; **65.3 s** |
| Existing benchmark/drain phase completed | 04:00:27.946763564; broader phase **70.4 s** |
| Pod Ready=True | 04:00:28 |

Creation-to-Ready was **252 seconds**; main-container-start-to-Ready was **241 seconds**. Engine-complete-to-Ready was **78.51 seconds**, largely occupied by the existing benchmark phase. Its 65.3-second measurement window is nested within the 70.4-second phase. Neither the entire readiness interval nor that benchmark phase is weight-download time. Model loading plus subsequent engine initialization totals **122.833112 seconds**, still not the full startup duration.

### Where the weights came from: same-dataplane counters and active raw device

The local Racer dataplane retained Pod UID `7590390a-22f1-4413-8509-9ced92bd75dd`, the same container ID and running start time, and zero restarts across the archived and current snapshots. This continuity permits counter subtraction without crossing a dataplane reset.

The counter window is **03:45:01.396332–05:20:14.089735 UTC**, approximately **95.21 minutes**. It brackets the current startup but is **not** aligned to the 35.67-second stream. Initial and final current snapshots have identical core counters.

| Dataplane counter | Before | After | Delta |
|---|---:|---:|---:|
| Disk hits | 3,709 | 7,388 | **+3,679** |
| Origin fills | 3,649 | 3,649 | **0** |
| Peer hits / memory hits | 0 / 0 | 0 / 0 | **0 / 0** |
| Delivery bytes | 123,139,784,272 | 184,709,676,408 | **+61,569,892,136** |
| Owned disk-read payload bytes | 62,073,208,616 | 123,643,100,752 | **+61,569,892,136** |
| Indexed disk payload bytes | 61,066,575,656 | 61,066,575,656 | **0** |
| Disk publications | 3,649 | 3,649 | **0** |
| Request errors / dirty discards / pending bytes | 0 / 0 / 0 | 0 / 0 / 0 | **0 / 0 / 0** |

Delivery-byte growth equals owned disk-read payload growth, and both equal **one model-file total plus 480 MiB**. The extra bytes are not a larger model; without per-request tracing, their precise cause is unknown. Do not divide this broad-window byte delta by 35.67 seconds or convert request-hit counts into an exact cache-hit byte percentage.

Three independent observations identify the active storage backend:

1. `/debug/hardware` reports Racer's claim on **device `259:1`, `nvme0n1`, Microsoft NVMe Direct Disk**.
2. The running dataplane holds **`/proc/1/fd/12 -> /host/dev/nvme0n1`**, with additional FDs on the same device.
3. Its startup log records raw-device storage with **1 device, 16 workers, 894 segments and 1,073,741,824 bytes per segment**.

Although `df` for `/var/lib/racer/slabs` resolves to `/dev/root`, that directory is **not the active payload backend** demonstrated above. There is one current Racer DaemonSet dataplane, no active RDMA rails, and no observed peer-hit increase: this is not evidence of a peer/RDMA load.

**Attribution:** the evidence strongly supports **populated local raw-NVMe-backed Racer cache → provider → RunAI CPU stream**. It does not distinguish physical NVMe reads from OS page-cache service. Blob remains the logical object namespace and historical origin; zero new origin fills does not mean Blob was never accessed for metadata, configuration or tokenizer files, nor independently rule out every possible bypass request. The wide counter window cannot exclude unrelated traffic or establish exact per-load byte fractions.

### Comparison and interpretation

All throughput entries below use the same **61,066,575,656-byte** logical file total.

| Observation | CPU stream | Effective GiB/s | Model loading | Current stream elapsed-time difference |
|---|---:|---:|---:|---:|
| **Current Dec 6 03:56, local warm cache, concurrency64** | **35.67 s** | **1.594412** | **42.153112 s** | — |
| Previous live Dec 6 03:21 Pod, concurrency16 | 39.79 s | 1.429321 | 46.203644 s | **10.35% shorter** |
| Section 19, Dec 4 local warm cache, OMP=1 | 19.60 s | 2.901667 | 26.913631 s | **81.99% longer** |
| Section 21, Dec 5 peer-dominant load | 29.27 s | 1.943037 | 36.346277 s | **21.87% longer** |
| Section 23, Dec 5 new-node peer-dominant load | 30.22 s | 1.881955 | 37.044343 s | **18.03% longer** |

Against the immediate previous Pod, streaming improved by **4.12 seconds**, and effective throughput increased **11.55%**, alongside the verified concurrency **16 → 64** change. This is a single observational pair, **not a controlled demonstration that concurrency alone caused the improvement**.

Against section 19, throughput remains **45.05% lower**; against sections 21 and 23, it is **17.94% and 15.28% lower**. The historical comparisons differ in threading environment, software/image, sidecar resources, cache topology or cache history. They establish neither a causal version regression nor a physical NVMe slowdown, and do not isolate a peer-cache penalty.

**Bottom line:** this startup achieved **35.67-second CPU streaming from strongly evidenced local warm raw-NVMe-backed cache**, with an explicitly verified **provider concurrency increase to 64** and **unchanged immediate-prior images, packages and sidecar resources**. External OMP remains unset; the post-load serving-thread reduction must not be confused with the older pre-load OMP=1 setting. No controlled experiment or new benchmark was performed by this analysis.

## 25. December 6, 05:42 model-0 startup: OMP_NUM_THREADS=1, 20.11-second local warm-cache streaming

### 25.1 Result and observation scope

The latest observed `racer-model-0` startup streamed **Qwen3-Coder-30B-A3B-Instruct** weights to CPU in **20.11 seconds**, with **2.828080 GiB/s** effective file-byte throughput. Full vLLM model loading took **26.610134 seconds**. Evidence strongly supports reuse of **populated same-node, raw-NVMe-backed Racer cache**, with no new origin fills or peer hits in the identity-continuous observation window.

Read-only collection ran on **December 6, 2026, 07:19:14–07:20:18 UTC**. This is a **new Pod/startup**, not a reinspection of the section 24 Pod: current UID `5d473382-7b25-458a-80c2-4ba482577df2`, created **05:42:14 UTC**, replaces the previous UID `afcdef02-6566-44bd-9b72-cf8aae7f170b`, created at 03:56:16. Current identity remained stable during inspection; Ready=True and all main-container/restartable-sidecar restart counts were zero. Both observations use the same GPU node, **Standard_NC24ads_A100_v4 / NVIDIA A100 80GB PCIe**.

The inspection did **not** modify or restart the workload, download weight payload, generate inference traffic, or initiate a benchmark. The startup benchmark below is an existing workload probe. Historical comparisons use the report through section 24 at [commit `4d760fdc8a0d1be35ce551c53efa4600d3ea1ef7`](https://github.com/andyzhangx/demo/blob/4d760fdc8a0d1be35ce551c53efa4600d3ea1ef7/llm/distributed-cache/racer-test-result.md).

### 25.2 PARAMETER CHANGE: add OMP_NUM_THREADS=1; concurrency stays 64

**Compared with section 24, the only substantive Pod-spec change is adding `OMP_NUM_THREADS=1` to the main container.** This was verified by comparing the complete specs, matching environment variables by name and normalizing generated ServiceAccount projected-volume/mount names. The comparison includes both restartable init-container sidecars, `racer-object` and `lmcache-mp-server`, not just `spec.containers`.

```diff
 # racer-model container environment
+- name: OMP_NUM_THREADS
+  value: "1"
 # Unchanged:
 - name: KAITO_RACER_MAX_CONCURRENCY
   value: "64"
```

| Setting / observed runtime | Section 24: 03:56 startup | Current: 05:42 startup | Change |
|---|---|---|---|
| **External `OMP_NUM_THREADS`** | **Unset** | **`1`** | **Added before model loading** |
| Provider `KAITO_RACER_MAX_CONCURRENCY` | `64` | `64` | Unchanged; not another 16-to-64 change |
| `MKL_NUM_THREADS` / `OPENBLAS_NUM_THREADS` / `TORCH_NUM_THREADS` | All unset | All unset | Unchanged |
| `KAITO_RACER_PAGE_CACHE_PAGES` | Unset | Unset | No page-count tuning change |
| RunAI concurrency / chunk-size / memory overrides | Unset | Unset | Unchanged |
| `SPT_NOENV` / Azure cache enabled | `1` / `1` | `1` / `1` | Unchanged |
| vLLM / PyTorch | `0.34.0` / `2.14.0+cu130` | Same | Unchanged |
| LMCache / RunAI Model Streamer | `0.5.9+kaito.1` / `0.16.0` | Same | Unchanged |
| Main-container resources | GPU request/limit `1/1`; no CPU/memory requests or limits | Same | Unchanged |
| `racer-object` CPU request / limit | `100m / 2` | `100m / 2` | Unchanged |
| `racer-object` memory request / limit | `128Mi / 512Mi` | `128Mi / 512Mi` | Unchanged |
| `lmcache-mp-server` resources | `{}` | `{}` | Unchanged |
| All container imageIDs; commands/args; remaining spec settings | Same as current | Same as previous | Unchanged |

The actual provider-mapped **EngineCore PID112** confirms **`OMP_NUM_THREADS=1` and provider concurrency=64**. All three immutable container imageIDs and the provider SHA256 match section 24; the provider remains `60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d`. Package versions above were checked in the main container and LMCache sidecar. `racer-object` has no Python interpreter; its imageID was verified without installing tools or inferring a Python-package inventory.

In section 24, the log reduced Torch threads **24 → 1 only after model loading**, for serving. That is not equivalent to the current external OMP=1 setting present at process startup. This observation is consistent with the approximately 20-second OMP=1 regime in section 19, but a single before/after pair is **not a controlled causal proof**: background contention and cache history were not held constant through interleaved repeated trials.

### 25.3 Exact timing evidence and throughput

The following lines match the captured current log exactly:

```text
2026-12-06T05:43:30.550952932Z INFO 12-06 05:43:30 file_streamer.py:69] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 20.11s, 2.8 GiB/s
2026-12-06T05:43:32.492367162Z (EngineCore pid=112) INFO 12-06 05:43:32 [model_runner.py:441] Model loading took 56.93 GiB memory and 26.610134 seconds
2026-12-06T05:44:07.856060580Z (EngineCore pid=112) INFO 12-06 05:44:07 [monitor.py:62] [backbone] torch.compile took 34.35 s in total
2026-12-06T05:44:55.555014781Z (EngineCore pid=112) INFO 12-06 05:44:55 [core.py:451] init engine (profile, create kv cache, warmup model) took 83.03 s (compilation: 34.35 s)
2026-12-06T05:46:15.990252290Z KAITO_BENCHMARK 2026-12-06T05:46:15Z benchmark_window elapsed_sec=65.4 delta_gen=50371 delta_prompt=437928
2026-12-06T05:46:16.039305525Z KAITO_BENCHMARK 2026-12-06T05:46:16Z drain_done elapsed=0.0s total_phase_elapsed=70.4s
```

Read-only HEAD metadata again confirms **16 safetensors objects totaling 61,066,575,656 bytes = 56.872680463 GiB**; sizes and ETags match the prior observation. Effective throughput is `61,066,575,656 / 2^30 / 20.11 = 2.828080 GiB/s = 3.036627 GB/s`. This uses complete file bytes, not the tensor-only index total or vLLM's 56.93-GiB memory footprint. It is not measured physical NVMe/NIC/GPU bandwidth or inference tokens/s.

| Metric / milestone | Section 24 | Current |
|---|---:|---:|
| CPU streaming | 35.67 s | **20.11 s** |
| Complete model loading | 42.153112 s | **26.610134 s** |
| Subsequent engine initialization | 80.68 s | 83.03 s |
| Compilation, included in engine initialization | 32.29 s | 34.35 s |
| Existing benchmark measurement window | 65.3 s | 65.4 s |
| Existing broader benchmark/drain phase | 70.4 s | 70.4 s |
| Pod creation → Ready | 252 s | **242 s** |
| Main-container start → Ready | 241 s | **231 s** |

Current milestones: Pod created **05:42:14**, main container started **05:42:25**, stream completed **05:43:30.551**, model loading completed **05:43:32.492**, engine initialization completed **05:44:55.555**, and Ready condition timestamp **05:46:16 UTC**. The Ready timestamp has second precision; do not infer an ordering contradiction from the benchmark completion's fractional seconds within that same second.

Streaming is nested in model loading, and compilation is nested in engine initialization; do not add all four timers. Model loading plus subsequent engine initialization totals **109.640134 seconds**, not the entire startup. Engine-complete-to-Ready is approximately **80.44 seconds**, largely occupied by the existing benchmark phase. Thus **242 seconds is not model-download time**. Faster streaming does not produce an identical readiness reduction because the other phases also vary.

### 25.4 Weight source: populated local raw-NVMe cache, not observed peer/origin refill

The same local dataplane retained UID `7590390a-22f1-4413-8509-9ced92bd75dd`, containerID, running start time and zero restarts across the historical and current initial/final snapshots. All checked cumulative counters are monotonic; differences below do not cross a process reset.

The nearest historical window is **05:20:14.089735–07:20:16.816834 UTC**, approximately **120 minutes**, covering this startup but **not aligned to its 20.11-second stream**. Core counters did not change during the current inspection itself.

| Dataplane counter | Previous snapshot | Current snapshot | Delta |
|---|---:|---:|---:|
| Disk hits | 7,388 | 11,067 | **+3,679** |
| Origin fills | 3,649 | 3,649 | **0** |
| Peer hits / memory hits | 0 / 0 | 0 / 0 | **0 / 0** |
| Delivery bytes | 184,709,676,408 | 246,279,568,544 | **+61,569,892,136** |
| Owned disk-read payload bytes | 123,643,100,752 | 185,212,992,888 | **+61,569,892,136** |
| Indexed disk payload bytes | 61,066,575,656 | 61,066,575,656 | **0** |
| Disk publications | 3,649 | 3,649 | **0** |
| Request errors / dirty discards / pending bytes | 0 / 0 / 0 | 0 / 0 / 0 | **0 / 0 / 0** |

Delivery growth equals owned disk-read payload growth, both **one complete model plus 480 MiB**. The extra bytes do not change the model size; their precise cause is unknown without per-request tracing. Do not divide this broad-window delta by 20.11 seconds, report lifetime totals as this startup's bytes, or convert hit counts into exact byte percentages.

The active backend is established by three agreeing observations:

1. Hardware diagnostics report Racer's claim on **device `259:1` → `nvme0n1`, Microsoft NVMe Direct Disk**.
2. The running dataplane holds **`/proc/1/fd/12 -> /host/dev/nvme0n1`**, plus other FDs on the same device.
3. Its startup log records **raw-device storage: 1 device, 16 workers, 894 segments, 1,073,741,824 bytes per segment**.

The `/var/lib/racer/slabs` directory resolving to the OS root disk in `df` does not override this active raw-device evidence. Only one Racer DaemonSet dataplane is currently present and active RDMA rails are empty; this observation must not be described as peer/RDMA loading.

**Source assessment:** strong evidence for **warm local raw-NVMe-backed Racer cache → provider → RunAI CPU stream**, with no observed new origin fills or peer hits. Blob remains the logical object namespace and historical origin; zero new origin fills does not mean no Blob metadata/config/tokenizer access or rule out every possible bypass request. The approximately two-hour window may contain unrelated traffic and cannot establish exact per-load source fractions. Nor do logical disk-read counters distinguish physical NVMe I/O from possible OS page-cache service.

### 25.5 Historical comparison and interpretation

All effective rates below use the same complete-file byte total.

| Observation | External OMP | Provider concurrency | CPU stream | Effective GiB/s |
|---|---|---:|---:|---:|
| **Current 05:42 startup, local warm cache** | **1** | **64** | **20.11 s** | **2.828080** |
| Section 24, previous 03:56 startup, local warm cache | Unset | 64 | 35.67 s | 1.594412 |
| Earlier 03:21 startup, documented in section 24 | Unset | 16 | 39.79 s | 1.429321 |
| Section 19, historical local warm cache | 1 | 64 | 19.60 s | 2.901667 |
| Section 21, historical peer-dominant load | 1 | 16 | 29.27 s | 1.943037 |
| Section 23, historical peer-dominant load | 1 | 16 | 30.22 s | 1.881955 |

Relative to section 24, streaming is **15.56 seconds / 43.62% shorter**, with **77.37% higher** effective throughput, alongside the verified addition of external **OMP=1**. Model loading is **15.542978 seconds shorter**; creation-to-Ready improves by **10 seconds**, not 15.56 seconds.

The current stream is only **0.51 seconds / 2.60% longer** than section 19's 19.60-second observation, with **2.54% lower** effective throughput. This is a return to approximately 20-second observed performance, not proof of statistical equivalence. The current `racer-object` CPU request/limit remains **100m/2**, rather than section 19's **4/8**, and historical software/image versions differ. Historical peer runs also differ in topology and cache history and are not controls for a peer penalty.

**Bottom line:** adding **`OMP_NUM_THREADS=1`**, while keeping concurrency64, imageIDs, packages and sidecar resources unchanged, coincides with **20.11-second local warm-cache streaming**. The source remains strongly evidenced **local raw NVMe**, not a newly observed Blob fill or peer hit. Repeated interleaved tests with adjacent counters would be needed for stronger causal attribution; no such extra load or benchmark was initiated during this inspection.

## 26. December 6, 07:36 model-0 startup: concurrency 64 → 16 with OMP=1, 19.47-second local warm-cache streaming

### 26.1 Result and collection scope

The new `racer-model-0` startup streamed **Qwen3-Coder-30B-A3B-Instruct** weights to CPU in **19.47 seconds**, with **2.921042 GiB/s** effective complete-file throughput. Full vLLM model loading took **25.936696 seconds**. Evidence strongly supports a **populated same-node, raw-NVMe-backed Racer cache**, without observed new origin fills or peer hits in the continuous-dataplane counter window.

Read-only collection ran on **December 6, 2026, 07:49:46–07:52:44 UTC**. Current Pod UID `c270c84d-e006-4654-8a6b-ce8ac52d4788` was created at **07:36:31**, replacing the section 25 Pod `5d473382-7b25-458a-80c2-4ba482577df2`. This is a **new startup**, not a reinspection of the 20.11-second run. Current identities remained stable during inspection; Ready=True and every main-container/restartable-sidecar restart count was zero. The GPU node is unchanged: **Standard_NC24ads_A100_v4 / NVIDIA A100 80GB PCIe**.

This inspection did **not** modify or restart the workload, download weight payload, generate inference traffic, or initiate a benchmark. The automatic benchmark below already belongs to the workload startup probe. Historical comparisons use [the report through section 25 at commit `344e9e2260770cf6490059411efc89ec6df9aefb`](https://github.com/andyzhangx/demo/blob/344e9e2260770cf6490059411efc89ec6df9aefb/llm/distributed-cache/racer-test-result.md).

### 26.2 PARAMETER CHANGE: concurrency 64 → 16; OMP_NUM_THREADS remains 1

**The only substantive Pod-spec change since section 25 is `KAITO_RACER_MAX_CONCURRENCY: 64 → 16`.** This was verified by comparing complete specs, matching environment variables by name and normalizing generated ServiceAccount projected-volume/mount names. Both restartable init-container sidecars were included.

```diff
 # racer-model container environment
 - name: KAITO_RACER_MAX_CONCURRENCY
-  value: "64"
+  value: "16"
 # Unchanged:
 - name: OMP_NUM_THREADS
   value: "1"
```

| Setting / observed runtime | Section 25: 05:42 startup | Current: 07:36 startup | Change |
|---|---|---|---|
| **Provider `KAITO_RACER_MAX_CONCURRENCY`** | **64** | **16** | **Reduced to one quarter of the configured concurrency** |
| External `OMP_NUM_THREADS` | `1` | `1` | Unchanged; already set before loading |
| `MKL_NUM_THREADS` / `OPENBLAS_NUM_THREADS` / `TORCH_NUM_THREADS` | All unset | All unset | Unchanged |
| `KAITO_RACER_PAGE_CACHE_PAGES` | Unset | Unset | No page-count tuning change |
| RunAI concurrency / chunk-size / memory overrides | Unset | Unset | Unchanged |
| `SPT_NOENV` / Azure cache enabled | `1` / `1` | `1` / `1` | Unchanged |
| vLLM / PyTorch | `0.34.0` / `2.14.0+cu130` | Same | Unchanged |
| LMCache / RunAI Model Streamer | `0.5.9+kaito.1` / `0.16.0` | Same | Unchanged |
| Main-container resources | GPU request/limit `1/1`; no CPU/memory requests or limits | Same | Unchanged |
| `racer-object` CPU request / limit | `100m / 2` | `100m / 2` | Unchanged |
| `racer-object` memory request / limit | `128Mi / 512Mi` | `128Mi / 512Mi` | Unchanged |
| `lmcache-mp-server` resources | `{}` | `{}` | Unchanged |
| All container imageIDs; commands/args; remaining spec settings | Same as current | Same as previous | Unchanged |

The actual provider-mapped **EngineCore PID112** confirms **OMP=1 / provider concurrency=16**. All three immutable container imageIDs and the provider SHA256 match section 25; the provider remains `60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d`. Package versions were checked in the main container and LMCache sidecar. The inference image tag `0.13.0-racer` is not the installed vLLM version. `racer-object` has no Python interpreter; its imageID was verified without installing tools or inventing a package inventory.

### 26.3 Exact timing evidence and effective throughput

These six full timestamped lines match the captured current log exactly:

```text
2026-12-06T07:37:45.823566645Z INFO 12-06 07:37:45 file_streamer.py:69] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 19.47s, 2.9 GiB/s
2026-12-06T07:37:47.725820326Z (EngineCore pid=112) INFO 12-06 07:37:47 [model_runner.py:441] Model loading took 56.93 GiB memory and 25.936696 seconds
2026-12-06T07:38:22.096076639Z (EngineCore pid=112) INFO 12-06 07:38:22 [monitor.py:62] [backbone] torch.compile took 33.35 s in total
2026-12-06T07:39:10.226103890Z (EngineCore pid=112) INFO 12-06 07:39:10 [core.py:451] init engine (profile, create kv cache, warmup model) took 82.47 s (compilation: 33.35 s)
2026-12-06T07:40:22.679002298Z KAITO_BENCHMARK 2026-12-06T07:40:22Z benchmark_window elapsed_sec=65.4 delta_gen=50414 delta_prompt=437928
2026-12-06T07:40:22.728779939Z KAITO_BENCHMARK 2026-12-06T07:40:22Z drain_done elapsed=0.0s total_phase_elapsed=70.3s
```

Read-only HEAD metadata again confirms **16 safetensors objects totaling 61,066,575,656 bytes = 56.872680463 GiB**, with sizes and ETags unchanged from section 25. Effective throughput is `61,066,575,656 / 2^30 / 19.47 = 2.921042 GiB/s = 3.136445 GB/s`. This uses complete-file bytes, not the tensor-only index total or vLLM's 56.93-GiB memory footprint. It is not measured physical NVMe/NIC/GPU bandwidth or inference tokens/s.

| Metric | Section 25 | Current |
|---|---:|---:|
| CPU streaming | 20.11 s | **19.47 s** |
| Complete model loading | 26.610134 s | **25.936696 s** |
| Subsequent engine initialization | 83.03 s | 82.47 s |
| Compilation, included in engine initialization | 34.35 s | 33.35 s |
| Existing benchmark measurement window | 65.4 s | 65.4 s |
| Existing broader benchmark/drain phase | 70.4 s | 70.3 s |
| Pod creation → Ready | 242 s | **232 s** |
| Main-container start → Ready | 231 s | **221 s** |

Current milestones: Pod created **07:36:31**, main container started **07:36:42**, stream completed **07:37:45.824**, model loading completed **07:37:47.726**, engine initialization completed **07:39:10.226**, and Ready condition timestamp **07:40:23 UTC**. Engine-complete-to-Ready is approximately **72.77 seconds**, largely occupied by the existing benchmark phase.

Streaming is nested in model loading; compilation is nested in engine initialization. Do not sum all four timers. Model loading plus subsequent engine initialization totals **108.406696 seconds**, still not the full startup. **232 seconds is not model-download time**, and the 10-second readiness improvement does not mean streaming improved by 10 seconds.

Events were **not empty**: startup probes recorded one early LMCache failure and an aggregated count of 14 main-container failures during startup, followed by Ready with zero restarts. These observations do not establish an ongoing failure, nor should duplicate aggregated event records be summed as separate incidents.

### 26.4 Weight source: populated local raw-NVMe cache

The local dataplane retained UID `7590390a-22f1-4413-8509-9ced92bd75dd`, containerID, running start time and zero restarts across section 25 and the current initial/final snapshots; earlier historical snapshots also match. Checked cumulative counters are monotonic, so the differences do not cross a process reset.

The nearest historical counter window is **07:20:16.816834–07:52:41.251466 UTC**, approximately **32.41 minutes**, covering this startup but **not aligned to the 19.47-second stream**.

| Dataplane counter | Section 25 final snapshot | Current final snapshot | Delta |
|---|---:|---:|---:|
| Disk hits | 11,067 | 14,746 | **+3,679** |
| Origin fills | 3,649 | 3,649 | **0** |
| Peer hits / memory hits | 0 / 0 | 0 / 0 | **0 / 0** |
| Delivery bytes | 246,279,568,544 | 307,849,460,680 | **+61,569,892,136** |
| Owned disk-read payload bytes | 185,212,992,888 | 246,782,885,024 | **+61,569,892,136** |
| Indexed disk payload bytes | 61,066,575,656 | 61,066,575,656 | **0** |
| Disk publications | 3,649 | 3,649 | **0** |
| Request errors / dirty discards / pending bytes | 0 / 0 / 0 | 0 / 0 / 0 | **0 / 0 / 0** |

Delivery growth equals owned disk-read growth, both **one complete model plus 480 MiB**. The extra bytes do not change the model size; their precise cause remains unknown without per-request tracing. Do not divide this broad-window delta by 19.47 seconds, report lifetime totals as this startup's bytes, or convert hit counts into exact byte percentages.

Core counters were unchanged **during the current inspection itself**. That only means there were no new reads then: this Pod's loading had already completed at 07:37. Source evidence comes from the identity-continuous historical window above, not from treating the inspection's zero delta as a new load measurement.

Three observations agree on the active backend: hardware diagnostics show Racer's claim on **device `259:1` → `nvme0n1`, Microsoft NVMe Direct Disk**; the process holds **`/proc/1/fd/12 -> /host/dev/nvme0n1`** plus other FDs on the same device; and its startup log records **raw-device storage with 1 device, 16 workers, 894 segments and 1,073,741,824 bytes per segment**. The `/var/lib/racer/slabs` directory resolving to the OS root disk does not override this active raw-device evidence. Only one Racer DaemonSet dataplane is currently present and active RDMA rails are empty.

**Source assessment:** strong evidence for **warm local raw-NVMe-backed Racer cache → provider → RunAI CPU stream**, with no observed new peer hits or origin fills. This is not a peer/RDMA observation. Blob remains the logical object namespace and historical origin; zero new origin fills does not mean no Blob metadata/config/tokenizer access or rule out every possible bypass request. The broad window may contain unrelated traffic and cannot establish exact per-load source fractions. Logical disk-read counters are not physical device-I/O measurements and do not distinguish physical NVMe reads from possible OS page-cache service.

### 26.5 Comparison and interpretation

All effective rates use the same complete-file byte total.

| Observation | External OMP | Provider concurrency | CPU stream | Effective GiB/s |
|---|---|---:|---:|---:|
| **Current 07:36 startup, local warm cache** | **1** | **16** | **19.47 s** | **2.921042** |
| Section 25, 05:42 startup, local warm cache | 1 | 64 | 20.11 s | 2.828080 |
| Section 24, 03:56 startup, local warm cache | Unset | 64 | 35.67 s | 1.594412 |
| Earlier 03:21 startup, documented in section 24 | Unset | 16 | 39.79 s | 1.429321 |
| Section 19, historical local warm cache | 1 | 64 | 19.60 s | 2.901667 |

Relative to section 25, streaming is **0.64 seconds / 3.18% shorter**, with **3.29% higher** effective throughput. Complete model loading is **0.673438 seconds shorter**. The observed difference is small: this single pair **does not prove concurrency16 is better than concurrency64** or establish statistical significance. Both configurations with external OMP=1 achieved approximately 20-second streaming under the observed warm-cache conditions.

Relative to the earlier OMP-unset/concurrency16 observation, streaming is **51.07% shorter**. That supports the association between external OMP=1 and the approximately 20-second regime, but it is not an interleaved repeated causal experiment. The current stream is only **0.13 seconds shorter** than section 19's 19.60 seconds; historical software and sidecar resources differ (section 19 CPU request/limit **4/8**, current **100m/2**). Historical peer observations likewise differ in topology and cache history and are not controls for a peer penalty.

**Bottom line:** reducing provider concurrency **64 → 16**, with **OMP=1 and all other normalized Pod settings, imageIDs, packages and sidecar resources unchanged**, coincides with **19.47-second local warm-cache streaming**. The evidence does not justify a claim that the lower concurrency caused a meaningful improvement. No additional benchmark or controlled experiment was initiated by the inspection.


## 27. December 6, 12:05 model-0 startup: RunAI 0.17.1, OMP unset, 18.89-second local warm-cache streaming

### 27.1 Result and observation scope

The new `racer-model-0` startup streamed **Qwen3-Coder-30B-A3B-Instruct** weights to CPU in **18.89 seconds**, with **3.010729511 GiB/s** effective complete-file throughput. Complete model loading took **25.096917 seconds**. The installed RunAI core and Azure packages are now **0.17.1**, with the `owned` API present; external **OMP_NUM_THREADS is unset** and provider concurrency remains **16**. Evidence strongly supports **predominantly local warm raw-NVMe-backed Racer cache, plus some local memory hits**, rather than a new peer-cache or origin-weight fill.

Read-only collection ran on **December 6, 2026, 12:46:13.613532–12:46:59.075029 UTC**, inspecting the workload's already completed startup. Pod `default/racer-model-0`, UID `6cf23a43-6ce0-4f41-bdc5-867f3d3acd84`, is **different** from the verified preceding 10:56 inspection's UID `f84bd917-7103-441b-b2b7-e9054fa77a45`. The previous inspection observed the **09:41 startup**, not a startup at 10:56. The new Pod was created at **12:02:00**, its main container started at **12:05:01**, and Ready became true at **12:08:41 UTC**. All workload and local-dataplane identities, container start times, imageIDs and zero restart counts remained stable across the initial/final captures.

The GPU node remains **Standard_NC24ads_A100_v4 / NVIDIA A100 80GB PCIe**, with NVIDIA driver **580.159.04**. No cluster mutation, restart, cache flush, package installation, weight-payload download, inference traffic, or benchmark was initiated by this inspection or publication. The benchmark timings below belong to the workload's existing automatic startup probe. Fresh Blob **HEAD metadata only** was collected to verify object sizes. Historical numbered comparisons use [the report through section 26 at commit `9001caf66cabe4da9e1eb557d2e2b8169df6cf23`](https://github.com/andyzhangx/demo/blob/9001caf66cabe4da9e1eb557d2e2b8169df6cf23/llm/distributed-cache/racer-test-result.md).

### 27.2 Runtime, parameters, resources and actual image changes

The actual provider-mapped **EngineCore PID203** confirms **OMP unset / SPT_NOENV=1 / provider concurrency=16**. This is process-environment evidence, not merely the desired Pod environment; unset OMP does **not** establish the actual in-process thread count. No thread-count query was injected into the engine.

| Setting / observed runtime | Previous verified 10:56 inspection | Current 12:05 startup |
|---|---|---|
| RunAI Model Streamer core / Azure extension | `0.16.0 / 0.16.0` | **`0.17.1 / 0.17.1`**; also verified in LMCache sidecar |
| vLLM / PyTorch | `0.34.0 / 2.14.0+cu130` | Same |
| LMCache | `0.5.9+kaito.1` | Same |
| `OMP_NUM_THREADS` | Unset | **Unset** |
| `MKL_NUM_THREADS` / `OPENBLAS_NUM_THREADS` / `TORCH_NUM_THREADS` | All unset | All unset |
| `SPT_NOENV` / `KAITO_RACER_MAX_CONCURRENCY` | `1 / 16` | **`1 / 16`** |
| Provider page-cache-pages override | Unset | Unset |
| RunAI concurrency / chunk-size / memory overrides | Unset | Unset |
| Main and LMCache `imagePullPolicy` | `IfNotPresent` | **`Always`** |
| Main GPU request / limit | `1 / 1` | Same; **no explicit CPU or memory requests/limits** |
| `racer-object` CPU request / limit | `100m / 2` | Same |
| `racer-object` memory request / limit | `128Mi / 512Mi` | Same |
| `lmcache-mp-server` resources | `{}` | Same; no explicit requests/limits |

Complete Pod-spec comparison, normalizing only generated ServiceAccount volume suffixes and environment ordering, finds **exactly two changes versus 10:56**: the main and LMCache restartable init-sidecar pull policies changed to `Always`. Versus section 26's 07:47 inspection, there is one additional change: **main `OMP_NUM_THREADS=1` was removed**. Commands, concurrency, CPU/memory/GPU resources and all other normalized settings are unchanged. Identical image tags do **not** mean identical runtime: the main and base images actually changed.

| Container | Tag | Previous immutable imageID | Current immutable imageID |
|---|---|---|---|
| `racer-model` | `andyzhangx/kaito-vllm-racer:0.13.0-racer` | `docker.io/andyzhangx/kaito-vllm-racer@sha256:b5520a18933524ed6d25e2414ee66e8d498e99e8400cd780dab864ad94e3fa0b` | `docker.io/andyzhangx/kaito-vllm-racer@sha256:e5e041b77c8cf4712df05c9765a7b3392df7dbb13263a9a77b7a4ac1b4608365` |
| `lmcache-mp-server` | `andyzhangx/kaito-base:0.7.1` | `docker.io/andyzhangx/kaito-base@sha256:1b4809cb41c7887d70cc0a697fe378b5eab19d051e625d822b8985a18a7f7a39` | `docker.io/andyzhangx/kaito-base@sha256:f4888f818f5c0a17a178e397bb8d715894914731e9c7ad7747483e5acbecb8a6` |
| `racer-object` | Digest-pinned | `ghcr.io/azure/racer-object@sha256:5c43d6c4dd2a18998568be84252040f88f6be7b93ec2e55fdf0ddeb8a92663ba` | Same |

The local dataplane image is `ghcr.io/azure/racer@sha256:1c2afb36bd0b7939934cc00ad628b8848d96e296cd5f4250f69d4aa536750e8a`. The actual mapped provider library remains `/opt/kaito/racer/libkaito_racer_cache.so`, SHA256 **`60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d`**, unchanged versus 10:56. `racer-object` has no Python interpreter; no packages were installed to inspect it, and its immutable imageID is retained instead.

Other effective configuration, retained for reproducibility:

- Model **Qwen/Qwen3-Coder-30B-A3B-Instruct**, Azure object namespace, `--load-format=runai_streamer`, `--dtype=bfloat16`, `--tensor-parallel-size=1`, `--gpu-memory-utilization=0.92`, `--max-model-len=auto`.
- `--config_format=auto`, `--tokenizer_mode=auto`, `--trust-remote-code`, `--served-model-name=qwen3-coder-30b-a3b-instruct`, `--reasoning-parser=qwen3`, `--enable-auto-tool-choice`, `--tool-call-parser=qwen3_xml`, `--shutdown-timeout=50`.
- `--compilation-config.pass_config.fuse_allreduce_rms=False`; KV events enabled with `--kv-events-config='{"enable_kv_cache_events":true}'`.
- `VLLM_USE_FLASHINFER_SAMPLER=0`, `VLLM_USE_DEEP_GEMM=0`, `VLLM_WSL2_ENABLE_PIN_MEMORY=1`.
- `RUNAI_STREAMER_EXPERIMENTAL_AZURE_CACHE_ENABLED=1`, provider library as above; Racer endpoint `http://127.0.0.1:18080`, `KAITO_RACER_TIMEOUT_MS=30000`, `KAITO_RACER_MAX_ATTEMPTS=3`, `KAITO_RACER_MAX_CONCURRENCY=16`.
- Racer-object sidecar: `--api=azure --cache=kaito-model-cache --listen=127.0.0.1:18080`. LMCache mode `sidecar`; server arguments `--isolated-ipc --tensor-parallel-size=1`.
- Main startup probe invokes `benchmark_entrypoint.py`, with `periodSeconds=10`, `timeoutSeconds=600`, `failureThreshold=193`; readiness checks `/health` on port 5000, initial delay 30 seconds, period 10 seconds. These probe boundaries are not the model-loading timer.

### 27.3 The installed `owned` API now avoids the explicit vLLM fallback clone

RunAI 0.17.1's installed `SafetensorsStreamer.stream_files` API includes **`owned: bool=True`** (source SHA256 `9c0f5818dfad7fa7da23e0e9f80c651ce18ad2800522c6743d3b2af568e2ce73`). The installed vLLM `weight_utils.py` remains unchanged, SHA256 `b29c151f6db7e5ccc08fd43011cfd6217da9e75915af9325cd3e64707efaa419`: it detects the `owned` argument, passes `owned=True`, and yields `tensor if owned else tensor.clone()`.

Thus the installed API/source combination now takes the owned-supported branch and avoids **that explicit vLLM fallback `tensor.clone()`**, unlike the previous verified 0.16 runtime. This is **installed API/source evidence, not an instrumented historical call stack**, and is **not a claim of zero copies throughout the pipeline**. RunAI also changed its streaming implementation; the new log reports:

```text
Rank 0: CPU ring 18 x 2.1 GiB = 37.3 GiB for 56.9 GiB in 16 file(s)
```

Do not assign all observed improvement exclusively to clone avoidance, or treat the ring-size message as a measured process-memory peak.

### 27.4 Exact timings, throughput and startup boundaries

These lines match the captured current main-container log:

```text
2026-12-06T12:06:04.519999904Z INFO 12-06 12:06:04 safetensors_streamer.py:236] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 18.89s, 3.0 GiB/s
2026-12-06T12:06:06.268798752Z (EngineCore pid=203) INFO 12-06 12:06:06 [model_runner.py:441] Model loading took 56.93 GiB memory and 25.096917 seconds
2026-12-06T12:06:39.233379040Z (EngineCore pid=203) INFO 12-06 12:06:39 [monitor.py:62] [backbone] torch.compile took 31.93 s in total
2026-12-06T12:07:26.421608540Z (EngineCore pid=203) INFO 12-06 12:07:26 [core.py:451] init engine (profile, create kv cache, warmup model) took 80.12 s (compilation: 31.93 s)
2026-12-06T12:08:40.903619452Z KAITO_BENCHMARK 2026-12-06T12:08:40Z benchmark_window elapsed_sec=65.3 delta_gen=50456 delta_prompt=437928
2026-12-06T12:08:40.953027370Z KAITO_BENCHMARK 2026-12-06T12:08:40Z drain_done elapsed=0.0s total_phase_elapsed=70.2s
```

Fresh HEAD metadata confirms **16 safetensors objects totaling 61,066,575,656 bytes = 56.872680463 GiB**, with sizes, ETags and modification times matching the preceding capture. Effective throughput is **`61,066,575,656 / 2^30 / 18.89 = 3.010729511 GiB/s = 3.232746197 GB/s`**. This is logical complete-file throughput, not measured physical NVMe, network or GPU bandwidth; the log's 56.9 GiB and 3.0 GiB/s are rounded. vLLM's 56.93-GiB memory footprint is not the input-byte denominator.

| Stage | Elapsed | Boundary |
|---|---:|---|
| RunAI CPU streaming | **18.89 s** | Included in model loading |
| Complete model loading | **25.096917 s** | Includes streaming and remaining model setup/transfer |
| Subsequent engine initialization | **80.12 s** | Profile, KV cache and warmup |
| `torch.compile` | **31.93 s** | Included in engine initialization |
| Model loading + engine initialization | **105.216917 s** | Do not add stream or compile again |
| Existing automatic benchmark measurement | **65.3 s** | Separate from model-weight loading |
| Existing benchmark/drain total phase | **70.2 s** | Contains the measurement window |
| Pod creation → main-container start | **181 s** | Before main-container model loading |
| Main-container start → Ready | **220 s** | Wrapper, model/engine, benchmark and probes |
| Pod creation → Ready | **401 s** | Full observed startup, not weight download |

The previous verified Pod was created at **09:40:55**, main started **09:41:06**, and became Ready at **09:45:06 UTC**: **11 / 240 / 251 seconds** for pre-main / main-to-Ready / creation-to-Ready. The current model phase is faster and main-to-Ready is 20 seconds shorter, but total creation-to-Ready is **150 seconds longer** because pre-main grows to 181 seconds. Events report **163.018 seconds pulling the LMCache/base image** and **4.946 seconds pulling the main image**. These are **container-image downloads, not Blob model-weight fills**. Engine completion to Ready is approximately **74.58 seconds**, largely occupied by the existing benchmark phase.

### 27.5 Weight source: predominantly local warm raw NVMe, with memory hits

The nearest available pre-load metrics snapshot is from the verified 10:56 inspection. Local dataplane `unbounded-system/racer-qf55q` retained UID **`7590390a-22f1-4413-8509-9ced92bd75dd`**, containerID **`containerd://a618a40097d55c3cc1837141d0198d9114097cefef8877341404c022322dca19`**, running start **02:45:26 UTC**, imageID and zero restarts across that snapshot and the current captures. Checked cumulative counters are monotonic; no identity or reset discontinuity was detected.

The interval is **11:01:06.665891–12:46:55.539069 UTC**, roughly **106 minutes**, bracketing the new **12:05:45–12:06:04** stream but **not aligned to the load itself**. These are broad-window deltas, not exact per-load attribution.

| Dataplane counter | Nearest pre-load snapshot | Current final snapshot | Delta |
|---|---:|---:|---:|
| Requests | 21,654 | 25,509 | **+3,855** |
| Disk hits | 22,019 | 25,810 | **+3,791** |
| Memory hits | 60 | 124 | **+64** |
| Peer hits | 0 | 0 | **0** |
| Origin fills | 3,649 | 3,649 | **0** |
| Disk publications | 3,649 | 3,649 | **0** |
| Client-delivery bytes | 369,419,352,816 | 433,942,034,968 | **+64,522,682,152** |
| Owned-class disk-read payload bytes | 368,496,605,936 | 431,945,546,264 | **+63,448,940,328** |
| Nonowned-class disk-read payload bytes | 0 | 0 | **0** |
| Indexed resident disk payload bytes | 61,066,575,656 | 61,066,575,656 | **0** |
| Request errors / dirty discards / pending payload bytes | 0 / 0 / 0 | 0 / 0 / 0 | **0 / 0 / 0** |
| Peer verified responses | 0 | 0 | **0** |

- **Warm local NVMe-backed cache:** hardware diagnostics identify Racer's claimed **`259:1` → `nvme0n1`, Microsoft NVMe Direct Disk**, capacity **960,197,124,096 bytes**. Dataplane PID1 holds open FDs to **`/host/dev/nvme0n1`**, and its log explicitly reports **`raw-device storage devices=1`**. The empty slabs directory / overlay mount does not negate the active raw-device backend.
- **Some local memory service:** client delivery exceeds owned disk payload by exactly **1,073,741,824 bytes (1 GiB)**, consistent with the **+64 memory hits**, but not an event-aligned byte trace. Do not call this 100% physical NVMe I/O, or infer physical device bandwidth from logical counters.
- **No peer contribution observed:** peer hits and verified responses remain zero, only one current Racer DaemonSet dataplane is discovered and it is local, and active RDMA rails are empty. Client-delivery bytes are **not peer-transfer bytes**.
- **No new Racer origin weight fills observed:** origin fills/publications are unchanged. Lifetime **3,649** origin fills are historical population, not a new Blob weight download. This does **not** mean zero Blob requests: normal configuration/tokenizer/metadata access and the explicit HEAD calls can occur, and counters alone do not rule out bypass traffic.
- **Already resident:** indexed payload is **61,066,575,656 bytes before and after**, matching the 16-object size sum. Residency is neither a new content checksum nor a guarantee that the next load will hit cache.

Both delivery and disk-read deltas exceed one model. The interval can include unobserved traffic/retries; do not divide these deltas by 18.89 seconds or convert hit counts into exact per-load source fractions. Tracked counters did not change during the inspection itself because the startup had already finished; the source argument uses the continuous pre-load-to-post-load window, not that zero inspection delta.

**Source confidence is high for predominantly local warm raw-NVMe-backed cache with a small memory component, not exact event-aligned wire/I/O tracing.**

### 27.6 Comparisons and interpretation

All throughput comparisons use the same exact complete-file byte total. Negative elapsed change means the current stream is shorter.

| Reference observation | External OMP | Provider concurrency | Stream | Current elapsed change | Current throughput change |
|---|---|---:|---:|---:|---:|
| **Current RunAI 0.17.1, local warm cache** | **Unset** | **16** | **18.89 s** | — | — |
| Previous verified 10:56 inspection / 09:41 startup, RunAI 0.16 | Unset | 16 | 37.04 s | **-49.00%** | **+96.08%** |
| Section 26, 07:36 startup, local warm cache | 1 | 16 | 19.47 s | **-2.98%** | **+3.07%** |
| Section 25, 05:42 startup, local warm cache | 1 | 64 | 20.11 s | **-6.07%** | **+6.46%** |
| Section 24, 03:56 startup, local warm cache | Unset | 64 | 35.67 s | **-47.04%** | **+88.83%** |

Versus the preceding verified 0.16 run, complete model loading changes from **43.499276 → 25.096917 seconds**, a **42.30% reduction**. Versus section 26, model loading changes from **25.936696 → 25.096917 seconds**, about **3.24% shorter**. The approximately 3% edge over section 26 is a **single observation, not statistical evidence of a meaningful advantage**.

**Bottom line:** the deployed RunAI **0.17.1** runtime, with the `owned` API available and **OMP unset / provider concurrency16**, coincides with **18.89-second streaming and 25.096917-second full model loading** from a predominantly local warm NVMe-backed cache. The provider binary and resource settings stayed the same, but actual main/base images and RunAI implementation changed, and cache activity / CPU contention are not controlled. This is not a controlled causal experiment and does not prove that clone avoidance alone caused the improvement or that OMP tuning is universally unnecessary. Prior sections remain historical observations of their respective runtimes.


## 28. RunAI 0.17.1 same-configuration repeat — local warm NVMe cache, 19.01-second streaming (2026-12-06)

### 28.1 Observation identity and scope

This is a **new, already-completed startup**, not a reanalysis of section 27's Pod. `racer-model-0` UID **`016ace2b-6901-4324-a1d1-dcf9492a66e5`** was created at **13:11:22 UTC**, its main container started at **13:11:34**, and it became Ready at **13:15:14** on 2026-12-06. Read-only inspection ran **13:21:43–13:22:49 UTC**. Initial/final workload and local dataplane identities, container IDs, start times and immutable imageIDs were stable; all were Ready with **zero restarts**.

The normalized Pod spec, all workload imageIDs and native provider SHA256 are **unchanged from section 27** (reference master `04429b1254019b9aa0dcb08bd75a031aa38b9d94`). Normalization only removes the random service-account-volume suffix and environment ordering. This is a same-configuration observation, **not another RunAI upgrade**. Analysis did not restart anything, change the cluster/cache, install packages, download weight payloads, or trigger a load, inference or benchmark. The benchmark below was already run by the workload's startup probe. Only this report is published; raw evidence and credentials remain private.

### 28.2 Effective runtime, parameters and immutable identities

- Main and LMCache sidecar: **vLLM 0.34.0**, **PyTorch 2.14.0+cu130**, **LMCache 0.5.9+kaito.1**, RunAI core/Azure **0.17.1 / 0.17.1**.
- Actual provider-mapping **EngineCore PID 203** environment: **`OMP_NUM_THREADS` unset**, `SPT_NOENV=1`, **`KAITO_RACER_MAX_CONCURRENCY=16`**. MKL/OPENBLAS/TORCH thread overrides, RunAI concurrency/chunk/memory overrides and provider page-cache-pages override were unset. OMP unset is not a measurement of effective thread count; provider concurrency16 is not proof of RunAI's internal effective concurrency.
- Model **Qwen/Qwen3-Coder-30B-A3B-Instruct**; `--load-format=runai_streamer`, `--dtype=bfloat16`, `--tensor-parallel-size=1`, `--gpu-memory-utilization=0.92`, `--max-model-len=auto`. All remaining model/parser/compilation, LMCache and probe settings are unchanged from section 27.2.
- `RUNAI_STREAMER_EXPERIMENTAL_AZURE_CACHE_ENABLED=1`; provider `/opt/kaito/racer/libkaito_racer_cache.so`; endpoint `http://127.0.0.1:18080`; timeout **30000 ms**, maximum attempts **3**. Object sidecar: `--api=azure --cache=kaito-model-cache --listen=127.0.0.1:18080`.
- Main requests/limits **1/1 NVIDIA GPU**, with **no explicit CPU or memory requests/limits**; LMCache resources empty. Object sidecar CPU request/limit **100m/2**, memory **128Mi/512Mi**. Node **Standard_NC24ads_A100_v4**, **A100 80GB PCIe**, driver **580.159.04**. These are actual unchanged resources, not inferred CPU allocations.

| Component | Observed immutable imageID (unchanged versus section 27) |
|---|---|
| Main | `docker.io/andyzhangx/kaito-vllm-racer@sha256:e5e041b77c8cf4712df05c9765a7b3392df7dbb13263a9a77b7a4ac1b4608365` |
| LMCache/base | `docker.io/andyzhangx/kaito-base@sha256:f4888f818f5c0a17a178e397bb8d715894914731e9c7ad7747483e5acbecb8a6` |
| Object sidecar | `ghcr.io/azure/racer-object@sha256:5c43d6c4dd2a18998568be84252040f88f6be7b93ec2e55fdf0ddeb8a92663ba` |
| Local dataplane | `ghcr.io/azure/racer@sha256:1c2afb36bd0b7939934cc00ad628b8848d96e296cd5f4250f69d4aa536750e8a` |

Mapped native provider SHA256: **`60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d`**, also unchanged from the older 10:56 inspection. The object sidecar has no Python interpreter; its version probe failed without installing anything, so immutable image identity is used instead.

Installed `stream_files` exposes **`owned: bool=True`** (source SHA256 `9c0f5818dfad7fa7da23e0e9f80c651ce18ad2800522c6743d3b2af568e2ce73`). Installed vLLM `weight_utils.py` (SHA256 `b29c151f6db7e5ccc08fd43011cfd6217da9e75915af9325cd3e64707efaa419`) detects `owned`, passes `owned=True`, and uses `yield name, tensor if owned else tensor.clone()`. This API/source combination supports avoiding **that explicit fallback clone**, not a historical call-stack trace or proof of whole-path zero-copy. The unchanged log reports `CPU ring 18 x 2.1 GiB = 37.3 GiB for 56.9 GiB in 16 file(s)`; the installed source default memory cap is **40,000,000,000 bytes**. Ring size is not peak process memory.

### 28.3 Exact loading results and non-overlapping timing boundaries

HEAD-only validation of all **16** shards gives **61,066,575,656 bytes = 56.872680463 GiB**, with unchanged sizes, ETags and modification times versus section 27. Dividing complete-file bytes by **19.01 s** gives **2.991724380 GiB/s = 3.212339593 GB/s** logical streaming throughput; this is neither physical NVMe throughput nor measured peer-network bandwidth.

| Phase | Current | Boundary / interpretation |
|---|---:|---|
| RunAI stream to CPU | **19.01 s** | Included within full model loading |
| Full model loading | **25.194532 s** | Do not add streaming again |
| Subsequent engine initialization | **79.45 s** | Profile, KV-cache creation and warmup; includes compilation |
| `torch.compile` | **31.81 s** | Included within engine initialization |
| Model loading + engine initialization | **104.644532 s** | No double counting of stream/compile |
| Existing automatic benchmark measurement | **65.4 s** | Separate from weight loading |
| Benchmark/drain phase | **70.4 s** | Includes the measurement window |
| Pod creation → main start | **12 s** | Pre-main startup, not model loading |
| Main start → Ready | **220 s** | Wrapper, loading, engine, benchmark and probes |
| Pod creation → Ready | **232 s** | Complete startup wall clock |

Exact timestamped log excerpts:

```text
2026-12-06T13:12:36.673625967Z INFO 12-06 13:12:36 safetensors_streamer.py:236] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 19.01s, 3.0 GiB/s
2026-12-06T13:12:38.430985894Z (EngineCore pid=203) INFO 12-06 13:12:38 [model_runner.py:441] Model loading took 56.93 GiB memory and 25.194532 seconds
2026-12-06T13:13:57.910388959Z (EngineCore pid=203) INFO 12-06 13:13:57 [core.py:451] init engine (profile, create kv cache, warmup model) took 79.45 s (compilation: 31.81 s)
2026-12-06T13:13:11.279940903Z (EngineCore pid=203) INFO 12-06 13:13:11 [monitor.py:62] [backbone] torch.compile took 31.81 s in total
2026-12-06T13:15:13.979118012Z KAITO_BENCHMARK 2026-12-06T13:15:13Z benchmark_window elapsed_sec=65.4 delta_gen=50403 delta_prompt=437928
2026-12-06T13:15:14.028314532Z KAITO_BENCHMARK 2026-12-06T13:15:14Z drain_done elapsed=0.0s total_phase_elapsed=70.4s
```

The existing automatic benchmark configuration was **duration60 s / input2048 / output256 / concurrency68**; its logged result was **448,283.26 total TPM**, **2538.87 ms average TTFT**, **81.01 ms average TPOT**. These are startup-benchmark observations, not a new benchmark initiated by this analysis or isolated model-loading performance measurements.

Section 27's pre-main / main-to-Ready / create-to-Ready times were **181/220/401 s**, versus **12/220/232 s** here. The **169-second** end-to-end reduction is **entirely pre-main**; main-to-Ready is unchanged, so it must not be reported as faster weight downloading. Events show base/main image pulls of **638/621 ms**, versus **163.018/4.946 s** previously. Image-pull timings are not model Blob downloads; `imagePullPolicy=Always` does not prove all image layers were transferred again. Engine completion to Ready was **76.089612 s**, largely occupied by the existing benchmark phase.

### 28.4 Source attribution: local warm raw NVMe, with a small local-memory component

The nearest available pre-load snapshot is **2026-12-06T12:46:55.539069Z**; the final snapshot is **2026-12-06T13:22:46.012634Z**, a **35.841-minute** window bracketing approximately **13:12:17–13:12:36** streaming. Both refer to local dataplane **`racer-qf55q`**, UID **`7590390a-22f1-4413-8509-9ced92bd75dd`**, container **`a618a40097d55c3cc1837141d0198d9114097cefef8877341404c022322dca19`**, started **02:45:26 UTC**, with unchanged imageID and zero restarts. Shared cumulative counters are monotonic with no observed reset. Initial/final namespace-wide Pod listings show only this Racer dataplane and **no peer Pod**; RDMA rails are empty. Historical peer tests in sections 21/23 do not describe the current topology.

| Counter | Pre-load snapshot | Final snapshot | Delta |
|---|---:|---:|---:|
| `racer_requests_total` | 25,509 | 29,365 | **+3,856** |
| `racer_disk_hits_total` | 25,810 | 29,606 | **+3,796** |
| `racer_memory_hits_total` | 124 | 184 | **+60** |
| `racer_peer_hits_total` | 0 | 0 | **0** |
| `racer_origin_fills_total` | 3,649 | 3,649 | **0** |
| `racer_disk_publications_total` | 3,649 | 3,649 | **0** |
| `racer_delivery_bytes_total` | 433,942,034,968 | 498,481,494,336 | **+64,539,459,368** |
| `racer_disk_class_read_payload_bytes_total{classification="owned"}` | 431,945,546,264 | 495,478,372,672 | **+63,532,826,408** |
| `racer_disk_indexed_payload_bytes` | 61,066,575,656 | 61,066,575,656 | **0** |

Nonowned disk-read bytes, peer verified responses, passthrough local-origin fills, request errors, dirty discards, dirty-ciphertext admission usage, pending disk writes and pending payload bytes were all **0 → 0**. All selected counters were also unchanged during the read-only inspection itself.

- **Physical backing:** the hardware claim maps **`259:1 → nvme0n1`**, a **Microsoft NVMe Direct Disk**, capacity **960,197,124,096 bytes**; dataplane PID1 has multiple open FDs to `/host/dev/nvme0n1`, and its startup log explicitly says `raw-device storage devices=1 workers=16`. An empty filesystem slabs directory does not negate a raw-device backend.
- **Observed source:** disk **+3,796**, memory **+60**, peer/origin/publications **+0** support **high-confidence predominantly local warm raw-NVMe-backed cache**, plus a small local-memory component. Lifetime origin/publication counts of 3,649 describe previous cold population, not new weight fills in this window. There is no observed active peer/RDMA weight path.
- **Byte accounting:** delivery minus owned-class disk read is **1,006,632,960 bytes = 0.9375 GiB**, consistent with 60 local memory hits. Dataplane `owned` disk classification is not the RunAI `owned` tensor API. Client delivery bytes are not peer traffic.
- **Attribution limit:** delivery is approximately **1.0569×** the complete model size, and disk-read bytes also exceed one model copy. This broad window is **not exact per-load tracing**; do not force all bytes onto this startup or derive an exact per-load hit rate/physical disk rate. Aggregate resident bytes equaling the model size do not guarantee every object or future request is cached.
- **Blob limit:** zero origin-fill delta constrains the observed Racer path; it does **not** exclude Blob HEAD/metadata, bypass traffic outside these counters, or other unobserved traffic. This inspection actively made only shard HEAD requests, not weight-payload reads. “No new observed Racer origin weight fills” is not “no Blob access.”

### 28.5 Comparisons, validation and conclusion

Negative elapsed change means the current stream is shorter. Baselines must remain distinct:

| Reference | Runtime / OMP / provider concurrency | Stream | Current elapsed change |
|---|---|---:|---:|
| Section 27, same configuration | RunAI 0.17.1 / unset / 16 | 18.89 s | **+0.12 s / +0.635%** |
| 10:56 inspection of 09:41 startup | RunAI 0.16 / unset / 16 | 37.04 s | **-48.68%** |
| Section 26 | RunAI 0.16 / 1 / 16 | 19.47 s | **-0.46 s / -2.36%** |
| Section 25 | RunAI 0.16 / 1 / 64 | 20.11 s | **-5.47%** |

Full model loading versus section 27 changes **25.096917 → 25.194532 s**, only **+0.097615 s / +0.389%**. The same-configuration repeats are in the same performance range; these single observations establish **neither a meaningful regression nor statistical significance**. The 37.04-second OMP-unset baseline and section 26's 19.47-second OMP=1 baseline are different runs. Version/image/OMP differences and uncontrolled cache/CPU activity prevent attributing older comparisons solely to clone avoidance. Historical peer runs also differ in topology and are not controlled local-versus-peer comparisons.

Before publication, an independently executable validator was rerun against the private raw evidence: **73 checks PASS, 72 evidence-file SHA256 hashes verified**. It checks timing/byte arithmetic, identities, spec/image comparisons, runtime/API evidence, HEAD metadata, source counters and their limitations. Only the appended Markdown section is committed; all previous report bytes are preserved.

**Bottom line:** a new **RunAI 0.17.1 / OMP unset / provider concurrency16** startup reproduced **19.01-second streaming, 25.194532-second full model loading and 2.991724380 GiB/s logical throughput**, predominantly from the same local warm raw-NVMe-backed cache. The **169-second** overall startup gain versus section 27 came before the main container started, not from weight loading. No cluster changes or additional loads were performed for this report.

## 29. RunAI 0.17.1 model2 on a new node — remote warm-NVMe peer, 26.79-second streaming (2026-12-06)

### 29.1 Observation identity and scope

This is **model2's new, already-completed startup**, not section 28's model0 or the old model2 Pod. `racer-model2-0` UID **`c683c139-73d2-4b2e-9210-d235fdc3ba40`** was created at **13:48:49 UTC**, its main container started at **13:51:15**, and it became Ready at **13:55:03** on 2026-12-06, on node **`aks-wsdac3af66f-11335476-vmss000000`**. The first timed cache snapshot was **14:04:58.007326**, the final cache snapshot **14:06:19.238824**, and final Pod/dataplane identity collection ended **14:06:22.915259 UTC**. Initial Pod/log GETs preceded the first timed snapshot; no more precise inspection start is claimed. Initial/final workload and both dataplane identities, container IDs, immutable imageIDs, start times and restart counts were stable; all were Ready with **zero restarts**.

The reference report was freshly pinned to master **`698bb4faefb1506806b76846ff55971139933c05`** (through section 28). Inspection only read existing logs, runtime/source/environment, metrics, hardware/FDs and shard HEAD metadata. It did **not** modify the cluster, restart or clear caches, install packages, read weight payloads, or trigger loading, inference or benchmarks. The automatic benchmark below had already run during startup. Publication adds only this report section; raw evidence and credentials remain private.

### 29.2 Actual runtime, resources and configuration differences

- Main installed packages: RunAI core/Azure **0.17.1 / 0.17.1**, **vLLM 0.34.0**, **PyTorch 2.14.0+cu130**, **LMCache 0.5.9+kaito.1**. The LMCache sidecar's core/vLLM/PyTorch/LMCache versions match; its Azure package was not separately queried.
- Actual provider-mapping **EngineCore PID 203**: **`OMP_NUM_THREADS` unset**, `SPT_NOENV=1`, **`KAITO_RACER_MAX_CONCURRENCY=16`**, Azure cache enabled, provider `/opt/kaito/racer/libkaito_racer_cache.so`. `RUNAI_STREAMER_CONCURRENCY`, `RUNAI_STREAMER_MEMORY_LIMIT` and `RUNAI_STREAMER_CHUNK_BYTESIZE` are **unset**. Provider concurrency16 is not RunAI's internal concurrency; OMP unset is not a measured thread count. `SPT_NOENV=1` does not disable Racer's external NVMe cache.
- Main requests/limits are **1/1 NVIDIA GPU only**, with **no explicit CPU/memory requests or limits**; GPU **A100 80GB PCIe**, driver **580.159.04**. Object sidecar CPU request/limit **100m/2**, memory **128Mi/512Mi**; LMCache sidecar **`resources={}`**.
- LMCache PID1 configures lazy L1 capacity **105.25565147399902 GiB**, initially **1 GiB**; this is application cache capacity, **not a Pod memory limit**. Visible cgroup files say `cpu.max=max 100000`, `memory.max=max`; ancestor cgroups were not exhaustively checked, so these do not prove absence of all ancestor limits or CPU throttling.

| Component | Observed immutable imageID |
|---|---|
| Main | `docker.io/andyzhangx/kaito-vllm-racer@sha256:e5e041b77c8cf4712df05c9765a7b3392df7dbb13263a9a77b7a4ac1b4608365` |
| LMCache/base | `docker.io/andyzhangx/kaito-base@sha256:f4888f818f5c0a17a178e397bb8d715894914731e9c7ad7747483e5acbecb8a6` |
| Object sidecar | `ghcr.io/azure/racer-object@sha256:5c43d6c4dd2a18998568be84252040f88f6be7b93ec2e55fdf0ddeb8a92663ba` |
| Both dataplanes | `ghcr.io/azure/racer@sha256:1c2afb36bd0b7939934cc00ad628b8848d96e296cd5f4250f69d4aa536750e8a` |

Provider SHA256 **`60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d`** is unchanged from old model2 and section 28. Installed RunAI `stream_files` exposes `owned` (source SHA256 `9c0f5818dfad7fa7da23e0e9f80c651ce18ad2800522c6743d3b2af568e2ce73`); installed vLLM `weight_utils.py` (SHA256 `b29c151f6db7e5ccc08fd43011cfd6217da9e75915af9325cd3e64707efaa419`) signature-gates `owned=True` and yields the tensor, using `tensor.clone()` only in the unsupported-API fallback. This supports avoiding **that explicit clone**, not a historical execution trace or whole-path zero-copy claim.

Full normalized Pod-spec comparison only normalizes the generated service-account-volume suffix and environment ordering:

- **Versus old model2 (08:34 inspection):** exactly two differences—remove `OMP_NUM_THREADS=1`, and move node from `aks-ws528c7a5b9-24452643-vmss000000` to `aks-wsdac3af66f-11335476-vmss000000`. Old Pod UID was `5661cfbb-6e2d-4c43-88b5-5289b6b50dca`. Mutable main/base image tags are unchanged but **actual main/base digests changed**, with RunAI 0.16 → 0.17.1; object digest is unchanged. Identical image tags are not identical binaries.
- **Versus section 28 model0:** seven spec differences—workspace node-affinity value, main container name, hostname, subdomain, nodeName, and main/base `imagePullPolicy` **Always → IfNotPresent**. All three workload imageIDs match section 28. Different nodes, peer paths and cache state remain confounders; neither the RunAI upgrade nor OMP removal is isolated.

### 29.3 Exact loading results and timing boundaries

HEAD-only metadata for **16 shards** totals **61,066,575,656 bytes = 56.872680463 GiB**; object sizes, ETags and modification times match old model2 and section 28. Dividing these complete-file bytes by **26.79 s** gives **2.122907072 GiB/s = 2.279454112 GB/s** logical streaming throughput, **not physical disk or network bandwidth**.

| Phase | Current model2 | Old model2 | Boundary |
|---|---:|---:|---|
| RunAI stream to CPU | **26.79 s** | 32.89 s | Included in model loading |
| Full model loading | **33.026847 s** | 39.543246 s | Do not add stream again |
| Engine initialization | **81.36 s** | 85.53 s | Includes compilation |
| `torch.compile` | **32.60 s** | 34.44 s | Do not add to engine again |
| Model loading + engine | **114.386847 s** | — | Non-overlapping sum |
| Existing automatic benchmark measurement | **65.3 s** | 65.8 s | Separate from weight loading |
| Benchmark/drain phase | **70.5 s** | 71.1 s | Includes benchmark measurement |
| Pod creation → main start | **146 s** | 137 s | Pre-main, not weight streaming |
| Main start → Ready | **228 s** | 247 s | Includes wrapper/engine/benchmark/probes |
| Pod creation → Ready | **374 s** | 384 s | Complete startup wall clock |

Exact timestamped excerpts from the existing logs:

```text
2026-12-06T13:52:00.018316232Z INFO 12-06 13:52:00 safetensors_streamer.py:384] [RunAI Streamer] Rank 0: CPU ring 18 x 2.1 GiB = 37.3 GiB for 56.9 GiB in 16 file(s)
2026-12-06T13:52:26.292250298Z INFO 12-06 13:52:26 safetensors_streamer.py:236] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 26.79s, 2.1 GiB/s
2026-12-06T13:52:28.026398858Z (EngineCore pid=203) INFO 12-06 13:52:28 [model_runner.py:441] Model loading took 56.93 GiB memory and 33.026847 seconds
2026-12-06T13:53:01.676101734Z (EngineCore pid=203) INFO 12-06 13:53:01 [monitor.py:62] [backbone] torch.compile took 32.60 s in total
2026-12-06T13:53:49.425537665Z (EngineCore pid=203) INFO 12-06 13:53:49 [core.py:451] init engine (profile, create kv cache, warmup model) took 81.36 s (compilation: 32.60 s)
2026-12-06T13:55:02.064667116Z KAITO_BENCHMARK 2026-12-06T13:55:02Z benchmark_window elapsed_sec=65.3 delta_gen=50209 delta_prompt=433816
2026-12-06T13:55:02.113767457Z KAITO_BENCHMARK 2026-12-06T13:55:02Z drain_done elapsed=0.0s total_phase_elapsed=70.5s
```

Events report object/base/main image pulls of **2.095 / 93.367 / 4.017 s**. These are **container image pulls, not model Blob downloads**, and are already within the startup wall clock. Model loading minus stream is **6.236847 s**, not an independently measured copy or I/O cost. CPU ring capacity is not peak process memory.

### 29.4 Source attribution: new local dataplane, predominantly remote warm-NVMe peer

**The weight source is predominantly a remote peer backed by that peer's warm raw NVMe cache, plus small memory/local-hit components—not model2-local warm NVMe and not a Blob-cold payload load.** Both current Racer dataplanes were enumerated and checked.

New local dataplane **`racer-zdsw5`**, UID **`591ed0ab-7f1f-4961-9c6e-b05378298788`**, was created at **13:49:08 UTC** on model2's new node. It has **no pre-load counter baseline**: the following are **lifetime counts**, unchanged across this inspection, and must not be subtracted from the old local dataplane UID or labeled exact 26.79-second deltas.

| Local metric | Lifetime value |
|---|---:|
| Peer / disk / memory hits | **3,732 / 40 / 92** |
| Origin fills / passthrough-local-origin fills | **0 / 0** |
| Disk publications | **2,256** |
| Client delivery bytes | **64,690,454,312** |
| Owned-class disk-read payload bytes | **671,088,640** |
| Resident indexed payload bytes | **37,747,425,656 (35.155 GiB)** |
| Dirty discards due to memory pressure | **1,496** |
| Pending payload bytes / disk writes / dirty admission used | **0 / 0 / 0** |
| Request errors / diagnostic I/O errors | **0 / 0** |

Peer hits are **96.584% of the three hit counters**, not a measured byte fraction. Requests total **3,865** versus **3,864** summed hits; peer-verified responses **3,739** are a different counter. Do not force these into an identical accounting identity. Delivery exceeds one complete model and is neither unique-file bytes nor peer-network traffic. Resident payload is only **61.81%** of the model byte total, and dirty discards indicate incomplete retention/persistence of newly filled data. **Pending=0 does not prove all weights were persisted, and a subsequent entirely local-warm load is not guaranteed**; even matching aggregate resident/model sizes alone would not prove object coverage.

Remote peer **`racer-qf55q`**, UID **`7590390a-22f1-4413-8509-9ced92bd75dd`**, is on **`aks-ws1e53905ca-37388233-vmss000000`**. Its container `a618a40097d55c3cc1837141d0198d9114097cefef8877341404c022322dca19`, start **02:45:26 UTC**, imageID and zero restart count match section 28's dataplane. That section's **13:22:46.012634** snapshot is a real pre-load baseline; final **14:06:19.238824** gives a **2,613.226190-second (~43m33s)** window. Shared cumulative counters are monotonic, with no observed reset.

| Peer metric | Pre-load snapshot | Final snapshot | Delta |
|---|---:|---:|---:|
| Disk hits | 29,606 | 33,297 | **+3,691** |
| Memory hits | 184 | 226 | **+42** |
| Owned-class disk-read payload bytes | 495,478,372,672 | 557,254,803,312 | **+61,776,430,640** |
| Origin fills | 3,649 | 3,649 | **0** |
| Disk publications | 3,649 | 3,649 | **0** |
| Resident indexed payload bytes | 61,066,575,656 | 61,066,575,656 | **0** |
| Client delivery bytes | 498,481,494,336 | 498,481,494,336 | **0** |
| Client requests | 29,365 | 29,365 | **0** |

The peer's **+3,733 disk+memory hits** and approximately **57.53 GiB** owned-class disk reads strongly corroborate local **3,732 peer hits**, but the counts differ by one and this broad window can include other activity. It is **not exact per-load byte tracing**. Zero peer **client-delivery** delta does **not** mean no peer serving: peer-serving disk/owned-read counters and client-facing delivery measure different paths. Existing 3,649 origin fills describe earlier cold population, not new Blob payload fills here. Dataplane disk classification `owned` is distinct from RunAI's tensor `owned` API.

- **Physical backing on both nodes:** actual claim **`259:1 → nvme0n1`**, **Microsoft NVMe Direct Disk**, **960,197,124,096 bytes** each, distinct serials. Startup logs specify raw-device storage; `/proc/1/fd/* → /host/dev/nvme0n1` shows running dataplanes have the raw device open. Hardware presence alone is insufficient: local disk hits are small, while remote disk/owned-read increments support **remote NVMe-backed serving**.
- **RDMA:** both have **`rails=[]`**, active **0**, sent/received bytes **0**; discovery logged an mlx5_0 GID failure. There is **no active-RDMA evidence**; do not infer RDMA acceleration from Mellanox hardware or claim a complete transport trace.
- **Blob boundary:** zero observed Racer origin fills does not exclude HEAD/list/auth/metadata calls or uninstrumented bypass traffic. The analysis performed shard HEAD requests only. An `az://` model URL identifies the original object, **not the observed payload source**. Neither lifetime/local nor broad-window/peer counters establish physical disk or network throughput over 26.79 seconds.

### 29.5 Comparisons, validation and conclusion

| Reference | Cache path | Stream | Current stream elapsed change | Current logical throughput change |
|---|---|---:|---:|---:|
| Previous model2, 08:34 inspection | Peer-dominant, different Pod/node; RunAI 0.16 / OMP=1 | 32.89 s | **-18.55%** | **+22.77%** |
| Historical section 23 | Peer-backed historical run | 30.22 s | **-11.35%** | **+12.80%** |
| Section 28 model0 | Local warm NVMe; RunAI 0.17.1 / OMP unset | 19.01 s | **+40.93%** | **-29.04%** |

Full model loading versus previous model2 improves **39.543246 → 33.026847 s (-16.48%)**. Section 28's full model loading was **25.194532 s**, but it used a **different cache path**. Version, immutable images, OMP, node, local dataplane lifetime/cache state and observation time vary together; these are single observations, **not a controlled upgrade/OMP experiment or statistical proof**.

Before publication, the independent raw-evidence validator was rerun: **140 checks PASS; 88 evidence-file SHA256 hashes verified**, with the validation timestamp's manifest entry refreshed after rerunning. Checks independently recompute timings, shard bytes/ETags, rates/comparisons, stable identities, actual resources/environment/API/source hashes, normalized specs, image comparisons, raw-device evidence and counter windows. Only appended Markdown is committed, preserving all previous report bytes; no raw evidence or credentials are uploaded.

**Bottom line:** this new model2 startup achieved **26.79-second streaming, 33.026847-second model loading and 2.122907072 GiB/s logical throughput**, predominantly from a **remote warm raw-NVMe-backed peer**. It is faster than the previous peer-dominant model2 observation but slower than section 28's local-warm model0 path. The new local cache is **not proven fully populated**, and no cluster changes or additional loads were performed for this report.


## 30. Model0 local warm-cache repeat (2026-12-07)

### 30.1 New startup and exact results

This is a **new `racer-model-0` Pod**, UID `1cc0f575-8388-4f83-b5b1-c93f027d9a95`, not a reread of section 28's Pod or model2. On December 7 UTC it was created at **01:07:04**, its main container started at **01:07:16**, and it became Ready at **01:10:56**. Read-only diagnostic snapshots cover **01:36:06–01:36:32**; initial/final identities were stable and all containers had zero restarts. No reload, inference, benchmark or cluster change was triggered for this observation or publication.

The same **16 shards** total **61,066,575,656 bytes = 56.872680463 GiB**, verified by HEAD metadata with unchanged sizes/ETags. Dividing by **18.69 s** gives **3.042947055 GiB/s / 3.267339521 GB/s** of logical effective streaming throughput, not physical NVMe, NIC or RDMA bandwidth.

| Phase | Result | Boundary |
|---|---:|---|
| RunAI CPU streaming | **18.69 s** | Included in full model loading |
| Full vLLM model loading | **24.958288 s** | Do not add stream again |
| Engine initialization | **79.41 s** | Includes **31.30 s** compilation |
| Model loading + engine | **104.368288 s** | Non-overlapping sum |
| Existing automatic benchmark | **65.3 s** measurement / **70.3 s** phase | Already ran during startup; not rerun |
| Creation → main start / main start → Ready / creation → Ready | **12 / 220 / 232 s** | Startup wall clock, not weight-download time |

Exact lines from the existing startup logs:

```text
2026-12-07T01:08:18.706240204Z INFO 12-07 01:08:18 safetensors_streamer.py:236] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 18.69s, 3.0 GiB/s
2026-12-07T01:08:20.418298591Z (EngineCore pid=203) INFO 12-07 01:08:20 [model_runner.py:441] Model loading took 56.93 GiB memory and 24.958288 seconds
2026-12-07T01:09:39.861598556Z (EngineCore pid=203) INFO 12-07 01:09:39 [core.py:451] init engine (profile, create kv cache, warmup model) took 79.41 s (compilation: 31.30 s)
```

### 30.2 Actual versions and parameters

- **vLLM 0.34.0**, **RunAI core/Azure 0.17.1 / 0.17.1**, **PyTorch 2.14.0+cu130**, **LMCache 0.5.9+kaito.1**.
- Actual provider-mapping **EngineCore PID 203**: **`OMP_NUM_THREADS` unset**, **`SPT_NOENV=1`**, **`KAITO_RACER_MAX_CONCURRENCY=16`**. `KAITO_RACER_PAGE_CACHE_PAGES`, `RUNAI_STREAMER_CONCURRENCY`, `RUNAI_STREAMER_MEMORY_LIMIT` and `RUNAI_STREAMER_CHUNK_BYTESIZE` are unset. OMP unset is not a measured thread count; provider concurrency is distinct from RunAI's native concurrency.
- Main requests/limits: **one NVIDIA A100 80GB PCIe GPU only**, no explicit CPU/memory requests or limits. Object sidecar CPU request/limit **100m/2**, memory **128Mi/512Mi**; LMCache sidecar has no resource requests/limits.
- **No normalized Pod-spec differences versus sections 27/28**, and all three actual imageIDs and provider hash match section 28: main `sha256:e5e041b77c8cf4712df05c9765a7b3392df7dbb13263a9a77b7a4ac1b4608365`, base `sha256:f4888f818f5c0a17a178e397bb8d715894914731e9c7ad7747483e5acbecb8a6`, object `sha256:5c43d6c4dd2a18998568be84252040f88f6be7b93ec2e55fdf0ddeb8a92663ba`; provider SHA256 `60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d`.
- Installed RunAI exposes `owned`; installed vLLM signature-gates `owned=True` and avoids its unsupported-API `tensor.clone()` fallback. This is installed API/source evidence, **not historical call tracing or whole-path zero-copy proof**. The logged CPU ring is **18 × 2.1 GiB = 37.3 GiB** (rounded), not peak process memory.

### 30.3 Local warm-cache evidence and comparison limits

The current local dataplane is **`racer-qf55q`**, UID `7590390a-22f1-4413-8509-9ced92bd75dd`, the same continuously running process as section 28 and section 29's remote peer. The nearest available pre-load baseline is **December 6, 14:06:19.238824 UTC**; final metrics are **December 7, 01:36:28.717876**, an approximately **11.50-hour window**. Comparable cumulative counters are monotonic with no observed reset.

| Same-process metric | Broad-window delta |
|---|---:|
| Disk / memory hits | **+3,794 / +60** |
| Peer hits / origin fills / disk publications | **0 / 0 / 0** |
| Owned-class disk-read payload | **+63,499,271,976 bytes** |
| Client delivery | **+64,505,904,936 bytes** |
| Indexed resident payload | Unchanged at **61,066,575,656 bytes** |

Hardware claim **259:1 / Microsoft NVMe Direct Disk**, startup raw-device logs and actual open FDs to **`/host/dev/nvme0n1`** agree. Dirty/discard/error/pending counters are zero. Both current inventories contain only this same-node Racer dataplane; active RDMA rails are empty. These findings strongly support **local warm raw-NVMe-backed cache plus memory hits**, not a peer-dominant load or a new recorded Blob payload fill. Current topology does not establish topology throughout the overnight interval.

**The 11.50-hour deltas are not exact 18.69-second per-load counters or disk/memory byte percentages** and may include other activity. Delivery and owned-read bytes have different semantics and exceed one model pass; matching aggregate residency alone does not prove every shard hit at every instant. Zero origin-fill delta does not exclude Blob HEAD/metadata or uninstrumented bypass traffic.

Compared with section 28's same-configuration model0 **19.01 s**, the current stream is **0.32 s / 1.68% shorter** (logical throughput **+1.71%**); full model loading is **24.958288 versus 25.194532 s**. Both are approximately 19-second streams; a single repeat does not establish a meaningful performance improvement. Section 29's model2 **26.79 s** used a different, peer-dominant cache path, so it is **not a controlled upgrade comparison**. Historical table rows retain their original measurements and the December 4 throughput reference.

Private evidence validation records **94 checks PASS**; publication preparation independently verified all **86 manifest SHA256 hashes**, exact timing excerpts and byte/rate arithmetic without rerunning the evidence-mutating validator. Only this Markdown report is published; raw evidence, kubeconfig and credentials remain private.


## 31. Model0 02:08 load, historical recheck at 03:44 (2026-12-07)

### 31.1 One startup, not three measurements

**18.78 s / 3.028364242 GiB/s is the December 7 02:08 historical weight-streaming result, freshly reverified at 03:44 UTC, not a new test at inspection time.** This startup is new relative to section 30's 01:07 Pod, but the 02:12, 02:55 and 03:39 analysis requests all examined **the same Pod and the same load**, not three repetitions. The latter request's fresh cache snapshots span **03:43:49.124581–03:44:17.808553 UTC**, with final identity/log checks completed at **03:44:21.226943**. No reload, inference, benchmark, cache flush, image build or cluster modification was triggered by this recheck or publication.

`default/racer-model-0`, UID **`1ce888cd-cc29-43b4-a635-27b4d4984115`**, runs on `aks-ws1e53905ca-37388233-vmss000000`. It was created at **02:07:35**, the main container started at **02:07:47**, and it became Ready at **02:11:27**. Initial/final Pod and container identities, imageIDs and start times match the earlier inspections; all three containers remained **Ready with zero restarts**. The logs contain the same loading timers; all selected hit/payload/fill counters are unchanged from the first post-load **02:17** snapshot through **02:59** and **03:44**. Those post-load snapshots are not pre-load baselines.

Fresh **HEAD-only metadata** checks of all **16 shards** give **61,066,575,656 bytes = 56.872680463 GiB**, with sizes/ETags unchanged versus the earlier inspections and sections 28/30. Exact file bytes divided by **18.78 s** give **3.028364242 GiB/s / 3.251681345 GB/s**. These are logical effective streaming rates, not physical NVMe, NIC or RDMA bandwidth, and not full model-loading throughput.

| Phase | Result | Boundary |
|---|---:|---|
| RunAI CPU streaming | **18.78 s** | Included in full model loading; completed at **02:08:49.766687967** |
| Full vLLM model loading | **25.076916 s** | Includes streaming; completed at **02:08:51.556243927** |
| Engine initialization | **81.85 s** | Includes **32.84 s** compilation; completed at **02:10:13.438446161** |
| Model loading + engine | **106.926916 s** | Non-overlapping sum; do not add streaming/compilation again |
| Existing automatic benchmark | **65.3 s** measurement / **70.3 s** phase | Startup benchmark, completed at **02:11:26**; not rerun |
| Creation → main start / main start → Ready / creation → Ready | **12 / 220 / 232 s** | Wall-clock startup, not weight-download time |

The benchmark's existing configuration was **60 s, input 2,048 tokens, output 256 tokens, concurrency 68**. The **73.561554 s** engine-complete-to-Ready interval includes this startup work. Model-loading minus streaming is **6.296916 s**, not an independently measured disk phase.

Exact lines from the existing startup logs:

```text
2026-12-07T02:08:31.286656271Z INFO 12-07 02:08:31 safetensors_streamer.py:384] [RunAI Streamer] Rank 0: CPU ring 18 x 2.1 GiB = 37.3 GiB for 56.9 GiB in 16 file(s)
2026-12-07T02:08:49.766687967Z INFO 12-07 02:08:49 safetensors_streamer.py:236] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 18.78s, 3.0 GiB/s
2026-12-07T02:08:51.556243927Z (EngineCore pid=203) INFO 12-07 02:08:51 [model_runner.py:441] Model loading took 56.93 GiB memory and 25.076916 seconds
2026-12-07T02:10:13.438446161Z (EngineCore pid=203) INFO 12-07 02:10:13 [core.py:451] init engine (profile, create kv cache, warmup model) took 81.85 s (compilation: 32.84 s)
2026-12-07T02:11:26.740829657Z KAITO_BENCHMARK 2026-12-07T02:11:26Z benchmark_window elapsed_sec=65.3 delta_gen=50435 delta_prompt=437928
2026-12-07T02:11:26.789139949Z KAITO_BENCHMARK 2026-12-07T02:11:26Z drain_done elapsed=0.0s total_phase_elapsed=70.3s
```

Current image-pull events have expired. **Archived events from the earlier 02:55 inspection, matched to this same Pod UID**, record the object image already present, the base image pull taking **640 ms** and the main image pull **824 ms**. These are historical event observations, not freshly observed pulls, and are already within the **12 s** pre-main interval. They do not establish that all image bytes were downloaded remotely.

### 31.2 Actual deployed versions, parameters and images

- **vLLM 0.34.0**, **RunAI core/Azure 0.17.1 / 0.17.1**, **PyTorch 2.14.0+cu130**, **LMCache 0.5.9+kaito.1**; **one A100 80GB PCIe**, driver **580.159.04**.
- The actual provider-mapping **EngineCore PID 203** has **`OMP_NUM_THREADS` unset**, **`SPT_NOENV=1`**, **`KAITO_RACER_MAX_CONCURRENCY=16`**, Azure cache enabled **`RUNAI_STREAMER_EXPERIMENTAL_AZURE_CACHE_ENABLED=1`**, and library **`/opt/kaito/racer/libkaito_racer_cache.so`**.
- **`RUNAI_STREAMER_CONCURRENCY`**, **`RUNAI_STREAMER_CHUNK_BYTESIZE`**, **`RUNAI_STREAMER_MEMORY_LIMIT`**, **`KAITO_RACER_PAGE_CACHE_PAGES`**, **`MKL_NUM_THREADS`**, **`OPENBLAS_NUM_THREADS`** and **`TORCH_NUM_THREADS`** are unset. **Provider concurrency 16 is not an explicitly configured RunAI concurrency of 16**; unset OMP/native variables do not establish actual scheduler thread counts. Installed source defaults the memory limit to **40,000,000,000 bytes**; the logged CPU ring **18 × 2.1 GiB = 37.3 GiB** is rounded, not measured peak process memory.
- Main requests/limits contain **one GPU only**, with no explicit CPU/memory requests or limits; observed cgroup `cpu.max` is `max 100000` and `memory.max` is `max`. Object sidecar CPU request/limit **100m/2**, memory **128Mi/512Mi**; LMCache has no requests/limits. Idle inspection snapshots are not loading-stage profiles.
- **The entire normalized Pod spec has zero differences** versus the 02:12/02:55 inspections and sections 28/30, normalizing only randomized kube-api-access names and environment ordering. Commands, arguments, resources, probes and image-pull policies remain compared. All actual imageIDs, provider hash and checked Engine environment match; there is no observed new parameter deployment.
- Actual main image: `docker.io/andyzhangx/kaito-vllm-racer@sha256:e5e041b77c8cf4712df05c9765a7b3392df7dbb13263a9a77b7a4ac1b4608365`; base: `docker.io/andyzhangx/kaito-base@sha256:f4888f818f5c0a17a178e397bb8d715894914731e9c7ad7747483e5acbecb8a6`; object: `ghcr.io/azure/racer-object@sha256:5c43d6c4dd2a18998568be84252040f88f6be7b93ec2e55fdf0ddeb8a92663ba`.
- Provider SHA256: **`60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d`**. Installed `stream_files` supports **`owned`**; installed vLLM signature-gates **`owned=True`** and uses `tensor if owned else tensor.clone()`. This supports skipping that fallback clone, but is **installed API/source evidence, not a historical call trace or whole-path zero-copy proof**.
- The separately prepared **LMCache kaito.2 / OpenTelemetry 1.45.2** code changes are **not deployed to this Pod**. Do not substitute a recently pushed code/PR version for the observed **LMCache 0.5.9+kaito.1** runtime.

### 31.3 Local warm raw-NVMe evidence, with a valid pre-load baseline

The local dataplane is **`racer-qf55q`**, UID **`7590390a-22f1-4413-8509-9ced92bd75dd`**, on the same node as model0. Its container **`a618a40097d55c3cc1837141d0198d9114097cefef8877341404c022322dca19`** started **December 6 at 02:45:26 UTC**, has zero restarts, and runs `ghcr.io/azure/racer@sha256:1c2afb36bd0b7939934cc00ad628b8848d96e296cd5f4250f69d4aa536750e8a`. The identity is continuous across the pre-load baseline and all post-load inspections; no counters are differenced across a replaced dataplane.

The valid nearest available **pre-load** snapshot is **December 7, 01:36:28.717876 UTC**, before the **02:07** creation and **02:08** load. Final metrics are **03:44:17.808553**, a **7,669.090677 s / 127.818 min** broad window. All comparable cumulative counters are monotonic.

| Same-process metric | 01:36 pre-load | 03:44 final | Broad-window delta |
|---|---:|---:|---:|
| Requests | 33,219 | 37,074 | **+3,855** |
| Disk hits | 37,091 | 40,882 | **+3,791** |
| Memory hits | 286 | 350 | **+64** |
| Peer hits | 0 | 0 | **0** |
| Origin fills | 3,649 | 3,649 | **0** |
| Disk publications | 3,649 | 3,649 | **0** |
| Owned-class disk-read payload bytes | 620,754,075,288 | 684,203,015,616 | **+63,448,940,328** |
| Client delivery bytes | 562,987,399,272 | 627,510,081,424 | **+64,522,682,152** |
| Indexed resident payload bytes | 61,066,575,656 | 61,066,575,656 | **0** |

Nonowned disk reads, request errors, dirty discards, dirty admission, pending writes/payload, verified peer responses and passthrough local origin fills are all zero at both endpoints. The lifetime **3,649** origin fills/publications predate this startup; they are not new fills for this load.

The earliest available post-load snapshot, **02:17:05.476589**, already has the same final disk/memory/owned-read/delivery values. **All selected counters remain unchanged from 02:17 through 02:59:07.149625 to 03:44**, and during the fresh 03:43–03:44 inspection itself. The narrower pre-load-to-first-post-load interval is still **40.613 min**, not an isolated 18.78-second trace; extending it to 127.818 minutes adds no selected payload. Do not use either later inspection as a new load's baseline.

Hardware claim **259:1 / Microsoft NVMe Direct Disk**, startup log **`raw-device storage devices=1`**, and actual open FDs to **`/host/dev/nvme0n1`** independently agree on the active **local raw-NVMe backend**. The root/ext4 filesystem shown by `df` for `/var/lib/racer/slabs` is not that raw backend. Both fresh inventories contain only this local dataplane; model2 and its former `racer-zdsw5` dataplane are absent. Active RDMA rails are **`[]`**; installed NIC/mlx5 hardware alone does not demonstrate active RDMA. Current topology does not establish topology throughout the historical window.

Together these observations support **high-confidence, predominantly local warm raw-NVMe cache reuse plus local memory hits**, not a peer-dominant load or a new recorded Blob payload fill. The **64,522,682,152-byte delivery delta is 1.056596× model bytes** and exceeds owned-read payload by **1,073,741,824 bytes**. Different counter semantics, repeated reads or other broad-window activity prevent treating either as exactly one model pass, physical bandwidth or peer-network bytes. Server-side owned reads alone would not establish client peer delivery.

**Attribution limits:** these aggregate windows do not assign each hit/byte to this single load or prove an exact disk/memory fraction. **Zero origin fills does not exclude Blob HEAD/metadata or uninstrumented bypass**; the recheck itself explicitly performed 16 shard HEADs. A Blob URL identifies an object, not the actual payload source. Matching aggregate resident bytes and zero dirty/pending counters support a warm cache but do **not guarantee every shard will hit on the next load**. An idle recheck is not another performance measurement.

### 31.4 Comparison and publication validation

The publication checkout's prior master is [`c285ad08493db05da5f401862a2d7203ec75a500`](https://github.com/andyzhangx/demo/blob/c285ad08493db05da5f401862a2d7203ec75a500/llm/distributed-cache/racer-test-result.md), report blob `a83ef3a5955a46e5cc339fbb925dd2c8b2acbcca`, whose latest published result was section 30's **18.69 s**. The earlier private analyses of the 02:08 load had not added another published run.

| Reference | Reference streaming | Current streaming-time change | Current logical-throughput change |
|---|---:|---:|---:|
| Earlier inspections of this same 02:08 load | 18.78 s | **0%** | **0%** |
| Section 30, model0 local warm cache | 18.69 s | **+0.09 s / +0.482%** | **−0.479%** |
| Section 28, model0 local warm cache | 19.01 s | **−0.23 s / −1.210%** | **+1.225%** |
| Section 29, model2 peer-dominant cache | 26.79 s | **−8.01 s / −29.899%** | **+42.652%** |

The **0.09-second** difference from section 30 is in the same approximately 19-second range and does **not establish a meaningful regression**. Full model loading is **25.076916 versus 24.958288 s**, engine initialization **81.85 versus 79.41 s**, and main-start-to-Ready / creation-to-Ready remain **220 / 232 s**. Sections 28/29 are background observations, not controlled experiments; particularly, model2 used a different node and peer-dominant path, so its difference cannot be assigned solely to local versus peer access. The Summary retains the older 18.69-second row and the December 4 **19.60-second** ratio denominator; this new row is **1.04×** that historical reference.

Private evidence validation records **169 checks PASS**. Publication preparation independently verified all **102 manifest SHA256 hashes** without rerunning the evidence-mutating validator, and checked exact log excerpts, byte/rate/delta arithmetic, Markdown table columns, fences, anchors, secret patterns and preservation of prior detail sections. **Only this Markdown report is published**; private evidence, raw logs, kubeconfig, credentials and signed URLs are not uploaded.


## 32. Racer vs DACS: three cache scenarios

**Historical comparison snapshot, before the December 7 09:27 startup:** this section retains the older **0.476 GiB/s / 1.758×** origin-fill comparison. Its selection statements and ratios below are scoped to that snapshot. The current [Summary](#summary) supersedes all three DACS baselines with December scenario averages and uses section 34's newer Racer origin-fill observation; the Racer warm-cache selections remain unchanged.

This section directly compares the three requested inference-startup scenarios using the **latest available Racer observation for each cache path**, rather than applying the latest local-warm result to every scenario. DACS uses the explicitly selected **July 31, 2026, 15:26 UTC partial-cold** observation for the origin-fill comparison and the documented **September 12** host-local/cross-node warm observations. The first row is a mixed-cache historical baseline, **not a zero-cache measurement**. **No new benchmark, cache reset, pod restart or scale-out was performed to create this comparison.**

### 32.1 Measurement and selection rules

- **Model:** `Qwen/Qwen3-Coder-30B-A3B-Instruct`, approximately **56.87 GiB**. Rates below use the report's common model-byte reference, **61,066,575,656 bytes**, divided by the recorded **RunAI CPU-streaming time**. DACS September 12 logs independently report this exact byte count; the July 31 partial-cold log rounds the model size to 56.9 GiB and logs **277.4 MiB/s**, consistent with the displayed **~0.271 GiB/s**. This normalization is not a fresh byte/ETag verification of the historical model.
- **Metric:** effective complete-model CPU-streaming throughput in **GiB/s**. This is not physical NVMe/network bandwidth, token-generation throughput, full model-loading throughput, Pod-to-Ready throughput, or a cache-warmer's separate fill rate.
- **Direct ratio:** `Racer throughput / DACS throughput = DACS streaming time / Racer streaming time`, using the common size reference. **Above 1 means Racer was faster in these observations; below 1 means DACS was faster.** This is different from the detailed historical-results table's December 4 same-node reference column.
- **Historical selection by scenario:** this snapshot selected Racer's **December 2** origin-fill observation, **December 7** same-node warm load, and **December 6** cross-node peer-dominant load. The December 7 **08:25 UTC** inspection reconfirmed the existing **02:08 load**; it is not another run. At the time of this historical comparison, no newer origin-fill measurement was available; **section 33 now supplies one on the latest deployed runtime**.

### 32.2 Direct throughput comparison

The compact comparison table **at the beginning of [Summary](#summary)** now incorporates section 34's newer Racer origin-fill observation and the December DACS scenario averages. All three ratios below preserve this section's historical selections, not the updated Summary's ratios.

For the selected observations, Racer/DACS throughput is **1.758× for the origin-fill versus DACS partial-cold row**, **1.345× for same-node warm cache**, and **1.165× for cross-node warm cache**. These are **historical observed comparisons, not a controlled product benchmark**. The origin row deliberately retains the selected mixed-cache DACS baseline and must not be described as a matched zero-cache test.

### 32.3 Scenario evidence and boundaries

**1. Origin fill — first-start scenario, using the selected DACS partial-cold baseline**

- **Racer:** [section 18.5](#185-historical-comparison-including-december-2-origin-fill) preserves the **December 2, 02:18 startup** and its **119.43-second CPU stream**. The dataplane recorded **3,649 origin fills**, **3,649 disk publications** and **61,066,575,656 encrypted bytes**, supporting a full-model origin-fill/cache-persist lifecycle. It also recorded **30 disk hits / 480 MiB** of additional cache reads. These are lifetime snapshots, not a controlled, isolated 100%-miss trace. The cause of earlier cached entries not being reused was not established; this observation is the closest recorded Racer first-start data path, not proof that the test deliberately began with every cache empty.
- **DACS:** the [July 31, 2026, 15:26 UTC partial-cold record](dacs-test-result.md#2026-07-31-1526-utc--qwen3-coder-30b-a3b-instruct-66nj8-0-partial-cold-cache-empty-after-restart) places the workload on the **same node as `cache-sample-0`**. The cache had restarted at **15:08 UTC with an empty snapshot** and was filling while the model loaded. CPU streaming took **209.92 s**, with **277.4 MiB/s (~0.271 GiB/s)** logged; full model loading separately took **211.007970 s**.
- **Mixed-source evidence:** `ReadChunk Total=20729`, `PrefetchCache=17`, `RemoteCache=6169`, `RemoteClient=14543`, `ZeroCopy=0`. Cache categories total **6,186 chunks (29.84%)**, versus **14,543 Blob-direct chunks (70.16%)**. These are **chunk-count percentages, not measured byte shares**. Because placement was co-located, the `RemoteCache` category does not mean cross-node peer traffic here. This supports a **partial-cold/cache-filling** classification, not a 100%-miss no-cache claim.
- **Selection and comparison boundary:** this row uses the requested July 31 observation rather than the separate **August 24 `6tgdc-0` 41.8-second zero-client-cache-hit observation**. The latter remains documented in the DACS source but is not the selected baseline in this table. Racer's **119.43 s** versus DACS's **209.92 s** gives **209.92 / 119.43 ≈ 1.7577**, approximately **1.758×** effective throughput. The dates, software, cache states and persistence paths differ; **no fully controlled zero-hit, equal-software/equal-persistence cold A/B pair is established**. DACS's separately estimated **300 MB/s** background fill rate and its later pre-warmer timings are not substitutes for this CPU-streaming metric.

**2. Same-node warm cache — restart scenario**

- **Racer:** [section 31](#31-model0-0208-load-historical-recheck-at-0344-2026-12-07) and the Summary's latest **08:25 UTC** recheck establish **18.78 s / 3.028364 GiB/s**, predominantly **local warm raw NVMe plus memory**. Same-process pre-load-to-post-load counters show disk **+3,791**, memory **+64**, peer **0**, and origin fills **0**; hardware claims, raw-device logs and open device FDs support the NVMe source. Those broad-window hit counts are not per-load byte percentages.
- **DACS:** the [September 12 locality comparison](dacs-test-result.md#2026-09-12-follow-up--two-qwen3-coder-30b-a3b-instruct-warm-cache-pods-on-andy-aks135) places `zcbc2-0` on the **same node as `cache-sample-0`**, with **25.26 s** streaming, `RemoteClient=0`, `PrefetchCache=170`, and `RemoteCache=38163`. Despite the counter name `RemoteCache`, placement proves this is the **host-local warm path**, not a cross-node test. This is the latest documented same-node warm observation, not the faster but older July 31 **16.11-second** restart.
- This row compares the data path expected after an inference restart with preserved cache. It **does not assert that every selected historical observation was created by the same controlled pod-restart procedure**, or that the DACS cache backend was raw NVMe. DACS's separately recorded **49.06-second pre-warmer** is excluded from CPU-stream throughput, just as engine compilation and startup probes are excluded for Racer.

**3. Cross-node warm cache — another inference pod on a different node**

- **Racer:** [section 29](#29-runai-0171-model2-on-a-new-node--remote-warm-nvme-peer-2679-second-streaming-2026-12-06) records model2's **December 6** new-node startup: **26.79 s / 2.122907 GiB/s**. The requester had **3,732 peer / 40 disk / 92 memory hits** and **zero recorded origin fills**; the remote peer's raw-NVMe evidence and disk-read increase support **peer-dominant warm-cache reuse**, not exclusively peer-sourced bytes. These are lifetime/broad-window observations, not exact per-load byte shares. The requesting node retained only approximately **35.155 GiB** of the model, so this is not a fully warm local-cache result or a guarantee of complete local persistence.
- **DACS:** the same [September 12 comparison](dacs-test-result.md#2026-09-12-follow-up--two-qwen3-coder-30b-a3b-instruct-warm-cache-pods-on-andy-aks135) places `9gvk7-0` on a node **different from `cache-sample-0`**, with **31.21 s** streaming, `RemoteClient=0`, `PrefetchCache=132`, and `RemoteCache=38201`. This directly supports the cross-node warm-cache scenario. Its separate **26.39-second pre-warmer** is not included in the streaming metric.
- Zero recorded origin fills / Blob-direct chunks constrain the observed payload path; they **do not mean zero Blob HEAD, metadata, authentication or other uninstrumented requests**.

### 32.4 Interpretation

For the selected observations, **Racer has approximately 1.76× the throughput of the selected DACS partial-cold baseline in the origin-fill comparison, 1.35× with same-node warm cache, and 1.16× with cross-node warm cache**. The **1.76×** result is **not** a matched no-cache comparison: the DACS run had approximately **30% cache / 70% Blob-direct by chunk count**. These are numerical comparisons of effective streaming throughput, not claims that cache design alone caused the differences.

The selected observations span **July/September versus December**, with different software versions, client settings, cache implementations and potentially different storage/network conditions. Racer's December 2 origin-fill run predates the tuning/runtime used for the latest warm runs. A defensible current cold-start comparison requires new controlled tests of both systems with verified cold payload caches and aligned before/after counters, while separately timing cache persistence/prewarming and CPU streaming. Such tests have **not** been run or authorized as part of this documentation update.


## 33. Model0 new-node origin fill: 41.68-second streaming (2026-12-07)

**Historical snapshot:** the measurements and 5.036× comparison below describe the December 7 observation. Section 34 supplies the current Summary Racer origin-fill selection, while the Summary uses December DACS scenario averages. The original evidence and historical DACS comparison are preserved here.

### 33.1 Scope and identity

Read-only inspection at **09:47:03–09:48:19 UTC** examined a **new 09:27:37 startup**, not another recheck of section 31's 02:08 warm load. No restart, cache flush, model-payload download, inference traffic, benchmark or cluster mutation was initiated by this inspection or publication. Blob HEAD metadata verified the same **16 safetensors objects / 61,066,575,656 bytes**, with sizes and ETags matching the preceding inspection.

- Model: **Qwen/Qwen3-Coder-30B-A3B-Instruct**; Pod `racer-model-0`, UID `339f6bd6-8fa3-4874-b497-d9583add47bf`.
- New node: `aks-ws17cee7c87-35769154-vmss000002`; **Standard_NC24ads_A100_v4 / A100 80GB PCIe**, one GPU.
- New local dataplane UID `9f66f096-77e7-4f5d-b880-a475c0adbfdd`, created **09:28:02**, with raw-device startup at **09:28:33**, before model streaming. Do not subtract counters from the previous node/process.
- All three workload containers were Ready with zero restarts at inspection.

### 33.2 Runtime and effective configuration

| Item | Observed value |
|---|---|
| vLLM / PyTorch | **0.34.0 / 2.14.0+cu130 (CUDA 13)** |
| RunAI Model Streamer | **0.17.1** |
| LMCache | **0.5.9+kaito.1**, not the separately prepared kaito.2 changes |
| Provider-mapped EngineCore | PID **209**; `OMP_NUM_THREADS`, `MKL_NUM_THREADS`, `OPENBLAS_NUM_THREADS`, `TORCH_NUM_THREADS` unset |
| Provider configuration | `SPT_NOENV=1`, `KAITO_RACER_MAX_CONCURRENCY=16`; page-cache-pages override unset |
| RunAI overrides | Native concurrency, chunk-size and memory-limit overrides unset; provider concurrency is a different setting |
| Main resources | GPU request/limit **1/1**, no explicit CPU or memory requests/limits |
| `racer-object` resources | CPU request/limit **100m/2**; memory **128Mi/512Mi** |
| LMCache sidecar resources | No explicit requests/limits |

Provider SHA256 remains `60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d`, also matching the December 2 origin-fill capture. Actual immutable image identities:

| Container | Image digest |
|---|---|
| `racer-model` | `sha256:e5e041b77c8cf4712df05c9765a7b3392df7dbb13263a9a77b7a4ac1b4608365` |
| `lmcache-mp-server` | `sha256:f4888f818f5c0a17a178e397bb8d715894914731e9c7ad7747483e5acbecb8a6` |
| `racer-object` | `sha256:5c43d6c4dd2a18998568be84252040f88f6be7b93ec2e55fdf0ddeb8a92663ba` |
| Racer dataplane | `sha256:1c2afb36bd0b7939934cc00ad628b8848d96e296cd5f4250f69d4aa536750e8a` |

The main image/runtime match the preceding warm observation, but the node and dataplane process differ. Main-container cgroup snapshots show no recorded quota throttling or OOM; this does not exclude transient CPU contention. Unset OMP does not establish actual loading-thread count. No Python tooling was installed in `racer-object` to inspect packages.

### 33.3 Timings and exact log evidence

```text
2026-12-07T09:31:02.851212688Z INFO 12-07 09:31:02 safetensors_streamer.py:384] [RunAI Streamer] Rank 0: CPU ring 18 x 2.1 GiB = 37.3 GiB for 56.9 GiB in 16 file(s)
2026-12-07T09:31:43.773825026Z INFO 12-07 09:31:43 safetensors_streamer.py:236] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 41.68s, 1.4 GiB/s
2026-12-07T09:31:45.500806225Z (EngineCore pid=209) INFO 12-07 09:31:45 [model_runner.py:441] Model loading took 56.93 GiB memory and 48.225934 seconds
2026-12-07T09:32:20.178979620Z (EngineCore pid=209) INFO 12-07 09:32:20 [monitor.py:62] [backbone] torch.compile took 33.59 s in total
2026-12-07T09:33:09.698135765Z (EngineCore pid=209) INFO 12-07 09:33:09 [core.py:451] init engine (profile, create kv cache, warmup model) took 84.16 s (compilation: 33.59 s)
```

```text
Effective CPU-stream throughput
  = 61,066,575,656 / 2^30 / 41.68
  = 1.364507689 GiB/s
```

This is logical complete-file throughput, **not physical network/NVMe bandwidth, GPU throughput, full model-loading throughput or Pod-to-Ready throughput**. The logged 56.9 GiB and 1.4 GiB/s are rounded; model-loading memory consumption is not the byte denominator.

| Milestone / phase | UTC timestamp or duration |
|---|---|
| Pod created | **09:27:37** |
| Main container started | **09:30:15** |
| CPU stream | **41.68 s**, completed **09:31:43.773825026** |
| Full model loading | **48.225934 s**, completed **09:31:45.500806225** |
| Engine initialization | **84.16 s**, including **33.59 s** compilation |
| Pod Ready | **09:34:23** |
| Creation to Ready / main start to Ready | **406 s / 248 s** |
| Before main-container startup | **158 s** |

The startup events include a transient missing `racer-client` hostPath before dataplane initialization, **74.867 s** base-image pull and **3.027 s** main-image pull. The existing startup probe also runs its automatic benchmark. These are not CPU-stream time; CPU streaming is nested in model loading and compilation is nested in engine initialization, so the four timers must not all be added together.

### 33.4 Source: mostly Blob origin fill, with partial NVMe persistence

The new dataplane's lifetime counters were stable across the two post-load snapshots:

| Counter / observation | Value |
|---|---:|
| Origin fills | **3,676** |
| Local disk hits / memory hits | **117 / 75** |
| Peer hits | **0** |
| Origin-encrypted bytes | **61,519,560,488** |
| Owned publication payload / resident payload | **54,238,248,744 bytes each** |
| Resident payload in GiB / relative to model size | **50.5133 GiB / 88.8182%** |
| Dirty discards due to memory pressure | **434** |
| Pending writes / request errors | **0 / 0** |

Only one current dataplane was present and no active RDMA rails were reported. Hardware claims identify **259:1**, a Microsoft NVMe Direct Disk; raw-device startup logs and **17 open FDs to `/host/dev/nvme0n1`** confirm that raw NVMe is genuinely used. This is **origin fill while serving the model and persisting cache**, not a complete pre-existing local warm cache or an observed peer-payload load.

Important limits:

- There was **no pre-load zero snapshot**. These new-process lifetime counts strongly support the source classification, but are not exact event-aligned per-load byte percentages. Zero peer hits does not imply zero Blob metadata/authentication traffic.
- Encryption minus publication is **7,281,311,744 bytes = 434 × 16 MiB**, consistent with the memory-pressure dirty-discard accounting. Encryption exceeds unique model bytes by **27 × 16 MiB**; the cause of duplicate/re-read activity is unproven. Do not call encryption bytes unique Blob-download bytes.
- Resident bytes are an aggregate, not proof of per-object completeness. **The full model was not verified as persisted**, and an approximately 19-second fully warm next restart cannot be promised.
- The December 2 observation recorded full-model publication, while this inspection found partial persistence. The two observations do not establish equal cache-persistence work within the streaming window; counters collected after loading cannot measure that overlap precisely.

### 33.5 Historical comparisons and attribution

| Item | December 2 origin-fill startup | This December 7 startup |
|---|---|---|
| CPU streaming / throughput | **119.43 s / 0.476201 GiB/s** | **41.68 s / 1.364508 GiB/s** |
| Full model loading | **126.700019 s** | **48.225934 s** |
| vLLM | `0.32.0+cu129` | `0.34.0` |
| PyTorch | `2.13.0+cu129` | `2.14.0+cu130` |
| RunAI | `0.16.0` | `0.17.1` |
| LMCache | `0.5.6` | `0.5.9+kaito.1` |
| Provider concurrency | **64** | **16** |
| `racer-object` CPU request/limit | **4/8** | **100m/2** |

The same complete-file denominator yields **119.43 / 41.68 = 2.865403× throughput**, with **65.101% less streaming time**. The older source record is preserved in [section 18.5](#185-historical-comparison-including-december-2-origin-fill). This improvement is **not established as a CUDA 13-only or vLLM-version-only effect**:

1. **RunAI/vLLM loading-path evidence:** section 27 documents **37.04 → 18.89 s** warm-cache streaming with vLLM **0.34.0**, Torch **2.14/CUDA 13**, OMP unset, provider concurrency 16, provider binary and resource settings unchanged, but RunAI **0.16 → 0.17.1** and actual main/base images changed. RunAI 0.17.1's installed `owned=True` API enables vLLM to avoid its explicit fallback `tensor.clone()`. This is installed-source/API evidence, not an instrumented call stack or proof of zero copies throughout the pipeline. RunAI's implementation changed too; the gain cannot be assigned solely to clone avoidance or transferred numerically from warm cache to origin fill.
2. **CPU loading behavior matters:** sections 24–25 document **35.67 → 20.11 s** warm-cache streaming after external OMP changed from unset to 1 without a vLLM/CUDA version change. Upgrading to CUDA 13 alone did not guarantee the fast loading result. The current OMP is unset; it is not an OMP=1 repeat.
3. **Other differences remain:** provider concurrency, sidecar resources, node/process/cache state and persistence behavior differ. The sidecar received a smaller CPU allocation, not more CPU. There is no matched cold-cache A/B or per-stage profile to quantify each factor; Blob/network conditions and CPU contention are not controlled.

The stronger supported hypothesis is **combined loader-path improvements, including the RunAI 0.17.1/vLLM owned path**, rather than a proven CUDA-only gain. This remains a hypothesis about this particular origin-fill speedup, not a causal decomposition.

The preceding **18.78-second / 3.028364 GiB/s** observation was a **local warm-cache** load. This origin-fill stream takes **2.219× longer**; that is a different source scenario, not evidence of a warm-cache regression.

### 33.6 Updated DACS comparison and evidence boundary

Keeping the user-selected **July 31, 15:26 UTC DACS partial-cold** baseline (**209.92 s**, approximately **30% cache / 70% Blob-direct by chunk count**, not byte share), the updated effective-throughput ratio is:

```text
DACS stream time / current Racer stream time = 209.92 / 41.68 = 5.036468×
```

At publication, this updated the Summary origin-fill row to **Racer 1.36 GiB/s versus DACS 0.27 GiB/s, 5.036×**, leaving the warm selections unchanged. This historical comparison is now superseded in the Summary by the newer Racer origin-fill observation and December DACS scenario averages. The two systems were observed on different dates, versions and cache/persistence conditions; **this is not a matched zero-cache benchmark, not an intrinsic product-level advantage, and not a comparison of complete cache-fill bandwidth**. Section 32 retains the previous **1.758×** historical comparison for traceability.

Evidence was retained locally as `racer-model0-analysis-20261207-0946` (analysis summary, exact logs, Pod/runtime snapshots, hardware and dataplane counters, evidence hashes). Only this report is published: no kubeconfig, credential, private endpoint or raw diagnostic bundle is included. No new performance test was run to write this section.


## 34. December 8 model0 startup: 40.70-second origin-fill-dominant streaming

### 34.1 Scope, identity and result

A fresh read-only inspection at **2026-12-08 02:48:29–02:49:34 UTC** examined the current `default/racer-model-0`, not a recheck of the December 7 startup. The same **16 safetensors objects / 61,066,575,656 bytes** were verified using Blob **HEAD metadata only**; object sizes and ETags match the prior captures. No model-payload download, restart, cache flush, inference request, new benchmark or cluster mutation was initiated by the inspection or publication.

| Item | Observation |
|---|---|
| Model | Qwen/Qwen3-Coder-30B-A3B-Instruct |
| Workload Pod UID | `2f8527ba-5198-468c-aa86-173d8b673cbc` |
| Node | `aks-wscc96b27fa-65999116-vmss000000` |
| GPU | NVIDIA A100 80GB PCIe, driver `580.159.04` |
| Local dataplane UID | `c250e461-40f2-4a14-b27b-9a05251e1698` |
| Dataplane creation | **01:45:20 UTC**, before the workload |
| Main/init-sidecar readiness | All Ready, zero restarts; identities stable across inspection |

Exact model-container log evidence:

```text
2026-12-08T02:30:19.060993317Z INFO 12-08 02:30:19 safetensors_streamer.py:384] [RunAI Streamer] Rank 0: CPU ring 18 x 2.1 GiB = 37.3 GiB for 56.9 GiB in 16 file(s)
2026-12-08T02:30:59.096782739Z INFO 12-08 02:30:59 safetensors_streamer.py:236] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 40.7s, 1.4 GiB/s
2026-12-08T02:31:00.874701774Z (EngineCore pid=209) INFO 12-08 02:31:00 [model_runner.py:441] Model loading took 56.93 GiB memory and 47.805247 seconds
2026-12-08T02:31:35.547516239Z (EngineCore pid=209) INFO 12-08 02:31:35 [monitor.py:62] [backbone] torch.compile took 33.58 s in total
2026-12-08T02:32:24.529627068Z (EngineCore pid=209) INFO 12-08 02:32:24 [core.py:451] init engine (profile, create kv cache, warmup model) took 83.62 s (compilation: 33.58 s)
```

```text
Effective CPU-stream throughput
  = 61,066,575,656 / 2^30 / 40.70
  = 1.397363156 GiB/s
```

The log's 56.9 GiB and 1.4 GiB/s are rounded. This calculation is **logical complete-file throughput**, not physical Blob/NVMe bandwidth, GPU generation throughput or whole-startup throughput. The reported 56.93 GiB model memory consumption is not the file-byte denominator.

### 34.2 Startup timing: model loading is not the whole readiness delay

| Phase / milestone | UTC timestamp or duration |
|---|---|
| Pod created | **02:26:25** |
| Main container started | **02:29:32** |
| CPU streaming | **40.70 s** |
| Full model loading | **47.805247 s** |
| Engine initialization | **83.62 s**, including **33.58 s** compilation |
| Pod Ready | **02:33:38** |
| Creation → main start | **187 s** |
| Main start → Ready | **246 s** |
| Creation → Ready | **433 s** |

Events show a **169.122-second** base-image pull and **5.082-second** main-image pull. Those occur before main-container startup, not inside the CPU-streaming timer. Ready also includes the workload's existing automatic startup-probe work/benchmark; no benchmark was triggered for this inspection. CPU streaming is part of full model loading, and compilation is part of engine initialization: do not sum the overlapping timers as independent phases.

### 34.3 Runtime unchanged; this is not the new base-only build

| Component / setting | Current observation |
|---|---|
| vLLM / PyTorch | **0.34.0 / 2.14.0+cu130** |
| RunAI core / Azure extension | **0.17.1 / 0.17.1** |
| LMCache | **0.5.9+kaito.1** |
| Actual provider-mapped EngineCore | PID **209** |
| OMP / MKL / OpenBLAS / Torch thread overrides | All unset |
| `SPT_NOENV` / provider concurrency | **1 / 16** |
| Main runtime tag | `andyzhangx/kaito-vllm-racer:0.13.0-racer` |
| Main immutable image digest | `sha256:e5e041b77c8cf4712df05c9765a7b3392df7dbb13263a9a77b7a4ac1b4608365` |
| Provider SHA256 | `60c08df4a3101d0eda5e9066467ee62ad7a5caad23e7a1ef4407f811c9a8616d` |

Main and init-sidecar image identities, provider and package versions match the preceding December 7 captures. The base-only source change has **not** established a new runtime in this Pod: it still runs the existing derived Racer runtime image. Unset thread environment variables do not establish actual in-process thread counts.

Thus, comparisons below are not evidence of a new vLLM/CUDA/RunAI upgrade benefit or regression.

### 34.4 Source attribution: Blob origin fill dominates, not peer or full warm NVMe

The local dataplane's counters were stable between **02:48:33 and 02:49:34 UTC**, after model loading:

| Dataplane lifetime metric | Value |
|---|---:|
| Origin fills | **3,672** |
| Local disk hits | **114** |
| Memory hits | **77** |
| Peer hits | **0** |
| Owned disk-read payload | **1,912,602,624 bytes = 1.78125 GiB** |
| Resident payload | **54,996,006,248 bytes** |
| Owned publication payload | **54,996,006,248 bytes** |
| Resident/publication size in GiB | **51.219022 GiB** |
| Relative to full model bytes | **90.0591%** |
| Dirty discards due to memory pressure | **389** |

Request, diagnostic I/O and failed-write error counters were zero. Origin events dominate the recorded activity, while cumulative owned disk-read payload is far below the model size. Together with the loading duration, this strongly supports **Blob origin-fill dominant with small local reuse**, not a complete pre-existing local warm-cache read. No peer hit was recorded; no active Racer RDMA rail was reported.

Raw NVMe is nonetheless genuinely in use:

- Hardware claims identify **259:1**, a **Microsoft NVMe Direct Disk**.
- The dataplane startup log explicitly identifies **raw-device storage**.
- The dataplane process holds **17 file descriptors to `/host/dev/nvme0n1`**.

The supported interpretation is **origin fetch while serving the model and persisting cache, plus some local reads**. Finding an NVMe device and open FDs alone would not establish that it supplied most of this startup's model bytes.

**Attribution limits:** the dataplane started at **01:45:20**, before this workload, and no immediately pre-load counter snapshot is available. These are process-lifetime counts, not exact per-load deltas or byte shares. Post-load stability is not proof of zero Blob traffic during loading. Do not compare counter values by subtraction across the different December 7 and December 8 dataplane processes.

### 34.5 Partial persistence and next-start expectations

Resident and publication payload amount to about **90.06% of the unique model-file size**, with **389 memory-pressure dirty discards**. This records memory-pressure eviction/discard of pending dirty cache data, not evidence of a disk write failure or a GPU OOM.

The full model was **not verified as durably cached**. Aggregate resident bytes are not a per-object completeness check, and counter timing does not precisely establish which persistence work overlapped streaming. A subsequent restart may still need origin fetches; an approximately 19-second fully warm result cannot be promised.

The next diagnostic question is why memory-pressure dirty discards occur and how to retain the complete working set—not whether the unchanged vLLM/CUDA version suddenly became slower. Any memory/concurrency tuning should be separately authorized and tested; no tuning was performed here.

### 34.6 Comparison with the report and other saved observations

| Observation | Source scenario | CPU stream | Effective throughput |
|---|---|---:|---:|
| **Current: Dec 8, 02:26 startup** | **Blob origin-fill dominant** | **40.70 s** | **1.397363 GiB/s** |
| Section 33: Dec 7, 09:27 startup | Blob origin-fill dominant | 41.68 s | 1.364508 GiB/s |
| Section 31: Dec 7, 02:08 load | Local warm NVMe + memory | 18.78 s | 3.028364 GiB/s |
| Section 29: Dec 6 peer-dominant load | Mostly peer | 26.79 s | 2.122907 GiB/s |
| Section 18.5: Dec 2 origin fill | Historical, older runtime | 119.43 s | 0.476201 GiB/s |

The current origin-fill throughput is **2.408% higher** than section 33's result (`41.68 / 40.70`), which is a similar performance level, not a controlled statistically significant gain. It is not comparable as a same-source regression against a fully warm result.

Two intervening December 7 inspections were saved locally but not previously added as full report sections: the **13:00 warm-consistent startup** streamed in **18.66 s / 3.047839 GiB/s**, while the **13:44 origin-fill-dominant startup** streamed in **40.14 s / 1.416858 GiB/s**. Current streaming takes **2.181×** the former's time and **1.40%** more than the latter. These are different Pod/cache instances; the source/cache distinction matters more than the small difference among origin-fill measurements.

Using the current Summary's DACS **cold-cache arithmetic mean of 1.31 GiB/s** (**1.3075 GiB/s before rounding**, 4 December 13–14 cold fills; first historical 0.49 GiB/s row excluded), the updated origin-fill comparison is:

```text
Racer rate = 61,066,575,656 / 1024^3 / 40.70 = 1.397363156... GiB/s
Racer / DACS mean = 1.397363156... / 1.3075 = 1.068728991... → 1.069×
Racer throughput difference = (1.068728991... - 1) × 100% → +6.87%
```

The Summary now reports **Racer 1.40 GiB/s versus DACS mean 1.31 GiB/s, 1.069× (+6.87%)** for cold/origin-fill loading. With the Racer warm selections unchanged, the updated DACS means of **2.37 GiB/s same-node / 2.07 GiB/s cross-node** yield **1.275× (+27.52%) / 1.024× (+2.43%)**, using unrounded means and Racer rates as documented in the Summary. These supersede the July/September-based Summary ratios. The DACS cold mean mixes same-node and cross-node fills; Racer's origin-fill persistence was partial. **These single-Racer-versus-DACS-mean observations are not matched zero-cache product benchmarks or complete durable cache-fill bandwidth comparisons.**

### 34.7 Evidence and publication boundary

Private evidence is retained as `racer-model0-analysis-20261208-0247`: initial/final Pod and dataplane identities, logs, runtime inspection, Blob HEAD metadata, diagnostics, hardware/FD records, summary, validation and hashes. The two additional saved observations above are under `racer-model0-analysis-20261207-1309` and `racer-model0-analysis-20261207-1406`.

Identity/container/restart continuity, model sizes/ETags, runtime/image/provider consistency, raw-NVMe evidence, counter-window stability and throughput arithmetic were cross-checked. Only this report is published; kubeconfig, credentials, private endpoints and raw diagnostic bundles are not uploaded. No new performance test or cluster change was performed to publish these results.
