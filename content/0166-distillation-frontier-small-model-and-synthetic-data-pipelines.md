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

## Deep dive — derivations, edge cases and decision rules

**Mechanism and derivation.** Classic distillation trains the student to match the teacher's temperature-softened distribution. With logits $z$, softened probabilities are $q_i = \exp(z_i/T)/\sum_j \exp(z_j/T)$; temperature $T>1$ flattens the distribution so that relative rankings among wrong answers — the teacher's "dark knowledge" about which errors are plausible — carry gradient signal. The standard loss mixes this with hard labels, $\mathcal{L} = \alpha T^2 D_{\mathrm{KL}}(q_T \,\|\, p_T) + (1-\alpha)\,\mathrm{CE}(y, p)$, where the $T^2$ factor compensates for gradient magnitudes shrinking as distributions soften. API-only teachers expose no logits, so sequence-level distillation replaces distribution matching with SFT on sampled teacher text; the student then learns the teacher's mode rather than its full uncertainty, which is why distilled students are often overconfident on ambiguous inputs. Filtering is the variance-reduction step: keeping only verifier-passing or self-consistent samples trades dataset size for label precision, and that trade usually favours precision because student capacity is the scarce resource.

$$\mathcal{L} = \alpha T^2 D_{\mathrm{KL}}\!\left(q_T \,\|\, p_T\right) + (1-\alpha)\,\mathrm{CE}(y,p), \qquad q_i = \frac{\exp(z_i/T)}{\sum_j \exp(z_j/T)}$$

**Second worked example (hypothetical).** A student handles routine support replies and escalates low-confidence cases to the teacher. The student costs $\$0.001$ per call, the teacher $\$0.02$, and the student confidently handles 85% of traffic at 94% quality while the teacher scores 97% on the escalated hard remainder. Blended cost is $0.85 \times 0.001 + 0.15 \times 0.02 = \$0.00385$ per call, an 81% saving versus teacher-only, and blended quality is $0.85 \times 94 + 0.15 \times 97 = 94.45\%$. Sensitivity: if the confidence threshold is tightened so escalation rises to 40%, cost becomes $0.6 \times 0.001 + 0.4 \times 0.02 = \$0.0086$, still a 57% saving, and quality rises toward the teacher's. If student quality on routine traffic is actually 90% rather than 94%, blended quality falls to $0.85 \times 90 + 0.15 \times 97 = 91.05\%$, which may breach the quality floor — so the confidence signal's calibration, not raw student accuracy, is the number to validate before launch.

**Edge cases and failure modes.** Teacher rationales can be fluent post-hoc justifications for wrong answers; training on them teaches confident confabulation. Synthetic task generation narrows coverage to what the teacher finds easy to invent, missing misspellings, contradictions, and messy real inputs unless seeded from real logs. Repeated generations of distillation — student becomes teacher for a smaller student — progressively amputate the tail of the distribution, the model-collapse dynamic. Licence terms may prohibit training on outputs, and the violation is baked into weights that cannot be un-trained. Judge-based filtering imports judge biases, and self-consistency filtering systematically removes genuinely ambiguous cases where disagreement is correct behaviour. Students also inherit refusal quirks and stylistic fingerprints that may be undesirable or identifying.

**Decision rules.** Distil when volume or latency makes teacher calls untenable and a pilot shows the student within an agreed quality gap, typically 1–3 points on the target task. Seed from real distribution, generate multiple candidates, and filter by verifier first, self-consistency second, judge last. Keep 10–20% human-verified gold data in the mix as an anchor. Deploy as a cascade with a calibrated escalation threshold rather than a hard replacement, and set the threshold from the cost-quality curve, not intuition. Check provider terms before generating a single training example, record teacher version per example, and re-distil only when the teacher improves materially on your eval, not on every release.

**Pipeline note.** Track yield at every stage: seeds in, candidates generated, fraction passing each filter, fraction surviving dedup. A filter rejecting 60% of generations is either catching real errors or miscalibrated, and the distinction decides whether generation spend is buying quality or waste. Inspect rejected samples manually; systematic rejection of hard cases means the student trains on an easier distribution than production. Also measure student-teacher disagreement on live traffic after launch: rising disagreement is an early signal of distribution shift and tells you when to regenerate data. Distillation is a pipeline with operating metrics, not a one-off training run, and teams that treat it as the latter watch quality decay silently.

### Sources
- Hinton, Vinyals and Dean, Distilling the Knowledge in a Neural Network: https://arxiv.org/abs/1503.02531
- DeepSeek-AI, DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning: https://arxiv.org/abs/2501.12948

## Cheat sheet
- Student imitates teacher outputs/rationales; sequence-level when API-only.
- Seed from real distribution; filter with verifiers/self-consistency.
- Check provider terms before training on outputs.
- Expect a small quality gap; route hard cases back to the teacher.
- Break-even: generation + training versus per-call teacher cost.
