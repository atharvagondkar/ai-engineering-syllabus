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

## Cheat sheet

- SFT imitates; DPO prefers; RLHF optimises a learned reward; GRPO/RLVR optimises verifiable reward.
- DPO loss: raise chosen/reference log-ratio, lower rejected.
- GRPO advantage is group-normalised reward; no value network.
- Reward hacking is the default failure of optimisation; hidden evals are defence.
- KL/beta controls drift; entropy controls exploration.
- Gate every stage on held-out capability + safety evals.

Compute budgeting is part of method choice: RLVR sampling (16–64 rollouts per prompt) can cost more than SFT by orders of magnitude, and verifier execution (running test suites) becomes infrastructure in its own right. A smaller, well-curated preference dataset with DPO often beats an underfunded RL run. Sequence spending by measured marginal gain per stage on held-out evals, and stop when gains flatten — post-training has diminishing returns like everything else.
