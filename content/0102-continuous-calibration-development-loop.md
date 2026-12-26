---
title: Continuous calibration/development loop
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 102
---
# Continuous calibration/development loop

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

The continuous calibration/development loop is the recurring cycle that keeps an AI system improving after launch: monitor production quality and drift, sample failures, run error analysis, fix the largest cluster, verify on eval suites, roll out through gates, and recalibrate the measurement instruments themselves — judges, rubrics, thresholds, datasets — as the system and users evolve. "Calibration" is the distinctive half: not only fixing the product, but repeatedly re-aligning the yardsticks so scores keep meaning the same thing.

## Intuition

Launch is the start of the system's real education. Users behave unexpectedly, policies change, providers update models, and yesterday's eval set slowly stops representing today's product. Teams that treat quality as a launch event watch metrics decay and argue about whose fault it is. Teams running the loop treat quality as a subscription: small, regular payments of sampling, analysis, and fixes that compound into a system that gets measurably better while competitors' demos stay frozen.

## How it works / Formal theory

The loop runs on a cadence with clear stages. Sense: dashboards for online metrics, drift signals, sampled judge scores, feedback clusters. Sample and label: weekly failure sampling from production plus eval regressions, human-labelled for root cause. Analyse: cluster, quantify, prioritise by frequency × severity × fixability. Fix: prompt, retrieval, content, routing, model, or product change matched to cause. Verify: offline suite, shadow/canary gates, online guardrails. Calibrate: refresh golden datasets, re-check judge–human agreement, revisit thresholds against new baselines, update taxonomy.

```text
weekly:   sample failures -> cluster -> fix top cluster -> eval -> gated rollout
monthly:  dataset refresh, judge recalibration sample, threshold review, drift audit
quarterly: taxonomy/rubric revision, human eval benchmark, loop-effectiveness review
loop metrics: cycle time signal->fix, cluster coverage, score trend on frozen core,
              judge-human agreement trend, incident recurrence rate
```

Calibration deserves emphasis because instruments drift invisibly. Judge models get updated by providers; rubrics that matched last quarter's product misjudge new features; thresholds set against an old baseline certify mediocrity or block progress; annotators' standards wander. Scheduled recalibration — fresh human labels compared against judge scores, agreement re-measured, thresholds re-derived — keeps the measurement stack honest.

Ownership and rhythm make it real: a named quality owner, a standing weekly review with decisions recorded, and capacity explicitly allocated. A loop that depends on spare time stops exactly when the team is busiest, which is when quality risk peaks.

## Diagram

```text
+-------------------------------+
| Weekly failure review         |
+-------------------------------+
                |
                v
+-------------------------------+
| Fix top cluster               |
+-------------------------------+
                |
                v
+-------------------------------+
| Eval-gated rollout            |
+-------------------------------+
                |
                v
+-------------------------------+
| Monthly dataset/judge refresh |
+-------------------------------+
                |
                v
+-------------------------------+
| Quarterly rubric review       |
+-------------------------------+
                |
              <-- repeat until stop condition / budget
```

## Worked example

Hypothetical: a customer-support assistant team runs the loop for two quarters. Weekly cycles fix, in order: stale policy retrieval, citation format, over-refusal on billing, Spanish tone, tool-call argument errors. Frozen-core eval score rises 84% → 91%; online resolution rises 6 points; escalation falls. Monthly calibration catches a subtle problem in month four: judge–human agreement has slipped from kappa 0.70 to 0.55 after a provider judge update, meaning recent "improvements" were partly instrument drift. The team pins the judge, recalibrates the rubric, re-baselines scores (honest dip to 89%), and continues. Without the calibration half, they would have celebrated phantom gains while real quality plateaued.

## Comparisons & trade-offs

| Operating mode | Quality trajectory | Cost profile | Risk |
|---|---|---|---|
| Launch and leave | Decays with drift | Low until incident | Silent rot, surprise failures |
| Reactive firefighting | Sawtooth | Spiky, incident-driven | Recurrence, team burnout |
| Continuous loop, weekly cadence | Compounding improvement | Steady allocated capacity | Ritual without decisions |
| Loop without calibration | Apparent improvement | Steady | Phantom gains from instrument drift |
| Heavy quarterly re-evaluation only | Stepwise | Bursty | Drift accumulates between audits |

## Failure modes & traps

- Loop as ritual: meetings review dashboards, no cluster gets an owner or a fix. Every cycle ends with a chosen fix and a verification plan.
- Fixing without verifying: changes shipped on intuition, regressions discovered by users. Eval and rollout gates are loop stages, not bureaucracy.
- Calibration skipped: judge, rubric, dataset, and thresholds frozen while product moves; scores become fiction with decimals.
- Capacity not allocated: loop work loses to feature deadlines every week. Ring-fence time; quality debt compounds like financial debt.
- Only offline or only online signals: evals without production sampling miss real drift; online metrics without evals cannot verify fixes safely.
- No frozen reference: everything changes at once — dataset, judge, thresholds — and trends become uninterpretable. Change one instrument at a time, annotate breaks.

## Interview follow-ups

**Q1. What does your post-launch quality loop look like?** Weekly sense–sample–analyse–fix–verify cycle, monthly dataset/judge/threshold calibration, quarterly rubric and taxonomy review, with a named owner and allocated capacity.

**Q2. What is calibration in this context?** Re-aligning measurement instruments — judge versus human labels, rubric versus current product, thresholds versus new baselines, dataset versus current users — so scores stay meaningful.

**Q3. How do you know the loop works?** Frozen-core score trend, online outcome trend, signal-to-fix cycle time, cluster coverage, incident recurrence, and judge–human agreement stability.

**Q4. How much capacity does it need?** A ring-fenced fraction — often 10–20% of team time for a mature AI feature — scaled by risk and traffic; unallocated loops die under deadline pressure.

**Q5. What breaks the loop most often?** Ritual without decisions, skipped calibration, and capacity starvation; each has a structural fix rather than a motivational one.

## Cheat sheet

- Weekly: sample → cluster → fix top cluster → verify → gated rollout.
- Monthly: refresh dataset, recalibrate judge, review thresholds, audit drift.
- Calibration keeps yardsticks honest; instruments drift invisibly.
- Named owner, ring-fenced capacity, decisions recorded each cycle.
- Frozen core for trends; change one instrument at a time.
- Loop health: cycle time, cluster coverage, recurrence rate, agreement trend.
