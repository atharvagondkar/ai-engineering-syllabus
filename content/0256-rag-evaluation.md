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

## Deep dive — derivations, edge cases and decision rules

### Why rank discounts and claim counts behave differently

nDCG rewards putting a highly relevant passage early, but with diminishing value for each later position. For graded relevance $r_i$ at rank $i$, discounted cumulative gain divides by $\log_2(i+1)$, then normalises by the gain of a perfect ordering. Faithfulness operates on a different unit: atomic claims extracted from the generated answer. Mixing those units into one average hides whether the retriever buried evidence or the generator embellished it.

$$
\mathrm{nDCG@k}=\frac{\sum_{i=1}^{k} r_i/\log_2(i+1)}{\sum_{i=1}^{k} r_i^{*}/\log_2(i+1)}, \qquad F=\frac{C_{\mathrm{supported}}}{C_{\mathrm{total}}}
$$

Here $r_i^{*}$ is the relevance sequence after sorting judged passages descending. A passage moving from rank 2 to rank 1 gains more DCG than one moving from rank 9 to rank 8, because the logarithm flattens. Claim extraction has the opposite sensitivity: splitting one compound sentence into three claims can change $F$ even when the prose is unchanged, so the decomposition prompt and claim granularity must be versioned alongside the score. End-to-end success is also bounded multiplicatively when evidence is necessary. If $R$ is the probability that sufficient evidence is retrieved and $G$ is the probability of a correct grounded answer conditional on that evidence, then $P(\mathrm{correct})\approx R \times G$ plus a usually undesirable term for lucky answers produced without evidence. That product explains why generation polish cannot compensate indefinitely for missing passages.

### A second, quantified scenario

Consider a hypothetical internal policy assistant evaluated on 240 questions, distinct from the support example above. At $k=5$, recall is $0.71$, context precision is $0.42$, and conditional generation correctness is $0.90$, giving an evidence-based ceiling near $0.71 \times 0.90=0.639$. One sampled answer contains 14 atomic claims, of which 11 are supported, so faithfulness is $11/14=0.786$ despite sounding fluent. Raising retrieval depth to $k=10$ lifts recall to $0.83$, yet precision falls to $0.28$, prompt tokens roughly double, and distracting clauses reduce conditional correctness to $0.84$. The product becomes $0.83 \times 0.84=0.697$: still better than $0.639$, but far below the $0.747$ promised if generation quality had stayed fixed. Sensitivity therefore cuts both ways. If a reranker restores conditional correctness to $0.89$ while retaining recall $0.83$, expected correctness reaches $0.739$; if it instead pushes the decisive passage below the truncation point for long documents, recall measured before truncation overstates what the model actually saw. Always measure recall on the post-truncation context delivered to the generator, not merely on the retriever's candidate list.

### Awkward cases that break tidy scores

Multi-hop questions may require two passages jointly, so each passage alone looks only partly relevant and ordinary recall can look healthy while the pair is never co-retrieved. Aggregation questions need exhaustive coverage, where top-$k$ similarity is structurally the wrong tool and a database query or map-reduce pass is safer. Near-duplicate chunks inflate recall and precision counts while adding no new information. Temporal questions can retrieve a superseded policy that is textually perfect and operationally wrong; relevance judgements must encode validity date and authorisation, not topical similarity alone. Refusal behaviour creates another asymmetry: an answer that declines despite available evidence hurts helpfulness, whereas answering an unanswerable question with fabricated detail may be a compliance incident, so those errors should not share one penalty. Finally, citations can point to a real chunk that supports a neighbouring claim but not the sentence carrying the citation marker.

### Rules for acting on the numbers

- If recall@5 is below $0.80$ while conditional generation correctness exceeds $0.90$, then fund chunking, hybrid retrieval, or reranking before prompt rewrites.
- If recall@10 minus recall@5 exceeds $0.10$ but precision@10 falls below $0.30$, then add reranking or context compression rather than sending all ten chunks.
- If faithfulness is below $0.90$ on regulated slices, then require claim-level verification or abstention for unsupported claims, even when average accuracy looks acceptable.
- If unanswerable-question false-answer rate exceeds $2\%$, then treat refusal calibration as a release blocker separate from ordinary accuracy.
- If a slice has fewer than 40 judged questions, then report counts and intervals and avoid ranking variants on that slice alone.

### Sources

- [RAGAS: Automated Evaluation of Retrieval Augmented Generation](https://arxiv.org/abs/2309.15217)
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)

## Cheat sheet

- Decompose: retrieval (recall@k, MRR, nDCG) vs generation (faithfulness, relevance, citations).
- Classify every failure: retrieval miss / generation distortion / corpus gap / stale-unauthorised.
- Golden set sliced by question class, unanswerable included, refreshed from production.
- Calibrate LLM judges against humans; hold out test slices against overfitting.
- Fix the Pareto-largest failure class, re-run the whole suite.
