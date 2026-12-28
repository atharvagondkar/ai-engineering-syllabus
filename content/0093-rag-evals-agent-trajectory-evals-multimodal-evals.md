---
title: RAG evals, agent/trajectory evals, multimodal evals
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 93
---
# RAG evals, agent/trajectory evals, multimodal evals

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

These are evaluation specialisations for systems whose failures hide inside pipelines. RAG evals separately measure retrieval quality and answer groundedness. Agent/trajectory evals measure multi-step task completion and path quality in an environment. Multimodal evals measure understanding and generation across images, audio, documents, and video, where perception errors masquerade as reasoning errors. The shared principle: evaluate components and end-to-end behaviour separately, because a single end score cannot tell you which stage to fix.

## Intuition

A RAG answer can be wrong because the right document was never retrieved, or because it was retrieved and the model ignored it — opposite fixes, identical symptom. An agent can reach the goal by a reckless path. A vision model can misread a chart's axis and then reason flawlessly from wrong numbers. Component-level evals are diagnostics; end-to-end evals are verdicts. You need both, in that order when debugging.

## How it works / Formal theory

RAG evals split into retrieval metrics — recall@k (is the needed passage in the top k), precision@k, MRR/nDCG for ranking quality, measured against labelled relevant passages — and generation metrics: faithfulness/groundedness (every claim supported by retrieved context), answer relevance, citation accuracy (cited source actually supports the claim), and completeness. Frameworks in the RAGAS style operationalise these with judge models, subject to the usual calibration. The diagnostic table is the point: low recall → fix chunking/embeddings/query rewriting; high recall, low faithfulness → fix prompting, context ordering, or model.

Agent evals, covered in depth in the agent-evaluation topic, verify final environment state, score tool-call correctness and trajectory safety, repeat runs for pass^k reliability, and report cost/time per successful task.

Multimodal evals add perception checks: OCR accuracy on documents, chart/table value extraction, object and region grounding, audio transcription word error rate, and cross-modal consistency (does the caption match the image, the answer match the screenshot). Cases must include degraded real inputs — skewed scans, low light, accented speech, cluttered screenshots — not only clean benchmark images. Judges for multimodal output need the same calibration discipline, and often human review for visual quality dimensions.

```text
RAG:      recall@k, MRR | faithfulness, citation accuracy, answer relevance
Agent:    completion, pass^k, tool precision, policy violations, cost/success
Multimodal: extraction accuracy, grounding IoU-style checks, WER, cross-modal consistency
always:   component metrics + end-to-end metric + sliced by input type/segment
```

## Diagram

