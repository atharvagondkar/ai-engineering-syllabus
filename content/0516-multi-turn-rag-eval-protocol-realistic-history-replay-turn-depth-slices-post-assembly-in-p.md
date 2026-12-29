---
title: 'Multi-turn RAG eval protocol: realistic-history replay, turn-depth slices, post-assembly in-prompt recall vs recall@k'
group: Latest — Dec 2026 update
order: 516
---
# Multi-turn RAG eval protocol: realistic-history replay, turn-depth slices, post-assembly in-prompt recall vs recall@k

> L14. Evals deep-dive: design, judges, agents, statistics (2026)

## Definition

Single-turn evaluation cannot see history crowding out evidence, so multi-turn RAG needs a different protocol: eval conversations, not eval questions. Build cases with realistic chat history — anonymised production transcripts, synthetic scripts from real task flows, adversarial long histories with drift, corrections and negations — then ask probe questions with known gold chunks at several turn depths, holding the probe constant so history pressure is the only variable. Report post-assembly in-prompt recall beside pre-assembly recall@k and MRR; their gap is assembly loss. Slice correctness, citation presence, drop-by-rank and cost by turn depth and history-token share, and gate releases on the turn-depth curve, re-running on model, tokenizer or packing-policy change. Summarised versus raw history variants are separate arms, because compaction trades budget for qualifier loss.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29; author claims are labelled unverified and are starting points, not authority. Worked examples use hypothetical numbers, labelled as such, unless a source is named.

## Intuition

A single-turn eval set is a photograph of turn 1, but users live at turn 8. History grows every exchange, evidence budget shrinks, query rewriting drifts, summaries drop negations — and none of it exists in a question-only set, so the set stays green while the product degrades. History replay fixes the unit of evaluation: the conversation. Padding the same probe with realistic history at depths 1, 4, 8 and 16 turns the invisible tax into a curve you can gate on. The curve's shape is diagnostic too — a smooth decline suggests budget squeeze, a cliff at the compaction threshold suggests summary loss, flat correctness with falling citations suggests assembly drops that lower chunks partially cover.

## How it works / Formal framework

- **Build eval conversations.** Realistic histories from anonymised transcripts and synthetic task scripts; probe question with gold chunk and expected citation appended at controlled depths.
- **Hold the probe constant, vary depth.** Same question at turns 1, 4, 8, 16. Only history pressure changes, so quality deltas attribute to assembly/compaction, not question difficulty.
- **Report in-prompt recall beside recall@k.** Pre-assembly retrieval quality and post-assembly survival on the same cases; the gap is assembly loss and decides whether to tune retrieval or packing.
- **Slice by depth and history share.** Correctness, citations, rank-1/2 drop rate, evidence tokens, latency and cost per depth bucket. Never gate on the pooled average.
- **Gate and refresh.** Turn-depth delta and drop ceilings as release gates; refresh history shapes from production monthly; re-run on model/tokenizer/policy/compaction change.

The quantitative spine is:

$$\Delta_{\text{depth}}=\text{correctness}_{\text{turn 1}}-\text{correctness}_{\text{turn 8}}\qquad \text{assembly loss}=\text{recall@}k-\text{in-prompt recall}$$

Two deltas run the protocol: depth delta measures user-visible degradation, assembly loss attributes it. A release that improves turn 1 while widening either delta is a regression wearing a costume.

## Diagram

```text
Realistic history scripts (raw + summarised arms)
        |
        v
Probe question at depths 1 / 4 / 8 / 16
        |
        v
Assembly manifest per run
        |
        v
In-prompt recall vs recall@k
        |
        v
Turn-depth curve as release gate
```

## Worked example

