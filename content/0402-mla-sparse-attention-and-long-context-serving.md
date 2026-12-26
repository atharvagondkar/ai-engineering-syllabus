---
title: MLA, sparse attention and long-context serving
group: Latest — Dec 2026 update
order: 402
---
# MLA, sparse attention and long-context serving

> L17. Models, post-training & AI security latest (2026)

## Definition

MLA (multi-head latent attention), sparse/sliding-window attention and context parallelism are techniques for serving very long contexts without KV-cache memory and attention compute exploding. MLA compresses keys/values into a low-dimensional latent vector per token; sparse attention restricts which positions each token attends to; context parallelism shards the sequence across GPUs.

## Intuition

Standard attention remembers every token in full detail and compares every new token against all of them: memory grows linearly, compute quadratically with context. Long-context serving attacks both: store a compressed summary per token (MLA), look at only relevant windows (sparse), or split the remembering across machines (context parallelism).

## How it works / Formal theory

Multi-head attention (MHA) caches K and V per head: `2 x layers x heads x head_dim` values/token. Grouped-query attention (GQA) shares KV heads across query-head groups, cutting cache by the group factor. MLA (DeepSeek-style) projects K/V into a shared latent vector of dimension much smaller than total head dimension, caching only the latent (plus a small RoPE key component); per-head K/V are reconstructed during attention, with absorption tricks folding reconstruction into query/output projections for efficiency.

Sliding-window attention limits each token to the last W tokens (plus sometimes global/sink tokens), bounding KV and compute; layers may alternate local and global attention. Sparse patterns (block-sparse, learned selection, NSA-style compressed+selected+window branches) retrieve relevant blocks for long-range dependence.

```text
KV/token MHA: 2 x L x H x d        GQA: 2 x L x H_kv x d
KV/token MLA: L x (d_latent + d_rope)   # often several-x smaller than MHA
attention FLOPs/token (decode) ~= 2 x context_len x hidden (order of magnitude)
context parallelism: shard seq across P GPUs, ring-exchange KV blocks
```

Context parallelism (ring attention) splits sequence positions across GPUs; each computes attention for its query shard against KV blocks circulated around the ring, overlapping communication with compute. It serves contexts whose KV or prefill compute exceeds one GPU.

## Diagram

```text
+--------------------------------------------------------------------+
| MLA, sparse attention and long-context serving                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. KV/token formulas decide long-context feasibility               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. MLA compresses KV latently; GQA shares heads                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Sliding/sparse bounds cost, risks long-range recall - test      |
| retrieval                                                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Context parallelism shards sequence                             |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical comparison at 128k context, 60 layers, hidden 5,120, FP8 KV. MHA with 40 heads x 128 dim: KV/token = `2x60x40x128 = 614,400` bytes ≈ 600 KB; one 128k sequence needs ~79 GB — a whole GPU for one user. GQA with 8 KV heads: ~120 KB/token, ~15.7 GB per sequence. MLA with latent+rope ~576 dims/layer: `60x576 = 34,560` bytes/token, ~4.4 GB per 128k sequence. These are illustrative magnitudes, but they explain why MLA/GQA models can offer long context at viable concurrency while MHA models cannot, and why context length pricing must reflect KV occupancy, not just tokens processed.

## Comparisons & trade-offs

| Technique | KV saving | Compute saving | Quality risk | Complexity |
|---|---|---|---|---|
| GQA/MQA | Group factor (4–8x) | Bandwidth mainly | Low, trained-in | Low |
| MLA | Large, latent compression | Bandwidth; absorption helps | Trained-in architecture | Medium kernels |
| Sliding window | Bounded by window | Bounded attention | Long-range loss if pure | Low–medium |
| Sparse/block selection | Pattern-dependent | Large at long context | Missed relevant tokens | High |
| Context parallelism | Shards across GPUs | Parallel prefill | None (exact) | High, comms |
| KV quantisation (FP8) | 2x | Bandwidth | Small, test retrieval | Low |

## Failure modes & traps

- Advertising 1M context while KV capacity allows two concurrent such requests; concurrency at max context is the real spec.
- Sliding-window models failing tasks needing exact long-range recall (needle retrieval) despite good perplexity.
- MLA kernel support gaps in serving engines forcing slow fallback paths.
- Prefill compute at 128k+ dominating TTFT even when KV fits; chunked prefill and CP address different halves.
- Position-encoding extrapolation beyond trained length degrading quality silently.
- Pricing long context by input tokens only, ignoring KV occupancy blocking other tenants for the session duration.

## Interview follow-ups

**Q1. MLA vs GQA?** Model answer: GQA shares KV heads; MLA caches a compressed latent and reconstructs per-head K/V, typically smaller cache with strong quality, but needs architecture/kernel support.

**Q2. Serve 128k context to many users — plan?** Model answer: KV maths first, GQA/MLA model, FP8 KV, prefix caching for shared docs, admission by KV tokens, pricing/quotas by context occupancy, CP only if single-GPU limits bind.

**Q3. Sparse attention risk?** Model answer: relevant distant tokens excluded; validate with needle/retrieval and long-document QA evals, not just perplexity.

**Q4. When context parallelism?** Model answer: prefill/KV exceeds one GPU or TTFT at extreme context needs parallel prefill; pay ring communication complexity.

**Q5. Why does decode slow as context grows?** Model answer: each step reads entire KV cache; bandwidth-bound attention cost scales linearly with context per token.

## Cheat sheet

- KV/token formulas decide long-context feasibility; compute before promising.
- MLA compresses KV latently; GQA shares heads; both trained-in.
- Sliding/sparse bounds cost, risks long-range recall — test retrieval.
- Context parallelism shards sequence; exact but communication-heavy.
- FP8 KV stacks with all of the above.
- Spec = concurrency at context length, not max context alone.

Capacity governance matters as much as kernels: per-tenant context quotas, maximum concurrent long-context sessions, and pricing that reflects KV occupancy-time prevent a handful of 200k-token sessions from evicting hundreds of ordinary chats. Expose context-length distribution and KV occupancy by tenant in dashboards; long-context features fail commercially when their true resource cost stays invisible until the fleet saturates.
