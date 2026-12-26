---
title: Problem decomposition, scoping and MVP/pilot design
group: Latest — Dec 2026 update
order: 440
---
# Problem decomposition, scoping and MVP/pilot design

> L20. Forward Deployed Engineering (FDE) syllabus (2026)

## Definition

Problem decomposition, scoping, and MVP/pilot design convert an ambiguous customer ask ("use AI in claims") into a bounded pilot: a specific workflow slice, explicit non-goals, a statement of work (SOW), success metrics with baselines, evaluation gates, and go/no-go criteria for expansion. Decomposition breaks the problem into sub-tasks classified by AI fit, integration needs, and risk; scoping chooses the smallest slice that proves measurable value; pilot design defines how proof will be judged before building starts.

## Intuition

Enterprise AI asks arrive as nouns, not problems. The FDE's first deliverable is a problem statement sharp enough to be wrong: which users, which workflow step, what baseline, what target, by when, and what is explicitly out. A pilot is an experiment with a budget, not a small launch: its job is to produce a decision — expand, pivot, or stop — with evidence. Pilots without pre-agreed decision criteria drift into indefinite demos that consume goodwill and never convert.

## How it works / Formal theory

Decompose along the workflow: intake, context assembly, judgement/decision, drafting, approval, write-back, follow-up. For each sub-task score AI fit: input availability and quality, output verifiability (can a human or eval check it cheaply), error cost and reversibility, latency needs, and integration path. High fit plus high pain marks pilot candidates; high error cost demands human approval gates regardless of model quality. Scope the pilot to one user cohort, one workflow variant, and a fixed window (commonly 4–10 weeks), with non-goals written down ("no auto-approval above $X", "no legacy system write-back in phase 1").

```text
pilot SOW skeleton:
  problem + baseline metric (measured, not asserted)
  cohort + workflow slice + non-goals
  success metrics: primary (impact), quality (eval gates), adoption, guardrails
  go/no-go thresholds and decision date; expansion trigger if met
  data/access dependencies with owners and dates
  risks: security review, data quality, integration, change management
expected value test: P(success) x annualised impact > pilot cost + opportunity cost
```

Success metrics need baselines measured before or during early pilot from system data, not recalled estimates. Eval gates (golden-set thresholds) and business metrics (cycle time, cost per case) are both required: quality without impact is a science project; impact claims without quality measurement are marketing. Change control is agreed upfront: new requests enter a backlog with costed trade-offs against timeline or scope, decided by named owners.

## Diagram

```text
+--------------------------------------------------------------------+
| Problem decomposition, scoping and MVP/pilot design                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Decompose by workflow step; score pain x AI fit x error cost    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Pilot = bounded experiment: one cohort, one slice, 4-10 weeks,  |
| written non-goals                                                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Metrics: primary impact with measured baseline, eval quality    |
| gates, adoption, guardrails                                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Pre-agree go/no-go thresholds, decision date, and expansion     |
| trigger                                                            |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a bank asks for "AI for loan operations". Decomposition finds four sub-tasks: document collection/chasing, data extraction from financial statements, credit memo drafting, and covenant monitoring. Extraction scores highest on pain x fit: analysts spend a measured 6.5 hours per file re-keying statements, outputs are verifiable against source documents, and errors are caught in existing review. Pilot scope: extraction for one loan segment, 15 analysts, 8 weeks. Non-goals: no credit decisions, no auto-write to the core banking system (draft output for analyst confirmation). Success: extraction time per file down 50%, field accuracy at least 97% on a 300-file golden set, analyst adoption at least 70% weekly, no increase in downstream correction rate. Go/no-go at week 8 against those numbers; expansion trigger is a second segment plus memo drafting. In this hypothetical the pilot hits 54% time reduction and 97.8% accuracy, making expansion a data-backed decision rather than a persuasion exercise.

## Comparisons & trade-offs

| Scoping choice | Advantage | Risk | Use when |
|---|---|---|---|
| Narrow slice, one cohort | Fast proof, clean measurement | May miss system-level value | Default pilot design |
| Broad platform build first | Reusable foundation | Months before any evidence | Repeatable pattern already proven |
| Shadow-mode pilot | Zero user risk, quality data | No adoption/impact signal | High error cost, trust deficit |
| Human-in-loop pilot | Real impact with safety | Approval bottleneck | Consequential actions |
| Full automation pilot | Maximum impact signal | Error blast radius | Low error cost, reversible actions |

## Failure modes & traps

- **Boiling the ocean**: pilot covers five workflows; nothing reaches measurable depth.
- **No baseline**: improvement claimed against remembered numbers; finance rejects the expansion case.
- **Non-goals unwritten**: scope creep arrives as "small additions" until the pilot is a programme.
- **Metrics chosen after results**: thresholds fitted to whatever happened; go/no-go becomes theatre.
- **Dependencies without owners/dates**: data access and security review stall the pilot silently.
- **Success without expansion path**: pilot wins but no budget/owner for scale-up was ever identified.

## Interview follow-ups

**Q1. Decompose a vague enterprise AI ask.** Map workflow steps, score pain x AI fit x error cost per sub-task, pick the smallest high-value slice, define cohort, non-goals, metrics, eval gates, and go/no-go date.

**Q2. What belongs in a pilot SOW?** Problem and baseline, scope and non-goals, success/quality/adoption metrics with thresholds, dependencies with owners, timeline, change control, expansion trigger.

**Q3. How do you set success thresholds?** From baseline data and business value: the improvement that justifies expansion cost, plus quality floors from eval design; agreed with sponsor and users before build.

**Q4. Sponsor wants a bigger pilot. Response?** Offer options with costed trade-offs: broader scope means longer timeline or weaker measurement; recommend narrow proof first with a pre-agreed expansion path.

**Q5. Pilot misses thresholds. What now?** Honour the go/no-go: diagnose whether failure is model quality, data, workflow fit, or adoption; pivot scope or stop, with evidence documented either way.

## Cheat sheet

- Decompose by workflow step; score pain x AI fit x error cost.
- Pilot = bounded experiment: one cohort, one slice, 4–10 weeks, written non-goals.
- Metrics: primary impact with measured baseline, eval quality gates, adoption, guardrails.
- Pre-agree go/no-go thresholds, decision date, and expansion trigger.
- Dependencies need owners and dates; change control costed from day one.
- Human approval wherever error cost is high, regardless of model confidence.