Hypothetical worked example (illustrative numbers only). Sixty probe questions with known gold chunks are replayed after realistic histories at depths 1, 4, 8 and 12. Correct cited answers: 90%, 87%, 74%, 63%. Recall@10 is flat at 0.93 across depths — retrieval never changed — while in-prompt recall falls from 0.91 to 0.68 and rank-1 drop rate rises from 0.2% to 5.1%, attributing the loss to assembly under history pressure. The summarised-history arm recovers depth-8 correctness to 83% but loses two negation cases, quantifying compaction's trade. The team ships an evidence floor plus compaction trigger, re-runs the identical set, and gates on depth-8 correctness within 5 points of turn 1 with rank-1 drop under 1%. Without replay, every one of these numbers was invisible behind a green single-turn set.

## Sizing and refresh cadence

Hypothetical sizing, labelled as such: to detect a 5-point correctness drop at depth 8 with reasonable confidence you need on the order of a few hundred probe-depth runs, not a dozen demos; report intervals on the curve and widen the set where intervals overlap the gate. Refresh history shapes monthly from production length, topic and correction patterns, keep a frozen regression core so releases remain comparable, and version the eval set alongside policy and model versions in every report. When production conversations lengthen, depth buckets must extend with them — a protocol frozen at turn 8 while users reach turn 30 recreates the original blind spot one level up.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Single-turn question set | Cheap, standard, stable | Blind to history pressure entirely | Regression floor, never the whole gate |
| History-replay probes | Attributes depth degradation; gateable curve | Needs realistic histories and gold chunks | Multi-turn RAG releases |
| Production A/B only | Real users, real histories | Slow, confounded, harm before detection | Validation after replay gate passes |
| LLM-judge on sampled sessions | Scales qualitative review | Judge bias; gold chunk unknown | Complement for answer quality |

Replay and production measurement answer different questions: replay attributes mechanism before launch, A/B validates magnitude after. Skipping replay means users run your eval for you.

## Failure modes & traps

- Padding with lorem-ipsum history; unrealistic token shapes and topics produce unrealistic assembly pressure.
- Averaging across depths so short conversations hide the cliff the protocol exists to expose.
- Testing summarised history only for budget, not for negation/number/date qualifier loss.
- Refreshing probes but not history shapes, while production conversations lengthen.
- Gating on correctness alone while citation presence and rank-1 drops deteriorate.

## Interview follow-ups

**1. How do you get realistic histories privately?**
Anonymised/redacted transcripts under consent and retention rules, synthetic scripts validated against production length and topic distributions, access-controlled eval storage, manifests with IDs not raw text.

**2. What gate values would you choose?**
From baseline and failure cost: depth-8 within an agreed delta of turn 1, rank-1 drop ceiling at every depth, citation presence floor, cost per successful task guardrail. Pre-commit before seeing results.

**3. Raw vs summarised history — how decide?**
Run both arms in replay: budget recovered versus qualifier loss on negation/number probes, plus cost. Often verbatim recent turns plus structured state plus summary of older turns wins.

**4. Eval set size and variance?**
Enough probes per depth that the gated delta exceeds noise; report confidence intervals on the curve, and treat small-set flatness as absence of evidence, not evidence of safety.

**5. When do you re-run the protocol?**
Every model, tokenizer, packing-policy, compaction or prompt change, plus monthly history-shape refresh. Assembly behaviour is a function of all of them.

## Mastery check

- Design history-replay cases with constant probes across depths.
- Report in-prompt recall vs recall@k and attribute assembly loss.
- Slice and gate on the turn-depth curve, not pooled averages.
- Compare raw vs summarised history arms including qualifier loss.

## Sources

- Shyam Sundar D, 2026-12-28, seed post on context assembly after the last retrieval metric — https://lnkd.in/p/dKj3vxh8 (author claims unverified)
- Hasan Javed, 2026-11-23, admitted-vs-skipped chunks under token budgets — https://www.linkedin.com/posts/hasanjaved1_aiengineering-systemarchitecture-rag-activity-7530556842247188480-QYFc (author claims unverified)
- Re-verify fast-changing vendor, library and pricing claims against primary documentation; treat reported numbers as author claims until replicated on your own corpus and model.
