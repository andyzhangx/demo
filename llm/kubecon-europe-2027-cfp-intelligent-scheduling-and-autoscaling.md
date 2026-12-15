# KubeCon + CloudNativeCon Europe 2027 — CFP Submission

---

## Title

**Beyond Prefill/Decode: Intelligent Scheduling and Autoscaling for LLM Inference with KAITO and llm-d**

<details>
<summary>Alternate titles considered</summary>

- Beyond Prefill/Decode: Intelligent Inference Scheduling on Kubernetes
- After P/D: Intelligent Scheduling, Autoscaling, and Tiered KV Cache for LLM Inference on Kubernetes
- From Prefill/Decode to Production Platform: Scheduling, Autoscaling, and Scale with KAITO and llm-d
- Beyond One Inference Topology: Evolving Kubernetes-Native LLM Serving with KAITO and llm-d
- Kubernetes-Native Distributed Inference After P/D: Intelligent Scheduling, Cache Tiers, and Platform Design
- What Comes After Prefill/Decode? Building Smarter LLM Platforms on Kubernetes
</details>

---

## Session Type

Conference Session (35 min)

## Track

AI + ML + Intelligent Apps / Platform Engineering / Runtime

## Level

Intermediate

---

## Abstract (max 900 characters)

Prefill/decode disaggregation showed that LLM inference on Kubernetes is not one workload. Prefill and decode have different bottlenecks, different scaling signals, and different placement needs. Once that split works, the next challenge is no longer just model serving performance. It is platform design.

In this talk, we share what comes next for **KAITO** and **llm-d** after a working P/D deployment: **how we moved from the earlier Gateway API Inference Extension (GWIE)-based path to `llm-d-router`**, **why KAITO built on a Kubernetes-native routing and scheduling layer**, **how to support separate autoscaling for prefill and decode roles**, **how real-time cache state can improve request routing**, and **how tiered prefix cache can expand the effective cache working set across HBM, CPU RAM, and optional filesystem tiers**. We focus on practical platform lessons from running this system on Kubernetes.

---

## Description (max 1000 characters)

P/D disaggregation improves LLM serving, but it also makes the platform harder to run. Once requests are split across prefill and decode, teams need better answers for scaling, routing, cache management, and day-2 operations.

This session shares practical lessons from running KAITO with llm-d on Kubernetes. We show why the design moved from the earlier Gateway API Inference Extension (GWIE)-based path to llm-d-router, why KAITO built on a Kubernetes-native routing and scheduling layer, why prefill and decode need different autoscaling policies, how the current P/D integration model affects lifecycle and operability, how real-time cache state improves request routing, and how tiered prefix cache plus KV offload across HBM, CPU RAM, and optional filesystem tiers changes both cost and performance.

The goal is to give platform engineers a concrete design framework for the next stage of Kubernetes-native inference.

---

## Benefits to the Ecosystem

Attendees will learn:

1. **Why P/D is only the beginning** — Prefill/decode disaggregation is the first useful distributed inference topology, but not the end state. It creates the foundation for more intelligent routing, autoscaling, cache hierarchy, and larger-scale serving patterns.

2. **Why autoscaling must become role-aware** — Prefill and decode experience different bottlenecks and queue dynamics, so they cannot be scaled well by a single generic policy. We will show the concrete support model discussed after the move from the earlier GWIE-based path to `llm-d-router`.

3. **Why KAITO built on llm-d’s routing layer** — Why KAITO favored a Kubernetes-native routing and scheduling layer, and how that choice affects extensibility, control-plane boundaries, and ecosystem fit.

4. **What changed in the routing architecture** — Why the integration moved from the earlier GWIE-based path to `llm-d-router`, what the current P/D design gets right, and where it still creates operational friction today.

5. **How precise prefix-aware routing should evolve** — Why rough prefix heuristics are not enough, how KV events enable more accurate routing, and why this matters for TTFT, throughput, and cache locality.

