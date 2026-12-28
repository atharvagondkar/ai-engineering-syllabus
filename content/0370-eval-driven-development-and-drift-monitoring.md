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

## Deep dive — derivations, edge cases and decision rules

Drift monitoring is change detection on a stream, and its mathematics is dominated by the trade-off between detection delay and false alarms. A cumulative sum statistic accumulates evidence that the mean has shifted from a reference $\mu_0$ toward an alternative, resetting when evidence favours stability. Population Stability Index compares binned production proportions $q_i$ with reference proportions $p_i$ through $\sum_i (q_i-p_i)\ln(q_i/p_i)$, which is symmetric in spirit to a divergence and grows when mass moves between bins. Neither statistic knows whether the movement matters. Input drift can be harmless if the new segment is easy, while tiny input movement can be catastrophic if it crosses a policy boundary. Quality drift estimated from sampled judge scores inherits sampling bias: if sampling over-represents short, English, successful sessions, the monitored mean estimates the sampled population rather than the served population. Importance weighting can correct known sampling probabilities, but weights with high variance trade bias for noise and must be clipped with the clipping reported.

$$S_t=\max(0,S_{t-1}+x_t-\mu_0-k),\qquad \mathrm{PSI}=\sum_i (q_i-p_i)\ln\frac{q_i}{p_i}$$

Consider a second hypothetical, distinct from document QA: a travel-planning assistant sees queries mentioning rail passes rise from two percent to nine percent after a marketing campaign. PSI on intent bins reaches $0.28$, conventionally large, yet sampled task success on rail queries is $91\%$ because timetable tools handle them well, so overall quality barely moves. Sensitivity runs the other way for a smaller shift: refund-policy questions rise only from one percent to three percent, PSI stays modest, but success on that slice is $54\%$ after a policy change, dragging overall acceptance down and creating compliance risk. Weighting slices by traffic share multiplied by failure cost would rank the refund shift first despite its smaller PSI. The lesson is that drift alarms should be denominated in expected harm, approximately traffic share times quality drop times cost per failure, not in distributional distance alone.

Edge cases include feedback loops where the system changes the inputs it later monitors, seasonality masquerading as drift every Monday, and delayed labels that make quality drift visible weeks after input drift. A golden set refreshed too eagerly chases production and loses value as a fixed regression anchor; refreshed too rarely, it certifies a vanished world. Judge drift is especially treacherous because the measurement instrument moves while appearing to report model movement, so a frozen human-labelled audit sample must anchor the judge. Concept drift, where the correct answer changes, cannot be detected from inputs alone at all.

Decision rules should route by harm. If PSI exceeds $0.25$ on a major input dimension, then slice quality by the moved bins before retraining anything. If expected harm, traffic share times failure-rate increase, exceeds one percent of sessions, then page the owning team rather than filing a dashboard note. If sampled quality falls but input mix is stable, then suspect model, index or judge change and bisect by version. If a new segment exceeds five percent of traffic with no golden cases, then add cases before the next release gate. If alarms fire on a known seasonal cycle twice, then move to seasonally adjusted baselines instead of widening thresholds blindly.

Monitoring cadence should match the speed at which harm accumulates. High-traffic safety slices warrant hourly checks with tight alarms, while slow-moving quality trends are better judged weekly to avoid chasing noise. Every drift alert needs a named response playbook distinguishing data refresh, index rebuild, prompt revision, model rollback and judge recalibration, because an alarm without a differentiated response trains teams to ignore it. Eval-driven development also implies versioning the failure taxonomy itself: when a new failure class appears in production, adding cases for it is part of closing the incident. The golden set then becomes a living record of everything the system has ever been caught doing wrong.

### Sources

- [Langfuse documentation](https://langfuse.com/docs)
- [Arize Phoenix documentation](https://arize.com/docs/phoenix)

## Cheat sheet

- EDD: quality definition + seed eval before tuning; pre-registered launch bars.
- Drift types: input, output, quality, concept, system — different responses each.
- Alerts need threshold + window + volume + runbook action + owner.
- Golden sets must absorb new production slices or scores become fiction.
- Version attribution in traces turns drift alerts into diagnoses.
