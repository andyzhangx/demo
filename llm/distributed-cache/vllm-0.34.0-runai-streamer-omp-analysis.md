# Why vLLM 0.34.0 still needs OMP_NUM_THREADS=1 for this Racer model-loading workload

## Executive summary

**The installed vLLM contains the upstream fix, but the deployed RunAI streamer does not expose the API needed to activate its no-clone path.** `runai-model-streamer==0.16.0` has no `owned` parameter on `SafetensorsStreamer.stream_files()`. Consequently, vLLM 0.34.0 deliberately retains a per-tensor `clone()` for compatibility and correctness.

Separately, vLLM's automatic reduction of Torch threads to one happens **after model loading**, for steady-state serving. It cannot improve the loading that has already completed. External `OMP_NUM_THREADS=1` applies from process startup and remains a useful workaround for the observed loading path.

This does **not** establish that every second of improvement is caused by `clone()`, or that upgrading the streamer will make OMP tuning unnecessary. The no-clone branch and call order are verified; the exact CPU cost breakdown and post-upgrade performance still require measurements.

Investigation date: **December 6, 2026**. Scope: `racer-model-0`, Qwen3-Coder-30B-A3B-Instruct, warm same-node Racer raw-NVMe-backed cache. This is about **weight-loading throughput**, not inference tokens/s.

## 1. What the referenced fix actually changes

