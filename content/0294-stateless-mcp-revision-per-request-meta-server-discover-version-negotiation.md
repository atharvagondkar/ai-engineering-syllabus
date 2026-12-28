---
title: Stateless MCP revision: per-request _meta, server/discover, version negotiation
group: Latest — Dec 2026 update
order: 294
---
# Stateless MCP revision: per-request _meta, server/discover, version negotiation

> L9. MCP deep-dive: protocol, transports, auth & security (2026)

## Definition
Newer MCP revisions move from session-based initialisation toward stateless requests: each request carries protocol version and client capabilities in its `_meta` field, servers advertise supported versions and capabilities via `server/discover`, and version mismatches surface as explicit errors such as UnsupportedProtocolVersionError that clients handle by retrying with a supported version. The goal is servers that scale behind load balancers without session affinity, and negotiation that is inspectable per request.

## Intuition
Session-based protocols assume the same server remembers you between calls — fine for a subprocess, painful for a fleet of replicas where the next request lands elsewhere. Stateless design puts the relevant context in every envelope, like a well-addressed letter instead of a phone call that must not drop. Discovery becomes asking "what do you speak?" before or alongside the first request, and version negotiation becomes a clear, retryable error instead of a mysterious failure.

## How it works
Per-request `_meta` carries fields such as protocol version, client identity/capabilities and progress tokens, so any replica can process any request without stored session state. `server/discover` returns supported protocol versions, capabilities, server identity and instructions, letting hosts configure UI and policy before invoking tools. Negotiation flow: client sends request with its preferred version; server either processes it, or rejects with UnsupportedProtocolVersionError listing supported versions; client retries with a mutually supported version or reports incompatibility clearly. Capability handling is similarly per-request: if a tool needs elicitation and the client's declared capabilities omit it, the server must degrade or error explicitly rather than hang. Server implementers must treat `_meta` as untrusted input — validate versions and capabilities, never infer authorisation from client claims. Caching discovery results is fine with TTLs and invalidation on errors. Mixed fleets during upgrades need every replica to support overlapping version ranges, with metrics on version distribution before dropping old versions. Long-running work fits via task handles rather than held connections, keeping requests short and stateless.

```
request: { method: "tools/call", params: {...},
           _meta: { "io.modelcontextprotocol/protocolVersion": "2026-07-28",
                    "io.modelcontextprotocol/clientCapabilities": {...} } }
server/discover -> { supportedVersions: [...], capabilities: {...}, serverInfo }
mismatch -> UnsupportedProtocolVersionError { supported: [...] } -> client retries
```

Exercise: implement discovery plus version fallback against two server versions and verify behaviour when capabilities are absent.

## Diagram

```text
  stateless MCP (2026-07-28):
  every request carries _meta {io.modelcontextprotocol/
    protocolVersion, .../clientCapabilities, clientInfo}
  server/discover --> supported versions, capabilities, identity
  mismatch --> UnsupportedProtocolVersionError --> client retries
  no initialize handshake, no Mcp-Session-Id: any replica serves
  any request behind a plain load balancer
```

> Primary source: Model Context Protocol specification, revision 2026-07-28 (current as of Dec 2026) — https://modelcontextprotocol.io/specification/2026-07-28/changelog — verify current docs before building.

## Worked example (hypothetical)
Hypothetical: a remote MCP gateway fronts twelve servers, each scaled to multiple replicas. Session-based clients pinned to replicas cause uneven load and failures during deploys when sessions die. Migrating to stateless requests: clients attach version/capabilities in `_meta`, replicas process any request, deploys drain without breaking in-flight work, and load balancing evens out. During rollout, older clients speaking the previous version receive UnsupportedProtocolVersionError from upgraded servers; the gateway translates the error into a clear upgrade prompt instead of a generic failure, and version metrics show when legacy traffic reaches zero so support can be dropped. A bug where a client declared elicitation support it had not implemented is caught because servers validate capability claims against actual behaviour and degrade to error messages users can act on.

Migration planning deserves care: publish supported version ranges, instrument clients to report their versions, and run compatibility tests against the oldest supported revision in CI. Documentation should state deprecation timelines plainly, with example error payloads clients can implement against. The stateless direction also simplifies testing — requests can be replayed against any replica, making load tests and incident reproduction far more faithful.

## Comparisons & trade-offs
| Aspect | Session initialisation | Stateless per-request |
|---|---|---|
| Server state | Per-client session stored | None required; context in `_meta` |
| Load balancing | Affinity or shared store | Any replica serves any request |
| Negotiation | Once at initialize | Discovery + per-request version, explicit errors |
| Deploys | Sessions break or drain slowly | Rolling deploys are routine |
| Overhead | Low after setup | Slightly larger requests, validation per call |
| Debugging | Session history matters | Each request self-describing in logs |

## Failure modes & traps
Trusting client-declared capabilities or identity in `_meta` for authorisation. Caching discovery forever, missing server upgrades or capability changes. Version fallback loops retrying without changing version. Mixed replica versions with non-overlapping support during deploys. Hiding state in server memory while claiming statelessness, breaking under load balancing. Error messages that do not list supported versions, leaving clients unable to recover.

