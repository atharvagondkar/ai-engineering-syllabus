---
title: Evaluating multimodal outputs
group: TRACK C — AI Engineering (builder track)
order: 207
---
# Evaluating multimodal outputs

> C11. Multimodal and voice engineering [P1/L2, build-lite L3]

## Definition

Evaluating multimodal outputs is measuring quality of systems whose inputs or outputs span text, image, audio and video: document extraction accuracy, image generation quality, speech recognition/synthesis quality, video summarisation factuality, cross-modal retrieval relevance. It combines modality-specific metrics with human judgement and model-based judges, organised into eval sets that mirror production distribution and failure costs.

## Intuition

Text evaluation already struggles with "correct but phrased differently"; multimodal adds "looks right but the amount is wrong", "sounds fluent but says the wrong name", "beautiful image, wrong product". Each modality has its own error physics — OCR confuses 0/O, ASR drops unstressed words, image models warp text — so a single score hides the failures that matter. Evaluate per field, per slice, per failure class.

## How it works / Formal theory

Match metric to task:

- **Extraction (docs/images):** per-field exact match / numeric tolerance, table cell accuracy, bounding-box IoU for grounding, straight-through and residual-error rates after review.
- **Image generation/editing:** human preference/acceptance rate, prompt-adherence checks (VLM judge with rubric), artefact rate, protected-region pixel diff, automated scores (CLIPScore-style alignment, FID for distribution similarity in research settings) as weak proxies only.
- **ASR:** word error rate overall and sliced (accent, noise, channel, domain terms); slot accuracy for entities that drive actions.
- **TTS/voice:** intelligibility, naturalness (MOS-style ratings), pronunciation of names/numbers, latency percentiles, task success end-to-end.
- **Video:** summary factuality, temporal grounding IoU, event recall, citation accuracy.
- **Retrieval:** recall@k, precision@k, nDCG per modality pair.

Methodology: build golden sets from production-like data (real phone photos, telephony audio, varied templates), label with adjudication for ambiguous cases, and slice results by document type, language, accent, device and difficulty. Use LLM/VLM judges with explicit rubrics for scale, but validate judge-human agreement on a sample and watch for judge biases (verbosity, self-preference, blindness to small text). Combine automated gates in CI (regression on fixed sets) with periodic human audits and production signals (review overturns, user corrections, abandonment). Report confidence intervals; a 0.3% difference on 200 samples is noise.

```
WER = (S + D + I) / N_ref
field_accuracy = correct_fields / total_fields   (per field type)
acceptance_rate = outputs passing all checks / generations
```

## Diagram

```text
  multimodal output --> graders per modality:
    text: faithfulness, field accuracy = correct fields / total
    speech: WER = (S + D + I) / N_ref
    image/video: rubric + human rating, policy checks
  acceptance_rate = outputs passing ALL checks / generations
  slice by input quality: blurry scans fail differently than clean
```

## Worked example

Hypothetical: a team ships invoice extraction plus a voice agent and builds one eval harness. Extraction: 1,500 labelled invoices across 40 vendors; per-field accuracy shows total 99.0%, tax ID 94.2% (small print), dates 98.5%; slicing reveals one vendor's rotated scans at 81% — fixed with deskew preprocessing. Voice: 400 recorded calls; WER 9.8% overall but 17% on Hindi-English code-switched calls and 22% on spoken account numbers; mitigations are vocabulary boosting and DTMF for digits. Image generation for marketing: VLM judge adherence 88%, human acceptance 76% — judge overrates images with warped text, so a text-verification check is added and judge rubric updated. Each modality's metric pointed at a different fix; a blended "quality score" would have hidden all three.

Reporting format matters as much as metrics. A useful multimodal eval report states the dataset provenance and size, slices with sample counts, confidence intervals, judge-human agreement where judges are used, cost and latency alongside quality, and a failure gallery with representative examples. That gallery — the warped text, the misheard date, the shifted table row — drives fixes faster than any aggregate score. Versioning eval sets and freezing a regression subset prevents silent drift in what 'good' means as models, prompts and product requirements evolve.

## Comparisons & trade-offs

| Method | Scale | Fidelity | Weakness |
|---|---|---|---|
| Exact-match / WER / IoU metrics | High | High for structured outputs | Misses semantic equivalence |
| Human rating (MOS, acceptance) | Low | Gold standard | Slow, costly, rater drift |
| VLM/LLM judge with rubric | High | Medium-high | Biases; blind to fine detail |
| Reference-free proxy scores (CLIPScore, FID) | High | Low-medium | Correlate weakly with product quality |
| Production signals (overturns, corrections) | Continuous | Real distribution | Lagging; biased to visible failures |

## Failure modes & traps

- **Clean-benchmark illusion:** studio audio and flatbed scans in eval, phone photos and street noise in production.
- **Averaging away slices:** global 97% hides a vendor/accent/language slice at 80% that churns.
- **Judge capture:** optimising prompts to please the VLM judge while human acceptance falls; re-validate judge agreement regularly.
- **Small-sample overreaction:** shipping/reverting on differences within noise; use CIs and adequate n per slice.
- **Leakage:** eval documents memorised via fine-tuning or prompt examples, inflating scores.
- **Metric without cost model:** accuracy gains bought with review labour or latency that erase product value; report quality with cost/latency.

