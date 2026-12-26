---
title: Mixture-of-experts
group: TRACK C — AI Engineering (builder track)
order: 211
---
# Mixture-of-experts

> C12. Frontier and advanced awareness [P2/L1]

## Definition

Mixture-of-experts (MoE) is a neural architecture in which feed-forward layers are replaced by many parallel "expert" sub-networks, and a learned router (gating network) activates only a few experts per token. Total parameters can be enormous — hundreds of billions — while active parameters per token stay modest, decoupling model capacity from per-token compute. Most frontier open and closed models now use sparse MoE designs.

## Intuition

A dense model is one generalist who must know everything and think about everything for every word. An MoE model is a hospital: hundreds of specialists on staff, but each patient sees only the two or three relevant ones. The hospital's total knowledge is vast, yet each consultation is quick. The router is triage — and like triage, if it sends everyone to the same popular specialist, queues form while others idle.

## How it works / Formal theory

In each MoE layer, the router scores experts for a token and selects top-k (commonly k=1, 2 or 8 of 64–256 experts). The token's representation is processed by the chosen experts and combined weighted by router probabilities:

```
g = softmax(W_router x)          # scores over E experts
top-k experts selected; y = sum_i g_i * Expert_i(x)
active_params ≈ attention + k * expert_size   (<< total_params)
```

Training challenges: load balancing (auxiliary losses or bias adjustments prevent router collapse onto few experts), expert capacity limits (tokens dropped or rerouted when an expert is oversubscribed), and communication overhead in distributed training (all-to-all token dispatch across GPUs). Inference implications: memory must hold all experts (weights are large even if compute is sparse), so serving needs big-memory GPUs or expert parallelism across devices; batching matters because different tokens activate different experts — small batches underutilise hardware. Quantisation and expert offloading help fit models. Quality-wise, MoE gives more capacity per FLOP than dense models, which is why frontier labs adopted it; routing also yields mild specialisation (experts correlate with languages/domains) though not cleanly interpretable skills.

For builders, MoE mostly surfaces as: model cards quoting total vs active parameters (e.g. "235B total, 22B active"), pricing/latency reflecting active compute, and self-hosting memory requirements reflecting total size.

## Diagram

```text
  token x --> [router: g = softmax(W_router x)] --> top-k experts
              +---------+ +---------+ +---------+
              | expert 1| | expert 7| | expert23|  (of E total)
              +----+----+ +----+----+ +----+----+
                   +--- weighted sum ---+--> next layer
  total params huge, active params per token small;
  risks: routing collapse, expert load imbalance, memory footprint
```

## Worked example

Hypothetical comparison: a dense 70B model vs an MoE model with 240B total and 24B active parameters. Per-token FLOPs scale roughly with active parameters, so the MoE model costs about one-third the compute per token while often matching or beating the dense model on knowledge-heavy benchmarks. But weights at 2 bytes/parameter need ~480GB for MoE vs ~140GB for dense — the MoE model needs more GPUs just to hold it, and at low batch sizes those GPUs idle. A provider serving thousands of concurrent requests batches tokens across experts efficiently and wins; a team self-hosting for ten users pays for memory it barely uses and may be better served by the dense model or an API. Same architecture, opposite conclusions depending on serving scale.

For API consumers, MoE surfaces through behaviour rather than architecture diagrams: strong knowledge and multilingual performance at mid-tier prices, occasional inconsistency attributable to routing, and context/pricing tiers reflecting active compute. Fine-tuning offerings on MoE models may restrict which components train, affecting how much behaviour can shift. When evaluating MoE against dense alternatives, benchmark on your tasks at your batch/latency profile, and include tail latency — expert dispatch can widen p95 even when median speed impresses. Architecture awareness informs the questions; measurement still decides.

## Comparisons & trade-offs

| Architecture | Capacity per FLOP | Memory footprint | Serving profile |
|---|---|---|---|
| Dense | Baseline | = active params | Simple, predictable |
| Sparse MoE (top-k) | High | Total params (large) | Needs batching/expert parallelism |
| MoE + quantisation | High | Reduced (4/8-bit experts) | Quality trade-offs to validate |
| Small dense specialist | Low general capacity | Tiny | Cheap, fast, narrow |
| Ensemble of models | High but k× compute | Sum of models | Simple, expensive |

## Failure modes & traps

- **Reading total params as compute:** a 240B MoE with 24B active is not 3.4x a 70B dense model in cost or capability per token.
- **Underestimating memory:** self-hosting plans based on active params run out of GPU memory loading all experts.
- **Router collapse/load imbalance:** training or fine-tuning pathologies where few experts dominate; watch expert utilisation metrics.
- **Fine-tuning surprises:** LoRA on MoE models interacts with routing; small datasets can skew expert balance.
- **Latency variance:** expert dispatch across devices adds communication; tail latency differs from dense models at same throughput.
- **Assuming expert = skill:** routing specialisation is statistical, not a clean module you can swap or audit easily.

## Interview follow-ups

1. **Why does MoE improve capacity per FLOP?** Only top-k experts compute per token, so total knowledge capacity grows with expert count while per-token compute stays near the active subset.
2. **What does the router do and what goes wrong?** It scores and selects experts per token; without load-balancing, routing collapses onto few experts, wasting capacity and causing bottlenecks.
3. **Total vs active parameters — why both matter?** Active drives compute/latency/pricing; total drives memory and hosting footprint.
4. **When is MoE a poor self-hosting choice?** Low concurrency: you pay memory for all experts while batching is too small to utilise them; dense or API may be cheaper.
5. **How does MoE affect fine-tuning?** Adapter placement and router behaviour need care; monitor expert utilisation and validate quality per domain after tuning.

## Cheat sheet

- MoE: many experts, router activates top-k per token; capacity decouples from compute.
- Active params → FLOPs/latency/price; total params → memory/hosting.
- Load balancing prevents router collapse; expert parallelism serves at scale.
- Batching efficiency decides whether MoE economics actually materialise.
- Most frontier models are MoE; read model cards accordingly.
