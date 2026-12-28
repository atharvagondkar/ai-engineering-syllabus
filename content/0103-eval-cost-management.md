---
title: Eval cost management
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 103
---
# Eval cost management

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Eval cost management is controlling what evaluation itself costs — model inference for candidate systems, LLM-judge calls, human labelling, infrastructure, and engineer time — while preserving decision quality. Evals run constantly: every pull request, nightly suites, shadow comparisons, judge scoring of production samples. Unmanaged, eval spend grows with suite size, model prices, and traffic sampling until finance or latency pressure kills the programme; managed well, cost is allocated where it buys the most certainty per unit of spend.

## Intuition

Evaluation is insurance plus instrumentation: you pay continuously to avoid expensive failures and blind iteration. The question is never "can we afford evals" but "which evals buy decision-relevant information." A 5,000-case suite judged by a frontier model on every commit is usually waste; a 150-case smoke suite with deterministic checks plus a deep nightly run is usually wisdom. Cost management is experimental design applied to your own measurement budget.

## How it works / Formal theory

First, account honestly. Cost per eval run = candidate inference (cases × tokens) + judge inference + human labelling amortised + infrastructure + engineer waiting time. Track cost per run, per suite, and per decision (launch gate, PR check), sliced like production spend.

Then optimise by tiering. Fast tier per pull request: small representative suite, deterministic/programmatic checks first, cheap judge or sampled judging. Deep tier nightly/pre-release: full golden set, stronger judge, pairwise comparisons. Human tier: calibration samples and release candidates only. Statistical efficiency cuts cases needed: paired comparisons on identical cases, sequential testing that stops when the verdict is clear, and focusing cases on discriminating examples rather than ones every candidate passes.

```text
run_cost = cases * (candidate_tokens*price_c + judge_tokens*price_j) + human + infra
levers: fewer/smarter cases | cheaper judge where calibrated | caching unchanged outputs
        sampling production judging | deterministic checks before judge calls
        tiering: PR smoke / nightly deep / human calibration
guardrail: cost cuts must not reduce gate sensitivity — verify by seeded regressions
```

Technical levers compound: cache candidate outputs keyed by input+version so unchanged cases are not re-generated; cache judge verdicts similarly; batch API pricing where latency allows; truncate judge context to relevant excerpts; use smaller judge models validated by calibration for routine scoring, reserving frontier judges for audits. Sampling production traffic for judge scoring at 1–5%, stratified, usually suffices for drift detection.

The meta-principle: spend follows risk and decision value. Launch gates for high-stakes features justify deep, human-backed evaluation; a copy tweak does not. Review eval spend monthly alongside quality outcomes — suites that never catch anything get shrunk, gates that catch incidents get funded.

## Diagram

```text
+-----------------------------+
| Eval plan                   |
+-----------------------------+
               |
               v
+-----------------------------+
| Cost per run: cases x judge |
+-----------------------------+
               |
               v
+-----------------------------+
| Cheaper checks first        |
+-----------------------------+
               |
               v
+-----------------------------+
| Sample production judging   |
+-----------------------------+
               |
               v
+-----------------------------+
| Gate sensitivity kept       |
+-----------------------------+
```

## Worked example

Hypothetical: a team's eval bill reaches $9,000/month: full 2,000-case suite with frontier-model judging on every PR, plus uncached re-runs. Restructure: PR tier becomes 200 cases with deterministic checks and a calibrated small judge; full suite moves nightly with batch pricing; candidate and judge outputs cached by version; production judge sampling cut from 20% to a stratified 3%. Hypothetical result: spend falls to $1,900/month, PR gate time from 38 to 6 minutes, and a seeded-regression test confirms the PR tier still catches injected failures at the same rate. The savings fund a monthly human calibration sample that was previously "unaffordable."

## Comparisons & trade-offs

| Lever | Saving | Risk if overdone |
|---|---|---|
| Suite tiering (PR/nightly/human) | Large | PR tier misses deep regressions until nightly |
| Cheaper calibrated judge | Large | Judge bias/quality drop; recalibrate |
| Caching by version | Medium–large | Stale results if keys omit a version field |
| Deterministic checks first | Medium | Only covers checkable criteria |
| Stratified sampling of production | Large | Rare-segment blindness if unstratified |
| Case pruning (non-discriminating) | Medium | Losing sanity/gate coverage |
| Batch API pricing | Medium | Latency; unusable for PR gates |

## Failure modes & traps

- Cutting evals to save money, then paying in incidents: eval spend is small beside one bad launch. Compare against failure cost, not zero.
- Frontier judge for everything: paying premium prices for routine scoring a calibrated small judge handles.
- Uncached re-runs: regenerating identical outputs on every commit because cache keys ignore or over-include version fields.
- Sampling that blinds segments: uniform 1% production judging missing rare-language failures. Stratify.
- Cost cuts that silently reduce sensitivity: smaller suites missing regressions. Verify with seeded-failure tests after any cut.
- Engineer waiting time ignored: a 40-minute gate costs salaries and gets bypassed; runtime is a cost line.

## Interview follow-ups

