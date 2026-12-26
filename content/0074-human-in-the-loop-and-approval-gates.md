---
title: Human-in-the-loop and approval gates
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 74
---
# Human-in-the-loop and approval gates

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition
Human-in-the-loop (HITL) design inserts human judgement at defined points in an automated or agentic process: approval gates before consequential actions, review queues for uncertain outputs, escalation paths for failures, and feedback capture that improves the system. Approval gates block execution until a human confirms, edits, or rejects a proposed action with its exact parameters.

## Intuition
Autopilot still has pilots, and for good reason: automation handles the routine, humans handle judgement, accountability, and the unexpected. The design question is not whether humans are involved, but where their attention buys the most safety per minute — because attention is scarce and rubber-stamping is the failure mode of badly placed gates.

## How it works / Formal theory
Gate placement follows risk: irreversible, financial, external-facing, or low-confidence actions require approval; reversible low-risk actions proceed with audit. Effective gates present the decision compactly — proposed action, parameters, evidence, expected effect, alternatives — and support approve, edit, and reject. Confidence-based routing sends uncertain cases to humans while automation handles the confident majority, with thresholds tuned on measured error rates.

```
route to human if: risk_class high OR confidence < threshold OR policy requires
gate UX: action + parameters + evidence + effect + approve/edit/reject
measure: approval rate, edit rate, override outcomes, queue latency, reviewer agreement
```

Feedback from gates — edits and rejections with reasons — becomes training and evaluation data. Reviewer operations need staffing models: queue volume, handling time, SLA by urgency, and protection against fatigue through batching, prioritisation, and interface design.

## Diagram

```text
+---------------------------+
| Proposed action           |
+---------------------------+
              |
              v
+---------------------------+
| Risk / confidence gate    |
+---------------------------+
              |
              v
+---------------------------+
| Human approve/edit/reject |
+---------------------------+
              |
              v
+---------------------------+
| Execute approved action   |
+---------------------------+
              |
              v
+---------------------------+
| Audit decision            |
+---------------------------+
              |
            `-- fail / no: block, escalate, or roll back
```

## Worked example
Hypothetical: an agent drafts customer refund decisions. Initially every refund needs approval; reviewers face 800 items daily, approval rate hits 99%, and a wrong refund sails through — the gate existed but attention did not. Redesign: auto-approve refunds under a threshold with high model confidence and clean policy match (70% of volume), gate the rest with evidence summaries. Queue drops to 240 daily, reviewer edit rate rises to a meaningful 11%, and error rate falls. Fewer, better gates produced more safety.

## Comparisons & trade-offs
| Pattern | Strength | Weakness |
|---|---|---|
| Approve every action | Maximum oversight | Fatigue, rubber-stamping, latency |
| Risk/confidence routing | Attention where it matters | Threshold tuning, misses below bar |
| Post-hoc audit sampling | Fast, catches systemic issues | Harm may already occur |
| Human edits draft | Quality plus feedback data | Handling time per item |
| Escalation only | Minimal friction | Silent failures unreviewed |

## Failure modes & traps
- Gates so frequent that reviewers approve reflexively.
- Approval UI hiding parameters or evidence, making review theatre.
- No SLA or staffing for queues; approvals become the bottleneck nobody owns.
- Feedback from edits discarded instead of improving prompts, tools, and evals.
- Accountability ambiguity: human approved, model proposed, nobody owns outcome.
- Confidence scores uncalibrated, routing the wrong cases to humans.

## Practical playbook
Classify actions by reversibility, financial impact, external visibility, and regulatory sensitivity; assign gate policy per class and review it as reliability data accumulates. Design the review interface for decision speed: headline action, key parameters, evidence snippets, model confidence with calibration context, and one-click approve/edit/reject with reason capture. Instrument the loop: queue latency, approval and edit rates, downstream outcomes of approved versus auto-executed actions, and reviewer agreement on sampled double-reviews. Staff and schedule queues as operations with SLAs, escalation for ageing items, and fatigue management. Feed edits and rejections into eval sets and prompt/tool improvements on a regular cadence, closing the loop visibly so reviewers see their impact.

Expand automation gradually: when a gated category shows sustained near-perfect approval with good outcomes, trial auto-execution with audit sampling; when incidents occur, re-tighten. This ratchet, driven by data, balances safety against attention economics.

Reviewer quality management mirrors other expert operations: training with example cases, calibration sessions where reviewers judge the same items, and quality sampling of decisions. Without it, gate outcomes vary by reviewer and shift, undermining both safety and the feedback data used for improvement. Protect reviewers from harmful content exposure where relevant, rotate queues, and monitor decision latency drift as a fatigue signal. The human side of human-in-the-loop is an operation to run professionally, not a queue to dump on whoever is nearby.

Accessibility of review tooling matters too, since reviewers using assistive technology must be able to judge evidence and act at the same speed as colleagues.

Where reviewers disagree with the model frequently in one category, treat that as a product signal to fix upstream data, policy clarity, or tooling rather than simply adding reviewers.

## Interview follow-ups
**Q1: Where do approval gates belong?** Before irreversible, financial, external, or low-confidence actions; not on every routine step.
**Q2: Rubber-stamping — causes and fixes?** Excess volume, poor UI, no feedback; fix with risk routing, evidence-rich gates, measured outcomes.
**Q3: Confidence-based routing requirements?** Calibrated confidence, thresholds tuned on error rates, audit of auto-executed cases.
**Q4: Feedback loop value?** Edits/rejections become eval and training data; visible impact sustains reviewer quality.
**Q5: Queue operations essentials?** Staffing model, SLAs, prioritisation, fatigue management, escalation for ageing items.

## Cheat sheet
- Gate by risk and confidence, not uniformly.
- Gate UI: action, parameters, evidence, effect, approve/edit/reject.
- Measure approval/edit rates and downstream outcomes.
- Feedback becomes evals and improvements.
- Expand automation by measured reliability ratchet.
