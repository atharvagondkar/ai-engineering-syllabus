---
title: Human annotation operations and inter-rater agreement
group: Latest — Dec 2026 update
order: 369
---
# Human annotation operations and inter-rater agreement

## Definition

Human annotation operations is the production system for trustworthy labels: task design, annotator recruitment and training, written guidelines with examples, quality control via gold-seed cases and dual labelling, adjudication of disagreements, agreement measurement, and cost/throughput management. Inter-rater agreement quantifies label consistency beyond chance — Cohen's kappa for two raters, Fleiss' kappa for many, Krippendorff's alpha for varied data types and missing labels, weighted kappa/ICC for ordinal scales. Agreement statistics diagnose whether the task definition itself is clear enough to label, before any model is judged against the labels.

## Intuition

Labels feel like ground truth until two careful humans disagree on 25% of cases — then you learn the task was underspecified, not that one rater is careless. Annotation quality caps every downstream number: evals, judge calibration, fine-tuning data. Operations discipline — guidelines evolved from real disagreements, training with feedback, seeded gold cases, adjudication by experts — is what turns opinions into measurements. The agreement coefficient is the headline diagnostic: low kappa usually means fix the rubric/guidelines, not hire more raters.

## How it works / Formal theory

```
Cohen's kappa:  k = (p_o - p_e) / (1 - p_e)
  p_o = observed agreement, p_e = agreement expected by chance
  Rough reading: <0.2 slight, 0.2-0.4 fair, 0.4-0.6 moderate,
                 0.6-0.8 substantial, >0.8 almost perfect (context-dependent)
Prevalence paradox: with rare positive class, high raw agreement can yield
  low kappa; report raw agreement + per-class agreement alongside.
```

Operations pipeline: (1) pilot round on 50–100 cases, dual-labelled; (2) disagreement review → guideline revision with decision rules and examples for every recurring ambiguity; (3) annotator training + qualification set with known answers; (4) production labelling with gold seeds inserted blindly (5–10%) to monitor per-annotator accuracy and drift; (5) dual labelling on a sample (or full dual for high-stakes) with expert adjudication; (6) agreement and throughput/cost reporting per batch; guideline version stamped on every label. Cost model: cost per label = annotator time × rate + adjudication + management overhead; budget dual labelling where label error is expensive (golden sets, safety), single labelling with seed QC for bulk training data.

## Diagram

