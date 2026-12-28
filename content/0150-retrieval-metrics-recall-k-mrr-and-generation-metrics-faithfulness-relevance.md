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

## Deep dive — derivations, edge cases and decision rules

Retrieval and generation metrics answer different conditional questions. Recall@k asks whether relevant evidence $R$ appears in the top $k$; MRR asks how early the first relevant item appears; nDCG rewards graded relevance with a logarithmic rank discount. For binary relevance:

$$\mathrm{Recall@}k=\frac{|R\cap \mathrm{top}_k|}{|R|},\qquad \mathrm{MRR}=\frac1{|Q|}\sum_{q\in Q}\frac1{\mathrm{rank}_q}$$

Faithfulness decomposes an answer into atomic claims and measures the supported fraction, while relevance checks whether the answer addresses the question, not whether it is true. These can diverge: a faithful answer can cite outdated evidence, and a correct answer can be unfaithful if it uses memorised facts absent from context. Metric uncertainty matters. For a proportion $p$ estimated from $n$ questions, standard error is about $\sqrt{p(1-p)/n}$; at $p=0.85$ and $n=300$, this is roughly 2.1 percentage points, so a one-point “improvement” may be noise. Paired comparisons on the same questions reduce variance and should report confidence intervals or bootstrap differences.

**Second worked example (hypothetical).** On 300 questions, recall@5 rises from 0.74 to 0.85 after hybrid retrieval: relevant evidence is present for about 255 rather than 222 questions, assuming one relevant chunk each for simplicity. MRR rises from 0.58 to 0.71 after reranking, equivalent to average reciprocal rank improving as if first relevant results moved from around rank 1.7 to 1.4 in harmonic terms. Faithfulness is 0.88 across 1,500 claims, meaning about 180 unsupported claims. Sensitivity: if only 100 questions are evaluated, recall standard error at 0.85 is $\sqrt{0.85\times0.15/100}\approx3.6$ points, so the 11-point gain remains convincing but a 3-point follow-up gain would not. If relevance labels miss a second valid chunk for 10% of questions, measured recall is understated and tuning may chase label errors. If the judge marks verbose answers faithful more often, faithfulness can rise while human correctness falls; calibration slices expose this.

Edge cases include multiple relevant chunks where recall rewards finding all, but generation needs only one; near-duplicate chunks inflating precision; and unanswerable questions where abstention, not recall, is correct. Document-level labels mismatch chunk retrieval. Reference answers may be incomplete, penalising correct additional detail. LLM judges drift when model or prompt changes and may favour their own phrasing. Aggregate metrics hide failures by language, tenant, document type or question difficulty. Corpus updates invalidate labels, while leakage of evaluation questions into prompts or tuning data inflates every metric. Faithfulness claim decomposition can split compound claims inconsistently, changing denominators between runs.

Decision rules: choose $k$ to match the context actually sent to the generator, and report recall@k beside precision or context-token cost. Use MRR for lookup tasks, nDCG when graded relevance exists, and recall when multiple evidence pieces matter. Gate releases on paired deltas with confidence intervals, not single-point movements smaller than measurement noise. Calibrate judges against human labels per slice, pin judge versions, and audit disagreements. Track abstention, answer rate and correctness together so faithfulness cannot improve merely by refusing everything. Refresh labels when sources change, keep unanswerable and adversarial questions in the set, and investigate the worst slices before celebrating averages.

Metric design should start from decisions: which threshold triggers rollback, which slice blocks launch, and which improvement justifies added cost or latency. Pre-registering those rules prevents teams from shopping among metrics after results arrive. Evaluation sets need stratification by intent, difficulty, language and document type, with enough examples per slice to estimate performance rather than anecdotes. Hard negatives matter for retrieval: chunks that are topically similar but wrong by date, product or jurisdiction reveal whether ranking understands the actual question. For generation, separate factual support, completeness, citation precision and citation recall, because an answer can cite relevant sources yet omit the decisive caveat. Human raters need rubrics, examples and agreement measurement; low inter-rater agreement usually means the construct is ambiguous, not that raters are careless. Online metrics such as thumbs-down rate, escalation and task completion complement offline scores but are biased by who responds and by interface changes. Report metrics with corpus, index, prompt and judge versions attached, so a score is reproducible rather than a floating number detached from the system that produced it.

### Sources
- [RAGAS: Automated Evaluation of Retrieval Augmented Generation](https://arxiv.org/abs/2309.15217)
- [BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models](https://arxiv.org/abs/2104.08663)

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
