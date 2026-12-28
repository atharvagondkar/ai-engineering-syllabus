---
title: Golden datasets: inter-rater agreement
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 88
---
# Golden datasets: inter-rater agreement

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Inter-rater agreement measures how consistently independent labellers assign the same labels to the same cases. It is the quality control on your ground truth: if trained raters cannot agree on whether an answer is correct, the rubric is ambiguous, the task is inherently subjective, or the labels cannot support the decisions being made from them. Agreement is typically reported as raw percent agreement plus a chance-corrected statistic such as Cohen's kappa (two raters) or Fleiss' kappa / Krippendorff's alpha (multiple raters, missing data).

## Intuition

An eval score is only as meaningful as its labels. If two careful reviewers disagree on 30% of cases, then a model "improving" from 82% to 85% may be chasing label noise. Agreement measurement tells you where the rubric is vague — usually the disagreements cluster on specific boundaries, like "partially correct" versus "correct" — and fixing those definitions improves every downstream number, including LLM-judge calibration, which inherits whatever the human labels encode.

## How it works / Formal theory

Double-label a sample (commonly 10–20% of cases, minimum a few hundred for stable estimates) with raters working independently, blind to each other and ideally to model identity. Compute agreement overall and per category; adjudicate disagreements with a senior reviewer to produce final labels and, more importantly, rubric clarifications.

```text
Cohen's kappa:  κ = (p_o - p_e) / (1 - p_e)
  p_o = observed agreement; p_e = agreement expected by chance from label frequencies
rule of thumb: κ < 0.4 weak | 0.4–0.6 moderate | 0.6–0.8 substantial | > 0.8 strong
raw agreement alone misleads when one label dominates (95% "pass" -> 95% agreement by guessing)
```

Interpretation needs care. Kappa suffers the prevalence paradox: when a category is rare, kappa can look low despite high raw agreement, so report both plus per-category confusion. For ordinal rubrics (1–5 scales), weighted kappa or Krippendorff's alpha credits near-misses. Disagreement analysis matters more than the headline statistic: build a confusion matrix between raters, read the disputed cases, and classify causes — ambiguous rubric, missing context, rater error, genuinely subjective call. Each cause has a different fix: rewrite anchors, supply context, retrain, or accept subjectivity and use majority/adjudicated labels with wider uncertainty.

Agreement also sets a ceiling: a model or judge cannot meaningfully exceed human agreement with the gold labels. If humans agree at κ = 0.65, demanding judge–human κ of 0.9 is incoherent.

## Diagram

```text
+--------------------------+
| Same cases               |
+--------------------------+
              |
              v
+--------------------------+
| Two+ annotators label    |
+--------------------------+
              |
              v
+--------------------------+
| Agreement + Cohen kappa  |
+--------------------------+
              |
              v
+--------------------------+
| Adjudicate disagreements |
+--------------------------+
              |
              v
+--------------------------+
| Fix rubric, relabel      |
+--------------------------+
```

## Worked example

Hypothetical: two raters label 300 support answers pass/fail. They agree on 255 (85% raw). Label frequencies imply chance agreement p_e ≈ 0.68, so κ = (0.85 − 0.68) / (1 − 0.68) ≈ 0.53 — only moderate, despite the comforting 85%. Confusion analysis shows most disputes involve answers that are correct but incomplete: one rater passes them, the other fails. The rubric is revised to split completeness into its own dimension with anchored examples, raters recalibrate on 30 gold cases, and a fresh double-labelled sample reaches 92% raw, κ ≈ 0.74 in this hypothetical. Model scores before and after are not comparable — the instrument changed — so the team re-baselines rather than celebrating a phantom improvement.

## Comparisons & trade-offs

| Statistic | Handles | Strength | Caveat |
|---|---|---|---|
| Percent agreement | Any | Intuitive | Inflated by dominant labels |
| Cohen's kappa | 2 raters, nominal | Chance-corrected | Prevalence paradox |
| Fleiss' kappa | Many raters, nominal | Scales to panels | Assumes fixed raters per case |
| Krippendorff's alpha | Ordinal, missing data | Most general | Harder to explain |
| Weighted kappa | Ordinal scales | Credits near-misses | Weight choice is judgement |

## Failure modes & traps

- Reporting raw agreement only: 95% agreement that chance alone predicts. Always pair with a chance-corrected statistic.
- Raters who are not independent: labelling together, seeing each other's scores, or knowing which model produced the output. Blind and separate.
- Treating disagreement as rater failure by default: often the rubric is ambiguous; punishing raters hides the real defect.
- Adjudicating without updating the rubric: the same boundary dispute recurs forever, one expensive case at a time.
- Measuring agreement once: rater drift over months quietly changes label meaning. Re-measure on a rolling sample with seeded gold cases.
- Demanding superhuman judge agreement: calibrating an LLM judge beyond human–human agreement fits noise.

## Interview follow-ups

**Q1. Why measure inter-rater agreement?** It validates ground truth; low agreement means rubric ambiguity or subjectivity that caps every metric built on the labels.

**Q2. Raw agreement is 90% — good enough?** Not without chance correction and label prevalence; if 90% of cases are passes, guessing achieves it. Report kappa and per-category confusion.

**Q3. Kappa is 0.5. What do you do?** Read disputed cases, classify causes, fix rubric anchors and examples, recalibrate raters on gold cases, then re-measure on a fresh sample.

