---
title: Compliance evidence: SOC 2, HIPAA, GDPR, India DPDP
group: Latest — Dec 2026 update
order: 435
---
# Compliance evidence: SOC 2, HIPAA, GDPR, India DPDP

> L19. Cloud deployment II: AI platforms, IaC, CI/CD, FinOps & vLLM on cloud (2026)

## Definition

Compliance evidence is the documented proof that an AI system meets obligations such as SOC 2 (security/availability controls, audited), HIPAA (US health data, requiring BAAs with vendors), GDPR (EU personal data), and India's DPDP Act 2023. Cloud providers operate under a shared-responsibility model: they secure the infrastructure and offer compliant services, while the customer configures identity, encryption, logging, retention, and data handling correctly — and must produce evidence of having done so. Evidence tooling includes AWS Audit Manager/Artifact, Google Cloud compliance reports and Assured Workloads, and Azure Policy/Defender for Cloud with Microsoft's compliance offerings.

## Intuition

Auditors and enterprise security reviewers do not buy assertions; they sample evidence. "We encrypt data" becomes: show the KMS configuration, the policy denying unencrypted storage, the access logs, and the change record. AI systems add evidence categories classic SaaS lacks: which models process customer data and where, whether prompts are retained or used for training, sub-processor lists including model providers, evaluation and safety testing records, and human-oversight design. Building the evidence pack continuously from cloud tooling beats reconstructing it during a sales-blocking security review.

## How it works / Formal theory

Map controls to mechanisms. Access control: SSO, MFA, least-privilege IAM, per-agent identities, quarterly access reviews — evidence from IAM reports and review sign-offs. Encryption: TLS everywhere, at-rest encryption with CMEK where required, key rotation records. Logging/monitoring: immutable audit logs (CloudTrail, Cloud Audit Logs, Azure Activity Log) retained per policy, alerting on anomalies. Data protection: residency pinning, retention/deletion automation, DPA/BAA executed with each sub-processor, data-processing records (GDPR Article 30), DPDP consent and grievance mechanisms where applicable. AI-specific: model/provider inventory with data-use terms (no training on customer data, retention windows for prompts), guardrail and red-team reports, eval records, human-approval design for consequential actions. Change management: Git history, CI gates, approval records. Incident response: runbooks and drill records.

```text
evidence pack structure:
  control -> mechanism (cloud service + config) -> evidence artefact -> owner -> review cadence
shared responsibility: provider secures OF the cloud; customer secures IN the cloud
  provider: physical, hypervisor, managed-service internals, compliance reports (SOC/ISO)
  customer: IAM, network config, encryption choices, data classification, app logic, AI behaviour
continuous evidence: policy-as-code checks + config snapshots + audit logs, not screenshots
```

Framework overlap is high: one control set (access, encryption, logging, change, vendor management) satisfies much of SOC 2, HIPAA safeguards, and GDPR Article 32 simultaneously, with framework-specific additions (HIPAA BAA chain, GDPR transfer mechanisms and DPIAs, DPDP consent/notice and breach notification to the Data Protection Board). AI governance expectations (EU AI Act obligations phasing in by risk tier, ISO/IEC 42001) layer model documentation, risk classification, and transparency duties on top.

## Diagram

```text
+--------------------------------------------------------------------+
| Compliance evidence: SOC 2, HIPAA, GDPR, India DPDP                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Shared responsibility: provider secures of the cloud            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Evidence chain per control: mechanism -> artefact -> owner ->   |
| cadence                                                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. AI annex: model inventory, no-training terms, retention         |
| windows, sub-processors, red-team/eval records, human...           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. HIPAA needs BAA chain; GDPR needs DPA/RoPA/DPIA/transfers       |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: an AI vendor selling to hospitals and EU enterprises assembles an evidence checklist. HIPAA: BAAs with the cloud provider and model provider, PHI pinned to approved regions/services, CMEK encryption, audit logs retained 6 years, workforce access reviews quarterly. GDPR: DPA with customers, sub-processor list naming the model provider with transfer mechanism, Article 30 records, DPIA for the agent's automated processing, deletion automation covering documents, embeddings, and logs within 30 days. SOC 2: Type II observation window with controls mapped to AWS Audit Manager evidence collection, change management via Git/CI records, incident drill reports. AI-specific annex: model inventory with data-retention terms (zero-retention endpoint where available), red-team summary, eval gates in CI, human-approval matrix for clinical-adjacent actions. In this hypothetical, the pack cuts enterprise security-review cycles from 10 weeks to 4, because reviewers sample artefacts instead of scheduling interviews to discover basics.

## Comparisons & trade-offs

| Framework | Scope | Key artefacts | AI-specific addition |
|---|---|---|---|
| SOC 2 Type II | Security/availability/confidentiality controls over time | Audit report, control evidence | Model change management, eval gates |
| HIPAA | US PHI safeguards | BAA chain, risk analysis, audit logs | PHI in prompts/embeddings, model BAA |
| GDPR | EU personal data | DPA, RoPA, DPIA, transfer mechanism | Automated-decision transparency, deletion in indexes |
| India DPDP | Indian personal data | Consent/notice, breach notification, grievance | Consent for training/memory, data-principal rights |
| EU AI Act / ISO 42001 | AI risk governance | Risk classification, model documentation | Transparency, human oversight, logging duties |

## Failure modes & traps

- **Assuming provider compliance transfers**: using a HIPAA-eligible service misconfigured (public bucket, no audit log) is still a violation; shared responsibility.
- **Model provider missing from sub-processors**: prompts flow to a vendor not in the DPA/BAA chain; reviewers find it in the architecture diagram.
- **Deletion that misses embeddings/logs**: source documents deleted, vectors and traces retain personal data.
- **Evidence by screenshot**: stale, unverifiable; automate collection from config and logs.
- **Training-data ambiguity**: unclear whether customer data trains models; contract terms and endpoint settings must say no, explicitly.
- **Retention defaults**: logs and prompts kept forever because nobody set a policy; minimisation is a control.

## Interview follow-ups

**Q1. Explain shared responsibility for an AI product on AWS.** AWS secures infrastructure and offers compliant services/reports; you own IAM, network, encryption configuration, data handling, and model behaviour — and the evidence for each.

**Q2. What does an enterprise security review ask about AI specifically?** Model/provider inventory, data retention and training use, sub-processors, residency, guardrails/red-teaming, human oversight, and deletion across indexes and logs.

**Q3. How do SOC 2, HIPAA, and GDPR overlap in practice?** One control core — access, encryption, logging, change, vendor management — with framework additions: BAA chain, transfer mechanisms/DPIA, audit observation window.

**Q4. How do you keep evidence current?** Policy-as-code, config snapshots, audit-log retention, and automated evidence collection (Audit Manager-class tooling) reviewed on a cadence.

**Q5. Where does DPDP change design for Indian users?** Consent/notice, purpose limitation, data-principal rights including erasure, breach notification, and grievance handling — implemented in product flows, not only policy text.

## Cheat sheet

- Shared responsibility: provider secures of the cloud; you secure in the cloud, with evidence.
- Evidence chain per control: mechanism → artefact → owner → cadence; automate collection.
- AI annex: model inventory, no-training terms, retention windows, sub-processors, red-team/eval records, human oversight.
- HIPAA needs BAA chain; GDPR needs DPA/RoPA/DPIA/transfers; DPDP needs consent, rights, breach process.
- Deletion must cover documents, embeddings, memory, and logs.
- Tooling: AWS Audit Manager/Artifact, Google Assured Workloads/reports, Azure Policy/Defender.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
