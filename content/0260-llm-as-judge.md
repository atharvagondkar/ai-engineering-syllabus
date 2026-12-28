---
title: LLM-as-judge
group: Latest — Dec 2026 update
order: 260
---
# LLM-as-judge

> L5. Evals, observability & LLMOps (2026)

## Definition

LLM-as-judge uses a language model to score outputs against a rubric — pointwise (score this answer), pairwise (which answer is better), or reference-based (compare against a golden answer). It scales evaluation beyond human labelling capacity for qualities deterministic checks cannot capture: faithfulness, helpfulness, tone, completeness. Its validity rests entirely on calibration against human judgement and awareness of its biases: position, verbosity, self-preference, and style-over-substance.

## Intuition

A judge model is an instrument, like a thermometer that reads 3 degrees high in sunlight. Used naively, it produces confident numbers that steer decisions wrong — favouring longer answers, its own model's outputs, whichever option appears first. Calibrated against human labels, with bias countermeasures and agreement tracked over time, it becomes a cheap, fast proxy that lets you eval thousands of cases per change instead of dozens.

## How it works / Formal theory

Design choices: rubric decomposition (score criteria separately, binary/anchored scales), judge model selection (stronger than the system under test where feasible; different family to reduce self-preference), prompt structure (criteria, examples of each score level, required rationale before verdict — chain-of-thought judging improves consistency), and aggregation (single judge, ensemble of judges, majority vote). Pairwise comparison is more reliable than absolute scoring for quality ranking; swap positions and average to cancel position bias.

```
calibration: human-label N=200-500 cases -> judge scores same cases
agreement: Cohen's kappa / correlation per criterion; target kappa >= 0.6
bias checks: position swap delta, length correlation, self-family win rate
ongoing: human spot-check sample each release; re-calibrate on judge/model change
```

