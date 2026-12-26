---
title: MoE serving and routing
group: Latest — Dec 2026 update
order: 401
---
# MoE serving and routing

> L17. Models, post-training & AI security latest (2026)

## Definition

Mixture-of-Experts (MoE) serving runs models where each transformer layer contains many expert feed-forward networks and a router sends each token to a small subset (top-k) of experts. Total parameters are large, but active parameters per token are much smaller. Serving must place experts across GPUs (expert parallelism), route tokens via all-to-all communication, and absorb load imbalance when popular experts attract disproportionate traffic.

## Intuition

A dense model uses every parameter for every token. An MoE model is a hospital with specialists: total staff is huge, but each patient sees two doctors. Capacity and knowledge scale with total experts; per-token compute scales with active experts. The serving catch is logistics — tokens must travel to wherever their specialists sit, and a famous specialist creates a queue.

## How it works / Formal theory

Router computes gating scores per token, selects top-k experts (k=1, 2 or more, sometimes with shared always-on experts), weights outputs by gate values. Training uses load-balancing losses; inference imbalance remains because real traffic differs from training mix. Expert parallelism shards experts across GPUs; each layer requires dispatch all-to-all (tokens to expert owners) and combine all-to-all (results back). Capacity factor caps tokens per expert per batch; overflow tokens are dropped (training) or rerouted/queued in serving designs that avoid dropping.

```text
active_params/token ~= attention + shared_experts + k x expert_params
memory = total_params x dtype_bytes   (all experts must reside somewhere)
all_to_all_bytes/layer ~= tokens x k x hidden_size x dtype_bytes (dispatch + combine)
step_time = max over GPUs of expert_compute + comm_time   # straggler sets pace
```

Memory is the headline constraint: a hypothetical 235B-total/22B-active MoE in FP8 needs ~235 GB for weights across the fleet despite dense-22B-like compute. Quantisation and expert offloading (CPU/NVMe for cold experts) trade latency for capacity. Attention parts may use tensor/data parallelism while experts use EP, giving hybrid layouts. Router decisions also affect prefix caching less than dense, but batching efficiency depends on grouping tokens by expert.

## Diagram

```text
+--------------------------------------------------------------------+
| MoE serving and routing                                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Total params set memory; top-k active params set compute/token  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. EP all-to-all per layer; fabric quality caps EP degree          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Step time set by hottest GPU, not average load                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Replicate/rebalance hot experts from production routing stats   |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: 128 experts, top-2 routing, batch 4,096 tokens per step across 8 GPUs (16 experts each). Balanced load: each expert receives `4096x2/128 = 64` tokens. If routing skew makes the hottest expert receive 4x average (256 tokens) while its GPU also hosts other popular experts, that GPU's expert compute may double the step time while others idle — throughput halves despite average utilisation looking fine. Mitigations: replicate hot experts on multiple GPUs and split their tokens, rebalance expert placement using observed routing statistics, use capacity-aware routing, or add shared experts absorbing common patterns. Measure per-expert token counts in production; placement based on training-time balance decays as traffic shifts.

## Comparisons & trade-offs

| Aspect | Dense model | MoE model |
|---|---|---|
| Parameters | All active | Total >> active |
| Compute/token | Scales with total | Scales with top-k active |
| Memory | Weights = active size | Weights = total size, fleet-wide |
| Communication | TP all-reduce if sharded | EP all-to-all every MoE layer |
| Load balance | Uniform | Router skew, stragglers |
| Quality per FLOP | Baseline | Often better at scale |
| Serving complexity | Mature | Placement, replication, capacity policy |

## Failure modes & traps

- Sizing fleet by active parameters and forgetting total weights must fit in aggregate HBM (or be offloaded with latency cost).
- All-to-all over slow interconnect: EP across Ethernet nodes can dominate step time.
- Hot-expert stragglers invisible in average GPU utilisation; monitor per-expert/per-GPU token load and step-time distribution.
- Token dropping under capacity caps silently degrading quality in serving configurations inherited from training.
- Expert placement fixed at launch while traffic mix drifts; periodic rebalancing/replication needed.
- Quantising experts unevenly without quality tests; rarely-used experts may matter for tail domains.
- Batch too small: tokens per expert tiny, kernel efficiency collapses; MoE wants large batches.

## Interview follow-ups

**Q1. Why MoE if memory is huge?** Model answer: quality per FLOP and per-token latency resemble the active size, while knowledge capacity resembles total size; worthwhile when memory is cheaper than compute/latency.

**Q2. How handle hot experts?** Model answer: replicate hot experts across GPUs, split tokens, rebalance placement from observed routing, capacity-aware routing, monitor straggler step times.

**Q3. EP interconnect requirement?** Model answer: all-to-all dispatch/combine per MoE layer on critical path; NVLink-class fabric strongly preferred, EP degree limited by fabric.

**Q4. MoE vs dense at equal quality — cost?** Model answer: compare fleet GPU count (memory-driven for MoE) and goodput; MoE wins when active-compute savings outweigh extra memory/communication.

**Q5. Small-batch latency serving of MoE?** Model answer: many experts idle, per-expert batches tiny, communication overhead relatively large; consider dense model or expert pruning/quantisation for latency tiers.

## Cheat sheet

- Total params set memory; top-k active params set compute/token.
- EP all-to-all per layer; fabric quality caps EP degree.
- Step time set by hottest GPU, not average load.
- Replicate/rebalance hot experts from production routing stats.
- Large batches amortise expert routing; small batch suffers.
- No silent token dropping in serving; capacity policy is a quality decision.

Deployment validation should include routing-statistics collection from day one: per-expert token share, per-GPU step time, all-to-all time fraction and quality by domain. Without that telemetry, MoE performance problems present as mysterious latency tails with healthy-looking average utilisation, and placement decisions become guesswork. With it, expert replication and rebalancing become routine capacity operations rather than emergency surgery.
