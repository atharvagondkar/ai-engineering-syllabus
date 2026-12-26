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

## Cheat sheet

- κ = (p_o − p_e)/(1 − p_e); report with raw agreement and confusion matrix.
- κ guide: <0.4 weak, 0.4–0.6 moderate, 0.6–0.8 substantial, >0.8 strong.
- Blind, independent raters; adjudicate disputes into rubric fixes.
- Disagreements cluster on boundaries — read them, do not just average them.
- Human agreement caps meaningful model/judge scores.
- Re-measure continuously; raters drift.
