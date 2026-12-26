---
title: Coordination, consensus and voting
group: Latest — Dec 2026 update
order: 320
---
# Coordination, consensus and voting

## Definition

Voting-based coordination runs several agents (or several samples of one agent) on the same question and aggregates their outputs — majority vote, weighted vote, quorum threshold or judge selection — to produce a more reliable answer than any single run. Consensus mechanisms add rounds where agents see each other's answers and may revise. The statistical catch is correlation: agents sharing a base model, prompt or retrieved evidence fail together, so a unanimous vote can be unanimously wrong.

## Intuition

Asking three independent witnesses beats asking one — if they are actually independent. Asking the same witness three times in different hats, or three witnesses who all read the same wrong newspaper, manufactures confidence without information. Voting buys reliability exactly to the extent that voters' errors are uncorrelated, and engineering that independence — different models, prompts, evidence subsets, temperatures — is the real work.

## How it works / Formal theory

For binary answers with individual accuracy p and independent errors, majority vote of n voters improves accuracy (Condorcet): at p=0.7, three voters give about 0.784, five give about 0.837. Introduce error correlation ρ and gains shrink fast; at ρ=1, voting adds nothing. Weighted voting weights voters by measured accuracy per task type; quorum rules require a supermajority for high-stakes actions and escalate otherwise; tie-breaking must be defined before ties happen (judge model, strongest voter, human, or abstain).

```text
P(majority correct | n=3, p=0.7, independent)
  = p^3 + 3 p^2 (1-p) = 0.343 + 0.441 = 0.784
with correlated errors: effective n << actual n; measure agreement
  on known-wrong cases to estimate correlation before trusting votes
cost = n x single_run; compare vs one stronger model at same spend
```

Self-consistency (sampling one model k times, majority answer) is voting with maximal correlation but zero coordination overhead; multi-agent voting can decorrelate via different models/tools/prompts at higher engineering cost. Consensus rounds (agents revise after seeing peers) can fix slips or herd everyone onto the most confident wrong answer — evidence requirements in revisions decide which.

## Diagram

```text
+--------------------------------------------------------------------+
| Coordination, consensus and voting                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Voting gains error independence                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. p=0.7, n=3 independent -> 0.784                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Quorum + escalate for high stakes                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Benchmark n voters vs one stronger model at equal spend         |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: classifying support tickets into 12 categories. Single mid-tier model: 86% accuracy. Majority vote of 3 samples at temperature 0.7: 88.5%. Three different models voting: 90%, because their confusion patterns differ (one confuses billing/refunds, another technical/account). A quorum rule — auto-route only if at least 2 of 3 agree, else human triage — auto-routes 93% of tickets at 94% accuracy on that subset, sending the hardest 7% to humans. Cost per ticket roughly triples, so voting applies only to categories where misrouting is expensive (payments, legal), while low-stakes categories stay single-model. Numbers hypothetical; the measurement pattern is the point.

Latency deserves explicit treatment: parallel voters cost the slowest voter's latency, not the sum, which makes voting attractive for interactive use if voters run concurrently and timeouts are enforced per voter. A voter that times out should abstain rather than block the quorum, and the aggregation rule must state how abstentions count. Record every vote, weight and abstention in the trace; when a voted decision is later disputed, reconstructing who said what is the difference between an audit and an argument.

## Comparisons & trade-offs

| Aggregation | Independence | Cost | Strength | Weakness |
| --- | --- | --- | --- | --- |
| Majority vote, diverse models | Highest | n× | Decorrelated errors | Integration, latency |
| Self-consistency samples | Low–medium | k× | Simple, no coordination | Shared misconceptions |
| Weighted vote | Varies | n× + calibration | Uses measured skill | Weights go stale |
| Quorum + escalate | Varies | n× + human time | Safe on hard cases | Human queue sizing |
| Judge picks best | Judge-dependent | n + judge | Handles open-ended answers | Judge bias to fluency |
| Consensus rounds | Erodes over rounds | n×rounds | Fixes slips | Herding onto wrong answer |

## Failure modes & traps

- **Correlated voters:** same model, same prompt, temperature 0 — three identical answers billed as consensus.
- **Confidence theatre:** reporting "3/3 agents agree" without measuring agreement on known-wrong cases.
- **No tie/abstain path:** even voter counts or split votes forcing arbitrary picks on high-stakes items.
- **Voting on open-ended quality:** majority vote needs discrete answers; prose needs a judge or rubric.
- **Stale weights:** voter accuracies measured once, then models change underneath.
- **Cost without comparison:** never benchmarking n voters against one stronger model at equal spend.

## Interview follow-ups

**Q1. When does voting help?** Discrete answers, individual accuracy above chance, and decorrelated errors. Measure correlation on labelled data before scaling voter count.

**Q2. Three agents or one stronger model?** Benchmark at equal cost on your eval. Diverse voters win when error patterns differ; a stronger model wins when capability, not variance, is the limit.

**Q3. How do you handle disagreement?** Predefined: quorum threshold with escalation to human or judge, abstention as a valid outcome for high-stakes decisions.

**Q4. How do you decorrelate voters?** Different model families, prompts, evidence subsets, tools or temperatures — then verify decorrelation empirically.

**Q5. Consensus rounds or one-shot vote?** One-shot preserves independence; rounds help only when revisions must cite evidence, otherwise herding dominates.

## Cheat sheet

- Voting gains ∝ error independence; correlation kills the maths.
- p=0.7, n=3 independent → 0.784; correlated → far less.
- Quorum + escalate for high stakes; define ties before they happen.
- Benchmark n voters vs one stronger model at equal spend.
- Discrete answers vote; open-ended answers need judge/rubric.
