---
title: Transformer/LLM internals for engineers
group: Latest — Dec 2026 update
order: 266
---
# Transformer/LLM internals for engineers

> L6. Models, post-training & inference (2026)

## Definition

Transformer internals for engineers means the mechanics that explain LLM behaviour and costs without training one: tokenisation, embeddings, self-attention (queries, keys, values), feed-forward layers, residual streams, the KV cache, context-length scaling, sampling (temperature, top-p), and reasoning/test-time compute. These internals predict practical phenomena — why long contexts cost quadratically in prefill, why generation is memory-bandwidth-bound, why the middle of a long prompt gets lost, why cached prefixes are cheap.

## Intuition

An LLM is a next-token prediction machine: text becomes tokens, tokens become vectors, layers of attention let each position gather information from earlier positions, and a final projection scores every vocabulary token as the next one. Everything engineers observe — streaming latency, prompt-cache discounts, context rot, sampling randomness, reasoning-token bills — falls out of that loop and the arithmetic of attention and memory bandwidth.

## How it works / Formal theory

Tokenisation (BPE-style) splits text into subword units; ~4 characters per token in English, far fewer for code, numbers, and many non-English scripts — token counts, not characters, drive cost and context limits. Each token embeds to a vector (dimension d_model, e.g. 4,096–12,288), position information is injected (RoPE rotary embeddings in most modern models), and N transformer layers refine representations. Self-attention per layer:

```
Attention(Q,K,V) = softmax(QK^T / sqrt(d_k)) V
Q = X Wq, K = X Wk, V = X Wv     # per head; multi-head = parallel heads
causal mask: position i attends only to positions <= i
```

Prefill processes the whole prompt in parallel: attention cost O(n²·d) in sequence length n — doubling context roughly quadruples prefill attention compute, which is why long prompts cost time before the first output token. Decode generates one token at a time; each step attends over cached keys/values of all previous positions. The KV cache stores those K/V vectors per layer:

```
KV cache bytes = 2 (K and V) * layers * kv_heads * head_dim * seq_len * bytes
example: 80 layers, 8 kv_heads (GQA), head_dim 128, seq 100k, fp16:
  2 * 80 * 8 * 128 * 100,000 * 2 B ≈ 32.8 GB for ONE sequence
```

That arithmetic explains context pricing, concurrency limits, grouped-query attention (GQA/MQA sharing KV heads), KV quantisation, and prompt caching (reuse KV for a shared prefix instead of recomputing prefill). Decode is memory-bandwidth-bound: each token step streams model weights from HBM, so tokens/second ≈ memory bandwidth / weight bytes — batching amortises weight reads across sequences, which is why serving throughput scales with batch size while single-stream latency does not.

Sampling: logits → temperature scaling → softmax → top-p/top-k truncation → sample. Temperature 0 is greedy argmax (near-deterministic, still hardware/batch nondeterminism); higher temperature flattens distribution for diversity at accuracy cost. Reasoning models spend test-time compute generating internal thinking tokens before answering — accuracy on hard problems rises with thinking budget, billed as output tokens and latency; budget control is an engineering knob, not just a model property. Mixture-of-experts variants activate a subset of feed-forward experts per token, decoupling parameter count from per-token compute.

## Diagram

```text
  transformer internals:
  tokens --> embeddings + RoPE --> N x [attention | MLP] --> logits
  Attention(Q,K,V) = softmax(QK^T / sqrt(d_k)) V
  prefill: parallel over prompt, O(n^2) attention, builds KV cache
  decode: 1 token/step over cached K/V, memory-bandwidth-bound
  tok/s ~= bandwidth / weight bytes (batching amortises reads)
```

## Worked example

