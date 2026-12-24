# Dynamo 与 llm-d 扩缩容机制及 Metrics 分析

本文从源码与部署 manifests 分析 NVIDIA Dynamo Planner 和 llm-d 的扩容、缩容、保持不变、具体 metrics 与采集链路，以及 Kubernetes 执行路径。重点讨论 Prefill/Decode 分离部署（disagg），同时说明聚合部署（agg）与不同控制方案。

**阅读导航**：第 1～10 节保留 Dynamo 分析；第 11 节分析 llm-d（KEDA/EPP、PD token-aware、uncached-concurrency、SLO-aware）；第 12 节对比两者；第 13 节列出固定版本源码。

> **Dynamo 版本范围**：第 1～10 节依据 Dynamo 源码快照 [`c3420db28514c60335e7bb1dc514f084bf2c51c3`](https://github.com/ai-dynamo/dynamo/tree/c3420db28514c60335e7bb1dc514f084bf2c51c3)，不是对所有 release 的统一描述。实际部署应核对对应版本的代码和配置。文中数字示例用于解释决策条件，不是实测性能数据或容量承诺。

## 1. 核心结论

Dynamo Planner 不是单一的 GPU 利用率阈值 autoscaler，其决策可以概括为：

- **扩容**：由当前拥塞反馈，或预测的吞吐容量需求推动。
- **缩容**：当前有余量还不够，需要检查负载合并后是否仍然安全。
- **保持**：吞吐副本下限、GPU 预算、数据质量和生命周期状态都可能阻止扩缩容。
- **执行**：调整推理服务的副本目标，再由 Operator/Kubernetes reconcile；副本目标变化不等于容量即时可用，也不等于直接扩缩 AKS 节点池。

需要特别区分两点：

1. SLA 快速扩容检查的是**所有有效预测值是否超标**，不是某个 worker 超标就一定扩容。
2. 吞吐回路与负载回路同时开启时，前者提供副本数下限，后者结合该下限形成动作，并非两套控制器无约束地分别写 replicas。

## 2. 两条控制回路及默认配置

| 回路 | 输入 | 主要作用 | 默认检查周期 |
| --- | --- | --- | --- |
| Load-based | ForwardPassMetrics（FPM）、队列、KV 负载、性能模型 | 快速处理拥塞与空闲 | 5 秒 |
| Throughput-based | 流量预测、输入/输出长度、单副本容量估计 | 计算承载预测流量需要多少副本 | 180 秒 |

源码中的 SLA 默认配置如下，部署配置可以覆盖它们：[1]

| 配置 | 默认值 | 含义 |
| --- | --- | --- |
| `enable_throughput_scaling` | `True` | 默认开启吞吐回路 |
| `enable_load_scaling` | `False` | 快速负载回路需要显式开启 |
| `load_adjustment_interval_seconds` | `5` | 负载检查周期，也控制吞吐模型的实时 FPM 调优频率 |
| `throughput_adjustment_interval_seconds` | `180` | 吞吐调整周期 |
| `load_scaling_down_sensitivity` | `80` | 缩容安全余量参数，计算时除以 100 |
| `load_min_observations` | `5` | 模型冷启动的观测数量门槛 |
| `max_throughput_scaling_replicas` | `8` | 吞吐回路每次观测、每个组件的普通副本变化上限 |
| `min_endpoint` | `1` | 通用最小副本数，可被角色专属值覆盖 |
| `max_gpu_budget` | `8` | GPU 预算上限，不是副本数上限 |
| `min_gpu_budget` | `-1` | 默认不设置 GPU 预算下限 |
| `ttft_ms` / `itl_ms` | `500` / `50` | 默认 SLA 参数，单位 ms |
| `advisory` | `False` | 为 True 时计算、记录决策但不执行扩缩容 |

**5 秒是检查周期，不是新 GPU 容量就绪时间。** 模型加载、Pod 调度、GPU 节点供给和 readiness 都会影响实际生效时间。

两条回路同时开启时，可概括为：

```text
Throughput-based
  └─ 计算 Prefill / Decode 的副本数下限

Load-based
  └─ 根据实时负载形成原始目标
       └─ 应用吞吐下限和最小副本数
            └─ 检查 GPU 预算、pending startup 和部署状态
                 └─ 形成可执行目标
```

这是概念流程，不代表所有代码分支都能在数据缺失或部署未稳定时继续执行。

## 3. 扩容场景

### 3.1 Prefill 普遍拥塞：预测 TTFT 超标

SLA 模式根据 FPM 和性能模型估算各组的 TTFT；`_scale_decision` 的扩容条件是：[2]

```text
所有有效 TTFT 预测值 > TTFT SLA
→ 原始扩容目标为 N + 1
```

其中 N 是当前 ready worker 数。关键细节：

- 使用的是**模型预测值**，不是直接拿端到端 P99 TTFT 做阈值比较。
- 必须是**所有有效预测值**都超标，不能把它简化成 `max(TTFT) > SLA`。
- 比较是严格的 `>`；等于 SLA 不触发这个扩容分支。
- “所有有效预测值”不应被夸大为“保证每个物理 worker 都得到了有效预测”。
- `N + 1` 是原始负载目标，最终目标仍可能被下限、预算和生命周期保护调整或阻止。

例如 TTFT SLA 为 500 ms：

| 两个 Prefill 的有效预测值 | 此快速扩容分支 |
| --- | --- |
| 550 ms、650 ms | 触发：2 → 3 |
| 650 ms、300 ms | 不触发 |
| 500 ms、650 ms | 不触发 |

**工程含义**：单个热点 worker 不一定能触发 SLA 快速扩容。需要同时检查路由、请求分布和吞吐回路；“这个分支不扩容”也不代表其他分支一定不会抬高副本目标。

### 3.2 Decode 普遍拥塞：预测 ITL 超标

Decode 使用 scheduled 和 queued decode 负载预测 ITL，并通过 `accept_length` 修正 speculative decoding 的每 token 延迟。[2]

```text
所有有效 ITL 预测值 > ITL SLA
→ 原始扩容目标为 N + 1
```

例如 ITL SLA 为 50 ms，两个 Decode 的预测值为 55、60 ms，则原始目标从 2 变成 3。

Prefill 和 Decode 分别产生目标，因此 disagg 可以只扩 P、只扩 D，或两侧同时扩。但两侧最终共同受部署 GPU 预算约束。

### 3.3 未来吞吐需求增加：按容量计算副本数

吞吐回路计算承载预测请求速率所需的副本数：[3]

```text
N_P = ceil(预测请求速率 / Prefill 单副本容量)
N_D = ceil(预测请求速率 / Decode 单副本容量)
```

单副本容量来自性能模型，结合输入/输出长度、目标 SLA，以及适用的缓存命中率、speculative decoding 信息。容量估计不是简单的历史平均 QPS。

示例，暂不考虑预算等限制：

```text
预测需求：100 req/s
Prefill 单副本容量：25 req/s → 需要 4P
Decode 单副本容量：20 req/s  → 需要 5D
```

执行方式取决于配置：

- **只开吞吐回路**：直接生成扩缩容目标。
- **两条回路都开**：设置 P/D 副本下限，由负载回路结合其他约束形成动作。

因此，**当前延迟尚未超标，也可能因为预测容量不足而扩容**。

吞吐回路默认每次观测对每个组件的普通副本变化最多为 8 个。显式最小副本数恢复是例外，不能把该上限理解为所有情况下的硬限制。

模型求得容量不等于 SLA 的硬保证：代码对某些容量估计不满足 SLA 的情况记录 warning，不能据此宣称输出的副本数一定满足端到端 SLA。

### 3.4 配置下限恢复

即使负载没有提出扩容，以下条件也可能抬高目标：[2][4]

- `min_endpoint` 或角色专属最小副本数提高。
- 当前容量低于已计算出的吞吐副本下限。

这是**配置/容量下限驱动的恢复**，不要求当前请求已经变慢。是否能执行仍取决于数据路径、部署状态和预算可行性。

## 4. 缩容场景

### 4.1 Prefill：检查缩容后的排队时间预算

非空闲的 SLA 模型路径不是“当前 TTFT 低于 SLA 就缩容”，而是先模拟 `N → N−1`，使用合并系数：[2]

```text
k = N / (N−1)    # N > 1
```

按 k 放大队列负载，重新预测缩容后的 TTFT。

定义：

- `T_own`：新请求自身的计算时间，即零排队情况下的预测值。
- `T_post`：负载合并后的预测 TTFT。
- `s`：缩容敏感度，默认 `0.8`。

缩容检查要求：

```text
queue_budget = (TTFT_SLA − T_own) × s
queue_budget > 0
T_post − T_own < queue_budget
```

即：**先扣掉请求自身不可避免的计算时间，再判断剩余排队预算是否充足。** 各组的安全检查需要通过；无法得到必要预测也不能乐观地视为安全。

示例：

```text
TTFT SLA        = 500 ms
T_own           = 100 ms
sensitivity     = 0.8
允许的排队贡献 = (500−100)×0.8 = 320 ms
```

| 缩容后预测 TTFT | 排队贡献 | 此安全检查 |
| --- | --- | --- |
| 350 ms | 250 ms | 通过 |
| 450 ms | 350 ms | 拒绝缩容 |

第二种情况虽然仍低于 500 ms SLA，但安全余量不足，因此拒绝缩容。如果 `T_own` 已耗尽 SLA 预算，也拒绝缩容。

通过该检查并不等于最终一定缩容，还需要通过副本下限、预算和生命周期等约束。

### 4.2 Decode：同时检查 KV 容量与 ITL

Decode 同样模拟 `N → N−1`，但需要两道安全检查：[2]

**第一道：KV 容量可行性。** 在 KV 上限可用时：

```text
post_kv = int((scheduled_decode_kv + queued_decode_kv) × k)
post_kv < max_kv_tokens
```

达到或超过 KV 容量上限会拒绝缩容，因为可能进入排队、block eviction 等非线性状态，不能继续按正常性能模型乐观估算。

**第二道：ITL 安全余量。**

```text
缩容后预测 ITL（经过 accept_length 修正） < ITL_SLA × s
```

例如 ITL SLA 为 50 ms、敏感度为 0.8：

| 合并后的状态 | 此安全检查 |
| --- | --- |
| ITL 38 ms，KV 仍可容纳 | 通过 |
| ITL 45 ms，KV 仍可容纳 | 拒绝；虽然没超 SLA，但没有足够余量 |
| ITL 很低，但 KV 达到或超过容量 | 拒绝；容量检查不通过 |

这解释了为什么 **2 → 1 尤其谨慎**：合并系数是 2，比 10 → 9 的约 1.11 大得多。当前两副本都不忙，不意味着一个副本接下全部负载后仍然安全。

### 4.3 完全空闲：逐步回收，但保留发布者

SLA 模式有一个先于常规模型判断的 idle 分支：当收到的 FPM 全部为空闲状态时，原始目标为：[2]

```text
max(1, 角色最小副本数, N−1)
```

因此：

- 可逐步回收空闲副本。
- 这一 FPM 驱动路径不会将最后一个副本缩到零。
- 原始目标仍需经过吞吐下限和预算等后续约束。

代码明确指出：最后一个 FPM 发布者退出后，这条路径无法自行唤醒池。**不能由此宣称这些内置路径具备完整的 scale-to-zero/wake-from-zero 闭环**；零副本恢复需要另行核对具体集成。

### 4.4 预测吞吐下降

若只开启吞吐回路，预测需求下降可直接产生较低副本目标，受单次变化限制和其他保护约束。[3]

若两条回路同时开启：

```text
预测吞吐需求下降
  → 吞吐副本下限下降
    → 给负载回路缩容留下空间
      → 仍需通过 TTFT / ITL / KV 合并负载检查
```

**下限下降不等于立即缩容。** 相反，若下限尚未下降，即使实时负载已经很低，负载回路也可能无法继续回收副本。

## 5. 决策组合与约束

### 5.1 有扩缩容意图，为什么最终不动？

| 场景 | 影响 |
| --- | --- |
| 仅部分有效延迟预测超标 | SLA 快速扩容的 ALL 条件不成立 |
| 当前延迟低，但合并后延迟/KV 不安全 | 拒绝缩容，可能记录 `scale_down_refused_consolidation` |
| 负载回路想缩，但吞吐下限较高 | 缩容受限，可能记录 `scale_down_capped_by_throughput` |
| 没有 FPM | 相关负载路径没有可用信号，记录 `no_fpm_data` |
| 模型样本不足 | 相关预测决策不能正常生成，记录 `insufficient_data` 或 `model_not_ready` |
| 必要引擎元数据缺失 | 相关路径被跳过或保持，记录 `missing_engine_metadata` |
| FPM worker 数与 inventory 不一致 | 避免使用不一致视图，记录 `worker_count_mismatch` |
| 扩缩容、drain 或 rollout 尚未稳定 | 通常只观测，不继续叠加操作 |
| 存在 pending startup 容量 | 阻止继续叠加扩容；满足条件时允许撤销多余启动容量 |
| 达到 GPU 上限，或缩容触及 GPU 下限 | 目标被限制或保持 |
| `advisory=True` | 只计算和记录决策，不执行 |

数据缺失的处理依具体分支而异，不能一概写成“任何数据不足都冻结全部逻辑”；部分路径仍然处理显式的配置下限。

在 disagg 吞吐回路中，如果 P/D 任一侧的容量模型不能完成估算，会先将两侧回退到当前数量，不能用另一侧的局部结果贸然调整；另一侧的诊断可能是 `partner_not_ready`。之后仍有配置下限等处理。[3]

### 5.2 Pending startup 不等于正在服务的容量

需要区分：

```text
ready workers   = 已经就绪的服务容量
pending startup = 正在启动、尚未就绪的容量
```

源码专门区分这两类状态：[2][3][4]

- 防止尚未就绪的扩容反复触发更多扩容。
- 满足检查时，可取消已经不再需要的启动容量。
- 不能把“没有有效模型信号”误当成取消 pending 的理由。
- 撤销尚未 Ready 的副本，与移除正在服务的 worker，是不同的缩容场景。

### 5.3 Prefill 和 Decode 可以反向调整吗？

可以。disagg 的原始负载目标可以是：

```text
Prefill 更忙 → P 增加
Decode 更闲  → D 减少
```

但不能据此认为 Planner 会无条件“牺牲另一侧”来给热点侧腾 GPU。当前实现存在**保持决策方向的预算保护**；普通扩容信号不等于自动提名另一侧作为缩容供给方。显式最小副本数恢复则有专门的预算重分配处理。[4]

### 5.4 GPU 预算不等于副本数预算

```text
总 GPU 数 = P 副本数 × 每个 P 副本的 GPU 成本
          + D 副本数 × 每个 D 副本的 GPU 成本
```

一个副本可能使用多张 GPU。因此，“加一个 P、减一个 D”不一定保持 GPU 总量不变。

预算需要综合考虑：

- P/D 每副本 GPU 成本。
- `max_gpu_budget`。
- 可选的 `min_gpu_budget`。
- P/D 各自最小副本数。
- 当前副本数及原始决策方向。

吞吐下限首先受 GPU 上限约束；GPU 下限不是业务需求，不能简单用它抬高并持久化吞吐需求下限。完整预算保护在形成实际动作时继续应用。[4]

## 6. 聚合部署与非 SLA 模式

### 6.1 聚合部署（agg）

聚合部署中同一个池承担 Prefill 和 Decode，因此两个信号需要合并决策：[2]

- TTFT 或 ITL 任一侧产生扩容目标，可推动共享池扩容。
- 通常需要两侧都支持缩容，才能缩共享池。
- 存在 Prefill 信号缺失时允许 Decode 单侧缩容的分支。
- **明确的安全检查拒绝不能被当成信号缺失绕过**：实现会保留“保持当前数量”的结果，避免错误触发单侧缩容。

合并负载预测还需考虑 P/D 相互影响：

- Prefill 检查不仅放大 prefill 队列，也考虑合并后的 decode 负载。
- Decode 的合并 KV 检查考虑 scheduled decode KV、queued decode KV，以及未来会形成 decode KV 压力的 queued prefill tokens。

因此，不能简单把 disagg 的两个独立副本池公式直接套到 agg 上。

### 6.2 非 SLA 模式（Easy/load）

非 SLA 模式使用队列或 KV 负载阈值，其基本形态与 SLA 模式不同：[2]

```text
任意 engine 达到对应扩容条件
  → 扩容

所有 engine 满足对应缩容条件
  → 再检查合并负载是否会立即重新触发扩容
```

主要信号包括：

- Prefill 排队 token 数，或其相对 context length 的比值。
- Decode 的 `(scheduled KV + queued KV) / max_kv_tokens`。

不同模式对 `>`、`>=`、`<`、`<=` 的使用有所区别，不能把边界条件统一替换成一个比较符号。

**重要区别：SLA 快速扩容看 ALL，而 Easy/load 扩容看 ANY。** 所以“Dynamo 某个 worker 忙就扩容”不是适用于所有模式的描述。

## 7. Kubernetes 执行路径

当前 Kubernetes connector 根据组件声明选择副本权威来源和写入目标：[5]

```text
Planner 形成目标
  ↓
检查资源状态、写入归属和并发保护
  ↓
组件是否声明 scalingAdapter？
  ├─ 是：更新 Scaling Adapter 的副本目标
  └─ 否：直接更新 DGD 的组件副本数
  ↓
Operator / Kubernetes reconcile
  ↓
实际容量变化并达到 Ready
```

源码对应方法：

- `_authoritative_replica_state`：确定从 DGD 还是 Scaling Adapter 获取权威副本目标。
- `_write_preflighted_replica_target`：沿同一权威路径写回。

因此，“所有扩缩容都必须经过 Scaling Adapter”不适用于这份实现。是否使用该路径取决于组件的声明。

这里讨论的是推理服务副本控制，不是直接修改 AKS 节点池。底层 GPU 节点是否需要扩容、是否有配额、是否能及时提供容量，属于另一层基础设施问题。

同样，目标副本数减少只说明容量目标发生变化，不能仅凭 Planner 的负载合并模型就断言具体版本具备透明请求迁移、KV 迁移或无损 drain 能力；需要单独核对 worker、Operator 和后端实现。

## 8. 场景速查

| 场景 | 可能动作 | 关键限制 |
| --- | --- | --- |
| 全部有效 Prefill TTFT 预测超 SLA | P 原始目标 +1 | 负载回路需开启；预算、pending、部署状态 |
| 全部有效 Decode ITL 预测超 SLA | D 原始目标 +1 | 同上，且 ITL 经过 accept length 修正 |
| 仅一个 worker 延迟超 SLA | 不满足 SLA 快速扩容条件 | 其他回路仍可能扩容；应排查热点和路由 |
| 预测流量增长 | 吞吐目标或下限增加 | 单副本容量估计、单次变化限制、GPU 预算 |
| 当前低负载，合并后仍安全 | 负载回路可缩容 | TTFT/ITL/KV、吞吐下限及配置下限 |
| 当前低负载，但合并后不安全 | 保持 | 避免缩后立即再扩 |
| 全部 FPM 空闲 | 原始目标逐步减少 | 保留至少一个发布者，后续下限仍有效 |
| 预测流量下降 | 吞吐目标或下限下降 | 双回路模式下仍需负载回路允许缩容 |
| 扩容尚未 Ready | 通常不继续叠加扩容 | 可在满足条件时撤销多余 pending |
| P 忙、D 闲 | 可能 P 扩、D 缩 | 副本 GPU 成本和保持方向的预算保护 |
| 配置下限提高 | 可能恢复到更高副本数 | 可行性和生命周期检查 |
| 只开 advisory | 不执行 | 仅输出决策供观察 |

## 9. 运维检查建议

分析“为什么没扩/没缩”时，建议按以下顺序核对，而不是只看一条延迟曲线：

1. **版本与模式**：部署的源码版本、`disagg/agg`、SLA 或非 SLA 优化目标。
2. **回路开关**：负载回路是否真的开启；当前是否只是吞吐回路。
3. **决策信号**：有效预测是否全部超标，还是只有单点热点；模型输入和观测是否完整。
4. **缩容安全性**：检查缩容后的排队贡献、ITL 和 KV，而不是只检查当前值。
5. **下限和预算**：查看吞吐副本下限、角色最小副本数和 GPU 成本/预算。
6. **生命周期**：区分 ready、pending startup、drain、rollout 和未观测到的状态变化。
7. **执行路径**：检查 advisory、DGD/Scaling Adapter 目标，以及 Operator/Kubernetes 是否完成 reconcile。
8. **实际效果**：副本 Ready 后再验证端到端 TTFT/ITL、吞吐和错误率；模型决策不能代替实际 SLA 验证。

## 10. Planner 的指标来源：是否使用 vLLM metrics？

**会利用 vLLM 引擎的运行数据，但核心链路不是“Planner 直接抓取 vLLM `/metrics`，按 GPU 利用率或 waiting requests 阈值扩缩容”。** 必须区分两类数据：

- **vLLM 内部运行数据**：Dynamo 通过 scheduler instrumentation 采集，封装为 FPM 并传给 Planner。
- **vLLM 原生 Prometheus metrics**：由 Prometheus 采集；Planner 在部分辅助计算中查询，例如 speculative decoding 的 accept length。

此外，业务流量和请求分布主要通过 Dynamo Frontend/Router 的 Prometheus 指标进入 Planner。以下仍以本文固定的源码快照为准。

### 10.1 两条主要采集链路

```text
Dynamo + vLLM inference Pod
│
├─ vLLM InstrumentedScheduler
│    │  每次 forward pass 的负载、耗时、队列状态
│    ▼
│  本地 ZMQ → Dynamo FPM relay → Dynamo event plane
│                                      │
│                                      ▼
│                           Planner FPM subscriber
│                                      │
│                           负载判断 / 性能模型更新
│
└─ vLLM 原生 Prometheus 指标
     │
     ▼
  Prometheus ───────→ Planner
                      部分辅助信号，例如 speculative
                      decoding 的 accept length

Dynamo Frontend / Router
     │  请求量、输入/输出长度、延迟、缓存命中率
     ▼
  Prometheus ───────→ Planner
                      流量预测 / 吞吐容量计算 / 辅助修正
```

FPM 路径通过 Dynamo event plane 传输，**不经过 Prometheus**。Prometheus 路径则由 Planner 查询 Prometheus 服务，不是 Planner 自己逐个 HTTP 抓 inference Pod。[6][7][8][9]

### 10.2 FPM 在 vLLM 的哪里产生？

Dynamo 提供了一个 vLLM scheduler：[6]

```python
dynamo.vllm.instrumented_scheduler.InstrumentedScheduler
```

它继承 vLLM 的 `AsyncScheduler`，在 forward pass 完成时采集并发布 `ForwardPassMetrics`。主要数据包括：

| FPM 数据 | 来源和用途 |
| --- | --- |
| `scheduled_requests` | 从 vLLM 的 `SchedulerOutput` 获取本轮实际调度负载 |
| `queued_requests` | 从 vLLM waiting queues 获取等待负载 |
| `sum_prefill_tokens` | 请求负载聚合中的 Prefill token 数，用于估算排队与计算时间 |
| `sum_decode_kv_tokens` | 请求负载聚合中的 Decode KV token 数，用于估算 ITL 和缩容后 KV 压力 |
| `wall_time` | forward pass 耗时的近似测量，用来拟合/更新性能模型 |
| `worker_id`、`dp_rank` | 区分 worker 和 DP rank |

`sum_prefill_tokens`、`sum_decode_kv_tokens` 是请求负载聚合结构中的字段，不应误认为全部都是 FPM 顶层字段。

`wall_time` **不是直接读取 GPU 硬件计时器**：稳态下主要用相邻 `update_from_output()` 完成回调之间的时间估算；idle 后首批使用逐批记录的 `schedule()` 到 `update_from_output()` 时间戳。它是用于性能建模的近似执行时间，不是端到端请求 TTFT。

scheduler 还会发送 heartbeat/snapshot，携带最新等待队列状态。不能仅凭收到 heartbeat 就认定引擎空闲，也不能把 heartbeat 当作一次有效的 GPU 执行耗时样本。

### 10.3 FPM 如何到达 Planner，并影响扩缩容？

发送和接收路径为：

```text
InstrumentedScheduler
  → 本地 ZMQ PUB
  → FpmPublisher relay
  → Dynamo event plane
  → Planner FPM subscriber
```

`FpmPublisher` 从本地 ZMQ 订阅消息，再将消息转发到 event plane；Planner 的 `RuntimeMetricsProvider` 按 Dynamo namespace 和 Prefill/Decode endpoint 创建订阅，保存最新 FPM 和历史观测窗口。[7][8]

这些观测对应前文的扩缩容逻辑：

- **Prefill 扩容**：根据 FPM 队列、负载和性能模型预测 TTFT。
- **Decode 扩容**：根据 scheduled/queued decode 负载预测 ITL。
- **缩容**：预测减少一个 worker 后的负载合并结果，检查延迟和 KV 容量。
- **性能模型更新**：使用实际 forward pass 观测修正容量或延迟估计。

因此，SLA 路径不是简单的：

```text
vllm:num_requests_waiting > X → 加一个 Pod
```

而更接近：

```text
vLLM 的实际调度负载和执行观测
  → Dynamo 性能模型
  → 预测 TTFT / ITL / 缩容后 KV 压力
  → 应用副本下限、预算和生命周期保护
  → 副本决策
```

FPM 也可用于吞吐模型的实时调优，并非仅服务于快速负载回路。另一方面，性能建模还依赖必要的引擎能力/容量元数据；不能用一般的 Prometheus 队列或利用率指标直接替代完整输入。

### 10.4 Prometheus 路径：主要查询 Frontend/Router 的流量指标

Planner 的 `PrometheusTrafficProvider` 默认使用 `metrics_source="frontend"`，也支持 `"router"`。[9][10]

| 数据 | 主要作用 |
| --- | --- |
| 窗口内请求数量 | 估计和预测请求速率 |
| 平均输入长度 ISL | 估算 Prefill 工作量 |
| 平均输出长度 OSL | 估算 Decode 工作量 |
| 平均 TTFT、ITL | 流量观测与诊断，不能直接等同于快速回路的模型预测值 |
| 请求耗时 | 流量观测 |
| KV cache hit rate | 修正缓存带来的实际计算需求 |

Frontend 路径使用 `dynamo_frontend_*` 指标；Router 路径使用对应的 `dynamo_component_router_*` 指标。查询按相应 namespace/model 等标签约束范围，避免将其他部署的流量混入当前容量估计。

这里采集的延迟是基于 histogram 的窗口增量 **`sum/count` 平均值**，不是直接查询 P99。需要区分：

1. Prometheus 中观测到的请求级平均延迟。
2. FPM 中近似的单次 forward pass 执行时间。
3. Planner 性能模型预测的 TTFT/ITL。

三者不是同一个数值，也不能互相替代。

### 10.5 直接读取 vLLM 原生 metrics 的明确例子

这个版本的 Planner 在 speculative decoding 辅助计算中，明确查询以下 vLLM 原生 Prometheus counters：[10]

```text
vllm:spec_decode_num_drafts_total
vllm:spec_decode_num_accepted_tokens_total
```

当窗口内数据有效且 drafts 增量为正时，估算：

```text
accept_length
  = 1 + 窗口内 accepted tokens 增量 / 窗口内 drafts 增量
```

该值用于修正 speculative decoding 下的每 token 延迟和相关容量估计。若数据缺失，不能把缺失值解释成“接受长度为零”；查询及消费端有各自的缺失值处理逻辑。

所以两种绝对化说法都不准确：

- “Planner 完全不读 vLLM 原生 metrics”——不准确，存在上述显式查询。
- “Planner 的扩缩容就是基于 vLLM 原生 `/metrics`”——不准确，核心负载信号主要来自 FPM，业务流量主要来自 Frontend/Router。

### 10.6 Dynamo vLLM inference Pod 的部署检查项

**仅仅启动 vLLM 并暴露 `/metrics`，不足以说明上述 FPM 扩缩容链路已经接通。** 应检查：

1. **FPM 是否启用。** 本版本会根据 `DYN_FORWARDPASS_METRIC_PORT` 是否显式设置，或支持的 `--fpm-trace` / `DYN_FPM_TRACE` 路径，决定是否启用 FPM；trace 激活路径还会检查 worker role 是否受支持。[11]
2. **scheduler instrumentation 是否生效。** 启用 FPM 后通常注入 `InstrumentedScheduler`。如果已有自定义 `--scheduler-cls`，Dynamo 不会直接覆盖，会给出警告；需确认自定义 scheduler 是否提供兼容的 FPM 能力。
3. **本地 relay 和 event plane 是否正常。** 确认 scheduler 有发布，relay 可接收/转发，Planner 的 namespace、组件/endpoint 与 worker 对得上。
4. **Prometheus 是否采集完整。** Frontend/Router 的相关指标需要可查询；使用 speculative decoding 时，相关 vLLM counters 也需要可查询。
5. **标签和模型范围是否匹配。** Prometheus 有数据不等于 Planner 的查询能匹配到数据，应核对 namespace、model、组件/endpoint 等过滤条件。
6. **扩缩容回路是否开启。** 本版本 SLA 默认开启吞吐回路、关闭快速负载回路。有 FPM 数据，不等于已经开启快速负载扩缩容。
7. **诊断原因是什么。** 出现 `no_fpm_data`、`missing_engine_metadata`、`insufficient_data` 等时，分别检查传输链路、元数据和模型预热，不要只检查 vLLM `/metrics` 是否返回 HTTP 200。

**总结：Dynamo Planner 会利用 vLLM 的实时运行状态，但核心负载信号主要通过“scheduler instrumentation → FPM event stream”进入 Planner；业务流量主要来自 Frontend/Router 的 Prometheus 指标，部分辅助信号才直接来自 vLLM 原生 metrics。**

## 11. llm-d autoscaling：机制、指标与执行路径

### 11.1 版本范围：当前主线与旧 WVA 必须分开

llm-d 并非只有一个统一的 Planner 算法。本文核查的主线主要通过 **KEDA + Prometheus + KEDA 管理的 HPA** 执行扩缩容，具体指标和公式由选用的方案决定。

| 仓库 | 固定源码版本 | 用途 |
| --- | --- | --- |
| `llm-d/llm-d` | `2a8f75d38623e370922a0008e56b067d906c291a` | 官方架构及部署 manifests |
| `llm-d/llm-d-router` | `bc4c0c234cf07d6fa95d22f0608396ccb8238e4d` | EPP 指标采集、生成与饱和度实现 |
| `llm-d/llm-d-autoscaling` | `294dc305242334a1d1fae158943facddc9d676f9` | 当前 autoscaling 路线及历史说明 |

这些是分别核查的仓库快照，不是经过本文部署验证的一套 release 兼容性组合。涉及 Router 的新行为，需要核对实际镜像版本。

该 autoscaling README 已明确：**Workload Variant Autoscaler（WVA）已弃用，当前路线使用 KEDA**。旧实现保留在 `release-0.9` 分支；旧文章里的 `VariantAutoscaling`、`wva_desired_replicas` 不应该直接用来解释这里的当前主线方案。[L1]

后文中的阈值和副本策略来自具体示例 manifests，**不是所有 llm-d 部署的通用默认配置**。

### 11.2 Metrics 从哪里来？

**llm-d 会使用 vLLM 原生 metrics。** 有的先由 EPP 读取并生成聚合信号，有的直接由 Prometheus 采集，再供 KEDA 查询。

```text
vLLM inference Pod
  │
  └─ /metrics
       ├─ EPP metrics-data-source 直接 HTTP 读取
       │    → 解析 waiting、running、KV usage 等
       │    → 计算 pool saturation 等信号
       │
       └─ Prometheus 直接采集 → vllm:* 指标

EPP / Router
  ├─ 请求生命周期：queue、running、inflight
  ├─ token / prefix-cache 统计
  ├─ 实测或预测 TTFT / TPOT
  └─ 导出 llm_d_epp_* 指标
          ↓
      Prometheus
          ↓
      KEDA Prometheus scaler
          ↓
      KEDA 管理的 HPA
          ↓
      Deployment / PD role scaler 的 scale 接口
```

EPP（Endpoint Picker）负责推理请求调度，不是 Dynamo Planner 那样的单一扩缩容决策服务。

Router 的 `metrics-data-source` 会直接 HTTP GET model server 的 Prometheus-compatible endpoint，默认路径 `/metrics`；这条 EPP 采集链路不必先经过 Prometheus 服务。[L2]

vLLM 映射涉及：[L3]

| vLLM 原生指标 | EPP 用途 |
| --- | --- |
| `vllm:num_requests_waiting` | 引擎等待队列 |
| `vllm:num_requests_running` | 正在运行的请求数 |
| `vllm:kv_cache_usage_perc` | KV cache 使用率，值为 0～1，不是 GPU compute utilization |
| `vllm:cache_config_info` | KV block size、block count 等容量信息 |
| `vllm:num_requests_kv_fetch_by_stage{stage="in_progress"}` | 识别等待 KV transfer 的 deferred requests，避免全部算作计算拥塞 |

最后一项依赖相应 vLLM 版本、角色和映射支持，不是所有部署都提供。Pod 内多个 rank、TP/PP 重复 series 以及 rank 过滤也需要按映射配置处理，不能无条件把全部 engine series 相加。

**与 Dynamo FPM 的区别**：这里不要求通过 Dynamo 式 scheduler instrumentation/FPM event stream，才能获得上述核心引擎负载信号。

### 11.3 普通 EPP-based 扩缩容：指标与 HPA 公式

官方提供多种信号方案，并不是把所有指标默认同时开启。[L4]

| 方案 | KEDA 查询的具体指标 | 含义 |
| --- | --- | --- |
| Inflight | `llm_d_epp_flow_control_inflight_requests` | Flow control 跟踪的未完成请求 |
| Queue | `llm_d_epp_flow_control_queue_size` | 等待 EPP 调度的请求 |
| Queue 辅助信号 | `llm_d_epp_request_running` | 活跃请求，避免队列清空后过早缩容 |
| Saturation | `llm_d_epp_flow_control_pool_saturation` | EPP 根据引擎状态计算的池饱和度 |
| Saturation 辅助信号 | `llm_d_epp_request_running` | 活跃请求数 |

`optimized-baseline` 的示例配置为：

| 配置方案 | 指标类型与目标 |
| --- | --- |
| Inflight | inflight：`AverageValue`，目标 16 requests/replica |
| Queue | queue：`AverageValue`，目标 10；running：`AverageValue`，目标 16 |
| Saturation | saturation：`Value`，目标 0.7；running：`AverageValue`，目标 16 |

忽略 HPA tolerance、稳定窗口、就绪状态处理和副本上下限时：

```text
AverageValue:
  desired ≈ ceil(指标总量 / 每副本目标值)

Value:
  desired ≈ ceil(当前副本数 × 指标值 / 目标值)
```

例如：

```text
总 inflight = 80，每副本目标 = 16
→ 目标约为 5 副本

当前 4 副本，pool saturation = 1.05，目标 = 0.7
→ 目标约为 ceil(4 × 1.05 / 0.7) = 6
```

多个普通 HPA 指标通常取各自给出的最大副本建议，因此 queue 增长可以驱动扩容，queue 清空但 running 仍高时可以阻止过早缩容。指标不可用还会影响 HPA 是否允许缩容，不能把缺失信号当作零。

这不是 Dynamo SLA 回路的“所有有效 TTFT/ITL 预测都超过 SLA 才扩”规则。

### 11.4 Pool saturation 不是 GPU utilization

当前 Router 的 `utilization-detector` 概念上计算：[L5]

```text
endpoint saturation = max(
  有效等待队列 / queue threshold,
  KV 使用率 / KV threshold,
  projected KV 使用率
)

pool saturation = 各 endpoint saturation 的平均值
```

其中包括以下可用性和负载修正：

- **Scrape lag 修正**：配置 inflight producer 时，将 EPP 已派发、但最近一次引擎 scrape 尚未体现的请求补入队列压力。补偿量为 `max(0, tracked inflight − scraped waiting − scraped running)`。
- **KV transfer 修正**：映射支持时，从等待队列项中扣除正在传输 KV 的 deferred requests。
- **Projected KV growth**：有对应 producer 数据和容量信息时，考虑运行中请求继续生成 token 的 KV 增长。
- **过期指标策略**：默认 `saturated` 策略将缺失/过期 endpoint 按 1 计；可配置 `ignore` 排除这些 endpoint。两种策略在全池指标失效时的行为不同。

所以 `pool_saturation` 不是 GPU utilization，也不是简单的 `avg(vllm:kv_cache_usage_perc)`。它同时服务于 flow control；扩缩容通过 Prometheus/KEDA 使用该信号，但 flow-control 的请求准入决策与 HPA 的副本决策是两层机制。

### 11.5 PD token-aware：Prefill 与 Decode 用不同 metrics

当前 `keda-epp-token-aware` PD manifests 的两侧各有一个 `ScaledObject`，目标是相应的 `DisaggregatedSetRoleScaler`。[L6][L7]

#### Prefill：EPP token backlog 转换为排队时间

实际查询核心为：

```promql
(
  sum(llm_d_epp_inflight_tokens{
    namespace="llm-d-pd-disaggregation",
    producer_name="inflight-load-producer",
    endpoint_name=~".*prefill.*"
  }) / 33821
) or vector(0)
```

配置为：

```yaml
metricType: AverageValue
threshold: "1.5"
```

概念公式：

```text
总 Prefill backlog 秒数
  = inflight tokens 总量 / 单副本 Prefill 吞吐能力

目标 P 副本数
  ≈ ceil(总 backlog 秒数 / 每副本容许 backlog 秒数)
```

- `33821` 是需要按实际模型和硬件校准的吞吐参数，单位 tokens/s。
- `1.5` 是容许的 backlog 时间预算，单位秒；不是直接测量的 TTFT。
- `llm_d_epp_inflight_tokens` 由 `inflight-load-producer` 跟踪。定义是未完成的未缓存 prompt tokens，按 producer 配置还可能包含估计的 output tokens，不能一概当成引擎本轮实际 batch tokens。[L8]

manifest 还明确提示：旧版 EPP 存在 endpoint 移除后 gauge 未被清除的风险。使用旧镜像时，需要核对其修复情况或使用 liveness intersection，避免被已删除 Pod 的冻结 series 阻止缩容。

#### Decode：直接使用 vLLM KV cache 使用率

实际查询：

```promql
sum(vllm:kv_cache_usage_perc{
  namespace="llm-d-pd-disaggregation",
  pod=~".*decode.*"
}) or vector(0)
```

配置：

```yaml
metricType: AverageValue
threshold: "0.8"
```

因此：

```text
目标 D 副本数
  ≈ ceil(所有 Decode Pod KV 使用率之和 / 0.8)
```

| 当前状态 | 原始副本建议 |
| --- | --- |
| 4 个 Decode，每个 KV 0.9 | `ceil(3.6 / 0.8) = 5`，扩容 |
| 4 个 Decode，每个 KV 0.4 | `ceil(1.6 / 0.8) = 2`，提出缩容建议 |

这里必须保留与 `AverageValue` 匹配的总量语义，不能随意将 `sum` 换成 `avg` 或 `max`：`ceil(avg(KV)/0.8)` 不随池规模增长，会错误地限制副本目标。实际 vLLM 若按 engine/rank 暴露多条 series，还需检查部署的聚合口径，不要把模板查询不加验证地套用到不同 DP 拓扑。

Decode 查询需要明确筛选 Decode Pod，不能把 Prefill KV 也加进来。

#### 此方案的扩缩容保护

两个 PD ScaledObject 均配置：

| 配置 | 示例值 |
| --- | --- |
| 最小副本数 | 1 |
| 最大副本数 | 10 |
| 扩容速率 | 每 180 秒最多增加 1 个 |
| 缩容稳定窗口 | 300 秒 |
| 缩容速率 | 每 300 秒最多减少 1 个 |

这些是该方案的具体配置，不是 llm-d 全局默认值。上表中的 4 → 2 原始建议不会绕过这些保护直接生效。

**该 KV 比例算法不等于 Dynamo 的完整缩容后 TTFT/ITL/KV 合并负载检查，也不证明请求或 KV 能够无损迁移。**

### 11.6 Uncached-concurrency：直接结合更多 vLLM 指标

官方还提供另一套 PD 方案 `keda-epp-uncached-concurrency`。它不能与上一节混为同一个算法。[L9][L10]

#### Prefill：估计真正需要计算的 prompt tokens/s

| 指标 | 用途 |
| --- | --- |
| `llm_d_epp_prefix_prompt_tokens_sum` | Router 派向 Prefill 的 prompt tokens |
| `vllm:prompt_tokens_by_source_total{source="local_compute"}` | vLLM 实际本地计算的 prompt tokens |
| `vllm:prompt_tokens_total` | Prefill 完成的总 prompt tokens |

设 `offered` 为 Router prompt tokens/s，`comp` 为实际计算 tokens/s，`done` 为完成总 prompt tokens/s：

```text
computed_demand = max(done > 0 ? offered × comp / done : offered, comp)
目标 P 副本数 ≈ ceil(computed_demand / 单副本目标计算能力)
```

示例 manifest 使用 `37540` 作为分母，来自参考工作负载的校准，不是通用常量。它还刻意采用非常保守的 Prefill 策略：900 秒扩容稳定窗口、每 300 秒最多增加 1 个；3600 秒缩容稳定窗口、每 600 秒最多减少 1 个。

#### Decode：并发、输出需求、KV 与 ITL 共同约束

使用以下指标：

```text
vllm:num_requests_running
vllm:num_requests_waiting
vllm:generation_tokens_total
vllm:request_success_total
vllm:kv_cache_usage_perc
vllm:inter_token_latency_seconds_bucket

llm_d_epp_request_total
llm_d_epp_request_error_total{error_code="ServiceUnavailable"}
```

概念公式：

```text
目标 D 副本数 ≈ ceil(max(
  总并发 / 每副本并发目标,
  预计输出 tokens/s / 每副本输出容量,
  已观测 Pod 数 × 平均 KV 使用率 / KV 目标,
  已观测 Pod 数 × ITL p90 / ITL SLO
))
```

- 总并发来自 `running + waiting`。
- 平均输出长度由 generation tokens rate / successful requests rate 估计；首个请求完成前使用配置的 fallback 长度。
- Offered 请求率同时考虑接纳的请求和因没有 endpoint 而失败的请求，防止只看完成吞吐低估需求。
- ITL 直接由 **vLLM histogram** 计算 p90。
- `pods` 是根据指标 series 观测到的 Pod 数，不应当成 Kubernetes Ready 副本数。

示例中的并发 510、吞吐参数 8.4、输出长度 2133、KV 目标 0.8、ITL 目标 0.05 秒等来自特定参考配置或 SLO。manifest 明确要求按实际模型/GPU 重校准。

该方案还设置了查询失败 fallback（`failureThreshold: 3`、`currentReplicasIfHigher`），对关键缺失 series 使用 `ignoreNullValues: false`。这与将所有缺失值直接映射为零的方案有明显区别。

### 11.7 SLO-aware：EPP 预测/实测延迟加 HPA 控制

这一方案不是直接使用上一节的 vLLM ITL histogram，而是使用 EPP 请求延迟指标。[L11][L12]

优先使用预测值：

```text
llm_d_epp_request_predicted_ttft_seconds_bucket
llm_d_epp_request_predicted_tpot_seconds_bucket
```

无有效预测时回退到实测值：

```text
llm_d_epp_request_ttft_seconds_bucket
llm_d_epp_request_streaming_tpot_seconds_bucket
```

注意实测 TPOT 的名字带 `streaming`。

Prometheus recording rules 计算 p90，并构建：

```text
S_raw = max(TTFT_p90 / TTFT_SLO, TPOT_p90 / TPOT_SLO)
S_clamped = min(S_raw, 2)
S_smoothed = avg_over_time(S_clamped[45s])
```

示例 TTFT SLO 为 3 秒，TPOT SLO 为 0.1 秒，规则每 15 秒评估。顺序是先逐样本 clamp，再平滑，不能反过来理解。

#### 实际副本指标与 warmup credit

实际 `ScaledObject` 查询的是：

```text
kube_deployment_status_replicas
kube_deployment_status_replicas_ready
```

**这里按 manifest 校正为 `status_replicas`，不是 `spec_replicas`。** 前者用于公式的 `replicas` 输入；`readyReplicas` 来自后者。不要把这个实现泛化为已经为所有 desired-but-not-created 的容量抵扣信用。

令 N 为观测到的 replicas，R 为 ready replicas，S 为平滑 saturation：

```text
credit = (0 < R < N) ? R / N : 1

S > 0.55:
  candidate = N + ceil(N × (S × credit / 0.55 − 1))

S < 0.40:
  candidate = N − floor(N × (1 − S / 0.40))

其他:
  candidate = N
```

`scalingModifiers` 使用 `AverageValue`、target 1 将公式结果作为副本建议，后续由 HPA min/max、tolerance 和 behavior 约束。这是带启动容量修正的公式，不应把 `S > 0.55` 理解为任何情况下都必然继续增加副本。

示例行为限制包括：扩容 30 秒稳定窗口、每 60 秒最多取 +100% 与 +4 Pods 中较大的上限；缩容 180 秒稳定窗口、每 120 秒最多减少 1 个。

该方案有 SLO 比例、deadband、warmup credit 和稳定窗口，但**不等于 Dynamo 的逐组负载合并预测，也没有统一采用 Prefill 的 `T_own` 扣除公式**。

### 11.8 扩容、缩容与保持不变的场景

| 场景 | 对应方案的可能行为 |
| --- | --- |
| EPP inflight 增长 | 按总 inflight / 每副本目标扩容 |
| EPP queue 增长 | Queue trigger 推高副本目标 |
| Queue 清空，但长请求还在运行 | running trigger 可以阻止过早缩容 |
| 引擎队列或 KV 压力增加 | pool saturation 增长，推动 HPA |
| Prefill token backlog 增长 | token-aware 方案增加 P |
| Decode KV 使用率总量增长 | token-aware 方案增加 D |
| Decode ITL p90 超 SLO | uncached-concurrency 的 ITL guard 可推高 D |
| EPP TTFT/TPOT p90 超目标 | SLO-aware 方案可能扩容，还需考虑 warmup credit |
| 负载下降 | 提出较低目标，再受稳定窗口、速率和下限约束 |
| 新 Pod 尚未 Ready | 依方案使用慢扩容策略、稳定窗口或 warmup credit |
| 指标缺失 | 取决于查询、HPA 错误处理和 fallback，不等同于零负载 |
| 达到最大副本数 | 不再增加目标，不能保证 SLO 仍满足 |
| PD 角色完全空闲 | 上述 PD 示例保留至少 1 个副本，不提供任意缩零的承诺 |

### 11.9 执行路径及运维边界

```text
Prometheus 指标 / recording rule
  → KEDA ScaledObject 的 trigger / scalingModifiers
  → KEDA 暴露 external metrics 并管理 HPA
  → HPA 更新目标资源的 scale 接口
  → Deployment 或 DisaggregatedSetRoleScaler 等控制器 reconcile
  → 实际 Pod 变化、模型加载、Ready
```

运维时需要特别检查：

1. **只能明确选定一套控制方案。** 不要为同一目标同时运行多个相互竞争的 HPA，也不要额外手工创建一个 HPA 与 KEDA 管理的 HPA 争用。
2. **`cooldownPeriod` 不是普通缩容稳定窗口。** KEDA 的该参数主要用于 scale-to-zero；副本大于零时主要由 HPA behavior 控制。
3. **采集周期不等于扩容周期。** HPA sync、Prometheus scrape、recording rules、稳定窗口和速率限制共同决定响应。`minReplicaCount >= 1` 且无相应 activation/caching 配置时，不要把 KEDA `pollingInterval` 当成唯一控制周期。
4. **空 series 与查询失败不同。** `or vector(0)` 可将空结果变为零，却不能代表后端查询故障；必须确认失联时会保持、fallback，还是误判为空闲。
5. **限制查询作用域。** namespace、job、模型和 P/D role 必须与部署匹配。Pod 标签未必自动成为 Prometheus series 标签，不能假定 `role="decode"` 总可用。多个 PodMonitor 重复采集会使 `sum()` 翻倍。
6. **SLO recording rules 示例有范围限制。** 当前规则未在每个表达式中隔离模型/租户，不能无修改地用于共享 Prometheus 下的多个模型。
7. **Pod 缩容不证明无损 drain。** 活跃 decode 请求、KV 状态、路由 endpoint 移除与终止宽限期仍需单独验证。
8. **副本预算不是联合 GPU 预算。** P/D 的独立 min/max 不等于 Dynamo 的联合 GPU 成本预算算法，TP/PP 配置改变后每副本 GPU 成本也会改变。
9. **服务扩容不等于节点扩容。** GPU 节点池供给、配额、调度和模型冷启动是另一层；HPA 已写入目标不能证明容量已可用。

## 12. Dynamo 与 llm-d 对比及选型解读

| 维度 | Dynamo：本文版本 | llm-d：本文核查的方案 |
| --- | --- | --- |
| 决策结构 | Planner 内部负载/吞吐回路 | 多种 PromQL/公式方案 + KEDA/HPA |
| 核心运行数据 | 引擎 instrumentation 发布 FPM | EPP 请求状态 + 引擎原生 metrics |
| vLLM 原生 metrics | 部分辅助使用，如 speculative accept length | 多种方案直接作为核心输入 |
| Prefill 典型信号 | FPM 性能模型预测 TTFT | Queue、inflight、token backlog、未缓存 token 需求 |
| Decode 典型信号 | FPM 预测 ITL、KV 合并检查 | KV 使用率、并发、输出吞吐、ITL p90 |
| SLO 方案 | Planner 内部预测与缩容检查 | EPP p90 延迟、recording rules、KEDA 公式 |
| 缩容安全性 | 显式模拟合并后的延迟/KV | 取决于方案，不能统一认为具备同等检查 |
| 启动状态保护 | Planner 区分 ready/pending 等状态 | 方案特定的速率限制、HPA 行为或 warmup credit |
| P/D 联合 GPU 预算 | Planner 有显式预算处理 | 本文角色 HPA manifests 没有提供同等联合预算算法 |
| 执行路径 | DGD 或 Scaling Adapter | KEDA 管理的 HPA → workload scale 接口 |

**针对“是否取 vLLM metrics 作为扩缩容依据”的直接回答：**

- **Dynamo**：主要负载信号来自 vLLM instrumentation → FPM event stream；Frontend/Router Prometheus 指标用于流量路径，部分 vLLM 原生 metrics 用作辅助信号。
- **llm-d token-aware PD**：Prefill 使用 `llm_d_epp_inflight_tokens`，Decode 直接使用 `vllm:kv_cache_usage_perc`。
- **llm-d uncached-concurrency PD**：进一步直接使用 vLLM 并发、计算 token、输出 token、成功请求数和 ITL p90。
- **llm-d SLO-aware**：核心信号改为 EPP 预测/实测 TTFT 和 TPOT p90，而不是统一使用某个 vLLM queue 指标。

这不是“哪种方案天然更优”的性能结论。应按模型、硬件、请求长度、缓存命中、冷启动成本、SLO 和监控可靠性选择并校准方案，再验证实际端到端行为。

## 13. 源码依据

各项目的引用固定到各自核查的源码快照，避免 `main` 后续变化导致语义漂移；跨项目快照不代表经过验证的统一 release 组合。

### 13.1 Dynamo

[1]: https://github.com/ai-dynamo/dynamo/blob/c3420db28514c60335e7bb1dc514f084bf2c51c3/components/src/dynamo/planner/config/defaults.py#L24-L119
[2]: https://github.com/ai-dynamo/dynamo/blob/c3420db28514c60335e7bb1dc514f084bf2c51c3/components/src/dynamo/planner/core/load_scaling.py
[3]: https://github.com/ai-dynamo/dynamo/blob/c3420db28514c60335e7bb1dc514f084bf2c51c3/components/src/dynamo/planner/core/throughput_scaling.py
[4]: https://github.com/ai-dynamo/dynamo/blob/c3420db28514c60335e7bb1dc514f084bf2c51c3/components/src/dynamo/planner/core/state_machine.py#L447-L740
[5]: https://github.com/ai-dynamo/dynamo/blob/c3420db28514c60335e7bb1dc514f084bf2c51c3/components/src/dynamo/planner/connectors/kubernetes.py#L1563-L1612

- [1 — 默认配置：周期、开关、敏感度和预算][1]
- [2 — Load-based：SLA、idle、合并负载检查、agg 与 Easy 模式][2]
- [3 — Throughput-based：容量计算、变化上限和副本下限][3]
- [4 — 状态机：启动状态与 GPU 预算保护][4]
- [5 — Kubernetes connector：副本权威来源与写入路径][5]

[6]: https://github.com/ai-dynamo/dynamo/blob/c3420db28514c60335e7bb1dc514f084bf2c51c3/components/src/dynamo/vllm/instrumented_scheduler.py#L4-L93
[7]: https://github.com/ai-dynamo/dynamo/blob/c3420db28514c60335e7bb1dc514f084bf2c51c3/lib/llm/src/fpm_publisher.rs#L100-L175
[8]: https://github.com/ai-dynamo/dynamo/blob/c3420db28514c60335e7bb1dc514f084bf2c51c3/components/src/dynamo/planner/environment/metrics_provider/runtime_provider.py
[9]: https://github.com/ai-dynamo/dynamo/blob/c3420db28514c60335e7bb1dc514f084bf2c51c3/components/src/dynamo/planner/environment/metrics_provider/prometheus_traffic_provider.py#L157-L214
[10]: https://github.com/ai-dynamo/dynamo/blob/c3420db28514c60335e7bb1dc514f084bf2c51c3/components/src/dynamo/planner/monitoring/traffic_metrics.py
[11]: https://github.com/ai-dynamo/dynamo/blob/c3420db28514c60335e7bb1dc514f084bf2c51c3/components/src/dynamo/vllm/args.py#L353-L454

- [6 — vLLM InstrumentedScheduler：FPM 采样与计时方式][6]
- [7 — FPM relay：本地 ZMQ 转发到 Dynamo event plane][7]
- [8 — Planner RuntimeMetricsProvider：FPM 订阅与观测窗口][8]
- [9 — PrometheusTrafficProvider：流量指标采集][9]
- [10 — Prometheus 查询：Frontend/Router 指标和 vLLM accept length][10]
- [11 — vLLM FPM 启用条件及 scheduler 注入][11]

### 13.2 llm-d

[L1]: https://github.com/llm-d/llm-d-autoscaling/blob/294dc305242334a1d1fae158943facddc9d676f9/README.md
[L2]: https://github.com/llm-d/llm-d-router/blob/bc4c0c234cf07d6fa95d22f0608396ccb8238e4d/pkg/epp/framework/plugins/datalayer/source/metrics/README.md
[L3]: https://github.com/llm-d/llm-d-router/blob/bc4c0c234cf07d6fa95d22f0608396ccb8238e4d/pkg/epp/framework/plugins/datalayer/extractor/metrics/README.md
[L4]: https://github.com/llm-d/llm-d/tree/2a8f75d38623e370922a0008e56b067d906c291a/guides/workload-autoscaling/keda-epp/optimized-baseline/overlays/k8s
[L5]: https://github.com/llm-d/llm-d-router/blob/bc4c0c234cf07d6fa95d22f0608396ccb8238e4d/pkg/epp/framework/plugins/flowcontrol/saturationdetector/utilization/detector.go
[L6]: https://github.com/llm-d/llm-d/blob/2a8f75d38623e370922a0008e56b067d906c291a/guides/workload-autoscaling/keda-epp-token-aware/pd-disaggregation/base/prefill-scaledobject.yaml
[L7]: https://github.com/llm-d/llm-d/blob/2a8f75d38623e370922a0008e56b067d906c291a/guides/workload-autoscaling/keda-epp-token-aware/pd-disaggregation/base/decode-scaledobject.yaml
[L8]: https://github.com/llm-d/llm-d-router/blob/bc4c0c234cf07d6fa95d22f0608396ccb8238e4d/pkg/epp/framework/plugins/requesthandling/dataproducer/inflightload/metrics.go
[L9]: https://github.com/llm-d/llm-d/blob/2a8f75d38623e370922a0008e56b067d906c291a/guides/workload-autoscaling/keda-epp-uncached-concurrency/pd-disaggregation/base/prefill-scaledobject.yaml
[L10]: https://github.com/llm-d/llm-d/blob/2a8f75d38623e370922a0008e56b067d906c291a/guides/workload-autoscaling/keda-epp-uncached-concurrency/pd-disaggregation/base/decode-scaledobject.yaml
[L11]: https://github.com/llm-d/llm-d/blob/2a8f75d38623e370922a0008e56b067d906c291a/guides/workload-autoscaling/slo-aware/prometheus-rule.yaml
[L12]: https://github.com/llm-d/llm-d/blob/2a8f75d38623e370922a0008e56b067d906c291a/guides/workload-autoscaling/slo-aware/scaledobject.yaml

- [L1 — 当前路线：WVA 弃用及 KEDA][L1]
- [L2 — Router metrics-data-source][L2]
- [L3 — vLLM 原生指标映射][L3]
- [L4 — 普通 EPP-based manifests][L4]
- [L5 — Pool saturation 实现][L5]
- [L6 — PD token-aware Prefill][L6]
- [L7 — PD token-aware Decode][L7]
- [L8 — Inflight tokens 指标定义][L8]
- [L9 — Uncached-concurrency Prefill][L9]
- [L10 — Uncached-concurrency Decode][L10]
- [L11 — SLO-aware recording rules][L11]
- [L12 — SLO-aware HPA 公式及实际副本指标][L12]
