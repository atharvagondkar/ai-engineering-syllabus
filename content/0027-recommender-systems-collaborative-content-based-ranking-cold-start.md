---
title: Recommender systems (collaborative/content-based, ranking, cold start)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 27
---
# Recommender systems (collaborative/content-based, ranking, cold start)

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition
Recommender systems predict which items a user will value and rank them accordingly. Collaborative filtering learns from user–item interaction patterns; content-based filtering matches item attributes to user preferences; hybrid systems combine both, typically as retrieval (candidate generation) followed by ranking, then re-ranking for diversity/business rules. Cold start is the absence of history for new users or items.

## Intuition
Collaborative: "users like you liked this" — no need to understand the item. Content-based: "you liked spicy food, this is spicy" — no need for other users. Production systems layer them: retrieve hundreds of candidates from multiple sources (collaborative, content, popularity, recency), rank with a rich model, re-rank for diversity/freshness/constraints, and log everything for the next training round.

## How it works / Formal theory
Matrix factorisation: R ≈ U·Vᵀ, user/item embeddings dimension 32–256, trained with implicit-feedback losses (BPR pairwise, sampled softmax) since clicks/views are positive-only signals. Two-tower models: user tower and item tower produce embeddings, score = dot product, enabling ANN retrieval over millions of items in milliseconds. Ranking model: gradient boosting or deep net over user/item/context features, optimising CTR/conversion/watch-time with position-bias correction. Metrics:
```
Recall@k, NDCG@k (offline retrieval/ranking quality)
CTR, conversion, watch time, retention (online outcomes)
Coverage, diversity, novelty, serendipity (catalogue/ecosystem health)
```
Feedback loops: recommendations shape clicks, clicks train next model — popularity amplification and filter bubbles unless exploration (epsilon-greedy, bandits, randomised slots) injects unbiased data. Position bias: items shown higher get more clicks regardless of relevance; log positions/propensities, correct via IPS or position-as-feature training with position removed at serving. Cold start: new user → onboarding preferences, popularity, contextual signals; new item → content embeddings, metadata, exploration budget; hybrid towers let content features bootstrap item vectors.

Multi-objective ranking balances relevance, revenue, diversity, fairness to creators/sellers, and policy constraints; scalarisation weights are product decisions, monitored via guardrail metrics per objective.

## Diagram

```text
+------------------------------+
| User + item signals          |
+------------------------------+
                |
                v
+------------------------------+
| Candidate retrieval          |
+------------------------------+
                |
                v
+------------------------------+
| Ranking model                |
+------------------------------+
                |
                v
+------------------------------+
| Diversity / business rules   |
+------------------------------+
                |
                v
+------------------------------+
| Slate shown, feedback logged |
+------------------------------+
```

## Worked example
Hypothetical: commerce app, 5M users, 2M items. Retrieval: two-tower ANN (500 candidates) + category popularity (200) + recently viewed complements (100), deduplicated. Ranker: GBDT/deep model with user history, item quality, price, context features; NDCG@20 offline +4% over previous. Re-ranking caps same-brand items at 3 of top 20, boosts in-stock/local delivery. Online A/B: CTR +2.1%, conversion +1.3%, but new-seller exposure −18% — guardrail breach; exploration slot (2 of 20 positions for new items with bandit allocation) restores exposure to −4% while keeping conversion +1.1%. Cold-start items get content-embedding retrieval plus exploration impressions; items reaching 1,000 impressions graduate to full collaborative signals.

Session and context signals increasingly dominate static profiles: current intent (searching for gifts vs self), device, time, location, and recent clicks within the session often outweigh long-term history. Sequential models (transformers over interaction history) capture order and recency. Privacy-preserving design — on-device personalisation, aggregated learning, data minimisation — is both regulatory requirement and trust feature; behavioural profiles should have retention limits and user controls. Measurement maturity means holdout groups for long-term retention effects, since short-term CTR optimisation can borrow from future engagement.

Explainability ("because you watched X") builds trust and gives users controls to correct the profile; expose preference editing rather than treating the model as unaccountable taste oracle.

Catalogue health metrics — coverage, concentration (share of impressions to top 1% items), new-item graduation rate — belong on the same dashboard as CTR, reviewed at the same cadence, because ecosystem collapse is slow and then sudden.

Negative feedback signals — hides, skips, returns, "not interested" — are high-value training data; design capture for them explicitly.

Freshness features decay fast; timestamp discipline in training features prevents leakage from future popularity.

A/B test duration must cover weekly cycles and novelty effects before promotion decisions are made.

## Comparisons & trade-offs
| Approach | Signal | Strength | Weakness |
|---|---|---|---|
| Collaborative (MF/two-tower) | Interactions | Captures taste beyond attributes | Cold start, popularity bias |
| Content-based | Item attributes | New items work, explainable | Filter bubble, attribute quality |
| Popularity/recency | Aggregate trends | Simple, strong baseline | No personalisation |
| Knowledge/session-based | Current session context | Intent-sensitive | Needs session signals |
| Hybrid retrieval+ranking | All above | Production standard | System complexity |

## Failure modes & traps
Offline metrics on click logs without position-bias correction; optimising CTR into clickbait/regret (measure post-click satisfaction, returns, retention); feedback-loop popularity collapse starving new items/creators; train/serve feature skew in user-history features; leakage via future interactions in training features; diversity ignored until users churn from monotony; A/B tests contaminated by shared inventory effects. Also privacy: behavioural profiles are sensitive; consent, retention, and on-device options matter.