Known biases with countermeasures: position bias (first/last option favoured — swap and average, count only consistent wins), verbosity bias (longer = better — rubric explicitly penalises padding, check score-vs-length correlation), self-preference (judge favours its own family's outputs — cross-family judges, blind provenance), authority/format bias (confident tone, markdown polish — criteria anchored on correctness evidence), and contamination (judge memorised benchmark answers — private eval sets). Judge ensembles and criterion decomposition reduce variance; deterministic checks should still own anything checkable (format, exact values, citation existence) — judges assess judgement, code assesses facts.

Cost/latency: judging doubles inference per eval case; use smaller calibrated judges for routine runs, frontier judges for release gates, and cache judgements for unchanged outputs.

## Diagram

```text
  LLM-as-judge:
  [output + rubric + reference?] --> [judge model] --> score+reason
  calibrate: judge vs human labels on a sample; check bias
  (verbosity, position, self-preference); use pairwise for ranking,
  pointwise with anchored rubric for thresholds; re-calibrate on
  judge model change -- scores are not comparable across judges
```

## Worked example

Hypothetical: support-answer quality eval, 2,000 cases per release — human labelling all is impossible. Team labels 300 cases with two annotators (kappa 0.76), builds a judge with decomposed rubric (correctness, groundedness, completeness, tone; binary each with examples). First judge: kappa vs humans 0.48, strong verbosity correlation (r=0.61 with length). Fixes: rubric adds "padding or repetition = completeness fail", rationale-before-verdict, stronger judge model, pairwise mode for A/B decisions with position swapping. Kappa rises to 0.71, length correlation falls to 0.18. Release process: judge scores full set, humans audit a 5% sample plus all cases where judge score changed vs previous release. A prompt change that judge scores +4 points but human audit shows verbosity creep is caught before shipping.

## Comparisons & trade-offs

| Judging mode | Reliability | Cost | Fits |
|---|---|---|---|
| Pointwise rubric scoring | Moderate, scale drift | 1 call/case | Tracking absolute quality |
| Pairwise comparison | Higher for ranking | 1–2 calls/pair (swap) | A/B decisions, model selection |
| Reference-based | Good where golden exists | 1 call/case | Summarisation, extraction |
| Judge ensemble | Variance reduction | k× calls | Release gates, high stakes |
| Human labelling | Ground truth (with kappa) | Slow, expensive | Calibration, audits, gold sets |
| Deterministic checks | Perfect for checkable facts | Near zero | Format, values, citations exist |

## Failure modes & traps

- Uncalibrated judge scores treated as ground truth in release decisions.
- Same-family judge evaluating its own model's outputs; self-preference inflates scores.
- Pairwise without position swapping; first-option bias decides close calls.
- Vague rubric ("rate quality 1–10") producing drifting, unanchored scores.
- Judge prompt leaking which output is the new system; blind provenance always.
- Optimising the product against judge quirks (verbosity, formatting) instead of user outcomes — Goodhart in action. Human audits are the antidote.

## Interview follow-ups

**Q1. How do you validate an LLM judge?** Human-label a calibration set, measure kappa/correlation per criterion, test bias probes (position swap, length, self-family), and re-calibrate on any judge or rubric change.

**Q2. Pointwise or pairwise?** Pairwise for ranking/A-B (more reliable, swap positions); pointwise rubric for absolute tracking across releases. Both need calibration.

**Q3. Main judge biases and countermeasures?** Position (swap), verbosity (rubric penalties, correlation checks), self-preference (cross-family judge, blinding), style-over-substance (evidence-anchored criteria).

**Q4. When should you not use a judge?** Anything deterministically checkable — exact values, format, schema, citation existence. Code checks facts; judges assess judgement.

**Q5. How do you prevent Goodharting the judge?** Human audit samples, outcome metrics from production, rotating/adversarial eval cases, and treating judge score as a proxy with known error bars.

**Q6. Judge scores rose but user satisfaction fell. Diagnosis?** Suspect the proxy, not the users: check length and formatting drift in outputs, re-audit a human-labelled sample against current judge scores, and inspect whether recent prompt changes optimised surface features the rubric rewards. Recalibrate or tighten criteria toward correctness evidence before trusting the trend again.

## Deep dive — derivations, edge cases and decision rules

### A judge is a biased measurement instrument

Pairwise judging can be modelled with a latent quality difference. If answer A exceeds answer B by $\Delta$ on the rubric's hidden scale, a Bradley–Terry style model gives the probability that the judge prefers A as a logistic function of that gap. Position, length, formatting, and family resemblance enter as additive nuisance terms. The observed preference therefore reflects quality plus bias, and experimental design exists to separate those components.

$$
P(A \succ B)=\sigma\left(\Delta + b_{\mathrm{position}} + b_{\mathrm{length}}\Delta L + b_{\mathrm{style}}\right), \qquad \sigma(z)=\frac{1}{1+e^{-z}}
$$

Swapping positions flips the sign of $b_{\mathrm{position}}$ while leaving $\Delta$ unchanged, so averaging swapped judgements cancels first-order position bias. It does not cancel length bias, because the longer answer remains longer in both orders. Pointwise scores have a different pathology: the judge's internal scale can drift with prompt wording, examples, or model version, making a 4 today incomparable with a 4 last quarter. Rationale-before-verdict can improve consistency by forcing evidence extraction first, yet it can also rationalise an early impression and then defend it. Ensembles reduce idiosyncratic variance only when judges make partly independent errors; three prompts sent to the same model may share the same blind spots and merely produce confident repetition.

### A second, quantified scenario

Suppose a pairwise judge compares a new summariser against the incumbent on 1,200 document pairs and prefers the new system 660 times, a $55\%$ win rate. The binomial standard error near one half is $\sqrt{0.55 \times 0.45/1200}\approx0.0144$, so an approximate 95% interval runs from $52.2\%$ to $57.8\%$, excluding a coin flip. Position swapping, however, reverses the verdict on $18\%$ of pairs, signalling many near-ties or a strong order effect. Sensitivity to sample size is immediate: with only 300 pairs and the same $55\%$ rate, the standard error doubles to about $2.9$ points and the interval reaches roughly $49.3\%$ to $60.7\%$, which cannot support a launch claim. Length provides another check. If winning answers average 210 words against 165 for losers, and human auditors rate the systems equal on correctness, the judge may be purchasing verbosity. A length-matched subset or a rubric penalty for unsupported elaboration should shrink the apparent advantage if bias explains it.

### Where judge scores mislead

Judges struggle with subtle numerical errors, negation, and whether a citation actually entails a claim, especially when the answer sounds authoritative. Reference-based judging can penalise a correct answer that uses a different valid method or includes extra relevant detail absent from the reference. Safety rubrics face refusal asymmetry: a judge may reward cautious non-answers on benign prompts unless over-refusal is scored explicitly. Multilingual quality can be judged through English-centric style preferences. Self-preference is not only about identical model names; distilled students and models trained on similar preference data may share phrasing the judge finds congenial. Calibration sets also age. A judge validated on short support replies may behave differently on long research reports, tool traces, or code diffs, even with the same rubric text.

### Rules for trusting or rejecting judge output

- If judge–human $\kappa$ is below $0.60$ for a criterion, then use that criterion for triage only and keep release decisions on human or deterministic evidence.
- If position swapping flips more than $15\%$ of pairwise verdicts, then treat close comparisons as ties and increase sample size or improve rubric anchors.
- If score correlates with answer length at $|r|>0.30$ after controlling for human-rated quality, then add padding penalties and revalidate before comparing systems.
- If the judge and candidate share a model family, then require a cross-family judge or blinded human audit for any claimed improvement under five points.
- If deterministic checks can verify a property exactly, then remove that property from judge scoring so style cannot compensate for factual failure.

### Sources

- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685)
- [G-Eval: NLG Evaluation Using GPT-4 with Better Human Alignment](https://arxiv.org/abs/2303.16634)

## Cheat sheet

- Calibrate against human labels: kappa ≥0.6 per criterion before trusting scores.
- Decomposed binary/anchored rubric, rationale before verdict, blind provenance.
- Pairwise + position swap for A/B; cross-family judge vs self-preference.
- Track bias probes: length correlation, swap delta, self-family win rate.
- Deterministic checks own facts; judges own judgement; humans audit samples.
