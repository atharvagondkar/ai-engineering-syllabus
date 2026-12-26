---
title: Rubric design for LLM outputs
group: Latest — Dec 2026 update
order: 359
---
# Rubric design for LLM outputs

## Definition

A rubric is an explicit scoring instrument that decomposes output quality into named dimensions with anchored level descriptions, so human raters and LLM judges score consistently instead of by impression. **Analytic rubrics** score each dimension separately (correctness, completeness, groundedness, tone, format); **holistic rubrics** assign one overall level. Well-designed rubrics define observable criteria per level ("3 = all key facts present, minor omission; 1 = missing or wrong key fact"), include pass/fail gates for critical failures, and are calibrated against human judgement before being trusted for automated scoring.

## Intuition

"Rate this answer 1–5" produces numbers that mean different things to different raters and drift over time; two judges can agree on the score while disagreeing on why, hiding the fixable defect. Rubrics force the quality definition into the open: what dimensions matter, what counts as good on each, and which failures are disqualifying regardless of other strengths. The rubric-writing process itself is valuable — teams discover they never agreed on what a good answer is until they try to anchor level 3 versus level 4.

## How it works / Formal theory

Design steps: (1) derive dimensions from failure taxonomy — look at real bad outputs and name the defect classes; (2) choose analytic vs holistic (analytic for diagnosis and judge reliability, holistic for quick overall ranking); (3) anchor each level with observable descriptors and example outputs; (4) add gates — e.g. any fabricated citation or policy violation caps total score at fail; (5) decide aggregation — weighted sum, minimum-dimension rule, or profile reporting without aggregation; (6) calibrate: multiple raters score a common sample, measure agreement (weighted kappa / ICC), revise ambiguous anchors, repeat.

```
Example analytic rubric (support answer):
  Correctness   0 wrong | 1 partly | 2 correct, minor imprecision | 3 fully correct
  Groundedness  0 unsupported claims | 1 some | 2 all claims cited & supported
  Completeness  0 misses ask | 1 partial | 2 full, incl. next step
  Tone/format   0 violations | 1 acceptable | 2 exemplary
  Gate: fabricated policy/citation -> overall FAIL regardless of sum
```

For LLM judges, the rubric becomes the judge prompt; anchored levels with examples materially improve judge–human agreement versus bare numeric scales. Keep dimensions few (3–6): beyond that, raters and judges conflate them.

## Diagram

```text
+--------------------------------------------------------------------+
| Rubric design for LLM outputs                                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Dimensions from failure taxonomy                                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Gates for disqualifying failures                                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Calibrate: rater agreement (kappa/ICC) and judge-human          |
| agreement before trusting automation                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Version rubrics; score changes after edits need re-baselining   |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: team scoring summarisation outputs with a single 1–5 "quality" score finds rater agreement kappa 0.31 — noise. Failure review shows defects cluster into factual errors, omissions, and invented details. New analytic rubric: Faithfulness (0–3, gate at 0), Coverage of key points (0–3), Conciseness (0–2). Anchors written with examples from real outputs. Two raters rescore 60 summaries: weighted kappa 0.74 on faithfulness, 0.68 coverage. LLM judge prompted with the same rubric agrees with human consensus at kappa 0.71, sufficient for regression gating with human audit sampling. The rubric also reveals the product insight: coverage is fine, faithfulness is the problem — effort redirects to grounding, which a single quality score never showed.

Rubrics also need maintenance as the product evolves. When a new failure class appears in production — a new document type mishandled, a new policy dimension — the rubric gains a dimension or a gate, and scores before and after are not directly comparable until the set is rescored. Plan for this: keep raw dimension scores, not only aggregates, so historical outputs can be re-aggregated under new weightings; rescore a fixed anchor sample whenever the rubric changes to quantify the shift. For LLM judges, rubric wording is prompt engineering with measurement consequences: small phrasing changes move scores, so judge prompts are versioned, regression-tested on calibration sets, and changed only with agreement re-measured. A useful discipline is treating every rubric edit like a schema migration — proposed with examples, reviewed against disagreements it is meant to resolve, and shipped with a changelog entry explaining expected score movement.

## Comparisons & trade-offs

| Style | Diagnostic value | Rater speed | Judge reliability | Best for |
|---|---|---|---|---|
| Holistic 1–5 | Low | Fast | Low–moderate | Rough ranking, triage |
| Analytic anchored | High | Slower | High | Gating, improvement work |
| Binary pass/fail per criterion | High | Fast | High | Compliance, format, safety |
| Pairwise preference | Low (no reasons) | Fast | Moderate | A/B model comparison |

## Failure modes & traps

- **Unanchored levels:** "3 = good, 4 = very good" invites drift. Anchor with observable criteria and examples.
- **Dimension soup:** ten overlapping dimensions (helpfulness, usefulness, quality...) double-count one impression and exhaust raters.
- **Compensatory aggregation:** averaging lets eloquent tone offset factual error. Use gates/minimum rules for critical dimensions.
- **Rubric–product mismatch:** scoring dimensions users do not care about while ignoring the failure they complain about. Derive from real failures and complaints.
- **Judge prompt drift:** rubric edited casually, scores jump, nobody knows why. Version rubrics like code; re-baseline on change.

## Interview follow-ups

**Q: Analytic or holistic?** A: Analytic when you need diagnosis, gating or judge automation; holistic for fast coarse ranking. Many systems use analytic dimensions plus a gated overall pass/fail.

**Q: How do you know the rubric works?** A: Inter-rater agreement on a common sample, judge–human agreement if automated, and sensitivity: known-bad outputs must score badly, known-good well. Revise anchors where raters diverge.

**Q: How many levels per dimension?** A: Three to five; more levels than raters can distinguish adds noise. Binary where the criterion is truly binary (citation exists and supports claim).

**Q: Rubric vs reference-answer comparison?** A: Reference-based scoring suits tasks with one right answer; rubrics suit open-ended quality. Combine: correctness against reference, rubric for the rest.

## Cheat sheet

- Dimensions from failure taxonomy; 3–6 analytic dimensions, anchored levels with examples.
- Gates for disqualifying failures; avoid compensatory averaging over critical defects.
- Calibrate: rater agreement (kappa/ICC) and judge–human agreement before trusting automation.
- Version rubrics; score changes after edits need re-baselining.
- The rubric is the quality definition — write it with product owners, not alone.
