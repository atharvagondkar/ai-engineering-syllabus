---
title: MCP latest spec changes (2026)
group: Latest — Dec 2026 update
order: 237
---
# MCP latest spec changes (2026)

> L2. Protocols: MCP, A2A, AG-UI (2026)

## Definition

This page tracks how the Model Context Protocol specification has evolved since its November 2024 launch through the 2025 revisions and into 2026, and what that means for migration. Caveat first: MCP is a fast-moving standard; exact revision dates, field names, and deprecation timelines must be verified against modelcontextprotocol.io and the spec repository before you build or quote them in an interview. What follows is the direction of travel and the engineering consequences, which are stable even as details shift.

## Intuition

MCP v1 optimised for local, single-user, stateful connections: spawn a server process, handshake, keep a session. Production remote deployment broke those assumptions — load balancers hate sticky sessions, multi-tenant servers need real OAuth, and hosts need to ask users for input mid-tool-call. The spec's evolution is the story of a local developer protocol growing into internet infrastructure: statelessness, authorisation, structured interaction patterns, and deprecation of features that created security or complexity problems.

## How it works / Formal theory

Key waypoints (verify current status): the 2025-03-26 revision replaced the original HTTP+SSE two-endpoint transport with Streamable HTTP (single endpoint, optional streaming), added tool annotations (readOnlyHint, destructiveHint, idempotentHint, openWorldHint), and introduced an OAuth 2.1-based authorisation framework for remote servers. The 2025-06-18 revision added elicitation (servers requesting structured user input via the client), structured tool output with output schemas, resource links in tool results, and removed JSON-RPC batching. Later work through 2025–2026 has pushed toward stateless operation: reducing reliance on the initialize handshake and server-side session state, carrying protocol version and client capabilities per-request (in `_meta`), and adding a server discovery mechanism so clients can learn capabilities without a stateful session. Sampling and roots — server-initiated requests back into the client — have been deprecated in favour of patterns where the host retains control, because they blurred trust boundaries and complicated stateless deployment.

```
2024-11  launch: stdio + HTTP/SSE, tools/resources/prompts, sampling, roots
2025-03  Streamable HTTP, tool annotations, OAuth 2.1 authorisation
2025-06  elicitation, structured output, resource links, no JSON-RPC batching
2025-11  URL-mode elicitation, tasks (experimental), client ID
         metadata documents begin replacing dynamic registration
2026-07  stateless core (2026-07-28): no handshake/sessions,
         per-request _meta, server/discover, multi round-trip
         requests; roots/sampling/logging/DCR deprecated
```

Engineering consequences: stateless servers scale horizontally behind a load balancer and survive restarts without losing sessions, but anything the server remembered (subscriptions, progress, elicitation state) must move into explicit handles/tokens the client presents, or into shared storage. Long-running operations get a tasks pattern: call returns a task handle, client polls or subscribes, instead of holding a request open for ten minutes. Multi-round-trip requests formalise elicitation: a tool call can pause, ask the user a question (form mode) or send them to a URL (URL mode, for OAuth or payment flows that must not pass through the model), then resume with the answer.

Migration discipline: negotiate protocol version, feature-detect capabilities rather than assuming, keep servers tolerant of older clients during transition windows, and pin SDK versions — SDKs lag and lead the spec in different places. Conformance tests matter more than reading changelogs: run the official test suites against your server for each revision you claim.

## Diagram

```text
  MCP revision timeline:
  2024-11-05 launch: stdio + HTTP/SSE, tools/resources/prompts
  2025-03-26 Streamable HTTP, tool annotations, OAuth 2.1
  2025-06-18 elicitation, structured output, no JSON-RPC batching
  2025-11-25 URL-mode elicitation, tasks (experimental)
  2026-07-28 stateless core: no handshake/sessions, MRTR,
             server/discover; roots/sampling/logging/DCR deprecated
```

> Primary source: Model Context Protocol specification, revision 2026-07-28 (current as of Dec 2026) — https://modelcontextprotocol.io/specification/2026-07-28/changelog — verify current docs before building.

## Worked example

Hypothetical: a remote MCP server for a CRM, built in early 2025 on HTTP+SSE with in-memory sessions. Problems at scale: sticky-session load balancing caps at one instance's memory, deploys drop every connected host, and auth is a shared API key. Migration path: move to Streamable HTTP; implement OAuth with per-user tokens and audience validation; make tool handlers stateless by moving conversation state into the CRM itself (records, not sessions); annotate read-only tools so hosts can auto-approve them; add elicitation for "which of these three matching customers?" instead of guessing; replace a 4-minute report-generation tool with a task handle plus polling. Result: three stateless instances behind a balancer, deploys without disconnects, per-user audit trails. The protocol changes were not cosmetic — each removed a specific production blocker.

## Comparisons & trade-offs

| Dimension | Early MCP (2024) | Current direction (2025–26) | Migration cost |
|---|---|---|---|
| Transport | stdio, HTTP+SSE | stdio, Streamable HTTP | Moderate: endpoint + streaming rework |
| Session state | Stateful handshake + session id | Stateless, per-request metadata | High if server hoards state |
| Auth (remote) | Unspecified / API keys | OAuth 2.1, audience-bound tokens | Moderate–high |
| User input mid-call | Via sampling hacks | Elicitation (form + URL modes) | Low–moderate |
| Tool results | Text/image content blocks | Structured output + schemas, resource links | Low |
| Long-running work | Hold request open | Task handles, poll/subscribe | Moderate |
| Server→client requests | Sampling, roots | Deprecated; host retains control | Redesign if depended on |