Hypothetical: sizing a self-hosted 70B-parameter model, fp16 weights = 140 GB, on GPUs with 3 TB/s aggregate HBM bandwidth. Single-stream decode ceiling ≈ 3,000 GB/s ÷ 140 GB ≈ 21 tokens/s before overheads — matching observed ~15–20 tok/s. Quantising to int8 halves weight bytes → roughly double decode speed, small quality cost. Context: 32k-token prompts with the KV example scaled (80 layers, GQA 8 heads) ≈ 10.5 GB KV per sequence; a 80 GB GPU holding int8 weights (70 GB) leaves little room — concurrency collapses, so the team either quantises KV, caps context, or adds GPUs with tensor parallelism. Prompt caching the shared 3k-token system prefix removes its prefill from every request, cutting time-to-first-token measurably. Each decision is arithmetic from internals, not vendor folklore.

## Comparisons & trade-offs

| Concept | Engineering consequence | Lever |
|---|---|---|
| BPE tokenisation | Cost/context in tokens; numbers/code/scripts tokenise poorly | Count tokens, not chars; format numbers carefully |
| Attention O(n²) prefill | Long prompts: slow, expensive first token | Retrieval over stuffing; prompt caching |
| KV cache growth | Context × concurrency memory wall | GQA models, KV quantisation, prefix sharing |
| Decode bandwidth-bound | Single-stream tok/s ceiling | Quantisation, batching, speculative decoding |
| Temperature/top-p | Diversity vs accuracy/reproducibility | 0 for extraction, higher for generation |
| Reasoning tokens | Accuracy on hard tasks, billed as output | Thinking budgets by task difficulty |
| MoE sparsity | Large capacity, lower per-token compute | Routing quality, memory for all experts |
| Context rot / lost-in-middle | Attention dilution over long inputs | Curation, ordering, retrieval |

## Failure modes & traps

- Budgeting context in characters/words; tokenisation of code, JSON, and non-English text blows estimates.
- Assuming long context is free because it fits: prefill cost, KV memory, and attention dilution all scale against you.
- Expecting temperature 0 to guarantee identical outputs across batches/hardware; it minimises, not eliminates, variance.
- Ignoring KV cache in capacity planning; concurrency targets fail at long context.
- Paying reasoning budgets on trivial tasks; route by difficulty, cap thinking tokens.
- Treating attention maps as explanations of model decisions; they are suggestive, not faithful accounts.

## Interview follow-ups

**Q1. Why is prefill parallel but decode sequential?** Prefill knows all prompt tokens, so attention computes in parallel (compute-bound, O(n²)). Decode generates tokens one at a time, each depending on the last, reusing KV cache (bandwidth-bound).

**Q2. What is the KV cache and why does it matter?** Stored keys/values per layer/position avoiding recomputation; its size (layers × kv_heads × head_dim × seq_len) caps context and concurrency, and enables prompt caching.

**Q3. Why does quantisation speed up decode?** Decode streams weights from memory per token; fewer bytes per weight means higher tokens/second at the same bandwidth, with modest quality trade-off.

**Q4. Temperature vs top-p?** Temperature rescales the whole distribution; top-p truncates to the smallest set covering probability p. Both control diversity; extraction wants near-greedy, creative generation wants controlled randomness.

**Q5. Reasoning/test-time compute trade-off?** More thinking tokens raise accuracy on hard multi-step problems, billed as output cost and latency. Budget by task difficulty and verify gains on evals.

## Deep dive — derivations, edge cases and decision rules

### Scaling inside the attention dot product

Queries and keys are vectors whose components are often modelled, at initialisation, as roughly independent with unit variance. Their dot product sums $d_k$ such products, so its variance grows proportionally to $d_k$ and its standard deviation grows as $\sqrt{d_k}$. Without correction, large head dimensions produce extreme logits, softmax saturates toward one position, and gradients through the attention weights become tiny. Dividing by $\sqrt{d_k}$ restores a scale at which softmax remains sensitive to differences without collapsing prematurely.

