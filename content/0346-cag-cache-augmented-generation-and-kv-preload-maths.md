---
title: "CAG: cache-augmented generation and KV-preload maths"
group: Latest — Dec 2026 update
order: 346
---
# CAG: cache-augmented generation and KV-preload maths

## Definition

Cache-Augmented Generation (CAG; Chan et al., "Don't Do RAG: When Cache-Augmented Generation is All You Need", arXiv:2412.15605, 2024) removes retrieval entirely for bounded, relatively stable corpora: the entire knowledge base is loaded into a long-context model's context window once, its key–value (KV) cache is precomputed and kept resident, and each query is answered by appending the question to the cached prefix. Between queries the cache is truncated/reset back to the preloaded state so conversations do not contaminate each other. The paper showed CAG matching or beating RAG on their QA benchmarks when the corpus fits comfortably in context, with lower latency because there is no retrieval step and no per-query re-encoding of documents.

## Intuition

RAG exists because context windows used to be tiny. If your whole corpus is, say, 80k tokens and the model accepts 200k+, retrieval is an approximation you may no longer need: the model can attend to everything, including connections a retriever would never surface. Precomputing the KV cache turns the corpus into a fixed prefix you pay to encode once, not per query. The catch is symmetrical: everything must fit, the corpus must change slowly (any edit invalidates the cache), and attention over a huge prefix is not free or uniformly reliable — context rot means facts buried mid-context get used less reliably.

## How it works / Formal theory

KV cache memory per token for a transformer:

```
bytes/token = 2 (K and V) × layers × kv_heads × head_dim × bytes_per_element
Example (hypothetical 8B-class GQA model):
  2 × 32 layers × 8 kv_heads × 128 dim × 2 bytes (fp16) = 131,072 B ≈ 128 KB/token
  100k-token corpus → ~13 GB of KV cache
  Same corpus on a 70B-class model (80 layers, 8 kv_heads, 128 dim):
  2 × 80 × 8 × 128 × 2 = 320 KB/token → 32 GB for 100k tokens
```

Amortisation: preloading costs one prefill pass over `N` corpus tokens. Each query then pays prefill only for the question plus decode, attending over `N + q` cached positions. Compare RAG per query: embedding + search + prefill of retrieved chunks (say 4k tokens) every time. CAG wins on latency and simplicity when query volume is high and corpus stable; it loses when `N` approaches the context limit (no room for questions/output), when many distinct corpora/tenants each need their own resident cache (memory multiplies), or when updates are frequent (re-prefill `N` tokens per edit, or accept staleness). Prompt-caching APIs from hosted providers are the managed version of this idea: cached prefix tokens billed at a steep discount with a TTL, which changes the maths from GPU memory you own to cache-hit economics you rent.

## Diagram

