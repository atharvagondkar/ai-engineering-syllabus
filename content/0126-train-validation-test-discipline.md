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

## Deep dive — derivations, edge cases and decision rules

### Mechanism: selection bias and the winner's curse
Every evaluation used for a decision consumes some of its own honesty. If $n$ candidate configurations have true scores near $\mu$ and validation estimates carry Gaussian noise with standard deviation $\sigma$, the expected maximum of the estimates exceeds $\mu$ by roughly:

$$E[\max_i \hat{\mu}_i] - \mu \approx \sigma\sqrt{2\ln n}$$

This is the winner's curse: the selected configuration won partly by luck on that particular sample. The same mathematics governs test-set peeking — each peek that influences a choice adds to the effective $n$. Test-set sizing follows from the standard error of a proportion, $\sqrt{p(1-p)/n}$: to estimate accuracy near $p=0.9$ within a 95% margin $m$ requires $n \approx 1.96^2 p(1-p)/m^2$ examples. Split design must also match the deployment question: random splits estimate performance on exchangeable rows, group splits on new entities, and time splits on the future. Using the wrong split answers a question nobody asked, with great precision.

### Second worked example (hypothetical)
Hypothetical: a team tunes against a validation set whose score noise is $\sigma = 0.01$ AUC. Trying $n = 10$ configurations inflates the best reported score by about $0.01\sqrt{2\ln 10} = 0.01 \times 2.15 = 0.0215$. At $n = 50$ trials the inflation is $0.01 \times 2.80 = 0.028$, and at $n = 200$ it reaches $0.01 \times 3.26 = 0.0326$. Sensitivity: quadrupling trials from 50 to 200 adds only about 0.005 of extra bias, while halving $\sigma$ by quadrupling validation size halves the bias at every $n$ — validation size beats trial restraint once searching is extensive. Separately, estimating 90% accuracy within $\pm 1\%$ at 95% confidence needs $1.96^2 \times 0.09 / 0.0001 \approx 3{,}457$ test examples; tightening to $\pm 0.5\%$ quadruples that to about 13,830. A 500-row test set cannot adjudicate a half-point model difference, whatever the leaderboard says.

### Edge cases and failure modes
Near-duplicate rows — augmented images, templated tickets, repeated measurements — leak across random splits even when entities differ. Labels that mature over time, such as 90-day default, censor recent test rows and bias time splits unless label windows are aligned. Stratification preserves class ratios but not subgroup ratios, so a split can be balanced overall and skewed for the segment that matters. Cross-validation on autocorrelated series without gaps lets training rows adjacent to validation rows leak through shared windows. Retraining on all data after testing is legitimate, but the shipped model then has no untouched estimate, and claiming the test score for it is a category error.

### Decision rules
Size the test set from the smallest difference worth acting on, using the standard-error formula, before modelling begins. Log every test-set evaluation; if the count exceeds a handful, treat it as validation and draw a fresh holdout for the final claim. Choose the split that mirrors deployment: group by entity when new entities are scored, split by time when the future is scored, and add an embargo gap equal to the label window. Prefer nested cross-validation when the tuning procedure itself is the claim and data is small. Report intervals with every headline metric; a point estimate without one is an unfinished measurement.

A related discipline is deciding in advance what evidence would change the launch decision. If the team cannot state the metric, threshold, and minimum sample that would block release, the test set becomes a reporting ritual rather than a gate, and disappointing results get explained away instead of acted on. Pre-registering the primary metric also prevents metric shopping, where accuracy, AUC, and F1 are each computed and the most flattering is reported. Where several models are compared on the same test set, the winner's-curse arithmetic applies there too, so the final claim should come from a fresh holdout or be discounted by the selection effect. Discipline is cheapest when it is procedural: locked data, logged access, and a written decision rule agreed before scores exist.

### Sources
- [scikit-learn: Cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html)
- [scikit-learn: Model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)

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
