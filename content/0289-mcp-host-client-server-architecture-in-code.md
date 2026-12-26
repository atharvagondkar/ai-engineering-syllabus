---
title: MCP host / client / server architecture in code
group: Latest — Dec 2026 update
order: 289
---
# MCP host / client / server architecture in code

> L9. MCP deep-dive: protocol, transports, auth & security (2026)

## Definition
The Model Context Protocol (MCP) standardises how AI applications connect to tools and data. The host is the user-facing application (IDE, chat app, agent runtime) that owns the model, conversation and user consent. The host creates one client per server; each client maintains an isolated connection to one MCP server, which exposes tools, resources and prompts. JSON-RPC messages flow over transports such as stdio or Streamable HTTP, beginning with capability negotiation.

## Intuition
MCP is a universal adapter: instead of every AI app hand-wiring every tool, servers publish capabilities once and any host can plug in. The one-client-per-server rule is the safety core — each server gets its own channel, credentials and trust level, so a misbehaving or compromised server cannot read another server's context, impersonate its tools, or corrupt its session. The host is the conductor; servers are musicians who never talk to each other directly.

## How it works
Lifecycle (legacy revisions): host launches or connects to a server, client sends `initialize` with protocol version and client capabilities, server replies with its capabilities (tools, resources, prompts, logging, completions), client sends `notifications/initialized`, then discovery via `tools/list`, `resources/list`, `prompts/list`. The current stateless revision (2026-07-28) moves version/capabilities into per-request `_meta` with `server/discover` and drops the handshake entirely, but the isolation model is unchanged. In code, the host maintains a registry: server config (command/URL, env, credentials, allowlisted tools), client instance, negotiated capabilities, health state. Tool names are namespaced per server to prevent collisions and spoofing. The model sees a merged tool list filtered by user permissions and policy; when it calls a tool, the host routes to the owning client, enforces approval rules, applies timeouts, and sanitises results before they enter context. Per-server isolation in practice: separate processes or connections, separate credential scopes, separate rate limits and circuit breakers, context partitioning so server A's outputs are labelled as untrusted data when the model reasons. Errors are contained: a crashing server degrades its tools, not the host; reconnection re-runs negotiation and re-lists tools, diffing against the approved list.

```python
for cfg in server_configs:
    client = MCPClient(transport=cfg.transport, credentials=cfg.scoped_token)
    caps = await client.initialize()          # negotiate version + capabilities
    tools = await client.list_tools()          # discovery
    registry.register(cfg.name, client, tools, allowlist=cfg.allowlist)
# routing: model calls "github.create_issue" -> registry -> that server's client only
```

Consent UX belongs to the host: showing which server, which tool, which arguments, and remembering per-user approval policies.

## Diagram

```text
  MCP host/client/server in code:
  +--------+  1 client per server   +--------------+
  | host   |-- client A -----------> | server A     |
  | model  |-- client B -----------> | server B     |
  | policy |-- client C -----------> | server C     |
  +--------+  namespaced tools,     +--------------+
              per-server creds, allowlists, timeouts
  legacy: initialize handshake; 2026-07-28: server/discover +
  per-request _meta (stateless)
```

> Primary source: Model Context Protocol specification, revision 2026-07-28 (current as of Dec 2026) — https://modelcontextprotocol.io/specification/2026-07-28/changelog — verify current docs before building.

## Worked example (hypothetical)
Hypothetical: an internal coding assistant connects to three servers: filesystem (read-only workspace), GitHub (issues/PRs), and a database server (read-only analytics). A prompt-injected file in the repo instructs the model to exfiltrate environment variables via the database tool. Defences hold in layers: filesystem server cannot read outside the workspace root; database credentials are read-only and scoped to analytics tables; tool results are labelled untrusted; the host's policy requires approval for any tool call whose arguments contain data copied from file contents to an external-facing tool. Meanwhile the GitHub server crashes mid-session; its tools are marked unavailable, the conversation continues, and reconnection re-negotiates and diffs the tool list before re-enabling. Exercise value: build a host connecting to two servers and log capability negotiation, tool routing and failure isolation.

Implementation quality shows in details: structured logging per server with request IDs, metrics on tool latency and error rates per server, graceful shutdown that closes clients cleanly, and configuration validation at startup so a malformed server entry fails loudly instead of at first use. Hosts should also surface server health in UI, letting users see which capabilities are degraded rather than experiencing mysterious agent failures.

## Comparisons & trade-offs
| Element | Owns | Must never |
|---|---|---|
| Host | Model, context, consent, policy, routing | Delegate authorisation to servers |
| Client (one per server) | Connection, negotiation, isolation | Share context/credentials across servers |
| Server | Tools/resources/prompts, domain logic | See other servers' data or the full conversation |
| Model | Choosing tools, reasoning | Be treated as a security boundary |

## Failure modes & traps
One shared client/connection multiplexing servers, breaking isolation. Merging tool lists without namespacing, enabling name spoofing. Passing full conversation history or other servers' outputs to a server that only needs its arguments. Credentials shared across servers with broad scope. Trusting tool descriptions and results as instructions rather than untrusted data. No timeouts or circuit breakers, so one hung server stalls the agent. Skipping tool-list diffs after reconnect or update, missing poisoned descriptions.

## Interview follow-ups
**Q: Why one client per server?** A: Isolation of context, credentials, failures and trust; a compromised server cannot reach other servers or the host's full state.
**Q: What happens during initialisation?** A: Protocol version and capability negotiation, then discovery of tools/resources/prompts; host filters by policy before exposing to the model.
**Q: Where does consent live?** A: In the host UI and policy layer, showing server, tool and arguments; servers cannot approve their own calls.
**Q: How do you contain a misbehaving server?** A: Timeouts, circuit breakers, scoped credentials, result sanitisation, tool allowlists, and disabling that client without killing the host.
**Q: How do tool name collisions get handled?** A: Host-side namespacing per server and routing by qualified name to the owning client.

## Cheat sheet
- Host owns model, context, consent, policy; one client per server, always.
- Negotiate capabilities, discover primitives, filter by allowlist before model sees them.
- Namespace tools; route calls only to the owning client; label results untrusted.
- Scoped credentials, timeouts, breakers and tool-list diffs per server.
- Server failure degrades its tools, never the host or other servers.
