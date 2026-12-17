# DACS + RunAI Streamer: Qwen3 30B cold-fill versus warm NVMe-cache throughput

**Latest inspected startup:** the ninth warm replacement `2xx66`, created **2026-12-17 14:27:19 UTC**, main started **14:27:30 UTC** (UID `5855aefa-3959-4627-9855-eff241102234`), streamed in **13.51 s / 4.209673 GiB/s**, with **19.875362 s** complete loading. The **7,538** model reads comprise **7,537 same-node CacheServer hits + 1 client-prefetch hit**, with **0 RemoteClient**, **7,032 ZeroCopy**, and no cross-node peer. Server downloads increased **7,553 / 61,168,046,696 bytes**, with no new uploads; **the current client periodic API flush was not yet present**, so no independent client API-counter match or client latency percentiles are claimed. Physical reads increased **0.903 GiB** over **14:23:32–14:34:13**, supporting substantial page-cache service behind NVMe backing, not pure disk bandwidth. Main-to-Ready remained **221 s**. See [section 45](#45-same-node-warm-reuse-ninth-2xx66-replacement-at-1351-seconds-2026-12-17).

**Previous same-node warm startup:** the eighth warm replacement `2xx66`, created **2026-12-17 14:18:43 UTC**, main started **14:18:55 UTC** (UID `3fb8ca1a-9ed3-4151-adb6-a42356b79ef6`), streamed in **13.74 s / 4.139205 GiB/s**, with **20.185968 s** complete loading. All **7,538** model chunks hit the retained **same-node CacheServer**, with **0 RemoteClient / 0 PrefetchCache**, **7,032 ZeroCopy**, and no cross-node peer. Server downloads increased **7,554 / 61,168,739,416 bytes**, with no new uploads; **the current client periodic API flush was not yet present**, so no independent client API-counter match or client latency percentiles are claimed. Physical reads increased **0.201 GiB** over **14:13:21–14:23:32**, supporting substantial page-cache service behind NVMe backing, not pure disk bandwidth. Main-to-Ready remained **221 s**. See [section 44](#44-same-node-warm-reuse-eighth-2xx66-replacement-at-1374-seconds-2026-12-17).

**Previous same-node warm startup:** the seventh warm replacement `2xx66`, created **2026-12-17 13:56:58 UTC**, main started **13:57:09 UTC** (UID `fb1e78b0-353a-40a6-a067-757bebbbc077`), streamed in **15.19 s / 3.744087 GiB/s**, with **21.589462 s** complete loading. This is a new startup, not another inspection of section 42. All **7,538** model chunks hit the retained **same-node CacheServer**, with **0 RemoteClient / 0 PrefetchCache**, **7,032 ZeroCopy**, and no cross-node peer. The current client reports **7,554 cache hits / 61,168,739,416 downloaded bytes**, matching server increments, with no new uploads. Physical reads increased **0.365 GiB** over **13:55:17–14:13:21**, supporting substantial page-cache service behind NVMe backing, not pure disk bandwidth. See [section 43](#43-same-node-warm-reuse-seventh-2xx66-replacement-at-1519-seconds-2026-12-17).

**Previous same-node warm startup:** the sixth warm replacement `2xx66`, created **2026-12-17 13:22:08 UTC**, main started **13:22:19 UTC** (UID `90944604-153a-4879-90c3-33f468f3489e`), streamed in **15.35 s / 3.705061 GiB/s**, with **21.633181 s** complete loading. All **7,538** final model chunks hit the retained **same-node CacheServer**, with **0 RemoteClient / 0 PrefetchCache**, **7,032 ZeroCopy**, and no cross-node peer. The **13:30 and 13:54 inspections cover this same startup**, counted once. The later inspection obtained the client flush: **7,554 cache hits / 61,168,739,416 downloaded bytes**, matching server increments. Physical reads increased **0.563 GiB** over **13:20:04–13:32:40** and remained unchanged at **13:55:17**, supporting substantial page-cache service behind NVMe backing, not pure disk bandwidth. See [section 42](#42-same-node-warm-reuse-sixth-2xx66-replacement-at-1535-seconds-with-client-counter-recheck-2026-12-17).

**Previous same-node warm startup:** the fifth warm replacement `2xx66`, created **2026-12-17 13:13:34 UTC**, main started **13:13:45 UTC** (UID `e6ca12d4-5d84-4e89-a775-0dd672ae5f12`), streamed in **17.96 s / 3.166630 GiB/s**, with **24.506235 s** complete loading. All **7,538** final model chunks hit the retained **same-node CacheServer**, with **0 `RemoteClient` / 0 PrefetchCache**, **7,032 ZeroCopy**, and no cross-node peer. Server downloads increased by **7,554 / 61,168,739,416 bytes**, but the current client periodic API flush was still absent, so no independent current-client API match is claimed. Physical reads increased **1.31 GiB** over the broader **12:45:27–13:20:04** interval, with substantial page-cache participation. Server download tails improved alongside streaming; the cause is not established. See [section 41](#41-same-node-warm-reuse-fifth-2xx66-replacement-returns-to-1796-seconds-2026-12-17).

**Previous same-node warm startup:** the fourth warm replacement `2xx66`, created **2026-12-17 12:29:05 UTC**, main started **12:29:16 UTC** (UID `1f7b0c75-664e-4fee-a7bf-009b3fde0f82`), streamed in **26.04 s / 2.184051 GiB/s**, with **32.583716 s** complete loading. All **7,538** final model chunks hit the retained **same-node CacheServer**, with **0 `RemoteClient` / 0 PrefetchCache**, **7,032 ZeroCopy**, and no cross-node peer. The current client's **7,554 hits / 61,168,739,416 downloaded bytes** match the server increment. Physical reads increased **1.992 GiB** over the broader **12:15:58–12:45:27** interval, with substantial page-cache participation. Client **P95 improved to 910 ms**, while **P99 rose to 1,629 ms** and maximum latency to **3,681 ms**; not every latency metric worsened. Root cause of the variation remains unproven. See [section 40](#40-same-node-warm-reuse-fourth-2xx66-replacement-remains-near-26-seconds-2026-12-17).

**Previous same-node warm startup:** the third warm replacement `2xx66`, created **2026-12-17 12:03:21 UTC**, main started **12:03:32 UTC** (UID `4f2af0ec-82ff-4628-a01d-bb53ab591239`), streamed in **25.50 s / 2.230301 GiB/s**, with **31.883066 s** complete loading. All **7,538** final model chunks hit the retained **same-node CacheServer**, with **0 `RemoteClient` / 0 PrefetchCache**, **7,032 ZeroCopy**, and no cross-node peer. The current client's **7,554 hits / 61,168,739,416 downloaded bytes** match the server increment. Physical reads increased only **0.532 GiB** over the broader **11:50:58–12:15:58** interval, while download latency tails worsened: client **P95 914 ms / P99 1,383 ms**. This is slower same-node warm reuse, not a switch to Blob or peer; root cause remains unproven. See [section 39](#39-same-node-warm-reuse-third-2xx66-replacement-with-slower-download-tails-2026-12-17).

**Previous same-node warm startup:** the second warm replacement `2xx66`, created **2026-12-17 11:40:30 UTC**, main started **11:40:42 UTC** (UID `9a8251c5-417f-47f9-8deb-2336d6736d8f`), streamed in **15.22 s / 3.736707 GiB/s**, with **21.617403 s** complete loading. All **7,538** final model chunks hit the retained **same-node CacheServer**, with **0 `RemoteClient` / 0 PrefetchCache**, **7,032 ZeroCopy**, and no cross-node peer. Unlike the preceding inspection, server physical-read accounting increased by **22.97 GiB** across **09:48:14–11:50:58**, with substantial file-page refault/refill activity. This is warm cached-file reuse, **not RAM-only or a pure NVMe bandwidth measurement**; the wider interval cannot precisely attribute all physical reads to this startup. See [section 38](#38-same-node-warm-reuse-second-2xx66-replacement-with-substantial-interval-nvme-reads-2026-12-17).

**Previous same-node warm startup:** the replacement `2xx66` Pod, created **2026-12-17 09:37:19 UTC**, main started **09:37:35 UTC** (UID `618d2652-375b-4fde-9a6e-a76990fcc6af`), streamed in **14.01 s / 4.059435 GiB/s**, with **20.271614 s** complete loading. This is **same-node warm reuse** of the retained CacheServer, not the preceding cold startup of the same Pod name: all **7,538** final model chunks hit `RemoteCache`, with **0 `RemoteClient` / 0 PrefetchCache**, **7,032 ZeroCopy**, and no cross-node peer. Actual CacheServer process physical-read accounting rose by **86.14 MiB** across a broader interval while serving approximately **56.97 GiB** of additional download payload, strongly supporting page-cache service rather than pure NVMe reads. See [section 37](#37-same-node-warm-reuse-replacement-2xx66-with-retained-cache-2026-12-17).

**Previous cold startup:** `2xx66`, created **2026-12-17 08:43:31 UTC**, main container started **08:57:54 UTC**: **45.59 s / 1.247481 GiB/s** CPU streaming and **52.148135 s** complete model loading. **7,297 of 7,538 model chunks used the Blob provider (96.803% by count)**; **241** hit the sole same-node CacheServer. The cache started empty and received **61,066,575,656 bytes** of uploads. NVMe backing is verified, but process/cgroup physical-read accounting is **zero**, supporting cold-fill writes and page-cache service for the small cache-hit component—not warm NVMe reads or cross-node peer delivery. See [section 36](#36-same-node-cold-fill-2xx66-with-a-newly-empty-cacheserver-2026-12-17).

**Previous cross-node warm startup:** fourth observed cross-node `8bcrb` startup, created **2026-12-16 14:11:58 UTC**: **25.73 s / 2.210365 GiB/s** CPU streaming and **31.956375 s** complete model loading. All **7,538 recorded model chunk reads hit the retained remote peer**; no recorded Blob weight fallback or new server uploads. Server process `read_bytes` is unchanged, strongly supporting **peer page-cache service behind NVMe backing**. The current client periodic counter flush was not yet present, so no independent dual-sided API-counter match is claimed. Four peer streams measured **25.74 / 25.73 / 25.74 / 25.73 s** (mean **25.735 s**, range **0.01 s**, not a statistical guarantee). See [section 35](#35-cross-node-warm-cache-8bcrb-fourth-startup-2026-12-16).

**Previous cross-node warm startup:** third observed cross-node `8bcrb` startup, created **2026-12-16 13:35:46 UTC**: **25.74 s / 2.209506 GiB/s** CPU streaming and **32.079839 s** complete model loading. All **7,538 recorded model chunk reads hit the retained remote peer**; no recorded Blob weight fallback or new uploads. Client downloads match server increments exactly, while CacheServer process `read_bytes` remains unchanged, strongly supporting **peer page-cache service behind NVMe backing**. The three peer observations are **25.74 / 25.73 / 25.74 s** (range **0.01 s**, not a statistical guarantee). See [section 34](#34-cross-node-warm-cache-8bcrb-third-startup-2026-12-16).

**Previous cross-node warm replacement:** `8bcrb`, created **2026-12-16 12:25:15 UTC**, reused the retained **cross-node peer cache**: **25.73 s / 2.210365 GiB/s** CPU streaming and **32.106287 s** complete model loading. All **7,538 recorded model chunk reads hit cache**, with **0 Blob-provider payload reads**; server download increments match client counters, with **no new uploads**. CacheServer process `read_bytes` did not increase while serving the load, strongly supporting **peer page-cache service behind the NVMe-backed cache**, not physical NVMe throughput. Streaming differs from the preceding **25.74 s** by only **0.01 s**. See [section 33](#33-cross-node-warm-cache-8bcrb-replacement-startup-2026-12-16).

**Previous cross-node warm startup:** `8bcrb`, created **2026-12-16 07:05:09 UTC**, loaded through the retained CacheServer on **another node**: **25.74 s / 2.209506 GiB/s** CPU streaming and **32.065093 s** complete model loading. All **7,538 recorded model chunk reads hit the peer cache**, with **0 Blob-provider payload reads** and **no new cache uploads**; client downloads match server increments exactly. The peer is NVMe-backed with page-cache participation, not a measured pure-disk path. Against Racer's **26.79 s** peer-dominant reference: **3.92% less time / 4.08% higher throughput**, with different runtimes/cache implementations, so this is not controlled A/B. See [section 32](#32-cross-node-warm-cache-8bcrb-startup-2026-12-16).

**Previous same-node warm startup:** replacement `9chqj`, created **2026-12-16 05:26:18 UTC** with a new Pod UID, reused the retained **same-node NVMe-backed CacheServer**: **14.74 s / 3.858391 GiB/s** CPU streaming and **21.214753 s** complete model loading. All **7,538 recorded model reads hit cache**, with **0 Blob-provider payload reads**; server download deltas match the new client counters exactly and **uploads did not increase**. This is **same-node warm reuse, not a peer or Blob load**. NVMe backing is verified, but process I/O strongly supports page-cache participation, not pure physical NVMe throughput. Against Racer's **18.78 s** same-node warm reference: **21.51% less streaming time / 27.41% higher throughput**, not controlled A/B evidence. See [section 31](#31-same-node-warm-cache-9chqj-replacement-startup-2026-12-16).

**Previous same-name cold startup:** `9chqj`, created **2026-12-16 02:16:06 UTC**, on a **new GPU node with an initially empty same-node NVMe-backed CacheServer**: **43.53 s / 1.306517 GiB/s** CPU streaming and **50.424765 s** complete model loading. **7,314 of 7,538 chunk reads used Blob (97.03% by count)**; **224 hit the same-node cache**. No cross-node peer delivery was observed. The server received **61,066,575,656 bytes** of cache uploads: this is **Blob-dominant cold fill**, not warm NVMe reuse. CPU/workers **24 / 24**, unlimited memory and server zero-copy remain configured, but the client recorded **ZeroCopy=0**. The requested `p5pjx-0` no longer existed; do not attribute this startup to that historical Pod. See [section 30](#30-same-node-cold-fill-9chqj-on-a-new-gpu-node-2026-12-16).

**Previous p5pjx warm startup:** seventh new-configuration replacement `p5pjx`, created **2026-12-15 14:38:04 UTC**, reused the same retained **same-node NVMe-backed CacheServer**: **15.51 s / 3.666839 GiB/s** CPU streaming and **22.340813 s** complete model loading. All **7,538 recorded model reads hit cache**, with **0 Blob-provider payload reads** and **no new server uploads** between inspections. **Unlimited memory, server zero-copy and CPU/workers 24 / 24 remain unchanged.** Seven warm observations measure **3.99 → 2.99 → 2.54 → 2.72 → 2.75 → 3.75 → 3.67 GiB/s**. The latest is **2.31% longer / 2.26% lower throughput** than the preceding startup; that small single-repeat difference does not establish a regression or stable rate. See [section 29](#29-same-node-warm-cache-p5pjx-1438-replacement-startup-2026-12-15).

**Previous warm startup:** new replacement `p5pjx`, created **2026-12-15 14:21:26 UTC**, reused the same retained **same-node NVMe-backed CacheServer**: **15.16 s / 3.751496 GiB/s** CPU streaming and **21.890779 s** complete model loading. All **7,538 recorded model reads hit cache**, with **0 Blob-provider reads** and **no new server uploads** between inspections. **Unlimited memory, server zero-copy and CPU/workers 24 / 24 remain unchanged.** Six new-configuration warm observations measure **3.99 → 2.99 → 2.54 → 2.72 → 2.75 → 3.75 GiB/s**. This is the second-fastest of those observations; the recovery does not establish a stable rate or explain the variation. See [section 28](#28-same-node-warm-cache-p5pjx-1421-replacement-startup-2026-12-15).

**Earlier warm startup:** new replacement `p5pjx`, created **2026-12-15 13:54:19 UTC**, reused the same retained **same-node NVMe-backed CacheServer**: **20.70 s / 2.747472 GiB/s** CPU streaming and **27.269919 s** complete model loading. All **7,538 recorded model reads hit cache**, with **0 Blob-provider reads** and **no new server uploads** between inspections. **Unlimited memory, server zero-copy and CPU/workers 24 / 24 remain unchanged.** The first five new-configuration warm observations measured **3.99 → 2.99 → 2.54 → 2.72 → 2.75 GiB/s**. This startup is close to the previous one, but neither a stable steady-state rate nor the cause of earlier variation is established. See [section 27](#27-same-node-warm-cache-p5pjx-1354-replacement-startup-2026-12-15).

**Earlier warm startup:** new replacement `p5pjx`, created **2026-12-15 13:39:39 UTC**, reused the same retained **same-node NVMe-backed CacheServer**: **20.90 s / 2.721181 GiB/s** CPU streaming and **27.509555 s** complete model loading. All **7,538 recorded model reads hit cache**, with **0 Blob-provider reads** and **no new server uploads** between inspections. **Unlimited memory, server zero-copy and CPU/workers 24 / 24 remain unchanged.** The first four new-configuration warm observations measured **3.99 → 2.99 → 2.54 → 2.72 GiB/s**: the fourth partially recovered, so the sequence is not monotonically slowing. The cause of variation remains unproven. See [section 26](#26-same-node-warm-cache-p5pjx-1339-replacement-startup-2026-12-15).

**Earlier warm startup:** new replacement `p5pjx`, created **2026-12-15 13:25:42 UTC**, reused the same retained **same-node NVMe-backed CacheServer**: **22.36 s / 2.543501 GiB/s** CPU streaming and **29.082518 s** complete model loading. All **7,538 recorded model reads hit cache**, with **0 Blob-provider reads** and **no new server uploads** between inspections. **Unlimited memory, server zero-copy and CPU/workers 24 / 24 remain unchanged.** The first three new-configuration warm observations measured **3.99 → 2.99 → 2.54 GiB/s**; the slower times are not explained by a switch to Blob payload fallback or cross-node peer access, and their cause remains unproven. See [section 25](#25-same-node-warm-cache-p5pjx-1325-replacement-startup-2026-12-15).

**Earlier warm startup:** new replacement `p5pjx`, created **2026-12-15 13:11:42 UTC**, reused the same retained **same-node NVMe-backed CacheServer**: **19.02 s / 2.990151 GiB/s** CPU streaming and **25.713490 s** complete model loading. All **7,538 recorded model reads hit cache**, with **0 Blob-provider reads** and **no new server uploads** between inspections. **Unlimited memory, server zero-copy and CPU/workers 24 / 24 remain unchanged.** This is slower than the previous **14.25 s / 3.99 GiB/s** warm startup and close to Racer's historical **18.78 s / 3.03 GiB/s** same-node result; the variation is not explained by Blob fallback or a switch to cross-node peer access. See [section 24](#24-same-node-warm-cache-p5pjx-1311-replacement-startup-2026-12-15).

**Fastest recorded warm observation:** replacement `p5pjx`, created **2026-12-15 12:15:17 UTC** with a **new Pod UID**, reused the retained **same-node NVMe-backed CacheServer**: **14.25 s / 3.991065 GiB/s** CPU streaming and **20.722869 s** complete model loading. All **7,538 recorded model reads hit cache**, with **0 Blob-provider reads** and **no new server uploads** between inspections. CacheServer uses **unlimited memory (`memoryLimitMB: 0`) and `CACHESERVER_USE_ZEROCOPY=1`**, retaining CPU/workers **24 / 24**. This is the fastest same-node observation in this report, but a single startup, not proof of a stable product advantage or either setting's isolated effect. See [section 23](#23-same-node-warm-cache-p5pjx-replacement-with-unlimited-memory-and-server-zero-copy-2026-12-15) for configuration, source evidence and comparison limits.

**Previous same-name cold startup:** `p5pjx`, created **2026-12-15 11:47:42 UTC**, performed **same-node, Blob-dominant cold fill**, not warm-cache reuse: **43.28 s / 1.314064 GiB/s** streaming and **49.986635 s** complete model loading. It used the newly configured **unlimited CacheServer memory / server Ethernet zero-copy enabled**, with CPU/workers still **24 / 24**. **7,310 of 7,538 reads used the Blob provider**, and **228 used the same-node CacheServer**. The backing filesystem is NVMe, but the server started empty. This observation does **not** test the same-node warm-cache gap or isolate either configuration change; see [section 22](#22-same-node-cold-fill-p5pjx-with-unlimited-memory-and-server-zero-copy-2026-12-15).

**Historical warm startup:** replacement `xgllf`, created **2026-12-14 12:14:39 UTC**, reused the retained **same-node NVMe-backed DACS warm cache**: **25.01 s / 2.273998 GiB/s** streaming and **38.339696 s** complete model loading, with **7,538 RemoteCache reads and 0 RemoteClient reads**. No new cache uploads were recorded in the compared interval. See [section 21](#21-same-node-warm-cache-xgllf-replacement-startup-2026-12-14), including verified runtime versions: **vLLM 0.34.0 / RunAI core and Azure 0.17.1 / Python 3.12.16**.

**Earlier same-name cold startup:** `xgllf` created **2026-12-14 08:24:46 UTC** was a **different Pod UID** and performed Blob-dominant cold fill: **43.76 s / 1.299650 GiB/s**, complete loading **50.234806 s**. It remains documented separately in [section 20](#20-same-node-cold-fill-xgllf-startup-2026-12-14). The retained cache was full before the new warm load. The earlier **2026-12-13 02:19:03 `886pj`** trial remains the fastest **December 12–14 configuration-cohort** same-node observation at **2.78 GiB/s**; the seven December 15 `p5pjx` new-configuration warm startups reached **3.99**, **2.99**, **2.54**, **2.72**, **2.75**, **3.75** and **3.67 GiB/s**; the December 16 `9chqj` replacement on a different node/cache instance subsequently measured **3.86 GiB/s**. All startup timestamps in the summary tables are **Pod creation times**, not weight-streaming start times.

This report includes only DACS startup observations in which the CacheServer was available. The earlier cache-unavailable observation and comparisons derived from it have been removed. Repeated inspections of one Pod instance are not counted as independent benchmark repetitions.

## 1. Results at a glance

**Latest cross-node warm result:** December 16 `8bcrb`, created **14:11:58 UTC**, measured **25.73 s / 2.210365 GiB/s**, with **31.956375 s** complete loading. All recorded model reads used the retained peer; unchanged server disk-read accounting strongly supports page-cache service. Current client periodic counters were not yet available; final model-read statistics and server increments establish the source evidence. Four peer streams measured **25.74 / 25.73 / 25.74 / 25.73 s**, outside the historical averages; see [section 35](#35-cross-node-warm-cache-8bcrb-fourth-startup-2026-12-16).

**Latest same-node warm result:** December 17 ninth warm `2xx66` replacement: **13.51 s / 4.209673 GiB/s**, with **19.875362 s** complete loading. Versus Racer's selected **18.78 s / 3.028364 GiB/s** warm result: **28.06% less streaming time / 39.01% higher logical throughput**; versus the preceding **13.74 s** startup: **1.67% less time / 1.70% higher throughput**, with **0.310606 s** shorter complete loading. The nine warm loads on this retained cache were **14.01 / 15.22 / 25.50 / 26.04 / 17.96 / 15.35 / 15.19 / 13.74 / 13.51 s**. The new-configuration same-node warm mean includes **seventeen distinct startups**: **17.60 s / 3.38 GiB/s**, with **24.11 s** complete loading. This is the fastest of those nine retained-cache observations, not controlled A/B, a stable performance guarantee or a pure NVMe result. See [section 45](#45-same-node-warm-reuse-ninth-2xx66-replacement-at-1351-seconds-2026-12-17).

**Latest cold result:** December 17 `2xx66` measured **45.59 s / 1.247481 GiB/s**, with **52.148135 s** complete loading. An initially empty same-node cache, Blob-dominant chunk counters and matching full-model-sized upload totals establish cold fill. Against Racer's **40.70 s** origin-fill reference: **12.01% more streaming time / 10.73% lower throughput**, not controlled A/B. It is included in the separate **three-startup new-configuration cold mean**, not the historical average. See [section 36](#36-same-node-cold-fill-2xx66-with-a-newly-empty-cacheserver-2026-12-17).

**December 15 new-configuration same-node warm results:** seven replacement `p5pjx` startups on **2026-12-15** measured **3.99 / 2.99 / 2.54 / 2.72 / 2.75 / 3.75 / 3.67 GiB/s**, with CPU-streaming times **14.25 / 19.02 / 22.36 / 20.90 / 20.70 / 15.16 / 15.51 s**, respectively. The latest **14:38:04** startup completed full model loading in **22.340813 s**. All seven retained the same CacheServer, hit cache for every recorded model read, and generated no new uploads in their compared intervals. They remain outside the historical averages and show variability plus recovery, not a guaranteed 3.99 GiB/s rate, an established steady state or a diagnosed regression.

**In the December 12–14 configuration cohort, same-node warm-cache streaming reached 2.78 GiB/s** (`886pj`); replacement `p8ldp` measured **2.42 GiB/s** (**23.54 / 30.02 seconds** streaming / complete loading), the 13:17 replacement `clbjk` measured **2.14 GiB/s** (**26.58 / 33.30 seconds**), and the 14:11 replacement `clbjk` measured **2.26 GiB/s** (**25.11 / 31.60 seconds**). The latest warm observation **within that historical cohort**, **2026-12-14 12:14 replacement `xgllf`**, measured **2.273998 GiB/s** (**25.01 / 38.339696 seconds** streaming / complete loading), with all recorded weight reads from the retained same-node cache. The four inspected **cross-node warm-cache** startups reached **2.21 GiB/s** (`bfbvx`), **1.99 GiB/s** (`xxskz`), **2.04 GiB/s** (`f9jbs`), and **2.05 GiB/s** (`2fvr9`), all with CacheServer configured for a **24-CPU limit and 24 workers**. The earlier 886pj same-node streaming/full loading took **20.47 / 26.86 seconds**; cross-node took **25.73 / 32.11 seconds**, **28.53 / 34.93 seconds**, **27.91 / 34.30 seconds**, and **27.76 / 33.99 seconds**, respectively. The cross-node startups used different model nodes; xxskz and f9jbs reused one CacheServer instance, bfbvx used an older instance, and 2fvr9 reused the later instance populated by clbjk. These are separate single-startup observations, not guaranteed throughput, a controlled regression test, or proof that 24/24 is optimal.

The existing **Average** rows retain the **December 12–14 configuration cohort** and its original calculation: arithmetic means of the listed logical throughput values, rounded half up to two decimal places. The historical cold-cache average excludes the first 1-CPU / 8-worker startup (0.49 GiB/s). These historical means remain **1.31 / 2.37 / 2.07 GiB/s** for cold / same-node warm / cross-node warm.

**New-configuration averages, added 2026-12-17:** the last row of each table separately summarizes the **December 15–17** startups with **24 CPU / 24 workers, unlimited CacheServer memory (`memoryLimitMB: 0`) and server zero-copy configured (`CACHESERVER_USE_ZEROCOPY=1`)**. The three groups contain **3 cold, 17 same-node warm and 4 cross-node warm startups**, respectively. They are **not merged into the historical averages**. Configuration does not establish an isolated zero-copy benefit; the cold startups recorded client `ZeroCopy=0`.

### Cold cache

| DACS startup | CacheServer CPU limit / workers | Actual weight path | Streaming | **Logical throughput** | Full model loading |
|---|---|---|---:|---:|---:|
| 2026-12-12 07:48:49 — cold cache (historical) | 1 / 8 | Blob-dominant reads **plus full-model fill** into the same-node NVMe-backed CacheServer | 116.75 s | 0.49 GiB/s | 123.31 s |
| **2026-12-13 03:30:17 — cross-node cold fill (fbzgx)** | **24 / 24** | **Blob-dominant reads plus full-model fill into a cold NVMe-backed CacheServer on another node; a small number of cache hits** | **43.49 s** | **1.31 GiB/s** | **49.84 s** |
| **2026-12-13 09:04:15 — same-node cold fill (p8ldp)** | **24 / 24** | **Blob-dominant reads plus full-model fill into a new, initially empty same-node NVMe-backed CacheServer; a small number of cache hits** | **43.05 s** | **1.32 GiB/s** | **49.60 s** |
| **2026-12-13 11:51:06 — same-node cold fill (clbjk)** | **24 / 24** | **Blob-dominant reads plus full-model fill into a new, initially empty same-node NVMe-backed CacheServer; a small number of cache hits** | **43.82 s** | **1.30 GiB/s** | **50.49 s** |
| **2026-12-14 08:24:46 — same-node cold fill (xgllf)** | **24 / 24** | **Blob-dominant reads plus full-model fill into an initially empty same-node NVMe-backed CacheServer; limited cache hits, not a cross-node peer load** | **43.76 s** | **1.30 GiB/s** | **50.23 s** |
| **Average (4 startups; excludes the first historical row)** | 24 / 24 | — | — | **1.31 GiB/s** | — |
| **2026-12-15 11:47:42 — same-node cold fill (p5pjx; new memory/zero-copy configuration)** | **24 / 24** | **Blob-dominant reads plus fill into an initially empty same-node NVMe-backed CacheServer; unlimited memory, server zero-copy enabled; excluded from historical average** | **43.28 s** | **1.31 GiB/s** | **49.99 s** |
| **2026-12-16 02:16:06 — same-node cold fill (9chqj; new GPU node, unlimited memory/server zero-copy configuration)** | **24 / 24** | **Blob-dominant reads plus full-model-sized fill into an initially empty same-node NVMe-backed CacheServer; limited local reuse, not cross-node peer delivery; excluded from historical average** | **43.53 s** | **1.31 GiB/s** | **50.42 s** |
| **2026-12-17 08:43:31 — same-node cold fill (2xx66; initially empty cache, unlimited memory/server zero-copy)** | **24 / 24** | **Blob-dominant reads plus full-model-sized cache fill; small same-node page-cache reuse, no observed physical cache reads or cross-node peer delivery; excluded from historical average** | **45.59 s** | **1.247481 GiB/s** | **52.148135 s** |
| **New-configuration average (Dec 15–17; 3 startups)** | **24 / 24** | Blob-dominant same-node cold fill; new configuration only | **44.13 s** | **1.29 GiB/s** | **50.85 s** |

**New cold-cohort scope:** section 22 (`p5pjx`, Dec 15 11:47:42), section 30 (`9chqj`, Dec 16 02:16:06), and section 36 (`2xx66`, Dec 17 08:43:31), each with an initially empty same-node cache. Only these three new-configuration startups contribute; all December 12–14 rows are excluded. The unrounded mean streaming time is **44.133333… s**, displayed as **44.13 s**.

### Same-node warm cache

| DACS startup | CacheServer CPU limit / workers | Actual weight path | Streaming | **Logical throughput** | Full model loading |
|---|---|---|---:|---:|---:|
| **2026-12-13 02:19:03 — same-node warm cache (886pj)** | **24 / 24** | **All recorded reads from the same-node NVMe-backed CacheServer; no Blob payload reads** | **20.47 s** | **2.78 GiB/s** | **26.86 s** |
| **2026-12-13 09:49:26 — same-node warm cache (replacement p8ldp)** | **24 / 24** | **All recorded reads from the retained same-node NVMe-backed CacheServer; no Blob payload reads or new cache uploads** | **23.54 s** | **2.42 GiB/s** | **30.02 s** |
| **2026-12-13 13:17:36 — same-node warm cache (replacement clbjk)** | **24 / 24** | **All recorded reads from the retained same-node NVMe-backed CacheServer; no Blob payload reads or new cache uploads** | **26.58 s** | **2.14 GiB/s** | **33.30 s** |
| **2026-12-13 14:11:06 — same-node warm cache (new replacement clbjk)** | **24 / 24** | **All recorded reads from the retained same-node NVMe-backed CacheServer; no Blob payload reads or new cache uploads** | **25.11 s** | **2.26 GiB/s** | **31.60 s** |
| **2026-12-14 12:14:39 — same-node warm cache (replacement xgllf)** | **24 / 24** | **All recorded weight reads from the retained same-node NVMe-backed CacheServer; no recorded Blob payload fallback or new cache uploads** | **25.01 s** | **2.273998 GiB/s** | **38.339696 s** |
| **Average (5 startups)** | 24 / 24 | — | — | **2.37 GiB/s** | — |
| **2026-12-15 12:15:17 — same-node warm cache (replacement p5pjx; new memory/zero-copy configuration)** | **24 / 24** | **All recorded model reads from retained same-node NVMe-backed cache; no Blob-provider reads or new cache uploads; excluded from historical average** | **14.25 s** | **3.99 GiB/s** | **20.72 s** |
| **2026-12-15 13:11:42 — same-node warm cache (new replacement p5pjx; same new configuration)** | **24 / 24** | **All recorded model reads from the same retained same-node NVMe-backed cache; no Blob-provider reads or new cache uploads; excluded from historical average** | **19.02 s** | **2.99 GiB/s** | **25.71 s** |
| **2026-12-15 13:25:42 — same-node warm cache (third replacement p5pjx; same new configuration)** | **24 / 24** | **All recorded model reads from the same retained same-node NVMe-backed cache; no Blob-provider reads or new cache uploads; excluded from historical average** | **22.36 s** | **2.54 GiB/s** | **29.08 s** |
| **2026-12-15 13:39:39 — same-node warm cache (fourth replacement p5pjx; same new configuration)** | **24 / 24** | **All recorded model reads from the same retained same-node NVMe-backed cache; no Blob-provider reads or new cache uploads; excluded from historical average** | **20.90 s** | **2.72 GiB/s** | **27.51 s** |
| **2026-12-15 13:54:19 — same-node warm cache (fifth replacement p5pjx; same new configuration)** | **24 / 24** | **All recorded model reads from the same retained same-node NVMe-backed cache; no Blob-provider reads or new cache uploads; excluded from historical average** | **20.70 s** | **2.75 GiB/s** | **27.27 s** |
| **2026-12-15 14:21:26 — same-node warm cache (sixth replacement p5pjx; same new configuration)** | **24 / 24** | **All recorded model reads from the same retained same-node NVMe-backed cache; no Blob-provider reads or new cache uploads; excluded from historical average** | **15.16 s** | **3.75 GiB/s** | **21.89 s** |
| **2026-12-15 14:38:04 — same-node warm cache (seventh replacement p5pjx; same new configuration)** | **24 / 24** | **All recorded model reads from the same retained same-node NVMe-backed cache; no Blob-provider payload reads or new cache uploads; excluded from historical average** | **15.51 s** | **3.67 GiB/s** | **22.34 s** |
| **2026-12-16 05:26:18 — same-node warm cache (replacement 9chqj; unlimited memory/server zero-copy)** | **24 / 24** | **All recorded model reads from retained same-node NVMe-backed cache, with evidence of page-cache service; no Blob payload fallback or new uploads; excluded from historical average** | **14.74 s** | **3.86 GiB/s** | **21.21 s** |
| **2026-12-17 09:37:19 — replacement same-node warm reuse (2xx66; new UID, retained CacheServer)** | **24 / 24** | **Same-node warm: all 7,538 chunks hit cache, 0 RemoteClient; NVMe-backed with strong page-cache evidence, some accounted physical reads; no cross-node peer** | **14.01 s** | **4.059435 GiB/s** | **20.271614 s** |
| **2026-12-17 11:40:30 — second warm replacement (2xx66; new UID, retained CacheServer)** | **24 / 24** | **Same-node warm: all 7,538 chunks hit cache, 0 RemoteClient; substantial physical NVMe reads across the broader interval, exact per-load disk/RAM split unknown; no cross-node peer** | **15.22 s** | **3.736707 GiB/s** | **21.617403 s** |
| **2026-12-17 12:03:21 — third warm replacement (2xx66; new UID, retained CacheServer)** | **24 / 24** | **Same-node warm: all 7,538 chunks hit cache, 0 RemoteClient; client/server download counts match, heavier latency tails; 0.532 GiB interval physical reads, no cross-node peer** | **25.50 s** | **2.230301 GiB/s** | **31.883066 s** |
| **2026-12-17 12:29:05 — fourth warm replacement (2xx66; new UID, retained CacheServer)** | **24 / 24** | **Same-node warm: all 7,538 chunks hit cache, 0 RemoteClient; client/server download counts match, mixed latency changes; 1.992 GiB interval physical reads with page-cache participation, no cross-node peer** | **26.04 s** | **2.184051 GiB/s** | **32.583716 s** |
| **2026-12-17 13:13:34 — fifth warm replacement (2xx66; new UID, retained CacheServer)** | **24 / 24** | **Same-node warm: all 7,538 chunks hit cache, 0 RemoteClient; server download tails improved, current client API flush absent; 1.31 GiB interval physical reads with page-cache participation, no cross-node peer** | **17.96 s** | **3.166630 GiB/s** | **24.506235 s** |
| **2026-12-17 13:22:08 — sixth warm replacement (2xx66; one startup, rechecked at 13:54)** | **24 / 24** | **Same-node warm: all 7,538 chunks hit cache, 0 RemoteClient; delayed client flush matches server downloads; 0.563 GiB interval physical reads with substantial page-cache service, no cross-node peer** | **15.35 s** | **3.705061 GiB/s** | **21.633181 s** |
| **2026-12-17 13:56:58 — seventh warm replacement (2xx66)** | **24 / 24** | **Same-node warm: all 7,538 chunks hit cache, 0 RemoteClient; client/server +7,554 downloads and 61,168,739,416 bytes match; 0.365 GiB interval physical reads with substantial page-cache service, no cross-node peer** | **15.19 s** | **3.744087 GiB/s** | **21.589462 s** |
| **2026-12-17 14:18:43 — eighth warm replacement (2xx66)** | **24 / 24** | **Same-node warm: all 7,538 chunks hit cache, 0 RemoteClient; server +7,554 downloads / 61,168,739,416 bytes, current client API flush not yet present; 0.201 GiB interval physical reads with substantial page-cache service, no cross-node peer** | **13.74 s** | **4.139205 GiB/s** | **20.185968 s** |
| **2026-12-17 14:27:19 — ninth warm replacement (2xx66)** | **24 / 24** | **Same-node warm: 7,537 CacheServer hits + 1 client-prefetch hit, 0 RemoteClient; server +7,553 downloads / 61,168,046,696 bytes, current client API flush not yet present; 0.903 GiB interval physical reads with substantial page-cache service, no cross-node peer** | **13.51 s** | **4.209673 GiB/s** | **19.875362 s** |
| **New-configuration average (Dec 15–17; 17 startups)** | **24 / 24** | Same-node warm reuse; new configuration only; NVMe-backed with page-cache participation | **17.60 s** | **3.38 GiB/s** | **24.11 s** |

**New same-node warm-cohort scope:** the seven December 15 `p5pjx` replacement startups in sections 23–29, the December 16 `9chqj` replacement in section 31, and the nine December 17 `2xx66` warm replacements in sections 37–45. The seven `p5pjx` loads reused one retained CacheServer; `9chqj` used another server/node, and the nine `2xx66` loads reused a third, with the same listed settings. This is a startup-weighted descriptive mean (**7 + 1 + 9 observations**), not an equal-weight average of the three server instances or seventeen independently reset trials. No fast or slow observation was discarded, including the first **3.99 GiB/s** sample. Physical-read volume/page residency differs across these observations, so the mean is not a pure NVMe statistic.

### Cross-node warm cache

| DACS startup | CacheServer CPU limit / workers | Actual weight path | Streaming | **Logical throughput** | Full model loading |
|---|---|---|---:|---:|---:|
| **2026-12-13 02:37:06 — cross-node warm cache (bfbvx)** | **24 / 24** | **All recorded reads from a peer CacheServer on another node, backed by warm NVMe; no Blob payload reads** | **25.73 s** | **2.21 GiB/s** | **32.11 s** |
| **2026-12-13 05:28:54 — cross-node warm cache (xxskz)** | **24 / 24** | **All recorded reads from a peer CacheServer on another node, backed by already-warm NVMe; no Blob payload reads** | **28.53 s** | **1.99 GiB/s** | **34.93 s** |
| **2026-12-13 07:58:56 — cross-node warm cache (f9jbs)** | **24 / 24** | **All recorded reads from a peer CacheServer on another node, reusing the same warm NVMe-backed instance as xxskz; no Blob payload reads** | **27.91 s** | **2.04 GiB/s** | **34.30 s** |
| **2026-12-13 13:46:53 — cross-node warm cache (2fvr9)** | **24 / 24** | **All recorded reads from the retained clbjk CacheServer on another node, backed by warm NVMe; no Blob payload reads or new cache uploads** | **27.76 s** | **2.05 GiB/s** | **33.99 s** |
| **Average (4 startups)** | 24 / 24 | — | — | **2.07 GiB/s** | — |
| **2026-12-16 07:05:09 — cross-node warm cache (8bcrb; unlimited memory/server zero-copy)** | **24 / 24** | **All recorded model reads from the retained NVMe-backed peer on another node; no Blob weight fallback or new uploads; exact NVMe/page-cache split unknown; excluded from historical average** | **25.74 s** | **2.21 GiB/s** | **32.07 s** |
| **2026-12-16 12:25:15 — cross-node warm cache (replacement 8bcrb; unlimited memory/server zero-copy)** | **24 / 24** | **All recorded model reads from retained peer; unchanged server physical-read accounting supports page-cache service; no Blob weight fallback/new uploads; excluded from historical average** | **25.73 s** | **2.21 GiB/s** | **32.11 s** |
| **2026-12-16 13:35:46 — cross-node warm cache (third 8bcrb startup; unlimited memory/server zero-copy)** | **24 / 24** | **All recorded model reads from retained peer; unchanged server disk-read accounting supports page-cache service; no Blob weight fallback/new uploads; excluded from historical average** | **25.74 s** | **2.21 GiB/s** | **32.08 s** |
| **2026-12-16 14:11:58 — cross-node warm cache (fourth 8bcrb startup; unlimited memory/server zero-copy)** | **24 / 24** | **All recorded model reads from retained peer; unchanged server disk-read accounting supports page-cache service; current client periodic flush unavailable; excluded from historical average** | **25.73 s** | **2.21 GiB/s** | **31.96 s** |
| **New-configuration average (Dec 16; 4 startups)** | **24 / 24** | Cross-node warm peer reuse; new configuration only; NVMe-backed with page-cache participation | **25.74 s** | **2.21 GiB/s** | **32.05 s** |

**New cross-node warm-cohort scope:** the four distinct December 16 `8bcrb` Pod startups in sections 32–35 (07:05:09, 12:25:15, 13:35:46 and 14:11:58 UTC), all using the retained peer CacheServer. The unrounded mean streaming time is **25.735 s**, displayed as **25.74 s**. Repeated inspections of the same Pod UID are not additional samples; the historical `bfbvx` / `xxskz` / `f9jbs` / `2fvr9` rows are excluded.

**How the new averages are calculated:** each distinct startup receives equal weight. For logical model size `B = 61,066,575,656 bytes`, streaming duration `t_i` and complete-loading duration `L_i`, use `mean_streaming = sum(t_i) / n`, `mean_throughput = sum(B / 2^30 / t_i) / n`, and `mean_full_loading = sum(L_i) / n`. The calculation uses the logged streaming durations and the full-precision complete-loading durations in sections 22–45, not the already-rounded summary-table rates/times; only the final means are rounded half up to two decimals. The unrounded throughput means are approximately **1.289354 / 3.379132 / 2.209935 GiB/s**, respectively.

An arithmetic mean of per-startup rates is **not** `B / 2^30 / mean_streaming` (equivalently, total bytes divided by total streaming time). For example, the seventeen same-node warm rates average **3.38 GiB/s**, while their aggregate bytes/time rate is **3.23 GiB/s**; the table deliberately reports the former. Streaming is included within complete loading, so the two time averages must not be added.

**Interpretation:** these are descriptive averages of the observed new-configuration startups, not guaranteed steady-state performance, a controlled before/after experiment, or proof of the separate effects of unlimited memory and server zero-copy. Nodes, retained cache state and page-cache residency differ; repeat loads sharing a cache are not statistically independent controlled trials. The warm figures are logical application-level throughput from NVMe-backed caches with page-cache participation, **not pure physical NVMe or wire bandwidth**.

All listed startups read the same **61,066,575,656 bytes = 56.87 GiB**, comprising 16 safetensors shards for `Qwen/Qwen3-Coder-30B-A3B-Instruct`. The historical cold and earlier same-node warm rows use `886pj`; the later same-node warm rows use replacement `p8ldp`, `clbjk`, `xgllf`, `p5pjx`, and `9chqj` Pods with new UIDs; the cross-node warm rows use `bfbvx`, `xxskz`, `f9jbs`, `2fvr9`, and `8bcrb`, and the later cold-fill rows use `fbzgx` (cross-node) and `p8ldp` / `clbjk` / `xgllf` / `p5pjx` / `9chqj` (same-node). Each warm startup recorded **7,538 RemoteCache reads and 0 RemoteClient reads**. `RemoteCache` alone does not identify locality: `886pj` and replacement `p8ldp` / `clbjk` / `xgllf` / `p5pjx` / `9chqj` are colocated with their CacheServers, whereas `bfbvx`, `xxskz`, `f9jbs`, `2fvr9`, and `8bcrb` connect to their respective servers from other nodes.

The earlier 886pj same-node result was **4.38×** the historical 1-CPU warm B baseline; [section 9](#9-follow-up-cacheserver-cpu-scaling-2026-12-12) contains the CPU/worker comparison. The earlier **bfbvx** cross-node streaming took **5.26 seconds longer** than same-node streaming (**20.44% lower throughput**) and was **1.06 seconds shorter** than Racer's historical peer-dominant observation (**4.12% higher throughput**). These are not controlled comparisons or isolated network-overhead measurements; see [section 10](#10-cross-node-warm-cache-bfbvx-startup-2026-12-13) for source evidence, Racer comparisons, and shared-counter limitations.

For `fbzgx`, **7,297 / 7,538 reads used the Blob provider**, while **241 used CacheServer**; these are request counts, not byte shares. At the same 24/24 setting, bfbvx had **69.02% higher logical throughput** than fbzgx, but the former was warm reuse and the latter was cold fill. The cache serving fbzgx ran on the node that had hosted the **bfbvx model**, not the node that had served **bfbvx’s warm cache**. A model having loaded on a node does not establish a populated CacheServer cache on that node.

For the **09:04:15 p8ldp cold startup**, **7,289 / 7,538 reads used Blob (96.70% by request count)** and **249 used CacheServer (3.30%)**. The new same-node server started with an empty cache and received **61,066,575,656 bytes** of cache uploads. Its **43.05 s** streaming result is close to fbzgx's **43.49 s** cold fill, rather than the **27.91 s** f9jbs peer warm-cache result. Compared with Racer's origin-fill observation, p8ldp took **2.35 s longer / 5.77% more time / 5.46% lower throughput**. Cold fill and warm reuse are different conditions; this is not evidence of a same-condition peer regression. See [section 14](#14-same-node-cold-fill-p8ldp-startup-2026-12-13).

For the **09:49:26 replacement p8ldp warm startup**, streaming was **19.51 s shorter / 45.32% less time / 82.88% higher throughput** than the same-name cold startup. Against Racer's same-node warm reference, it took **4.76 s longer / 25.35% more time / 20.22% lower throughput**. The retained server was full before loading, all weight reads hit cache, and upload counters did not increase. This is a new startup, not another inspection of the old Pod; see [section 15](#15-same-node-warm-cache-p8ldp-replacement-startup-2026-12-13).

For the **11:51:06 clbjk cold startup**, **7,293 / 7,538 reads used Blob (96.75% by request count)** and **245 used cache (3.25%)**. Its new same-node CacheServer started empty and received a full-model-sized fill. Streaming took **43.82 s**, close to the earlier **43.05 s** p8ldp and **43.49 s** fbzgx cold fills. Against Racer's origin-fill reference, this is **3.12 s longer / 7.67% more time / 7.12% lower throughput**. It is not a regression under the same conditions as p8ldp's **23.54 s** warm startup. See [section 16](#16-same-node-cold-fill-clbjk-startup-2026-12-13).

For the **13:17:36 replacement clbjk warm startup**, streaming was **17.24 s shorter / 39.34% less time / 64.86% higher throughput** than its earlier cold startup. Against Racer's same-node warm reference, it took **7.80 s longer / 41.53% more time / 29.35% lower throughput**; against DACS replacement p8ldp warm loading, **3.04 s longer**. These are single observations under different startup conditions, not proof of a stable regression. See [section 17](#17-same-node-warm-cache-clbjk-replacement-startup-2026-12-13).

For **2fvr9**, all weight reads hit the retained peer cache and uploads did not increase. Streaming took **0.97 s longer** than Racer's peer reference (**3.62% more time / 3.49% lower throughput**) and **1.18 s longer** than clbjk's same-node warm load against the same server (**4.44% more time / 4.25% lower throughput**). The latter is not an isolated network-overhead measurement because model nodes and observation times differ. See [section 18](#18-cross-node-warm-cache-2fvr9-startup-2026-12-13).

For the **14:11:06 new replacement clbjk warm startup**, streaming was **1.47 s shorter / 5.53% less time / 5.85% higher throughput** than the 13:17 warm load. Against Racer's same-node warm reference, it took **6.33 s longer / 33.71% more time / 25.21% lower throughput**. Pre-load full-cache logs, unchanged old file times, all-cache client reads and zero new uploads establish same-node warm reuse. These are single observations, not evidence of a stable optimization or a localized bottleneck. See [section 19](#19-same-node-warm-cache-clbjk-1411-replacement-startup-2026-12-13).

For the **2026-12-14 08:24:46 xgllf cold startup**, **7,291 / 7,538 reads used Blob (96.72% by read count)** and **247 used the same-node CacheServer (3.28%)**. Streaming took **43.76 s**, close to the earlier **43.05–43.82 s** DACS cold fills. Against Racer's origin-fill reference, this is **3.06 s longer / 7.52% more time / 6.99% lower throughput**. Actual NVMe backing was verified, but the cache started empty; post-load occupancy does not establish a warm hit. See [section 20](#20-same-node-cold-fill-xgllf-startup-2026-12-14).

For the **2026-12-14 12:14:39 replacement xgllf warm startup**, streaming was **18.75 s shorter / 42.85% less time / 74.97% higher throughput** than its earlier cold startup; complete loading was **11.895110 s shorter**. Against Racer's same-node warm reference, streaming took **6.23 s longer / 33.17% more time / 24.91% lower throughput**. Broad-window process I/O supports substantial NVMe-backed reads but does not measure exact per-load physical disk throughput; page-cache participation remains possible. See [section 21](#21-same-node-warm-cache-xgllf-replacement-startup-2026-12-14).

The earlier approximately 0.635–0.647 GiB/s warm results below are **1-CPU / 8-worker baselines**, not the latest tuned result. The inspections at 09:56 and 11:28 on December 12 examined the same warm B startup, not independent repetitions. Sections 3–8 retain that historical evidence; the same-node 24/24 result comes from a subsequently authorized configuration change and one model rolling restart. The later bfbvx, fbzgx, xxskz, f9jbs, p8ldp, clbjk, 2fvr9, and xgllf startups were inspected read-only; these analyses did not initiate their loads. The earlier f9jbs peer result took **1.12 seconds longer** than Racer's peer observation (**4.18% more streaming time / 4.01% lower throughput**), and **0.62 seconds less** than xxskz (**2.17% less streaming time / 2.22% higher throughput**). Full evidence and comparison limits are in [section 13](#13-cross-node-warm-cache-f9jbs-startup-2026-12-13); the prior xxskz analysis remains in [section 12](#12-cross-node-warm-cache-xxskz-startup-2026-12-13).

### 1.1 Configuration used for the 2.778 GiB/s result

The following settings and conditions describe the measured setup. **Changing two parameters alone does not guarantee this throughput**: the cache must already contain the full model, the backing storage must actually be NVMe, and cache/model placement and client configuration must match.

| Parameter / condition | Measured value or requirement |
|---|---|
| Cache CR `spec.cpuLimit` | **24**; generated container CPU limit `24` |
| Cache CR `spec.serverThreads` | **24**; operator-generated `CACHESERVER_THREADPOOL_SIZE=24` |
| Cache CR `spec.memoryLimitMB` | **2048**; generated container memory limit `2Gi` (not increased during CPU/worker trials) |
| Container resource requests | CPU **250m**, memory **100Mi**, unchanged; CPU limit is not a reservation |
| Cache CR `spec.serverSizeInGB` | **100**; effective cache capacity **107,374,182,400 bytes (100 GiB)** |
| Cache CR `spec.scaling.static.numServers` | **1**; cache colocated with the model on the same GPU node |
| Cache CR placement | `nodeSelectorKey: kaito.sh/machine-type`, `nodeSelectorValue: gpu`; toleration `sku=gpu:NoSchedule` |
| Cache CR storage | `storage.ephemeral: false`, `storage.hostPath.nodeCacheFolderPath: /var/lib/ssd/cacheserver` |
| Actual storage backing | `/dev/nvme0n1[/ssd0]`, ext4; hostPath alone does not ensure NVMe backing |
| Warm-cache prerequisite | Full model present **before** measured loading: **7,284 payload files / 61,066,575,656 bytes**; no clear/prewarm was initiated during this trial |
| Client/model path | Existing DACS-enabled `runai_streamer` loader, **8 MiB** chunks, same image/runtime and model as section 2; discovery must resolve the Ready CacheServer |
| Node and concurrency | Same A100 node, **24 vCPU / 23.66 allocatable CPU**, low pretest load; CPU and other node resources remain shared |
| Server zero-copy | `CACHESERVER_USE_ZEROCOPY=0`, unchanged; enabling server zero-copy or RDMA was not required for this observation |

For an **already deployed and fully populated cache matching these prerequisites**, the tuning patch is:

```bash
# Documentation example: changes CacheServer configuration and causes an operator rollout.
# Run against the intended cluster only; do not patch the generated StatefulSet directly.
kubectl -n kaito-workspace patch cache.storage.azure.com cache-sample \
  --type=merge \
  -p '{"spec":{"cpuLimit":24,"serverThreads":24}}'
```

These are **Cache CR fields**, not vLLM worker-count settings. The operator maps `serverThreads` to `CACHESERVER_THREADPOOL_SIZE`; do not independently override the generated environment variable. Keep the same values in the deployment source of truth if Helm/GitOps manages the CR, so a future reconciliation does not overwrite them. This patch neither installs DACS nor populates the cache; see [DACS setup](./dacs.md) for the existing deployment/storage context.

Before measuring a fresh model startup:

1. Wait for the CacheServer rollout to finish and for its discovery endpoint to be Ready. Verify the effective CPU quota (`cpu.max=2400000 100000`), memory limit (`2147483648` bytes), and startup log `threadpool: 24`.
2. Verify that the cache and model are on the **same node**, the cache directory is mounted on actual NVMe, and the complete model payload survived the cache rollout. If the cache is empty, the next load is a **cold-fill** run; populate and verify it separately before calling a subsequent run warm.
3. Measure one fresh model load, checking final client source counters (`RemoteCache=7538`, `RemoteClient=0` for this model) and server upload deltas (zero for the measured warm run), rather than assuming a warm hit from configuration alone.
4. Calculate logical throughput from **56.872680463 GiB / streaming seconds**. For this trial, `56.872680463 / 20.47 = 2.778343 GiB/s`; using the full 26.861070-second model-load interval instead gives **2.117290 GiB/s**.

The 24/24 trial had **zero CPU throttling and zero OOM events** in the measured interval. Physical NVMe reads were approximately **47.48 GiB**, so some logical data did not require backing-device reads. The reported **2.778 GiB/s is application-level logical throughput, not raw NVMe bandwidth**. Single trials, page-cache differences, and simultaneous CPU/worker changes prevent a performance guarantee or separate causal attribution; overall Ready time did not improve over the 4/8, 8/8, or 16/16 trials.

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
| CacheServer topology | One replica; colocated for historical/886pj runs, both p8ldp cold/warm startups, the clbjk cold and warm startups, and both xgllf cold/warm startups; on a different node for bfbvx, fbzgx, xxskz, f9jbs, and 2fvr9 (sections 10–21) |
| CacheServer resources | **Latest p5pjx: 24 CPU limit / unlimited memory / 24 workers**, server zero-copy enabled (sections 22–29); December 12–14 tuned cohort: **24 CPU / 2 GiB / 24 workers**; historical cold/warm A/B: **1 CPU / 2 GiB / 8 workers** |
| Cache capacity / backing | 100 GiB / real NVMe-backed hostPath |
| `OMP_NUM_THREADS` / `OMP_WAIT_POLICY` | Unset in the inspected main and EngineCore processes |

The latest xgllf warm runtime was separately verified live: **vLLM 0.34.0** (embedded commit `g62d4bc3c7`), **RunAI core/Azure 0.17.1**, **Python 3.12.16**, and **PyTorch 2.14.0+cu130**. Section 21.1 distinguishes distribution metadata, startup evidence and loaded native libraries, and explains why the mounted DACS `python3.10` path does not identify the inference interpreter.

The three historical December 12 Pods ran on the same GPU node with the same immutable main-container image digest. The 11:28 inspection reverified **vLLM 0.34.0**, **RunAI Streamer core/azure 0.17.1**, and **PyTorch 2.14.0+cu130**. Main-container specs differed only in the generated Kubernetes ServiceAccount volume name. Unset OpenMP variables do not establish the actual thread count.

Read-only mount inspection verified:

```text
/var/lib/ssd/cacheserver → /dev/nvme0n1[/ssd0] → ext4
```

LMCache is a separate inference **KV-cache** component, not this safetensors weight cache.

The denominator is the sum of HEAD `Content-Length` values for all 16 shards, independently matched by the final EngineCore requested/serviced byte counters. The log's `56.93 GiB memory` is model memory usage, not file size.

```text
Cold logical throughput = 61,066,575,656 / 2^30 / 116.75
                        = 0.487132 GiB/s = 498.82 MiB/s

Historical warm A logical throughput = 61,066,575,656 / 2^30 / 87.89
                        = 0.647089 GiB/s = 662.62 MiB/s

Historical warm A full-model-loading effective rate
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

## 5. Historical 1-CPU throughput comparison with Racer

The latest reference fetched at the 11:28 recheck was `master` at **`b29611e126565e4e4d01ebda2a11fa4302964527`**. The [Racer report](https://github.com/andyzhangx/demo/blob/b29611e126565e4e4d01ebda2a11fa4302964527/llm/distributed-cache/racer-test-result.md) was unchanged from the previous inspection; values below are sections 31, 29, and 34 respectively.

All rates use the same **56.872680463 GiB** complete-file denominator.

| Scenario | Streaming | **Throughput** | Full model loading | Historical warm B elapsed / reference |
|---|---:|---:|---:|---:|
| **DACS warm B (historical 1-CPU baseline): same-node NVMe-backed cache** | **89.62 s** | **0.634598 GiB/s** | **95.914332 s** | — |
| DACS warm A: same-node NVMe-backed cache | 87.89 s | 0.647089 GiB/s | 94.425638 s | **1.020×** |
| DACS cold: Blob-dominant + full cache fill | 116.75 s | 0.487132 GiB/s | 123.309685 s | **0.768×** |
| Racer §31: local warm NVMe + memory | 18.78 s | 3.028364 GiB/s | 25.076916 s | **4.77×** |
| Racer §29: mostly remote warm peer | 26.79 s | 2.122907 GiB/s | 33.026847 s | **3.35×** |
| Racer §34: Blob origin-fill dominant | 40.70 s | 1.397363 GiB/s | 47.805247 s | **2.20×** |

These are **historical observations, not a controlled product benchmark**. Racer's local-warm case includes memory hits, so it is not equivalent to every byte being read from NVMe. Its origin-fill case ended with resident/publication payload of about 90.06% of the model, whereas the DACS cold case filled an entire model-sized cache. Provider implementations, images, resource limits, contention, and timing differ.

## 6. Why was historical 1-CPU warm-cache throughput limited?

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

| Phase | Cold startup | Warm A | Warm B (historical) |
|---|---:|---:|---:|
| Weight streaming | 116.75 s | 87.89 s | 89.62 s |
| Complete model loading | 123.309685 s | 94.425638 s | 95.914332 s |
| Subsequent engine initialization | 86.79 s | 85.57 s | 85.25 s |
| Model loading + engine initialization | 210.099685 s | 179.995638 s | 181.164332 s |
| Existing automatic benchmark phase | Approximately 71 s | Approximately 70.7 s | Approximately 70.9 s |
| Main container start → Ready | 332 s | 301 s | 301 s |
| Pod creation → Ready | 343 s | 312 s | 313 s |

Streaming is included in complete model loading; compilation is included in engine initialization. Do not add those nested timers twice. The existing automatic benchmark was workload startup behavior, not triggered by the inspection.

## 8. Historical December 12 evidence and read-only scope

The inspections used existing Kubernetes objects/logs, runtime/process settings, mount and file metadata, HEAD-only shard metadata, the CacheServer metrics endpoint, and cgroup/device counters. Pod and CacheServer identities were checked before and after collection.

No workload restart, new inference/benchmark, cache clear/prewarm, model-payload download, resource-limit change, or other cluster mutation was initiated. Runtime provider/source counters were inspected; the proprietary DACS implementation was not independently source-audited.

**Historical 1-CPU baseline conclusion (not the latest tuned result):** with CacheServer available, cold Blob-origin loading plus cache fill achieved **0.487 GiB/s**. Two distinct **100%-recorded-cache-hit**, same-node NVMe-backed startups achieved **0.647 GiB/s (warm A)** and **0.635 GiB/s (warm B, historical 1-CPU baseline)**. Both avoided Blob payload reads and model-sized refill, but the constrained cache read service still appears to limit throughput. Physical NVMe reads are corroborated; the precise bottleneck requires controlled profiling. The 11:28 recheck confirmed warm B's existing results, not another benchmark execution.

Related documentation: [DACS setup](./dacs.md), [earlier DACS report](./dacs-test-result.md), [Racer results](./racer-test-result.md), and [A100/H100 memory analysis](./qwen3-coder-30b-a3b-a100-h100-memory-analysis.md).


## 9. Follow-up: CacheServer CPU scaling (2026-12-12)

Updated on **2026-12-13** with the **16/16 and 24/24 CPU-limit / worker** trials.

The table below adds the subsequently authorized CPU/worker-scaling experiments. Sections 1–2 summarize the latest result alongside the historical baselines. Sections 3–8 retain the historical inspection evidence and its read-only scope; that scope does not apply to these later experiments, which changed the CacheServer CPU limit (and workers for the 16/16 and 24/24 trials) and rolled the model workload to measure a fresh startup.

All rows use the same **56.872680463 GiB** model. CPU values are CacheServer **limits**, not reserved cores; the CPU request remained **250m**. CacheServer memory remained **2 GiB**, with the same image and GPU node, and persisted same-node NVMe-backed cache payload. The first three rows used **8 workers**; the subsequent trials used **16** and **24 workers**, respectively.

| CacheServer CPU limit / workers | Weight streaming | Streaming throughput | Complete model loading | Container start → Ready |
|---|---:|---:|---:|---:|
| 1 / 8 (warm B) | 89.62 s | 0.635 GiB/s | 95.91 s | 301 s |
| 4 / 8 | 26.79 s | 2.123 GiB/s | 33.49 s | 231 s |
| 8 / 8 | 22.82 s | 2.492 GiB/s | 29.24 s | 231 s |
| 16 / 16 | 21.08 s | 2.698 GiB/s | 27.49 s | 231 s |
| **24 / 24** | **20.47 s** | **2.778 GiB/s** | **26.86 s** | **231 s** |

**8 versus 4 CPU (both 8 workers):** streaming throughput improved **17.4%**, streaming time fell by **3.97 seconds (14.8%)**, and complete model loading fell by **4.25 seconds**.

**16 CPU / 16 workers versus 8 CPU / 8 workers:** streaming throughput improved **8.25%**, streaming time fell by **1.74 seconds (7.62%)**, and complete model loading fell by **1.75 seconds**. Container-to-Ready time stayed at **231 seconds** across the 4/8, 8/8, 16/16, and 24/24 observations; engine initialization and the workload's existing automatic startup benchmark still contributed substantially to startup time.

**24 CPU / 24 workers versus 16 CPU / 16 workers:** observed streaming throughput increased by **2.98%**, streaming time fell by **0.61 seconds**, and complete model loading fell by **0.63 seconds**. A difference this small in single trials does not establish a stable performance benefit.

**Node-capacity limitation:** the node has **24 vCPU capacity / 23.66 allocatable CPU**. The effective 24-CPU quota and 24-worker thread pool were verified, but the quota is a ceiling, **not 24 reserved or dedicated cores**. CPU requests, node SKU, and scheduling were unchanged; no new resources were created. The node is shared, and its capacity alone does not prove CPU saturation.

In the 8/8, 16/16, and 24/24 runs, all **7,538** recorded model reads were `RemoteCache`, with **0** `RemoteClient` reads. Each measured server interval had **no new uploads** and **no CPU throttling**. Thus, the later gains must not be described as removing a CPU-quota bottleneck present at 8/8 or 16/16. Physical NVMe reads were corroborated; these are same-node cache results, not cross-node peer throughput or raw NVMe bandwidth measurements.

For each of the 16/16 and 24/24 trials, the Cache CR's `cpuLimit` and `serverThreads` fields were changed, and the effective CPU quota and running thread pool were verified. The persisted cache retained **7,284 files / 61,066,575,656 bytes**. Only one model rolling restart was initiated per trial, with no cache clear/prewarm or additional manual inference/benchmark. The 24/24 measurement recorded **no OOM events**.

These are single-run comparisons, not randomized repeated trials. CacheServer restarts retained model payload but did not guarantee identical page-cache state: measured backing-device reads were approximately **55.08 GiB at 4/8**, **53.14 GiB at 8/8**, **49.24 GiB at 16/16**, and **47.48 GiB at 24/24**. The 24/24 trial read less physical data than the 16/16 trial, so page-cache states were not equivalent. The 16/16 and 24/24 trials changed CPU and workers simultaneously, so they cannot isolate either parameter's contribution. The gains cannot be precisely attributed to CPU quota alone, and the remaining bottleneck was not isolated by profiling.

**Practical takeaway:** 24 CPU / 24 workers provided the fastest single observed weight load, but saved only **0.61 seconds** over 16/16, with no observed improvement in overall Ready time. Performance has effectively plateaued in these observations; the 2.98% difference is not evidence of a robust scaling benefit or proof that 24/24 is optimal. A 4-CPU / 8-worker configuration remains a reasonable balance if overall startup time and resource headroom matter more than the final few seconds of weight loading. **The latest experiment ended with the 24-CPU limit and 24 workers retained**, not rolled back; both the model and CacheServer were Ready with zero container restarts.


## 10. Cross-node warm cache: bfbvx startup (2026-12-13)

**`qwen3-coder-30b-a3b-instruct-bfbvx-0` streamed the model in 25.73 seconds at 2.21 GiB/s, with complete model loading in 32.11 seconds.** The payload came from a **remote warm NVMe-backed CacheServer on another node**, not the model node's local NVMe and not recorded Blob weight downloads.

This was a read-only investigation of the Pod created at **02:37:06 UTC**, with final identity verification recorded at **03:10:28 UTC**. It is distinct from `886pj-0`'s same-node 24/24 startup in sections 1 and 9. No model reload or new benchmark was initiated for this investigation.

### 10.1 Loading time and runtime

HEAD-only metadata for all 16 shards and the final EngineCore requested/serviced byte counters agree on **61,066,575,656 bytes = 56.87 GiB**. Calculations use the exact byte count before rounding.

| Metric | Observed value |
|---|---:|
| RunAI weight streaming to CPU | **25.73 s** |
| Logical streaming throughput | **2.21 GiB/s** |
| Complete model loading | **32.11 s** |
| Effective throughput using complete model-loading time | **1.77 GiB/s** |
| Engine initialization | 81.14 s |
| Compilation, already included in engine initialization | 32.80 s |
| Existing automatic startup benchmark phase | 70.30 s |
| Main-container start → Ready | 230.00 s |
| Pod creation → Ready | 342.00 s |

Timeline: **02:37:06 creation → 02:38:58 main-container start → 02:42:48 Ready**. The client discovered its sole CacheServer at **02:39:42.880 UTC**, and streaming completed at **02:40:08.588 UTC**; **02:37:06 is not the streaming start time**. The **112.00 seconds before main-container start** are outside model loading; this investigation did not isolate their cause. Streaming is already included in complete model loading, and compilation is already included in engine initialization, so these nested times must not be added again. The startup benchmark's active measurement window was **65.30 seconds**, within the reported phase.

The model runs on **1× A100 80GB PCIe / Standard_NC24ads_A100_v4**, using **vLLM 0.34.0, PyTorch 2.14.0+cu130, RunAI core/Azure 0.17.1, and LMCache 0.5.9+kaito.2**. DACS streaming uses **8 MiB chunks**. `OMP_NUM_THREADS` is unset; the main model container has no explicit CPU/memory limits. LMCache KV caching is separate from the model-weight source analyzed here.

### 10.2 Why the source is a remote NVMe-backed peer

**Client source counters at the end of weight loading:**

```text
Total         = 7538
RemoteCache   = 7538
RemoteClient  = 0
PrefetchCache = 0
RequestedBytes = 61066575656
ServicedBytes  = 61066575656
```

All recorded model reads came from the CacheServer. `SdkBlobClient` initialization in the logs establishes an origin/fallback provider, not actual Blob weight reads: the final `RemoteClient` count is zero. HEAD/auth/metadata traffic is not equivalent to weight-payload downloading.

**Topology and storage evidence:**

- The loading log discovers exactly one server, **`cache-sample-0`**, at approximately **02:39:42 UTC**. Its EndpointSlice resolves to the verified cache Pod.
- **`bfbvx-0` is on a different GPU node from `cache-sample-0`**. The cache remains colocated with `886pj-0`. Thus, `RemoteCache` represents a genuinely **cross-node peer path for bfbvx**, unlike the same-node path for 886pj.
- Cache storage is actually mounted from **`/dev/nvme0n1[/ssd0]`, ext4**, not merely a directory named NVMe. The persisted cache contains **7,284 payload files / 61,066,575,656 bytes**.
- Full `CacheSize` was already logged at **02:19:17 UTC**, before bfbvx's load. This is warm reuse, not a cold Blob-fill run. The earlier 886pj trial independently recorded the complete payload on the **same CacheServer Pod UID** before bfbvx was created; this is not an inference from post-load cache fullness.
- The CacheServer is configured and verified at **24 CPU limit / 24 workers / 2 GiB memory / 100 GiB cache capacity**. Both GPU nodes have **24 vCPU capacity / 23.66 allocatable CPU**; a CPU limit is not a reservation of exclusive cores.

```text
bfbvx model node
    → cross-node cache connection
    → cache-sample-0 on the other GPU node
    → NVMe-backed cache, potentially served partly from OS page cache
```

`ZeroCopy=7032` overlaps the source counters; it is not another 7,032 reads or proof of RDMA. The client reports **`UseInfiniband=false`**, and the server uses **`CACHESERVER_USE_ZEROCOPY=0`**. The **2.21 GiB/s figure is application-level logical throughput, not measured physical NVMe or NIC bandwidth**.

### 10.3 Comparison with Racer and same-node DACS

The latest `master` was fetched and rechecked at investigation time. Racer references below are pinned to [commit `9c25ba5`](https://github.com/andyzhangx/demo/blob/9c25ba5658f8f33b0c4b5cd2850582ad498b0423/llm/distributed-cache/racer-test-result.md): **section 29** for peer-dominant loading, **section 31** for same-node warm loading, and **section 34** for Blob origin-fill-dominant loading.

| Scenario | Weight streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| **DACS bfbvx: cross-node warm NVMe-backed cache, 24/24** | **25.73 s** | **2.21 GiB/s** | **32.11 s** |
| DACS 886pj: same-node warm NVMe-backed cache, 24/24 | 20.47 s | 2.78 GiB/s | 26.86 s |
| Racer §29: remote warm-NVMe peer dominant | 26.79 s | 2.12 GiB/s | 33.03 s |
| Racer §31: same-node warm raw NVMe + memory | 18.78 s | 3.03 GiB/s | 25.08 s |
| Racer §34: Blob origin-fill dominant | 40.70 s | 1.40 GiB/s | 47.81 s |

The closest source comparison is **Racer's peer-dominant result**: DACS bfbvx took **1.06 seconds less**, with **3.96% lower streaming elapsed time** and **4.12% higher logical throughput**. These are similar single-run results, not proof of a stable product advantage.

Against DACS's same-node 886pj result, bfbvx took **5.26 seconds longer** (**25.70% more streaming time / 20.44% lower throughput**). This is consistent with additional cross-node overhead, but cannot isolate network cost from node load, page-cache state, or other differences. Against Racer's Blob-dominant observation, streaming time was **14.97 seconds shorter** and throughput **58.18% higher**, but these are different source scenarios.

The observations are not a controlled experiment: node/cache state, images, configuration, implementation, and observation times differ; Racer's peer result is peer-dominant rather than an exact all-peer byte attribution. Do not assign the differences solely to transport or caching software.

### 10.4 Shared-counter boundaries and read-only verification

The CacheServer also served `886pj-0`. Its observed lifetime totals of **15,108 successful downloads / 122,337,478,832 bytes** and **101,889,994,752 physical device-read bytes** span multiple loads and other activity. **They must not be attributed entirely to bfbvx or divided by 25.73 seconds to claim physical disk/network bandwidth.** No tightly bracketed pre-load/post-load disk counter pair was captured specifically for bfbvx, so the per-load physical NVMe versus page-cache byte split is unknown.

Successful payload counters stayed unchanged during this read-only inspection. The `Download/InvalidTransition` counter increased from **18 to 23**, but its semantics were not established; it is not labeled a network failure or retry count. No successful upload activity was observed. Source classification rests primarily on bfbvx's final client counters, the unique cross-node endpoint, and the full cache predating the load.

Before/after checks verified stable model/cache Pod identities, container identities, images, start times, and specifications; model, sidecar, and cache were Ready with zero container restarts. This investigation did **not** modify the cluster, restart a Pod, clear/prewarm cache, download weight payload, or initiate inference/benchmark work. Only metadata HEAD requests and read-only logs, metrics, and runtime inspection were used; credentials and raw private evidence are not published.


## 11. Cross-node cold fill: fbzgx startup (2026-12-13)

**`qwen3-coder-30b-a3b-instruct-fbzgx-0` streamed the model in 43.49 seconds at 1.31 GiB/s, with complete model loading in 49.84 seconds.** Unlike bfbvx, this startup predominantly downloaded weights from Blob while filling an initially cold CacheServer on another node. CacheServer availability and a cross-node endpoint do not establish warm-cache hits.

This section uses the saved **raw Pod JSON, EndpointSlices, model/server logs, and metrics**, rather than an intermediate analysis summary that contained inconsistent timestamps and identity fields. It describes an existing startup inspected read-only, not a newly executed test.

### 11.1 Timing, byte denominator, and actual source

| Metric | Observed value |
|---|---:|
| Pod creation | **03:30:17 UTC** |
| Main-container start | **03:31:53 UTC** |
| Sole CacheServer discovered | **03:32:38.917 UTC** |
| Streaming completed | **03:33:22.384 UTC** |
| Complete model loading finished | **03:33:24.269 UTC** |
| Ready | **03:35:58 UTC** |
| RunAI weight streaming | **43.49 s** |
| Logical streaming throughput | **1.307719 GiB/s** |
| Complete model loading | **49.835586 s** |
| Effective rate over complete model loading | **1.141206 GiB/s** |
| Main-container start → Ready | **245 s** |
| Pod creation → Ready | **341 s** |

The denominator remains **61,066,575,656 bytes = 56.872680463 GiB**, matched by the 16-shard HEAD metadata and final EngineCore requested/serviced counters. The complete-loading duration is the internal model timer, not a subtraction of unrelated log timestamps.

```text
03:33:22.384Z [RunAI Streamer]
  Overall time to stream 56.9 GiB of all files to cpu: 43.49s, 1.3 GiB/s

03:33:22.541Z (EngineCore pid=209), final source counters:
  Total=7538 PrefetchCache=0 RemoteCache=241 RemoteClient=7297
  ZeroCopy=0 SubChunk=361

03:33:24.269Z
  Model loading took 56.93 GiB memory and 49.835586 seconds
```

The runtime binds the origin provider to `SdkBlobClient`. Thus **96.80% of recorded read requests used Blob**, while **3.20% used CacheServer**. These are **request-count percentages, not exact byte percentages**. `SubChunk` overlaps other counts and is not an additional source. Small cache hits during filling do not make this a fully warm-cache run.

### 11.2 Why bfbvx was warm but fbzgx was not

The verified node identities below are shortened only for readability; each label denotes a distinct node.

| Node | Node-name prefix | bfbvx load | Later fbzgx load |
|---|---|---|---|
| **A** | `aks-ws120936ac9-25101337-` | **Warm CacheServer**; also hosted the 886pj model | Not the discovered cache endpoint |
| **B** | `aks-ws523032d20-21535263-` | **bfbvx model** | **New CacheServer instance serving fbzgx** |
| **C** | `aks-ws749e4602b-26766222-` | Not involved in this recorded load | **fbzgx model** |

```text
bfbvx: model on B ← cross-node RPC ← already-warm CacheServer on A
fbzgx: model on C ← mostly Blob origin reads
                    └→ cache-fill traffic to initially cold CacheServer on B
         + a small number of cross-node cache reads from B
```

The earlier CacheServer on A had UID `95f033a5-dcc0-4a44-932f-f5c6c6b6d71c`. The later CacheServer on B had UID `35a7aadc-5111-4e30-9a9b-b474465cb9f3`; its Pod was created at **03:21:39 UTC**, but its container started and became Ready at **03:31:40 UTC**. The later discovery EndpointSlice targets this B-node Pod, not the old A-node instance. The `fbzgx` model UID is `7b0dba9e-fa7b-440e-b1be-0879aa15787b`.

**bfbvx loading weights into its model process on B did not establish persistent CacheServer weight data on B.** The warm cache it consumed was on A. Node-local hostPath storage does not automatically follow a CacheServer to another node, and identical service/Pod names do not imply identical backing data or Pod identity. LMCache inference KV caching is also distinct from this weight cache.

The B-node server's raw startup log explicitly reports:

```text
03:31:40.768Z Snapshot file not found: .../snapshot/current.snapshot
03:31:40.768Z Snapshot enabled but no snapshot found, will start with empty cache
```

Its subsequent cache-size records show population during the load:

| UTC time | Recorded CacheSize |
|---|---:|
| 03:32:40.775 | **2,097,152,000 bytes = 1.953125 GiB** |
| 03:33:40.775 | **61,066,575,656 bytes = 56.872680463 GiB** |

The inspected server metrics recorded **7,300 upload requests / 61,066,575,656 upload bytes**, corroborating full-model-sized fill, and **241 download requests / 1,394,698,736 download bytes**. These are server-lifetime counters, not an isolated per-model byte trace; do not use them to turn client request percentages into exact byte percentages. The post-load payload directory contained **7,284 files / 61,066,575,656 bytes** on actual ext4 NVMe backing. Its fullness after loading is not evidence that it was warm beforehand.

### 11.3 Performance interpretation and limits

Both bfbvx and fbzgx used CacheServer **24 CPU limit / 24 workers / 2 GiB memory / 100 GiB capacity**, with 8 MiB DACS chunks. The inspected model runtime remained A100 / vLLM 0.34.0 / PyTorch 2.14.0+cu130 / RunAI 0.17.1 / LMCache 0.5.9+kaito.2. A 24-CPU limit is not 24 reserved cores.

- **bfbvx warm versus fbzgx cold fill:** 25.73 s versus 43.49 s; warm streaming was **17.76 s shorter (40.84% less time)** and had **69.02% higher logical throughput**. Different source paths, nodes, and cache states prevent isolated causal attribution; this is not warm-cache performance fluctuation under identical conditions.
- **bfbvx cross-node versus 886pj same-node warm:** 2.21 versus 2.78 GiB/s. Cross-node was **20.44% lower**, not faster than same-node warm reuse.
- **fbzgx versus historical 1-CPU cold fill:** 1.31 versus 0.49 GiB/s. CPU/workers, placement, and observation times differ, so the improvement is not a controlled CPU-only result.
- **Closest Racer source category:** [Racer section 34, pinned to the reference fetched for this inspection](https://github.com/andyzhangx/demo/blob/f67314a2c00988d63cada69ecd00e1c70ed95391/llm/distributed-cache/racer-test-result.md), was Blob-origin-fill dominant at **40.70 s / 1.397363 GiB/s / 47.805247 s full loading**. fbzgx took **2.79 s longer** to stream (**6.86% more time / 6.42% lower throughput**). These historical observations differ in implementation and cache-fill behavior; they do not establish a product winner.

No load-aligned CPU/throttle/NIC/disk profile was captured for fbzgx. Later cumulative counters cannot establish its exact physical NVMe bandwidth, page-cache fraction, or bottleneck. The logical rate is weight bytes divided by streaming time, not NIC bandwidth, raw disk bandwidth, or inference tokens/s.

Saved before/after checks verified stable Pod identities/specifications and Ready containers with zero restarts. The inspection and this publication did not restart workloads, change configuration, clear/prewarm caches, initiate inference/benchmarks, or download weight payload. Raw credentials and private evidence remain unpublished.


## 12. Cross-node warm cache: xxskz startup (2026-12-13)

**`qwen3-coder-30b-a3b-instruct-xxskz-0` streamed the weights in 28.53 seconds at 1.99 GiB/s, with complete model loading in 34.93 seconds.** All recorded weight reads came from a **peer DACS CacheServer backed by warm NVMe on another node**, not model-node-local NVMe or Blob payload fallback. This was an existing startup inspected read-only; verification completed at **07:17:54 UTC** on December 13.

### 12.1 Timing and byte denominator

| Metric | Observed value |
|---|---:|
| Pod creation | **05:28:54 UTC** |
| Main-container start | **05:30:41 UTC** |
| Streaming completed | **05:31:55.449 UTC** |
| Complete model loading finished | **05:31:57.076 UTC** |
| Ready | **05:34:37 UTC** |
| RunAI weight streaming | **28.53 s** |
| Logical streaming throughput | **1.993434 GiB/s** |
| Complete model loading | **34.930573 s** |
| Effective rate over complete model loading | **1.628163 GiB/s** |
| Engine initialization: profile / KV cache / warmup | **85.02 s**, including **33.89 s** compilation |
| Existing startup's automatic benchmark | **70.7 s** |
| Main-container start → Ready | **236 s** |
| Pod creation → Ready | **343 s** |

The denominator is **61,066,575,656 bytes = 56.872680463 GiB**, independently checked using 16 safetensors-shard HEAD responses and matched by final client requested/serviced counters. The log's `56.93 GiB memory` is model memory usage, not file size. Streaming is already included in complete model loading; compilation is already included in engine initialization. Do not add these nested timings twice or label the entire Ready interval as download time.

```text
05:31:55.449Z [RunAI Streamer]
  Overall time to stream 56.9 GiB of all files to cpu: 28.53s, 2.0 GiB/s

05:31:55.455Z (EngineCore pid=209), final counters:
  ReadChunk: ChunkSize=8388608 Total=7538
    PrefetchCache=0 RemoteCache=7538 RemoteClient=0
    ZeroCopy=7032 SubChunk=361
  ReadFile requested: TotalReads=7538 TotalBytes=61066575656
  ReadFile serviced:  TotalReads=7538 TotalBytes=61066575656

05:31:57.076Z
  Model loading took 56.93 GiB memory and 34.930573 seconds
```

All **7,538** recorded payload reads hit `RemoteCache`; **0** used the Blob-backed `RemoteClient`. `ZeroCopy` and `SubChunk` overlap the source classification and are not additional reads or proof of RDMA. Blob SDK initialization and the `az://` model identifier do not establish actual weight-payload downloads. These counters do not exclude Blob HEAD or other configuration/tokenizer/metadata access.

### 12.2 Peer topology and cache warmth before the load

| Role | Verified node | Pod UID |
|---|---|---|
| xxskz model | `aks-ws46a1a0960-42184987-vmss000000` | `eb4a6e18-a92d-440a-8fd1-3b6bc36cde70` |
| `cache-sample-0` | `aks-ws523032d20-21535263-vmss000000` | `35a7aadc-5111-4e30-9a9b-b474465cb9f3` |

The model's cache-discovery configuration and both discovery/cache-service EndpointSlices identify the **sole Ready CacheServer on the other node**. Runtime inspection also found `libStorageDirect.so` loaded in EngineCore. Actual mount information verified:

```text
xxskz model on ws46a1a0960
    ← cross-node cache RPC ← CacheServer on ws523032d20
                               ← NVMe-backed cache

/var/lib/ssd/cacheserver → /dev/nvme0n1[/ssd0] → ext4
Device model: Microsoft NVMe Direct Disk
Payload files: 7,284
Payload bytes: 61,066,575,656
```

This is the **same CacheServer Pod instance that was populated during fbzgx's cold fill in section 11**, not the older server used by bfbvx. Server logs establish that warmth preceded xxskz loading:

| UTC time | Server CacheSize | Interpretation |
|---|---:|---|
| **03:33:40.775** | **61,066,575,656 bytes** | Full-model-sized cache after the earlier cold fill |
| **05:30:40.826** | **61,066,575,656 bytes** | Still full before xxskz streaming began around 05:31:26 |
| **05:31:40.826** | **61,066,575,656 bytes** | Full during xxskz loading |

Thus the classification does not rely solely on finding a populated directory after loading. Aggregate size alone is not a chunk-content or durability check; the target's complete cache-hit counters corroborate reuse. **NVMe-backed does not mean every byte required a physical NVMe read**: the server's OS page cache may satisfy part of the payload. The model node has no mounted DACS weight-cache directory in this Pod specification.

### 12.3 Configuration and Racer comparison

The inspected runtime was **A100 80GB PCIe / Standard_NC24ads_A100_v4**, **vLLM 0.34.0**, **PyTorch 2.14.0+cu130**, **RunAI core/Azure 0.17.1**, and **LMCache 0.5.9+kaito.2**. LMCache's inference KV cache is distinct from this RunAI/DACS weight-loading path.

CacheServer retained **24 CPU limit / 24 workers / 2 GiB memory / 100 GiB capacity**, with **250m CPU / 100Mi memory requests**. The node has **24 vCPU / 23.66 allocatable CPU**; a limit of 24 is not 24 reserved cores. Effective client chunks were **8 MiB**; server `CACHESERVER_USE_ZEROCOPY=0`. No configuration changes were made for this inspection.

Racer references below are pinned to the master version fetched during analysis, **`4e75fb7fbc15fe3897b86385bf4d92bbef84407c`**. All throughputs use the same weight-file denominator.

| Observation | Streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| **DACS xxskz: cross-node warm NVMe-backed cache** | **28.53 s** | **1.99 GiB/s** | **34.93 s** |
| [Racer section 29: peer-dominant warm cache](https://github.com/andyzhangx/demo/blob/4e75fb7fbc15fe3897b86385bf4d92bbef84407c/llm/distributed-cache/racer-test-result.md#L2410-L2521) | 26.79 s | 2.12 GiB/s | 33.03 s |
| [Racer section 31: same-node raw NVMe + memory warm cache](https://github.com/andyzhangx/demo/blob/4e75fb7fbc15fe3897b86385bf4d92bbef84407c/llm/distributed-cache/racer-test-result.md#L2578-L2664) | 18.78 s | 3.03 GiB/s | 25.08 s |
| [Racer section 34: Blob-origin-fill dominant](https://github.com/andyzhangx/demo/blob/4e75fb7fbc15fe3897b86385bf4d92bbef84407c/llm/distributed-cache/racer-test-result.md#L2843-L2974) | 40.70 s | 1.40 GiB/s | 47.81 s |

- **Closest source category — Racer peer:** xxskz took **1.74 s longer** to stream (**6.49% more time / 6.10% lower throughput**) and **1.90 s longer** for complete model loading.
- **Versus Racer origin fill:** xxskz streaming was **12.17 s shorter / 29.90% less time**. The Racer observation includes origin-driven cache fill and is **not a pure Blob-direct baseline**.
- **Versus earlier DACS bfbvx peer:** **28.53 versus 25.73 s**, a **2.80 s / 10.88% time increase** and **9.81% throughput decrease**. Different nodes, CacheServer instances, page-cache state, and observation times prevent a stable-regression claim.
- **Versus DACS same-node 886pj:** **28.53 versus 20.47 s**, a **8.06 s time increase / 28.25% lower throughput**. This is not an isolated measurement of network overhead.

Racer uses a different raw-device/provider implementation from DACS's ext4-backed CacheServer; client concurrency/chunk settings and software are not identical. These are non-controlled single startups, not proof of an intrinsic product advantage or a reproducible performance gap.

### 12.4 Counter boundaries and verification scope

The inspected CacheServer lifetime download count was **7,795**, including the **241** previously recorded for fbzgx; the xxskz client recorded **7,554** successful server downloads, including calls beyond the **7,538** weight-read source count. Server-lifetime metrics are shared and not an isolated per-model trace. Do not attribute all cumulative server bytes or cgroup device reads to xxskz and divide them by 28.53 seconds.

No load-aligned physical disk/NIC/CPU profile was captured for this historical startup. The inspected cgroup had no OOM kills and zero cumulative CPU throttling, but that does not identify the bottleneck. **1.99 GiB/s is logical model throughput, not measured physical NVMe or NIC bandwidth**; the exact NVMe/page-cache split is unknown.

Before/after checks verified unchanged model/cache Pod UIDs, specifications, container IDs, image IDs and running states; main, LMCache sidecar and cache containers were Ready with zero restarts. This investigation and publication did **not** modify the cluster, restart Pods, clear/prewarm cache, download weight payload, or initiate inference/benchmarks. Only read-only logs, runtime/mount inspection, metrics and shard HEAD metadata were collected. Credentials and raw private evidence are not published.


## 13. Cross-node warm cache: f9jbs startup (2026-12-13)

**`qwen3-coder-30b-a3b-instruct-f9jbs-0` streamed the weights in 27.91 seconds at 2.04 GiB/s, with complete model loading in 34.30 seconds.** All recorded weight reads came from a **peer DACS CacheServer backed by warm NVMe on another node**, not model-node-local NVMe or Blob payload fallback. This was an existing startup inspected read-only, with final identity/state verification at **08:20:21 UTC** on December 13. It reused the same CacheServer Pod instance as xxskz, originally populated during fbzgx's cold fill.

### 13.1 Timing and byte denominator

| Metric | Observed value |
|---|---:|
| Pod creation | **07:58:56 UTC** |
| Main-container start | **08:00:48 UTC** |
| Streaming completed | **08:02:01.409 UTC** |
| Complete model loading finished | **08:02:03.021 UTC** |
| Ready | **08:04:39 UTC** |
| RunAI weight streaming | **27.91 s** |
| Logical streaming throughput | **2.037717 GiB/s** |
| Complete model loading | **34.298288 s** |
| Effective rate over complete model loading | **1.658178 GiB/s** |
| Engine initialization: profile / KV cache / warmup | **83.81 s**, including **33.53 s** compilation |
| Existing startup's automatic benchmark | **70.6 s** total; measured benchmark window **65.4 s** |
| Main-container start → Ready | **231 s** |
| Pod creation → Ready | **343 s** |

The denominator is **61,066,575,656 bytes = 56.872680463 GiB**, verified using 16 safetensors-shard HEAD responses and the target's final requested/serviced counters. The log's `56.93 GiB memory` is model memory usage, not file size. Streaming is already included in complete model loading; compilation is already included in engine initialization. The Ready interval includes container-startup waits, initialization and the pre-existing automatic benchmark, not just weight download.

```text
08:02:01.409Z [RunAI Streamer]
  Overall time to stream 56.9 GiB of all files to cpu: 27.91s, 2.0 GiB/s

08:02:01.415Z (EngineCore pid=204), final counters:
  ReadChunk: ChunkSize=8388608 Total=7538
    PrefetchCache=0 RemoteCache=7538 RemoteClient=0
    ZeroCopy=7032 SubChunk=361
  ReadFile requested: TotalReads=7538 TotalBytes=61066575656
  ReadFile serviced:  TotalReads=7538 TotalBytes=61066575656

08:02:03.021Z
  Model loading took 56.93 GiB memory and 34.298288 seconds
```

All **7,538** recorded payload reads hit `RemoteCache`; **0** used the Blob-backed `RemoteClient`. `ZeroCopy` and `SubChunk` overlap the source classification and are not additional sources or proof of RDMA. Blob SDK initialization and an `az://` model identifier do not establish actual weight-payload downloads. These counters do not exclude Blob HEAD or configuration/tokenizer/metadata access.

### 13.2 Peer topology, actual NVMe backing and pre-existing warmth

| Role | Verified node | Pod UID |
|---|---|---|
| f9jbs model | `aks-wscafdb27b4-24228748-vmss000000` | `169a9d44-d646-429a-8f05-f3f8755fa64b` |
| `cache-sample-0` | `aks-ws523032d20-21535263-vmss000000` | `35a7aadc-5111-4e30-9a9b-b474465cb9f3` |

Discovery configuration and both discovery/cache-service EndpointSlices identify the **sole Ready CacheServer on the other node**. Runtime inspection found `libStorageDirect.so` loaded in EngineCore. The model Pod has no mounted DACS weight-cache directory. Actual server mount/device inspection established:

```text
f9jbs model on wscafdb27b4
    ← cross-node cache RPC ← CacheServer on ws523032d20
                               ← NVMe-backed cache

/var/lib/ssd/cacheserver → /dev/nvme0n1[/ssd0] → ext4
Device model: Microsoft NVMe Direct Disk
Payload files: 7,284
Payload bytes: 61,066,575,656
```

Server logs recorded the complete model-sized cache at **03:33:40 UTC** after fbzgx's cold fill, and again at **08:00:40.892 UTC**, before f9jbs streaming began around **08:01:33.5 UTC**. It remained full during and after loading. Together with the complete client hit counters, this establishes warm reuse rather than merely observing a populated directory after loading. Aggregate size is not a chunk-content or crash-durability check.

**Peer and NVMe are not mutually exclusive:** peer describes the server's location, while NVMe describes its storage backing. NVMe-backed does not mean every byte required physical NVMe I/O; the server's OS page cache may satisfy some reads.

### 13.3 Configuration and comparison with Racer / previous DACS startups

The runtime was **A100 80GB PCIe / Standard_NC24ads_A100_v4**, **vLLM 0.34.0**, **PyTorch 2.14.0+cu130**, **RunAI core/Azure 0.17.1**, and **LMCache 0.5.9+kaito.2**. LMCache handles inference KV cache; it is not the source of these RunAI/DACS model-weight reads.

CacheServer retained **24 CPU limit / 24 workers / 2 GiB memory / 100 GiB capacity**, with **250m CPU / 100Mi memory requests** and `CACHESERVER_USE_ZEROCOPY=0`. Effective client chunks were **8 MiB**, with internal DACS `maxChunkConcurrency=84`; this is not an explicitly configured native RunAI concurrency value. CPU limit is not a reservation. This inspection changed no settings.

The Racer report was fetched again from analysis-time master **`8046140842c66115b39c10b85967e0fa1845c3ff`**; its file contents were unchanged from the xxskz analysis. Throughputs below use the same logical weight-file denominator.

| Observation | Streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| **DACS f9jbs: cross-node warm NVMe-backed cache** | **27.91 s** | **2.04 GiB/s** | **34.30 s** |
| DACS xxskz: cross-node warm NVMe-backed cache | 28.53 s | 1.99 GiB/s | 34.93 s |
| DACS bfbvx: cross-node warm NVMe-backed cache | 25.73 s | 2.21 GiB/s | 32.11 s |
| [Racer section 29: peer-dominant warm cache](https://github.com/andyzhangx/demo/blob/8046140842c66115b39c10b85967e0fa1845c3ff/llm/distributed-cache/racer-test-result.md#L2410-L2521) | 26.79 s | 2.12 GiB/s | 33.03 s |
| [Racer section 31: same-node raw NVMe + memory warm cache](https://github.com/andyzhangx/demo/blob/8046140842c66115b39c10b85967e0fa1845c3ff/llm/distributed-cache/racer-test-result.md#L2578-L2664) | 18.78 s | 3.03 GiB/s | 25.08 s |
| [Racer section 34: Blob-origin-fill dominant](https://github.com/andyzhangx/demo/blob/8046140842c66115b39c10b85967e0fa1845c3ff/llm/distributed-cache/racer-test-result.md#L2843-L2974) | 40.70 s | 1.40 GiB/s | 47.81 s |

- **Versus xxskz:** streaming was **0.62 s shorter / 2.17% less time / 2.22% higher throughput**; complete loading was **0.63 s shorter**. Both used the same CacheServer instance but different model nodes.
- **Closest Racer source category — peer:** streaming was **1.12 s longer / 4.18% more time / 4.01% lower throughput**; complete loading was **1.27 s longer**.
- **Versus Racer origin fill:** streaming was **12.79 s shorter / 31.43% less time**. That Racer observation includes cache fill and is **not a pure Blob-direct baseline**.
- The three DACS peer observations span **25.73–28.53 s / 1.99–2.21 GiB/s**. This is an observed range across different startup conditions, not a confidence interval, a controlled repetition series or a throughput guarantee.

Racer's raw-device/provider implementation differs from DACS's ext4-backed CacheServer; client chunk/concurrency and software settings are not all identical. These non-controlled single startups do not isolate network overhead or establish an intrinsic product advantage.

### 13.4 Shared counters, bottleneck limits and verification scope

The same CacheServer instance's cumulative counters changed as follows between the xxskz and f9jbs inspections:

| Server metric | Earlier snapshot | f9jbs snapshot | Difference |
|---|---:|---:|---:|
| Download request count | 7,795 | 15,349 | **+7,554** |
| Download request-size sum, bytes | 62,563,438,152 | 123,732,177,568 | **+61,168,739,416** |
| Upload request count | 7,300 | 7,300 | **0** |
| Upload request-size sum, bytes | 61,066,575,656 | 61,066,575,656 | **0** |

The f9jbs client's `cache_client_download_cache_hits=7554` is consistent with the server count increase and warm reuse with no new cache fill. These RPC counts include calls beyond the **7,538** weight-read source count. The two snapshots cover a **broad shared-server window**, not an isolated load trace; request-size sums are not physical NIC traffic. Do not divide cumulative server/device counters by the 27.91-second streaming timer and call the result per-load disk or network throughput.

At inspection, CacheServer had **0 OOM kills** and **0 cumulative CPU-throttling events**, but cgroup `memory.events` reported **`max=380160`**. Thus memory-limit pressure/reclaim cannot be excluded merely because no OOM occurred. There was no load-aligned CPU, memory, physical NVMe or NIC profile for this historical startup, so these measurements do not identify a unique bottleneck or the physical-disk/page-cache split. **2.04 GiB/s is logical model throughput, not raw hardware bandwidth.**

Before/after checks verified unchanged model/cache Pod UIDs, specifications, container IDs, image IDs and running states; main, LMCache sidecar and cache containers were Ready with zero restarts. This investigation/publication did **not** modify the cluster, restart Pods, clear/prewarm cache, download weight payload, or initiate inference/benchmarks. Only read-only logs, runtime/mount inspection, metrics and shard HEAD metadata were collected. Credentials and raw private evidence are not published.


## 14. Same-node cold fill: p8ldp startup (2026-12-13)

**`qwen3-coder-30b-a3b-instruct-p8ldp-0` streamed the weights in 43.05 seconds at 1.32 GiB/s, with complete model loading in 49.60 seconds.** Unlike f9jbs and xxskz, this was **Blob-dominant cold fill into a new, initially empty NVMe-backed CacheServer on the same node**, not peer warm-cache reuse or same-node warm NVMe reads. The existing startup was inspected read-only; final identity/state verification completed at **09:13:24 UTC** on December 13.

### 14.1 Timing and byte denominator

| Metric | Observed value |
|---|---:|
| Pod creation | **09:04:15 UTC** |
| Main-container start | **09:05:51 UTC** |
| Streaming completed | **09:07:21.084 UTC** |
| Complete model loading finished | **09:07:23.029 UTC** |
| Ready | **09:10:07 UTC** |
| RunAI weight streaming | **43.05 s** |
| Logical streaming throughput | **1.321084 GiB/s** |
| Complete model loading | **49.597793 s** |
| Effective rate over complete model loading | **1.146678 GiB/s** |
| Engine initialization: profile / KV cache / warmup | **84.45 s**, including **33.92 s** compilation |
| Existing startup's automatic benchmark | **70.7 s** |
| Main-container start → Ready | **256 s** |
| Pod creation → Ready | **352 s** |

The denominator is **61,066,575,656 bytes = 56.872680463 GiB**, independently checked using 16 safetensors-shard HEAD responses and the target's final requested/serviced counters. The log's `56.93 GiB memory` is model memory usage, not file size. Streaming is already included in complete model loading, and compilation is already included in engine initialization; do not add nested timers twice. The Ready interval includes startup waits and the pre-existing benchmark, not just downloads.

```text
09:07:21.084Z [RunAI Streamer]
  Overall time to stream 56.9 GiB of all files to cpu: 43.05s, 1.3 GiB/s

09:07:21.297Z (EngineCore pid=211), final counters:
  ReadChunk: ChunkSize=8388608 Total=7538
    PrefetchCache=0 RemoteCache=249 RemoteClient=7289
    ZeroCopy=0 SubChunk=361
  ReadFile requested: TotalReads=7538 TotalBytes=61066575656
  ReadFile serviced:  TotalReads=7538 TotalBytes=61066575656

09:07:23.029Z
  Model loading took 56.93 GiB memory and 49.597793 seconds
```

Of the **7,538** final read requests, **7,289 used the Blob-backed RemoteClient (96.70%)** and **249 used RemoteCache (3.30%)**. These are **request-count shares, not byte shares**. `SubChunk` overlaps the source classification. The small number of hits is consistent with reuse of chunks filled during this load, but no per-chunk trace was captured to prove the cause of each hit. It does not establish pre-existing warmth. Classification uses the completed final counters, not concurrent intermediate snapshots that can be momentarily inconsistent.

### 14.2 New same-node server and verified empty-to-full NVMe cache

| Role | Verified node | Pod UID |
|---|---|---|
| p8ldp model | `aks-ws9798b5d89-80142122-vmss000000` | `f378b443-19ba-44cc-a26b-0c2e740d289f` |
| New `cache-sample-0` | `aks-ws9798b5d89-80142122-vmss000000` | `03bd0c6c-4a0c-4461-8aab-71697cb28b57` |

The previous f9jbs/xxskz CacheServer UID was `35a7aadc-5111-4e30-9a9b-b474465cb9f3`, on `aks-ws523032d20-21535263-vmss000000`. **Both the server instance and its node changed.** Reusing the same service/Pod name does not preserve a previous node's hostPath cache.

Discovery configuration and both discovery/cache-service EndpointSlices identify the sole Ready CacheServer on the **same** node as p8ldp. EngineCore had `libStorageDirect.so` loaded. Actual storage inspection verified `/var/lib/ssd/cacheserver` mounted from **`/dev/nvme0n1[/ssd0]`, ext4**, with device model **Microsoft NVMe Direct Disk**.

```text
Blob Storage → model's RunAI + DACS client
                   ├── consume weight payload
                   └── populate same-node CacheServer → NVMe-backed cache
                               └── a small number of cache-hit reads
```

The NVMe device exists, but it was the **fill destination**, not a pre-populated warm source for this startup:

| UTC time | Server evidence |
|---|---|
| **09:04:09** | No snapshot found; explicit log: `will start with empty cache` |
| **09:05:09 / 09:06:09** | **CacheSize: 0**, before streaming began around 09:06:38 |
| **09:07:09** | **44,052,138,000 bytes** cached during loading |
| **09:08:09** | **61,066,575,656 bytes**, complete-model-sized cache |
| **09:09:09** | Snapshot saved with **7,300 entries** |

At inspection, the payload directory contained **7,284 files / 61,066,575,656 bytes**, with modification times spanning **09:06:38.345–09:07:21.099 UTC**, matching the loading interval. The new server's cumulative metrics reported:

| Metric | Value |
|---|---:|
| Cache uploads | **7,300 requests / 61,066,575,656 bytes** |
| Cache downloads | **249 requests / 1,399,042,984 request-size bytes** |

The empty-before-load timeline, uploads equal to the model size, file timestamps, and final source counters corroborate **Blob download plus full-model cache fill**. Server request-size sums are not physical NIC traffic or an exact Blob byte split. The snapshot log is not a crash-recovery/durability test. A complete-looking cache after loading does not make this a warm-cache measurement; a future load can reuse it only if the serving instance/storage and data remain available.

### 14.3 Configuration and appropriate comparison category

The inspected hardware/runtime remained **A100 80GB PCIe / Standard_NC24ads_A100_v4**, **vLLM 0.34.0**, **PyTorch 2.14.0+cu130**, **RunAI core/Azure 0.17.1**, and **LMCache 0.5.9+kaito.2**. LMCache handles inference KV cache; these model-weight reads use RunAI + DACS.

CacheServer retained **24 CPU limit / 24 workers / 2 GiB memory / 100 GiB capacity**, with **250m CPU / 100Mi memory requests** and `CACHESERVER_USE_ZEROCOPY=0`. Effective client chunks were **8 MiB**, with internal DACS `maxChunkConcurrency=84`. CPU limit is not a reservation. The material observed changes were **cache placement, server identity and initial cache state**, not a tuning change performed by this inspection.

The Racer report was fetched again at analysis-time master **`3c671ae64a4f3c3777990b571f8c262f90d70c82`**; its contents were unchanged from the prior analysis. All rates below use the same logical file-byte denominator.

| Observation | Streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| **DACS p8ldp: same-node Blob-dominant cold fill** | **43.05 s** | **1.32 GiB/s** | **49.60 s** |
| DACS fbzgx: cross-node Blob-dominant cold fill | 43.49 s | 1.31 GiB/s | 49.84 s |
| DACS f9jbs: peer warm-cache reuse | 27.91 s | 2.04 GiB/s | 34.30 s |
| DACS 886pj: same-node warm NVMe-backed cache, 24/24 | 20.47 s | 2.78 GiB/s | 26.86 s |
| [Racer section 34: Blob-origin-fill dominant](https://github.com/andyzhangx/demo/blob/3c671ae64a4f3c3777990b571f8c262f90d70c82/llm/distributed-cache/racer-test-result.md#L2843-L2974) | 40.70 s | 1.40 GiB/s | 47.81 s |
| [Racer section 29: peer-dominant warm cache](https://github.com/andyzhangx/demo/blob/3c671ae64a4f3c3777990b571f8c262f90d70c82/llm/distributed-cache/racer-test-result.md#L2410-L2521) | 26.79 s | 2.12 GiB/s | 33.03 s |
| [Racer section 31: same-node raw NVMe + memory warm cache](https://github.com/andyzhangx/demo/blob/3c671ae64a4f3c3777990b571f8c262f90d70c82/llm/distributed-cache/racer-test-result.md#L2578-L2664) | 18.78 s | 3.03 GiB/s | 25.08 s |

- **Closest Racer category — origin fill:** p8ldp streaming was **2.35 s longer / 5.77% more time / 5.46% lower throughput**; complete loading was **1.79 s longer**. Racer section 34 includes cache fill and is **not pure Blob-direct loading**.
- **Versus DACS fbzgx cold fill:** streaming was **0.44 s shorter / 1.01% less time**; performance is close, but placement differs, so this does not isolate the cost of cross-node cache writes.
- **Versus f9jbs peer warm cache:** streaming was **15.14 s longer / 54.25% more time / 35.17% lower throughput**. The observed path changed from warm reuse to Blob reads plus cold-cache writes. This is **not a same-condition peer regression**.

Racer uses a different raw-device/provider implementation from DACS's ext4-backed CacheServer; chunk/concurrency and software settings are not all identical. These are non-controlled single startups, not proof of an intrinsic product advantage or a reproducible gap.

### 14.4 Verification scope and bottleneck limits

Before/after checks verified unchanged model/cache Pod UIDs, specifications, container IDs, image IDs and running states during this inspection; main, LMCache sidecar and cache containers were Ready with zero restarts. This does not imply the cache was the same instance as in prior sections.

At inspection, CacheServer's cumulative device counters showed **371,802,112 read bytes / 61,068,111,872 written bytes**, consistent with a write-dominant fill, but these are not strictly load-aligned physical I/O measurements. Do not divide them by the streaming timer and call the result NVMe bandwidth. There were **0 cumulative CPU-throttling events and 0 OOM kills**, but `memory.events max=581053`, so memory-limit pressure/reclaim cannot be excluded. Without synchronous disk/NIC/CPU/memory profiling, the remaining performance gap and physical-disk/page-cache contribution cannot be isolated. **1.32 GiB/s is logical model throughput, not raw hardware bandwidth.**

This investigation/publication did **not** change cluster configuration, restart Pods, clear/prewarm cache, download weight payload, or initiate inference/benchmarks. Only read-only logs, runtime/mount inspection, metrics and shard HEAD metadata were collected. Credentials and raw private evidence are not published.


## 15. Same-node warm cache: p8ldp replacement startup (2026-12-13)

**The replacement `qwen3-coder-30b-a3b-instruct-p8ldp-0` streamed the weights in 23.54 seconds at 2.42 GiB/s, with complete model loading in 30.02 seconds.** Unlike its earlier cold startup, this load used **same-node NVMe-backed warm cache**, with all recorded weight reads hitting DACS and no Blob payload fallback. This was a new model Pod instance, not another inspection of the old startup. The existing load was inspected read-only; final identity/state verification completed at **09:58:31 UTC** on December 13.

### 15.1 Distinct startup and timing

| Identity | Earlier cold startup | New warm startup |
|---|---|---|
| Model Pod UID | `f378b443-19ba-44cc-a26b-0c2e740d289f` | **`887ea850-a881-42ee-9d9e-dfd9ac93e7c1`** |
| Pod creation | 09:04:15 UTC | **09:49:26 UTC** |
| Main-container start | 09:05:51 UTC | **09:49:37 UTC** |
| CacheServer UID | `03bd0c6c-4a0c-4461-8aab-71697cb28b57` | **Same instance and container**, started at 09:04:09 UTC |

The 09:36 request only rechecked the old cold startup and observed no new cache traffic; it is not an independent benchmark result. The new Pod UID and new loading logs distinguish this warm startup. Both model and cache remained Ready with zero container restarts during the new inspection; a replacement Pod can have zero restarts despite the earlier Pod having been replaced.

| Metric | Warm-start result |
|---|---:|
| Streaming completed | **09:50:47.009 UTC** |
| Complete model loading finished | **09:50:48.739 UTC** |
| Ready | **09:53:30 UTC** |
| RunAI weight streaming | **23.54 s** |
| Logical streaming throughput | **2.416002 GiB/s** |
| Complete model loading | **30.024384 s** |
| Effective rate over complete model loading | **1.894216 GiB/s** |
| Engine initialization: profile / KV cache / warmup | **88.07 s**, including **35.66 s** compilation |
| Existing startup's automatic benchmark | **71.0 s** total; benchmark window **65.5 s** |
| Main-container start → Ready | **233 s** |
| Pod creation → Ready | **244 s** |

The denominator is **61,066,575,656 bytes = 56.872680463 GiB**, rechecked using 16 safetensors-shard HEAD responses and matched by final client requested/serviced counters. `56.93 GiB memory` is model memory usage, not file size. Streaming is already included in complete model loading, and compilation in engine initialization; do not double-count nested timers or interpret the entire Ready interval as download time.

```text
09:50:47.009Z [RunAI Streamer]
  Overall time to stream 56.9 GiB of all files to cpu: 23.54s, 2.4 GiB/s

Final EngineCore pid=203 counters:
  ReadChunk: ChunkSize=8388608 Total=7538
    PrefetchCache=0 RemoteCache=7538 RemoteClient=0
    ZeroCopy=7032 SubChunk=361
  ReadFile requested: TotalReads=7538 TotalBytes=61066575656
  ReadFile serviced:  TotalReads=7538 TotalBytes=61066575656

09:50:48.739Z
  Model loading took 56.93 GiB memory and 30.024384 seconds
```

All **7,538** recorded weight reads hit cache; **0** used the Blob-backed RemoteClient. `ZeroCopy` and `SubChunk` overlap the source classification and are not extra sources or RDMA evidence. This does not exclude Blob HEAD or configuration/tokenizer/metadata access.

### 15.2 Same-node NVMe backing and retained warm data

The replacement model and retained CacheServer both ran on **`aks-ws9798b5d89-80142122-vmss000000`**. Discovery configuration and discovery/cache-service EndpointSlices identified the sole Ready cache on this node. EngineCore had `libStorageDirect.so` loaded. The actual server mount remained:

```text
model → same-node cache RPC → CacheServer → retained NVMe-backed cache

/var/lib/ssd/cacheserver → /dev/nvme0n1[/ssd0] → ext4
Device model: Microsoft NVMe Direct Disk
Payload files: 7,284
Payload bytes: 61,066,575,656
```

The cache originally came from the **09:06–09:07 Blob cold fill** in section 14. At **09:49:09 and 09:50:09**, before new streaming began around **09:50:23.469**, server logs already showed the full **61,066,575,656 bytes**. File modification times were unchanged at **09:06:38.345–09:07:21.099**, rather than moving into the new load window. This establishes pre-existing warmth, not merely a full directory observed after loading.

Counter differences between the prior 09:36-request inspection and this inspection of the **same CacheServer container** were:

| Metric | Difference |
|---|---:|
| Cache download requests | **+7,554** |
| Download request-size sum | **+61,168,739,416 bytes** |
| Cache upload requests | **0** |
| Cache upload bytes | **0** |
| Cgroup backing-device read bytes | **+61,182,373,888** |
| Cgroup backing-device written bytes | **+6,012,928** |

The client recorded **7,554** cache download hits, including calls beyond the **7,538** weight-read source count. No new uploads, unchanged file times, and complete hit counters corroborate reuse. The backing-device read increase supports actual NVMe read activity, not just the presence of an NVMe mount.

However, these deltas cover a **wide observation window**, not an exact 23.54-second per-load trace; they may include read-ahead or other I/O. Request sizes are not physical NIC traffic. Do not divide the device-byte delta by streaming time and label it measured NVMe bandwidth, or infer that every logical byte bypassed OS page cache. The exact disk/page-cache split is unknown. **Same-node NVMe warm reuse is the source category here, not cross-node peer or Blob payload download.**

### 15.3 Runtime and comparison with Racer / prior DACS observations

The runtime remained **A100 80GB PCIe / Standard_NC24ads_A100_v4**, **vLLM 0.34.0**, **PyTorch 2.14.0+cu130**, **RunAI core/Azure 0.17.1**, and **LMCache 0.5.9+kaito.2**. LMCache's inference KV cache is distinct from these RunAI/DACS weight reads.

CacheServer retained **24 CPU limit / 24 workers / 2 GiB memory / 100 GiB capacity**, with **250m CPU / 100Mi memory requests** and `CACHESERVER_USE_ZEROCOPY=0`. Effective DACS client chunks were **8 MiB**, with internal `maxChunkConcurrency=84`. CPU limit is not a reservation. This inspection made no tuning changes.

The Racer report was fetched at analysis-time master **`fe2ad0968a29b1bd441032b28911980cedfcf3af`**; its contents were unchanged from the prior analysis. All rates below use the same logical file-byte denominator.

| Observation | Streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| **DACS replacement p8ldp: same-node warm cache** | **23.54 s** | **2.42 GiB/s** | **30.02 s** |
| DACS old p8ldp: same-node Blob cold fill | 43.05 s | 1.32 GiB/s | 49.60 s |
| DACS 886pj: same-node warm cache, 24/24 | 20.47 s | 2.78 GiB/s | 26.86 s |
| DACS f9jbs: peer warm cache | 27.91 s | 2.04 GiB/s | 34.30 s |
| [Racer section 31: same-node raw NVMe + memory warm cache](https://github.com/andyzhangx/demo/blob/fe2ad0968a29b1bd441032b28911980cedfcf3af/llm/distributed-cache/racer-test-result.md#L2578-L2664) | 18.78 s | 3.03 GiB/s | 25.08 s |
| [Racer section 29: peer-dominant warm cache](https://github.com/andyzhangx/demo/blob/fe2ad0968a29b1bd441032b28911980cedfcf3af/llm/distributed-cache/racer-test-result.md#L2410-L2521) | 26.79 s | 2.12 GiB/s | 33.03 s |
| [Racer section 34: Blob-origin-fill dominant](https://github.com/andyzhangx/demo/blob/fe2ad0968a29b1bd441032b28911980cedfcf3af/llm/distributed-cache/racer-test-result.md#L2843-L2974) | 40.70 s | 1.40 GiB/s | 47.81 s |

- **Versus old p8ldp cold fill:** streaming was **19.51 s shorter / 45.32% less time / 82.88% higher throughput**; complete loading was **19.57 s shorter**. These are distinct model instances and cache states, not contradictory measurements of one startup.
- **Closest Racer category — same-node warm:** streaming was **4.76 s longer / 25.35% more time / 20.22% lower throughput**; complete loading was **4.95 s longer**.
- **Versus DACS 886pj same-node warm:** streaming was **3.07 s longer / 15.00% more time / 13.04% lower throughput**; complete loading was **3.16 s longer**. Different nodes/startup conditions and single observations do not establish a stable regression.

Racer's raw-device/provider implementation differs from DACS's ext4-backed CacheServer; chunk/concurrency and software settings are not identical. Peer and origin-fill rows are contextual references, not same-condition competitors to this local warm startup. These non-controlled observations do not isolate a product advantage or a reproducible gap.

### 15.4 Verification scope and limits

Before/after checks for this inspection verified unchanged new-model/cache Pod UIDs, specifications, container IDs, image IDs and running states, with all relevant containers Ready and zero restarts. A separate comparison verified that the CacheServer instance/specification was retained from the previous inspection while the model Pod UID changed.

At inspection, CacheServer had **0 OOM kills and 0 cumulative CPU-throttling events**, but `memory.events max=581938`; memory-limit pressure/reclaim cannot be excluded. There was no synchronized load-window CPU, disk, NIC or memory profile, so the remaining performance gap cannot be uniquely attributed. **2.42 GiB/s is logical model throughput, not raw NVMe or network bandwidth.**

The existing cold result in section 14 remains unchanged. This analysis/publication did **not** initiate the new Pod or its load, change cluster configuration, restart Pods, clear/prewarm cache, download weight payload, or trigger inference/benchmarks. Only read-only logs, runtime/mount inspection, metrics and shard HEAD metadata were collected. Credentials and raw private evidence are not published.


## 16. Same-node cold fill: clbjk startup (2026-12-13)

**`qwen3-coder-30b-a3b-instruct-clbjk-0` streamed the weights in 43.82 seconds at 1.30 GiB/s, with complete model loading in 50.49 seconds.** This was **Blob-dominant cold fill into a new same-node NVMe-backed CacheServer**, not peer warm-cache reuse or p8ldp's retained same-node warm cache. The existing startup was inspected read-only; final identity/state verification completed at **12:08:28 UTC** on December 13.

### 16.1 Timing and byte denominator

| Metric | Observed value |
|---|---:|
| Model Pod creation | **11:51:06 UTC** |
| Main-container start | **11:52:44 UTC** |
| CacheServer container start / Ready | **11:52:48 UTC** |
| Streaming completed | **11:54:13.911 UTC** |
| Complete model loading finished | **11:54:15.932 UTC** |
| Model Ready | **11:56:58 UTC** |
| RunAI weight streaming | **43.82 s** |
| Logical streaming throughput | **1.297870 GiB/s** |
| Complete model loading | **50.490876 s** |
| Effective rate over complete model loading | **1.126395 GiB/s** |
| Engine initialization: profile / KV cache / warmup | **85.65 s**, including **34.02 s** compilation |
| Existing startup's automatic benchmark | **70.8 s** |
| Main-container start → Ready | **254 s** |
| Model Pod creation → Ready | **352 s** |

The CacheServer Pod object was created at **11:42:00 UTC**, but its container did not start until **11:52:48 UTC**; creation time must not be treated as service availability. The model's weight streaming began around **11:53:30.091 UTC**.

The denominator is **61,066,575,656 bytes = 56.872680463 GiB**, independently checked using 16 safetensors-shard HEAD responses and matched by final client requested/serviced counters. The log's `56.93 GiB memory` is model memory usage, not file size. Streaming is included in complete model loading, and compilation is included in engine initialization; do not double-count nested timers or interpret the full Ready interval as download time.

```text
11:54:13.911Z [RunAI Streamer]
  Overall time to stream 56.9 GiB of all files to cpu: 43.82s, 1.3 GiB/s

Final EngineCore pid=209 counters:
  ReadChunk: ChunkSize=8388608 Total=7538
    PrefetchCache=0 RemoteCache=245 RemoteClient=7293
    ZeroCopy=0 SubChunk=361
  ReadFile requested: TotalReads=7538 TotalBytes=61066575656
  ReadFile serviced:  TotalReads=7538 TotalBytes=61066575656

11:54:15.932Z
  Model loading took 56.93 GiB memory and 50.490876 seconds
```

Of the **7,538** final read requests, **7,293 used the Blob-backed RemoteClient (96.75%)** and **245 used RemoteCache (3.25%)**. These are **request-count shares, not byte shares**. `SubChunk` overlaps the source classification. The small hit count is consistent with reuse of chunks filled during loading, but no per-chunk trace was captured to prove each hit's cause. It does not establish pre-existing warmth.

### 16.2 New server/node and empty-to-full NVMe evidence

| Role | Verified node | Pod UID |
|---|---|---|
| clbjk model | `aks-wsfd88cba19-40753786-vmss000000` | `f4a1215b-d078-4f7f-ad2a-e6076ef36bcc` |
| New `cache-sample-0` | `aks-wsfd88cba19-40753786-vmss000000` | `47427340-f1e8-4d52-8811-bb5a197b3be6` |

The previous p8ldp cache was UID `03bd0c6c-4a0c-4461-8aab-71697cb28b57` on `aks-ws9798b5d89-80142122-vmss000000`. **Both cache instance and node changed.** The same service name does not preserve another node's hostPath data or establish peer reuse.

Discovery configuration and discovery/cache-service EndpointSlices identified the sole Ready cache on the same node as clbjk. EngineCore had `libStorageDirect.so` loaded. Actual server mount/device inspection verified:

```text
/var/lib/ssd/cacheserver → /dev/nvme0n1[/ssd0] → ext4
Device model: Microsoft NVMe Direct Disk
Payload files: 7,284
Payload bytes: 61,066,575,656
```

The NVMe device was principally the **cache-fill destination** for this startup, not a pre-populated weight source:

| UTC time | Server evidence |
|---|---|
| **11:52:48** | No snapshot found; explicit `will start with empty cache` |
| **11:53:48** | **25,212,502,152 bytes** cached during streaming |
| **11:54:48** | **61,066,575,656 bytes**, complete-model-sized cache |
| **11:57:48** | Snapshot saved with **7,300 entries** |

Payload-file modification times span **11:53:30.599–11:54:13.956 UTC**, matching the loading interval. The new server's cumulative metrics reported:

| Metric | Value |
|---|---:|
| Cache uploads | **7,300 requests / 61,066,575,656 bytes** |
| Cache downloads | **245 requests / 1,351,189,024 request-size bytes** |

The empty-cache startup, uploads equal to the model size, file times and client source counts corroborate this path:

```text
Blob → model's RunAI + DACS client
           ├── consume weight payload
           └── populate same-node CacheServer → NVMe-backed cache
                       └── a small number of cache-hit reads
```

Server request-size sums are not physical NIC traffic or exact Blob byte shares. A saved snapshot is not a crash-recovery/durability test. A populated cache after loading does not turn this historical startup into a warm-cache result. Future warm reuse depends on continuing to reach the retained data/instance/storage; it has not been benchmarked for clbjk here.

### 16.3 Runtime and comparison with Racer / previous DACS results

The runtime remained **A100 80GB PCIe / Standard_NC24ads_A100_v4**, **vLLM 0.34.0**, **PyTorch 2.14.0+cu130**, **RunAI core/Azure 0.17.1**, and **LMCache 0.5.9+kaito.2**. LMCache handles inference KV cache, distinct from these RunAI/DACS model-weight reads.

CacheServer retained **24 CPU limit / 24 workers / 2 GiB memory / 100 GiB capacity**, with **250m CPU / 100Mi memory requests** and `CACHESERVER_USE_ZEROCOPY=0`. Effective client chunks were **8 MiB**, with internal DACS `maxChunkConcurrency=84`. CPU limit is not a reservation. This inspection changed no settings; the material observed differences from p8ldp warm loading were the new cache/node and empty initial state.

The Racer report was fetched at analysis-time master **`8ee11f99f9375b122d91d10e7d8d091563182eed`**; its contents were unchanged from the prior analysis. All rates below use the same logical file-byte denominator.

| Observation | Streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| **DACS clbjk: same-node Blob-dominant cold fill** | **43.82 s** | **1.30 GiB/s** | **50.49 s** |
| DACS old p8ldp: same-node Blob-dominant cold fill | 43.05 s | 1.32 GiB/s | 49.60 s |
| DACS fbzgx: cross-node Blob-dominant cold fill | 43.49 s | 1.31 GiB/s | 49.84 s |
| DACS replacement p8ldp: same-node warm cache | 23.54 s | 2.42 GiB/s | 30.02 s |
| [Racer section 34: Blob-origin-fill dominant](https://github.com/andyzhangx/demo/blob/8ee11f99f9375b122d91d10e7d8d091563182eed/llm/distributed-cache/racer-test-result.md#L2843-L2974) | 40.70 s | 1.40 GiB/s | 47.81 s |
| [Racer section 31: same-node raw NVMe + memory warm cache](https://github.com/andyzhangx/demo/blob/8ee11f99f9375b122d91d10e7d8d091563182eed/llm/distributed-cache/racer-test-result.md#L2578-L2664) | 18.78 s | 3.03 GiB/s | 25.08 s |
| [Racer section 29: peer-dominant warm cache](https://github.com/andyzhangx/demo/blob/8ee11f99f9375b122d91d10e7d8d091563182eed/llm/distributed-cache/racer-test-result.md#L2410-L2521) | 26.79 s | 2.12 GiB/s | 33.03 s |

- **Closest Racer category — origin fill:** streaming was **3.12 s longer / 7.67% more time / 7.12% lower throughput**; complete loading was **2.69 s longer**. Racer section 34 includes cache fill and is **not a pure Blob-direct baseline**.
- **Versus DACS old p8ldp cold fill:** streaming was **0.77 s longer / 1.79% more time**.
- **Versus DACS fbzgx cold fill:** streaming was **0.33 s longer / 0.76% more time**. These three cold-fill observations are all approximately **43–44 seconds**, but are not controlled repetitions and differ in topology/node conditions.
- **Versus replacement p8ldp warm reuse:** streaming was **20.28 s longer / 86.15% more time**. This is a cold-versus-warm path change, not a same-condition cache performance regression.

Racer's raw-device/provider implementation differs from DACS's ext4-backed CacheServer; chunk/concurrency and software settings are not identical. Single non-controlled observations do not isolate a product advantage, a network penalty or a reproducible performance gap.

### 16.4 Verification scope and limits

Before/after checks verified unchanged model/cache Pod UIDs, specifications, container IDs, image IDs and running states during this inspection; all relevant containers were Ready with zero restarts. A separate comparison verified that this CacheServer was not the previous p8ldp instance/node.

At inspection, CacheServer's cumulative backing-device counters were **356,163,584 read bytes / 60,038,475,776 written bytes**. They are write-dominant, but neither a strict per-load I/O trace nor proof of exactly how many logical bytes had been durably flushed. There were **0 cumulative CPU-throttling events and 0 OOM kills**, but `memory.events max=557920`; memory-limit pressure/reclaim cannot be excluded. Without synchronous CPU/disk/NIC/memory profiling, the remaining performance gap and physical-disk/page-cache contribution cannot be isolated. **1.30 GiB/s is logical model throughput, not raw NVMe or network bandwidth.**

This investigation/publication did **not** modify the cluster, restart Pods, clear/prewarm cache, download weight payload, or initiate inference/benchmarks. Only read-only logs, runtime/mount inspection, metrics and shard HEAD metadata were collected. Credentials and raw private evidence are not published; prior cold/warm results remain separate and unchanged.


## 17. Same-node warm cache: clbjk replacement startup (2026-12-13)

**The replacement `qwen3-coder-30b-a3b-instruct-clbjk-0` streamed the weights in 26.58 seconds at 2.14 GiB/s, with complete model loading in 33.30 seconds.** This was a new model Pod reusing the **retained same-node NVMe-backed warm cache**, not another observation of the old cold startup, cross-node peer access or Blob payload download. Final read-only identity/state verification completed at **13:34:37 UTC** on December 13.

### 17.1 New model instance and loading time

| Identity | Earlier cold startup | New warm startup |
|---|---|---|
| Model Pod UID | `f4a1215b-d078-4f7f-ad2a-e6076ef36bcc` | **`1c46a46f-9bb8-4e1e-8efe-8d9b02076f1d`** |
| Model Pod creation | 11:51:06 UTC | **13:17:36 UTC** |
| Main-container start | 11:52:44 UTC | **13:17:48 UTC** |
| CacheServer UID | `47427340-f1e8-4d52-8811-bb5a197b3be6` | **Same instance/container**, running since 11:52:48 UTC |

Both new-model and cache containers were Ready with zero restarts during the inspection. Zero restarts on the replacement model does not mean the model Pod is the same as before; its UID changed.

| Metric | Warm-start result |
|---|---:|
| Streaming completed | **13:19:00.907 UTC** |
| Complete model loading finished | **13:19:02.601 UTC** |
| Ready | **13:21:49 UTC** |
| RunAI weight streaming | **26.58 s** |
| Logical streaming throughput | **2.139679 GiB/s** |
| Complete model loading | **33.301413 s** |
| Effective rate over complete model loading | **1.707816 GiB/s** |
| Engine initialization: profile / KV cache / warmup | **87.05 s**, including **34.79 s** compilation |
| Existing startup's automatic benchmark | **70.9 s** |
| Main-container start → Ready | **241 s** |
| Model Pod creation → Ready | **253 s** |

The denominator is **61,066,575,656 bytes = 56.872680463 GiB**, rechecked using 16 safetensors-shard HEAD responses and matched by final client requested/serviced counters. `56.93 GiB memory` is model memory usage, not file size. Streaming is already included in complete model loading, and compilation in engine initialization; the Ready interval also includes other startup work and the pre-existing benchmark.

```text
13:19:00.907Z [RunAI Streamer]
  Overall time to stream 56.9 GiB of all files to cpu: 26.58s, 2.1 GiB/s

Final EngineCore pid=203 counters:
  ReadChunk: ChunkSize=8388608 Total=7538
    PrefetchCache=0 RemoteCache=7538 RemoteClient=0
    ZeroCopy=7032 SubChunk=361
  ReadFile requested: TotalReads=7538 TotalBytes=61066575656
  ReadFile serviced:  TotalReads=7538 TotalBytes=61066575656

13:19:02.601Z
  Model loading took 56.93 GiB memory and 33.301413 seconds
```

All **7,538** recorded weight reads hit cache; **0** used the Blob-backed RemoteClient. `ZeroCopy` and `SubChunk` overlap the source classification and are not extra sources or RDMA evidence. Blob HEAD or configuration/tokenizer/metadata access is not excluded by these payload counters.

### 17.2 Same-node NVMe backing and pre-existing warmth

The replacement model and retained CacheServer both ran on **`aks-wsfd88cba19-40753786-vmss000000`**. Discovery configuration and discovery/cache-service EndpointSlices identified the sole Ready cache on this node. EngineCore had `libStorageDirect.so` loaded. Actual server mount/device inspection verified:

```text
model → same-node cache RPC → retained CacheServer → NVMe-backed cache

/var/lib/ssd/cacheserver → /dev/nvme0n1[/ssd0] → ext4
Device model: Microsoft NVMe Direct Disk
Payload files: 7,284
Payload bytes: 61,066,575,656
```

This cache was populated by the **11:53–11:54 Blob cold fill** in section 16. At **13:16:48 and 13:17:48**, before new streaming began around **13:18:34.327**, cache logs already showed the complete **61,066,575,656 bytes**. Payload-file modification times remained **11:53:30.599–11:54:13.956**, not the new loading interval. The server Pod UID, container ID and specification were unchanged from the prior inspection.

Counter differences across the two inspections of that same CacheServer were:

| Metric | Difference |
|---|---:|
| Cache download requests | **+7,554** |
| Download request-size sum | **+61,168,739,416 bytes** |
| Cache upload requests | **0** |
| Cache upload bytes | **0** |
| Cgroup backing-device read bytes | **+58,256,896,000** |
| Cgroup backing-device written bytes | **+25,554,944** |

The current server download count was **7,799 = 245 prior + 7,554 new**, consistent with this client's **7,554** cache download hits. These include calls beyond the **7,538** weight-read source count. No new uploads, unchanged file times and complete hit counters corroborate reuse; device-read growth supports actual NVMe read activity.

These are **wide-window deltas**, not a trace isolated to the 26.58-second loading interval. Request-size sums are not physical NIC traffic; device reads can include read-ahead or unrelated activity. They do not establish that every logical byte required physical NVMe I/O or reveal an exact OS page-cache fraction. Do not divide the device-byte delta by the streaming timer and report measured disk bandwidth. The source category remains **same-node NVMe-backed warm cache**, even though the time happens to be close to a Racer peer observation.

### 17.3 Runtime and comparison with prior DACS / Racer observations

The runtime remained **A100 80GB PCIe / Standard_NC24ads_A100_v4**, **vLLM 0.34.0**, **PyTorch 2.14.0+cu130**, **RunAI core/Azure 0.17.1**, and **LMCache 0.5.9+kaito.2**. LMCache handles inference KV cache, distinct from these RunAI/DACS model-weight reads.

CacheServer retained **24 CPU limit / 24 workers / 2 GiB memory / 100 GiB capacity**, with **250m CPU / 100Mi memory requests** and `CACHESERVER_USE_ZEROCOPY=0`. Effective client chunks were **8 MiB**, with internal DACS `maxChunkConcurrency=84`. CPU limit is not a reservation. This inspection made no tuning changes.

The Racer report was fetched at analysis-time master **`cea8d38ad29fe893b13c5e85b12a710a9cbf7314`**; its contents were unchanged from the previous analysis. All rates below use the same logical file-byte denominator.

| Observation | Streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| **DACS replacement clbjk: same-node warm cache** | **26.58 s** | **2.14 GiB/s** | **33.30 s** |
| DACS old clbjk: same-node Blob cold fill | 43.82 s | 1.30 GiB/s | 50.49 s |
| DACS replacement p8ldp: same-node warm cache | 23.54 s | 2.42 GiB/s | 30.02 s |
| DACS 886pj: same-node warm cache, 24/24 | 20.47 s | 2.78 GiB/s | 26.86 s |
| [Racer section 31: same-node raw NVMe + memory warm cache](https://github.com/andyzhangx/demo/blob/cea8d38ad29fe893b13c5e85b12a710a9cbf7314/llm/distributed-cache/racer-test-result.md#L2578-L2664) | 18.78 s | 3.03 GiB/s | 25.08 s |
| [Racer section 29: peer-dominant warm cache](https://github.com/andyzhangx/demo/blob/cea8d38ad29fe893b13c5e85b12a710a9cbf7314/llm/distributed-cache/racer-test-result.md#L2410-L2521) | 26.79 s | 2.12 GiB/s | 33.03 s |
| [Racer section 34: Blob-origin-fill dominant](https://github.com/andyzhangx/demo/blob/cea8d38ad29fe893b13c5e85b12a710a9cbf7314/llm/distributed-cache/racer-test-result.md#L2843-L2974) | 40.70 s | 1.40 GiB/s | 47.81 s |

- **Versus old clbjk cold fill:** streaming was **17.24 s shorter / 39.34% less time / 64.86% higher throughput**; complete loading was **17.19 s shorter**. These are distinct model instances/cache states, not contradictory timings of one startup.
- **Closest Racer category — same-node warm:** streaming was **7.80 s longer / 41.53% more time / 29.35% lower throughput**; complete loading was **8.22 s longer**.
- **Versus DACS replacement p8ldp warm:** streaming was **3.04 s longer / 12.91% more time / 11.44% lower throughput**; complete loading was **3.28 s longer**.
- **Versus DACS 886pj warm, 24/24:** streaming was **6.11 s longer / 29.85% more time / 22.99% lower throughput**. Different nodes/startup conditions and single observations do not establish a stable regression.

Racer uses a different raw-device/provider implementation from DACS's ext4-backed CacheServer; chunk/concurrency and software settings are not all identical. Peer and origin-fill rows are contextual references, not same-condition comparisons to this local warm startup. These non-controlled observations do not isolate an intrinsic product difference or uniquely explain the gap.

### 17.4 Verification scope and limits

Before/after checks verified unchanged new-model/cache Pod UIDs, specifications, container IDs, image IDs and running states during this inspection; all relevant containers were Ready with zero restarts. A separate historical comparison verified that the CacheServer was retained while the model Pod was replaced.

At inspection, CacheServer had **0 cumulative CPU-throttling events and 0 OOM kills**, but `memory.events max=558584`; memory-limit pressure/reclaim cannot be excluded. There was no synchronized load-window disk/NIC/CPU/memory profile, so the slower result than prior same-node warm observations cannot be assigned to a specific bottleneck. **2.14 GiB/s is logical model throughput, not raw NVMe or network bandwidth.**

The historical cold result in section 16 remains unchanged. This analysis/publication did **not** initiate the replacement Pod or its load, modify cluster configuration, restart Pods, clear/prewarm cache, download weight payload, or trigger inference/benchmarks. Only read-only logs, runtime/mount inspection, metrics and shard HEAD metadata were collected. Credentials and raw private evidence are not published.


## 18. Cross-node warm cache: 2fvr9 startup (2026-12-13)

**`qwen3-coder-30b-a3b-instruct-2fvr9-0` streamed the weights in 27.76 seconds at 2.05 GiB/s, with complete model loading in 33.99 seconds.** All recorded weight reads came from a **peer NVMe-backed warm CacheServer on another node**, not model-node-local NVMe or Blob payload fallback. The server is the retained clbjk instance, but the model now runs elsewhere. Final read-only identity/state verification completed at **13:57:26 UTC** on December 13.

### 18.1 Timing and byte denominator

| Metric | Observed value |
|---|---:|
| Model Pod creation | **13:46:53 UTC** |
| Main-container start | **13:48:30 UTC** |
| Streaming completed | **13:49:43.303 UTC** |
| Complete model loading finished | **13:49:44.912 UTC** |
| Ready | **13:52:24 UTC** |
| RunAI weight streaming | **27.76 s** |
| Logical streaming throughput | **2.048728 GiB/s** |
| Complete model loading | **33.986615 s** |
| Effective rate over complete model loading | **1.673385 GiB/s** |
| Engine initialization: profile / KV cache / warmup | **79.50 s**, including **31.85 s** compilation |
| Existing startup's automatic benchmark | **70.0 s** |
| Main-container start → Ready | **234 s** |
| Model Pod creation → Ready | **331 s** |

The denominator is **61,066,575,656 bytes = 56.872680463 GiB**, rechecked using 16 safetensors-shard HEAD responses and matched by final client requested/serviced counters. The log's `56.93 GiB memory` is model memory usage, not file size. Streaming is already included in complete model loading, and compilation in engine initialization; the Ready interval also includes other startup work and the pre-existing benchmark.

```text
13:49:43.303Z [RunAI Streamer]
  Overall time to stream 56.9 GiB of all files to cpu: 27.76s, 2.0 GiB/s

Final EngineCore pid=209 counters:
  ReadChunk: ChunkSize=8388608 Total=7538
    PrefetchCache=0 RemoteCache=7538 RemoteClient=0
    ZeroCopy=7032 SubChunk=361
  ReadFile requested: TotalReads=7538 TotalBytes=61066575656
  ReadFile serviced:  TotalReads=7538 TotalBytes=61066575656

13:49:44.912Z
  Model loading took 56.93 GiB memory and 33.986615 seconds
```

All **7,538** recorded weight reads hit cache; **0** used the Blob-backed RemoteClient. `ZeroCopy` and `SubChunk` overlap the source classification and are not additional sources or proof of RDMA. This does not exclude Blob HEAD or configuration/tokenizer/metadata access.

### 18.2 Peer topology and retained NVMe warmth

| Role | Verified node | Pod UID |
|---|---|---|
| 2fvr9 model | `aks-ws790992500-40381391-vmss000000` | `4ffbf572-4c9a-40b8-beeb-289f315b6e48` |
| Retained `cache-sample-0` | `aks-wsfd88cba19-40753786-vmss000000` | `47427340-f1e8-4d52-8811-bb5a197b3be6` |

Discovery configuration and discovery/cache-service EndpointSlices identified the sole Ready cache on the **other node**. The cache Pod UID, container ID and specification matched the previous clbjk warm inspection; it had continued running since **11:52:48 UTC**. EngineCore **pid 209** was explicitly checked and had `libStorageDirect.so` mapped.

Actual server mount/device inspection verified:

```text
2fvr9 model on ws790992500
    ← cross-node cache RPC ← retained CacheServer on wsfd88cba19
                               ← warm NVMe-backed cache

/var/lib/ssd/cacheserver → /dev/nvme0n1[/ssd0] → ext4
Device model: Microsoft NVMe Direct Disk
Payload files: 7,284
Payload bytes: 61,066,575,656
```

The cache originally came from clbjk's **11:53–11:54 cold fill** in section 16 and was reused locally in section 17. At **13:47:48 and 13:48:48**, before 2fvr9 streaming began around **13:49:15.543**, server logs already showed **61,066,575,656 bytes**. File modification times were still **11:53:30.599–11:54:13.956**, not the new loading interval. Thus peer describes where the server runs; NVMe describes its storage backing. These are complementary, not mutually exclusive, source descriptions.

Counter differences between the prior clbjk warm inspection and this inspection of the same cache container were:

| Metric | Difference |
|---|---:|
| Cache download requests | **+7,554** |
| Download request-size sum | **+61,168,739,416 bytes** |
| Cache upload requests | **0** |
| Cache upload bytes | **0** |
| Cgroup backing-device read bytes | **+58,735,132,672** |
| Cgroup backing-device written bytes | **+6,012,928** |

The server download count reached **15,353 = 7,799 prior + 7,554 new**. These RPC counts include calls beyond the **7,538** weight-read source count. Pre-existing complete data, all-cache source counters, unchanged file times and no uploads corroborate warm reuse; device-read growth supports actual NVMe read activity.

However, the counters cover a **wide shared-server observation window**, not a trace aligned exactly to 27.76 seconds. Request sizes are not physical NIC traffic; device reads may include read-ahead or other I/O. They do not show that every logical byte was physically read from NVMe or reveal the exact OS page-cache share. Do not divide cumulative device bytes by streaming time and report measured disk bandwidth.

### 18.3 Runtime and comparison with Racer / previous DACS observations

The runtime remained **A100 80GB PCIe / Standard_NC24ads_A100_v4**, **vLLM 0.34.0**, **PyTorch 2.14.0+cu130**, **RunAI core/Azure 0.17.1**, and **LMCache 0.5.9+kaito.2**. LMCache's inference KV cache is distinct from these RunAI/DACS weight reads.

CacheServer retained **24 CPU limit / 24 workers / 2 GiB memory / 100 GiB capacity**, with **250m CPU / 100Mi memory requests** and `CACHESERVER_USE_ZEROCOPY=0`. Effective DACS client chunks were **8 MiB**, with internal `maxChunkConcurrency=84`; this is not an explicitly configured native RunAI concurrency value. CPU limit is not a reservation. This inspection made no tuning changes.

The Racer report was fetched at analysis-time master **`fa677b176fcdb8065e763fa0c4aa691dfc05f81a`**; its contents were unchanged from the previous analysis. All rates below use the same logical file-byte denominator.

| Observation | Streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| **DACS 2fvr9: peer warm cache** | **27.76 s** | **2.05 GiB/s** | **33.99 s** |
| DACS replacement clbjk: same-node warm cache | 26.58 s | 2.14 GiB/s | 33.30 s |
| DACS f9jbs: peer warm cache | 27.91 s | 2.04 GiB/s | 34.30 s |
| DACS xxskz: peer warm cache | 28.53 s | 1.99 GiB/s | 34.93 s |
| DACS bfbvx: peer warm cache | 25.73 s | 2.21 GiB/s | 32.11 s |
| [Racer section 29: peer-dominant warm cache](https://github.com/andyzhangx/demo/blob/fa677b176fcdb8065e763fa0c4aa691dfc05f81a/llm/distributed-cache/racer-test-result.md#L2410-L2521) | 26.79 s | 2.12 GiB/s | 33.03 s |
| [Racer section 31: same-node raw NVMe + memory warm cache](https://github.com/andyzhangx/demo/blob/fa677b176fcdb8065e763fa0c4aa691dfc05f81a/llm/distributed-cache/racer-test-result.md#L2578-L2664) | 18.78 s | 3.03 GiB/s | 25.08 s |
| [Racer section 34: Blob-origin-fill dominant](https://github.com/andyzhangx/demo/blob/fa677b176fcdb8065e763fa0c4aa691dfc05f81a/llm/distributed-cache/racer-test-result.md#L2843-L2974) | 40.70 s | 1.40 GiB/s | 47.81 s |

- **Closest Racer category — peer:** streaming was **0.97 s longer / 3.62% more time / 3.49% lower throughput**; complete loading was **0.96 s longer**.
- **Versus clbjk's same-node warm load against this same cache:** streaming was **1.18 s longer / 4.44% more time / 4.25% lower throughput**; complete loading was **0.69 s longer**. Different model nodes and observation times mean this does not isolate network overhead.
- **Versus previous DACS peer loads:** streaming was **0.15 s shorter** than f9jbs, **0.77 s shorter** than xxskz and **2.03 s longer** than bfbvx. The four peer observations span **25.73–28.53 s / 1.99–2.21 GiB/s**, not a confidence interval or controlled repetition series.

Racer's raw-device/provider implementation differs from DACS's ext4-backed CacheServer; chunk/concurrency and software settings are not all identical. Same-node and origin-fill rows are contextual references, not the closest source-category comparisons to this peer warm load. These non-controlled observations do not isolate an intrinsic product advantage or a reproducible gap.

### 18.4 Verification scope and limits

Before/after checks verified unchanged model/cache Pod UIDs, specifications, container IDs, image IDs and running states during this inspection; all relevant containers were Ready with zero restarts. A historical comparison also verified that the cache instance/specification was retained from clbjk.

At inspection, CacheServer had **0 cumulative CPU-throttling events and 0 OOM kills**, but `memory.events max=559203`; memory-limit pressure/reclaim cannot be excluded. Without synchronous load-window CPU/disk/NIC/memory profiling, the remaining performance gap cannot be uniquely attributed. **2.05 GiB/s is logical model throughput, not raw NVMe or network bandwidth.**

This analysis/publication did **not** modify the cluster, restart Pods, clear/prewarm cache, download weight payload, or initiate inference/benchmarks. Only read-only logs, runtime/mount inspection, metrics and shard HEAD metadata were collected. Credentials and raw private evidence are not published; prior cold/warm observations remain separate and unchanged.


## 19. Same-node warm cache: clbjk 14:11 replacement startup (2026-12-13)

**The new `qwen3-coder-30b-a3b-instruct-clbjk-0` streamed all weights in 25.11 seconds at 2.26 GiB/s, with complete model loading in 31.60 seconds.** The source was the **retained same-node NVMe-backed warm CacheServer**, not a cross-node peer or Blob weight-payload fallback. This is a new startup, not another inspection of section 17's 26.58-second load. Final read-only identity/state verification completed at **14:31:01 UTC**.

### 19.1 Identity, timing and byte denominator

| Metric | Observation |
|---|---|
| Model Pod UID | `7366fc1a-8982-4b73-ae45-a184c0a6b7e9` |
| Model Pod creation / main-container start | **14:11:06 / 14:11:17 UTC** |
| Streaming complete / complete model loading finished | **14:12:28.547 / 14:12:30.252 UTC** |
| Pod Ready | **14:15:09 UTC** |
| RunAI weight streaming | **25.11 s** |
| Logical streaming throughput | **2.264941476 GiB/s** |
| Complete model loading / effective rate | **31.599615 s / 1.799790297 GiB/s** |
| Engine initialization | **86.37 s**, including **34.53 s** compilation |
| Existing startup benchmark | **65.4 s** measurement window / **70.7 s** phase |
| Main-container start → Ready / Pod creation → Ready | **232 / 243 s** |

Sixteen shard **HEAD-only** metadata requests gave **61,066,575,656 bytes = 56.872680463 GiB**, matching final client requested/serviced byte counters. Thus `56.872680463 / 25.11 = 2.264941476 GiB/s`. The log's `56.93 GiB memory` is not file size. Streaming is included in complete model loading, and compilation in engine initialization; do not sum overlapping timers. Ready also includes the pre-existing automatic benchmark, which this inspection did not trigger.

```text
2026-12-13T14:12:28.547247736Z
  Overall time to stream 56.9 GiB of all files to cpu: 25.11s, 2.3 GiB/s

2026-12-13T14:12:28.550070056Z EngineCore pid=203
  ReadChunk: ChunkSize=8388608 Total=7538
    PrefetchCache=0 RemoteCache=7538 RemoteClient=0
    ZeroCopy=7032 SubChunk=361
  ReadFile requested: TotalReads=7538 TotalBytes=61066575656
  ReadFile serviced:  TotalReads=7538 TotalBytes=61066575656

2026-12-13T14:12:30.252354015Z
  Model loading took 56.93 GiB memory and 31.599615 seconds
```

All **7,538 recorded weight reads hit CacheServer**, with **0 Blob-backed RemoteClient reads**. `RemoteCache` is a client source category, not proof of another node. `ZeroCopy` and `SubChunk` overlap the source counts and do not establish RDMA or an entirely zero-copy path. Initializing `SdkBlobClient` does not establish a payload download; Blob HEAD, configuration, tokenizer and metadata access are not excluded by these counters.

### 19.2 Same-node NVMe and complete cache before loading

Both the model and retained `cache-sample-0` ran on **`aks-wsfd88cba19-40753786-vmss000000`**. The cache UID remained **`47427340-f1e8-4d52-8811-bb5a197b3be6`**, with its container running since **11:52:48 UTC**. Discovery/cache-service EndpointSlices both identified this sole Ready cache. EngineCore **PID 203** had `libStorageDirect.so` mapped.

```text
clbjk model → same-node cache RPC → retained CacheServer → NVMe-backed cache

/var/lib/ssd/cacheserver → /dev/nvme0n1[/ssd0] → ext4
Device model: Microsoft NVMe Direct Disk
Payload files: 7,284
Payload bytes: 61,066,575,656
```

CacheServer logs at **14:10:48.633669895** and **14:11:48.634077522 UTC** already showed the full **61,066,575,656 bytes**, before streaming-client initialization around **14:12:03.455**. Payload-file modification times remained **11:53:30.599–11:54:13.956**, corresponding to section 16's original cold fill. This proves pre-existing warmth rather than inferring it from post-load cache occupancy. The original persistent source remains Blob, but this startup reused the cached weights.

Compared with the **14:08** snapshot of the same cache container during the later 2fvr9 recheck (not section 18's earlier 13:57 snapshot):

| Counter | Wide-window change |
|---|---:|
| Cache download RPCs | **+7,554** |
| Download request-size sum | **+61,168,739,416 bytes** |
| Cache upload requests / bytes | **0 / 0** |
| Cgroup backing-device read bytes | **+54,553,456,640 bytes (50.806866 GiB)** |
| Cgroup backing-device written bytes | **+6,012,928 bytes** |

Cache identity, specification and container state matched across these snapshots. The new download count was **30,461 = 22,907 + 7,554**; the server's lifetime uploads remained **7,300 requests / 61,066,575,656 bytes**, originating from the old fill. RPC counts include calls beyond the 7,538 weight-read count and are not the same metric.

No new uploads, unchanged payload times, pre-load complete occupancy and all-cache client reads corroborate warm reuse. Backing-device read growth supports actual NVMe activity, but these are **wide-window shared-server counters**, not a synchronized trace of the 25.11-second load. Read-ahead, other I/O and OS page cache can contribute. Do not report the device-byte delta divided by 25.11 as measured disk bandwidth, or claim every logical byte was physically read from NVMe.

### 19.3 Runtime and comparison with Racer / earlier startups

Main immutable imageID and the model Pod specification, after normalizing the generated ServiceAccount volume suffix, matched section 17's earlier clbjk instance. The runtime remained **A100 80GB PCIe / Standard_NC24ads_A100_v4**, **vLLM 0.34.0**, **PyTorch 2.14.0+cu130**, **RunAI core/Azure 0.17.1**, and **LMCache 0.5.9+kaito.2**. LMCache handles inference KV cache, not this weight cache.

CacheServer retained **24 CPU limit / 24 workers / 2 GiB memory / 100 GiB capacity**, **250m CPU / 100Mi memory requests**, and `CACHESERVER_USE_ZEROCOPY=0`. Effective client chunks were **8 MiB**, with internal DACS `maxChunkConcurrency=84`. The node has **24 vCPU / 23.66 allocatable CPU**: a 24-CPU limit is not 24 reserved cores. No tuning changes were made.

The Racer reference was freshly pinned to master **`35e9aae2cb8ffc33ba2e4d1e36366a24836b8289`**. All rows use the same logical file-byte denominator.

| Observation | Streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| **DACS clbjk 14:11: same-node warm cache** | **25.11 s** | **2.26 GiB/s** | **31.60 s** |
| DACS clbjk 13:17: same-node warm cache | 26.58 s | 2.14 GiB/s | 33.30 s |
| DACS clbjk 11:51: same-node Blob cold fill | 43.82 s | 1.30 GiB/s | 50.49 s |
| DACS 886pj: same-node warm cache, 24/24 | 20.47 s | 2.78 GiB/s | 26.86 s |
| [Racer section 31: same-node raw NVMe + memory warm cache](https://github.com/andyzhangx/demo/blob/35e9aae2cb8ffc33ba2e4d1e36366a24836b8289/llm/distributed-cache/racer-test-result.md#L2578-L2664) | 18.78 s | 3.03 GiB/s | 25.08 s |
| [Racer section 29: peer-dominant warm cache](https://github.com/andyzhangx/demo/blob/35e9aae2cb8ffc33ba2e4d1e36366a24836b8289/llm/distributed-cache/racer-test-result.md#L2410-L2521) | 26.79 s | 2.12 GiB/s | 33.03 s |
| [Racer section 34: Blob-origin-fill dominant](https://github.com/andyzhangx/demo/blob/35e9aae2cb8ffc33ba2e4d1e36366a24836b8289/llm/distributed-cache/racer-test-result.md#L2843-L2974) | 40.70 s | 1.40 GiB/s | 47.81 s |

- **Versus the earlier clbjk warm startup:** streaming was **1.47 s shorter / 5.53% less time / 5.85% higher throughput**; complete loading was **1.70 s shorter**. Same configuration and retained cache do not make these controlled repetitions with identical page-cache or node load.
- **Versus old clbjk cold fill:** **18.71 s shorter / 42.70% less time / 74.51% higher throughput**. The cache-state change is essential context.
- **Closest Racer category — same-node warm:** streaming was **6.33 s longer / 33.71% more time / 25.21% lower throughput**; complete loading was **6.52 s longer**.
- **Versus Racer's peer reference:** streaming was **1.68 s shorter / 6.27% less time / 6.69% higher throughput**, but local versus cross-node is not a same-condition comparison.
- **Versus DACS 886pj 24/24:** streaming was **4.64 s longer / 22.67% more time / 18.48% lower throughput**. This remains an independent observation, not proof of a stable regression.

Racer's raw-device/provider path differs from DACS's ext4-backed CacheServer; chunk/concurrency and runtime settings are not all identical. These single observations do not isolate a product-level performance difference or identify whether the remaining gap comes from cache-service processing, copies, client consumption, physical I/O or memory/page-cache behavior.

### 19.4 Verification scope and limits

Before/after checks verified stable model/cache Pod UIDs, specifications, container IDs, image IDs and running states; all relevant containers were Ready with **zero restarts**. The model was new relative to section 17, while the cache was retained. At inspection, cumulative CacheServer CPU throttling and OOM counters were **0**, but `memory.events max=560465`; memory-limit pressure/reclaim cannot be excluded.

This inspection/publication did **not** create or restart the model, modify the cluster, clear/prewarm cache, download weight payload, or trigger inference/benchmarks. Only existing logs, runtime/cgroup/mount/file metadata, service topology, metrics and shard HEAD metadata were read. **2.26 GiB/s is logical model throughput, not raw disk/NIC bandwidth.** Credentials and raw private evidence are not published; sections 3–18 retain their historical observations.

## 20. Same-node cold fill: xgllf startup (2026-12-14)

**`qwen3-coder-30b-a3b-instruct-xgllf-0` streamed the weights in 43.76 seconds at 1.30 GiB/s, with complete model loading in 50.23 seconds.** This was **Blob-dominant cold fill into a same-node NVMe-backed DACS CacheServer**, with a small number of cache hits during loading. It was not a full NVMe warm-cache load or a cross-node peer load. The actual loader was **RunAI Streamer + DACS StorageDirect, not Racer**; Racer is a historical comparison only.

### 20.1 Identity, timing and byte denominator

| Metric | Observation |
|---|---|
| Model namespace / Pod | `default/qwen3-coder-30b-a3b-instruct-xgllf-0` |
| Model Pod UID | `70e6d344-cd81-48ed-9f28-dee6580a42c9` |
| Pod creation / main-container start | **08:24:46 / 08:26:23 UTC** |
| Streaming complete / complete model loading finished | **08:27:52.528 / 08:27:54.505 UTC** |
| Pod Ready | **08:30:30 UTC** |
| Weight-streaming time / logical throughput | **43.76 s / 1.299649919 GiB/s** |
| Complete model loading / effective rate | **50.234806 s / 1.132136958 GiB/s** |
| Engine initialization | **82.81 s**, including **32.64 s** compilation |
| Existing startup benchmark | **65.5 s** measurement window / **70.8 s** full phase |
| Main-container start → Ready / Pod creation → Ready | **247 / 344 s** |

The streamer reported **16 shard files**. Final client requested and serviced counters both recorded **61,066,575,656 bytes = 56.872680463 GiB**, matching the post-load cache payload file-size sum and the historical model-byte denominator. This inspection did not download weight payload or issue a new full set of shard HEAD requests. Logical throughput is `56.872680463 / 43.76 = 1.299649919 GiB/s`; the log's `56.93 GiB memory` is memory usage, not the file-byte denominator.

```text
2026-12-14T08:27:52.527615681Z
  Overall time to stream 56.9 GiB of all files to cpu: 43.76s, 1.3 GiB/s

2026-12-14T08:27:52.778541483Z EngineCore pid=209
  ReadChunk: ChunkSize=8388608 Total=7538
    PrefetchCache=0 RemoteCache=247 RemoteClient=7291
    ZeroCopy=0 SubChunk=361
  ReadFile requested: TotalReads=7538 TotalBytes=61066575656
  ReadFile serviced:  TotalReads=7538 TotalBytes=61066575656

2026-12-14T08:27:54.505396748Z
  Model loading took 56.93 GiB memory and 50.234806 seconds
```

Streaming is included in complete model loading, and compilation in engine initialization; do not add overlapping timers. Engine initialization finished at **08:29:17.357 UTC**. The pre-existing startup benchmark's measurement window ran at **08:29:24.078–08:30:29.629 UTC**, before Ready at **08:30:30**. The inspection did not trigger that benchmark. **247 seconds to Ready is not model download time.**

### 20.2 Actual source: mostly Blob, with same-node cache hits

EngineCore used `load_format=runai_streamer` and the DACS library `py_dacs_client/libStorageDirect.so`, with **8 MiB** streaming chunks. Its logs explicitly initialized `RemoteClient` with **`type=blob` / `SdkBlobClient`**. The persistent origin is Azure Blob under the `Qwen/Qwen3-Coder-30B-A3B-Instruct` prefix; the model's local asset directory contained configuration, tokenizer and index files, not a local set of all safetensors weights.

| Final weight-read source | Reads | Share of read count |
|---|---:|---:|
| Blob-backed `RemoteClient` | **7,291** | **96.72%** |
| DACS `RemoteCache` | **247** | **3.28%** |
| Total | **7,538** | **100.00%** |

These are **read counts, not byte shares**. `SubChunk` overlaps the source categories, so neither count percentages nor count × 8 MiB establishes exact network-byte attribution. Cache-client downloaded bytes and the server's successful-download size sum both recorded **1,404,908,392 bytes = 1.308422901 GiB**, with **247** successful server downloads. This is approximately **2.30% of logical model size**, but those metric windows are broader than the pure streaming interval; they are not an exact measurement of unique Blob-versus-cache payload bytes.

Both the model and `kaito-workspace/cache-sample-0` ran on **`aks-ws6d5c4c135-50101756-vmss000000`**. The cache UID was **`8039e385-7ebf-4f00-b458-87d8c1910a5b`**, and its container had been running since **08:25:25 UTC**. Startup discovery reported **one server**; the inspected cache-service EndpointSlice identified this sole same-node server. Thus `RemoteCache` means a cache-server RPC here, **not an identified cross-node peer**. `RemoteClient` is the Blob provider, not a peer source.

```text
xgllf RunAI Streamer → DACS client
  ├─ most recorded reads → Azure Blob → cache population
  └─ limited cache hits → same-node CacheServer RPC → NVMe-backed cache
```

### 20.3 Actual NVMe backing, but empty before this load

Read-only `df -T`, `findmnt` and path inspection confirmed:

```text
/var/lib/ssd/cacheserver/cache-sample/cache
  under /var/lib/ssd/cacheserver
  → /dev/nvme0n1[/ssd0]
  → ext4, rw,noatime
```

The backing is real local NVMe, not inferred from the directory name. However, the cache was empty before weight streaming and filled during it:

| CacheServer observation (UTC) | Payload occupancy |
|---|---:|
| **08:26:25**, before weight streaming | **0 bytes** |
| **08:27:25**, during streaming | **22,537,926,816 bytes** |
| **08:28:25**, after streaming | **61,066,575,656 bytes** |

The subsequent metadata-only inventory found **7,284 payload files / 61,066,575,656 bytes**. Their modification times were **08:27:09.329284–08:27:52.532370 UTC**, overlapping this load. CacheServer also recorded **7,300 successful uploads / 61,066,575,656 uploaded bytes**. Together with the client source counts and pre-load empty state, this establishes **cold Blob loading plus full-model-sized cache population**, not reuse of an already-complete warm cache. Some hits occurred during loading; the exact per-hit reuse mechanism is not established by these counters.

The current complete cache does not prove it was warm at startup. The reason it began empty was not established, so this report does not attribute that to deletion, a reboot or eviction. Cache hits may use the OS page cache; without synchronized backing-device deltas, the physical NVMe-read fraction and raw disk bandwidth are unknown.

CacheServer was configured with **24 CPU limit / 24 workers / 2 GiB memory / 100 GiB capacity**, **250m CPU / 100Mi memory requests**, and `CACHESERVER_USE_ZEROCOPY=0`. These settings do not by themselves establish warm-cache availability or reserve 24 CPU cores. No tuning was performed.

### 20.4 Comparison and verification scope

The Racer reference was inspected at demo commit **`b0da4c7cca34fd5573ee4f718f19455cbe9ad051`**. All rows use the same logical model-byte denominator; the closest source category is **Blob-origin fill**, not local/peer warm reuse.

| Observation | Streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| **DACS xgllf: same-node Blob cold fill** | **43.76 s** | **1.30 GiB/s** | **50.23 s** |
| DACS clbjk: earlier same-node cold fill (section 16) | 43.82 s | 1.30 GiB/s | 50.49 s |
| DACS p8ldp: earlier same-node cold fill (section 14) | 43.05 s | 1.32 GiB/s | 49.60 s |
| [Racer section 34: Blob-origin-fill dominant](https://github.com/andyzhangx/demo/blob/b0da4c7cca34fd5573ee4f718f19455cbe9ad051/llm/distributed-cache/racer-test-result.md#L2843-L2974) | 40.70 s | 1.40 GiB/s | 47.81 s |
| [Racer section 29: peer-dominant warm cache](https://github.com/andyzhangx/demo/blob/b0da4c7cca34fd5573ee4f718f19455cbe9ad051/llm/distributed-cache/racer-test-result.md#L2410-L2521) | 26.79 s | 2.12 GiB/s | 33.03 s |
| [Racer section 31: same-node raw NVMe + memory warm cache](https://github.com/andyzhangx/demo/blob/b0da4c7cca34fd5573ee4f718f19455cbe9ad051/llm/distributed-cache/racer-test-result.md#L2578-L2664) | 18.78 s | 3.03 GiB/s | 25.08 s |

Against Racer's origin-fill observation, xgllf streaming took **3.06 seconds longer / 7.52% more time / 6.99% lower throughput**. Its timing is also close to the earlier DACS cold fills. Different runs, cache implementations, client/runtime settings and source conditions prevent causal attribution: this is not proof that DACS is intrinsically slower or that the NVMe disk is a bottleneck. A warm-cache comparison would require a separately authorized controlled load after verifying retained cache contents; none was initiated here.

Before/after checks verified unchanged model/cache Pod UIDs, specifications, container IDs, running start times and restart counts; both were Ready with **zero restarts**. The inspection only read existing logs, runtime/configuration, endpoint topology, metrics, mounts and file metadata. It did **not** create/restart workloads, modify the cluster, clear/prewarm cache, download model payload or initiate inference/benchmarks. This is a read-only analysis of an existing startup, not a new experiment. Credentials and raw private evidence are excluded from publication; previous sections retain their historical results.

## 21. Same-node warm cache: xgllf replacement startup (2026-12-14)

**The replacement `qwen3-coder-30b-a3b-instruct-xgllf-0` streamed the same weights in 25.01 seconds at 2.273998 GiB/s; complete model loading took 38.339696 seconds.** All **7,538 recorded weight reads** came from the retained **same-node NVMe-backed DACS CacheServer**, with **0 RemoteClient reads** and **no new cache uploads** in the compared server interval. This is warm reuse, unlike section 20's earlier same-name cold-fill startup. The loader is **RunAI Streamer + DACS StorageDirect, not Racer**.

### 21.1 New model instance, retained cache and test environment

| Identity / condition | Observation |
|---|---|
| Model namespace / Pod | `default/qwen3-coder-30b-a3b-instruct-xgllf-0` |
| New warm model Pod UID | `11917897-5530-4863-91fa-59ddca7f8774` |
| Earlier cold model Pod UID (section 20) | `70e6d344-cd81-48ed-9f28-dee6580a42c9` |
| Warm Pod creation / main-container start | **12:14:39 / 12:14:50 UTC** |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID `8039e385-7ebf-4f00-b458-87d8c1910a5b`; same container running since **08:25:25 UTC** |
| Model and cache node | Both on `aks-ws6d5c4c135-50101756-vmss000000` |
| Discovery / inspected endpoints | One discovered server; sole current endpoint is the same-node CacheServer |
| Main-container immutable image ID | `sha256:e8d8090e6ff45fd42a0ea93b6798f8845c7c0df6a4d239d112a17f9472015572`, unchanged from the cold startup |
| Main-container image tag | `hariazstortest.azurecr.io/kaito-base:1ea0b2b32985cb0b` |
| Loader / chunk size | `runai_streamer` with DACS StorageDirect / **8 MiB** |
| DACS client image-volume reference | `mcr.microsoft.com/dacs/runai-dacs-client:v0.1.0`, unchanged; image-volume digest not independently verified |
| CacheServer configuration | **24 CPU limit / 24 workers / 2 GiB memory / 100 GiB capacity**; **250m CPU / 100Mi memory requests** |
| Server zero-copy configuration | `CACHESERVER_USE_ZEROCOPY=0`, unchanged |

A recursive Pod-spec comparison with the saved cold instance found only the generated ServiceAccount projected-volume name and its two matching volumeMount names changed. Runtime settings otherwise matched. A stable main image digest does **not** independently establish the digest of the separately mounted DACS image volume. The new model UID distinguishes a new startup from another inspection of section 20; the retained cache UID/container distinguishes warm reuse from a newly created cache.

#### Runtime versions: live read-only verification

A later version check on **2026-12-14**, requested at **13:42 UTC**, verified the **same warm model UID**, main-container start at **12:14:50 UTC** and **restart count 0**. It did not create another startup.

| Runtime component | Verified value | Evidence |
|---|---|---|
| vLLM | **0.34.0** | Installed distribution metadata, `vllm/_version.py`, and startup log |
| vLLM embedded commit identifier | **`g62d4bc3c7`** | `__commit_id__` in `vllm/_version.py`; embedded build metadata only |
| RunAI core distribution `runai-model-streamer` | **0.17.1** | `importlib.metadata`; loaded native core library corroborates runtime use |
| RunAI Azure distribution `runai-model-streamer-azure` | **0.17.1** | `importlib.metadata`; loaded native Azure library corroborates runtime use |
| Python | **3.12.16**, `/usr/local/bin/python3.12` | Interpreter check; main process and EngineCore executable inspection |
| PyTorch distribution `torch` | **2.14.0+cu130** | Installed distribution metadata |

The startup log at **12:15:25.780 UTC** reports `Initializing a V1 LLM engine (v0.34.0)` and `load_format=runai_streamer`. PID 1 runs `python3 /workspace/vllm/inference_api.py` with `--load-format=runai_streamer`; EngineCore PID **204** uses the same Python executable. Read-only `/proc/204/maps` inspection confirms these native libraries were loaded:

```text
/usr/local/lib/python3.12/site-packages/runai_model_streamer/libstreamer/lib/libstreamer.so
/usr/local/lib/python3.12/site-packages/runai_model_streamer/libstreamer/lib/libstreamerazure.so
/opt/cache-client/usr/local/lib/python3.10/dist-packages/py_dacs_client/libStorageDirect.so
```

`runai_streamer` is the **vLLM load-format identifier**, `runai-model-streamer` is the **installed distribution**, and `runai_model_streamer` is its **import module**. The DACS shared library's mounted `python3.10` directory does **not** mean inference runs on Python 3.10: the verified interpreter is **Python 3.12.16**. DACS client image version **v0.1.0** and RunAI package version **0.17.1** are different components. Version strings and an embedded commit identifier do not independently prove source provenance or that this runtime is byte-for-byte identical to an upstream release. No packages were installed or altered during verification.

### 21.2 Timing, byte denominator and Ready-time boundaries

| Metric | Warm observation |
|---|---:|
| Logical weight payload | **61,066,575,656 bytes = 56.872680463 GiB**, 16 shards |
| Streaming complete | **12:16:07.214537446 UTC** |
| Weight-streaming elapsed / logical throughput | **25.01 s / 2.273997619 GiB/s** |
| Complete model loading finished | **12:16:08.891221140 UTC** |
| Complete model loading / effective rate | **38.339696 s / 1.483388926 GiB/s** |
| Complete-load time minus streaming time | **13.329696 s** of other loader overhead; not separately measured disk time |
| Engine initialization | **82.75 s**, including **32.81 s** compilation; finished **12:17:31.680 UTC** |
| Existing startup benchmark | **65.3 s** measurement window / **70.4 s** phase; finished **12:18:50.695 UTC** |
| Pod Ready | **12:18:51 UTC** |
| Main-container start → Ready / Pod creation → Ready | **241 / 252 s** |

Final requested and serviced byte counters both equal **61,066,575,656**. The calculation is `61,066,575,656 / 2^30 / 25.01 = 2.273997619 GiB/s`; the stream log rounds this to **2.3 GiB/s**. The model's reported GPU memory usage is not the payload denominator. These are **application-level logical rates**, not measured disk/NIC bandwidth or inference-token throughput.

Streaming is included in complete model loading, and compilation in engine initialization: do not sum overlapping timers. The existing startup benchmark was already configured and was **not triggered by this inspection**. Neither **241 seconds from container start** nor **252 seconds from Pod creation** is pure model-download time.

### 21.3 Actual source: all recorded weight reads hit the same-node cache

The final EngineCore PID **204** counters at approximately **12:16:07.217 UTC** were:

```text
ReadChunk: ChunkSize=8388608 Total=7538
  PrefetchCache=0 RemoteCache=7538 RemoteClient=0
  ZeroCopy=7032 SubChunk=361
ReadFile requested: TotalReads=7538 TotalBytes=61066575656
ReadFile serviced:  TotalReads=7538 TotalBytes=61066575656
```

**All recorded weight reads were cache reads; there was no recorded Blob payload fallback.** Blob SDK/provider initialization still appears in startup logs, but initialization does not demonstrate a weight download. `RemoteClient=0` does not exclude Blob metadata or authentication calls.

Here `RemoteCache` denotes **RPC to the same-node CacheServer**, not a cross-node peer. Startup discovery of one server, the sole inspected service endpoint, and matching model/cache node identities establish the observed topology. `ZeroCopy=7032` is an overlapping **client statistic**, not an additional source count or evidence that server `CACHESERVER_USE_ZEROCOPY` was enabled; that setting remained **0**. `SubChunk=361` likewise overlaps other classifications.

```text
Retained NVMe-backed cache / possible OS page-cache hits
  → same-node CacheServer RPC → DACS StorageDirect → RunAI → model loading

No recorded Blob weight-payload reads; no new cache-upload payload.
```

### 21.4 Warm before streaming; NVMe evidence and attribution limits

The cache was already complete at **12:14:25 and 12:15:25 UTC**, before weight streaming: **61,066,575,656 bytes** at both observations, stable afterward. Metadata-only inventory still found **7,284 payload files / 61,066,575,656 bytes**, unchanged from the earlier cold-fill inspection. The same cache process and container had remained running since **08:25:25 UTC**.

Read-only `df` / `findmnt` reconfirmed actual backing:

```text
/var/lib/ssd/cacheserver/cache-sample/cache
  under /var/lib/ssd/cacheserver
  → /dev/nvme0n1[/ssd0] → ext4
```

Comparison with the saved earlier snapshot of the **same CacheServer instance/process** gives:

| Counter | Earlier snapshot | Warm inspection | Change |
|---|---:|---:|---:|
| Successful cache downloads | 247 | 7,801 | **7,554** |
| Successful-download payload bytes | 1,404,908,392 | 62,573,647,808 | **61,168,739,416** |
| Successful cache uploads | 7,300 | 7,300 | **0** |
| Upload payload bytes | 61,066,575,656 | 61,066,575,656 | **0** |
| Same CacheServer `/proc/12/io` `read_bytes` | 459,845,632 | 61,620,555,776 | **61,160,710,144 bytes = 56.960350037 GiB** |

Pre-load full occupancy, all-cache client source counters and zero new upload payload establish **warm reuse, not another model-sized fill**. The server comparison spans a broader interval than streaming and includes additional operations: **7,554 server downloads must not be equated to exactly 7,538 model weight reads**, and server byte deltas are not exact unique model-byte attribution.

The process `read_bytes` growth, together with the verified NVMe-backed mount, supports **substantial backing-storage reads**, rather than a purely memory-only interpretation. However, the samples were **not synchronized to the 25.01-second streaming interval**, and process I/O accounting is not a per-file or per-load block trace. Other I/O, read-ahead and OS page-cache participation are not excluded. Do **not** divide this broad-window delta by 25.01 seconds and call it measured disk throughput, derive a precise physical-disk fraction, or claim every model byte was physically read from NVMe. The supported description is **same-node warm reuse of an NVMe-backed cache, with possible page-cache participation**.

### 21.5 Comparison with earlier xgllf cold fill and Racer

All rows use **56.872680463 GiB** of logical model weights. Racer references were checked at demo master **`795b30588f9315e6affc0bbe7764d7680b00681a`**; its reference-file bytes matched the earlier fetched reference. The closest source category is Racer's **same-node warm** observation, not its cross-node peer or Blob-origin-fill observation.

| Observation | Streaming | Logical GiB/s | Complete model loading |
|---|---:|---:|---:|
| **DACS xgllf replacement: same-node warm, this startup** | **25.01 s** | **2.273998** | **38.339696 s** |
| DACS xgllf earlier same-name cold fill, section 20 | 43.76 s | 1.299650 | 50.234806 s |
| [Racer section 31: same-node warm](https://github.com/andyzhangx/demo/blob/795b30588f9315e6affc0bbe7764d7680b00681a/llm/distributed-cache/racer-test-result.md#L2578-L2664) | 18.78 s | 3.028364 | 25.076916 s |
| [Racer section 29: peer-dominant warm](https://github.com/andyzhangx/demo/blob/795b30588f9315e6affc0bbe7764d7680b00681a/llm/distributed-cache/racer-test-result.md#L2410-L2521) | 26.79 s | 2.122907 | 33.026847 s |
| [Racer section 34: Blob-origin-fill dominant](https://github.com/andyzhangx/demo/blob/795b30588f9315e6affc0bbe7764d7680b00681a/llm/distributed-cache/racer-test-result.md#L2843-L2974) | 40.70 s | 1.397363 | 47.805247 s |

- **Versus earlier xgllf cold fill:** streaming was **18.75 s shorter / 42.85% less time / 74.97% higher throughput**; complete loading was **11.895110 s shorter**. The source changed from Blob-dominant cold fill to all-cache warm reuse. Same main image and normalized settings do not turn this into a controlled causal benchmark.
- **Versus Racer same-node warm:** streaming was **6.23 s longer / 33.17% more time / 24.91% lower throughput**; complete loading was **13.262780 s longer**.
- **Versus Racer peer warm:** streaming was **1.78 s shorter / 6.64% less time / 7.12% higher throughput**, but the current DACS source is **local**, not peer. Complete loading was **5.312849 s longer**, illustrating why streaming and complete-load timers must remain distinct.
- **Versus Racer Blob-origin fill:** streaming was **15.69 s shorter / 38.55% less time / 62.73% higher throughput**. This compares different cache states and source paths, not like-for-like origin performance.

These are historical single-startup measurements with different implementations, page-cache states, node activity and potentially other runtime settings. They do not prove intrinsic product superiority, a stable regression, an isolated network cost or an NVMe bottleneck. DACS uses an ext4-backed CacheServer path, whereas the cited Racer local result uses its raw-device/memory provider path. No new controlled benchmark was performed.

### 21.6 Read-only verification and publication boundaries

Before/after inspection checks verified unchanged model/cache **UIDs, specifications, container identities and start times**; both were **Ready with zero restarts**. The later runtime-version check still identified this same warm model UID and restart count **0**. Reinspecting it does not add another independent benchmark repetition.

The inspections and this documentation update did **not** restart or create workloads, change cluster configuration, clear/prewarm cache, download model-weight payload, install packages, or initiate inference/benchmarks. Evidence came from existing logs, Pod/endpoint metadata, cache metrics, mount and file metadata, process I/O, installed distribution metadata and loaded-library mappings. Private raw logs, credentials and kubeconfig are not published. **Section 20 remains the historical cold startup; this section is its distinct warm replacement, not a rewrite of the cold result.**

## 22. Same-node cold fill: p5pjx with unlimited memory and server zero-copy (2026-12-15)

### 22.1 Identity, configuration and classification

This is a read-only analysis of an existing startup, following the [Racer report's CPU-streaming throughput methodology](racer-test-result.md#summary). The earlier, separately authorized Cache configuration change set `spec.memoryLimitMB: 0` and `spec.env` entry `CACHESERVER_USE_ZEROCOPY=1`; this inspection did not initiate a new load.

| Item | Observed value |
|---|---|
| Model Pod | `default/qwen3-coder-30b-a3b-instruct-p5pjx-0` |
| Pod UID / creation | `5ee1ec30-6c98-41f0-9112-05001e41a715` / **2026-12-15 11:47:42 UTC** |
| Model container start / restart count at inspection | **11:49:19 UTC / 0** |
| CacheServer | `kaito-workspace/cache-sample-0`, UID `01a0a18b-845c-4a4a-ac31-9cfcc54aea62` |
| Model and cache node | Both on `aks-wsa95e89588-38924014-vmss000000` |
| Runtime / loader | Log identifies **vLLM 0.34.0**; `--load-format=runai_streamer`, tensor parallel size **1** |
| Cache CPU limit / workers | **24 / 24**; CPU request **250m**, not a 24-core reservation |
| Cache memory | `spec.memoryLimitMB=0`; container request/limit quantities `0`; runtime cgroup **`memory.max=max`** |
| Server zero-copy | **`CACHESERVER_USE_ZEROCOPY=1`**; server log confirms **Ethernet zero-copy ENABLED** |
| Storage backing | **`/dev/nvme0n1`**, approximately **894.3 GiB**, ext4 mounted at **`/var/lib/ssd/cacheserver`** |
| Configured cache capacity | **107,374,182,400 bytes (100 GiB)**; capacity is not current occupancy |
| Classification | **Same-node cold fill, Blob-dominant with limited cache hits; not cross-node peer or warm reuse** |

CacheServer startup logs at **11:48:22 UTC**, before weight streaming, state:

```text
Snapshot file not found
No snapshot available
Snapshot enabled but no snapshot found, will start with empty cache
Resetting cache folder
```

These are observed server startup actions, not cache deletion performed by this inspection. NVMe backing and colocation do not establish pre-populated or warm cache state.

### 22.2 Loading timeline and normalized throughput

| Phase / observation | Value |
|---|---:|
| RunAI CPU-streaming completion log | **11:50:48.899 UTC** |
| Exact logical bytes, requested and serviced | **61,066,575,656 bytes = 56.8726804629 GiB** |
| RunAI CPU-streaming duration | **43.28 s** |
| Normalized logical throughput | **1.314063781 GiB/s → 1.31 GiB/s** |
| Complete model loading, logged at 11:50:50.805 UTC | **49.986635 s** |
| Subsequent engine init: profiling, KV-cache creation and warmup | **85.89 s**, including **34.19 s compilation** |

```text
[RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 43.28s, 1.3 GiB/s
Model loading took 56.93 GiB memory and 49.986635 seconds
```

The throughput calculation is `61,066,575,656 / 1024^3 / 43.28`, matching the Racer report's logical-byte/CPU-streaming definition. The logged **56.93 GiB memory** is a different metric, not the throughput denominator. CPU streaming is contained within complete loading; compilation is contained within engine initialization. These are not four independent intervals to add together, and **1.31 GiB/s is not measured physical NVMe, network or cache-upload bandwidth**.

### 22.3 Data provenance: Blob versus same-node cache

The final per-load client summary at **11:50:49.059 UTC** reports:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=228 RemoteClient=7310 ZeroCopy=0 SubChunk=361
ReadFile requested: TotalBytes=61066575656
ReadFile serviced:  TotalBytes=61066575656
```

| Source category | Reads | Share of read count | Interpretation |
|---|---:|---:|---|
| `RemoteClient` | **7,310** | **96.98%** | Blob provider: startup explicitly selects **SdkBlobClient (azure-sdk-for-cpp)** |
| `RemoteCache` | **228** | **3.02%** | RPC reads from the **same-node** CacheServer |
| `PrefetchCache` | **0** | **0.00%** | No reads in this category |

**These percentages are read counts, not byte shares.** Discovery selected only `cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local`, and model/cache node identities match. Thus `RemoteCache` here does **not** mean a remote-node peer. There is no evidence of a cross-node cache source in this startup.

A client metrics flush for PID **210**, covering **11:50:05.655–12:05:05.655 UTC**, additionally reports:

| Client counter | Value |
|---|---:|
| `cache_client_download_requests` | **7,554** |
| `cache_client_download_cache_hits` | **228** |
| `cache_client_download_cache_misses` | **7,326** |
| `cache_client_download_requested_bytes` | **61,184,037,968** |
| `cache_client_downloaded_bytes` | **1,273,941,632 bytes ≈ 1.19 GiB** |
| `cache_client_upload_requests` | **7,300** |
| `cache_client_uploaded_bytes` | **61,066,575,656 bytes ≈ 56.87 GiB** |

The client counters cover a broader interval and a different accounting layer than final `ReadChunk`/`ReadFile` statistics: their request and byte totals differ. **Do not combine or subtract these counters to claim an exact Blob network-byte total.** The downloaded-byte counter describes the small cache contribution; the uploaded-byte counter supports model-sized cache population, not warm-cache hits, unique durable file occupancy or an fsync guarantee. Together with the empty-cache startup and Blob-provider reads, they support **Blob-dominant origin fill with limited same-startup cache reuse**.

The cached contribution is backed by an NVMe filesystem, but existing logs do not distinguish actual NVMe reads from Linux page-cache hits. No load-aligned block-device/page-cache measurements were captured. Client `ZeroCopy=0` is separate from the server TCP-send setting and does not override the runtime environment and server log confirming Ethernet zero-copy. The client also reports **`m_bUseInfiniband=false`**; the server's InfiniBand zero-copy capability message is not evidence that this load used RDMA.

### 22.4 Historical comparison and experiment limits

| Observation | CPU streaming | Logical throughput | Cache/source condition |
|---|---:|---:|---|
| **This DACS p5pjx startup** | **43.28 s** | **1.31 GiB/s** | Blob-dominant cold fill; unlimited cache memory; server zero-copy enabled |
| Racer selected origin-fill observation | **40.70 s** | **1.40 GiB/s** | Historical origin-fill-dominant load with small local reuse and partial durable persistence |

DACS streaming took **2.58 s longer / 6.34% more time / 5.96% lower throughput** than that historical Racer observation. Different cache/persistence conditions and startup environments prevent a controlled product-performance conclusion. The current result also remains near the earlier DACS cold-fill range of **43.05–43.82 s**; that alone does not establish an improvement or regression.

**This is not a same-node warm retest.** It cannot establish whether removing the 2 GiB cap or enabling server zero-copy closes the historical **DACS 2.37 versus Racer 3.03 GiB/s** same-node warm gap, nor can it isolate the effects of either change. The historical averages remain unchanged and exclude this different configuration. A subsequent authorized warm test would need to retain the running CacheServer and populated cache, start inference on the same node, verify near-zero Blob payload fallback, and separately measure streaming time and physical disk/page-cache behavior.

### 22.5 Inspection and publication scope

Evidence was read from the existing model/cache logs, Pod/Cache specifications, client counters, cache metrics, filesystem/block-device metadata, cgroup memory limit and selected environment settings. This analysis and documentation update did **not** restart workloads, clear or prewarm cache, initiate inference, download model-weight payload, or change cluster configuration. The earlier configuration update was separately authorized; the model startup was already present when inspected. Private kubeconfig, credentials and raw logs are not published.

## 23. Same-node warm cache: p5pjx replacement with unlimited memory and server zero-copy (2026-12-15)

### 23.1 A new model startup reusing the retained CacheServer

This inspection concerns a **different Pod instance with the same name** as section 22, not a second measurement of its cold startup.

| Item | Observed value |
|---|---|
| Model Pod | `default/qwen3-coder-30b-a3b-instruct-p5pjx-0` |
| New model UID / creation | **`bbcfa81a-3174-437e-8880-8b50b4df344c` / 2026-12-15 12:15:17 UTC** |
| Container start / status | **12:15:28 UTC**, Running/Ready, **0 restarts** |
| Previous cold model UID / creation | `5ee1ec30-6c98-41f0-9112-05001e41a715` / **11:47:42 UTC** |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID **`01a0a18b-845c-4a4a-ac31-9cfcc54aea62`**, running since **11:48:22 UTC**, Ready with **0 restarts** |
| Model and cache node | Both **`aks-wsa95e89588-38924014-vmss000000`** |
| Runtime and loader | Log identifies **vLLM 0.34.0**, `runai_streamer`, tensor parallel size **1** |

The retained server was already populated by the preceding Blob-dominant cold startup. Its cache-size gauge remained **61,066,575,656 bytes**, and upload counters did not increase between inspections. This is **same-node warm reuse**, not a new origin fill or cross-node peer load.

### 23.2 New configuration and runtime verification

The previously authorized changes removed the CacheServer's **2 GiB** memory cap and enabled server Ethernet zero-copy. The relevant current Cache CR fields are:

```yaml
# Relevant fields from Cache kaito-workspace/cache-sample, not a full manifest.
spec:
  cpuLimit: 24
  serverThreads: 24
  memoryLimitMB: 0
  env:
    - name: CACHESERVER_USE_ZEROCOPY
      value: "1"
```

| Setting / runtime evidence | Verified value and meaning |
|---|---|
| `memoryLimitMB: 0` | CRD defines zero as disabling memory requests/limits; generated request/limit quantities are `0`; **runtime cgroup `memory.max=max`** confirms no finite cgroup memory cap |
| `CACHESERVER_USE_ZEROCOPY=1` | Present in the running container environment; retained server log explicitly reports **Ethernet zero-copy ENABLED** |
| CPU limit / worker count | **24 / 24**, unchanged; CPU request remains **250m**, not a 24-core reservation |
| Backing filesystem | **`/dev/nvme0n1` → `/var/lib/ssd/cacheserver`**, ext4; same retained NVMe-backed cache |
| Configured cache capacity | **100 GiB**, distinct from host memory and the memory-limit setting |
| File-cache charge at inspection | cgroup `memory.stat file=40540483584`, approximately **37.76 GiB** |

Unlimited cgroup memory permits greater page-cache retention; it does not reserve RAM, guarantee that every model page remains resident, or remove node-level memory constraints. Server zero-copy controls the file/page-cache-to-TCP-send path and avoids the server userspace copy; it does **not** make this a direct model-Pod filesystem read or eliminate network-stack and client processing costs.

The file-cache charge is a **post-load snapshot**, not load-aligned physical I/O evidence. It supports substantial file-cache retention at inspection, but cannot attribute exact model bytes to memory versus NVMe during loading. Therefore **3.99 GiB/s must not be reported as pure physical NVMe throughput**.

### 23.3 Loading timeline and normalized throughput

| Measurement | Result |
|---|---:|
| Exact logical model bytes | **61,066,575,656 bytes = 56.8726804629 GiB** |
| CPU-streaming completion log | **12:16:28.121 UTC** |
| RunAI CPU-streaming duration | **14.25 s** |
| Normalized logical throughput | **3.991065296 GiB/s → 3.99 GiB/s** |
| Complete model loading, logged at 12:16:29.801 UTC | **20.722869 s** |
| Subsequent engine init: profiling, KV-cache creation and warmup | **88.42 s**, including **35.60 s compilation** |

```text
[RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 14.25s, 4.0 GiB/s
Model loading took 56.93 GiB memory and 20.722869 seconds
```

Following the [Racer comparison methodology](racer-test-result.md#summary), throughput is `61,066,575,656 / 1024^3 / 14.25`, not the rounded log size divided by duration. Logged **4.0 GiB/s** is the coarser display of this result. The **56.93 GiB memory** metric is not the throughput denominator. Streaming is included in complete model loading, and compilation is included in engine initialization; these nested intervals must not be added as independent phases.

### 23.4 Source proof: all model reads from same-node cache, no new uploads

The per-load client summary records:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
ReadFile serviced: TotalBytes=61066575656
```

- **7,538 / 7,538 model reads hit CacheServer; 0 used the Blob provider.** This is a statement about recorded model payload reads, not a guarantee of zero Azure metadata/authentication traffic.
- Discovery selected only **`cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local`**. Matching model/cache node identities establish **same-node** locality. The category name `RemoteCache` denotes RPC cache access, not another node.
- `ZeroCopy=7032` is a client read-path counter at a different layer from the server Ethernet setting. It must not be treated as an exclusive third source category or added to `RemoteCache`/`RemoteClient`.

The retained server's cumulative counters independently match the new client's download accounting:

| Server metric | After previous cold-load inspection | Current inspection | Delta |
|---|---:|---:|---:|
| Cache size (bytes) | 61,066,575,656 | 61,066,575,656 | **0** |
| Download request count | 228 | 7,782 | **7,554** |
| Download request-size sum (bytes) | 1,273,941,632 | 62,442,681,048 | **61,168,739,416** |
| Upload request count | 7,300 | 7,300 | **0** |
| Upload request-size sum (bytes) | 61,066,575,656 | 61,066,575,656 | **0** |

The new model client's flush reports **7,554 download requests and 7,554 hits**, **61,184,037,968 requested bytes**, and **61,168,739,416 downloaded bytes**, matching the server download deltas. These client/server RPC counters cover a different accounting layer and broader time window than the **7,538 logical reads / 61,066,575,656 model bytes**. They are corroborating provenance evidence, not interchangeable throughput denominators. Server counters are shared, but the retained identity and exact client/delta match strengthen attribution to this replacement startup.

### 23.5 Comparison with prior DACS and Racer observations

| Observation | CPU streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| **This DACS same-node warm replacement; unlimited memory + server zero-copy** | **14.25 s** | **3.99 GiB/s** | **20.722869 s** |
| Previous same-name DACS cold startup, same new configuration | 43.28 s | 1.31 GiB/s | 49.986635 s |
| Racer selected historical same-node warm observation | 18.78 s | 3.03 GiB/s | 25.076916 s |
| Historical DACS same-node warm mean, 5 December 13–14 startups | — | 2.37 GiB/s | — |

Using unrounded rates and the historical DACS arithmetic mean **2.3747996 GiB/s**:

- **Versus Racer same-node warm:** **4.53 s shorter / 24.12% less streaming time / 31.79% higher throughput**.
- **Versus historical DACS same-node warm mean:** **68.06% higher throughput**. This compares one new-configuration startup with a historical multi-startup average, not two controlled averages.
- **Versus the immediately preceding DACS cold startup:** **29.03 s shorter / 67.07% less streaming time**; this primarily compares warm reuse with origin fill, not two identical cache states.

This observation exceeds the selected Racer same-node result and demonstrates a much faster warm startup under the new configuration. It does **not** establish a stable product advantage, prove the prior 2 GiB cap was the sole bottleneck, or isolate memory-limit and zero-copy effects: both settings changed together, page-cache conditions and runtime environments differ, and only one new warm startup was measured. Repeated controlled warm trials, one-setting-at-a-time comparisons and load-aligned disk/page-cache measurements would be needed for causal attribution.

The **December 12–14 averages remain unchanged**. Neither December 15 new-configuration startup is mixed into them; the historical Racer report comparison is not silently rewritten by this update.

### 23.6 Inspection and publication boundaries

Model UID, specification and container status/identity were unchanged across this read-only inspection. The model/cache were Ready with zero restarts; the CacheServer retained the earlier instance and existing data. Evidence came from existing logs, Pod/Cache specifications, cache metrics, selected environment variables, cgroup memory accounting and mount metadata.

This inspection and documentation update did **not** restart workloads, clear/prewarm cache, initiate inference, download model-weight payload or change cluster configuration. The earlier configuration update was separately authorized; this replacement startup already existed when inspected. Private kubeconfig, credentials and raw logs are not published. Section 22 remains the previous **cold** startup; this section is the distinct **warm replacement**.

## 24. Same-node warm cache: p5pjx 13:11 replacement startup (2026-12-15)

### 24.1 Identity and retained configuration

This is another **new Pod instance with the same name**, not a repeat inspection of section 23's startup. The model image is unchanged, and the same CacheServer instance and data remain in use.

| Item | Observed value |
|---|---|
| Model Pod | `default/qwen3-coder-30b-a3b-instruct-p5pjx-0` |
| New UID / creation | **`4488dbb3-8da0-4aed-8f2f-7edda6560e03` / 2026-12-15 13:11:42 UTC** |
| Container start / status | **13:11:53 UTC**, Running/Ready, **0 restarts** |
| Previous warm UID / creation | `bbcfa81a-3174-437e-8880-8b50b4df344c` / **12:15:17 UTC** |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID **`01a0a18b-845c-4a4a-ac31-9cfcc54aea62`**, running since **11:48:22 UTC**, Ready with **0 restarts** |
| Model and cache node | Both **`aks-wsa95e89588-38924014-vmss000000`** |
| Runtime and loader | Log identifies **vLLM 0.34.0**, `runai_streamer`, tensor parallel size **1** |
| CPU limit / workers | **24 / 24**, unchanged |
| Memory and zero-copy | **`memoryLimitMB: 0`**, runtime **`memory.max=max`**; **`CACHESERVER_USE_ZEROCOPY=1`**, unchanged |
| Storage backing | **`/dev/nvme0n1` → `/var/lib/ssd/cacheserver`**, ext4 |

See [section 23.2](#232-new-configuration-and-runtime-verification) for the new configuration YAML and its semantics. This inspection confirmed those settings remained active; it did not alter them.

### 24.2 Loading timeline and throughput

| Measurement | Result |
|---|---:|
| Exact logical model bytes | **61,066,575,656 bytes = 56.8726804629 GiB** |
| CPU-streaming completion log | **13:12:58.659 UTC** |
| RunAI CPU-streaming duration | **19.02 s** |
| Normalized logical throughput | **2.990151444 GiB/s → 2.99 GiB/s** |
| Complete model loading, logged at 13:13:00.395 UTC | **25.713490 s** |
| Subsequent engine init: profiling, KV-cache creation and warmup | **87.48 s**, including **34.90 s compilation** |

```text
[RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 19.02s, 3.0 GiB/s
Model loading took 56.93 GiB memory and 25.713490 seconds
```

As in the [Racer report](racer-test-result.md#summary), logical throughput is `61,066,575,656 / 1024^3 / 19.02`. The log's **3.0 GiB/s** is a coarser display, while the **56.93 GiB memory** metric is not the byte denominator. Streaming is contained within complete loading; compilation is contained within engine initialization. These are not four independent times to add together.

### 24.3 Source proof and server counter deltas

The final per-load summary at **13:12:58.665 UTC** records:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
ReadFile serviced: TotalBytes=61066575656
```

**All 7,538 recorded model reads came from CacheServer, with 0 Blob-provider payload reads.** The client discovered only `cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local`; its node matches the model Pod. Therefore this is **same-node warm reuse, not a cross-node peer load**. `RemoteCache` is an RPC access category, not proof of another node. Client `ZeroCopy` is a separate read-path counter, not an additional source to add to cache reads; zero Blob payload reads does not exclude Azure metadata/authentication traffic.

The retained server's counters, compared with the section 23 inspection, show:

| Server metric | Previous warm inspection | Current inspection | Delta |
|---|---:|---:|---:|
| Cache size (bytes) | 61,066,575,656 | 61,066,575,656 | **0** |
| Download request count | 7,782 | 15,336 | **7,554** |
| Download request-size sum (bytes) | 62,442,681,048 | 123,611,420,464 | **61,168,739,416** |
| Upload request count | 7,300 | 7,300 | **0** |
| Upload request-size sum (bytes) | 61,066,575,656 | 61,066,575,656 | **0** |

The unchanged cache size and upload counters corroborate retained warm data rather than another origin fill. Download deltas have the same size as the previous warm load's RPC accounting, but server counters are shared and cover the interval between inspections. The current model's periodic `cache_client_*` counter flush had **not yet appeared in the collected log**; missing counters are not measured zeros. Source classification relies on the explicit final per-load read statistics, endpoint/node identity and unchanged server upload counters, not an invented current-client/server match. RPC totals and logical-model bytes are different accounting layers and are not interchangeable throughput denominators.

### 24.4 NVMe versus page-cache limits

Actual NVMe backing and unlimited cgroup memory were verified again. At inspection, cgroup `memory.stat file` was **61,075,152,896 bytes ≈ 56.88 GiB**, compared with approximately **37.76 GiB** at the previous inspection. This is a **post-load file-cache charge**, not an exact model-residency measurement before loading. A larger later snapshot can reflect pages populated during the load and does not prove that the entire load came from memory or should have been faster.

No load-aligned physical disk, page-cache-hit or resource-contention measurements were captured. The defensible source description is **same-node, NVMe-backed warm CacheServer with possible page-cache service**. Neither an exact disk-versus-memory byte split nor a cause for the elapsed-time variation can be established. In particular, **2.99 GiB/s is logical CPU-streaming throughput, not a physical NVMe benchmark**.

### 24.5 Comparison with prior warm observations

| Observation | CPU streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| **This 13:11 DACS warm replacement** | **19.02 s** | **2.99 GiB/s** | **25.713490 s** |
| Previous 12:15 DACS warm replacement, same new configuration | 14.25 s | 3.99 GiB/s | 20.722869 s |
| Racer selected historical same-node warm observation | 18.78 s | 3.03 GiB/s | 25.076916 s |
| Historical DACS same-node warm mean, 5 December 13–14 startups | — | 2.37 GiB/s | — |

Comparisons use unrounded rates and the historical DACS arithmetic mean **2.3747996 GiB/s**:

- **Versus the previous DACS warm startup:** **4.77 s longer / 33.47% more streaming time / 25.08% lower throughput**; complete loading is **4.990621 s longer**.
- **Versus Racer same-node warm:** **0.24 s longer / 1.28% more streaming time / 1.26% lower throughput**; complete loading is **0.636574 s longer**. These single observations are close, not proof of equivalent performance under controlled conditions.
- **Versus the historical DACS warm mean:** **25.91% higher throughput**; one new-configuration observation is not a controlled comparison of averages.

The two new-configuration warm observations are **3.99 and 2.99 GiB/s**. The first is not a guaranteed steady rate, and the second alone does not establish a stable regression. Both used the same retained CacheServer, same node placement and active settings, with all model reads hitting cache and no new uploads. Thus a switch to Blob payload fallback or cross-node peer access does **not** explain the difference. Initial page-cache state, physical disk reads, CPU scheduling and other contention remain possible factors, not diagnosed causes. Controlled repeated warm trials and load-aligned telemetry are needed before attributing the variation or isolating the two configuration changes.

The December 12–14 averages remain **1.31 / 2.37 / 2.07 GiB/s**; the December 15 new-configuration startups stay separate. Sections 22 and 23 retain their historical startup evidence and conclusions scoped to those observations.

### 24.6 Read-only inspection and publication boundaries

Before/after checks verified unchanged model/cache UIDs, specifications and container states/identities during inspection. Both were Ready with zero restarts. This analysis and documentation update did **not** restart workloads, clear/prewarm cache, initiate inference, download model-weight payload or change cluster configuration. The replacement startup already existed when inspected. Private kubeconfig, credentials and raw logs are not published.

## 25. Same-node warm cache: p5pjx 13:25 replacement startup (2026-12-15)

### 25.1 Identity and retained configuration

This is the third inspected new-configuration warm startup, a **new Pod instance with the same name**, not a repeated measurement of the earlier instances in sections 23/24.

| Item | Observed value |
|---|---|
| Model Pod | `default/qwen3-coder-30b-a3b-instruct-p5pjx-0` |
| New UID / creation | **`fe81ac9e-9d6a-4768-93f7-e884c366d8dc` / 2026-12-15 13:25:42 UTC** |
| Container start / status | **13:25:53 UTC**, Running/Ready, **0 restarts** |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID **`01a0a18b-845c-4a4a-ac31-9cfcc54aea62`**, running since **11:48:22 UTC**, Ready with **0 restarts** |
| Model and cache node | Both **`aks-wsa95e89588-38924014-vmss000000`** |
| Runtime and loader | Log identifies **vLLM 0.34.0**, `runai_streamer`, tensor parallel size **1** |
| CPU limit / workers | **24 / 24**, unchanged |
| Memory and zero-copy | **`memoryLimitMB: 0`**, runtime **`memory.max=max`**; **`CACHESERVER_USE_ZEROCOPY=1`**, unchanged |
| Storage backing | **`/dev/nvme0n1` → `/var/lib/ssd/cacheserver`**, ext4 |

The settings from [section 23.2](#232-new-configuration-and-runtime-verification) remain active. The model image is unchanged, and the same CacheServer instance/data were retained; this inspection did not change configuration.

### 25.2 Loading speed and comparison

```text
13:27:02.273 UTC:
[RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 22.36s, 2.5 GiB/s

13:27:04.053 UTC:
Model loading took 56.93 GiB memory and 29.082518 seconds
```

Exact logical bytes remain **61,066,575,656 = 56.8726804629 GiB**. Following the [Racer methodology](racer-test-result.md#summary), `61,066,575,656 / 1024^3 / 22.36 = 2.543500915 GiB/s`, displayed as **2.54 GiB/s**. The log's **2.5 GiB/s** is coarser rounding; **56.93 GiB memory** is not the throughput denominator.

| Observation / Pod creation time (UTC) | CPU streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| DACS warm, **12:15:17** | 14.25 s | 3.99 GiB/s | 20.722869 s |
| DACS warm, **13:11:42** | 19.02 s | 2.99 GiB/s | 25.713490 s |
| **DACS warm, 13:25:42 — this startup** | **22.36 s** | **2.54 GiB/s** | **29.082518 s** |
| Racer selected historical same-node warm observation | 18.78 s | 3.03 GiB/s | 25.076916 s |

Subsequent engine initialization (profiling, KV-cache creation and warmup) took **88.55 s**, including **35.00 s compilation**. Streaming is contained within complete model loading, and compilation within engine initialization; do not add these nested measurements as independent phases.

Using unrounded throughput and the historical DACS same-node mean **2.3747996 GiB/s**:

- **Versus the preceding DACS warm startup:** **3.34 s longer / 17.56% more streaming time / 14.94% lower throughput**.
- **Versus Racer same-node warm:** **3.58 s longer / 19.06% more streaming time / 16.01% lower throughput**.
- **Versus the historical DACS same-node warm mean:** **7.10% higher throughput**; this compares a single new-configuration startup with a historical multi-startup average, not two controlled averages.

The three new-configuration warm observations remain separate from the December 12–14 averages (**1.31 / 2.37 / 2.07 GiB/s**). A slower third observation is neither proof of a stable product regression nor evidence that the first result is sustainable.

### 25.3 Source proof: same-node warm cache, not Blob or cross-node peer

The latest cumulative read summary in the collected log, at **13:27:00.492 UTC**, already covers the full logical model payload:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
ReadFile serviced: TotalBytes=61066575656
```

All **7,538 recorded model reads hit CacheServer**, with **0 Blob-provider payload reads**. Discovery selected only `cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local`, and model/cache node identities match. Thus this is **same-node warm reuse**, not remote-node peer loading. `RemoteCache` denotes RPC cache access; `ZeroCopy` is a separate read-path counter, not a third source to add to cache reads. Zero Blob payload reads does not imply zero Azure metadata/authentication traffic.

Server metrics compared with the section 24 inspection corroborate reuse without new cache population:

| Server metric | Previous warm inspection | Current inspection | Delta |
|---|---:|---:|---:|
| Cache size (bytes) | 61,066,575,656 | 61,066,575,656 | **0** |
| Download request count | 15,336 | 22,890 | **7,554** |
| Download request-size sum (bytes) | 123,611,420,464 | 184,780,159,880 | **61,168,739,416** |
| Upload request count | 7,300 | 7,300 | **0** |
| Upload request-size sum (bytes) | 61,066,575,656 | 61,066,575,656 | **0** |

These shared server counters cover the interval between inspections. The model's periodic `cache_client_*` flush had **not yet appeared in the collected log**, so no current-client/server counter match is asserted. Missing client counters are not measured zeros. Source classification rests on the explicit per-load model-read summary, cache endpoint/node identities and unchanged server uploads. RPC counters are a different accounting layer and must not replace the exact logical-model byte denominator.

### 25.4 NVMe, page-cache and variability limits

The backing NVMe mount, unlimited cgroup memory and server zero-copy environment were verified again. At inspection, cgroup `memory.stat file` was **57,936,109,568 bytes ≈ 53.96 GiB**. This post-load charge indicates substantial retained file cache; it does not measure pre-load model residency, the loading interval's cache-hit rate, or an exact physical NVMe-versus-memory byte split.

The three startup rates **3.99 → 2.99 → 2.54 GiB/s** were observed with the same retained CacheServer, same node placement and unchanged active settings. Every recorded model read hit cache and no new uploads appeared in the compared intervals. Therefore a switch to Blob payload fallback or cross-node peer access does **not** explain the slowdown. Initial page-cache state, physical NVMe reads, CPU scheduling/throttling, client-side work and other contention are possible factors, **not established causes**.

No load-aligned block-device, page-cache or resource-contention measurements were captured. A subsequent authorized investigation should collect synchronized NVMe read bytes/latency, CacheServer CPU throttling, node memory pressure and pre/post-load page-cache accounting during repeated warm trials. This report does not attribute the variation to either memory-limit removal or zero-copy in isolation, and **2.54 GiB/s is logical CPU-streaming throughput, not physical NVMe bandwidth**.

### 25.5 Read-only inspection and publication boundaries

Before/after checks verified unchanged model/cache UIDs, specifications and container states/identities during inspection. Both were Ready with zero restarts. This analysis and documentation update did **not** restart workloads, clear/prewarm cache, initiate inference, download model-weight payload or change cluster configuration. The replacement startup already existed when inspected. Historical sections 22–24 retain their separate startup evidence and observation-specific conclusions. Private kubeconfig, credentials and raw logs are not published.

## 26. Same-node warm cache: p5pjx 13:39 replacement startup (2026-12-15)

### 26.1 Identity and retained configuration

This is the fourth inspected new-configuration warm startup, a **new Pod instance with the same name**, not another measurement of the earlier instances in sections 23–25.

| Item | Observed value |
|---|---|
| Model Pod | `default/qwen3-coder-30b-a3b-instruct-p5pjx-0` |
| New UID / creation | **`ac2420d4-5ddf-4a5f-bff8-0fe10109b5a7` / 2026-12-15 13:39:39 UTC** |
| Container start / status | **13:39:50 UTC**, Running/Ready, **0 restarts** |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID **`01a0a18b-845c-4a4a-ac31-9cfcc54aea62`**, running since **11:48:22 UTC**, Ready with **0 restarts** |
| Model and cache node | Both **`aks-wsa95e89588-38924014-vmss000000`** |
| Runtime and loader | Log identifies **vLLM 0.34.0**, `runai_streamer`, tensor parallel size **1** |
| CPU limit / workers | **24 / 24**, unchanged |
| Memory and zero-copy | **`memoryLimitMB: 0`**, runtime **`memory.max=max`**; **`CACHESERVER_USE_ZEROCOPY=1`**, unchanged |
| Storage backing | **`/dev/nvme0n1` → `/var/lib/ssd/cacheserver`**, ext4 |

The settings from [section 23.2](#232-new-configuration-and-runtime-verification) remain active. The model image is unchanged, and the same CacheServer instance/data were retained; this inspection did not change configuration.

### 26.2 Loading speed and four-startup comparison

```text
13:40:58.132 UTC:
[RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 20.9s, 2.7 GiB/s

13:40:59.908 UTC:
Model loading took 56.93 GiB memory and 27.509555 seconds
```

Exact logical bytes remain **61,066,575,656 = 56.8726804629 GiB**. Following the [Racer methodology](racer-test-result.md#summary), `61,066,575,656 / 1024^3 / 20.9 = 2.721180883 GiB/s`, displayed as **2.72 GiB/s**. The tables format the logged **20.9 s** as **20.90 s** for consistency, not additional timing precision. The log's **2.7 GiB/s** is coarser rounding; **56.93 GiB memory** is not the throughput denominator.

| Observation / Pod creation time (UTC) | CPU streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| DACS warm, **12:15:17** | 14.25 s | 3.99 GiB/s | 20.722869 s |
| DACS warm, **13:11:42** | 19.02 s | 2.99 GiB/s | 25.713490 s |
| DACS warm, **13:25:42** | 22.36 s | 2.54 GiB/s | 29.082518 s |
| **DACS warm, 13:39:39 — this startup** | **20.90 s** | **2.72 GiB/s** | **27.509555 s** |
| Racer selected historical same-node warm observation | 18.78 s | 3.03 GiB/s | 25.076916 s |

Subsequent engine initialization (profiling, KV-cache creation and warmup) took **88.93 s**, including **35.08 s compilation**. Streaming is contained within complete model loading, and compilation within engine initialization; do not sum these nested measurements as independent phases.

Using unrounded throughput and the historical DACS same-node arithmetic mean **2.3747996 GiB/s**:

- **Versus the preceding DACS warm startup:** **1.46 s shorter / 6.53% less streaming time / 6.99% higher throughput**.
- **Versus Racer same-node warm:** **2.12 s longer / 11.29% more streaming time / 10.14% lower throughput**.
- **Versus the historical DACS same-node warm mean:** **14.59% higher throughput**; one new-configuration startup is not a controlled comparison of averages.

The fourth startup partially recovered from the third. The four results **3.99 → 2.99 → 2.54 → 2.72 GiB/s** show variability, not monotonic degradation, a guaranteed 3.99 GiB/s rate, or an established cause. The December 12–14 averages remain **1.31 / 2.37 / 2.07 GiB/s**; these new-configuration observations stay separate.

### 26.3 Source proof and server counter deltas

The latest cumulative read summary in the collected log, at **13:40:57.836 UTC**, covers the full logical model payload:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
ReadFile serviced: TotalBytes=61066575656
```

All **7,538 recorded model reads hit CacheServer**, with **0 Blob-provider payload reads**. Discovery selected only `cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local`, and model/cache node identities match. This is **same-node warm reuse, not a remote-node peer load**. `RemoteCache` is an RPC access category; `ZeroCopy` is a separate read-path counter, not an additional data source. Zero Blob payload reads does not exclude Azure metadata/authentication traffic.

Server metrics compared with the section 25 inspection corroborate retained data without new uploads:

| Server metric | Previous warm inspection | Current inspection | Delta |
|---|---:|---:|---:|
| Cache size (bytes) | 61,066,575,656 | 61,066,575,656 | **0** |
| Download request count | 22,890 | 30,444 | **7,554** |
| Download request-size sum (bytes) | 184,780,159,880 | 245,948,899,296 | **61,168,739,416** |
| Upload request count | 7,300 | 7,300 | **0** |
| Upload request-size sum (bytes) | 61,066,575,656 | 61,066,575,656 | **0** |

These shared server counters cover the interval between inspections. The model's periodic `cache_client_*` flush had **not yet appeared in the collected log**; missing counters are not measured zeros, and no current-client/server counter match is asserted. Source classification relies on the explicit per-load model-read summary, cache endpoint/node identities and unchanged server uploads. RPC counters are a different accounting layer and do not replace the exact logical-model byte denominator.

### 26.4 NVMe, page-cache and interpretation limits

Actual NVMe backing, unlimited cgroup memory and the server zero-copy environment were verified again. At inspection, cgroup `memory.stat file` was **60,512,628,736 bytes ≈ 56.36 GiB**. This is a **post-load file-cache charge**, not a measurement of pre-load model residency or an exact disk-versus-memory byte split. Data served by this NVMe-backed CacheServer can come from Linux page cache or physical NVMe reads; **2.72 GiB/s is logical CPU-streaming throughput, not physical NVMe bandwidth**.

The four startups retained the same cache, node placement and active settings; all recorded model reads hit cache, with no new server uploads in the compared intervals. A change to Blob payload fallback or cross-node peer access therefore does not explain the variation. Initial page-cache state, physical disk reads, CPU scheduling/throttling, client-side work and other contention remain possible factors, not diagnosed causes. No load-aligned physical I/O or resource-contention measurements were captured, so this observation cannot isolate the effects of removing the memory cap or enabling zero-copy. Controlled repeated trials with synchronized disk, CPU and memory telemetry remain necessary for causal attribution.

### 26.5 Read-only inspection and publication boundaries

Before/after checks verified unchanged model/cache UIDs, specifications and container states/identities during inspection. Both were Ready with zero restarts. This analysis and documentation update did **not** restart workloads, clear/prewarm cache, initiate inference, download model-weight payload or change cluster configuration. The replacement startup already existed when inspected. Sections 22–25 retain separate historical startup evidence and observation-specific conclusions. Private kubeconfig, credentials and raw logs are not published.

## 27. Same-node warm cache: p5pjx 13:54 replacement startup (2026-12-15)

### 27.1 Identity and retained configuration

This is the fifth inspected new-configuration warm startup, a **new Pod instance with the same name**, not another measurement of the earlier instances in sections 23–26.

| Item | Observed value |
|---|---|
| Model Pod | `default/qwen3-coder-30b-a3b-instruct-p5pjx-0` |
| New UID / creation | **`9830d79c-3c6b-4a9c-92ce-23d197d914e5` / 2026-12-15 13:54:19 UTC** |
| Container start / status | **13:54:30 UTC**, Running/Ready, **0 restarts** |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID **`01a0a18b-845c-4a4a-ac31-9cfcc54aea62`**, running since **11:48:22 UTC**, Ready with **0 restarts** |
| Model and cache node | Both **`aks-wsa95e89588-38924014-vmss000000`** |
| Runtime and loader | Log identifies **vLLM 0.34.0**, `runai_streamer`, tensor parallel size **1** |
| CPU limit / workers | **24 / 24**, unchanged |
| Memory and zero-copy | **`memoryLimitMB: 0`**, runtime **`memory.max=max`**; **`CACHESERVER_USE_ZEROCOPY=1`**, unchanged |
| Storage backing | **`/dev/nvme0n1` → `/var/lib/ssd/cacheserver`**, ext4 |

The settings from [section 23.2](#232-new-configuration-and-runtime-verification) remain active. The model image is unchanged, and the same CacheServer instance/data were retained; this inspection did not change configuration.

### 27.2 Loading speed and five-startup comparison

```text
13:55:37.362 UTC:
[RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 20.7s, 2.7 GiB/s

13:55:39.120 UTC:
Model loading took 56.93 GiB memory and 27.269919 seconds
```

Exact logical bytes remain **61,066,575,656 = 56.8726804629 GiB**. Following the [Racer methodology](racer-test-result.md#summary), `61,066,575,656 / 1024^3 / 20.7 = 2.747472486 GiB/s`, displayed as **2.75 GiB/s**. The tables format the logged **20.7 s** as **20.70 s** for consistency, not additional timing precision. The log's **2.7 GiB/s** is coarser rounding; **56.93 GiB memory** is not the throughput denominator.

| Observation / Pod creation time (UTC) | CPU streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| DACS warm, **12:15:17** | 14.25 s | 3.99 GiB/s | 20.722869 s |
| DACS warm, **13:11:42** | 19.02 s | 2.99 GiB/s | 25.713490 s |
| DACS warm, **13:25:42** | 22.36 s | 2.54 GiB/s | 29.082518 s |
| DACS warm, **13:39:39** | 20.90 s | 2.72 GiB/s | 27.509555 s |
| **DACS warm, 13:54:19 — this startup** | **20.70 s** | **2.75 GiB/s** | **27.269919 s** |
| Racer selected historical same-node warm observation | 18.78 s | 3.03 GiB/s | 25.076916 s |

Subsequent engine initialization (profiling, KV-cache creation and warmup) took **89.09 s**, including **35.33 s compilation**. Streaming is contained within complete model loading, and compilation within engine initialization; do not sum these nested measurements as independent phases.

Using unrounded throughput and the historical DACS same-node arithmetic mean **2.3747996 GiB/s**:

- **Versus the preceding DACS warm startup:** **0.20 s shorter / 0.96% less streaming time / 0.97% higher throughput**.
- **Versus Racer same-node warm:** **1.92 s longer / 10.22% more streaming time / 9.28% lower throughput**.
- **Versus the historical DACS same-node warm mean:** **15.69% higher throughput**; one new-configuration startup is not a controlled comparison of averages.

The fifth startup is close to the fourth. The five results **3.99 → 2.99 → 2.54 → 2.72 → 2.75 GiB/s** do not establish a stable steady state, a guaranteed 3.99 GiB/s rate or a diagnosed cause for variation. The December 12–14 averages remain **1.31 / 2.37 / 2.07 GiB/s**; these new-configuration observations stay separate.

### 27.3 Source proof and server counter deltas

The latest cumulative read summary in the collected log, at **13:55:36.695 UTC**, covers the full logical model payload:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
ReadFile serviced: TotalBytes=61066575656
```

All **7,538 recorded model reads hit CacheServer**, with **0 Blob-provider payload reads**. Discovery selected only `cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local`, and model/cache node identities match. This is **same-node warm reuse, not a remote-node peer load**. `RemoteCache` is an RPC access category; `ZeroCopy` is a separate read-path counter, not an additional data source. Zero Blob payload reads does not exclude Azure metadata/authentication traffic.

Server metrics compared with the section 26 inspection corroborate retained data without new uploads:

| Server metric | Previous warm inspection | Current inspection | Delta |
|---|---:|---:|---:|
| Cache size (bytes) | 61,066,575,656 | 61,066,575,656 | **0** |
| Download request count | 30,444 | 37,998 | **7,554** |
| Download request-size sum (bytes) | 245,948,899,296 | 307,117,638,712 | **61,168,739,416** |
| Upload request count | 7,300 | 7,300 | **0** |
| Upload request-size sum (bytes) | 61,066,575,656 | 61,066,575,656 | **0** |

These shared server counters cover the interval between inspections. The model's periodic `cache_client_*` flush had **not yet appeared in the collected log**; missing counters are not measured zeros, and no current-client/server counter match is asserted. Source classification relies on the explicit per-load model-read summary, cache endpoint/node identities and unchanged server uploads. RPC counters are a different accounting layer and do not replace the exact logical-model byte denominator.

### 27.4 NVMe, page-cache and interpretation limits

Actual NVMe backing, unlimited cgroup memory and the server zero-copy environment were verified again. At inspection, cgroup `memory.stat file` was **60,442,456,064 bytes ≈ 56.29 GiB**. This is a **post-load file-cache charge**, not a measurement of pre-load model residency or an exact disk-versus-memory byte split. Data served by this NVMe-backed CacheServer can come from Linux page cache or physical NVMe reads; **2.75 GiB/s is logical CPU-streaming throughput, not physical NVMe bandwidth**.

All five startups retained the same cache, node placement and active settings; all recorded model reads hit cache, with no new server uploads in the compared intervals. A change to Blob payload fallback or cross-node peer access therefore does not explain the variation. Initial page-cache state, physical disk reads, CPU scheduling/throttling, client-side work and other contention remain possible factors, not diagnosed causes. No load-aligned physical I/O or resource-contention measurements were captured, so this observation cannot isolate the effects of removing the memory cap or enabling zero-copy. Controlled repeated trials with synchronized disk, CPU and memory telemetry remain necessary for causal attribution.

### 27.5 Read-only inspection and publication boundaries

Before/after checks verified unchanged model/cache UIDs, specifications and container states/identities during inspection. Both were Ready with zero restarts. This analysis and documentation update did **not** restart workloads, clear/prewarm cache, initiate inference, download model-weight payload or change cluster configuration. The replacement startup already existed when inspected. Sections 22–26 retain separate historical startup evidence and observation-specific conclusions. Private kubeconfig, credentials and raw logs are not published.

## 28. Same-node warm cache: p5pjx 14:21 replacement startup (2026-12-15)

### 28.1 Identity and retained configuration

This is the sixth inspected new-configuration warm startup, a **new Pod instance with the same name**, not another measurement of the earlier instances in sections 23–27.

| Item | Observed value |
|---|---|
| Model Pod | `default/qwen3-coder-30b-a3b-instruct-p5pjx-0` |
| New UID / creation | **`3bdb5a5b-b124-4e90-ab2e-6db136f5ae25` / 2026-12-15 14:21:26 UTC** |
| Container start / status | **14:21:37 UTC**, Running/Ready, **0 restarts** |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID **`01a0a18b-845c-4a4a-ac31-9cfcc54aea62`**, running since **11:48:22 UTC**, Ready with **0 restarts** |
| Model and cache node | Both **`aks-wsa95e89588-38924014-vmss000000`** |
| Runtime and loader | Log identifies **vLLM 0.34.0**, `runai_streamer`, tensor parallel size **1** |
| CPU limit / workers | **24 / 24**, unchanged |
| Memory and zero-copy | **`memoryLimitMB: 0`**, runtime **`memory.max=max`**; **`CACHESERVER_USE_ZEROCOPY=1`**, unchanged |
| Storage backing | **`/dev/nvme0n1` → `/var/lib/ssd/cacheserver`**, ext4 |

The settings from [section 23.2](#232-new-configuration-and-runtime-verification) remain active. The model image is unchanged, and the same CacheServer instance/data were retained; this inspection did not change configuration.

### 28.2 Loading speed and six-startup comparison

```text
14:22:40.439 UTC:
[RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 15.16s, 3.8 GiB/s

14:22:42.268 UTC:
Model loading took 56.93 GiB memory and 21.890779 seconds
```

Exact logical bytes remain **61,066,575,656 = 56.8726804629 GiB**. Following the [Racer methodology](racer-test-result.md#summary), `61,066,575,656 / 1024^3 / 15.16 = 3.751496073 GiB/s`, displayed as **3.75 GiB/s**. The log's **3.8 GiB/s** is coarser rounding; **56.93 GiB memory** is not the throughput denominator.

| Observation / Pod creation time (UTC) | CPU streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| DACS warm, **12:15:17** | 14.25 s | 3.99 GiB/s | 20.722869 s |
| DACS warm, **13:11:42** | 19.02 s | 2.99 GiB/s | 25.713490 s |
| DACS warm, **13:25:42** | 22.36 s | 2.54 GiB/s | 29.082518 s |
| DACS warm, **13:39:39** | 20.90 s | 2.72 GiB/s | 27.509555 s |
| DACS warm, **13:54:19** | 20.70 s | 2.75 GiB/s | 27.269919 s |
| **DACS warm, 14:21:26 — this startup** | **15.16 s** | **3.75 GiB/s** | **21.890779 s** |
| Racer selected historical same-node warm observation | 18.78 s | 3.03 GiB/s | 25.076916 s |

Subsequent engine initialization (profiling, KV-cache creation and warmup) took **89.23 s**, including **35.35 s compilation**. Streaming is contained within complete model loading, and compilation within engine initialization; do not sum these nested measurements as independent phases.

Using unrounded throughput and the historical DACS same-node arithmetic mean **2.3747996 GiB/s**:

- **Versus the preceding DACS warm startup:** **5.54 s shorter / 26.76% less streaming time / 36.54% higher throughput**.
- **Versus Racer same-node warm:** **3.62 s shorter / 19.28% less streaming time / 23.88% higher throughput**.
- **Versus the historical DACS same-node warm mean:** **57.97% higher throughput**; one new-configuration startup is not a controlled comparison of averages.

This is the second-fastest of the six new-configuration warm observations. The recovery to **3.75 GiB/s** means neither continuous degradation nor a steady approximately 2.7 GiB/s rate is established. The overall observed range remains **2.54–3.99 GiB/s**, not a guaranteed product-performance range. The December 12–14 averages remain **1.31 / 2.37 / 2.07 GiB/s**; these new-configuration observations stay separate.

### 28.3 Source proof and server counter deltas

The latest cumulative read summary in the collected log, at **14:22:35.323 UTC**, covers the full logical model payload:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
ReadFile serviced: TotalBytes=61066575656
```

All **7,538 recorded model reads hit CacheServer**, with **0 Blob-provider payload reads**. Discovery selected only `cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local`, and model/cache node identities match. This is **same-node warm reuse, not a remote-node peer load**. `RemoteCache` is an RPC access category; `ZeroCopy` is a separate read-path counter, not an additional data source. Zero Blob payload reads does not exclude Azure metadata/authentication traffic.

Server metrics compared with the section 27 inspection corroborate retained data without new uploads:

| Server metric | Previous warm inspection | Current inspection | Delta |
|---|---:|---:|---:|
| Cache size (bytes) | 61,066,575,656 | 61,066,575,656 | **0** |
| Download request count | 37,998 | 45,552 | **7,554** |
| Download request-size sum (bytes) | 307,117,638,712 | 368,286,378,128 | **61,168,739,416** |
| Upload request count | 7,300 | 7,300 | **0** |
| Upload request-size sum (bytes) | 61,066,575,656 | 61,066,575,656 | **0** |

These shared server counters cover the interval between inspections. The model's periodic `cache_client_*` flush had **not yet appeared in the collected log**; missing counters are not measured zeros, and no current-client/server counter match is asserted. Source classification relies on the explicit per-load model-read summary, cache endpoint/node identities and unchanged server uploads. RPC counters are a different accounting layer and do not replace the exact logical-model byte denominator.

### 28.4 NVMe, page-cache and interpretation limits

Actual NVMe backing, unlimited cgroup memory and the server zero-copy environment were verified again. At inspection, cgroup `memory.stat file` was **60,398,968,832 bytes ≈ 56.25 GiB**. This is a **post-load file-cache charge**, not a measurement of pre-load model residency or an exact disk-versus-memory byte split. Data served by this NVMe-backed CacheServer can come from Linux page cache or physical NVMe reads; **3.75 GiB/s is logical CPU-streaming throughput, not physical NVMe bandwidth**.

All six startups retained the same cache, node placement and active settings; all recorded model reads hit cache, with no new server uploads in the compared intervals. A change to Blob payload fallback or cross-node peer access therefore does not explain the variation. Initial page-cache state, physical disk reads, CPU scheduling/throttling, client-side work and other contention remain possible factors, not diagnosed causes. No load-aligned physical I/O or resource-contention measurements were captured, so this observation cannot isolate the effects of removing the memory cap or enabling zero-copy. Controlled repeated trials with synchronized disk, CPU and memory telemetry remain necessary for causal attribution.

### 28.5 Read-only inspection and publication boundaries

Before/after checks verified unchanged model/cache UIDs, specifications and container states/identities during inspection. Both were Ready with zero restarts. This analysis and documentation update did **not** restart workloads, clear/prewarm cache, initiate inference, download model-weight payload or change cluster configuration. The replacement startup already existed when inspected. Sections 22–27 retain separate historical startup evidence and observation-specific conclusions. Private kubeconfig, credentials and raw logs are not published.


## 29. Same-node warm cache: p5pjx 14:38 replacement startup (2026-12-15)

### 29.1 Identity and retained configuration

This is the **seventh inspected new-configuration warm startup**, a new Pod instance with the same name, not a remeasurement of the 14:21 startup in section 28.

| Item | Observed value |
|---|---|
| Model Pod | `default/qwen3-coder-30b-a3b-instruct-p5pjx-0` |
| New UID / creation | **`a9123f96-5d44-4549-9d7d-91d7d87d11fc` / 2026-12-15 14:38:04 UTC** |
| Container start / Ready | **14:38:15 / 14:42:07 UTC**, **0 restarts** |
| Previous model UID | `3bdb5a5b-b124-4e90-ab2e-6db136f5ae25` (14:21:26 startup, section 28) |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID **`01a0a18b-845c-4a4a-ac31-9cfcc54aea62`**, running since **11:48:22 UTC**, Ready with **0 restarts** |
| Model and cache node | Both **`aks-wsa95e89588-38924014-vmss000000`** |
| CPU limit / workers | **24 / 24**, runtime CPU quota **`2400000 100000`** |
| Memory and zero-copy | **`memoryLimitMB: 0`**, runtime **`memory.max=max`**; **`CACHESERVER_USE_ZEROCOPY=1`** |
| Storage backing | **`/dev/nvme0n1` → `/var/lib/ssd/cacheserver`**, ext4, `rw,noatime` |

The [section 23.2 settings](#232-new-configuration-and-runtime-verification) remain active. Compared with the previous startup, the model specification differs only in the generated service-account volume name and its references; the cache specification is unchanged. The retained cache was already populated before this startup.

### 29.2 Loading speed and seven-startup comparison

Selected current-startup measurements (UTC):

```text
14:39:17.783889871:
[RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 15.51s, 3.7 GiB/s

14:39:19.579324866:
Model loading took 56.93 GiB memory and 22.340813 seconds
```

The current startup's **ReadFile serviced `TotalBytes=61066575656`** independently confirms the exact logical denominator, matching the previously verified 16-shard model size. Following the [Racer methodology](racer-test-result.md#summary), **61,066,575,656 / 2^30 / 15.51 = 3.666839 GiB/s**. This is logical CPU-streaming throughput, not physical NVMe bandwidth. The log's **3.7 GiB/s** is rounded; **56.93 GiB memory** is model memory usage, not file size. Using the full **22.340813 s** loading interval instead yields **2.545685 GiB/s**, a distinct metric.

| Observation / Pod creation time (UTC) | CPU streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| DACS warm, **12:15:17** | 14.25 s | 3.991065 GiB/s | 20.722869 s |
| DACS warm, **13:11:42** | 19.02 s | 2.990151 GiB/s | 25.713490 s |
| DACS warm, **13:25:42** | 22.36 s | 2.543501 GiB/s | 29.082518 s |
| DACS warm, **13:39:39** | 20.90 s | 2.721181 GiB/s | 27.509555 s |
| DACS warm, **13:54:19** | 20.70 s | 2.747472 GiB/s | 27.269919 s |
| DACS warm, **14:21:26** | 15.16 s | 3.751496 GiB/s | 21.890779 s |
| **DACS warm, 14:38:04 — this startup** | **15.51 s** | **3.666839 GiB/s** | **22.340813 s** |
| Racer selected historical same-node warm observation | 18.78 s | 3.028364 GiB/s | 25.076916 s |

Using unrounded throughput and the historical DACS same-node arithmetic mean **2.3747996 GiB/s**:

- **Versus the preceding DACS warm startup:** **0.35 s longer / 2.31% more streaming time / 2.26% lower throughput**. Full loading is **0.450034 s longer**. One small repeat difference is not evidence of a meaningful regression.
- **Versus Racer same-node warm:** **3.27 s shorter / 17.41% less streaming time / 21.08% higher throughput**. Full loading is **2.736103 s shorter**.
- **Versus the historical DACS same-node warm mean:** **54.41% higher throughput**; one new-configuration startup is not a controlled comparison of averages.

This is the third-fastest of seven warm observations, close to the preceding startup. Their observed range remains **2.54–3.99 GiB/s**; it is not a guaranteed range or stable steady-state result. The December 12–14 averages remain **1.31 / 2.37 / 2.07 GiB/s**, excluding all seven new-configuration warm observations. Racer and DACS results are separate historical observations, **not a controlled causal benchmark**.

Subsequent engine initialization took **88.70 s**, including **35.39 s compilation**. The already-configured startup benchmark reported **71.4 s**; the observer did **not** trigger it. Main-container-start-to-Ready was **232 s**, and Pod-creation-to-Ready was **243 s**. These readiness intervals are not weight-streaming latency. Streaming is contained within complete loading, and compilation within engine initialization; do not sum nested measurements as independent phases.

### 29.3 Source proof and server counter deltas

The current log's cumulative read summary at **14:39:12.297 UTC** covers the full logical payload:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
ReadFile serviced: TotalBytes=61066575656
```

Discovery found exactly **one** endpoint, `cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local` (`nServerNodes=1`), colocated with the model. All **7,538 recorded model reads used the same-node warm CacheServer**, with **0 recorded Blob-provider payload reads**. `RemoteCache` means client-to-CacheServer access, **not cross-node placement**. `ZeroCopy` and `SubChunk` are read-path counters, not additional data sources or physical-byte shares; zero Blob payload reads does not exclude provider initialization, authentication or metadata traffic.

Server metrics compared with the section 28 inspection:

| Server metric | Previous warm inspection | Current inspection | Delta |
|---|---:|---:|---:|
| Cache size (bytes) | 61,066,575,656 | 61,066,575,656 | **0** |
| Download request count | 45,552 | 53,106 | **7,554** |
| Download request-size sum (bytes) | 368,286,378,128 | 429,455,117,544 | **61,168,739,416** |
| Upload request count | 7,300 | 7,300 | **0** |
| Upload request-size sum (bytes) | 61,066,575,656 | 61,066,575,656 | **0** |

The unchanged cache occupancy/uploads and increased downloads corroborate another retained-cache startup without new recorded origin filling. These shared counters cover the broader interval between inspections, not an isolated per-load network trace. Downloaded RPC bytes slightly exceed logical weight bytes; they do not replace the exact serviced-byte denominator.

### 29.4 NVMe, page-cache and interpretation limits

Actual NVMe backing, unlimited cgroup memory, 24 CPU/workers and server zero-copy were reverified. Post-load `memory.stat file` was **59,589,320,704 bytes = 55.496880 GiB**. This is cgroup file-backed memory accounting, **not** the load-time page-cache hit ratio or a physical-disk/page-cache byte split. CacheServer process lifetime I/O has no matching earlier process baseline for this comparison, so it cannot establish this startup's physical disk-read volume.

All seven startups retained the same cache, node placement and active settings; all recorded model reads hit cache, with no new server uploads in the compared intervals. Neither a switch to Blob payload fallback nor cross-node peer access explains their variation. Initial page-cache state, physical reads, CPU scheduling/throttling, client work and contention remain possible factors, not diagnosed causes. No load-aligned physical I/O or resource-contention measurements isolate the effects of unlimited memory or server zero-copy. Controlled repeated trials with synchronized disk, CPU and memory telemetry would be needed for causal attribution.

### 29.5 Read-only inspection and publication boundaries

Before/after checks verified unchanged model/cache UIDs, full specifications and container states/identities during inspection; both were Ready with zero restarts. The replacement startup and its startup benchmark already existed when inspected. This analysis and documentation update did **not** restart workloads, clear/prewarm cache, initiate inference, fetch model-weight payload, run a new benchmark or change cluster configuration. Sections 22–28 remain historical evidence with observation-specific conclusions. Only sanitized analysis is published; kubeconfig, credentials, SAS URLs and private raw logs are excluded.

## 30. Same-node cold fill: 9chqj on a new GPU node (2026-12-16)

### 30.1 Pod identity and measurement boundaries

The read-only December 16 inspection initially requested `qwen3-coder-30b-a3b-instruct-p5pjx-0`, but **that Pod no longer existed**. The current same-model Pod was **`default/qwen3-coder-30b-a3b-instruct-9chqj-0`**, UID `e07eaaee-832e-42af-916a-4f5bec714c63`. These are **9chqj results, not another p5pjx warm repetition**. Section 29 remains the last saved p5pjx observation, not a current live result.

| Boundary / configuration | Observed value |
|---|---|
| Pod created | **2026-12-16 02:16:06 UTC** |
| Main container started / Ready | **02:17:44 / 02:21:59 UTC** |
| Main-start-to-Ready / creation-to-Ready | **255 / 353 s** |
| Model and CacheServer node | Both on `aks-wse525cd531-90352675-vmss000000` |
| GPU node creation / SKU | **02:14:31 UTC** / `Standard_NC24ads_A100_v4` |
| CacheServer | `kaito-workspace/cache-sample-0`, UID `b7dc438b-68d9-4ce2-9504-f5cf904cf43e`; current container started **02:16:46 UTC** |
| Runtime / loader / chunk size | **vLLM 0.34.0**, `runai_streamer`, **8 MiB** |
| DACS client / server images | `mcr.microsoft.com/dacs/runai-dacs-client:v0.1.0` / `mcr.microsoft.com/dacs/cache-server:v0.1.0` |
| CacheServer CPU limit / workers | **24 / 24** |
| CacheServer memory / zero-copy setting | `memoryLimitMB: 0`, runtime `memory.max=max`; `CACHESERVER_USE_ZEROCOPY=1` |

Both Pods were Ready with zero container restarts. Model/cache UIDs, specs and container statuses were unchanged between the inspection's before/after captures. Node placement and container-start timestamps, rather than the CacheServer object's older creation timestamp, identify the active instance and cache conditions.

### 30.2 Loading speed

Current logs report:

```text
02:19:14.551  Overall time to stream 56.9 GiB of all files to cpu: 43.53s, 1.3 GiB/s
02:19:14.730  ReadFile serviced stats: TotalReads=7538 TotalBytes=61066575656
02:19:16.570  Model loading took 56.93 GiB memory and 50.424765 seconds
02:20:43.028  init engine (profile, create kv cache, warmup model) took 86.42 s (compilation: 34.48 s)
```

The **current serviced-byte counter independently confirms** the numerator, not merely a historical model-size assumption:

```text
61,066,575,656 bytes / 1024^3 = 56.872680463 GiB
56.872680463 GiB / 43.53 s   = 1.306516896 GiB/s
```

Thus CPU streaming is **43.53 s / 1.306517 GiB/s**, and complete vLLM model loading is **50.424765 s**. Engine initialization is a subsequent interval; its **34.48 s compilation is included in 86.42 s**, not an additional term. Ready latency also includes other startup stages. None of these intervals is pure physical NVMe bandwidth or an isolated Blob network benchmark.

### 30.3 Weight source: Blob-dominant cold fill, not warm NVMe or a cross-node peer

**Origin configuration:** an Azure Blob `az://<container>/Qwen/Qwen3-Coder-30B-A3B-Instruct` model path, the configured Azure Storage account, and an SDK Blob endpoint under `blob.core.windows.net` agree. The weights were not downloaded directly from Hugging Face. Account/container identifiers and all credentials are omitted here.

At **02:16:46**, the server explicitly logged:

```text
Snapshot enabled but no snapshot found, will start with empty cache
```

The model client discovered exactly **one server**, `cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local`, colocated with the model. Final model-read statistics were:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=224 RemoteClient=7314 ZeroCopy=0 SubChunk=361
```

- **7,314 / 7,538 = 97.03% of chunk reads** used the Blob provider (`RemoteClient`).
- **224 / 7,538 = 2.97% of chunk reads** used the same-node CacheServer (`RemoteCache`).
- These are **chunk-count shares, not exact byte-source percentages**. `RemoteCache` names a client API path, not cross-node placement.
- The sole discovered server and observed placement provide **no evidence of cross-node peer delivery**.
- Server zero-copy was configured/enabled, but the **client's observed `ZeroCopy` count was 0**. Configuration alone is not proof of measured zero-copy use or benefit.

Client counters flushed for **02:18:31–02:33:31 UTC**, and the current server metrics, corroborate the cold-fill path:

| Counter | Client | CacheServer |
|---|---:|---:|
| Successful cache downloads / hits | **224** | **224** |
| Bytes downloaded from cache | **1,270,296,552** (~1.18 GiB) | **1,270,296,552** |
| Upload requests / successful uploads | **7,300** | **7,300** |
| Bytes uploaded into cache | **61,066,575,656** | **61,066,575,656** |
| Cache download requests / misses | **7,554 / 7,330** | Different server status/retry accounting; not a one-to-one miss count |
| Post-load cache occupancy | — | **61,066,575,656 bytes** |

API request counters, chunk-read counters, retries and logical model bytes have different units; do not force their totals to match or derive exact Blob byte fractions by subtraction. Server metrics are process-lifetime observations and the client flush is a broader window than streaming, not a synchronized per-load network trace. Nevertheless, the empty-cache startup, final Blob-dominant read counters and matching full-model-sized uploads strongly establish **Blob-origin fill with limited same-node reuse**.

The effective path was **Blob → model-side DACS client → RunAI/vLLM**, with **asynchronous upload to the same-node NVMe-backed CacheServer** and some reads hitting already-filled cache ranges. **A full cache after loading does not mean the startup was warm.**

### 30.4 NVMe backing versus page-cache service

The current mount is **`/dev/nvme0n1[/ssd0]` → `/var/lib/ssd/cacheserver`, ext4, `rw,noatime`**. The server cache root is `/var/lib/ssd/cacheserver/cache-sample/cache`. This is **DACS filesystem-backed NVMe**, not Racer's raw-device backend.

Post-load observations:

- Cgroup file-backed memory: **61,071,851,520 bytes (~56.88 GiB)**; hard memory limit `max`.
- Actual `CacheServer` process **PID 12** lifetime I/O: **`read_bytes=0`**, **`write_bytes=61,121,019,904`**.
- Cache occupancy: **61,066,575,656 bytes**, matching the logical model payload.

These observations are consistent with **cold-fill writes and page-cache reuse**, not a model streamed predominantly from preexisting physical NVMe contents. Process I/O and post-load memory accounting are not a device trace or a precise per-load disk/memory split. The server also logged **upload fsync disabled**; matching cache occupancy/upload bytes do not independently prove crash-durable persistence or guarantee a fully warm future startup.

### 30.5 Scenario-matched Racer comparison and historical p5pjx boundary

Use the [Racer report's origin-fill observation](racer-test-result.md#34-december-8-model0-startup-4070-second-origin-fill-dominant-streaming) as the closest scenario, not its warm-cache rows:

| Observation | Cache scenario | Streaming | Logical throughput | Complete model loading |
|---|---|---:|---:|---:|
| **Current DACS 9chqj, Dec 16** | **Blob-dominant, same-node cold fill** | **43.53 s** | **1.306517 GiB/s** | **50.424765 s** |
| Racer, Dec 8 | Origin-fill dominant | 40.70 s | 1.397363 GiB/s | 47.805247 s |
| Last saved DACS p5pjx, Dec 15 ([section 29](#29-same-node-warm-cache-p5pjx-1438-replacement-startup-2026-12-15)) | Same-node warm; all recorded reads from cache | 15.51 s | 3.666839 GiB/s | 22.340813 s |

Relative to Racer's origin-fill result, current DACS streaming is **2.83 s longer / 6.95% more time / 6.50% lower throughput**, and complete loading is **2.619518 s longer**. Compared with the historical DACS cold mean of **1.3075 GiB/s**, current throughput differs by only **−0.075%**. Percentages use unrounded rates; elapsed-time and throughput percentages are distinct.

These are separate startup observations, **not a controlled A/B test**. Racer's selected cold observation had only partial durable cache persistence; DACS's full-model-sized cache occupancy is not itself a durability guarantee either. Software/configuration, timing and persistence conditions differ. The historical **1.31 / 2.37 / 2.07 GiB/s** cohort averages remain unchanged; this unlimited-memory/server-zero-copy observation is reported separately.

Racer's **18.78 s same-node warm** and **26.79 s peer-dominant warm** results describe different cache conditions. Likewise, current 9chqj's **43.53 s** versus historical p5pjx's **15.51 s** compares **cold fill with warm reuse**, not a diagnosed DACS warm-cache performance regression.

### 30.6 Inspection scope

This was inspection of an existing startup, not an observer-triggered benchmark. No cluster mutations, Pod restarts, cache clearing, model-payload diagnostic reads, inference calls or new performance tests were performed. Evidence includes before/after Pod snapshots, node metadata, Cache CR, model/server logs, client counters, server metrics, discovery configuration, mount information, cgroup accounting and actual CacheServer process I/O. Raw evidence and credentials remain private; only sanitized findings are published.

## 31. Same-node warm cache: 9chqj replacement startup (2026-12-16)

### 31.1 A new Pod startup, not another inspection of the cold load

The current `default/qwen3-coder-30b-a3b-instruct-9chqj-0` has UID **`0c985d03-e67b-4f54-ab1e-d6f1a41c864f`**, different from section 30's cold-load UID `e07eaaee-832e-42af-916a-4f5bec714c63`. The December 16 06:56 UTC request inspected this already-running replacement, not a newly triggered benchmark.

| Boundary / configuration | Observed value |
|---|---|
| Pod created | **2026-12-16 05:26:18 UTC** |
| Main container started / Ready | **05:26:29 / 05:30:20 UTC** |
| Main-start-to-Ready / creation-to-Ready | **231 / 242 s** |
| Model and CacheServer node | Both on `aks-wse525cd531-90352675-vmss000000` |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID `b7dc438b-68d9-4ce2-9504-f5cf904cf43e`; same container running since **02:16:46 UTC** |
| Model image / runtime | `hariazstortest.azurecr.io/kaito-base:1ea0b2b32985cb0b` / **vLLM 0.34.0** |
| CacheServer CPU limit / workers | **24 / 24** |
| CacheServer memory / zero-copy | `memory.max=max`; `CACHESERVER_USE_ZEROCOPY=1` |

Both Pods were Ready with zero container restarts. Before/after inspection captures had unchanged UIDs, specs and container statuses. The retained cache's UID and container identity also match the earlier cold-load inspection; the model Pod changed, not the serving CacheServer instance.

### 31.2 Loading speed and exact numerator

Current logs report:

```text
05:27:25.855  ReadFile serviced stats: TotalReads=7538 TotalBytes=61066575656
05:27:30.558  Overall time to stream 56.9 GiB of all files to cpu: 14.74s, 3.9 GiB/s
05:27:32.214  Model loading took 56.93 GiB memory and 21.214753 seconds
05:29:00.776  init engine (profile, create kv cache, warmup model) took 88.52 s (compilation: 35.34 s)
```

The current serviced-byte log independently confirms **61,066,575,656 bytes = 56.872680463 GiB**, yielding:

```text
56.872680463 GiB / 14.74 s = 3.858390805 GiB/s
```

CPU streaming is therefore **14.74 s / 3.858391 GiB/s**; complete model loading is **21.214753 s**. Subsequent engine initialization takes **88.52 s**, already including **35.34 s** compilation. Ready latency includes additional startup work and the existing automatically configured startup benchmark. The observer did not initiate that benchmark. Streaming, full loading, Ready latency and physical disk bandwidth are different measurements.

### 31.3 All recorded weight reads from the same-node cache

The final model-read statistics were:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
```

**All 7,538 recorded model chunk reads used CacheServer; none used the Blob provider's weight-payload path.** The client discovered only `cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local`, with `nServerNodes=1`; model and cache are colocated. This is **same-node warm reuse, not cross-node peer delivery**. `RemoteCache` denotes the client/server API path, not physical remoteness. The zero-copy read counter is now **7,032**, versus **0** during section 30's cold load; these counters are not physical-byte source fractions.

The same-server metrics changed as follows since the earlier cold-load inspection:

| Counter | Previous inspection | Current inspection | Delta |
|---|---:|---:|---:|
| Successful cache download requests | 224 | 7,778 | **+7,554** |
| Cache download bytes | 1,270,296,552 | 62,439,035,968 | **+61,168,739,416** |
| Successful cache upload requests | 7,300 | 7,300 | **0** |
| Cache upload bytes | 61,066,575,656 | 61,066,575,656 | **0** |
| Cache occupancy bytes | 61,066,575,656 | 61,066,575,656 | **0** |

The replacement model process's own **05:27:15–05:42:15 UTC** flush independently reports **7,554 cache hits / 7,554 download requests**, and **61,168,739,416 downloaded bytes**: an exact match to the server's download deltas. Unchanged uploads and cache occupancy corroborate reuse without new recorded origin filling. API request counts/bytes and model chunk counts/logical bytes differ in scope; do not treat their differences as an exact network-overhead measurement. The server delta covers the broader interval between inspections, not an instrumented isolated loading window.

The configured durable origin remains **Azure Blob Storage**, with model prefix `Qwen/Qwen3-Coder-30B-A3B-Instruct`, but it is **not the recorded weight-payload source for this startup**. This does not assert zero Blob authentication or metadata traffic. The active path is **same-node CacheServer → model-side DACS client → RunAI/vLLM**.

### 31.4 NVMe backing is confirmed; physical NVMe throughput is not

The active mount remains **`/dev/nvme0n1[/ssd0]` → `/var/lib/ssd/cacheserver`**, **ext4, `rw,noatime`**, with cache root `/var/lib/ssd/cacheserver/cache-sample/cache`. Thus this is a **filesystem-backed NVMe cache**, which can serve data through Linux page cache; it is not Racer's raw-device backend.

For the actual `CacheServer` process **PID 12**, the captured `read_bytes` counter changed from **0** to **98,795,520 bytes**, only **94.21875 MiB** across the broader inspection interval. Current cgroup file-backed memory is **38,212,661,248 bytes (~35.59 GiB)**, with unlimited container memory. These observations support substantial **page-cache service**, rather than a complete 56.87 GiB model read from physical NVMe during this startup.

**Limits:** the process-I/O delta is not a block-device trace or a synchronized per-load disk-byte measurement; the interval includes other activity, and post-load file-backed memory is not a load-time hit ratio. Do not infer an exact memory/disk percentage or label **3.858391 GiB/s** as pure physical NVMe bandwidth. The defensible conclusion is **same-node warm NVMe-backed cache with strong evidence of page-cache participation**. Memory-limit and zero-copy effects are not independently isolated.

### 31.5 Comparison with Racer and earlier DACS observations

The appropriate [Racer reference is same-node warm cache](racer-test-result.md#31-model0-0208-load-historical-recheck-at-0344-2026-12-07), not its cold-origin or cross-node-peer result:

| Observation | Scenario | Streaming | Logical throughput | Complete model loading |
|---|---|---:|---:|---:|
| **Current DACS 9chqj replacement** | **Same-node warm** | **14.74 s** | **3.858391 GiB/s** | **21.214753 s** |
| Racer same-node reference | Same-node warm | 18.78 s | 3.028364 GiB/s | 25.076916 s |
| Earlier same-name DACS 9chqj ([section 30](#30-same-node-cold-fill-9chqj-on-a-new-gpu-node-2026-12-16)) | Blob-dominant cold fill | 43.53 s | 1.306517 GiB/s | 50.424765 s |
| Last p5pjx warm observation ([section 29](#29-same-node-warm-cache-p5pjx-1438-replacement-startup-2026-12-15)) | Same-node warm, different node/cache instance | 15.51 s | 3.666839 GiB/s | 22.340813 s |

- Versus Racer same-node warm: **4.04 s shorter streaming / 21.51% less time / 27.41% higher throughput**; complete loading is **3.862163 s shorter**.
- Versus the preceding same-name cold load: **66.14% less streaming time / 2.953× throughput**. This is a **cold-to-warm cache-state comparison**, not a controlled optimization or regression test.
- Versus the historical DACS same-node warm mean of **2.3747996 GiB/s**: **62.47% higher throughput**, but a different configuration cohort. Historical averages remain unchanged.
- Versus the last p5pjx warm observation: **4.96% less streaming time**, on a different node/cache instance. The earlier **14.25 s / 3.991065 GiB/s** p5pjx observation remains faster; this is not a new record or proof of a stable rate.

Comparisons use unrounded normalized rates and are **separate observations, not controlled A/B evidence**. The seven December 15 p5pjx warm startups retained one cache, while this December 16 9chqj warm startup reused a different cache filled by section 30. Do not pool them as eight repetitions on one unchanged server. This result is excluded from the December 12–14 cohort averages.

### 31.6 Read-only evidence scope

Evidence consists of current model/server logs, client counters, the retained server's before/after metrics, Pod identity/status captures, discovery, mount details, cgroup accounting and actual CacheServer process I/O. No cluster mutation, restart, cache clearing, model-payload diagnostic read, inference call or new benchmark was performed. Sections 3–30 remain historical records. Only sanitized findings are published; credentials, account/container identifiers and private raw evidence are excluded.

## 32. Cross-node warm cache: 8bcrb startup (2026-12-16)

### 32.1 Identity, placement and configuration

The December 16 12:09 UTC request inspected **`default/qwen3-coder-30b-a3b-instruct-8bcrb-0`**, UID **`5e66e29e-bc78-4ef1-84ec-2d59901a9112`**. This was an already-running startup, not an observer-triggered benchmark.

**Publication correction:** original raw Pod snapshots and logs establish the identity/times below, superseding incorrect UID, model-node, absolute-time and engine-initialization details in the initial chat summary. Streaming **25.74 s**, complete loading **32.065093 s** and peer-source findings remain unchanged. The actual Racer section 29 reports **33.026847 s** complete loading and zero observed origin fills; the initial chat's full-loading reference and partial-Blob-fallback description were incorrect. A publication-time read-only check found a **different same-name Pod**, UID `c356fdab-2fb5-41bb-a71d-6dfd0e400b9a`, created **12:25:15 UTC**. That later startup is not the measurement published in this section and is not counted here.

| Boundary / configuration | Observed value |
|---|---|
| Pod created | **2026-12-16 07:05:09 UTC** |
| Main container started / Ready | **07:06:46 / 07:10:41 UTC** |
| Main-start-to-Ready / creation-to-Ready | **235 / 332 s** |
| Model node | **`aks-ws6930bf543-18938914-vmss000000`**, created **07:03:25 UTC**, `Standard_NC24ads_A100_v4` |
| CacheServer node | **`aks-wse525cd531-90352675-vmss000000`**, a different node |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID `b7dc438b-68d9-4ce2-9504-f5cf904cf43e`; same container running since **02:16:46 UTC** |
| Model runtime | **vLLM 0.34.0** |
| CacheServer CPU limit / workers | **24 / 24** |
| CacheServer memory / zero-copy setting | `memory.max=max`; `CACHESERVER_USE_ZEROCOPY=1` |

Both model and cache were Ready, with zero main-container restarts; their UIDs, specs and container statuses were unchanged between inspection captures. Cache UID and container identity also match the earlier section 31 capture. The new model node does **not** mean the serving cache was empty: the existing cache was retained on the other node.

### 32.2 Loading speed

Current model logs report:

```text
07:07:58.448  Overall time to stream 56.9 GiB of all files to cpu: 25.74s, 2.2 GiB/s
07:08:00.121  Model loading took 56.93 GiB memory and 32.065093 seconds
```

The current `ReadFile serviced` log independently confirms **61,066,575,656 bytes**, giving:

```text
61,066,575,656 / 1024^3 = 56.872680463 GiB
56.872680463 / 25.74   = 2.209505846 GiB/s
```

Thus CPU streaming is **25.74 s / 2.209506 GiB/s**, and complete model loading is **32.065093 s**. Subsequent engine initialization took **82.60 s**, including **33.43 s** compilation. The creation-to-main interval is **97 s**; Ready timing additionally includes other startup work and the existing automatically configured benchmark, which the observer did not initiate. Streaming throughput is not pure network bandwidth, physical NVMe bandwidth or total Pod startup speed.

### 32.3 Direct source: a cross-node peer, with no recorded Blob weight fallback

The final model-read statistics were:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
```

All **7,538 recorded model chunk reads** used CacheServer. The client discovered only **`cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local`**, with `nServerNodes=1`; the topology above proves that this server is **remote from the model node**. Therefore this is **cross-node peer warm-cache delivery**, not same-node NVMe reuse. `RemoteCache` alone would not establish locality, but discovery plus placement does.

The current client's **07:07:32–07:22:32 UTC** counter flush reports **7,554 cache hits / 7,554 download requests**, **61,168,739,416 downloaded bytes**. Every reported download request was a hit; the unchanged server upload counters below establish no new recorded cache uploads (the client flush does not print separate zero-valued miss/upload counters). The retained server's metrics changed from the earlier section 31 capture as follows:

| Counter | Previous inspection | Current inspection | Delta |
|---|---:|---:|---:|
| Successful cache download requests | 7,778 | 15,332 | **+7,554** |
| Cache download bytes | 62,439,035,968 | 123,607,775,384 | **+61,168,739,416** |
| Successful cache upload requests | 7,300 | 7,300 | **0** |
| Cache upload bytes | 61,066,575,656 | 61,066,575,656 | **0** |
| Cache occupancy bytes | 61,066,575,656 | 61,066,575,656 | **0** |

The new client's downloads match the server increments **exactly**, while uploads and cache occupancy remain unchanged. This corroborates reuse of already-cached model weights, not a new Blob-origin fill. Server deltas span the broader inspection interval, not an isolated network trace; API request counts/bytes differ in scope from model chunk counts/logical payload bytes.

The configured durable origin remains **Azure Blob Storage**, prefix `Qwen/Qwen3-Coder-30B-A3B-Instruct`. It is **not the recorded weight-payload source for this startup**; this statement does not exclude authentication or metadata requests. The model Pod also includes an `lmcache-mp-server` init-sidecar component, but that name alone does not establish the weight source: the RunAI/DACS counters and discovered CacheServer identify the path here.

```text
Peer node: NVMe-backed CacheServer, with Linux page cache
    → cross-node network → model-side DACS client → RunAI Streamer → vLLM
```

### 32.4 NVMe and page-cache evidence on the peer

The peer's active backing remains **`/dev/nvme0n1[/ssd0]` → `/var/lib/ssd/cacheserver`**, **ext4, `rw,noatime`**, with cache root `/var/lib/ssd/cacheserver/cache-sample/cache`. “Peer delivery” and “NVMe-backed cache” are not competing explanations: the former identifies the model's direct source; the latter identifies storage behind that source.

- Actual CacheServer **PID 12** `read_bytes`: **98,795,520 → 22,958,411,776 bytes**, a **22,859,616,256-byte (~21.29 GiB)** increase since the earlier inspection.
- Current cgroup file-backed memory: **61,073,977,344 bytes (~56.88 GiB)**, with unlimited container memory.
- The client recorded **7,032 zero-copy reads**; this does **not** imply no network transfer.

Physical storage reads occurred during that broader interval, and substantial file-backed memory remained at inspection time. However, **the entire 21.29 GiB delta cannot be attributed to this startup**, nor can post-load memory accounting establish a precise load-time hit ratio. No synchronized per-load disk trace was captured. Report this as **cross-node delivery from an NVMe-backed warm peer with page-cache participation**, not an exact NVMe/RAM split or **2.21 GiB/s pure physical-disk bandwidth**.

### 32.5 Racer comparison and earlier DACS observations

Use the [Racer peer-dominant observation](racer-test-result.md) as the closest topology reference:

| Observation | Scenario | Streaming | Logical throughput | Complete model loading |
|---|---|---:|---:|---:|
| **Current DACS 8bcrb** | **Cross-node peer; all recorded model chunks from cache** | **25.74 s** | **2.209506 GiB/s** | **32.065093 s** |
| Racer peer reference | Remote warm-NVMe peer dominant; zero observed origin fills | 26.79 s | 2.122907 GiB/s | 33.026847 s |
| DACS 9chqj replacement ([section 31](#31-same-node-warm-cache-9chqj-replacement-startup-2026-12-16)) | Same-node warm, same retained cache | 14.74 s | 3.858391 GiB/s | 21.214753 s |
| Earlier DACS 9chqj ([section 30](#30-same-node-cold-fill-9chqj-on-a-new-gpu-node-2026-12-16)) | Blob-dominant cold fill | 43.53 s | 1.306517 GiB/s | 50.424765 s |

- Versus Racer peer: **1.05 s shorter streaming / 3.92% less time / 4.08% higher throughput**; complete loading is **0.961754 s shorter**.
- **Attribution and implementation differ:** Racer section 29 records **3,732 peer / 40 disk / 92 memory hits**, with peer hits **96.584% of those hit counters**, and zero observed new origin fills. These are not model-chunk counters or measured byte fractions. Current DACS records all model chunk reads from its remote cache. Different runtimes, cache implementations, nodes and broad-window counters mean this is **not a controlled A/B test or proof of product-wide superiority**.
- Versus the preceding DACS same-node warm startup: **74.63% more streaming time / 42.74% lower throughput**. Model nodes, timing and physical-read/page-cache state differ, so the entire gap cannot be assigned to pure network overhead.
- Versus the earlier DACS cold startup: **40.87% less streaming time**, comparing warm peer reuse with Blob-origin fill.
- Versus the historical DACS cross-node mean **2.0725 GiB/s**: **6.61% higher throughput**, but a different memory/zero-copy configuration cohort. This row remains excluded from the historical **1.31 / 2.37 / 2.07 GiB/s** averages.

Percentages use unrounded rates; elapsed-time and throughput percentages are distinct. These remain individual observed startups, not guarantees of stable performance or isolated effects of memory/zero-copy settings.

### 32.6 Inspection scope

No cluster mutation, restart, cache clearing, model-payload diagnostic read, inference call or new benchmark was performed. Evidence includes before/after Pod identity/status, node metadata, model/server logs, client counters, retained-server metric deltas, discovery, mount information, cgroup accounting and actual CacheServer process I/O. Sections 3–31 remain historical records. Only sanitized findings are published; credentials, storage account/container identifiers and private raw evidence are excluded.

## 33. Cross-node warm cache: 8bcrb replacement startup (2026-12-16)

### 33.1 Current Pod identity and timing

This observation is the replacement **`default/qwen3-coder-30b-a3b-instruct-8bcrb-0`**, UID **`c356fdab-2fb5-41bb-a71d-6dfd0e400b9a`**, inspected for the December 16 13:25 UTC request. It is not section 32's earlier UID `5e66e29e-bc78-4ef1-84ec-2d59901a9112`. Exact timestamps below come from the current raw Pod snapshot and logs, not the earlier publication-time summary.

| Boundary / configuration | Observed value |
|---|---|
| Pod created | **2026-12-16 12:25:15 UTC** |
| Main container started / Ready | **12:25:26 / 12:29:17 UTC** |
| Main-start-to-Ready / creation-to-Ready | **231 / 242 s** |
| Model node | **`aks-ws6930bf543-18938914-vmss000000`** |
| CacheServer node | **`aks-wse525cd531-90352675-vmss000000`**, a different node |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID `b7dc438b-68d9-4ce2-9504-f5cf904cf43e`; same container since **02:16:46 UTC** |
| Runtime | **vLLM 0.34.0** |
| CacheServer CPU limit / workers | **24 / 24** |
| CacheServer memory / zero-copy | `memory.max=max`; `CACHESERVER_USE_ZEROCOPY=1` |

Model and cache were Ready with zero main-container restarts. Before/after inspection UIDs, specs and container statuses were unchanged; the cache identity/container also match the previous observation. The observer did not cause the Pod replacement or initiate a benchmark.

### 33.2 Loading speed

Current raw logs report:

```text
12:26:36.127  Overall time to stream 56.9 GiB of all files to cpu: 25.73s, 2.2 GiB/s
12:26:36.133  ReadFile serviced stats: TotalReads=7538 TotalBytes=61066575656
12:26:37.736  Model loading took 56.93 GiB memory and 32.106287 seconds
12:28:00.655  init engine (profile, create kv cache, warmup model) took 82.89 s (compilation: 32.79 s)
```

The current serviced-byte numerator is **61,066,575,656 bytes = 56.872680463 GiB**, yielding **56.872680463 / 25.73 = 2.210364573 GiB/s**. Streaming is **25.73 s**, complete model loading **32.106287 s**, and subsequent engine initialization **82.89 s**, including compilation **32.79 s**. Ready latency includes other startup stages and the existing automatic benchmark. These are different boundaries; do not add streaming to full loading or compilation to engine initialization again.

### 33.3 All recorded weight reads from the remote peer

Final model-read statistics:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
```

The client discovered **one server**, `cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local`. Its placement on the other node, combined with **7,538 RemoteCache / 0 RemoteClient** reads, establishes **cross-node peer warm-cache delivery**, not model-local NVMe delivery or recorded Blob weight fallback. `ZeroCopy=7032` does not mean network transfer was avoided.

The new model process's **12:26:10.420–12:41:10.420 UTC** counter interval reports **7,554 cache hits / 7,554 download requests**, and **61,168,739,416 downloaded bytes**. The same server's metrics relative to the preceding section 32 inspection are:

| Counter | Previous inspection | Current inspection | Delta |
|---|---:|---:|---:|
| Successful cache download requests | 15,332 | 22,886 | **+7,554** |
| Cache download bytes | 123,607,775,384 | 184,776,514,800 | **+61,168,739,416** |
| Successful cache upload requests | 7,300 | 7,300 | **0** |
| Cache upload bytes | 61,066,575,656 | 61,066,575,656 | **0** |
| Cache occupancy bytes | 61,066,575,656 | 61,066,575,656 | **0** |

Client downloads and server increments agree exactly. Uploads and occupancy did not increase, corroborating reuse without new recorded origin filling. The client flush does not explicitly print zero-valued upload/miss counters: use hit/request equality and server deltas, rather than inventing printed zero counters. API requests/bytes differ from model chunk counts/logical payload bytes; the broader server-observation interval is not a synchronized network trace.

The durable origin remains **Azure Blob Storage**, prefix `Qwen/Qwen3-Coder-30B-A3B-Instruct`, but it is not the recorded weight-payload source for this startup. Authentication or metadata traffic is not excluded by this conclusion.

### 33.4 Strong page-cache evidence, despite NVMe backing

The peer cache remains **`/dev/nvme0n1[/ssd0]` → `/var/lib/ssd/cacheserver`**, **ext4, `rw,noatime`**, with root `/var/lib/ssd/cacheserver/cache-sample/cache`.

Actual CacheServer **PID 12** `read_bytes` is **22,958,411,776 bytes**, **unchanged from the previous capture**, despite serving the additional approximately **56.97 GiB** of cache API download bytes. Current cgroup file-backed memory is **61,073,977,344 bytes (~56.88 GiB)**; `file_dirty=0` and `file_writeback=0` at inspection.

This strongly supports **page-cache-served peer delivery**, not a complete physical NVMe reread during this startup:

```text
Peer Linux page cache for NVMe-backed model files
    → CacheServer → cross-node network → DACS client → RunAI/vLLM
```

The observation is a process-I/O comparison across a broader interval, not per-request block tracing. It does not prove zero I/O by every process/device, an exact RAM/disk percentage, or saturation of the network. The **2.210365 GiB/s** value is end-to-end logical streaming throughput, not physical disk or wire bandwidth. Zero-copy configuration and counters do not isolate that feature's performance effect.

### 33.5 Comparison with the preceding run and Racer

| Observation | Scenario | Streaming | Logical throughput | Complete model loading |
|---|---|---:|---:|---:|
| **Current 8bcrb replacement** | **Cross-node peer, strong page-cache-service evidence** | **25.73 s** | **2.210365 GiB/s** | **32.106287 s** |
| Previous 8bcrb ([section 32](#32-cross-node-warm-cache-8bcrb-startup-2026-12-16)) | Cross-node warm peer | 25.74 s | 2.209506 GiB/s | 32.065093 s |
| Racer section 29 ([reference](racer-test-result.md)) | Remote warm raw-NVMe peer dominant | 26.79 s | 2.122907 GiB/s | 33.026847 s |
| Earlier DACS 9chqj ([section 31](#31-same-node-warm-cache-9chqj-replacement-startup-2026-12-16)) | Same-node warm | 14.74 s | 3.858391 GiB/s | 21.214753 s |

- Versus the preceding peer run: streaming **0.01 s shorter / 0.03885% less time**, throughput **0.03887% higher**, and full loading **0.041194 s longer**. Essentially the same observed performance; two observations are not statistical proof of long-term stability.
- Versus Racer peer: streaming **1.06 s shorter / 3.96% less time / 4.12% higher throughput**; full loading **0.920560 s shorter**.
- Racer's actual section 29 records **3,732 peer / 40 disk / 92 memory hits**, with peer hits **96.584% of those counters**, and **zero observed new origin fills**. It is **not** a 26% Blob-fallback run. Those hit counters are not DACS model-chunk counts or measured source-byte fractions. Racer's peer has physical raw-NVMe read evidence, while this DACS run has strong page-cache-service evidence; different runtimes/cache implementations and sampling boundaries preclude a controlled equal-condition A/B conclusion.
- Versus earlier same-node DACS: **74.56% more streaming time / 42.71% lower throughput**. Placement, timing and cache conditions vary; do not attribute the entire gap to pure network overhead.

Historical December 12–14 cohort averages remain unchanged. This unlimited-memory/server-zero-copy-configured observation is listed separately; no averaging across cohorts or causal claim about either setting is made.

### 33.6 Inspection scope

No cluster mutation, restart, cache clearing, model-payload diagnostic read, inference call or new benchmark was performed. Evidence includes current raw model logs, client counters, retained-server metric/I/O deltas, discovery, mount/cgroup data and before/after Pod snapshots. Sections 3–32 remain historical records. Only sanitized findings are published; credentials, storage account/container identifiers and private raw evidence are excluded.

## 34. Cross-node warm cache: 8bcrb third startup (2026-12-16)

### 34.1 Identity and timing

The December 16 13:53 UTC inspection found another replacement **`default/qwen3-coder-30b-a3b-instruct-8bcrb-0`**, UID **`8798e19d-7bfc-40f9-b75e-4910fdd6da0a`**. This is a new startup, not another measurement of section 33's UID `c356fdab-2fb5-41bb-a71d-6dfd0e400b9a`.

| Boundary / configuration | Observed value |
|---|---|
| Pod created | **2026-12-16 13:35:46 UTC** |
| Main container started / Ready | **13:35:57 / 13:39:48 UTC** |
| Main-start-to-Ready / creation-to-Ready | **231 / 242 s** |
| Model node | **`aks-ws6930bf543-18938914-vmss000000`** |
| CacheServer node | **`aks-wse525cd531-90352675-vmss000000`**, a different node |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID `b7dc438b-68d9-4ce2-9504-f5cf904cf43e`; same container since **02:16:46 UTC** |
| Runtime | **vLLM 0.34.0** |
| CacheServer CPU limit / workers | **24 / 24** |
| CacheServer memory / zero-copy | `memory.max=max`; `CACHESERVER_USE_ZEROCOPY=1` |

Before/after Pod UIDs, specs and container statuses were unchanged; model/cache were Ready with zero main-container restarts. The cache UID/container match the preceding inspection. Neither the replacement nor the existing automatic startup benchmark was initiated by the observer.

### 34.2 Loading speed

Current raw logs:

```text
13:37:07.586  Overall time to stream 56.9 GiB of all files to cpu: 25.74s, 2.2 GiB/s
13:37:07.589  ReadFile serviced stats: TotalReads=7538 TotalBytes=61066575656
13:37:09.216  Model loading took 56.93 GiB memory and 32.079839 seconds
13:38:32.712  init engine (profile, create kv cache, warmup model) took 83.46 s (compilation: 33.15 s)
```

The current serviced-byte numerator independently confirms **61,066,575,656 bytes = 56.872680463 GiB**. Dividing by **25.74 s** gives **2.209505845 GiB/s**, rounded to **2.209506 GiB/s**. Complete model loading is **32.079839 s**. Engine initialization follows model loading and includes its **33.15 s** compilation interval; neither streaming nor compilation should be added twice. Ready latency includes other startup stages. Streaming is logical end-to-end throughput, not physical NVMe or wire bandwidth.

### 34.3 Source: all recorded model reads from the remote peer

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
```

The client discovered **one server**, `cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local`. Its placement on the other node and **7,538 RemoteCache / 0 RemoteClient** reads establish **cross-node peer warm-cache delivery**, not model-local NVMe or recorded Blob weight fallback. The **7,032 zero-copy reads** do not eliminate cross-node network transfer.

The new model client's **13:36:41.871–13:51:41.871 UTC** flush reports **7,554 hits / 7,554 download requests**, and **61,168,739,416 downloaded bytes**. The retained server changed as follows since section 33's capture:

| Counter | Previous inspection | Current inspection | Delta |
|---|---:|---:|---:|
| Successful cache download requests | 22,886 | 30,440 | **+7,554** |
| Cache download bytes | 184,776,514,800 | 245,945,254,216 | **+61,168,739,416** |
| Successful cache upload requests | 7,300 | 7,300 | **0** |
| Cache upload bytes | 61,066,575,656 | 61,066,575,656 | **0** |
| Cache occupancy bytes | 61,066,575,656 | 61,066,575,656 | **0** |

Client downloads and server increments agree exactly; unchanged uploads/occupancy support reuse without new recorded origin filling. The client flush does not print explicit zero-valued upload/miss counters. API requests/bytes, model chunks/logical bytes and the broad server-observation interval have different scopes, not a single per-load network accounting identity.

The configured durable origin remains **Azure Blob Storage**, prefix `Qwen/Qwen3-Coder-30B-A3B-Instruct`. The origin URI identifies the model, not this startup's observed payload source; authentication and metadata calls are not excluded by the no-weight-fallback conclusion.

### 34.4 Peer NVMe backing versus page-cache service

Peer backing is still **`/dev/nvme0n1[/ssd0]` → `/var/lib/ssd/cacheserver`**, **ext4, `rw,noatime`**, with root `/var/lib/ssd/cacheserver/cache-sample/cache`.

Actual CacheServer **PID 12** `read_bytes` stayed at **22,958,411,776 bytes**, a **zero increase** since the previous capture, despite the additional approximately **56.97 GiB** of cache API download bytes. Current cgroup file-backed memory is **61,073,977,344 bytes (~56.88 GiB)**; `file_dirty=0` and `file_writeback=0` at inspection.

This is strong evidence for **peer page-cache service behind the NVMe-backed cache**, not a complete physical NVMe reread. The path is **peer file page cache → CacheServer → cross-node network → model-side DACS client → RunAI/vLLM**. Process counters across a broader interval are not per-request block tracing, an exact source-byte split, proof of zero I/O on every device/process, or proof that the network is saturated. No isolated zero-copy or memory-limit performance effect is claimed.

### 34.5 Three observed peer startups and Racer reference

| Observation | Streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| 8bcrb created 07:05:09 ([section 32](#32-cross-node-warm-cache-8bcrb-startup-2026-12-16)) | 25.74 s | 2.209506 GiB/s | 32.065093 s |
| 8bcrb created 12:25:15 ([section 33](#33-cross-node-warm-cache-8bcrb-replacement-startup-2026-12-16)) | 25.73 s | 2.210365 GiB/s | 32.106287 s |
| **Current 8bcrb created 13:35:46** | **25.74 s** | **2.209506 GiB/s** | **32.079839 s** |
| Racer remote warm-NVMe peer reference ([section 29](racer-test-result.md)) | 26.79 s | 2.122907 GiB/s | 33.026847 s |

- The three DACS streaming observations are **25.74 / 25.73 / 25.74 s**: arithmetic mean **25.736667 s**, observed range **0.01 s** at the log's reported precision. This is descriptive repeatability, not statistical proof of long-term stability or a guaranteed rate.
- Versus the preceding DACS startup: streaming **0.01 s longer / 0.03887% more time**, throughput **0.03885% lower**, and complete loading **0.026448 s shorter**; effectively similar observations.
- Versus Racer: streaming **1.05 s shorter / 3.92% less time / 4.08% higher throughput**, and complete loading **0.947008 s shorter**. Percentages use unrounded normalized rates.
- Racer's actual section 29 records **3,732 peer / 40 disk / 92 memory hits**, **96.584% peer by those hit counters**, and **zero observed new origin fills**. This is not a partial-Blob-fallback reference. These counters are not DACS model-chunk counts or measured source-byte fractions. Racer has remote raw-NVMe physical-read evidence, whereas this DACS startup has strong page-cache-service evidence; differing runtimes/cache implementations and sampling boundaries preclude an equal-condition A/B claim.

All three December 16 peer results remain separate from the historical December 12–14 cohort. Historical averages are unchanged; the descriptive three-run mean above is not substituted into them.

### 34.6 Inspection scope

No cluster mutation, restart, cache clearing, model-payload diagnostic read, inference call or new benchmark was performed. Evidence includes current raw model logs, client counters, retained-server metric/I/O deltas, discovery, mount/cgroup data and before/after Pod snapshots. Sections 3–33 remain historical records. Only sanitized findings are published; credentials, storage account/container identifiers and private raw evidence are excluded.

## 35. Cross-node warm cache: 8bcrb fourth startup (2026-12-16)

### 35.1 Identity and timing

The December 16 14:16 UTC inspection observed a new **`default/qwen3-coder-30b-a3b-instruct-8bcrb-0`**, UID **`2ee0e6bd-fc2d-4279-9136-c7d10ce2d5ed`**, distinct from section 34's UID `8798e19d-7bfc-40f9-b75e-4910fdd6da0a`.

| Boundary / configuration | Observed value |
|---|---|
| Pod created | **2026-12-16 14:11:58 UTC** |
| Main container started / Ready | **14:12:09 / 14:16:00 UTC** |
| Main-start-to-Ready / creation-to-Ready | **231 / 242 s** |
| Model node | **`aks-ws6930bf543-18938914-vmss000000`** |
| CacheServer node | **`aks-wse525cd531-90352675-vmss000000`**, a different node |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID `b7dc438b-68d9-4ce2-9504-f5cf904cf43e`; same container since **02:16:46 UTC** |
| Runtime | **vLLM 0.34.0** |
| CacheServer CPU limit / workers | **24 / 24** |
| CacheServer memory / zero-copy | `memory.max=max`; `CACHESERVER_USE_ZEROCOPY=1` |

Before/after UIDs, specs and container statuses were unchanged; model/cache were Ready with zero main-container restarts. Cache UID/container match the preceding inspection. The observer did not cause this replacement or initiate the existing automatic startup benchmark.

### 35.2 Loading speed

Current raw logs:

```text
14:13:21.248  Overall time to stream 56.9 GiB of all files to cpu: 25.73s, 2.2 GiB/s
14:13:21.251  ReadFile serviced stats: TotalReads=7538 TotalBytes=61066575656
14:13:22.919  Model loading took 56.93 GiB memory and 31.956375 seconds
```

The current serviced-byte numerator confirms **61,066,575,656 bytes = 56.872680463 GiB**, yielding **56.872680463 / 25.73 = 2.210364573 GiB/s**, rounded to **2.210365 GiB/s**. Complete model loading is **31.956375 s**; subsequent engine initialization is **83.46 s**, including **33.34 s** compilation. Streaming, full loading, engine initialization and Ready latency are different boundaries; do not double-count included intervals. Logical streaming throughput is not physical NVMe or wire bandwidth.

### 35.3 Peer source and the current evidence boundary

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
```

The client discovered **one server**, `cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local`. The different model/cache nodes plus **7,538 RemoteCache / 0 RemoteClient** reads establish **cross-node peer warm-cache delivery**, not model-local NVMe or recorded Blob weight fallback. The **7,032 zero-copy reads** do not eliminate cross-node transfer.

The retained CacheServer's metrics relative to the preceding section 34 capture are:

| Counter | Previous inspection | Current inspection | Delta |
|---|---:|---:|---:|
| Successful cache download requests | 30,440 | 37,994 | **+7,554** |
| Cache download bytes | 245,945,254,216 | 307,113,993,632 | **+61,168,739,416** |
| Successful cache upload requests | 7,300 | 7,300 | **0** |
| Cache upload bytes | 61,066,575,656 | 61,066,575,656 | **0** |
| Cache occupancy bytes | 61,066,575,656 | 61,066,575,656 | **0** |

**Unlike the preceding captures, the current model log had not yet emitted its periodic `cache_client_*` counter flush.** Thus there is no independently observed current-client 7,554-hit/API-byte total to match against the server. Do not copy previous-run client counters into this run or claim a completed dual-sided periodic-counter match. The current final model-chunk statistics and server download increments, with unchanged uploads/occupancy, nevertheless corroborate peer reuse without new recorded origin filling. The server increment equals prior runs' API volume, but covers a broader observation interval, not a synchronized per-load trace. API requests/bytes differ in scope from model chunks/logical bytes.

The durable origin remains **Azure Blob Storage**, prefix `Qwen/Qwen3-Coder-30B-A3B-Instruct`. The URI is the configured source identifier, not this startup's observed weight-payload path; authentication and metadata requests are not excluded by this conclusion.

### 35.4 Peer page-cache service behind NVMe backing

The peer still mounts **`/dev/nvme0n1[/ssd0]` → `/var/lib/ssd/cacheserver`**, **ext4, `rw,noatime`**, with root `/var/lib/ssd/cacheserver/cache-sample/cache`.

Actual CacheServer **PID 12** `read_bytes` remains **22,958,411,776 bytes**, **zero increase** since the previous capture, while server cache downloads increased by approximately **56.97 GiB**. Current cgroup file-backed memory is **61,073,977,344 bytes (~56.88 GiB)**. At inspection `file_dirty=12,288 bytes` and `file_writeback=0`; process `write_bytes=61,278,359,552`. Therefore this is **not** a claim of no writes or zero total disk activity.

The evidence strongly supports **peer page-cache service**, rather than a complete physical NVMe reread: **peer file page cache → CacheServer → cross-node network → DACS client → RunAI/vLLM**. Process counters across the broader interval do not establish an exact per-request source-byte split, zero I/O on all devices/processes or a network bandwidth ceiling. No isolated zero-copy or memory-limit performance effect is claimed.

### 35.5 Four peer observations and Racer comparison

| Observation | Streaming | Logical throughput | Complete model loading |
|---|---:|---:|---:|
| 8bcrb created 07:05:09 ([section 32](#32-cross-node-warm-cache-8bcrb-startup-2026-12-16)) | 25.74 s | 2.209506 GiB/s | 32.065093 s |
| 8bcrb created 12:25:15 ([section 33](#33-cross-node-warm-cache-8bcrb-replacement-startup-2026-12-16)) | 25.73 s | 2.210365 GiB/s | 32.106287 s |
| 8bcrb created 13:35:46 ([section 34](#34-cross-node-warm-cache-8bcrb-third-startup-2026-12-16)) | 25.74 s | 2.209506 GiB/s | 32.079839 s |
| **Current 8bcrb created 14:11:58** | **25.73 s** | **2.210365 GiB/s** | **31.956375 s** |
| Racer remote warm-NVMe peer reference ([section 29](racer-test-result.md)) | 26.79 s | 2.122907 GiB/s | 33.026847 s |

- The four DACS streams are **25.74 / 25.73 / 25.74 / 25.73 s**: arithmetic mean **25.735 s**, observed range **0.01 s** at reported log precision. This is descriptive repeatability, not statistical proof of long-term stability or a guaranteed rate.
- Versus the preceding DACS startup: streaming **0.01 s shorter / 0.03885% less time**, throughput **0.03887% higher**, and full loading **0.123464 s shorter**.
- Versus Racer: streaming **1.06 s shorter / 3.96% less time / 4.12% higher throughput**, and full loading **1.070472 s shorter**. Percentages use unrounded normalized rates.
- Racer's actual section 29 records **3,732 peer / 40 disk / 92 memory hits**, **96.584% peer by those hit counters**, and **zero observed new origin fills**. This is not a partial-Blob-fallback reference. Those counters are not DACS model-chunk counts or measured source-byte fractions. Racer has remote raw-NVMe physical-read evidence, while this DACS run has strong page-cache-service evidence; different runtimes/cache implementations and sampling boundaries preclude an equal-condition A/B conclusion.

The four December 16 peer observations remain separate from the historical December 12–14 cohort. Historical averages are unchanged; the descriptive four-run mean is not substituted into them.

### 35.6 Inspection scope

No cluster mutation, restart, cache clearing, model-payload diagnostic read, inference call or new benchmark was performed. Evidence includes current raw model logs, retained-server metric/I/O deltas, discovery, mount/cgroup data and before/after Pod snapshots. The absent current client periodic flush is explicitly recorded as a limitation. Sections 3–34 remain historical records. Only sanitized findings are published; credentials, storage account/container identifiers and private raw evidence are excluded.

## 36. Same-node cold fill: 2xx66 with a newly empty CacheServer (2026-12-17)

### 36.1 Result and stable workload identity

**This is a Blob-dominant cold/origin-fill startup, not warm NVMe reuse and not cross-node peer delivery.** The current Pod `default/qwen3-coder-30b-a3b-instruct-2xx66-0` streamed the model in **45.59 s / 1.247481 GiB/s**, with **52.148135 s** complete model loading. It populated an initially empty same-node DACS CacheServer.

| Item | Observed value |
| --- | --- |
| Model Pod UID | `b9e78130-42b7-49da-870a-b972dffc8cfc` |
| Model Pod creation / main start | **2026-12-17 08:43:31 / 08:57:54 UTC** |
| Model Ready transition | **09:02:03 UTC**; main-container restart count **0** |
| Cache Pod | `kaito-workspace/cache-sample-0` |
| Cache UID | `22b1fdd7-a300-46d2-a055-cc58ea6c23bc` |
| Cache creation / main start and Ready | **08:52:24 / 08:56:02 UTC**; restart count **0** |
| Placement | Both on **`aks-ws3990175d5-12387939-vmss000000`** |
| Model runtime | **vLLM 0.34.0**, RunAI streamer, bfloat16, TP=1 / PP=1, max sequence length 4096 |
| Cache configuration | **24-CPU limit / 24 workers**, `memory.max=max`, `CACHESERVER_USE_ZEROCOPY=1` |

Although the cache Pod was created after the model Pod object, its main container started **112 seconds before** the model main container. It was available before weight loading. Before/after inspection snapshots preserve both Pod UIDs and container statuses/IDs; both remained Ready without restarts. This is a new cold startup, not another inspection of any December 15–16 load.

### 36.2 Loading timings and exact logical throughput

```text
2026-12-17T08:59:25.138065021Z  Overall time to stream 56.9 GiB of all files to cpu: 45.59s, 1.2 GiB/s
2026-12-17T08:59:27.115085565Z  Model loading took 56.93 GiB memory and 52.148135 seconds
2026-12-17T09:00:49.844399717Z  init engine (profile, create kv cache, warmup model) took 82.69 s (compilation: 32.62 s)
```

Fresh cache chunk-file metadata sums to **61,066,575,656 bytes**, matching cache occupancy and independently reported client/server uploaded bytes. The local safetensors index lists **16 shards / 61,064,245,248 tensor bytes**; the file volume is **2,330,408 bytes** larger, consistent with file/header overhead. Snapshot metadata is excluded from the chunk-file sum. No diagnostic model-weight payload read was performed.

```text
Logical model-file volume = 61,066,575,656 / 2^30 = 56.8726804629 GiB
Logical CPU-streaming throughput = 56.8726804629 / 45.59
                                = 1.247481475 GiB/s
```

| Phase | Duration | Interpretation |
| --- | ---: | --- |
| RunAI CPU streaming | **45.59 s** | Logical application-level file streaming, not measured disk or network bandwidth |
| Complete model loading | **52.148135 s** | Includes streaming; do not add the two durations |
| Engine initialization | **82.69 s** | Includes **32.62 s** compilation; do not add compilation again |
| Main-container start → Ready | **249 s (4m09s)** | Includes other startup work; existing inference activity appears before Ready |
| Pod creation → main-container start | **863 s (14m23s)** | Pre-main interval, not weight-streaming time; cause not established here |
| Pod creation → Ready | **1,112 s (18m32s)** | Includes the pre-main interval and main startup |

The **56.93 GiB memory** log field is not the model-file numerator. The streaming duration is reported to 0.01 s; extra calculated rate digits do not imply additional timing precision. No inference or startup benchmark was initiated by the observer.

### 36.3 Source evidence: Blob cold fill with limited same-node cache reuse

Cache startup explicitly reports no snapshot and an empty cache. Occupancy was **0 at 08:57:02 and 08:58:02**, rose to **30,714,038,456 bytes at 08:59:02**, and reached **61,066,575,656 bytes** after loading. The **7,284** current chunk files have modification times spanning **08:58:39.780427–08:59:25.143310 UTC**, consistent with filling during this startup; the snapshot file is not a model chunk.

Final model-read statistics:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=241 RemoteClient=7297 ZeroCopy=0 SubChunk=361
```

The origin provider is explicitly initialized as **`type=blob` / `SdkBlobClient`**. Thus **7,297 / 7,538 = 96.803%** of final chunk reads used the Blob-provider path, with **241 / 7,538 = 3.197%** cache reads. These are **chunk-count shares, not exact byte-source fractions**. ZeroCopy and SubChunk are separate path classifications, not additional exclusive sources.

The client periodic flush covering this load and the server's fresh-lifetime metrics independently agree:

| Metric | Client | CacheServer |
| --- | ---: | ---: |
| Successful cache downloads | **241** | **241** |
| Successful cache-download bytes | **1,358,399,936** | **1,358,399,936** |
| Successful cache uploads | **7,300** | **7,300** |
| Uploaded bytes | **61,066,575,656** | **61,066,575,656** |

Client download API totals are **7,554 requests**, **241 hits / 7,313 misses**. They differ in scope from the **7,538** final model chunks. Likewise, the server's **7,325 Download InvalidTransition** count is not a one-for-one client-miss count. Retries, overlapping/subchunk access and different counter scopes prevent calculating exact origin network bytes by subtracting cache-download bytes from logical file bytes.

Discovery and actual endpoints identify **one CacheServer on the model's own node**. `RemoteCache` denotes RPC cache access, not geographic remoteness; no cross-node peer delivery was observed. The evidence supports **Blob payload → model client, with uploads filling the same-node cache**, plus a small amount of reuse of newly filled cache data—not a preexisting warm-cache benchmark.

### 36.4 NVMe backing versus physical reads and page-cache service

The active mount is **`/dev/nvme0n1[/ssd0]` → `/var/lib/ssd/cacheserver`**, **ext4, `rw,noatime`**, with cache root `/var/lib/ssd/cacheserver/cache-sample/cache`. This verifies NVMe-backed filesystem storage, not that model reads came from physical NVMe.

- Actual CacheServer **PID 12**, not its PID 1 wrapper, reported **`read_bytes=0`** at both inspections. Its `write_bytes` was **61,073,965,056**, later **61,075,435,520**; background/snapshot writes occurred.
- Cache cgroup NVMe device accounting showed **`rbytes=0`, `rios=0`, `wbytes=61,073,965,056`** at the initial runtime capture.
- Cgroup `memory.stat file` was **61,071,650,816 bytes**, with **file_dirty=0 / file_writeback=0** at that inspection. These are post-load snapshots, not a model-specific residency guarantee for a future load.
- The model EngineCore's own `read_bytes` and model cgroup block-read bytes were also **0**; no direct model-data NVMe mount was observed in the model container.

The observed process/cgroup accounting therefore supports **NVMe cache population by writes and page-cache service for the small cache-hit component**, rather than a full physical NVMe reread. It is not a per-request block trace, exact memory/disk percentage, proof of no I/O anywhere on the node, or a durability test. The next startup's source and performance must be measured independently.

Server zero-copy is configured, but the actual client final counter is **`ZeroCopy=0`**. Do not equate server configuration with observed client zero-copy usage or attribute this result to a zero-copy optimization in isolation.

### 36.5 Same-scenario comparison and updated cold-cohort mean

The [Racer reference](racer-test-result.md#summary) was checked at demo master **`115ff2df22071016da1e18b8322a33d13ee37f13`**. Its selected **cold/origin-fill** result is the appropriate scenario reference; the **18.78 s same-node warm** and **26.79 s peer-warm** observations are not equivalent cache states.

| Observation | Scenario | Streaming | Logical throughput | Complete model loading |
| --- | --- | ---: | ---: | ---: |
| **Current DACS 2xx66, Dec 17** | **Same-node Blob-dominant cold fill** | **45.59 s** | **1.247481 GiB/s** | **52.148135 s** |
| DACS 9chqj, section 30 | Same-node Blob-dominant cold fill | 43.53 s | 1.306517 GiB/s | 50.424765 s |
| Racer selected origin-fill, section 34 of its report | Blob-dominant origin fill, small local reuse | 40.70 s | 1.397363 GiB/s | 47.805247 s |

- Versus Racer: streaming **4.89 s longer / 12.01% more time**, logical throughput **10.73% lower**, and complete model loading **4.342888 s longer**.
- Versus the preceding DACS cold observation: streaming **2.06 s longer / 4.73% more time**, logical throughput **4.52% lower**, and complete loading **1.723370 s longer**.
- These are separate historical observations, not a controlled product A/B or a diagnosed regression. Hardware/runtime, cache state and persistence conditions are not matched; Racer's selected origin-fill result has **partial cache persistence**, not an equal full-persistence guarantee.

Section 1's new-configuration cold mean now includes **three** startups: sections **22 / 30 / 36**, with streaming **43.28 / 43.53 / 45.59 s**. Their equal-startup arithmetic means are **44.13 s streaming / 1.29 GiB/s logical throughput / 50.85 s complete loading**, rounded only after calculation. Unrounded means are **44.133333… s / 1.289354051 GiB/s / 50.853178… s**. Historical December 12–14 averages and both warm-cohort averages remain unchanged. The earlier **3.99 GiB/s** same-node warm observation is retained; no warm sample was removed in this publication.

### 36.6 Inspection scope

Read-only Kubernetes metadata/log retrieval, local model-index and cache-file metadata, process/cgroup and mount inspection, and local metrics reads only. No cluster mutation, restart, cache clearing, model-payload diagnostic download, inference call or new benchmark was performed. Before/after Pod and container identities were stable. Original sections 2–35 remain unchanged. Only this sanitized report is published; kubeconfig, credentials, Blob account/container identifiers and raw private evidence are excluded.

## 37. Same-node warm reuse: replacement 2xx66 with retained cache (2026-12-17)

### 37.1 A new Pod startup, not the preceding cold load

**This is same-node warm-cache reuse: 14.01 s / 4.059435 GiB/s CPU streaming and 20.271614 s complete model loading.** The Pod name is unchanged from section 36, but the UID and main-container start time are different. The CacheServer is the retained instance populated by that preceding cold startup. This section documents the startup inspected for the **2026-12-17 09:44 UTC** request; publication does not imply another load or a fresh runtime inspection at publication time.

| Item | Observed value |
| --- | --- |
| Model Pod | `default/qwen3-coder-30b-a3b-instruct-2xx66-0` |
| Current model Pod UID | **`618d2652-375b-4fde-9a6e-a76990fcc6af`** |
| Previous cold-start UID, section 36 | `b9e78130-42b7-49da-870a-b972dffc8cfc` — a different startup |
| Pod creation / main-container start | **2026-12-17 09:37:19 / 09:37:35 UTC** |
| Ready transition / restart count | **09:41:22 UTC / 0** |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID **`22b1fdd7-a300-46d2-a055-cc58ea6c23bc`**, main started **08:56:02 UTC**, restart count **0** |
| Placement | Both on **`aks-ws3990175d5-12387939-vmss000000`** |
| Runtime and cache settings | **vLLM 0.34.0**; **24-CPU quota / 24-worker pool**, `memory.max=max`, server `CACHESERVER_USE_ZEROCOPY=1` |

Before/after inspection snapshots preserve both Pod UIDs, full Pod specs and container statuses; both remained Ready without restarts. The observer did not cause the Pod replacement or trigger a benchmark.

### 37.2 Loading speed from current-container logs

```text
2026-12-17T09:38:34.255950835Z  Overall time to stream 56.9 GiB of all files to cpu: 14.01s, 4.1 GiB/s
2026-12-17T09:38:35.974731036Z  Model loading took 56.93 GiB memory and 20.271614 seconds
```

The current client's final ReadFile serviced-byte counter is **61,066,575,656 bytes**, independently matching the retained logical model-file size. Use this file volume rather than the rounded **56.9 GiB** display or the separate **56.93 GiB memory** field:

```text
Logical model-file volume = 61,066,575,656 / 2^30 = 56.8726804629 GiB
Logical CPU-streaming throughput = 56.8726804629 / 14.01
                                = 4.059434723 GiB/s
```

| Phase | Duration | Scope |
| --- | ---: | --- |
| RunAI CPU streaming | **14.01 s** | Logical application-level throughput, not physical NVMe or wire bandwidth |
| Complete model loading | **20.271614 s** | Includes streaming; do not add the two durations |
| Engine initialization | **84.22 s** | Includes **33.18 s** compilation; do not add compilation again |
| Main-container start → Ready | **227 s (3m47s)** | Includes other startup work beyond loading and compilation |
| Pod creation → Ready | **243 s (4m03s)** | Includes 16 seconds before the main container started |

Streaming time has 0.01-second log precision; extra calculated rate digits do not imply additional measurement precision.

### 37.3 Model payload source: all recorded chunks hit the same-node cache

The current model client reports:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
```

All **7,538** final model chunk reads used `RemoteCache`, with **0 `RemoteClient` / 0 PrefetchCache**: no Blob-provider model payload fallback is recorded. Discovery resolves a single CacheServer on the **same node**. `RemoteCache` means RPC access and does not imply a cross-node peer. `ZeroCopy=7032` and `SubChunk=361` are separate path classifications, not additional exclusive source counts.

Server counters compared with the preceding cold inspection's **09:24:32 UTC** capture:

| CacheServer counter | Before | Current | Delta |
| --- | ---: | ---: | ---: |
| Successful downloads | **241** | **7,795** | **+7,554** |
| Download bytes | **1,358,399,936** | **62,527,139,352** | **+61,168,739,416** |
| Successful uploads | **7,300** | **7,300** | **0** |
| Uploaded bytes | **61,066,575,656** | **61,066,575,656** | **0** |
| Cache occupancy | **61,066,575,656 bytes** | **61,066,575,656 bytes** | **0** |

Chunk-file modification times remain in the preceding cold-fill window, approximately **08:58:39–08:59:25 UTC**, rather than the current load window. Together, current model counters, same-node topology and unchanged uploads/content support reuse of the retained cache, not a second origin fill.

**Counter limitation:** the current model log still had no periodic `cache_client_*` API flush at the final inspection. Therefore, this report does **not** claim an independent current-client API match for the server's **7,554 downloads / 61,168,739,416 bytes**. The server comparison interval is wider than this one load. API operation counts/bytes and final logical model chunk counts/bytes also differ in scope, so their difference is not a cache-miss or extra-model-size estimate.

### 37.4 NVMe-backed files, strong page-cache evidence, some accounted physical reads

The active mount remains **`/dev/nvme0n1[/ssd0]` → `/var/lib/ssd/cacheserver`**, ext4, with cache root `/var/lib/ssd/cacheserver/cache-sample/cache`. It proves NVMe backing, not that every model byte was read from the physical drive.

- Actual CacheServer **PID 12** `read_bytes` increased from **0** in the preceding inspection to **90,320,896 bytes = 86.137 MiB** in this inspection.
- Before metadata diagnostics, the NVMe cgroup `rbytes` matched **90,320,896 bytes**. Thus there were some accounted physical reads; this is **not a zero-read observation** like the previous cold inspection.
- The cache served approximately **56.97 GiB** of additional successful download payload across the broader comparison interval, far more than that accounted read volume.
- Post-load `memory.stat file` was **37,272,776,704 bytes ≈ 34.71 GiB**. This is a file-backed-memory snapshot, not proof of initial model residency or a per-model memory-hit percentage.
- A later metadata-only diagnostic scan increased cgroup NVMe read accounting by **233,472 bytes** while PID 12 `read_bytes` remained unchanged. Do not attribute those diagnostic reads to model loading.

The evidence strongly supports **page-cache service for the warm load, with a small amount of accounted physical reading**, not a full model reread from NVMe. The broad process/cgroup observation window is not a per-request block trace: it cannot establish the exact model memory/disk split, prove all physical reads belonged to this model, or justify a precise percentage such as “99.85% memory hit.”

Accordingly, **4.059435 GiB/s is end-to-end logical throughput from an NVMe-backed cache with substantial page-cache participation**, not pure NVMe device bandwidth. Server zero-copy is enabled and current client `ZeroCopy=7032` is observed, but this test does not isolate a causal zero-copy benefit. No CPU-throttling evidence was found in the inspection; that alone does not establish a bottleneck or explain variation across prior runs.

### 37.5 Same-scenario Racer comparison and historical context

The [Racer reference](racer-test-result.md#summary) was checked at demo master **`f6b526acec669dace807e603186d8d3d59971cee`**. Its selected **same-node warm** result is the appropriate scenario reference; the cold and peer-warm results have different source/topology conditions.

| Observation | Scenario | Streaming | Logical throughput | Complete model loading |
| --- | --- | ---: | ---: | ---: |
| **Current DACS 2xx66 replacement, Dec 17** | **Same-node warm, strong page-cache evidence** | **14.01 s** | **4.059435 GiB/s** | **20.271614 s** |
| Racer selected reference | Same-node warm, raw NVMe + memory | 18.78 s | 3.028364 GiB/s | 25.076916 s |
| DACS p5pjx, section 23 | Previous fastest same-node warm observation | 14.25 s | 3.991065 GiB/s | 20.722869 s |
| Previous 2xx66 UID, section 36 | Same-node Blob-dominant cold fill | 45.59 s | 1.247481 GiB/s | 52.148135 s |

- Versus Racer same-node warm: **4.77 s less streaming time / 25.40% time reduction**, **34.05% higher logical throughput**, and **4.805302 s less complete loading time**.
- Versus the previous fastest DACS warm observation: **0.24 s / 1.68% less streaming time**, **1.71% higher throughput**; this small difference is not a demonstrated repeatable improvement or outlier diagnosis.
- Versus the preceding cold startup: **31.58 s / 69.27% less streaming time**, approximately **3.2541×** the logical throughput. This contrasts **cold versus warm cache state**, not an optimization under identical conditions.

These are historical observations, not a controlled product A/B or a guarantee of stable performance. Hardware/runtime, cache residency and load conditions are not matched. Retaining fast and slow warm observations is necessary unless a documented, independent exclusion criterion applies.

### 37.6 Updated warm mean and inspection scope

Section 1's new-configuration same-node warm cohort now has **nine** startups: sections **23–29 / 31 / 37**. Equal-startup arithmetic means, rounded only at the end, are **17.41 s streaming / 3.37 GiB/s logical throughput / 24.00 s complete loading**. Unrounded means are **17.405555… s / 3.369948013 GiB/s / 24.001812… s**.

This is startup weighting across **seven p5pjx observations plus one 9chqj plus one 2xx66**, not equal weighting of the three retained CacheServer instances or nine independently reset trials. Total logical bytes divided by total streaming time would instead give **3.27 GiB/s**; the table uses the **arithmetic mean of the nine per-startup rates**. The **3.99 GiB/s** first warm observation is retained. Historical December 12–14 averages, the three-startup new cold mean and the four-startup cross-node warm mean remain unchanged.

Inspection was read-only: Kubernetes metadata/log retrieval, local cache-file metadata, process/cgroup and mount inspection, and local cache metrics reads. No cluster mutation, restart, cache clearing, model-payload diagnostic download, inference call or new benchmark was performed. Original sections 2–36 remain unchanged. Only sanitized findings are published; kubeconfig, credentials, Blob account/container identifiers and raw private evidence are excluded.

## 38. Same-node warm reuse: second 2xx66 replacement with substantial interval NVMe reads (2026-12-17)

### 38.1 New startup and observed loading speed

**This is another same-node warm-cache startup: 15.22 s / 3.736707 GiB/s CPU streaming and 21.617403 s complete model loading.** The current `2xx66` UID differs from both its cold startup in section 36 and warm replacement in section 37. The same CacheServer remains in place. This section documents the startup inspected for the **2026-12-17 11:48 UTC** request; publication does not imply another test or fresh runtime inspection.

| Item | Observed value |
| --- | --- |
| Model Pod | `default/qwen3-coder-30b-a3b-instruct-2xx66-0` |
| Current model UID | **`9a8251c5-417f-47f9-8deb-2336d6736d8f`** |
| Previous warm UID, section 37 | `618d2652-375b-4fde-9a6e-a76990fcc6af` — a different startup |
| Pod creation / main-container start | **2026-12-17 11:40:30 / 11:40:42 UTC** |
| Ready transition / restart count | **11:44:23 UTC / 0** |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID **`22b1fdd7-a300-46d2-a055-cc58ea6c23bc`**, main started **08:56:02 UTC**, restart count **0** |
| Placement | Both on **`aks-ws3990175d5-12387939-vmss000000`** |
| Runtime and cache settings | **vLLM 0.34.0**; **24-CPU quota / configured 24-worker pool**, `memory.max=max`, server `CACHESERVER_USE_ZEROCOPY=1` |

Before/after snapshots preserve both Pod UIDs, full Pod specs and container statuses; both remained Ready without restarts. Configured worker count is not the same as the number of live process threads.

```text
2026-12-17T11:41:42.798168377Z  Overall time to stream 56.9 GiB of all files to cpu: 15.22s, 3.7 GiB/s
2026-12-17T11:41:44.517388993Z  Model loading took 56.93 GiB memory and 21.617403 seconds
2026-12-17T11:43:07.491253797Z  init engine (profile, create kv cache, warmup model) took 82.94 s (compilation: 33.13 s)
```

The current client's final serviced-byte counter is **61,066,575,656 bytes = 56.8726804629 GiB**, yielding **56.8726804629 / 15.22 = 3.736706995 GiB/s**. Use this file volume rather than the rounded log display or the separate **56.93 GiB memory** field. Streaming time has 0.01-second log precision; extra calculated rate digits do not add timing precision.

| Phase | Duration | Scope |
| --- | ---: | --- |
| CPU streaming | **15.22 s** | Logical application-level throughput, not physical disk or wire bandwidth |
| Complete model loading | **21.617403 s** | Includes streaming; do not add the two durations |
| Engine initialization | **82.94 s** | Includes **33.13 s** compilation; do not add compilation again |
| Main-container start → Ready | **221 s (3m41s)** | Includes other startup work |
| Pod creation → Ready | **233 s (3m53s)** | Includes 12 seconds before the main container started |

### 38.2 Model payload source: retained same-node cache, no recorded Blob fallback or peer delivery

The model's final counters are:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
```

All **7,538** final model chunk reads hit `RemoteCache`, with **0 `RemoteClient` / 0 PrefetchCache**. Discovery identifies one CacheServer, colocated with the model. This establishes **same-node cache reuse with no recorded Blob-provider model payload fallback**, not cross-node peer delivery. `RemoteCache` is an RPC category; ZeroCopy/SubChunk are separate path classifications, not additional exclusive source counts.

CacheServer metrics captured at **11:50:58 UTC**, compared with the section 37 **09:48:14 UTC** snapshot:

| Counter | Before | Current | Delta |
| --- | ---: | ---: | ---: |
| Successful downloads | **7,795** | **15,349** | **+7,554** |
| Download bytes | **62,527,139,352** | **123,695,878,768** | **+61,168,739,416** |
| Successful uploads | **7,300** | **7,300** | **0** |
| Uploaded bytes | **61,066,575,656** | **61,066,575,656** | **0** |
| Cache occupancy | **61,066,575,656 bytes** | **61,066,575,656 bytes** | **0** |

The unchanged uploads/occupancy support retained-cache reuse, not origin refill. The download delta is the same size as the previous one-load comparison, but **the interval spans more than two hours**: lifetime counters alone cannot exclude intervening attempts or prove every request belongs to this Pod startup. The final model log still lacked a periodic `cache_client_*` API flush, so **no independent current-client API match for 7,554 downloads / 61,168,739,416 bytes is claimed**. API totals and final model chunk totals have different scopes. Server `Download InvalidTransition` increased by **62**; that must not be interpreted as 62 distinct Blob downloads, especially given the current model's `RemoteClient=0`.

### 38.3 Physical NVMe reads changed materially from the preceding warm inspection

The active mount remains **`/dev/nvme0n1`**, ext4, subpath `/ssd0`, at **`/var/lib/ssd/cacheserver`**, `rw,noatime`. The actual CacheServer remains **PID 12**. The following values compare **09:48:14–11:50:58 UTC**, not the exact 15.22-second streaming interval:

| Metric | Previous snapshot | Current snapshot | Delta |
| --- | ---: | ---: | ---: |
| PID 12 `read_bytes` | **90,320,896** | **24,750,653,440** | **24,660,332,544 bytes = 22.966724 GiB** |
| PID 12 `write_bytes` | **61,081,317,376** | **61,116,608,512** | **35,291,136 bytes** |
| Cgroup file-backed memory | **37,272,776,704** | **61,083,267,072** | **23,810,490,368 bytes ≈ 22.18 GiB** |
| File refault count | **22,479** | **6,045,476** | **6,022,997** |

Current cgroup NVMe `rbytes` is **24,750,886,912 bytes**, exactly **233,472 bytes** above the server process counter. That difference matches the previously recorded metadata-diagnostic overhead from section 37; using the previous post-diagnostic cgroup baseline gives the same **24,660,332,544-byte** increase as PID 12. The current localhost metrics capture changed neither process nor cgroup I/O, and no cache filename scan or model-payload diagnostic read was performed.

**Interpretation:** unlike the preceding warm observation with only about **86.14 MiB** of cumulative server reads, this comparison interval contains **substantial physical NVMe reading and file-page refault/refill activity**. A warm *file cache* hit is not necessarily a warm *RAM page-cache* hit. It is not valid to describe this interval as RAM-only or zero physical reads.

However, the data do **not** establish:

- That every one of the **22.97 GiB** physically read belonged to this particular model load; there is no load-aligned block trace.
- An exact disk-versus-memory source split such as “40% disk / 60% memory.” Process block bytes, cache-download bytes and logical model bytes differ in scope and time window.
- NVMe device bandwidth calculated as **22.97 GiB / 15.22 s**, or that the full model was reread from NVMe.
- Zero write I/O: uploads were unchanged, but PID write accounting increased, consistent with background activity.

The current file-backed-memory snapshot is approximately **56.89 GiB**, not proof of initial model residency. CPU throttling count remained zero, but this broad observation is not a complete per-load CPU profile. The defensible description is **same-node NVMe-backed warm reuse, with substantial interval physical reads and page-cache refill; exact per-load memory/disk attribution remains unknown**.

### 38.4 Racer comparison and the 1.21-second warm variation

The [Racer reference](racer-test-result.md#summary) was checked at demo master **`dbc3d45fa13852cc2f4b202a3a268ddac85ecdbd`**. Compare same-node warm with same-node warm, rather than confusing it with cold or peer topology.

| Observation | Scenario | Streaming | Logical throughput | Complete model loading |
| --- | --- | ---: | ---: | ---: |
| **Current 2xx66 replacement, section 38** | **Same-node warm; substantial interval NVMe reads** | **15.22 s** | **3.736707 GiB/s** | **21.617403 s** |
| Previous 2xx66 replacement, section 37 | Same-node warm; much smaller accounted physical-read volume | 14.01 s | 4.059435 GiB/s | 20.271614 s |
| Racer selected reference | Same-node warm, raw NVMe + memory | 18.78 s | 3.028364 GiB/s | 25.076916 s |
| Original 2xx66 UID, section 36 | Blob-dominant cold fill | 45.59 s | 1.247481 GiB/s | 52.148135 s |

- Versus Racer same-node warm: **3.56 s / 18.96% less streaming time**, **23.39% higher logical throughput**, and **3.459513 s less complete loading time**.
- Versus the previous warm startup: **1.21 s / 8.64% more streaming time**, **7.95% lower logical throughput**, and **1.345789 s more complete loading time**.
- Versus the earlier cold startup: **30.37 s / 66.62% less streaming time**, approximately **2.9954×** the logical throughput; this is a cache-state contrast, not an optimization under identical conditions.

Greater physical reading and file-page refill are **plausible contributors** to the warm variation, not a proven cause: the I/O interval is broad and there is no aligned phase/CPU/block profile. These are separate historical observations, not controlled A/B, a diagnosed regression, or a statistical performance guarantee.

### 38.5 Updated ten-startup mean and inspection scope

Section 1's new-configuration same-node warm cohort now includes **ten** startups, sections **23–29 / 31 / 37 / 38**. Equal-startup arithmetic means are **17.19 s streaming / 3.41 GiB/s logical throughput / 23.76 s complete loading**, rounded only after calculation. Unrounded means are **17.187 s / 3.406623911 GiB/s / 23.7633713 s**. Total bytes divided by total streaming time would instead give **3.31 GiB/s**; the summary table uses the mean of per-startup rates.

The weighting is **seven p5pjx + one 9chqj + two 2xx66 observations**, across three retained server/node instances, not ten independently reset trials or equal weighting per server. The first **3.99 GiB/s** sample remains included. Historical averages, the three-startup new cold mean and the four-startup cross-node warm mean remain unchanged. The same configuration cohort contains different observed physical-read/page-residency states; its mean is not a pure NVMe performance statistic.

Only read-only Kubernetes metadata/log retrieval and process/cgroup/mount/local-metrics inspection were performed. No cluster mutation, restart, cache clearing, model-payload diagnostic download, inference or new benchmark was initiated. Before/after identities were stable. Original sections 2–37 remain unchanged. Kubeconfig, credentials, Blob account/container identifiers and raw private evidence are not published.

## 39. Same-node warm reuse: third 2xx66 replacement with slower download tails (2026-12-17)

### 39.1 New startup and loading result

**This is another same-node warm startup, but it is slower: 25.50 s / 2.230301 GiB/s CPU streaming and 31.883066 s complete model loading.** The current Pod has a new UID; it is not another inspection of section 38's startup. Source/topology remained the retained same-node CacheServer, not Blob payload fallback or cross-node peer delivery. This section documents the **2026-12-17 12:15 UTC** inspection request, including the subsequently available **12:19:17 UTC** client metrics flush; publication does not imply a new test.

| Item | Observed value |
| --- | --- |
| Model Pod | `default/qwen3-coder-30b-a3b-instruct-2xx66-0` |
| Current model UID | **`4f2af0ec-82ff-4628-a01d-bb53ab591239`** |
| Previous warm UID, section 38 | `9a8251c5-417f-47f9-8deb-2336d6736d8f` — a different startup |
| Pod creation / main-container start | **2026-12-17 12:03:21 / 12:03:32 UTC** |
| Ready transition / restart count | **12:07:24 UTC / 0** |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID **`22b1fdd7-a300-46d2-a055-cc58ea6c23bc`**, main started **08:56:02 UTC**, restart count **0** |
| Placement | Both on **`aks-ws3990175d5-12387939-vmss000000`** |
| Runtime and cache settings | **vLLM 0.34.0**; **24-CPU quota / configured 24-worker pool**, `memory.max=max`, server `CACHESERVER_USE_ZEROCOPY=1` |

Before/after and final inspection snapshots preserve both Pod UIDs, full Pod specs and container statuses; both remained Ready without restarts.

```text
2026-12-17T12:04:42.990851029Z  Overall time to stream 56.9 GiB of all files to cpu: 25.5s, 2.2 GiB/s
2026-12-17T12:04:44.734622999Z  Model loading took 56.93 GiB memory and 31.883066 seconds
2026-12-17T12:06:09.190461913Z  init engine (profile, create kv cache, warmup model) took 84.42 s (compilation: 33.43 s)
```

The current client's final serviced-byte counter is **61,066,575,656 bytes = 56.8726804629 GiB**. Logical throughput is **56.8726804629 / 25.5 = 2.230301195 GiB/s**. The raw log displays **25.5 s**; formatting the table as **25.50 s** does not establish additional timing precision. Do not substitute the separate **56.93 GiB memory** field for model-file bytes.

| Phase | Duration | Scope |
| --- | ---: | --- |
| CPU streaming | **25.50 s** | Logical application-level throughput, not physical disk or wire bandwidth |
| Complete model loading | **31.883066 s** | Includes streaming; do not add the two durations |
| Engine initialization | **84.42 s** | Includes **33.43 s** compilation; do not add compilation again |
| Main-container start → Ready | **232 s (3m52s)** | Includes other startup work |
| Pod creation → Ready | **243 s (4m03s)** | Includes 11 seconds before the main container started |

### 39.2 All model chunks hit the same-node cache; client/server counts match

The model's final counters are:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
```

All **7,538** final model chunk reads hit `RemoteCache`, with **0 `RemoteClient` / 0 PrefetchCache**. Discovery identifies one CacheServer on the model's node. Thus there is **no recorded Blob-provider model payload fallback and no cross-node peer delivery**. `RemoteCache` is an RPC category, not evidence of another node; ZeroCopy/SubChunk are separate path classifications.

Server metrics captured at **12:15:58 UTC** compared with **11:50:58 UTC**, plus the current client's **12:19:17 UTC** flush:

| Metric | Server before | Server current | Server delta | Current client |
| --- | ---: | ---: | ---: | ---: |
| Successful cache downloads | **15,349** | **22,903** | **7,554** | **7,554 requests / 7,554 hits** |
| Download bytes | **123,695,878,768** | **184,864,618,184** | **61,168,739,416** | **61,168,739,416 downloaded** |
| Successful uploads | **7,300** | **7,300** | **0** | Not needed for this comparison |
| Uploaded bytes | **61,066,575,656** | **61,066,575,656** | **0** | Not needed for this comparison |
| Cache occupancy | **61,066,575,656 bytes** | **61,066,575,656 bytes** | **0** | Not applicable |

Unlike the earlier inspection that ended before the periodic client flush, **this startup has an independent current-client match for successful download count and bytes**. The client also reports **61,184,037,968 requested bytes**; requested bytes, successful download bytes and logical final model-file bytes are different counters, not interchangeable source-volume estimates. The **7,554 API requests** and **7,538 final model chunks** have different scopes.

Unchanged uploads/occupancy support retained-cache reuse, not origin refill. The server comparison window is still broader than the load itself, so the counter match does not turn process I/O into a per-request physical-read trace. Similarity of this **25.50 s** result to earlier peer timings must not be used to relabel it as peer access: observed topology remains same-node.

### 39.3 Physical-read volume is smaller, not larger

The active mount remains **`/dev/nvme0n1`**, ext4, subpath `/ssd0`, at **`/var/lib/ssd/cacheserver`**. Actual CacheServer **PID 12** accounting over **11:50:58–12:15:58 UTC**:

| Metric | Previous snapshot | Current snapshot | Delta |
| --- | ---: | ---: | ---: |
| PID 12 `read_bytes` | **24,750,653,440** | **25,321,521,152** | **570,867,712 bytes = 0.531662 GiB** |
| PID 12 `write_bytes` | **61,116,608,512** | **61,123,960,832** | **7,352,320 bytes** |
| File-backed memory | **61,083,267,072** | **58,935,959,552** | **−2,147,307,520 bytes** |
| File refault count | **6,045,476** | **6,185,190** | **139,714** |

The current file-backed-memory snapshot is approximately **54.89 GiB**. Server physical-read volume of about **0.532 GiB** is much smaller than the approximately **56.97 GiB** additional cache download payload, supporting substantial page-cache service rather than a full physical model reread. It is **not zero physical I/O**, an exact model memory-hit percentage, or pure NVMe device throughput: the process I/O window is not load-aligned and counters differ in scope.

NVMe cgroup `rbytes` is **25,321,754,624 bytes**, still **233,472 bytes** above the server process counter, matching the earlier diagnostic overhead. This capture left server-process and NVMe-device I/O unchanged, but root-device **8:0** read accounting increased during diagnostics; do not broaden the statement to “no diagnostic I/O anywhere.” No model payload or cache filename scan was performed. Server quota-throttling counters remain **0**; this does not exclude node contention, client CPU limitations or scheduling delays.

### 39.4 Slower cache-download tails, not a proven root cause

The current client's **7,554-download** latency histogram reports:

| Client download API latency | Value |
| --- | ---: |
| Mean | **123.99 ms** |
| P50 | **28 ms** |
| P95 | **914 ms** |
| P99 | **1,383 ms** |
| Maximum | **2,226 ms** |

These are **cache-download API latencies**, not inference TTFT/ITL. Server successful-download histogram deltas also show a heavier tail:

| Server metric | Previous interval: 09:48:14–11:50:58 | Current interval: 11:50:58–12:15:58 |
| --- | ---: | ---: |
| Successful downloads | **7,554** | **7,554** |
| Mean latency from histogram sum/count deltas | **36.335 ms** | **45.077 ms** |
| Requests over 500 ms | **24** | **235** |
| Requests over 1,000 ms | **0** | **69** |

The interval lengths differ and extend beyond their respective loads. The matching current client count/bytes strengthens attribution of the current download workload, but does not make the earlier interval a controlled or precisely load-aligned baseline. Client and server latency metrics measure different portions of the operation; **do not subtract their means to infer network time**, sum concurrent request latencies into wall-clock load time, or equate these percentiles with inference latency.

There are now direct observations of **slow cache-download operations**, but no phase-aligned request/CPU/scheduling/block trace that determines whether disk-read latency, server/client queuing, node contention, memory bandwidth or another factor caused them. In particular, streaming increased **15.22 → 25.50 s** while broad-interval physical-read volume decreased **22.97 → 0.532 GiB**: “more bytes read from disk” is not a supported explanation. Fewer read bytes do not exclude an occasional slow I/O, and zero recorded quota throttling does not establish spare CPU capacity. Root cause remains unproven.

### 39.5 Racer comparison and updated eleven-startup mean

The [Racer reference](racer-test-result.md#summary) was checked at demo master **`8df707e9a549fb4d8dfe1e4506f5a5d0dd8d8b50`**. The same-node warm reference, not the peer or cold observation, is the relevant scenario comparison.

| Observation | Scenario | Streaming | Logical throughput | Complete model loading |
| --- | --- | ---: | ---: | ---: |
| **Current 2xx66 replacement, section 39** | **Same-node warm, slower download tails** | **25.50 s** | **2.230301 GiB/s** | **31.883066 s** |
| Previous 2xx66 replacement, section 38 | Same-node warm | 15.22 s | 3.736707 GiB/s | 21.617403 s |
| Earlier 2xx66 replacement, section 37 | Same-node warm | 14.01 s | 4.059435 GiB/s | 20.271614 s |
| Racer selected reference | Same-node warm, raw NVMe + memory | 18.78 s | 3.028364 GiB/s | 25.076916 s |

- Versus Racer: **6.72 s / 35.78% more streaming time**, **26.35% lower logical throughput**, and **6.806150 s more complete loading time**.
- Versus the preceding DACS warm startup: **10.28 s / 67.54% more streaming time**, **40.31% lower logical throughput**, and **10.265663 s more complete loading time**.
- These are separate historical observations, not controlled product A/B, a diagnosed regression or a statistical performance guarantee. Do not select only the fastest observation as stable performance or discard the slower observation merely because it is slower.

Section 1's new-configuration same-node warm cohort now has **eleven** startups, sections **23–29 / 31 / 37–39**. Equal-startup arithmetic means are **17.94 s streaming / 3.30 GiB/s logical throughput / 24.50 s complete loading**, rounded only after calculation. Unrounded means are **17.942727… s / 3.299685482 GiB/s / 24.501525… s**. Total bytes divided by total streaming time would instead give **3.17 GiB/s**; the summary table uses the mean of per-startup rates.

Weighting is **seven p5pjx + one 9chqj + three 2xx66 observations**, across three retained server/node instances, not eleven independently reset trials or equal weighting per server. The first **3.99 GiB/s** and this slower **2.230301 GiB/s** sample are both retained. Historical averages, the three-startup new cold mean and the four-startup cross-node warm mean remain unchanged. The warm mean covers differing page-residency/physical-read conditions and is not a pure NVMe performance statistic.

### 39.6 Inspection scope

Only read-only Kubernetes metadata/log retrieval and process/cgroup/mount/local-metrics inspection were performed. No cluster mutation, restart, cache clearing, model-payload diagnostic download, inference or new benchmark was initiated. Before/after/final identities were stable. Original sections 2–38 remain unchanged. Kubeconfig, credentials, Blob account/container identifiers and raw private evidence are excluded from publication.

## 40. Same-node warm reuse: fourth 2xx66 replacement remains near 26 seconds (2026-12-17)

### 40.1 New startup and loading result

**This is another distinct same-node warm startup: 26.04 s / 2.184051 GiB/s CPU streaming and 32.583716 s complete model loading.** It is **0.54 s / 2.12%** slower than the preceding 25.50-second observation, with the same retained cache and no source/topology change. This section documents the startup inspected for the **2026-12-17 12:44 UTC** request; publication does not imply a new test or another runtime inspection.

| Item | Observed value |
| --- | --- |
| Model Pod | `default/qwen3-coder-30b-a3b-instruct-2xx66-0` |
| Current model UID | **`1f7b0c75-664e-4fee-a7bf-009b3fde0f82`** |
| Previous warm UID, section 39 | `4f2af0ec-82ff-4628-a01d-bb53ab591239` — a different startup |
| Pod creation / main-container start | **2026-12-17 12:29:05 / 12:29:16 UTC** |
| Ready transition / restart count | **12:33:09 UTC / 0** |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID **`22b1fdd7-a300-46d2-a055-cc58ea6c23bc`**, main started **08:56:02 UTC**, restart count **0** |
| Placement | Both on **`aks-ws3990175d5-12387939-vmss000000`** |
| Runtime and cache settings | **vLLM 0.34.0**; **24-CPU quota / configured 24-worker pool**, `memory.max=max`, server `CACHESERVER_USE_ZEROCOPY=1` |

Before/after inspection snapshots preserve both Pod UIDs, full Pod specs and container statuses; both remained Ready without restarts.

**Publication-time evidence reconciliation:** the saved raw Pod snapshots and current-container log identify UID `1f7b0c75…`, the **12:29:16 UTC** start, **32.583716 s** complete loading and the latency values below. These supersede the preceding chat summary's `9fa334c4…` / 12:21 timestamps, 32.332951-second full-load value and latency summary, which are not supported by this saved evidence set. Streaming remains **26.04 s**. Only this verified startup is added to the cohort; the unsupported chat identity is not counted as another sample.

```text
2026-12-17T12:30:27.830280835Z  Overall time to stream 56.9 GiB of all files to cpu: 26.04s, 2.2 GiB/s
2026-12-17T12:30:29.636790320Z  Model loading took 56.93 GiB memory and 32.583716 seconds
2026-12-17T12:31:55.948101315Z  init engine (profile, create kv cache, warmup model) took 86.28 s (compilation: 33.87 s)
```

The current client's final serviced-byte counter is **61,066,575,656 bytes = 56.8726804629 GiB**. Logical throughput is **56.8726804629 / 26.04 = 2.184050709 GiB/s**. Use file bytes rather than the rounded display or the separate **56.93 GiB memory** field; additional calculated rate digits do not add timing precision.

| Phase | Duration | Scope |
| --- | ---: | --- |
| CPU streaming | **26.04 s** | Logical application-level throughput, not physical disk or wire bandwidth |
| Complete model loading | **32.583716 s** | Includes streaming; do not add the two durations |
| Engine initialization | **86.28 s** | Includes **33.87 s** compilation; do not add compilation again |
| Main-container start → Ready | **233 s (3m53s)** | Includes other startup work |
| Pod creation → Ready | **244 s (4m04s)** | Includes 11 seconds before the main container started |

### 40.2 Same-node cache source, independently matched client/server downloads

The model's final counters are:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
```

All **7,538** final model chunk reads hit `RemoteCache`, with **0 `RemoteClient` / 0 PrefetchCache**. Discovery identifies a single CacheServer on the model's node. This is **same-node warm reuse with no recorded Blob-provider model payload fallback**, not peer delivery. ZeroCopy/SubChunk are separate path classifications; `RemoteCache` denotes RPC access, not another node.

Server metrics captured at **12:45:27 UTC**, compared with **12:15:58 UTC**, match the current client's **12:45:01 UTC** periodic flush:

| Metric | Server before | Server current | Server delta | Current client |
| --- | ---: | ---: | ---: | ---: |
| Successful cache downloads | **22,903** | **30,457** | **7,554** | **7,554 requests / 7,554 hits** |
| Download bytes | **184,864,618,184** | **246,033,357,600** | **61,168,739,416** | **61,168,739,416 downloaded** |
| Successful uploads | **7,300** | **7,300** | **0** | Not needed for this comparison |
| Uploaded bytes | **61,066,575,656** | **61,066,575,656** | **0** | Not needed for this comparison |
| Cache occupancy | **61,066,575,656 bytes** | **61,066,575,656 bytes** | **0** | Not applicable |

Client requested bytes are **61,184,037,968**. Requested bytes, successful download bytes and final logical model bytes differ in scope, as do API request counts and model chunk counts. Unchanged uploads/occupancy support retained-cache reuse, not origin refill. The count/byte match strengthens current-load attribution of successful download traffic but does not turn the broader server I/O interval into a per-request physical-read trace.

### 40.3 NVMe backing and page-cache participation

The active mount remains **`/dev/nvme0n1`**, ext4, subpath `/ssd0`, at **`/var/lib/ssd/cacheserver`**. Actual CacheServer **PID 12** accounting over **12:15:58–12:45:27 UTC**:

| Metric | Previous snapshot | Current snapshot | Delta |
| --- | ---: | ---: | ---: |
| PID 12 `read_bytes` | **25,321,521,152** | **27,460,235,264** | **2,138,714,112 bytes = 1.991833 GiB** |
| PID 12 `write_bytes` | **61,123,960,832** | **61,132,783,616** | **8,822,784 bytes** |
| File-backed memory | **58,935,959,552** | **59,669,929,984** | **733,970,432 bytes** |
| File refault count | **6,185,190** | **6,707,879** | **522,689** |

The current file-backed-memory snapshot is approximately **55.57 GiB**. Physical server reads of approximately **1.992 GiB** are much smaller than the additional approximately **56.97 GiB** cache-download payload, supporting substantial page-cache service. There were some physical reads: this is **not pure RAM service, zero NVMe I/O, or a full-model physical NVMe reread**.

NVMe cgroup `rbytes` is **27,460,468,736 bytes**, still **233,472 bytes** above the server process counter, matching the prior diagnostic overhead. This capture left server-process physical read/write and NVMe-device I/O unchanged, while root-device **8:0** read accounting increased during diagnostics; do not claim no diagnostic I/O anywhere. `file_dirty` and `file_writeback` were zero at inspection, not proof of no earlier writes. No model payload or cache filename scan was performed.

The comparison spans about 30 minutes, not the precise loading interval. It cannot establish an exact per-load memory/disk fraction or justify calculating NVMe bandwidth as **1.992 GiB / 26.04 s**. **2.184051 GiB/s remains logical end-to-end throughput from an NVMe-backed cache with page-cache participation.**

### 40.4 Download tails persist, but not every latency metric worsened

Current-client download API latency, compared with section 39:

| Client latency metric | Previous startup | Current startup |
| --- | ---: | ---: |
| Mean | **123.99 ms** | **124.50 ms** |
| P50 | **28 ms** | **28 ms** |
| P95 | **914 ms** | **910 ms** |
| P99 | **1,383 ms** | **1,629 ms** |
| Maximum | **2,226 ms** | **3,681 ms** |

Both histograms cover **7,554** download API operations. P95 improved while P99 and maximum latency increased: **slow requests persist, but it is incorrect to say all latency indicators worsened**. These are cache-download latencies, not inference TTFT/ITL.

Server successful-download histogram deltas also show mixed changes:

| Server metric | Previous interval: 11:50:58–12:15:58 | Current interval: 12:15:58–12:45:27 |
| --- | ---: | ---: |
| Successful downloads | **7,554** | **7,554** |
| Mean latency from histogram sum/count deltas | **45.077 ms** | **47.346 ms** |
| Requests over 500 ms | **235** | **249** |
| Requests over 1,000 ms | **69** | **66** |

Client/server timers cover different portions of the operation and the server intervals are broader than loading. Do not subtract their means to infer network time or sum concurrent request latencies into wall-clock load time. Server quota-throttling counters remain zero, but that does not establish spare node/client CPU capacity or rule out scheduling/queueing delays.

Physical-read volume increased from approximately **0.532 GiB** to **1.992 GiB** across the respective observation windows. This is context, **not proof that additional disk reads caused the 0.54-second slowdown**. Root cause requires load-aligned request, CPU/scheduling, memory and block-I/O evidence; it remains undiagnosed here.

### 40.5 Racer comparison and twelve-startup warm mean

The [Racer reference](racer-test-result.md#summary) was checked at demo master **`63f3946584aac65dfe1d4676a5c29a870d891110`**. Its same-node warm result is the relevant scenario reference.

| Observation | Scenario | Streaming | Logical throughput | Complete model loading |
| --- | --- | ---: | ---: | ---: |
| **Current 2xx66 replacement, section 40** | **Same-node warm** | **26.04 s** | **2.184051 GiB/s** | **32.583716 s** |
| Previous 2xx66 replacement, section 39 | Same-node warm | 25.50 s | 2.230301 GiB/s | 31.883066 s |
| Earlier 2xx66 replacement, section 38 | Same-node warm | 15.22 s | 3.736707 GiB/s | 21.617403 s |
| Racer selected reference | Same-node warm, raw NVMe + memory | 18.78 s | 3.028364 GiB/s | 25.076916 s |

- Versus Racer: **7.26 s / 38.66% more streaming time**, **27.88% lower logical throughput**, and **7.506800 s more complete loading time**.
- Versus the preceding DACS warm startup: **0.54 s / 2.12% more streaming time**, **2.07% lower logical throughput**, and **0.700650 s more complete loading time**.
- The four warm startups using this retained CacheServer, each with a distinct model UID, were **14.01 / 15.22 / 25.50 / 26.04 s**. Source stayed same-node cache. Neither a fast first result nor a slower pair establishes stable performance, a peer-source switch, or a controlled product comparison.

Section 1's new-configuration same-node warm cohort now has **twelve** startups, sections **23–29 / 31 / 37–40**. Equal-startup arithmetic means are **18.62 s streaming / 3.21 GiB/s logical throughput / 25.18 s complete loading**, rounded only after calculation. Unrounded means are **18.6175 s / 3.206715918 GiB/s / 25.17504125 s**. Total bytes divided by total streaming time would instead give **3.05 GiB/s**; the summary table uses the mean of per-startup rates.

Weighting is **seven p5pjx + one 9chqj + four 2xx66 observations**, across three retained server/node instances, not twelve independently reset trials or equal weighting per server. All fast and slow samples remain included, including the first **3.99 GiB/s** observation. Historical averages, the three-startup new cold mean and the four-startup cross-node warm mean remain unchanged. Varying page residency and physical-read conditions mean the warm average is not a pure NVMe statistic.

### 40.6 Inspection scope

Only read-only Kubernetes metadata/log retrieval and process/cgroup/mount/local-metrics inspection were performed. No cluster mutation, restart, cache clearing, model-payload diagnostic download, inference or new benchmark was initiated. Before/after identities were stable. Original sections 2–39 remain unchanged. Kubeconfig, credentials, Blob account/container identifiers and raw private evidence are excluded from publication.

## 41. Same-node warm reuse: fifth 2xx66 replacement returns to 17.96 seconds (2026-12-17)

### 41.1 New startup, isolated evidence and loading speed

**This is another distinct same-node warm startup: 17.96 s / 3.166630 GiB/s CPU streaming and 24.506235 s complete model loading.** It is **8.08 s / 31.03%** faster than the preceding verified 26.04-second observation. The source remains the retained same-node CacheServer, not Blob payload fallback or cross-node peer delivery. This section documents the **2026-12-17 13:19 UTC** inspection request; publication does not imply a new test or another runtime inspection.

This capture was saved in a unique evidence directory with SHA-256 manifests. Raw capture hashes were checked during calculation, final identity verification and publication. The previous physical-I/O snapshot was also checked against its publication manifest. The prior comparison uses section 40's **verified UID `1f7b0c75…` / 32.583716-second full loading**, not the superseded chat values noted there.

| Item | Observed value |
| --- | --- |
| Model Pod | `default/qwen3-coder-30b-a3b-instruct-2xx66-0` |
| Current model UID | **`e6ca12d4-5d84-4e89-a775-0dd672ae5f12`** |
| Pod creation / main-container start | **2026-12-17 13:13:34 / 13:13:45 UTC** |
| Ready transition / restart count | **13:17:36 UTC / 0** |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID **`22b1fdd7-a300-46d2-a055-cc58ea6c23bc`**, main started **08:56:02 UTC**, restart count **0** |
| Placement | Both on **`aks-ws3990175d5-12387939-vmss000000`** |
| Runtime and cache settings | **vLLM 0.34.0**; **24-CPU quota / configured 24-worker pool**, `memory.max=max`, server `CACHESERVER_USE_ZEROCOPY=1` |

Before/after inspection snapshots preserve both Pod UIDs, full Pod specs and container statuses; both remained Ready without restarts.

```text
2026-12-17T13:14:48.532734701Z  Overall time to stream 56.9 GiB of all files to cpu: 17.96s, 3.2 GiB/s
2026-12-17T13:14:50.297789039Z  Model loading took 56.93 GiB memory and 24.506235 seconds
2026-12-17T13:16:15.706531360Z  init engine (profile, create kv cache, warmup model) took 85.37 s (compilation: 33.91 s)
```

The current client's final serviced-byte counter is **61,066,575,656 bytes = 56.8726804629 GiB**. Logical throughput is **56.8726804629 / 17.96 = 3.166630315 GiB/s**. Use file bytes rather than the rounded display or the separate **56.93 GiB memory** field; extra calculated rate digits do not increase timing precision.

| Phase | Duration | Scope |
| --- | ---: | --- |
| CPU streaming | **17.96 s** | Logical application-level throughput, not physical disk or wire bandwidth |
| Complete model loading | **24.506235 s** | Includes streaming; do not add the two durations |
| Engine initialization | **85.37 s** | Includes **33.91 s** compilation; do not add compilation again |
| Main-container start → Ready | **231 s (3m51s)** | Includes other startup work |
| Pod creation → Ready | **242 s (4m02s)** | Includes 11 seconds before the main container started |

### 41.2 Model source: all recorded chunks hit the same-node cache

The model's final counters are:

```text
ReadChunk: Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
```

All **7,538** final model chunk reads hit `RemoteCache`, with **0 `RemoteClient` / 0 PrefetchCache**. Discovery identifies one CacheServer on the model's node. Thus there is **no recorded Blob-provider model payload fallback and no cross-node peer delivery**. `RemoteCache` is an RPC category, not another-node designation; ZeroCopy/SubChunk are separate path classifications.

Server metrics captured at **13:20:04 UTC**, compared with **12:45:27 UTC**:

| Counter | Before | Current | Delta |
| --- | ---: | ---: | ---: |
| Successful cache downloads | **30,457** | **38,011** | **7,554** |
| Download bytes | **246,033,357,600** | **307,202,097,016** | **61,168,739,416** |
| Successful uploads | **7,300** | **7,300** | **0** |
| Uploaded bytes | **61,066,575,656** | **61,066,575,656** | **0** |
| Cache occupancy | **61,066,575,656 bytes** | **61,066,575,656 bytes** | **0** |

Unchanged uploads/occupancy support retained-cache reuse, not origin refill. **The current model log still lacked a periodic `cache_client_*` API flush at the final inspection.** Unlike sections 39–40, this report therefore does **not** claim independent current-client API confirmation of the server's 7,554-download/61,168,739,416-byte increment, nor current-client latency percentiles. Do not copy the previous startup's client metrics into this one.

The current model's final chunk/serviced-byte counters and the server API counters have different scopes. The roughly 35-minute server comparison window is wider than the load itself; lifetime counters alone cannot exclude unrelated attempts or establish per-request physical I/O attribution.

### 41.3 NVMe-backed cache with substantial page-cache service

The active mount remains **`/dev/nvme0n1`**, ext4, subpath `/ssd0`, at **`/var/lib/ssd/cacheserver`**. Actual CacheServer **PID 12** accounting over **12:45:27–13:20:04 UTC**:

| Metric | Previous snapshot | Current snapshot | Delta |
| --- | ---: | ---: | ---: |
| PID 12 `read_bytes` | **27,460,235,264** | **28,867,198,976** | **1,406,963,712 bytes = 1.310337 GiB** |
| PID 12 `write_bytes` | **61,132,783,616** | **61,143,076,864** | **10,293,248 bytes** |
| File-backed memory | **59,669,929,984** | **60,472,270,848** | **802,340,864 bytes** |
| File refault count | **6,707,879** | **7,051,394** | **343,515** |

The current file-backed-memory snapshot is approximately **56.32 GiB**. Physical server reads of approximately **1.31 GiB** are much smaller than the additional approximately **56.97 GiB** cache-download payload, supporting substantial page-cache participation. There were some physical reads: this is **not pure RAM service, zero NVMe I/O, or a full-model physical NVMe reread**.

NVMe cgroup `rbytes` is **28,867,432,448 bytes**, still **233,472 bytes** above the server process counter, matching the prior diagnostic overhead. This capture left server-process physical read/write and NVMe-device I/O unchanged, while root-device **8:0** read accounting increased during diagnostics; do not claim no diagnostic I/O anywhere. `file_dirty` and `file_writeback` were zero at inspection, not proof of no earlier writes. No model payload or cache filename scan was performed.

Because the physical-I/O interval is not load-aligned, these counters cannot yield an exact model disk/memory fraction or NVMe bandwidth computed as **1.31 GiB / 17.96 s**. **3.166630 GiB/s is end-to-end logical throughput from an NVMe-backed cache with page-cache participation.**

### 41.4 Server download tails improved alongside streaming

Successful-download histogram deltas from the two server comparison intervals:

| Server metric | Previous interval: 12:15:58–12:45:27 | Current interval: 12:45:27–13:20:04 |
| --- | ---: | ---: |
| Successful downloads | **7,554** | **7,554** |
| Mean latency from histogram sum/count deltas | **47.346 ms** | **23.055 ms** |
| Requests over 500 ms | **249** | **70** |
| Requests over 1,000 ms | **66** | **11** |

This is evidence that the observed server-side download tail improved while streaming time dropped. It is **correlation, not a diagnosed cause or a controlled optimization experiment**: the server windows exceed individual loads, and current-client latency percentiles are unavailable. These metrics are not inference TTFT/ITL; concurrent request durations must not be added into wall-clock load time.

Server quota-throttling counters remain zero, but that does not prove spare node/client CPU capacity or rule out scheduling/queueing delays. Physical-read volume was smaller than in the previous interval (**1.31 versus 1.99 GiB**), but the roughly 8-second improvement cannot be causally assigned to that difference without aligned request, CPU/scheduling, memory and block-I/O evidence.

### 41.5 Racer comparison and thirteen-startup warm mean

The [Racer reference](racer-test-result.md#summary) was checked at demo master **`42dcb26bd9785bcea6e17b0523dc783b83c240e4`**. Its same-node warm result is the appropriate scenario reference.

| Observation | Scenario | Streaming | Logical throughput | Complete model loading |
| --- | --- | ---: | ---: | ---: |
| **Current 2xx66 replacement, section 41** | **Same-node warm** | **17.96 s** | **3.166630 GiB/s** | **24.506235 s** |
| Previous verified 2xx66 replacement, section 40 | Same-node warm | 26.04 s | 2.184051 GiB/s | 32.583716 s |
| Earlier 2xx66 replacement, section 39 | Same-node warm | 25.50 s | 2.230301 GiB/s | 31.883066 s |
| Racer selected reference | Same-node warm, raw NVMe + memory | 18.78 s | 3.028364 GiB/s | 25.076916 s |

- Versus Racer: **0.82 s / 4.37% less streaming time**, **4.57% higher logical throughput**, and **0.570681 s less complete loading time**.
- Versus the preceding verified DACS warm startup: **8.08 s / 31.03% less streaming time**, **44.99% higher logical throughput**, and **8.077481 s less complete loading time**.
- The five warm startups on this retained CacheServer, with distinct model UIDs, were **14.01 / 15.22 / 25.50 / 26.04 / 17.96 s**. Source stayed same-node cache. The series is variable rather than a monotonic decline or stable performance guarantee; it is not controlled product A/B.

Section 1's new-configuration same-node warm cohort now has **thirteen** startups, sections **23–29 / 31 / 37–41**. Equal-startup arithmetic means are **18.57 s streaming / 3.20 GiB/s logical throughput / 25.12 s complete loading**, rounded only after calculation. Unrounded means are **18.566923… s / 3.203632410 GiB/s / 25.123594… s**. Total bytes divided by total streaming time would instead give **3.06 GiB/s**; the summary table uses the mean of per-startup rates.

Weighting is **seven p5pjx + one 9chqj + five 2xx66 observations**, across three retained server/node instances, not thirteen independently reset trials or equal weighting per server. All fast and slow samples remain included, including the first **3.99 GiB/s** observation. Historical averages, the three-startup new cold mean and the four-startup cross-node warm mean remain unchanged. Varying page residency and physical-read conditions mean the warm average is not a pure NVMe statistic.

### 41.6 Inspection scope

Only read-only Kubernetes metadata/log retrieval and process/cgroup/mount/local-metrics inspection were performed. No cluster mutation, restart, cache clearing, model-payload diagnostic download, inference or new benchmark was initiated. Before/after identities were stable and raw evidence hashes were verified. Original sections 2–40 remain unchanged, including section 40's evidence-reconciliation note. Kubeconfig, credentials, Blob account/container identifiers and raw private evidence are excluded from publication.

## 42. Same-node warm reuse: sixth 2xx66 replacement at 15.35 seconds, with client-counter recheck (2026-12-17)

### 42.1 Observation identity and scope

The **13:30 and 13:54 UTC analysis requests examined the same 13:22 startup**, not two benchmark repetitions. The later inspection adds the client's delayed API-metric flush; it does not add another load. This is a new startup relative to section 41's 13:13 Pod, and contributes **one** observation to the new-configuration same-node warm mean.

| Item | Observed value |
|---|---|
| Model Pod | `default/qwen3-coder-30b-a3b-instruct-2xx66-0` |
| Current model Pod UID | `90944604-153a-4879-90c3-33f468f3489e` |
| Pod created / main container started | **2026-12-17 13:22:08 / 13:22:19 UTC** |
| Ready / restart count | **13:26:00 UTC / 0** |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID `22b1fdd7-a300-46d2-a055-cc58ea6c23bc` |
| CacheServer main container started | **08:56:02 UTC**, no restart |
| Model and cache node | Both on `aks-ws3990175d5-12387939-vmss000000` |
| Post-load cache snapshots | **13:32:40** and **13:55:17 UTC** |

Before/after inventories verify unchanged Pod UIDs, specs and container statuses; the later inspection also matches the first inspection's instances. The configured origin uses an Azure `az://` model URI, but an origin URI does not establish where the weight payload was actually served. No reload, inference request, cache flush, model-payload scan, restart or cluster modification was triggered by either investigation.

### 42.2 Loading speed and startup timing

```text
2026-12-17T13:23:19.753612341Z INFO 12-17 13:23:19 safetensors_streamer.py:236] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 15.35s, 3.7 GiB/s
2026-12-17T13:23:21.490361925Z (EngineCore pid=203) INFO 12-17 13:23:21 [model_runner.py:441] Model loading took 56.93 GiB memory and 21.633181 seconds
```

The current client's final serviced-byte count is **61,066,575,656 bytes = 56.872680463 GiB**, agreeing with this report's 16-shard model size. Therefore `61,066,575,656 / 2^30 / 15.35 = 3.705060616 GiB/s`. This is logical effective CPU-streaming throughput, not physical disk or NIC bandwidth; the logged 56.93 GiB memory allocation is not the file-byte numerator.

| Stage | Duration | Scope |
|---|---:|---|
| CPU weight streaming | **15.35 s** | Included in complete model loading |
| Complete vLLM model loading | **21.633181 s** | Includes streaming and the rest of the model-loading path |
| Engine initialization | **85.00 s** | Profile, KV-cache creation and warmup; includes **33.58 s** compilation |
| Main-container start to Ready | **221 s** | Entire main startup, not just model I/O |
| Pod creation to Ready | **232 s** | Includes the **11 s** before the main container started |

Do not add streaming to complete loading or compilation to engine initialization; those are nested measurements. The complete Pod readiness interval must not be attributed entirely to downloading weights.

### 42.3 Weight source: same-node warm cache, not peer or Blob payload reload

Final current-client model-read statistics at **13:23:19.760671803 UTC**:

```text
ReadChunk stats: MountName= ChunkSize=8388608 Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
ReadFile requested stats: TotalReads=7538 TotalBytes=61066575656
ReadFile serviced stats: TotalReads=7538 TotalBytes=61066575656
```

The last two lines abbreviate the read-size buckets. Discovery names exactly one server, `cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local` (`nServerNodes=1`). That server and the model are on the **same node**. Thus **all 7,538 recorded model chunk reads hit the same-node retained DACS cache**, with **zero recorded Blob-provider payload reads**. `RemoteCache` means the cache-server protocol path, not necessarily a remote physical node. `ZeroCopy` is a delivery-path counter, not evidence that data came from RAM rather than NVMe.

**New evidence from the later inspection:** PID 203 flushed its client API metrics at **13:38:04 UTC**, covering the **13:23:04.427–13:38:04.427** reporting period. Those metrics were not yet present during the first inspection; the later recheck now supports an independent client/server API-counter match.

| Counter | Before load, 13:20:04 | After load, 13:32:40 | Recheck, 13:55:17 | Increment / current-client value |
|---|---:|---:|---:|---:|
| Server download requests | 38,011 | 45,565 | 45,565 | **+7,554**, client requests **7,554** and cache hits **7,554** |
| Server downloaded bytes | 307,202,097,016 | 368,370,836,432 | 368,370,836,432 | **+61,168,739,416**, client downloaded bytes **61,168,739,416** |
| Server upload requests | 7,300 | 7,300 | 7,300 | **0** |
| Server uploaded bytes | 61,066,575,656 | 61,066,575,656 | 61,066,575,656 | **0** |
| Cache occupancy, bytes | 61,066,575,656 | 61,066,575,656 | 61,066,575,656 | **0** |

Client requested bytes are **61,184,037,968**, distinct from downloaded bytes. API counts/bytes and chunk/file counts have different scopes: do not equate 7,554 requests with 7,538 chunks, force API byte totals to equal one model pass, or treat them as physical NVMe or wire bytes. No additional downloads or uploads occurred between the two post-load snapshots. These counters establish recorded weight-payload reuse, not an absence of all Blob metadata/control-plane access.

### 42.4 NVMe backing versus actual physical reads and page-cache service

Actual mount evidence identifies **ext4 on `/dev/nvme0n1`, subdirectory `/ssd0`**, mounted at `/var/lib/ssd/cacheserver`; the cache directory is `/var/lib/ssd/cacheserver/cache-sample/cache`. CacheServer remains configured with **24 CPU / 24 workers**, `memory.max=max`, and `CACHESERVER_USE_ZEROCOPY=1`.

| Runtime evidence | 13:20:04 before load | 13:32:40 after load | 13:55:17 recheck |
|---|---:|---:|---:|
| CacheServer PID 12 `read_bytes` | 28,867,198,976 | 29,471,887,360 | 29,471,887,360 |
| CacheServer cgroup NVMe `rbytes` | 28,867,432,448 | 29,472,120,832 | 29,472,120,832 |
| cgroup `memory.stat file`, bytes | 60,472,270,848 | 60,684,836,864 | 60,684,836,864 |
| cgroup `workingset_refault_file` | 7,051,394 | 7,199,027 | 7,199,027 |

Both process and NVMe-cgroup physical reads increased by **604,688,384 bytes = 0.563159943 GiB** over the narrower **13:20:04–13:32:40** interval. The cgroup's constant **233,472-byte** excess over the process counter predates this load; do not attribute it again. The later recheck adds **zero** physical-read bytes. File-backed memory charge is approximately **56.517 GiB**, and file-page refaults increased by **147,633**, consistent with some physical refill and substantial page-cache service.

This supports a **page-cache-heavy, NVMe-backed same-node warm load**, not RAM-only service or a pure-NVMe bandwidth measurement. The observation window is broader than 15.35 seconds, file memory charge is not a per-file residency measurement, and physical I/O may include readahead or other activity. Do not infer exact disk/RAM byte fractions from their ratio. Process physical writes increased **4,411,392 bytes** in the first interval and another **5,881,856 bytes** before the recheck; unchanged later read accounting does not mean no disk I/O or no writes. No CPU throttling was recorded in the inspected cumulative cgroup counters.

### 42.5 Latency and comparison with Racer and the preceding startup

The newly available client histogram covers **7,554 download requests**: mean **50.11 ms**, P50 **23 ms**, P95 **117 ms**, P99 **767 ms**, maximum **1,108 ms**. These are client cache-download latencies, not inference TTFT/ITL or disk-only latency.

Server successful-download histogram deltas cover 7,554 requests in each compared interval. Against section 41, their mean improved from **23.055 ms to 19.363 ms** and the count above 500 ms fell **70 → 58**, but the count above 1,000 ms rose **11 → 19**. Thus not every tail statistic improved. Server and client latency scopes differ; neither a cause of the variation nor a direct latency-to-streaming-time decomposition is established.

Racer's reference was fetched again from `master`, pinned at [`8b1237ac6f6460668ed0bfb6affd1609ba38be1d`](https://github.com/andyzhangx/demo/blob/8b1237ac6f6460668ed0bfb6affd1609ba38be1d/llm/distributed-cache/racer-test-result.md). All rates below use the same exact model-byte numerator.

| Observation | Actual source classification | CPU streaming | Logical throughput | Complete model loading |
|---|---|---:|---:|---:|
| **Current DACS, section 42** | **Same-node warm, page-cache-heavy NVMe-backed files** | **15.35 s** | **3.705061 GiB/s** | **21.633181 s** |
| DACS preceding startup, section 41 | Same-node warm, page-cache participation | 17.96 s | 3.166630 GiB/s | 24.506235 s |
| Racer section 31 | Same-node warm raw NVMe plus memory | 18.78 s | 3.028364 GiB/s | 25.076916 s |
| Racer section 29 | Cross-node peer-dominant warm reuse | 26.79 s | 2.122907 GiB/s | 33.026847 s |
| Racer section 34 | Blob-origin-fill-dominant cold load | 40.70 s | 1.397363 GiB/s | 47.805247 s |

Against the closest Racer **same-node warm** reference, current streaming takes **18.26% less time**, logical throughput is **22.35% higher**, and complete loading is **3.443735 s shorter**. Racer's reference reports **+3,791 disk / +64 memory / 0 peer / 0 origin-fill hits**, with raw-NVMe evidence; the current DACS path uses ext4 cached files with substantial OS page-cache service. These are **not a controlled architecture A/B or evidence of 22.35% higher physical NVMe bandwidth**. The peer and origin-fill rows are different-source context, not same-condition comparisons.

Against the immediately preceding distinct DACS startup, streaming takes **14.53% less time**, logical throughput is **17.00% higher**, and complete loading is **2.873054 s shorter**. Six warm loads on this retained cache now measure **14.01 / 15.22 / 25.50 / 26.04 / 17.96 / 15.35 s**. All used same-node warm cache; the sequence shows variability, not a guaranteed stable rate or a diagnosed cause.

**Summary:** the two inspections document **one** 15.35-second startup. Add it once to the warm cohort: **14 startups**, mean streaming **18.34 s**, arithmetic mean throughput **3.24 GiB/s**, mean complete loading **24.87 s**. Cold and cross-node warm cohorts are unchanged. Raw-evidence hashes, identity checks, byte/counter reconciliation and calculations were verified before publication; no new runtime test was run.

## 43. Same-node warm reuse: seventh 2xx66 replacement at 15.19 seconds (2026-12-17)

### 43.1 New startup identity and observation scope

This **14:12 UTC investigation** examined a genuinely new Pod created at **13:56:58 UTC**. It is not another inspection of section 42's 13:22 startup. The same retained CacheServer serves the new model Pod, and this result contributes **one additional startup** to the new-configuration same-node warm cohort.

| Item | Observed value |
|---|---|
| Model Pod | `default/qwen3-coder-30b-a3b-instruct-2xx66-0` |
| Model Pod UID | `fb1e78b0-353a-40a6-a067-757bebbbc077` |
| Pod created / main container started | **2026-12-17 13:56:58 / 13:57:09 UTC** |
| Ready / restart count | **14:00:50 UTC / 0** |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID `22b1fdd7-a300-46d2-a055-cc58ea6c23bc` |
| CacheServer main container started | **08:56:02 UTC**, no restart |
| Model and cache node | Both on `aks-ws3990175d5-12387939-vmss000000` |
| Pre-load / post-load cache snapshots | **13:55:17 / 14:13:21 UTC** |

Before/after inventories verify unchanged current Pod UIDs, specs and container statuses. The cache's identity, spec and container state also match the preceding inspection, whereas the model UID is new. The analysis was read-only: no restart, cache clearing, model-payload scan, inference request, reload or cluster modification was triggered.

### 43.2 Loading speed and readiness timing

```text
2026-12-17T13:58:09.201918042Z INFO 12-17 13:58:09 safetensors_streamer.py:236] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 15.19s, 3.7 GiB/s
2026-12-17T13:58:10.960615528Z (EngineCore pid=203) INFO 12-17 13:58:10 [model_runner.py:441] Model loading took 56.93 GiB memory and 21.589462 seconds
```

Current requested and serviced model bytes both equal **61,066,575,656 bytes = 56.872680463 GiB**, agreeing with this report's 16-shard model size. Thus `61,066,575,656 / 2^30 / 15.19 = 3.744086930 GiB/s`. This is effective logical CPU-streaming throughput, not physical NVMe or wire bandwidth; the 56.93 GiB allocation in the vLLM log is not the file-size numerator.

| Stage | Duration | Scope |
|---|---:|---|
| CPU weight streaming | **15.19 s** | Included in complete model loading |
| Complete model loading | **21.589462 s** | Streaming plus the rest of the model-loading path |
| Engine initialization | **84.32 s** | Includes **33.56 s** compilation |
| Main-container start to Ready | **221 s** | Entire main startup, not just model I/O |
| Pod creation to Ready | **232 s** | Includes **11 s** before the main container started |

These are overlapping/nested timings, not additive stages. In particular, do not add streaming to complete loading or compilation to engine initialization, and do not attribute all startup-to-Ready latency to downloading weights.

### 43.3 Source: same-node warm cache, independently matched client/server counters

The final available model-read statistics report:

```text
ReadChunk stats: MountName= ChunkSize=8388608 Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
ReadFile requested stats: TotalReads=7538 TotalBytes=61066575656
ReadFile serviced stats: TotalReads=7538 TotalBytes=61066575656
```

The read-size buckets are omitted above. These complete read counters were emitted at approximately **13:58:04 UTC**, before the streamer's 13:58:09 completion message; they are source/byte evidence, not the timestamp at which every loader operation finished. Discovery identifies exactly one server (`nServerNodes=1`), `cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local`, on the **same node** as the model.

Consequently **all 7,538 recorded model chunk reads hit the same-node retained DACS cache**, with **0 RemoteClient / 0 PrefetchCache**. This is **not cross-node peer reuse**, even though the client labels the server path `RemoteCache`. No Blob-provider weight-payload reads are recorded for this load. The configured Azure `az://` origin does not establish actual payload source, and the result does not rule out Blob metadata/control-plane requests. `ZeroCopy` is a delivery-path counter, not a physical disk-versus-RAM attribution.

The current client's metric flush at **14:12:54 UTC** covers **13:57:54.031–14:12:54.032**. It independently matches the retained server's pre/post-load API-counter deltas:

| Counter | Before load, 13:55:17 | After load, 14:13:21 | Increment / current-client value |
|---|---:|---:|---:|
| Server download requests | 45,565 | 53,119 | **+7,554**; client requests **7,554**, cache hits **7,554** |
| Server downloaded bytes | 368,370,836,432 | 429,539,575,848 | **+61,168,739,416**; client downloaded bytes **61,168,739,416** |
| Server upload requests | 7,300 | 7,300 | **0** |
| Server uploaded bytes | 61,066,575,656 | 61,066,575,656 | **0** |
| Cache occupancy, bytes | 61,066,575,656 | 61,066,575,656 | **0** |

Client requested bytes are **61,184,037,968**. API request/byte counters and model chunk/file counters have different scopes; 7,554 requests need not equal 7,538 chunks, and API byte totals need not equal one model pass. They are not measurements of physical disk or NIC traffic. Together with unchanged uploads and occupancy, the counters support retained-cache reuse without a new weight-payload fill.

### 43.4 NVMe backing, physical I/O and page-cache participation

The unchanged cache spec configures **24 CPU / 24 workers**, `memory.max=max` and `CACHESERVER_USE_ZEROCOPY=1`. Actual mount evidence again identifies **ext4 on `/dev/nvme0n1`, subdirectory `/ssd0`**, mounted at `/var/lib/ssd/cacheserver`, with cache files under `/var/lib/ssd/cacheserver/cache-sample/cache`.

| Runtime evidence | 13:55:17 before load | 14:13:21 after load | Delta |
|---|---:|---:|---:|
| CacheServer PID 12 `read_bytes` | 29,471,887,360 | 29,864,026,112 | **392,138,752 bytes** |
| CacheServer cgroup NVMe `rbytes` | 29,472,120,832 | 29,864,259,584 | **392,138,752 bytes** |
| cgroup `memory.stat file`, bytes | 60,684,836,864 | 60,864,819,200 | **179,982,336 bytes** |
| cgroup `workingset_refault_file` | 7,199,027 | 7,294,764 | **95,737** |

Physical reads increased by only **0.365207672 GiB**, compared with **56.872680463 GiB** of logical model reads. Post-load file-backed memory charge is approximately **56.684780121 GiB**. Read accounting was stable during the metrics collection itself. These observations support **substantial page-cache service plus some physical NVMe refill**, not RAM-only service or a pure-NVMe bandwidth benchmark.

The physical-I/O window spans **18 min 04 s**, not an isolated 15.19-second trace. File memory charge is not a per-file residency map, and physical I/O may include readahead and unrelated activity; do not infer an exact RAM/NVMe hit fraction or assign every interval read to this model. The cgroup's constant **233,472-byte** excess over the process counter predates this load. Process physical writes increased by **5,881,856 bytes**; do not describe the interval as having no disk I/O or no writes. No CPU throttling was recorded in the inspected cumulative cgroup counters.

### 43.5 Latency and reference comparisons

The current-client download histogram contains **7,554 requests**:

| Client download latency | Previous startup, section 42 | Current startup |
|---|---:|---:|
| Mean | 50.11 ms | **42.73 ms** |
| P50 | 23 ms | **23 ms** |
| P95 | 117 ms | **68 ms** |
| P99 | 767 ms | **879 ms** |
| Maximum | 1,108 ms | **1,073 ms** |

Mean and P95 improve, but P99 worsens; this is not uniform tail-latency improvement. These are cache-download latencies, not inference TTFT/ITL or disk-only latency. Separately, the server successful-download histogram deltas show mean **19.363 → 17.959 ms**, but requests above 500 ms increase **58 → 68** and above 1,000 ms increase **19 → 24**. Server and client latency scopes differ, and these observations do not establish the cause of the loading-time variation.

The Racer reference was fetched again at `demo/master` commit [`d14420affe4d8b30727bcd940beaf9daa33bf0b7`](https://github.com/andyzhangx/demo/blob/d14420affe4d8b30727bcd940beaf9daa33bf0b7/llm/distributed-cache/racer-test-result.md); its bytes are unchanged from the section 42 reference. Rates below use the same exact model-byte numerator.

| Observation | Actual source classification | CPU streaming | Logical throughput | Complete model loading |
|---|---|---:|---:|---:|
| **Current DACS, section 43** | **Same-node warm, page-cache-heavy NVMe-backed files** | **15.19 s** | **3.744087 GiB/s** | **21.589462 s** |
| DACS preceding startup, section 42 | Same-node warm, page-cache-heavy NVMe-backed files | 15.35 s | 3.705061 GiB/s | 21.633181 s |
| Racer section 31 | Same-node warm raw NVMe plus memory | 18.78 s | 3.028364 GiB/s | 25.076916 s |
| Racer section 29 | Cross-node peer-dominant warm reuse | 26.79 s | 2.122907 GiB/s | 33.026847 s |
| Racer section 34 | Blob-origin-fill-dominant cold load | 40.70 s | 1.397363 GiB/s | 47.805247 s |

Against the closest Racer **same-node warm** sample, current streaming takes **19.12% less time**, logical throughput is **23.63% higher**, and complete loading is **3.487454 s shorter**. Racer's reference reports **+3,791 disk / +64 memory / 0 peer / 0 origin-fill hits** with raw-NVMe evidence, whereas the current DACS path has substantial OS page-cache service. This is **not a controlled architecture A/B or a claim of 23.63% higher physical NVMe bandwidth**. The peer and origin-fill rows are different-source context, not same-condition comparisons.

Against section 42, streaming takes **1.04% less time** and logical throughput is **1.05% higher**; complete loading is only **0.043719 s shorter**. The seven warm startups on this retained cache measure **14.01 / 15.22 / 25.50 / 26.04 / 17.96 / 15.35 / 15.19 s**. The latest pair is close, but the wider sequence does not establish guaranteed stable performance or statistical significance.

**Summary:** add this new UID once to the warm cohort: **15 startups**, mean streaming **18.13 s**, arithmetic mean throughput **3.27 GiB/s**, mean complete loading **24.66 s**. Cold and cross-node warm cohorts are unchanged. Raw-evidence hashes, instance identity, client/server counters, physical-I/O increments and calculations were verified; no runtime test was initiated by the investigation.

## 44. Same-node warm reuse: eighth 2xx66 replacement at 13.74 seconds (2026-12-17)

### 44.1 New startup identity and scope

The **14:22 UTC investigation** examined a new model Pod created at **14:18:43 UTC**, not a reinspection of section 43's 13:56 startup. It contributes **one additional startup** to the new-configuration same-node warm cohort. The cache remains the same retained instance.

| Item | Observed value |
|---|---|
| Model Pod | `default/qwen3-coder-30b-a3b-instruct-2xx66-0` |
| New model Pod UID | `3fb8ca1a-9ed3-4151-adb6-a42356b79ef6` |
| Pod created / main container started | **2026-12-17 14:18:43 / 14:18:55 UTC** |
| Ready / restart count | **14:22:36 UTC / 0** |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID `22b1fdd7-a300-46d2-a055-cc58ea6c23bc` |
| CacheServer main container started | **08:56:02 UTC**, no restart |
| Model and cache node | Both on `aks-ws3990175d5-12387939-vmss000000` |
| Pre-load / post-load cache snapshots | **14:13:21 / 14:23:32 UTC** |

Before/after inventories verify unchanged current UIDs, specs and container statuses; the cache also matches the preceding observation's identity, spec and container state. The investigation was read-only: no restart, cache clearing, model-payload scan, inference request, reload or cluster modification was triggered.

### 44.2 Loading speed and readiness timing

```text
2026-12-17T14:19:54.562446914Z INFO 12-17 14:19:54 safetensors_streamer.py:236] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 13.74s, 4.1 GiB/s
2026-12-17T14:19:56.274525138Z (EngineCore pid=203) INFO 12-17 14:19:56 [model_runner.py:441] Model loading took 56.93 GiB memory and 20.185968 seconds
```

Current requested and serviced model bytes both equal **61,066,575,656 bytes = 56.872680463 GiB**, agreeing with this report's 16-shard model size. Therefore `61,066,575,656 / 2^30 / 13.74 = 4.139205274 GiB/s`. This is effective logical CPU-streaming throughput, not physical NVMe or wire bandwidth; vLLM's logged memory allocation is not the file-byte numerator.

| Stage | Duration | Scope |
|---|---:|---|
| CPU weight streaming | **13.74 s** | Included in complete model loading |
| Complete model loading | **20.185968 s** | Streaming plus the rest of the model-loading path |
| Engine initialization | **85.24 s** | Includes **33.84 s** compilation |
| Main-container start to Ready | **221 s** | Entire main startup, unchanged from section 43 |
| Pod creation to Ready | **233 s** | Includes **12 s** before the main container started |

These timings overlap; do not add streaming to complete loading or compilation to engine initialization. Faster weight loading did **not** shorten the observed 221-second main-to-Ready interval in the latest pair. No cause for that unchanged readiness interval is established by these measurements alone.

### 44.3 Source: same-node warm cache, with a client-metric availability limitation

Final available model-read statistics at approximately **14:19:50 UTC** report:

```text
ReadChunk stats: MountName= ChunkSize=8388608 Total=7538 PrefetchCache=0 RemoteCache=7538 RemoteClient=0 ZeroCopy=7032 SubChunk=361
ReadFile requested stats: TotalReads=7538 TotalBytes=61066575656
ReadFile serviced stats: TotalReads=7538 TotalBytes=61066575656
```

Read-size buckets are omitted above. These counters precede the streamer's 14:19:54 completion message; they establish source and serviced bytes, not completion of every loader operation. Discovery names exactly one server (`nServerNodes=1`), `cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local`, located on the **same node** as the model.

Thus **all 7,538 recorded model chunk reads hit the retained same-node cache**, with **0 RemoteClient / 0 PrefetchCache**: no recorded Blob-provider weight-payload reads and no cross-node peer. `RemoteCache` denotes a cache-server protocol path, not physical placement on another node. `ZeroCopy` is a delivery-path counter, not a disk-versus-RAM attribution. The configured Azure origin does not establish actual payload source, and zero recorded origin weight reads does not exclude Blob metadata/control-plane access.

| Server counter | Before load, 14:13:21 | After load, 14:23:32 | Increment |
|---|---:|---:|---:|
| Download requests | 53,119 | 60,673 | **7,554** |
| Downloaded bytes | 429,539,575,848 | 490,708,315,264 | **61,168,739,416** |
| Upload requests | 7,300 | 7,300 | **0** |
| Uploaded bytes | 61,066,575,656 | 61,066,575,656 | **0** |
| Cache occupancy, bytes | 61,066,575,656 | 61,066,575,656 | **0** |

Together with the current chunk-source counters, unchanged uploads and occupancy support retained-cache reuse without a new weight-payload fill. API requests/bytes differ in scope from model chunks/file bytes and are not physical disk or NIC counters.

**Important evidence boundary:** the current Pod's periodic `cache_client_*` API metrics were **not yet present** in either captured model log. Therefore this section does **not** claim an independent current-client API match for the server's 7,554 requests/61,168,739,416 bytes, nor current-client latency percentiles. Section 43's client flush belongs to a different Pod UID and must not be reused here. The current model chunk counters and server deltas are available; the delayed client API flush is not.

### 44.4 NVMe backing versus physical reads and page-cache service

Actual mount evidence identifies **ext4 on `/dev/nvme0n1`, subdirectory `/ssd0`**, mounted at `/var/lib/ssd/cacheserver`, with cache files under `/var/lib/ssd/cacheserver/cache-sample/cache`. The configuration remains **24 CPU / 24 workers**, `CACHESERVER_USE_ZEROCOPY=1`; runtime `memory.max` remains `max`.

| Runtime evidence | 14:13:21 before load | 14:23:32 after load | Delta |
|---|---:|---:|---:|
| CacheServer PID 12 `read_bytes` | 29,864,026,112 | 30,079,475,712 | **215,449,600 bytes** |
| CacheServer cgroup NVMe `rbytes` | 29,864,259,584 | 30,079,709,184 | **215,449,600 bytes** |
| cgroup `memory.stat file`, bytes | 60,864,819,200 | 60,118,401,024 | **−746,418,176 bytes** |
| cgroup `workingset_refault_file` | 7,294,764 | 7,347,364 | **52,600** |

The identical process/NVMe-cgroup physical-read increment is **0.200653076 GiB**, compared with **56.872680463 GiB** of logical model reads. Post-load file-backed memory charge is about **55.989624023 GiB**. Read accounting was stable during metrics collection. These observations support **substantial page-cache service plus some physical NVMe reads/refill**, not RAM-only service or a pure-NVMe bandwidth benchmark.

The I/O window spans **10 min 11 s**, not an isolated 13.74-second trace. File memory charge is not a per-file residency measurement; readahead and other activity can contribute to physical I/O. Do not infer exact disk/RAM fractions or assign all interval I/O to this load. The cgroup's constant **233,472-byte** excess over the process counter predates it. Process physical writes increased **2,940,928 bytes**, so this is not a no-writes/no-I/O observation. No CPU throttling was recorded in the inspected cumulative cgroup counters.

### 44.5 Server latency and comparison with Racer and the preceding startup

Server successful-download histogram deltas cover **7,554 requests** in each interval:

| Server download metric | Previous startup, section 43 | Current startup |
|---|---:|---:|
| Mean | 17.959 ms | **13.005 ms** |
| Requests above 500 ms | 68 | **12** |
| Requests above 1,000 ms | 24 | **0** |

These are server API timings, not current-client percentiles, inference TTFT/ITL or disk-only latency. The improvements are consistent with faster service in this sample, but do not by themselves establish the cause of the streaming speedup.

The Racer reference was fetched again at `demo/master` commit [`4f714f630e6f9b656be0a3f3061d447fe2b83684`](https://github.com/andyzhangx/demo/blob/4f714f630e6f9b656be0a3f3061d447fe2b83684/llm/distributed-cache/racer-test-result.md); its bytes are unchanged from section 43's reference. Rates below use the same exact model-byte numerator.

| Observation | Actual source classification | CPU streaming | Logical throughput | Complete model loading |
|---|---|---:|---:|---:|
| **Current DACS, section 44** | **Same-node warm, page-cache-heavy NVMe-backed files** | **13.74 s** | **4.139205 GiB/s** | **20.185968 s** |
| DACS preceding startup, section 43 | Same-node warm, page-cache-heavy NVMe-backed files | 15.19 s | 3.744087 GiB/s | 21.589462 s |
| Racer section 31 | Same-node warm raw NVMe plus memory | 18.78 s | 3.028364 GiB/s | 25.076916 s |
| Racer section 29 | Cross-node peer-dominant warm reuse | 26.79 s | 2.122907 GiB/s | 33.026847 s |
| Racer section 34 | Blob-origin-fill-dominant cold load | 40.70 s | 1.397363 GiB/s | 47.805247 s |

Against the closest Racer **same-node warm** sample, current streaming takes **26.84% less time**, logical throughput is **36.68% higher**, and complete loading is **4.890948 s shorter**. Racer's reference reports **+3,791 disk / +64 memory / 0 peer / 0 origin-fill hits** with raw-NVMe evidence, whereas the current DACS path has substantial OS page-cache service. These are **not a controlled architecture A/B or a claim of 36.68% higher physical NVMe bandwidth**. Peer and origin-fill rows are different-source context, not same-condition comparisons.

Against section 43, streaming takes **9.55% less time**, logical throughput is **10.55% higher**, and complete loading is **1.403494 s shorter**. The eight warm startups on this retained cache measure **14.01 / 15.22 / 25.50 / 26.04 / 17.96 / 15.35 / 15.19 / 13.74 s**. This is the fastest of those eight observations, not proof of stable performance, statistical significance or independent reset trials.

**Summary:** add this new UID once to the warm cohort: **16 startups**, mean streaming **17.85 s**, arithmetic mean throughput **3.33 GiB/s**, mean complete loading **24.38 s**. Cold and cross-node warm cohorts are unchanged. Raw-evidence hashes, instance identity, chunk-source/server counters, physical-I/O increments and calculations were verified; no runtime test was initiated by the investigation.

## 45. Same-node warm reuse: ninth 2xx66 replacement at 13.51 seconds (2026-12-17)

### 45.1 New startup identity and scope

The **14:33 UTC investigation** examined a new model Pod created at **14:27:19 UTC**, not another inspection of section 44's 14:18 startup. It contributes **one additional startup** to the new-configuration same-node warm cohort. The cache remains the same retained instance.

| Item | Observed value |
|---|---|
| Model Pod | `default/qwen3-coder-30b-a3b-instruct-2xx66-0` |
| New model Pod UID | `5855aefa-3959-4627-9855-eff241102234` |
| Pod created / main container started | **2026-12-17 14:27:19 / 14:27:30 UTC** |
| Ready / restart count | **14:31:11 UTC / 0** |
| Retained CacheServer | `kaito-workspace/cache-sample-0`, UID `22b1fdd7-a300-46d2-a055-cc58ea6c23bc` |
| CacheServer main container started | **08:56:02 UTC**, no restart |
| Model and cache node | Both on `aks-ws3990175d5-12387939-vmss000000` |
| Pre-load / post-load cache snapshots | **14:23:32 / 14:34:13 UTC** |

Before/after inventories verify unchanged current UIDs, specs and container statuses; the cache also matches the preceding observation's identity, spec and container state. The investigation was read-only: no restart, cache clearing, model-payload scan, inference request, reload or cluster modification was triggered.

### 45.2 Loading speed and readiness timing

```text
2026-12-17T14:28:28.659508792Z INFO 12-17 14:28:28 safetensors_streamer.py:236] [RunAI Streamer] Overall time to stream 56.9 GiB of all files to cpu: 13.51s, 4.2 GiB/s
2026-12-17T14:28:30.379467653Z (EngineCore pid=203) INFO 12-17 14:28:30 [model_runner.py:441] Model loading took 56.93 GiB memory and 19.875362 seconds
```

Current requested and serviced model bytes both equal **61,066,575,656 bytes = 56.872680463 GiB**, agreeing with this report's 16-shard model size. Therefore `61,066,575,656 / 2^30 / 13.51 = 4.209672869 GiB/s`. This is effective logical CPU-streaming throughput, not physical NVMe or wire bandwidth; vLLM's logged memory allocation is not the file-byte numerator.

| Stage | Duration | Scope |
|---|---:|---|
| CPU weight streaming | **13.51 s** | Included in complete model loading |
| Complete model loading | **19.875362 s** | Streaming plus the rest of the model-loading path |
| Engine initialization | **84.65 s** | Includes **33.81 s** compilation |
| Main-container start to Ready | **221 s** | Entire main startup, unchanged from section 44 |
| Pod creation to Ready | **232 s** | Includes **11 s** before the main container started |

These timings overlap; do not add streaming to complete loading or compilation to engine initialization. Faster weight loading did not shorten the observed 221-second main-to-Ready interval. The available measurements do not identify the cause of the unchanged readiness interval.

### 45.3 Source: 7,537 same-node CacheServer hits plus one client-prefetch hit

Final available model-read statistics at **14:28:25.171365632 UTC** report:

```text
ReadChunk stats: MountName= ChunkSize=8388608 Total=7538 PrefetchCache=1 RemoteCache=7537 RemoteClient=0 ZeroCopy=7032 SubChunk=361
ReadFile requested stats: TotalReads=7538 TotalBytes=61066575656
ReadFile serviced stats: TotalReads=7538 TotalBytes=61066575656
```

Read-size buckets are omitted above. These counters precede the streamer's 14:28:28 completion message; they establish source and serviced bytes, not completion of every loader operation. Discovery names exactly one server (`nServerNodes=1`), `cache-sample-0.cache-sample.kaito-workspace.svc.cluster.local`, located on the **same node** as the model.

Unlike section 44, this load records **7,537 `RemoteCache` hits and one `PrefetchCache` hit**, not 7,538 direct CacheServer hits. The latter was served by the client's prefetch cache. `RemoteClient=0` means no recorded direct Blob-provider weight-payload reads; unchanged cache uploads below also support warm reuse rather than a new weight fill. There is **no cross-node peer** in the discovered topology. `RemoteCache` denotes a cache-server protocol path, not physical placement on another node; `ZeroCopy` is a delivery-path counter, not a disk-versus-RAM attribution.

**Prefetch attribution boundary:** these aggregate counters do not independently trace the single prefetch entry's original fill path. They establish the layer serving that read, not a complete provenance trace. Blob SDK initialization merely configures the origin client and is not proof of a payload download. No recorded direct origin weight reads does not exclude Blob metadata/control-plane access.

| Server counter | Before load, 14:23:32 | After load, 14:34:13 | Increment |
|---|---:|---:|---:|
| Download requests | 60,673 | 68,226 | **7,553** |
| Downloaded bytes | 490,708,315,264 | 551,876,361,960 | **61,168,046,696** |
| Upload requests | 7,300 | 7,300 | **0** |
| Uploaded bytes | 61,066,575,656 | 61,066,575,656 | **0** |
| Cache occupancy, bytes | 61,066,575,656 | 61,066,575,656 | **0** |

This is **one fewer API download request and 692,720 fewer API bytes** than section 44. Do not infer a one-to-one mapping between that difference and the prefetch entry from aggregate counts alone. API requests/bytes have a different scope from model chunks/file bytes and are not physical disk or NIC counters.

**Client metric availability:** the current Pod's periodic `cache_client_*` API metrics were **not yet present** in either captured model log. Consequently there is **no independent current-client API match** for the server's 7,553 requests/61,168,046,696 bytes, and no current-client latency percentiles to report. Do not reuse another Pod UID's periodic metrics. Current model-read counters and server deltas are available; the delayed client API flush is not.

### 45.4 NVMe backing versus physical reads and page-cache service

Actual mount evidence identifies **ext4 on `/dev/nvme0n1`, subdirectory `/ssd0`**, mounted at `/var/lib/ssd/cacheserver`, with cache files under `/var/lib/ssd/cacheserver/cache-sample/cache`. The configuration remains **24 CPU / 24 workers**, `CACHESERVER_USE_ZEROCOPY=1`; runtime `memory.max` remains `max`.

| Runtime evidence | 14:23:32 before load | 14:34:13 after load | Delta |
|---|---:|---:|---:|
| CacheServer PID 12 `read_bytes` | 30,079,475,712 | 31,049,203,712 | **969,728,000 bytes** |
| CacheServer cgroup NVMe `rbytes` | 30,079,709,184 | 31,049,437,184 | **969,728,000 bytes** |
| cgroup `memory.stat file`, bytes | 60,118,401,024 | 60,997,754,880 | **879,353,856 bytes** |
| cgroup `workingset_refault_file` | 7,347,364 | 7,584,114 | **236,750** |

The identical process/NVMe-cgroup physical-read increment is **0.903129578 GiB**, compared with **56.872680463 GiB** of logical model reads. Post-load file-backed memory charge is about **56.808586121 GiB**. Read accounting was stable during metrics collection. These observations support **substantial page-cache service plus some physical NVMe reads/refill**, not RAM-only service or a pure-NVMe bandwidth benchmark.

The I/O window spans **10 min 41 s**, not an isolated 13.51-second trace. File memory charge is not a per-file residency measurement; readahead and other activity can contribute to physical I/O. Do not infer exact disk/RAM fractions or assign all interval I/O to this load. The cgroup's constant **233,472-byte** excess over the process counter predates it. Process physical writes increased **2,940,928 bytes**, so this is not a no-writes/no-I/O observation. No CPU throttling was recorded in the inspected cumulative cgroup counters.

### 45.5 Server latency and comparison with Racer and the preceding startup

| Server successful-download metric | Previous startup, section 44 | Current startup |
|---|---:|---:|
| Requests in histogram delta | 7,554 | **7,553** |
| Mean | 13.005 ms | **13.978 ms** |
| Requests above 500 ms | 12 | **11** |
| Requests above 1,000 ms | 0 | **0** |

The server mean is slightly worse even though the complete streaming interval is faster. Interval physical reads also increase from approximately **0.201 GiB to 0.903 GiB**. Not every metric improved, and neither a single latency counter nor physical-read volume alone establishes the cause of the loading-time variation. These are server API timings, not current-client percentiles, inference TTFT/ITL or disk-only latency.

The Racer reference was fetched again at `demo/master` commit [`3d1246a0e6db80e9da666186a0e7b28f938cf60f`](https://github.com/andyzhangx/demo/blob/3d1246a0e6db80e9da666186a0e7b28f938cf60f/llm/distributed-cache/racer-test-result.md); its bytes are unchanged from section 44's reference. Rates below use the same exact model-byte numerator.

| Observation | Actual source classification | CPU streaming | Logical throughput | Complete model loading |
|---|---|---:|---:|---:|
| **Current DACS, section 45** | **Same-node warm: 7,537 CacheServer hits plus one client-prefetch hit; page-cache-heavy NVMe-backed files** | **13.51 s** | **4.209673 GiB/s** | **19.875362 s** |
| DACS preceding startup, section 44 | Same-node warm, page-cache-heavy NVMe-backed files | 13.74 s | 4.139205 GiB/s | 20.185968 s |
| Racer section 31 | Same-node warm raw NVMe plus memory | 18.78 s | 3.028364 GiB/s | 25.076916 s |
| Racer section 29 | Cross-node peer-dominant warm reuse | 26.79 s | 2.122907 GiB/s | 33.026847 s |
| Racer section 34 | Blob-origin-fill-dominant cold load | 40.70 s | 1.397363 GiB/s | 47.805247 s |

Against the closest Racer **same-node warm** sample, current streaming takes **28.06% less time**, logical throughput is **39.01% higher**, and complete loading is **5.201554 s shorter**. Racer's reference reports **+3,791 disk / +64 memory / 0 peer / 0 origin-fill hits** with raw-NVMe evidence, whereas the current DACS path has substantial OS page-cache service. These are **not a controlled architecture A/B or a claim of 39.01% higher physical NVMe bandwidth**. Peer and origin-fill rows are different-source context, not same-condition comparisons.

Against section 44, streaming takes **1.67% less time**, logical throughput is **1.70% higher**, and complete loading is **0.310606 s shorter**. The nine warm startups on this retained cache measure **14.01 / 15.22 / 25.50 / 26.04 / 17.96 / 15.35 / 15.19 / 13.74 / 13.51 s**. This is the fastest of those nine observations, not proof of stable performance, statistical significance or independent reset trials.

**Summary:** add this new UID once to the warm cohort: **17 startups**, mean streaming **17.60 s**, arithmetic mean throughput **3.38 GiB/s**, mean complete loading **24.11 s**. Cold and cross-node warm cohorts are unchanged. Raw-evidence hashes, instance identity, chunk-source/server counters, physical-I/O increments and calculations were verified; no runtime test was initiated by the investigation.
