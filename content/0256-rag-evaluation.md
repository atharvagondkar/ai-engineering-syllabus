---
title: RAG evaluation
group: Latest — Dec 2026 update
order: 256
---
# RAG evaluation

> L4. RAG & retrieval engineering (2026)

## Definition

RAG evaluation measures the two halves of a retrieval-augmented system separately and together: retrieval quality (did the right evidence come back — recall@k, MRR, nDCG) and generation quality (is the answer faithful to that evidence, relevant to the question, and correctly cited). Frameworks like RAGAS formalise metrics including faithfulness, answer relevance, context precision/recall; production practice combines golden datasets, LLM judges calibrated against humans, and failure classification into retrieval vs generation vs corpus problems.

## Intuition

When a RAG answer is wrong, three different systems may have failed: the evidence was never retrieved, the evidence was retrieved but the model ignored or distorted it, or the corpus simply does not contain the answer. Each has a different fix and a different owner. Evaluation that reports one blended score sends teams tuning prompts for retrieval bugs. The discipline is decomposition: measure each stage, classify each failure, fix the biggest bucket.

## How it works / Formal theory

Retrieval metrics on golden queries with judged relevant passages: recall@k (fraction of relevant passages in top k), MRR (mean reciprocal rank of first relevant), nDCG (rank-weighted relevance), context precision (share of retrieved chunks actually relevant). Generation metrics: faithfulness/groundedness (claims supported by retrieved context — decompose answer into claims, verify each), answer relevance (does it address the question), citation correctness (cited chunk supports the claim), and answer accuracy against golden answers where they exist. LLM judges implement faithfulness/relevance at scale, calibrated on human-labelled samples with agreement tracked.

```
recall@k   = |relevant in top k| / |relevant|
MRR        = mean(1 / rank of first relevant)
faithfulness = supported claims / total claims in answer
failure class: retrieval miss | generation distortion | corpus gap | stale/unauthorised
```

Golden dataset construction: questions from real usage (support tickets, search logs) plus synthetic generation from documents, each with relevant passages and/or reference answers, sliced by question class (factoid, multi-hop, aggregation, unanswerable). Unanswerable questions are essential: correct behaviour is refusal/clarification, and systems that always answer hallucinate on exactly these. Refresh the set as corpus and traffic evolve; a frozen golden set becomes a target to overfit.

Debugging workflow per failure: was the evidence in the index (ingestion/corpus)? In top-k (retrieval: chunking, embeddings, hybrid, rerank)? In context but unused/distorted (generation: prompt, model, context ordering)? Cited correctly (citation layer)? Aggregate classifications into a Pareto chart; fix the largest class; re-run the full suite to catch regressions elsewhere.

## Diagram

```text
  RAG evaluation, two halves:
  retrieval: recall@k, MRR, nDCG vs labelled relevant chunks
  generation: faithfulness (claims supported by context?),
              answer relevance, citation correctness
  diagnose separately: bad retrieval starves good generation;
  good retrieval + unfaithful answer = generation/prompt problem
```

## Worked example

Hypothetical: support RAG, 500 golden questions. Baseline: recall@5 = 0.76, faithfulness = 0.89, answer accuracy = 0.72. Failure classification of 140 wrong answers: 58% retrieval miss (evidence in index, not in top-5), 24% generation distortion (evidence present, answer wrong), 18% corpus gap/stale. Retrieval fixes — hybrid search plus reranker, contextual chunk prefixes — lift recall@5 to 0.89; accuracy to 0.81. Generation fixes — citation-required prompting, claim-level verification with regeneration on unsupported claims — lift faithfulness to 0.96, accuracy to 0.86. Corpus gaps become a content backlog with named owners. Note the ordering: prompt work before retrieval fixes would have polished answers to questions whose evidence never arrived.

## Comparisons & trade-offs

| Metric | Stage | Method | Blind spot |
|---|---|---|---|
| Recall@k / MRR / nDCG | Retrieval | Golden relevant passages | Needs relevance judgements |
| Context precision | Retrieval | Judged chunk relevance | Judge cost/bias |
| Faithfulness | Generation | Claim decomposition + verification | Judge calibration drift |
| Answer relevance | Generation | Judge vs question | Relevant but wrong passes |
| Citation correctness | Generation | Claim–chunk support check | Citation format gaming |
| Answer accuracy | End-to-end | Golden answers | Reference answers age |
| Refusal accuracy (unanswerable) | End-to-end | Golden unanswerable set | Over-refusal trade-off |
| Latency/cost per answer | System | Telemetry | Optimising cost against quality |

## Failure modes & traps

- Blended score only: no stage decomposition, fixes aimed at the wrong subsystem.
- Golden set of easy factoid questions; multi-hop, aggregation, and unanswerable classes missing, production failures unrepresented.
- LLM judge uncalibrated: judge scores drift from human judgement, especially on faithfulness edge cases. Calibrate and re-check agreement.
- Evaluating retrieval with questions generated from the same chunks verbatim; lexical overlap inflates recall vs real user phrasing.
- Ignoring stale/unauthorised evidence in eval: answers faithful to a deleted or restricted document are still failures.
- Overfitting chunking/prompts to a small golden set; hold out a test slice, refresh from production failures.

## Interview follow-ups

**Q1. RAG accuracy dropped. Debugging order?** Classify failures: evidence in index? retrieved in top-k? used faithfully? cited correctly? Fix the largest class first; check corpus freshness and permissions alongside.

**Q2. Recall@k vs faithfulness — what does each tell you?** Recall@k: retrieval found the evidence. Faithfulness: generation stayed true to retrieved evidence. High faithfulness with low recall means confidently grounded answers to the wrong evidence.

**Q3. How do you build the golden set?** Real user questions plus synthetic from documents, relevant passages and reference answers, sliced by class including unanswerable; refresh from production failures; hold out a test slice.

**Q4. LLM judges for faithfulness — trust level?** Useful at scale after calibration against human labels with agreement metrics; spot-check continuously, especially after model or prompt changes.

**Q5. What accuracy target is realistic?** Depends on corpus and question class; report per-slice with refusal behaviour on unanswerable questions. A single number without slices is marketing.

## Cheat sheet

- Decompose: retrieval (recall@k, MRR, nDCG) vs generation (faithfulness, relevance, citations).
- Classify every failure: retrieval miss / generation distortion / corpus gap / stale-unauthorised.
- Golden set sliced by question class, unanswerable included, refreshed from production.
- Calibrate LLM judges against humans; hold out test slices against overfitting.
- Fix the Pareto-largest failure class, re-run the whole suite.
