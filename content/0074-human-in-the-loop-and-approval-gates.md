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

## Deep dive — derivations, edge cases and decision rules

An approval gate is a queue with a human server, and queueing theory predicts its failure mode precisely. If items arrive at rate $\lambda$ per hour and a reviewer clears $\mu$ per hour, utilisation is $\rho=\lambda/\mu$; as $\rho\to1$, waiting time explodes roughly like $1/(1-\rho)$, so a gate staffed to exactly match average volume guarantees long delays at every burst. Worse, review quality is not constant in $\rho$: a reviewer facing an unbounded queue rationally switches from inspecting to rubber-stamping, so the gate's detection probability collapses at exactly the load where you needed it. The design variable is therefore not "human or no human" but which items consume scarce human attention.

That allocation should be by expected loss. For an item where the model errs with probability $e$, an undetected error costs $L$, and human review catches errors with probability $q$, gating is worthwhile when $eLq$ exceeds the review cost $r$ plus delay cost. Equivalently, auto-approve when

$$e < \frac{r}{Lq}.$$

Note what is absent: model confidence as a raw number. What matters is calibrated error probability for this item class, the loss asymmetry, and realistic reviewer catch rate — which must be measured with seeded errors, because self-reported vigilance is fiction.

**Second worked example (hypothetical).** A claims agent proposes payouts. Review costs \$4 of adjuster time; a wrong payout averages \$600 loss; reviewers catch 85% of errors shown to them. The auto-approve threshold is $e<4/(600\times0.85)\approx0.78\%$. If the model errs on 3% of clean, well-documented claims under \$200 (where $L$ is smaller, say \$120), the threshold there is $3.9\%$, so those can flow automatically, while large or ambiguous claims gate. Sensitivity: if reviewer catch rate is really 50% under load rather than 85%, thresholds tighten by 70% — staffing and queue length are safety parameters, not operational details. Audit a random 2% of auto-approved items anyway; without that sample you cannot estimate $e$ for the auto-approved population, and drift becomes invisible.

Edge cases are mostly about attention and accountability. Approval fatigue makes the hundredth item effectively unreviewed, so randomise order and insert known-bad canaries to measure live catch rate. Diff-blindness: showing the model's polished rationale anchors the reviewer; show evidence and the proposed action, with the rationale collapsed or clearly labelled as advocacy. Authority gradients cut both ways — junior reviewers defer to the system, senior ones override correct outputs on hunches — so record override outcomes and feed them back. Timeouts need a defined default: for irreversible actions, no-response must mean no-action, never implicit approval. Batch approval ("approve all 50") quietly converts fifty decisions into one; cap batch size for high-loss classes.

Decision rules: gate by expected loss, not by action category alone; keep utilisation below roughly 0.7 so queues absorb bursts without quality collapse; present the minimum evidence needed to verify, including what the model did *not* check; make reject-and-edit as easy as approve, or reviewers will approve flawed items to avoid friction; and publish gate metrics — volume, catch rate on canaries, override rate, time-to-decision — because a gate nobody measures is theatre that also slows you down. Revisit thresholds quarterly against audited error rates, because a threshold calibrated on last year's model silently misallocates attention as the model, the case mix, and reviewer staffing all change underneath it.

### Sources
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155)

## Cheat sheet
- Gate by risk and confidence, not uniformly.
- Gate UI: action, parameters, evidence, effect, approve/edit/reject.
- Measure approval/edit rates and downstream outcomes.
- Feedback becomes evals and improvements.
- Expand automation by measured reliability ratchet.
