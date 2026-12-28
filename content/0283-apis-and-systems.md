---
title: APIs and systems
group: Latest — Dec 2026 update
order: 283
---
# APIs and systems

> L8. Software & data foundations for AI engineering

## Definition
APIs and systems fluency covers designing and consuming the interfaces AI products depend on: REST and webhooks, authentication and OAuth, rate limits, retries with backoff, idempotency, queues and background jobs. Model calls are slow, expensive, rate-limited and occasionally failing network operations, so classic distributed-systems discipline — deadlines, retries, queues, exactly-once illusions — decides whether an AI feature is reliable.

## Intuition
Calling a model API is not calling a function; it is sending work across a network to a busy, metered service that sometimes says "too many requests" or disappears mid-answer. Systems thinking means assuming failure and duplication: requests will be retried, webhooks will arrive twice or out of order, and downstream systems will be slower than you hope. Design so that the inevitable mess produces correct outcomes anyway.

## How it works
REST design: resource-oriented URLs, correct status codes, versioning, pagination, consistent error envelopes with machine-readable codes, and OpenAPI schemas that double as tool definitions for agents. Auth: API keys for service-to-service, OAuth 2.0 flows for user-delegated access (authorization code with PKCE for apps, client credentials for services), short-lived tokens with scopes, secrets in a manager. Rate limits: respect provider quotas with client-side token buckets, queue smoothing, and honour Retry-After headers; expose your own limits per tenant to protect budgets. Retries: only on retryable failures (timeouts, 429, 5xx), exponential backoff with jitter, capped attempts, overall deadline; never blindly retry non-idempotent operations. Idempotency: clients send idempotency keys; servers store key + result so duplicate requests return the original outcome instead of double-charging or double-booking. Webhooks: verify signatures, respond fast and process asynchronously, expect duplicates and reordering, reconcile with polling for critical state. Queues/background jobs: decouple slow AI work (document processing, batch generation) from request paths; workers with visibility timeouts, dead-letter queues, progress reporting, and exactly-once approximated by idempotent consumers.

```
backoff(attempt) = min(cap, base * 2^attempt) + random_jitter
retry only if: error in {timeout, 429, 5xx} AND attempts < max AND deadline remains
idempotency: store(key, request_hash, response) -> replay returns stored response
```

Streaming APIs (SSE) for token output need heartbeat, disconnect detection and resumability decisions. Observability: trace IDs propagated across services, latency/error metrics per dependency, alerts on saturation.

## Diagram

```text
  APIs & systems:
  client --> [API: auth, idempotency keys, rate limits, versioning]
        --> [queue for long work] --> [workers] --> [store]
  streaming (SSE) for tokens/progress; webhooks for completion;
  design errors clients can act on; paginate; never break v1
```

## Worked example (hypothetical)
Hypothetical: a claims-intake product calls a document-AI API per upload and a payment API for settlements. Launch incidents: duplicate settlement when a client retries after a timeout; provider 429s during morning peak cascading into user-facing errors; webhook for document completion arriving before the upload record commits. Fixes: idempotency keys on settlement with stored responses; client-side rate limiter plus queue smoothing document jobs over minutes instead of bursting; webhook handler verifies signature, enqueues, returns 200 immediately, and the worker reconciles state idempotently; retries bounded by a 30-second deadline with jitter; dead-letter queue with alerting for poison documents. Error rate falls from 4% to 0.2% hypothetically, and finance stops seeing duplicate payments — the outcome that actually mattered.

API evolution discipline protects consumers: additive changes by default, deprecation windows with usage telemetry, contract tests in consumer CI, and changelogs that state behavioural changes honestly. For agent-facing APIs, error messages and schemas are user interface for models — clear, consistent errors measurably improve agent recovery. Rate-limit and quota headers should tell clients exactly how to behave instead of forcing guesswork.

## Comparisons & trade-offs
| Pattern | Solves | Watch out |
|---|---|---|
| Sync request/response | Simplicity, immediate answer | Timeouts on slow AI work |
| Queue + workers | Bursts, slow jobs, retries | Progress UX, ordering, DLQ operations |
| Webhooks | Event notification without polling | Duplicates, ordering, signature verification |
| Polling | Simplicity, reconciliation | Latency, wasted calls |
| Streaming (SSE) | Perceived latency for generation | Disconnects, proxy buffering |
| Idempotency keys | Safe retries | Storage, key scoping/expiry design |

## Failure modes & traps
Retrying payments/bookings without idempotency. No deadlines, so retries multiply latency and cost during outages (retry storms). Treating webhook delivery as guaranteed and ordered. API keys in client-side code or mobile apps. Ignoring Retry-After and getting throttled harder. Unbounded queues hiding overload until memory or staleness explodes. Error responses that leak stack traces or provider internals. Versioning by breaking existing clients.

