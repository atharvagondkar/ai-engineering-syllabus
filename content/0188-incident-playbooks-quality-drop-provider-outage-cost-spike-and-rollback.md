---
title: Incident playbooks (quality drop, provider outage, cost spike) and rollback
group: TRACK C — AI Engineering (builder track)
order: 188
---
# Incident playbooks (quality drop, provider outage, cost spike) and rollback

## Definition
Incident playbooks are pre-written, rehearsed response procedures for LLM-specific failures: quality drops, provider outages, cost spikes, and the rollback mechanics that restore a known-good release. They define detection signals, severity levels, immediate mitigation, communication, and post-incident review. The defining trait of LLM incidents is ambiguity — the system is up, fluent, and wrong — so playbooks must cover judgement calls, not only restarts.

## Intuition
Fire drills exist because nobody improvises well in smoke. When quality craters at 2 a.m., the on-call engineer should execute decisions made calmly in advance: which dashboard confirms it, which release to roll back to, who approves disabling a feature, what users are told. Playbooks convert panic into procedure and make response quality independent of who is awake.

## How it works / Formal theory
Each playbook follows a spine: detect (alert, threshold), triage (scope: which version, segment, feature), mitigate (rollback, feature-flag off, route to fallback model/provider, tighten guardrails, cap spend), communicate (internal status, user messaging), resolve, and review. LLM-specific mitigations include reverting prompt/model release, switching provider, disabling tools or agent autonomy, enabling stricter output filters, and shedding load. Cost-spike playbooks add hard budget caps and kill switches per feature or API key:

```text
severity: SEV1 user harm / data exposure / runaway spend
          SEV2 major quality drop or outage of core feature
          SEV3 degraded quality, workaround exists
mitigation menu: rollback release | fallback provider | disable feature
                 | read-only mode | spend cap | stricter guardrails
```

Rollback must be a rehearsed, minutes-scale operation: immutable prior releases, traffic routing by version, and data/schema compatibility checked in advance.

## Diagram

```text
  alert: quality drop | provider outage | cost spike
        |
        v
  [triage: release? provider? traffic? data?] --> [mitigate first:
        |                                          rollback / failover
        v                                          / rate-limit]
  [communicate: status, impact] --> [root cause] --> [eval case +
                                                      playbook update]
```

## Worked example
Hypothetical: sampled quality dropped 9 points within an hour of a prompt release; guardrail hits tripled. Playbook execution: on-call confirmed scope (new release only, all segments), rolled traffic back to the previous release in 4 minutes, quality recovered, and the release was quarantined for analysis. Root cause: an edited few-shot example taught an unsafe shortcut. Contrast a provider outage the following month: fallback routing to a secondary provider kept the feature up at slightly lower quality, with user-facing status messaging from the playbook template. Both incidents closed with reviews adding eval cases reproducing the failures.

## Comparisons & trade-offs
| Incident | First mitigation | Key risk | Prevention |
|---|---|---|---|
| Quality drop after release | Rollback release | Slow detection without quality monitoring | Eval gates, canary |
| Provider outage | Fallback provider/model | Behaviour differences, capacity | Multi-provider readiness, drills |
| Cost spike | Spend caps, kill switch, find loop | Bill shock, abuse | Budgets, rate limits, alerts |
| Safety/guardrail failure | Disable feature/tools, stricter filters | User harm, reputational | Red-teaming, guardrail metrics |
| Data exposure via outputs | Disable, preserve evidence, notify | Legal/regulatory duties | PII controls, access reviews |

## Failure modes & traps
Playbooks written once, never rehearsed, referencing dashboards that moved. Rollback blocked by schema or index changes shipped with the release. No fallback provider contracted or tested, discovered during the outage. Spend caps that alert but do not enforce. Quality incidents undetected because monitoring watches uptime only. Communication improvised under pressure, over- or under-stating impact. Post-incident reviews that blame individuals instead of adding eval cases and gates. And on-call rotations without authority to disable features, forcing escalation while harm continues.

## Interview follow-ups
**Q: First move on a quality-drop alert?** A: Confirm scope by version/segment, then rollback to the last known-good release while investigating — mitigate before diagnosing.
**Q: Provider outage readiness?** A: Tested fallback provider/model, capacity and quality deltas known, routing switch rehearsed, status messaging templated.
**Q: Cost spike controls?** A: Enforced per-feature/key budget caps, kill switches, hourly cost alerts, loop detection in agent workflows.
**Q: What makes rollback reliable?** A: Immutable releases, version routing, compatibility checks, regular rollback drills with timing.
**Q: Post-incident outputs?** A: Timeline, root cause, eval cases reproducing failure, gate/monitoring improvements, owners and deadlines.

## Implementation notes
Write playbooks with the on-call engineers who will execute them, keep them short enough to use under stress, and link each alert directly to its playbook. Rehearse quarterly with game days: simulate a bad release, a provider failure, a cost loop, and time the mitigation. Grant on-call explicit authority to rollback and disable features without approval chains. Maintain a status-communication template set reviewed by legal/comms in advance. Track incident metrics — detection time, mitigation time, recurrence — and review trends monthly. Ensure evidence preservation: traces and logs retained for analysis, with privacy controls. Feed every incident into eval sets and monitoring; an incident that does not change a gate, alert, or playbook will recur. Severity definitions should include quality and safety harm, not only downtime, so fluent-but-wrong failures get the response they deserve.

