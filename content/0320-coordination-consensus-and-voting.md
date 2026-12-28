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

## Deep dive — derivations, edge cases and decision rules

Condorcet's jury theorem is the optimistic core of voting: if each of $n$ independent voters is correct with probability $p>1/2$, majority accuracy rises toward one as $n$ grows. The same formula is a warning when $p<1/2$ or errors correlate, because the majority then converges on the wrong answer with impressive confidence. Weighted voting generalises this by giving voter $i$ weight proportional to log-odds of competence, which is optimal only when competences are known and errors independent. In agent systems neither holds exactly, so the practical work is estimating per-class competence and correlation from labelled samples, then choosing quorum rules that trade coverage against precision.

$$P(\text{majority correct})=\sum_{k>\frac{n}{2}}\binom{n}{k}p^k(1-p)^{n-k},\qquad w_i=\log\frac{p_i}{1-p_i}$$

For $p=0.7$, majority accuracy is 0.784 at $n=3$, 0.837 at $n=5$, and about 0.901 at $n=9$ — real but diminishing, while cost grows linearly. If correlation makes the effective $n$ closer to two, those gains largely vanish. Consensus protocols add a second question beyond accuracy: whether agreement is required before acting, which converts disagreement into escalation rather than a forced answer.

**Second hypothetical (distinct from the ticket-classification example above).** A content-moderation assistant votes on whether posts violate policy, with three model voters at 82%, 78%, and 74% accuracy on a labelled set. Naive majority, if independent, would be roughly 87–88% accurate. In this hypothetical their errors correlate strongly on sarcasm and reclaimed slurs, so measured majority accuracy is only 84.5%. A quorum rule — auto-action only on unanimous votes, human review otherwise — covers 68% of posts at 96% precision on actions, sending 32% to reviewers. Sensitivity: adding two more similar voters raises majority accuracy only to about 85.5% but raises cost 67%, whereas replacing one voter with a specialised classifier trained on the correlated error classes lifts majority accuracy to 88% at the same voter count. Diversity targeted at shared failure modes beats headcount.

Edge cases: voters share a retrieved document that is wrong, so consensus certifies a common-source error; the ballot options omit the correct answer, making voting a choice among errors; tie-breaking silently defaults to the first agent; strategic or sycophantic agents vote with the emerging majority in sequential protocols; and consensus is demanded on a question that is actually a value judgement, laundering a policy choice into apparent objectivity. Quorum systems also fail when abstention is not allowed and uncertain voters guess, diluting the signal that uncertainty itself carried.

Decision rules: if estimated $p\le0.55$ for a voter class, then exclude or down-weight that voter rather than adding more like it. If wrong-answer agreement exceeds 50%, then treat the panel as effectively one voter and invest in diversity. If action is irreversible, then require unanimity or a supermajority plus human review on disagreement. If majority margin is one vote on high-stakes items, then escalate instead of acting. If adding voters improves held-out accuracy by under 1 point per 50% cost increase, then stop expanding the panel.

Protocol choice shapes what consensus means. Simultaneous independent ballots preserve diversity; sequential discussion lets agents share evidence but invites herding, so a hybrid — independent first vote, evidence exchange, then final vote — often captures both. Record dissent explicitly rather than storing only the outcome, because a 3–2 decision and a 5–0 decision should not trigger the same downstream confidence. Calibration matters as well: if unanimous panels are right 96% of the time and bare majorities 78%, routing thresholds should use those measured numbers. Consensus is a measurement instrument, and like any instrument it needs calibration data before its readings drive automation.

Where voters are models, pin versions during evaluation; a silent model upgrade changes competence and correlation, invalidating thresholds calibrated on the previous panel.

### Sources
- [CAMEL: Communicative Agents for "Mind" Exploration of Large Language Model Society](https://arxiv.org/abs/2303.17760)
- [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155)

## Cheat sheet

- Voting gains ∝ error independence; correlation kills the maths.
- p=0.7, n=3 independent → 0.784; correlated → far less.
- Quorum + escalate for high stakes; define ties before they happen.
- Benchmark n voters vs one stronger model at equal spend.
- Discrete answers vote; open-ended answers need judge/rubric.
