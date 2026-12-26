---
title: Gateways and routing
group: Latest — Dec 2026 update
order: 272
---
# Gateways and routing

> L6. Models, post-training & inference (2026)

## Definition
An AI gateway is the control plane between applications and model providers: one API surface enforcing authentication, rate limits, budgets, logging, caching and policy, while routing each request to a chosen model or provider with fallback. Routing decides which model handles a request based on task type, difficulty, cost, latency, residency and provider health. Together they turn scattered provider SDK calls into a governed, observable platform.

## Intuition
Without a gateway, every team hardcodes provider keys, retries and model names, and a provider outage or price change becomes an archaeology project. The gateway is an air-traffic control tower: planes (requests) declare destination and priority, the tower assigns runways (models) by weather (provider health), size (difficulty) and cost, and reroutes around storms. Routing is the assignment logic; the gateway is where it is enforced and measured.

## How it works
Request flow: authenticate caller and attribute cost to a team/feature; apply input policy and PII checks; consult cache (exact-match for deterministic calls, semantic cache for near-duplicate prompts with similarity threshold and TTL); select route — static rules (task tag to model), difficulty classifier or confidence cascade (small model first, escalate on low confidence), latency-aware or cost-aware scoring; call provider with timeout, retry with exponential backoff and jitter only on retryable errors, circuit breaker per provider/model to fail fast during outages; stream tokens through while logging usage, latency, finish reason and trace IDs. Fallback chains must preserve semantics: a fallback model needs the same tools, schema support and context length, or the request should fail loudly rather than degrade silently.

```
route_score = w_q * expected_quality - w_c * cost - w_l * p95_latency
retry budget: max 2-3 attempts, backoff 0.5s * 2^n + jitter, total deadline enforced
circuit breaker: open after e.g. 50% errors in 1 min; half-open probe after cooldown
```

Semantic caching is powerful and dangerous: embedding similarity above, say, 0.95 may still flip meaning on negation or numbers, so restrict to low-risk intents, include tenant and permission scope in the cache key, and never cache personalised or permission-dependent answers across users. Rate limiting protects both provider quotas and budgets: per-team token budgets with alerts at 50/80/100% prevent runaway agent loops from becoming invoices.

## Diagram

```text
  gateway & routing:
  app --> [AI gateway: auth, rate limit, cache, logging, FinOps]
              | route by task/cost/latency/health
              +--> provider A model    +--> provider B model
              +--> self-hosted small   +--> fallback on outage
  one API surface; provider swap without app redeploy;
  gateway is also the policy enforcement point
```

## Worked example (hypothetical)
Hypothetical: a platform serving 2M requests/day across three products. Baseline: all traffic to a frontier model, $1,900/day, p95 latency 2.8 s, one provider outage causing 40 minutes downtime. After gateway rollout: a classifier routes 65% simple requests to a small model, semantic cache absorbs 12% repeated FAQs, frontier handles the rest; blended cost $640/day, p95 latency 1.6 s. During a later provider incident the circuit breaker opens within a minute and traffic fails over to a second provider; error rate peaks at 1.8% instead of 100%. A runaway agent loop is stopped by a per-feature daily token budget at 03:00, alerting instead of billing. All figures hypothetical, but the shape — routing plus caching plus budgets — is the standard win.

Governance features complete the gateway: per-team API keys with scoped model access, prompt/response logging policies that differ by data classification, and shadow routing that mirrors a slice of traffic to a candidate model for comparison without user impact. Version routing rules like code, with review and rollback, because a routing change is a behaviour change. Dashboards should show quality guardrails beside cost so savings that degrade outcomes are visible immediately.

## Comparisons & trade-offs
| Pattern | Benefit | Cost/risk |
|---|---|---|
| Static task routing | Predictable, easy to eval | Misses per-request difficulty variation |
| Confidence cascade | Best cost-quality frontier | Router errors; two models to maintain |
| Multi-provider fallback | Availability, price leverage | Behaviour differences between providers |
| Semantic cache | Large savings on repeated intents | Stale/wrong hits, permission leakage if keyed badly |
| Exact cache | Safe for deterministic calls | Low hit rate on free-form chat |

## Failure modes & traps
Retrying non-idempotent tool calls and double-charging or double-booking. Fallback to a model without tool/schema support, producing plausible garbage. Semantic cache keyed without tenant/permissions, leaking one user's answer to another. No overall deadline, so retries stack latency beyond user patience while still billing. Logging full prompts with PII into gateway analytics. Routing on a difficulty classifier that was never evaluated, sending hard cases to the weak model. Single gateway as unmonitored point of failure with no bypass plan.

## Interview follow-ups
**Q: How do you choose routing thresholds?** A: Offline evaluation of router accuracy and cascade quality/cost across thresholds on the golden set, then shadow mode, then gradual rollout with guardrail metrics.
**Q: When is semantic caching unsafe?** A: Personalised, permission-dependent, time-sensitive or number-sensitive answers; mitigate with intent allowlists, tenant-scoped keys, TTLs and similarity thresholds validated on labelled pairs.
**Q: How do circuit breakers and retries interact?** A: Retries handle transient errors per request; breakers stop hammering a failing provider and trigger fallback; both bounded by an overall deadline and retry budget.
**Q: What must fallback models guarantee?** A: Same interface contract — context, tools, structured output, safety behaviour — verified by contract tests in CI.
**Q: How do you attribute cost?** A: Gateway tags every request with team/feature/user, logs tokens and model, and reports cost per successful task per feature.

## Cheat sheet
- Gateway = auth, budgets, policy, cache, routing, fallback, logging in one plane.
- Cascade: small model + confidence threshold + frontier escalation.
- Backoff with jitter, max attempts, overall deadline; breakers per provider/model.
- Cache keys include tenant + permissions + model/prompt version; TTL always.
- Contract-test fallbacks; monitor cost per success, not just tokens.
