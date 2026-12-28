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

## Deep dive — derivations, edge cases and decision rules

Label delay is censoring, and survival analysis gives it exact language. Let $T$ be time from prediction to outcome (default, chargeback, churn) and $C$ the censoring time imposed by the observation window; we observe $\min(T,C)$ and an indicator $\delta=\mathbf{1}\{T\le C\}$. Training only on matured rows conditions on $T\le W$ or $T>W$ being known, which selects against slow outcomes. The Kaplan–Meier estimator recovers the survival curve $S(t)=P(T>t)$ from censored data as a product over event times, $\hat S(t)=\prod_{t_i\le t}(1-d_i/n_i)$ with $d_i$ events and $n_i$ at risk, and the hazard $h(t)=f(t)/S(t)$ is often the better modelling target: predict hazard per month, then compose $P(\text{default within }W)=1-\exp(-\int_0^W h(s)\,ds)$. Delayed-feedback correction in conversion modelling weights a recent negative by the inverse probability its label would have arrived by now. If $F(d)=P(\text{delay}\le d)$ is the delay distribution, an example aged $a$ days with no positive label yet is a true negative with probability related to $F(a)$; weighting or duplicating by $1/F(a)$-style factors (Chapelle's approach) uses fresh data without pretending it is mature. Label noise has a ceiling effect: with symmetric flip rate $\eta$, observed accuracy $A_{obs}=(1-\eta)A_{true}+\eta(1-A_{true})$, so at $\eta=0.10$ a perfect model scores only 0.90 and rankings between models compress by factor $(1-2\eta)=0.8$. Cohen's $\kappa=(p_o-p_e)/(1-p_e)$ corrects agreement for chance, but suffers the prevalence paradox: at 1% positive prevalence, 99% raw agreement can still yield modest $\kappa$, so report prevalence and per-class agreement alongside it.

$$\hat S(t)=\prod_{t_i\le t}\left(1-\frac{d_i}{n_i}\right),\qquad A_{obs}=(1-\eta)A_{true}+\eta(1-A_{true})$$

Hypothetical sensitivity analysis: a lender chooses label window $W$ for default. Hypothetically, cumulative default reaches 3.0% by month 6, 4.2% by month 12, and 4.8% by month 18. Training with $W=6$ months lets the team use data originated 6 months ago (fresh regime, current underwriting) but labels the 1.2-point tail of later defaults as good, teaching the model that slow-burn risk profiles are safe; measured AUC on a $W=6$ test set might read 0.80 while true 12-month AUC is 0.76. Training with $W=18$ gives clean labels describing applicants from a year and a half ago, before two pricing changes. Sensitivity practice: evaluate the same model against multiple windows, track vintage curves (default rate by origination month at fixed months-on-book), and estimate what fraction of eventual positives are visible at training time — if under ~70% are visible, delay correction or a shorter-horizon proxy label with documented bias is usually better than naive training on immature negatives.

Edge cases: labels generated by the model's own past decisions (only flagged transactions get investigated and confirmed) create selective-label bias that self-reinforces blind spots. Proxy labels drift from targets: optimising chargebacks under-weights fraud victims who never dispute; optimising clicks over-weights clickbait. Annotator disagreement concentrated on one slice (say, sarcastic complaints) means global $\kappa$ hides a broken slice definition. Label definitions change silently through operations — new dispute codes, collections policy, annotation vendor — producing a label-rate jump that models read as world change. Rare-class labels with adjudication only on disagreement can bias prevalence estimates downward.

Decision rules: (1) Publish median and 90th-percentile label delay, window $W$, and visible-positive fraction in every model card. (2) Never train on negatives younger than the delay distribution's bulk without weighting or censoring-aware methods. (3) Double-label a 5–10% sample continuously; if $\kappa<0.6$ on the decision-critical class, fix guidelines before modelling. (4) Version label definitions like code, with change logs, and add regime indicators when definitions shift. (5) Keep a randomly drawn, fully matured evaluation set even when training uses weighted fresh data, so reported metrics stay honest.

### Sources
- Ratner et al., "Snorkel: Rapid Training Data Creation with Weak Supervision": https://arxiv.org/abs/1711.10160
- Kaplan and Meier, "Nonparametric Estimation from Incomplete Observations", JASA 1958: https://doi.org/10.2307/2281868

## Cheat sheet
- y = g(events in (t, t+W]); W trades censoring against freshness.
- Median/90th-percentile label delay belongs in every model card.
- κ>0.8 strong agreement; audit hard cases, not just averages.
- Proxy labels teach proxy behaviour; document the gap.
- Blocked/declined cases generate no labels — design exploration to learn from them.
