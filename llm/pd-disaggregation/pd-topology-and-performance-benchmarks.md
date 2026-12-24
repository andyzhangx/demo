# P/D 分离拓扑与性能测试：单节点、多节点报告及收益边界

本文补充 [开源 P/D 与自动扩缩容对比文档第 15.1 节](./oss-autoscaling-comparison.md#151-三组有明确硬件与配置说明的官方测试)，包含以下内容：

- **第 1–5 节：llm-d 双节点配置解读**。解释 `gpt-oss-120b` 测试中的实例数量、TP1/TP4 张量并行度、GPU 分配和实际配置方式。
- **第 6 节：Dynamo 单节点性能对照**。整理同为 8 GPU 的 aggregated 与 P/D 分离测试结果、方法限制及单节点评估建议。
- **第 7 节：其他单节点公开报告**。包括 AMD/vLLM MORI-IO、DistServe、UIUC/IBM 的同资源对照，并区分 semi-PD 和多节点归一化结果。
- **第 8 节：单节点 P/D 是否有正向性能提升**。按指标、对照口径和负载条件总结证据，并给出 KAITO 测试建议。
- **第 9 节：多节点公开报告**。包括 Mooncake/SGLang、llm-d、Dynamo，并区分直接对照、阶段容量、KV 微基准与拓扑优化。
- **第 10 节：单节点与多节点的综合分析**。分析隔离收益、跨节点成本、公平比较方法和 KAITO 双节点实验矩阵。
- **第 11 节：Splitwise / DistServe 论文实验**。列出 P/D 节点数、GPU 与 TP/PP 配置、性能结果，并严格区分实机、集群仿真和布局推导。
- **第 12 节：跨节点网络选型与收益门槛**。计算 KV 容量、交接延迟及请求率带宽需求，说明 RDMA 硬件、Azure 示例和同资源对照方法。
- **第 13 节：固定两个 GPU Node 的收益与限制**。对比两个完整副本和固定 1P+1D，分析流式稳定性、goodput、阶段配比、可用性及验收标准。
- **第 14 节：异构 GPU 的阶段分离**。分析 H100 Prefill + A100 Decode 的 Splitwise 案例、仿真证据边界，以及异构混部公平对照和兼容性要求。
- **第 15 节：Azure GPU SKU 组合与 IB 部署边界**。列出 ND/NC 的 H100、A100、H200 候选搭配，明确相同 H100 SKU 的两个 VMSS 池仍不能通过标准配置跨池 IB 互通，并给出单池双逻辑角色、managed DRANET 与验收建议。

各组测试来自不同项目和实验条件，不能跨表直接比较性能，也不能把其他项目的数据当作 llm-d 或 KAITO 的实测结果。

> **结论先行：单节点多 GPU P/D 有公开的正向性能证据，最明确的是指定延迟门槛下的 goodput 提升；但不保证原始吞吐、TTFT、TPOT 或能效同时改善。AMD 的 8×MI300X 同 GPU 预算案例在指定负载下，延迟达标请求由 30/100 提高到 73/100；Dynamo 和 2×A100 对照则展示了 P/D 不占优的指标或条件。不能用一个加速倍数概括所有单节点部署。多节点也有正向证据：llm-d 双节点同 16 GPU 对照在中等并发下吞吐更高，Mooncake 双 A10 对照在吞吐接近时平均 ITL 降低约 30%，但部分 TTFT 指标变差。各报告不足以直接证明多节点 P/D 比单节点 P/D 更快。**

核对日期：2026-12-23；第 11–15 节论文配置、性能、网络选型、两节点、异构 GPU 与 Azure SKU 分析补充核对于 2026-12-24。

> **llm-d 案例一句话：16 张 GPU 平均分给 Prefill 和 Decode；Prefill 使用 8 个单卡实例分担输入计算，Decode 使用 2 个四卡实例协同生成输出。`replicas` 控制实例数量，`--tensor-parallel-size` 控制实例内部并行度，GPU resources 和调度策略负责实际资源及节点布局。**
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

## 6. 单节点也能做 P/D 分离性能测试吗？

**可以。P/D 分离是计算阶段与服务实例的分离，不要求 Prefill 和 Decode 位于不同节点。** 在同一台多 GPU 机器上，可以把部分 GPU 分配给 Prefill，其余 GPU 分配给 Decode，再由 KV connector 传输缓存。本节是单节点多 GPU 测试，不是单 GPU 共享运行测试。

NVIDIA Dynamo 官方 `gpt-oss-120b` recipe 明确给出了 **单节点 8×B200** 和 **单节点 8×H200** 上 aggregated（每个实例都承担 P/D）与 disaggregated（专用 P/D 实例）的实测对照。P/D 部署通过 `podAffinity` 将 workers 放在同一节点，设计为使用节点内 NVLink NIXL 路径；实际部署仍需验证运行时传输方式。

> **证据边界：这是实际硬件测得的 synthetic-acceptance throughput proxy，不是生成有效回答的完整推理 benchmark。** 官方说明 EAGLE3 使用合成接受率，输出内容无效，仅用于相对性能比较。下面的数值必须连同此限制引用。

### 6.1 来源、模型和测试条件

来源固定到 Dynamo 提交 [`45c1e13bb79853b7c247cafb923d947e3f783da1`](https://github.com/ai-dynamo/dynamo/blob/45c1e13bb79853b7c247cafb923d947e3f783da1/recipes/gpt-oss-120b/README.md#performance-results)，原文标注测量日期为 **2026-07-09**。测试方法见同版本的 [perf/README.md](https://github.com/ai-dynamo/dynamo/blob/45c1e13bb79853b7c247cafb923d947e3f783da1/recipes/gpt-oss-120b/perf/README.md)。

| 项目 | 官方 recipe 披露的配置 |
| --- | --- |
| 模型 | `openai/gpt-oss-120b` |
| 框架 | Dynamo 1.3.0 / vLLM 0.23 |
| 精度 | MXFP4 权重、FP8 KV cache |
| GPU 预算 | 每种配置均为单节点 8 GPU；B200 和 H200 分别比较 |
| B200 混部 | 8 个 TP1 实例；不启用 CPU KV offload |
| B200 P/D | 2 个 TP1 Prefill + 6 个 TP1 Decode，全部同节点 |
| H200 混部 | 8 个 TP1 实例；启用 CPU KV offload |
| H200 P/D | 4 个 TP1 Prefill + 4 个 TP1 Decode，全部同节点；不启用 CPU KV offload |
| 路由 | KV-aware routing |
| Speculative decoding | EAGLE3-v3，draft length=3；所有 workers 使用合成接受配置，AL=2.72 |
| 工作负载 | Mooncake 格式 agentic trace 的 15% 子集；输入中位数约 64K tokens，输出中位数约 400 tokens，目标 KV 命中率 90% |
| 压测方式 | AIPerf trace replay；trace 描述 token 长度与缓存标识，不是真实语义 prompt 集 |
| 交互性目标 | 每用户输出约 50 tok/s；不是下表每一行都满足该目标 |

这里 **Decode 也是 TP1**。它进一步说明：llm-d 案例的 D TP4 是具体实验的选择，不是 P/D 分离的必要条件。

### 6.2 官方公布的单节点结果

`tok/s/GPU = 系统输出 token 吞吐量 / 8`；TTFT 是平均值，不是 P95/P99。

| 单节点硬件 | 部署方式 | 并发 | 吞吐量 tok/s/GPU | 每用户 tok/s | 平均 TTFT |
| --- | --- | ---: | ---: | ---: | ---: |
| 8×B200 | aggregated：8×TP1 | 512 | **2,896** | 58 | **4.4 s** |
| 8×B200 | P/D：2P + 6D，均 TP1 | 256 | 2,069 | **99** | 5.6 s |
| 8×H200 | aggregated：8×TP1 + CPU KV offload | 256 | **1,256** | **47.5** | **1.4 s** |
| 8×H200 | P/D：4P + 4D，均 TP1 | 256 | 1,046 | 43 | 4.4 s |

**在这些公布的测试点上，aggregated 的每 GPU 吞吐更高、平均 TTFT 更低；单节点 P/D 并未在这两项指标上胜过混部。** B200 的 P/D 行每用户输出速度更高，但并发也更低，不能只取这一列宣称整体性能更好。

原文指出 B200 P/D 在 c256 附近进入平台，继续提高并发受到 TTFT 限制；H200 4P4D 是该测试选出的可用配置。这里没有提供完整并发曲线，不能推断所有并发点的胜负，也不能推广为“单节点 P/D 一定更慢”。

### 6.3 解读结果时必须保留的限制

1. **合成接受率与无效输出**：EAGLE3 synthetic acceptance 是吞吐代理，不衡量真实推理输出质量；实际任务接受率改变后，性能也可能改变。不能把表中的 token 吞吐等同于有效回答吞吐。
2. **B200 并发不同**：aggregated 为 c512，P/D 为 c256；这是官方公布的不同运行点，不是同并发控制变量实验。
3. **H200 offload 设置不同**：aggregated 启用 CPU KV offload，P/D 因 NIXL connector 兼容性限制未启用。差异不能全部归因于 P/D 分离本身。
4. **存在被拒绝的请求**：trace 约 7% 的请求超过配置的 131,072-token 上下文上限，会被服务端拒绝。官方说明被拒绝的请求集合在各次测试中相同，但该测试不能当作零错误率运行结果。
5. **特定模型与缓存负载**：结果针对该量化 MoE 模型、长输入、短输出及高 KV 命中负载，不能直接外推到其他模型、上下文分布或缓存命中率。
6. **没有完整 SLO 对照**：表中只有平均 TTFT 和所列吞吐指标，不能据此比较满足统一 TTFT/TPOT P95/P99 SLO 的 goodput；两条 H200 结果的每用户速度都低于严格的 50 tok/s 门槛。
7. **与前述 llm-d 实验不是同一测试**：llm-d 是 16×H200 上的 P/D 内部拓扑优化；本节是 Dynamo 8 GPU 的混部与 P/D 代理性能对照，不能把两个实验串成同一组收益结论。

### 6.4 对 KAITO 单节点验证的建议

不必先准备两个 GPU 节点；只要模型能在所分配的 GPU 上运行、KV connector 支持目标配置，就可以先在单节点验证 P/D 功能和性能。建议：

- **固定资源预算**：同一台 8 GPU 节点上比较混部与不同 P:D 配比；模型支持 TP1 时，可以从 2P6D、4P4D 等组合开始，而不是默认 D 必须 TP4。
- **控制变量**：固定 checkpoint、精度、推理引擎、缓存策略和 speculative decoding；确实无法统一的设置需单独注明并做消融对照。
- **使用有效推理输出**：不要把上述 synthetic acceptance 模式当成生产基线；记录完成、拒绝、超时请求数量及有效输出 token 数。
- **扫描负载而不是只测一个点**：覆盖并发或到达率、输入/输出长度、缓存命中率等；每轮清理残留缓存或采用一致的预热策略。
- **按统一 SLO 评估**：同时记录 TTFT/TPOT 的 P50/P95/P99、端到端延迟、排队、KV 传输、错误率及吞吐，重点比较满足相同 SLO 的有效吞吐量（goodput）。
- **验证实际拓扑**：确认 P/D Pod 同节点且 GPU 分配符合预期，并通过日志或指标核实 KV 使用预期传输路径。

**结论：单节点 P/D 测试有公开先例，但“可以做”不等于“一定更快”。上述 Dynamo 数据可以作为实验设计和限制说明的参考，不能替代 KAITO 自身的端到端实测。**

## 7. 其他单节点多 GPU P/D 性能报告

以下三组报告均有明确的单节点多 GPU 证据，但比较指标和资源口径不同。所有结果均来自公开来源，**不是本文在 KAITO 上重新运行的测试**。

### 7.1 AMD + vLLM MORI-IO：单节点 8×MI300X 的 goodput 正向案例

来源：[Next-Level Inference: Why Your Single-Node vLLM Setup Needs Prefill-Decode Disaggregation](https://vllm.ai/blog/2026-04-07-moriio-kv-connector)，AMD 与 Embedded LLM 发布于 vLLM 博客，2026-04-07；文末标注测试日期为 2026-03-12。

| 项目 | 报告中的配置 |
| --- | --- |
| 硬件 | 一台服务器，8×AMD Instinct MI300X 192GB，双路 AMD EPYC 9654 |
| 模型 | `Qwen/Qwen3-235B-A22B-FP8`，MoE |
| 推理引擎 | vLLM `0.16.0rc1.dev1+gc46b0cd0a`，MORI-IO connector |
| 主要混部基线 | 2 个 TP4 实例，每个实例同时处理 P/D，round-robin 分流；启用 expert parallelism |
| 额外混部基线 | 1 个 TP8 实例，启用 expert parallelism |
| P/D 配置 | 1 个 TP4 Prefill 实例 + 1 个 TP4 Decode 实例，共 8 GPU；启用 expert parallelism |
| KV 传输 | MORI-IO Read / Write 两种模式；报告描述的是 RDMA 路径 |
| 负载 | random dataset；输入 2,000 tokens、输出 1,000 tokens；每轮 100 请求 |
| 到达率扫描 | 0.5–10 requests/s，步长 0.5 |
| 延迟达标条件 | 同时满足 TTFT < 1 s 和 ITL < 50 ms/token |

在 **8 requests/s** 这个公布的测试点上：

| 配置 | 满足两项延迟门槛的请求数 | 达标比例 |
| --- | ---: | ---: |
| 混部：1×TP8 | 26/100 | 26% |
| 混部：2×TP4 | 30/100 | 30% |
| P/D：TP4 + TP4，MORI-IO Read | 70/100 | 70% |
| P/D：TP4 + TP4，MORI-IO Write | **73/100** | **73%** |

原文将 Write 相对 2×TP4 基线的收益概括为 **约 2.5× goodput**；按表中计数计算，`73 / 30 ≈ 2.43`，达标率增加 **43 个百分点**。引用时优先保留原始计数与指标口径，**不能写成“总输出 token/s 提升 2.5×”**，也不要把这个达标请求比例比值当成重新测量得到的精确 req/s 比值。

报告解释：混部的主要失败来自 ITL 抖动，P/D 隔离了 Prefill 对 Decode 的干扰；P/D 剩余不达标请求主要受 TTFT 限制。在报告的到达率扫描中，Write 模式约到 5.5 requests/s 仍保持 100% 达标，但这也是每轮 100 请求下的观测，不是长期无违约保证。

**证据价值与限制：**

- **同 GPU 总量且有合理基线**：主要基线和 P/D 都是 8 GPU、分成两个 TP4 组；不只是拿一个较小的混部实例比较。
- **不是完全控制变量的开关实验**：附录中混部 `max-num-batched-tokens=8192`，P/D 两端为 `4096`，P/D 还显式设置 `max_num_seqs=64`。收益包括所用部署配置，不宜全部归因于隔离本身。
- **有限负载覆盖**：单个 MoE 模型、固定输入/输出长度、每轮 100 请求；未证明其他模型和长时间生产流量可复制相同倍数。
- **不是之前 Dynamo 的 synthetic-acceptance 模式**：这里是随机请求的 serving 延迟实验，但同样不能作为回答质量评测。
- **传输方式需要单独说明**：单节点不等于自动使用 NVLink/xGMI。报告采用 MORI-IO/RDMA，附录设置了 `MORI_DISABLE_AUTO_XGMI=1`。
- **并非所有延迟都更低**：P/D 会增加路由、KV 传输和第二阶段排队；不能把更稳定的 ITL 理解为 TTFT 必然更低。

### 7.2 DistServe：单节点 8×A100 的历史端到端结果

来源：[DistServe 论文 §6.2 / Figure 9](https://arxiv.org/html/2401.09670v2#S6.SS2)、[官方 Artifact Evaluation Guide](https://github.com/LLMServe/DistServe/blob/main/evaluation/docs/README-AE.md#full-evaluation) 和 [启动配置脚本](https://github.com/LLMServe/DistServe/blob/main/evaluation/2-benchmark-serving/2-start-api-server.py)。论文版本为 2024-03-19；GitHub 脚本为本次核对时的 `main`，后续可能变化。

**为什么能归类为单节点案例：**论文总体 testbed 是 4 节点 / 32 GPU，但官方复现指南明确区分：OPT-175B 需要四台机器；OPT-13B / OPT-66B 的 Figure 8/9 实验可在 **一台 8×A100-SXM-80GB 机器**上复现。不能把整个 DistServe 论文都称为单节点测试。

以 **OPT-66B FP16** 为例：

| 方案 | 并行配置 | 总 GPU 数 |
| --- | --- | ---: |
| DistServe P/D | Prefill TP4×PP1；Decode TP2×PP2 | 8 |
| 论文 vLLM 基线 | TP4 | 4 |

| 工作负载 | 参考 TTFT / TPOT SLO | 论文报告的正向结果 |
| --- | --- | --- |
| HumanEval / 代码补全 | 0.125 s / 0.2 s | 在 90% SLO 达标目标下，每 GPU 可持续请求率为 vLLM 基线的 **3.2×** |
| LongBench / 摘要 | 15 s / 0.15 s | 在 90% SLO 达标目标下，每 GPU 可持续请求率为 vLLM 基线的 **4.48×** |

同一论文另有固定请求率、逐步收紧 SLO 的实验，代码补全和摘要分别报告可承受 **1.5× / 10.2× 更严格的 SLO**。这是不同实验维度，不能与请求率提升相乘，也不能改写成平均延迟降低同样倍数。

**引用限定：**

- 上述收益是 **per-GPU goodput / 每 GPU 可持续请求率**，不是两组都使用 8 GPU 的原始总吞吐对照。
- 基线为历史版本 vLLM，不能视为相对当前 vLLM、chunked prefill 等优化后的已证实收益。
- 比较不同 serving engine，并包含并行策略和调度差异，不是单独 P/D-on/off 消融实验。
- 这里引用的是 §6.2 端到端实验；不要把 §6.4 的模拟消融结果当成同一组硬件实测。

### 7.3 UIUC / IBM Research：单节点 2×A100 的同资源反例与负载边界

来源：[Revisiting Disaggregated Large Language Model Serving for Performance and Energy Implications](https://arxiv.org/html/2601.08833v1)，重点见 §IV 方法和 §V-A 结果。

| 项目 | 论文中的配置 |
| --- | --- |
| 硬件 | 一个节点，2×A100 40GB，共用 PCIe Gen3 bridge |
| 模型与软件 | Llama-3.2-3B；vLLM + LMCache |
| 同资源混部基线 | `co-2gpus`：两张 GPU 各运行完整实例，平分请求 |
| P/D 方案 | 一张 GPU 做 Prefill，另一张做 Decode |
| KV 路径 | GPU 直接传输、CPU memory offload、disk offload |
| 负载 | RandomDataset；输入 16,384 tokens，输出 256 tokens；batch 从 2 增至 64 |
| 请求到达方式 | request rate 设为 infinite，即一批请求同时发出；不是稳态 Poisson 到达 |
| 指标 | TTFT、TPOT、Prefill/Decode throughput，以及能耗 |

**论文报告的主要结果：**

1. 在所有测试 batch 下，**两 GPU 混部基线的 median TTFT 最低**。固定两 GPU 时，混部每个实例只承担半批请求，而 P/D 的单个 Prefill GPU 承担整批输入计算；这种分工未必划算。
2. 当 batch 超过 32 时，混部出现明显 TPOT 恶化。论文将其归因于 KV cache 超过分配的 GPU 内存后发生驱逐和重计算；吞吐也在 batch 约 32 附近出现下滑。
3. 在所比较的 P/D 传输方案中，GPU 直接传输总体表现最好，但各路径并非所有指标都严格同序；论文还指出 disk-offload 的 TPOT 优于 CPU-offload 的现象仍待调查。
4. 阶段独立调频也**不保证节能**；在该实验中，P/D 的额外执行时间可能抵消其功率收益。

**应如何引用：**这是实际硬件、相同两 GPU 预算的性能与能耗对照，可说明“P/D 不保证 TTFT 更低”，以及高 KV 压力下指标会发生变化。结果主要以曲线展示，本文不估读图线来制造通用加速倍数。小模型、PCIe Gen3、批量同时到达的设置也不能直接代表 8 卡 NVSwitch 系统。

### 7.4 相关但不能混入严格单节点 P/D 对照的报告

- **semi-PD**：[论文](https://arxiv.org/html/2504.19867v1) 包含单节点 8×A100、8×H200 等实验，但核心是 **SM 级计算资源分离、共享模型权重和 KV 存储**。它不是本文主线的“P/D 各占不同 GPU 并传输 KV”架构；可以作为相关方向，不能直接把其倍数当作传统 P/D 的收益。
- **SGLang DeepSeek PD+EP**：[2025-05-05 报告](https://www.lmsys.org/blog/2025-05-05-large-scale-ep/) 的实际部署是 **12 节点 / 96×H100**。其中的 per-node 吞吐是多节点结果归一化，不是单节点独立运行的 benchmark；同时混合了 P/D、expert parallelism 等优化。

## 8. 总结：单节点 P/D 分离是否有正向性能提升？

### 8.1 简短答案：有，但必须指明指标和条件

**有公开的正向证据，不能说“P/D 只有跨节点才有价值”；也没有证据支持“单节点只要拆 P/D 就必然加速”。**

| 证据 | 是否观察到正向收益 | 可以支持的结论 | 不能支持的结论 |
| --- | --- | --- | --- |
| AMD/vLLM，8×MI300X | **有**：指定测试点达标请求 30/100 → 73/100 | 同 GPU 总量、指定负载与 SLO 下，P/D 部署可以显著改善延迟达标比例；原文报告约 2.5× goodput | 总 token/s 必然提升 2.5×；所有延迟、模型和配置都更好 |
| DistServe，OPT-66B，8×A100 可复现 | **有**：代码/摘要每 GPU 可持续请求率 3.2× / 4.48× | 历史 serving 系统在 SLO 约束下存在单节点 P/D 正向结果 | 相同总 GPU 原始吞吐对照；相对当前 vLLM 仍有相同收益 |
| UIUC/IBM，2×A100 | **指标与负载相关**：混部 TTFT 最低；大 batch 下混部 TPOT 恶化 | P/D 收益取决于资源分工、KV 内存压力及传输路径 | 单一“全面加速”或“全面变慢”的结论 |
| Dynamo，8×B200 / 8×H200 | 公布点上 **吞吐和平均 TTFT 不占优** | 单节点 P/D 可能不如混部；需要实际比较 | 所有负载都不如混部；synthetic-acceptance 数字等于生产有效吞吐 |

这里应区分四类性能指标：

- **原始吞吐**：总 requests/s 或 output tokens/s，不自动包含延迟达标约束。
- **SLO-constrained goodput**：只统计符合约定延迟/错误条件的有效服务能力；可以在原始吞吐没有同比增加时仍显著改善。
- **单请求体验**：TTFT、TPOT/ITL、端到端延迟及其分位数；改善一个不等于改善全部。
- **资源与能效**：每 GPU 吞吐、每请求成本、joules/token；不能由总吞吐或 GPU 利用率直接替代。

**特别注意：AMD 报告的是指定到达率下的达标请求统计，DistServe 报告的是达到目标 SLO attainment 时的最大每 GPU 请求率，两者虽都讨论 goodput，定义与实验方法并不完全相同，不能横向比较 2.5× 和 4.48× 来排名系统。**

### 8.2 哪些条件更值得尝试，哪些条件更可能吃亏？

以下是结合报告的工程判断，用于设计实验，不是普遍成立的性能保证。

**更值得尝试 P/D：**

- 混部已出现 Prefill 打断 Decode、ITL 尾延迟或抖动导致明显 SLO 违约，而不是仅仅看到 GPU 利用率高。
- 有足够请求量让两侧持续工作，且能通过 P:D 配比和并行策略控制两侧排队，避免一侧过载、另一侧空闲。
- 两侧模型副本及 KV cache 能放入各自显存；KV 传输开销和额外路由开销相对被消除的干扰足够小。
- 业务对流式输出平稳性要求高，并愿意在 TTFT 预算内承担一定额外传输/排队开销。

**更可能不划算或需要谨慎：**

- 低并发、轻负载，混部已经满足延迟要求；拆分可能只增加数据搬运、模型副本和资源碎片。
- Prefill 很重却只分配少量 P GPU，或 Decode 压力更大却分配不足，固定分区成为新的瓶颈。
- 模型需要大 TP 才能装下，复制 P/D 权重挤占 KV 容量，或者两侧必须使用不兼容的缓存/offload 策略。
- KV 传输慢、走到非预期路径，或对 TTFT 的要求比对 ITL 更严格。
- 混部已经通过合理的 chunked prefill、batch 调优、缓存和副本数选择减少了干扰；不能只对比未调优基线。

长输入本身不是胜负判断：它既可能加重混部的 Prefill/Decode 干扰，也可能增大 KV 传输与 Prefill 排队成本；应结合输出长度、缓存命中率和 SLO 一起看。

### 8.3 KAITO 的建议验收口径

1. **先设业务目标，再选拓扑**：例如统一 TTFT/ITL 或 TPOT 门槛及达标比例；明确统计的是平均值、分位数还是每请求约束，不把 ITL 与平均 TPOT 当成同一指标。
2. **固定同一节点和总 GPU 数**：混部至少覆盖合理的单实例 TP 与多副本方案；P/D 扫描 P:D 配比。先检查模型能否在目标 TP 下装入显存，而不是机械套用 TP1。
3. **分开报告两个实验**：一组尽量固定调度/缓存参数以观察隔离收益；另一组允许两种架构各自调优，用于比较实际可达到的服务能力。明确无法统一的参数。
4. **扫描负载和缓存状态**：覆盖低到高请求率、长短输入/输出、热/冷缓存；预热后进行足够长时间并多次重复，报告波动而非仅一轮 100 请求。
5. **主指标看同 SLO 的 goodput**：同时保留原始吞吐、TTFT/TPOT/ITL 分位数、队列长度、KV 传输时间、显存、错误/拒绝率及有效输出数量，防止只挑最好的一列。
6. **把成本和运行复杂度算进去**：若 goodput 增益不足以覆盖额外组件、调度与运维成本，就不应仅因“架构更先进”而启用 P/D。

**最终结论：单节点 P/D 可以有正向性能提升，当前引用中最直接的同资源正向证据是 AMD 的 SLO 达标/goodput 案例；是否值得用于 KAITO，应以目标模型、真实负载、同 GPU 预算和统一 SLO 下的复测结果决定，而不是默认启用或直接套用公开倍数。**

## 9. 多节点 P/D 性能测试报告

以下按证据类型区分 **P/D vs 混部对照**、**多项优化叠加的系统收益**和**P/D 内部传输/拓扑优化**。节点数指物理部署规模，`per-node` 只是归一化单位，不能用来认定实验是单节点。

### 9.1 Mooncake + SGLang：两个 A10 节点上的直接对照

来源：[SGLang PD Disaggregation Performance](https://kvcache-ai.github.io/Mooncake/performance/sglang/sglang-benchmark-results-v1.html#pd-disaggregation-vs-regular-sglang)。该页面同时包含新的 H20 KV 传输测试和较早的 A10 P/D 对照，二者是不同实验，不能混用硬件、软件版本或指标。

A10 对照使用 **两台 A10 服务器**和 `Qwen2.5-7B-Instruct-GPTQ-Int4`，比较 **1P1D** 与 **两个普通混部实例**。页面提供每组的 TP 设置，但未单列每台服务器完整装机 GPU 数；按两个实例各自 TP4 / TP2 计算，参与模型执行的 GPU 分别为 8 / 4 张，不应将其写成已披露的服务器总卡数。

| 项目 | 场景 A | 场景 B |
| --- | --- | --- |
| 请求到达率 | 1 req/s | 4 req/s |
| 输入 / 输出长度 | 8192 / 512 tokens | 2048 / 512 tokens |
| 每个实例 TP | 4 | 2 |
| 请求数 | 50 | 200 |
| 比较方式 | 1P1D vs 2 Regular | 1P1D vs 2 Regular |

| 场景 | 指标 | 两个混部实例 | 1P1D |
| --- | --- | ---: | ---: |
| A | 输出吞吐（tok/s） | 427.65 | 407.59 |
| A | 平均端到端延迟（ms） | 4586.54 | 3413.86 |
| A | 平均 TTFT（ms） | 767.18 | 732.54 |
| A | P99 TTFT（ms） | **1264.88** | 2952.57 |
| A | 平均 ITL（ms） | 10.30 | **7.23** |
| A | P99 ITL（ms） | 12.73 | **10.76** |
| B | 输出吞吐（tok/s） | 1223.03 | 1215.17 |
| B | 平均端到端延迟（ms） | 11683.15 | 11519.24 |
| B | 平均 TTFT（ms） | **310.01** | 1111.94 |
| B | P99 TTFT（ms） | **720.91** | 2725.89 |
| B | 平均 ITL（ms） | 25.74 | **17.06** |
| B | P99 ITL（ms） | 294.89 | **19.72** |

**结果解读：**

- 平均 ITL 分别下降约 **29.8% / 33.7%**；输出吞吐分别下降约 **4.7% / 0.6%**。支持“吞吐接近时，P/D 可改善 Decode 延迟”，不支持“所有指标同时变好”。
- 场景 B 的 P99 ITL 显著改善，但平均 TTFT 从 **310.01 ms 增至 1111.94 ms**，约为原来的 **3.59 倍**。首 token 延迟和流式输出平稳性是不同目标。
- 场景 A 平均 TTFT 略好，但 P99 TTFT 明显变差；仅汇报平均值会掩盖这个代价。
- 原文没有给出固定联合 SLO 下的达标请求数或 goodput，因此不能仅凭 ITL 改善推出 goodput 提升多少。
- 两组输入长度、TP、请求率均不同，应分别与各自混部基线比较，不能把 A→B 当成单变量扩展曲线。
- 样本分别为 50 / 200 请求，尾延迟结果的稳定性仍需更长测试和重复运行验证；这是较早实现的有限规模结果，不代表当前所有 SGLang 版本。

### 9.2 Mooncake + SGLang：双 H20 节点的 KV 传输微基准

同一报告的另一部分明确披露：**2 节点 × 8 H20-3e 143GB = 16 GPU**，每节点 4 个 ConnectX-7 400GbE 端口，跨节点 RoCE v2，1P1D、两端 TP8。

| 项目 | 配置或结果 |
| --- | --- |
| 模型 | `Qwen3-235B-A22B-Instruct-2507`，BF16 |
| SGLang / Mooncake | `43124cdd` / `6e3a11b9`，页面标注 2026-07-15 拉取 |
| 缓存与调度 | HiCache、radix cache、chunked prefill 均关闭 |
| 测试 | 每个输入长度 50 请求，输出 128 tokens，`max-concurrency=1` |
| 32,768-token 输入的 KV 大小 | 12.62 GB |
| KV 传输时间 | 76.78 ms |
| 传输带宽 | 164.33 GB/s |
| 相对每节点 4×400GbE 的线速利用率 | 82.2% |
| 总 TTFT | 3260.14 ms |
| KV 传输占 TTFT 比例 | 约 2.4% |

**证据范围：**证明该配置下跨节点 KV 搬运可高效完成；**不是 P/D vs 混部性能对照，也不是高并发网络压力测试**。特别是 `request-rate=inf` 同时受 `max-concurrency=1` 限制，不能把它解读为无限并发。多个 P/D worker 同时传输时的网络争用仍需单独测量。

### 9.3 llm-d Llama-Scout：双节点、同 16 GPU 预算的对照

来源：[llm-d v0.2: Our First Well-Lit Paths](https://llm-d.ai/blog/llm-d-v0.2-our-first-well-lit-paths)，2025-07-29。

| 项目 | 配置 |
| --- | --- |
| 硬件 | **2 节点 × 8 H200 = 16 GPU**，InfiniBand |
| 模型 | Llama-Scout |
| 混部 | **4 replicas × TP4** |
| P/D | **4P × TP2 + 2D × TP4** |
| 资源口径 | 两者均使用 16 GPU |
| 报告形式 | 每用户输出速度与每 GPU 吞吐的 Pareto 曲线；每个点对应一个并发量 |

报告指出：**中等并发、尤其约 64–128 个并发请求时，P/D 的每 GPU 吞吐显著更高**；曲线两端的配置表现可能接近。正文没有提供统一加速倍数，本文不估读图线来构造“固定提升 2×”之类的结论。

这是较贴近 KAITO 的 Kubernetes/vLLM 双节点同资源案例，但 P/D 同时调整了实例数量与 TP：它衡量的是两个可部署拓扑的整体表现，不是仅切换阶段分离、其他参数全部相同的实验。正文也未在该图旁完整列出每次运行的所有参数，复现时需从对应版本的配置与 benchmark 材料补齐。

### 9.4 SGLang DeepSeek-V3：12 节点的 P/D + EP 联合优化

来源：[SGLang 大规模 EP + P/D 报告](https://www.lmsys.org/blog/2025-05-05-large-scale-ep/)，2025-05-05。

- **平台**：12 节点，每节点 8×H100，合计 96 GPU，InfiniBand。
- **模型**：DeepSeek-V3。
- **基线**：`TP16 × 6`，每两个节点组成一个独立实例组，并使用 DP attention。
- **优化方案**：P/D、大规模 EP、DeepGEMM、DeepEP、two-batch overlap、EPLB 等。

报告的 Performance Analysis 部分对两个阶段进行了**独立容量测试**：测试某阶段时假定另一阶段有无限资源，以便尽可能加载被测阶段。

| 阶段 | 被测规模 | 报告结果 |
| --- | --- | --- |
| Prefill | 4 节点，32 H100，EP32 | 输入长度 1K / 2K / 4K 时分别为 **57,674 / 54,543 / 50,302 input tok/s/node**；所测场景最高约 **3.3×** TP16 基线 |
| Decode | 9 节点，72 H100，EP72 | 2K 输入时 **22,282 output tok/s/node**，约 **5.2×** TP16 基线 |

**不能省略的限定：**

1. 4 节点 Prefill 与 9 节点 Decode 是不同阶段实验，不能简单相加成一个“13 节点端到端部署”，也不能声称两个容量数字在同一完整服务链上同时达到。
2. 每节点吞吐是多节点实验的归一化结果，不能当作单节点独立运行性能；页面开头的约 52.3k / 22.3k 摘要也不应替代详细方法里的阶段与配置说明。
3. 原文将 Prefill 的大量收益归因于 DeepGEMM 和 overlap，将 Decode 的大量收益归因于 EP 释放权重显存后支持约 4 倍 batch。**不能写成“P/D 单独提升 5.2×”。**
4. 另列的 `simulated MTP` 与 `simulated perfect EPLB` 是模拟接受率/负载平衡条件，必须与默认实测分开，不能当作已部署生产能力。
5. 该报告有助于理解大规模 MoE 的整体优化，不提供只改变 P/D 的干净消融或统一请求级 SLO goodput 对照。

### 9.5 NVIDIA Dynamo：64×GB200 的大规模结果，物理节点数未披露

来源：[Dynamo 0.4 性能报告](https://developer.nvidia.com/blog/dynamo-0-4-delivers-4x-faster-performance-slo-based-autoscaling-and-real-time-observability/)，2025-08-13。

- **模型**：DeepSeek-R1 671B。
- **平台**：GB200 NVL72，测试使用 **64 GPU**；推理引擎为 TensorRT-LLM + Dynamo。
- **结果**：官方报告相同 GPU 预算下，P/D 的 **tokens/s/GPU 提升 2.5×**，并提供 64-GPU 性能复现脚本入口。

这是一项有价值的大规模分布式 P/D 官方结果，但**文章未明确此次实验的物理节点数和完整 P:D 分配**。本文保留此证据缺口：不能写成 64 节点、不能把整架 NVL72 的 72 GPU 当作此次规模，也不能仅凭 NVL72 产品名推导部署节点数。它不是本文“节点数已核实”案例的替代品。

同文还有两个不同口径，不能混用：

- gpt-oss-120b 的最高 **4× interactivity** 是另一模型、8×B200 的测试，不是 DeepSeek 64 GPU 的吞吐收益。
- AIConfigurator 的 **512 GPU、2.36×** 示例基于预测量数据与性能建模，不是完整 512-GPU 集群实测报告。

### 9.6 llm-d 双节点拓扑优化：P/D 内部性能，不是分离收益

来源：[Topology as an End-to-End Contract](https://llm-d.ai/blog/topology-as-an-end-to-end-contract)。配置解释见本文第 1–5 节。

| 项目 | 配置或结果 |
| --- | --- |
| 平台 | 2 个 GKE A3 Ultra 节点，每节点 8×H200，共 16 GPU |
| 模型 | `gpt-oss-120b` |
| P/D | 8P×TP1 + 2D×TP4，每节点 4P + 1D |
| 负载 | 输入 5000 / 输出 250 tokens，45 QPS，120 秒，共 5400 请求 |
| 已验证 RDMA、默认配对的平均 TTFT | 1.157 s |
| topology-scored pairing 原型的平均 TTFT | 0.33 s |
| 两组吞吐 | 均约 44 req/s |

约 **3.5× 的 TTFT 改善来自同一 P/D 架构内部的拓扑与路由配对优化**，不是 P/D vs 混部。两档采用同一个 deployment，每个配置只有一轮 120 秒实验；原型 scorer 不包含在公开复现路径中。强制 TCP fallback 的对照中还出现 436/5400 请求超时，说明服务仍可接收请求不代表 KV 传输健康。

多节点部署也不意味着每条请求的 KV 都必须跨节点；同节点配对比例、GPU/NIC 对齐和实际传输路径都会影响结果。

## 10. 综合分析：多节点何时比混部更值得，如何与单节点比较？

### 10.1 证据矩阵：不要把不同类型的收益放在同一排行榜

| 案例 | 资源与基线 | 证据类型 | 可以得出的结论 |
| --- | --- | --- | --- |
| Mooncake/SGLang 双 A10 | 两服务器，1P1D vs 两个普通实例，每组 TP 相同 | 端到端 P/D 对照，有 TTFT/ITL 和吞吐原始数值 | 吞吐接近时 ITL 改善约 30%，但 TTFT 尤其尾部可能变差 |
| llm-d Llama-Scout 双 H200 节点 | 同为 16 GPU，混部 TP4 vs P TP2 / D TP4 | 同资源拓扑对照，Pareto 曲线 | 中等并发下 P/D 有每 GPU 吞吐收益，无通用固定倍数 |
| SGLang DeepSeek-V3 | 96 H100 集群；分别测 4 节点 P 和 9 节点 D | P/D + EP + kernel 联合优化及阶段容量 | 大规模系统有显著正向结果，不能全部归因于 P/D 或视为联合端到端吞吐 |
| Dynamo DeepSeek-R1 | 64 GB200，同 GPU 预算；物理节点数未知 | 厂商大规模对照 | 报告 2.5× tokens/s/GPU，但部署与 SLO 细节需继续核对 |
| Mooncake 双 H20 | 16 GPU，单并发，无混部基线 | KV 传输微基准 | 该场景传输开销较小，不证明完整服务吞吐收益 |
| llm-d gpt-oss 双 H200 节点 | 同一 P/D deployment，不同路由配对 | P/D 内部优化 | 网络/拓扑配置可显著影响 TTFT，不是分离本身的加速 |

**综上，多节点 P/D 确实存在正向吞吐或延迟结果，但没有一个案例证明在所有负载、所有延迟指标上全面优于混部。** 尤其不能比较单节点 AMD 的 goodput 倍数与多节点 SGLang 的阶段 tok/s 倍数，然后得出“多节点更快几倍”。

### 10.2 性能收益与新增成本分别是什么？

以下是用于实验设计的工程分析，不是各报告已经验证的普遍规律。

**潜在收益：**

- 隔离 Prefill 对 Decode 的干扰，在持续有新输入到达时改善 ITL 稳定性。
- 更大的 GPU 池允许细调 P:D 配比、TP/PP/EP 和 batch，使不同阶段不必共用同一种资源配置。
- 对大模型/MoE，可以将 P/D 与更合适的 EP 等策略组合，但此时应把结果标为联合优化。

**新增成本：**

- KV 跨节点传输的带宽、排队、注册/同步和连接管理成本；高并发还可能与 EP/TP 通信竞争网络资源。
- 请求经过两阶段队列与路由，Decode 的排队改善不保证 TTFT 更低。
- 两侧权重副本、显存预留、P:D 不平衡、资源碎片和故障处理增加实际成本。
- 拓扑放置和 transport fallback 会改变数据路径；不能用“配置里开启 RDMA”代替运行时验证。

因此，判断依据不是“网络够快就一定有收益”，而是：**在同 GPU 预算和相同业务约束下，隔离与阶段专用配置带来的服务能力收益，是否超过网络、排队、显存和调度成本。**

### 10.3 单节点与多节点要怎么公平比较？

现有报告使用不同模型、硬件和负载，**不能从它们直接得出单节点 P/D 与多节点 P/D 的优劣排名**。要研究节点边界本身的影响，需要控制：

1. 同一 checkpoint、精度、推理引擎版本、TP/EP、总 GPU 数以及缓存/speculative decoding 设置。
2. 同一输入/输出分布、请求到达模式、缓存命中与预热状态。
3. 尽可能相同的 P:D 和实例配置，只改变同节点/跨节点放置；如果硬件或模型容量使这种对照不可行，应明确这是不同部署方案的比较，而不是网络开销消融。
4. 同时测量 KV 传输字节数、时间分布、NIC 利用率、排队与 SLO goodput；不能只看带宽峰值或平均 token/s。

同样，**同 GPU 总量不等于完全控制变量**：llm-d 比较不同 TP/实例布局，AMD 案例的 batch 参数不同，DistServe 的结果又按 GPU 归一化。各自回答的问题不同，但只要口径写清，都可作为有用证据。

### 10.4 面向 KAITO 的双节点测试建议

优先从两个同型号 GPU 节点开始，固定总预算，依次建立以下测试，而不是直接追求论文最大倍数：

| 测试 | 主要目的 |
| --- | --- |
| 混部多个完整实例，合理 TP 和 chunked prefill 调优 | 建立强基线，避免只战胜未调优配置 |
| 跨节点 1P1D，与混部尽量使用相同每实例 TP | 观察分离带来的干扰变化及 KV 开销 |
| 多个 P/D 实例，扫描 P:D 配比和 TP | 比较调优后的实际容量，并记录所有参数差异 |
| 相同 P/D 配置下比较默认配对与 topology-aware 配对 | 分离路由/放置优化收益，不归到 P/D 开关收益 |
| 独立进行 KV 传输与网络健康测试 | 检查真实 RDMA 路径和争用，不将微基准替代端到端测试 |

验证时覆盖低、中、高到达率，以及长输入/短输出、短输入/长输出、混合长度与缓存状态。模型装不进单节点时，不强行构造不可运行的对照；改用满足容量约束的方案并注明资源差异。

最终同时报告：

- 相同 TTFT + ITL/TPOT SLO 下的 goodput，明确每请求约束及统计定义；原始吞吐另列。
- TTFT、ITL/TPOT、端到端延迟的 P50/P95/P99，拒绝、超时、错误与有效输出数量。
- 两阶段队列、实际 P/D GPU 分配、KV 传输、GPU/NIC 利用率，以及同节点配对比例。
- 足够长的稳态窗口、重复实验及波动；显式记录软件版本、offload、缓存、batch 和 speculative decoding 配置。

**建议结论口径：如果主要业务痛点是流式输出抖动，多节点 P/D 很值得评估；如果痛点是首 token 或低负载成本，则必须特别检查新增排队与 KV 传输。采用与否应由同资源、同 SLO 的实测净收益决定，不能由“多节点”或“P/D”标签决定。**

## 11. 论文实测与仿真：Splitwise / DistServe 的节点配置及性能

本节补充两篇基础论文的实验规模和性能结果，便于区分“跨机器 PD 分离”与“仅在不同 GPU 上分离”。**Node 指一台 GPU 服务器或整机 VM，不是 GPU、进程或模型实例。** 本节使用 Splitwise arXiv v1 和 DistServe arXiv v2；配置与指标均按所引用版本解读。

### 11.1 Splitwise：实机为 1P Node + 1D Node

Splitwise 将 Prefill（论文称 prompt）与 Decode（论文称 token generation）放到不同机器上，通过 InfiniBand 传输 KV Cache。每台机器内使用 8 路 TP。

论文 §V-A 的完整硬件环境有 **2 台 DGX-A100 + 2 台 DGX-H100**；§V-B 的端到端实验使用双机 Splitwise 配置，与单机基线比较。不能把整个硬件环境误写成一次测试使用 `2P + 2D`。

| 实机测试配置 | Prefill Node | Decode Node | 单次测试合计 | 每个 Node 的 GPU | 节点间网络 |
|---|---:|---:|---:|---|---|
| A100 双机配置 | 1 | 1 | 2 | 8 × A100 | InfiniBand，200 Gbps |
| H100 双机配置 | 1 | 1 | 2 | 8 × H100 | InfiniBand，400 Gbps |

实机测试覆盖 BLOOM-176B、Llama2-70B 的测量；不能把下面的传输延迟视为任意模型、上下文长度或网络条件下的固定值。

| 实机性能结果 | 结果 | 条件 / 解读 |
|---|---|---|
| KV Cache 传输开销 | 相对 prompt 计算时间 **<7%** | §V-B、Figure 13 的测试范围 |
| 分层传输未被计算掩盖的延迟 | A100 约 **8 ms**；H100 约 **5 ms** | 优化后的 per-layer transfer；不是完整 KV Cache 传输总耗时 |
| H100 端到端延迟开销 | Splitwise **0.8%**；串行传输随大 prompt 增至 **3%** | Figure 14，coding trace，双机对单机，均不 batching |
| 第二个 token 的延迟开销 | Splitwise **16.5%**；串行传输 **64%** | 同一实机实验；不能理解为所有 decode token 的平均 TPOT 开销 |

来源：[Splitwise §V-A / §V-B，Figures 13–14](https://arxiv.org/html/2311.18677v1#S5)。

### 11.2 Splitwise：几十个 Node 的结果属于集群仿真

论文明确说明，大规模集群设计使用**基于实机性能测量的事件驱动仿真器**，并使用生产请求的 prompt / output 长度分布。以下不是几十台服务器的实机压测。

| 配置 / 工作负载 | Prefill Node | Decode Node | 合计 | 评估目标 | 证据位置 |
|---|---:|---:|---:|---|---|
| AA / coding | 55 | 15 | 70 | 等功耗、吞吐优化 | §V-C / Figure 15 |
| HH / coding | 35 | 5 | 40 | 等功耗、吞吐优化 | §V-C / Figure 15 |
| HH / conversation | 25 | 15 | 40 | 等功耗、吞吐优化 | §V-C / Figure 15 |
| HH / coding | 27 | 3 | 30 | 达到 **70 RPS** 的成本最优示例 | §IV-D / Figure 12 |

AA 表示两侧都使用 A100，HH 表示两侧都使用 H100。表中为配置的 prompt / token 资源池规模；调度器还可通过 mixed pool 动态调整角色，并非每台机器始终只执行一个阶段。

论文摘要报告的集群级收益为：

- **吞吐达到 1.4×、成本降低 20%**；或
- **相同成本与功耗预算下，吞吐达到 2.35×**。

这些是不同集群设计和评估条件下的汇总结果，**不能直接归到上表某一行，更不能归到 `1P + 1D` 的实机测试**。本节没有建立摘要收益与各个节点配置的一一对应关系。

吞吐评估还要求同时满足 TTFT、TBT、E2E 的 P50 / P90 / P99 共九个 SLO；不等同于不约束延迟的最大 token/s。

来源：[Splitwise §IV-D / Figure 12](https://arxiv.org/html/2311.18677v1#S4.SS4)、[§V-A / §V-C / §V-D](https://arxiv.org/html/2311.18677v1#S5)、[摘要](https://arxiv.org/abs/2311.18677v1)。

### 11.3 DistServe：4 Node 测试床，不是固定的 2P Node + 2D Node

DistServe §6.1 的实机测试床为：

- **4 个 Node，共 32 张 A100-SXM4-80GB**，每个 Node 8 张 GPU；
- 节点内 GPU 使用 NVLink，论文给出 600 GB/s；
- 节点间带宽为 **25 Gbps**，所以主实验使用 §4.2 的低节点间带宽放置策略。

**P / D 的 GPU 分离不等于物理 Node 分离。** §4.2 将 P / D 中负责相同层的流水线阶段放在同一 Node，以避免跨节点传输大量 KV Cache；不同流水线阶段可以跨 Node。因此，不能把 4 Node 测试床写成固定的 `2P + 2D` 独占节点池。

附录 B 明确列出的，是每个 P / D 实例的 TP / PP 配置：

| 模型 / 数据集 | P TP | P PP | P GPU / 实例 | D TP | D PP | D GPU / 实例 | P / D 独占 Node 数 |
|---|---:|---:|---:|---:|---:|---:|---|
| OPT-13B / ShareGPT | 2 | 1 | 2 | 1 | 1 | 1 | 未单独列出；P / D 可以共享 Node |
| OPT-66B / ShareGPT | 4 | 1 | 4 | 2 | 2 | 4 | 未单独列出；不能按 GPU 数直接换算 |
| OPT-66B / LongBench | 4 | 1 | 4 | 2 | 2 | 4 | 同上 |
| OPT-66B / HumanEval | 4 | 1 | 4 | 2 | 2 | 4 | 同上 |
| OPT-175B / ShareGPT | 3 | 3 | 9 | 4 | 3 | 12 | 未单独列出；见下方布局推导与限制 |

GPU / 实例由 `TP × PP` 计算，不包含额外实例复制，也不代表整个测试床使用量。

**OPT-175B 的三节点布局仅是推导，不是论文明确报告的实际节点计数：**结合附录 B 的配置和 §4.2 的同层共置规则，可构造 3 个 Node、每个 Node 放 3 张 P GPU + 4 张 D GPU 的布局。但正文 §6.2 又写到 OPT-175B 使用 **4 machines**。这两个表述不能直接拼接成一个已证实的物理部署；因此，本节不将“实际 P / D 各用了 3 个 Node”作为确定结论，更不能写成 3P + 3D 共 6 个独占 Node。

来源：[DistServe §4.2](https://arxiv.org/html/2401.09670v2#S4.SS2)、[§6.1 / §6.2](https://arxiv.org/html/2401.09670v2#S6)、[附录 B](https://arxiv.org/html/2401.09670v2#A2)。

### 11.4 DistServe 性能结果：按 goodput 与 SLO 解读

DistServe 的 goodput 是**满足 TTFT / TPOT 延迟目标及指定达标比例的请求处理能力**，与无延迟约束的原始吞吐不同。

| 结果范围 | 论文报告结果 | 对比基线 / 限制 |
|---|---|---|
| 摘要总体结果 | 最高 **4.48×** 请求处理能力，或 **10.2×** 更严格的 SLO | 论文总体摘要口径，超过 90% 请求满足延迟约束；不是每个模型均达到该收益 |
| §6.2 不同模型规模 | **2.0–3.41×** 更高请求率，或 **1.6–7.4×** 更严格的 SLO | 对比 vLLM；90% SLO attainment；不同模型 / 条件对应不同值 |
| §6.2 不同应用 | **3.2–4.48×** 更高请求率，或 **4.6–12.6×** 更严格的 SLO | 对比 vLLM；90% SLO attainment；不同数据集 / 条件对应不同值 |

正文应用实验中的 **12.6×** 与摘要的 **10.2×** 是原文分别给出的数字；这里保留其各自来源，不将摘要数字当作所有图表的统一最大值。

论文为不同系统选择并行策略，并按 GPU 数归一化请求率。因此，上述收益**不能直接理解为同样 P / D Node 配比下的绝对集群吞吐倍数**，也不能未经复测外推到现代模型、vLLM 版本或其他网络配置。

来源：[DistServe 摘要](https://arxiv.org/abs/2401.09670v2)、[§6.1–§6.2](https://arxiv.org/html/2401.09670v2#S6)。

### 11.5 节点规模与证据类型汇总

| 系统 | 可确认的节点信息 | 性能证据类型 | 不应作出的推断 |
|---|---|---|---|
| Splitwise 双机实测 | **1P Node + 1D Node** | 真实硬件，KV 传输与端到端延迟测量 | 不应将大规模仿真的 1.4× / 2.35× 收益归到双机实测 |
| Splitwise 集群设计 | 例如 **55P+15D、35P+5D、25P+15D、27P+3D** | 基于实机数据的集群仿真 | 不应称为 30–70 Node 实机压测 |
| DistServe | **4 Node / 32 GPU 测试床**；P / D GPU 可共享物理 Node | 实机 goodput / SLO 评估 | 不应写成固定的 2P+2D，或把 TP / PP 配置直接换算为独占 Node 数 |

**结论：Splitwise 是明确的跨物理节点 PD 分离实测案例；DistServe 更适合说明带宽感知的 GPU / 流水线阶段放置，以及在延迟约束下优化 goodput。**

---

## 12. 跨节点 P/D：需要多大带宽和什么硬件才能优于混部？

**不存在“达到 200G / 400G 就必然优于不分离”的统一门槛。** 判断标准是：P/D 分离减少的计算干扰、排队和资源浪费，能否覆盖跨节点 KV Cache 传输、额外调度及布局转换的代价，并在相同资源预算和 SLO 下提高 goodput 或降低成本。

本节的带宽数字是**显式假设下的容量估算，不是实测性能，也不是采购保证**。对大模型、长输入、高并发，200/400 Gbps 及以上的 RDMA 网络和 GPUDirect RDMA 是合理的评估起点；实际需要单端口、多端口还是每 GPU 一条链路，必须按 KV 数据量、请求率和允许的交接延迟计算。小 KV、低请求率或宽松 SLO 下，较低带宽也可能获益。

### 12.1 先计算实际传输的 KV Cache

对于常见的 MHA / GQA、全注意力且各层 KV 结构一致的模型，单请求完整 prompt 的 KV 大小近似为：

```text
S_KV（bytes）= 2 × L × H_KV × D_head × N_input × bytes_per_element

L                 = 层数
H_KV              = KV head 数，不是 query head 数
D_head            = 每个 head 的维度
N_input           = 输入 token 数
bytes_per_element = KV 精度对应字节数，例如 BF16 为 2
2                 = K 和 V 两份数据
```

注意：

- 权重使用 FP8 / INT4，**不意味着 KV Cache 也使用该精度**。
- MLA、滑动窗口注意力、混合注意力层等应按实际结构另算。
- Prefix cache、KV 压缩、跨端缓存复用会改变实际传输量；仅在 P 侧命中缓存不一定减少 P→D 的传输。
- TP 分片可以降低单 rank 的数据量，但不等于整个请求的总流量同比下降；KV 复制、fan-out、padding 和重排可能增加流量。

**示例：Llama-3 类 70B GQA 配置，BF16 KV、8K 输入。** 下表是计算假设，不是指定推理引擎的实测内存占用。

| 参数 | 值 |
|---|---:|
| 层数 | 80 |
| KV heads | 8 |
| Head dimension | 128 |
| KV 元素大小 | 2 bytes |
| 输入 token 数 | 8,192 |
| 每 token KV | 327,680 bytes = 320 KiB |
| 每请求完整 prompt KV | 2,684,354,560 bytes = **2.5 GiB** |

GiB 使用 2^30 bytes，网络 GB/s 使用 10^9 bytes/s；Gbps 为 bit/s，不能直接与 GB/s 混用。

### 12.2 单请求延迟：25G / 100G / 200G / 400G 能传多快？

假设每请求传输 2.5 GiB KV，有效吞吐为标称带宽的 **70%**：

```text
B_effective（bytes/s）= B_nominal（Gbps）× 10^9 ÷ 8 × 0.70
T_transfer（s）      = S_KV ÷ B_effective
```

| 请求实际可用的标称带宽 | 假设有效吞吐 | 完整 KV 传输时间 |
|---|---:|---:|
| 25 Gbps | 2.19 GB/s | 约 **1.23 s** |
| 100 Gbps | 8.75 GB/s | 约 **307 ms** |
| 200 Gbps | 17.5 GB/s | 约 **153 ms** |
| 400 Gbps | 35 GB/s | 约 **77 ms** |
| 800 Gbps | 70 GB/s | 约 **38 ms** |

**70% 是算例假设，不是 RDMA 或 TCP 的固定效率。** 表格未计入排队、内存注册、同步、KV 重排等，也未扣除计算与传输的重叠；不是可直接加到 TTFT 上的实测延迟。若 P 返回第一个 token，交接成本可能主要暴露在第二个 token 的间隔上。

这里的带宽必须是**请求实际可利用的带宽**：

- Node 配有 8 个 400G 端口，不意味着单请求自动获得 3.2 Tbps。
- 必须由 KV 分片、GPU/NIC 映射和 connector 支持多 rail 并行。
- 并发请求会共享链路，不能都按独占带宽估算。

**延迟盈亏示例：**假设分离在其他部分净节省 100 ms、没有计算/传输重叠，那么 100G / 200G 的传输耗时已经超过收益；400G 的约 77 ms 才有机会获益，但只剩约 23 ms 承担其他新增开销。

这只是特定请求延迟的近似判断。分层传输可以降低暴露在关键路径上的成本，但不会自动消除实际网络流量；goodput 还取决于资源利用率和 SLO，不能只做单请求时间相减。

### 12.3 持续请求率：单请求传得快，不等于总流量撑得住

对每个 P 出口、D 入口和共享交换网络瓶颈，稳定运行的必要条件为：

```text
B_effective > λ_handoff × E[S_wire]

λ_handoff = 每秒经过该瓶颈的 P→D 交接请求数
E[S_wire] = 每请求实际通过该瓶颈的平均 KV 字节数
```

仍按 2.5 GiB/请求、70% 有效率计算：

| 经过同一瓶颈的请求率 | 持续 KV 数据量 | 折算的标称带宽需求 |
|---|---:|---:|
| 10 请求/秒 | 约 26.8 GB/s | 约 **307 Gbps** |
| 20 请求/秒 | 约 53.7 GB/s | 约 **614 Gbps** |

上述只是平均容量估算，**未留请求突发、长 prompt、网络争用和 P99 延迟余量**。不能将链路持续压到容量边缘仍假设延迟稳定。

因此，400G 可能满足一个请求的传输延迟，却不足以承载同一链路上 20 RPS 的持续流量。多个 P 节点向一个 D 节点发送时，还要检查 D 侧 incast、接收带宽和排队；如果 TP / EP 通信也使用同一网络，必须计入总带宽预算。

### 12.4 硬件和数据路径：不只是买一张高速网卡

```text
P GPU 显存
  → GPU–NIC PCIe / NUMA 路径
  → RDMA NIC
  → 足够交换容量、低拥塞的网络
  → RDMA NIC
  → D GPU 显存
```

| 部件 | 选型 / 验证要求 |
|---|---|
| 网络链路 | InfiniBand 或正确配置的 RoCEv2；按计算选择 200G、400G、800G 或多端口，而不是统一规定最低档位 |
| GPU 数据路径 | 支持并实际启用 GPUDirect RDMA，避免不必要的 CPU 内存中转；RDMA 不是“能够运行”的绝对前提，但大 KV、高并发时通常更合适 |
| GPU–NIC 拓扑 | 检查 PCIe 代际、lane 数、共享上行、NUMA 位置和 GPU/NIC 亲和性，避免主机侧成为瓶颈 |
| 交换网络 | NIC、交换机端口、线缆和实际路由匹配；检查超售和拥塞；RoCE 需正确的拥塞控制及流量类别配置 |
| 多 GPU / 多 NIC | 验证 connector 实际使用了目标端口及多 rail，而不只是机器上存在这些设备 |
| 传输软件 | 使用支持对应 GPU/RDMA 后端的 NIXL/UCX、Mooncake 等路径；检查日志与测量，确认未回退到 TCP 或 CPU staging |
| Kubernetes | Pod 能访问 GPU 和 RDMA 设备，驱动与容器栈兼容；设备插件及网络配置适配所用方案；KV 数据面不应无意走普通 overlay |
| 节点内互连 | NVLink / NVSwitch 服务于节点内通信，不能替代普通 GPU 服务器间的 RDMA 网络 |

RDMA 小包延迟或 CPU 内存 `iperf` 结果都不足以代表 KV 交接性能。应测试**真实 GPU buffer、实际 KV block 大小、目标 TP/PP 布局和目标并发**。NIXL 提供 NIXLBench / KVBench 等工具，但最终仍需端到端服务压测。

来源：[NIXL 项目及 benchmark 文档入口](https://github.com/ai-dynamo/nixl)。

### 12.5 Azure 硬件示例：ND H100 v5

Azure 官方规格为 `Standard_ND96isr_H100_v5` 给出：

- 每 VM **8 × H100 80GB**。
- 每 GPU 配有独立的 **400 Gbps NVIDIA Quantum-2 CX7 InfiniBand** 连接。
- 每 VM 聚合互连带宽 **3.2 Tbps**，支持 **GPUDirect RDMA**。
- 官方说明同一 VM Scale Set 中的 VM 间自动配置这些连接；实际 Kubernetes 部署还需要检查设备暴露和使用路径，不能直接外推为任意节点之间都能使用该互连。

**普通 VM 网络与 InfiniBand 是两条不同路径。** 同一规格页列出的普通网络带宽 **80,000 Mbps（80 Gbps）**，不是上面的 3.2 Tbps IB 带宽。购买支持 IB 的 SKU 不代表应用自动走 IB；需要验证 KV connector 的 transport、设备选择和实际 GPU→GPU 带宽。

这是可用硬件能力的示例，不是对 P/D 收益、节点可用容量或单请求 3.2 Tbps 的承诺。

来源：[Azure ND-H100-v5 官方规格](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/ndh100v5-series)。

### 12.6 高带宽也不保证分离获益

以下情况可能使混部仍然更好：

- 低负载下几乎没有 P/D 干扰，分离只增加交接成本。
- P/D 资源比例不合适，一侧排队、一侧空闲。
- 模型权重副本和运行显存预算受限，或需要额外的布局转换与 KV 复制。
- 混部已经使用合理的 chunked prefill、连续 batching 和调度策略，干扰并非主要瓶颈。
- 高端网络和专用 P/D 资源池增加的成本超过效率收益。

第 11 节 DistServe 的 **25 Gbps 测试床不能证明 25G 足够跨节点传输完整 KV**：其低带宽放置策略将对应层的 P/D 阶段共置，以减少这类跨节点流量。

### 12.7 同资源对照：如何确定硬件配置真的带来净收益？

当每个 Node 都能独立承载完整模型时，可在相同两台 GPU Node 上开始：

| 对照组 | 部署方式 |
|---|---|
| 不分离 | 两个 Node 各自运行完整 P+D 服务，前端负载均衡 |
| 跨节点分离 | 一个 Node 负责 P，另一个负责 D；随后根据阶段容量继续调优配比 |

如果模型无法装入单个 Node，则两组都必须使用可行的模型并行布局并重新定义相同 GPU 预算，不能用不可运行的单节点副本作基线。

固定总 GPU 数、模型和 KV 精度、输入/输出长度分布、缓存条件与 SLO；分别合理调优两组 batching / TP 等参数，记录全部差异。使用相同到达负载并扫描请求率，避免只挑一个有利并发点。

重点测量：

1. GPU→GPU KV 有效吞吐，以及 P50 / P95 / P99 交接延迟和实际传输字节数。
2. 并发下各端口利用率、网络积压、P/D 队列与 GPU 空闲时间。
3. 同一 TTFT / ITL 门槛及达标比例下的最大 goodput。
4. TTFT、第二 token 间隔、ITL 分布、端到端延迟、错误/超时率和成本/请求。
5. 不同 prompt 长度、输出长度及低/中/高负载下的收益边界。

**选型结论：对本节假设的 70B / BF16 KV / 8K 输入场景，400G RDMA 值得作为验证起点；100G 是否够用取决于请求率、传输重叠和允许的交接延迟，25G 则容易成为瓶颈。真正门槛由“每请求实际 KV × 请求率”和“允许暴露的交接延迟”共同决定，最终以同资源、同 SLO 的端到端 goodput 和成本结果验收。**

---

## 13. 固定两个 GPU Node：P/D 分离相对不分离有什么好处？

**主要潜在收益不是单个请求一定更快，而是高负载下减少 Prefill 对 Decode 的干扰，让流式输出更稳定，并在相同延迟要求下承载更多请求。** 分离没有增加 GPU 资源，只是改变两个节点的分工；收益依赖模型、输入/输出长度、并发、网络和阶段配比，低负载下可能更慢。

本节是结合前文实验与架构机制的工程分析，**不是新增的双节点实测报告，也不承诺固定加速倍数**。网络容量与硬件要求见第 12 节。

### 13.1 比较前提：两个完整副本 vs. 一个 P 节点加一个 D 节点

假设每个 Node 都能独立容纳完整模型及目标负载所需的 KV Cache，使用相同两台机器、相同总 GPU 数：

```text
不分离：两个完整推理副本

                     ┌→ Node 1：Prefill + Decode
请求 → 负载均衡器 ────┤
                     └→ Node 2：Prefill + Decode

分离：固定 1P Node + 1D Node

请求 → Node 1：Prefill ── KV Cache ─→ Node 2：Decode
```

每台机器内部仍可使用多 GPU TP。这里的 `1P + 1D` 指两个专用阶段节点，不是总共两张 GPU，也不同于“每个节点内同时放置 P 和 D 实例”的布局。

如果模型不能装入单个 Node，就不能使用上面的两个独立完整副本作为基线；需要重新定义两组可运行的模型并行布局，并保持资源预算可比。

### 13.2 四类潜在收益

#### 1. 流式输出更稳定，长输入对正在 Decode 的请求干扰更小

混部节点可能一边为多个请求生成 token，一边处理新到达的长 prompt：

```text
Decode → Decode → 长 Prefill 占用计算资源 → Decode
                         ↑
                已经开始输出的请求可能停顿
```

跨节点分离后，新 Prefill 不再直接插入 D 节点的计算调度，可能降低 P95/P99 ITL，减少用户感知的停顿。

这不是完全隔离：D 侧的 KV 接收、显存带宽竞争、布局转换和队列仍可能干扰输出。混部使用 chunked prefill 也能缓解问题，所以应与合理调优的混部基线比较，而不是关闭优化的弱基线。

#### 2. 相同延迟约束下，可能处理更多有效请求

这通常比单请求加速更重要：**Goodput 是满足 SLO 的有效请求处理能力。**

例如，业务可以定义 `TTFT ≤ 2 s`、`P99 ITL ≤ 50 ms`，并明确统计窗口、请求达标规则及目标达标比例。这里的数字仅为示意，不是本文实测门槛。

混部可能在 GPU 尚未充分利用时，就因为 Prefill 导致的输出停顿而触及 SLO，只能降低接入请求率。分离若能减少这类干扰，就有机会在相同 SLO 下提高接入率。

因此，“更多请求按时完成”可以成立，即使单个请求的平均 token/s 没有提高。反之，如果网络和阶段排队造成更多违约，分离也可能降低 goodput。

#### 3. P 和 D 可以分别调优，不必共用一套折中配置

| 阶段 | 独立调优方向 |
|---|---|
| Prefill | 输入 token batching、计算利用率、TTFT、TP 配置 |
| Decode | 活跃序列数、KV 显存容量、输出节奏、TP 配置 |

例如，可以让 P 使用适合吞吐的输入 token batch，让 D 使用满足 ITL 目标的调度参数。两侧参数仍通过到达率、KV 交接和背压相互影响，不能分别调到单阶段最高吞吐后就认为整体最优。

P/D 的 TP 不同时，可能增加 KV 重排、复制与通信成本；独立调优是机会，不是自动收益。

#### 4. Decode 队列集中，某些负载下能提高 batching 效率

两个混部副本分别维护 Decode 队列；单一 D 节点可以集中处理经 P 交接的请求，在某些负载下形成更合适的 batch，摊薄权重读取成本并减少小 batch 的资源浪费。

但 Decode 的 GPU 资源也从两个混部节点集中到一个专用节点。**更大的 batch 不等于更高的端到端性能**：长输出或高并发下，D 容量、KV 显存或 ITL 可能先成为瓶颈，反而不如两个节点都能 Decode。

### 13.3 哪些指标可能改善，哪些不能保证？

| 指标 | 固定两节点 P/D 分离的潜在效果 |
|---|---|
| 流式稳定性、P95/P99 ITL | 主要潜在收益，尤其在 Prefill 干扰明显时 |
| 同 SLO 下最大请求率 / goodput | 主要潜在收益，需要联合验证 TTFT 和输出延迟 |
| 原始总吞吐 token/s | 可能提高，也可能下降，不能由隔离本身推出 |
| TTFT | P 排队减少时可能改善；P 容量不足时可能变差；还取决于首 token 的返回路径 |
| 第二个 token 的等待时间 | 可能因 KV 交接而变长，取决于传输重叠和实现 |
| 低负载单请求延迟 | 常缺少明显收益，还可能增加交接开销 |
| 端到端延迟 | 取决于干扰减少、排队变化和通信成本的净结果 |
| 成本 / 有效请求 | 只有 goodput 增益覆盖新增成本时才改善 |
| 可用性 | 朴素 1P+1D 没有天然优势，反而引入阶段依赖 |

不要只报告平均 TPOT：平均值可能掩盖长尾 token 间隔和第二 token 停顿。也不要把 GPU 利用率上升本身当作成功，必须同时满足业务延迟和错误率要求。

### 13.4 最大限制：固定 1P:1D 不一定匹配负载

在给定输入/输出分布与 SLO 下，可以用下面的简化瓶颈模型理解持续处理能力：

```text
服务请求处理能力 ≲ min(
    P 节点的 Prefill 请求处理能力,
    D 节点在目标输出长度下的 Decode 请求处理能力,
    网络的 KV 交接能力
)
```

三个量都需要换算为相同的请求/秒口径。这个表达式只是容量上界直觉，不是精确的排队或延迟模型；实际能力还受同步、调度、KV 显存和请求突发影响。

| 负载倾向 | 固定 1P+1D 可能出现的瓶颈 |
|---|---|
| 长输入、短输出 | P 忙不过来，D 等待 |
| 短输入、长输出 | P 空闲，D 忙不过来 |
| 大 KV、网络受限 | 两侧计算尚有余量，但交接积压 |
| 输入/输出比例变化很大 | 固定配比无法跟随阶段需求变化 |

两个完整副本都能处理 P 和 D，资源使用通常更灵活。专用分离增加了控制能力，但也引入阶段资源碎片。

**独立扩缩容是 P/D 架构的潜在优势，但固定只有两个节点、各专用一个阶段时，不能把尚未增加或重新分配的资源算作已经获得的收益。** 可进一步探索 GPU 级配比或混合池，但那属于不同拓扑，需要重新评估模型能否容纳、KV 传输和调度成本，不能把其收益直接归到固定 1P:1D。

### 13.5 可用性与模型副本：分离没有免费收益

- 在这里的两个完整副本基线和一个 P 实例加一个 D 实例配置中，通常都需要两份模型权重；**PD 分离不会自动减少权重副本或总显存需求**。
- 朴素 1P+1D 没有备用或回退时，任意一个阶段节点故障都可能阻断新请求的完整处理链路。P 故障不一定立即中断 D 上已接收的请求，但不能因此认为服务仍能正常接收新请求。
- 两个混部副本在负载均衡和故障检测正确、剩余容量足够时，可以由剩余节点降容量服务；故障节点上的在途请求仍可能失败。
- 分离增加了 KV 生命周期、跨阶段背压、超时、取消和重试等运维复杂度，性能评估也应观察失败率与恢复行为。

### 13.6 两节点部署的选择建议

| 工作负载或约束 | 工程判断 |
|---|---|
| 高并发，长 prompt 经常导致流式输出停顿 | 值得重点测试 P/D 分离 |
| 严格要求 P95/P99 ITL，而非只看平均吞吐 | 值得重点测试 P/D 分离 |
| 阶段负载稳定，1P:1D 接近实际需求 | 更容易获得稳定收益 |
| 实际 RDMA/KV 路径足够快，交接开销可控 | 具备更好的条件，但不能单独证明获益 |
| 低并发，主要追求单请求响应速度 | 通常优先两个混部副本 |
| 短输入、长输出，Decode 已是主要瓶颈 | 固定一个 D 节点可能吃亏 |
| 输入/输出比例随时间变化明显 | 两个混部副本通常更灵活 |
| 网络慢、KV 大，或仅有 CPU staging / TCP 路径 | 特别谨慎；按第 12 节计算和实测，不默认分离有益 |
| 需要单节点故障后仍可接收新请求，且无额外备用 | 两个完整副本通常更直接；朴素 1P+1D 不具备阶段冗余 |

### 13.7 验收标准：不是看 GPU 更忙，而是看有效服务能力

建议先以**两个完整推理副本 + 合理的 chunked prefill / continuous batching**作为基线，再与固定 1P+1D 比较。保持相同总 GPU 预算、模型与 KV 精度、缓存条件、请求长度分布和 SLO，并分别调优两组可用参数。

至少覆盖低、中、高负载，以及长输入/短输出、短输入/长输出和混合请求；对两组使用相同到达负载并扫描请求率，记录拒绝、超时和失败请求，不能只统计成功样本。

| 验收维度 | 应回答的问题 |
|---|---|
| 流式稳定性 | P95/P99 ITL 是否改善？第二 token 是否出现明显等待？ |
| 有效容量 | 在相同 TTFT/ITL 门槛与达标比例下，最大 goodput 是否提高？ |
| 阶段平衡 | 是否出现一侧排队而另一侧空闲？ |
| 网络代价 | KV 交接的 P95/P99、吞吐和实际字节数是否可控？ |
| 端到端体验 | TTFT 和总延迟的变化是否在业务允许范围内？ |
| 经济性与可靠性 | 每个有效请求的成本、错误率和故障恢复是否可接受？ |

**结论：固定两节点时，P/D 分离最值得争取的是“更稳定的流式输出”和“同 SLO 下更多请求”，而不是默认提高单请求速度或原始吞吐。只有测到 Prefill 干扰确实是主要问题，且隔离收益覆盖网络、排队和阶段配比的代价，才应优先采用分离。**

---

## 14. 异构 GPU：P/D 分离是否更值得，有哪些公开案例？

**异构 GPU 是值得重点评估 P/D 分离的场景之一。** 除了减少阶段间干扰，分离还允许根据 Prefill 和 Decode 的不同需求，把不同硬件分配给更适合的阶段，优化性能/成本或性能/功耗。但不能据此断言“新 GPU 做 P、旧 GPU 做 D 一定更好”。

本节区分三类证据：论文明确提出的异构配置、基于实机数据的集群仿真结果，以及针对固定两节点的工程建议。**下面的论文收益不是 H100+A100 双节点实测结果，也不是跨厂商 GPU 已可直接互通的证明。**

### 14.1 为什么异构 GPU 适合考虑阶段分离？

| 阶段 | 常见资源特征 | 选择 GPU 时重点测量 |
|---|---|---|
| Prefill | 一次处理多个输入 token，通常更偏计算密集 | 实际精度下的计算吞吐、算子性能、TTFT |
| Decode | 逐步生成 token，常受权重/KV 读取和显存容量影响 | 显存带宽、容量、目标 batch 下的 ITL、单位成本 |

因此可以组合“Prefill 性价比高的 GPU”和“Decode 性价比高的 GPU”，而不必让两个阶段使用相同型号或相同功耗配置：

```text
更适合 Prefill 的 GPU 节点池
           │
           └── Prefill ── KV Cache ──→ 更适合 Decode 的 GPU 节点池
```

关键是 **Decode 性价比更高**，不是必须使用更老、更弱的 GPU。某种 GPU 的算力提升与价格更适合 P；另一种 GPU 的显存容量、带宽或现有资源成本可能更适合 D。

**Decode 不是永远纯带宽受限。** 大 batch、MoE、长上下文等情况下，计算、注意力访问和通信也可能成为瓶颈；Prefill 也不总是纯计算受限。选型应基于目标模型、精度、长度分布和 SLO 下的实测，而不是只看硬件峰值 FLOPS 或代际。

### 14.2 明确的异构案例：Splitwise-HA

Splitwise §IV-D / Table V 明确研究了 **Splitwise-HA**：第一个字母代表 prompt（P）机器类型，第二个代表 token generation（D）机器类型。

| 项目 | 配置 |
|---|---|
| Prefill 机器池 | **DGX-H100** |
| Decode 机器池 | **DGX-A100** |
| 每台机器 | 8 张对应型号 GPU，机器内使用 8 路 TP |
| 设计目标 | 利用 H100 的 Prefill 性能，同时利用 A100 在论文目标 Decode 负载下的成本/功耗效率 |

```text
H100 节点池                         A100 节点池
┌──────────────────┐              ┌──────────────────┐
│ Prefill           │ ─ KV Cache → │ Decode            │
│ 处理输入 prompt   │   高速互连    │ 持续生成 token    │
└──────────────────┘              └──────────────────┘
```

**论文报告结果：**在 §V-C / Figure 17(a) 的 conversation trace、等功耗且吞吐优化的集群设计中，相比全 H100 的混部基线 Baseline-H100，**Splitwise-HA 吞吐达到 1.18×、成本降低 10%、功耗预算相同**。

必须同时保留以下限制：

1. 这是**基于实机测量的事件驱动集群仿真**，不是“1 台 H100 + 1 台 A100”的双机实测。
2. 对照是**异构分离集群 vs. 全 H100 混部集群**，不是固定同一套 H100+A100 硬件的 A/B 测试；不能据此单独证明异构分离一定胜过异构混部。
3. 机器数量与阶段比例由资源配置搜索决定，不能把结果套到固定 1P:1D。
4. Splitwise 包含 mixed pool，可在负载变化时调整机器角色；不能把完整方案收益全部归到绝对固定的阶段分工。
5. 成本、功耗和价格比例属于论文评估条件，不能当作当前 Azure SKU 价格或现代模型性能。

来源：[Splitwise §IV-D / Table V](https://arxiv.org/html/2311.18677v1#S4.SS4)、[§V-A 的仿真方法与 §V-C / Figure 17(a)](https://arxiv.org/html/2311.18677v1#S5)。

### 14.3 相关案例：Splitwise-HHcap，阶段使用不同功耗配置

Splitwise 还研究了 **Splitwise-HHcap**：

- P 使用正常功耗配置的 H100。
- D 使用功耗受限的 H100。

这**不是不同 GPU 型号的异构**，但体现相同原则：阶段分离允许独立配置硬件运行状态，不必为两个阶段支付相同的功耗预算。

§V-D / Figure 18(a) 的等吞吐、功耗优化集群评估报告：相比 Baseline-H100，Splitwise-HHcap 在**相同吞吐下，功耗预算降低 25%，成本和空间相同**。

这同样是集群仿真结果。论文的集群配置使用 provisioned power 口径，不能直接解释为实测每请求能耗降低 25%，也不能推出任意模型的 Decode 降功耗都不影响性能。

来源：[Splitwise §IV-D、§V-D / Figure 18(a)](https://arxiv.org/html/2311.18677v1#S5)。

### 14.4 现有一台 H100 节点加一台 A100 节点：公平对照怎么做？

假设每台节点都能独立承载完整模型和目标负载的 KV Cache，保持现有硬件不变：

| 方案 | H100 节点 | A100 节点 | 请求分配 |
|---|---|---|---|
| 异构混部基线 | P+D | P+D | 按各节点实测容量加权或动态路由 |
| 异构 P/D 候选 | P | D | 经 H100 完成 P，再交接到 A100 完成 D |

**混部不能简单固定 50:50 分流。** 两类 GPU 的处理能力不同，应合理调优容量感知路由和各自的 batching / TP；否则容易因慢节点过载而人为制造弱基线。H100→P、A100→D 是论文支持的候选方向，不是所有工作负载的预设最优答案。

重点比较：

- 相同 TTFT / ITL SLO 及达标比例下的 goodput。
- P95/P99 ITL、第二 token 间隔、端到端延迟。
- A100 Decode 是否成为瓶颈，H100 是否因背压而空闲。
- KV 交接耗时、实际字节数及网络利用率。
- 每个有效请求的成本，以及失败/超时率。

**固定两节点的主要风险是：H100 很快完成 P，但 A100 的 D 跟不上，整体被 Decode 容量限制。** 大规模集群可以增加 D 节点或调整阶段资源比例，固定两节点则没有这种余地；不能直接套用经过集群配比优化的论文收益。

如果模型无法装入 A100 节点、需要不同量化配置才能运行，或两侧 GPU 数不同，应显式记录资源与精度变化，并验证质量及 KV 兼容性，不能称为无其他变量的 A/B 测试。

### 14.5 异构环境必须额外验证的兼容性

| 检查项 | 原因 |
|---|---|
| 模型语义与精度 | 两侧必须能正确接续同一请求；不能随意混用不兼容的权重、量化或模型配置，需做输出正确性/质量验证 |
| KV dtype、布局与 connector | 确认 KV 格式、block 布局和传输后端兼容；必要的转换/重排会影响延迟，有些组合可能不支持 |
| TP 配置与 KV 分片 | 不同 TP 可能引入 fan-out、KV 复制、重排和额外通信 |
| 实际算子支持 | 同厂商不同代际 GPU 对精度、attention kernel、量化 kernel 的支持可能不同，不能只验证模型能加载 |
| 两侧网络与 GPU–NIC 路径 | H100 侧 400G 不代表整条路径 400G；慢端 NIC、PCIe、NUMA 或 CPU staging 都可能限制性能 |
| 阶段容量匹配 | 合理 P:D 数量比例更可能不是 1:1，需要按实际请求分布与 SLO 测量 |
| 跨厂商 GPU | NVIDIA+AMD 比 H100+A100 更复杂，不能默认 connector 支持跨 CUDA/ROCm GPU buffer 交接；需验证整个传输栈 |
| 运维与可用性 | 两侧镜像、驱动、故障恢复及容量规划需要分别管理；异构本身不会消除第 13 节的阶段单点风险 |

### 14.6 选型结论与证据边界

| 问题 | 结论 |
|---|---|
| 异构 P/D 是否值得评估？ | 是，尤其适合新旧 GPU 混合利用、按阶段优化成本/功耗 |
| 是否有明确的异构例子？ | 有，Splitwise-HA：H100 Prefill + A100 Decode |
| 1.18× 吞吐、成本降低 10% 是什么证据？ | 论文特定条件下的集群仿真，对比全 H100 混部基线，不是固定异构双机实测 |
| HHcap 是否是不同型号 GPU 的异构？ | 不是，是同型号不同功耗配置；相关收益不能混称为跨型号异构结果 |
| 固定 H100+A100 两节点是否一定获益？ | 不一定，应与容量感知的异构混部比较，特别检查 A100 Decode 瓶颈 |
| 是否证明任意 NVIDIA+AMD 组合可直接使用？ | 没有；跨运行时、KV 格式与 GPU 传输后端需要单独验证 |

**最终建议：把异构 P/D 作为按阶段配置硬件的优化候选，而不是默认优于异构混部的架构。以相同硬件、相同 SLO 下的 goodput 与成本作为验收依据，让硬件特长匹配阶段需求，并避免较慢的 Decode 或 KV 传输路径限制整个服务。**

---

## 15. 异构 P/D 对应的 Azure GPU SKU 组合

本节将第 14 节的异构思路映射到具体 Azure SKU。**这些是硬件角色的候选组合，不是已经验证的 Azure 异构 P/D 性能报告或部署支持矩阵。** SKU 规格来自 Azure 官方文档；没有检查特定订阅的配额、区域容量、实际价格或 AKS 支持情况。

**最接近 Splitwise-HA 的候选是 ND H100 v5 做 P + NDm A100 v4 做 D；如果更关注 Decode 的 KV 容量，可以评估 ND H100 v5 做 P + ND H200 v5 做 D。** 前提是实际跨节点 KV 数据路径满足要求。

> **Azure 特别注意：两个 SKU 都支持 InfiniBand，不代表它们之间自动具有可用的 RDMA 互连。** 跨 SKU、跨 VMSS、跨 AKS 节点池的网络支持和实际带宽必须单独确认。同一 VNet 或可用区不构成 IB 互通证明。

### 15.1 候选组合总览

| 场景 | Prefill SKU | Decode SKU | 单节点 GPU 配置 | 评估目的 |
|---|---|---|---|---|
| 复用 A100、接近 Splitwise-HA | `Standard_ND96isr_H100_v5` | `Standard_ND96amsr_A100_v4` | P：8×H100 80GB；D：8×A100 80GB | 利用 H100 的 P 性能，评估 A100 的 D 成本效率 |
| Decode 显存容量/带宽优先 | `Standard_ND96isr_H100_v5` | `Standard_ND96isr_H200_v5` | P：8×H100 80GB；D：8×H200 141GB | 为 D 提供更多 KV 空间和更高显存带宽 |
| 单卡级功能验证 | `Standard_NC40ads_H100_v5` | `Standard_NC24ads_A100_v4` | P：1×H100 NVL 94GB；D：1×A100 PCIe 80GB | 验证异构 KV 交接、正确性与调度，缩小机器规模 |
| 两卡级验证 | `Standard_NC80adis_H100_v5` | `Standard_NC48ads_A100_v4` | P：2×H100 NVL 94GB；D：2×A100 PCIe 80GB | 验证多 GPU 配置，容纳更大模型或更多 KV |

前两组偏高性能集群候选，后两组偏功能/小规模性能验证。**NC 与 ND 即使都使用 H100/A100，也不能视为相同计算形态或互连配置。** 不应将 ND 的 NVLink/IB 拓扑直接套用到 NC；TP 和传输布局应按实际设备重新验证。

### 15.2 组合 A：ND H100 → NDm A100，接近论文的新旧 GPU 复用思路

```text
P：Standard_ND96isr_H100_v5
   8 × H100 80GB
              │
              └── KV Cache ──→ D：Standard_ND96amsr_A100_v4
                                  8 × A100 80GB
```

适合优先评估的条件：

- 已有可用 A100 容量，希望继续利用，而不是将两个阶段全部迁到 H100。
- Prefill 更需要 H100 的计算能力，A100 能满足目标 Decode ITL 和并发。
- 实际价格、阶段比例和网络路径允许获得净成本收益。

主要风险是 A100 Decode 跟不上 H100 Prefill，使固定 1P:1D 失衡；另外，跨节点传输受慢端和实际网络路径限制。Splitwise 的集群仿真收益不能直接当作这两个 Azure SKU 的实测收益。

**不要混淆两个 A100 SKU：**

| Azure SKU | 单节点 GPU 配置 |
|---|---|
| `Standard_ND96asr_v4` | **8×A100 40GB** |
| `Standard_ND96amsr_A100_v4` | **8×A100 80GB** |

如果 D 要承载大量 KV Cache，通常先评估 80GB 的 NDm 型号；容量是否够用仍取决于权重、KV 精度、上下文和并发，不能只看总显存相加。

来源：[ND H100 v5](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/ndh100v5-series)、[NDm A100 v4（80GB）](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/ndma100v4-series)、[ND A100 v4（40GB）](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/ndasra100v4-series)。

### 15.3 组合 B：ND H100 → ND H200，强调 Decode 容量和带宽

```text
P：Standard_ND96isr_H100_v5       D：Standard_ND96isr_H200_v5
   8 × H100 80GB          ──→       8 × H200 141GB
```

**D 不一定应该使用更老的 GPU。** 显存更大、带宽更高的新 GPU，也可能更适合目标 Decode 负载。

Azure ND H200 v5 官方规格给出：

- 每 GPU **141GB HBM**、**4.8 TB/s 显存带宽**。
- 每 VM **8 张 H200**。
- 每 GPU **400 Gbps InfiniBand**，每 VM 聚合互连带宽 **3.2 Tbps**，支持 GPUDirect RDMA。

显存带宽与节点间网络带宽是不同指标；聚合 IB 带宽也不是单请求的保证吞吐。

值得评估的负载包括长上下文、高活跃序列数、Decode KV 容量受限，以及希望增加 D batch 同时保持 ITL 的场景。已有 H100 可以继续承担 P，而不是所有节点都升级为 H200。

这是**基于硬件特征的设计候选，不是本文已验证的 Azure 公开性能案例**。是否更划算，要与相同 H100+H200 硬件、合理容量感知路由的混部方案比较，不能只对比全 H100 或全 H200 配置。

来源：[ND H200 v5 官方规格](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/nd-h200-v5-series)。

### 15.4 组合 C：NC H100 → NC A100，优先用于功能验证

如果目标是先验证异构 connector、KV 格式、请求路由、取消和错误恢复，可以从单卡节点组合开始：

```text
Standard_NC40ads_H100_v5          Standard_NC24ads_A100_v4
1 × H100 NVL 94GB         ──→    1 × A100 PCIe 80GB
```

选择两侧都能容纳的模型、精度和上下文。需要更大容量时，可评估表中的两卡级配置，但必须检查实际 GPU 拓扑和 TP 开销。

**网络规格不能按 ND 的专用 InfiniBand 估算：**

| SKU | 官方普通网络带宽上限 |
|---|---:|
| `Standard_NC40ads_H100_v5` | 40 Gbps |
| `Standard_NC24ads_A100_v4` | 20 Gbps |
| `Standard_NC80adis_H100_v5` | 80 Gbps |
| `Standard_NC48ads_A100_v4` | 40 Gbps |

这些是 **VM 级、跨 NIC 聚合的带宽上限**，不是每 NIC 的带宽，不是保证吞吐，也不是 ND 的专用 IB 规格。单卡组合会受 A100 侧 20 Gbps 等因素限制；H100 侧网卡更快不会消除慢端限制。

因此，这类组合更适合小模型、小 KV 或低请求率的功能/性能验证，**不宜直接用来证明大模型长输入场景下的 RDMA P/D 性能优势**。若要研究普通网络下的收益边界，则应明确网络条件，并按第 12 节重新估算。

NC A100 官方页在本次核对时注明，新增 NC 系列容量目前投向 NCads H100 v5。该说明不等于所有现有 A100 容量立即不可用，但不能假定目标区域能随时新增分配；需查询具体区域、订阅和容量状态。

来源：[NC H100 v5](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/ncadsh100v5-series)、[NC A100 v4](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/nca100v4-series)。

### 15.5 AKS 部署：调度成功不等于 RDMA 互通

候选部署可能是：

```text
AKS
├── P 节点池：H100 SKU
└── D 节点池：A100 或 H200 SKU
```

节点标签、亲和性、taint/toleration 解决的是 Pod 分配问题，不会自动建立高速互连。Azure 官方 InfiniBand 配置文档明确将 VMSS 作为隔离边界：**标准 VMSS 型 AKS 的两个独立节点池，即使使用相同 H100 SKU，也不能通过普通配置开关获得跨 VMSS 的 IB 互通**。特殊支持方案需另行确认；推荐的单池双逻辑角色部署、软件栈与验收边界见第 15.7–15.11 节。

选型应先通过以下检查：

| 检查项 | 必须确认的内容 |
|---|---|
| 部署支持 | 目标 SKU 是否支持所选 AKS 节点池配置、区域和可用区；VM SKU 存在不等于 AKS 已支持该组合 |
| 异构 IB 支持 | 目标 SKU 与部署边界下是否支持实际 RDMA 互通；必要时向 Azure 确认支持范围 |
| Pod 数据路径 | RDMA 设备是否暴露，驱动/运行时是否兼容，KV connector 是否真正使用 GPU Direct |
| 实际网络性能 | GPU→GPU buffer / KV 传输吞吐、P95/P99 交接延迟及并发争用，而不只是 Pod IP `iperf` |
| SKU 容量与价格 | 订阅配额、目标区域可分配容量、容量预留和实际计费 |
| 模型与阶段容量 | 两侧能否容纳模型和 KV、量化/TP 配置是否兼容，D 是否成为瓶颈 |

如果目标异构 IB 路径不可用，只能走普通 VNet，就不能继续套用 200/400G RDMA 假设。应重新计算 KV 交接成本，必要时选择不同拓扑或保留容量感知的异构混部。

### 15.6 选型建议与结论

| 目标 | 优先评估的组合 | 首要验证 |
|---|---|---|
| Splitwise 式新旧 GPU 复用 | ND H100 + NDm A100 80GB | 异构 IB 互通、A100 Decode 容量、实际成本 |
| 长上下文、高并发 Decode | ND H100 + ND H200 | KV 容量、ITL/goodput、网络与价格 |
| 先把异构功能跑通 | NC H100 + NC A100 | 模型/connector 兼容、普通网络交接开销 |

所有性能比较都应固定实际硬件集合，并将合理调优、容量感知路由的异构混部作为对照。对于固定两节点，尤其需要确认 1P:1D 是否匹配请求分布；不能直接套用多节点配比优化的论文收益。

**Azure 选型的第一道门槛不是 GPU 名称怎么搭配，而是这两个具体 SKU 在目标部署中能否获得满足 KV 交接要求的数据路径。确认这一点后，再以同硬件、同 SLO 下的 goodput 和成本判断是否采用异构 P/D。**

### 15.7 两个池都使用同一个 H100 SKU，能否跨池走 InfiniBand？

**按当前公开支持的标准 VMSS 型 AKS 部署方式，不能通过创建两个相同 SKU 的节点池或打开普通网络配置开关，使它们跨 VMSS 通过 InfiniBand 互通。相同 SKU 不等于同一个 IB 隔离域。** 本节讨论常规 AKS/VMSS 配置，不将结论扩大到未经确认的特殊部署方案。

Azure 的 [InfiniBand 配置文档：Cluster configuration options](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/high-performance-compute/setup-infiniband#cluster-configuration-options) 明确说明：

> “VMSS serves as the isolation boundary … instances in different VMSSs remain isolated from each other.”

文档同时要求 VMSS 内满足相应的 placement 条件。对于两个分别由独立 VMSS 承载的 AKS 节点池，拓扑为：

```text
同一个 AKS 集群 / VNet
├── H100 Prefill node pool → VMSS A → IB 隔离域 A
│   ├── H100 node
│   └── H100 node
└── H100 Decode node pool  → VMSS B → IB 隔离域 B
    ├── H100 node
    └── H100 node

A ↔ B：可通过普通 VNet 通信，不因此获得跨 VMSS 的 IB 数据路径
```

| 配置或条件 | 能否据此保证两个独立 VMSS 的 IB 互通？ |
|---|---|
| 两个池都用 `Standard_ND96isr_H100_v5` | 不能，型号相同不改变隔离边界 |
| 同一 VNet、subnet、可用区 | 不能，普通网络连通不等于 IB fabric 连通 |
| 同一个 Proximity Placement Group | 不能，放置邻近不等于合并 IB 隔离域 |
| 开启 Accelerated Networking | 不能，以太网加速不等于建立 InfiniBand 路径 |
| 安装 RDMA device plugin、Network Operator 或 managed DRANET | 不能，驱动和设备暴露不改变底层 IB 隔离边界 |
| Pod 使用 `hostNetwork: true` | 不能，使用宿主机网络不改变 VMSS 的 IB 边界 |

H100→A100、H100→H200 的两个独立 VMSS 池同样不能仅凭两侧 SKU 支持 IB 就推断可互通。需要特殊跨池支持时，应先向 Azure GPU/HPC 团队确认可支持的 fabric、placement 和生命周期方案；**不要自行修改 AKS 管理的 VMSS 来尝试绕过该边界**。

### 15.8 推荐方案：一个 H100 物理节点池，两个 P/D 逻辑角色

如果跨节点 KV 传输必须使用 IB，优先考虑 **同一个 H100 node pool / 同一个 VMSS，在 Kubernetes 工作负载层区分 Prefill 和 Decode**：

```text
AKS
└── H100 node pool / 一个 VMSS / 经验证的 IB 部署
    ├── H100 nodes：Prefill workers
    └── H100 nodes：Decode workers
                    ↕ GPUDirect RDMA / InfiniBand
```

这里的“一个池”是推荐部署边界，**不是只要处于一个 node pool 就保证 IB 端到端可用**。仍需确认实际 VMSS placement/IB 域、区域与 SKU 支持、驱动、容器设备分配及实际传输。

| 管理维度 | 推荐处理方式 |
|---|---|
| P/D 角色分离 | 使用节点标签和 required node affinity；需要专用节点时结合 taint/toleration |
| P/D 工作负载扩缩容 | 两侧工作负载分别调整副本数，受各自可调度 GPU 容量约束 |
| GPU 节点扩缩容 | 共享一个 AKS node pool 的容量与生命周期，不再是两个独立的 VMSS 缩放边界 |
| 节点替换和扩容 | 自动维护新增节点的角色标签/taint；不能只手工标记一次现有节点 |
| GPU 资源分配 | 同时检查每 Pod GPU requests、TP、模型与 KV 显存，不用节点标签替代设备分配 |
| KAITO 等上层控制器 | 必须确认调度约束确实传给最终 Pod，且自动供给不会把节点创建到另一个 VMSS 或独立 VM；控制器对象属于同一逻辑组不是 IB 证明 |

**区分三个概念：P/D Deployment 或 Workspace 的逻辑分离、AKS node pool 的节点生命周期边界、Azure IB 的物理网络边界。它们不必一一对应。** 本节不是 KAITO `InferenceSet`/`Workspace` 配置支持的声明，具体 CRD 字段和节点供给行为应按所用版本另行核对。

### 15.9 managed DRANET 解决什么，不解决什么？

按核对时的 [AKS managed DRANET 官方文档](https://learn.microsoft.com/en-us/azure/aks/managed-support-for-dranet)，AKS 可以在节点池级管理 RDMA 网络驱动，并通过 Kubernetes DRA 将网络设备分配给 Pod。文档列出的主要条件包括 Kubernetes 1.35+、Azure CLI 2.91.0+、Linux 和支持 RDMA 的 VM SKU；不支持 NAP 或 BYO CNI，不能让多个 Operator 同时管理相同 RDMA 设备。

以下是**已有符合条件的 VMSS 型 AKS 集群**添加一个共享 H100 池的配置示意；运行前需核对 SKU/区域支持、配额、可分配容量及 placement。本文没有执行资源创建，也没有以此证明 IB 实测已通过。

```bash
az aks nodepool add \
  --resource-group "<resource-group>" \
  --cluster-name "<cluster-name>" \
  --name h100pd \
  --mode User \
  --node-vm-size Standard_ND96isr_H100_v5 \
  --node-count 2 \
  --labels workload=pd \
  --node-taints nvidia.com/gpu=present:NoSchedule \
  --enable-managed-dranet
```

还需要配置 GPU 资源暴露、Pod 的 GPU requests 与 toleration、DRANET 的 `ResourceClaimTemplate`/设备申请、推理框架和 KV connector。**`--enable-managed-dranet` 不是跨 VMSS IB 组网开关，也不等于自动为每个推理 Pod 分配好了 RDMA NIC。**

### 15.10 若保留两个池，只走普通网络，如何重新估算？

以第 15.2 节的 ND H100→NDm A100 为例，官方规格列出的**普通 VM 网络聚合上限**分别为 H100 侧 80 Gbps、A100 侧 24 Gbps。这与 ND GPU 专用 IB 是不同网络路径；A100 侧 24 Gbps 约为 3 GB/s 理论字节速率，实际有效吞吐还受协议、并发与其他流量影响。

```text
单次 KV 传输时间下限 ≈ 实际需要传输的 KV 字节数 / 实际有效吞吐
```

- H100 普通网卡更快，不会消除 A100 侧的带宽上限。
- 两个 H100 池的普通网络规格也不能按每 GPU 400 Gbps、整机 3.2 Tbps 的 IB 数字估算。
- 长上下文和高并发会同时增加 KV 容量、传输时间和排队；应按第 12 节验证同一 SLO 下的 goodput。
- 两侧都能完成模型推理不代表 KV 格式、dtype、TP 分片和 connector 相互兼容，仍需端到端正确性验证。

因此：**IB 是硬约束时，优先验证单池双逻辑角色；异构 GPU 或独立节点池生命周期是硬约束时，先评估普通网络能否满足 KV 交接预算，再决定是否采用该 P/D 拓扑。**

### 15.11 IB 验收清单：不以调度成功代替数据路径证明

- [ ] 核对节点的 `spec.providerID` 和 Azure VMSS 实际配置，确认底层资源与 placement/隔离域，而不只看 node pool 标签。
- [ ] 检查驱动及 `ibv_devinfo` / `rdma link`；设备存在只是前置条件，不是跨节点连通证明。
- [ ] 确认 Pod 实际获得 GPU 与 RDMA NIC，GPU/NIC 对齐符合所选传输栈要求。
- [ ] 运行跨节点 RDMA 带宽/延迟测试，再运行 GPU buffer 或实际 KV-cache 传输测试；Pod IP `iperf` 不能替代 IB 测试。
- [ ] 从 UCX/NIXL/NCCL 或所用 connector 的日志/指标确认实际 transport，没有静默回退到 Socket/TCP；NCCL 测试也不能代替未使用 NCCL 的 KV connector 验证。
- [ ] 测量并发 KV 传输及 TP/EP 等流量争用下的吞吐和 P95/P99 延迟，不仅测单连接峰值。
- [ ] 节点扩容、升级和替换后重新验证角色放置与 IB 路径，避免原始节点通过但新增节点不满足条件。

核对日期：2026-12-24。以上是官方边界与部署建议，**不是已在本订阅部署并测得的性能结果**。

---

## 16. 参考资料

1. [原始测试博客：Topology as an End-to-End Contract](https://llm-d.ai/blog/topology-as-an-end-to-end-contract)。测试配置、负载、传输和拓扑优化结果来自此文。
2. [llm-d P/D guide（固定提交）](https://github.com/llm-d/llm-d/blob/2a8f75d38623e370922a0008e56b067d906c291a/guides/pd-disaggregation/README.md)。包含默认 1P TP1 + 1D TP4、部署流程与 connector 说明。
3. [GPU/vLLM DisaggregatedSet 配置（固定提交）](https://github.com/llm-d/llm-d/blob/2a8f75d38623e370922a0008e56b067d906c291a/guides/pd-disaggregation/modelserver/gpu/vllm/base/disaggregatedset.yaml)。本文 YAML 关键字段的来源。
4. [P/D 架构说明（固定提交）](https://github.com/llm-d/llm-d/blob/2a8f75d38623e370922a0008e56b067d906c291a/docs/architecture/disaggregation/pd-disaggregation.md)。请求流程、路由和 KV 传输机制。
5. [本仓库：开源 P/D 与自动扩缩容对比](./oss-autoscaling-comparison.md)。本文所补充的 benchmark 汇总。
6. [Dynamo gpt-oss-120b recipe 与单节点结果（固定提交）](https://github.com/ai-dynamo/dynamo/blob/45c1e13bb79853b7c247cafb923d947e3f783da1/recipes/gpt-oss-120b/README.md#performance-results)。8×B200 / 8×H200 的 aggregated 与 P/D 配置及合成接受率吞吐代理结果。
7. [Dynamo 单节点测试方法与限制（固定提交）](https://github.com/ai-dynamo/dynamo/blob/45c1e13bb79853b7c247cafb923d947e3f783da1/recipes/gpt-oss-120b/perf/README.md)。Trace、CPU KV offload、超长请求拒绝、并发扫描及结果采集说明。
8. [AMD/vLLM MORI-IO 单节点 P/D 报告](https://vllm.ai/blog/2026-04-07-moriio-kv-connector)。8×MI300X、Qwen3-235B-A22B-FP8、同 GPU 预算的 SLO 达标对照及附录参数。
9. [DistServe 论文 v2](https://arxiv.org/html/2401.09670v2#S6.SS2)。§6.2 / Figure 9 的 OPT-66B 每 GPU goodput 与 SLO 对照。
10. [DistServe 官方复现指南](https://github.com/LLMServe/DistServe/blob/main/evaluation/docs/README-AE.md#full-evaluation)。明确一台 8×A100 机器可复现 OPT-13B / OPT-66B 实验。
11. [DistServe 启动配置](https://github.com/LLMServe/DistServe/blob/main/evaluation/2-benchmark-serving/2-start-api-server.py)。P/D 与 vLLM 的 TP/PP 和 GPU 数口径。
12. [Revisiting Disaggregated Large Language Model Serving for Performance and Energy Implications，v1](https://arxiv.org/html/2601.08833v1)。单节点 2×A100、同资源混部基线、KV 传输路径和能耗研究。
13. [semi-PD 论文 v1](https://arxiv.org/html/2504.19867v1)。SM 级计算分离与统一存储，不能直接等同于不同 GPU 的传统 P/D。
14. [SGLang 大规模 PD + EP 报告](https://www.lmsys.org/blog/2025-05-05-large-scale-ep/)。12 节点 / 96×H100 的 per-node 数据不属于单节点独立测试。

15. [Mooncake / SGLang P/D 性能报告](https://kvcache-ai.github.io/Mooncake/performance/sglang/sglang-benchmark-results-v1.html)。两个 A10 节点的混部对照，以及独立的双 H20 节点 KV 传输微基准。
16. [llm-d v0.2 性能报告](https://llm-d.ai/blog/llm-d-v0.2-our-first-well-lit-paths)。Llama-Scout、双 8×H200 节点、相同 16 GPU 预算下的混部与 P/D Pareto 曲线。
17. [Dynamo 0.4 性能报告](https://developer.nvidia.com/blog/dynamo-0-4-delivers-4x-faster-performance-slo-based-autoscaling-and-real-time-observability/)。DeepSeek-R1 671B、64×GB200 的 2.5× 每 GPU 吞吐结果；物理节点数未披露，需区别同文其他模型与预测示例。

18. [Splitwise 论文 v1](https://arxiv.org/html/2311.18677v1)。§IV-D / Figure 12 的集群配置示例、§V-A / §V-B 的双机实测，以及 §V-C / §V-D 的集群仿真。
19. [DistServe 论文 v2 附录 B](https://arxiv.org/html/2401.09670v2#A2)。P / D 的 TP、PP 与每实例 GPU 数；结合 §4.2、§6.1–§6.2 解读，不将 GPU 配置直接等同于独占物理节点数。

20. [Azure ND-H100-v5 官方规格](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/ndh100v5-series)。每 GPU 400 Gbps InfiniBand、每 VM 3.2 Tbps、GPUDirect RDMA，以及独立的普通 VM 网络规格。
21. [NVIDIA Inference Xfer Library（NIXL）](https://github.com/ai-dynamo/nixl)。GPU 数据传输后端、UCX 及 NIXLBench / KVBench 文档入口。

22. [Azure NDm A100 v4（80GB）](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/ndma100v4-series)。`Standard_ND96amsr_A100_v4` 的 GPU 与 VM 规格。
23. [Azure ND A100 v4（40GB）](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/ndasra100v4-series)。`Standard_ND96asr_v4`，注意与 80GB 型号区别。
24. [Azure ND H200 v5](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/nd-h200-v5-series)。`Standard_ND96isr_H200_v5` 的 8×H200、显存及 IB 规格。
25. [Azure NC H100 v5](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/ncadsh100v5-series)。H100 NVL 单卡/双卡配置与普通网络带宽上限。
26. [Azure NC A100 v4](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/nca100v4-series)。A100 PCIe 配置、普通网络带宽及新增容量说明。

27. [Azure InfiniBand 配置与集群边界](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/high-performance-compute/setup-infiniband#cluster-configuration-options)。VMSS 隔离、placement 条件，以及不同 VMSS 之间不互通的标准部署边界。
28. [AKS managed DRANET](https://learn.microsoft.com/en-us/azure/aks/managed-support-for-dranet)。版本要求、节点池级驱动管理、DRA 设备分配及支持限制；不是跨 VMSS IB 组网能力。
