---
title: Distillation (frontier → small model) and synthetic data pipelines
group: TRACK C — AI Engineering (builder track)
order: 166
---
# Distillation (frontier → small model) and synthetic data pipelines

## Definition
Distillation trains a small student model to imitate a larger teacher — frontier model outputs, rationales, or distributions — so deployment gets teacher-like behaviour at student cost and latency. Synthetic data pipelines industrialise this: generate tasks and responses with the teacher, filter with verifiers or judges, deduplicate, and train. Done well, distillation transfers capability; done carelessly, it transfers the teacher's errors, style tics, and licence restrictions into a model you now own the liability for.

## Intuition
A master craftsperson cannot be cloned, but an apprentice who watches thousands of worked examples — including the reasoning, not just final answers — becomes genuinely skilled at the master's routine work. The apprentice will not match the master on novel problems, and if the master's demonstrations contain systematic mistakes, the apprentice learns those too, with confidence. Curation of demonstrations is therefore the whole game.

## How it works / Formal theory
Classic distillation matches softened output distributions: loss combines KL divergence to the teacher's temperature-softened probabilities with cross-entropy to true labels. With API-only teachers, distributions are unavailable, so sequence-level distillation dominates: train the student on teacher-generated text (SFT on synthetic pairs). Reasoning distillation includes chains of thought, teaching process as well as answers — the approach behind small reasoning models trained on large-model traces. Pipeline design:

```text
seed tasks (real distribution) -> teacher generation (k samples, temp)
-> filter: verifier / judge / self-consistency / format checks
-> dedup + decontaminate vs eval -> balance difficulty
-> train student (SFT, maybe + preference round) -> eval vs teacher
```

Difficulty balancing matters: examples the student already gets right teach little; impossible ones teach hallucinated confidence. Self-consistency filtering — keep answers where independent samples agree — is a cheap correctness proxy where no verifier exists.

## Diagram

```text
  frontier teacher --generates--> [synthetic data pipeline]
                                     | filter: verify, dedup,
                                     | difficulty/diversity balance
                                     v
                              curated dataset --> [train small student]
                                     |
                              eval vs teacher on target tasks
  student wins on: cost, latency, deployability; loses on breadth
```

## Worked example
Hypothetical: distilling a frontier model into an 8B student for invoice-field extraction. Seeds: 6,000 real invoice layouts (anonymised). Teacher generated structured extractions; schema validation plus arithmetic checks (line items sum to total) filtered 18% of samples. Student trained on 4,900 verified pairs reached 96.2% field accuracy versus the teacher's 97.1% and a prompted small model's 89%, at roughly one-twelfth the per-call cost and 0.4 s versus 2.5 s latency. Errors concentrated in handwritten annotations — a coverage gap in seeds, fixed by targeted generation rather than more generic data.

## Comparisons & trade-offs
| Approach | Transfers | Cost | Limit |
|---|---|---|---|
| Logit distillation | Distribution, calibration hints | Needs teacher internals | Same-family models, infra |
| Sequence SFT on teacher outputs | Behaviour, format, style | Generation + filtering | Teacher errors baked in |
| Reasoning-trace distillation | Problem-solving process | Long traces, filtering | Trace quality, verbosity |
| Synthetic tasks + verifier | Skills with objective checks | Verifier engineering | Only verifiable domains |

## Failure modes & traps
Licence and terms violations: many providers restrict using outputs to train competing models — check before generating, not after. Teacher error amplification, especially fluent wrong rationales. Distribution narrowing: synthetic data covers what the teacher finds easy to generate, missing messy real inputs; seed from real distribution. Eval contamination when synthetic generation used benchmark-like prompts. Student inheriting teacher's refusal quirks or style markers. Model collapse across generations — training on synthetic data derived from synthetic data degrades tail coverage. And cost illusion: generation plus filtering plus retraining can exceed simply calling the teacher at low volumes; run the break-even arithmetic.

## Interview follow-ups
**Q: When distil versus prompt the big model?** A: High volume, latency limits, privacy/on-prem needs, or cost pressure — with break-even maths and a measured quality gap you can accept.
**Q: How do you filter synthetic data?** A: Verifiers where possible, self-consistency, judge models calibrated against humans, format/schema checks, dedup and decontamination.
**Q: What transfers and what does not?** A: Routine behaviour and format transfer well; frontier reasoning breadth and rare-case judgement transfer poorly.
**Q: Legal considerations?** A: Provider terms on output usage, data rights for seeds, and attribution/licence of any public data mixed in.
**Q: How do you evaluate the student?** A: Held-out real-distribution eval versus teacher and prompted baselines, sliced by difficulty and category, plus cost/latency per task.

## Implementation notes
Seed generation from real task distribution — anonymised logs, templates with varied parameters, edge cases from error analysis — rather than asking the teacher to invent tasks from nothing, which yields a sanitised universe. Generate multiple candidates and keep the best by verifier or consistency, accepting the generation cost as the price of quality. Track provenance per example: teacher version, prompt, filter outcomes, so a bad batch can be excised later. Mix a proportion of human-verified gold data to anchor against teacher drift. Evaluate the student on inputs the teacher never saw, including adversarial and out-of-scope cases, and decide explicitly which requests still route to the teacher — a cascade where the student handles the routine 90% and escalates the rest often beats either alone. Refresh distillation when the teacher improves materially, and version students against teacher versions. Treat the pipeline as a data product with owners and quality metrics, not a one-off script.

## Cheat sheet
- Student imitates teacher outputs/rationales; sequence-level when API-only.
- Seed from real distribution; filter with verifiers/self-consistency.
- Check provider terms before training on outputs.
- Expect a small quality gap; route hard cases back to the teacher.
- Break-even: generation + training versus per-call teacher cost.
