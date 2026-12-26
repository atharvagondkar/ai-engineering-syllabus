---
title: Landing zones: AWS accounts vs Google projects/folders vs Azure subscriptions/management groups
group: Latest — Dec 2026 update
order: 410
---
# Landing zones: AWS accounts vs Google projects/folders vs Azure subscriptions/management groups

> L18. Cloud deployment I: AWS vs Google Cloud vs Azure foundations (2026)

## Definition

A cloud landing zone is the pre-built foundation of accounts/projects/subscriptions, organisational hierarchy, identity, networking, policy guardrails and logging into which workloads deploy. AWS expresses it as Organizations with accounts and SCPs; Google Cloud as organisation/folders/projects with organisation policies; Azure as management groups/subscriptions with Azure Policy. For AI platforms it separates environments and blast radii before the first model is deployed.

## Intuition

Accounts are the strongest isolation boundary clouds offer — billing, quotas, IAM and network all scope there. A landing zone decides in advance where dev experiments, production inference, sensitive data and shared platform services live, so teams move fast inside guardrails instead of negotiating exceptions per project.

## How it works / Formal theory

Hierarchy and policy inheritance: AWS Organizations OUs apply Service Control Policies (maximum permission ceilings) to member accounts; Google Cloud folders/projects inherit organisation policy constraints (e.g. restrict external IPs, allowed regions, VPC Service Controls perimeters); Azure management groups inherit Azure Policy assignments and RBAC to subscriptions/resource groups. Guardrail types: preventive (deny non-compliant creation), detective (config rules/audit), and corrective automation.

AI-specific structure: separate accounts/projects for platform (shared inference, model registry), product workloads per environment (dev/stage/prod), data (training corpora, sensitive datasets), and sandbox/experimentation with budget caps. GPU quota is per account/project/region — landing-zone design determines where quota accumulates and who can consume it. Centralised logging (CloudTrail, Cloud Audit Logs, Azure Activity Log) into a security account/project that workload admins cannot modify. Network hub-spoke: shared VPC/VNet hub for connectivity, spokes per environment.

```text
blast_radius(workload) = accounts/projects it can reach x policies inherited x network paths
design rule: prod data and prod inference isolated from dev credentials and dev networks
quota_plan = GPU quota per account/project/region aligned to capacity forecast
```

## Diagram

```text
+--------------------------------------------------------------------+
| Landing zones: AWS accounts vs Google projects/folders vs Azure    |
| subscriptions/management groups                                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Account/project/subscription is the blast-radius unit           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. AWS SCPs, Google org policies/VPC-SC, Azure Policy: inherited   |
| guardrails                                                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Separate security/logging, network, platform, data,             |
| environments, sandbox                                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. GPU quota lives per account/project/region - plan it in the     |
| landing zone                                                       |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical AI platform on AWS, mapped to equivalents: management account (Organizations, billing), security/log-archive account (CloudTrail org trail, immutable storage), network account (Transit Gateway hub), platform-prod account (inference clusters, model registry), data-prod account (training/eval datasets, KMS keys), product accounts per team/environment, sandbox OU with SCPs denying production data access, budget alerts and auto-shutdown. Google mapping: org → folders (platform, products, sandbox) → projects per environment, org policies restricting regions/external IPs, VPC-SC perimeters around data projects. Azure mapping: management groups mirroring the same tree, subscriptions per environment, Azure Policy denying public endpoints on AI/data services. The tree shape transfers; policy languages and quota mechanics differ.

## Comparisons & trade-offs

| Dimension | AWS | Google Cloud | Azure |
|---|---|---|---|
| Isolation unit | Account | Project | Subscription |
| Hierarchy | Organizations → OUs → accounts | Org → folders → projects | Management groups → subscriptions → resource groups |
| Guardrail policy | SCPs (permission ceilings), IAM boundaries | Organisation policies, VPC-SC | Azure Policy, RBAC |
| Identity | IAM Identity Center | Cloud Identity / Workspace, IAM | Microsoft Entra ID |
| Audit log | CloudTrail | Cloud Audit Logs | Azure Activity Log / Monitor |
| AI quota scope | Account/region | Project/region | Subscription/region |

## Failure modes & traps

- One account/project for everything: dev experiment compromises or deletes production; quota contention invisible.
- Guardrails only detective: alerts after public endpoint or cross-region data copy already happened; preventive policies for irreversible actions.
- Log archive writable by workload admins, destroying evidence value.
- GPU quota requested in the wrong account/region during launch crunch; quota is landing-zone planning.
- Sandbox without budget/auto-shutdown: forgotten GPU instances burn budget.
- Policy inheritance surprises: SCP/policy at parent silently breaking child workloads; test in sandbox OU first.
- Data residency: region-restriction policies absent, replicas/logs drift to non-approved regions.

## Interview follow-ups

**Q1. Design an AI landing zone.** Model answer: org hierarchy separating security/logging, network, platform, data, product environments and sandbox; preventive policies for region/public-access; central immutable logs; GPU quota plan.

**Q2. SCP vs IAM policy?** Model answer: SCP caps maximum permissions for accounts in an OU regardless of IAM grants; IAM grants within that ceiling. Both must allow.

**Q3. Google/Azure equivalents?** Model answer: folders/projects with org policies and VPC-SC; management groups/subscriptions with Azure Policy. Same tree, different policy mechanics.

**Q4. Environment separation for AI?** Model answer: dev/stage/prod accounts with separate data, credentials, quotas and networks; promotion via pipeline, not credential sharing.

**Q5. Preventive vs detective guardrails?** Model answer: preventive for irreversible/high-risk (public exposure, region, encryption), detective+auto-remediation for drift; measure policy violation rates.

## Cheat sheet

- Account/project/subscription is the blast-radius unit; design hierarchy first.
- AWS SCPs, Google org policies/VPC-SC, Azure Policy: inherited guardrails.
- Separate security/logging, network, platform, data, environments, sandbox.
- GPU quota lives per account/project/region — plan it in the landing zone.
- Immutable central logs workload admins cannot alter.
- Sandbox with budgets and auto-shutdown; prod data unreachable from dev.

Landing zones are living systems: new AI services need policy updates (allow-listed services, private-endpoint requirements, data-residency regions), and exceptions need expiry dates rather than permanent holes. Review the hierarchy when teams/products change; a structure mirroring last year's org chart quietly misaligns accountability, billing and access reviews.


Cost governance belongs in the landing zone too: tagging standards enforced by policy, budgets and alerts per account/project, and showback reporting by team and workload from day one. AI spend concentrates in GPU and model-API line items that surprise finance when attribution is retrofitted; structure that makes cost visible early prevents the emergency cost-cutting that damages production capacity later.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
