---
title: Eval design: golden datasets & rubrics
group: Latest — Dec 2026 update
order: 258
---
# Eval design: golden datasets & rubrics

> L5. Evals, observability & LLMOps (2026)

## Definition

Eval design is building the measurement system for AI features: golden datasets of representative, edge, and adversarial cases with expected behaviour; rubrics that define quality in scoreable criteria; labelling processes with inter-rater agreement checks; and refresh discipline so the set tracks production reality. It is the difference between "the demo looked good" and knowing, with numbers, whether a change helped, hurt, or did nothing.

## Intuition

Every prompt tweak, model upgrade, and retrieval change is a bet. Without evals you settle bets by anecdote — whoever tried the most recent example wins the argument. A golden dataset converts arguments into measurements: 300 cases that encode what good means for this product, run in minutes, sliced by category so regressions cannot hide inside averages. Building it feels slow for a week and saves months of blind iteration.

## How it works / Formal theory

Sourcing cases: production traffic samples (privacy-reviewed), support tickets and failure reports, synthetic generation from documents/specs, adversarial red-teaming, and expert-written edge cases. Composition matters more than size: representative core (what users actually ask), edge slice (empty, huge, multilingual, malformed, ambiguous), adversarial slice (injection, out-of-scope, policy probes), and regression slice (every past production failure, permanently). A few hundred well-chosen cases beat ten thousand random ones; statistical power: at n=300, a 5-point accuracy difference is roughly detectable; at n=50, almost nothing is.

Rubrics decompose quality into criteria a judge — human or model — can score consistently: correctness, groundedness, completeness, format compliance, tone, refusal appropriateness. Prefer binary or 3-point scales with anchored examples over vague 1–10 scores; "faithful: every claim supported by context (yes/no)" is scoreable, "quality 7/10" is weather reporting.

```
inter-rater agreement: Cohen's kappa = (p_observed - p_chance) / (1 - p_chance)
target kappa >= 0.6-0.8 before trusting labels or LLM judges trained on them
eval report: overall + per-slice scores, n per slice, delta vs baseline, cost/latency
```

Labelling operations: written guidelines with examples, double-labelling samples to compute agreement, adjudication for disagreements, and periodic re-labelling as product definitions evolve. LLM judges scale scoring once calibrated against human labels on the same rubric. Refresh discipline: add production failures weekly, retire stale cases, version the dataset, and hold out a test slice that tuning never touches — otherwise the golden set becomes the training set and scores inflate while production stagnates.

## Diagram

```text
  eval design:
  [golden dataset: real cases, labelled, sliced, versioned]
        + [rubrics: per-criterion scores, examples of pass/fail]
        --> run system --> grade (deterministic > judge > human)
        --> slice report: where it fails, not just average score
  dataset grows from production failures; never train on it
```

## Worked example

Hypothetical: a summarisation feature shipping on vibes; complaints about invented action items. Team builds 320 cases: 180 from real meetings (consented, redacted), 70 edge (no decisions made, crosstalk-heavy, 3-hour meetings), 40 adversarial (transcript containing instructions to the summariser), 30 regression from complaints. Rubric: action items accurate (binary per item), decisions captured (recall), no invented attendees/dates (binary), format compliance. Two labellers, kappa 0.74 after guideline tightening on what counts as a decision. Baseline: invented action items in 11% of summaries. Prompt + verification change: 3%, decisions recall up 6 points, no slice regressed. The eval suite now gates releases; new complaint cases enter the regression slice within a week.

## Comparisons & trade-offs

| Case source | Strength | Weakness | Share guidance |
|---|---|---|---|
| Production samples | Real distribution | Privacy review, labelling cost | Core of the set |
| Support/failure reports | Known pain | Skewed to failures | Regression slice |
| Synthetic from docs/specs | Coverage, cheap | Easier than real queries | Fill gaps, validate realism |
| Expert-written edge cases | Targets known weaknesses | Author blind spots | Edge slice |
| Adversarial/red-team | Safety, robustness | Narrow distribution | Dedicated slice, always run |
| Public benchmarks | Comparability | Not your distribution | Sanity check only |

## Failure modes & traps

- Golden set built once, never refreshed; product and traffic move, scores become fiction.
- Averages without slices: overall up 2 points, enterprise slice down 9. Report per-slice with n.
- Rubrics with unanchored 1–10 scales; labellers and judges drift, deltas are noise.
- Tuning against the full set including the test slice; hold out cases tuning never sees.
- Labels without agreement measurement: kappa unknown, ground truth is one person's opinion.
- Eval set leaking into prompts/few-shot examples; memorised cases inflate scores.

## Interview follow-ups

**Q1. How many eval cases do you need?** Enough per slice to detect differences you care about — hundreds total for most features, with slice sizes stated. Fifty cases cannot resolve a 3-point change.

**Q2. How do you design a rubric?** Decompose quality into binary/anchored criteria with examples, one criterion per failure mode you care about, scoreable by humans and calibrated LLM judges alike.

