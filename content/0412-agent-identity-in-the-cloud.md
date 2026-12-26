---
title: Agent identity in the cloud
group: Latest — Dec 2026 update
order: 412
---
# Agent identity in the cloud

> L18. Cloud deployment I: AWS vs Google Cloud vs Azure foundations (2026)

## Definition

Agent identity is verifiable identity for an AI agent as a principal: inbound authentication of users calling the agent, the agent's own credential for calling tools/models, delegated authority scoping what it may do on a user's behalf, and audit attribution tying actions to user, agent and tool. Platforms such as Amazon Bedrock AgentCore formalise agent identity alongside runtime, memory and tool gateway components.

## Intuition

An agent is neither a user nor a traditional service. It acts for a user, with its own software identity, through tools with their own credentials. Collapsing these into one shared API key destroys attribution, scoping and revocation. Keep the three identities distinct and bind them per session.

## How it works / Formal theory

Flow: user authenticates to application (OIDC); application invokes agent presenting user context; agent runtime holds its own workload identity (cloud IAM role/managed identity/service account); for each tool, token exchange mints a short-lived, audience-scoped credential encoding user, agent, tenant, permitted actions and expiry; tool/backend authorises server-side against that token, never trusting model assertions about identity.

```text
token_claims = {sub: user, act: agent_id, tenant, scope: [tool:action:resource], exp: minutes, aud: tool}
authorisation = backend_policy(claims, resource)   # model text is never a claim
delegation_depth: user -> agent -> sub-agent/tool, scope only narrows at each hop
```

Inbound vs outbound credentials differ: inbound proves who may invoke the agent; outbound proves what the agent may do downstream. Credential vaulting: OAuth tokens/API keys for third-party tools stored in a managed vault, injected at tool-call time, never exposed to model context. Per-agent identity enables revocation (disable one misbehaving agent), rate/budget limits per agent, and reputation/policy by agent version. Multi-agent systems need mutual authentication and capability attenuation: a sub-agent receives a subset of the parent's scope, with provenance chain preserved.

## Diagram

```text
+--------------------------------------------------------------------+
| Agent identity in the cloud                                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Three identities: user, agent, tool/backend - bind per session, |
| never merge                                                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Token exchange mints short-lived, audience- and scope-limited   |
| credentials                                                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Backend authorises token claims                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Vault injects secrets at call time                              |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: employee asks agent to summarise CRM account and file a support ticket. User OIDC token → app session. Agent runtime identity: cloud role allowed to invoke model and tool gateway only. CRM tool call: gateway exchanges for token scoped `crm:read:account/123`, tenant-bound, 5-minute expiry; CRM backend verifies signature, scope and tenant. Ticket tool: token scoped `itsm:create:ticket` with requester = employee; creation logged with user+agent+tool IDs. Prompt injection in CRM notes tries to make agent export all accounts: token scope permits only account 123 read, export action absent, policy denies. Revoking the agent's identity stops all its tool access without touching employee credentials.

## Comparisons & trade-offs

| Identity approach | Attribution | Scope control | Revocation | Risk |
|---|---|---|---|---|
| Shared API key | None | None | Breaks everything | Untraceable, over-privileged |
| Agent acts as user (user token forwarded) | User only | User's full rights | User session | Confused deputy, over-privilege |
| Agent own identity only | Agent only | Agent-wide | Per agent | Loses per-user authorisation |
| Delegated scoped tokens (user+agent claims) | Full chain | Per task/tool/resource | Per token/agent/user | Implementation complexity |
| Platform agent identity (AgentCore-class) | Built-in chain | Gateway-enforced | Managed | Platform lock-in, feature limits |

## Failure modes & traps

- Model-asserted identity: tool trusts `user_id` argument generated by the model instead of token claims.
- Forwarding user tokens to tools, granting agent the user's full privileges.
- Secrets in prompts/context for tools to use; they leak into logs and outputs.
- Long-lived agent credentials without rotation or per-environment separation.
- Sub-agents inheriting full parent scope; delegation must attenuate.
- Audit logs missing agent version/config, so behaviour changes cannot be tied to deployments.
- Identity without authorisation: authenticated agent still needs per-resource policy checks.

## Interview follow-ups

**Q1. Design identity flow user→agent→tool→DB.** Model answer: OIDC user auth, agent workload identity, token exchange per tool with narrowed scope/expiry/audience, backend authorises claims, full-chain audit.

**Q2. Inbound vs outbound credentials?** Model answer: inbound proves caller may invoke agent; outbound proves agent may act on downstream systems, scoped per tool and user.

**Q3. Why not forward user token?** Model answer: grants user's full rights to a manipulable agent; delegated tokens narrow to task scope with agent attribution.

**Q4. Secret handling for third-party tools?** Model answer: vaulted credentials injected by gateway at call time; model sees tool results, never raw secrets.

**Q5. Multi-agent delegation?** Model answer: mutual auth, capability attenuation each hop, provenance chain in tokens and logs, independent authorisation at each agent/tool.

## Cheat sheet

- Three identities: user, agent, tool/backend — bind per session, never merge.
- Token exchange mints short-lived, audience- and scope-limited credentials.
- Backend authorises token claims; model text asserts nothing.
- Vault injects secrets at call time; context never contains them.
- Delegation only narrows scope; audit the full chain.
- Per-agent revocation, budgets and version attribution.

Identity lifecycle operations matter in production: agent registration and ownership, credential rotation, decommissioning agents and their tokens, and periodic review of scopes actually used versus granted. Orphaned agent identities with standing tool access are the AI-era equivalent of forgotten service accounts, and they accumulate exactly as fast as teams prototype new agents.


Testing identity flows belongs in CI: negative tests proving expired tokens, wrong-audience tokens, widened scopes and cross-tenant claims are rejected by each tool backend. Identity bugs are silent until exploited; automated rejection tests turn the delegation design from documentation into enforced behaviour that survives refactors of agent and tool code.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
