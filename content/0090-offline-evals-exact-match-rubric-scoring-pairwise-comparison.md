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

## Cheat sheet

- Exact match: canonical answers only; normalisation is a design decision.
- Rubric: criteria + anchors + gates; calibrate the marker.
- Pairwise: best for A-vs-B sensitivity; randomise order, watch verbosity bias.
- Paired cases + confidence intervals; pre-register decision thresholds.
- Report slices and gates, not only means.
- Validate offline gains against online metrics periodically.
