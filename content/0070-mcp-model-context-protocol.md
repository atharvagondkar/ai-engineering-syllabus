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

## Cheat sheet
- Open protocol: hosts/clients connect to servers exposing tools/resources/prompts.
- JSON-RPC; stdio local, HTTP remote; capability negotiation.
- Reuse is the value; governance is the cost.
- Vet servers as supply chain; least privilege; consent for writes.
- Tool descriptions are injection surface — treat accordingly.
