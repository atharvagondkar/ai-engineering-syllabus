---
title: Classification, regression, ranking, clustering, forecasting, recommendation, anomaly detection
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 3
---
# Classification, regression, ranking, clustering, forecasting, recommendation, anomaly detection

> B1. AI/ML foundations [P0/L2]

## Definition
These are problem shapes, distinguished by output type and evaluation. Classification assigns discrete labels; regression predicts a continuous quantity; ranking orders items by relevance; clustering groups unlabelled points; forecasting predicts future values of a time series; recommendation ranks items per user from implicit/explicit feedback; anomaly detection flags points that deviate from learned normality. Framing a business problem into the right shape — often reframing it — is half the engineering.

## Intuition
Same data, different shapes, different systems. "Will this transaction be fraud?" is classification; "expected loss if it is?" is regression; "which 50 alerts should analysts see first?" is ranking; "what kinds of merchants exist?" is clustering; "transaction volume next Diwali week?" is forecasting; "what should this user see?" is recommendation; "is this behaviour unlike anything normal?" is anomaly detection. The shape determines loss function, metric, thresholding, and what "good" means operationally.

## How it works / Formal theory
Classification optimises cross-entropy, −Σ y log p; regression MSE/MAE/quantile (pinball) loss; ranking pairwise hinge/logistic loss on item pairs or listwise losses (LambdaRank weighting by NDCG change); clustering k-means/GMM/HDBSCAN objectives; forecasting decomposes trend + seasonality + residual (ETS, ARIMA, gradient boosting on lag features) and must respect time order in validation; recommendation factorises a user–item matrix, R ≈ U Vᵀ, or uses two-tower retrieval plus ranking; anomaly detection scores deviation via isolation forest path length, autoencoder reconstruction error, or density (LOF). Metrics follow shape:

```
Classification: precision/recall/F1, AUC, PR-AUC
Regression: MAE, RMSE, pinball at τ=0.9
Ranking: NDCG@k, MAP, MRR
Forecasting: MAPE/sMAPE, coverage of prediction intervals
Recommendation: Recall@k, NDCG@k, hit rate, diversity
Anomaly: precision@k (alert budget), recall at fixed FPR
```

## Diagram

```text
+--------------------------+
| Business decision        |
+--------------------------+
              |
              v
+- [Classify / regress]
+- [Rank / recommend]
+- [Cluster / detect anomaly]
`- [Forecast over time]
```

## Worked example
Hypothetical: support-ticket triage. Classification of category (12 classes, macro-F1 0.81) routes tickets. Regression on resolution hours (MAE 3.2 h) sets SLA expectations. Ranking tickets by predicted churn risk × account value decides the morning queue — NDCG@50 matters, not global accuracy. Clustering ticket text embeddings surfaces a new outage theme before labels exist. Forecasting ticket volume by hour (MAPE 11%) staffs the rota. Recommending help articles per user deflects contacts. Anomaly detection flags a 6σ spike in password-reset tickets signalling possible attack. One dataset, seven shapes; a strong engineer picks per decision, not per dataset.

Reframing between shapes is a senior-level move. Predicting churn as classification yields a probability; predicting expected revenue retained if you intervene is regression; ordering customers by uplift — the difference intervention makes — is ranking/causal estimation and usually the decision-relevant quantity, because contacting a certain churner who cannot be saved wastes budget. Similarly, fraud alerting is classification in training but ranking in operations, since analyst capacity fixes k. Forecasting can be reframed as regression with lag/calendar features, gaining feature richness at the cost of recursive multi-step error accumulation; direct multi-horizon models (one model per horizon) avoid recursion but multiply maintenance. Anomaly detection can be reframed as classification once enough confirmed anomalies are labelled, and usually should be, because supervised models exploit label information unsupervised scores ignore. Recommendation is ranking with a retrieval stage: scoring millions of items per request is infeasible, so approximate nearest-neighbour retrieval over embeddings produces hundreds of candidates, then a richer ranker orders tens. Evaluation must match the consumed output: a recommender judged by global AUC but consumed as top-10 should be judged by Recall@10/NDCG@10, and a forecaster feeding staffing decisions should be judged by cost-weighted error, where under-forecasting a peak costs more than over-forecasting a trough.

## Comparisons & trade-offs
| Shape | Output | Loss | Metric | Watch out |
|---|---|---|---|---|
| Classification | Label + probability | Cross-entropy | F1, PR-AUC, calibration | Imbalance, threshold choice |
| Regression | Number (maybe quantile) | MSE/MAE/pinball | MAE, RMSE | Outliers, skew → log target |
| Ranking | Ordered list | Pairwise/listwise | NDCG@k | Position bias in clicks |
| Clustering | Groups | Distortion/likelihood | Stability, downstream lift | No ground truth |
| Forecasting | Future series + intervals | MSE/quantile, time-split | MAPE, interval coverage | Leakage via future features |
| Recommendation | Per-user ranked items | BPR, sampled softmax | Recall@k, NDCG | Cold start, feedback loops |
| Anomaly | Deviation score | Reconstruction/isolation | Precision@alert-budget | Base rate; "anomalous ≠ bad" |

## Failure modes & traps
Framing ranking as classification and optimising accuracy while the top-10 queue stays poor; forecasting with random train/test splits (future leaks into training); anomaly detection evaluated by AUC when operations can only review 200 alerts/day — precision@200 is the real metric; recommendation trained on clicks without position-bias correction, amplifying whatever was shown first; regression on heavily skewed money targets with MSE, letting a few whales dominate; clustering in high dimensions without scaling, so one large-magnitude feature defines every cluster.

## Interview follow-ups
**Q1. Fraud: classification or anomaly detection?** Classification if labelled fraud is plentiful; anomaly/unsupervised to catch novel patterns; production systems layer both plus rules.
**Q2. Why NDCG over accuracy for search?** Position matters: errors at rank 1 cost far more than at rank 50; NDCG discounts by log position and handles graded relevance.
**Q3. Forecast validation?** Rolling-origin/backtesting splits only; never shuffle time. Report interval coverage, not just point error.
**Q4. Recommendation cold start?** Content features, popularity priors, onboarding signals, exploration (bandits); two-tower models let new items enter via content tower.
**Q5. Regression or classification for credit limit?** Often classification for default risk plus regression for exposure/loss; combine as expected loss = PD × LGD × EAD.

## Cheat sheet
- Shape = output type + loss + metric + operational decision. Reframe deliberately.
- Ranking ≠ classification with sorting; optimise NDCG@k at the consumed depth.
- Time series: time-ordered validation always; intervals over point forecasts.
- Anomaly systems live or die by alert budget: precision@k.
- Expected loss decomposition (PD×LGD×EAD) beats one blended score for decisions.
