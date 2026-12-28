---
title: LLM-as-judge (design, calibration against human labels, biases: position, verbosity, self-preference)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 91
---
# LLM-as-judge (design, calibration against human labels, biases: position, verbosity, self-preference)

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

LLM-as-judge uses a language model to score other model outputs against a rubric or in pairwise comparison, replacing or augmenting human raters where scale and speed matter. A judge is a measurement instrument, not an oracle: it has systematic biases — position bias (favouring the first or second answer), verbosity bias (favouring longer answers), and self-preference (favouring outputs from its own model family) — and it is valid only after calibration against human labels on your task.

## Intuition

Hiring a fast, tireless examiner who has read everything but has quirks: they reward confident length, remember the first essay fondly, and think their own writing style is correct. You would not let that examiner grade unobserved; you would check their marks against trusted graders, design the mark scheme to constrain quirks, and audit samples forever. That is exactly the relationship to build with an LLM judge.

## How it works / Formal theory

Judge design starts with the rubric: decompose quality into specific criteria, define each with anchored examples, ask for criterion-by-criterion verdicts with brief justification before the final score, and force structured output (JSON with per-criterion fields) for reliable parsing. Provide reference material where truth is checkable — source documents for faithfulness, gold answers for correctness — since judges with references outperform judges grading from memory. Use a judge model at least as capable as the systems being graded, temperature near zero for stability, and version-pin the judge; changing judge model or prompt changes the instrument.

Calibration is the non-negotiable step. Collect human labels on a representative sample (hundreds of cases), run the judge, and measure agreement: raw agreement, Cohen's kappa, per-category confusion, and score correlation for graded rubrics. Human–human agreement sets the ceiling; judge–human agreement approaching it is success. Inspect disagreements to fix rubric ambiguity first — many "judge errors" are underspecified criteria.

```text
calibration report: agreement %, kappa, confusion by category, bias probes
position bias probe: swap A/B order -> win rate should be unchanged; delta = bias estimate
verbosity probe: correlate judge score with length after controlling for human score
self-preference probe: judge scores own-family vs other outputs at equal human quality
```

Bias mitigations are mechanical: randomise and swap presentation order in pairwise judging (count only consistent verdicts or average both), instruct and test length neutrality, anonymise model identity, use a judge from a different family than the systems under test where feasible, and ensemble judges for high-stakes decisions. Ongoing audit: human-review a random sample of judge verdicts continuously, because judge behaviour drifts when providers update models.

## Diagram

```text
+---------------------------------+
| Outputs + rubric                |
+---------------------------------+
                 |
                 v
+---------------------------------+
| LLM judge scores                |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Calibrate vs human labels       |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Bias probes: position/verbosity |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Trusted judge or fix            |
+---------------------------------+
```

## Worked example

Hypothetical: a team judges support-answer quality with a rubric. Initial judge–human agreement is 71%, kappa 0.42. Disagreement review shows the rubric's "completeness" criterion is ambiguous and the judge rewards long answers: correlation between judge score and length is 0.58 after controlling for human score. Fixes: split completeness into must-include elements as binary checks, add anchored examples, add explicit length-neutrality instruction with a short-answer exemplar, and supply source policy text for faithfulness. Hypothetical recalibration: agreement 86%, kappa 0.68, length correlation 0.12 — near the human–human kappa of 0.72. The judge is now usable for iteration and regression gating, with 5% human audit continuing.

## Comparisons & trade-offs

| Judge design | Strength | Weakness |
|---|---|---|
| Single score, no rubric | Fast, cheap | Uninterpretable, bias-prone |
| Rubric, criterion-by-criterion | Diagnostic, calibratable | Prompt and parsing complexity |
| Pairwise judge | Sensitive A/B decisions | Position/verbosity bias; no absolute level |
| Reference-based judge | Grounded faithfulness checks | Needs gold answers/sources |
| Judge ensemble / panel | Averages out quirks | Cost, correlated biases remain |
| Human raters | Gold standard judgement | Slow, expensive, still variable |

## Failure modes & traps

- Uncalibrated judge treated as truth: precise-looking scores with unknown relationship to human judgement.
- Self-preference: judging your model with itself, inflating scores versus competitors. Cross-family judge or explicit bias probes.
- Position bias in pairwise: first answer wins systematically. Swap-order consistency checks are mandatory.
- Verbosity bias: longer, formatted, confident answers beat correct concise ones; the product drifts bloated as teams optimise the metric.
- Judge drift: provider updates the judge model; scores shift with no product change. Pin versions, re-calibrate on change, keep a frozen audit set.
- Rubric gaming: systems learn surface features the judge rewards — headings, hedging, citations that do not support claims. Audit with humans and reference checks.

## Interview follow-ups

**Q1. How do you validate an LLM judge?** Calibrate against human labels on representative cases: agreement, kappa, confusion analysis, bias probes; human–human agreement is the ceiling.

**Q2. Name three judge biases and mitigations.** Position (randomise/swap order), verbosity (length-neutral rubric, exemplars, correlation probes), self-preference (cross-family judge, anonymisation).

