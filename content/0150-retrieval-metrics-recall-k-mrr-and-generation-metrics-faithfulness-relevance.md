---
title: Retrieval metrics (recall@k, MRR) and generation metrics (faithfulness, relevance)
group: TRACK C — AI Engineering (builder track)
order: 150
---
# Retrieval metrics (recall@k, MRR) and generation metrics (faithfulness, relevance)

> C5. Production RAG engineering [P1/L3]

## Definition
Retrieval metrics measure whether the right evidence is found and ranked: recall@k, precision@k, mean reciprocal rank (MRR), and normalised discounted cumulative gain (nDCG). Generation metrics measure what the model does with that evidence: faithfulness (claims supported by retrieved context), answer relevance (response addresses the question), and correctness against reference answers. A RAG system needs both families, because good generation cannot fix missing evidence and good retrieval does not guarantee honest generation.

## Intuition
Splitting evaluation by stage turns “the assistant is bad” into a diagnosis. If recall@10 is low, fix ingestion, chunking, or retrieval. If recall is high but faithfulness is low, fix prompting, context assembly, or the model. If both are high but users remain unhappy, the questions or corpus coverage are wrong. Stage metrics are the difference between engineering and superstition when tuning a RAG pipeline.

## How it works / Formal theory
For each evaluation question with known relevant chunks or documents:
```
recall@k    = relevant retrieved in top k / total relevant
precision@k = relevant retrieved in top k / k
MRR         = mean over queries of 1 / rank of first relevant result
nDCG@k      = DCG@k / ideal DCG@k,  DCG = Σ rel_i / log2(i + 1)
```
Recall@k suits RAG because the generator can use evidence anywhere in the context; MRR suits single-answer lookup; nDCG handles graded relevance. Generation evaluation decomposes answers into claims and checks each against retrieved context for faithfulness, scores relevance to the question, and compares against reference answers for correctness. LLM-as-judge automates these at scale but needs calibration against human labels, since judges have biases toward verbosity and their own outputs. Evaluation sets need representative questions, known relevant sources, and versioning as the corpus changes; frameworks such as RAGAS package several of these metrics.

## Diagram

```text
+--------------------------------+
| Eval set                       |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Retrieval: recall@k, MRR, nDCG |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Generation: faithfulness       |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Relevance + abstention         |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Report by slice                |
+--------------------------------+
```

## Worked example
Hypothetical: 300 evaluation questions with labelled relevant chunks. Baseline recall@5 is 0.74 and MRR 0.58. Hybrid retrieval lifts recall@5 to 0.85; reranking lifts MRR to 0.71 without changing recall, meaning evidence was present but poorly ordered. Faithfulness, judged claim-by-claim and spot-checked by humans, is 0.88; failures concentrate in questions where retrieval returned partially relevant chunks and the model filled gaps from memory. Adding an abstention threshold and stricter citation instructions raises faithfulness to 0.94 while answer rate falls 4%. Each metric pointed at a different fix, and the fixes were applied in stage order.

## Comparisons & trade-offs
| Metric | Measures | Blind spot | Use when |
|---|---|---|---|
| Recall@k | Evidence found within k | Ranking within k, generation quality | Retrieval tuning for RAG |
| Precision@k | Density of relevant results | Misses beyond k | Context budget is tight |
| MRR | Rank of first relevant result | Additional relevant evidence | Lookup-style questions |
| nDCG@k | Graded ranking quality | Needs relevance grades | Comparing rankers |
| Faithfulness | Claims supported by context | Whether context itself is correct | Hallucination control |
| Answer relevance | Response addresses question | Factual accuracy | Detecting evasive answers |
| Correctness vs reference | End-to-end quality | Reference completeness | Launch decisions |
| Human evaluation | Ground truth judgement | Cost, speed, consistency | Calibrating automated metrics |

## Failure modes & traps
- **Evaluating generation only,** so retrieval regressions hide behind fluent answers.
- **Relevance labels at document level** when chunks are retrieved, making recall unmeasurable at the right granularity.
- **LLM judge uncalibrated:** scores drift with judge model and prompt; validate against human labels and pin versions.
- **Evaluation set leakage** into prompts, few-shot examples, or tuning data, inflating scores.
- **Averaging away segments:** strong overall metrics hiding failure on a language, document type, or question class.
- **Stale evaluation sets** whose answers changed with the corpus, punishing correct current answers.

## Interview follow-ups
**Q1: Recall@5 is 0.9 but answers are poor. Next suspects?** Ranking within context, chunk quality, prompt assembly, model faithfulness, or the evidence itself being outdated.
**Q2: MRR versus recall@k for RAG?** Recall@k because the generator uses multiple chunks; MRR when one correct result suffices.
**Q3: How do you measure faithfulness?** Decompose the answer into claims, verify each against retrieved context with a calibrated judge or humans, report supported-claim fraction.
**Q4: Building the evaluation set?** Real user questions, expert-written edge cases, labelled relevant chunks, reference answers, versioned with the corpus.
**Q5: LLM-as-judge risks and controls?** Bias and drift; calibrate on human-labelled samples, pin judge model/prompt, and audit disagreements.

## Cheat sheet
- Retrieval: recall@k, precision@k, MRR, nDCG — evidence found and ranked.
- Generation: faithfulness, relevance, correctness — evidence used honestly.
- Diagnose by stage; fix retrieval before prompting.
- Calibrate LLM judges against human labels; pin versions.
- Slice metrics by segment; version the evaluation set.
- Track abstention rate alongside quality.

## Practical checklist
Create the evaluation set before tuning, with question types and difficulty reflecting real usage, including unanswerable questions that should trigger abstention. Automate metric computation in CI so retrieval or prompt changes report deltas before release. Review judge–human disagreements monthly and update rubrics where the judge is systematically wrong. Refresh labels whenever source documents change materially, and record which corpus version each evaluation run used.

Metrics earn their keep only when each one is tied to a decision it can change.