## Interview follow-ups
**Q1. Retrieval then ranking why?** Scoring millions of items with rich model infeasible; ANN retrieval narrows to hundreds, ranker spends compute there.
**Q2. Cold start playbook?** Content features, popularity priors, onboarding, exploration slots/bandits, hybrid towers.
**Q3. Position bias correction?** Log positions/propensities; IPS weighting or position-aware training; randomised exploration data.
**Q4. Beyond CTR metrics?** Conversion, retention, satisfaction/regret signals, diversity, coverage, creator/seller exposure guardrails.
**Q5. Two-tower training?** Contrastive/sampled-softmax over positive vs sampled negatives; in-batch negatives; dot-product scoring for ANN.

## Deep dive — derivations, edge cases and decision rules

Matrix factorisation begins from a low-rank assumption: user $u$ and item $i$ each embed in $\mathbb{R}^d$, and predicted affinity is $\hat r_{ui}=p_u^\top q_i+b_u+b_i$. Training on explicit ratings minimises squared error with regularisation, but most production signals are implicit — clicks, views, purchases — where absence is not dislike, merely non-exposure. Bayesian Personalised Ranking therefore optimises pairwise order directly: for an observed item $i$ and unobserved item $j$,

$$
\mathcal{L}_{\mathrm{BPR}}=-\sum_{(u,i,j)}\ln\sigma(\hat r_{ui}-\hat r_{uj})+\lambda\|\Theta\|^2,
$$

which only asserts that $i$ should outrank $j$ for this user. Sampled softmax over in-batch negatives approximates the same idea at scale. The two-tower architecture factorises the score so item embeddings can be precomputed and searched with approximate nearest neighbours: retrieval over millions of items in milliseconds, then a richer ranker — which may use cross-features a dot product cannot express — reorders a few hundred candidates. That split is an engineering necessity, not a modelling nicety, because a ranker scoring every catalogue item per request is computationally infeasible.

Offline metrics must respect position and exposure. Recall@$k$ asks whether relevant items survive retrieval; NDCG@$k$ discounts gains by $\log_2(\text{position}+1)$, rewarding relevant items placed early. Both are computed on logged data generated by the previous policy, so they inherit its exposure bias: items never shown cannot be clicked, and naive offline evaluation certifies the incumbent's blind spots. Inverse propensity weighting corrects by weighting each logged interaction by $1/P(\text{shown})$, at the cost of high variance when propensities are tiny. Online A/B tests remain the arbiter for CTR, conversion, and retention, with guardrails for diversity, freshness, and seller or creator concentration.

**Second worked example (hypothetical).** A commerce app with 5 million monthly users and a 2-million-item catalogue retrieves 500 candidates per request from four sources, then ranks to a top 20. Suppose retrieval Recall@500 is 62% against held-out purchases; improving the two-tower model to 70% recall while holding the ranker fixed might lift conversion by roughly 3% relative in this scenario, because the ranker cannot promote items it never sees. Sensitivity runs the other way for latency: scoring 500 candidates with a deep ranker at 40 ms p95 is acceptable, but retrieving 2,000 candidates pushes ranking cost and tail latency up fourfold for perhaps 0.5% extra conversion. Cold items — 15% of catalogue added weekly — receive no collaborative signal, so content embeddings and a reserved exploration slot (say 2 of 20 positions) are needed; without exploration, new items never gather the interactions that would let them compete, a self-fulfilling starvation loop.

Failure modes include feedback loops that narrow taste (filter bubbles), popularity bias crowding out niche inventory, position bias teaching the ranker that whatever was shown first is best, and objective mismatch: optimising watch time or CTR can degrade satisfaction, returns, or long-term retention. Adversarial and accidental gaming — clickbait thumbnails, keyword stuffing — exploits exactly the features the ranker rewards. Cold-start users given pure popularity lists may churn before personalisation begins, while over-personalising from one accidental click poisons early sessions. Privacy constraints limit cross-app signals and require consent-aware feature design.

Decision rules: invest first in retrieval recall, since it caps everything downstream; then in ranker features and bias correction; then in re-ranking for diversity and business constraints. Reserve explicit exploration traffic and measure it as an investment with its own budget. Choose the optimisation target from the business outcome (retention, margin-adjusted conversion) with guardrail metrics, not the easiest click signal. For cold start, blend content-based and popularity candidates and ask lightweight preference questions only if completion data show users tolerate them. Re-evaluate offline metrics whenever logging policy changes, because comparisons across policies are otherwise meaningless.

### Sources
- Rendle et al., *BPR: Bayesian Personalized Ranking from Implicit Feedback* — https://arxiv.org/abs/1205.2618
- Covington, Adams & Sargin, *Deep Neural Networks for YouTube Recommendations* — https://arxiv.org/abs/1609.06644

## Cheat sheet
- Architecture: multi-source retrieval → ranking → re-ranking (diversity/rules) → logging.
- MF/two-tower embeddings + ANN; score = user·item.
- Correct position bias; inject exploration or feedback loops collapse catalogue.
- Cold start: content + popularity + exploration budget.
- Multi-objective guardrails: relevance, revenue, diversity, exposure.
