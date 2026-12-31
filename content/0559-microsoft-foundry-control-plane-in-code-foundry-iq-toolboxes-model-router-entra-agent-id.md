---
title: 'Microsoft Foundry control plane in code: Foundry IQ indexed vs remote sources, Toolboxes MCP endpoint and versioning, model-router pool, Entra Agent ID zero-permission RBAC, guardrail intervention points and OTel Insights vs trace-eval vs Optimizer'
group: Latest — Dec 2026 update
order: 559
---
# Microsoft Foundry control plane in code: Foundry IQ indexed vs remote sources, Toolboxes MCP endpoint and versioning, model-router pool, Entra Agent ID zero-permission RBAC, guardrail intervention points and OTel Insights vs trace-eval vs Optimizer

> Cloud AI platforms · AI Engineering

## Definition

**Wiring Microsoft Foundry as an enterprise agent control plane** is not "deploy an agent and turn on governance"; it is six separate engineering contracts that must each be configured, scoped and verified: **(1) grounding** — Foundry IQ knowledge bases over *indexed* sources (search index, Blob, Azure SQL, OneLake, indexed SharePoint, files) versus *remote/federated* sources (remote SharePoint, Fabric Data Agent/Ontology, MCP knowledge sources, Work IQ/Fabric IQ integrations, several still preview), where the choice decides freshness, ACL enforcement point and failure mode; **(2) tool supply** — a Toolbox is a named, *versioned* bundle of tools exposed behind **one MCP endpoint**, so an agent pins a toolbox version the way code pins a dependency, instead of carrying dozens of tool definitions inline; **(3) model choice at runtime** — the model router is GA but routes only across a **small curated pool** (tens of models, region/version dependent), not across the 11,000+ marketing catalogue count; **(4) identity** — each agent gets an Entra Agent ID (a specialised service principal under a blueprint) that starts with **zero resource permissions**, and every downstream grant is explicit RBAC you must add, review and re-grant on publish; **(5) guardrails** — four intervention points (user input, tool call, tool response, output) whose agent-side checks are **preview** and scoped to Foundry Agent Service agents and Foundry Models sold by Azure, with exceptions; and **(6) the observability loop** — OpenTelemetry GenAI spans into Application Insights feed three *different* flows that are routinely conflated: **Insights** (findings grouped from recurring trace behaviour, human-reviewed), **trace evaluation** (scoring historical traces) and **Agent Optimizer** (preview; generates candidate configurations a human must promote — it never auto-modifies production). Foundry and Agent Service basics are in [the Foundry deep-dive](0427-microsoft-foundry-agent-service-deep-dive-formerly-azure-ai-foundry.html), identity comparison in [cloud IAM compared](0411-cloud-iam-compared-aws-iam-vs-google-iam-vs-microsoft-entra-id.html) and [agent identity in the cloud](0412-agent-identity-in-the-cloud.html), registry/lifecycle in [0494](0494-agent-registry-and-lifecycle-plane-ownership-versioning-canary-rollback-retirement.html), and the AWS-side analogue in [0558](0558-aws-ai-service-selection-in-code-bedrock-sagemaker-agentcore-quick-and-kiro-boundaries-composition.html); this lesson is the within-Microsoft wiring and its traps.

