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

## Deep dive — derivations, edge cases and decision rules

Transport overheads are quantifiable, and they differ enough to drive design. Over stdio, messages are newline-delimited JSON on pipes: framing cost is negligible, but binary payloads must be base64-encoded, inflating size by a factor of $4/3$, and a single slow consumer blocks the pipe for every subsequent message because there is exactly one stream in each direction. Over Streamable HTTP, each request pays connection and header overhead unless keep-alive is used, while server-initiated messages ride SSE streams that hold a file descriptor and a load-balancer slot per connected client for as long as they stay open. Heartbeats keep those streams alive through proxies, and their aggregate bandwidth is simple multiplication:

$$
B_{\text{heartbeat}}=\frac{N_{\text{clients}}\times s_{\text{beat}}}{t_{\text{interval}}}, \qquad \text{base64 size}=\left\lceil\frac{n}{3}\right\rceil\times 4
$$

The operational consequence is that HTTP MCP servers are connection-heavy in a way request-rate metrics hide. Ten thousand idle clients with open GET streams are ten thousand sockets, TLS sessions and proxy entries producing almost no requests; capacity planning must count concurrent streams, not just calls per second. Stateless request handling helps replicas share load, but it does not remove the stream-holding cost for notifications — that cost moves to whichever replica terminates the connection, and deploys must drain streams gracefully or clients see mass disconnects and reconnect storms.

Hypothetically, a remote server supports 8,000 concurrent clients, each holding an SSE stream with a 15-second heartbeat of about 40 bytes including framing. Aggregate heartbeat traffic is $8000\times40/15\approx21$ KB/s — negligible bandwidth, but 8,000 file descriptors and proxy connections are not negligible, and a load balancer with a 60-second idle timeout will kill streams whose heartbeats are spaced wider than that. Sensitivity check: tightening heartbeats to 5 seconds triples traffic to roughly 64 KB/s, still trivial, while surviving a 30-second proxy timeout; the real cost of frequent heartbeats is wakeups and log noise, not bytes. On the stdio side, a tool returning a 3 MB screenshot pays base64 inflation to 4 MB through the pipe, and if the host reads slowly, the server's next response waits behind it — head-of-line blocking that a resource URI pointing at stored content would avoid entirely.

Edge cases worth rehearsing: a stdio server that prints a startup banner to stdout corrupts the first JSON-RPC frame and fails in ways that look like protocol incompatibility. Partial lines and very large single-line messages break naive buffered readers with fixed limits. HTTP clients behind corporate proxies may have SSE buffered into uselessness while ordinary POSTs work, so progress features fail only for some users. Resumability via event IDs requires the server to retain a replay buffer; without a bound, a reconnecting client can demand unbounded history. Authentication headers must never be logged by intermediaries, and session identifiers in URLs leak into access logs — headers only. Finally, a server that works over stdio with one client may have hidden global state that collapses under HTTP's many-client concurrency.

Rules: if the server is local and single-user, then stdio, with stderr reserved for logs and the command treated as code execution. If clients are remote or numerous, then Streamable HTTP with OAuth, heartbeats comfortably under the shortest proxy idle timeout, and stream counts in capacity dashboards. If payloads routinely exceed a few hundred kilobytes of binary, then return references (resource URIs, signed URLs) instead of inline base64. If notifications matter, then implement event-ID resumability with a bounded replay window and test reconnect after laptop sleep. If tool logic contains transport assumptions, then refactor until the same implementation passes tests over both transports.

Testing should mirror these differences deliberately: kill the subprocess mid-call, sever the HTTP stream during a notification burst, put a buffering proxy in the path, and sleep the client laptop through a long tool execution. Each transport fails in its own accent, and discovering that accent in production means users experience it as random agent unreliability. A small chaos checklist per transport, run before releases, is cheaper than the support burden of unexplained disconnects.

### Sources
- [MCP specification: Transports](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports)
- [WHATWG HTML: Server-Sent Events](https://html.spec.whatwg.org/multipage/server-sent-events.html)

## Cheat sheet
- Stdio: subprocess, newline JSON-RPC, stderr for logs, local trust = code execution.
- Streamable HTTP: single endpoint, POST + JSON/SSE, OAuth, multi-client.
- Prefer stateless requests for load balancing; else affinity/shared session store.
- Heartbeats, resumability event IDs, proxy streaming configuration.
- Keep tool logic transport-agnostic; ship both adapters when needed.
