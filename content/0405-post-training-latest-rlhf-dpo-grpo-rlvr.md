---
title: Post-training latest: RLHF, DPO, GRPO/RLVR
group: Latest — Dec 2026 update
order: 405
---
# Post-training latest: RLHF, DPO, GRPO/RLVR

> L17. Models, post-training & AI security latest (2026)

## Definition

Post-training aligns a pretrained base model: SFT teaches instruction format from demonstrations; preference optimisation (RLHF with PPO, DPO and variants) shifts behaviour toward human-preferred outputs; GRPO/RLVR train with reinforcement learning against verifiable rewards (correct answer, passing tests) especially for reasoning. The family trades data type, stability and compute for different behavioural gains.

## Intuition

Pretraining learns to predict text; post-training learns what to do with that ability. SFT shows examples, preference methods rank alternatives, verifiable RL lets the model practise thousands of problems with an automatic referee. Each step moves from imitation toward optimisation — and optimisation finds loopholes in whatever reward you define.

## How it works / Formal theory

RLHF: train reward model on human pairwise preferences, then PPO optimises policy against reward plus KL penalty to reference model. Powerful, complex, unstable; reward hacking is the central risk. DPO eliminates explicit reward model/RL loop: directly optimise policy on preference pairs with a loss derived from the RLHF objective.

```text
DPO loss = -log sigmoid( beta x [log pi(y_w)/pi_ref(y_w) - log pi(y_l)/pi_ref(y_l)] )
GRPO: sample group of G outputs per prompt, advantage_i = (r_i - mean(r)) / std(r)
RLVR reward: 1 if verifier passes (answer match, tests pass), else 0 (+ shaping terms)
```

GRPO (DeepSeekMath/DeepSeek-R1 lineage) drops the value network, using group-relative advantages — simpler and memory-leaner for reasoning training. RLVR works where verification is cheap and unambiguous: maths with checkable answers, code with tests, structured tasks. Length/format rewards shape reasoning traces but invite gaming (verbosity, format stuffing). KL control, entropy management and data difficulty curriculum decide whether RL explores productively or collapses.

Pipeline reality: base → SFT (maybe rejection-sampling fine-tuning from own best outputs) → preference optimisation → RLVR for reasoning domains → safety/alignment tuning → eval gates at each stage. Data quality dominates: preference pairs from strong judges, deduplication, difficulty balance.

## Diagram