> Evidence note: triggered by a seed post (Anurag Karuparti, 2026-12-30, https://lnkd.in/p/dRkzEWHq) framing Foundry platform-first; treat it as a pointer, not a source — its newsletter subscriber claim is unverified and ecosystem posts repeat vendor copy verbatim. Corrections that matter in code, all from Microsoft primary docs below: the platform was renamed Azure AI Studio → Azure AI Foundry (Nov 2024) → **Microsoft Foundry** (Ignite, 18 Nov 2025), and "Foundry Control Plane" is now labelled **Microsoft Foundry governance** (Manage > Fleet/Cost/Operations/Compliance, new portal only). The **11k+ models** figure is Microsoft's own marketing count including the Hugging Face / managed-compute / partner long tail — Learn catalog docs simultaneously say "over 1,900" — so never imply 11k equally deployable, governed, region-available, tool-calling models. "Every request passes guardrails" is false as a universal: agent guardrails and the tool-call/tool-response points are preview, non-Foundry agents merely registered in governance are out of scope, classic agents/assistants are unsupported in Fleet inventory, and audio transcription is an exception. Purview and Defender are optional, licence/config-dependent integrations — audit visibility is not DLP enforcement, and Defender real-time protection for Foundry agents is preview with audit mode as the default until a block rule is enabled. CrewAI is a custom-code/protocol-library path (`azure-ai-agentserver-responses`/`invocations`), not a first-class adapter like Microsoft Agent Framework or LangGraph.

## Intuition

Think of the control plane as a compiler pipeline with explicit passes, not a dashboard. Grounding decides what the agent may *know* and how stale that knowledge can be; the Toolbox decides what it may *do*, pinned by version; the router decides *which model* answers this request, from a short allow-list you accepted; Entra Agent ID decides *who it is* when it calls downstream systems — nobody, until you grant it; guardrails are *checks inserted at four points* in the request path, some still preview; and traces are the *test output* you mine three different ways. Each pass fails independently: a perfectly governed identity cannot fix stale indexed content, and a great Toolbox version cannot fix a router pool that excludes the one model your evals passed on. The engineering job is to make each contract explicit in code/config, version it, and know its GA/preview scope before an auditor or an incident asks.

## How it works / Formal framework

- **Foundry IQ: indexed vs remote is a freshness/ACL/latency trade, not a connector list.** Indexed sources are ingested into a knowledge base backed by Azure AI Search (renamed Foundry IQ (Azure AI Search) in Nov 2026; knowledge bases GA Jun 2026): you own chunking/embedding/index refresh, queries are fast and ACL trimming happens against indexed security fields, but content is only as fresh as your last indexing run and deletions/permissions changes lag until re-index. Remote sources (remote SharePoint, Fabric Data Agent/Ontology, MCP knowledge source — preview) query the system of record at request time: fresher and ACLs are evaluated by the source, but you inherit its latency, throttling, auth propagation and availability, and a source outage becomes an agent outage. Rule: index stable, high-volume, latency-sensitive corpora; federate volatile, permission-sensitive or low-volume sources; never index a corpus whose permission revocations must take effect faster than your re-index cadence. The IQ family boundary also matters: Foundry IQ = org knowledge, Fabric IQ = semantic/business data, Work IQ = Microsoft 365 context, Web IQ = web — wiring the wrong IQ is a data-boundary bug, not a relevance bug.
- **Toolboxes: one MCP endpoint, pinned version, governed centrally.** A Toolbox bundles tools (built-in, MCP servers, Logic Apps connectors exposed as MCP, functions) behind a single MCP endpoint with a name and version; the agent references `toolbox@version` instead of embedding tool schemas. That gives you dependency semantics: promote a new toolbox version through dev → eval → prod, roll back by re-pinning, and audit which agents run which tool surface — the same discipline as [the registry/lifecycle plane](0494-agent-registry-and-lifecycle-plane-ownership-versioning-canary-rollback-retirement.html). Caveats: status differs by agent type (hosted-agent Toolboxes GA; prompt-agent Toolboxes entered public preview Sep 2026 with later GA claims — verify for your agent type), managed MCP servers via connector namespaces are preview, and Tool Search/Skills had their own preview→GA path. A toolbox version bump that changes a tool description is a *behaviour* change: re-run tool-selection evals, do not treat it as a no-op deploy.
- **Model router: a curated pool, not the catalogue.** The router (GA in Foundry since Ignite 2025) picks per request among a small pool — 18 models in the 2025-11-18 version, 45 by Nov 2026 per the router-models page — constrained by region, deployment and enablement (some providers need prior deployment). So capacity planning, eval coverage and data-residency review only need to cover the pool *your* deployment can actually reach, but the inverse trap is assuming the router can reach a catalogue model your evals loved. Pin pool membership in config, log the routed-to model on every trace span, and evaluate per routed model, not just in aggregate: an aggregate score can hide one pool member failing a slice.
- **Entra Agent ID: zero permissions by default, grants are your code.** Current object model: Foundry auto-provisions a blueprint plus a default-instance identity per agent; the identity starts with **no resource permissions** — access to Search, SQL, Key Vault, Graph or a Toolbox's downstream APIs exists only where you add RBAC/role assignments scoped to that agent identity. Legacy agents keep a shared project identity with no in-place upgrade, which is an audit finding waiting to happen: one compromised legacy agent inherits the project's reach. Publishing changes identity scope (e.g. to Microsoft 365 Copilot/Teams, GA Jun 2026, org scope needs M365 admin approval; private-network projects cannot use portal publish and need the REST path with a scoped public Activity Protocol endpoint), so re-verify grants *after* publish, not before. Conditional Access / ID Protection / access packages for agent identities may require Agent 365 licensing — budget it, do not assume it.
- **Guardrails: four intervention points, preview scope, policy ladder.** Points: **user input** and **output** (content filters, Prompt Shields, groundedness) are the mature layer for Foundry Models sold by Azure; **tool call** and **tool response** checks for agents are preview. Scope limits: Foundry Agent Service agents only (not other agents registered in governance), exceptions such as audio transcription, and the guardrail must actually be configured/applied. Azure Policy adds the fleet ladder — many built-in definitions (tool allow/deny, agent kinds, egress, content-safety baseline) are still **[Preview]**; **Audit ≠ Deny**: audit reports, deny blocks new non-compliant create/update, and existing violations need remediation, with compliance-scan lag. Hosted-agent egress controls are GA, but governing egress/tool policy via Azure Policy is preview. Teach it as defence-in-depth layers each with a scope and a status, never as "every request is checked". Generic red-teaming discipline is in [0365](0365-red-teaming-and-safety-evals.html); the AI Red Teaming Agent adds scheduled runs on synthetic data, but agentic categories are cloud-only, single-turn, English-only and preview — not a substitute for human red teaming.
- **OTel → App Insights: Insights vs trace-eval vs Optimizer are three flows.** Instrument with OpenTelemetry GenAI semantic conventions (see [0371](0371-agent-trace-span-trees-the-debugging-unit.html) and [0372](0372-opentelemetry-genai-semantic-conventions-operations-and-attributes.html)) into a connected Application Insights resource; without spans/content, everything downstream degrades silently. **Insights** (public preview Sep 2026, GA at Ignite 2026 per roundups; needs a GPT-5+ judge deployment, 7-day first lookback) groups recurring trace behaviour into findings with evidence, likely cause and next action for *human review* — it does not automatically "turn traces into evals". **Trace evaluation** scores historical traces against evaluators (preview-marked in places; sampling, not every trace). **Agent Optimizer** (preview) takes a dataset/traces, evaluates baseline vs candidate instructions/skills/model/tool descriptions, ranks by a composite 0–1 score, and a **human promotes** the winner; it does not modify production itself, portal flow limits apply (e.g. prompt agents without the Copilot harness), and tools with side effects can act during evaluation runs — sandbox them. Fleet cost/token views also depend on this telemetry and are estimates, not billing records; unavailable telemetry must render as *unknown*, never as zero or compliant. Enforceable dollar/token budgets with alert/block are preview; cost attribution basics are in [0191](0191-finops-for-ai-budgets-alerts-per-feature-cost-attribution.html) and [0264](0264-ai-finops-cost-attribution-budgets.html).

```python
# The six contracts as config you review in a PR — not portal clicks you forget.
agent = {
  "grounding": {                      # Foundry IQ: per-source freshness contract
    "indexed":  ["policy-docs"],      # re-index cadence = max staleness; ACLs trimmed at index
    "remote":   ["sharepoint-hr"],    # preview: source ACLs + latency inherited at query time
    "max_staleness_h": 24,            # if revocation must beat this, do not index that corpus
  },
  "toolbox": "support-tools@v14",     # one MCP endpoint; version bump = behaviour change, re-eval
  "router_pool": ["model-a", "model-b"],   # curated pool actually reachable in-region, not 11k
  "identity": {"entra_agent_id": "auto", "grants": [   # starts at ZERO permissions
      ("search-index-reader", "kb-policy"),            # least-privilege, per downstream resource
      ("keyvault-secrets-user", "kv-support")]},       # re-verify after M365/Teams publish
  "guardrails": {"input": "on", "output": "on",
                 "tool_call": "preview", "tool_response": "preview"},  # scope: Agent Service only
  "telemetry": {"otel_genai": True, "app_insights": "ai-support",
                "insights": "human-review", "trace_eval": "sampled",
                "optimizer": "preview-human-promotes"},  # never auto-promote to prod
}
assert agent["identity"]["grants"], "zero-permission identity with no grants = agent that can do nothing"
```

$$ \text{staleness}_{\text{indexed}} \le T_{\text{reindex}} + T_{\text{propagation}} \qquad \text{latency}_{\text{remote}} = \text{latency}_{\text{source}} + \text{latency}_{\text{auth}} $$

$$ \text{coverage}_{\text{router}} = \frac{|\text{pool reachable in region}|}{|\text{catalogue}|} \ll 1 \qquad \text{score}_{\text{optimizer}} \in [0,1],\ \text{promote} = \text{human decision} $$

## Diagram

```text
User / M365 Copilot / Teams  (publish: GA; org scope = admin approval;
  |                            private projects: REST + scoped public endpoint)
  v
[Guardrail: user input] ---- preview scope: Agent Service agents only
  |
  v
Foundry Agent Service agent ---- Entra Agent ID (blueprint + instance)
  |                                starts ZERO permissions -> explicit RBAC
  |-- Model router ----------> curated pool (tens, in-region)  != 11k catalogue
  |-- Foundry IQ ------------> indexed KB (freshness = re-index cadence)
  |                         \-> remote sources (preview; source ACL/latency)
  |-- Toolbox@v14 -----------> ONE MCP endpoint -> tools / connectors / MCP
  |      [Guardrail: tool call (preview)] -> tool -> [tool response (preview)]
  v
[Guardrail: output]
  |
  v
OTel GenAI spans -> Application Insights
  |-- Insights: findings from recurring traces -> human review
  |-- Trace evaluation: score historical traces (sampled, preview-marked)
  \-- Agent Optimizer (preview): candidates ranked 0-1 -> HUMAN promotes

Governance (ex Control Plane): Manage > Fleet / Cost / Operations / Compliance
  Azure Policy: Audit != Deny, many definitions [Preview], scan lag
  Purview / Defender: optional integrations, audit != enforcement, preview parts
  Agent 365: enterprise registry across platforms (distinct from Foundry fleet)
```

## Worked example

Hypothetical (illustrative only): a bank builds a customer-support agent on Foundry. Grounding: policy documents are **indexed** into a Foundry IQ knowledge base with a 24h re-index cadence (stable corpus, latency-sensitive, ACL trimming at index time is acceptable); HR/employee data is *not* in this agent at all, and a volatile product-status feed is queried **remotely** so answers never cite yesterday's outage state — accepting source latency on that one call. Tools: account lookup, card freeze and ticket creation ship as `support-tools@v14` behind one MCP endpoint; the card-freeze tool description change in v15 triggers tool-selection evals before promotion, and rollback is re-pinning v14. Model: the router pool reachable in the bank's region is pinned in config and the routed-to model is logged per span; evals are reported per pool member after an aggregate score hid one model failing the dispute slice. Identity: the agent's Entra Agent ID starts with zero permissions; grants are added one by one (Search index reader on the policy KB, Key Vault secrets user, ticket API role) and re-verified after publishing to Teams for internal pilot, because publish changed the identity scope — a legacy prototype agent still on the shared project identity is retired rather than upgraded in place. Guardrails: input/output filters on, tool-call/tool-response checks enabled knowing they are preview and therefore backed by deterministic tool-side validation (amount limits, idempotency keys) that does not depend on the preview layer; Azure Policy runs in Audit first, Deny only after the compliance scan shows the fleet clean. Observability: OTel spans flow to App Insights; Insights surfaces a recurring "agent asks for account number twice" finding for human review, trace evaluation scores a sampled week of dispute conversations, and the Optimizer proposes a revised instruction set that a human reviews and promotes — with side-effecting tools sandboxed during Optimizer runs so evaluation cannot freeze real cards.

## Failure modes

- **Indexed corpus with fast revocation needs:** permissions revoked in SharePoint but the indexed copy keeps answering until re-index. Defence: staleness contract per source; federate or shorten cadence where revocation speed matters.
- **Remote source as hidden dependency:** preview remote SharePoint/Fabric source throttles or goes down and the agent fails with it. Defence: timeouts, cached fallback answer path, and status checks per agent type before designing on a preview source.
- **Toolbox version drift:** agents silently on different toolbox versions, or a description edit changes tool selection with no eval. Defence: pin versions in config, treat bumps as behaviour changes, audit fleet by toolbox version.
- **Router-pool assumption:** evals pass on a catalogue model the router cannot reach in-region; production routes to a weaker pool member. Defence: eval the reachable pool, log routed-to model, report per-model slices.
- **11k-catalogue planning:** capacity/residency review assumes thousands of governed models; most are long-tail/managed-compute and not agent-ready. Defence: plan against the deployable, tool-calling subset — compare [model catalogues and deployment types](0428-model-catalogues-and-deployment-types-compared.html).
- **Zero-permission surprise, both directions:** new agent can do nothing because no grants were added, or a legacy agent on shared project identity can do everything. Defence: grants as reviewed config; retire shared-identity agents.
- **"Every request is guardrailed":** preview tool-call checks, out-of-scope registered agents, transcription exception and Audit-mode policy leave gaps the slide deck denied. Defence: scope/status matrix per layer; deterministic validation behind preview checks.
- **Insights/Optimizer conflation:** team expects traces to auto-become evals and production to auto-improve. Defence: human review of findings, sampled trace-eval, human promotion of Optimizer candidates, sandboxed side-effecting tools during evaluation.
- **Telemetry absence read as health:** Fleet shows no cost/errors because App Insights was never connected. Defence: unknown ≠ zero; alert on missing spans.
- **Publish-before-controls:** agent published to M365/Teams before identity, Purview/Defender wiring and eval traces exist. Defence: publish is a distribution decision gated on the other five contracts.

## Decision table

| Situation | Choice | Why |
|---|---|---|
| Stable corpus, low latency, ACL lag acceptable | Foundry IQ indexed source | Fast queries, you own refresh; staleness = re-index cadence |
| Volatile or revocation-sensitive source | Remote/federated source (check preview status) | Source ACLs/freshness at query time; inherit latency/availability |
| Many agents sharing a tool surface | Toolbox pinned by version, one MCP endpoint | Dependency semantics: promote, roll back, audit by version |
| Per-request model choice | Model router over pinned in-region pool | Curated tens, not 11k; log routed-to model, eval per member |
| New agent identity | Entra Agent ID, zero permissions + explicit RBAC | Least privilege by construction; re-verify after publish |
| Legacy agent on shared project identity | Retire/rebuild, no in-place upgrade | Shared reach is an audit and blast-radius problem |
| Tool-call/response safety | Preview guardrails + deterministic tool validation | Preview scope cannot be the only line of defence |
| Fleet policy rollout | Azure Policy Audit → remediate → Deny | Audit ≠ Deny; scan lag; many definitions still preview |
| Recurring behaviour in traces | Insights findings → human review | Grouped evidence, not auto-generated evals |
| Score historical conversations | Trace evaluation (sampled) | Separate flow; needs App Insights + OTel spans |
| Improve instructions/skills/model | Agent Optimizer candidates → human promotes | Preview; never auto-modifies production; sandbox side effects |
| Enterprise-wide agent registry | Agent 365 alongside Foundry governance | IT fleet vs developer/platform fleet are different planes |

## Sources

- Seed trigger: Anurag Karuparti, 2026-12-30, https://lnkd.in/p/dRkzEWHq — platform-first framing only; newsletter claim unverified; facts below are from Microsoft primary sources.
- Primary: Foundry governance overview (ex Control Plane) https://learn.microsoft.com/en-us/azure/foundry/control-plane/overview ; manage agents/Fleet https://learn.microsoft.com/en-us/azure/foundry/control-plane/how-to-manage-agents
- Primary: Foundry IQ https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/what-is-foundry-iq ; knowledge sources (indexed vs remote) https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-overview
- Primary: Toolbox (hosted agents) https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/use-toolbox-hosted-agent?pivots=python ; connectors/managed MCP https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/connectors
- Primary: Model router models (curated pool) https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-models ; catalogue marketing count https://azure.microsoft.com/en-gb/products/ai-foundry/models/
- Primary: Agent identity / Entra Agent ID https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-identity ; Entra integration http://learn.microsoft.com/en-us/entra/agent-id/integrate-microsoft-foundry-agent
- Primary: Guardrails overview (intervention points, preview scope) https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview ; guardrail Azure Policy quickstart https://learn.microsoft.com/en-us/azure/ai-foundry/control-plane/quickstart-create-guardrail-policy?view=foundry ; policy definitions https://learn.microsoft.com/en-us/azure/ai-services/policy-reference
- Primary: Agent Optimizer (preview, human promotion) https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-optimizer-overview ; Insights https://learn.microsoft.com/azure/foundry/observability/how-to/agent-insights ; trace evaluation https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/cloud-evaluation-deployed-interactions ; evaluations https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app
- Primary: Hosted agents https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents ; framework migration paths (CrewAI = protocol library) https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/migrate-hosted-agent-preview ; publish to M365 Copilot/Teams https://learn.microsoft.com/azure/foundry/agents/how-to/publish-copilot ; private-network publish https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/publish-copilot-virtual-network
- Primary: AI Red Teaming Agent limits https://learn.microsoft.com/en-us/azure/foundry/concepts/ai-red-teaming-agent ; Defender real-time protection (preview) https://learn.microsoft.com/en-us/defender-xdr/security-for-ai/ai-agent-real-time-protection ; GA/preview quotas statement https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/limits-quotas-regions
- Cross-links in this site: [Foundry Agent Service deep-dive](0427-microsoft-foundry-agent-service-deep-dive-formerly-azure-ai-foundry.html), [cloud IAM compared](0411-cloud-iam-compared-aws-iam-vs-google-iam-vs-microsoft-entra-id.html), [agent identity in the cloud](0412-agent-identity-in-the-cloud.html), [agent registry and lifecycle plane](0494-agent-registry-and-lifecycle-plane-ownership-versioning-canary-rollback-retirement.html), [agent trace span trees](0371-agent-trace-span-trees-the-debugging-unit.html), [OTel GenAI conventions](0372-opentelemetry-genai-semantic-conventions-operations-and-attributes.html), [red-teaming and safety evals](0365-red-teaming-and-safety-evals.html), [model catalogues compared](0428-model-catalogues-and-deployment-types-compared.html), [AWS AI service selection in code](0558-aws-ai-service-selection-in-code-bedrock-sagemaker-agentcore-quick-and-kiro-boundaries-composition.html).
- Cross-site companions: https://atharvagondkar.github.io/ai-pm-syllabus/ · https://atharvagondkar.github.io/system-design-syllabus/ · https://atharvagondkar.github.io/ai-interview-questions/
