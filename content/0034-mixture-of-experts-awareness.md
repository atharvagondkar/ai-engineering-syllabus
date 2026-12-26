---
title: Mixture-of-experts awareness
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 34
---
# Mixture-of-experts awareness

> B3. LLM and foundation-model fluency [P0/L2]

## Definition
Mixture-of-experts (MoE) architectures replace dense feed-forward layers with many expert sub-networks and a router (gating network) that activates only a few experts per token (top-k, commonly k=1–8). Total parameters are large; active parameters per token are far smaller, decoupling model capacity from per-token compute.

## Intuition
A hospital with specialists: every patient sees the relevant two doctors, not the whole staff. MoE models store knowledge across many experts — total parameters in hundreds of billions — while each token pays compute for only the routed experts, giving dense-model-beating quality at lower inference FLOPs, at the cost of memory to hold all experts and routing complexity.

## How it works / Formal theory
```
Router: g = softmax(W_r x); select top-k experts; y = Σ_{i∈topk} g_i · Expert_i(x)
Active params/token ≈ attention + k × expert_size  (≪ total params)
```
Training challenges: load balancing (auxiliary loss encouraging uniform expert utilisation, preventing router collapse to few experts), expert capacity limits with token dropping/overflow handling, communication overhead in distributed training (all-to-all expert parallelism across GPUs). Inference: all expert weights must reside in memory (or be swapped), so memory footprint reflects total params while compute reflects active params — memory-bandwidth-bound decoding reads routed expert weights per token. Fine-tuning MoE: router behaviour shifts, experts specialise; LoRA placement and learning rates need care. Quantisation helps memory. Examples of MoE families include Mixtral, DeepSeek-V2/V3-style, Qwen-MoE, and frontier closed models widely reported as MoE.

Quality/cost intuition: a 400B-total/40B-active MoE may match dense quality well above 40B while costing decode compute near 40B dense — but serving needs memory for 400B weights (800 GB at bf16, 200 GB at int4) across multiple GPUs, so infrastructure cost does not fall proportionally.

## Diagram

```text
+-----------------------+
| Token hidden state    |
+-----------------------+
            |
            v
+-----------------------+
| Router scores experts |
+-----------------------+
            |
            v
+-----------------------+
| Top-k experts compute |
+-----------------------+
            |
            v
+-----------------------+
| Weighted combine      |
+-----------------------+
            |
            v
+-----------------------+
| Next layer            |
+-----------------------+
```

## Worked example
Hypothetical comparison: dense 70B vs MoE 240B total / 35B active per token. Decode FLOPs/token ≈ 2×active params: dense 140 GFLOPs, MoE 70 GFLOPs — MoE theoretically 2× cheaper compute. Memory bf16: dense 140 GB, MoE 480 GB — MoE needs more GPUs or aggressive quantisation (int4: 120 GB). At batch size 1, decode is memory-bandwidth-bound: reading routed weights dominates; MoE advantage shrinks. At large batch, compute efficiency and expert utilisation improve MoE economics. Procurement lesson: compare tokens/second/dollar at your batch/latency profile, not parameter headlines.

Shared-expert designs combine always-active shared experts capturing common knowledge with routed specialists, improving stability. Fine-grained expert segmentation (many small experts, higher top-k) increases routing combinations and specialisation. For buyers of API models, MoE internals matter mainly through pricing/latency behaviour; for self-hosters, expert parallelism across GPUs, all-to-all communication, and load imbalance under real traffic determine achieved throughput. Benchmark on representative prompts and batch profiles before committing hardware.

Distillation from MoE teachers into dense students is a common route to simpler serving.

Routing decisions can leak information about inputs through timing/expert patterns in shared serving; multi-tenant MoE deployments should consider side-channel and isolation requirements for sensitive workloads.

Capacity planning must model expert-load skew under real prompts, not uniform-routing assumptions.

Interview answers should state total params, active params, top-k, and memory footprint together; any subset misleads.

Research directions include expert pruning/merging for deployment, cache-aware routing that favours already-loaded experts, and hybrid dense–MoE stacks. For practitioners, the durable skill is arithmetic: active compute, total memory, bandwidth, batch effects, and measured throughput on representative traffic.

When comparing API models, ask whether pricing reflects active compute or total capacity; MoE economics explain otherwise puzzling price/performance points across providers.

Load imbalance also affects tail latency: a hot expert queues tokens while others idle, so p95 latency can degrade even when average throughput looks healthy.

Expert-choice routing, where experts select tokens, is an alternative balancing strategy with different quality/latency trade-offs.

State assumptions explicitly in capacity plans.

## Comparisons & trade-offs
| Aspect | Dense | MoE |
|---|---|---|
| Total params | = active params | ≫ active params |
| Compute/token | 2×params | 2×active params |
| Memory | Params × bytes | Total params × bytes (large) |
| Training complexity | Standard | Routing, load balance, all-to-all |
| Fine-tuning | Straightforward | Router/expert dynamics |
| Serving | Predictable | Expert placement, batching effects |
| Quality per FLOP | Baseline | Higher, if routing works |

## Failure modes & traps
Quoting total parameters as capability or active parameters as cost without the other; memory under-provisioning for expert weights; router collapse/load imbalance in fine-tuning; token dropping under capacity limits degrading quality silently; latency variance from expert routing patterns; assuming MoE automatically cheaper to serve at small batch. Also expert specialisation is emergent and messy — experts do not cleanly equal topics/languages.

## Interview follow-ups
**Q1. MoE value proposition?** Capacity (total params) decoupled from compute/token (active params); better quality per FLOP.
**Q2. Router collapse prevention?** Load-balancing auxiliary loss, capacity limits, router noise/z-loss variants.
**Q3. Serving bottleneck?** Memory for all experts + bandwidth reading routed weights; batch size changes economics.
**Q4. Top-k choice?** Higher k: quality/compute up; k=1 cheapest, routing errors costlier; k=2–8 common.
**Q5. Fine-tuning MoE cautions?** Router shift, expert imbalance, lower LR, evaluate slices; LoRA targeting decisions.

## Cheat sheet
- Router top-k experts per token; y=Σ g_i·Expert_i(x).
- Compute ∝ active params; memory ∝ total params — quote both.
- Load-balancing loss prevents router collapse; capacity limits may drop tokens.
- Serving economics depend on batch size and quantisation, not headlines.
- Expert specialisation is emergent, not clean topic assignment.
