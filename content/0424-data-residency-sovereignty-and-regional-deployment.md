---
title: Data residency, sovereignty and regional deployment
group: Latest — Dec 2026 update
order: 424
---
# Data residency, sovereignty and regional deployment

> L18. Cloud deployment I: AWS vs Google Cloud vs Azure foundations (2026)

## Definition

Data residency is the requirement that data be stored and processed within specified geographic boundaries; sovereignty extends it to which jurisdiction's laws and authorities can compel access. Regional deployment is the architecture that satisfies both: pinning storage, compute, model inference, logs, and backups to approved regions, with cross-region flows explicitly designed rather than accidental. Drivers include the EU GDPR and Schrems-era transfer rules, India's DPDP Act 2023, sector rules in banking and health, and customer contracts — each with different scope, so "keep data in-region" is the start of the analysis, not the answer.

## Intuition

Data in a cloud region is not just physically located; it is legally reachable. A support engineer, a subpoena, a backup replica, or a model endpoint in another country can each move data across a boundary you promised not to cross. Residency failures are usually quiet: logs shipped to a central region, embeddings computed by a global endpoint, crash dumps containing prompts, or a failover that silently promotes a replica abroad. Designing for residency means enumerating every place data can rest or transit — including telemetry — and pinning each one.

## How it works / Formal theory

Start with a data-flow inventory: primary stores, replicas, backups, caches, queues, search indexes, vector stores, model endpoints, logs/traces, analytics exports, and support access paths. For each, record region, encryption, key location, and who can access it from where. Cloud controls then enforce the design: organisation policies that deny resource creation outside approved regions (AWS SCPs and region deny, Google organisation policy resource locations, Azure Policy allowed locations), VPC endpoints keeping traffic off the public internet, and CMEK keys held in-region so even ciphertext movement is useless without key access.

Model routing is the AI-specific wrinkle. Managed model catalogues differ by region; a frontier model may only be served from US/EU regions, forcing a choice between a smaller in-region model, a dedicated deployment, self-hosting open weights in-region, or a documented transfer mechanism. Embeddings and prompts are personal data when they relate to identifiable people, so sending them to a foreign endpoint is a transfer even if documents stay home.

```text
residency check per data flow:
  store_region in approved_set?  process_region in approved_set?
  backup_region, log_region, key_region, support_access_jurisdictions?
  failover_region in approved_set?   # DR must not break the promise
transfer lawful basis: adequacy | SCCs + transfer assessment | derogation | none -> redesign
latency cost: added RTT to in-region endpoint vs nearest global endpoint (measure, don't guess)
```

Sovereign cloud offerings (AWS European Sovereign Cloud, Google sovereign controls, Azure sovereign/EU Data Boundary commitments) add operator-access restrictions and local staffing, relevant when the threat model includes foreign-government compulsion rather than only data location. India's DPDP Act generally permits transfers except to notified restricted countries, but sector regulators and customer contracts often impose stricter localisation; GDPR permits transfers under adequacy or safeguards such as SCCs with transfer impact assessments. The engineering artefact is a region-pinned architecture plus evidence: policy-as-code, audit logs of access, and a sub-processor list matching reality.

## Diagram

