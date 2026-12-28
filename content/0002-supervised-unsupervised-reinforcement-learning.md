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

## Deep dive — derivations, edge cases and decision rules

Each paradigm optimises a different functional, and the derivations expose their failure modes. Supervised learning minimises empirical risk $\hat R(f)=\frac1n\sum_i L(f(x_i),y_i)$ as a proxy for population risk $R(f)=\mathbb{E}_{(x,y)\sim\mathcal{D}}[L(f(x),y)]$; generalisation theory bounds the gap by model complexity over $\sqrt{n}$, which is why label count and label quality, not architecture tweaks, usually dominate. Unsupervised objectives have no $y$ to anchor them: k-means alternates assignment and centroid updates (Lloyd's algorithm), monotonically decreasing distortion $J=\sum_i\lVert x_i-\mu_{c(i)}\rVert^2$ but converging only to a local optimum that depends on initialisation and feature scaling. RL optimises return under a policy, and its core recursion is a contraction: the Bellman optimality operator satisfies $\lVert\mathcal{T}Q_1-\mathcal{T}Q_2\rVert_\infty\le\gamma\lVert Q_1-Q_2\rVert_\infty$, guaranteeing a unique fixed point $Q^*$ when $\gamma<1$:

$$Q^*(s,a)=\mathbb{E}\left[r+\gamma\max_{a'}Q^*(s',a')\right],\qquad \nabla_\theta J(\theta)=\mathbb{E}_{\pi_\theta}\left[\sum_t \nabla_\theta\log\pi_\theta(a_t\mid s_t)\,A_t\right]$$

The policy-gradient form shows why RL is high-variance: the gradient is an expectation over trajectories the current policy itself generates, so the data distribution moves as $\theta$ moves, breaking the i.i.d. assumption supervised learning relies on. Advantage estimates $A_t$ (return minus a value baseline) reduce variance without biasing the gradient, and PPO additionally clips the probability ratio $\pi_\theta/\pi_{\theta_{old}}$ to keep updates inside a trust region. Self-supervised learning sits between: masking or next-token prediction converts unlabelled data into supervised pairs, inheriting supervised machinery while the "labels" are free but only as meaningful as the pretext task.

Hypothetical sensitivity analysis: a collections team tests a contextual bandit choosing among 4 contact channels for 50,000 accounts/month, with reward = recovered amount minus contact cost. Pure exploitation of the historically best channel (SMS) yields a hypothetical mean reward of \$11.20/account. An $\varepsilon$-greedy policy with $\varepsilon=0.10$ explores 5,000 accounts/month on inferior channels averaging \$7.50, an exploration cost near $5{,}000\times(11.20-7.50)=\$18{,}500$/month. That cost is rational only if exploration identifies a better channel for a segment: if it finds that email beats SMS by \$3 for 20% of accounts, the gain is $10{,}000\times3=\$30{,}000$/month thereafter, paying back in under a month. Sensitivity to $\gamma$ is analogous in full RL: $\gamma=0.9$ values rewards about 10 steps out ($1/(1-\gamma)$), $\gamma=0.99$ about 100 steps, so mis-setting $\gamma$ silently redefines the business objective's horizon.

Edge cases: unsupervised clusters can be perfectly stable yet commercially meaningless (clustering on customer ID parity would be stable). Supervised models inherit historical policy bias — repayment labels exist only for approved borrowers, so the model learns $P(\text{default}\mid x,\text{approved})$, not $P(\text{default}\mid x)$. RL reward hacking is structural, not a bug: maximising clicks, session length, or recovered amount without constraints on complaints, churn, or fairness will find the cheapest way to inflate the proxy. Offline RL from logged data suffers distribution shift when the new policy chooses actions the logger rarely took; importance weights $\pi(a\mid s)/\mu(a\mid s)$ explode in variance. Semi-supervised pseudo-labelling can amplify its own errors, confidently labelling the majority class and erasing rare classes.

Decision rules: (1) Labels available, decision one-shot, feedback not action-dependent → supervised; spend first on label quality. (2) No labels but a downstream decision exists → unsupervised for discovery, validated only by downstream lift in an experiment. (3) Actions affect future state or the value of information is real → bandit first; graduate to full RL only with a simulator or tightly bounded exploration, logged propensities, and guardrail metrics that can halt the policy. (4) If exploration on real users could cause harm, regulatory exposure, or irreversible loss, constrain the action set before optimising anything. (5) Always write the reward or label definition as a product specification and review it for gameability before training.

### Sources
- Sutton and Barto, "Reinforcement Learning: An Introduction", 2nd edition: http://incompleteideas.net/book/the-book-2nd.html
- Schulman et al., "Proximal Policy Optimization Algorithms": https://arxiv.org/abs/1707.06347

## Cheat sheet
- Supervised: (x,y) pairs, empirical-risk minimisation. Unsupervised: structure in x. RL: π(a|s), maximise E[Σγᵗrₜ].
- Self-supervised = manufactured labels; powers pretraining.
- Bandits are the deployable slice of RL for most product decisions; log propensities.
- Reward specification is product design; expect hacking, add constraints/KL.
- No ground truth → validate unsupervised work downstream, never by eyeballing clusters.