## Interview follow-ups

1. **How do you evaluate an image-generation feature?** Acceptance rate under automated checks plus human rating on production-like prompts, artefact/text-error rates, cost per accepted image.
2. **When do you trust a VLM judge?** After measuring agreement with human labels on a representative sample, with a rubric, and re-checking as models/prompts change.
3. **How do you slice multimodal evals?** By modality pair, document type/vendor, language/accent, device/channel and difficulty — wherever production distribution or failure cost differs.
4. **ASR WER is 8%. Is that good?** Depends on slice and slot impact: 8% overall with 25% on account numbers fails the task; report domain-term and slot accuracy.
5. **How do evals gate releases?** Fixed regression sets in CI with thresholds per critical metric/slice, plus human audit for major model/prompt changes.

## Deep dive — derivations, edge cases and decision rules

Every multimodal metric is an estimator, and its uncertainty should travel with it. For an accuracy $\hat{p}$ measured on $n$ independent cases, the standard error $\sqrt{\hat{p}(1-\hat{p})/n}$ tells you which differences are real: at $\hat{p} = 0.95$ and $n = 400$, the error is about $1.1$ percentage points, so a rival model at $96.2\%$ has not demonstrably beaten yours. Slicing multiplies the problem — forty vendor slices of a 1,500-document set average under forty documents each, where a single failure swings the slice by points. Paired comparison rescues power: running both systems on identical inputs and analysing only discordant cases (McNemar-style) removes input-difficulty variance, often halving the sample needed. Judge-based scores add a second error source, judge bias, which does not shrink with $n$; agreement with human labels on a calibration sample estimates it, and rubric design — decomposing quality into checkable criteria — reduces it. Composite acceptance, requiring all checks to pass, multiplies per-check pass rates, so the weakest check dominates and deserves the largest evaluation investment.

$$
\text{SE}(\hat{p}) = \sqrt{\frac{\hat{p}(1-\hat{p})}{n}}, \qquad P(\text{accept}) = \prod_{c} P(\text{pass check } c)
$$

Imagine a hypothetical team comparing two document-extraction models on 600 labelled insurance forms. Model A scores $94.8\%$ field accuracy, model B $96.1\%$ — a 1.3-point gap. Treated as independent samples, each standard error is roughly $0.9$ points, so the gap is within noise. But the paired view shows they disagree on only 52 fields, with B correct on 38 of those and A on 14; that asymmetry is meaningful evidence for B on this distribution. Sensitivity check: if the eval set over-represents clean flatbed scans while production is $60\%$ phone photos, the ranking can flip on the photo slice, where A might lead by 4 points — the aggregate winner then depends entirely on slice weights. Reporting a single number without slice composition is therefore a decision to hide the most actionable information the evaluation produced.

Failure modes of evaluation itself deserve a checklist. Golden labels contain errors, especially for ambiguous handwriting or overlapping speech; adjudication and label-noise audits bound how high measured accuracy can climb. Judges prefer verbose, confident, aesthetically polished outputs, rating a beautiful wrong image above an ugly correct one. Reference-based image scores reward resemblance to one reference when many valid outputs exist. Speech metrics punish harmless formatting differences in transcripts while forgiving a substituted digit that changes an amount. Temporal metrics can be gamed by predicting long intervals that inflate overlap. Leakage creeps in when eval documents resemble fine-tuning data or few-shot examples, flattering exactly the system that memorised them.

Gate decisions on statistical rules. If a quality difference is smaller than about two standard errors, then collect more labelled data or run a paired analysis before switching models. If any production-significant slice falls more than five points below the aggregate, then block launch for that slice or route it to human review until fixed. If judge–human agreement drops below roughly $85\%$ on fresh calibration samples, then suspend judge-based gating and re-anchor with human labels. If acceptance requires multiple checks, then report each check's pass rate separately so the bottleneck is visible. If eval data provenance cannot be stated — source, date, channel mix, labelling process — then treat results as directional only, never as a release gate.

Budget evaluation effort where decisions actually hinge: a metric nobody will act on differently at 91% versus 93% deserves a small sample, while a launch-gating slice deserves labels until its interval is decisively clear. Revisiting that allocation each quarter keeps the harness aligned with the product risks it exists to control.

### Sources

- [Hessel et al., CLIPScore: A Reference-free Evaluation Metric for Image Captioning](https://arxiv.org/abs/2104.08718)
- [Heusel et al., GANs Trained by a Two Time-Scale Update Rule Converge to a Local Nash Equilibrium](https://arxiv.org/abs/1706.08500)

## Cheat sheet

- Per-field/per-slice metrics matched to modality: exact match, WER, IoU, acceptance rate.
- Golden sets from production-like data; adjudicated labels; confidence intervals.
- Judges scale evaluation — validate against humans, watch bias and fine-detail blindness.
- Report quality with cost, latency and review burden.
- Production signals (overturns, corrections) close the loop.
