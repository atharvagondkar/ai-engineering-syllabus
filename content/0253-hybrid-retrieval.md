---
title: Hybrid retrieval
group: Latest — Dec 2026 update
order: 253
---
# Hybrid retrieval

> L4. RAG & retrieval engineering (2026)

## Definition

Hybrid retrieval combines lexical search (BM25 over an inverted index) with dense vector search, fuses the ranked lists — typically with Reciprocal Rank Fusion (RRF) — and often adds a cross-encoder reranker over the fused candidates. Query-side techniques (rewriting, expansion, HyDE) may precede retrieval. The premise: lexical and semantic search fail on different queries, so the union, intelligently merged, beats either alone on real corpora.

## Intuition

Dense search understands "how do I get my money back" ≈ "refund policy" but fumbles exact identifiers: error codes, product SKUs, clause numbers, rare names — precisely the tokens users copy-paste when precision matters. BM25 nails exact terms and is blind to paraphrase. Hybrid retrieval refuses to choose: run both, merge rankings, let a reranker — which reads query and document together — make the final ordering decision with full attention instead of vector geometry.

## How it works / Formal theory

BM25 scores term frequency saturation and inverse document frequency with length normalisation (parameters k1 ≈ 1.2–2.0, b ≈ 0.75). Dense search ranks by cosine similarity via ANN. Fusion options: score normalisation + weighted sum (fragile, scales differ) or RRF, which uses ranks only:

```
RRF(d) = sum over systems s of 1 / (k + rank_s(d)),   k = 60 (common default)
pipeline: query -> [BM25 top-100] + [dense top-100] -> RRF fuse
          -> cross-encoder rerank top-50 -> return top-5..10 to the model
```

Cross-encoder rerankers (Cohere Rerank, bge-reranker, Voyage rerank) score query–document pairs jointly; far more accurate than bi-encoder similarity, too slow for corpus scale, ideal for 50 candidates (~50–200 ms). Query rewriting uses an LLM to expand conversational follow-ups into standalone queries ("what about for premium?" → full question with entities), decompose multi-part questions, or generate a hypothetical answer document (HyDE) whose embedding often matches real documents better than the question's — useful when questions and documents use different vocabularies, risky when the hypothetical answer hallucinates specifics that steer retrieval wrong.

Filters (date, source, ACL, language) apply inside both searches, not after fusion. Alpha weighting between lexical and dense can be tuned per corpus: identifier-heavy corpora lean lexical; natural-language support content leans dense. Tune on golden queries with recall@k and nDCG, watching query-class slices (exact-code queries vs paraphrase queries) rather than a single average that hides both failure modes.

## Diagram

```text
  hybrid retrieval:
  query --+--> [dense vectors: semantic match] --+
          +--> [BM25 keyword: exact terms, ids] --+--> [RRF fusion]
                                                      |
                                                      v
                                              [reranker] --> top-k
  dense misses exact codes; keyword misses paraphrase; fuse both
```

## Worked example

Hypothetical: developer-docs RAG. Golden set 300 queries: 40% contain error codes or API names, 60% natural language. Dense-only recall@10 = 0.78 overall but 0.55 on code queries. BM25-only = 0.74 overall, 0.93 on code queries, 0.62 on paraphrases. Hybrid RRF (k=60, top-100 each): 0.88 overall. Adding cross-encoder rerank of top-50: 0.92, latency +140 ms p95. Query rewriting for follow-ups in multi-turn chats adds 4 points on conversational slice. HyDE tested and rejected: +1 point on paraphrase slice, −3 on code queries because hypothetical answers invented plausible-but-wrong error codes. Final stack: rewrite (multi-turn only) → BM25 + dense → RRF → rerank → top-8. Each component earned its place with slice-level numbers.

## Comparisons & trade-offs

| Component | Fixes | Costs | Risk |
|---|---|---|---|
| BM25 | Exact terms, IDs, rare words | Inverted index upkeep | Blind to paraphrase |
| Dense vectors | Semantics, paraphrase, multilingual | Embedding + ANN index | Fumbles identifiers, negation |
| RRF fusion | Robust merging without score calibration | Two systems to run | k and candidate depth need tuning |
| Weighted score fusion | Tunable alpha per corpus | Score normalisation fragility | Distribution shift breaks weights |
| Cross-encoder rerank | Final ordering accuracy | 50–200 ms, per-query cost | Candidate recall ceiling: rerank cannot find what retrieval missed |
| Query rewriting | Follow-ups, ambiguity | LLM call latency/cost | Rewrite drift changes intent |
| HyDE | Question/document vocabulary gap | LLM call, hallucinated specifics | Steers retrieval toward invented details |

## Failure modes & traps

- Reranking a candidate pool with poor recall: rerankers reorder, they do not retrieve. Measure recall@50 before blaming the reranker.
- Fusing after ACL/date filtering applied to only one system; filters must constrain both, inside the search.
- Tuning hybrid weights on average metrics while exact-match queries silently fail; slice by query class.
- HyDE on identifier-heavy domains, where invented specifics poison retrieval.
- BM25 with wrong analyser: tokenisation that splits error codes or SKUs destroys exact matching. Test analyser on real identifiers.
- Candidate depths too shallow (top-10 each) starving fusion; retrieve 50–100 per system, fuse, then cut.

## Interview follow-ups

