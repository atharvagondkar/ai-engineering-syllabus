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

## Deep dive — derivations, edge cases and decision rules

The governing quantity inside a customer boundary is not build speed but time-to-value, because approvals run on the customer's calendar rather than yours. Decompose it as discovery, then the longer of build and security approval if they genuinely run in parallel, then cutover: with $T_b$ for build weeks and $T_s$ for security-review weeks, parallelism is worth exactly $\min(T_b,T_s)$ weeks compared with serial working, which is why evidence packs started in week one are worth more than extra engineers added in week five.

$$T_{\mathrm{value}} = T_{\mathrm{discover}} + \max(T_b, T_s) + T_{\mathrm{cutover}}$$

A second cost hides in egress. If the design assumes vendor-side telemetry, package registries, model endpoints and licence checks, each denied flow needs a substitute: mirrored images, an allowlisted proxy, private endpoints, or signed offline bundles. Count denied flows $k$ and price each substitute at roughly half to two engineer-weeks including the customer's change process; a design with six denied flows therefore carries three to twelve weeks of hidden work before any feature code matters. Mapping every outbound dependency in the first architecture session converts that surprise into a priced line item the sponsor can trade against scope.

**Second hypothetical.** Suppose, hypothetically, a pharmaceutical firm wants a literature-triage agent inside its AWS account, with no internet egress and data pinned to one region. Discovery takes one week, build five weeks, security approval eight weeks, cutover one week. Run serially that is fifteen weeks; run in parallel it is $1+\max(5,8)+1=10$ weeks, and the critical path is the approval, not the code. Sensitivity check: if approval slips to twelve weeks because a new sub-processor review is triggered, parallel delivery becomes fourteen weeks and adding two engineers to compress build from five weeks to three changes nothing at all, whereas pre-answering the sub-processor question in week one protects four weeks. Conversely, if approval were only four weeks, build becomes critical and staffing helps again. The derivation tells you where effort pays before you spend it.

Edge cases are usually mundane and therefore missed. Private DNS zones can resolve a model hostname to a public address from one subnet and a private address from another, producing intermittent failures that look like model flakiness. Customer-managed keys rotate or get disabled by an over-broad policy, and every encrypted artefact becomes unreadable at once. SAML clock skew of a few minutes breaks federated login only for the service account nobody tested. The approved-services list may exclude the vector database your reference architecture assumes, or permit it only in a region where the chosen model is unavailable. Air-gapped installs break the quiet assumption that you can pull a hotfix image during an incident, so rollback artefacts must be staged inside the boundary before go-live, not fetched during the outage.

Decision rules follow from the arithmetic. If egress is zero, then design for signed, versioned, offline-deliverable bundles from day one and rehearse an upgrade before launch. If $T_s > T_b + 2$ weeks, then staff the evidence pack before staffing features, and put the customer's security reviewer on the weekly cadence. If a required service is not on the approved list, then either substitute an approved equivalent or start the exception process immediately; never build on the assumption the exception lands. If model availability and data residency regions do not overlap, then escalate to a topology decision (self-hosted weights, regional exception, or reduced data scope) before writing integration code. If you cannot rehearse rollback inside the boundary, then you are not ready for production traffic, whatever the demo shows.

A useful rehearsal is the cold-start test: from a clean account or namespace, using only artefacts already inside the boundary and the written runbook, can the customer's operator install, configure identity, connect the model endpoint and process one real document end to end? Time it. If that exercise needs a vendor laptop, an undocumented allowlist entry or a package pulled from the public internet, the deployment is not yet inside the customer's environment in any operationally meaningful sense, whatever the architecture diagram claims.

### Sources

- [AWS PrivateLink documentation](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)
- [Palantir Sovereign AI OS reference architecture](https://www.palantir.com/sovereignaios)

## Cheat sheet

- Constraint inventory first: network/egress, identity, approved services, keys, logging, change control.
- Private endpoints or self-hosted models; signed images via customer registry; SBOM.
- Telemetry to customer SIEM; vendor access break-glass, approved, audited.
- Security review parallel-tracked from day one with an evidence pack.
- Versioned, customer-scheduled upgrades with rollback; no auto-upgrade assumptions.
- Package as reference architecture; avoid snowflake installs.
