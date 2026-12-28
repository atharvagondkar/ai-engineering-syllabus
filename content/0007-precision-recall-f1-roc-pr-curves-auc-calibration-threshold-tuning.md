---
title: Precision/recall/F1, ROC/PR curves, AUC, calibration, threshold tuning
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 7
---
# Precision/recall/F1, ROC/PR curves, AUC, calibration, threshold tuning

> B1. AI/ML foundations [P0/L2]

## Definition
For a scored classifier at a threshold: precision = TP/(TP+FP) — of flagged items, how many were truly positive; recall (TPR) = TP/(TP+FN) — of true positives, how many were flagged; F1 is their harmonic mean. ROC curves plot TPR vs FPR across thresholds; PR curves plot precision vs recall. AUC summarises ranking quality. Calibration asks whether predicted probability 0.3 means ~30% event rate. Threshold tuning converts scores into decisions under costs and capacity.

## Intuition
Precision is the cost of crying wolf; recall is the cost of silence. ROC-AUC asks: if I pick a random positive and random negative, how often does the positive score higher? PR-AUC focuses on the positive class, which matters when positives are rare: with 0.1% fraud, a model can have ROC-AUC 0.98 while precision at usable recall is 5%, drowning analysts. Calibration is separate from ranking: a model can rank perfectly while its probabilities are all twice too high — fine for sorting a queue, dangerous for pricing risk.

## How it works / Formal theory
```
Precision = TP/(TP+FP)      Recall = TP/(TP+FN)      FPR = FP/(FP+TN)
F1 = 2PR/(P+R)              Fβ = (1+β²)PR/(β²P+R); β>1 weights recall more
ROC-AUC = P(score(pos) > score(neg)) + ½P(equal)
Expected cost(t) = C_FP·FP(t) + C_FN·FN(t)   → choose t minimising cost
Optimal threshold (calibrated p): predict positive if p > C_FP/(C_FP+C_FN)
```
Calibration tools: reliability diagrams, expected calibration error (ECE), Brier score = mean((p−y)²), Platt scaling (logistic on scores), isotonic regression (non-parametric, needs data). Threshold selection must also respect capacity: if analysts review 500 alerts/day, threshold = score at rank 500 on expected volume, and precision@500 is the operating metric. Curves are threshold-free summaries; deployment is a single point on the curve, so report the point, its confusion counts, and its cost.

## Diagram

```text
+-----------------------+
| Scores + labels       |
+-----------------------+
            |
            v
+-----------------------+
| ROC / PR curves       |
+-----------------------+
            |
            v
+-----------------------+
| Calibration check     |
+-----------------------+
            |
            v
+-----------------------+
| Cost-based threshold  |
+-----------------------+
            |
            v
+-----------------------+
| Confusion counts live |
+-----------------------+
```

## Worked example
Hypothetical: 1,000,000 transactions/day, fraud rate 0.1% (1,000 frauds). Model ROC-AUC 0.98, PR-AUC 0.55. At threshold 0.5: TP=700, FP=2,300, FN=300 → precision 23%, recall 70%, F1 0.35. Analyst capacity is 1,000 alerts/day: raising threshold to flag top 1,000 gives TP=520, FP=480 → precision 52%, recall 52%. If average fraud loss is $180 and review cost $6/alert, expected daily value: threshold 0.5 catches 700×180=$126k at review cost 3,000×6=$18k but exceeds capacity — infeasible. Capacity point: 520×180=$93.6k, cost $6k. Auto-blocking above 0.95 (TP=210, FP=15) adds friction cost per false block, say $25 → $375 friction to prevent $37.8k. The "best F1" threshold is operationally irrelevant; cost-and-capacity thresholding is the engineering answer.

Uncertainty quantification matters at the operating point: with 520 TP and 480 FP, precision 52% has a standard error near √(0.52·0.48/1000) ≈ 1.6 points, so week-to-week wiggles of 2 points are noise. Bootstrap the validation set for curve/AUC intervals, and use DeLong or bootstrap tests before claiming one model beats another. Segment-level curves are equally important: global AUC 0.98 can hide a channel or geography at 0.85 where losses concentrate. Threshold policy may legitimately differ by segment when costs differ — high-value transactions warrant lower review thresholds — but each segment threshold needs its own capacity accounting and fairness review. Finally, scores drift: monitor score distribution, alert volume, and realised precision/recall as labels mature; a fixed threshold on a drifting score distribution is a silently changing policy, so many teams govern by alert-rate bands with automatic threshold adjustment inside approved limits.

## Comparisons & trade-offs
| Metric | Question answered | Misleads when |
|---|---|---|
| Accuracy | Overall correctness | Imbalance: 99.9% by predicting all-negative |
| ROC-AUC | Ranking across all thresholds | Rare positives; FPR scale hides FP volume |
| PR-AUC / AP | Positive-class ranking | Comparing across different base rates |
| F1 | Balanced P/R at one threshold | Costs asymmetric; capacity constrained |
| Precision@k | Quality of reviewable queue | k not tied to real capacity |
| Brier / ECE | Probability honesty | Ranking poor but calibrated, or vice versa |
| Expected cost | Business outcome at threshold | Cost estimates wrong or unstated |

## Failure modes & traps
Reporting ROC-AUC for rare-event systems without precision at operating point; tuning threshold on test data; optimising F1 when FN costs 100× FP (use Fβ or explicit costs); assuming scores are probabilities without calibration checks — tree/boosting scores often are not; threshold chosen offline collapsing when volume/base rate shifts seasonally (fixed threshold, alert flood); comparing PR-AUC across datasets with different prevalence. Calibration drift after retraining silently breaks downstream expected-loss calculations that consume probabilities.

