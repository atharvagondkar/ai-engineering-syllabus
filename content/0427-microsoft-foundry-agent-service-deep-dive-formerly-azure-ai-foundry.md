---
title: Microsoft Foundry + Agent Service deep-dive (formerly Azure AI Foundry)
group: Latest — Dec 2026 update
order: 427
---
# Microsoft Foundry + Agent Service deep-dive (formerly Azure AI Foundry)

> L19. Cloud deployment II: AI platforms, IaC, CI/CD, FinOps & vLLM on cloud (2026)

## Definition

Microsoft Foundry (formerly Azure AI Foundry, earlier Azure AI Studio) is Microsoft's platform for building, evaluating, and deploying AI applications and agents on Azure. Its Agent Service runs three agent types: prompt agents (declarative instructions, model, and tools, hosted entirely by the platform), voice-based prompt agents (real-time voice, orchestration managed by Foundry), and hosted agents (your containerised agent code running in Foundry-managed infrastructure). Each agent can carry a dedicated Microsoft Entra ID identity, connect to MCP servers and A2A endpoints as tools, and emit traces and evaluations through Foundry's observability. Copilot Studio is the low-code sibling for business-built agents, increasingly sharing the same governance.

## Intuition

Microsoft's angle is enterprise identity and the Microsoft 365 estate. An agent in Foundry is a first-class Entra principal: it has its own identity, conditional-access policies, and audit trail, and it reaches SharePoint, Teams, and Azure data through governed connectors. For an organisation already standardised on Entra ID and Azure, that identity story — plus data-residency commitments — often decides the platform choice before model benchmarks are even opened.

## How it works / Formal theory

A Foundry project organises models, agents, evaluations, and connections under Azure RBAC and networking controls (private endpoints, managed VNets). Prompt agents are defined by instructions, a model deployment, and tools (file search, code interpreter, Azure AI Search, MCP servers, A2A agents, OpenAPI tools); the service manages threads, tool execution loops, and scaling. Hosted agents package custom frameworks (Semantic Kernel, LangGraph, custom code) into containers the platform runs with session isolation, scaling, and identity injection. Dedicated Entra identity per agent means tool calls authenticate as the agent, enabling least-privilege grants, conditional access, and per-agent audit — distinct from on-behalf-of user delegation, which is also supported where user ACLs must apply. Tracing captures model/tool spans (OpenTelemetry-based, surfaced in Azure Monitor/Application Insights), and evaluations score quality, groundedness, and safety, runnable in CI or on sampled production traffic. Content safety filters, prompt shields, and groundedness detection are platform features rather than application code. Migration from classic Azure AI Foundry/Agent Service versions involves project and API changes; pin SDK versions and treat the rename as a breaking-change boundary to verify, not assume.

```text
Foundry project (RBAC, private networking, connections)
  prompt agent:  instructions + model deployment + tools (MCP / A2A / search / code)
  hosted agent:  your container + framework, platform-run sessions
  identity:      dedicated Entra ID per agent (+ optional user delegation)
  observe:       traces -> Azure Monitor; evaluations in CI + online sampling
  safety:        content filters, prompt shields, groundedness checks
cost = model deployment tokens/PTU + hosted-agent compute + tool/search calls
```

Design decisions: prompt versus hosted (speed and governance versus framework control), identity model per tool (agent identity versus delegated user), network isolation level, and evaluation thresholds for promotion between environments.

## Diagram

