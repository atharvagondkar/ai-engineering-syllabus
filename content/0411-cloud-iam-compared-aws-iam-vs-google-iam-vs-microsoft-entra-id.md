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

## Deep dive — derivations, edge cases and decision rules

### Derivation: policy evaluation as set algebra, and where the three clouds diverge

AWS evaluation is an explicit-deny-wins intersection: an action is allowed only if some identity or resource policy allows it, no policy explicitly denies it, and permission boundaries, SCPs and session policies all permit it. Google IAM is primarily additive allow-bindings inherited down the hierarchy, with deny policies and org-policy constraints as the subtractive layer; the practical consequence is that a grant at folder level silently reaches every project beneath it, including projects created later. Azure RBAC is also additive role assignments at scopes, with Azure Policy and deny assignments as separate mechanisms, so removing access means finding every assignment path, not flipping one deny. Formally, in all three, effective permission is a union of grants minus denies, intersected with ceilings — but which term is easiest to audit differs, and auditability is the operational property that matters.

$$\text{allowed} \iff \left(\bigcup_i \text{grant}_i\right) \cap \left(\bigcap_j \text{ceiling}_j\right) \setminus \left(\bigcup_k \text{deny}_k\right) \ni \text{action}$$

Privilege-escalation paths are graph reachability: permissions like passing a role, creating credentials, or modifying policies are edges from a low-privilege node to a higher one. The security question is never just what a role can do directly, but what it can reach in two or three hops — an agent role that can create a new role with a boundary it controls is effectively admin with extra steps.

### Second quantified hypothetical

Second quantified hypothetical (distinct from the worked example above): an audit finds 300 workload roles; 12% have a wildcard resource on a data action, and 5% can pass or create roles. Assume, hypothetically, each over-privileged role independently has a 0.5% annual probability of being the entry point in an incident costing \$400,000. Expected annual loss from the 36 wildcard roles is roughly $36 \times 0.005 \times \$400{,}000 = \$72{,}000$; from the 15 escalation-capable roles, if their incident cost is triple because reach is account-wide, about \$90,000. Sensitivity: halving role count by consolidating duplicate roles barely changes risk if the survivors keep wildcards, whereas scoping resources on the same 36 roles cuts the first term toward zero. Remediation order follows expected-loss reduction per engineering hour: escalation edges first, wildcard data access second, cosmetic policy cleanup last.

### Edge cases and failure signatures

Condition keys that look restrictive but evaluate permissively when the key is absent from the request context. Resource policies granting cross-account access that identity-side reviews never see. Service-account impersonation chains in Google Cloud where each hop is legitimate and the composition is admin. Entra ID group memberships inherited through nested groups, so RBAC review shows a group name while membership quietly grew. Temporary credentials cached by agent frameworks beyond their intended session, surviving revocation of the underlying role assignment until expiry.

### Decision rules

- If a role can create/modify roles, pass roles, or mint credentials, then classify it as privileged regardless of its direct data permissions, and require boundaries it cannot edit.
- If a grant is made above project/subscription level, then enumerate current and future inheritors; prefer the lowest scope that works.
- If wildcard resources appear on data actions in production, then treat as a finding with an owner and date, not a style issue.
- If credential lifetime exceeds task duration materially, then shorten sessions before adding monitoring; expiry is the cheapest revocation.
- If negative tests (attempt other tenant, other bucket, denied action) are not in CI, then least-privilege claims are unverified assertions.

Access reviews close the loop that policy authoring opens: periodically list who and what can reach production data, including group-derived and resource-policy paths, and require owners to re-justify or lose grants. Automated unused-permission analysis helps, because permissions never exercised in ninety days are usually safe to remove, whereas permissions exercised daily by an agent deserve scoping attention rather than removal.

### Sources

- [AWS IAM — policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [Google Cloud IAM — overview](https://cloud.google.com/iam/docs/overview)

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
