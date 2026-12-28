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

## Deep dive — derivations, edge cases and decision rules

### Why sparsity buys capacity, priced in bytes moved

Let a layer hold $E$ experts, each a two-matrix feed-forward block with hidden width $d$ and intermediate width $m$. One expert therefore owns roughly $2dm$ parameters, and the layer owns $2Edm$ before attention is counted. A router computes logits $z = W_r x$ for token state $x$, converts only the largest $k$ logits into weights, and returns $y = \sum_{i \in S} \tilde{g}_i E_i(x)$, where $S$ is the selected set and $\tilde{g}$ is renormalised over that set. Arithmetic per token scales with $k$, not $E$: about $2 \cdot k \cdot 2dm$ FLOPs for the expert block. Storage scales with $E$. That asymmetry is the whole design. Doubling $E$ while holding $k$ fixed roughly doubles stored knowledge-bearing parameters at nearly unchanged per-token arithmetic, whereas doubling $k$ doubles arithmetic for a smaller, usually diminishing, quality gain. Decode, however, is often bandwidth-bound rather than FLOP-bound. At batch size $B$, distinct tokens may summon distinct experts, so bytes read per step approach $\min(E, Bk)$ expert blocks. Sparsity thus helps most when batches are large enough to amortise each fetched expert across many tokens, yet not so large that every expert is fetched anyway and the layer behaves like a dense block with extra dispatch traffic.

Load balance enters training through an auxiliary penalty. If $f_i$ is the fraction of tokens dispatched to expert $i$ and $P_i$ is mean router probability for that expert, a Switch-style term is:

$$
\mathcal{L}_{aux} = \alpha E \sum_{i=1}^{E} f_i P_i
$$

The product punishes experts that are both frequently chosen and confidently chosen. Its minimum under uniform routing is $\alpha$, while total collapse onto one expert gives $\alpha E$, an $E$-fold larger penalty. Capacity adds a second constraint: with capacity factor $c$, each expert accepts at most $c \cdot Bk/E$ tokens in a step, and overflow tokens are dropped, rerouted, or passed through residually depending on implementation.

### A second sizing exercise, with sensitivity

Suppose a hypothetical 48-layer model has $d = 4096$, $m = 8192$, $E = 128$, and $k = 4$. Each expert holds $2 \times 4096 \times 8192 \approx 67.1$ million parameters, so experts total $48 \times 128 \times 67.1\text{M} \approx 412$ billion parameters, while active expert parameters per token are $48 \times 4 \times 67.1\text{M} \approx 12.9$ billion. At one byte per parameter after 8-bit quantisation, weights alone need about 412 GB, before KV cache and activations. Sensitivity: raising $k$ from 4 to 8 leaves storage untouched but doubles active expert parameters to roughly 25.8 billion and doubles expert FLOPs per token; if expert arithmetic was 60% of decode time, total decode time rises by about 60%, not 100%, because attention and sampling stay fixed. Conversely, halving $E$ to 64 halves storage to roughly 206 GB but removes half the specialised capacity while barely changing latency at small batch. The two knobs answer different questions, and conflating them produces bad procurement.

### Where the mechanism breaks

Router collapse can reappear during fine-tuning on a narrow corpus, because gradient signal repeatedly rewards a few experts; utilisation histograms by layer expose this earlier than loss curves do. Token dropping is benign in pretraining averages yet harmful for rare-token slices: code identifiers, minority-language tokens, or numerals may overflow the very experts they need, silently degrading exactly the tail a buyer cares about. Expert parallelism adds all-to-all communication whose latency grows with node count and shrinks with tokens per expert, so a configuration that wins in a large training cluster can lose on four GPUs at concurrency eight. Quantising experts independently can also distort router calibration, since small logit shifts change which experts are selected, not merely how accurately a fixed expert computes.

### Decision rules

- If concurrency is routinely below about 16 sequences and weights exceed one node's memory, then prefer a dense model or an API over self-hosting the MoE checkpoint.
- If p95 latency matters more than throughput, then benchmark at production batch sizes and reject designs whose all-to-all dispatch adds more than roughly 15% to step time.
- If any expert receives under 0.3× or over 3× the uniform token share on representative traffic, then investigate routing before scaling traffic or fine-tuning further.
- If dropped-token rate exceeds about 0.5% overall, or any protected slice drops at twice the average rate, then raise capacity factor or reroute overflow rather than accepting the loss.
- If memory fits only after aggressive 4-bit expert quantisation, then require slice-level evals, because selection changes can hurt tails that aggregate scores hide.

### Sources

- Fedus, Zoph and Shazeer, Switch Transformers: https://arxiv.org/abs/2101.03961
- Jiang et al., Mixtral of Experts: https://arxiv.org/abs/2401.04088

## Cheat sheet

- MoE: many experts, router activates top-k per token; capacity decouples from compute.
- Active params → FLOPs/latency/price; total params → memory/hosting.
- Load balancing prevents router collapse; expert parallelism serves at scale.
- Batching efficiency decides whether MoE economics actually materialise.
- Most frontier models are MoE; read model cards accordingly.