## Interview follow-ups
**Q1. ROC vs PR curve?** PR when positives rare and FP volume matters; ROC when classes balanced or FPR is the governed quantity. Report both plus operating point.
**Q2. Choose a threshold?** Minimise expected cost with stated C_FP/C_FN, subject to capacity; validate on validation set; monitor alert volume after launch.
**Q3. Calibrate a boosting model?** Hold-out Platt or isotonic; check ECE/reliability by segment; recalibrate after drift or retraining.
**Q4. F1 vs F2?** Fβ with β>1 weights recall more — screening contexts where misses dominate. Prefer explicit costs when estimable.
**Q5. AUC 0.98 but business unhappy?** Likely precision at capacity is poor, threshold infeasible, or calibration broken; inspect confusion counts at operating point.

## Deep dive — derivations, edge cases and decision rules

Threshold choice is decision theory, and its derivation needs only calibrated probabilities and costs. For an item with true positive probability $p$, predicting positive costs $(1-p)C_{FP}$ in expectation (you pay the false-alarm cost when it is actually negative), while predicting negative costs $p\,C_{FN}$. Predict positive when $(1-p)C_{FP}<p\,C_{FN}$, i.e.

$$p>p^*=\frac{C_{FP}}{C_{FP}+C_{FN}}$$

If a missed fraud costs \$180 and a false alert costs \$6 of review, $p^*=6/186\approx0.032$: flag anything above 3.2% fraud probability, capacity permitting — which shows why a default 0.5 threshold is almost never economically right under asymmetric costs. ROC-AUC has a rank identity: it equals the Mann–Whitney statistic, $P(s_{pos}>s_{neg})+\tfrac12P(s_{pos}=s_{neg})$, hence its insensitivity to prevalence and calibration; any monotone transform of scores leaves it unchanged. Precision, by contrast, depends on prevalence $\pi$ through Bayes' rule, $\text{precision}=\pi\,\text{TPR}/[\pi\,\text{TPR}+(1-\pi)\text{FPR}]$, so the same model at the same threshold collapses in precision when deployed to a lower-prevalence population. The Brier score decomposes into reliability (calibration), resolution (separation), and uncertainty $\bar y(1-\bar y)$, separating "probabilities mean what they say" from "probabilities spread out". Expected calibration error bins predictions and averages $|\text{observed rate}-\text{mean predicted}|$ weighted by bin size; it is binning-sensitive, so report the reliability diagram, not just the scalar. $F_\beta$ with $\beta=2$ weights recall four times precision in the harmonic combination, an implicit cost statement that should be made explicit instead.

Hypothetical sensitivity analysis: hold a model fixed at TPR 70% and FPR 0.23% at its operating threshold. Hypothetically, at fraud prevalence 0.1% precision is $0.001\times0.70/[0.001\times0.70+0.999\times0.0023]\approx23\%$, matching the worked example's regime. If prevalence falls to 0.02% after a successful prevention programme — success itself changes the base rate — precision drops to about $0.0002\times0.70/[0.0002\times0.70+0.9998\times0.0023]\approx5.7\%$, and analysts drown in false alerts although ROC-AUC is unchanged. If prevalence rises to 1% during an attack wave, precision jumps to roughly 75% at the same threshold, and the binding constraint becomes review capacity rather than precision. Sensitivity practice: recompute precision and alert volume across a prevalence grid (0.5×, 1×, 2×, 5× current) before fixing thresholds, and consider governing by alert-rate bands with bounded automatic threshold adjustment so policy, not drift, decides volume.

Edge cases: PR curves interpolated linearly between points overstate area; average precision (stepwise) is the safer summary. Comparing AUCs on small positive counts (under ~200 positives) without bootstrap or DeLong intervals invites false victories. Calibration fitted on the same data used for threshold tuning overfits both; use separate holdouts or cross-fitting. Isotonic regression needs substantial data (thousands of positives) and can produce step artefacts; Platt scaling assumes a sigmoid distortion and fails when miscalibration is non-monotone. Segment-level performance can invert the global picture when one channel contributes most positives (Simpson's paradox), so curves by segment are mandatory where costs differ.

Decision rules: (1) Set thresholds from costs via $p^*=C_{FP}/(C_{FP}+C_{FN})$, then check capacity; if capacity binds, threshold at the capacity rank and report precision@$k$. (2) For prevalence under ~1%, lead with PR-AUC and precision at operating recall; treat ROC-AUC as secondary. (3) Calibrate on a dedicated holdout whenever probabilities feed pricing, expected-loss, or $p^*$ maths; require ECE under roughly 0.02 in the decision-relevant probability range. (4) Report confusion counts and prevalence with every curve. (5) Re-derive thresholds when prevalence or costs move materially; a fixed threshold on drifting scores is an unapproved policy change.

### Sources
- scikit-learn, "Probability calibration": https://scikit-learn.org/stable/modules/calibration.html
- Saito and Rehmsmeier, "The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets", PLOS ONE 2015: https://doi.org/10.1371/journal.pone.0118432

## Cheat sheet
- Precision = TP/(TP+FP); recall = TP/(TP+FN); F1 harmonic mean.
- Rare positives → PR-AUC + precision@capacity, not ROC-AUC alone.
- Threshold: p > C_FP/(C_FP+C_FN) for calibrated scores; respect review capacity.
- Calibration ≠ ranking: check ECE/Brier; fix with Platt/isotonic on holdout.
- Always report confusion counts at the deployed threshold.
