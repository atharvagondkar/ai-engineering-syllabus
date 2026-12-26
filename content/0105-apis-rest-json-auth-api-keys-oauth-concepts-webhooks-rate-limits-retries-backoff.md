---
title: APIs (REST, JSON, auth/API keys/OAuth concepts, webhooks, rate limits, retries/backoff, timeouts)
group: TRACK C — AI Engineering (builder track)
order: 105
---
# APIs (REST, JSON, auth/API keys/OAuth concepts, webhooks, rate limits, retries/backoff, timeouts)

> C1. Software engineering foundations [P1/L3]

## Definition

An API is a contract for machine-to-machine communication. REST style organises it around resources addressed by URLs, manipulated with HTTP methods (GET, POST, PUT/PATCH, DELETE), exchanging JSON payloads, with status codes signalling outcomes. Authentication proves who is calling — API keys for service identity, OAuth for delegated user authorisation. Webhooks invert the flow: the provider calls you when events happen. Rate limits, retries with backoff, and timeouts are the resilience discipline that keeps API integration from becoming an outage amplifier. AI engineering is largely API engineering: models, tools, and data sources all sit behind these contracts.

## Intuition

Calling an API is making a promise-bound request to a system you do not control, over a network that fails in creative ways. The happy path — send JSON, receive JSON — is the easy 10%. The engineering is in the other 90%: proving identity without leaking secrets, distinguishing "retry this" from "never retry this," respecting the provider's limits before they enforce them rudely, and timing out so one slow dependency cannot freeze your whole service.

## How it works / Formal theory

REST essentials: resources as nouns (/users/42/orders), methods as verbs with semantics — GET safe and idempotent, PUT/DELETE idempotent, POST generally neither — status codes in families (2xx success, 4xx your fault, 5xx their fault; 401 unauthenticated, 403 unauthorised, 404 not found, 409 conflict, 429 rate limited). JSON payloads validated against schemas on both sides; versioning strategy decided before the first breaking change.

Auth choices: API keys identify a project or service — simple, must be treated as secrets, scoped and rotatable. OAuth 2.0 delegates: a user authorises an application to act on their behalf with scoped, expiring access tokens, without sharing passwords; concepts to hold are authorisation server, scopes, access versus refresh tokens, and least privilege per token.

```text
retry policy: retry only idempotent requests or requests with idempotency keys
              on 429 / 5xx / network errors, with exponential backoff + jitter
delay_n = min(cap, base * 2^n) * random(0.5, 1.5)   # jitter prevents retry storms
timeouts: connect timeout (seconds) + read timeout per operation; total deadline budget
rate limits: respect Retry-After headers; client-side token bucket below provider limit
```

Webhooks require the receiving side to be a good citizen: verify signatures (HMAC) so forged events are rejected, respond fast and process asynchronously, handle duplicate deliveries idempotently because providers retry, and tolerate out-of-order events. Timeouts deserve emphasis: every outbound call gets connect and read timeouts, and a total deadline that propagates — a request that has already waited 9 seconds should not start a fresh 30-second model call.

## Diagram

```text
+----------------------------+
| Client                     |
+----------------------------+
               |
               v
+----------------------------+
| REST/JSON request + auth   |
+----------------------------+
               |
               v
+----------------------------+
| Rate limit check           |
+----------------------------+
               |
               v
+----------------------------+
| Response / webhook         |
+----------------------------+
               |
               v
+----------------------------+
| Retry 429/5xx with backoff |
+----------------------------+
```

## Worked example

Hypothetical: an AI service calls a model API and a CRM API per request. Initially no timeouts, naive immediate retries. During a provider slowdown, requests pile up, retries triple load, threads exhaust, and the service falls over — a self-inflicted cascade. Hardening: 2 s connect / 20 s read timeout on model calls with a 25 s total deadline, retries only on 429/5xx with backoff plus jitter and a 3-attempt cap, idempotency keys on CRM writes, client-side rate limiting at 80% of provider quota, and a circuit breaker opening after sustained failures to fail fast with a graceful message. Hypothetical next provider slowdown: latency rises, some requests degrade gracefully, no cascade, no duplicate CRM records.

## Comparisons & trade-offs

| Mechanism | Purpose | Strength | Trap |
|---|---|---|---|
| API key | Service identity | Simple | Leaked key = full access; scope and rotate |
| OAuth 2.0 | Delegated user authorisation | Scoped, expiring, revocable | Flow complexity; token storage care |
| Polling | Check for changes | Simple, controllable | Wasteful, latent |
| Webhooks | Event notification | Real-time, efficient | Signature, duplicate, ordering handling |
| Retries + backoff + jitter | Survive transient failure | Resilience | Retry storms; duplicating non-idempotent writes |
| Circuit breaker | Fail fast under sustained failure | Prevents cascades | Tuning thresholds; half-open recovery |

## Failure modes & traps

- Retrying non-idempotent POSTs without idempotency keys: duplicate orders, double charges, twin tickets.
- No timeouts: one hung dependency exhausts workers and takes the service down with it.
- Ignoring 429 and Retry-After: hammering a rate-limited provider into a ban; backoff is both polite and faster overall.
- Secrets in code, URLs, or logs: API keys committed to git or printed in traces. Secret manager, redaction, rotation.
- Webhook endpoints without signature verification: anyone can forge "payment succeeded" events.
- Treating all 4xx as retryable: a 400 validation error will fail identically forever; retry only transient classes.

## Interview follow-ups

**Q1. API key versus OAuth — when each?** API keys for service-to-service identity you control; OAuth when acting on a user's behalf with scoped, revocable delegation.

**Q2. How do you retry safely?** Only idempotent operations or with idempotency keys, on 429/5xx/network errors, exponential backoff with jitter, attempt caps, respecting Retry-After.

**Q3. How do you consume webhooks safely?** Verify HMAC signatures, acknowledge fast, process async, dedupe by event id, tolerate out-of-order delivery.

**Q4. What timeouts do you set on a model API call?** Connect timeout in seconds, read timeout matched to operation (streaming-aware), and a total deadline budget propagated across the request.

**Q5. Provider rate-limits you at 100 req/min. Your design?** Client-side token bucket below the limit, queueing with priorities, caching, batching where possible, and graceful degradation under 429s.

## Cheat sheet

- REST: resource URLs, method semantics, status-code families, schema-validated JSON.
- GET/PUT/DELETE idempotent; POST needs idempotency keys for safe retries.
- API key = service identity; OAuth = delegated, scoped, expiring user authorisation.
- Retry 429/5xx/network only, backoff + jitter, caps, honour Retry-After.
- Every call: connect + read timeout, total deadline, circuit breaker for cascades.
- Webhooks: verify signature, ack fast, dedupe, expect disorder.
- Secrets in a manager, never code/URLs/logs; rotate on suspicion.
