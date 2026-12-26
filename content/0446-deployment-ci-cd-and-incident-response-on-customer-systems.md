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

## Cheat sheet

- Releases: signed artefacts, eval gates, customer approvals, canary, independent rollback per version type.
- Severity covers unsafe actions, quality drops, cost spikes — not only downtime.
- Detect with quality/cost/escalation alerts; availability alone is blind.
- Pre-agree rollback authority, incident roles, comms templates, on-call RACI.
- Pin model versions; gate upgrades with evals.
- Every incident adds golden-set cases before re-release.
