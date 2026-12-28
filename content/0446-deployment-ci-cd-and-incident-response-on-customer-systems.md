---
title: Deployment, CI/CD and incident response on customer systems
group: Latest — Dec 2026 update
order: 446
---
# Deployment, CI/CD and incident response on customer systems

> L20. Forward Deployed Engineering (FDE) syllabus (2026)

## Definition

Deployment, CI/CD, and incident response on customer systems covers how FDE-built AI reaches production inside customer infrastructure and what happens when it misbehaves: release processes compatible with customer change control, eval-gated pipelines, rollback authority, on-call boundaries between vendor and customer, and incident communication. The AI-specific incidents are quality drops, cost spikes, and unsafe actions — often without any system being "down" — so detection and response must watch behaviour, not only availability.

## Intuition

In vendor SaaS, you deploy when ready and page your own team. In customer systems, releases negotiate with change windows, security approvals, and freezes; incidents involve two organisations, two status pages, and users who blame the tool in front of them. Pre-agreeing release mechanics, rollback authority, and incident roles before launch converts the first incident from a political negotiation into an executed plan.

## How it works / Formal theory

Release design: artefacts versioned and signed; environments (dev/staging/prod) inside customer boundary where required; pipeline gates include unit tests, eval suites, security scans, and customer approval steps; deployment patterns (canary by cohort, feature flags, blue/green) sized to customer change policy; rollback tested, including prompt/model/index versions independently. Incident design: severity definitions covering quality and safety, not only downtime; detection via quality/cost/latency alerts and user reports; roles (incident commander, customer liaison, comms owner) named per side; communication templates with cadence; post-incident review with action items tracked to closure.

```text
incident severity sketch (AI system):
  SEV1: unsafe actions / data exposure / full outage -> kill switch, exec comms
  SEV2: quality drop beyond gate threshold / major workflow broken
  SEV3: degraded latency/cost, partial feature loss
  SEV4: cosmetic, single-user issues
response loop: detect (alerts + reports) -> triage severity -> mitigate
  (rollback / flag off / route to human) -> communicate on cadence
  -> root cause -> eval case added -> fix gated by regression suite
rollback authority: pre-agreed who can revert without approval, and how fast
```

On-call boundaries need explicit RACI: vendor FDE/platform team versus customer IT/application owners, hours of coverage, escalation paths, and access for debugging (break-glass procedures). Quality incidents need a playbook distinct from outages: freeze changes, compare current metrics against gate baselines, check for upstream changes (model version, data pipeline, source system), sample failing cases, roll back the suspect change, and add failures to the golden set before re-release.

## Diagram

