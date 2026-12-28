---
title: Human-in-the-loop harness design
group: Latest — Dec 2026 update
order: 332
---
# Human-in-the-loop harness design

## Definition

Human-in-the-loop (HITL) harness design defines where a running agent pauses for human judgement — approval gates, clarification, steering, escalation — and how those interactions work operationally: queues, timeouts, safe defaults, audit and feedback into improvement. It is a harness feature, not a chat feature: the agent run parks durably, a human decides with full context, and execution resumes, redirects or stops based on that decision.

## Intuition

Autopilot with a pilot: the system flies the routine stretches and hands over for turbulence, ambiguous instructions or landing in bad weather. The design questions are aviation's questions — when does it hand over, how clearly does it present the situation, what happens if the pilot does not respond, and is every handover logged? An agent that asks about everything is a trainee who never soloes; one that never asks is a liability.

## How it works / Formal theory

Interrupt points are designed, not improvised: before irreversible actions, when confidence is low, when policy requires approval, when the agent is stuck (no-progress), or on user request to steer mid-run. Each interrupt packages context for a fast human decision: proposed action, parameters, rationale, evidence, cost, reversibility and alternatives. Decisions — approve, edit, reject, redirect — resume the run from its checkpoint with the decision recorded.

Operational design: approval queues with priority and SLA, routing by expertise/authority (amount thresholds map to approver seniority), timeout-to-safe-default (park or reject, never proceed), and escalation when queues age. Audit captures who decided what, when, with what context shown — essential in regulated settings and for learning: human edits and rejections are labelled data for evals and policy tuning.

```text
interrupt(run, reason, proposal, evidence, risk):
  park run durably; enqueue for approver(role by risk/amount)
  decision in {approve, edit, reject, redirect} -> resume from checkpoint
  timeout T -> safe default (park/reject) + escalate; never auto-proceed
  log: proposal shown, decider, decision, latency — immutable
metrics: approval rate, edit rate, time-to-decide, overturn rate by class
```

Steering mid-run — a human injecting guidance without a full stop — suits long research or drafting tasks; implement as queued messages the loop checks between steps.

## Diagram

