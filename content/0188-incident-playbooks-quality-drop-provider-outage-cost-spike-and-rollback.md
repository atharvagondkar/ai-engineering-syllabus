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

## Cheat sheet
- Spine: detect → triage scope → mitigate → communicate → review.
- Mitigation menu: rollback, fallback provider, disable, caps, stricter guardrails.
- Rollback rehearsed, minutes-scale, immutable prior releases.
- Spend caps enforce, not just alert.
- Every incident adds eval cases and monitoring.
