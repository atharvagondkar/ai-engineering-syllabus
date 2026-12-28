---
title: Offline evals (exact match, rubric scoring, pairwise comparison)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 90
---
# Offline evals (exact match, rubric scoring, pairwise comparison)

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Offline evaluation scores system outputs on a fixed dataset before release, without live users. Three scoring families dominate: exact match (output equals a reference, possibly after normalisation), rubric scoring (output judged against criteria, by programmatic checks, humans, or LLM judges), and pairwise comparison (two outputs compared head-to-head, winner recorded). Each answers a different question — "is it exactly right," "how good is it against the standard," and "which of these is better" — and mature eval systems combine them by output type.

## Intuition

Exact match is a vending machine: binary, cheap, unforgiving. Rubric scoring is an exam with a marking scheme: graded, diagnostic, dependent on marker quality. Pairwise comparison is a taste test: humans and judges alike are more reliable choosing between two options than assigning absolute scores, which drift with mood and anchoring. Choosing the scorer is choosing what kind of truth you can afford: precision where answers are canonical, judgement where many answers are valid, preference where the decision is literally A versus B.

## How it works / Formal theory

Exact match suits classification labels, extracted fields, code that must pass tests, SQL that must return a result set, and structured outputs validated against schema or values. Normalisation (case, whitespace, numeric tolerance, set ordering) decides what counts as equal — define it deliberately, since over-normalising hides real errors and under-normalising punishes correct variants. Report accuracy with per-class precision/recall where classes are imbalanced.

Rubric scoring decomposes quality into criteria — correctness, faithfulness, completeness, format, tone — each scored binary or on an anchored scale, by deterministic checks where possible (contains required citation, valid JSON, no banned claim) and by calibrated judges or humans for semantic criteria. Aggregation weights and gate rules convert criterion scores into decisions.

Pairwise comparison presents two anonymised outputs in randomised order and records win/loss/tie. Aggregated over many cases, win rates estimate relative quality; Elo or Bradley–Terry models convert pairwise results into ratings with uncertainty. Pairwise is especially sensitive for detecting small improvements between model versions, where absolute scores saturate.

```text
exact:      score = 1[normalise(output) == normalise(reference)]
rubric:     score = sum(w_i * criterion_i)  subject to gate criteria all passing
pairwise:   P(A beats B) = 1 / (1 + 10^(-(R_A - R_B)/400))   # Elo expectation
report:     effect size + confidence interval, sliced by segment — not a bare mean
```

Statistics discipline applies to all three: identical cases across compared systems (paired design), confidence intervals via bootstrap, and pre-registered thresholds so small noise-level deltas do not trigger launches or rollbacks.

## Diagram

