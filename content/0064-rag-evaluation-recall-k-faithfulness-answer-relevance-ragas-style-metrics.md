---
title: RAG evaluation (recall@k, faithfulness, answer relevance — RAGAS-style metrics)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 64
---
# RAG evaluation (recall@k, faithfulness, answer relevance — RAGAS-style metrics)

> B5. Search, RAG and knowledge systems [P0/L2, P1/L3]

## Definition
RAG evaluation measures retrieval and generation quality separately and together. Retrieval metrics include recall@k, precision@k, MRR, and nDCG against labelled relevance. Generation metrics include faithfulness (claims supported by retrieved context), answer relevance (response addresses the question), and context precision/recall in the RAGAS framework style. End-to-end task success remains the ultimate measure.

## Intuition
A RAG system is a relay team: retrieval runs the first leg, generation the second. Timing only the finish line tells you the team is slow, not who dropped the baton. Stage metrics localise the loss so effort goes to the leg that is actually failing.

## How it works / Formal theory
Build a labelled set: questions, gold relevant chunks or documents, and reference answers. Retrieval: hit-rate@k (often loosely called recall@k) is the fraction of questions whose gold evidence appears in top k; strict recall@k is relevant retrieved divided by all relevant items; nDCG rewards ranking relevant items higher with graded relevance. Generation, RAGAS-style (metric names/definitions per Ragas documentation, https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/ — verify current docs): faithfulness decomposes the answer into claims and checks each against retrieved context; answer relevance compares the answer (or questions regenerated from it) to the original query; context recall checks whether retrieved context covers the reference answer's claims; context precision checks whether top-ranked chunks are the relevant ones.

```
hit-rate@k = questions with gold evidence in top-k / all questions  (often loosely called recall@k; strict recall@k = relevant retrieved / all relevant — state which you use)
faithfulness = supported claims / total claims in answer
context recall = reference claims covered by context / total reference claims
report with slices: question type, source, language, answerable vs unanswerable
```

LLM judges power claim-level metrics at scale but need calibration: validate judge agreement against human labels on a sample, watch for verbosity and position biases, and pin judge model/version so scores are comparable over time. Include unanswerable questions to measure abstention, and adversarial ones for injection resistance.

## Diagram

```text
+--------------------------+
| Eval questions + gold    |
+--------------------------+
              |
              v
+--------------------------+
| Retrieval: recall@k      |
+--------------------------+
              |
              v
+--------------------------+
| Generation: faithfulness |
+--------------------------+
              |
              v
+--------------------------+
| Relevance + abstention   |
+--------------------------+
              |
              v
+--------------------------+
| Sliced report            |
+--------------------------+
```

## Worked example
Hypothetical: a documentation assistant scores 78% end-to-end accuracy. Stage metrics: recall@5 = 0.83, faithfulness = 0.94, answer relevance = 0.89. Interpretation: generation is faithful to what it receives; retrieval misses evidence for 17% of questions, capping accuracy near that ceiling. Investment goes to hybrid search and reranking, lifting recall@5 to 0.93 and accuracy to 86%. A model upgrade, the original plan, would have polished faithful answers to incomplete evidence.

## Comparisons & trade-offs
| Metric | Measures | Blind spot |
|---|---|---|
| Recall@k | Evidence presence | Ranking within k, generation use |
| nDCG@k | Ranking quality | Answer correctness |
| Faithfulness | Support by context | Context itself wrong/stale |
| Answer relevance | On-topic response | Factual accuracy |
| Context precision | Signal density top-k | Missing evidence |
| Task success | Real outcome | Slow, confounded, needs users |

## Failure modes & traps
- Only end-to-end accuracy, so regressions cannot be localised.
- Judge model uncalibrated, drifting scores between versions.
- Eval questions generated from the same chunks used for retrieval, inflating recall.
- No unanswerable questions; abstention behaviour unmeasured.
- Averages hiding slice failures by language, source, or question type.
- Optimising faithfulness by answering vaguely; pair with relevance and completeness.

## Practical playbook
Create the eval set from real user questions and support tickets, labelled with gold evidence by people who know the corpus, and version it like code. Automate scoring in CI for prompt, chunking, embedding, and model changes, with thresholds per metric and slice rather than a single blended score. Calibrate LLM judges quarterly against fresh human labels and report agreement; when judge and humans diverge, believe humans and fix the judge prompt or model. Track metrics over time on a dashboard with change annotations so quality movements connect to releases. Complement offline metrics with online signals — thumbs, reformulations, escalation rate, task completion — and investigate divergences between offline gains and online behaviour, which usually indicate eval-set drift.

Size the set for the decisions it must support: detecting a 2-point recall change needs hundreds to thousands of questions depending on variance; a 50-question set can only catch catastrophes. Grow it from production failures continuously, keeping a sealed portion untouched by tuning.

Report confidence intervals or at least sample sizes beside metric movements; a two-point faithfulness gain on 80 questions is noise, and teams that chase noise degrade real quality. Pre-register release thresholds before running evals on a candidate change to avoid rationalising regressions after the fact. Where judges are used, publish judge-human agreement alongside scores so readers can weight the evidence. These statistical habits are what separate an evaluation programme from a dashboard of vibes.

## Interview follow-ups
**Q1: Recall@k versus faithfulness?** Recall measures retrieval finding evidence; faithfulness measures generation staying supported by what was retrieved.
**Q2: RAGAS core metrics?** Faithfulness, answer relevance, context precision, context recall — claim-level, judge-scored, needing calibration.
**Q3: Accuracy low, faithfulness high. Diagnosis?** Retrieval or corpus: model faithfully uses incomplete or wrong evidence.
**Q4: LLM judge trust?** Calibrate against human labels, pin versions, watch biases, audit samples.
**Q5: Why unanswerable questions in eval?** To measure abstention; systems that always answer invent when evidence is absent.

## Cheat sheet
- Stage metrics: recall@k/nDCG for retrieval, faithfulness/relevance for generation.
- Faithfulness = supported claims ÷ total claims.
- Calibrate judges against humans; pin judge versions.
- Slice by type/source/language; include unanswerable cases.
- Grow eval set from production failures; keep a sealed split.
