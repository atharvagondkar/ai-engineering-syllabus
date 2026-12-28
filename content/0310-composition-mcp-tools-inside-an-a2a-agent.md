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

## Deep dive — derivations, edge cases and decision rules

### Latency and budget arithmetic across the two layers

Inside an A2A agent, MCP tool calls are usually the latency budget. If a task makes $m$ tool calls with latencies $t_1, \dots, t_m$, serial execution costs $\sum t_i$ while parallelising independent calls costs $\max t_i$ plus coordination; the catch is that independence is a semantic property the model must judge, and parallelising calls with hidden dependencies (the second query needs the first's ID) produces errors that cost a full retry round. Expected task latency is better modelled as model time plus tool time plus retry inflation: if each tool call fails transiently with probability $f$ and retries once, expected tool time multiplies by about $(1+f)$, and tail latency is set by the slowest of the parallel calls — with $m$ calls each having p95 latency $t_{95}$, the probability at least one exceeds $t_{95}$ is $1 - 0.95^m$, which for $m = 20$ is 64%. Fan-out therefore trades mean latency for tail latency, and per-tool timeouts with partial-result handling matter more as $m$ grows.

Budget subdivision follows the same shape. The A2A task carries an overall cap on time and cost; internally that cap must be partitioned so one misbehaving MCP server cannot consume it all:

$$B_{\text{task}} \;\ge\; B_{\text{model}} + \sum_{j} B_{\text{tool},j}, \qquad \text{stop when any } B_{\text{tool},j} \text{ is exhausted.}$$

Credential separation is the security analogue of budget subdivision. The peer's A2A token authenticates the peer for specific skills; MCP credentials belong to the agent and scope each tool (read-only database, quote-only payments). Forwarding the peer token to tools collapses both layers into one confused deputy, while minting narrow, audience-bound tokens per tool keeps a compromised tool server from replaying credentials elsewhere.

### A second quantified example (hypothetical)

Hypothetical: a claims-triage agent (A2A) internally calls four MCP servers: policy lookup (120 ms p50), document OCR (900 ms), fraud scoring (350 ms), and a payments quoter (200 ms). Run serially, tool time is 1,570 ms p50; the three lookups that do not depend on OCR can run in parallel with it, cutting tool time to about 900 ms, the OCR critical path. Across 30,000 tasks/day, that 670 ms saving is 5.6 worker-hours daily. Sensitivity check: if OCR p95 is 4 seconds, the parallel design's p95 is still OCR-bound near 4 seconds, and adding a fifth parallel tool with p95 2 seconds barely moves the tail — but if OCR is replaced by a cached extraction for repeat documents, hit rate 60%, the critical path shifts to fraud scoring and the next optimisation target changes entirely.

### Composition-specific failure modes

Error translation is where composition leaks: an MCP tool error ("connection refused", a stack trace, a vendor-specific code) must become an A2A task outcome — retryable failure, input-required, or a partial artifact — without exposing internal topology to the peer. Retry storms cross layers when the peer retries the task while the agent retries tools, multiplying load by the product of both retry counts; idempotency keys at the A2A layer and bounded tool retries keep the product sane. Tool-result injection is the inward version of artifact injection: MCP servers return text the model reads, so a compromised or merely verbose tool can steer the agent, and tool outputs need the same data-not-instructions treatment as peer artifacts. Finally, approval gates inside the agent (a refunds tool that pauses for a human) must surface as A2A input-required with a question the peer can route, not as a silent internal wait that looks like a hung task.

### Decision rules

- If tool calls are semantically independent and $m \ge 3$, then parallelise them, but set per-tool timeouts from the tail arithmetic, not the median.
- If one tool dominates the critical path, then optimise or cache that tool before touching model choice; Amdahl's law applies to agents too.
- If a credential crosses from the A2A layer into an MCP call, then stop and mint a narrow, audience-bound replacement instead.
- If a tool needs human approval, then translate the pause into input-required with a routable question and a TTL.

### Sources

- [A2A Protocol specification](https://a2a-protocol.org/dev/specification/)
- [Model Context Protocol — Architecture](https://modelcontextprotocol.io/specification/draft/architecture)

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