```text
+--------------------------------------------------------------------+
| Human-in-the-loop harness design                                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Designed interrupt points: irreversible, low-confidence, stuck, |
| regulated                                                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Park durably; package proposal + evidence + cost for fast       |
| decisions                                                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Queues with routing, SLA, escalation                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Log every decision immutably                                    |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example

Hypothetical: a claims-processing agent auto-approves claims under ₹10,000 with complete documents, queues ₹10,000–₹1,00,000 for adjuster approval with extracted evidence and fraud-score summary, and escalates above ₹1,00,000 or any fraud flag to senior adjusters. Approval queue SLA 4 business hours; timeout parks the claim and notifies the customer of delay rather than auto-paying. Hypothetical first month: 78% auto-processed, median approval time 22 minutes, edit rate 9% (mostly amount corrections) — edits clustered on one document type, prompting an extraction fix that cut edits to 4%. The audit log answers a regulator's question about a specific claim in minutes.

Accessibility of the approval interface matters under time pressure: mobile-friendly decisions, clear risk highlighting and one-tap approve/edit/reject keep median decision time low without sacrificing scrutiny. Approvers working from phones between meetings are the norm in operations teams, not an edge case.

## Comparisons & trade-offs

| HITL mode | Human role | Latency added | Best for |
| --- | --- | --- | --- |
| Approval gate | Authorise proposed action | Minutes–hours | Irreversible/high-value actions |
| Clarification | Supply missing information | User-paced | Ambiguous requests |
| Steering | Redirect mid-run | Low | Long research/drafting |
| Escalation | Take over entirely | Handoff time | Stuck, low-confidence, sensitive |
| Post-hoc review | Audit samples after action | None upfront | Low-risk, high-volume quality control |
| Co-pilot drafting | Edit agent output | Interactive | Writing, coding, analysis |

## Failure modes & traps

- **Approval fatigue:** gating so much that humans rubber-stamp; gate by risk and monitor edit rates.
- **Context-free requests:** "Approve?" without proposal, evidence or cost; decisions become coin flips.
- **Timeout-to-proceed:** silence treated as consent on irreversible actions.
- **No queue ownership:** interrupts waiting on nobody in particular, SLA-free.
- **Decisions not logged:** no audit, no learning signal, disputes unresolvable.
- **Blocking workers:** threads held open awaiting humans instead of durable parking.

## Interview follow-ups

**Q1. Where do you place interrupt points?** Before irreversible/high-impact actions, on low confidence, on no-progress, and where regulation requires human authorisation — designed per action class, not ad hoc.

**Q2. What does the approver see?** Exact proposal and parameters, rationale, evidence, cost, reversibility and alternatives — enough to decide in under a minute for routine cases.

**Q3. What happens on timeout?** Safe default: park or reject with escalation. Silence is never consent for irreversible actions.

**Q4. How do you avoid rubber-stamping?** Gate sparingly by risk, show evidence, track edit/overturn rates, and sample-audit approvals. A 100% approval rate is a warning sign.

**Q5. How do human decisions improve the system?** Edits/rejections become eval cases and policy-tuning data; clusters of edits point at extraction or prompt fixes.

## Deep dive — derivations, edge cases and decision rules

Approval queues obey queueing theory whether or not anyone models them. If interrupts arrive at rate $\lambda$ per hour, each decision takes a reviewer an average of $1/\mu$ hours, and $c$ reviewers staff the queue, utilisation is $\rho = \lambda/(c\mu)$. As $\rho$ approaches one, waiting time does not grow linearly — it explodes, because random arrival bursts have no slack capacity to drain into. Little's law ties the visible backlog to the wait: $L = \lambda W$, where $L$ is the average number waiting and $W$ the average time in queue. A design target of $\rho \le 0.7$ at peak arrival, not at daily average, is what keeps the tail of $W$ compatible with an SLA:

$$\rho = \frac{\lambda}{c\mu} \le 0.7, \qquad L = \lambda W.$$

The same framing prices gate placement. Every action class routed to humans adds its arrival rate to $\lambda$; a class generating many low-risk interrupts does not merely waste reviewer minutes, it raises $\rho$ for the genuinely dangerous classes sharing the queue, delaying them and training reviewers to skim. Separating queues by risk is therefore a latency intervention, not just an organisational preference, and auto-approval thresholds should be set by their effect on total $\lambda$ as much as by per-action risk.

Second, hypothetical example: a vendor-onboarding agent interrupts for bank-detail verification 90 times per day across an 8-hour window, so $\lambda \approx 11.25$ per hour, and each verification takes about 6 minutes, giving $\mu = 10$ per hour per reviewer. Two reviewers yield $\rho = 11.25/20 = 0.56$, comfortable; one reviewer yields $\rho = 1.125$, an unstable queue whose backlog grows without bound despite the daily totals looking almost feasible. Sensitivity check: if a product launch doubles arrivals to $\lambda = 22.5$ per hour, two reviewers sit at $\rho = 1.125$ and the queue again diverges, while three reviewers restore $\rho = 0.75$ — still above the 0.7 comfort line, so either a fourth reviewer at peak hours or narrowing which verifications interrupt (auto-approving exact matches against a trusted registry, say) is required. Note the asymmetry: halving decision time through better evidence packaging doubles $\mu$ and is often cheaper than headcount.

Edge cases: parked runs hold state that can go stale while awaiting decision — prices move, inventory sells, the customer's situation changes — so resume logic must revalidate assumptions rather than blindly executing the approved proposal. Approvers shown the model's rationale before the raw evidence anchor on it; presenting evidence first and rationale second measurably changes scrutiny. Escalation paths that page the same person who already ignored the queue add noise without capacity. Audit logs that record the decision but not the exact context displayed cannot reconstruct whether the approver was misled by the interface. Finally, clarification interrupts aimed at the end user have no queue at all, so their timeout semantics differ: abandoning the run may be correct where parking it forever is not.

Decision rules with thresholds:

- If forecast peak utilisation $\rho$ exceeds 0.7, then add reviewers, narrow interrupt scope, or cut decision time before launch; never staff to the daily average.
- If median time-to-decide exceeds the SLA for two consecutive weeks, then treat it as a scope problem first and a staffing problem second.
- If an action class shows approval above 98% with edits under 1% over 300 decisions, then move it to auto-approval with sampled audit and reclaim its queue capacity.
- If parked state can go stale within the approval SLA, then revalidate prices, availability, and permissions on resume and re-interrupt if they changed materially.
- If reviewers cannot decide routine cases within about two minutes from the packaged context, then redesign the evidence package before blaming reviewer speed.

### Sources

- [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [OpenAI Agents SDK, human-in-the-loop](https://openai.github.io/openai-agents-python/human_in_the_loop/)

## Cheat sheet

- Designed interrupt points: irreversible, low-confidence, stuck, regulated.
- Park durably; package proposal + evidence + cost for fast decisions.
- Queues with routing, SLA, escalation; timeout parks, never proceeds.
- Log every decision immutably; mine edits for improvements.
- Monitor approval/edit rates — rubber-stamping is a failure mode.

HITL capacity planning is part of the design: forecast interrupt volume per thousand runs, staff queues to the SLA at peak rather than average, and degrade gracefully — narrowing auto-approval scope — when queues saturate, instead of letting waits silently stretch until users abandon the process.
