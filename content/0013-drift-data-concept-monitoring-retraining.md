---
title: Drift (data/concept), monitoring, retraining
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 13
---
# Drift (data/concept), monitoring, retraining

> B1. AI/ML foundations [P0/L2]

## Definition
Data (covariate) drift: input distribution P(x) changes. Concept drift: the relationship P(y|x) changes — same inputs, different outcomes. Label/prior drift: P(y) changes. Monitoring detects these via input statistics, score distributions, and realised performance as labels mature. Retraining refreshes the model on recent data, on a schedule or triggered by drift/performance thresholds.

## Intuition
Models are snapshots of a moving world. Attackers adapt, customer mix shifts, a product launch changes behaviour, seasonality rotates. Drift monitoring is the smoke detector; retraining is one response — but retraining on drifted, mislabelled, or feedback-contaminated data can automate the fire. Diagnose first: is it data pipeline breakage, genuine population change, or relationship change?

## How it works / Formal theory
Distribution comparison metrics:
```
PSI = Σ (actual% − expected%) · ln(actual%/expected%)   # <0.1 stable, 0.1–0.25 watch, >0.25 major shift (rule of thumb)
KS statistic: max |F1(x) − F2(x)| for numeric features
Jensen–Shannon divergence, Wasserstein distance for richer comparisons
```
Monitor layers: (1) data quality — freshness, null rates, schema; (2) feature drift — PSI/KS per feature vs training reference; (3) score drift — score distribution, alert/approval rates; (4) performance — precision/recall/AUC/calibration on matured labels, by segment; (5) business outcomes — loss rates, conversion. Concept drift detection (ADWIN, Page–Hinkley) watches error streams. Retraining strategies: scheduled (weekly/monthly), triggered (PSI or performance breach), continual/online learning for fast domains. Champion–challenger validation gates every retrain; a retrained model is a new model, not an automatic promotion. Beware feedback loops: model decisions shape future training data (blocked fraud never labelled), so naive retraining amplifies blind spots; exploration data and analyst labels counteract.

## Diagram

```text
+------------------------+
| Live inputs + scores   |
+------------------------+
             |
             v
+------------------------+
| Drift monitors PSI/KS  |
+------------------------+
             |
             v
+------------------------+
| Alert + diagnose cause |
+------------------------+
             |
             v
+------------------------+
| Retrain / rollback     |
+------------------------+
             |
             v
+------------------------+
| Re-baseline reference  |
+------------------------+
             |
           <-- repeat until stop condition / budget
```

## Worked example
Hypothetical: fraud model, monthly retraining. Week 3 after launch: approval rate stable, but feature PSI for "device age" jumps to 0.31 and score distribution shifts down. Investigation: a mobile app release changed device-ID reset behaviour — data drift from instrumentation, not attackers. Retraining immediately would learn the artefact; instead the feature is fixed upstream, backfilled, and model held. Two months later, realised recall on matured labels falls 71%→63% with stable feature PSI: concept drift — a new fraud ring mimics good behaviour. Response: analyst-confirmed labels fast-tracked, retrain with recent-window weighting, challenger beats champion on last-14-days holdout (PR-AUC 0.58 vs 0.51), promoted with canary. Same symptom family, opposite correct responses — diagnosis is the skill.

Retraining data-window choice is a bias–variance trade-off in time: long windows give volume but mix stale regimes; short windows track current concept but starve rare classes. Exponential time-decay weighting is a middle path. Validation for retrained models must use the most recent matured period as holdout, not random folds spanning the training window, otherwise the challenger comparison flatters whichever model memorised older regimes. Champion–challenger in shadow, then canary, applies to every retrain — including "routine" scheduled ones, because routine retrains are exactly where silent pipeline changes slip through. Document each retrain: data window, label maturity, feature versions, holdout metrics, promotion decision. When drift is caused by the model's own decisions (feedback), retraining cadence alone cannot fix it; exploration data and counterfactual evaluation are required.

Alert design should combine magnitude, persistence, and segment concentration: PSI above 0.25 for three consecutive days in a high-volume segment pages the owner; a one-day spike during a known campaign annotates the dashboard. Drift monitors without runbooks produce either panic retrains or ignored warnings — each alert needs a named first diagnostic step.

## Comparisons & trade-offs
| Drift type | Signature | Detection | Response |
|---|---|---|---|
| Data/covariate | P(x) shifts, P(y\|x) intact | PSI/KS per feature | Fix pipeline or retrain if genuine |
| Concept | Errors rise, inputs stable | Performance on matured labels | Retrain recent data, new features |
| Label/prior | Base rate shifts | Label-rate monitoring | Recalibrate, threshold review |
| Pipeline breakage | Nulls/freshness/schema alerts | Data-quality checks | Fix upstream; do not retrain |
| Seasonal | Predictable cyclic shifts | Calendar-aware baselines | Seasonal features, like-for-like compares |

## Failure modes & traps
Retraining on a broken pipeline and baking the bug in; monitoring only aggregate performance while a segment collapses; PSI thresholds treated as physical law rather than heuristics (sample size matters); retraining cadence slower than label delay, so models always train on stale regimes; automatic promotion without challenger validation; ignoring calibration drift while AUC holds — downstream expected-loss maths breaks quietly. Also alert fatigue: drift dashboards nobody owns, thresholds firing weekly until ignored.

