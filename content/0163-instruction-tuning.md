---
title: Instruction tuning
group: TRACK C — AI Engineering (builder track)
order: 163
---
# Instruction tuning

## Definition
Instruction tuning is supervised fine-tuning of a pretrained base model on (instruction, response) pairs so it follows requests in the expected format instead of merely continuing text. A base model predicts plausible next tokens; an instruction-tuned model has learned the conversational contract — answer the question, respect the format, stop when done, refuse what policy forbids. It is the step that turned raw language models into assistants, typically followed by preference alignment to polish quality and safety.

## Intuition
Pretraining is reading the whole library; instruction tuning is learning how to behave at the reference desk. The knowledge was mostly already there — tuning teaches the model to deploy it on request, in the right shape, rather than rambling on in the style of whatever document the prompt resembles. This is why a modest amount of high-quality instruction data produces a qualitative jump that looks like new intelligence.

## How it works / Formal theory
Training minimises cross-entropy on response tokens only:

```text
loss = - sum over response tokens t of log P(token_t | instruction, response_<t)
```

Data mixes task families — question answering, summarisation, extraction, coding, reasoning with worked steps, multi-turn dialogue, refusals — formatted in a consistent chat template with role markers. Key hyperparameters: learning rate around 1e-5 to 2e-5 for full fine-tuning of mid-size models (lower than pretraining to avoid destroying knowledge), 2–3 epochs (more invites memorisation and overfitting to style), cosine decay, warmup, and packing multiple examples per sequence with attention separation where supported. Diversity matters more than raw count: the FLAN line of work showed tuning across many task types generalises to unseen instructions, while narrow tuning produces a specialist that fumbles anything off-script. Multi-turn data teaches context use; refusal data teaches boundaries — both are behaviours, learned from examples like any other.

## Diagram

```text
  base model (next-token)         instruction data (prompt, response)
        |                                    |
        +-----------> [SFT: loss on response tokens only]
                                  |
                                  v
                     instruction-following model
  loss = -sum log P(response token | instruction, prior response)
  prompt tokens masked: teach answering, not memorising questions
```

## Worked example
Hypothetical: turning a base 8B model into an internal IT-helpdesk assistant. Data: 18,000 pairs spanning password resets, software requests, troubleshooting dialogues, and 800 refusal/redirect examples for out-of-scope asks. Two epochs at learning rate 1e-5, completion-only loss. Held-out eval: instruction-following (format compliance) rose from 41% to 93%, answer accuracy on helpdesk questions from 58% to 81%, while a general knowledge spot-check dropped only 1 point — evidence the tuning taught behaviour without erasing knowledge. A third epoch added nothing but memorised phrasing, so training stopped at two.

## Comparisons & trade-offs
| Stage | Teaches | Data | Risk if skipped/overdone |
|---|---|---|---|
| Pretraining | Language, knowledge, reasoning substrate | Trillions of tokens | — (foundation) |
| Instruction tuning (SFT) | Following requests, format, dialogue | 10k–1M pairs | Base model rambles, ignores format |
| Preference alignment | Which good answer is better; safety | Ranked pairs / rewards | Helpful but occasionally unsafe or sycophantic |
| Over-tuning | Memorised style | Too many epochs | Forgetting, brittleness off-distribution |

## Failure modes & traps
Training on responses from a weaker teacher than the base model, capping quality at the teacher's level. Style over substance: fluent, confident, wrong answers rewarded by format-focused data. Catastrophic forgetting from excessive learning rate or epochs, visible as lost general ability. Template mismatch between training and serving — different role markers or stop tokens — causing rambling or premature stops in production despite good evals. Refusal overfitting: the model refuses benign requests resembling refusal examples. Data leakage of eval instructions into training, inflating scores. And single-turn-only data producing an assistant that loses context by turn three.

## Interview follow-ups
**Q: Base vs instruction-tuned model?** A: Same substrate; tuning teaches the request–response contract, format, stopping, and refusal behaviour via supervised pairs.
**Q: Why does small data cause a big jump?** A: Capabilities exist latently from pretraining; tuning aligns output distribution to assistant behaviour rather than teaching knowledge from scratch.
**Q: Typical hyperparameters?** A: LR ~1e-5–2e-5 full FT, 2–3 epochs, completion-only loss, cosine schedule; validate on held-out instruction-following and capability checks.
**Q: How do you avoid forgetting?** A: Modest LR/epochs, diverse data including general tasks, parameter-efficient methods, and regression evals on base capabilities.
**Q: Where does alignment fit after SFT?** A: SFT teaches acceptable behaviour; preference methods (DPO/RLHF) optimise among acceptable answers for helpfulness and safety.

## Implementation notes
Curate for diversity across task families, lengths, and difficulty, and include the awkward cases: ambiguous requests needing clarification, unanswerable questions, and requests to decline. Balance response lengths so the model does not learn that longer means better. Hold out eval sets per task family to see where tuning helped or hurt, and include a general-capability regression suite from the start. Use the exact serving chat template in training, including system-prompt variations so the model is robust to different system instructions rather than brittle to one. If using synthetic instructions, filter aggressively and mix in human-written seed examples to anchor style. Monitor training loss per task family; a family whose loss collapses early may be memorised templates, while one that never drops signals label noise. Finally, compare against simply prompting the base model with few-shot examples — for narrow internal tools that baseline is sometimes sufficient, and knowing when not to tune is part of the skill.

## Cheat sheet
- SFT on instruction–response pairs; loss on response tokens only.
- Teaches behaviour/format/refusal; knowledge comes from pretraining.
- LR ~1e-5–2e-5, 2–3 epochs, diverse task mix, exact serving template.
- Include clarification, unanswerable, and refusal examples.
- Eval per task family plus general-capability regression checks.
