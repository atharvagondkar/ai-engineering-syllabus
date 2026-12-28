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

## Deep dive — derivations, edge cases and decision rules

A gateway is a policy-enforcement point whose routing decision can be modelled as constrained optimisation. For request $x$, candidate model $m$ has expected quality $q_m(x)$, latency $\ell_m$, and unit prices for input and output tokens. Choose the cheapest candidate satisfying quality, residency and latency constraints, with a penalty for failure probability $f_m$ and fallback cost $c_f$:

$$m^*=\arg\min_m \left[p^{in}_m n_{in}+p^{out}_m n_{out}+f_m c_f\right]\quad\text{s.t. }q_m(x)\ge q_{\min},\ \ell_m\le \ell_{\max}$$

This derivation exposes why static routing tables decay: $q_m(x)$ varies by task slice, prices change, and provider failure is correlated with load. Rate limiting needs two token buckets, requests and tokens, because one request can consume 100 times another's tokens. A bucket with refill $r$ and burst $b$ admits traffic when tokens are available; metering only requests invites giant-context abuse, while metering only tokens can still exhaust connection concurrency. Cache keys must include model version, messages, tools, temperature and tenant-relevant context. Semantic caching replaces equality with embedding distance $d(x,x')<\tau$, trading hit rate against wrong-answer probability, which rises sharply as $\tau$ loosens and when answers are personalised or time-sensitive.

**Second worked example (hypothetical).** A gateway handles 1 million requests/month, averaging 2,000 input and 400 output tokens. Frontier prices are hypothetically \$5 and \$15 per million input/output tokens, so one request costs $0.002(5)+0.0004(15)=\$0.016$, or \$16,000/month. Routing 70% to a small model at one-tenth prices gives $0.3(16{,}000)+0.7(1{,}600)=\$5{,}920$. Sensitivity: if router accuracy falls so 10 percentage points of hard requests go to the small model and half need frontier retry, extra cost is $100{,}000\times0.5\times\$0.016=\$800$, still far below baseline, but quality—not cost—may breach the constraint. If exact-cache hit rate is 18% on routed traffic, spend falls to about $5{,}920\times0.82=\$4{,}854$, assuming cache reads are free. If output length doubles, frontier cost per request rises to \$0.022 and routing savings grow in absolute terms, so output caps can matter more than provider discounts.

Edge cases include fallback loops between gateways, retries multiplying rate-limit consumption, cache poisoning through shared keys across tenants, and alias changes silently altering refusal behaviour. Streaming complicates fallback: once tokens reach the user, switching providers creates incoherent continuations. Logging prompts for debugging can capture secrets and regulated data, while logging too little prevents incident reconstruction. Budget enforcement based on estimated output tokens can reject legitimate long answers or admit bursts that settle far above estimate. Regional routing for data residency may conflict with fallback during a regional outage; that conflict must be decided before the outage.

Decision rules: route by measured slice quality, not prompt length alone; escalate when classifier confidence is low or stakes are high. Set per-key request, token and concurrency limits, plus spend-velocity alerts at 50%, 80% and 100% of budget. Enable exact caching only for deterministic, non-personalised requests; require similarity thresholds, short TTLs and explicit exclusion tags for semantic caching. Version aliases, canary at 1–5% of traffic, and compare quality, latency and refusal rates before promotion. Cap fallback at two providers within one overall deadline, and never fall back across a residency boundary without pre-approved policy. If gateway overhead exceeds roughly 20–50 ms p95 or it lacks multi-zone redundancy, its control benefits may be outweighed by added failure risk.

Capacity planning should model gateway throughput in tokens per second and concurrent streams, not only requests per second, because long generations hold connections and memory. Load shedding needs priority classes: interactive user traffic should survive while batch enrichment is delayed, and shed responses should be explicit so clients do not retry aggressively. Cost allocation also needs chargeback rules for shared prompts, retries caused by provider failures and cache hits, otherwise teams optimise against distorted prices. Provider abstraction should normalise errors, usage fields and finish reasons while preserving provider-specific metadata for debugging; over-normalisation hides signals such as safety blocks or cached-token counts. Evaluate routing with shadow traffic before enforcement: log which model would have been chosen, compare sampled quality, and estimate savings without user impact. Review route distribution weekly for drift, because a prompt change that lengthens inputs can silently move traffic into a more expensive tier. The gateway itself needs tracing IDs propagated to providers where possible, so a user complaint can be reconstructed across application, gateway and model call without storing full prompt content by default.

### Sources
- [RFC 6585: Additional HTTP Status Codes, including 429](https://datatracker.ietf.org/doc/html/rfc6585)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)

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