```text
+--------------------------------+
| Eval type                      |
+--------------------------------+
                 |
                 v
+- [RAG: recall + faithfulness]
+- [Agent: trajectory + completion]
`- [Multimodal: grounding + WER]
```

## Worked example

Hypothetical: a policy-document assistant's answer accuracy stalls at 81%. Component evals on 300 labelled questions show recall@5 of 72% — the right passage is missing in over a quarter of cases — while faithfulness given correct retrieval is 96%. The bottleneck is retrieval, not generation. Chunking changes (smaller chunks, heading-aware splits) plus hybrid keyword search lift hypothetical recall@5 to 89% and end accuracy to 90%. A model upgrade, the team's first instinct, would have spent budget on the stage that was already at 96%. The eval decomposition paid for itself by pointing at the right component.

## Comparisons & trade-offs

| System | Component metrics | End-to-end metric | Classic hidden failure |
|---|---|---|---|
| RAG | Recall@k, MRR, faithfulness, citation accuracy | Answer correctness | Right doc retrieved, ignored; or never retrieved |
| Agent | Tool precision, step quality, policy violations | Task completion, pass^k | Unsafe path to correct outcome |
| Multimodal | OCR/extraction accuracy, grounding, WER | Task success on real inputs | Perception error, flawless reasoning on wrong data |
| Plain LLM feature | Rubric criteria | Pass rate, user metrics | Segment failure inside average |

## Failure modes & traps

- End-score-only debugging: swapping models when retrieval is broken, or re-chunking when generation ignores context.
- Faithfulness judged without sources: a judge grading groundedness from memory instead of against retrieved passages.
- Citation theatre: citations present and formatted, but not supporting the claims attached to them. Check citation accuracy explicitly.
- Clean-input multimodal suites: benchmark images instead of skewed, noisy, real user inputs; production perception fails first.
- Agent evals on transcripts: narration scored while environment state disagrees.
- Metric gaming per component: recall@k inflated by retrieving everything, destroying precision and context budget. Report recall with precision and k.

## Interview follow-ups

**Q1. RAG answers are wrong. How do you localise the fault?** Measure recall@k against labelled passages and faithfulness given retrieved context; the combination separates retrieval failure from generation failure.

**Q2. What RAG metrics do you report?** Recall@k/MRR for retrieval; faithfulness, citation accuracy, answer relevance for generation; end-to-end correctness sliced by query type.

**Q3. How do multimodal evals differ?** Perception must be measured separately — extraction, grounding, WER — on degraded real inputs, because reasoning over misperceived data looks like reasoning failure.

**Q4. Why component metrics if users only see end results?** Because fixes are component-specific; end scores tell you that you are failing, component scores tell you where.

**Q5. How do you keep these evals honest?** Labelled relevance/passages, calibrated judges with sources provided, held-out cases, and periodic correlation with online outcomes.

## Deep dive — derivations, edge cases and decision rules

Component decomposition is an application of the law of total probability. For a RAG system, let $R$ be the event that retrieval surfaces a passage sufficient to answer, and $C$ the event of a correct final answer. Then

$$P(C)=P(R)\,P(C\mid R)+P(\bar R)\,P(C\mid \bar R),$$

which separates the retrieval ceiling $P(R)$ — estimated by recall@$k$ against labelled relevant passages — from generation quality $P(C\mid R)$, estimated by faithfulness and correctness on cases where retrieval succeeded. The third term is the trap: $P(C\mid\bar R)$ is rarely zero because models answer from parametric memory, so end-to-end accuracy can look respectable while groundedness is poor, and those ungrounded successes become hallucinations the day the underlying facts change. Ranking quality inside the retrieved set matters separately: $\mathrm{nDCG@}k$ discounts gains by $\log_2(\text{rank}+1)$, capturing that a sufficient passage at rank 9, possibly truncated or lost in the middle of a long context, is worth less than the same passage at rank 1. For agents the analogous decomposition is multiplicative over steps: if each of $m$ tool steps succeeds independently with probability $p$, trajectory success is $p^m$, and reliability across $k$ repeated runs, pass$^k$, is $p_{\text{task}}^k$ — a system with 90% single-run success passes five consecutive runs only $0.9^5\approx 59\%$ of the time, which is the number that matters for unattended automation. Multimodal systems add a perception stage in front of reasoning, so $P(C)=P(\text{perceive correctly})P(C\mid\text{perception})$ and extraction accuracy bounds everything downstream.

**Hypothetical sensitivity analysis.** A document assistant has recall@5 of 0.89, correctness given retrieval of 0.96, and correctness without retrieval of 0.20. End accuracy is $0.89(0.96)+0.11(0.20)=0.876$. Raising recall to 0.95 gains $0.06\times(0.96-0.20)\approx 4.6$ points; instead perfecting generation to 1.00 gains only $0.89\times0.04\approx 3.6$ points and leaves the ungrounded-answer risk untouched. Now vary $k$: recall@20 might reach 0.96, but stuffing twenty passages dilutes attention and can drop $P(C\mid R)$ to 0.90, giving $0.96(0.90)+0.04(0.20)=0.872$ — worse despite better recall. The optimum $k$ is where marginal recall gain equals marginal generation loss, and it must be found empirically per corpus, not copied from a tutorial. The same arithmetic disciplines agent work: lifting per-step reliability from 0.95 to 0.98 over a 12-step trajectory moves success from $0.54$ to $0.78$, far more than most model swaps deliver.

Edge cases hide in label definitions. Recall@$k$ is meaningless if relevance labels mark topical similarity rather than sufficiency to answer; a retrieved passage about refunds that lacks the specific window does not make $R$ true. Citation accuracy must check entailment, not presence: a citation pointing at a real passage that does not support the sentence is worse than none, because it manufactures trust. Trajectory evals that score the transcript rather than final environment state reward confident narration of actions never taken. Multimodal suites built from clean screenshots miss the production distribution of skewed scans, glare, and cropped tables; word error rate on accented speech and extraction accuracy on degraded documents are the honest perception metrics. Across all three, judge-based component scores inherit judge bias, so faithfulness judges must receive the retrieved passages and be calibrated like any other judge.

Decision rules: never report end-to-end accuracy without its decomposition — recall@$k$ at the production $k$, $P(C\mid R)$, and citation entailment rate; treat recall below roughly 0.85 as a retrieval project (chunking, hybrid search, query rewriting) before any model upgrade; require pass$^k$ with $k\ge 3$ for agents that act without review, and cap trajectory length or add checkpoints when $p^m$ arithmetic makes success unlikely; slice multimodal results by input degradation level and block launch if the worst realistic slice, not the average, misses the bar.

### Sources

- Es et al., *RAGAS: Automated Evaluation of Retrieval Augmented Generation* — https://arxiv.org/abs/2309.15217
- Yao et al., *$\tau$-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains* — https://arxiv.org/abs/2406.12045

## Cheat sheet

- Decompose: component metrics diagnose, end-to-end metrics decide.
- RAG: recall@k + MRR; faithfulness + citation accuracy; fix the failing stage.
- Agent: state-verified completion, pass^k, tool precision, cost per success.
- Multimodal: perception accuracy on degraded real inputs, separately from reasoning.
- Judges get sources/references; calibrate against humans.
- Slice by input type and segment; averages conceal the broken stage.
