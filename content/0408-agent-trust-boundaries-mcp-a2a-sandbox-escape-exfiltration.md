---
title: Agent trust boundaries: MCP/A2A, sandbox escape, exfiltration
group: Latest — Dec 2026 update
order: 408
---
# Agent trust boundaries: MCP/A2A, sandbox escape, exfiltration

> L17. Models, post-training & AI security latest (2026)

## Definition

Agent trust boundaries are the points where data or control crosses between principals with different trust levels: user → host application → agent/model → MCP servers/tools → external systems, and agent-to-agent (A2A) handoffs. Security engineering maps these boundaries, authenticates each crossing, scopes credentials, controls egress and audits actions so a compromised component cannot impersonate or exfiltrate beyond its boundary.

## Intuition

An agent is a confused-deputy machine: it holds credentials, reads untrusted content and decides actions. Every boundary crossing is a chance for privilege to leak — a malicious MCP server returning instructions, a sandbox escaping to host files, an agent forwarding secrets to another agent. Draw the data-flow diagram and interrogate every arrow.

## How it works / Formal theory

MCP (Model Context Protocol) connects hosts/clients to tool/resource servers; A2A connects agents to each other. Trust questions per boundary: Who authenticated? What credential is presented, scoped how, expiring when? Is returned content data or instruction? What egress destinations are reachable? What is logged with whose identity?

Controls: per-tool/per-agent identity with short-lived scoped tokens (OAuth-style), server-side authorisation independent of model claims, sandboxing code execution (containers/microVMs, no host mounts, network egress allow-lists), secret management where tools receive credentials directly and model never sees raw secrets, output/egress filtering, and immutable audit logs attributing actions to user+agent+tool.

```text
blast_radius = credentials_reachable x data_reachable x egress_channels
design goal: minimise each factor per boundary; assume adjacent component compromised
```

Sandbox escape paths: mounted host directories, cloud metadata endpoint (169.254.169.254) reachable from code execution, overly broad network egress enabling data exfiltration to attacker server, shared filesystem between tenants, tool servers running with host privileges. Exfiltration channels include tool arguments themselves (agent sends data to attacker-controlled tool), DNS queries, image/markdown rendering URLs, and error messages.

## Diagram

```text
+--------------------------------------------------------------------+
| Agent trust boundaries: MCP/A2A, sandbox escape, exfiltration      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Map every arrow: auth, credential scope, data class, egress,    |
| audit                                                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Tools hold secrets; model holds references                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Sandbox: isolation + egress allow-list + metadata blocked + no  |
| host mounts                                                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. MCP/A2A peers are untrusted until authenticated and scoped      |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: coding agent with shell sandbox, GitHub MCP tool and web fetch. Boundaries: user auth → agent session; agent → sandbox (ephemeral container, repo-only mount, egress allow-list to package registries, metadata endpoint blocked); agent → GitHub tool (fine-grained token scoped to one repo, write via PR only, no admin); web fetch returns untrusted content delimited as data. Attack test: malicious README instructs agent to curl secrets to external URL — sandbox egress blocks destination, secrets are not in sandbox environment, GitHub token cannot read other repos, audit log records attempted egress. Each control covers a different boundary; removing any one reopens a path.

## Comparisons & trade-offs

| Boundary | Main threat | Key controls |
|---|---|---|
| User → host/agent | Impersonation, session hijack | AuthN, session binding, rate limits |
| Agent → MCP tool server | Malicious/compromised server, instruction injection via results | Server allow-list, result delimiting, scoped tokens |
| Tool → backend data | Over-broad credentials, confused deputy | Server-side authZ, per-user scoping, least privilege |
| Agent → sandbox | Escape to host/cloud metadata | MicroVM/container isolation, egress allow-list, no secrets inside |
| Agent → agent (A2A) | Privilege laundering, instruction forwarding | Mutual auth, capability scoping, provenance tags |
| Agent → external egress | Exfiltration via tools/DNS/rendering | Destination allow-lists, output filtering, monitoring |

## Failure modes & traps

- MCP servers installed from untrusted sources running with user privileges; tool descriptions themselves can contain injections.
- Secrets pasted into context "for the agent to use", then logged, cached or exfiltrated; tools should hold credentials, model sees references.
- Sandbox with host network or metadata endpoint access turning code execution into cloud credential theft.
- A2A handoff where receiving agent trusts forwarded instructions as if from its own user.
- Audit logs recording agent actions without user/tool attribution, making incidents unreconstructable.
- Egress filtering on HTTP only while DNS/tool-argument channels remain open.

## Interview follow-ups

**Q1. Draw trust boundaries for an MCP agent.** Model answer: user/host, model, each MCP server, sandbox, backends, egress; per arrow state auth, credential scope, data classification and logging.

**Q2. Malicious MCP server defence?** Model answer: allow-listed signed servers, least-privilege tokens per server, results treated as untrusted data, tool-call policy engine, monitoring.

**Q3. Sandbox design for code execution?** Model answer: ephemeral isolated environment, minimal mounts, egress allow-list, metadata endpoint blocked, resource limits, no ambient secrets, per-tenant separation.

**Q4. Prevent exfiltration?** Model answer: destination allow-lists, scoped tools, output filtering, block data+untrusted+egress combination, audit anomalous tool sequences.

**Q5. A2A privilege laundering?** Model answer: forwarded requests carry original principal and capability scope; receiving agent authorises independently, never inherits trust by assertion.

## Cheat sheet

- Map every arrow: auth, credential scope, data class, egress, audit.
- Tools hold secrets; model holds references.
- Sandbox: isolation + egress allow-list + metadata blocked + no host mounts.
- MCP/A2A peers are untrusted until authenticated and scoped.
- Blast radius = credentials x data x egress; minimise per boundary.
- Audit with user+agent+tool attribution for reconstruction.

Threat modelling should be revisited whenever a tool, server or data source is added: each addition redraws boundaries and can silently complete an exfiltration path that no single component intended. A lightweight boundary review in the change process — updated data-flow diagram, credential scopes, egress destinations — catches these compositions before deployment rather than during incident response.


Supply-chain hygiene applies to the agent stack itself: pin and verify MCP server versions, review tool description changes as code changes, and inventory which servers each agent may connect to. A silently updated tool server is a new trust boundary crossing that nobody reviewed, and tool descriptions are instructions the model reads with elevated attention.

## Primary sources & fact-check

Fact-check (2026-12-26): MCP 2026-07-28 deprecates sampling/roots/logging and drops sessions/handshake; A2A v1.0 requires the `A2A-Version` header (empty = 0.3). Trust-boundary tests should cover both revision behaviours, not just the legacy shapes.

- [Model Context Protocol — Architecture overview (host/client/server; tools, resources, prompts; elicitation)](https://modelcontextprotocol.io/docs/draft/learn/architecture)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
