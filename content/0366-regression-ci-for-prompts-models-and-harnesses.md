---
title: Regression CI for prompts, models and harnesses
group: Latest — Dec 2026 update
order: 366
---
# Regression CI for prompts, models and harnesses

## Definition

Regression CI applies continuous-integration discipline to AI system changes: every change to a prompt, model version, retrieval configuration, tool schema or harness code triggers automated evaluation against versioned suites, with gates that block, warn or pass based on statistically meaningful quality deltas. Because LLM outputs are stochastic and judges are noisy, the engineering differs from unit-test CI: suites are tiered by cost (fast smoke subsets per commit, full suites nightly or pre-release), comparisons are paired against the previous version, flaky cases are managed explicitly, and thresholds distinguish blocking regressions from noise.

## Intuition

Prompts are code that nobody versions like code. A wording tweak that fixes one complaint silently breaks three other behaviours; a provider model update shifts tone, refusal rates and tool-calling reliability overnight. Without automated gates, quality management is anecdote-driven — whoever tested last, wins. Eval CI makes quality a merge criterion: changes carry evidence, regressions are caught before users find them, and the suite accumulates every past failure as a permanent guard. The cost is real (judge calls, latency, flakiness management), so tiering and statistical rigour decide whether the system is trusted or bypassed.

## How it works / Formal theory

Pipeline design:

```
On change (prompt/model/config/harness diff):
  Tier 1 smoke: 50-150 critical cases, deterministic checks + cheap judge,
                minutes, blocks merge on critical failures
  Tier 2 full:  golden set + safety suite + trajectory evals,
                pre-release/nightly, paired comparison vs baseline
  Tier 3 deep:  simulation suites, red-team variants, human audit sample,
                weekly or on major version bumps
Gating logic:
  block: critical-slice regression, safety ASR increase, deterministic failures
  warn:  small aggregate deltas within/near noise band
  pass:  deltas within tolerance; report effect sizes with confidence intervals
```

Flakiness handling: run stochastic cases multiple times or set temperature 0 where representative; track per-case pass rates and quarantine chronically flaky cases for repair rather than letting them train the team to ignore red builds. Cost control: cache judge verdicts for unchanged outputs, sample large suites intelligently (stratified subsets with known detection power), use smaller judges for screening. Version everything: prompts, model snapshots, dataset, rubric, judge — a score without versions is not reproducible. Provider model changes are treated as code changes: pin versions where possible, and run Tier 2 before adopting new snapshots.

## Diagram

```text
+--------------------------------------------------------------------+
| Regression CI for prompts, models and harnesses                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Tier suites by cost: smoke per commit, full pre-release, deep   |
| periodically                                                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Paired comparisons, slice-level gates, confidence intervals -   |
| not raw deltas                                                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Version prompts, models, data, rubrics, judges                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Manage flakiness explicitly or the gate will be ignored         |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: team edits a support prompt to be "more concise". Tier 1 smoke passes. Tier 2 paired comparison on 800 cases: aggregate score 86.1% → 85.7% (within noise), but dispute-resolution slice drops 88% → 79% — concise answers omit required disclosure text. Gate blocks with slice-level report; prompt revised to exempt compliance disclosures; slice recovers to 87%, aggregate 86.4%. Separately, provider announces a model snapshot update; Tier 2 run against the new snapshot shows tool-argument accuracy down 3 points, so adoption is delayed pending a tool-description fix. Both incidents would previously have shipped on vibes.

Suite composition should mirror risk, not just traffic. Alongside the golden set, CI typically carries a safety/regression suite (every past jailbreak and policy failure), a tool-call suite with mocked tools, format/schema contract tests that run deterministically without judges, and cost/latency assertions so a quality gain bought at triple the tokens is a deliberate decision. Test data management becomes real engineering: fixtures for retrieval corpora and tool responses must be versioned with the suite, or results drift for reasons unrelated to the change under test. Reporting quality determines adoption: a red build should show which slices regressed, example failing cases with diffs against baseline behaviour, and effect sizes with intervals — not a single percentage. Teams that invest in this reporting get engineers who trust and use the gate; teams that emit opaque scores get override culture, after which the suite might as well not exist.

## Comparisons & trade-offs

| Gate style | Sensitivity | False alarms | Cost/latency | Trust risk |
|---|---|---|---|---|
| Single aggregate threshold | Low (slice regressions hide) | Moderate | Low | Silent slice breakage |
| Slice-level paired gates | High | Managed via CIs | Moderate | Complexity |
| Human review per change | High judgement | Low | Very high, slow | Bottleneck, inconsistency |
| No gates, online monitoring only | Post-hoc | — | Low upfront | Users find regressions |

## Failure modes & traps

- **Flaky-suite fatigue:** nondeterministic failures train engineers to merge on red. Measure flakiness, quarantine and fix; a gate ignored is worse than none.
- **Noise-chasing:** blocking on 0.3-point moves within confidence intervals. Use paired tests and minimum effect sizes; warn instead of block in the noise band.
- **Suite staleness:** CI guards yesterday's behaviour while product moved on. Feed production failures into the suite continuously; review coverage quarterly.
- **Judge drift inside CI:** unpinned judge model changes scores without any system change. Pin and version the judge like any dependency.
- **Cost blow-up:** full judge-scored suites on every commit price teams out of running them. Tier ruthlessly; smoke subsets must still cover critical slices.

## Interview follow-ups

**Q: What belongs in Tier 1 smoke?** A: Critical-path and safety cases, deterministic format/tool checks, and representatives of each major slice — sized to run in minutes with known detection limits.

**Q: How do you handle stochastic outputs in CI?** A: Temperature control where representative, repeated runs with pass-rate thresholds for inherently variable cases, paired comparisons, and flakiness tracking per case.

**Q: Prompt change vs model change — same pipeline?** A: Same suites and gates; model changes additionally warrant Tier 3 depth (simulation, safety, cost/latency profiling) because blast radius is larger.

**Q: When may a red gate be overridden?** A: Documented exception with owner, reason, compensating monitoring and expiry — never silently. Override rate itself is a health metric for the suite.

## Cheat sheet

- Tier suites by cost: smoke per commit, full pre-release, deep periodically.
- Paired comparisons, slice-level gates, confidence intervals — not raw deltas.
- Version prompts, models, data, rubrics, judges; provider updates are code changes.
- Manage flakiness explicitly or the gate will be ignored.
- Every production failure becomes a permanent regression case.
