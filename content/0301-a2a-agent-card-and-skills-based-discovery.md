---
title: A2A Agent Card and skills-based discovery
group: Latest — Dec 2026 update
order: 301
---
# A2A Agent Card and skills-based discovery

> L10. A2A deep-dive & MCP↔A2A composition (2026)

## Definition
In the Agent2Agent (A2A) protocol, an Agent Card is the JSON document an agent publishes to describe itself: identity, provider, skills, endpoint interfaces, capabilities, input/output modes and authentication requirements. Clients discover cards via a well-known URI (`/.well-known/agent-card.json`), registries, or direct configuration, then select agents by skill. In v1.0, `supportedInterfaces[]` carries URL, protocol binding and protocol version per interface, `capabilities.extendedAgentCard` signals a richer authenticated card, and signed cards use JWS with RFC 8785 canonicalisation.

## Intuition
An Agent Card is a business card plus a menu plus a door policy: who I am, what I can do, where to reach me, what credentials to bring. Discovery is how a client agent finds a specialist it has never met — the travel agent locating a payments agent by skill rather than hardcoding endpoints. Because cards drive trust and routing decisions, a spoofed card is a forged business card that redirects work and data to an impostor.

## How it works
Card contents: name, description, version, provider organisation, documentation URL, skills array (each with ID, name, description, tags, examples, input/output modes), capabilities (streaming, push notifications, extended card), supported interfaces with protocol bindings (JSON-RPC, gRPC, HTTP/JSON) and versions, security schemes and requirements, and default input/output modes. Discovery paths: well-known URI on the agent's domain for public agents; curated registries/catalogs for ecosystems; direct configuration for private deployments. Clients fetch, validate schema, verify TLS and, for signed cards, JWS signatures over the canonicalised JSON; then match required skills, check auth compatibility, and cache with TTLs and refresh on errors. Extended Agent Cards: after authentication, clients may fetch a fuller card revealing additional skills or endpoints not shown publicly — progressive disclosure for enterprise agents. Skill design matters: descriptions and examples are read by client models for routing, so write them as precise capability statements with boundaries, not marketing; tags support programmatic filtering. Versioning: card version plus interface protocol versions let clients negotiate; breaking skill changes need new skill IDs or versions, not silent edits. Trust: allowlist endpoints for sensitive work, pin expected provider identity, monitor card changes like tool-list diffs in MCP.

```json
{ "name": "Payments Agent", "version": "1.2.0",
  "supportedInterfaces": [{ "url": "https://pay.example/a2a",
    "protocolBinding": "JSONRPC", "protocolVersion": "1.0" }],
  "capabilities": { "streaming": true, "extendedAgentCard": true },
  "skills": [{ "id": "issue_refund", "name": "Issue refund",
    "tags": ["payments", "refunds"], "examples": ["Refund order 123"] }],
  "securitySchemes": { "oauth": { "type": "oauth2", "...": "..." } } }
```

Exercise: publish a card and build a client that discovers, verifies and calls the agent by skill.

## Diagram

```text
  A2A discovery:
  GET /.well-known/agent-card.json -->
  Agent Card {name, provider, version, skills[], capabilities
    {streaming, pushNotifications, extendedAgentCard},
    supportedInterfaces[{url, protocolBinding, protocolVersion}],
    security schemes, signatures}
  card = contract: advertise only what you actually honour
```

> Primary source: Agent2Agent (A2A) Protocol specification v1.0.0 — https://a2a-protocol.org/v1.0.0/specification — verify current docs before building.

## Worked example (hypothetical)
Hypothetical: a procurement orchestrator needs three specialists: sourcing, legal review and payments. Each publishes an Agent Card at its well-known URI; the orchestrator's registry syncs cards nightly, verifies signatures, and indexes skills. A purchase request routes by skill tags: sourcing agent for quotes, legal agent for contract review (extended card, visible only after enterprise authentication, reveals a privileged clause-analysis skill), payments agent for settlement. When the payments agent rotates its endpoint, the card updates and clients pick it up on refresh without redeployment. A lookalike card on a typosquatted domain fails signature and allowlist checks and is quarantined with an alert. Routing accuracy is evaluated like tool selection: given tasks, does the orchestrator pick the right agent and skill?

Registry operations for Agent Cards mirror MCP vetting: curation, signature verification, change monitoring, and removal of stale or malicious entries. Clients should log which card version drove routing decisions, so misrouting incidents can be traced to card content. Skill taxonomy governance — shared tags and naming conventions — prevents an ecosystem of incompatible labels that defeats discovery.

## Comparisons & trade-offs
| Discovery method | Strength | Risk |
|---|---|---|
| Well-known URI | Decentralised, standard | Spoofing without signature/allowlist checks |
| Registry/catalog | Search, curation, ratings | Registry becomes trust bottleneck |
| Direct configuration | Full control, private agents | No dynamic discovery |
| Extended card (authenticated) | Progressive disclosure of sensitive skills | Complexity, auth before full picture |
| Signed cards (JWS) | Tamper evidence, provider identity | Key management and verification discipline |

## Failure modes & traps
Trusting card contents without TLS/signature/allowlist verification. Vague skill descriptions causing misrouting, or inflated skills the agent cannot actually perform. Stale cached cards pointing at dead endpoints. Public cards revealing sensitive internal capabilities that belong in the extended card. Breaking skill/interface changes without version bumps. Clients hardcoding one interface binding while agents offer several with different versions.

## Interview follow-ups
**Q: What is in an Agent Card?** A: Identity, provider, skills with examples/tags, supported interfaces with bindings/versions, capabilities, security schemes and modes.
**Q: How does discovery work?** A: Well-known URI, registries or direct config; fetch, validate, verify signature/TLS, match skills, cache with TTL.
**Q: Why signed cards?** A: Tamper evidence and provider authenticity so routing/data are not redirected to impostors; JWS over RFC 8785 canonical JSON.
**Q: What is the extended Agent Card?** A: A richer card revealed after authentication, keeping sensitive skills/endpoints out of public view.
**Q: How do you write good skills?** A: Precise capability statements with boundaries, tags and examples, evaluated by routing accuracy.

## Cheat sheet
- Card = identity + skills + interfaces + capabilities + auth requirements.
- Discover via /.well-known/agent-card.json, registry or config; verify before trust.
- v1.0: supportedInterfaces[] with binding/version; signed cards via JWS + RFC 8785.
- Extended card after auth for sensitive skills; cache with TTL, diff changes.
- Skill descriptions drive routing — write and evaluate them precisely.
