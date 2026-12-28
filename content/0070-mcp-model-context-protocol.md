---
title: MCP (Model Context Protocol)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 70
---
# MCP (Model Context Protocol)

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition
The Model Context Protocol (MCP) is an open protocol, introduced by Anthropic in November 2024 (Anthropic, "Introducing the Model Context Protocol", https://www.anthropic.com/news/model-context-protocol), standardising how LLM applications connect to external tools, data sources, and prompts. MCP servers expose tools, resources, and prompt templates through a common interface; MCP clients in host applications discover and invoke them, replacing bespoke integrations per application–tool pair.

## Intuition
Before USB, every device needed its own cable. MCP aims to be the USB port for AI context: build a server for your database or ticketing system once, and any MCP-compatible assistant can use it. The value is ecosystem leverage — shared servers, shared clients — rather than any single integration being impossible before.

## How it works / Formal theory
Architecture: host application contains MCP clients, each maintaining a session with an MCP server over transports such as stdio (local processes) or streamable HTTP (remote). Servers expose three primitives: tools (model-invoked actions with schemas), resources (application-controlled data identified by URIs), and prompts (user-invoked templates). Capability negotiation at connection time declares what each side supports; the protocol uses JSON-RPC messages, with client features such as sampling/elicitation in some revisions letting servers request model completions or user input through the client — feature support is revision-dependent, so verify the current specification (Model Context Protocol specification, https://modelcontextprotocol.io/specification/2025-11-25) rather than assuming a version.

```
host (IDE/assistant) -> MCP client -> [stdio | HTTP] -> MCP server -> system/API
primitives: tools (model-controlled), resources (app-controlled), prompts (user-controlled)
security: server trust, tool description integrity, auth for remote servers, user consent
```

The security model deserves emphasis: connecting a server grants its tools influence over model behaviour, and tool descriptions themselves are model-visible text, so malicious or compromised servers can attempt prompt injection through descriptions and returned content. Hosts should surface tool lists, require consent for sensitive actions, and sandbox local servers.

## Diagram

```text
+-------------------------------------+
| Host app                            |
+-------------------------------------+
                   |
                   v
+-------------------------------------+
| MCP client                          |
+-------------------------------------+
                   |
                   v
+-------------------------------------+
| stdio / streamable HTTP             |
+-------------------------------------+
                   |
                   v
+-------------------------------------+
| MCP server: tools/resources/prompts |
+-------------------------------------+
                   |
                   v
+-------------------------------------+
| System / API                        |
+-------------------------------------+
```

## Worked example
Hypothetical: an engineering org builds MCP servers for its issue tracker, documentation, and internal metrics. Developers use them from their IDE assistant; support uses the same servers from a chat client; a new agent framework adopts them without new integration code. Previously each surface needed bespoke tool definitions drifting out of sync. The win is consistency and reuse; the cost is governing server quality, versioning, and permissions centrally, because a buggy or over-privileged server now affects every client at once.

## Comparisons & trade-offs
| Approach | Strength | Weakness |
|---|---|---|
| MCP servers | Reuse across hosts, ecosystem | Protocol maturity, security surface |
| Bespoke function calling | Full control, minimal layers | Rebuilt per application |
| REST APIs + adapters | Existing infrastructure | Adapter per host/model |
| Plugins/app stores | Distribution, discovery | Platform dependence |
| Direct SDK integration | Deep optimisation | Lock-in, maintenance |

## Failure modes & traps
- Installing untrusted community servers with broad local permissions.
- Tool-description injection from malicious or compromised servers.
- Over-privileged server credentials shared across all users.
- No versioning discipline; server changes break every client simultaneously.
- Treating resources as safe because they are "just data" — they enter context.
- Remote servers without proper authentication and transport security.

## Practical playbook
Adopt MCP where reuse across hosts is real; for a single application with stable tools, direct function calling may be simpler. Govern servers like production services: owner, versioning, changelog, authentication, least-privilege credentials, and audit logging of tool invocations. Vet third-party servers as supply-chain dependencies — source review, pinned versions, sandboxed execution, restricted filesystem and network access. Design tool descriptions carefully and test selection behaviour in each host, since hosts differ in how they present tools and handle consent. Apply the same write-action controls as any tool system: confirmation, idempotency, thresholds. Monitor server health and latency, because a slow server degrades every connected assistant.

Plan identity propagation for remote servers so actions execute as the end user, not a shared service account, and ensure logs can attribute actions across host, server, and user. These governance pieces determine whether MCP adoption scales safely or creates an unowned integration sprawl with a standardised protocol.

Ecosystem dynamics matter for adoption decisions: host support, server availability for your stack, and protocol revision pace determine whether MCP reduces or adds integration burden. Pin protocol and server versions, test upgrades in staging across every host you support, and maintain fallback direct integrations for critical tools until the ecosystem stabilises. Contributing internal servers to a shared catalogue, with documentation and ownership, multiplies the reuse benefit that justified adoption in the first place.

For internal platforms, a curated server catalogue with security review status, owners, and usage telemetry prevents shadow adoption of unvetted servers across teams.

## Interview follow-ups
**Q1: What problem does MCP solve?** M×N integration explosion between AI applications and tools/data, via a standard client–server protocol.
**Q2: Tools versus resources versus prompts?** Model-controlled actions, application-controlled data, user-controlled templates.
**Q3: MCP security risks?** Untrusted servers, description/content injection, over-privileged credentials, consent gaps.
**Q4: MCP or direct function calling?** MCP for cross-host reuse and ecosystem; direct for single-app simplicity and control.
**Q5: Transports?** Stdio for local servers, streamable HTTP for remote, with auth on the latter.

## Deep dive — derivations, edge cases and decision rules

MCP's value proposition is a counting argument. With $H$ host applications and $S$ external systems, bespoke integration needs up to $H \times S$ adapters, each with its own tool definitions, auth handling, and error conventions; a shared protocol needs $H + S$ implementations — one client per host, one server per system. Six hosts and ten systems means sixty bespoke integrations versus sixteen protocol implementations, and the gap widens quadratically as either side grows. The catch is that the $H+S$ figure assumes the protocol actually absorbs the differences: hosts vary in how they render consent, truncate tool lists, and handle sampling or elicitation, so in practice each server still needs testing against each host it claims to support, and the realised saving is the maintenance of one definition of tools, schemas, and auth instead of $H$ drifting copies.

The protocol mechanics impose their own costs. Sessions begin with capability negotiation over JSON-RPC: client and server declare protocol version and supported features, and either side must behave correctly when the peer lacks a feature — a server that assumes elicitation exists will fail against hosts that never implemented it. Tool discovery is not free: every connected server's tool names, descriptions, and schemas enter the model's context on every request, so context cost scales as

$$\sum_{\text{servers}} \sum_{\text{tools}} (\text{description} + \text{schema tokens}),$$

paid before the user says anything. Selection accuracy degrades as the catalogue grows and descriptions overlap, so connecting eight servers "because they might help" taxes every request in tokens and in wrong-tool probability. Transports split the trust model: stdio servers are local processes inheriting the user's filesystem and environment unless sandboxed, while streamable HTTP servers are remote services needing proper authentication, token audience validation, and transport security — the same server logic has very different blast radius depending on transport.

**Second worked example (hypothetical).** An engineering assistant connects 8 MCP servers averaging 15 tools each, with descriptions plus schemas averaging 180 tokens per tool. Tool definitions alone consume $8 \times 15 \times 180 = 21{,}600$ context tokens per request; at $\$3$ per million input tokens that is about $\$0.065$ per request before any conversation, or $\$650$ a day at 10,000 requests — for tools of which a typical task uses two or three. Sensitivity: curating to the 3 servers relevant per workspace cuts this to about $8{,}100$ tokens and $\$0.024$ per request, and lazy loading tool definitions on demand (where the host supports it) cuts further. Integration sensitivity runs the other way: the same 8 systems across 4 hosts is 32 bespoke adapters versus 12 protocol implementations, so if each adapter costs even two engineer-days a year in drift fixes, MCP saves roughly 40 engineer-days annually — the adoption case is real, but it is an engineering-maintenance case, not a per-request cost case, and the token tax must be budgeted as the price.

Edge cases centre on trust after connection. A server approved today can change its tool descriptions tomorrow — the "rug pull" — so hosts and platform teams should pin server versions and, for sensitive deployments, hash tool descriptions and alert on change. Descriptions and resource contents are model-visible text, making every server a prompt-injection channel into every connected host; a compromised documentation server can steer agents that also hold deployment tools. Sampling and elicitation invert the usual direction, letting servers request model completions or user input through the client, which needs its own consent and rate limits lest a server spend the user's model budget. Roots and filesystem exposure must be scoped to the workspace, not the home directory. Remote servers must receive tokens audience-bound to that server, never a general credential replayable elsewhere. Resource URIs need the same traversal discipline as file paths.

Decision rules: adopt MCP where at least two hosts genuinely reuse the same systems, or where ecosystem servers replace work you would otherwise build; keep direct function calling for single-host, stable, performance-sensitive tools. Govern servers as supply chain: catalogue with owner, version pinning, security review status, and description-change alerting. Budget tool-definition tokens per host configuration and curate server sets per workspace rather than connecting everything everywhere. Apply identical write controls as for any tool — confirmation, idempotency, least-privilege per-user credentials, audit logs attributing host, server, and user — because standardising the protocol standardises the attack surface too.

### Sources

- Model Context Protocol specification — https://modelcontextprotocol.io/specification/2025-11-25
- Anthropic, "Introducing the Model Context Protocol" — https://www.anthropic.com/news/model-context-protocol

## Cheat sheet
- Open protocol: hosts/clients connect to servers exposing tools/resources/prompts.
- JSON-RPC; stdio local, HTTP remote; capability negotiation.
- Reuse is the value; governance is the cost.
- Vet servers as supply chain; least privilege; consent for writes.
- Tool descriptions are injection surface — treat accordingly.
