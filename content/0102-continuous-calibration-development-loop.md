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


## Deep dive — derivations, edge cases and decision rules

Calibration has a measurable core: agreement between the judge and human labels, corrected for chance. Cohen's kappa is $\kappa = (p_o - p_e)/(1 - p_e)$, where $p_o$ is observed agreement and $p_e$ is the agreement expected if both raters labelled independently at their observed base rates. The correction matters because a judge that passes everything agrees with humans on every good answer; with a 90% pass base rate that useless judge still shows $p_o = 0.90$, while $p_e$ is also near 0.90 and kappa correctly collapses toward zero. Kappa's known weakness is prevalence sensitivity: when one class dominates, $p_e$ rises and kappa falls even at fixed raw agreement, so a kappa drop must be read alongside the confusion matrix and class balance before concluding the judge degraded. Drift in inputs is tracked separately, for example with population stability index over score or topic buckets, $\text{PSI} = \sum_i (a_i - e_i)\ln(a_i/e_i)$, comparing actual shares $a_i$ against expected shares $e_i$; the common heuristics (below 0.1 stable, 0.1–0.25 investigate, above 0.25 major shift) are conventions, not laws, and should be re-derived from the metric's own historical wobble.

The loop's other derivation is sample sizing for the calibration set itself. Agreement estimated from $n$ double-labelled cases carries standard error about $\sqrt{p_o(1-p_o)/n}$, so distinguishing kappa 0.70 from 0.60 — a drop worth acting on — needs on the order of a few hundred labels, not the fifty a busy team grabs. Control-chart thinking applies to the weekly score trend: an exponentially weighted moving average with a small smoothing constant detects slow decay that week-to-week comparisons drown in noise, while a frozen anchor set, never refreshed, separates product change from instrument change because any movement on identical inputs is instrument or model drift by construction.

$$\kappa = \frac{p_o - p_e}{1 - p_e}, \qquad \text{SE}(p_o) \approx \sqrt{\frac{p_o(1-p_o)}{n}}$$

Hypothetical worked example: a monthly calibration sample of 300 production answers is human-labelled; judge and humans agree on 255, so $p_o = 0.85$. Humans pass 70% and the judge passes 74%, giving $p_e = 0.70 \times 0.74 + 0.30 \times 0.26 = 0.596$, hence $\kappa = (0.85 - 0.596)/(1 - 0.596) \approx 0.63$. The standard error on $p_o$ is $\sqrt{0.85 \times 0.15/300} \approx 2.1$ points, so agreement is 85% ± about 4 points at 95% confidence — if last month's kappa was 0.70 on a similar sample, this month's 0.63 is within noise and should trigger a larger sample, not a rubric rewrite. Sensitivity check: had the same 85% agreement occurred on a set where humans pass 90%, $p_e$ would approach 0.83 and kappa would fall near 0.12, exposing that the sample, not necessarily the judge, changed character.

Failure analysis for the loop itself: sampling only escalated or downvoted conversations calibrates the judge on the hardest slice and biases prevalence, so calibration samples must be drawn from all traffic with stratification, while failure mining draws from the unhappy tail — two different samples for two different questions. Goodhart effects appear when teams optimise the judge's visible criteria (length, formatting, hedging) and real quality stalls; rotating in fresh human benchmarks is the antidote. Annotator drift is indistinguishable from judge drift in a single agreement number; the identification trick is a small set of gold cases with settled labels re-inserted blindly each cycle, so movement on gold implicates annotators or judge, and movement only on new cases implicates the product or the traffic. Simpson's paradox can make every segment improve while the aggregate falls, purely from mix shift toward harder segments, which is why trends are reported per segment and mix-adjusted.

Decision rules: recalibrate when kappa's confidence interval excludes the value the thresholds were derived under, when PSI on input mix crosses the investigate band for two consecutive cycles, or when the provider changes the judge model — whichever comes first; change one instrument at a time and annotate series breaks rather than silently rebasing; promote a production failure cluster into the golden set only with a label and a dedupe check, or the set fills with near-identical cases that overweight one bug; and cap loop work by expected value, fixing clusters in frequency × severity order and stopping when the next cluster's expected gain is below the cost of the cycle that would fix it.

### Sources

- Cohen, J. (1960), "A coefficient of agreement for nominal scales" — https://doi.org/10.1177/001316446002000104
- Google, "Rules of Machine Learning" — https://developers.google.com/machine-learning/guides/rules-of-ml

## Cheat sheet

- Weekly: sample → cluster → fix top cluster → verify → gated rollout.
- Monthly: refresh dataset, recalibrate judge, review thresholds, audit drift.
- Calibration keeps yardsticks honest; instruments drift invisibly.
- Named owner, ring-fenced capacity, decisions recorded each cycle.
- Frozen core for trends; change one instrument at a time.
- Loop health: cycle time, cluster coverage, recurrence rate, agreement trend.
