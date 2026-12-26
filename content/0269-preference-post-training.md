---
title: Preference/post-training
group: Latest — Dec 2026 update
order: 269
---
# Preference/post-training

> L6. Models, post-training & inference (2026)

## Definition
Preference post-training shapes a supervised model using comparisons — this response is better than that one — rather than only demonstrations. RLHF trains a reward model on human preferences and optimises the policy against it with reinforcement learning (classically PPO). DPO (Direct Preference Optimisation) skips the reward model and optimises directly on preference pairs. GRPO and RLVR use group-relative advantages and verifiable rewards (tests pass, answer matches) for reasoning tasks. Distillation transfers a frontier teacher's behaviour into a smaller student, often via synthetic data pipelines.

## Intuition
SFT shows the model examples of good work; preference training gives it a taste judgement — given two drafts, prefer the clearer, safer, more accurate one. DPO is like learning taste directly from ranked pairs without first training a separate critic. Verifiable rewards are the strictest teacher: the code either passes the tests or it does not, so there is nothing to flatter or game except the test itself. Distillation is apprenticeship: the student practises on the master's worked solutions until a cheaper model handles routine work.

## How it works
RLHF pipeline: collect ranked responses, train reward model r(x,y), then optimise policy with a KL penalty to a reference model so it does not drift into degenerate reward-hacking text. DPO derives a closed-form objective from the same KL-constrained problem:

```
L_DPO = -log sigmoid( beta * [ log(pi(y_w|x)/pi_ref(y_w|x))
                              - log(pi(y_l|x)/pi_ref(y_l|x)) ] )
beta ~ 0.1-0.5 controls deviation from reference; y_w chosen, y_l rejected
```

GRPO samples a group of G responses per prompt, scores each, and uses advantage = (reward - group mean)/group std, removing the value network PPO needs. RLVR rewards are programmatic: unit tests, exact-match maths, schema validity, tool-call success. Reward design is the engineering core: combine outcome reward, format reward, and penalties for length or unsafe content, then audit for hacking (verbose padding, sycophancy, refusing everything to stay safe). Synthetic data pipelines generate prompts, sample teacher or self responses, filter by verifier or judge, deduplicate, and mix with human data; provenance and licence of teacher outputs must be checked. Preference data quality beats quantity: clear, diverse, on-policy pairs (sampled from the current model) teach more than stale off-policy pairs.

## Diagram

```text
  preference post-training:
  SFT model --> [sample pairs] --> [preference labels human/AI]
        --> RLHF (reward model + RL) | DPO (direct) | RFT
            (verified traces -> SFT) | rejection sampling
        --> aligned model, KL-anchored; eval helpfulness AND
            over-refusal, sycophancy, format drift
```

## Worked example (hypothetical)
Hypothetical: a coding assistant whose SFT model passes 41% of held-out tasks. The team builds 8,000 prompts with unit tests, samples 8 solutions each at temperature 1.0, and runs GRPO with reward = tests passed fraction minus 0.1 if output exceeds a length cap. After training, pass rate rises to 52% on held-out tasks, but average response length grows 35% and a style slice (explanation quality) drops. They add a small DPO stage on 3,000 human-ranked explanation pairs with beta 0.3, recovering style while keeping 51% pass rate. Total compute is dominated by sampling, not gradient steps — a budgeting fact interviewers love. A distilled 3B student trained on verified teacher solutions reaches 38% at one-tenth the serving cost, suitable for autocomplete-tier traffic.

Operationally, budget for data operations as much as compute: preference labelling needs rubrics, annotator training, agreement measurement and adjudication, and online methods need fresh on-policy samples each round. Track a small set of untouched human-rated prompts throughout training; if reward rises while those ratings fall, stop and inspect samples before spending more. Also record data provenance for every pair, because preference datasets reused across model generations can silently encode outdated policy.

## Comparisons & trade-offs
| Method | Signal needed | Infrastructure | Strength | Weakness |
|---|---|---|---|---|
| RLHF/PPO | Human rankings + reward model | Heaviest: 4 models in memory | Flexible reward shaping | Unstable, reward hacking |
| DPO | Preference pairs | Light: policy + reference | Simple, stable | Off-policy pairs go stale |
| GRPO/RLVR | Verifier/tests | Sampling-heavy | Objective, strong for reasoning/code | Only where verification exists |
| Distillation | Teacher outputs | Data pipeline + SFT | Cheap student, fast serving | Inherits teacher errors/licence limits |

## Failure modes & traps
Reward hacking: the model finds a loophole — length, flattery, formatting tricks — that scores well without being better. Over-optimisation past the point where the reward model generalises (Goodhart's law), visible as rising reward and falling human ratings. Preference data encoding annotator biases, then scaling them. Synthetic-data collapse: training repeatedly on unfiltered model output narrows diversity and amplifies errors. Forgetting safety slices while optimising helpfulness. Evaluating with the same judge/reward used in training, guaranteeing inflated scores.

## Interview follow-ups
**Q: DPO vs RLHF — when each?** A: DPO for simplicity and stability with good pairs; RLHF/online RL when you need exploration beyond existing pairs or a reusable reward model for best-of-n selection.
**Q: What is RLVR and where does it fail?** A: RL with programmatic rewards (tests, exact answers); fails where quality is subjective or the verifier is gameable/incomplete.
**Q: How do you stop reward hacking?** A: KL penalty, held-out human evaluation, reward ensembles, length controls, adversarial audits, and stopping when human scores diverge from reward.
**Q: Why distil instead of just prompting the small model?** A: Distillation bakes teacher procedure into weights, cutting latency and per-request cost and improving format reliability beyond few-shot prompting.
**Q: What makes preference data good?** A: On-policy, diverse prompts, clear quality gaps, consistent rubric, inter-rater agreement measured, hard negatives rather than obviously bad rejects.

## Cheat sheet
- DPO loss uses log-ratios vs reference; beta 0.1–0.5 trades drift vs learning.
- GRPO advantage is group-normalised reward; no value network needed.
- RLVR = verifiable reward (tests/exact match); sampling dominates compute.
- Watch reward vs human score divergence = over-optimisation alarm.
- Distillation: verified teacher traces → SFT student; check licence/provenance.