**Q1. How do you keep eval costs under control?** Tier suites by decision, deterministic checks before judges, calibrated cheaper judges, caching by version, stratified sampling, and monthly spend-versus-value review.

**Q2. How do you know a cheaper eval is still trustworthy?** Calibration against human labels for judge swaps, seeded-regression tests for suite cuts, and correlation of scores with the previous setup.

**Q3. What eval spend is justified?** Proportional to risk and decision value: deep human-backed gates for high-stakes launches, light smoke checks for routine changes — always beside the cost of failures prevented.

**Q4. Where does eval money usually leak?** Full suites on every commit, frontier judges for routine scoring, uncached reruns, unstratified production judging, and engineer waiting time.

**Q5. How do you report eval cost?** Cost per run, per suite, and per decision, with runtime, tracked monthly against incidents caught and launches gated.


## Deep dive — derivations, edge cases and decision rules

Eval spend buys statistical resolution, and resolution has a known price curve. To detect a quality difference $\delta$ between two candidates on binary-scored cases, the required sample per candidate scales as $n \propto \sigma^2/\delta^2$: halving the smallest detectable regression quadruples the cases, and therefore roughly quadruples candidate-plus-judge inference. This inverse-square law is the central fact of eval budgeting — most runaway bills come from demanding resolution the decision does not need, such as certifying a 0.3-point difference for a copy change. Paired evaluation on identical cases cuts the constant, not the exponent: scoring both candidates on the same cases removes case-difficulty variance, leaving only disagreement variance, which for similar candidates can be several times smaller. Sequential testing attacks the other side, stopping early when the verdict is already clear at a pre-set error rate, so easy decisions cost a fraction of the full suite.

The full cost identity should be written per decision, not per run: cost per launch decision equals runs per decision times cases times per-case candidate and judge token costs, plus human labels amortised over the decisions they inform, plus engineer waiting time valued at loaded salary. Waiting time is frequently the largest term for PR gates and the reason a nominally cheap 40-minute gate is expensive — it also gets bypassed, destroying the very sensitivity it was bought for. Caching changes the identity only when the cache key captures everything that determines the output: input, prompt version, model version, decoding parameters, and retrieved context version; omit one and the saving is purchased with silently stale verdicts.

$$n \;\propto\; \frac{\sigma^2}{\delta^2}, \qquad C_{\text{decision}} = R \cdot n \cdot (c_{\text{cand}} + c_{\text{judge}}) + C_{\text{human}} + C_{\text{wait}}$$

Hypothetical sensitivity analysis: a suite of 2,000 cases, candidate cost \$0.004 per case and frontier-judge cost \$0.03 per case, run 60 times a month across PRs and reruns. Per run that is $2000 \times 0.034 = \$68$, or about \$4,080 monthly, with the judge contributing 88% of it. Swapping in a calibrated judge at \$0.004 per case cuts the run to \$16 (a 76% saving) at some agreement cost; pruning 40% of cases that every candidate passes for a quarter cuts resolution negligibly if they are kept in the nightly tier; caching with a 50% hit rate on unchanged prompt versions halves candidate cost but barely moves the total because the judge dominates. The sensitivity ordering is the point: judge choice first, case count second, candidate caching third — teams that optimise in the reverse order save little. Production sampling shows the same arithmetic: judging a stratified 3% of 100,000 daily conversations gives 3,000 scores, a standard error near 0.6 points on a 90% pass rate, ample for drift detection; judging 20% improves that to about 0.23 points at nearly seven times the cost, resolution no dashboard decision uses.

Edge cases: a cheaper judge whose errors correlate with the candidate's errors (same model family, same blind spots) inflates scores precisely where the candidate is weakest, so judge swaps need agreement checks sliced by failure type, not just overall kappa. Batch pricing trades latency for discount and is unusable for PR gates but ideal nightly; mixing the two tiers' scores in one trend line without noting the judge or pricing path invites phantom movements. Human labels are the scarcest input and decay: labels bought for last quarter's rubric do not calibrate this quarter's. Finally, cost cuts verified only by "scores look similar" can hide sensitivity loss; the verification is a seeded-regression test — inject known-bad variants and confirm the cheaper setup still catches them at the old rate.

Decision rules: set the detectable difference $\delta$ from the decision (launch, PR merge, drift alarm) before sizing the suite; spend first where variance per dollar falls fastest, usually pairing and judge calibration; require any cost cut to pass a seeded-regression check and a kappa check against the previous judge; report cost per decision and gate runtime alongside quality monthly; and treat a suite that has caught nothing in a quarter as a candidate for shrinking, while a gate that caught a launch-blocking regression has earned its budget for the next quarter.

### Sources

- Anthropic, "Batch processing" documentation — https://platform.claude.com/docs/en/build-with-claude/batch-processing
- OpenAI, "Batch API" guide — https://platform.openai.com/docs/guides/batch

## Cheat sheet

- Account fully: candidate + judge + human + infra + waiting time.
- Tier: PR smoke / nightly deep / human calibration and release.
- Deterministic checks first; calibrated small judge for routine scoring.
- Cache by input+version; batch pricing where latency allows.
- Stratified sampling for production judging; protect rare segments.
- Verify cost cuts with seeded regressions; sensitivity is the product.