6. **Why tiered prefix cache changes serving economics** — How GPU-tier and CPU-tier cache-aware routing, together with optional filesystem-backed offload, expand the effective cache working set for long-context and multi-turn workloads.

7. **Why Kubernetes needs a control-plane abstraction here** — What belongs in the model server, what belongs in llm-d's routing layer, and why KAITO should expose these capabilities as declarative platform APIs instead of hand-built runtime glue over time.

All components are open source: KAITO (CNCF Sandbox), llm-d, Gateway API Inference Extension (K8s SIG), and KEDA (CNCF Graduated).

---

## Talk Outline (35 min)

1. **Why P/D Was Only the First Step** (5 min)
   - What P/D solved: phase separation, utilization, TTFT/throughput tradeoffs
   - What it exposed: routing, autoscaling, cache, transport, and control-plane complexity
   - Why this is now a platform problem, not just a model-server problem

2. **Production Lessons from Running P/D on Kubernetes** (6 min)
   - The move from the earlier GWIE-based path to `llm-d-router`
   - Routing sidecars and decode-side placement rules in the current design
   - KV-transfer validation and side-channel pitfalls
   - Service, targetPort, env var, and label contracts

3. **Why KAITO Built on llm-d’s Routing Layer** (5 min)
   - Why KAITO favored a Kubernetes-native routing and scheduling layer for this control-plane model
   - Where that differs from more vertically integrated runtime paths, including options like Dynamo
   - What that choice preserves at the control-plane boundary and enables for ecosystem integration

4. **Next Step #1: Autoscaling for Prefill / Decode** (5 min)
   - Why prefill and decode have different queueing and saturation signals
   - Why a single autoscaler policy is not enough
   - How the current `llm-d-router`-based design supports separate autoscaling for the two roles

5. **Next Step #2: Routing Architecture Tradeoffs** (4 min)
   - What the current P/D integration model gets right
   - Where it creates lifecycle and operability challenges today
   - Which parts should stay in the current design and which parts should move as router capabilities mature

6. **Next Step #3: Precise Prefix-Cache Routing from KV Events** (5 min)
   - Limits of approximate prefix heuristics
   - How KV events improve cache-state visibility for routing
   - Why this matters for placement accuracy and latency

7. **Next Step #4: Tiered Prefix Cache Routing and KV Offload Across HBM / CPU / Filesystem** (4 min)
   - Why HBM-only cache reuse is not enough for long-context and multi-turn serving
   - How GPU-tier and CPU-tier cache-aware routing works with KV offload
   - Tradeoffs: locality, eviction, latency, shared storage, and operational cost

8. **Closing: What the Kubernetes Abstraction Should Look Like** (3 min)
   - KAITO as the control-plane layer
   - llm-d as the routing/scheduling layer
   - A concrete roadmap from the earlier GWIE-based path, to today’s `llm-d-router` integration, to the next platform improvements around autoscaling, routing precision, and cache tiers

---

## Speaker Bio

**Andy Zhang**

**Linbo He**

---

## Tags / Keywords

`kubernetes`, `llm-inference`, `gpu`, `kaito`, `llm-d`, `gateway-api`, `kv-cache`, `prefix-cache`, `routing`, `distributed-inference`, `wide-expert-parallelism`, `autoscaling`, `cncf`

---

## References

- KAITO project: https://github.com/kaito-project/kaito
- llm-d project: https://github.com/llm-d/llm-d
- llm-d Router: https://github.com/llm-d/llm-d-router
- Gateway API Inference Extension: https://github.com/kubernetes-sigs/gateway-api-inference-extension
- KEDA KAITO scaler: https://github.com/kaito-project/keda-kaito-scaler
- KubeCon NA 2026 P/D talk outline: https://github.com/andyzhangx/demo/blob/master/llm/kubecon-na-2026-pd-disaggregation.md
- KubeCon NA 2026 P/D CFP draft: https://github.com/andyzhangx/demo/blob/master/llm/kubecon-na-2026-cfp-pd-disaggregation.md
- Verified P/D config notes: https://github.com/andyzhangx/demo/blob/master/llm/pd-disaggregation/kaito/pd-working-config.md

