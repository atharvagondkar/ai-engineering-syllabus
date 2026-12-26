---
title: Labels and label delay/quality
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 6
---
# Labels and label delay/quality

> B1. AI/ML foundations [P0/L2]

## Definition
A label is the recorded outcome a supervised model learns to predict: fraud confirmed, loan defaulted within 12 months, ticket escalated. Label delay is the gap between prediction time and when the outcome becomes known. Label quality covers correctness, consistency, completeness, and whether the label definition matches the decision you actually need to make.

## Intuition
Models learn the label you give them, not the truth you intend. If "fraud" means "customer filed a chargeback", the model learns chargeback propensity — including friendly fraud and excluding fraud victims who never noticed. If labels arrive 90 days late, your freshest training data describes last quarter's attackers. Label design is product design: window, inclusion rules, and adjudication process define the model's worldview.

## How it works / Formal theory
Formalise a label as y = g(events in (t, t+W]) for observation window W. Short W gives fresher data but censors slow outcomes (a loan defaulting at month 13 labelled good under W=12); long W delays training and mixes regimes. Censoring-aware methods (survival analysis, inverse-propensity weighting for delayed feedback in conversion models) model P(label observed by now). Label noise: if labels flip with probability η, achievable accuracy caps near 1−η and probability estimates shrink toward 0.5; robust losses, confident-learning pruning (remove examples where model strongly disagrees with label), and duplicate adjudication help. Inter-rater agreement (Cohen's κ) measures human label consistency:

```
κ = (p_o − p_e) / (1 − p_e)   # observed vs chance agreement; κ>0.8 strong, <0.4 weak
```

Weak supervision (Snorkel-style labelling functions) combines heuristic votes into probabilistic labels when hand-labelling is slow. Proxy labels (clicks for relevance, chargebacks for fraud) introduce bias that must be documented. Delayed-feedback corrections in ads/conversion modelling estimate delay distribution and reweight recent examples rather than discarding them.

## Diagram

```text
+----------------------+
| Event occurs         |
+----------------------+
            |
            v
+----------------------+
| Label window matures |
+----------------------+
            |
            v
+----------------------+
| Label quality audit  |
+----------------------+
            |
            v
+----------------------+
| Trainable dataset    |
+----------------------+
            |
            v
+----------------------+
| Monitor label delay  |
+----------------------+
```

## Worked example
Hypothetical: card fraud labels come from chargebacks, median delay 45 days, 90th percentile 110 days. Training on transactions from the last 60 days with labels as-of today mislabels roughly half of eventual fraud as legitimate — the model learns that recent attack patterns are safe. Options: (1) train only on data older than 120 days — clean labels, stale patterns; (2) two-model approach: mature-label model for core risk plus rapid unsupervised anomaly layer for new patterns; (3) delay-aware weighting, down-weighting recent negatives by estimated label-maturity probability. The team picks (2)+(3): offline PR-AUC on mature data 0.62, and new-pattern detection latency falls from ~45 days to ~2 days via anomaly alerts reviewed by analysts whose confirmations become fast labels. Label pipeline redesign beat model tuning by an order of magnitude.

Label governance deserves the same rigour as model governance: a versioned label definition document, change log, maturity distribution monitoring, and label-rate dashboards by segment and vintage. Sudden label-rate jumps usually indicate operational changes — new dispute codes, collections policy shifts, annotation vendor changes — not world changes, and training across such a break without a regime indicator teaches contradictory mappings. Vintage analysis (grouping by origination month and tracking outcome curves) separates genuine risk change from label-maturity artefacts. For human labelling, invest in guidelines with worked edge cases, gold-standard seed items injected into queues to measure annotator accuracy continuously, and adjudication paths for disagreement; paying for double-labelling on a 5–10% sample is cheap insurance because it quantifies the noise ceiling every model metric must be read against. Where labels are scarce, active learning — labelling examples near the decision boundary or where models disagree — typically reaches target quality with far fewer labels than random sampling, provided the sampling bias is accounted for in evaluation sets, which must remain randomly drawn.

## Comparisons & trade-offs
| Label source | Speed | Quality | Bias/risk |
|---|---|---|---|
| Human adjudication | Slow, costly | Highest with guidelines + κ checks | Annotator drift, inconsistency |
| Operational outcomes (chargeback, default) | Delayed weeks–months | Real but proxy-shaped | Censoring, policy-dependent |
| User feedback (clicks, reports) | Fast | Noisy, sparse | Position/popularity bias, manipulation |
| Heuristic/weak labels | Fast, scalable | Moderate | Encodes rule blind spots |
| Model-generated (pseudo-labels) | Fast | Self-confirming | Amplifies existing errors |
| Synthetic/simulated | Instant | As good as simulator | Reality gap |

## Failure modes & traps
Training on immature labels and calling recent data "clean"; label definition drift when operations change dispute codes mid-dataset; leakage through labels derived from post-decision processes; class imbalance worsened by discarding unlabelled/pending cases non-randomly; annotator guidelines that leave edge cases undefined so κ collapses on exactly the hard examples; evaluating against noisy labels and chasing improvements smaller than label noise. Also feedback loops: model blocks transactions, blocked transactions never generate fraud labels, so the model never learns it was wrong — selective labels problem, mitigated by exploration buckets and analyst review of blocked samples.

## Interview follow-ups
**Q1. Labels take 90 days; how do you ship sooner?** Mature-window training, proxy/fast labels for a companion model, anomaly layer, delay-aware weighting; be explicit about which decisions each model may drive.
**Q2. Measure label quality?** Double-label a sample, compute κ, adjudicate disagreements, audit label definition against decision need, track label rates over time for drift.
**Q3. Noisy labels — robust training?** Label smoothing, robust losses, confident-learning pruning, early stopping before memorising noise, ensembling.
**Q4. Selective labels?** Outcomes observed only for actions taken (approved loans, shown items). Mitigate with exploration, reject inference (carefully), propensity logging.
**Q5. Window choice for default label?** Trade censoring vs freshness; align W with business loss horizon (e.g., 12 months for annual provisioning) and validate sensitivity to W.

## Cheat sheet
- y = g(events in (t, t+W]); W trades censoring against freshness.
- Median/90th-percentile label delay belongs in every model card.
- κ>0.8 strong agreement; audit hard cases, not just averages.
- Proxy labels teach proxy behaviour; document the gap.
- Blocked/declined cases generate no labels — design exploration to learn from them.