## Failure modes & traps

- Building on deprecated features (sampling, roots) for new systems; you inherit a migration and a shrinking SDK support surface.
- Quoting spec details from memory or blog posts in design docs. Revisions are dated; cite the revision you target and verify field names in the schema.
- Assuming stateless means no state anywhere: subscriptions, tasks, and elicitation still need state — it just moves to tokens, handles, or shared stores you operate.
- Version skew in the wild: hosts and servers upgrade independently. A server that only speaks the newest revision breaks older hosts; negotiate and degrade gracefully.
- Treating tool annotations as enforcement: readOnlyHint is a hint from an untrusted server, useful for UX defaults, worthless as a security boundary.
- Skipping conformance tests and discovering incompatibilities via user bug reports across five different hosts.

## Interview follow-ups

**Q1. Why is MCP moving stateless?** Remote deployment at scale: load balancing, horizontal scaling, deploys without dropping sessions, and simpler server implementation. Per-request metadata replaces handshake-negotiated session state.

**Q2. What replaced HTTP+SSE?** Streamable HTTP: one endpoint for requests, with optional SSE streaming for server messages, better fit for standard HTTP infrastructure.

**Q3. Elicitation vs sampling?** Elicitation asks the user for structured input through the client (form or URL mode); sampling asked the host's model to generate text. Elicitation keeps humans in control and survives stateless design; sampling is deprecated.

**Q4. How do you migrate a stateful MCP server?** Inventory session state, move it to explicit handles or shared storage, adopt Streamable HTTP and OAuth, feature-detect client capabilities, run conformance tests per revision, and keep backward compatibility during the transition.

**Q5. How do you stay current without chasing every draft?** Track dated revisions and SDK releases, build on stable features, isolate protocol code behind an adapter layer, and verify claims against the spec repo before committing architecture.

## Deep dive — derivations, edge cases and decision rules

Spec evolution in MCP is best read as state being pushed out of the transport and into explicit, addressable objects. Early stateful sessions coupled three concerns: who the client is, what it can do, and where a multi-step interaction currently stands. Stateless revisions separate them. Identity and authorisation travel in tokens, capabilities travel per request or through discovery, and workflow state travels in handles, cursors or server-side records keyed by identifiers the client presents. The scaling consequence follows from load-balancer arithmetic. With sticky sessions, capacity is constrained by the hottest instance and deploys drain connections; with stateless requests, any of $k$ instances can serve the next call, so utilisation smooths and rolling deploys stop being client-visible events, provided shared stores handle the state that remains. In symbols, sticky routing caps throughput at the hottest node,

$$\text{capacity}_{\text{sticky}} \approx \frac{\text{node capacity}}{\max_j \text{share}_j}$$

whereas balanced stateless routing approaches the sum of node capacities.

That proviso is where migrations fail. Elicitation, subscriptions and long-running tasks are inherently stateful interactions; declaring the transport stateless does not abolish their state, it relocates responsibility to the implementer. A task handle without expiry, ownership checks or cancellation semantics is a session wearing a new name. Similarly, structured tool output and output schemas shift validation earlier, letting hosts reject malformed results deterministically, but only if servers actually populate structured content and clients validate rather than trusting the text rendering.

Consider a hypothetical remote analytics server handling 90,000 tool calls daily. Under sticky sessions across four instances, imbalance leaves the busiest instance at 38% of traffic while the quietest takes 14%, so effective headroom is set by the hot node. Sensitivity check: moving to stateless requests with even balancing puts each instance near 25%, raising usable capacity before saturation by roughly half relative to the hot-node constraint, without adding hardware. If, however, 20% of calls become long-running tasks whose state lives in one instance's memory, those calls reintroduce affinity for a fifth of traffic and deploys again strand work. The migration win depends on externalising task state into a shared store with leases and expiry, not on changing the endpoint shape alone.

Version skew is the permanent edge case. Hosts and servers upgrade independently, annotations may be ignored by older clients, and new elicitation modes may be unavailable exactly when a server wants clarification. Deprecated features create a long tail: supporting them preserves reach while expanding test matrix and security surface. Auth changes interact with enterprise identity providers, token audiences and consent screens in ways protocol diagrams omit. A server that assumes the newest revision everywhere will break in the field, while one that supports everything forever accumulates unreviewed code paths.

Migration rules should be dated and testable. If a server needs horizontal scaling or zero-disconnect deploys, then remove session affinity and prove it by killing instances during load tests. If long-running work exceeds roughly 30 seconds, then expose a task handle with polling, cancellation and expiry instead of holding a request open. If a feature depends on elicitation or structured output, then define the degraded behaviour for hosts lacking it before shipping. If a deprecated capability is the only path for a workflow, then schedule its replacement and measure remaining client usage monthly. If design documents cite spec behaviour, then name the revision date and verify field names against that revision's schema; undated protocol claims rot quickly.

### Sources
- Model Context Protocol Specification, 2025-06-18: https://modelcontextprotocol.io/specification/2025-06-18
- Model Context Protocol Specification, 2025-03-26: https://modelcontextprotocol.io/specification/2025-03-26

## Cheat sheet

- Verify revision details at modelcontextprotocol.io; this space moves quarterly.
- Arc: local/stateful → remote/stateless, OAuth, elicitation, structured output, tasks.
- Deprecated: sampling, roots. Replaced: HTTP+SSE → Streamable HTTP.
- Annotations are UX hints, not security enforcement.
- Negotiate versions, feature-detect, conformance-test every claimed revision.
