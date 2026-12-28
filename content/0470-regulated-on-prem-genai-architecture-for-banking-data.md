---
title: Regulated on-prem GenAI architecture for banking data
group: Latest — Dec 2026 update
order: 470
---
# Regulated on-prem GenAI architecture for banking data

> L7. AI security, safety & governance engineering (2026)

## Definition

Regulated on-premises GenAI architecture is the design pattern used when financial data may not leave the institution's boundary for a third-party model provider. Open or licensed models run on infrastructure the institution controls — its own data centre or a private cloud tenancy with contractual and technical residency guarantees — alongside a self-hosted vector database, internal retrieval, identity-aware access control, personal-data scrubbing, egress controls and complete audit trails. The architecture's product is not only answers; it is evidence: demonstrable proof of where data flowed, who accessed it, which model version responded, and that no path existed for data to leave unapproved.

## Intuition

In an unregulated product, the model API is a convenience: send text, receive text. In banking, every prompt may contain account details, transaction narratives or customer identifiers, and sending it out is a disclosure to a processor, with regulatory, contractual and reputational consequences. The intuition is to invert the architecture: bring the model to the data instead of the data to the model. That inversion has a price — you now own GPU capacity, model upgrades, availability and quality gaps versus frontier hosted models — so the design question is never "on-premises or cloud?" in the abstract. It is "which data classes, which use cases, and what evidence will auditors and regulators require?" Some workloads belong entirely inside; others, with genuinely public or properly anonymised data, may use external services under contract. Drawing that boundary explicitly, data class by data class, is the core engineering act.

## How it works / Formal theory

Start with data classification and flow mapping. Every input, intermediate artefact and output is classified (public, internal, confidential, regulated personal or financial data), and every flow is drawn: ingestion, chunking, embedding, indexing, retrieval, prompt assembly, inference, logging, feedback and evaluation. The security boundary is the set of components authorised to hold each class; any flow crossing to a lower-trust zone needs a control and a justification. Egress control is then mechanical, not aspirational: network policies deny outbound traffic from the inference and retrieval tiers except to allow-listed endpoints, DNS and proxy rules block exfiltration paths, and package or model-weight downloads happen through a vetted internal mirror. If a component cannot reach the internet, a prompt-injection attack cannot make it send data there either — defence by topology, not by instruction.

Inside the boundary, the stack mirrors a hosted RAG system with ownership substituted: document ingestion with access-control lists preserved per chunk; an embedding model running internally; a self-hosted vector database inside the firewall; retrieval filtered by the requesting user's entitlements so the model never sees documents the user could not open; an inference server hosting an open or licensed model with version pinning; and a gateway enforcing authentication, authorisation, rate limits, personal-data detection and scrubbing where data must be minimised, and output filtering. Scrubbing is a supplement, not a substitute, for residency: redaction misses identifiers in free text, so it reduces exposure in logs and lower tiers rather than licensing export of raw records.

Auditability is designed in: immutable logs record who asked, which documents were retrieved, which model and prompt-template versions were used, and what was returned, with retention aligned to policy and personal data in logs minimised and access-controlled. Model governance covers provenance of weights, licence terms, evaluation before promotion, change control and rollback, because a model update is a change to a regulated process. Capacity planning becomes explicit: throughput is bounded by owned accelerators, so concurrency, queueing, context-length limits and cost per request are engineered quantities, and availability targets require redundancy the institution operates itself.

## Diagram

```text
                 Institution boundary (no default egress)
  +----------------------------------------------------------------+
  | Users -> gateway (authN/Z, PII checks, rate limits)           |
  |              |                                                 |
  |        retrieval with ACL filter -> vector DB (self-hosted)    |
  |              |                          ^                      |
  |        prompt assembly            ingestion (ACLs preserved)  |
  |              |                          ^                      |
  |        inference server (pinned open model, internal GPUs)     |
  |              |                                                 |
  |        output filter -> response                               |
  |  Immutable audit log: user, docs, model version, output        |
  +----------------------------------------------------------------+
     Egress: deny by default; allow-list only (vetted mirrors)
     Evidence: data-flow map, residency, access reviews, evals
```

