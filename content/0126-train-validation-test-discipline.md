---
title: Train/validation/test discipline
group: TRACK C — AI Engineering (builder track)
order: 126
---
# Train/validation/test discipline

> C3. Classical ML engineering [P1/L2–L3]

## Definition
Train/validation/test discipline is the practice of partitioning data into three roles: a training set that fits model parameters, a validation set that guides choices such as hyperparameters, features, and thresholds, and a test set used once, at the end, to estimate performance on unseen data. Cross-validation rotates the validation role across folds. The discipline exists because any data used to make a decision can no longer honestly evaluate that decision.

## Intuition
Every peek at evaluation data leaks a little information into your choices. Tune fifty hyperparameters against a test set and the winning score partly reflects luck on that particular sample — the winner's curse. With enough peeks, you are fitting the test set by hand. Separating the roles, and rationing test-set use, keeps the final number meaningful as a prediction of production performance rather than a record of your search process.

## How it works / Formal theory
A common split is 70/15/15 or 80/10/10, sized by data volume and the precision needed: estimating accuracy within ±1% needs roughly 10,000 test examples, since the standard error of a proportion is:
```
SE = sqrt(p(1-p)/n)   ;  p=0.9, n=1000 -> SE ≈ 0.0095 (about ±1.9% at 95% confidence)
```
Splitting must respect data structure. Stratified splits preserve class ratios. Group splits keep all rows of one user, patient, or device in a single partition, preventing near-duplicate leakage. Time-based splits train on the past and test on the future when deployment predicts forward. Nested cross-validation wraps hyperparameter search inside an outer loop when an unbiased estimate of the whole tuning procedure is required. All preprocessing, feature selection, and resampling happen inside training folds only.

## Diagram

```text
+-----------------------------+
| All data                    |
+-----------------------------+
               |
               v
+-----------------------------+
| Split train/validation/test |
+-----------------------------+
               |
               v
+-----------------------------+
| Group/time-aware if needed  |
+-----------------------------+
               |
               v
+-----------------------------+
| Tune on validation          |
+-----------------------------+
               |
               v
+-----------------------------+
| Final test once             |
+-----------------------------+
```

## Worked example
Hypothetical: a churn model has 60,000 customers. A random row split puts multiple monthly rows of the same customer in both train and test; test AUC is 0.91. A group split by customer drops it to 0.84, and a time split — train on January–September, test on October–December — gives 0.82, closest to the 0.81 observed after launch. The team also discovers they had evaluated the test set 40 times during development; the best reported score was 0.86 while a fresh holdout gives 0.82. The gap is selection bias, and it disappears only when the test set is locked until the end.

## Comparisons & trade-offs
| Scheme | Strength | Weakness | Use when |
|---|---|---|---|
| Single train/val/test split | Simple, fast | Noisy estimates on small data | Large datasets |
| K-fold cross-validation | Uses all data, stable estimates | K× training cost | Small/medium data, model selection |
| Stratified K-fold | Preserves class balance per fold | Still random over time/groups | Imbalanced classification |
| Group K-fold | Prevents entity leakage | Folds vary in size/composition | Repeated rows per user/device |
| Time-series split | Mirrors forward deployment | Fewer training rows early | Forecasting, churn, fraud |
| Nested CV | Unbiased estimate of tuning process | Expensive, complex | Small data, publication-grade claims |

## Failure modes & traps
- **Target leakage:** features that encode the outcome, such as “account closed date” predicting churn, inflate every split equally.
- **Preprocessing before splitting:** scalers, imputers, target encoders fitted on all data contaminate folds.
- **Duplicate leakage:** near-identical rows across partitions, common with templates, augmented data, or repeated entities.
- **Test-set peeking:** repeated evaluation turns the test set into a validation set; final claims become optimistic.
- **Distribution mismatch:** a random split hides temporal drift that production will immediately expose.
- **Tiny test sets:** reporting three-decimal metrics on 200 examples; confidence intervals would show the estimate is ±5%.

## Interview follow-ups
**Q1: How large should the test set be?** Large enough for the decision: compute the standard error for your metric and the smallest difference worth acting on, then size accordingly.
**Q2: When is cross-validation unnecessary?** With very large data, a single split gives precise estimates and CV wastes compute; keep a locked test set regardless.
**Q3: Your validation score is much better than test. Causes?** Overfitting to validation through many choices, distribution differences between splits, or leakage present in validation construction.
**Q4: How do you split data with repeated users?** Group-aware splitting so each user appears in exactly one partition; otherwise memorised user behaviour inflates scores.
**Q5: Can you ever retrain on all data before launch?** Yes, after evaluation is complete and the recipe is frozen — accepting that the shipped model itself has no untouched estimate, only the procedure does.

## Cheat sheet
- Train fits, validation decides, test judges — once.
- SE = sqrt(p(1-p)/n); size the test set for the decision at hand.
- Stratify classes, group entities, respect time order.
- All preprocessing and selection inside training folds.
- Nested CV when tuning itself needs an unbiased estimate.
- Repeated peeking converts test into validation; lock it.
- Report intervals, not just point metrics.

## Practical checklist
Write the splitting strategy into the project plan before modelling begins, including which entity or time boundary defines the partitions and who may access the test set. Store split assignments as data, keyed by row or entity ID, so every experiment uses identical partitions and results stay comparable. Check class balance, feature distributions, and label rates across partitions and investigate surprising differences rather than assuming randomness. If the test set must be consulted mid-project, log the occasion and reason; a visible count of peeks keeps the team honest about how much selection bias may have accumulated.
