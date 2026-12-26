---
title: Confusion matrices in fraud/credit terms
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 8
---
# Confusion matrices in fraud/credit terms

> B1. AI/ML foundations [P0/L2]

## Definition
A confusion matrix cross-tabulates predicted vs actual outcomes: true positives (TP), false positives (FP), false negatives (FN), true negatives (TN). In fraud: TP = fraud caught, FP = good customer blocked/challenged, FN = fraud approved, TN = good transaction approved. In credit: predicting default, TP = defaulter declined, FP = good borrower declined (lost revenue, fairness risk), FN = defaulter approved (credit loss), TN = good borrower approved.

## Intuition
Every cell has a price and an owner. Fraud FN is direct loss plus chargeback fees; FP is friction, abandoned purchases, support calls, and churn. Credit FN is principal loss net of recovery; FP is foregone interest margin and possibly discriminatory exclusion. Executives do not fund AUC; they fund cell movements. Translating model changes into cell counts × unit costs is how ML work gets approved.

## How it works / Formal theory
From the matrix derive precision, recall, FPR, specificity, and expected value:
```
Value = TP·(loss avoided) − FP·(friction cost) − FN·(loss incurred) − review costs
Credit expected loss = PD × LGD × EAD   (probability of default × loss given default × exposure)
Fraud catch rate = TP/(TP+FN)  (= recall) ;  false-positive rate = FP/(FP+TN)
Approval rate = (TN+FN)/N ;  bad rate among approved = FN/(TN+FN)
```
Multi-action systems generalise the matrix: approve / step-up authentication / manual review / block — a 4×2 outcome table where step-up converts some FP friction into TP catches at a challenge cost. Swap-set analysis compares champion vs challenger by which applicants/transactions change decision and their observed outcomes. Because outcomes for declined/blocked cases are unobserved (selective labels), cell counts for FP in credit are partly estimated via reject inference or exploration approvals — state that uncertainty.

## Diagram

```text
+------------------------------+
| Transaction scored           |
+------------------------------+
                |
                v
+------------------------------+
| Above threshold? flag/review |
+------------------------------+
                |
                v
+------------------------------+
| TP caught | FP friction      |
+------------------------------+
                |
                v
+------------------------------+
| Below: approve               |
+------------------------------+
                |
                v
+------------------------------+
| FN loss | TN clean           |
+------------------------------+
                |
              `-- fail / no: block, escalate, or roll back
```

## Worked example
Hypothetical: 100,000 loan applications/month, 6% would default. Current policy approves 78,000; among approved, 2,340 default (bad rate 3.0%). Matrix (predict default = decline): TP=3,660, FN=2,340, FP=18,340, TN=75,660. Precision 16.6%, recall 61%. Challenger model at same approval rate: FN falls to 1,950, TP rises to 4,050. At average loss per default $4,200 (LGD×EAD), monthly saving = 390×$4,200 ≈ $1.64M, with approval rate unchanged — a swap-set win. Alternatively hold bad rate constant and approve 2,800 more good borrowers (FP→TN): at $650 lifetime margin each, +$1.82M/month. Same model improvement, two business translations; leadership chooses growth vs loss reduction. Reporting only "AUC +0.02" would have hidden both.

Time dimension complicates cells: fraud FN discovered 60 days later restates last month's matrix, so operational reporting should use matured vintages and clearly mark provisional cells. Adversarial adaptation also moves cells — after a blocking rule tightens, attackers probe amounts just below thresholds, converting TP into FN in adjacent segments; matrix monitoring by amount band, channel, and merchant category catches this migration. In credit, macroeconomic shifts move base rates: in a downturn the same score cutoff yields more FN because PDs rise across the book, which is why score-to-PD calibration and cutoff policy are reviewed against vintage bad rates, not set once. Fairness analysis is cell analysis by protected segment: approval-rate ratios, FP-rate parity, and bad-rate parity can conflict mathematically when base rates differ, so teams must choose and document which fairness criterion governs, with legal/compliance input, rather than discovering the trade-off after launch.

## Comparisons & trade-offs
| Cell | Fraud meaning | Credit meaning | Primary cost |
|---|---|---|---|
| TP | Fraud blocked | Defaulter declined | Review/step-up cost only |
| FP | Good customer blocked | Good borrower declined | Friction, lost margin, fairness |
| FN | Fraud approved | Defaulter approved | Chargeback/loss, collections |
| TN | Good approved | Good approved | None; revenue earned |
| Step-up/review | Challenge issued | Manual underwriting | Ops cost, delay, conversion drop |

## Failure modes & traps
Optimising catch rate while FP volume exceeds review capacity, so alerts auto-expire unreviewed; quoting precision without base rate (precision collapses when fraud rate halves seasonally); treating declined applicants as confirmed bads in training data — policy labels masquerading as outcomes; ignoring that FP costs differ by segment (blocking a 10-year customer vs a new account); averaging cells across channels hiding a broken segment; and forgetting second-order effects: aggressive blocking trains fraudsters to probe thresholds, shifting tomorrow's matrix.

## Interview follow-ups
**Q1. Model improves recall 5 points, precision halves — ship?** Compute cell movements × unit costs and capacity impact; ship only if expected value positive at feasible alert volume.
**Q2. Credit FP cost estimation?** Foregone margin on declined good borrowers, estimated via exploration approvals/reject inference; include fairness monitoring by segment.
**Q3. Why multi-action matrices?** Step-up/review converts binary errors into cheaper intermediate actions; optimise the full action policy, not one threshold.
**Q4. Swap-set analysis?** Compare decisions changed between policies and their outcomes; isolates incremental value at constant approval/alert rate.
**Q5. Base rate halves; matrix impact?** At fixed threshold, TP halves, FP roughly constant → precision drops sharply; recalibrate threshold or accept new operating point explicitly.

## Cheat sheet
- Name each cell in business language with a unit cost; value = Σ cells × costs.
- Catch rate = recall; bad rate among approved = FN/(TN+FN); EL = PD×LGD×EAD.
- Compare models at constant approval/alert rate via swap sets.
- Declined/blocked outcomes are unobserved — FP counts carry estimation uncertainty.
- Step-up/review actions turn binary errors into a priced policy ladder.
