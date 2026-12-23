# llm-d P/D 配置解读：8P × TP1 + 2D × TP4

本文补充 [开源 P/D 与自动扩缩容对比文档第 15.1 节](./oss-autoscaling-comparison.md#151-三组有明确硬件与配置说明的官方测试)，解释 llm-d `gpt-oss-120b` 测试中的实例数量、张量并行度、GPU 分配和实际配置方式。

核对日期：2026-12-23。

> **一句话：16 张 GPU 平均分给 Prefill 和 Decode；Prefill 使用 8 个单卡实例分担输入计算，Decode 使用 2 个四卡实例协同生成输出。`replicas` 控制实例数量，`--tensor-parallel-size` 控制实例内部并行度，GPU resources 和调度策略负责实际资源及节点布局。**
>
> 原博客公开了测试规模与结果，但没有给出 TP1/TP2/TP4/TP8 的完整对照。下文将“原始测试事实”“采用这种布局的技术考虑”和“当前部署配置示例”分开描述，不能据此断言 TP4 是全局最优。

## 1. 原始测试的模型、硬件与负载

来源：[Topology as an End-to-End Contract](https://llm-d.ai/blog/topology-as-an-end-to-end-contract)。

| 项目 | 原博客披露的配置 |
| --- | --- |
| 模型 | `openai/gpt-oss-120b` |
| 节点 | 2 台 GKE A3 Ultra，机型 `a3-ultragpu-8g` |
| GPU | 每节点 8 张 H200，共 16 张 |
| Prefill | 8 个实例，每实例 TP=1、1 张 GPU |
| Decode | 2 个实例，每实例 TP=4、4 张 GPU |
| 节点布局 | 阶梯对比测试中，每节点 4 个 Prefill 实例和 1 个 Decode 实例 |
| 推理镜像 | `vllm/vllm-openai:v0.23.0` |
| 测试负载 | 45 QPS，持续 120 秒，共 5,400 个请求；固定输入 5,000 tokens、输出 250 tokens，随后 drain，客户端超时 300 秒 |
| 复现限制 | 原博客说明公共 guide 可复现其余部分，但不包含 prototype topology scorer |

这组测试主要研究 P/D 内部的传输与拓扑优化，**不是 TP4 相对于 TP1 的独立性能对照，也不是 P/D 相对于 aggregated serving 的直接对照**。

## 2. `8P × TP1 + 2D × TP4` 是什么意思？

- **P / Prefill 实例**：处理输入 prompt，生成供后续 Decode 使用的 KV cache。
- **D / Decode 实例**：接收 KV cache，逐步生成后续输出 token。
- **TP / Tensor Parallelism**：张量并行度，一个模型实例由多少张 GPU 协同执行。

| 角色 | 集群内实例数 | 每实例 TP | 每实例 GPU 数 | GPU 总数 |
| --- | ---: | ---: | ---: | ---: |
| Prefill | 8 | 1 | 1 | 8 |
| Decode | 2 | 4 | 4 | 8 |
| 合计 | 10 个模型实例 | — | — | 16 |

因此：

```text
GPU 总数 = Prefill 实例数 × 每实例 GPU 数
         + Decode 实例数 × 每实例 GPU 数
         = 8 × 1 + 2 × 4
         = 16
```

对于本文的单节点 TP 部署，每实例 GPU 数等于 TP；这不是适用于所有 PP/DP/EP 混合并行配置的通用公式。

### 2.1 每节点 4P + 1D 的布局

```text
Node A：8 × H200
├── P0：GPU 0，TP=1
├── P1：GPU 1，TP=1
├── P2：GPU 2，TP=1
├── P3：GPU 3，TP=1
└── D0：GPU 4、5、6、7，TP=4

Node B：8 × H200
├── P4：GPU 0，TP=1
├── P5：GPU 1，TP=1
├── P6：GPU 2，TP=1
├── P7：GPU 3，TP=1
└── D1：GPU 4、5、6、7，TP=4
```

GPU 编号只是示意，实际由设备分配决定。

**一个 TP4 的 D worker 是一个模型服务实例，内部有 4 个 GPU rank 协同计算，不是 4 个独立 Decode 副本。** 原博客这里的 worker 指服务实例，不能与推理引擎内部的 TP worker 进程混为一谈。在下文的单主机 Kubernetes 配置中，一个这样的模型实例对应一个 Pod。

### 2.2 一条请求如何执行？

```text
请求到达 llm-d Router
  → 选中某个 P 实例和某个 D 实例
  → P 实例计算 prompt 的 KV cache
  → 通过 KV connector 将缓存交给 D 实例
  → D 实例的 4 张 GPU 协同生成后续 token
```

这里描述的是计算与数据依赖，不是完整 HTTP 调用顺序；实际请求由 Router、Decode routing sidecar 和推理引擎共同编排。

需要避免三个误解：

1. 一条请求不是同时发给 4 个独立 P 实例计算。
2. D 的 4 张 GPU 不是各自独立生成一个输出 token，而是协同执行同一实例的推理。
3. “每节点有 4P + 1D”不表示本节点的 P 永远只服务本节点的 D；请求的 P/D 配对还取决于路由策略。

## 3. 为什么 Prefill 用 TP1，而 Decode 用 TP4？

**Decode 并不必须使用 TP4。P/D 分离的意义之一，就是允许两个阶段分别选择并行度和副本数。**

### 3.1 Prefill：更偏计算密集，多个独立实例分担 prompt

Prefill 一次处理较多输入 token，通常能形成较大的矩阵运算。对于这组模型格式和 H200 配置，原始测试已经证明模型能够以 TP1 运行。

使用多个单卡 P 实例的技术考虑包括：

- 不同实例并行处理不同请求，提高请求级并发能力。
- 单实例不需要跨 GPU 的 TP 集合通信。
- Prefill 与 Decode 的资源数量可以独立调整。

因此 `8 × TP1` 表示 **8 个独立 Prefill 副本**，不是把同一条 prompt 拆给 8 张卡。

这不是“所有模型的 Prefill 都应使用 TP1”：模型精度、显存需求、输入长度、batch 大小以及 kernel 效率都会改变最合适的配置。

### 3.2 Decode：显存带宽、KV 容量与逐 token 延迟的权衡

Decode 是逐 token 推进的。在很多负载下，每一步都需要读取模型权重和已有 KV cache，较容易受显存带宽限制；并发和上下文增长也会增加 KV cache 容量压力。

使用 TP4 的潜在收益包括：

1. **分摊可分片的权重与计算**：一个 Decode 实例共同使用多张 GPU 的显存带宽和计算资源。
2. **增加可用的 KV 容量**：可能容纳更多并发请求或更长上下文，但实际收益取决于 attention/KV 分片与复制方式，不保证严格按 GPU 数线性增长。
3. **改善逐 token 延迟**：在节点内高速互联与合适的 workload 下，可能降低 TPOT/ITL。

代价也很明确：

- TP rank 之间需要额外的通信与同步。
- 一个实例占用更多 GPU，独立副本数减少。
- 多卡通信开销可能抵消收益；吞吐和延迟不一定同时改善。

> **TP4 不保证比 TP1 快 4 倍，也不保证比 4 个 TP1 副本的总吞吐更高。**

若要证明自己的部署该使用 TP4，需要在相同 GPU 预算下，对照不同 TP 和副本组合，测量满足 TTFT/TPOT SLO 的吞吐，而不是只比较单实例峰值 token/s。

### 3.3 为什么 `gpt-oss-120b` 可以出现 TP1？

`gpt-oss-120b` 是 MoE 模型，模型权重格式、总参数和每 token 激活参数是不同概念。不能把它直接按“120B dense BF16”模型估算显存。

也不能反过来认为“只激活部分专家，因此只需要常驻激活参数的权重”。应以实际 checkpoint、量化格式、引擎实现、运行时开销及 KV cache 配额核算显存。本文引用的测试事实是：其所用格式与 H200 环境能够以 TP1 运行。

## 4. 具体怎么配置？分三层理解

### 4.1 第一层：vLLM 的张量并行度与 KV connector

控制 TP 的核心参数是：

```bash
# 每个 Prefill 实例：TP 参数示意，不是完整 P/D 启动命令
vllm serve openai/gpt-oss-120b \
  --tensor-parallel-size=1

# 每个 Decode 实例：TP 参数示意，不是完整 P/D 启动命令
vllm serve openai/gpt-oss-120b \
  --tensor-parallel-size=4
```

**只设置 TP 不会自动实现 P/D 分离**，还需要 KV connector、请求路由和相应的网络环境。

下面摘录核对时 llm-d 官方 GPU/vLLM 配置的关键字段。为避免 `main` 后续变化，源文件固定到提交 [`2a8f75d38623e370922a0008e56b067d906c291a`](https://github.com/llm-d/llm-d/blob/2a8f75d38623e370922a0008e56b067d906c291a/guides/pd-disaggregation/modelserver/gpu/vllm/base/disaggregatedset.yaml)。

**Prefill 容器片段：**

```yaml
command: ["vllm", "serve"]
args:
  - "openai/gpt-oss-120b"
  - "--tensor-parallel-size=1"
  - "--block-size=128"
  - "--kv-transfer-config"
  - '{"kv_connector":"NixlConnector","kv_role":"kv_producer","kv_buffer_device":"cuda","kv_connector_extra_config":{"backends":["UCX"]}}'
resources:
  requests:
    nvidia.com/gpu: "1"
  limits:
    nvidia.com/gpu: "1"
```

**Decode 容器片段：**

```yaml
command: ["vllm", "serve"]
args:
  - "openai/gpt-oss-120b"
  - "--tensor-parallel-size=4"
  - "--block-size=128"
  - "--kv-transfer-config"
  - '{"kv_connector":"NixlConnector","kv_role":"kv_consumer","kv_buffer_device":"cuda","kv_connector_extra_config":{"backends":["UCX"]}}'
  - "--port=8200"
resources:
  requests:
    nvidia.com/gpu: "4"
  limits:
    nvidia.com/gpu: "4"
```

两个设置必须同时正确：

| 设置 | 负责什么 |
| --- | --- |
| `--tensor-parallel-size=4` | 告诉 vLLM 如何组织实例内部的张量并行 |
| `nvidia.com/gpu: "4"` | 告诉 Kubernetes 为该容器分配 4 张 GPU |

**只申请 4 张 GPU，不等于 vLLM 会自动使用 TP4；只设置 TP4，也不会让 Kubernetes 自动分配 4 张 GPU。**

NIXL 支持这种 P TP1 → D TP4 的异构 TP KV 传输。P/D 两端必须有兼容的模型与缓存布局，不能假设任意 connector、模型和版本都支持异构 TP。

其他需要注意的字段与组件：

- `--block-size=128` 是此示例的 KV block 配置，不是 TP 大小。
- Decode 使用 `8200` 是为了与该 Pod 中监听 `8000` 的 routing sidecar 配合，不是 TP4 的要求。
- 完整配置还包括镜像版本、环境变量、共享内存、健康探针、routing sidecar、InferencePool/Router 及网络资源等。
- 配置了 UCX 不等于一定走 RDMA；需要正确的设备暴露、网络设置以及运行时传输验证。

以上只是关键字段摘录，**不能单独作为可直接部署的完整 manifest**。当前 guide 的配置也不能未经版本检查就套用到博客历史测试镜像。

### 4.2 第二层：Prefill 和 Decode 的副本数

核对时的官方 guide 默认是 **1P（TP1）+ 1D（TP4），总计 5 张 GPU**，不是博客测试的 8P + 2D。

当前 `DisaggregatedSet` API 可以按下面的结构表达 8P + 2D：

```yaml
# 结构示意：省略 apiVersion、metadata、Pod template 等必需配置
spec:
  slices: 1
  roles:
    - name: prefill
      spec:
        replicas: 8  # 每个 slice 的 Prefill 实例数
        # 单主机 group size=1；Pod：TP=1，申请 1 GPU
    - name: decode
      spec:
        replicas: 2  # 每个 slice 的 Decode 实例数
        # 单主机 group size=1；Pod：TP=4，申请 4 GPU
```

这里保持 `slices: 1`，因此总实例数为 8P + 2D。若增加 slices，整个角色拓扑也会相应复制；不要把 `slices` 和角色的 `replicas` 当成同一个扩缩容维度。

**这是使用核对时 API 表达测试规模的示意，不是声称找到了历史 benchmark 的原始 `DisaggregatedSet` YAML。**

### 4.3 第三层：每个节点的 GPU 与 Pod 布局

副本数和 TP 参数不会自动保证每节点恰好 4P + 1D。还需要按集群情况配置节点选择、亲和性、拓扑分布策略或相应的分组调度机制。

目标是：

```text
每节点：4 × Prefill Pod × 1 GPU
      + 1 × Decode Pod × 4 GPU
      = 8 GPU
```

在这里的单主机配置中，一个 D Pod 请求 4 张 GPU，因此这 4 张 GPU 位于同一 Kubernetes 节点。要进一步保证 GPU/NIC 拓扑、RDMA 设备对应关系以及请求尽量选择有利的 P/D 配对，还需要额外的设备分配和路由策略。

**模型实例落在哪个节点、GPU rank 使用哪张卡、请求选择哪个 P/D 实例，是三个相关但不同的问题。**

## 5. 常见误解与配置检查清单

| 说法 | 正确理解 |
| --- | --- |
| 8P + 2D 就是 10 张 GPU | 此处为 `8×1 + 2×4 = 16` 张 GPU |
| 一个 TP4 D worker 是 4 个副本 | 它是一个实例、4 个 GPU rank；不是 4 个独立副本 |
| TP4 就一定有 4 倍性能 | 受通信、模型、batch 和内存访问影响，需要实测 |
| Decode 必须 TP4 | 这是该测试选择，不是 P/D 的要求 |
| 申请 4 张 GPU 就会自动 TP4 | GPU resources 与 vLLM TP 参数都必须配置 |
| 设置 TP1/TP4 就能完成 P/D | 还需要 KV connector、Router、sidecar 和兼容的运行环境 |
| 每节点 4P + 1D 就一定只做本地 KV 传输 | 路由选择仍可能产生跨节点配对 |
| 当前 guide 默认就是 16 GPU 测试布局 | 默认是 1P + 1D、5 GPU；测试用了 8P + 2D、16 GPU |

实际部署或对照测试时，至少核对：

- [ ] 模型 checkpoint、量化格式与推理引擎版本明确。
- [ ] TP 参数与每 Pod GPU 请求数量匹配。
- [ ] Prefill/Decode 副本数及 slice 数量正确，总 GPU 预算一致。
- [ ] 所用 KV connector 支持目标模型和异构 TP。
- [ ] Pod 实际分布、GPU 分配和网络设备拓扑符合预期。
- [ ] 运行日志或指标证明 KV 使用预期传输方式，没有静默回退。
- [ ] 在同一输入/输出长度分布、并发与 SLO 下比较不同 TP/副本组合。
- [ ] 同时观察 TTFT、TPOT/ITL、吞吐、排队、KV 占用和错误率。

## 6. 参考资料

1. [原始测试博客：Topology as an End-to-End Contract](https://llm-d.ai/blog/topology-as-an-end-to-end-contract)。测试配置、负载、传输和拓扑优化结果来自此文。
2. [llm-d P/D guide（固定提交）](https://github.com/llm-d/llm-d/blob/2a8f75d38623e370922a0008e56b067d906c291a/guides/pd-disaggregation/README.md)。包含默认 1P TP1 + 1D TP4、部署流程与 connector 说明。
3. [GPU/vLLM DisaggregatedSet 配置（固定提交）](https://github.com/llm-d/llm-d/blob/2a8f75d38623e370922a0008e56b067d906c291a/guides/pd-disaggregation/modelserver/gpu/vllm/base/disaggregatedset.yaml)。本文 YAML 关键字段的来源。
4. [P/D 架构说明（固定提交）](https://github.com/llm-d/llm-d/blob/2a8f75d38623e370922a0008e56b067d906c291a/docs/architecture/disaggregation/pd-disaggregation.md)。请求流程、路由和 KV 传输机制。
5. [本仓库：开源 P/D 与自动扩缩容对比](./oss-autoscaling-comparison.md)。本文所补充的 benchmark 汇总。