## Interview follow-ups
**Q: How do you make a payment call safely retryable?** A: Idempotency key per logical operation, server stores outcome, duplicates replay stored response; reconcile ambiguous states by querying status.
**Q: 429 from your model provider — now what?** A: Backoff with jitter honouring Retry-After, client-side rate limiting, queue smoothing, fallback provider/model, budget-aware degradation.
**Q: Webhooks vs polling?** A: Webhooks for timeliness with signature checks and async processing; polling as reconciliation for critical state; design for duplicates either way.
**Q: OAuth vs API keys?** A: Keys for trusted service-to-service; OAuth scoped short-lived tokens when acting for users or third parties, with least-privilege scopes.
**Q: When do you queue AI work?** A: When latency exceeds request budgets, bursts exceed quotas, or work must survive restarts; add progress, DLQ and idempotent workers.

## Deep dive — derivations, edge cases and decision rules

### Retry mathematics and the amplification trap

Retries convert a per-attempt failure probability into a system-level load multiplier. If each attempt fails independently with probability $f$ and clients retry up to $k$ times, expected attempts per logical request are:

$$
\mathbb{E}[\text{attempts}] = \sum_{i=0}^{k} f^i = \frac{1 - f^{k+1}}{1 - f}
$$

At $f = 0.1$ and $k = 3$, that is a benign 1.11. The trap is that failures are not independent during an outage: $f$ approaches 1 for everyone simultaneously, attempts per request approach $k+1$, and the recovering service is hit with four times normal load the moment it returns — often knocking it over again. Jitter decorrelates the retry instants, backoff spreads them over time, and a retry budget (for example, retries capped at 10% of requests in a rolling window) bounds total amplification even when every client behaves "correctly". Deadlines complete the picture: a request with a 10-second budget should not start a third attempt at second nine. Idempotency keys are what make any of this safe for writes; without them, the client cannot distinguish "request failed" from "response lost", and retrying risks duplicating the side effect.

### Quantified scenario: a summarisation API at peak

Suppose a product sends 1,200 requests per minute to a model provider with a quota of 1,500 per minute. Morning peak pushes demand to 1,800 per minute for twenty minutes. Without smoothing, 300 requests per minute receive 429s; if clients retry three times with short backoff, offered load climbs toward $1800 + 3 \times 300 = 2{,}700$ attempts per minute against the same quota, and successful throughput can actually fall as quota is consumed by retries of already-doomed requests. Sensitivity: insert a queue that smooths the burst over the following half hour — the backlog is $300 \times 20 = 6{,}000$ requests, draining at the 300-per-minute headroom takes 20 minutes, acceptable for asynchronous summarisation but not for interactive chat. Vary the quota instead: negotiating it to 2,400 per minute removes the incident entirely but costs money year-round for a twenty-minute peak. Vary request size: batching short documents two-per-call halves request count while barely changing token volume, solving a requests-per-minute limit but not a tokens-per-minute one. Knowing which quota binds is the whole diagnosis.

### Edge cases in the seams

Webhooks arrive duplicated, reordered and occasionally not at all; a handler that assumes exactly-once ordered delivery will corrupt state eventually. Signature verification must use constant-time comparison and reject stale timestamps, or replay attacks walk in. Pagination over a mutating collection skips or repeats items unless cursor-based on a stable key. OAuth tokens expire mid-batch, so long jobs need refresh handling rather than failing at minute fifty-nine. Streaming connections die silently behind proxies that buffer or time out idle sockets; heartbeats and resumable event IDs are the countermeasure. Error envelopes that differ per endpoint force every client — including agent tools — to guess, and models guess badly.

### Decision rules

If an operation has side effects and clients may retry, then require idempotency keys with stored outcomes before launch. If retry volume exceeds about 10% of total requests in any five-minute window, then shed retries and surface errors instead of amplifying an outage. If a provider returns 429, then honour Retry-After, apply client-side token-bucket limiting, and queue or degrade rather than retrying immediately. If work takes longer than roughly ten seconds or bursts beyond quota, then move it behind a queue with progress reporting and a dead-letter path. If a webhook can change state, then verify its signature, deduplicate by event ID, process asynchronously and reconcile critical state by polling. If an API change is not purely additive, then version it and run contract tests with consumers before deprecating anything.

### Sources

- RFC 9110: HTTP Semantics — https://www.rfc-editor.org/rfc/rfc9110
- OpenAPI Specification — https://spec.openapis.org/oas/latest.html

## Cheat sheet
- Every network call: timeout, deadline, bounded retries with jitter.
- Retry only retryable errors; idempotency keys for side effects.
- Honour rate limits client-side; smooth bursts with queues.
- Webhooks: verify signature, ack fast, process async, expect duplicates.
- Scoped short-lived tokens; secrets in a manager; trace IDs everywhere.
