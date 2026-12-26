---
title: MCP transports: stdio vs Streamable HTTP
group: Latest — Dec 2026 update
order: 293
---
# MCP transports: stdio vs Streamable HTTP

> L9. MCP deep-dive: protocol, transports, auth & security (2026)

## Definition
MCP messages are JSON-RPC; transports carry them. Stdio transport runs the server as a local subprocess, exchanging newline-delimited JSON-RPC over stdin/stdout — the classic local-tool setup. Streamable HTTP serves remote, multi-client servers over a single HTTP endpoint: clients POST requests, and servers may respond with JSON or open a Server-Sent Events stream for incremental messages and notifications. Transport choice drives deployment, authentication, scaling and failure behaviour.

## Intuition
Stdio is a private phone line to a helper sitting in the same room: no network, no auth ceremony, but one caller and the helper lives and dies with your process. Streamable HTTP is a call centre: many callers, load balancers, authentication at the door, sessions that must survive reconnects. Same conversation protocol, utterly different operational worlds — most transport bugs come from assuming one world's properties in the other.

## How it works
Stdio: host spawns the server command with environment and working directory, writes requests to stdin, reads responses/notifications from stdout; stderr is for logs and must never carry protocol traffic. Framing is newline-delimited JSON; large payloads and binary data need care (base64 inflates size). Lifecycle is process lifecycle: host kills or closes stdin to shut down; crashes surface as EOF. Security relies on local trust — the server runs with the user's privileges, so command configuration is effectively code execution and must be reviewed like it. Streamable HTTP: client POSTs JSON-RPC to one endpoint with headers (protocol version, session ID where stateful, auth bearer token); server replies with a JSON response or an SSE stream for progress, elicitation and notifications; clients may open a GET SSE stream for server-initiated messages. Design decisions: stateful sessions (server keeps per-client state, sticky routing or shared session store) versus stateless requests (each request self-contained, load-balancer friendly — the direction newer revisions push with per-request `_meta`). Resumability: SSE event IDs let clients reconnect and replay missed events where supported; otherwise clients must re-list and reconcile. Timeouts, heartbeats to keep streams alive through proxies, and backpressure on slow consumers are production concerns. Authentication is OAuth bearer tokens for remote servers; stdio inherits OS user trust.

```
stdio:  host process ==stdin/stdout==> server subprocess (1 client, local trust)
HTTP:   clients --POST JSON-RPC--> endpoint --JSON or SSE stream--> clients
        + auth, sessions/stateless, resumability, load balancing
```

Benchmark both with the same server: latency, throughput, reconnect behaviour, and failure modes differ more than feature lists suggest.

## Diagram

```text
  MCP transports:
  stdio:           host spawns server process; JSON-RPC over
                   stdin/stdout; local, single-user, no network
  Streamable HTTP: single endpoint, POST requests, optional SSE
                   streaming; remote, OAuth, load-balancer friendly
  (legacy HTTP+SSE two-endpoint transport: deprecated)
```

> Primary source: Model Context Protocol specification, revision 2026-07-28 (current as of Dec 2026) — https://modelcontextprotocol.io/specification/2026-07-28/changelog — verify current docs before building.

## Worked example (hypothetical)
Hypothetical: a team ships a database MCP server first over stdio for developers' IDEs — zero deployment, credentials from local env, works offline. Productising it for the whole company requires remote access: Streamable HTTP behind the corporate gateway with OAuth, per-user scoped tokens, and stateless request handling so three replicas sit behind a load balancer. Migration issues found in testing: a proxy buffering SSE broke progress notifications until configured for streaming; long-running queries needed heartbeats and resumable event IDs so laptop sleep did not lose results; session state assumptions in the server code had to move to a shared store. The stdio build remains for local development, same tool implementations, two transport adapters — the architecture lesson being to keep tool logic transport-agnostic.

Operational monitoring differs by transport: stdio hosts track subprocess health, restart counts and stderr logs; HTTP servers track connection counts, stream duration, disconnect rates and per-client error patterns. Capacity planning for HTTP includes long-lived SSE connections consuming file descriptors and load-balancer slots, a resource invisible in request-rate metrics. Test both transports under failure — killed processes, dropped networks, slow consumers — before production does it for you.

## Comparisons & trade-offs
| Aspect | Stdio | Streamable HTTP |
|---|---|---|
| Deployment | Local subprocess per client | Remote service, many clients |
| Auth | OS user trust, env credentials | OAuth bearer, scoped tokens |
| Scaling | One client per process | Load-balanced replicas, stateless preferred |
| Notifications | Direct stdout stream | SSE streams, resumability via event IDs |
| Failure modes | Process crash, framing bugs | Proxies, disconnects, session affinity |
| Best for | Dev tools, local files, personal servers | Shared, governed, multi-tenant servers |

## Failure modes & traps
Logging to stdout in stdio servers, corrupting JSON-RPC framing. Treating local server config as harmless when it executes arbitrary commands. Stateful HTTP servers behind round-robin load balancers without session affinity or shared store. Proxies buffering SSE, killing streaming and progress. No heartbeats, so idle streams die silently. Assuming reconnect replays everything when resumability is unimplemented. Exposing HTTP servers without auth because "it is internal".

## Interview follow-ups
**Q: Stdio or HTTP for a new server?** A: Stdio for local single-user tools; HTTP when shared, remote, governed or multi-tenant — often both via transport-agnostic tool code.
**Q: How do notifications work over HTTP?** A: SSE streams, either in POST responses or a client-opened GET stream, with event IDs for resumability where supported.
**Q: Stateful vs stateless HTTP design?** A: Stateless scales and load-balances cleanly; stateful needs affinity or shared stores — newer protocol revisions favour per-request context.
**Q: What breaks behind proxies?** A: SSE buffering, idle timeouts, header stripping; configure streaming, heartbeats and test through the real path.
**Q: How does auth differ?** A: Stdio inherits local user trust and env credentials; HTTP requires OAuth bearer tokens with audience/scope validation.

## Cheat sheet
- Stdio: subprocess, newline JSON-RPC, stderr for logs, local trust = code execution.
- Streamable HTTP: single endpoint, POST + JSON/SSE, OAuth, multi-client.
- Prefer stateless requests for load balancing; else affinity/shared session store.
- Heartbeats, resumability event IDs, proxy streaming configuration.
- Keep tool logic transport-agnostic; ship both adapters when needed.
