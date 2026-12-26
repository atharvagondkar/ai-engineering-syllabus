---
title: Long-context models and context rot
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 35
---
# Long-context models and context rot

> B3. LLM and foundation-model fluency [P0/L2]

## Definition
Long-context models accept very large inputs (128k–1M+ tokens). Context rot is the degradation of model performance as context fills: relevant information is missed, instructions diluted, reasoning quality falls — well before the nominal window limit. Effective context (where quality holds) is shorter than advertised context.

## Intuition
A bigger desk does not guarantee finding the right paper. Attention spreads over more tokens, distractors multiply, position biases (lost-in-the-middle: beginnings/ends attended better than middles) hide key facts, and accumulated conversation errors compound. Stuffing everything into context feels simpler than retrieval, until cost, latency, and silent quality decay arrive.

## How it works / Formal theory
Enablers: RoPE position-embedding scaling/interpolation, sliding-window + global attention hybrids, FlashAttention, KV-cache compression/quantisation, training on long documents. Costs: prefill compute O(n²) attention (mitigated variants aside), KV-cache memory linear in n:
```
KV bytes ≈ 2 × layers × kv_heads × head_dim × n_tokens × bytes/element
e.g. 80 layers, 8 kv-heads, 128 dim, 128k tokens, bf16: 2×80×8×128×131072×2 ≈ 43 GB (decimal; ~40 GiB) per request, before overhead
```
Pricing often tiers by context length; latency TTFT grows with prompt size. Quality evaluation: needle-in-a-haystack tests (retrieve planted fact) are necessary but insufficient; multi-needle, reasoning-over-context, and instruction-following-at-length tests reveal rot. Mitigations: retrieval instead of stuffing, context compression/summarisation, structured context (headings, ordering key info at ends), chunking with map-reduce, prompt caching for repeated prefixes, context budgeting per section with truncation priorities.

Context engineering discipline: allocate tokens like money — system instructions, retrieved evidence, history, tools, output reserve — with measured quality per allocation. Conversation systems summarise old turns, keep recent turns verbatim, and store durable facts in structured memory rather than raw transcript. Prompt caching changes economics for repeated long prefixes (system prompts, shared documents): cached tokens cost less and prefill faster, but cache invalidation and privacy isolation between tenants must be engineered.

## Diagram

```text
+-------------------------------+
| Long context in               |
+-------------------------------+
                |
                v
+-------------------------------+
| Attention over all tokens     |
+-------------------------------+
                |
                v
+-------------------------------+
| Distractors + position bias   |
+-------------------------------+
                |
                v
+-------------------------------+
| Retrieval / compression helps |
+-------------------------------+
                |
                v
+-------------------------------+
| Answer quality                |
+-------------------------------+
```

## Worked example
Hypothetical: contract review, 180-page agreement ≈ 140k tokens. Stuff-whole-document approach on 200k-context model: cost high per query, TTFT ~25 s, clause-extraction accuracy 76%, misses concentrated in middle sections (lost-in-the-middle), inconsistent across runs. Retrieval design: chunk by clause with metadata, embed + BM25 hybrid, rerank top 12 chunks (~6k tokens), answer with citations: accuracy 91%, TTFT 2 s, cost per query ~8% of stuffing. Hybrid exception: whole-document reasoning questions ("list all termination rights across sections") route to long-context pass over summarised clause index, then verify against retrieved originals. Architecture follows question type, not window size marketing.

Operational monitoring should track context-length distribution, truncation events, cache hit rates, and quality by context-length bucket; rot often appears first as slow quality decay in the longest decile while averages look stable. Capacity planning must use p95/p99 context lengths, since KV-cache memory per request determines concurrency: a fleet sized for 8k average contexts collapses when enterprise users submit 128k documents. Admission control, per-tenant context quotas, and graceful degradation to retrieval mode protect shared infrastructure. Finally, long context does not remove the need for data governance: stuffing entire document stores into prompts widens exposure of sensitive content to model providers and logs, whereas retrieval with access control limits what enters context to authorised, relevant chunks.

Chunking strategy interacts with rot: clause-aware or heading-aware chunks preserve semantic units, while fixed-token chunks split definitions from usages. Retrieval quality caps long-context system quality regardless of window size.

Budget context sections explicitly and log actual token allocation per request for debugging quality regressions.

When quality drops at length, first try removing context, not adding it: fewer, better chunks usually beat comprehensive stuffing.

Re-evaluate effective context after every model upgrade; rot profiles change between generations.

Treat context as a scarce, priced resource in every design review.

## Comparisons & trade-offs
| Approach | Strength | Weakness | Fits |
|---|---|---|---|
| Context stuffing | Simple, global view | Cost, latency, rot, distraction | Small docs, one-off analysis |
| RAG retrieval | Focused, citable, cheap | Retrieval misses, chunking errors | Large corpora, repeated queries |
| Summarise/compress | Fits long history | Information loss, summary errors | Conversations, long docs overview |
| Map-reduce over chunks | Parallel, thorough | Cost, aggregation errors | Exhaustive extraction |
| Hybrid index + long context | Best of both | Complexity | Contract/codebase-scale reasoning |

## Failure modes & traps
Assuming advertised window = usable quality; needle tests as sole validation; irrelevant retrieved docs diluting attention; instructions buried mid-context overridden by later content; conversation history accumulating model errors that then anchor future answers; cost/latency budgets blown by p99 context lengths; sensitive data retained in long contexts across tasks/users (isolation failures). Also truncation silently dropping system instructions or output reserve.

## Interview follow-ups
**Q1. Context rot causes?** Attention dilution, position bias, distractors, accumulated errors; effective < advertised context.
**Q2. Long context vs RAG?** RAG for large/repeated corpora with citations/cost control; long context for global reasoning over bounded docs; hybrid often best.
**Q3. KV-cache sizing?** 2×layers×kv_heads×head_dim×tokens×bytes; drives memory/concurrency limits at long context.
**Q4. Mitigate lost-in-the-middle?** Order key evidence at ends, retrieve fewer/better chunks, structured headings, reranking.
**Q5. Evaluate long-context quality?** Multi-needle, reasoning-over-context, instruction-following at length, position-stratified accuracy.

## Cheat sheet
- Effective context < advertised; rot = dilution + position bias + distractors.
- Prefill O(n²), KV cache linear — compute both before promising lengths.
- Retrieve/compress/structure; stuff only bounded documents.
- Key information at context ends; reserve output budget explicitly.
- Evaluate position-stratified, multi-needle, reasoning-at-length.
