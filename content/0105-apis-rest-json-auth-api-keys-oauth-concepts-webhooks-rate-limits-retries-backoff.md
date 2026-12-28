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


## Deep dive — derivations, edge cases and decision rules

Retries are a load multiplier, and the multiplier is derivable. If a request fails transiently with probability $p$ and the client retries up to $r$ times, expected attempts per original request are $1 + p + p^2 + \dots + p^r$, approaching $1/(1-p)$ for generous caps. At $p = 0.1$ that is about 1.11 — harmless. The danger is that $p$ is not constant: failures usually mean the provider is overloaded, so retries raise offered load, which raises $p$, which raises retries — a positive feedback loop whose fixed point can be total collapse, the retry storm. Exponential backoff with jitter breaks the loop by spreading retry instants over time; full jitter, sleeping a uniform random duration in $[0, \min(\text{cap}, \text{base} \cdot 2^n)]$, decorrelates clients that failed together, whereas fixed delays resynchronise them into thundering herds at each backoff step. A client-side token bucket enforces a rate ceiling before the provider must: tokens refill at rate $\rho$ up to burst capacity $B$, so sustained throughput cannot exceed $\rho$ and bursts cannot exceed $B$, letting you stay deliberately under a quota such as 80% of the provider limit and queue or shed the rest on your own terms.

Timeouts compose as budgets, not independent settings. If a user-facing deadline is $D$ and a request path makes sequential calls with timeouts $t_1, t_2, \dots$, then $\sum t_i$ plus local processing must fit inside $D$, or the last call is guaranteed to be abandoned mid-flight after consuming provider quota. Propagating a remaining-deadline value downstream, and refusing to start work that cannot finish within it, converts wasted spend into fast, honest errors.

$$E[\text{attempts}] = \sum_{i=0}^{r} p^i = \frac{1 - p^{r+1}}{1 - p}, \qquad \text{sleep}_n \sim U\!\left(0,\ \min(\text{cap},\ \text{base} \cdot 2^n)\right)$$

Hypothetical sensitivity analysis: a service makes 1,000 model calls per minute against a provider quota of 1,200. Normally $p = 0.02$, so retries add about 20 calls per minute — invisible. During a provider slowdown, latency triples and $p$ rises to 0.4; naive immediate retries with $r = 3$ now generate $1 + 0.4 + 0.16 + 0.064 \approx 1.62$ attempts per request, pushing offered load to about 1,620 per minute, above quota, triggering 429s that clients also retry. With backoff base 0.5 s, cap 8 s, full jitter, and honouring `Retry-After`, the same retries spread over seconds instead of stacking instantly, and a circuit breaker opening after 50% failures over a rolling minute sheds load to a graceful fallback. The sensitivity lesson: retry policy is irrelevant at healthy $p$ and decisive at degraded $p$, so it must be designed and load-tested for the degraded case, not the demo case.

Edge cases: a POST that succeeded server-side but whose response was lost is indistinguishable from one that never arrived — only an idempotency key, stored by the server with the result, makes retrying it safe, and the key must be generated per logical operation, not per attempt, or it dedupes nothing. Webhook receivers face replay and duplication as normal behaviour: signature verification with HMAC over the raw body (not re-serialised JSON, whose key order may differ), timestamp tolerance against replay, and dedupe by event id are all required together. OAuth access tokens expire mid-flight and clocks skew between services, so a 401 should trigger one token refresh and retry, not a failure surfaced to the user; refresh-token rotation means storing the newest token atomically or locking yourself out. Rate-limit headers differ by provider and sometimes report remaining quota for a window that resets at a fixed wall-clock boundary, so client buckets should be tuned from observed 429s, not documentation alone.

Decision rules: retry only 429, 5xx, and network errors, never other 4xx; cap total attempts and total retry elapsed time, whichever ends first; set connect timeout in low seconds, read timeout from the operation's latency distribution (streaming calls need an inter-chunk timeout instead of a total one), and a propagated deadline above both; treat API keys as rotatable secrets with least-privilege scopes, and prefer OAuth delegation whenever acting for a user; and verify webhook signatures before parsing trust into the payload, acknowledge fast, and process asynchronously with idempotent handlers.

### Sources

- IETF RFC 9110, "HTTP Semantics" — https://www.rfc-editor.org/rfc/rfc9110.html
- IETF RFC 6749, "The OAuth 2.0 Authorization Framework" — https://www.rfc-editor.org/rfc/rfc6749.html

## Cheat sheet

- REST: resource URLs, method semantics, status-code families, schema-validated JSON.
- GET/PUT/DELETE idempotent; POST needs idempotency keys for safe retries.
- API key = service identity; OAuth = delegated, scoped, expiring user authorisation.
- Retry 429/5xx/network only, backoff + jitter, caps, honour Retry-After.
- Every call: connect + read timeout, total deadline, circuit breaker for cascades.
- Webhooks: verify signature, ack fast, dedupe, expect disorder.
- Secrets in a manager, never code/URLs/logs; rotate on suspicion.
