---
title: Google Gemini Enterprise Agent Platform deep-dive (evolution of Vertex AI)
group: Latest — Dec 2026 update
order: 426
---
# Google Gemini Enterprise Agent Platform deep-dive (evolution of Vertex AI)

> L19. Cloud deployment II: AI platforms, IaC, CI/CD, FinOps & vLLM on cloud (2026)

## Definition

Google Gemini Enterprise Agent Platform is Google Cloud's agent-building and agent-running platform, the evolution of Vertex AI: it unifies model access (Gemini models and Model Garden third-party/open models), agent development (Agent Studio low-code and the Agent Development Kit, ADK, code-first), Agent Runtime for deploying long-running stateful agents, Memory Bank for persistent agent memory, an agent/MCP registry for discovering tools and agents, and governance/observability (tracing, evaluation, policy). Where Vertex AI was framed around ML models and endpoints, the renamed platform is framed around agents as the deployable unit.

## Intuition

Google's bet is that the agent — not the model endpoint — is what enterprises deploy, govern, and pay for. So the platform packages the full loop: build an agent visually or in code, deploy it to a runtime that keeps sessions alive through long tool chains, give it memory across conversations, register its tools so other agents can find them, and watch its traces and eval scores centrally. If your estate is Google Cloud and your data already sits in BigQuery/GCS, the shortest path from prototype to governed production agent runs through this platform.

## How it works / Formal theory

ADK is the code-first framework: define agents, tools (Python functions, OpenAPI, MCP servers), sub-agent delegation, callbacks, and session/state handling, then deploy the same code locally or to Agent Runtime. Agent Studio offers the low-code counterpart for business builders, generating agents that still land on the same runtime and governance. Agent Runtime hosts agents with session persistence, scaling, and long-running execution; Memory Bank extracts and stores long-term memories (facts, preferences) scoped per user, retrieved into context at conversation start. The registry catalogues agents and MCP servers with metadata for discovery and access control. Model Garden provides the model catalogue — Gemini family plus partner and open models — with deployment options from serverless endpoints to dedicated instances. Grounding connects agents to enterprise data via Vertex AI Search and Google data sources with ACL-aware retrieval. Observability integrates tracing (OpenTelemetry-compatible), logging, and evaluation services that score responses and trajectories.

```text
build:   ADK code  OR  Agent Studio (low-code)  -> same agent definition
deploy:  Agent Runtime (sessions, scaling, long-running state)
memory:  Memory Bank (long-term facts per user) + session state (short-term)
tools:   MCP servers / functions, discovered via registry, ACL'd per agent
models:  Gemini + Model Garden; grounding via enterprise search
govern:  traces, evals, policy, IAM (service account per agent)
cost  =  model tokens + runtime consumption + memory/search operations
```

Key design choices: ADK versus Studio (code review and CI favour ADK for production), memory scope and consent, tool registry governance (who may publish an MCP server other agents can call), and evaluation design — trajectory-level scoring, not just final-answer checks.

## Diagram

```text
+--------------------------------------------------------------------+
| Google Gemini Enterprise Agent Platform deep-dive (evolution of    |
| Vertex AI)                                                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Evolution of Vertex AI; agent is the deployable unit            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Build: ADK (code-first) or Agent Studio (low-code)              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Memory Bank = long-term per-user facts                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Registry catalogues agents and MCP servers                      |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a bank builds a relationship-manager copilot with ADK. The root agent delegates to sub-agents for portfolio lookup (BigQuery-backed tool), document Q&A (grounded search over product PDFs with ACLs), and meeting-note drafting. Deployed to Agent Runtime, sessions persist across a manager's day; Memory Bank retains client preferences ("prefers Hindi summaries", "quarterly review in March") with explicit consent and a deletion path. Tools are registered in the MCP registry with owners and scopes; the portfolio tool requires the manager's delegated identity so row-level security in BigQuery still applies. Evaluation: a 250-case golden set runs in CI on every ADK change; online evaluation samples 10% of sessions for groundedness. In this hypothetical, prep time per client meeting drops from 45 to 15 minutes, and the two production incidents in the first quarter are both tool-permission misconfigurations caught by trace review — illustrating that governance, not model quality, was the binding constraint.

## Comparisons & trade-offs

| Dimension | Gemini Enterprise Agent Platform | AWS Bedrock + AgentCore | Microsoft Foundry Agent Service |
|---|---|---|---|
| Build | ADK (code) + Agent Studio (low-code) | Framework-agnostic on Runtime | Prompt agents + hosted agents, Copilot Studio |
| Runtime | Agent Runtime, stateful sessions | Runtime microVM sessions | Hosted agent runtime |
| Memory | Memory Bank | AgentCore Memory | Platform memory/threads |
| Tools | MCP registry, function/OpenAPI tools | Gateway to MCP | MCP/A2A tools, connectors |
| Data gravity | BigQuery, GCS, Google Workspace | S3, AWS data services | Microsoft 365, Azure data |
| Best when | Google Cloud estate, Gemini models | AWS estate | Microsoft estate, Entra identity |

## Failure modes & traps

- **Studio-to-production gap**: a low-code agent with no version control, evals, or code review promoted straight to customers.
- **Memory Bank over-retention**: storing sensitive client facts without consent, retention limits, or deletion tooling.
- **Registry without governance**: any team publishing MCP tools that other agents call with broad service-account rights.
- **Identity shortcut**: agent service account with project-wide data access instead of delegated user identity plus row-level security.
- **Grounding assumed**: search connected but ACLs not synced, so answers cite documents the user cannot open.
- **Rename confusion**: Vertex AI APIs, quotas, and docs migrating under new names; pin SDK versions and read migration notes.

## Interview follow-ups

**Q1. What changed from Vertex AI to Gemini Enterprise Agent Platform?** The deployable unit shifted from model endpoints to agents: ADK/Studio for building, Agent Runtime for stateful execution, Memory Bank, MCP/agent registry, and agent-level governance and evaluation.

**Q2. ADK or Agent Studio for a production agent?** ADK when you need code review, CI eval gates, and complex delegation; Studio for rapid business-built agents under central governance. Both deploy to the same runtime.

**Q3. How does Memory Bank differ from session state?** Session state is short-term conversation context; Memory Bank persists extracted long-term facts per user across sessions, with consent and deletion controls.

**Q4. How do you secure tool access?** Per-agent service accounts, delegated user identity where data ACLs matter, registry approval for published MCP servers, and trace-level audit of every tool call.

**Q5. How do you evaluate agents on this platform?** Golden datasets in CI, trajectory and groundedness scoring, online sampled evaluation, and promotion thresholds — measured per agent version.

## Cheat sheet

- Evolution of Vertex AI; agent is the deployable unit.
- Build: ADK (code-first) or Agent Studio (low-code). Run: Agent Runtime, stateful and long-running.
- Memory Bank = long-term per-user facts; session state = short-term context.
- Registry catalogues agents and MCP servers; govern who publishes and who calls.
- Models via Gemini + Model Garden; grounding via enterprise search with ACLs.
- Per-agent identity, delegated user rights for data, traces + evals as launch gates.

## Primary sources & fact-check

Fact-check (2026-12-26): Gemini Enterprise Agent Platform is the evolution/rename of Vertex AI; current component names include Agent Runtime, Sessions and Agent Platform Memory Bank. Older Vertex AI / Agent Engine names in existing code and docs map onto these.

- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
