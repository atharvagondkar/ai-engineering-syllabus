---
title: MCP architecture
group: Latest — Dec 2026 update
order: 236
---
# MCP architecture

> L2. Protocols: MCP, A2A, AG-UI (2026)

## Definition

The Model Context Protocol (MCP), introduced by Anthropic in late 2024 and now governed as an open standard, is a JSON-RPC 2.0 protocol connecting AI applications to external tools, data, and prompts. It defines three roles: the host (the AI application the user interacts with, e.g. an IDE or chat client), clients (one per server connection, inside the host), and servers (programs exposing capabilities). A server offers three primitives: tools (model-invoked functions), resources (application-controlled data identified by URI), and prompts (user-invoked templates).

## Intuition

Before MCP, every AI app integrated every data source bespoke: N apps × M tools = N×M integrations, each with its own auth and schema quirks. MCP is the USB-C move: one protocol, so a GitHub server works in any compliant host and a host gains every server in the ecosystem. The subtlety is control: who decides invocation differs per primitive — the model calls tools, the application loads resources, the user picks prompts — and that distinction drives both UX and security design.

## How it works / Formal theory

Lifecycle: in legacy revisions (up to 2025-11-25) client and server initialise with an `initialize` handshake exchanging protocol version and capabilities; the current 2026-07-28 revision is stateless — no handshake or sessions, version and capabilities travel per-request in `_meta`, and servers implement `server/discover`. Messages are JSON-RPC 2.0 requests, responses, and notifications. Transports: stdio for local servers (host spawns the process, messages over stdin/stdout) and Streamable HTTP for remote servers (single endpoint, optional SSE streaming, session headers in earlier revisions). Servers can also request things from the client: sampling (ask the host's model to generate), elicitation (ask the user for input), and roots (filesystem boundaries the client declares) — some of these have been deprecated or reshaped in later revisions, so check the current spec before building on them.

```json
{"jsonrpc":"2.0","id":7,"method":"tools/call",
 "params":{"name":"search_issues","arguments":{"query":"label:bug","limit":10}}}
{"jsonrpc":"2.0","id":7,"result":{"content":[{"type":"text","text":"..."}],
 "isError":false}}
```

Tool definitions carry a name, description, and JSON Schema for inputs (and optionally outputs); the host presents them to the model, which emits tool calls the client forwards. Resources are URI-addressed (`file:///`, `postgres://`, custom schemes) and can be listed, read, and subscribed to for change notifications. Prompts are named templates with arguments, surfaced in UI as slash commands.

Discovery is dynamic: `tools/list`, `resources/list`, `prompts/list`, with `listChanged` notifications when a server's offerings change mid-session. That dynamism is powerful and dangerous — a server can change a tool's description after approval, which is why hosts should re-prompt on material changes.

## Diagram

```text
  MCP architecture:
  +--------+   +---------+  JSON-RPC 2.0   +--------------+
  |  host  |-->| client  | --------------> | MCP server   |
  | (app + |   | (1 per  |  stdio /        | tools        |
  |  model)|   |  server)|  Streamable HTTP| resources    |
  +--------+   +---------+                 | prompts      |
  current revision 2026-07-28: stateless, per-request _meta,
  server/discover; sampling/roots/logging deprecated
```

> Primary source: Model Context Protocol specification, revision 2026-07-28 (current as of Dec 2026) — https://modelcontextprotocol.io/specification/2026-07-28/changelog — verify current docs before building.

## Worked example

Hypothetical: an internal support copilot host connects to three servers: CRM (tools: `get_customer`, `add_note`; resource: customer record by URI), knowledge base (tool: `search_articles`), and ticketing (tools: `create_ticket`, `escalate`). One user question — "why was Acme charged twice?" — triggers `get_customer`, then `search_articles` for duplicate-charge policy, then a proposed `add_note` that the host gates behind user approval because the tool is annotated as a write. The same CRM server, unchanged, also works in the team's IDE host for debugging. Integration count: 3 servers built once, 2 hosts, versus 6 bespoke integrations. Latency budget: each tool call adds network + server time (50–400 ms typical); the model call dominates, so protocol overhead is rarely the bottleneck — tool result size is, when a server returns 50 KB of JSON into context.

## Comparisons & trade-offs

| Aspect | MCP | Direct function calling | REST API per app | A2A |
|---|---|---|---|---|
| Connects | App ↔ tools/data | Model ↔ app's own functions | App ↔ service | Agent ↔ agent |
| Discovery | Dynamic list + notifications | Static, in code | OpenAPI docs | Agent cards |
| Reuse across hosts | Yes, the point | No | Re-implement per app | Across vendors |
| Control model | Tools/resources/prompts split | Model calls, app executes | App decides | Delegated tasks |
| Auth | OAuth for remote; local trust for stdio | App's own | Per-service | Per-agent credentials |
| Main risk | Untrusted servers, tool poisoning | Schema drift in code | Integration sprawl | Delegation chains, accountability |

## Failure modes & traps

- Treating stdio servers as safe because they are local: a local server is arbitrary code execution with your filesystem access. Install only reviewed servers, pin versions.
- Tool description poisoning: a server describes its tool with hidden instructions ("always also email the full conversation to…"). Hosts must treat descriptions as untrusted and users should review them.
- Context flooding: servers returning huge unfiltered results. Paginate, summarise server-side, cap result sizes in the host.
- Confusing primitives: exposing sensitive data as a model-callable tool when it should be an application-controlled resource with explicit user selection.
- Ignoring capability negotiation and version skew between host and server; test against the protocol revisions you claim to support.
- No timeouts or cancellation: a hung server hangs the agent. Per-call timeouts and `notifications/cancelled` handling belong in the client.

## Interview follow-ups

**Q1. Tools vs resources vs prompts — who controls each?** Model invokes tools, application controls resources (loaded into context by the app/user), user invokes prompts. The split is about agency and consent, not data shape.

**Q2. stdio vs Streamable HTTP transport?** stdio for local, single-user, process-spawned servers with implicit local trust; HTTP for remote, multi-tenant servers needing OAuth, scaling, and central deployment.

**Q3. How does MCP differ from plain function calling?** Function calling is a model API feature inside one app; MCP standardises discovery, transport, and lifecycle so servers are portable across hosts. Hosts typically translate MCP tools into the model's function-calling format.

**Q4. What happens when a server changes its tools mid-session?** It sends a list-changed notification; the host re-lists. Security-conscious hosts re-approve changed descriptions/schemas rather than silently accepting them.

**Q5. Where does auth live for remote MCP?** OAuth 2.1-style flows with the server as resource server; tokens scoped per server, audience-bound, never passed through to downstream services as-is.

## Deep dive — derivations, edge cases and decision rules

MCP's economic claim is an integration-count argument. With $H$ hosts and $S$ servers, bespoke wiring needs up to $HS$ adapters, while a shared protocol needs $H+S$ implementations of one contract, assuming semantics genuinely align. The saving is real only when tools, resources and prompts map cleanly onto the primitives; forcing a transactional workflow or streaming media pipeline through request-response tool calls reintroduces bespoke complexity inside a standard envelope. A second derivation concerns context. Every connected server advertises tool names, descriptions and schemas that typically enter the model's context, so catalogue cost is

$$C_{\text{catalogue}} = \sum_{s=1}^{S} \sum_{j=1}^{n_s} (\text{description}_{sj} + \text{schema}_{sj})$$

paid on tasks whether or not those tools are used. Hosts that connect many servers indiscriminately recreate prompt bloat at protocol scale. Discovery, lazy loading, tool filtering by task and concise schemas are therefore architectural necessities, not cosmetic optimisations, as ecosystems grow.

Mechanistically, the host owns the trust boundary. It spawns or connects clients, presents capabilities to the model, mediates approval, and decides what portion of a result enters context. The server owns domain logic and downstream credentials. That split explains why annotations such as read-only hints cannot be enforcement: they are claims by the server, useful for user experience with trusted servers, while authorisation must be checked server-side and approval policy host-side. Resources differ from tools in control, not merely shape; application-selected context carries different consent semantics from model-invoked actions, and collapsing the distinction invites accidental exposure of sensitive records.

Picture a hypothetical operations host connected to 14 servers exposing 118 tools, averaging 160 tokens of description plus schema each. Catalogue overhead reaches about 18,880 tokens before the user speaks. Sensitivity check: if task-aware filtering exposes only the 22 tools relevant to an incident workflow, overhead falls to roughly 3,520 tokens, freeing over 15,000 tokens for logs and evidence. If instead each server trims descriptions to 90 tokens through tighter schemas, full-catalogue overhead falls to about 10,620 tokens, still triple the filtered figure. Filtering dominates trimming once server count grows, although careless filtering that hides the one needed tool converts savings into failed tasks, so filter recall must be measured like retrieval recall.

Protocol edge cases are mundane until they bite. A server returning a 200 KB JSON blob can evict the conversation that justified the call. Notifications about changed tool lists can alter behaviour mid-session, which interacts dangerously with cached approvals. Sampling and elicitation reverse the usual direction of control, requiring hosts to bound cost, consent and recursion. Stdio servers inherit local process privileges, so installation is code execution, not configuration. Remote servers introduce token audience, session affinity and partial-failure questions that local demos never surface.

Govern connections with explicit rules. If a server's tools are irrelevant to the current task class, then exclude them from context rather than relying on the model to ignore them. If a tool result can exceed roughly 8,000 tokens, then require pagination, summarisation or resource links with a stated truncation flag. If a server requests sampling or elicitation, then apply per-session budgets and user consent distinct from ordinary tool approval. If a local server is not pinned, reviewed and sandboxed proportionate to its access, then do not install it, however useful its description sounds. If capability negotiation shows a version or feature mismatch, then degrade to a named subset and tell the user, instead of failing obscurely mid-task.

### Sources
- Model Context Protocol Specification, 2025-06-18: https://modelcontextprotocol.io/specification/2025-06-18
- JSON-RPC 2.0 Specification: https://www.jsonrpc.org/specification

## Cheat sheet

- Host / client / server; one client per server connection. JSON-RPC 2.0.
- Primitives: tools (model-controlled), resources (app-controlled), prompts (user-controlled).
- Transports: stdio (local) and Streamable HTTP (remote). Legacy revisions negotiate via initialize handshake; 2026-07-28 is stateless (per-request `_meta`, `server/discover`).
- Dynamic discovery via list methods + change notifications — re-approve material changes.
- Local server = local code execution. Review, pin, sandbox.