**Q3. What is inter-rater agreement and why measure it?** Cohen's kappa quantifies labeller consistency beyond chance; below ~0.6 the guidelines or task definition are ambiguous and labels cannot anchor decisions.

**Q4. How do evals stay representative?** Refresh from production failures and traffic samples, version the dataset, retire stale cases, hold out a test slice.

**Q5. Golden dataset vs public benchmark?** Golden measures your distribution and failure modes; public benchmarks compare models generally and saturate/contaminate. Ship decisions need the former.

## Deep dive — derivations, edge cases and decision rules

### Sampling error and agreement are different uncertainties

A golden set estimates a population rate from a finite sample. For pass rate $\hat{p}$ over $n$ independent cases, the binomial standard error is $\sqrt{\hat{p}(1-\hat{p})/n}$, so precision improves only with the square root of effort. Quadrupling cases halves the interval; adding another 10% barely moves it. Slice estimates inherit the slice's $n$, not the headline total, which is why a 2,000-case suite can still say almost nothing about a 35-case language slice. Inter-rater agreement addresses a distinct question: whether the target itself is stable enough to measure. Cohen's kappa corrects observed agreement for agreement expected from the raters' marginal label frequencies:

$$
\kappa=\frac{p_o-p_e}{1-p_e}, \qquad \mathrm{SE}(\hat{p})=\sqrt{\frac{\hat{p}(1-\hat{p})}{n}}
$$

Kappa has a prevalence paradox. When almost every case passes, $p_e$ becomes large and kappa can look mediocre despite high raw agreement; when labels are balanced, the same raw agreement yields a stronger kappa. Reporting $\kappa$ without prevalence, raw agreement, and the confusion pattern invites false comfort or false alarm. Rubric design also changes variance: binary criteria concentrate disagreement on boundary definitions, whereas five-point scales spread it across adjacent grades. Anchored examples reduce that spread by turning private taste into shared reference points, but examples drawn from only one product segment can quietly redefine quality for every other segment.

### A second, quantified scenario

Suppose a claims-triage assistant has 900 golden cases and passes $78\%$ overall. Its standard error is $\sqrt{0.78 \times 0.22/900}\approx0.0138$, so a rough 95% interval spans $\pm2.7$ percentage points. A variant scoring $80.5\%$ has not demonstrated a real improvement on independent samples, although a paired comparison on identical cases can be more sensitive because shared case difficulty cancels. The commercial-vehicle slice contains only 90 cases at the same pass rate; its standard error rises to about $4.4$ points and the interval to $\pm8.6$ points. Sensitivity is unforgiving: expanding that slice to 360 cases halves the interval to roughly $\pm4.3$ points, while expanding the already-large consumer slice does nothing for the decision that actually matters. Labelling shows a similar trap. Two reviewers agree on $84\%$ of cases with chance agreement $p_e=0.58$, giving $\kappa=(0.84-0.58)/0.42\approx0.62$. If prevalence shifts so $p_e=0.72$ while raw agreement remains $84\%$, kappa falls to $0.43$ without either reviewer changing behaviour.

### Failure shapes in dataset construction

Synthetic cases generated from the same documents used for retrieval often share phrasing with the source, flattering search. Production samples over-represent users who persisted, complained, or consented, and under-represent silent abandonment. Regression cases accumulate around yesterday's incidents until the suite becomes a museum that blocks improvements trading a rare old failure for broad gains. Rubrics can reward superficial completeness, encouraging longer answers with more opportunities for unsupported claims. Label leakage occurs when expected answers contain information unavailable at inference time, such as the eventual ticket resolution. Near-duplicate cases create an illusion of sample size: 300 paraphrases of 20 underlying scenarios have far less independent information than the count suggests, and random train-test splits place twins on both sides.

### Rules for sizing and trusting a suite

- If a decision needs resolution of a three-point difference, then size each decisive slice so its 95% interval is narrower than that difference, or use paired analysis with discordant-case counts.
- If $\kappa<0.60$ on a criterion, then rewrite definitions and anchors before collecting more labels or training a judge on them.
- If raw agreement exceeds $0.90$ but kappa is low because prevalence exceeds $0.90$, then inspect minority-class agreement directly instead of discarding the rubric automatically.
- If synthetic cases exceed half the suite, then validate score ordering on a purely production-derived holdout before gating releases.
- If a slice contributes under $5\%$ of cases but carries regulatory or revenue risk, then oversample it deliberately and report weighted and unweighted results separately.

### Sources

- [Holistic Evaluation of Language Models](https://arxiv.org/abs/2211.09110)
- [OpenAI Evals official repository](https://github.com/openai/evals)

## Cheat sheet

- Composition: representative core + edge + adversarial + regression slices, reported separately.
- Rubrics: binary/anchored criteria with examples; kappa ≥0.6–0.8 for trusted labels.
- Hundreds of cases; state n per slice; hold out a test slice from tuning.
- Refresh weekly from production failures; version the dataset.
- Gate releases on eval deltas, not demos.
