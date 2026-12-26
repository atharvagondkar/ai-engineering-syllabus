---
title: Building inside the customer environment
group: Latest — Dec 2026 update
order: 444
---
# Building inside the customer environment

> L20. Forward Deployed Engineering (FDE) syllabus (2026)

## Definition

Building inside the customer environment means deploying the AI system within the customer's own cloud account, VPC/VNet, or on-premises infrastructure, under their network, identity, and data controls — rather than in the vendor's SaaS. Variants range from vendor-managed deployment in a customer cloud account, through customer-operated deployment of vendor software, to fully air-gapped/on-prem installs. Constraints typically include restricted or no internet egress, private connectivity to model endpoints, customer-managed encryption keys, procurement-approved services only, and a security review with evidence requirements.

## Intuition

For regulated enterprises, data gravity and sovereignty often decide deployment topology before features do: the data cannot leave, so the software must come to the data. That inverts normal SaaS assumptions — no phoning home for telemetry, no silent auto-upgrades, no vendor-side debugging access, model access possibly via private endpoints or self-hosted weights. FDEs who design for this from day one ship; those who discover it in week six restart.

## How it works / Formal theory

Deployment design starts with a constraint inventory: network topology (egress rules, proxies, private endpoints, DNS), identity federation (Entra ID/Okta/SAML, service accounts), approved service catalogue, data classification and residency, key management (CMEK/HSM), logging destinations (customer SIEM), and change-control process. Architecture adapts: containerised services deployable via the customer's IaC/GitOps, model access through private endpoints (Azure Private Link, AWS PrivateLink, Google Private Service Connect) or self-hosted models where external calls are banned, artefact distribution through customer-approved registries with signed images, and offline-capable licensing/telemetry (aggregated, opt-in, or none). Upgrades become negotiated events: versioned releases, customer-approved windows, rollback plans, and compatibility with their platform versions.

```text
no-egress design checklist:
  model calls: private endpoint OR self-hosted weights inside boundary
  artefacts: signed images via customer registry mirror; SBOM provided
  telemetry: customer SIEM/log store; vendor access = break-glass, approved, audited
  secrets/keys: customer KMS/HSM; vendor never holds plaintext
  updates: versioned, customer-scheduled, rollback tested; no auto-upgrade
  support: runbooks + diagnostic bundles the customer can generate and share
evidence pack: architecture diagram, data-flow map, pen-test summary,
  sub-processor list, encryption/identity design, retention/deletion behaviour
```

Security review is a workstream with owners and dates, not a formality: questionnaire, architecture review, penetration test or evidence review, data-protection assessment, and procurement/legal (DPA/BAA, liability, exit terms). Parallel-track it with the pilot build using a reference architecture pre-approved pattern where possible. Operationally, define who patches what, who is on call, and how incidents are debugged without vendor access — diagnostic bundles, customer-run health checks, and joint incident bridges.

## Diagram

```text
+--------------------------------------------------------------------+
| Building inside the customer environment                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Constraint inventory first: network/egress, identity, approved  |
| services, keys, logging, change control                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Private endpoints or self-hosted models                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Telemetry to customer SIEM; vendor access break-glass,          |
| approved, audited                                                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Security review parallel-tracked from day one with an evidence  |
| pack                                                               |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a bank requires the agent platform inside its Azure subscription, no internet egress, Entra ID identity, CMEK encryption, logs to its Sentinel SIEM. Design: hosted agents run in the bank's VNet with private endpoints to Azure OpenAI/Foundry models in-region; container images are signed and mirrored into the bank's registry; the vendor's update channel is replaced by monthly versioned releases the bank deploys through its own GitOps after staging validation. Telemetry stays in Sentinel; the vendor receives only aggregated, customer-approved usage counts for billing. Security review runs in parallel with pilot build: architecture and data-flow evidence in week 2, pen-test evidence and DPIA in week 5, approval in week 7 — inside the pilot timeline because it started on day one. In this hypothetical, the same deployment pattern then repeats at two more banks with configuration changes only, because the FDE packaged it as a reference architecture rather than a one-off.

## Comparisons & trade-offs

| Topology | Data control | Vendor ops burden | Upgrade speed | Fit |
|---|---|---|---|---|
| Vendor SaaS (multi-tenant) | Lowest for customer | Lowest | Fastest | Non-regulated, standard use |
| Vendor-managed in customer cloud | High | Medium | Medium | Regulated, cloud-mature customers |
| Customer-operated software | Highest | Highest (support complexity) | Slowest | Sovereign/air-gapped needs |
| Hybrid: control plane vendor, data plane customer | High for data | Medium | Medium | Common enterprise compromise |
| Self-hosted models in customer VPC | Highest | High (GPU ops) | Slow | No external model calls allowed |

## Failure modes & traps

- **Egress assumed**: design depends on public model APIs/telemetry; network policy blocks launch.
- **Security review started late**: pilot built, approval takes a quarter; momentum and budget die.
- **Auto-upgrade expectations**: vendor ships weekly, customer change control allows monthly; version skew chaos.
- **Debugging without access**: no diagnostic bundle or runbook; incidents stall on access requests.
- **Keys and secrets mishandled**: vendor-held keys inside customer boundary defeat the topology's purpose.
- **One-off snowflake deployment**: every customer install unique; support cost explodes.

## Interview follow-ups

**Q1. Design deployment for a no-egress customer VPC.** Private model endpoints or self-hosted weights, signed artefacts via customer registry, customer KMS, logs to customer SIEM, versioned customer-scheduled upgrades, diagnostic bundles for support.

**Q2. How do you survive enterprise security review?** Start day one, parallel-track with build, evidence pack (architecture, data flows, pen test, sub-processors), reference architecture reuse, named owners and dates.

**Q3. SaaS versus customer-cloud deployment trade-offs?** Data control and residency versus upgrade speed, ops burden, and feature parity; hybrid control/data plane splits are the common compromise.

**Q4. How do upgrades work without vendor access?** Versioned releases, staging validation by customer, scheduled windows, tested rollback, compatibility matrix.

**Q5. Who operates what?** Explicit RACI: patching, on-call, incident bridge, capacity, model updates; ambiguity here becomes the first incident's second problem.

## Cheat sheet

- Constraint inventory first: network/egress, identity, approved services, keys, logging, change control.
- Private endpoints or self-hosted models; signed images via customer registry; SBOM.
- Telemetry to customer SIEM; vendor access break-glass, approved, audited.
- Security review parallel-tracked from day one with an evidence pack.
- Versioned, customer-scheduled upgrades with rollback; no auto-upgrade assumptions.
- Package as reference architecture; avoid snowflake installs.