```text
+--------------------------------------------------------------------+
| Human annotation operations and inter-rater agreement              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Kappa = (observed chance)/(1 chance)                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Pilot -> disagreement review -> guideline revision ->           |
| train/qualify -> seeds + dual sample -> adjudicate                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Gold seeds 5-10% blind, per-annotator accuracy tracked over     |
| time                                                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Low agreement = fix definitions first, not more raters          |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: labelling 1,000 support answers as correct/incorrect. Pilot: two raters agree 78%, kappa 0.52. Disagreement review shows most conflicts are "correct but incomplete" — guidelines never defined completeness. Revised rubric splits into Correctness and Completeness dimensions with anchored examples. Re-pilot: agreement 89%, kappa 0.76. Production with 8% gold seeds: one annotator's seed accuracy drops to 71% mid-batch (fatigue/rushing); their labels since last good checkpoint are re-labelled, workload rebalanced. Final dataset ships with kappa 0.74, per-class agreement, guideline version 3, and adjudicated labels for all dual-labelled disagreements. Cost per final label, fully loaded, is roughly 2.3× the naive single-rater price — and the eval built on it can actually detect 3-point changes, which the pilot-quality labels could not.

Annotator sourcing is a strategic choice with quality consequences. Domain experts label slower and cost more but catch subtle errors general annotators miss; trained generalists with excellent guidelines often match experts on well-defined tasks at a fraction of the cost; internal staff bring product context but also product blind spots and opportunity cost. Many programmes layer them: generalists for volume, experts for adjudication, rubric design and audit samples. Language and cultural coverage must match the user base, because labelling quality collapses when annotators judge outputs in a language or dialect they do not natively command, and agreement statistics will show it if sliced by language. Scheduling matters too: annotation quality degrades with marathon sessions and rushed deadlines, so throughput targets should be set from pilot data at sustainable pace, with quality gates that pause intake when seed accuracy drops rather than pushing volume through a degraded pipeline.

## Comparisons & trade-offs

| Setup | Label quality | Cost | Best for |
|---|---|---|---|
| Single rater, no QC | Unknown | Lowest | Bulk training data, low stakes |
| Single + gold seeds | Monitored | Low–moderate | Large eval sets |
| Dual + adjudication | High | ~2–3× | Golden sets, safety, judge calibration |
| Expert-only labelling | Highest on hard cases | Highest, slow | Rubric design, adjudication, audits |

## Failure modes & traps

- **Guideline-free labelling:** raters invent private definitions; agreement collapses and labels encode rater identity. Pilot, revise, exemplify.
- **Kappa without context:** prevalence paradox and ordinal scales need raw/per-class agreement and weighted statistics, not one number.
- **Annotator drift and fatigue:** quality decays within long batches; seeds, breaks, batch size limits and feedback loops counter it.
- **Adjudication by averaging:** for categorical labels, expert decision with reasoning beats majority vote among confused raters; record rationale into guidelines.
- **Privacy and welfare:** production data in labelling queues needs access control and sanitisation; disturbing content (safety labelling) needs rotation, support and opt-outs.

## Interview follow-ups

**Q: Kappa is 0.45 — what do you do?** A: Inspect disagreements before anything else: usually rubric ambiguity or a missing dimension. Revise guidelines with examples, retrain, re-pilot. More raters on a broken definition only averages confusion.

**Q: When is dual labelling worth 2–3× cost?** A: Golden sets gating releases, safety labels, judge calibration — anywhere label error directly causes wrong decisions. Bulk training data can rely on seeds and sampling.

**Q: How do you price annotation?** A: Time-per-case from pilot × loaded rate, plus adjudication rate, QC overhead and rework. Quote cost per accepted label, not per attempted label.

**Q: LLM pre-labelling with human correction?** A: Efficient for bulk work if humans genuinely review; risk is anchoring on model labels. Measure correction rates and agreement versus human-only samples.

## Deep dive — derivations, edge cases and decision rules

Cohen's kappa corrects observed agreement for the agreement expected from each rater's marginal label frequencies. If raters agree on proportion $p_o$ of items and chance agreement computed from their marginals is $p_e$, then $\kappa=(p_o-p_e)/(1-p_e)$. The denominator is the headroom above chance, so kappa asks how much of the achievable beyond-chance agreement was actually achieved. This correction creates the well-known prevalence paradox: when one class dominates, $p_e$ is already high, and even impressive raw agreement can yield a modest kappa. The paradox is not a defect to hide but a signal to report class prevalence, per-class agreement and the confusion matrix beside kappa. Two annotation programmes can share $\kappa=0.70$ for entirely different reasons, one from genuine ambiguity in a balanced task and another from rare-class disagreement in an imbalanced task, and they need different fixes. Weighted kappa extends the idea to ordinal labels by penalising distant disagreements more than adjacent ones, while Krippendorff's alpha handles missing labels and multiple raters more naturally.

$$\kappa=\frac{p_o-p_e}{1-p_e},\qquad p_e=\sum_j \hat p_{1j}\hat p_{2j}$$

Take a second hypothetical, distinct from support-answer labelling: two clinicians flag discharge summaries for medication errors, a condition present in five percent of records. They agree on $94\%$ of 2,000 summaries, which sounds excellent, but their marginals imply chance agreement near $p_e=0.905$, giving $\kappa=(0.94-0.905)/(1-0.905)\approx0.37$. Sensitivity analysis shows why raw agreement misleads: if prevalence rises to twenty percent with the same sensitivity and specificity, kappa climbs markedly even though rater behaviour has not improved. Conversely, enriching the sample with likely errors to study the rare class changes prevalence and therefore kappa, so enriched and naturalistic samples must never be compared as if kappa were prevalence-free. The operationally decisive numbers are recall on the error class and disagreement volume needing adjudication, not a single coefficient.

Edge cases include raters who collude implicitly by sharing heuristics, guidelines that drift mid-batch, and gold seeds that are easier than production items, flattering quality estimates. Annotator fatigue creates time-correlated errors, so agreement averaged over a shift can hide a bad final hour. Adjudicators can anchor on the first label shown, converting disagreement resolution into ratification. For subjective tasks, forcing consensus may erase legitimate plurality; the label distribution itself can be the ground truth for preference or toxicity judgements.

Decision rules should combine coefficients with operations. If $\kappa<0.60$ on a pilot, then revise guidelines and examples before scaling, because the task definition is not yet stable. If raw agreement exceeds $0.90$ but kappa is low under extreme prevalence, then inspect per-class recall before declaring failure. If a rater's gold-seed accuracy falls more than ten points below their baseline, then pause and relabel work since the last good checkpoint. If disagreement concentrates in one label pair above fifteen percent of items, then split or redefine that category. If adjudication overturns one rater far more often than others, then retrain that rater rather than averaging their labels away.

Throughput planning should budget for disagreement rather than treating it as waste. If dual labelling covers twenty percent of items and disagreement runs at fifteen percent, adjudication volume is three percent of production, which needs senior annotator capacity reserved in advance. Guideline changes mid-project create label-version strata that must be recorded per item, or later agreement statistics mix two definitions of the task. Training should use worked borderline examples, not only clear cases, because borderline judgement is where raters diverge. Finally, annotator wellbeing and pacing are quality variables: rushed or distressing queues produce correlated errors that no coefficient can repair after the fact, so workload limits belong in the operations design.

### Sources

- [Arize Phoenix documentation](https://arize.com/docs/phoenix)
- [Langfuse documentation](https://langfuse.com/docs)

## Cheat sheet

- Kappa = (observed − chance)/(1 − chance); report raw + per-class agreement too.
- Pilot → disagreement review → guideline revision → train/qualify → seeds + dual sample → adjudicate.
- Gold seeds 5–10% blind, per-annotator accuracy tracked over time.
- Low agreement = fix definitions first, not more raters.
- Version guidelines; stamp version on every label.
