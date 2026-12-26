---
title: Eval-driven development and drift monitoring
group: Latest — Dec 2026 update
order: 370
---
# Eval-driven development and drift monitoring

## Definition

Eval-driven development (EDD) is building AI features eval-first: define the failure taxonomy and evaluation cases before or alongside the feature, iterate against measured scores rather than anecdotal demos, and gate release on thresholds. Drift monitoring is its production counterpart: continuously measuring whether inputs, outputs and quality are shifting away from the conditions the system was validated under — input drift (new query types, languages, document formats), output drift (length, refusal rate, format), quality drift (sampled judge/human scores), and concept drift (the correct answer itself changes as policy/world changes). Together they close the loop between development-time measurement and production reality.

## Intuition

Demo-driven development optimises for the three examples the builder tried. Eval-driven development forces the question "how will we know it works, for whom, and what failure would block launch?" before sunk cost makes honesty expensive. Drift monitoring exists because AI systems degrade silently: no exceptions, no error logs — just gradually worse answers as the world, users and upstream data move. A system without drift monitoring has an unknown expiry date; the only question is whether you learn about it from dashboards or from complaints.

## How it works / Formal theory

EDD workflow: (1) write the quality definition — dimensions, failure taxonomy, critical slices; (2) build seed eval set (real examples where possible, synthetic to fill gaps) before tuning prompts/models; (3) baseline the naive approach; (4) iterate with paired comparisons on the set, adding cases for every new failure observed; (5) pre-register launch thresholds including safety and cost/latency; (6) canary with online guardrails. Drift monitoring signals, each with alert thresholds tied to actions:

```
Input drift:    embedding-distribution shift, intent mix, language mix,
                document-source mix, query length — PSI/KL or classifier AUC
Output drift:   refusal rate, length, format validity, tool-call mix,
                citation rate, escalation rate
Quality drift:  sampled judge scores, human audit scores, acceptance/edit rates
System drift:   latency percentiles, cost per task, error/timeout rates,
                provider model version changes
Alert design:   threshold + window + minimum volume + runbook action;
                burn-rate style alerts for SLOs, not single-point spikes
```

Distinguish drift types because responses differ: input drift may need new eval slices and data; concept drift needs label/policy updates; quality drift with stable inputs points at model/provider/harness changes — version attribution in traces makes this diagnosable.

## Diagram

```text
+--------------------------------------------------------------------+
| Eval-driven development and drift monitoring                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. EDD: quality definition + seed eval before tuning               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Drift types: input, output, quality, concept, system -          |
| different responses each                                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Alerts need threshold + window + volume + runbook action +      |
| owner                                                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Golden sets must absorb new production slices or scores become  |
| fiction                                                            |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example (hypothetical)

Hypothetical: document-QA feature built eval-first: 300 cases across five document types, launch bar 85% accuracy with no slice below 75%. Iteration: baseline 71%, chunking fix 79%, reranker 86% with worst slice 78% — launch. Three months later drift dashboard: input mix shows a new document format rising from 0% to 18% of traffic (a partner integration), sampled quality on that slice is 63%, overall acceptance down 4 points, while the golden set still scores 86% because it contains none of the new format. Response: add 80 cases of the new format to the golden set (score honestly drops to 82%), fix parsing for the format, recover slice to 84%, add input-mix alerting for new sources. Without drift monitoring, the team would have trusted the stale 86% for quarters.

## Comparisons & trade-offs

| Practice | Catches | Misses | Cost |
|---|---|---|---|
| Demo-driven iteration | Obvious breakage | Slice failures, regressions | Hidden, paid later |
| Eval-driven development | Measured quality, regressions | Unimagined production shift | Upfront eval investment |
| Drift monitoring | Production shift, silent decay | Root cause (needs traces) | Instrumentation + sampling |
| Periodic manual review | Nuanced quality issues | Timeliness, scale | Expert time |

## Failure modes & traps

- **Eval set as ceiling:** optimising only measured dimensions while unmeasured quality rots. Rotate in fresh production cases; keep qualitative review.
- **Alert fatigue:** thresholds without volume minimums or runbook actions train teams to ignore dashboards. Every alert needs an owner and a response.
- **Drift without attribution:** knowing quality dropped but not which version/input caused it. Trace-level version attribution and slice breakdowns are prerequisites.
- **Concept drift denial:** policy changed, golden labels did not, system "regresses" by being right. Tie labels to policy versions.
- **Launch thresholds negotiated after results:** bars moved to fit scores. Pre-register; exceptions documented with expiry.

## Interview follow-ups

**Q: What do you build first, feature or eval?** A: A seed eval and quality definition first — even 50 cases — then the simplest baseline. The eval shapes the feature; retrofitting measurement after tuning invites self-deception.

**Q: Which drift signal do you alert on first?** A: Sampled quality score by slice plus input-mix shift; together they distinguish "world changed" from "system broke". Refusal/escalation rates are cheap early warnings.

**Q: Quality drift detected — first steps?** A: Slice it (intent, source, version), check provider/model/config changes in traces, sample failing cases, reproduce offline, then fix and add regression cases.

**Q: How often refresh eval sets?** A: Continuously from production failures; formally review coverage against traffic mix quarterly or on major product changes.

## Cheat sheet

- EDD: quality definition + seed eval before tuning; pre-registered launch bars.
- Drift types: input, output, quality, concept, system — different responses each.
- Alerts need threshold + window + volume + runbook action + owner.
- Golden sets must absorb new production slices or scores become fiction.
- Version attribution in traces turns drift alerts into diagnoses.
