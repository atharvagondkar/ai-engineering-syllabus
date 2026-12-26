---
title: Rerankers: cross-encoders and LLM reranking
group: Latest — Dec 2026 update
order: 337
---
# Rerankers: cross-encoders and LLM reranking

## Definition

Reranking is the precision stage of two-stage retrieval: a fast retriever (BM25, dense, hybrid) fetches a candidate set optimised for recall — say top-50 or top-100 — and a slower, more accurate reranker rescores each candidate against the query, promoting the best few into the context. Cross-encoders score query and passage jointly through a transformer; LLM rerankers use a language model to judge relevance, pointwise, pairwise or listwise.

## Intuition

A casting director first pulls fifty plausible headshots from the database (retrieval), then watches audition tapes of the fifty to pick five (reranking). The database search is fast and approximate; the audition is slow and discerning. Skipping auditions and casting from headshots is naive RAG's precision problem: the right chunk is often in the top-50 but not the top-5 that fit the prompt.

## How it works / Formal theory

Bi-encoders embed query and passage separately, so relevance is a dot product of compressed summaries. Cross-encoders concatenate query and passage and let attention compare them token by token — far more accurate, but scoring must run per candidate, so cost scales with candidate count and passage length. LLM rerankers add reasoning ("does this passage answer the question, considering the date constraint?") at higher latency/cost and with position biases in listwise mode.

Design variables: candidate depth (50 vs 200), final k (3–8 chunks), reranker model size, latency budget per candidate, and fallback if the reranker times out (use retrieval order). Measure nDCG@k or precision@k gain and end-answer faithfulness, not reranker scores in isolation.

```text
stage 1: retrieve top-N (N=50-200) for recall@N
stage 2: rerank score(q, d_i) for each candidate; keep top-k (k=3-8)
latency ≈ N x per-candidate cost (batch/parallelise); budget e.g. +150-400ms
gain metric: nDCG@k reranked vs retrieval order; faithfulness delta
if reranker timeout/error: fall back to retrieval order, log incident
```

Distillation and small cross-encoders (tens to hundreds of millions of parameters) often capture most of the gain at a fraction of LLM-reranker cost; reserve LLM reranking for complex, constraint-heavy queries.

## Diagram

```text
+--------------------------------------------------------------------+
| Rerankers: cross-encoders and LLM reranking                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Retrieve wide for recall, rerank narrow for precision           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Cross-encoder joint scoring beats bi-encoder dot products       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Top-50 -> top-5 is a sane starting shape                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. LLM reranking for constraint-heavy queries only                 |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: policy search, hybrid retrieval top-50, cross-encoder rerank to top-5. Recall@50 is 91%, but precision@5 in retrieval order is 58%; after reranking, precision@5 rises to 83% and answer faithfulness from 84% to 93% on a labelled set. Added latency: 220ms p95 with batched scoring. An LLM listwise reranker adds 2 points more precision at 1.4s and 9× cost — rejected for standard queries, kept for a compliance mode where wrong-clause answers are expensive. Candidate depth test: top-20 loses 6 points of achievable precision; top-200 gains 1 point at double latency; top-50 stands.

Reranker training data quality mirrors embedding evaluation: pairs mined from clicks or judged relevance, with hard negatives that retrieval ranked highly but judges rejected, teach the cross-encoder exactly the distinctions production requires. Periodically refresh that data as the corpus and query mix drift, and monitor reranker score distributions for silent degradation between retraining cycles.

## Comparisons & trade-offs

| Reranker | Accuracy | Latency/cost | Notes |
| --- | --- | --- | --- |
| None (retrieval order) | Baseline | Zero added | Right chunk often below cutoff |
| Small cross-encoder | High | +100–400ms, cheap | Best default; batch candidates |
| Large cross-encoder | Higher | More compute | Diminishing returns test needed |
| LLM pointwise | High, reasoning | Slow, costly per candidate | Constraint-heavy queries |
| LLM listwise | High | One call, position bias | Shuffle/anchor to mitigate bias |
| Late interaction (ColBERT) | High | Index-heavy | Rerank or retrieve, design choice |

## Failure modes & traps

- **Reranking a recall-poor set:** if the right chunk is not in top-50, no reranker invents it; fix retrieval first.
- **Candidate depth by vibes:** 200 candidates "for safety" doubling latency for a point of precision.
- **LLM reranker everywhere:** frontier-model cost on queries a small cross-encoder handles.
- **No fallback:** reranker outage taking search down instead of degrading to retrieval order.
- **Position bias unhandled:** listwise LLM favouring early candidates; shuffle and test.
- **Measuring scores, not outcomes:** reranker confidence is not answer quality; track nDCG and faithfulness.

## Interview follow-ups

**Q1. Why two stages?** Recall needs cheap approximate search over everything; precision needs expensive joint scoring. Two stages buy both within latency budget.

**Q2. Cross-encoder or LLM reranker?** Small cross-encoder by default; LLM when queries carry constraints/reasoning the cross-encoder cannot judge, proven by eval delta per cost.

**Q3. How do you pick candidate depth?** Plot achievable precision vs depth on labelled data; stop where gains flatten against latency.

**Q4. What if the reranker fails?** Fall back to retrieval order, log, alert on rate. Search degrades, never dies, because of the precision stage.

**Q5. How do you evaluate reranking?** nDCG@k/precision@k on labelled queries plus downstream faithfulness, with latency p95 reported alongside.

## Cheat sheet

- Retrieve wide for recall, rerank narrow for precision.
- Cross-encoder joint scoring beats bi-encoder dot products.
- Top-50 → top-5 is a sane starting shape; tune by measurement.
- LLM reranking for constraint-heavy queries only.
- Fallback to retrieval order on reranker failure.

Domain fine-tuning of a small cross-encoder on your labelled query–passage pairs is often the highest-return reranking investment: in-domain vocabulary, document styles and relevance conventions are exactly what generic rerankers miss, and the resulting model stays cheap to serve.
