# KAITO / vLLM 的 CUDA Graph：`FULL_DECODE_ONLY` 是什么意思？

> 核对日期：2026-12-08。本文解释 [KAITO PR #2636](https://github.com/kaito-project/kaito/pull/2636) 的模型策略变更，并以 **vLLM v0.32.0** 的定义为准。核对时 PR 尚未合并，head 为 [`9e01be96c256ace5beb8fdd4eee4fbedd00d78cc`](https://github.com/kaito-project/kaito/commit/9e01be96c256ace5beb8fdd4eee4fbedd00d78cc)。性能数字来自 PR 作者记录，本文没有重新执行 benchmark。

## 1. 一句话解释这行改动

```go
// 修改前
{modelName: "deepseek-v4-flash-0731"}: "NONE",

// 修改后
{modelName: "deepseek-v4-flash-0731"}: "FULL_DECODE_ONLY",
```

含义是：**KAITO 为 `deepseek-v4-flash-0731` 选择的 vLLM CUDA Graph 策略，从“完全禁用”改为“仅对纯 decode batch 使用完整 CUDA Graph”。**

这里的 `FULL` 指一次符合条件的模型执行使用完整的图捕获/重放，不是一次性生成完整回答；`DECODE_ONLY` 限定它只适用于 decode batch，而不是所有推理阶段。

这是 **生成 token 阶段的执行优化**，不是模型权重下载、反序列化或 CPU-to-GPU 权重加载优化。

## 2. Prefill 与 decode 分别是什么？

大语言模型生成通常可以分成两类工作：

- **Prefill**：处理输入 prompt，计算并建立对应的 KV cache。
- **Decode**：利用已有 KV cache，逐步生成后续 token。在普通自回归场景中，一个活跃请求通常在一轮 decode 中推进一个 token；不要把这一简化描述当作对 speculative decoding 等所有执行模式的限制。

vLLM 的调度 batch 可能只有 decode 请求，也可能包含 prefill 工作和 decode 工作。因此，模式判断针对的是实际执行的 **batch 类型**，而不是“整个服务正在做生成”这一宽泛概念。

对于 `FULL_DECODE_ONLY`：

| Batch 类型 | CUDA Graph 行为 |
|---|---|
| 符合捕获/调度条件的纯 decode batch | 使用完整 CUDA Graph |
| Prefill 或混合 prefill/decode batch | 不使用 CUDA Graph |

## 3. CUDA Graph 为什么可能更快？

普通执行路径中，每轮计算都需要由 CPU 发起多个 GPU kernel 调用及相应调度：

```text
每轮 decode：
CPU 调度 → kernel 1
CPU 调度 → kernel 2
CPU 调度 → kernel 3
……
下一轮再重复相应调度
```

CUDA Graph 会提前捕获兼容的 GPU 工作序列及依赖关系，后续用 graph replay 重放：

```text
捕获阶段：执行并记录兼容的 GPU 工作序列

后续符合条件的 decode：
更新输入 → CPU 发起 graph replay → GPU 执行已捕获的计算流程
```

主要收益是减少重复的 **CPU 调度和 kernel launch 开销**。当这些开销在每轮 decode 中占比较高时，收益可能明显；如果主要瓶颈是 GPU 计算、显存带宽或其他资源，收益可能不同。

需要避免几个误解：

- 图重放仍会执行计算，不是跳过模型计算。
- 它不缓存并复用上一请求的回答，也不提前知道后续 token。
- 捕获需要满足 shape、buffer、算子/backend 等约束，不是任意动态输入都能无条件重放同一张图。
- `FULL` 不代表“整个回答从第一个 token 到最后一个 token 全部捕获”。

## 4. 与其他 CUDA Graph 模式的区别

以下采用 vLLM v0.32.0 配置文档的语义：

| 模式 | Decode | Prefill / mixed batch |
|---|---|---|
| `NONE` | 不使用 CUDA Graph | 不使用 CUDA Graph |
| `FULL_DECODE_ONLY` | 完整 CUDA Graph | 不使用 CUDA Graph |
| `FULL_AND_PIECEWISE` | 完整 CUDA Graph | 分段 CUDA Graph |
| `FULL` | 尝试完整 CUDA Graph | 尝试完整 CUDA Graph；受模型/backend 支持限制 |

`PIECEWISE` 的思路是在兼容的分段上使用 CUDA Graph，将某些不兼容的算子留在图外；它不是把模型权重拆分下载。

### CUDA Graph 不等于 `torch.compile`

两者解决的问题不同：

- **`torch.compile`**：编译、优化执行代码，例如图级优化、算子融合等。
- **CUDA Graph**：捕获并重放 GPU 执行工作，降低重复 launch/调度开销。

vLLM 文档说明两者总体上是相互独立的机制，但某些 piecewise 路径有特定编译配置要求。完整 CUDA Graph 可以与编译一起使用，也可以在不编译的情况下使用。

因此，**“prefill 不使用 CUDA Graph”不等于“prefill 不使用任何编译优化”**；也不应把 `NONE` 简单解释为“关闭了 `torch.compile`”。

## 5. 为什么 DeepSeek 之前设为 `NONE`？

根据 PR #2636 的说明：

1. 早期基于 **vLLM 0.30.0** 的尝试中，`FULL_AND_PIECEWISE` 在该模型的 graph capture 阶段失败。
2. KAITO 因而将该模型的模式固定为 `NONE`。
3. 在 **vLLM 0.32.0** 上，PR 验证了 `FULL_DECODE_ONLY` 能够成功捕获。

因此，这个变更的意图是：**恢复 decode 的完整图重放加速，同时不启用 prefill/mixed batch 的 piecewise 路径。**

这不证明所有 GPU/backend 都兼容，也不证明历史上的 `FULL_AND_PIECEWISE` 问题已全面修复。它是针对所测模型、运行时和硬件组合的验证。

## 6. 这行代码影响哪些 GPU？

表项只指定模型名：

```go
{modelName: "deepseek-v4-flash-0731"}: "FULL_DECODE_ONLY",
```

没有指定 `gpuModel`。KAITO 的 `ResolveCUDAGraphMode` 查找逻辑是：

```text
先匹配：模型名 + 标准化后的 GPU 型号
再回退：模型名 + 空 GPU 型号（该模型的通用表项）
```

所以，**在没有更具体的模型/GPU 覆盖项时，这条配置会应用到该模型的所有 GPU 类型，而不仅是 H100。** 这里讨论的是这个策略解析函数的匹配范围，不是在断言所有其他配置来源的优先级。

但 PR 中实际验证的是 **2× H100 NVL 94 GiB**。PR 明确说明尚未测量其他 GPU 上的 decode graphs，因此“代码覆盖范围比已验证硬件范围更广”是 review 时需要关注的风险。

## 7. PR 报告的性能收益如何理解？

测试条件由 PR 作者提供：

- Azure VM：`Standard_NC80adis_H100_v5`。
- GPU：**2× H100 NVL 94 GiB**，tensor parallel size 为 **2**。
- vLLM：**0.32.0**。
- 合成请求：**1,024 input tokens / 1,024 output tokens**。
- 指标：steady-state generation tokens/s。

PR 同时修改了两项策略：

| 配置 | Before | After |
|---|---|---|
| CUDA Graph | `NONE` | `FULL_DECODE_ONLY` |
| 该模型在 H100 上的 `gpu-memory-utilization` | `0.92` | `0.95` |
| 每 GPU 的 KV cache | 7.59 GiB | 10.45 GiB |
| 并发 256 的 generation throughput | 1,715 tokens/s | 3,325 tokens/s |

吞吐比率：

```text
3325 / 1715 ≈ 1.94×
```

**不能把这 1.94× 全部归因于 CUDA Graph。** `gpu-memory-utilization` 和 KV cache 容量也变了；after run 还设置了 `max-num-seqs=512`，而 PR 说明 H100 默认值为 1024，实测并发都未超过两者。这里不是仅改变 CUDA Graph 的严格单变量 A/B。

其他需要保留的限制：

- 每个并发级别只有一次运行，没有重复试验误差范围。
- before/after 的部分延迟列分别标为 TPOT 和 ITL，不应未经统一定义就将二者作为严格等价指标计算延迟加速倍数。
- 并发 320 时出现了 1 次 preemption 和 1 个 failed request；并发 384 时出现了 28 次 preemption。“没有 OOM”不等于所有负载下都没有失败或资源压力。
- 尚未验证其他 GPU、80 GiB H100 上的 0.95 配置，以及负载下实际剩余显存。

若要隔离 CUDA Graph 的净收益，应固定模型、GPU、运行时、请求分布、并发、`max-num-seqs`、显存策略等条件，仅切换 graph mode，并重复测量，同时记录 KV cache 容量、显存、preemption 和错误数。

## 8. 代价：启动时间、显存与 capture sizes

CUDA Graph 不是没有成本：

1. **启动/预热成本**：需要执行 graph capture；这属于引擎初始化相关工作，不是从 Blob/NVMe 下载模型权重。
2. **额外显存**：PR 的默认配置为每 GPU 捕获 **51 个 sizes，最大到 512**，graph 相关显存约 **1.80 GiB/GPU**。这是该次测试观察值，不是所有模型的固定开销。
3. **Batch size 匹配**：某些 batch 会填充到可用的 capture size；支持哪些形状以及不满足条件时走什么路径取决于 vLLM/backend。
4. **兼容性**：模型算子、attention backend、GPU 与 vLLM 版本都可能影响 capture 成功与否。

PR 也测试了较稀疏的 capture sizes（16 或 18 个，约 0.8 GiB/GPU），但未采用：并发 200 因 padding 等因素约慢 12%，并发 256 相当，并发 320 快约 4–5%。这说明 **capture sizes 更少、显存占用更低，不一定意味着延迟或吞吐更好**。

## 9. 与 Racer / DACS 模型加载优化有什么关系？

它们解决不同阶段的问题：

```text
模型文件：Blob / peer / 本地 NVMe
  ↓ Racer / DACS 等权重读取与缓存路径
CPU streaming / 权重加载到 GPU
  ↓
引擎初始化、编译和 CUDA Graph capture
  ↓
在线推理：prefill / decode，符合条件时 graph replay
```

实际启动实现可能有嵌套或交错阶段，上图用于区分职责，不能据此把所有日志计时直接相加。

- Racer/DACS 的 CPU streaming GiB/s 衡量的是模型权重加载路径。
- CUDA Graph 的收益通常体现在推理 throughput、ITL/TPOT 和 CPU launch 开销等指标上。
- 开启 CUDA Graph 可能增加初始化时间，却提高后续推理性能；这不矛盾。
- 不能用模型从 NVMe 加载的 19 秒或 Blob 加载的 40 秒，直接判断 CUDA Graph 是否有效。

## 10. 小结

> `FULL_DECODE_ONLY` = **纯 decode batch 使用完整 CUDA Graph，prefill 和混合 batch 不使用 CUDA Graph**。它减少重复 GPU launch/调度开销，但仍执行真实计算。KAITO 此次将 DeepSeek 的策略由 `NONE` 改为该模式，实测有收益，不过测试同时改变了显存策略，且硬件验证范围小于策略覆盖范围。

## 参考资料

- [KAITO PR #2636：变更理由、测试结果与限制](https://github.com/kaito-project/kaito/pull/2636)
- [KAITO hfgen 策略和 ResolveCUDAGraphMode，固定 PR head](https://github.com/kaito-project/kaito/blob/9e01be96c256ace5beb8fdd4eee4fbedd00d78cc/pkg/catalog/hfgen/generator.go)
- [vLLM v0.32.0 compilation.py：CUDA Graph 模式定义](https://github.com/vllm-project/vllm/blob/v0.32.0/vllm/config/compilation.py)
- [Racer 模型加载测试报告](./distributed-cache/racer-test-result.md)
