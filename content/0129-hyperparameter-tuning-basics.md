---
title: Hyperparameter tuning basics
group: TRACK C — AI Engineering (builder track)
order: 129
---
# Hyperparameter tuning basics

> C3. Classical ML engineering [P1/L2–L3]

## Definition
Hyperparameters are configuration choices set before training — learning rate, tree depth, regularisation strength, number of neighbours — as opposed to parameters learned from data. Hyperparameter tuning is the search for values that maximise validation performance, using strategies from manual reasoning and grid/random search to Bayesian optimisation, under a finite compute budget and without overfitting the validation set itself.

## Intuition
Each hyperparameter controls a bias–variance dial. Too little capacity underfits; too much memorises noise. Tuning is exploring a landscape where most dimensions barely matter and a few dominate, which is why random search beats grid search: a grid wastes trials repeating unimportant values, while random sampling explores the important dimensions at many distinct values. The other intuition is statistical: selecting the best of hundreds of trials on one validation set inflates the expected score, so the search itself needs honest evaluation.

## How it works / Formal theory
Search spaces should be specified on the right scale: learning rate and regularisation strength are log-uniform (sample exponents, not values), depth and counts are integers, fractions are uniform on intervals. Strategies: grid search over small discrete sets; random search sampling independently; Bayesian optimisation (TPE, Gaussian processes) modelling the objective to propose promising points; successive halving/Hyperband allocating small budgets to many configs and promoting winners. The objective should be the metric that matches the decision — PR-AUC, cost-weighted loss, latency-constrained accuracy — averaged over cross-validation folds to reduce selection noise.

Selection bias grows with trials: the maximum of n noisy estimates overestimates true performance by roughly σ·sqrt(2 ln n) for Gaussian noise, so more trials demand larger validation sets or nested evaluation. Early stopping is itself a hyperparameter mechanism, choosing iteration count by validation curve. Final models are often retrained on train+validation with the chosen configuration, keeping the test set untouched for the final estimate of the procedure.

## Diagram

```text
+--------------------------+
| Search space             |
+--------------------------+
              |
              v
+--------------------------+
| Sample hyperparameters   |
+--------------------------+
              |
              v
+--------------------------+
| Train + validation score |
+--------------------------+
              |
              v
+--------------------------+
| Keep best, narrow search |
+--------------------------+
              |
              v
+--------------------------+
| Final refit + test       |
+--------------------------+
              |
            <-- repeat until stop condition / budget
```

## Worked example
Hypothetical: tuning LightGBM on 90,000 rows. A grid over depth {4,6,8} × learning rate {0.01,0.05,0.1} × leaves {15,31,63} is 27 configs; random search with 27 trials samples learning rate log-uniformly and also varies subsample, column sampling, and minimum child weight. Random search finds validation PR-AUC 0.612 versus grid's 0.598, because the optimum learning rate 0.03 was not on the grid. Extending to 200 trials gains only 0.004 more and the top ten configs differ within noise, signalling diminishing returns and validation overfitting risk; the team picks a robust config from the top cluster rather than the single argmax.

## Comparisons & trade-offs
| Strategy | Strength | Weakness | Use when |
|---|---|---|---|
| Manual / informed defaults | Fast, uses prior knowledge | Misses interactions | Strong known defaults exist |
| Grid search | Complete coverage of chosen points | Exponential, wastes trials | 2–3 discrete parameters |
| Random search | Efficient in high dimensions, parallel | No learning from trials | Default baseline search |
| Bayesian optimisation | Sample-efficient, learns landscape | Sequential, setup complexity | Expensive training runs |
| Hyperband / successive halving | Kills bad configs early | Needs partial-training signal | Many configs, iterative training |
| Population/evolutionary | Handles weird spaces | Many evaluations | Neural architecture-ish spaces |

## Failure modes & traps
- **Tuning on the test set**, directly or by repeated reporting; the final estimate becomes fiction.
- **Wrong sampling scales:** uniform learning rate between 0.001 and 1 spends most trials on absurdly large values; sample log-uniformly.
- **Optimising the wrong metric:** accuracy under imbalance, or AUC when the business needs precision at a fixed alert volume.
- **Overfitting validation** with hundreds of trials on a small holdout; use cross-validation and prefer robust plateaus over sharp peaks.
- **Ignoring training cost and latency:** a config 0.1% better but 10× slower to serve may be the wrong production choice.
- **Tuning before fixing leakage or features:** search polishes a broken pipeline and locks in the wrong conclusions.

## Interview follow-ups
**Q1: Why does random search beat grid search?** Only a few dimensions matter; random sampling tries many distinct values of those, while grids repeat them across irrelevant dimensions.
**Q2: How many trials are enough?** Until improvements fall within validation noise; track the best-so-far curve and stop when gains plateau across doublings of trials.
**Q3: Bayesian optimisation in one sentence?** Fit a surrogate model of score versus hyperparameters and choose next trials balancing exploration and exploitation.
**Q4: How do you avoid validation overfitting?** Cross-validated objective, modest trial counts, nested CV for final estimates, and choosing stable configurations over the argmax.
**Q5: Which hyperparameters matter most for boosting?** Learning rate with tree count, depth/leaves, minimum child weight, and row/column subsampling — roughly in that order.

## Cheat sheet
- Sample learning rates and regularisation log-uniformly.
- Random search is the baseline; Bayesian when trials are expensive.
- Objective = decision metric, cross-validated, with cost constraints.
- Best-of-n selection inflates scores; prefer robust plateaus.
- Early stopping tunes iteration count; still tune the rest.
- Fix leakage and features before searching; tuning cannot rescue either.

## Practical checklist
Define the search space, trial budget, and stopping rule before launching a search, and record every trial's configuration and score, not only the winner. Parallelise random trials across available cores or machines, but keep the validation protocol identical so scores remain comparable. Examine the relationship between each hyperparameter and score across trials; flat relationships can be fixed at defaults in future searches, shrinking the space. When two configurations tie within noise, prefer the simpler, faster, or more regularised one, since it usually degrades more gracefully under distribution shift.
