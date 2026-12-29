---
title: 'Tool-result caching in MCP clients and gateways: ETags vs TTL, invalidation and stale-action risk'
group: Latest — Dec 2026 update
order: 523
---
# Tool-result caching in MCP clients and gateways: ETags vs TTL, invalidation and stale-action risk

> L9. MCP deep-dive: protocol, transports, auth & security (2026)

## Definition

Caching around MCP is narrower than headline summaries suggest. Shipped in the 2026-07-28 revision: ttlMs and cacheScope hints on list results and resource reads (SEP-2549). On the roadmap: extending caching with ETags to version primitive results, in particular tool calls. ETag versioning enables conditional revalidation — prove freshness cheaply — and is not a licence for generic tool-result caching, where a stored answer is served without checking. Tool-result caching in clients and gateways is nevertheless tempting for latency and cost, and legitimate under strict rules: read-only idempotent tools only, explicit freshness contracts, cache keys that include caller identity and scope, invalidation on writes and list changes, and a hard rule that irreversible actions re-read deciding state fresh. The failure mode is not a stale answer; it is a stale action.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29 and primary MCP/Claude sources; author claims are labelled unverified, roadmap items are not firm commitments, and beta/stable/GA status is stated per primitive. Worked examples use hypothetical numbers, labelled as such, unless a source is named.

## Intuition

Caching a web page wrong shows old content; caching a tool result wrong can send money, merge code or message a customer based on a world that no longer exists. That asymmetry should govern every design choice. ETags and TTLs answer different questions: a TTL says 'trust this for N seconds', an ETag says 'ask cheaply whether this is still true'. For anything feeding a decision, the second is usually the right primitive, with TTL reserved for data whose staleness is provably harmless. Identity in the cache key is equally non-negotiable: a result cached under one user's permissions served to another is not a performance optimisation, it is a data leak with good hit rates.

## How it works / Formal framework

- **Classify tools before caching anything.** Read-only idempotent tools with freshness contracts may cache; side-effecting tools never result-cache — cache receipts and idempotency records instead. Classification lives in server metadata and gateway policy, reviewed like permissions.
- **Cache key completeness.** Server, tool, canonical arguments, caller identity and scope, relevant state version. Missing identity or scope in the key is a cross-user leak waiting for traffic.
- **ETag revalidation versus TTL trust.** Prefer conditional revalidation for decision-feeding data; bounded TTL with stale-while-revalidate only where stale reads cannot cause wrong actions. Roadmap ETags make the first pattern standard.
- **Invalidation paths.** Writes through the same gateway bust dependent keys; list_changed and resource-updated events invalidate discovery and resource entries; unknown invalidation means shorter TTL or no cache.
- **Stale-action guardrail.** Before any irreversible action, re-read the deciding state fresh regardless of cache state. Measure stale-read incidents separately from hit rate; a fast wrong action is a defect, not a trade-off.

The quantitative spine is:

$$\text{net saving}=\text{hits}\times(\text{latency}+\text{cost saved})-\text{revalidations}\times\text{check cost}-\text{stale incidents}\times\text{incident cost}$$

The third term dominates whenever actions are involved: one stale-action incident can erase a year of latency savings. Any caching proposal that cannot estimate its stale-incident exposure is not ready to ship.

## Diagram

```text
Tool classified read-only or side-effecting
        |
        v
Cache key: server, tool, args, identity, scope
        |
        v
ETag revalidate or bounded TTL
        |
        v
Writes and list_changed invalidate
        |
        v
Fresh re-read before irreversible action
```

## Worked example

Hypothetical worked example (illustrative numbers only). A gateway fronts 40 MCP servers; profiling shows 55% of tool calls are read-only lookups repeating within five minutes. The team caches only classified read-only tools, keys include tenant and caller scope, ETag revalidation where servers support it and 60-second TTL elsewhere. Hit rate reaches 48% of eligible calls, p95 lookup latency falls from 380ms to 90ms, and downstream load drops by a third. A red-team test then finds the important bug: a cached account-balance result, still inside TTL, feeding a payment decision after an external debit. The fix is architectural, not a shorter TTL: payment actions re-read balance fresh at decision time, and balance-class tools move to revalidation-only. Stale-read incidents go to zero in the following quarter while most of the latency win survives, because the win was in lookups, not in decision data.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| No tool-result caching | Always fresh, simplest correctness | Latency, cost and downstream load on repetitive reads | Side-effecting tools; decision data without revalidation |
| TTL caching of read-only results | Simple, big latency wins | Bounded staleness must be provably harmless | Reference data, catalogues, slow-changing lookups |
| ETag conditional revalidation | Freshness proven cheaply, decision-safe | Requires server validators; roadmap standardisation pending | Decision-feeding reads, larger payloads |
| Generic caching of all tool results | Highest hit rate on a slide | Stale actions, cross-user leaks, duplicate side effects | Never |

Ask of any cached tool: what is the worst action a stale result can cause, and what re-reads fresh before that action? If nobody can answer, the cache entry is a liability.

## Failure modes & traps

- Reading roadmap ETag caching as permission to cache tool results generically.
- Cache keys without caller identity or scope, leaking results across users and tenants.
- Caching side-effecting tool results instead of idempotency receipts, replaying or suppressing real effects.
- TTL chosen for hit rate rather than from the staleness the data can tolerate.
- Invalidation assumed from events the gateway does not actually consume.

## Interview follow-ups

**1. Which tools would you cache first?**
High-volume, read-only, slow-changing lookups with clear freshness contracts and no decision path to irreversible action without re-read.

**2. ETag support is roadmap, not shipped for tool calls. Ship now?**
Implement validators in your gateway contract where you control servers, TTL conservatively elsewhere, and keep the policy layer ready to adopt the standard.

**3. How do list_changed events interact with cached discovery?**
They invalidate tool-list and related entries immediately; serving a removed tool from cache produces confusing failures and possible policy bypass.

**4. Semantic caching of tool results by similar arguments?**
Dangerous for exact-data tools: similar arguments are different questions. Reserve semantic matching for explicitly fuzzy retrieval, never balances, permissions or state.

**5. Metrics for a healthy tool cache?**
Hit and revalidation rates, latency saved, stale-read incidents at zero, invalidation lag, and per-tool classification coverage.

## Mastery check

- Classify a tool catalogue into cacheable, revalidate-only and never-cache with reasons.
- Design cache keys that cannot leak across identity, tenant or scope.
- Implement ETag revalidation and TTL policies in a gateway prototype.
- Write the stale-action red-team test and the fresh re-read guardrail.

## Sources

- Sydney Runkle, 2026-12-28, seed post: all-in on MCP for 2027, persistent agents, Tasks/Events/Skills/Elicitation/Apps, roadmap — https://lnkd.in/p/dFbmWssC (author claims labelled; 6B downloads unverified)
- MCP project, roadmap (updated 2026-11-16; current thinking, not firm commitments; next spec targeted 2027-03-30) — https://modelcontextprotocol.io/development/roadmap (primary source)
- MCP project, 2026-07-28 spec release: stateless core, MRTR elicitation, cache hints — https://blog.modelcontextprotocol.io/posts/2026-07-28/ (primary source)
- Muhammad Afroz, 2026-08-23, MCP roadmap summary: events/webhooks, ETag caching, agent identity, progressive discovery — https://www.linkedin.com/posts/muhammad-afroz-18a76684_roadmap-model-context-protocol-activity-7497196740685492238-l59o (author claims unverified)
- Re-verify fast-changing spec, extension-status and host-support claims against primary documentation before building or teaching; treat reported numbers as author claims until replicated.
