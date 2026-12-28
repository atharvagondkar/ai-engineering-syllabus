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

## Deep dive — derivations, edge cases and decision rules

In a mixture-of-experts layer, a router computes logits $z = W_r x$ for token representation $x$, converts them to gates, and keeps only the top-$k$ experts. A common form renormalises the selected gates:

$$g_i = \frac{\exp(z_i)}{\sum_{j \in \text{top-}k} \exp(z_j)} \;\; \text{for } i \in \text{top-}k, \qquad y = \sum_{i \in \text{top-}k} g_i \, E_i(x)$$

Compute per token scales with active parameters, roughly $2N_{\text{active}}$ FLOPs for the matrix multiplies, while memory scales with total parameters $N_{\text{total}}$. That asymmetry is the whole story: MoE buys capacity (knowledge stored across experts) without proportional per-token compute, but the serving bill still includes holding every expert in GPU memory and reading the routed experts' weights for each token, so decode is often memory-bandwidth-bound rather than FLOP-bound. Training must stop the router collapsing onto a few favourite experts, which would waste capacity and overload those experts. Switch-style auxiliary losses penalise imbalance, $\mathcal{L}_{\text{aux}} = \alpha N \sum_i f_i P_i$, where $f_i$ is the fraction of tokens dispatched to expert $i$, $P_i$ is the mean router probability for that expert, and $N$ is the expert count; the product is minimised by uniform routing. Expert capacity caps tokens per expert per batch at a capacity factor times the fair share, and tokens beyond capacity are dropped or rerouted — a quality leak that appears exactly on unusual inputs that all route to the same specialist.

**Second worked example (hypothetical).** Consider a model with 47B total and 13B active parameters per token (top-2 of 8 experts). Dense-equivalent compute intuition: about $2\cdot13\text{B}=26$ GFLOPs/token versus $2\cdot47\text{B}=94$ GFLOPs for a dense 47B model. But bf16 weights occupy roughly 94 GB, versus 26 GB for a dense 13B model, so the MoE needs multiple GPUs or int4 quantisation (about 23.5 GB) before KV cache. Now routing imbalance: in a batch of 1,024 tokens with top-1 routing across 8 experts, fair share is 128 tokens/expert; with capacity factor 1.25, capacity is 160. If a code-heavy batch sends 210 tokens to the code expert, 50 tokens overflow — 24% of that expert's tokens and 4.9% of the batch get dropped, passed through residually, or sent to a second choice, depending on implementation. Sensitivity to $k$: raising top-$k$ from 1 to 2 roughly doubles expert compute and weight-read traffic but usually improves quality and smooths routing; top-8 of many small experts (fine-grained MoE) increases combinatorial expert combinations at the same active budget, at the cost of more all-to-all communication when experts live on different GPUs.

Edge cases follow from distribution and deployment. Small-batch latency can be worse than a dense model of equal active size because each token touches different experts, defeating weight reuse in cache; MoE shines at large batch throughput, not single-user latency. Expert parallelism adds all-to-all network traffic per MoE layer, so interconnect bandwidth becomes a first-order serving constraint. Fine-tuning shifts router behaviour: experts specialise further, load balance can degrade, and LoRA adapters placed only on attention may underfit tasks needing expert adaptation, while training the router itself risks destabilising assignments. Quantisation error is uneven across experts — rarely used experts may quantise poorly and fail on exactly the niche inputs that route to them. Interpretability claims also need care: experts often specialise by token type or syntax rather than clean human topics, so "the maths expert" is usually a story, not a mechanism.

Decision rules: (1) compare MoE candidates on active parameters for compute, total parameters for memory, and measured tokens/second at your batch size — never on total parameters alone; (2) prefer MoE when you have memory-rich, high-throughput serving and want capacity beyond your dense compute budget; prefer dense when latency at small batch, single-GPU deployment, or simple fine-tuning dominates; (3) ask how overflow tokens are handled and test with homogeneous batches (all code, all one language) that stress one expert; (4) budget interconnect and KV cache alongside weights before committing to a GPU count; (5) re-evaluate quality after quantisation per domain slice, since aggregate scores hide expert-specific damage. For most application engineers MoE is a serving-economics fact to price correctly, not an architecture to train.

### Sources
- Fedus, Zoph and Shazeer, Switch Transformers: https://arxiv.org/abs/2101.03961
- Jiang et al., Mixtral of Experts: https://arxiv.org/abs/2401.04088

## Cheat sheet
- Router top-k experts per token; y=Σ g_i·Expert_i(x).
- Compute ∝ active params; memory ∝ total params — quote both.
- Load-balancing loss prevents router collapse; capacity limits may drop tokens.
- Serving economics depend on batch size and quantisation, not headlines.
- Expert specialisation is emergent, not clean topic assignment.
