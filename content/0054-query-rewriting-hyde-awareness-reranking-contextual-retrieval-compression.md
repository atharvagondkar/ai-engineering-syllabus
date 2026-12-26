---
title: Query rewriting, HyDE awareness, reranking, contextual retrieval/compression
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 54
---
# Query rewriting, HyDE awareness, reranking, contextual retrieval/compression

> B5. Search, RAG and knowledge systems [P0/L2, P1/L3]

## Definition
Query rewriting transforms a user's question into one or more retrieval-optimised queries — expansion, decomposition, or reformulation. HyDE (Hypothetical Document Embeddings) generates a hypothetical answer passage and embeds that for search. Reranking reorders retrieved candidates with a stronger model, typically a cross-encoder. Contextual retrieval enriches chunks with situating context before indexing; contextual compression extracts only the relevant parts of retrieved chunks before generation.

## Intuition
Users ask questions in shorthand, with pronouns and missing context: "and what about for minors?" Search needs a standalone, vocabulary-rich query. Rewriting is the reference librarian who restates your question properly before searching. Reranking is the same librarian skimming the top twenty results and handing you the best five in order.

## How it works / Formal theory
Rewriting uses conversation history to resolve references and expand acronyms, and may decompose multi-part questions into sub-queries searched in parallel. HyDE bridges the query–document vocabulary gap: an LLM writes a plausible answer, its embedding is closer to real answer passages than the short question is, and retrieval uses that vector — at the cost of a generation call and hallucination risk in the hypothetical text, which matters less because only its embedding is used. First-stage retrieval casts wide (top 50–200 by hybrid search); a cross-encoder reranker scores query–chunk pairs jointly, far more accurate than bi-encoder similarity but too slow for the full corpus.

```
pipeline: rewrite -> hybrid retrieve top 100 -> cross-encoder rerank -> top 5-8 to context
RRF fusion: score = sum 1/(60+rank_i) across lexical and vector lists
measure each stage: recall@100 (stage 1), nDCG@5 after rerank, answer accuracy end to end
```

Contextual retrieval (popularised by Anthropic) prepends a short generated context to each chunk before embedding and BM25 indexing, fixing chunks that are ambiguous alone ("the limit is 30 days" → "in the refunds policy, the limit is 30 days"). Compression then trims retrieved chunks to relevant sentences, saving context budget.

## Diagram

```text
+---------------------------+
| User query                |
+---------------------------+
              |
              v
+---------------------------+
| Rewrite / HyDE            |
+---------------------------+
              |
              v
+---------------------------+
| Hybrid retrieve top-N     |
+---------------------------+
              |
              v
+---------------------------+
| Rerank cross-encoder      |
+---------------------------+
              |
              v
+---------------------------+
| Compress to top-k context |
+---------------------------+
```

## Worked example
Hypothetical: conversational follow-ups fail retrieval because "what about the second one?" embeds meaninglessly. Adding history-aware rewriting lifts recall@10 on follow-up questions from 0.41 to 0.78. A cross-encoder reranker over top-50 hybrid results raises nDCG@5 from 0.63 to 0.79 and answer accuracy by 6 points, adding about 120 ms latency. HyDE helps only the vague-question slice (+3 points) and hurts exact-code queries, so it is routed conditionally rather than applied always.

## Comparisons & trade-offs
| Technique | Gain | Cost/risk |
|---|---|---|
| History-aware rewrite | Fixes follow-ups, acronyms | Extra LLM call, rewrite errors |
| Decomposition | Multi-hop coverage | More searches, merge complexity |
| HyDE | Vocabulary-gap bridging | Hallucinated direction, latency |
| Cross-encoder rerank | Large precision gain top-k | Per-candidate compute, latency |
| Contextual chunk prefix | Fixes ambiguous chunks | Indexing-time generation cost |
| Compression | Saves context budget | May cut needed caveats |

## Failure modes & traps
- Rewriting that changes intent, adding assumptions the user never made.
- HyDE on exact-identifier queries, diluting the precise term.
- Reranking a candidate set with poor recall; rerankers cannot recover missing evidence.
- Latency stacking: rewrite + HyDE + rerank + compression each adding hundreds of milliseconds.
- Compression removing conditions and exceptions, leaving a clean but wrong claim.
- No stage-wise metrics, so improvements and regressions cannot be localised.

## Practical playbook
Instrument each stage separately on a labelled query set that includes follow-ups, vague questions, exact codes, and multi-part asks, because techniques help different slices and hurt others. Route conditionally: rewrite when history exists or references are detected, HyDE for vague natural questions, plain hybrid for exact identifiers. Cache rewrites and rerank scores where queries repeat. Set a latency budget for the retrieval stack and spend it where measured gain per millisecond is highest — usually the reranker. When adding contextual prefixes at index time, regenerate them on document update and include the cost in ingestion budgets. Re-validate the whole stack whenever the embedding or reranker model changes; interactions between stages are real and single-stage tests miss them.

Guard the rewrite step against leaking conversation details into logs and third-party calls beyond policy, since rewrites concentrate user intent into a single string. Also monitor rewrite failure modes in production by sampling original-versus-rewritten pairs for human review; silent intent drift is otherwise invisible until answer quality complaints accumulate. Finally, keep a no-rewrite fallback path: if the rewriting model times out, search with the original query rather than failing the request, and record the degradation in traces so latency incidents can be attributed correctly.

## Interview follow-ups
**Q1: Bi-encoder versus cross-encoder?** Bi-encoders embed separately for fast ANN search; cross-encoders score pairs jointly, more accurate, used to rerank top candidates.
**Q2: When does HyDE help or hurt?** Helps vague questions with vocabulary mismatch; hurts exact-term queries and adds latency.
**Q3: Reranker cannot fix what?** Missing evidence — stage-one recall caps everything downstream.
**Q4: Contextual retrieval idea?** Prepend generated situating context to chunks before indexing so ambiguous chunks become findable.
**Q5: Measure rewrite quality?** Recall@k before/after on follow-up and standalone slices, plus intent-preservation checks.

## Cheat sheet
- Rewrite for standalone intent; decompose multi-part questions.
- HyDE: embed a hypothetical answer; route conditionally.
- Retrieve wide (50–200), rerank with cross-encoder, pass top 5–8.
- Contextual prefixes fix ambiguous chunks at index time.
- Stage-wise metrics: recall@100, nDCG@5, answer accuracy, latency.
