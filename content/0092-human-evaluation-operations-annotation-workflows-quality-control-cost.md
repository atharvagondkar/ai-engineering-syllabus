---
title: Human evaluation operations (annotation workflows, quality control, cost)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 92
---
# Human evaluation operations (annotation workflows, quality control, cost)

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Human evaluation operations is the discipline of producing trustworthy human judgements at scale: recruiting and training annotators, designing labelling tasks and guidelines, routing work, controlling quality through gold cases and agreement checks, adjudicating disagreements, and managing cost and turnaround. Humans remain the reference instrument for quality — calibrating judges, labelling golden sets, judging high-stakes outputs — so the operations around them determine how much that reference can be trusted.

## Intuition

Labelling looks like a commodity until you read the labels. Untrained annotators guess at ambiguous criteria, rush piece-rate tasks, and drift from guidelines within weeks. The operation is a small factory whose product is judgement: input quality (clear tasks, right context), process control (training, gold seeds, agreement monitoring), and output inspection (adjudication, audits) decide whether the labels measure your product or annotator noise.

## How it works / Formal theory

Task design comes first. Decompose judgement into atomic questions a trained annotator can answer reliably — "does the answer cite the policy correctly" beats "rate quality 1–10." Provide the context the system had (source documents, conversation history), anchored examples including boundary cases, and an explicit "cannot tell" option whose rate itself is a signal. Pilot with a small batch, measure agreement, fix guidelines, then scale — guidelines are code, versioned and changelogged.

```text
cost per trusted label = (annotator time + training amortised + QA/adjudication + tooling)
                         / usable labels after quality filtering
quality controls: gold seed cases (known labels), overlap double-labelling,
                  per-annotator agreement tracking, attention checks, adjudication queue
```

Quality control layers: qualification tests before production work; seeded gold cases mixed invisibly into queues (annotators falling below threshold pause for retraining); overlap sampling to compute inter-rater agreement continuously; per-annotator dashboards for speed outliers (too fast means not reading) and label-distribution skew; adjudication by senior reviewers for disagreements and gate cases. Routing matches difficulty to expertise: domain experts for medical/legal correctness, trained generalists for tone/format, and never asking annotators to judge what they cannot verify.

Cost management is throughput engineering: batch sizes, task time targets, redundancy only where it buys information (double-label samples, not everything), pre-labelling by models with human correction where anchoring risk is acceptable, and reserving expensive expert time for adjudication and guideline design. Turnaround matters too — labels arriving after the launch decision are archaeology.

## Diagram

```text
+-----------------------------+
| Annotation queue            |
+-----------------------------+
               |
               v
+-----------------------------+
| Trained annotators          |
+-----------------------------+
               |
               v
+-----------------------------+
| Gold seeds + overlap QA     |
+-----------------------------+
               |
               v
+-----------------------------+
| Adjudication                |
+-----------------------------+
               |
               v
+-----------------------------+
| Trusted labels + cost/label |
+-----------------------------+
```

## Worked example

Hypothetical: labelling 3,000 support answers for correctness and completeness. Pilot with vague guidelines: agreement kappa 0.38, average 90 seconds per case. Redesign splits criteria into binary checks with anchored examples, adds source policy text, qualification test, and 8% gold seeds. Hypothetical production run: kappa 0.71, 55 seconds per case, 4% of annotators paused by gold-seed performance and retrained. Cost model: at a hypothetical $18/hour fully loaded, 55 seconds ≈ $0.28 per label; with 15% overlap and adjudication, about $0.36 per trusted label, roughly $1,080 for the set — versus the cost of one bad launch decision made on noisy labels. The pilot's real output was not labels; it was the guideline fixes.

## Comparisons & trade-offs

| Workforce | Strength | Weakness | Fits |
|---|---|---|---|
| Internal team | Domain knowledge, context | Expensive, biased toward own product | Guidelines, adjudication, gold labels |
| Trained vendor annotators | Scale, process, turnaround | Needs training investment | Bulk labelling with QA |
| Domain experts | Verifiable correctness | Scarce, costly, slow | Medical/legal/financial gates |
| Crowd platforms | Cheap, fast | Quality variance, confidentiality | Low-risk, simple judgements |
| Model pre-label + human verify | Speed | Anchoring bias | High-volume, low-stakes triage |

## Failure modes & traps

- Vague guidelines scaled fast: thousands of labels encoding private interpretations; agreement measured too late to fix cheaply. Pilot, measure, then scale.
- Piece-rate rushing: pay structures rewarding speed over care; detect via time-per-case outliers and gold-seed failure.
- Annotator drift: standards shift over weeks; rolling gold seeds and agreement tracking catch it, one-off training does not.
- Asking unverifiable questions: annotators judging factual correctness without sources — they guess, and the guess becomes ground truth.
- Confidentiality leakage: production data with PII sent to annotators without redaction, access control, or data-processing terms.
- Adjudication bottleneck: disagreements queue for one senior reviewer and stall the pipeline; staff adjudication as a role, not a favour.

## Interview follow-ups

**Q1. How do you ensure annotation quality?** Atomic tasks, anchored guidelines, qualification tests, seeded gold cases, overlap agreement monitoring, per-annotator tracking, and adjudication — measured continuously, not assumed.

**Q2. How do you design a labelling task?** Decompose into verifiable atomic questions, supply the context needed to verify, anchor boundary examples, allow "cannot tell," and pilot before scaling.

**Q3. How do you manage cost?** Redundancy only on samples, model pre-labelling where anchoring is acceptable, expert time reserved for adjudication/guidelines, and cost per trusted label as the unit.

**Q4. Internal, vendor, or crowd?** Internal for guidelines and gold, trained vendors for scale, experts for verifiable domain gates, crowd only for low-risk simple judgements with strong QA.

**Q5. What metrics run the operation?** Inter-rater agreement, gold-seed accuracy, time per case, adjudication rate, cost per trusted label, and turnaround versus decision deadlines.

## Cheat sheet

- Atomic, verifiable questions with context and anchored examples.
- Pilot → measure agreement → fix guidelines → scale. Guidelines are versioned code.
- QA: qualification, gold seeds, overlap sampling, per-annotator tracking, adjudication.
- Cost unit = cost per trusted label, including QA and training.
- Experts for gates and adjudication; generalists for bulk; redact before sharing data.
- Watch drift continuously; training decays.
