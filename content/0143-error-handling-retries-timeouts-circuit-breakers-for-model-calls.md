---
title: Error handling, retries, timeouts, circuit breakers for model calls
group: TRACK C — AI Engineering (builder track)
order: 143
---
# Error handling, retries, timeouts, circuit breakers for model calls

> C4. LLM application engineering [P1/L3]

## Definition
Error handling for model calls is the discipline of classifying failures from LLM APIs — rate limits, timeouts, server errors, invalid requests, content refusals, truncated outputs — and responding appropriately: retrying transient failures with backoff, failing fast on permanent ones, bounding total latency with timeouts and deadlines, and using circuit breakers to stop calling a failing provider while it recovers.

## Intuition
Model APIs fail in ways ordinary APIs do not: generation takes seconds, partial streams die mid-answer, rate limits are token-based, and a “successful” response can still be unusable — truncated, refused, or malformed. Naive retry logic turns a provider slowdown into a self-inflicted denial-of-service as every client retries simultaneously. Resilience here means deciding, per failure type, whether waiting, retrying, falling back, or degrading gracefully serves the user.

## How it works / Formal theory
Classify errors: 400 invalid request (fix, never retry unchanged), 401/403 auth (alert, no retry), 429 rate limit (back off, respect Retry-After), 5xx provider errors (retry with backoff), timeouts (retry only if deadline budget remains), refusals and truncation (handle as content outcomes, not transport errors). Exponential backoff with full jitter spreads retries:
```
sleep = random(0, min(cap, base × 2^attempt))   ;  base ≈ 0.5s, cap ≈ 30s
```
Timeouts are layered: connection, time-to-first-token, inter-token for streams, and an overall request deadline propagated across retries and fallbacks so total latency stays bounded. Circuit breakers track failure rates; after a threshold (for example 50% failures over 20 requests) the circuit opens, calls fail fast or route to fallback for a cooldown, then half-open probes test recovery. Idempotency matters for tool-executing flows: retrying a model call is usually safe, retrying its side effects is not without idempotency keys. Bulkheads isolate concurrency pools per feature so one slow path cannot starve others.

## Diagram

```text
+-----------------------------------+
| Model call                        |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Error? 400 fix, 429/5xx retry     |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Backoff + jitter, circuit breaker |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Success or graceful degrade       |
+-----------------------------------+
                  |
                `-- fail / no: block, escalate, or roll back
```

## Worked example
Hypothetical: a chat feature sets a 20-second overall deadline. The primary provider begins returning 429s during a traffic spike. Clients honour Retry-After with jittered backoff, the circuit breaker opens after sustained failures, and traffic shifts to a fallback provider with slightly higher latency. p95 response time rises from 4 to 9 seconds but error rate stays under 0.5%, versus a previous incident where immediate retries amplified request volume 4× and took the feature down for an hour. Retry budgets — at most two retries and never beyond the deadline — keep worst-case latency predictable.

## Comparisons & trade-offs
| Mechanism | Strength | Weakness | Guidance |
|---|---|---|---|
| Immediate retry | Simple | Retry storms, worsens overload | Never for 429/5xx at scale |
| Backoff with jitter | Spreads load, respects limits | Adds latency | Default for transient errors |
| Fixed timeout | Bounds waiting | Kills slow-but-valid generations | Set from latency percentiles |
| Overall deadline | Predictable worst case | Requires propagation discipline | Across retries and fallbacks |
| Circuit breaker | Fast failure, protects provider and client | Tuning thresholds, false opens | Pair with fallback route |
| Fallback provider | Continuity during outages | Behaviour differences | Pre-evaluate quality |
| Graceful degradation | User gets something useful | Reduced quality | Cached, smaller model, or queued |

## Failure modes & traps
- **Retrying non-retryable errors:** malformed requests and auth failures loop forever, burning quota.
- **No jitter:** synchronised retries create thundering herds at backoff boundaries.
- **Timeout shorter than generation time** for long outputs, guaranteeing failure on legitimate requests.
- **Retries without budgets:** each layer retries, multiplying calls exponentially across gateway, client, and queue.
- **Treating refusals/truncation as transport errors** and retrying identical prompts expecting different outcomes.
- **Circuit breaker without fallback or alerting:** fast failure into a void while nobody is notified.

## Interview follow-ups
**Q1: Which errors do you retry?** 429s and 5xx and some timeouts, with jittered backoff and a budget; never 400/401 unchanged.
**Q2: How do you set timeouts for streaming?** Separate time-to-first-token and inter-token gaps, plus an overall deadline; a healthy stream keeps producing tokens.
**Q3: Circuit breaker parameters?** Failure-rate threshold over a minimum request volume, cooldown period, half-open probe count — tuned from observed provider behaviour.
**Q4: Retry safety with tool calls?** Model calls can repeat; side-effecting tools need idempotency keys and deduplication.
**Q5: Provider is down for an hour. User experience?** Fallback provider or degraded mode with honest messaging, queued work where possible, and status visibility — decided before the incident.

## Cheat sheet
- Classify first: retry transient, fail fast on permanent, handle refusals as content.
- Exponential backoff with full jitter; honour Retry-After.
- Layered timeouts plus an overall deadline across all attempts.
- Circuit breaker opens on sustained failure; probe half-open to recover.
- Retry budgets at one layer only; idempotency keys for side effects.
- Fallback and degradation paths tested before they are needed.

## Practical checklist
Build a fault-injection test that simulates 429s, 5xxs, slow responses, and mid-stream disconnects against your client, and verify behaviour matches the design. Dashboard error rates by class and provider, retry counts, and circuit-breaker state, with alerts on sustained openings. Review timeout values against current latency percentiles quarterly, since model and provider performance drift. Document the degradation ladder — primary, fallback, reduced feature, queued — so incident decisions are pre-made.

Resilience is a user-experience feature: bounded waiting and honest degradation beat spinning loaders and duplicate side effects.
