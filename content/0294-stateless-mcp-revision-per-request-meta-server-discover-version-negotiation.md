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

## Cheat sheet
- Per-request `_meta`: version + capabilities on every call; validate, never trust.
- `server/discover` advertises versions/capabilities; cache with TTL.
- UnsupportedProtocolVersionError lists supported versions; client retries once changed.
- Stateless = any replica, rolling deploys, no affinity; hunt hidden server state.
- Track client version distribution before dropping old protocol support.
