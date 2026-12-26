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

## Cheat sheet

- Composition: representative core + edge + adversarial + regression slices, reported separately.
- Rubrics: binary/anchored criteria with examples; kappa ≥0.6–0.8 for trusted labels.
- Hundreds of cases; state n per slice; hold out a test slice from tuning.
- Refresh weekly from production failures; version the dataset.
- Gate releases on eval deltas, not demos.
