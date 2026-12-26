---
title: Catastrophic forgetting
group: TRACK C — AI Engineering (builder track)
order: 168
---
# Catastrophic forgetting

## Definition
Catastrophic forgetting is the sharp loss of previously learned capabilities when a model is fine-tuned on new data: train hard on support-ticket style and the model gets worse at reasoning, other languages, or refusing disallowed requests. It arises because gradient updates overwrite shared weights; the network has no separate shelf for each skill. Severity scales with learning rate, epochs, data narrowness, and how different the new distribution is from pretraining.

## Intuition
Cramming for one exam by rereading only that subject for a week genuinely makes you worse at others — neural networks have the same interference problem without a hippocampus to protect old memories. The model does not decide to forget; every update that helps the new task nudges weights that old skills also depended on. Narrow, repetitive fine-tuning data is the equivalent of shouting one fact until everything else fades.

## How it works / Formal theory
Mechanisms and mitigations map cleanly. Full fine-tuning with high LR moves all weights far from the pretrained solution; the KL divergence between tuned and base distributions on general prompts grows, and capabilities encoded in those weights degrade. Mitigations constrain movement or rehearse old skills:

```text
- Lower LR, fewer epochs, early stopping on mixed eval
- LoRA/PEFT: base frozen, update low-rank -> limited interference
- Replay: mix general instruction data into fine-tune set (e.g. 10-30%)
- KL penalty to reference model during training (as in RLHF)
- Regularisation: L2 toward initial weights (L2-SP), EWC penalising
  movement of weights important to old tasks (Fisher information)
- Model soup / weight averaging of checkpoints to recover generality
```

Measurement is the hard part: you cannot test everything, so maintain a regression suite spanning reasoning, knowledge, coding, languages, instruction following, and safety refusals, run on every candidate checkpoint.

## Diagram

```text
  base abilities:  [general] [maths] [code] [safety] [style]
                          \      SFT on narrow data      /
                           v                            v
  after tuning:    [general?] [maths?] [code?] [safety?] [narrow +++]
  forgetting = target slice up, untracked slices silently down
  defence: replay/general data mix, low LR, eval ALL slices pre/post
```

## Worked example
Hypothetical: fine-tuning a 7B assistant on 30,000 narrow JSON-extraction examples, 4 epochs, LR 2e-5 full fine-tune. Extraction accuracy hit 96%, but general benchmarks fell sharply: reasoning spot-check 62%→47%, refusal behaviour on disallowed requests dropped from 98% to 81% compliance, and non-English answers degraded visibly. Retraining with LoRA (r=16), 2 epochs, and 20% general instruction replay: extraction 95%, reasoning 60%, refusals 97%. One point of task accuracy bought back nearly all general capability — the right trade for a model users also chat with.

## Comparisons & trade-offs
| Mitigation | Forgetting reduction | Task quality cost | Complexity |
|---|---|---|---|
| Lower LR / fewer epochs | Moderate | Slight underfit risk | Trivial |
| LoRA instead of full FT | Large | Minimal for most tasks | Low |
| Replay general data | Large | Needs suitable data | Medium |
| KL / L2-SP / EWC penalties | Moderate–large | Tuning the penalty | Medium–high |
| Separate specialist model | Total (base untouched) | Routing complexity | Medium |

## Failure modes & traps
Evaluating only the target task and shipping a model that lost safety behaviour — the most dangerous forgetting because nobody notices until an incident. Assuming small data cannot cause forgetting; a few hundred examples at high LR for many epochs can distort style and refusals. Forgetting that is slice-specific: one language, one user group, long-context ability. Merging a LoRA trained aggressively and discovering the merged model forgot more than adapter evaluations suggested under different decoding. And sequential fine-tunes compounding: each team tunes the previous team's model, drifting further from base with no regression suite catching it.

## Interview follow-ups
**Q: Why does forgetting happen?** A: Shared weights; updates for the new distribution interfere with features encoding old skills, worse with high LR, many epochs, narrow data.
**Q: First mitigations?** A: LoRA, lower LR, fewer epochs, replay data, and a regression suite to verify — in roughly that order.
**Q: How do you measure it?** A: Frozen capability suite across reasoning, knowledge, languages, instruction following, and safety, compared base versus tuned with CIs.
**Q: When is forgetting acceptable?** A: Dedicated single-purpose deployment where lost skills are genuinely unused and safety behaviour is separately enforced.
**Q: EWC in one line?** A: Penalise movement of weights estimated important to previous tasks via Fisher information, letting unimportant weights adapt freely.

## Implementation notes
Decide upfront which capabilities the deployed model must retain and encode them as regression tests with tolerances, not aspirations. Keep the base model available for side-by-side comparison throughout development; forgetting is invisible without a reference. Prefer PEFT for assistant-style models and reserve full fine-tuning for dedicated specialists. If replay data is used, source it legally and match the base model's instruction style so replay does not teach a conflicting format. Checkpoint frequently and evaluate intermediate checkpoints — the best trade-off often sits before the final epoch, and checkpoint averaging can recover generality cheaply. Document known capability losses in the model card for downstream teams. In multi-team settings, enforce a rule that fine-tunes start from the approved base or an approved checkpoint with full lineage, preventing silent drift through chained tuning. Finally, re-run safety evaluations after every tuning change, however small; refusal behaviour is behaviour, and behaviour is what tuning changes.

## Cheat sheet
- Shared-weight interference; worse with high LR, epochs, narrow data.
- LoRA + modest LR + replay data is the standard defence.
- Regression suite: reasoning, knowledge, languages, refusals, formats.
- Safety forgetting is the dangerous kind — test it every time.
- Checkpoint early; best trade-off often precedes final epoch.
