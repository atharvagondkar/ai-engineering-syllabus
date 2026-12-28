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

## Deep dive — derivations, edge cases and decision rules

### The cascade arithmetic

A confidence cascade is worth building only when its expected cost beats always calling the strong model, after paying for the router and for escalations. Let the small model cost $c_s$ per request, the large model $c_L$, the router $c_r$, and let $p$ be the fraction escalated. Expected cost per request is:

$$
\mathbb{E}[c] = c_r + c_s + p \cdot c_L, \qquad \text{worthwhile iff } p < 1 - \frac{c_r + c_s}{c_L}
$$

Quality has a parallel expression: if the small model is right on the requests it keeps with probability $q_s$ and the large model with $q_L$ on escalated ones, blended quality is $(1-p) q_s + p q_L$, but only if escalation actually correlates with difficulty. A router that escalates randomly gets the cost of the cascade with quality no better than the weighted average, which is why router quality is measured as the area under the cost–quality curve swept over thresholds, not as a single accuracy number. Latency also compounds: escalated requests pay router plus small-model plus large-model time serially, so the p95 of a cascade can exceed the p95 of calling the large model directly even while the median improves. Speculative routing — starting the large model in parallel and cancelling if the small one answers confidently — trades wasted spend for tail latency.

### Worked numbers: a support copilot, then a sensitivity check

Imagine 400,000 requests per month where the frontier model costs \$0.030 per request and a small model costs \$0.002, with a classifier router at \$0.0004. Always-frontier costs \$12,000 monthly. With escalation fraction $p = 0.25$, cascade cost is $400{,}000 \times (0.0004 + 0.002 + 0.25 \times 0.030) = \$3{,}960$, a 67% saving. Now vary one input: suppose a product launch shifts traffic toward harder questions and $p$ rises to 0.55. Cost becomes $400{,}000 \times 0.0189 = \$7{,}560$; savings shrink to 37% but the design still wins. The break-even from the inequality is $p < 1 - 0.0024/0.030 = 0.92$, so cost alone almost never kills a cascade — quality does. If instead the small model's price falls to \$0.0008 while escalation stays at 0.25, monthly cost drops only to \$3,480, because the escalated quarter dominates spend. The sensitivity conclusion: negotiate and optimise the large-model leg and the escalation rate first; shaving the small model further is nearly pointless.

### Failure modes specific to the control plane

Gateways fail in ways applications do not. A semantic cache keyed without the prompt-template version serves answers generated by last month's instructions. Retry policies multiply load during a provider outage: three retries with no jitter across thousands of clients synchronise into a self-inflicted thundering herd precisely when the provider is weakest. Fallback models with shorter context windows silently truncate long conversations, producing confident answers missing the crucial early message. Budget enforcement that checks spend only every minute lets a looping agent burn the gap. And a gateway that logs full request bodies for debugging becomes the single most sensitive datastore in the company, often with weaker access control than the systems it fronts.

### Decision rules

If measured escalation exceeds 60% on representative traffic, then skip the cascade and route statically by task type; the router is not finding easy work. If p95 latency matters more than unit cost, then cap cascade depth at one escalation and set the small model's timeout below 800 ms so failure escalates quickly. If a fallback model lacks any capability the primary used — tools, schema mode, context length, vision — then fail the request visibly rather than degrading silently. If semantic-cache similarity threshold cannot be validated on at least a few hundred labelled near-duplicate pairs including negations and number changes, then restrict caching to exact matches. If a team's daily spend crosses 80% of budget before noon, then alert and shed to the cheaper model automatically instead of waiting for a human. If provider error rate exceeds 20% over a rolling minute, then open the circuit breaker and shift traffic; half-open with a single probe request after 30 seconds.

### Sources

- FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance — https://arxiv.org/abs/2305.05176
- RouteLLM: Learning to Route LLMs with Preference Data — https://arxiv.org/abs/2406.18665

## Cheat sheet
- Gateway = auth, budgets, policy, cache, routing, fallback, logging in one plane.
- Cascade: small model + confidence threshold + frontier escalation.
- Backoff with jitter, max attempts, overall deadline; breakers per provider/model.
- Cache keys include tenant + permissions + model/prompt version; TTL always.
- Contract-test fallbacks; monitor cost per success, not just tokens.