**Q1. Why hybrid instead of dense-only?** Dense misses exact identifiers and rare terms; BM25 misses paraphrase. Their failures are complementary, and RRF fusion plus reranking consistently beats either on mixed corpora.

**Q2. RRF vs weighted score fusion?** RRF uses ranks, immune to score-scale differences, robust default with k=60. Weighted fusion can squeeze more when scores are calibrated and distributions stable, at fragility cost.

**Q3. Where does reranking fit and what limits it?** After fusion, cross-encoder over top-50. Limited by candidate recall: if the right document is not in the pool, reranking cannot save you.

**Q4. When does HyDE help or hurt?** Helps when questions and documents use different vocabularies; hurts when specifics matter (codes, names, numbers) because the hypothetical answer invents them.

**Q5. How do you tune the hybrid stack?** Golden queries sliced by class, recall@k/nDCG per component ablation, latency budget per stage. Add components only where slice metrics improve.

## Deep dive — derivations, edge cases and decision rules

Reciprocal Rank Fusion works because ranks are comparable when scores are not. BM25 scores are unbounded and corpus-dependent; cosine similarities live in a narrow band near the top of their range; any weighted sum must first normalise these scales, and the normalisation breaks when distributions shift. RRF sidesteps calibration by mapping each rank $r$ to $1/(k + r)$ and summing across systems. The constant $k$ controls how much top ranks dominate: with $k = 60$, the difference between rank 1 and rank 10 is $1/61 - 1/70 \approx 0.0021$, while a document ranked 30th by both systems scores $2/90 \approx 0.0222$, beating a document ranked 1st by one system and absent from the other at $1/61 \approx 0.0164$. That is the intended behaviour — agreement between two independent retrievers is strong evidence — but it also means a document one system ranks first for an exact identifier match can lose to consensus mediocrity, which is why identifier-heavy corpora sometimes need a lexical boost or a smaller $k$. BM25 itself saturates term frequency through its $k_1$ parameter, so the tenth occurrence of a term adds little, while inverse document frequency makes rare terms — error codes, SKUs — dominate scores exactly as desired.

Formally, for systems $s$ ranking document $d$ at position $r_s(d)$, fusion scores

$$\text{RRF}(d) = \sum_s \frac{1}{k + r_s(d)}, \qquad k = 60 \text{ by default}$$

and documents absent from a system's list simply contribute nothing from that system.

Design a hypothetical spare-parts catalogue search: 1.8 million part records, queries split between part numbers, symptom descriptions, and compatibility questions. On a 600-query golden set, suppose dense-only recall@10 is 0.71 overall and 0.38 on part-number queries; BM25-only is 0.76 overall and 0.96 on part numbers; RRF fusion of top-100 from each reaches 0.89; cross-encoder reranking of the fused top 50 reaches 0.93 at plus 120 ms p95. Sensitivity check: shrink candidate depth from 100 to 20 per system to save latency. Fusion recall@10 falls to about 0.84 in this scenario, because documents ranked 21–100 by one system but top-5 by the other — precisely the complementary cases hybrid exists for — never enter the pool, and the reranker cannot recover them. Deepening only BM25 to 200 while keeping dense at 50 recovers most of the loss at lower cost, since lexical search is cheaper. Candidate depth is a recall decision disguised as a latency decision, and it should be tuned per system according to each one's cost and complementarity.

Failure modes concentrate on tokenisation and filtering. An analyser that splits part numbers on hyphens or strips leading zeros destroys exact matching while leaving natural-language metrics untouched, so test the analyser on real identifiers from query logs. Filters applied after fusion — date, warehouse, permissions — can empty the candidate pool even when matching documents exist, because fusion spent its slots on ineligible items; filter inside both retrievers. Query rewriting that expands abbreviations can drift intent, turning a specific fault code into a generic symptom search. HyDE-style hypothetical documents invent plausible part numbers, which then match real but wrong parts with high lexical confidence. Rerankers trained on web text may demote terse catalogue records below verbose manuals that merely mention the part. And tuning fusion on aggregate recall hides slice regressions: a change that gains two points on symptom queries while losing ten on part numbers is a failure wearing a good average.

Rules: if exact-identifier queries exceed roughly 15% of traffic or carry disproportionate value, then lexical retrieval and identifier-preserving analysis are mandatory, not optional. If candidate recall@50 is below target, then deepen pools or fix retrievers before blaming the reranker. If fusion underperforms the better single system on a slice, then adjust $k$ or add a slice-specific boost rather than abandoning hybrid globally. If filters can exclude most of the corpus for a given user, then push them into both searches and measure recall under realistic filter selectivity. If rewriting or HyDE is proposed, then gate it by query class and require slice-level gains, with identifier queries excluded by default. If rerank latency threatens the budget, then cut rerank depth before cutting retrieval depth, because pool recall caps everything downstream.

### Sources

- The Probabilistic Relevance Framework: BM25 and Beyond: https://doi.org/10.1561/1500000019
- Reciprocal Rank Fusion outperforms Condorcet and individual rank learning methods: https://doi.org/10.1145/1571941.1572114

## Cheat sheet

- BM25 for exact terms, dense for semantics, RRF (k=60) to fuse, cross-encoder to rerank top-50.
- Retrieve 50–100 per system; filters (ACL/date) inside both searches.
- Query rewriting for multi-turn; HyDE only where vocabulary gap beats hallucination risk.
- Tune by query-class slices; reranker ceiling = candidate recall.
- Analyser/tokenisation must preserve identifiers exactly.