```text
+--------------------------------------------------------------------+
| Microsoft Foundry + Agent Service deep-dive (formerly Azure AI     |
| Foundry)                                                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Foundry = formerly Azure AI Foundry/Studio                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Dedicated Entra ID per agent: least privilege, conditional      |
| access, audit                                                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Tools via MCP and A2A; search over Azure AI Search with ACL     |
| sync                                                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Tracing to Azure Monitor; evaluations in CI and online          |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: an insurer deploys a claims-intake agent in Foundry. A prompt agent handles document Q&A over Azure AI Search with SharePoint ACLs synced, while a hosted agent (custom code) orchestrates the multi-step intake: extracting fields, calling the claims system via an MCP server, and drafting the claim summary. Each agent has its own Entra identity; the hosted agent's identity can create draft claims but not approve payments, enforced by the claims API checking the agent principal. Human adjusters approve submissions above a hypothetical $5,000. Evaluations run nightly on 400 golden claims; groundedness below 0.92 or field-extraction accuracy below 97% blocks release. In this hypothetical rollout, intake handling time drops 38%, and the first audit finding is not model error but an over-privileged connector identity — fixed by splitting identities per agent, exactly the control the platform is built around.

## Comparisons & trade-offs

| Dimension | Microsoft Foundry Agent Service | AWS AgentCore | Google Agent Platform |
|---|---|---|---|
| Agent modes | Prompt agents + hosted containers | Framework code on Runtime | ADK code + Agent Studio |
| Identity | Dedicated Entra ID per agent | AgentCore Identity, IAM | Per-agent service accounts |
| Tools | MCP, A2A, Azure connectors, search | Gateway MCP tools | MCP registry, function tools |
| Data estate | Microsoft 365, SharePoint, Azure | AWS services | Google Workspace, BigQuery |
| Safety | Content filters, prompt shields built in | Bedrock Guardrails + Cedar Policy | Platform safety/eval services |
| Best when | Entra/Azure standardised enterprise | AWS estate | Google Cloud estate |

## Failure modes & traps

- **Shared agent identity**: all agents acting as one powerful principal; audit and least privilege collapse. Use dedicated Entra identities.
- **Prompt agent stretched too far**: complex stateful logic forced into declarative instructions instead of a hosted agent.
- **ACL drift**: SharePoint permissions change but the search index sync lags, exposing restricted documents in answers.
- **Classic-to-new migration assumed**: APIs, project structure, and SDKs changed across Foundry generations; verify against current docs.
- **Safety filters as sole guardrail**: content filters do not replace tool-level authorisation and approval gates for state-changing actions.
- **Evaluation theatre**: dashboards exist but no threshold blocks a bad release.

## Interview follow-ups

**Q1. Prompt agents versus hosted agents — when each?** Prompt agents for declarative, tool-using assistants needing fast governed deployment; hosted agents when you need custom frameworks, complex state, or specialised orchestration in your own container.

**Q2. Why does a dedicated Entra identity per agent matter?** Least-privilege grants, conditional access, revocation, and per-agent audit; a compromised or misbehaving agent can be fenced without touching others.

**Q3. How do MCP and A2A fit Foundry?** MCP servers supply tools; A2A endpoints let Foundry agents delegate to external agents (and vice versa), both under platform identity and tracing.

**Q4. How do you govern quality in production?** Golden-set evaluations in CI, online sampled scoring for groundedness/safety, trace review, and promotion gates tied to thresholds.

**Q5. What migration risks come with the Foundry rename?** Project/API/SDK changes between classic and new Foundry; inventory agents, pin versions, re-test identity and networking, and migrate with evaluation comparisons.

## Deep dive — derivations, edge cases and decision rules

### Choosing prompt vs hosted agents, derived

Foundry Agent Service spans prompt agents (declarative: instructions, model, tools; Foundry runs the loop), voice-based prompt agents, and hosted agents (your container, Foundry-managed endpoint, scaling and Entra identity). The economic difference is where orchestration tokens and compute sit. A prompt agent pays model tokens for every reasoning step the platform loop takes, including tool-selection turns; a hosted agent can replace some model calls with deterministic code, so if a workflow has $m$ steps of which a fraction $\phi$ are mechanical (validation, lookup, formatting), hosted orchestration can cut model calls toward $(1-\phi)m$ at the price of operating a container. Latency composes similarly: each platform-mediated tool round trip adds network and queueing terms that in-process code avoids.

$$C_{prompt}\approx m\,(p_{in}x+p_{out}y),\qquad C_{hosted}\approx (1-\phi)m\,(p_{in}x+p_{out}y)+p_{compute}T_{session}$$

Evaluation gating has its own arithmetic: with $n$ golden cases and true accuracy $a$, the standard error is $\sqrt{a(1-a)/n}$, so a 400-case suite at $a=0.95$ resolves differences of only about $\pm2$ points at 95% confidence — thresholds tighter than that are noise dressed as rigour.

### Second hypothetical (distinct from the worked example)

Hypothetical: a mortgage-document agent handles 30,000 cases/month. As a prompt agent it averages $m=11$ model calls per case at 5k input/300 output tokens. Rebuilding as a hosted agent moves document classification, field validation and checklist logic into code ($\phi\approx0.45$), cutting model calls to about 6 per case and input tokens by roughly 45%, while adding container compute that is small next to token spend. Sensitivity: if case volume were 500/month instead, the token saving would not repay the engineering and operations of hosted code, and the prompt agent wins; if the workflow needs a custom protocol, proprietary library or strict in-process data handling, hosted is forced regardless of cost. Voice changes the calculus again: turn latency budgets near 300 ms make extra platform round trips visible, favouring the voice-based prompt agent's managed real-time path over hand-rolled streaming.

### Edge cases and failure modes

Identity sprawl is the recurring audit finding: each hosted agent gets a dedicated Entra identity, but connector/tool identities are often shared and over-privileged, so the effective permission is the union — inventory identities per agent and per tool separately. Prompt-agent definitions are versioned resources; treating portal edits as production changes without CI/CD versioning destroys reproducibility, so manage definitions through SDK/REST/azd in source control. Knowledge sources (Azure AI Search, SharePoint) inherit ACL sync delays, and an agent answering from a document the user just lost access to is a confidentiality bug, not a relevance bug. Regional model/tool availability varies, and quotas (TPM/RPM per deployment) throttle agents in bursts that look like model failures. Session state persistence in hosted agents helps multi-turn flows but creates retention obligations for whatever the sandbox stored.

### Decision rules

- If $\phi$ (mechanical-step fraction) is high and volume is large, then hosted agents repay their operational cost; if the workflow is mostly reasoning over tools, then start prompt-based.
- If evaluation thresholds are tighter than $\approx2\sqrt{a(1-a)/n}$, then enlarge the golden set before gating releases on them.
- If a tool identity can write to a system of record, then split it per agent and scope it to draft/create rather than approve/pay.
- If latency budget per turn is under ~500 ms (voice), then prefer managed real-time paths and measure tool round trips explicitly.

### Sources

- [Microsoft Learn — What is Microsoft Foundry Agent Service?](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)
- [Microsoft Learn — Hosted agents in Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents)

## Cheat sheet

- Foundry = formerly Azure AI Foundry/Studio; Agent Service runs prompt, voice-based prompt and hosted agents.
- Dedicated Entra ID per agent: least privilege, conditional access, audit.
- Tools via MCP and A2A; search over Azure AI Search with ACL sync; Copilot Studio for low-code.
- Tracing to Azure Monitor; evaluations in CI and online; content filters and prompt shields built in.
- Prompt agent = declarative speed; hosted agent = framework control.
- Treat classic-to-new migration as a verified change, not a rename.

## Primary sources & fact-check

Fact-check (2026-12-26): Microsoft Foundry Agent Service now lists three agent types — prompt agents, voice-based prompt agents and hosted agents — not two. Hosted agents get a dedicated Microsoft Entra identity and endpoint.

- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
