---
title: Composition: MCP tools inside an A2A agent
group: Latest — Dec 2026 update
order: 310
---
# Composition: MCP tools inside an A2A agent

## Definition

The standard composition is two axes: A2A horizontally between agents that delegate outcomes to each other, and MCP (Model Context Protocol) vertically between an agent and its own tools, data sources and prompts. An A2A agent receives a task from a peer, then internally uses MCP servers — a database tool, a search tool, a payments tool — to do the work, returning only the artifact. The peer never sees the tools; the tools never see the peer.

## Intuition

A law firm (the A2A agent) takes your case as a whole. Inside, its lawyers use a library, a filing system and a court portal (MCP tools). You do not get library credentials, and the library does not take instructions from you. This separation is what lets the firm swap its filing system without renegotiating your engagement, and lets you hire the firm without auditing every internal tool — while still holding the firm responsible for the outcome.

## How it works / Formal theory

Credential scoping differs per layer and must not bleed across. A2A layer: the caller's token authenticates the peer and scopes which skills it may invoke. MCP layer: the agent holds its own credentials for its tools, ideally per-tool least privilege — read-only database access, a payments tool that can quote but not execute without approval. The caller's token is never forwarded to MCP servers; if a tool needs user context, the agent mints or exchanges a narrowly-scoped token for that purpose.

Tracing must cross both layers or debugging is guesswork: propagate a correlation ID from the inbound A2A task through every MCP tool call, so one trace shows peer request → agent steps → tool calls → artifact. Budgeting likewise: the A2A task budget (time, cost) subdivides into tool-call limits, so a misbehaving MCP server cannot consume the whole task.

```text
peer --A2A(task, scoped token)--> agent --MCP(tool calls, own creds)--> tools
peer <--A2A(artifact)------------- agent <--MCP(results)---------------- tools
trace_id: constant across both layers; credentials: never cross layers
budget(task) = model_cost + sum(tool_costs) <= cap, else stop + partial result
```

Error translation matters: an MCP tool failure (timeout, schema error) is an internal detail; the A2A peer should receive a task state and a meaningful failure reason, not your database's raw error string, which leaks internals and helps attackers map your stack.

## Diagram

```text
+--------------------------------------------------------------------+
| Composition: MCP tools inside an A2A agent                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. A2A = agentagent outcomes; MCP = agenttools operations          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Credentials never cross layers                                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. One trace ID end-to-end; budgets subdivide from task to tool    |
| calls                                                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Translate errors at the boundary                                |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a support agent (A2A) delegates "resolve this billing dispute" to a finance agent. Internally the finance agent uses two MCP servers: `billing-db` (read invoices, read payment history) and `refunds` (propose refund; execution requires approval). The trace shows: task received, 3 billing queries (180 ms total), refund proposal of ₹1,499 created, approval gate hit, task paused in input-required for a human. The support agent sees only the pause and later the completed artifact. When the billing MCP server is swapped for a new version, only the finance agent changes; the support agent's integration is untouched. Hypothetical cost accounting: model ₹2.10 + tool calls ₹0.30 per task, attributed by trace ID.

## Comparisons & trade-offs

| Concern | A2A layer (horizontal) | MCP layer (vertical) |
| --- | --- | --- |
| Counterparty | Peer agent, possibly another org | Tool/data server you operate or trust |
| Unit of work | Task with lifecycle states | Tool call, resource read, prompt |
| Credentials | Caller token, per-skill scopes | Agent's own per-tool credentials |
| Visibility | Artifact + status only | Full inputs/outputs in your trace |
| Failure surface | Pauses, expiry, rejection | Timeouts, schema errors, partial data |
| Change impact | Contract/version negotiation | Swap servers freely behind agent |

## Failure modes & traps

- **Token forwarding:** passing the peer's token into MCP tools, granting tools (and their logs) the peer's authority.
- **Tool exposure through skills:** mirroring every MCP tool as an A2A skill, dissolving the opacity that made delegation safe.
- **Trace break at the boundary:** separate IDs per layer, so a bad artifact cannot be traced to the tool call that caused it.
- **Unbounded tool loops:** agent retries a failing MCP server until the A2A deadline dies with nothing returned.
- **Leaking internals in errors:** raw SQL or stack traces in task failure messages.
- **Shared MCP credentials across tenants:** one database credential for all callers, so tenant isolation depends on the model behaving.

## Interview follow-ups

**Q1. Why not expose tools directly to the peer via MCP and skip A2A?** Because then the peer drives your internals step by step: no outcome contract, no opacity, your tool permissions become their attack surface. A2A delegates judgement; MCP executes operations.

**Q2. How do credentials flow?** They do not flow; each layer authenticates separately. Caller token scopes skills; agent's own credentials scope tools; exchange narrowly when user context must reach a tool.

**Q3. How do you debug a bad artifact?** One trace ID across A2A task and MCP calls, showing inputs, tool results and model steps, with secrets redacted.

**Q4. What if an MCP server is compromised?** Its results are untrusted data to the agent: schema-validate, sanity-check, and keep tool permissions least-privilege so compromise cannot reach beyond that tool's scope.

**Q5. Can one MCP server serve several A2A agents?** Yes, with per-agent credentials and tenant isolation enforced in the server, not by trusting agents to filter.

## Cheat sheet

- A2A = agent↔agent outcomes; MCP = agent↔tools operations.
- Credentials never cross layers; exchange narrow tokens when needed.
- One trace ID end-to-end; budgets subdivide from task to tool calls.
- Translate errors at the boundary; do not leak internals.
- Peers see artifacts, never your tool list.

## Primary sources & fact-check

Fact-check (2026-12-26): MCP revision 2026-07-28 is stateless (no `initialize` handshake or protocol sessions; version/capabilities travel per request) and deprecates sampling, roots and protocol logging. Designs here must state which MCP revision they target; elicitation remains the client feature for asking the user.

- [A2A Protocol specification (v1.0.0; `spec/a2a.proto` is the normative data model)](https://a2a-protocol.org/dev/specification/)
- [A2A Protocol — Agent Discovery / Agent Card](https://a2a-protocol.org/latest/topics/agent-discovery/)
- [Model Context Protocol — Architecture overview (host/client/server; tools, resources, prompts; elicitation)](https://modelcontextprotocol.io/docs/draft/learn/architecture)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