```text
+--------------------------------------------------------------------+
| Data residency, sovereignty and regional deployment                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Inventory all flows: stores, replicas, backups, indexes,        |
| endpoints, logs, support access                                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Enforce with org policies: AWS SCP region deny, Google resource |
| locations, Azure allowed locations                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Prompts and embeddings are data transfers when sent to foreign  |
| endpoints                                                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Model availability is regional                                  |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a support copilot serves Indian and EU customers. Design: two independent regional stacks — Mumbai (ap-south-1 / asia-south1 / Central India) for India, Frankfurt/Ireland for the EU — each with its own object store, vector index, queues, KMS keys, and log retention; no cross-region replication of customer content. A global control plane holds only tenant-to-region routing metadata, no prompts or documents. Model choice: the preferred frontier model is unavailable in Mumbai in this hypothetical, so Indian traffic uses a dedicated in-region deployment of a smaller model for drafting plus human review, while EU traffic uses the frontier model in-region; quality metrics are tracked per region so the gap is explicit, not hidden. Failover stays within the boundary: Mumbai fails to Hyderabad (also India), Frankfurt to Ireland. Added latency versus a single global endpoint is a hypothetical 40–90 ms RTT for some users, accepted and measured against the SLO. Evidence pack: region-deny policies, key locations, access logs showing operator jurisdiction, and DPDP/GDPR processing records per stack.

## Comparisons & trade-offs

| Approach | Residency strength | Cost/complexity | Risk |
|---|---|---|---|
| Single global region | Weakest | Lowest | Transfer violations, latency for distant users |
| Regional stacks per jurisdiction | Strong | Duplicated infra, model availability gaps | Feature drift between regions |
| Global app, regional data plane | Medium-strong | Moderate | Control-plane metadata leakage |
| Sovereign cloud offering | Strongest operator controls | Premium pricing, smaller catalogue | Limited services/models |
| Self-hosted models in-region | Strong | GPU ops burden | Quality gap vs frontier APIs |

## Failure modes & traps

- **Telemetry leakage**: prompts and documents copied into global logs, traces, or error trackers outside the boundary.
- **Failover across the line**: DR promotes a replica in another jurisdiction during an incident, breaching the commitment exactly when scrutiny is highest.
- **Embedding transfer**: documents stay in-region but embeddings/prompts are computed by a foreign endpoint.
- **Support access ignored**: data at rest is local, but administrators abroad can read it; access jurisdiction counts.
- **Model catalogue assumption**: the chosen model is not offered in the required region; discovered late, it forces redesign.
- **Backups and snapshots**: cross-region backup defaults quietly copy data abroad.

## Interview follow-ups

**Q1. How do you design a residency-constrained AI architecture?** Inventory every data flow including logs and backups, pin each to approved regions with policy-as-code, hold keys in-region, choose models actually served there, and keep failover inside the boundary.

**Q2. GDPR versus India DPDP — key engineering difference?** GDPR restricts transfers to adequate/safeguarded destinations; DPDP generally allows transfers except notified countries, but contracts and sector rules may localise anyway. Design per jurisdiction, not by slogan.

**Q3. The best model is not in your region. Options?** Smaller in-region model, dedicated/self-hosted deployment, feature split by sensitivity, or a lawful transfer mechanism with documented assessment — each with quality and risk stated.

**Q4. How do you prove residency to an auditor?** Region-deny policies, resource inventory by region, key locations, access logs with operator jurisdiction, sub-processor list, and data-flow diagram matching the deployed system.

**Q5. What is sovereignty beyond residency?** Protection from foreign legal compulsion: operator access controls, local personnel, customer-held keys, and sovereign cloud constructs — location alone does not settle it.

## Deep dive — derivations, edge cases and decision rules

### Latency and egress cost of regional pinning, derived

Residency converts a global system into $k$ regional stacks, and the costs are quantifiable. Latency to a region is bounded below by propagation: light in fibre covers roughly 200 km/ms, so a user $d$ km from the pinned region pays at least $2d/200$ ms of round-trip propagation before queueing, TLS and model time. Capacity also fragments: splitting traffic $\lambda$ across regions forfeits statistical multiplexing, since each stack must provision for its own peak $\lambda_i^{peak}$ rather than the pooled peak, and peaks rarely align. Cross-region data movement, where lawful at all, is billed as egress per GB and, more importantly, creates a second copy that must satisfy the stricter of the two regimes.

$$T_{RTT}\ge \frac{2d}{200\ \text{km/ms}}+T_{queue}+T_{model},\qquad C_{pinned}=\sum_{i=1}^{k} C(\lambda_i^{peak}) \ge C\!\left(\sum_i \lambda_i^{peak}\right)$$

The inequality is the sovereignty tax in one line: duplicated fixed costs (indexes, minimum fleets, on-call, eval sets per region) plus lost pooling. Model availability compounds it — if the preferred model is absent in-region, quality delta $\Delta Q$ must be measured per region, because a single global quality number hides the jurisdiction where users get the weaker system.

### Second hypothetical (distinct from the worked example)

Hypothetical: a health-adjacent copilot must keep data in-country for three markets, each peaking at 40 req/s but at different local hours. A pooled global stack would peak near 70 req/s; three pinned stacks provision for $3\times40=120$ req/s of peak, about 70% more peak capacity, plus three vector indexes and three KMS hierarchies. A user 3,000 km from their pinned region pays at least 30 ms propagation RTT versus 8 ms to a nearer foreign region — acceptable inside a 2 s budget, but the same pinning for a voice agent with a 300 ms turn budget could consume a tenth of it before the model speaks. Sensitivity: if one market grows to 80% of traffic, fragmentation cost shrinks toward the fixed duplication only; if instead a regulator extends residency to derived data (embeddings, eval logs, support tickets), previously exempt flows become violations, so the data inventory — not the serving path — is where designs usually fail audit.

### Edge cases and failure modes

The leaks are peripheral: observability pipelines shipping traces (with prompts) to a global vendor, crash dumps, feature-flag/analytics SDKs, model-provider abuse-monitoring retention, and support engineers in another jurisdiction opening a ticket containing customer text. Embeddings are personal data when they can be linked back to a person or document; treating them as anonymous because they are floats is a recurring audit finding. Failover is the sharpest trap: an automated cross-region failover that is correct engineering elsewhere is a residency breach here, so failover targets must be pre-approved in-boundary regions and tested. Sovereignty goes beyond location — operator access under foreign legal compulsion, key custody (customer-held/external keys), and local personnel requirements can each be decisive even when bytes never move.

### Decision rules

- If a flow carries prompts, documents, embeddings or logs with user content, then treat it as in-scope for residency until a documented assessment says otherwise.
- If in-region model quality trails the global model by more than your agreed $\Delta Q$ threshold on regional evals, then escalate (dedicated deployment, feature split, human review) rather than silently shipping the gap.
- If failover would cross the boundary, then disable automatic failover for that stack and accept downtime over breach, unless the contract explicitly prices the opposite.
- If fixed duplication cost exceeds roughly 25% of serving cost, then re-examine which components truly need pinning versus which can be global with metadata only.

### Sources

- [AWS Organizations — Service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [Google Cloud — Organization policy: resource locations](https://cloud.google.com/resource-manager/docs/organization-policy/defining-locations)

## Cheat sheet

- Inventory all flows: stores, replicas, backups, indexes, endpoints, logs, support access.
- Enforce with org policies: AWS SCP region deny, Google resource locations, Azure allowed locations.
- Prompts and embeddings are data transfers when sent to foreign endpoints.
- Model availability is regional; verify before committing architecture.
- Failover and backups must stay inside the boundary.
- GDPR: adequacy/SCCs; DPDP: transfers allowed except notified countries, contracts may be stricter.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
