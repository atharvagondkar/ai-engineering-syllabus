---
title: A/B and shadow deployments of model/prompt versions
group: TRACK C — AI Engineering (builder track)
order: 187
---
# A/B and shadow deployments of model/prompt versions

## Definition
A/B deployments split live traffic between model/prompt versions to measure real-world impact on quality, engagement, cost, and latency with statistical rigor. Shadow deployments run a candidate version on mirrored production traffic without serving its outputs, comparing behaviour safely before any user sees it. Together they de-risk change: shadow catches crashes, cost, and gross divergence; A/B measures outcomes only real users can reveal.

## Intuition
Shadow mode is a dress rehearsal with a real audience behind glass — the new actor performs, nobody's evening depends on it. A/B testing is alternating cast members across nights and counting applause properly. Skipping both and shipping to everyone is opening night with an unrehearsed lead: occasionally fine, eventually a story you tell with regret.

## How it works / Formal theory
Shadow: duplicate requests to candidate, log outputs, compare against production via deterministic checks and judge scoring; watch latency, error, and cost deltas. No user impact, but double inference cost for shadowed share and care with side-effecting tools — shadow must never execute real actions. A/B: randomise at user or session level (not request, to avoid inconsistent experience), pre-register primary metric and guardrails, size for detectable effect, run to significance without peeking:

```text
sample per arm ≈ 16 × σ² / δ²   (rough, for 80% power, α=0.05)
guardrails: quality floor, p95 latency, cost/task, guardrail hits
decision: ship if primary improves AND guardrails hold;
          else iterate or abandon — decided by pre-set rules
```

Stratify analysis by segment; aggregate wins can hide harm to a minority cohort. Novelty effects and day-of-week patterns argue for minimum runtimes covering weekly cycles.

## Diagram

```text
  live traffic --+--> [champion: current release] --> users
                 |
                 +--> [challenger: shadow] --> logged, not shown
                 |
                 +--> [A/B: x% challenger] --> users, compare metrics
  shadow = safety/cost check with zero user risk
  A/B = real outcome metrics; guardrails auto-stop a bad arm
```

## Worked example
Hypothetical: replacing a support model with a cheaper fine-tune. Shadow on 20% of traffic for a week: candidate matched production quality within 0.4 points by judge scoring, cost 61% less, but p95 latency was 300 ms higher and format errors appeared in 0.8% of shadow outputs — fixed before exposure. A/B at 10% then 50%: resolution rate equal, satisfaction equal, cost per resolved ticket down 55%. Ship decision made on pre-registered criteria. Total elapsed: three weeks, zero user-facing incidents.

## Comparisons & trade-offs
| Method | User risk | Measures | Cost |
|---|---|---|---|
| Offline eval only | None | Benchmark quality | Eval compute |
| Shadow deployment | None | Live-input behaviour, cost, latency | Duplicate inference |
| Canary (small % live) | Small | Real outcomes, early warning | Monitoring effort |
| A/B test | Controlled | Causal impact on metrics | Traffic, time, analysis |

## Failure modes & traps
Shadow systems executing tool side effects — sending emails twice. A/B randomisation at request level giving users inconsistent behaviour and contaminating metrics. Peeking and stopping early on lucky noise. Underpowered tests declaring "no difference" when the test could not detect one. Primary metric gaming: engagement up, quality or trust down, guardrails ignored. Segment harm hidden in aggregates. Shadow traffic biased to easy requests because mirroring excludes large payloads. And experiments without owners or end dates, leaving stale variants running for months.

## Interview follow-ups
**Q: Shadow versus A/B — when each?** A: Shadow first for safety, cost, divergence on live inputs; A/B when user outcomes must decide. Often shadow → canary → A/B.
**Q: Randomisation unit?** A: User or session for consistent experience and clean metrics; request-level only for stateless, invisible changes.
**Q: Sizing an A/B test?** A: From baseline variance and minimum effect worth detecting; pre-register metrics, guardrails, and stopping rules.
**Q: Shadow safety rules?** A: No side effects, data handling equal to production, cost caps, sampled mirroring if full duplication is dear.
**Q: Inconclusive result?** A: Check power and segment effects; decide on cost/risk grounds explicitly rather than claiming equivalence.

## Implementation notes
Build traffic splitting and shadow mirroring into the serving layer once, so every change can use them without bespoke work. Automate comparison reports: quality scores, latency, cost, errors, guardrail rates by arm and segment. Pre-register experiments in a lightweight registry with owner, hypothesis, metrics, and end date; review stale experiments monthly. Ensure logging captures version assignment for every request so analysis joins cleanly. For shadow, scrub or govern mirrored data exactly as production data, since it is production data. Combine with eval gates: offline evidence earns shadow, shadow earns canary, canary earns A/B or full rollout. Communicate results with confidence intervals and segment breakdowns, not naked percentages. The discipline is statistical honesty under shipping pressure.

Experimentation velocity is itself a capability: teams that can shadow and A/B cheaply make smaller, safer changes more often, compounding improvements. Invest in the platform once — splitting, logging, analysis templates — and measure experiment cycle time as a team metric. Guard against experiment debt by expiring stale tests and cleaning up variant code paths; abandoned flags become unversioned behaviour. When results are negative, publish them with the same prominence as wins, or the organisation will re-run the same losing ideas under new names. The registry of past experiments is institutional memory worth curating.

Statistical discipline also means deciding in advance what result would change your mind. An experiment whose outcome cannot alter the decision is theatre consuming traffic; write the decision rule before launch, including the inconclusive case, and honour it when the numbers arrive.

## Cheat sheet
- Shadow: mirrored traffic, no user impact, no side effects.
- A/B: randomise by user/session, pre-register metrics and guardrails.
- Size for detectable effect; do not peek-and-stop.
- Analyse segments; aggregates hide harm.
- Path: offline eval → shadow → canary → A/B → rollout.
