---
title: Supervised/unsupervised/reinforcement learning
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 2
---
# Supervised/unsupervised/reinforcement learning

> B1. AI/ML foundations [P0/L2]

## Definition
Supervised learning fits f(x)→y from labelled pairs (x_i, y_i). Unsupervised learning finds structure in unlabelled x alone: clusters, densities, low-dimensional representations. Reinforcement learning (RL) learns a policy π(a|s) from sequential interaction, maximising cumulative discounted reward. Self-supervised learning — predicting masked tokens, next tokens, or augmented views — is the bridge: labels are manufactured from the data itself, which is how foundation models are pretrained.

## Intuition
Supervised is learning with an answer key; unsupervised is sorting a box of photos with no captions; RL is learning chess by playing, where feedback is delayed and your own actions change what you see next. The practical question is always: where does the signal come from, how expensive is it, and how delayed? Labels cost money and time; structure is free but ambiguous; reward is cheap to state and hard to optimise without side effects.

## How it works / Formal theory
Supervised: minimise empirical risk, (1/n)Σ L(f(x_i),y_i), with cross-entropy for classification and squared/absolute error for regression. Unsupervised objectives include k-means distortion Σ_i ||x_i − μ_{c(i)}||², Gaussian-mixture likelihood, PCA variance maximisation, and autoencoder reconstruction ||x − D(E(x))||². RL formalises a Markov decision process (S, A, P, R, γ) and optimises:

```
J(π) = E[ Σ_t γ^t r_t ],   0 ≤ γ < 1
Q(s,a) = E[ r + γ max_a' Q(s',a') ]   (Bellman optimality)
```

Policy-gradient methods (PPO, used in RLHF) update π directly using advantage estimates; value methods (Q-learning, DQN) learn Q. Key RL difficulties: exploration vs exploitation, credit assignment over long horizons, non-stationarity as the policy shifts the data distribution, and reward hacking — optimising the stated reward rather than the intended goal. Semi-supervised and weakly supervised variants mix small labelled sets with large unlabelled corpora via pseudo-labelling or consistency regularisation.

## Diagram

```text
+------------------------------+
| Learning signal              |
+------------------------------+
                |
                v
+- [Supervised: labels]
+- [Unsupervised: structure]
+- [RL: reward over time]
`- [Self-supervised: data labels]
```

## Worked example
Hypothetical: a lender wants early-warning signals for default. Supervised: train on 200,000 loans with 12-month default labels; gradient boosting reaches AUC 0.78. Unsupervised: cluster 2M customers on transaction behaviour into 40 segments; two segments show 3× baseline delinquency and become features/review queues — useful, but cluster quality has no ground truth, so validation is downstream lift, not cluster purity. RL: dynamically choosing collections contact timing/channel is sequential with delayed reward (recovered amount minus contact cost); a contextual bandit — RL's single-step cousin — is usually the right scope, because full RL needs safe exploration on real customers, which is ethically and commercially constrained. Choosing bandit over full RL is the engineering judgement interviewers look for.

Three engineering consequences follow from the signal source. First, data pipelines differ: supervised systems need label joins with maturity windows; unsupervised systems need representative sampling and scaling discipline; bandit/RL systems need action logging with propensities and context snapshots, because without them offline policy evaluation is impossible. Second, iteration speed differs: supervised error analysis can pinpoint failing slices within hours, unsupervised quality only reveals itself through downstream experiments over weeks, and RL improvements require either a trustworthy simulator or carefully bounded live exploration. Third, risk posture differs. A supervised model errs passively; an exploring policy actively tries actions on real users, so constraints, guardrails, and kill switches are part of the algorithm design, not operational afterthoughts. A useful hybrid pattern is supervised warm-start plus bandit refinement: train a model on historical outcomes to rank actions, then let a contextual bandit explore within a safe shortlist, logging every propensity. Another hybrid is unsupervised pretraining followed by supervised fine-tuning on a small labelled set — the standard recipe when labels are scarce but raw data is abundant, from medical imaging to transaction embeddings. Choosing among these is rarely about fashion; it is about which signal you can obtain honestly, at what delay, and with what downside when exploration or mislabelling goes wrong.

## Comparisons & trade-offs
| Aspect | Supervised | Unsupervised | Reinforcement / bandits |
|---|---|---|---|
| Signal | Labels per example | Structure in x | Reward after actions |
| Feedback delay | Label delay only | None | Steps to months |
| Evaluation | Holdout metrics | Downstream lift, stability | Online A/B, off-policy estimates |
| Main cost | Labelling, label quality | Interpretation, validation | Exploration risk, simulation |
| Typical uses | Fraud, credit, churn | Segmentation, anomaly, embeddings | Ranking, pricing, dialogue, RLHF |
| Characteristic failure | Leakage, label bias | Meaningless clusters | Reward hacking, unsafe exploration |

## Failure modes & traps
Treating cluster IDs as truth ("segment 7 is risky") without downstream validation; training supervised models on labels that encode historical policy (only approved applicants have repayment labels — reject inference); reaching for RL when a supervised model plus rules suffices; specifying reward that is gameable (maximise engagement → outrage); ignoring that RL/bandit logging must record action propensities for off-policy evaluation, otherwise you cannot estimate a new policy from old data. Also: self-supervised pretraining is not "unsupervised magic" — the pretext task shapes what representations learn.

## Interview follow-ups
**Q1. When would you choose unsupervised over supervised?** No labels, labels too delayed/expensive, or the goal is discovery (new fraud patterns, segmentation). Validate by downstream task lift.
**Q2. Bandit vs full RL?** Bandit: one decision, immediate reward, no state transition to model. Full RL when actions change future state materially (inventory, dialogue, control).
**Q3. How does RLHF use RL?** Reward model trained from human preferences; policy optimised with PPO-style updates plus KL penalty to the reference model to prevent degeneration.
**Q4. Biggest supervised-learning risk in credit?** Selection bias in labels — outcomes observed only for approved applicants — plus label delay (12-month window) making recent data unusable or censored.
**Q5. Evaluate a clustering?** Stability under resampling, silhouette/Davies–Bouldin as sanity checks, but decisively: does acting on clusters improve a measured outcome?

## Cheat sheet
- Supervised: (x,y) pairs, empirical-risk minimisation. Unsupervised: structure in x. RL: π(a|s), maximise E[Σγᵗrₜ].
- Self-supervised = manufactured labels; powers pretraining.
- Bandits are the deployable slice of RL for most product decisions; log propensities.
- Reward specification is product design; expect hacking, add constraints/KL.
- No ground truth → validate unsupervised work downstream, never by eyeballing clusters.
