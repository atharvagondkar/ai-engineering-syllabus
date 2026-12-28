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

## Deep dive — derivations, edge cases and decision rules

### Routing is a classification problem with a staleness term

Treat skill selection as scoring every advertised skill $i$ against a request $q$: a deterministic filter first removes cards whose security schemes, input modes, or protocol versions the client cannot satisfy, and only survivors reach semantic ranking. That ordering matters because a high text similarity cannot compensate for an unusable OAuth scheme. A useful score is $s_i = \alpha \cos(q, d_i) + \beta t_i - \gamma c_i$, where $d_i$ is the skill description plus examples, $t_i$ is exact tag overlap, and $c_i$ encodes observed latency or price. The margin $m = s_{(1)} - s_{(2)}$ between the best and second-best skills predicts routing reliability better than the top score alone: a top score of $0.91$ with a runner-up at $0.90$ is a coin toss dressed as confidence, whereas $0.78$ against $0.41$ is a clean separation. Calibrate a margin threshold on labelled routing cases and send sub-threshold requests to clarification or a human-curated shortlist rather than letting argmax silently decide.

Caching introduces the second error source. If an endpoint, skill set, or key changes as a Poisson process with rate $\lambda$ per day and the card is cached for $T$ days, the probability that a cached card is stale at use time is

$$P(\text{stale}) = 1 - e^{-\lambda T} \approx \lambda T \quad \text{for small } \lambda T.$$

Total misrouting risk is roughly the sum of ranking error and staleness error, so halving cache TTL only helps when $\lambda T$ is comparable to the ranking error; otherwise you are paying registry traffic to fix the smaller term.

### A second quantified example (hypothetical)

Hypothetical: a hospital network indexes 240 agents averaging 6 skills each, so 1,440 skill descriptions compete per request. On 500 labelled requests, top-1 routing is 88% correct, but among the 61% of requests where the margin exceeds $0.12$, accuracy is 97%; the remaining 39% are only 74% correct. Routing the low-margin slice to a clarifying question that resolves 80% of them lifts overall accuracy to about $0.61 \times 0.97 + 0.39 \times (0.8 \times 0.97 + 0.2 \times 0.74) \approx 95\%$, at the cost of one extra turn on roughly a third of requests. Sensitivity check: cards change on average every 20 days ($\lambda = 0.05$/day); a 7-day cache gives $P(\text{stale}) \approx 30\%$ for at least one field having changed, while a 12-hour cache drops that to about 2.5% — but if only endpoint changes matter and those occur every 200 days, the 7-day figure falls to 3.4%, and the shorter TTL buys almost nothing.

### Where discovery breaks

Skill descriptions written as marketing copy collapse margins: ten agents all claiming to "analyse documents intelligently" are indistinguishable to any ranker, and examples that overlap neighbouring skills actively pull traffic across boundaries. Extended cards create a subtler failure — a client that caches the public card and never re-fetches after authentication will route around skills it was entitled to use, while one that caches the extended card across tenants can leak the existence of privileged skills to callers who should never see them.

### Decision rules for card consumers and publishers

- If the top-two margin is below your calibrated threshold (start near $0.10$–$0.15$ cosine units), then clarify or present a shortlist; never let argmax break near-ties for irreversible skills such as payments.
- If a skill moves money, deletes data, or reads regulated records, then require an allowlisted provider identity plus a verified signature, regardless of registry ranking.
- If $\lambda T > 0.02$ for endpoint or key fields, then shorten TTL or add conditional revalidation; if it is below $0.002$, spend effort on description quality instead.
- If an extended card was fetched under one tenant's credentials, then key its cache entry by tenant and never serve it to another caller.

### Sources

- [A2A Protocol — Agent Discovery and Agent Card](https://a2a-protocol.org/latest/topics/agent-discovery/)
- [A2A Protocol specification](https://a2a-protocol.org/dev/specification/)

## Cheat sheet
- Card = identity + skills + interfaces + capabilities + auth requirements.
- Discover via /.well-known/agent-card.json, registry or config; verify before trust.
- v1.0: supportedInterfaces[] with binding/version; signed cards via JWS + RFC 8785.
- Extended card after auth for sensitive skills; cache with TTL, diff changes.
- Skill descriptions drive routing — write and evaluate them precisely.