```text
+--------------------------------------------------------------------+
| Deployment, CI/CD and incident response on customer systems        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Releases: signed artefacts, eval gates, customer approvals,     |
| canary, independent rollback per version type                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Severity covers unsafe actions, quality drops, cost spikes -    |
| not only downtime                                                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Detect with quality/cost/escalation alerts                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Pre-agree rollback authority, incident roles, comms templates,  |
| on-call RACI                                                       |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: three weeks after launch, a claims agent's escalation rate jumps from 12% to 23% over two hours; availability is perfect. Quality alerting (judge scores on sampled traces, escalation-rate monitor) pages the FDE before the customer notices. Triage finds a model-provider version change rolled out that morning altered extraction behaviour on scanned documents. Mitigation: routing pins back to the previous model version under pre-agreed rollback authority, escalation rate normalises within 40 minutes. Communication follows the template: initial notice at 30 minutes with impact and mitigation, update at resolution, written summary next day. Post-incident actions: model versions pinned with upgrade eval gates, scanned-document slice added to the golden set, provider change notifications subscribed. In this hypothetical, the customer's trust increases after the incident because detection, authority, and communication were designed before they were needed.

## Comparisons & trade-offs

| Dimension | Vendor SaaS | Customer systems |
|---|---|---|
| Release cadence | Vendor-controlled, frequent | Change windows, approvals, freezes |
| Rollback | Vendor executes instantly | Pre-agreed authority required |
| On-call | Vendor team | Split RACI, break-glass access |
| Incident comms | Vendor status page | Joint templates, customer channels |
| Detection | Vendor telemetry | Customer-boundary telemetry, shared alerts |
| Quality incidents | Vendor eval monitoring | Joint baselines and gate thresholds |

## Failure modes & traps

- **Availability-only monitoring**: quality collapse with green dashboards; alert on judge scores, escalation, cost.
- **Rollback authority unclear**: incident waits for approvals while users absorb damage.
- **Model/prompt versions unpinned**: upstream change silently alters behaviour; pin and gate upgrades.
- **No joint incident roles**: two organisations debugging in parallel without a commander or comms owner.
- **Failures not added to evals**: same regression ships again next release.
- **Change-freeze surprise**: release plan collides with customer freeze calendar; plan around it.

## Interview follow-ups

**Q1. Design release process inside a customer environment.** Signed versioned artefacts, eval/security gates, customer approval steps, canary by cohort, tested rollback of code/prompt/model/index independently.

**Q2. Quality drops but nothing is down. Response?** Quality alerts trigger triage: compare against gate baselines, check upstream model/data changes, sample failures, roll back suspect change, communicate, add eval cases.

**Q3. How do you split on-call with the customer?** Explicit RACI, coverage hours, escalation paths, break-glass access, joint incident roles and comms templates agreed pre-launch.

**Q4. Who can roll back, and how fast?** Pre-agreed authority for defined triggers, exercised without committee approval; rehearsed in game days.

**Q5. What goes in incident communication?** Impact, scope, mitigation, next update time; cadence honoured even when the update is "still investigating".

## Deep dive — derivations, edge cases and decision rules

Incident performance decomposes into detection, triage, mitigation and verification, and only the sum is visible to the customer: $\mathrm{MTTR}=T_{\mathrm{detect}}+T_{\mathrm{triage}}+T_{\mathrm{mitigate}}+T_{\mathrm{verify}}$. On customer systems the FDE rarely controls all four terms; detection may depend on the customer's monitoring, mitigation on their change window, verification on their business users. The error budget converts reliability into a spendable allowance. For an SLO of $99.9\%$ over thirty days, the budget is $0.1\%$ of $43{,}200$ minutes, about $43$ minutes of full unavailability, and burn rate measures how fast that allowance is being consumed relative to plan.

$$B=(1-\mathrm{SLO})\times T_{\mathrm{window}}, \qquad \text{burn rate}=\frac{\text{observed error rate}}{1-\mathrm{SLO}}$$

A burn rate of $2$ sustained for the whole window spends the budget twice over; the same rate for one day of a thirty-day window spends roughly $2/30\approx6.7\%$ of it. Quality incidents need an analogue: define a quality budget, such as escalation rate or judge-score floor, because an agent can be fully available and commercially useless.

**Second hypothetical.** Suppose, hypothetically, a payments firm runs a dispute-triage agent under a $99.95\%$ availability SLO over thirty days, giving a budget near $21.6$ minutes. A bad configuration push takes the agent down for eighteen minutes before rollback, consuming about $83\%$ of the monthly budget in one event. Sensitivity check: had the SLO been $99.9\%$, the same eighteen minutes consumes $42\%$ and the conversation is about prevention; at $99.95\%$ it is about freezing non-essential changes for the rest of the month. Detection time dominates the outcome in both cases: if alerting had fired at minute two instead of minute nine, and rollback authority had been pre-agreed, total impact might have been eight minutes, or $37\%$ of budget. The cheapest reliability investment was therefore the alert and the pre-signed rollback permission, not a more redundant architecture.

Edge cases specific to customer estates bite hard. The vendor may have no production access at all, so mitigation depends on a customer operator reading your instructions over a bridge call; runbooks must be written for that reader. Change freezes around the customer's peak season can make the correct fix undeployable, forcing traffic-shedding or feature-flag workarounds. Schema migrations can make rollback one-way, so the deploy pipeline needs expand-and-contract discipline before the incident, not during it. Model-provider changes can degrade quality with zero errors in your logs, which is why sampled quality alerting matters as much as uptime alerting. Time-zone gaps turn a thirty-minute mitigation into an overnight one if on-call ownership is ambiguous.

Use explicit thresholds. If burn rate exceeds $2$ over a one-hour window, then page a human rather than filing a ticket. If remaining error budget falls below $25\%$ for the window, then freeze feature releases and spend engineering time on reliability until it recovers. If detection time exceeds mitigation time across two consecutive incidents, then invest in alerting before investing in redundancy. If rollback has not been rehearsed on the customer's actual pipeline in the last quarter, then treat the next release as high-risk and shrink its blast radius. If a quality metric breaches its floor while availability stays green, then declare the incident anyway; customers experience wrong answers as downtime with extra steps.

Communication cadence should also be derived rather than improvised: an initial notice within thirty minutes stating impact, scope and next update time, then updates at fixed intervals even when the update is that mitigation is still in progress. Silence is interpreted by customers as either ignorance or concealment, and both interpretations cost more trust than the outage itself. Pre-agreeing templates, severity definitions and who may declare an incident removes negotiation from the worst possible moment to have it.

### Sources

- [Google SRE Book — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE Workbook — Implementing SLOs](https://sre.google/workbook/implementing-slos/)

## Cheat sheet

- Releases: signed artefacts, eval gates, customer approvals, canary, independent rollback per version type.
- Severity covers unsafe actions, quality drops, cost spikes — not only downtime.
- Detect with quality/cost/escalation alerts; availability alone is blind.
- Pre-agree rollback authority, incident roles, comms templates, on-call RACI.
- Pin model versions; gate upgrades with evals.
- Every incident adds golden-set cases before re-release.