## Interview follow-ups
**Q: Why go stateless?** A: Horizontal scaling, load balancing, painless deploys and failure recovery without session affinity or shared stores.
**Q: What belongs in `_meta`?** A: Protocol version, client capabilities/identity, progress tokens — validated as untrusted input, never as authorisation.
**Q: How does version negotiation recover?** A: Server rejects with UnsupportedProtocolVersionError listing supported versions; client retries with a mutual version or surfaces incompatibility.
**Q: What is server/discover for?** A: Advertising versions, capabilities and identity so hosts configure policy/UI before invoking tools.
**Q: How do long-running tasks fit statelessness?** A: Durable task handles polled or notified separately, keeping individual requests short.

## Deep dive — derivations, edge cases and decision rules

Statelessness trades bytes for balance. Carrying protocol version, capabilities and client identity in every request's `_meta` adds a fixed overhead per call, while session affinity imposes a load-imbalance cost that grows with variance in session lengths. The overhead side is easy to price: at $m$ bytes of metadata per request and $R$ requests per day, daily overhead is $mR$, almost always trivial next to tool payloads. The imbalance side is the real argument. With sticky sessions, load per replica is a sum of whole sessions, so a few heavy users pinned to one replica create hot spots that autoscaling cannot fix without breaking their sessions. Stateless routing turns load into a sum of individual requests, which the law of large numbers smooths across replicas:

$$
\text{overhead}=mR, \qquad \text{coefficient of variation of replica load}\approx\frac{1}{\sqrt{\text{requests per replica}}}
$$

Version negotiation becomes a small state machine rather than a handshake. The client states its version per request; the server either accepts or replies with an unsupported-version error listing what it does accept; the client retries once with a mutually supported version and caches that choice per server. The failure mode to avoid is a retry loop that resends the same version, or a client that silently downgrades below a version where a security fix landed. Discovery responses should be cached with a TTL and invalidated on version errors, because a server fleet mid-deploy may legitimately answer discovery differently from different replicas — clients must tolerate that inconsistency during rollout windows rather than treating it as corruption.

Put numbers on a hypothetical gateway: `_meta` adds about 420 bytes per request across 2 million requests a day, roughly 840 MB daily — noticeable in logs if you record full envelopes, negligible on the wire. Sensitivity check: if a client stuffs a 4 KB capability blob and tracing context into `_meta`, overhead balloons to 8 GB a day and log storage becomes the actual cost driver, which argues for keeping `_meta` lean and sampling envelope logs. On the balance side, 12 replicas each handling about 166,000 requests a day have load variation near $1/\sqrt{166000}\approx0.25\%$ under stateless routing, versus session pinning where a single enterprise tenant's long sessions could skew a replica by double-digit percentages. That contrast, not the byte count, is the engineering case.

Edge cases: capability claims in `_meta` are assertions, not proof — a client may declare elicitation support and then never render the form, so servers need timeouts and graceful degradation per request. Authorisation must never be inferred from client identity fields; tokens decide access, `_meta` only describes protocol dialect. Mixed-version fleets need overlapping support ranges, or a rolling deploy creates a window where some replicas reject clients that others accept, producing flaky errors that look like client bugs. Long-running work must not smuggle session state back in through in-memory task registries; task handles belong in shared durable storage. Discovery caching without invalidation can pin a client to yesterday's capability set after a server upgrade adds tools it should see.

Decision rules: if requests can be served by any replica, then keep them stateless and hunt down hidden in-memory state with load-balancer tests, not code review alone. If `_meta` exceeds roughly 1 KB, then audit what is being carried and move bulk context elsewhere. If a version error arrives, then retry exactly once with a listed supported version and surface incompatibility clearly after that. If a deploy changes supported versions, then overlap ranges across the fleet and watch version-distribution metrics before dropping the old one. If a capability is declared but unexercised or failing, then degrade that feature for the client rather than failing whole calls.

Client implementers should also decide how discovery results are shared across servers and users: caching per server endpoint is safe, but caching entitlements or capability-dependent UI decisions across principals leaks one user's view into another's session. The stateless design removes server-side session bugs while making client-side cache discipline the new place where cross-user contamination can sneak in, so cache keys deserve the same review attention once given to session stores.

### Sources
- [MCP specification: Lifecycle](https://modelcontextprotocol.io/specification/2025-06-18/basic/lifecycle)
- [JSON-RPC 2.0 specification](https://www.jsonrpc.org/specification)

## Cheat sheet
- Per-request `_meta`: version + capabilities on every call; validate, never trust.
- `server/discover` advertises versions/capabilities; cache with TTL.
- UnsupportedProtocolVersionError lists supported versions; client retries once changed.
- Stateless = any replica, rolling deploys, no affinity; hunt hidden server state.
- Track client version distribution before dropping old protocol support.
