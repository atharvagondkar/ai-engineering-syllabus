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

## Cheat sheet

- Decompose: component metrics diagnose, end-to-end metrics decide.
- RAG: recall@k + MRR; faithfulness + citation accuracy; fix the failing stage.
- Agent: state-verified completion, pass^k, tool precision, cost per success.
- Multimodal: perception accuracy on degraded real inputs, separately from reasoning.
- Judges get sources/references; calibrate against humans.
- Slice by input type and segment; averages conceal the broken stage.
