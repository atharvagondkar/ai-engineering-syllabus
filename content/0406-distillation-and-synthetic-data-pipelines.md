---
title: Distillation and synthetic data pipelines
group: Latest — Dec 2026 update
order: 406
---
# Distillation and synthetic data pipelines

> L17. Models, post-training & AI security latest (2026)

## Definition

Distillation trains a smaller student model on a larger teacher's outputs — answers, reasoning traces, preference labels or soft distributions — while synthetic data pipelines generate training/eval data programmatically with quality gates. Together they convert frontier-model capability into cheaper, faster, deployable models and data assets.

## Intuition

A big model is an expensive tutor. Distillation is the student taking notes: not copying the tutor's brain, but learning from its worked solutions on problems that matter. Quality depends on problem selection and answer verification, not raw volume of generated text.

## How it works / Formal theory

Modes: sequence-level distillation (student SFT on teacher outputs), logit/distribution distillation (match teacher probabilities, needs logit access), rationale distillation (train on teacher reasoning traces, then answer-only or trace-then-answer), and preference distillation (teacher judges pairs for DPO). Synthetic pipelines: seed tasks → generate variations (self-instruct style) → filter (verifiers, dedup, quality classifiers, difficulty scoring) → train/eval splits with contamination control.

```text
student_cost_per_query << teacher_cost;  training_cost = generation + filtering + training
quality_gap = teacher_score - student_score on held-out task eval
data_value ~= coverage x correctness x difficulty_match x diversity
dedup: exact hash + near-dup (MinHash/embedding similarity) before training
```

Contamination control: synthetic eval data must not leak into training; hold out seed tasks, check overlap against benchmarks, and keep provenance (teacher model/version, prompt, filters) per example. Licensing/terms of teacher outputs must permit training use. Curriculum: difficulty matched to student capacity — traces too hard teach mimicry without understanding; rejection sampling (keep only verified-correct teacher outputs) raises correctness.

## Diagram

