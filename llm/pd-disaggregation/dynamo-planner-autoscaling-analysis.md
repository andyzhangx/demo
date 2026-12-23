# Dynamo Planner 扩缩容场景分析

本文从源码分析 NVIDIA Dynamo Planner 的扩容、缩容、保持不变，以及 Kubernetes 执行路径，重点讨论 Prefill/Decode 分离部署（disagg），同时说明聚合部署（agg）和非 SLA 模式的区别。

> **版本范围**：本文依据 Dynamo 源码快照 [`c3420db28514c60335e7bb1dc514f084bf2c51c3`](https://github.com/ai-dynamo/dynamo/tree/c3420db28514c60335e7bb1dc514f084bf2c51c3)，不是对所有 release 的统一描述。实际部署应核对对应版本的代码和配置。文中数字示例用于解释决策条件，不是实测性能数据或容量承诺。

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

## 11. 源码依据

所有引用固定到同一源码快照，避免 `main` 后续变化导致语义漂移。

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
