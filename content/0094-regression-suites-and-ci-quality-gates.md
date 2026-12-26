---
title: Regression suites and CI quality gates
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 94
---
# Regression suites and CI quality gates

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

A regression suite is a maintained set of eval cases — especially past failures — run automatically on every relevant change to detect quality degradation. CI quality gates are the decision rules wired into the delivery pipeline: if metrics fall below thresholds, or guardrail cases fail, the change cannot merge or deploy. Together they give AI systems the equivalent of a test suite in software engineering, adapted to probabilistic outputs: statistical thresholds instead of exact assertions, and curated failure cases instead of unit tests alone.

## Intuition

Every fixed AI bug is a future regression waiting for a prompt edit, model swap, or retrieval change to resurrect it. Teams without regression suites play whack-a-mole: fixing billing answers breaks refund answers, discovered by users. The suite converts institutional memory — every incident, every embarrassing output — into an automated check that runs before users see the change. The gate converts that check from advice into a boundary.

## How it works / Formal theory

Suite composition: golden cases for core quality, a regression subset grown from every production failure and incident (each with the case that would have caught it), gate cases for safety/legal/format must-passes, and slice coverage for important segments. Cases are versioned with the code and prompts they test.

Gates need statistical design. Outputs are stochastic, so a single run's score has variance: fix temperature where possible, run enough cases, and set thresholds with tolerance bands derived from measured run-to-run variance. A gate that flakes randomly trains engineers to bypass it — the worst outcome. Common rule shapes:

```text
merge blocked if:
  any gate case fails (safety, PII, format)                # zero tolerance
  primary metric drops > delta vs main (paired cases, CI)  # statistical tolerance
  any protected slice drops > slice_delta                  # segment guardrail
  cost or p95 latency exceeds budget                       # operational guardrail
warn-only tier for noisy/new metrics until variance is characterised
```

Pipeline placement trades speed against coverage: a fast smoke suite (50–150 cases, deterministic checks, small judge) on every pull request; the full suite nightly and before release; expensive human evaluation on release candidates. Cache model responses where inputs are unchanged, parallelise judge calls, and keep PR-suite runtime in minutes or developers route around it.

Ownership completes the system: a named owner for suite health, a process for adding incident cases within days, quarantine procedure for flaky cases with expiry, and a bypass mechanism that requires explicit sign-off and leaves an audit trail — bypasses will happen; make them visible and rare.

## Diagram

```text
+---------------------------+
| PR: prompt/model change   |
+---------------------------+
              |
              v
+---------------------------+
| Regression suite in CI    |
+---------------------------+
              |
              v
+---------------------------+
| Gate cases + slice deltas |
+---------------------------+
              |
              v
+---------------------------+
| Merge or block            |
+---------------------------+
              |
            `-- fail / no: block, escalate, or roll back
```

## Worked example

Hypothetical: a team ships a prompt change improving answer conciseness. The PR suite (180 cases) shows primary quality +1.2 points, but two gate cases fail — the shorter prompt dropped a required disclaimer in regulated answers — and the Spanish slice drops 6 points. Merge blocks. The fix restores the disclaimer instruction and adds Spanish examples; re-run passes all gates with conciseness gains intact. Hypothetical cost: 11 minutes of CI and an hour of iteration, versus a compliance incident and a silent quality drop for Spanish users. The suite's value was not the average improvement it confirmed but the two specific harms it caught.

## Comparisons & trade-offs

| Gate style | Sensitivity | Flakiness | Fits |
|---|---|---|---|
| Zero-tolerance gate cases | Catches catastrophic failures | Low if deterministic | Safety, legal, format |
| Threshold vs baseline (paired) | Detects gradual regression | Medium; needs variance handling | Primary quality metric |
| Slice guardrails | Protects segments | Higher on small slices | Languages, tiers, query types |
| Warn-only metrics | Visibility without blocking | — | New/noisy metrics being characterised |
| Nightly full suite | Deep coverage | — | Release decisions, trend tracking |

## Failure modes & traps

- Flaky gates: stochastic scores near thresholds block randomly; engineers learn to re-run or bypass, and the gate dies socially before it dies technically. Tolerance bands, paired comparisons, fixed seeds/temperature.
- Suite that only grows: run time balloons, obsolete cases punish correct changes. Retire and quarantine with discipline.
- Thresholds set by hope: bars nobody measured variance for. Characterise run-to-run noise first, then set deltas.
- No incident-to-case pipeline: the same failure recurs because nobody added the case. Make it part of incident closure.
- Bypass without trace: silent overrides for deadline pressure. Sign-off plus audit log, reviewed monthly.
- PR suite too slow: 45-minute gates get skipped. Tier the suites; keep the merge path in minutes.

## Interview follow-ups

**Q1. How do CI gates work with stochastic outputs?** Paired cases, tolerance bands from measured variance, deterministic settings where possible, zero tolerance only for gate cases, and warn-only tiers for noisy metrics.

**Q2. What belongs in a regression suite?** Core golden cases, every past production failure as a case, safety/legal gate cases, and segment slices — versioned with code and prompts.

**Q3. How do you keep gates from being bypassed?** Fast PR tier, low flakiness, visible sign-off bypass with audit, and suite ownership; a gate engineers trust is a gate they keep.

**Q4. How do you handle a flaky case?** Quarantine with expiry and owner, investigate variance source, fix or retire — never silently delete or ignore.

**Q5. What runs where?** Smoke suite per PR, full suite nightly/pre-release, human eval on release candidates, online monitoring after deploy.

## Cheat sheet

- Every incident becomes a regression case; memory automated.
- Gates: zero-tolerance for safety/legal/format; statistical deltas for quality; slice guardrails.
- Characterise variance before setting thresholds; flaky gates get bypassed.
- Tier suites: fast PR smoke, nightly full, human on release candidates.
- Bypass requires sign-off and leaves an audit trail.
- Named owner for suite health, quarantine, and retirement.
