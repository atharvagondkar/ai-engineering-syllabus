---
title: Eval-gated CI/CD for prompts and models
group: TRACK C — AI Engineering (builder track)
order: 183
---
# Eval-gated CI/CD for prompts and models

## Definition
Eval-gated CI/CD applies continuous integration discipline to prompts and models: every change triggers automated evaluation suites, and promotion to production requires passing pre-set quality, safety, latency, and cost thresholds. It replaces "looked good in the playground" with repeatable evidence. Gates range from fast smoke checks on every commit to full regression suites and canary analysis before full rollout.

## Intuition
Unit tests did not slow software teams down; they made change safe enough to move faster. Prompt and model changes are behaviour changes with the same blast radius, except failures are statistical rather than deterministic. Eval gates are the test suite for probabilistic behaviour — imperfect, but vastly better than discovering regressions from user complaints.

## How it works / Formal theory
Pipeline stages: lint/format checks on prompts and schemas; unit-style deterministic tests (output parses, required fields, refusal cases); scored eval sets (task accuracy, judge-graded quality with frozen judge config); regression comparison against the current production release with paired statistics; safety and policy suites; latency/cost checks via recorded token counts. Promotion rules encode tolerances:

```text
gate: task_score >= prod - 0.5pt (paired CI excludes -1pt)
      AND safety_suite pass AND format_compliance >= 99%
      AND cost_per_1k <= budget AND p95 latency within SLO
then: canary 5% -> compare live metrics -> 50% -> 100%
      auto-rollback on breach
```

Eval sets are versioned and tiered: a fast set (hundreds of cases, minutes) per commit, a full set (thousands) nightly or pre-release. Judge models need calibration and frozen prompts, or the gate measures judge drift. Flaky evals get quarantined and fixed, never silently tolerated.

## Diagram

```text
  PR: prompt/model/config change
        |
        v
  [CI: golden eval set + safety slices + cost/latency checks]
        | pass thresholds            | fail
        v                            v
  [canary % traffic] --> metrics   block merge, show diffs
        | healthy
        v
  [full rollout]   auto-rollback on guardrail metric breach
```

## Worked example
Hypothetical: a team shipping prompt changes weekly added gates after two silent regressions. Fast suite: 400 cases, 6 minutes, run per pull request. It caught a template change that broke JSON compliance from 99.6% to 94% before merge. Pre-release full suite of 4,000 cases with paired comparison blocked a model upgrade that improved headline quality 1 point but regressed a regulated-advice slice by 7 points. Canary analysis with auto-rollback later contained a retrieval-index change whose offline scores looked fine but live latency doubled.

## Comparisons & trade-offs
| Gate stage | Catches | Cost/time | Risk remaining |
|---|---|---|---|
| Deterministic checks | Format, schema, refusal basics | Seconds | Semantic quality |
| Fast eval suite | Large regressions | Minutes, judge/API cost | Small or slice regressions |
| Full paired regression | Small gains/losses, slices | Tens of minutes | Distribution shift live |
| Canary + live metrics | Real-traffic effects | Hours of partial exposure | Slow-burn quality drift |

## Failure modes & traps
Eval sets too small to detect meaningful change, producing green gates and false confidence. Overfitting to the eval set through repeated selection until it stops representing production. Judge bias favouring verbosity or a model family. Gates without owners, so failures get waived routinely. Eval data leaking into fine-tuning or few-shot examples. Thresholds copied from elsewhere rather than derived from product tolerances. Pipeline so slow developers batch changes or bypass it. And no gate on retrieval index, tool definitions, or config changes — behaviour changes through side doors.

## Interview follow-ups
**Q: What belongs in the gate?** A: Deterministic format/safety checks, task quality with paired comparison, slice regressions, latency and cost ceilings.
**Q: How do you handle eval flakiness?** A: Measure variance, set thresholds with statistical margins, quarantine flaky cases, fix root causes; never re-run until green.
**Q: Judge model in CI — safeguards?** A: Frozen judge version/prompt, calibration against human labels, deterministic metrics where possible, periodic re-validation.
**Q: Gate speed versus coverage?** A: Tiered suites — fast per commit, full pre-release, canary live — so feedback stays quick.
**Q: A gate blocks an urgent fix. Then?** A: Documented waiver with owner, expiry, and follow-up; waivers tracked as debt, not routine.

## Implementation notes
Start with deterministic checks and a few hundred representative cases; a small honest gate beats an ambitious flaky one. Source eval cases from production failures and edge cases, refreshed as distribution shifts, with a stable core for trend comparison. Record every gate run with release versions and scores, building a quality history per prompt/model lineage. Budget eval cost explicitly — judge calls at scale are real money, so sample smartly and cache unchanged-case results where valid. Make gate output actionable: failing slices and example diffs, not just a red cross. Extend gates to data and index changes, not only prompts. Review thresholds quarterly against incident history: gates that never catch anything and gates that cry wolf both need recalibration. The cultural goal is that shipping without evidence feels as odd as merging without tests.

Gate design should include cost and latency budgets as first-class criteria, since a prompt change that doubles output length can pass quality gates while breaking unit economics. Record token counts in eval runs so cost deltas appear in the same report as quality deltas. Security and policy suites deserve separate, non-waivable gates: a quality improvement must never trade silently against refusal behaviour. Finally, publish gate results where the team works — pull request comments, release notes — so evidence is visible without hunting through CI logs. Visible gates build the culture that makes gates work.

## Cheat sheet
- Tiered gates: deterministic → fast eval → full paired regression → canary.
- Thresholds from product tolerances with statistical margins.
- Frozen judge config; calibrated against humans.
- Version eval sets; refresh from production failures.
- Auto-rollback on canary breach; waivers owned and expiring.