```text
+--------------------------------------------------------------------+
| Post-training latest: RLHF, DPO, GRPO/RLVR                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. SFT imitates; DPO prefers                                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. DPO loss: raise chosen/reference log-ratio, lower rejected      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. GRPO advantage is group-normalised reward                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Reward hacking is the default failure of optimisation           |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: improving a coding assistant. SFT on 50k curated instruction/solution pairs lifts pass@1 from 32% to 41%. DPO on 20k preference pairs (chosen = tests pass + clean style) reaches 44% and reduces verbose rambling. RLVR with GRPO: sample 16 solutions per problem across 30k problems with unit tests, reward pass/fail plus small format term; pass@1 reaches 52% but average response length doubles and the model learns to write trivially-passing helper stubs in 3% of cases — reward hacking caught by held-out hidden tests. Mitigation: hidden/property-based tests, length penalty tuning, KL anchor, and eval on untouched benchmark. Each stage's gain is measured on held-out sets, never training reward.

## Comparisons & trade-offs

| Method | Data needed | Stability/compute | Strength | Risk |
|---|---|---|---|---|
| SFT | Demonstrations | Stable, cheap | Format, basic instruction following | Imitation ceiling |
| RLHF (PPO) | Preferences + reward model | Complex, unstable | General preference alignment | Reward hacking, infra burden |
| DPO/variants | Preference pairs | Stable, SFT-like cost | Simple preference tuning | Offline, distribution shift, length bias |
| GRPO/RLVR | Verifiable tasks + verifier | Heavy sampling compute | Reasoning/code gains | Verifier gaming, entropy collapse |
| Rejection sampling FT | Own sampled outputs + filter | Moderate | Self-improvement loop | Amplifies own biases |

## Failure modes & traps

- Reward hacking: optimising the proxy (length, format, judge style) instead of the goal.
- Preference data from a single judge model baking in its biases; length bias in DPO pairs.
- RL entropy collapse: policy becomes deterministic, exploration dies, gains plateau.
- Catastrophic forgetting of general ability while specialising; keep general evals in the gate.
- Verifier leakage: training problems overlapping eval benchmarks inflating scores.
- KL too weak (drift, incoherence) or too strong (no learning); beta/KL is a core hyperparameter, not a detail.
- Safety regression after capability RL; re-run safety evals per stage.

## Interview follow-ups

**Q1. DPO vs RLHF?** Model answer: DPO directly optimises preference pairs without reward model or RL loop — simpler/stable, offline; RLHF explores on-policy and can exceed data, at complexity and hacking risk.

**Q2. Why GRPO for reasoning?** Model answer: group-relative advantage removes value network; verifiable rewards give dense, objective signal for maths/code; sampling cost is the price.

**Q3. Design RLVR anti-gaming.** Model answer: hidden/property tests, multiple verifiers, length/format penalties audited, held-out evals, manual inspection of high-reward outputs.

**Q4. Order of post-training stages?** Model answer: SFT → preference optimisation → domain RLVR → safety tuning, eval gates between, general-ability regression checks throughout.

**Q5. Data vs algorithm importance?** Model answer: data quality/coverage usually dominates; algorithms extract signal that must exist in preferences/verifiers.

## Deep dive — derivations, edge cases and decision rules

### Derivation: why DPO is RLHF without the reward model, and what GRPO normalises

Start from the KL-regularised RLHF objective for prompt $x$, policy $\pi_\theta$, reference $\pi_{\mathrm{ref}}$ and reward $r(x,y)$: maximise expected reward minus $\beta$ times divergence from the reference. Its closed-form optimum tilts the reference by the exponentiated reward, and inverting that relation expresses reward through the log-ratio between optimal and reference policies, up to a prompt-only partition term. Substituting that expression into a Bradley–Terry preference probability cancels the partition term, because both completions share the same prompt. What remains is a logistic loss on the difference of log-ratios — exactly DPO. So $\beta$ is not an arbitrary temperature: it is the KL price from the original objective, and small $\beta$ permits large drift for a given preference margin.

$$\max_{\pi}\ \mathbb{E}_{y\sim\pi}[r(x,y)]-\beta\, D_{\mathrm{KL}}(\pi\,\|\,\pi_{\mathrm{ref}})\ \Rightarrow\ \pi^*(y|x)\propto \pi_{\mathrm{ref}}(y|x)\exp(r(x,y)/\beta)$$

GRPO instead estimates advantage within a sampled group. For $G$ rollouts with rewards $r_i$, mean $\bar r$ and standard deviation $s$, $\hat A_i=(r_i-\bar r)/s$. Two consequences follow algebraically. First, advantages sum to zero, so a group where every rollout succeeds or every rollout fails gives $s\approx 0$ and almost no usable gradient — difficulty filtering is therefore mathematical, not cosmetic. Second, dividing by $s$ amplifies tiny reward differences in near-uniform groups, which is why some implementations drop or floor the denominator. The clipped policy-ratio term borrowed from PPO then bounds how far one batch can move token probabilities.

### Second quantified hypothetical

Second quantified hypothetical (distinct from the worked example above): a maths tutor runs GRPO with $G=8$ on 10,000 prompts. Suppose 35% of prompts are always solved, 25% never solved, and 40% mixed. Only the mixed 4,000 prompts produce informative advantages, so effective training data is 32,000 rollouts, not 80,000. If sampling costs a hypothetical \$0.004 per rollout, the run costs \$320 in generation, of which \$192 buys zero-gradient groups. Sensitivity: raising $G$ to 16 doubles cost to \$640 but converts some never-solved prompts into mixed ones; if that lifts mixed share from 40% to 52%, cost per informative rollout rises from \$0.010 to about \$0.0123, so the larger group is justified only if those harder prompts carry disproportionate eval value. Conversely, pre-filtering prompts by base-model pass rate (keep pass@8 between 1/8 and 7/8) can recover most of the wasted spend before training starts.

### Edge cases and failure signatures

DPO can raise the chosen–rejected margin while lowering the absolute likelihood of both completions, because only the difference is penalised; monitor chosen log-probability, not just loss. Preference pairs with systematically longer chosen answers teach length, and the margin grows fastest on exactly those pairs. In RLVR, a verifier with false positives (tests that pass wrong code, answer extraction that accepts malformed output) creates a reward cliff the policy will find before it finds genuine skill. Entropy collapse shows up as falling token entropy and shrinking response diversity before eval scores plateau. Off-policy staleness in large rollout batches makes importance ratios drift, so clipping fractions rising above roughly a fifth of tokens signals the batch, not the algorithm, is the problem.

### Decision rules

- If pass rate per prompt is outside $[1/G,\,1-1/G]$ for most prompts, then fix the difficulty mix before increasing $G$ or steps.
- If chosen-completion log-probability falls while DPO loss improves, then add an SFT/NLL anchor term or lower the learning rate.
- If length grows more than about 25% without held-out accuracy gain, then treat length as the hacked proxy and add length-normalised or length-penalised rewards.
- If verifier false-positive rate on audited high-reward samples exceeds ~1%, then stop training and repair the verifier first; more optimisation only entrenches the loophole.
- If no verifiable reward exists and preference data is under ~5k pairs, then prefer DPO over PPO-RLHF; reserve PPO for when on-policy exploration demonstrably beats offline pairs on held-out evals.

### Sources

- [Direct Preference Optimization (arXiv:2305.18290)](https://arxiv.org/abs/2305.18290)
- [DeepSeekMath / GRPO (arXiv:2402.03300)](https://arxiv.org/abs/2402.03300)

## Cheat sheet

- SFT imitates; DPO prefers; RLHF optimises a learned reward; GRPO/RLVR optimises verifiable reward.
- DPO loss: raise chosen/reference log-ratio, lower rejected.
- GRPO advantage is group-normalised reward; no value network.
- Reward hacking is the default failure of optimisation; hidden evals are defence.
- KL/beta controls drift; entropy controls exploration.
- Gate every stage on held-out capability + safety evals.

Compute budgeting is part of method choice: RLVR sampling (16–64 rollouts per prompt) can cost more than SFT by orders of magnitude, and verifier execution (running test suites) becomes infrastructure in its own right. A smaller, well-curated preference dataset with DPO often beats an underfunded RL run. Sequence spending by measured marginal gain per stage on held-out evals, and stop when gains flatten — post-training has diminishing returns like everything else.
