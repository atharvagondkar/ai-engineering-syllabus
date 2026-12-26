---
title: Enterprise integration: CRM/ERP/ITSM/HRIS and legacy systems
group: Latest — Dec 2026 update
order: 442
---
# Enterprise integration: CRM/ERP/ITSM/HRIS and legacy systems

> L20. Forward Deployed Engineering (FDE) syllabus (2026)

## Definition

Enterprise integration connects an AI agent to the systems where work and data live: CRM (Salesforce-class), ERP (SAP-class), ITSM (ServiceNow-class), HRIS (Workday-class), plus legacy and homegrown systems. Integration patterns are APIs (REST/SOAP), webhooks/events, message queues, batch ETL/file exchange, and — as a last resort — UI automation. For agents, the design centre is tool contracts: typed, permissioned, idempotent operations with approval gates on write-back, because the agent acts inside systems of record where errors have financial and legal consequences.

## Intuition

An agent that can only chat is a toy; an agent that reads the CRM, checks the ticket queue, and updates the ERP with approval is a colleague. Integration is where enterprise AI value and enterprise AI risk both live. The hard parts are rarely the API calls: they are identity (whose permissions?), data semantics (what does this status code mean in this customer's configuration?), rate limits, sandbox availability, and the approval workflow that makes write-back trustworthy.

## How it works / Formal theory

Start with an integration inventory per system: API availability and version, auth model (OAuth, SAML, API keys, certificates), rate limits, sandbox/test environment, data objects needed, read versus write scope, and owner/approver for access. Design tools as narrow operations ("get_account_summary", "create_draft_case_note") rather than raw API passthrough, with input schemas, output trimming (return fields the model needs, not 200-field records), error mapping to model-readable messages, and idempotency keys on every write. Identity: prefer delegated user identity or scoped service accounts per agent; enforce authorisation in the tool layer and the target system, never by prompt instruction. Write-back patterns escalate by risk: draft-and-approve (agent prepares, human commits), approve-to-execute (agent executes after approval), and autonomous within policy limits (value caps, reversible actions) with full audit logging.

```text
tool contract:
  name, description, input schema, output schema (trimmed)
  auth: identity used, scopes; authorisation checks before execution
  idempotency key required for writes; dedupe window defined
  rate-limit handling: token bucket, backoff, queue for batch writes
  audit: who/what/when/before-after values logged outside the model
integration choice: API > webhook/event > queue > ETL/file > UI automation
  (in descending order of reliability and auditability)
```

Legacy constraints shape reality: SOAP services with WSDLs, batch windows, mainframe extracts, systems without sandboxes (test in production with synthetic records and tight scopes), and vendor rate limits that force caching and request coalescing. Data residency and network paths (private connectivity, allowlisted IPs) are designed with the customer's security team early, because they gate timelines.

## Diagram

```text
+--------------------------------------------------------------------+
| Enterprise integration: CRM/ERP/ITSM/HRIS and legacy systems       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Systems: CRM/ERP/ITSM/HRIS + legacy                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Tools are narrow contracts: schema, trimmed output, auth        |
| checks, idempotency, audit                                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Identity: delegated user or scoped per-agent service account    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Write-back by risk tier: draft-approve, approve-execute, capped |
| autonomous                                                         |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: an agent reads Salesforce accounts and ServiceNow tickets to prepare customer-health briefs, with write-back limited to draft case notes. Integration design: OAuth with a scoped integration user for Salesforce reads (account, opportunities, cases), ServiceNow REST reads for incidents, both through an MCP tool server enforcing field-level trimming and per-user authorisation checks mirroring source ACLs. Rate limits (Salesforce API quota shared with other integrations) are managed with caching of account summaries for 15 minutes and request coalescing. Write-back: agent creates draft notes in a staging object; the account manager approves in the CRM, which commits the note — the agent identity cannot write to customer-visible fields directly. Audit logs record every read of sensitive fields and every draft. In this hypothetical, brief preparation drops from 40 to 8 minutes, and the security review passes because identity, scope, and approval design were settled before build, not retrofitted.

## Comparisons & trade-offs

| Pattern | Reliability | Latency | Auditability | Use when |
|---|---|---|---|---|
| REST/SOAP API tools | High | Real-time | Strong | Default for reads and writes |
| Webhooks/events | High | Near real-time | Strong | Reacting to changes in source systems |
| Queues | High | Async | Strong | Bulk/async write-back, decoupling |
| Batch ETL/files | Medium | Hours | Medium | Legacy extracts, bulk sync |
| UI automation (RPA/browser) | Fragile | Slow | Weak | No API exists; last resort with approvals |
| Direct DB access | Risky | Real-time | Weak-medium | Almost never for write-back |

## Failure modes & traps

- **Over-privileged integration user**: agent can read/write everything; one prompt injection becomes a data breach.
- **Raw API passthrough tools**: 200-field responses blow context and leak irrelevant sensitive data.
- **Non-idempotent writes**: retries create duplicate tickets/orders; idempotency keys are mandatory.
- **Sandbox absence ignored**: testing writes against production records without synthetic-data discipline.
- **Rate-limit collisions**: agent traffic starves other integrations sharing API quota.
- **Semantics assumed**: status codes and custom fields mean something customer-specific; validate with system owners.

## Interview follow-ups

**Q1. Design integration for an agent reading CRM + ITSM with write-back approval.** Narrow MCP tools with trimmed outputs, scoped/delegated identity, authorisation in tool layer, draft-and-approve write-back, idempotency keys, audit logging, rate-limit management.

**Q2. API or UI automation for a legacy system?** API/event/ETL first for reliability and audit; UI automation only when no interface exists, with approvals and monitoring for UI changes.

**Q3. Whose identity should the agent use?** Delegated user identity where ACLs must apply, otherwise a scoped per-agent service identity; never a shared admin integration user.

**Q4. How do you handle rate limits?** Caching, request coalescing, token-bucket throttling, queues for batch writes, and quota negotiation with system owners.

**Q5. How do you make write-back safe?** Risk-tiered patterns: draft-and-approve, approve-to-execute, autonomous only within policy caps on reversible actions, all audited with before/after values.

## Cheat sheet

- Systems: CRM/ERP/ITSM/HRIS + legacy; patterns ranked API > events > queues > ETL > UI automation.
- Tools are narrow contracts: schema, trimmed output, auth checks, idempotency, audit.
- Identity: delegated user or scoped per-agent service account; never shared admin.
- Write-back by risk tier: draft-approve, approve-execute, capped autonomous.
- Inventory early: auth, rate limits, sandbox, owners, network path — they gate timelines.
- Validate field semantics with system owners; customisations lie.
