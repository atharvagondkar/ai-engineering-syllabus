---
title: Harness evals and trace-driven improvement
group: Latest — Dec 2026 update
order: 334
---
# Harness evals and trace-driven improvement

## Definition

Harness evaluation measures the scaffolding around the model — loop design, context assembly, tool runtime, guardrails, recovery — separately from raw model capability. Trace-driven improvement is the discipline of mining production traces for failure patterns, converting them into regression tests, fixing the harness, and proving the fix on the suite. Together they answer: is the system failing because the model is weak, or because our harness wastes, misleads or fails to protect a capable model?

## Intuition

A race car and its pit crew: lap times blame the driver until you notice pit stops taking forty seconds. Agent quality complaints similarly default to "the model" while the harness truncates tool results badly, retries pointlessly, or buries instructions mid-context. Harness evals time the pit stops. Traces are the race telemetry — every step, tool call, token count and stop reason, waiting to be mined.

## How it works / Formal theory

Harness metrics: step efficiency (steps to completion vs optimal), recovery rate (fraction of tool errors recovered without human help), false-green rate (runs reported successful that actually failed criteria), budget adherence, loop/stop-reason distribution, context composition per step, guardrail block precision. Model-swap experiments isolate harness contribution: same harness, different models shows model effect; same model, harness variants shows harness effect. Without this separation, teams upgrade models to compensate for fixable scaffolding bugs.

Trace-driven loop: sample production traces (all failures, plus random successes), cluster by failure pattern, pick the largest cluster, write regression cases reproducing it, fix harness, verify suite passes and the cluster shrinks in production. Ten real failure traces converted to tests beat a hundred synthetic ones, because they encode actual distribution.

```text
harness_scorecard: success_rate, steps/task, recovery_rate,
  false_green_rate, cost/task, stop_reason_histogram, guardrail_precision
isolation: fix model, vary harness -> harness effect
           fix harness, vary model -> model effect
improvement loop: mine traces -> cluster failures -> regression tests
                  -> harness fix -> suite gate in CI -> monitor cluster rate
```

Regression suites run in CI on harness changes, prompt changes and model upgrades — the three ways agent behaviour silently shifts.

## Diagram

```text
+--------------------------------------------------------------------+
| Harness evals and trace-driven improvement                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Scorecard: success, steps, recovery, false-green, cost, stop    |
| reasons                                                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Isolate harness vs model effects with controlled swaps          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Mine traces, cluster, fix largest, regression-test from real    |
| traces                                                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Sample successes too - false-greens hide there                  |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example

Hypothetical: an agent's success rate stalls at 78%; the team assumes model limits. Trace mining of 400 failures shows: 31% tool-result truncation hiding needed fields, 22% retry loops on a flaky API, 18% context overflow from history bloat, 12% guardrail false positives, 17% genuine model reasoning errors. Fixes: result shaping with field extraction, retry caps with backoff, history summarisation, guardrail threshold tuning. Success rises to 89% on the same model; cost per task falls 24%. Each fix ships with regression cases built from the original traces, so the clusters cannot silently return. The model upgrade, when it comes, is evaluated against this hardened harness and shows a clean, attributable +3 points.

Cost attribution per harness component completes the picture: tokens spent on context assembly, retries, verification and guardrail classifiers, separated from productive generation. Teams routinely discover double-digit percentages of spend in retry loops and oversized contexts — waste invisible in a single cost-per-task number but obvious once traces attribute spend to the component that caused it.

## Comparisons & trade-offs

| Eval focus | Measures | Catches | Misses |
| --- | --- | --- | --- |
| Model benchmarks | Raw capability | Model selection errors | Harness waste/misdirection |
| End-to-end task evals | System success | Overall regressions | Which layer caused them |
| Harness scorecard | Steps, recovery, false-green, cost | Scaffolding defects | Answer quality nuance |
| Trace mining | Real failure distribution | Largest actual clusters | Rare catastrophic cases |
| Synthetic failure injection | Robustness to known faults | Loop/cascade fragility | Unknown failure modes |

## Failure modes & traps

- **Blaming the model first:** upgrading models to mask harness defects, paying frontier prices for scaffolding bugs.
- **Success-only sampling:** mining failures alone misses false-greens — reported successes that were wrong.
- **No regression conversion:** fixing a trace cluster without tests; it returns next quarter.
- **Vanity metrics:** average latency hiding stop-reason distribution and tail failures.
- **Eval suite rot:** cases no longer matching production distribution; refresh from traces continuously.
- **Unattributed changes:** shipping harness + prompt + model changes together, learning nothing.

## Interview follow-ups

**Q1. How do you separate harness from model quality?** Controlled swaps: vary one, fix the other, compare scorecards. Attribute improvements before paying for model upgrades.

**Q2. What is false-green rate and why track it?** Runs claiming success while failing criteria — the most dangerous failure, because nobody investigates. Measure with verifier checks on sampled successes.

**Q3. How do traces become improvements?** Sample, cluster by pattern, fix the largest cluster, convert its traces to regression tests, gate in CI, monitor cluster rate in production.

**Q4. Which harness metrics matter most?** Success rate, steps/task, recovery rate, false-green rate, cost/task and stop-reason histogram.

**Q5. How often do you refresh eval cases?** Continuously from production traces; a suite frozen at launch measures a distribution that no longer exists.

## Cheat sheet

- Scorecard: success, steps, recovery, false-green, cost, stop reasons.
- Isolate harness vs model effects with controlled swaps.
- Mine traces, cluster, fix largest, regression-test from real traces.
- Sample successes too — false-greens hide there.
- Gate harness/prompt/model changes on the suite in CI.

Trace infrastructure is the prerequisite investment: structured spans per step with context composition, tool calls, budgets and stop reasons, retained long enough to mine and redacted well enough to share. Teams without traces debug by anecdote; teams with traces debug by cluster size.