## Worked example

Consider a hypothetical internal assistant answering staff questions over policy and procedure documents, some of which reference customer-data handling. The design classifies the corpus as internal-confidential, keeps ingestion, embeddings, vector store and inference inside the boundary, and filters retrieval by each employee's document entitlements, so a branch employee and a compliance officer receive answers from different visible corpora. Suppose, hypothetically, expected load is 20,000 queries a day averaging 3,000 input tokens and 400 output tokens; capacity planning then sizes accelerator capacity for peak concurrency with queueing, rather than assuming an external API absorbs bursts, and the cost model is dominated by owned hardware utilisation, not per-token pricing. The evidence pack for audit includes the data-flow diagram, network policies showing denied egress from the inference tier, model provenance and evaluation results for the pinned version, access-review records for the corpus, and sampled audit logs reconstructing individual answers. A proposed feature — summarising customer complaint letters — is treated as a separate data class with stricter handling: personal data minimisation, narrower entitlements, and possibly a smaller, separately approved deployment. These figures are illustrative, not measured.

## Comparisons & trade-offs

| Deployment | Data control | Model quality and pace | Operational burden |
|---|---|---|---|
| Third-party hosted API | Data leaves boundary; processor terms govern | Frontier models, fastest upgrades | Lowest; vendor runs inference |
| Private cloud tenancy, dedicated endpoints | Residency and isolation by contract and configuration | Strong models; some constraints | Medium; shared responsibility |
| On-premises open models | Full control; no egress by topology | Lags frontier; you choose upgrade cadence | Highest; GPUs, availability, patching |
| Hybrid by data class | Sensitive data inside; public data outside | Best available per workload | Boundary complexity; routing errors |
| On-device / edge inference | Data stays on device | Small models only | Fleet management; limited capability |

## Failure modes & traps

The defining trap is a boundary drawn on slides but not in the network: a "private" deployment whose logging, telemetry, crash reporting, embedding calls or support tooling quietly sends text outside. Related traps include scrubbing treated as anonymisation, retrieval that ignores document entitlements and leaks through summaries, and audit logs that themselves become an uncontrolled copy of sensitive data. Model traps include unpinned weights that change behaviour without change control, licences incompatible with the intended use, and evaluation performed on public benchmarks instead of the institution's tasks and data classes. Capacity traps — under-provisioned accelerators, no queueing discipline, a single point of failure — convert a compliance success into an availability failure that pressures teams into unauthorised workarounds, including staff pasting data into external tools. That shadow usage is itself a failure mode the architecture must anticipate with a usable approved path and clear policy. Finally, prompt injection from retrieved documents remains possible inside the boundary; residency controls where data goes, not whether the model follows malicious instructions, so tool permissions and output controls still matter.

## Interview follow-ups

**1. How do you prove data never leaves?** Show the data-flow map plus enforced controls: network egress deny-by-default with allow-lists, internal mirrors for downloads, telemetry review, and audit logs — evidence from configuration and traffic, not assertions.

**2. Where does personal-data scrubbing fit?** As minimisation for logs and lower data tiers, layered on residency; it is imperfect on free text, so it never by itself justifies exporting raw regulated records.

**3. How do you stop retrieval leaking documents across entitlements?** Preserve access-control lists at chunk level during ingestion, filter retrieval by the requester's entitlements before prompt assembly, and test with users of differing access.

**4. What do you lose versus a hosted frontier model?** Some capability, upgrade speed and elastic capacity; you gain control and evidence. Mitigate with model selection, fine-tuning or retrieval quality, and honest use-case scoping.

**5. How is a model upgrade handled?** As regulated change: candidate version evaluated on internal tasks, approved, pinned, deployed with rollback, and recorded in audit logs so past answers remain attributable.

## Mastery check

- Draw the boundary for a stated use case and list every egress path with its control.
- Classify the data in each flow and state which deployment tier each class permits.
- Specify the audit record needed to reconstruct one answer months later.
- Size capacity for a stated query volume and token profile, with queueing assumptions.

## Sources

- Source: Akhila G — https://www.linkedin.com/feed/update/urn:li:share:7494184356840648704
