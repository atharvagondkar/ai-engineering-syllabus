---
title: Guardrails around money-moving/irreversible actions
group: TRACK C — AI Engineering (builder track)
order: 158
---
# Guardrails around money-moving/irreversible actions

## Definition
Guardrails around money-moving or irreversible actions are the deterministic controls that sit between an agent's proposed action and its execution: amount limits, allowlists, dual approval, cooling-off periods, simulation/dry-run previews, and hard blocks on action classes the agent may never perform alone. The defining principle is asymmetry — a wrong read costs an apology, a wrong payment, deletion, or sent contract may be unrecoverable — so controls scale with irreversibility and value, and they are enforced in code and infrastructure, never by asking the model to be careful.

## Intuition
Banks do not rely on tellers promising to be careful with large transfers; they use limits, second signatures, and audit trails. An LLM agent is a teller who is fluent, fast, occasionally hallucinates account numbers, and can be talked into things by text in documents it reads. The guardrail design question is never "do we trust the model?" but "what is the largest loss possible if the model is fully manipulated right now?" — and then engineering that number down to something survivable.

## How it works / Formal theory
Classify every tool action on two axes: reversibility (read-only, reversible write, compensatable, irreversible) and magnitude (amount, records affected, external visibility). Policy maps the class to controls:

```text
read-only                     -> execute, log
reversible write              -> execute, log, undo path tested
compensatable (refundable)    -> limits per action/day, idempotency key
irreversible or > threshold   -> human approval with exact payload,
                                 dual control above second threshold,
                                 cooling-off for beneficiary changes
```

Supporting controls: beneficiary/payee allowlists with out-of-band verification for additions; velocity limits (max N payments per hour, max cumulative value per day) that trip circuit breakers; dry-run simulation showing resulting balances and affected records; separation of duties so the identity proposing cannot approve; and kill switches that revoke the agent's credentials instantly. Approval interfaces must show the exact payload — amount, destination, account identifiers — rendered by trusted code from the structured action, not the model's summary of it, because a manipulated model can summarise a fraudulent payment as routine.

## Diagram

```text
  agent intent: "pay $4,200 to vendor X"
        |
        v
  [policy check]--over limit/new payee--> [human approval: exact payload]
        | within limits                         | approve / reject
        v                                       v
  [execute: idempotency key, dual control] --> [ledger + audit record]
        |
        +-- irreversible: no undo path, so gate BEFORE execution
```

## Worked example
Hypothetical: an accounts-payable agent paying supplier invoices. Policy: auto-pay invoices under $1,000 from allowlisted suppliers with matching purchase orders; $1,000–$10,000 needs one human approval; above $10,000 needs two approvers; any new beneficiary needs out-of-band callback verification plus a 24-hour cooling-off before first payment; daily auto-pay cap $25,000. A prompt injection in a supplier email PDF tries to redirect a $4,800 payment to a new account: the beneficiary is not allowlisted, cooling-off applies, and the approval screen shows the unfamiliar destination — three independent controls each suffice to stop it. Legitimate throughput stays high because 92% of invoices (hypothetical) fall in the auto-pay band.

## Comparisons & trade-offs
| Control | Stops | Friction | Weakness |
|---|---|---|---|
| Amount thresholds | Large single losses | Approvals queue | Salami-slicing many small payments |
| Velocity/daily caps | Salami attacks, runaway loops | Occasional legitimate blocks | Needs tuning per workflow |
| Allowlists + cooling-off | Beneficiary redirection fraud | Slow onboarding of new payees | Allowlist itself must be protected |
| Dual approval | Single manipulated approver | Slowest | Collusion, rubber-stamping |
| Dry-run preview | Accidental wrong-scope actions | Extra step | Only helps if humans read it |

## Failure modes & traps
Approval fatigue turning humans into a rubber stamp — measure approval latency and rejection rates; near-100% instant approvals mean the control is decorative. Thresholds set so high they never bind, or so low everything queues and staff route around the system. The model splitting one payment into sub-threshold chunks, whether by manipulation or misguided helpfulness — aggregate by beneficiary and time window. Guardrails implemented in the prompt ("never pay more than X") instead of the execution path. Undo paths that exist on paper but were never tested under real provider constraints, such as refund windows. And credentials broader than policy: if the agent's API key can bypass the approval service, the policy is a suggestion.

## Interview follow-ups
**Q: What is the first guardrail you would add?** A: Hard amount and velocity limits enforced in the execution service, with credentials scoped so the agent cannot bypass them. That bounds worst-case loss immediately.
**Q: How do you prevent salami-slicing under thresholds?** A: Aggregate limits per beneficiary, per day, and per run; anomaly detection on payment patterns; approvals triggered by cumulative exposure, not just single actions.
**Q: What must an approval screen show?** A: The exact structured payload rendered by trusted code — amount, destination identifiers, source account, and what changed versus history — never the model's paraphrase.
**Q: New beneficiary fraud — defence?** A: Allowlist, out-of-band verification using previously known contact details, cooling-off period, and lower first-payment limits.
**Q: How do you test guardrails?** A: Red-team with injected documents, boundary-value tests at thresholds, chaos drills on kill switches, and periodic review of approval quality metrics.

## Implementation notes
Put policy in a dedicated service or library that every execution path must call, with unit tests at boundary values — exactly at threshold, one cent above, cumulative cap reached mid-batch. Log policy decisions with the rule that fired, so audits can explain why an action was allowed, not merely that it happened. Make limits configuration, not code, so risk teams can tighten them during an incident without a deploy, and protect that configuration with its own change control. Design the human queue for quality: batch low-risk approvals, highlight anomalies (new beneficiary, amount far from history, unusual hour), and require approvers to type or confirm key fields for the largest actions. Track guardrail metrics — block rate, approval rate, time-to-approve, overrides — and review them like financial controls, because they are. Finally, rehearse the bad day: a tabletop exercise where the agent has made a wrong payment, walking through kill switch, provider recall, customer communication, and evidence preservation, will reveal gaps no design document will.

## Cheat sheet
- Bound worst-case loss assuming full model manipulation.
- Classify by reversibility × magnitude; map classes to controls in code.
- Thresholds + velocity caps + allowlists + cooling-off + dual control.
- Approvals show exact payloads rendered by trusted code.
- Scoped credentials; kill switch; tested undo/recall paths.
- Monitor approval quality — instant 100% approval means no control.