**Q4. How does agreement affect LLM-judge calibration?** Human–human agreement is the ceiling; judge–human agreement near that ceiling is success, beyond it is noise-fitting.

**Q5. How much double-labelling do you need?** Enough for stable estimates per important category — commonly 10–20% overlap with a few hundred cases minimum, refreshed continuously for drift.

## Deep dive — derivations, edge cases and decision rules

### Kappa, alpha, and the prevalence paradox derived

Cohen's kappa corrects observed agreement $p_o$ by the agreement expected if raters labelled independently at their own marginal rates, $p_e=\sum_k a_k b_k$ over categories $k$, giving $\kappa=(p_o-p_e)/(1-p_e)$. The prevalence paradox follows directly: as one category dominates, both marginals concentrate, $p_e$ approaches $p_o$, and kappa collapses even when raters nearly always agree. Krippendorff's alpha generalises the same logic to any number of raters, missing data, and ordinal or interval scales by comparing observed disagreement $D_o$ with disagreement expected from the pooled distribution $D_e$: $\alpha=1-D_o/D_e$, where the distance function encodes the scale — nominal counts any mismatch equally, ordinal penalises a 1-versus-5 split more than 4-versus-5. Weighted kappa does similar work for two raters on ordered scales. None of these coefficients measures correctness: two raters can agree perfectly on a shared misunderstanding, so agreement certifies the rubric's reproducibility, while accuracy against adjudicated gold cases must be checked separately.

Uncertainty is routinely under-reported. Kappa's sampling error at a few hundred double-labelled cases is large enough that the difference between 0.62 and 0.71 may be noise; bootstrap intervals over cases, clustered where cases share templates, should accompany any threshold decision.

$$
\kappa=\frac{p_o-p_e}{1-p_e},\qquad p_e=\sum_k a_k b_k,\qquad \alpha=1-\frac{D_o}{D_e}
$$

### Second worked example (hypothetical sensitivity analysis)

Hypothetical: raters label 400 answers for a rare safety violation present in about 3% of cases. They agree on 392 (98% raw): both flag 8, both clear 384, and each flags 4 the other clears. Marginals give $p_e\approx0.03\cdot0.03+0.97\cdot0.97\approx0.9418$, so $\kappa\approx(0.98-0.9418)/(1-0.9418)\approx0.66$. Now hold raw agreement at 98% but make the category balanced, with marginals near 50/50: $p_e\approx0.5$ and $\kappa\approx0.96$. Same raters, same raw agreement, wildly different kappa — the statistic is reporting prevalence as much as consistency. Sensitivity to a handful of cases is severe in the rare regime: converting two disagreements into agreements lifts $p_o$ to 0.99 and kappa to about 0.83, so a launch gate written as "kappa above 0.8" can flip on two borderline calls. The remedy is to report raw agreement, per-category agreement (here, positive agreement is $16/(16+8)\approx67\%$, the operationally important number), prevalence, and an interval — and to oversample the rare category in the reliability study so its agreement is estimable at all.

### Edge cases and failure analysis

Adjudication can manufacture agreement: if the senior reviewer resolves disputes and those resolved labels are then used to compute agreement, the statistic measures the adjudicator, not the raters; compute agreement on independent pre-adjudication labels. Rater drift over a long labelling campaign means early and late labels encode different rubrics; insert seeded gold cases throughout and track per-rater accuracy over time. Agreement computed on easy representative cases does not transfer to edge strata, where disagreement concentrates; stratify the double-labelled sample and report agreement where decisions are hardest. LLM judges complicate the picture: judge–human kappa is capped by human–human kappa, and a judge tuned to match one rater's idiosyncrasies can exceed the human ceiling spuriously. For ordinal rubrics, collapsing a 1–5 scale to pass/fail before computing agreement hides systematic one-point biases that matter for trend detection; keep the scale in the statistic via weighted kappa or ordinal alpha.

### Decision rules and thresholds

Double-label a stratified sample sized for the interval width the decision needs — a few hundred cases minimum, more when categories are rare — with raters blind to each other, to model identity, and to feedback signals. Report raw agreement, kappa or alpha with bootstrap intervals, prevalence, and per-category agreement together; never gate on kappa alone in skewed data. Treat $\kappa$ below about 0.6 on a decision-critical category as a rubric defect to fix before trusting model scores, and investigate confusion-matrix structure rather than exhorting raters to agree more. Recalibrate with anchored examples after any rubric change and re-baseline, since scores across rubric versions are not comparable. Set judge-acceptance thresholds relative to measured human agreement, not absolute ideals.

### Sources

- Cohen, [A coefficient of agreement for nominal scales](https://doi.org/10.1177/001316446002000104) — the original kappa formulation.
- Hayes and Krippendorff, [Answering the call for a standard reliability measure for coding data](https://www.asc.upenn.edu/sites/default/files/2021-03/Answering%20the%20Call%20for%20a%20Standard%20Reliability%20Measure%20for%20Coding%20Data.pdf) — alpha across raters, scales and missing data.

## Cheat sheet

- κ = (p_o − p_e)/(1 − p_e); report with raw agreement and confusion matrix.
- κ guide: <0.4 weak, 0.4–0.6 moderate, 0.6–0.8 substantial, >0.8 strong.
- Blind, independent raters; adjudicate disputes into rubric fixes.
- Disagreements cluster on boundaries — read them, do not just average them.
- Human agreement caps meaningful model/judge scores.
- Re-measure continuously; raters drift.