## Interview follow-ups
**Q1. Data vs concept drift — distinguish?** Feature PSI moves with stable conditional performance → data drift. Performance decays with stable inputs → concept drift. Often both; segment analysis helps.
**Q2. Retraining trigger design?** Scheduled baseline plus triggered path on performance/PSI breach, gated by challenger evaluation on recent holdout and canary rollout.
**Q3. Labels delayed 60 days — monitor performance how?** Proxy metrics (alert rates, analyst confirmations, early signals), input/score drift as leading indicators, matured-label performance as lagging truth.
**Q4. PSI interpretation?** Rule of thumb <0.1 stable, 0.1–0.25 moderate, >0.25 large; always inspect which bins moved and whether pipeline or population caused it.
**Q5. Online learning risks?** Poisoning, feedback loops, instability; needs guardrails, validation, rollback — most teams use frequent batch retraining instead.

## Deep dive — derivations, edge cases and decision rules

### Decomposing drift so the remedy matches the cause
Write the joint distribution as $P(x,y)=P(y\mid x)P(x)$. Covariate drift changes $P(x)$ while $P(y\mid x)$ holds; concept drift changes $P(y\mid x)$ itself; label drift changes $P(y)$, which by Bayes' rule must move at least one of the other two. The distinction is operational, not academic. Under pure covariate drift, importance weighting can correct training: weight each example by $w(x)=P_{\text{new}}(x)/P_{\text{old}}(x)$, and the weighted old sample estimates risk under the new input distribution. Under concept drift no reweighting of old data helps, because the labels themselves encode an obsolete relationship; only fresh labelled data, or a shorter training window, repairs it. Detection statistics quantify distributional distance: population stability index $\text{PSI}=\sum_b (a_b-e_b)\ln(a_b/e_b)$ over bins, the Kolmogorov–Smirnov supremum gap between CDFs, or a classifier two-sample test whose AUC above $0.5$ signals separability. None of these measures harm directly; harm is drift multiplied by the model's sensitivity in the region that moved, which is why score-distribution and calibration monitoring complement feature-level tests.

Label delay shapes everything. If outcomes mature after $60$ days, performance monitoring is blind for two months, so proxy signals — input drift, score drift, approval-rate shifts, early delinquency indicators — carry the monitoring load, with matured-label metrics as confirmation rather than first alarm.

$$P_t(x,y)=P_t(y\mid x)\,P_t(x),\qquad \text{PSI}=\sum_b (a_b-e_b)\ln\frac{a_b}{e_b}.$$

### Second worked example (hypothetical): PSI sensitivity
Hypothetically, a credit model's top feature is utilisation, binned into deciles from training. In production one bin expected at $e=0.10$ now holds $a=0.16$; its PSI contribution is $(0.16-0.10)\ln(0.16/0.10)=0.06\times0.47\approx0.028$. If three adjacent bins shift similarly, total PSI approaches $0.09$, conventionally "moderate". Now the sensitivity question: if the model's score barely depends on utilisation above the median because a cap feature dominates, realised AUC may move by $0.001$; if utilisation is the dominant split, the same PSI can coincide with calibration error doubling in the affected segment. The lesson is to pair every drift statistic with a segment-level performance or calibration check before triggering retraining, and to calibrate PSI thresholds on your own history of harmless seasonal movement — salary-day and festival seasonality in Indian payments data routinely produces PSI excursions that revert within a week.

### Edge cases and failure analysis
Drift detectors false-alarm on their own plumbing: a logging change, a new app version sending a field in different units, or a marketing campaign that legitimately changes mix. Retraining on such artefacts bakes the bug into the model. Feedback loops are subtler: a model that declines applicants generates no outcomes for them, so retraining data confirms its own decisions and drift in the declined region is unobservable without randomised approvals or reject inference. Abrupt drift after a policy or product change needs immediate intervention, while gradual drift suits scheduled retraining; confusing the two either wastes compute or leaves a broken model live. Adversarial drift — fraud rings probing and adapting — is concept drift with an opponent, and retraining cadence becomes part of the security posture.

### Decision rules
Monitor in layers: data quality and schema first, feature and score drift second, calibration and performance on matured labels third. Retrain on a schedule as a floor, with drift-triggered retraining only when drift coincides with calibration or segment degradation, otherwise you chase noise. Prefer expanding-window training under stability, sliding windows under genuine concept drift, and always validate a retrained model on the most recent time slice, never a random split that leaks the new regime into training. Keep the previous model deployable for instant rollback when a retrain itself turns out to be the incident.

### Sources
- Gama et al., "A survey on concept drift adaptation", ACM Computing Surveys 2014: https://doi.org/10.1145/2523813
- TensorFlow Data Validation guide: https://www.tensorflow.org/tfx/guide/tfdv

## Cheat sheet
- P(x) drift vs P(y|x) drift vs P(y) drift: different signatures, different fixes.
- PSI <0.1 / 0.1–0.25 / >0.25 heuristic bands; inspect bins, check pipeline first.
- Monitor data quality → features → scores → performance → business outcomes, by segment.
- Retrained model = challenger; promote only after recent-holdout win + canary.
- Feedback loops contaminate retraining data; keep exploration/analyst labels flowing.
