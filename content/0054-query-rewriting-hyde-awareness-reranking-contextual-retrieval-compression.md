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

## Deep dive — derivations, edge cases and decision rules

### Why each stage earns its place, in scoring terms

A bi-encoder scores query and chunk independently, $\text{sim}(q,d)=E(q)\cdot E(d)$, which is what makes corpus-wide search fast — chunk vectors are precomputed — but also what caps its accuracy: the query never attends to the chunk's actual words. A cross-encoder removes that constraint, computing $\text{score}(q,d)=f_\theta([q;d])$ with full cross-attention, so negation, entity matching and numeric comparison are modelled directly. The price is that scoring is per-pair at query time, which forces the funnel shape of the whole stack: cheap retrieval must place the gold chunk inside the candidate set, because the reranker can only reorder what it is shown. Formally, end-to-end recall is bounded above by first-stage recall at the candidate depth $N$,

$$P(\text{answerable}) \leq \text{Recall@}N_{\text{stage 1}},$$

and reranking quality shows up only in precision-oriented measures such as nDCG@5 within that bound. This inequality is the single most useful diagnostic in the stack: if Recall@100 is 0.80, no reranker, however large, can push answer accuracy past that ceiling.

HyDE attacks the bound from the query side. A short question and a long answer passage live in different regions of embedding space; generating a hypothetical answer $\hat{d}$ and embedding it moves the query vector toward the document manifold, so $\cos(E(\hat{d}), E(d))$ tends to exceed $\cos(E(q), E(d))$ for the true passage $d$ even when $\hat{d}$ contains invented details, because topical vocabulary, not factual correctness, dominates the geometry. Contextual compression then trades completeness for budget: keeping only sentences whose relevance to the query clears a threshold frees context for more distinct sources, at the risk of severing a claim from its qualifying condition.

### Sensitivity analysis (hypothetical)

Hypothetically, measure a stack on 500 labelled questions with a 250 ms retrieval latency budget. Hybrid retrieval alone: Recall@100 of 0.93, nDCG@5 of 0.64, 40 ms. Adding history-aware rewriting lifts Recall@100 to 0.95 on the conversational slice but adds 90 ms and slightly hurts standalone questions where the rewrite invents context. Reranking the top 50 with a cross-encoder raises nDCG@5 to 0.80 for about 110 ms; reranking top 20 instead reaches 0.78 for 45 ms, while top 200 adds only 0.005 nDCG for four times the cost — the curve is steep then flat, so candidate depth should be set at the knee, not the maximum affordable. HyDE adds 3 points of Recall@100 on vague questions, subtracts 2 on exact-code questions, and costs a generation call; routing it only to queries without identifier-like tokens captures the gain and avoids the loss. Compression from 8 chunks to their relevant sentences cuts context tokens by 55% with accuracy unchanged, until the threshold is tightened past the point where exception clauses survive, after which accuracy falls off a cliff rather than gradually.

### Edge cases and failure analysis

Rewriting fails by helpfulness: resolving "the second one" to the wrong antecedent, expanding an acronym to the wrong expansion, or importing assumptions from earlier turns that the user has since abandoned. Decomposition can double-count — sub-queries retrieving overlapping evidence that then dominates the merged context. HyDE's hypothetical passage can anchor retrieval to a plausible but wrong subtopic, particularly for questions whose correct answer is unusual, since the generator writes the statistically typical answer. Rerankers inherit training biases: they may prefer longer, keyword-dense chunks, demote terse authoritative clauses, and behave unpredictably on languages or formats absent from their training pairs. Compression is the most dangerous stage per token saved, because relevance scoring is local to sentences while meaning is often conditional across sentences — "approved" survives, "unless the account is dormant" does not. Latency compounds multiplicatively under load, so a stack that measures 250 ms unloaded can breach its budget at p95 precisely when traffic peaks.

### Decision rules

- Instrument Recall@N for stage one and nDCG@k after reranking separately; never tune the reranker to fix a recall ceiling.
- Spend latency budget at the knee of each curve — usually reranker depth first, rewriting second, HyDE only where routed.
- Route techniques by query type: exact identifiers to lexical-heavy search, follow-ups to rewriting, vague natural questions to HyDE.
- Keep a no-rewrite, no-HyDE fallback path on timeout, and log degradations so incidents are attributable.
- Validate compression against exception-bearing questions specifically; if caveats are being cut, compress less or not at all.
- Re-validate the whole stack jointly after any model change, because stage interactions routinely reverse single-stage conclusions.

### Sources

- Gao et al., "Precise Zero-Shot Dense Retrieval without Relevance Labels" (HyDE) — https://arxiv.org/abs/2212.10496
- Khattab and Zaharia, "ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction" — https://arxiv.org/abs/2004.12832

## Cheat sheet
- Rewrite for standalone intent; decompose multi-part questions.
- HyDE: embed a hypothetical answer; route conditionally.
- Retrieve wide (50–200), rerank with cross-encoder, pass top 5–8.
- Contextual prefixes fix ambiguous chunks at index time.
- Stage-wise metrics: recall@100, nDCG@5, answer accuracy, latency.
