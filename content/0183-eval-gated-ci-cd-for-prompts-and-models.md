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

## Deep dive — derivations, edge cases and decision rules

### Paired comparisons are where the statistical power lives

An eval gate is a hypothesis test wearing a CI badge. Scoring candidate and incumbent on the *same* cases, and analysing per-case differences $d_i$, removes case-difficulty variance that would otherwise swamp the effect. If the two systems' scores correlate at $\rho$ across cases, the variance of the mean difference is

$$\mathrm{Var}(\bar d)=\frac{\sigma_1^2+\sigma_2^2-2\rho\sigma_1\sigma_2}{n}$$

With equal variances $\sigma^2$ this collapses to $2\sigma^2(1-\rho)/n$, so at $\rho=0.8$ pairing buys a fivefold variance reduction — equivalent to quintupling the eval set for free. The gate rule should be framed as non-inferiority rather than superiority: ship if the lower confidence bound on $\bar d$ sits above a pre-chosen margin $-\delta$, where $\delta$ encodes how much quality you will trade for the change's other benefits. Multiple slices complicate the error budget. Checking $20$ slices each at $\alpha=0.05$ gives a family-wise false-alarm probability near $1-(0.95)^{20}\approx64\%$ if slices were independent, which is how gates acquire a reputation for crying wolf; either correct for multiplicity on the slices you block on, or demote most slices to warnings and block only on a small, pre-registered set.

### Sizing a gate for a contracts assistant

Imagine a clause-extraction feature where per-case difference scores have standard deviation $0.18$ on a $0$–$1$ scale. With $n=900$ paired cases, the standard error is $0.18/\sqrt{900}=0.006$, so a $95\%$ interval spans about $\pm1.2$ points. A candidate measuring $-0.4$ points therefore cannot be distinguished from a $-1.6$-point regression, and a non-inferiority margin of $\delta=1$ point would correctly block it for insufficient evidence rather than proven harm. Sensitivity check: quadrupling the suite to $3{,}600$ cases halves the standard error to $0.003$ and the interval to $\pm0.6$ points, letting the same $-0.4$ candidate pass — sample size, not the candidate, changed the verdict. The cost side scales too: at $\$0.04$ per judged case the larger suite costs $\$144$ per run instead of $\$36$, and at $30$ pull requests a week that is roughly $\$4{,}300$ versus $\$1{,}100$ weekly. A tiered design resolves the tension: the $900$-case suite per commit, the $3{,}600$-case suite only pre-release, accepting that small regressions are caught late but before users see them.

### Ways gates lie while staying green

Judge drift is the quietest: swapping the judge model or its prompt shifts scores by more than most candidate changes, so an unpinned judge turns the gate into a random number generator with good branding. Repeated selection overfits the suite — after dozens of prompt iterations chosen by the same $900$ cases, the winner is partly adapted to those cases' idiosyncrasies, and live performance regresses toward the mean. Contamination runs deeper when eval cases leak into few-shot examples or fine-tuning data; scores approach perfection while generalisation is untested. Deterministic checks can also mask semantic failure: JSON parses, fields present, citations formatted — and the cited clauses say the opposite of the claim. Finally, a gate that takes $50$ minutes trains developers to batch unrelated changes, destroying the attribution the gate exists to provide.

### Promotion rules with numbers attached

- If the lower $95\%$ bound on the paired difference is below $-\delta$ (set $\delta$ per surface, e.g. $1$ point), then block; do not override with a favourable point estimate.
- If a blocking slice has fewer than $100$ cases, then treat its result as advisory, because its interval is too wide to justify stopping a release.
- If gate runtime exceeds about $15$ minutes for the per-commit tier, then split the suite before developers start bypassing it.
- If the judge, its prompt or its temperature changes, then re-baseline the incumbent before comparing any candidate against old scores.
- If a waiver is granted, then attach an owner and an expiry of at most one release cycle, and count waivers per quarter as a gate-health metric.

### Sources

- [Liang et al., Holistic Evaluation of Language Models](https://arxiv.org/abs/2211.09110)
- [GitHub Actions documentation](https://docs.github.com/en/actions)

## Cheat sheet
- Tiered gates: deterministic → fast eval → full paired regression → canary.
- Thresholds from product tolerances with statistical margins.
- Frozen judge config; calibrated against humans.
- Version eval sets; refresh from production failures.
- Auto-rollback on canary breach; waivers owned and expiring.