$$
\mathrm{Var}(q\cdot k)\approx d_k, \qquad \mathrm{Attention}(Q,K,V)=\mathrm{softmax}\left(\frac{QK^{T}}{\sqrt{d_k}}\right)V
$$

Prefill and decode stress different resources. Prefill forms attention interactions among prompt positions, so the attention portion grows quadratically with prompt length, although projections and feed-forward layers grow linearly and may dominate at moderate lengths. Decode reuses cached keys and values, avoiding recomputation of earlier positions, but each generated token still reads model weights and an expanding KV cache. Grouped-query attention reduces cache traffic by sharing key and value heads across several query heads. Rotary position embeddings encode relative offset through rotations in query-key space, which helps length generalisation but does not grant unlimited effective context. Attention dilution, training-length limits, and retrieval of irrelevant material still degrade answers long before the advertised window fills.

### A second, quantified scenario

Consider a hypothetical 48-layer model with model width 6,144, six KV heads, head dimension 128, and fp16 cache storage. For a 24,000-token sequence, KV memory is $2 \times 48 \times 6 \times 128 \times 24{,}000 \times 2$ bytes, approximately 3.54 GB for one sequence. Sensitivity to context is linear for cache but quadratic for prefill attention. Extending the prompt to 96,000 tokens raises KV memory to about 14.2 GB per sequence, while attention arithmetic rises roughly sixteenfold. Using the approximation $4Ln^2d$ floating-point operations for query-key products and value mixing across $L$ layers gives about $6.8\times10^{14}$ operations at $n=24{,}000$ and $d=6{,}144$; at an effective 350 TFLOP/s, that component alone takes near 1.9 seconds. The same estimate at 96,000 tokens exceeds thirty seconds before projections, feed-forward work, memory movement, and queueing. Real kernels, sparsity, and hardware differ, yet the scaling lesson survives: long prompts tax first-token latency far more aggressively than they tax cache size.

### Behavioural consequences engineers misread

Tokenisers split rare names, numbers, and some scripts into many pieces, so equal character counts can imply very unequal cost and reasoning difficulty. Repeated boilerplate in a prompt consumes attention budget and may anchor the model on stale instructions. Sampling temperature interacts with truncation: high temperature with tight top-p can still produce conservative text, while modest temperature over a flat distribution can wander. Greedy decoding can loop because the locally most likely continuation reinforces its own phrasing. Mixture-of-experts routing may send unusual tokens to undertrained experts, creating slice-specific failures hidden by average benchmarks. Quantisation error is not uniform across layers or activation outliers, so equal bit widths do not guarantee equal quality loss. Reasoning traces can also contain confident but invalid intermediate steps; more test-time tokens help only when the model can search, verify, or backtrack effectively.

### Rules derived from the mechanics

- If p95 prompt length doubles, then budget roughly four times the prefill attention work and remeasure time to first token before promising the same SLO.
- If KV cache per sequence multiplied by target concurrency exceeds half of GPU memory, then reduce context, quantise cache, share prefixes, or add replicas.
- If extraction requires exact values, then use near-greedy sampling plus schema validation rather than relying on temperature alone.
- If a language or code slice tokenises at twice the English rate, then set its context and cost budgets in tokens measured on that slice.
- If reasoning-token spend rises without eval gains on hard cases, then cap thinking by task class and route trivial requests to a non-reasoning path.

### Sources

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [RoFormer: Enhanced Transformer with Rotary Position Embedding](https://arxiv.org/abs/2104.09864)

## Cheat sheet

- Attention: softmax(QKᵀ/√d_k)V, causal mask, multi-head; RoPE positions.
- Prefill O(n²) compute; decode bandwidth-bound, ~bandwidth ÷ weight bytes tok/s.
- KV cache = 2 × layers × kv_heads × head_dim × seq × bytes; drives context/concurrency.
- GQA, KV quantisation, prompt caching, batching, speculative decoding are the levers.
- Tokens drive cost; temperature/top-p control sampling; reasoning tokens are billed output.