```text
+--------------------------------------------------------------------+
| CAG: cache-augmented generation and KV-preload maths               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. CAG: preload corpus -> precompute KV -> append query ->         |
| truncate/reset between queries (arXiv:2412.15605)                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. KV bytes/token = 2 x layers x kv_heads x head_dim x             |
| bytes/element                                                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Wins: corpus window, low churn, many queries, uniform ACLs      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Loses: big/churning/multi-tenant corpora, per-user permissions, |
| citation rigour                                                    |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: a product manual of 60k tokens, 500 questions/day. RAG: each query prefills ~3k retrieved tokens → 1.5M prefill tokens/day, plus retrieval infrastructure and its failure modes. CAG: one 60k prefill at deploy (and on each manual revision, say weekly), then each query prefills only ~100 question tokens → 50k/day, a 30× reduction in prefill, at the cost of holding ~8–19 GB KV cache resident (model-dependent, per the formula above) and attending over 60k positions during decode, which raises per-token decode latency versus a 3k context. If the manual were 2M tokens, CAG is simply impossible in a 200k window and RAG (or hierarchical summarisation) is mandatory. Decision rule: corpus ≤ ~50% of context window, low churn, high query volume → CAG candidate; otherwise RAG.

## Comparisons & trade-offs

| Dimension | CAG | RAG | Long-context, no cache |
|---|---|---|---|
| Corpus size limit | Must fit window with headroom | Effectively unbounded | Must fit window |
| Per-query latency | Low prefill, slower decode over big prefix | Retrieval + chunk prefill | Full corpus prefill every query |
| Freshness | Re-prefill on change | Incremental index updates | Always current |
| Multi-tenant | Cache per tenant = memory blow-up | ACL-filtered shared index | Per-query isolation easy |
| Failure mode | Context rot, stale cache | Retrieval misses | Cost |
| Citations | Weak (no chunk IDs unless engineered) | Natural chunk citations | Weak |

## Failure modes & traps

- **Context rot:** accuracy on facts in the middle of a long prefix degrades; "it fits" ≠ "it is used". Test needle-style probes at multiple depths in your actual corpus.
- **Cache invalidation bugs:** serving answers from a stale preloaded corpus after a document update, or failing to truncate between users so one user's conversation leaks into another's context — a privacy incident, not just a bug.
- **Memory accounting:** KV cache competes with model weights and concurrent requests; one tenant's 13 GB cache can starve batching for everyone else.
- **No permission granularity:** the whole corpus is in context for every query, so per-user ACLs inside the corpus cannot be enforced by retrieval filtering.
- **Benchmark overgeneralisation:** the CAG paper's corpora fit in context by construction; real enterprise corpora usually do not.

## Interview follow-ups

**Q: When is CAG strictly better than RAG?** A: Bounded stable corpus well inside the window, high query volume, uniform access permissions, and questions needing cross-document synthesis that retrieval fragments. Then retrieval is pure overhead and error source.

**Q: How do hosted prompt caches change the design?** A: You rent the prefix cache with a TTL and discounted cached-token pricing; design for cache-hit rate (stable prefix ordering, keep-alive traffic) instead of GPU memory, and handle cold-cache latency spikes.

**Q: How do you cite sources in CAG?** A: Embed document/section markers in the preloaded text and instruct citation of markers, then verify cited markers exist; weaker than RAG's chunk IDs, so validate citation accuracy explicitly.

**Q: Corpus grows past the window — migration path?** A: Partition by topic into multiple CAG caches with a router, or fall back to RAG over the full corpus with CAG for the hot subset. Measure the crossover before it is forced on you.

## Deep dive — derivations, edge cases and decision rules

KV preload memory is linear in corpus tokens with a large constant. For $L$ layers, $H_{kv}$ key-value heads, head dimension $d_h$ and $b$ bytes per element, bytes per token are $2LH_{kv}d_hb$, the factor 2 covering keys and values. Grouped-query attention reduces $H_{kv}$ below query heads, so models with similar parameter counts can differ several-fold in cache size. Int8 KV halves $b$; latent-attention designs compress differently again, so parameter count never predicts preload feasibility. Amortisation compares one prefill of $N$ tokens against per-query retrieval plus prefill of $k$ retrieved tokens. If prefill cost per token is $c$, edits force re-prefill $u$ times daily, and $Q$ queries arrive daily, CAG wins on compute roughly when $uNc+Qc_q<Q(c_{ret}+kc)$ for small query prefill $c_q$:

$$M_{KV}=N\cdot2LH_{kv}d_hb,\qquad Q>\frac{uNc}{c_{ret}+kc-c_q}\ \text{for CAG compute advantage}$$

Decode still reads the whole cache per generated token, so latency and memory bandwidth grow with $N$ even though document prefill is prepaid. Prefix-cache hits also depend on exact token-prefix match; a changed system prompt invalidates everything after it.

**Second hypothetical (labelled, distinct):** a 60,000-token manual is served by a model with $L=40$, $H_{kv}=8$, $d_h=128$ and fp16 KV. Bytes per token are $2\times40\times8\times128\times2=163{,}840$, so cache is about 9.8 GB before weights and activations. Ten tenant-specific manuals need roughly 98 GB resident if kept simultaneously, turning a neat single-corpus trick into a scheduling problem. Sensitivity: int8 KV halves this to about 49 GB with some quality risk; doubling corpus to 120k tokens doubles memory and per-token decode bandwidth, while query volume does not change memory. Hourly edits mean $u=24$ re-prefills of 60k tokens daily, which retrieval savings must exceed before CAG wins. Hosted prompt caching converts memory into discounted-token economics, but TTL expiry can silently restore full prefill cost.

Edge cases include facts buried mid-context being ignored, one tenant's cache leaking into another session if reset fails, and cache eviction under memory pressure. Access control is all-or-nothing per cache, so mixed-permission corpora cannot share one preload. Long outputs compete with corpus for window space, and multi-turn chat appended after the prefix gradually becomes an uncurated second corpus.

Decision rules: if corpus exceeds about 60% of usable window, then prefer RAG or hybrid retrieved subsets. If distinct corpora times $M_{KV}$ exceeds GPU memory with headroom for weights, then do not keep all caches resident. If edits outpace the amortisation inequality, then use retrieval. If per-user ACLs differ inside the corpus, then partition caches by permission class or disqualify CAG. If needle tests show mid-context recall below target, then chunk and retrieve even when everything fits.

Position and ordering inside the preload are design variables. Placing frequently queried sections near the beginning or end can exploit attention biases, but that is brittle across model versions; test with needle probes at several depths after every model upgrade. Separating stable instructions from corpus, and corpus from conversation, preserves prefix reuse and simplifies reset: truncate to the corpus boundary, never into it. When several corpora share a model, cache scheduling resembles paging — evicting a tenant's KV to serve another imposes re-prefill cost on return, so admission control should weigh query rate per gigabyte of cache. A hybrid pattern often dominates pure CAG: preload the small, stable, high-value core such as policies and glossaries, and retrieve from the long tail. That keeps most latency benefit while bounding memory, ACL scope and staleness to the curated core, and it degrades gracefully as the tail grows.

### Sources
- [Don't Do RAG: When Cache-Augmented Generation is All You Need for Knowledge Tasks](https://arxiv.org/abs/2412.15605)
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)

## Cheat sheet

- CAG: preload corpus → precompute KV → append query → truncate/reset between queries (arXiv:2412.15605).
- KV bytes/token = 2 × layers × kv_heads × head_dim × bytes/element; ~128 KB/token for an 8B-class GQA model at fp16.
- Wins: corpus ≪ window, low churn, many queries, uniform ACLs.
- Loses: big/churning/multi-tenant corpora, per-user permissions, citation rigour.
- Test context rot with depth probes; never assume fit = recall.