```text
+------------------+
| Offline scoring  |
+------------------+
          |
          v
+- [Exact match]
+- [Rubric criteria]
+- [Pairwise A vs B]
`- [Effect size + CI]
```

## Worked example

Hypothetical: evaluating a new prompt for invoice extraction plus summary. Extraction fields (invoice number, total, due date) use exact match with numeric tolerance: accuracy rises 91% → 94% on 400 cases. Summaries use a rubric (mentions vendor, total, anomalies; no invented line items): judge-scored, mean 4.1 → 4.3, but the "no invented items" gate fails in 2% of cases for both versions — the real finding. Pairwise comparison of summaries, order-randomised, gives the new prompt a 57% win rate (ties excluded), consistent with the rubric delta. Decision: ship extraction, hold summary pending a faithfulness fix. Three scorers, three different truths, one coherent decision.

## Comparisons & trade-offs

| Method | Best for | Cost | Weakness |
|---|---|---|---|
| Exact match | Canonical answers, extraction, code/tests | Near zero | Punishes valid variation; blind to quality gradations |
| Programmatic rubric checks | Format, constraints, required elements | Low | Only checks what code can verify |
| Judge/human rubric | Semantic quality, faithfulness, tone | Medium–high | Marker bias, calibration burden |
| Pairwise comparison | A/B model or prompt decisions | Medium | No absolute quality level; order/verbosity bias |
| Reference-based similarity (ROUGE/BLEU/embedding) | Rough text overlap | Low | Weak correlation with correctness; gaming-prone |

## Failure modes & traps

- Exact match on free text: correct paraphrases scored wrong, team optimises toward memorised phrasing instead of correctness.
- Rubric without anchors or calibration: scores drift between runs and raters; deltas reflect marker mood.
- Pairwise order and verbosity bias: judges favour the first-presented or longer answer. Randomise order, swap and re-judge, penalise length where irrelevant.
- Averaging away gates: rubric mean rises while a must-pass criterion fails more often. Report gates separately.
- Tiny samples, big conclusions: 40 cases cannot support a 2-point launch claim. Compute intervals; use paired designs.
- Offline–online divergence ignored: offline wins that never appear in user metrics signal a dataset or scorer problem, not user ingratitude.

## Interview follow-ups

**Q1. When is exact match the right scorer?** When a canonical answer exists — labels, extracted values, executable code — with deliberate normalisation and tolerance.

**Q2. Why is pairwise often more sensitive than absolute scoring?** Choosers are consistent at relative judgement while absolute scales drift and saturate; pairwise detects small deltas between versions.

**Q3. How do you design a rubric?** Decompose into criteria mapping to distinct failures, anchor each level with examples, separate gates from graded criteria, and calibrate scorers against human labels.

**Q4. How do you know an offline improvement is real?** Paired cases, confidence intervals, effect size versus a pre-set threshold, and consistency across slices — not a bare mean difference.

**Q5. How do the three methods combine in one system?** Exact/programmatic for canonical and format aspects, rubric for semantic quality and gates, pairwise for version-versus-version decisions.

## Deep dive — derivations, edge cases and decision rules

### Three scorers, three estimands, and the Bradley–Terry link

Exact match estimates the probability that normalised output equals a canonical reference; its bias is governed by normalisation, which trades false negatives (correct variants marked wrong) against false positives (real errors normalised away). Rubric scoring estimates expected quality against criteria, with variance from both cases and markers; averaging $m$ independent markers per case cuts marker variance by $m$, which is why judge ensembles and human panels help only to the extent their errors are independent. Pairwise comparison estimates a preference probability, and the Bradley–Terry model turns many such comparisons into latent strengths: $P(A\succ B)=\sigma(\theta_A-\theta_B)$ with $\sigma$ the logistic function, fitted by maximum likelihood over observed wins. The log-likelihood gradient equates each system's observed wins with its model-expected wins, so ratings are calibrated to the comparison graph; disconnected graphs (systems never compared, directly or through intermediaries) leave relative strengths unidentified, a real risk when teams run separate pairwise studies and compare ratings across them. Elo is the online approximation to the same idea, with the 400-point scale corresponding to a tenfold odds ratio.

Ties and position bias need explicit handling. Discarding ties inflates apparent decisiveness; modelling them (for example as half-wins or via a tie parameter) preserves information. Swapping presentation order and averaging cancels first-position advantage to first order, and the swap-disagreement rate itself measures judge reliability.

$$
P(A\succ B)=\frac{1}{1+e^{-(\theta_A-\theta_B)}},\qquad \ell(\theta)=\sum_{\text{games}}\log P(\text{winner}\succ\text{loser})
$$

### Second worked example (hypothetical sensitivity analysis)

Hypothetical: a new summarisation prompt wins 228 of 400 decisive pairwise comparisons against the incumbent, a 57% win rate. The standard error is $\sqrt{0.57\cdot0.43/400}\approx2.5$ points, giving an approximate 95% interval of 52% to 62% — evidence of improvement, but compatible with a true edge as small as two points. In Bradley–Terry terms, $\theta$ difference is $\ln(0.57/0.43)\approx0.28$, equivalent to roughly 49 Elo points. Sensitivity: halving the study to 200 comparisons widens the interval to about 50%–64%, which no longer excludes parity, so the same observed rate would not support a launch claim. Now add a rubric result: mean score rises 4.10 to 4.22 with a paired standard error of 0.05, also supportive, while exact-match checks on required figures stay flat at 96% and a no-invented-figures gate fails 1.8% in both versions. The coherent decision is to ship for style and completeness while treating the gate failure as the binding constraint — pairwise sensitivity must not outvote a gate. If order-swap disagreement is 18%, judge noise is material and the win-rate interval should be widened or the judge improved before the next comparison.

### Edge cases and failure analysis

Exact match fails by brittleness when references admit multiple correct forms — dates, units, set orderings, equivalent SQL — and by leniency when tolerance windows swallow meaningful differences, such as accepting totals within 1% on large invoices. Rubrics fail by anchoring drift, criterion bleed (a fluent answer earning correctness points), and scale compression where judges cluster at 4 of 5; binary criterion checks with explicit fail conditions usually travel better than holistic scales. Pairwise fails by verbosity and position bias, by intransitivity across systems, and by rewarding style over substance when the judge cannot verify facts. All three share the small-sample trap and the slice trap: an aggregate win can coexist with losses on the highest-value segment. Judge–system correlation is the modern edge: a judge from the same family as one contestant may prefer its phrasing, so cross-family judges or human spot-checks on a subsample are the control.

### Decision rules and thresholds

Assign scorers by output type: exact or programmatic checks wherever a canonical answer or verifiable property exists, rubric criteria with gates for semantic quality, pairwise for version-versus-version deltas too small for absolute scales. Pre-register the primary scorer, margin, and sample size from the smallest effect worth shipping; report intervals and per-segment results, and let gates veto aggregate wins. Randomise and swap pairwise order, report tie and swap-disagreement rates, and keep comparison graphs connected when ratings will be compared. Calibrate judges against human labels on a recurring subsample and re-check after any judge change. When scorers disagree, investigate the disagreement cases before deciding — that is usually where the product insight lives.

### Sources

- Zheng et al., [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) — pairwise judging, position and verbosity bias.
- Bradley and Terry, [Rank analysis of incomplete block designs](https://doi.org/10.2307/2334029) — the original paired-comparison model.

## Cheat sheet

- Exact match: canonical answers only; normalisation is a design decision.
- Rubric: criteria + anchors + gates; calibrate the marker.
- Pairwise: best for A-vs-B sensitivity; randomise order, watch verbosity bias.
- Paired cases + confidence intervals; pre-register decision thresholds.
- Report slices and gates, not only means.
- Validate offline gains against online metrics periodically.
