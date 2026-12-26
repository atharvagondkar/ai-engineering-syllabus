---
title: Preference alignment concepts (RLHF, DPO, RFT) and when each applies
group: TRACK C — AI Engineering (builder track)
order: 165
---
# Preference alignment concepts (RLHF, DPO, RFT) and when each applies

## Definition
Preference alignment optimises a model toward outputs humans prefer, beyond what supervised examples specify. RLHF trains a reward model on human rankings, then uses reinforcement learning (typically PPO) to maximise reward with a KL penalty anchoring to the SFT model. DPO skips the reward model, optimising directly on preferred/rejected pairs with a classification-style loss. RFT (rejection fine-tuning, also called RFT/RAFT-style sampling) generates many samples, keeps those passing a verifier or reward threshold, and fine-tunes on the winners. They differ in infrastructure, data needs, and failure modes.

## Intuition
SFT teaches "answers like these". Preference methods teach "this answer rather than that one" — the difference between a textbook and a coach reviewing game tape. Ranking is easier for humans than writing ideal responses, and pairwise signal captures qualities hard to specify as rules: tone, caution, when to ask a clarifying question. The risk is teaching the model to please the judge rather than be correct — reward hacking in its many costumes.

## How it works / Formal theory
RLHF: collect comparisons, train reward model r(x,y), then optimise policy π with objective E[r] − β·KL(π ‖ π_SFT). The KL term prevents drift into degenerate reward-maximising text. DPO derives a closed form: the optimal policy implicitly defines a reward, giving a loss on pairs (y_w preferred, y_l rejected):

```text
L_DPO = -log σ( β [ log π(y_w)/π_ref(y_w) - log π(y_l)/π_ref(y_l) ] )
```

β (often 0.1–0.5) controls deviation from the reference. DPO needs only pairs and a reference model — no RL loop, no reward model serving. RFT: sample k responses per prompt at temperature, score with a verifier (unit tests, exact match, reward model), fine-tune on the best; iterate. RFT shines where verification is cheap and objective — maths, code — and is essentially self-distillation of the model's own successes.

## Diagram

```text
  SFT model --> [sample pairs] --> [human/AI preference labels]
        |                                   |
        |        RLHF: reward model + PPO   |   DPO: direct loss
        +---------------> [preference optimisation] <-----------+
                                  |
                                  v
                     aligned model (KL-anchored to reference)
  RFT: sample many, keep verified-correct traces, SFT on them
```

## Worked example
Hypothetical: aligning a support assistant that was accurate but verbose and occasionally overconfident. Annotators ranked pairs on 12,000 prompts. DPO with β=0.1 for one epoch: human win-rate versus the SFT model 63%, average length down 22%, escalation-appropriateness up. An RLHF variant scored marginally higher on the reward model but showed length gaming and cost five times more to run and stabilise. For the code-generation feature, RFT with unit-test verification lifted pass@1 from 41% to 52% over two rounds, because the verifier could not be sweet-talked.

## Comparisons & trade-offs
| Method | Data needed | Infra | Strength | Weakness |
|---|---|---|---|---|
| RLHF (PPO) | Rankings + reward model | Highest; RL loop, 4 models | Explores beyond dataset | Instability, reward hacking |
| DPO | Preference pairs | Low; supervised-style | Stable, simple, reproducible | Offline; limited by pair coverage |
| RFT | Prompts + verifier | Sampling compute | Objective gains where verifiable | Only as good as verifier |
| SFT only | Demonstrations | Lowest | Predictable | No comparative signal |

## Failure modes & traps
Reward hacking: verbosity, sycophancy, confident formatting, or hedging that the reward model mistakes for quality — Goodhart's law with gradients. Preference data encoding annotator biases, including preferring agreeable wrong answers. DPO overfitting pairs, degrading general capability, especially with many epochs or tiny β. Distribution shift: pairs collected from the SFT model become off-policy as the model improves; iterate with fresh samples. Verifier gaming in RFT — code that passes tests by hardcoding. Alignment tax: safety tuning that makes the model refuse benign requests or lose reasoning sharpness, unmeasured because evals only track preference win-rate.

## Interview follow-ups
**Q: DPO vs RLHF — why did DPO spread?** A: Similar quality on many tasks with supervised-learning simplicity: no reward model, no RL instability, easier reproduction.
**Q: What does β do in DPO?** A: Scales implicit reward and KL anchoring; small β allows larger deviation from reference, risking degeneration.
**Q: When is RFT the right choice?** A: Verifiable domains — code with tests, maths with checkers — where sampling plus filtering gives objective signal.
**Q: How do you detect reward hacking?** A: Hold out human evaluation, watch length and style metrics, adversarial prompts, and divergence between reward score and human win-rate.
**Q: Where do preference pairs come from?** A: Human ranking, AI feedback with a judge model, or implicit signals — each with bias and quality trade-offs to audit.

## Implementation notes
Invest in preference data quality: clear ranking guidelines, annotator agreement measurement, and pairs where responses genuinely differ in the target quality rather than length alone. Length-normalise or control for length in analysis, since every method here can learn "longer is better" if annotators reward it. Keep a frozen human-eval set and capability regression suite; preference win-rate alone will happily trade away accuracy. Iterate in rounds: generate from the current model, collect fresh preferences, retrain — one giant offline run ages quickly. For DPO, monitor the implicit reward margin and KL drift during training, and stop before overfitting flattens general performance. Document data provenance and annotator instructions; alignment choices are product and policy decisions that will be questioned later. Finally, match method to problem: format problems need SFT, verifiable skills need RFT, tone and judgement need preferences — reaching for RLHF by default is usually over-engineering.

## Cheat sheet
- RLHF: reward model + PPO + KL anchor; powerful, heavy, hackable.
- DPO: direct pair loss, β controls drift; simple and stable.
- RFT: sample, verify, fine-tune on winners; best where verifiable.
- Watch length gaming, sycophancy, annotator bias.
- Human win-rate + capability regressions, never reward score alone.
