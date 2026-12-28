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

## Deep dive — derivations, edge cases and decision rules

### From KL-constrained reward to a pair loss

Preference optimisation begins with a tension: increase expected reward while staying close to a reference policy. The KL penalty coefficient $\beta$ prices deviation from that reference. Solving the constrained objective gives an optimal policy whose log-ratio against the reference is proportional to reward, up to a prompt-dependent normalising term. DPO substitutes that relationship into a Bradley–Terry preference model, causing the normalising term to cancel between chosen and rejected responses for the same prompt.

$$
\pi^{*}(y\mid x)\propto \pi_{\mathrm{ref}}(y\mid x)\exp\left(\frac{r(x,y)}{\beta}\right), \qquad \mathcal{L}_{\mathrm{DPO}}=-\log \sigma\left(\beta \Delta_{\log}\right)
$$

Here $\Delta_{\log}$ is the chosen-minus-rejected difference in log-ratios against the reference. Small $\beta$ permits larger movement for a given reward signal but can also amplify noisy pairs; large $\beta$ anchors the policy and requires stronger evidence to move. GRPO takes a different route for verifiable tasks: sample a group, score each completion, and normalise rewards within the group to form advantages. That removes a separate value network, yet group composition becomes crucial. If every sample fails, advantages carry little signal; if every sample succeeds, there is nothing to prefer. Curriculum difficulty therefore controls gradient information.

### A second, quantified scenario

Suppose a preference pair has chosen log-ratio $0.18$ and rejected log-ratio $-0.12$, so $\Delta_{\log}=0.30$. With $\beta=0.1$, the DPO argument is $0.03$, sigmoid is about $0.5075$, and loss is roughly $0.678$. With $\beta=0.3$, the argument becomes $0.09$, sigmoid about $0.5225$, and loss about $0.649$. The gradient scale includes $\beta(1-\sigma(\beta\Delta_{\log}))$, approximately $0.049$ in the first case and $0.143$ in the second, so the larger beta produces a stronger update for this pair despite anchoring more tightly in the underlying objective. Sensitivity to label noise is equally important. If $20\%$ of pair labels are flipped at random, the expected signed margin is attenuated by a factor $1-2(0.20)=0.60$. A dataset of 24,000 noisy pairs may therefore teach less cleanly than 12,000 carefully adjudicated pairs, especially when flips concentrate on subtle safety or style distinctions rather than random easy cases.

### Reward pathologies and stale taste

Models can exploit length, confident formatting, flattery, or refusal patterns that correlate with annotator approval. Preference pairs collected from an older policy become off-policy as training proceeds; the current model may already avoid the rejected behaviour or may have developed new failure modes absent from the data. Verifiable rewards can be gamed through hard-coded test answers, brittle exact-match tricks, or code that passes visible tests while violating intent. Distillation inherits teacher blind spots and may breach teacher terms if outputs are used to train a competing student. Human preference itself can encode demographic, linguistic, or cultural bias. Optimising helpfulness without tracking over-refusal and sycophancy produces a model that feels agreeable while becoming less truthful. Evaluating with the same reward model or judge used for training closes the loop and manufactures progress.

### Rules for stopping, mixing and validating

- If reward or pair accuracy rises while untouched human ratings fall for two consecutive checkpoints, then stop and audit samples for hacking before training further.
- If label agreement is below $\kappa=0.60$ on a preference criterion, then adjudicate or simplify the rubric before scaling pair collection.
- If chosen responses are systematically longer than rejected ones by over $20\%$, then length-match or penalise verbosity and remeasure preference gains.
- If GRPO groups are almost all successes or all failures, then adjust prompt difficulty so groups contain informative reward variance.
- If KL drift, refusal rate, or response length moves outside preset bounds, then roll back to the prior checkpoint even when benchmark reward improves.

### Sources

- [Direct Preference Optimization: Your Language Model is Secretly a Reward Model](https://arxiv.org/abs/2305.18290)
- [DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models](https://arxiv.org/abs/2402.03300)

## Cheat sheet
- DPO loss uses log-ratios vs reference; beta 0.1–0.5 trades drift vs learning.
- GRPO advantage is group-normalised reward; no value network needed.
- RLVR = verifiable reward (tests/exact match); sampling dominates compute.
- Watch reward vs human score divergence = over-optimisation alarm.
- Distillation: verified teacher traces → SFT student; check licence/provenance.
