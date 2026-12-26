---
title: AI gateway patterns (routing, fallback, rate limiting, caching, logging)
group: TRACK C — AI Engineering (builder track)
order: 142
---
# AI gateway patterns (routing, fallback, rate limiting, caching, logging)

> C4. LLM application engineering [P1/L3]

## Definition
An AI gateway is a centralised layer between applications and model providers that handles routing requests to models, falling back when a provider fails, enforcing rate limits and budgets, caching responses, and logging usage, cost, and quality signals. It is the API-gateway pattern adapted to LLM specifics: token-based metering, model aliases, prompt/response logging with privacy controls, and provider abstraction.

## Intuition
When three teams each integrate two providers directly, the organisation gets six implementations of retries, six places keys live, no unified cost view, and no way to cut off a runaway loop burning budget overnight. A gateway concentrates these cross-cutting concerns. Applications ask for a capability — “fast-cheap”, “frontier-reasoning”, “embeddings” — and the gateway decides which provider and model serves it today, with policy enforced in one place.

## How it works / Formal theory
Routing policies map request attributes to models: task type, latency requirement, cost ceiling, data-residency constraints, or quality tier; complexity-based routing sends easy requests to small models and hard ones to frontier models. Fallback chains try the next provider on timeouts, rate-limit errors, or 5xx responses, with circuit breakers preventing hammering a failing provider. Rate limiting uses token buckets per application, user, or API key, metering both requests and tokens. Caching operates at levels: exact-match response cache keyed by hash of model plus messages and parameters, provider prompt caching for repeated prefixes, and semantic caching returning answers for near-duplicate queries — powerful and risky where freshness or personalisation matters. Logging captures model, versions, tokens, latency, cost, and optionally prompts/responses under retention and redaction policy, feeding budgets, alerts, and evaluation sampling. Budgets enforce hard or soft caps per team or feature with alerts before exhaustion.

## Diagram

```text
+-------------------------------+
| App requests                  |
+-------------------------------+
                |
                v
+-------------------------------+
| AI gateway: auth + rate limit |
+-------------------------------+
                |
                v
+-------------------------------+
| Route / fallback models       |
+-------------------------------+
                |
                v
+-------------------------------+
| Cache + log tokens            |
+-------------------------------+
                |
                v
+-------------------------------+
| Provider response             |
+-------------------------------+
```

## Worked example
Hypothetical: a company routes support summarisation through a gateway. Simple tickets go to a small model, complex ones to a frontier model based on length and category; blended cost falls 55% with quality scores unchanged on sampled evaluation. During a provider outage, fallback shifts traffic to the second provider within seconds; users see slower responses, not errors. A runaway internal script hits its per-key token budget and is throttled automatically, with an alert to the owning team, instead of generating a five-figure surprise. Exact-match caching on repeated classification prompts cuts another 18% of calls.

## Comparisons & trade-offs
| Pattern | Strength | Weakness | Notes |
|---|---|---|---|
| Capability aliases | Swap models without app changes | Indirection hides behaviour changes | Version aliases, announce changes |
| Complexity routing | Large cost savings | Router errors send hard tasks to weak models | Evaluate routing decisions |
| Multi-provider fallback | Outage resilience | Behaviour differs across providers | Test fallback quality, not just availability |
| Exact-match cache | Safe, predictable savings | Limited hit rate on varied prompts | Deterministic tasks, temperature 0 |
| Semantic cache | High hit rate | Stale or wrong-context answers | Tight similarity thresholds, TTLs |
| Central logging | Cost/quality visibility | Privacy and retention burden | Redact, sample, set retention |

## Failure modes & traps
- **Gateway as single point of failure:** it needs the same redundancy discipline as any critical infrastructure.
- **Silent model swaps** behind an alias changing behaviour without evaluation; version and canary alias changes.
- **Caching personalised or time-sensitive answers** and serving them to the wrong user or after facts change.
- **Logging full prompts indefinitely,** creating a privacy liability richer than the source systems.
- **Fallback without quality checks:** the backup model may fail the task differently; evaluate fallback paths in advance.
- **Budgets without alerts:** hard caps that stop production features mid-day instead of warning owners earlier.

## Interview follow-ups
**Q1: Why centralise model access?** Unified keys, budgets, rate limits, logging, routing, and fallback instead of per-team reinvention.
**Q2: How does complexity routing save money safely?** Classify request difficulty, route easy work to small models, and monitor quality per route with sampled evaluation and escalation paths.
**Q3: Exact versus semantic caching?** Exact is safe for deterministic repeats; semantic needs similarity thresholds, TTLs, and exclusion of personalised or fresh-data queries.
**Q4: What must gateway logs contain?** Model and prompt versions, tokens, latency, cost, caller identity, and outcome — with prompt content under redaction and retention policy.
**Q5: Fallback triggers and limits?** Timeouts, 429s, and 5xx with circuit breakers; cap total attempts and overall deadline so fallback cannot multiply latency unboundedly.

## Cheat sheet
- Gateway = routing, fallback, limits, budgets, caching, logging in one layer.
- Applications request capabilities; gateway picks provider/model.
- Meter tokens and requests per key; alert before budgets exhaust.
- Cache deterministically; semantic cache only with thresholds and TTLs.
- Version aliases; canary model changes like releases.
- Log for cost and quality, redact for privacy, retain briefly.

## Practical checklist
Inventory all direct provider integrations and keys before designing the gateway, since shadow usage is where cost and risk hide. Migrate one low-risk feature first, proving logging, budgets, and fallback under real traffic. Define alias change procedures with evaluation gates. Load-test the gateway itself, because every model call now depends on its latency and availability.

The gateway succeeds when application teams stop thinking about providers and start thinking about capabilities and budgets.