```text
+--------------------------------------------------------------------+
| Distillation and synthetic data pipelines                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Distil behaviour on your task distribution, not generic text    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Verification and dedup decide data value more than volume       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Held-out human eval; never grade student against teacher-       |
| generated answers alone                                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Provenance and licence check per dataset                        |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: distilling a frontier teacher into an 8B student for support-ticket classification+drafting. Generate 120k synthetic tickets across 40 categories with edge cases, teacher labels and drafts, verifier rules check format/policy, dedup removes 18%, human review samples 1% finding 96% label accuracy. Student SFT reaches 91% of teacher task score at 1/15 inference cost and 4x lower latency. Eval set is human-written held-out tickets, never synthetic, to avoid measuring agreement with teacher biases. Failure slice: rare categories with few seeds underperform — fix is targeted seed expansion, not more generic volume.

## Comparisons & trade-offs

| Approach | Needs | Strength | Risk |
|---|---|---|---|
| Sequence distillation | Teacher outputs | Simple, works via API | Student inherits teacher errors/style |
| Logit distillation | Teacher logits access | Richer signal per example | Rarely available from closed APIs |
| Rationale distillation | Teacher traces | Reasoning transfer | Verbose traces, unfaithful rationales |
| Synthetic SFT data | Seed tasks + filters | Coverage of rare cases | Distribution mismatch, bias amplification |
| Synthetic eval data | Generation + verification | Scale, regression suites | Contamination, measuring teacher agreement |
| Human data | Annotators | Ground truth | Cost, speed, consistency |

## Failure modes & traps

- Training and evaluating on synthetic data from the same teacher: inflated scores, hidden real-world gap.
- No dedup: near-identical examples overweight easy patterns, waste training compute.
- Teacher errors distilled as ground truth, especially in rare/hard slices where teacher is weakest.
- Terms/licence violations using teacher outputs for training where prohibited.
- Student capacity mismatch: traces/reasoning beyond student ability produce fluent nonsense.
- Synthetic distribution drift from real user inputs (length, language, messiness).
- Provenance lost: cannot audit which teacher/version/filter produced a training example.

## Interview follow-ups

**Q1. Design a distillation pipeline.** Model answer: define task/eval first, seed coverage, teacher generation with verification, dedup/quality gates, student training, held-out human eval, slice analysis, iterate on weak categories.

**Q2. Contamination control?** Model answer: hold out seeds/eval before generation, overlap checks vs benchmarks, provenance per example, synthetic eval never in training.

**Q3. Rationale vs answer-only?** Model answer: traces help reasoning transfer but cost tokens and may be unfaithful; test both, consider trace training with answer-only inference via format control.

**Q4. When distillation fails?** Model answer: student too small for task complexity, teacher weak in domain, distribution mismatch; measure quality gap per slice.

**Q5. Synthetic data quality gates?** Model answer: verifiers where possible, classifier/judge filters with human audit samples, dedup, difficulty/diversity metrics, label-accuracy estimation.

## Deep dive — derivations, edge cases and decision rules

### Derivation: temperature, KL and what soft labels actually transfer

Logit distillation matches temperature-softened distributions $p_i=\exp(z_i/T)/\sum_j\exp(z_j/T)$ between teacher and student. At $T=1$ the student mostly learns the teacher's argmax; as $T$ rises, probability mass spreads to runner-up classes, exposing similarity structure — which wrong answers the teacher considers plausible. The gradient of the KL term scales as $1/T^2$, so the standard recipe multiplies the soft loss by $T^2$ to keep its magnitude comparable across temperatures. Sequence-level distillation has no such knob: the student sees one sampled string, so teacher uncertainty is destroyed unless multiple samples or logprobs are retained. That information loss is quantifiable: a teacher distribution with entropy $H$ bits per token, collapsed to one sample, discards exactly the alternatives that would have taught calibration.

$$\mathcal{L}= \alpha T^2\, D_{\mathrm{KL}}\!\left(p_{\text{teacher}}^{(T)}\,\|\,p_{\text{student}}^{(T)}\right) + (1-\alpha)\,\mathcal{L}_{\text{CE}}(y_{\text{hard}})$$

Synthetic-data value compounds multiplicatively, not additively. If generation correctness is $c$, dedup keeps fraction $d$ of unique patterns, and distribution match to real traffic is $m$, effective examples scale roughly as $N \cdot c \cdot m$ with diversity capped by $dN$; doubling $N$ while $c$ falls from 0.95 to 0.80 can reduce effective data. Filtering is therefore a multiplication on quality, whereas generation is only an addition to volume.

### Second quantified hypothetical

Second quantified hypothetical (distinct from the worked example above): distilling a teacher into a student for invoice-field extraction, 200,000 synthetic invoices at a hypothetical \$0.02 generation cost each is \$4,000. A verifier rejects 12%, dedup removes a further 15% of survivors, leaving about 149,600 usable examples — effective cost \$0.027 per kept example, not \$0.02. Human audit of 500 kept examples finds 97% field accuracy, so roughly 4,500 wrong labels remain in training. Sensitivity: tightening the verifier to reject 25% raises kept-example cost to about \$0.031 but, if audit accuracy rises to 99.2%, wrong labels fall to roughly 1,000. If each wrong-label pattern costs more in downstream correction than the \$0.004/example premium, the stricter filter wins; if the student will be retrained monthly anyway, the cheaper, noisier set may be rational. The decision hinges on error cost, not on dataset size pride.

### Edge cases and failure signatures

Mode collapse in self-instruct generation: seeds from a narrow template produce thousands of paraphrases that pass dedup thresholds yet cover one behaviour. Teacher style leakage — the student reproduces the teacher's refusal phrasing, formatting tics or watermark-like patterns, which can breach terms or confuse users. Rare-slice starvation hides inside aggregate accuracy: 97% overall can coexist with 60% on the 2% of traffic that is handwritten, non-English or adversarial. Synthetic eval contamination is subtler than train contamination: near-duplicates of eval items generated from shared seeds inflate scores without any exact match. Finally, rationale traces can be post-hoc rationalisations; training on them teaches confident explanation of wrong answers.

### Decision rules

- If audit label accuracy is below ~95% on any slice exceeding 5% of traffic, then fix generation/verification for that slice before scaling volume.
- If near-duplicate rate exceeds ~20%, then expand seed diversity; more samples from the same seeds buy almost no coverage.
- If student–teacher disagreement on sampled production traffic rises week over week, then schedule re-distillation; the student is freezing stale behaviour.
- If inference volume is under the break-even where generation plus training amortises within the model's useful life, then call the teacher (or a hosted small model) instead of distilling.
- If licence terms for teacher outputs are ambiguous, then treat the dataset as unusable for training until cleared — provenance records must name teacher, version, date and filter chain per example.

A practical sequencing note: freeze the golden human-labelled set and slice definitions before the first generation run, because changing slices mid-pipeline makes successive students incomparable. Version every dataset with its filter thresholds, not just its teacher, since a threshold change alone can shift label accuracy by more than a teacher upgrade, and reproducibility demands knowing which knob moved.

### Sources

- [Distilling the Knowledge in a Neural Network (arXiv:1503.02531)](https://arxiv.org/abs/1503.02531)
- [Self-Instruct (arXiv:2212.10560)](https://arxiv.org/abs/2212.10560)

## Cheat sheet

- Distil behaviour on your task distribution, not generic text.
- Verification and dedup decide data value more than volume.
- Held-out human eval; never grade student against teacher-generated answers alone.
- Provenance and licence check per dataset.
- Match difficulty to student capacity; expand seeds for weak slices.
- Economics: generation+training cost vs inference savings at volume.

Refresh cadence matters: as products, policies and user language drift, a distilled student freezes yesterday's teacher behaviour. Schedule periodic re-distillation or targeted fine-tuning with fresh real examples, monitor student-teacher disagreement on sampled production traffic as a drift signal, and keep the pipeline automated enough that refreshing is routine rather than a heroic project.


Cost accounting should include teacher generation at scale, human audit sampling, filtering infrastructure and retraining cycles, amortised against inference savings over expected query volume. Distillation that saves money only after two years of traffic may still be right for latency or data-residency reasons, but the justification should be explicit rather than assumed from per-query price ratios.


Finally, keep a human-labelled golden set untouched by every generation and filtering iteration; it is the only stable yardstick across teacher versions, student sizes and pipeline changes over time.
