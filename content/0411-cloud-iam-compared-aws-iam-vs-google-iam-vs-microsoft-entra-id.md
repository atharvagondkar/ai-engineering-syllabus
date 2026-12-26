---
title: Cloud IAM compared: AWS IAM vs Google IAM vs Microsoft Entra ID
group: Latest — Dec 2026 update
order: 411
---
# Cloud IAM compared: AWS IAM vs Google IAM vs Microsoft Entra ID

> L18. Cloud deployment I: AWS vs Google Cloud vs Azure foundations (2026)

## Definition

Cloud IAM compared: AWS IAM (users, roles, policies, permission boundaries), Google Cloud IAM (principals, roles bound at org/folder/project/resource level, service accounts) and Microsoft Entra ID with Azure RBAC (identities, role assignments at management-group/subscription/resource scope). All answer who can do what on which resource, but policy models and workload-identity mechanics differ in ways that matter for agent systems.

## Intuition

Human identity is the easy half — SSO federation solves login. The hard half is workload identity: which credential does an agent, tool or inference service present, how narrowly is it scoped, how fast does it expire, and can audit logs attribute actions to the originating user? Design for the workload, not the console.

## How it works / Formal theory

AWS: policies are JSON documents attached to identities (identity-based) or resources (resource-based); roles are assumed for temporary credentials; permission boundaries cap a role's maximum; SCPs cap accounts. Evaluation: explicit deny wins; otherwise union of allows within boundaries. Google: allow policies bind members to roles at hierarchy levels, inherited downward; predefined/custom roles bundle permissions; service accounts are both identity and resource; workload identity federation exchanges external tokens without keys. Azure: Entra ID identities plus RBAC role assignments (built-in/custom roles) at scopes; managed identities give Azure resources Entra identities without stored secrets; Conditional Access governs human sign-in risk.

```text
effective_permission = identity_policies ∩ boundary/SCP/org-policy ceilings − explicit_denies
least_privilege_agent = read specific bucket prefix + invoke specific model + write specific table
credential_lifetime: minutes-to-hours temporary > long-lived access keys (avoid)
```

For agents: per-agent/per-tenant roles where feasible, session policies narrowing further per task, short-lived tokens, no static keys in code or prompts. Permission boundaries/session policies prevent an agent-creation workflow from minting over-privileged roles (privilege escalation via iam:PassRole-class permissions is the classic trap).

## Diagram

```text
+--------------------------------------------------------------------+
| Cloud IAM compared: AWS IAM vs Google IAM vs Microsoft Entra ID    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Temporary, scoped, platform-issued workload credentials         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Effective permission = grants ceilings denies                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Scope agents to exact bucket/model/table and tenant prefix      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Boundaries/org policies prevent privilege escalation by         |
| delegation                                                         |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical least-privilege agent: reads documents from one bucket prefix, calls one hosted model, writes results to one table. AWS: role with policy allowing `s3:GetObject` on `arn:...:bucket/tenant-a/*`, `bedrock:InvokeModel` on specific model ARN, `dynamodb:PutItem` on one table; permission boundary preventing broader grants; assumed via workload identity with 1-hour sessions. Google: service account with `storage.objectViewer` conditioned to prefix, Vertex AI user role scoped to project, BigQuery data editor on one dataset; no service-account key file, attached to workload. Azure: managed identity with Storage Blob Data Reader on one container, Cognitive Services OpenAI User on one resource, Cosmos DB data contributor on one container. Same intent, three policy languages; test with policy simulators and negative tests (attempt other tenant's prefix, expect deny).

## Comparisons & trade-offs

| Dimension | AWS IAM | Google IAM | Entra ID + Azure RBAC |
|---|---|---|---|
| Policy model | JSON policies, identity+resource based | Role bindings inherited down hierarchy | Role assignments at scopes |
| Workload identity | IAM roles, IRSA/pod identity | Service accounts, workload identity federation | Managed identities |
| Ceiling mechanism | SCPs, permission boundaries | Org policies, deny policies | Azure Policy, management-group scope |
| Condition granularity | Rich condition keys | IAM Conditions (CEL) | ABAC conditions (limited resources) |
| Human SSO | IAM Identity Center | Cloud Identity/Workspace federation | Entra ID, Conditional Access |
| Classic trap | PassRole escalation, wildcard resources | Primitive roles (Editor/Owner) overuse | Owner/Contributor at subscription scope |

## Failure modes & traps

- Long-lived access keys/service-account keys in code, images or agent context.
- Wildcard actions/resources (`s3:*` on `*`) copied from tutorials into production roles.
- Primitive/broad roles (Google Editor, Azure Contributor at subscription, AWS AdministratorAccess) for workloads.
- Agent able to modify its own role or pass privileged roles to other services.
- Human and workload identities conflated: agent acts with a person's credentials, audit attribution lost.
- Cross-account/project trust without external-ID/condition constraints (confused deputy).
- Permissions never reviewed: unused-access findings ignored until incident.

## Interview follow-ups

**Q1. Least-privilege agent policy?** Model answer: enumerate exact actions/resources, scope by tenant prefix/ARN, temporary credentials, boundary ceiling, negative tests proving denials.

**Q2. Workload identity per cloud?** Model answer: AWS roles/IRSA, Google service accounts with federation (no keys), Azure managed identities; all short-lived, platform-issued.

**Q3. Permission boundary purpose?** Model answer: caps maximum permissions a role can ever get, enabling safe delegation of role creation without escalation.

**Q4. Audit attribution for agents?** Model answer: agent identity plus originating user/session claims in logs; never shared human credentials.

**Q5. Biggest IAM anti-patterns?** Model answer: static keys, wildcards, primitive roles, self-modifying agents, unreviewed standing access.

## Cheat sheet

- Temporary, scoped, platform-issued workload credentials; no static keys.
- Effective permission = grants ∩ ceilings − denies.
- Scope agents to exact bucket/model/table and tenant prefix.
- Boundaries/org policies prevent privilege escalation by delegation.
- Negative-test policies; review unused access continuously.
- Attribute actions to user + agent + tool in audit logs.

Access reviews and just-in-time elevation complete the model for humans: standing production admin is replaced by time-boxed, approved, logged elevation. For agents the analogue is task-scoped session policies minted per job and expiring with it. Both replace permanent privilege with auditable, expiring grants — the direction every cloud IAM system is moving.


Federation design for humans deserves equal care: central identity provider, MFA/Conditional Access policies, group-based role assignment rather than per-user grants, and break-glass accounts with strong monitoring. IAM quality is measured at 3 a.m. during an incident, when engineers need fast legitimate access and attackers probe for the standing privilege nobody remembered granting.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