Communication during LLM incidents needs pre-agreed language for quality failures, which are harder to describe than downtime: what is affected, since when, what users should do, and when the next update arrives. Support teams need talking points and authority to offer remedies without waiting for engineering. After mitigation, resist declaring victory until quality metrics confirm recovery on live traffic, since rollbacks can introduce their own surprises. Track time-to-detect separately from time-to-mitigate; most LLM incidents are lost in detection, where fluent wrongness hides for hours before anyone with authority believes the signal.

## Deep dive — derivations, edge cases and decision rules

### Harm is an integral, and detection is part of it

Incident cost is rarely a step function; it accumulates. If traffic arrives at rate $\lambda(t)$, a fraction $f$ is exposed to the fault, and each exposed request carries expected harm $h$ (a wrong answer acted on, a dollar of runaway spend, a support contact), total harm is

$$H=\int_{t_0}^{t_1} \lambda(t)\,f(t)\,h\,dt$$

where $t_0$ is fault introduction, not detection. Every term is a lever: canarying shrinks $f$, monitoring shrinks $t_1-t_0$, and guardrails shrink $h$ by catching bad outputs before users act. Error-budget burn rate operationalises the time term. Against a $99.9\%$ monthly objective, the budget allows about $43$ minutes of full outage equivalent; burning at $14.4\times$ the sustainable rate exhausts a month of budget in roughly two days, and at $144\times$ in about five hours, which is why multi-window burn alerts page on fast burn and merely ticket on slow burn. Quality incidents need an analogous budget — say, sampled quality below floor for more than $X$ user-hours per month — or fluent-but-wrong failures never acquire the organisational urgency that downtime gets for free.

### A bad release at a travel-booking assistant

Imagine a hypothetical assistant handling $18{,}000$ requests an hour at peak. A prompt release reaches $25\%$ of traffic before sampled quality alerts fire $35$ minutes later; review shows $12\%$ of exposed answers quote a fare rule incorrectly. Exposed requests in that window: $18{,}000\times0.25\times(35/60)\approx2{,}625$, of which about $315$ carried the wrong rule. Rollback by traffic repointing takes $9$ minutes, adding roughly $675$ exposed requests and $81$ more bad answers, for a total near $396$ affected users. Sensitivity check: had the release gone to $100\%$ immediately, the same detection delay produces about $1{,}260$ bad answers before rollback even starts — four times the harm from the rollout decision alone. Had detection taken $5$ minutes instead of $35$, exposed bad answers fall to about $45$ plus rollback tail, showing that alert latency and rollout fraction are interchangeable currencies. A cost-spike variant of the same incident: a retry loop tripling tokens per request at $\$0.03$ baseline adds $\$0.06$ per request, which at $18{,}000$ requests an hour is $\$1{,}080$ an hour until a spend cap bites.

### Playbook assumptions that collapse under stress

Rollback assumes the previous release still works against current data; a schema migration, re-embedded index or rotated credential shipped alongside can make the known-good version the new outage. Fallback providers fail correlatedly when everyone fails over at once, or quietly differ in refusal behaviour, output format and data-residency terms that legal approved only for the primary. Spend caps that alert without enforcing convert a control into a notification. Communication templates age badly: status pages promising updates every $30$ minutes become a second incident when nobody posts. Evidence evaporates when traces rotate on a $7$-day retention while the post-incident review happens on day $10$. And the human system matters — an on-call engineer who needs three approvals to disable a feature will watch harm accumulate while escalating, which is a design flaw, not a courage deficit.

### Escalation and mitigation thresholds

- If sampled quality drops more than $5$ points against the release baseline for $15$ minutes, then roll back first and diagnose on the quarantined release, not on live users.
- If burn rate exceeds $14\times$ over a one-hour window, then page; if it exceeds $3\times$ over six hours, then open a same-day ticket with an owner.
- If projected spend at the current rate exceeds $150\%$ of the daily feature budget, then enforce the cap automatically — degrade to a smaller model or queue — rather than alerting a human to decide.
- If fallback capacity has not been load-tested within the quarter, then treat failover as unavailable in severity calculations and shorten canary steps accordingly.
- If mitigation is not achieved within $30$ minutes of a SEV1 declaration, then escalate to incident command with authority to disable the feature entirely.

### Sources

- [Google SRE Book: Managing Incidents](https://sre.google/sre-book/managing-incidents/)
- [NIST SP 800-61 Rev. 3, Incident Response Recommendations](https://doi.org/10.6028/NIST.SP.800-61r3)

## Cheat sheet
- Spine: detect → triage scope → mitigate → communicate → review.
- Mitigation menu: rollback, fallback provider, disable, caps, stricter guardrails.
- Rollback rehearsed, minutes-scale, immutable prior releases.
- Spend caps enforce, not just alert.
- Every incident adds eval cases and monitoring.