The [comment on KAITO PR #2612](https://github.com/kaito-project/kaito/pull/2612#issuecomment-7391346364) references [vLLM PR #63174: Skip redundant weight tensor clones for loaders that yield owned tensors](https://github.com/vllm-project/vllm/pull/63174).

That PR is an ownership/copy optimization, **not** a blanket instruction to use one CPU thread while loading. It documents:

- No per-tensor copy for the RunAI iterator when a compatible streamer supplies caller-owned tensors; the supported dependency floor is **`runai-model-streamer>=0.17.1`**.
- An intentional clone fallback for older streamers, which may reuse their read buffers.
- Capability detection using the **`owned` parameter**, rather than a version-string comparison.
- A separate optimization for pooling-model adapter probes, which is not the primary causal-LM loading path discussed here.

The fix merged as [`50f622bdcf17071cf2e715c47e4a0bf13cf6cf2e`](https://github.com/vllm-project/vllm/commit/50f622bdcf17071cf2e715c47e4a0bf13cf6cf2e). Git ancestry confirms it is included in v0.34.0, whose release source resolves to [`62d4bc3c7e33b1b6c906e233e6af2d3506c482ca`](https://github.com/vllm-project/vllm/tree/62d4bc3c7e33b1b6c906e233e6af2d3506c482ca).

## 2. The current environment still takes the clone fallback

Live read-only inspection found:

| Item | Observed value |
|---|---|
| vLLM | `0.34.0` |
| PyTorch | `2.14.0+cu130` |
| RunAI Model Streamer | `0.16.0` |
| `stream_files()` exposes `owned` | **No** |
| vLLM capability check result | **False** |
| Iterator branch selected by that check | **`tensor.clone()`** |

The actual installed method signature, with annotations omitted for readability, is:

```python
stream_files(
    self,
    paths,
    s3_credentials=None,
    device="cpu",
    is_distributed=False,
)
```

The [v0.34.0 iterator](https://github.com/vllm-project/vllm/blob/62d4bc3c7e33b1b6c906e233e6af2d3506c482ca/vllm/model_executor/model_loader/weight_utils.py#L1313-L1336) contains:

```python
owned = "owned" in inspect.signature(streamer.stream_files).parameters
streamer.stream_files(
    hf_weights_files,
    device=device,
    is_distributed=is_distributed,
    **({"owned": True} if owned else {}),
)

# Other iterator setup omitted.
for name, tensor in tensor_iter:
    yield name, tensor if owned else tensor.clone()
```

**Eleven installed vLLM source files were compared byte-for-byte with the release source using SHA256**, including the iterator, RunAI loader, GPU worker/model runner, and thread-control code. They matched. Thus this is not merely a package reporting version 0.34.0 while retaining an old implementation.

The observed path is:

```text
vLLM contains the ownership fix
  → installed RunAI streamer lacks the owned API
  → owned=False
  → correctness-preserving tensor.clone() fallback remains
```

**Do not simply remove the fallback on an old streamer.** It protects against buffer reuse corrupting weights.

## 3. Why a vLLM upgrade alone does not guarantee this dependency upgrade

The installed vLLM distribution declares:

```text
runai-model-streamer[azure,gcs,s3]>=0.17.1; extra == "runai"
```

This is attached to the optional **`runai` extra**. Installing or upgrading core `vllm` alone is not sufficient evidence that this extra was requested or that a separately pinned streamer was upgraded.

A subsequent source inspection found a concrete issue in the requested KAITO upgrade branch. At [commit `948003e6e6cfe9bdc5e77e7e9c724c231b12958b`](https://github.com/andyzhangx/kaito/blob/948003e6e6cfe9bdc5e77e7e9c724c231b12958b/presets/workspace/dependencies/requirements.txt), the requirements simultaneously specify:

```text
vllm==0.34.0
runai-model-streamer==0.16.0
runai-model-streamer-azure==0.16.0
```

**The upgrade branch itself therefore retains the old streamer and Azure plugin pins.** This supports fixing those requirements rather than treating the vLLM version bump as sufficient. It does not reconstruct every historical command used to build the already-deployed custom image.

This document records that branch before the dependency fix. No post-fix image-build or model-loading result is claimed here.

## 4. Why automatic Torch thread reduction is too late for weight loading

In the installed [GPU worker](https://github.com/vllm-project/vllm/blob/62d4bc3c7e33b1b6c906e233e6af2d3506c482ca/vllm/v1/worker/gpu_worker.py#L595-L626), the order is:

```python
self.model_runner.load_model(...)
# Other post-load setup omitted.
set_torch_threads_for_runtime()
```

The source explicitly preserves parallel weight loading before choosing serving's thread count. [`set_torch_threads_for_runtime()`](https://github.com/vllm-project/vllm/blob/62d4bc3c7e33b1b6c906e233e6af2d3506c482ca/vllm/utils/torch_utils.py#L275-L306) sets intra-op threads to one for steady-state serving and respects an externally supplied OMP setting.

The prior OMP-unset run demonstrates the same order in the actual logs:

```text
2026-12-06T03:57:48.778352733Z (EngineCore pid=203) INFO 12-06 03:57:48 [model_runner.py:441] Model loading took 56.93 GiB memory and 42.153112 seconds
2026-12-06T03:57:48.812474742Z (EngineCore pid=203) INFO 12-06 03:57:48 [torch_utils.py:301] Reducing Torch threads from 24 to 1 for serving. Set OMP_NUM_THREADS in the external environment to override.
```

By then, loading has finished. In contrast, external `OMP_NUM_THREADS=1` is present from process startup and applies during loading itself.

The remaining CPU clone/copy and loading operations can be sensitive to thread scheduling, synchronization and contention. Reducing intra-op parallelism can therefore improve this workload. However, **no per-operation CPU profile was collected**, so the observations do not quantify the time attributable to clone versus other CPU work, or prove that thread overhead accounts for the entire difference.

OMP=1 changes threading; it neither enables the `owned` API nor eliminates the fallback clone.

## 5. Why CPU work changes the reported streaming throughput

The installed RunAI `FileStreamer` starts its timer in `__enter__` and calculates elapsed time and throughput in `__exit__`:

```python
elapsed_time = timer() - self.start_time
throughput = self.total_size / elapsed_time
```

That scope spans iteration and consumption of the tensors. The generator pauses while the consumer handles each yield, so cloning and synchronous downstream processing can lengthen the measured interval. It is not a timer around only physical disk reads.

Therefore, even with the same warm local Racer cache source:

```text
Slower CPU-side tensor processing
  → slower iterator consumption
  → longer reported "Overall time to stream"
  → lower effective GiB/s
```

The measurement is **effective complete-file bytes divided by streamer lifetime**, not physical NVMe bandwidth, NIC speed, or inference tokens/s.

## 6. Observed results

The following runs use the same immutable container images, provider library and installed package versions, including **RunAI 0.16.0**. All effective rates use **61,066,575,656 bytes** across 16 complete safetensors files.

| External OMP | Provider concurrency | CPU streaming | Effective GiB/s |
|---|---:|---:|---:|
| Unset | 16 | 39.79 s | 1.429321 |
| Unset | 64 | 35.67 s | 1.594412 |
| **1** | 64 | **20.11 s** | **2.828080** |
| **1** | 16 | **19.47 s** | **2.921042** |

See [the detailed test report through section 26](https://github.com/andyzhangx/demo/blob/f31ebf62f10bb39313163b7a6522792b1b4623d7/llm/distributed-cache/racer-test-result.md) for the exact logs, parameter differences and source-attribution evidence.

For the concurrency64 pair, adding external OMP=1 was the only substantive normalized Pod-spec change. Streaming decreased **43.62%**, and effective throughput increased **77.37%**. With OMP=1, changing provider concurrency64→16 produced only a **0.64-second** difference; that single pair does not establish that 16 is better.

Identity-continuous Racer counters support warm local raw-NVMe-backed cache for these observations, without new peer hits or origin fills in the relevant windows. Those windows were broader than the individual loads, not per-request source tracing. The tests were not repeated/interleaved controlled experiments, and background contention was not fully controlled.

## 7. Recommended fix and validation

1. **Retain the current OMP=1 workaround** for this observed workload until post-upgrade measurements justify changing it.
2. Update the image requirements to a **pinned, compatible streamer release meeting the supported >=0.17.1 floor**, with matching Azure dependencies and Racer provider integration checked. Inspect later installation steps for possible downgrades.
3. Add a build-time capability check that the actual `SafetensorsStreamer.stream_files` exposes **`owned`**. A version label alone is not enough.
4. Verify the updated image takes vLLM's no-clone branch without removing the safe old-version fallback.
5. Compare old/new streamer × OMP-unset/OMP1 with fixed node, model, provider concurrency and warm-cache state. Repeat and interleave runs; collect adjacent cache counters and CPU profiling.

| Test configuration | OMP unset | OMP=1 |
|---|---|---|
| Current streamer0.16.0 | Observed slower path | Observed workaround |
| Compatible streamer with owned support | Measure the fix without the workaround | Measure any remaining OMP benefit |

Upgrading the streamer should enable this particular ownership optimization, but model-specific loading may still copy or perform other CPU-threading-sensitive operations. **It does not guarantee that OMP=1 becomes irrelevant.**

## Evidence boundaries

- **Verified:** upstream fix is present; actual installed streamer lacks `owned`; clone fallback is selected by its capability check; automatic serving-thread reduction follows model loading; the upgrade branch retains0.16.0 pins.
- **Supported but not fully profiled:** CPU threading overhead in the old loading path is consistent with the observed OMP benefit.
- **Not yet demonstrated:** loading performance after the dependency upgrade, the precise cost of each CPU operation, or whether OMP tuning can safely be removed.

The investigation used read-only source/runtime inspection, metadata and existing logs. It did not restart workloads, modify the cluster, download model payload, initiate a benchmark or change runtime dependencies. Raw kubeconfig, credentials, private endpoints and private evidence files are intentionally excluded from this public document.
