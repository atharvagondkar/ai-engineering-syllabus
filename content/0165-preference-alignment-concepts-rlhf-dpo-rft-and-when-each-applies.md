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

## Deep dive — derivations, edge cases and decision rules

**Mechanism and derivation.** All three methods optimise some version of reward minus a KL leash to the reference policy. Maximising $\mathbb{E}_{y\sim\pi}[r(x,y)] - \beta\, D_{\mathrm{KL}}(\pi \,\|\, \pi_{\mathrm{ref}})$ has the closed-form optimum $\pi^{*}(y\mid x) \propto \pi_{\mathrm{ref}}(y\mid x)\exp(r(x,y)/\beta)$, so reward can be read back from the policy as $r = \beta \log \frac{\pi}{\pi_{\mathrm{ref}}} + \text{const}$. DPO substitutes that expression into the Bradley–Terry preference model $P(y_w \succ y_l) = \sigma(r_w - r_l)$, eliminating the reward model. The parameter $\beta$ is therefore not a mere loss weight: it sets the exchange rate between reward and drift. Small $\beta$ says reward is cheap to chase and permits large KL movement; large $\beta$ keeps the policy near the reference. RFT attacks the same objective by rejection: sampling $k$ candidates with per-sample success probability $p$ yields at least one verified success with probability $1-(1-p)^k$, then SFT on winners raises $p$ for the next round.

$$\pi^{*}(y\mid x) \propto \pi_{\mathrm{ref}}(y\mid x)\, e^{r(x,y)/\beta}, \qquad \mathcal{L}_{\mathrm{DPO}} = -\log \sigma\!\left(\beta \log \frac{\pi(y_w)}{\pi_{\mathrm{ref}}(y_w)} - \beta \log \frac{\pi(y_l)}{\pi_{\mathrm{ref}}(y_l)}\right)$$

**Second worked example (hypothetical).** A coding assistant solves 10% of target problems per sample. RFT with $k=16$ samples per prompt finds a verified solution for $1-0.9^{16} \approx 81.5\%$ of prompts, giving a large training set from one round. Sensitivity: on harder problems with $p=0.02$, coverage collapses to $1-0.98^{16} \approx 27.6\%$, and doubling to $k=32$ only reaches 47.6% while doubling generation cost — hard prompts need hints, decomposition, or a stronger teacher, not just more samples. For a DPO run on tone, suppose the learned log-ratio margin between preferred and rejected answers reaches 4.0. At $\beta=0.1$ the implicit preference probability is $\sigma(0.4)\approx0.60$, a gentle shift; at $\beta=0.3$ the same margin implies $\sigma(1.2)\approx0.77$, but reaching that margin under stronger anchoring requires more optimisation pressure and risks overfitting pair quirks.

**Edge cases and failure modes.** DPO can reduce the likelihood of both preferred and rejected answers, with the rejected falling faster — the margin improves while absolute quality decays, visible as rising perplexity on held-out good text. Preference pairs differing mainly in length teach length. Annotators preferring confident tone teach sycophancy and overclaiming. Off-policy pairs from an old checkpoint stop being informative once the model surpasses both answers. RFT verifiers get gamed: tests passed by hardcoding, proofs with skipped steps the checker misses. RLHF reward models extrapolate badly off-distribution, awarding extreme scores to degenerate text the policy then finds.

**Decision rules.** Choose RFT when a trustworthy verifier exists and per-sample success $p$ is at least a few percent; choose DPO for tone, format preference, and refusal calibration with 5,000+ clean pairs; reserve PPO-style RLHF for cases needing online exploration beyond any static pair set, with budget for its instability. Start DPO at $\beta=0.1$, one epoch, and monitor KL drift, chosen-answer log-probability, length, and a capability suite — stop if chosen log-probability falls steadily. Refresh preference data from the current policy each round. Require human win-rate, not reward score, as the ship criterion, with length reported beside it.

**Evaluation note.** Preference win-rate is the easiest metric to fool, including by accident. Report it alongside answer length, refusal rate on benign prompts, factual accuracy on a frozen set, and calibration of confidence language, all sliced by prompt category. Use annotators who did not create the training pairs for the ship decision, and include adversarial prompts designed to elicit sycophancy, verbosity, and over-hedging. If win-rate rises while accuracy or benign-refusal worsens, the method optimised the judge, not the product. This divergence check is the practical early-warning system for reward hacking, and it works for RLHF, DPO, and RFT alike because each can exploit its own signal.

### Sources
- Rafailov et al., Direct Preference Optimization: https://arxiv.org/abs/2305.18290
- Ouyang et al., Training Language Models to Follow Instructions with Human Feedback: https://arxiv.org/abs/2203.02155

## Cheat sheet
- RLHF: reward model + PPO + KL anchor; powerful, heavy, hackable.
- DPO: direct pair loss, β controls drift; simple and stable.
- RFT: sample, verify, fine-tune on winners; best where verifiable.
- Watch length gaming, sycophancy, annotator bias.
- Human win-rate + capability regressions, never reward score alone.