---

## Notes

- This CFP intentionally does **not** center speculative decoding, because KAITO already supports it and it is no longer the most important differentiator for this talk.
- This CFP also avoids making E/P/D a primary storyline, to keep the session focused on the stronger platform arc: **platform architecture choice, autoscaling, routing precision, and cache hierarchy**.
- Suggested visual for the end of the talk: a roadmap slide with **past / current / next** swimlanes:
  - past: earlier GWIE-based path
  - current: `llm-d-router` with the current P/D integration model
  - next: role-aware autoscaling, more precise prefix-cache routing, and tiered prefix cache
- Consistent session framing: the talk should present `llm-d-router` plus the current P/D integration model as the **current** design, not as a fully completed future-state architecture.

---

## Venue and Hotel Planning

*Planning notes, separate from the CFP submission. Hotel information checked on December 15, 2026.*

- **Event:** KubeCon + CloudNativeCon Europe 2027, March 15–18, Barcelona, Spain.
- **Venue entrance:** Fira Gran Via **North Access / Hall 8**, Carrer del Foc, 37, 08038 Barcelona. Plan the hotel commute to this entrance, not the venue's south entrance.
- **Sources:** [Official venue and travel information](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/attend/venue-travel/#hotel-information) and [official bnetwork hotel booking portal](https://kubeconcloudnativecon2027.bnetwork.com/).

### Nearby Hotels

Distances and walking times below are the estimates displayed by bnetwork for **Fira Barcelona Gran Via (North Entrance - Hall 8)**. They are separate source estimates, not walking times calculated from the displayed distance; check the actual pedestrian route before travel. Rates are starting prices shown for **March 15 check-in to March 18 check-out, 2027 (3 nights)**, not guaranteed quotes for other dates.

| Hotel | Listed distance to north entrance | Estimated walk | Starting rate per night | Recommendation |
|---|---:|---:|---:|---|
| **Hotel SB Plaza Europa** | **640 m** | **8 min** | **€295** | **First choice for attending the conference:** short walk and lower price than AC Hotel Som. |
| AC Hotel Som by Marriott | 640 m | 8 min | €375 | Same short commute; consider if Marriott is preferred and the higher rate fits the budget. |
| Alexandre Fira Congress | 840 m | 10 min | €295 | Nearby alternative if SB Plaza Europa has no suitable room. |
| Hotel Porta Fira 4★ Sup | 950 m | 15 min | €295 | Same starting price, but a longer walk to the conference entrance. |
| Renaissance Barcelona Fira Hotel | About 1 km | 22 min | €319 | Consider for a Renaissance preference; less convenient for walking to this entrance. |

**Recommended:** [Hotel SB Plaza Europa via the official booking portal](https://kubeconcloudnativecon2027.bnetwork.com/en/Hotels/40bfb62d-725e-4ed0-b91d-7486268f5b23). At the listed starting rates, 3 nights cost **€885**, versus **€1,125** at AC Hotel Som, a **€240** difference before additional fees and local taxes.

### Booking Caveats

- The official block rates include **breakfast and 10% VAT (Value Added Tax)**. VAT is already included in the displayed price; **local tourist tax is additional**.
- Full room and VAT payment is required at booking. Credit-card payment adds a **2.5% fee**.
- The published cancellation penalty is **50% of cancelled room-night costs from December 12, 2026 through February 8, 2027**, and **100% from February 9, 2027 onward**. If travel approval, visa or dates are uncertain, compare refundable rates on the hotel website or corporate travel portal before booking.
- The official room block closes **February 8, 2027 at 23:59 CET**, or earlier if sold out. Rates and availability can change; recheck the actual stay dates, especially if arriving March 14.