**Q3. Rubric or pairwise judging?** Rubric for absolute quality and diagnosis; pairwise for sensitive version comparisons; both calibrated, often combined.

**Q4. How do you write a judge prompt?** Specific criteria with anchored examples, references where truth is checkable, justification before verdict, structured output, low temperature, pinned version.

**Q5. When is a judge not enough?** High-stakes, novel, or adversarial cases; legal/medical correctness; and periodic audits — humans remain the reference instrument.

## Deep dive — derivations, edge cases and decision rules

Treat a binary judge as a noisy classifier of a latent human verdict $Y\in\{0,1\}$, not as a score generator. Its operating characteristics are sensitivity $\mathrm{TPR}=P(\hat Y=1\mid Y=1)$ and specificity $\mathrm{TNR}=P(\hat Y=0\mid Y=0)$, estimated on the calibration set. If the true pass rate is $\pi$, the rate the judge reports is a mixture of true and false positives:

$$\hat\pi = \pi\,\mathrm{TPR}+(1-\pi)(1-\mathrm{TNR}),\qquad \pi=\frac{\hat\pi+\mathrm{TNR}-1}{\mathrm{TPR}+\mathrm{TNR}-1}.$$

The second expression is the Rogan–Gladen correction. Its denominator, Youden's $J=\mathrm{TPR}+\mathrm{TNR}-1$, is the judge's discrimination: differentiating gives $d\hat\pi/d\pi=J$, so every real improvement is compressed by factor $J$ in raw judge scores, and sampling noise is amplified by $1/J$ after correction. A judge with $J=0.4$ needs roughly $(0.7/0.4)^2\approx 3.1$ times as many cases as one with $J=0.7$ to resolve the same true delta. Cohen's $\kappa=(p_o-p_e)/(1-p_e)$ complements this by removing chance agreement $p_e$ implied by the marginals, which is why 86% raw agreement can be $\kappa=0.64$ when $p_e=0.61$ yet only $\kappa=0.30$ when one class dominates and $p_e=0.80$.

**Hypothetical sensitivity analysis.** Suppose calibration on 400 human-labelled answers gives $\mathrm{TPR}=0.90$, $\mathrm{TNR}=0.80$, so $J=0.70$. At a true pass rate of 70%, the judge reports $0.70(0.90)+0.30(0.20)=0.69$ — deceptively accurate, because false negatives and false positives nearly cancel. If a prompt change truly drops quality to 60%, the judge reports $0.54+0.08=0.62$: a real 10-point fall appears as 7 points. If instead the same judge is reused on a harder slice where true pass rate is 30%, it reports $0.27+0.14=0.41$, overstating quality by 11 points. The lesson is that a judge calibrated to look unbiased at one prevalence is biased at another; report $\mathrm{TPR}$ and $\mathrm{TNR}$ per slice, and correct $\hat\pi$ before comparing slices with different base rates. For pairwise judging, run every pair in both orders: if the verdict flips on swap in 18% of pairs, at most 82% of verdicts carry signal, and counting only consistent pairs (with ties for flips) is the honest estimator.

Edge cases cluster around construct validity rather than sampling. A judge can achieve high $\kappa$ by matching humans on easy cases while failing on exactly the borderline cases that decide launches, so stratify calibration by difficulty and report agreement within the disagreement-prone band. Reference-free faithfulness judging is a category error: without sources the judge grades plausibility, and fluent hallucinations score well. Rubric criteria that correlate with surface form — headings, bullet lists, confident tone — invite Goodhart drift once teams optimise against the judge; periodically re-anchor with blind human audits and length-matched controls. Self-preference is subtler than family loyalty: a judge may favour its own tokenisation of numbers, date formats, or hedging style, so anonymising model names does not remove it. Finally, judge prompts are code: a one-line rubric edit can shift scores as much as a model upgrade, invalidating trend lines unless the frozen audit set is re-scored.

Decision rules that work in practice: do not gate releases on a judge with $J<0.5$ or $\kappa$ more than about 0.15 below human–human $\kappa$ on the same cases; require swap-consistency above 85% for pairwise use, else average both orders and widen intervals; recalibrate whenever judge model, rubric, or answer distribution changes materially, and keep at least 200–400 fresh human labels per recalibration so $\kappa$ standard error stays near 0.03–0.04; escalate to humans when judge confidence is low, criteria conflict, or the case is safety-relevant regardless of score.

### Sources

- Zheng et al., *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena* — https://arxiv.org/abs/2306.05685
- Wang et al., *Large Language Models are not Fair Evaluators* — https://arxiv.org/abs/2305.17926

## Cheat sheet

- Judge = instrument; calibration against human labels is mandatory.
- Report agreement + kappa + confusion; human–human kappa is the ceiling.
- Biases: position, verbosity, self-preference — probe each mechanically.
- Rubric with anchors, references, structured output, temperature ~0, pinned version.
- Swap order in pairwise; anonymise model identity.
- Continuous human audit sample; re-calibrate when judge changes.
