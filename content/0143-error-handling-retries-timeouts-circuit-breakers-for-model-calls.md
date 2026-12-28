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

## Deep dive — derivations, edge cases and decision rules

Retries are useful only when failure is transient and attempts are not perfectly correlated. If each attempt fails independently with probability $p$, success within $k$ retries is $1-p^{k+1}$. At $p=0.2$, two retries raise success from 80% to $1-0.2^3=99.2\%$. During a provider outage, however, $p\approx1$ conditional on the first failure, so extra attempts mostly add load and latency. Full-jitter backoff chooses delay uniformly below an exponential ceiling:

$$d_i\sim U\left(0,\min(d_{\max},d_0 2^i)\right),\qquad E[d_i]=\tfrac12\min(d_{\max},d_0 2^i)$$

Jitter decorrelates clients that failed together; without it, deterministic backoff recreates the spike at each boundary. Deadlines should be budgeted backwards: reserve time for fallback and response rendering, then allow a retry only if remaining time exceeds expected attempt latency plus jitter. Circuit breakers estimate failure rate over a rolling window and open when evidence is strong enough; too small a window causes false opens, too large a window delays protection. Half-open probes should be few and representative, because a single success during partial recovery does not prove capacity for full traffic.

**Second worked example (hypothetical).** A service sends 1,000 requests/minute. A provider incident makes 30% return 503 for ten minutes. Immediate retry up to three times, with the same 30% failure each attempt, multiplies offered load by $1+0.3+0.09+0.027=1.417$, i.e. about 1,417 requests/minute, potentially worsening queueing. With at most two retries and full jitter, multiplier is $1.39$ in count but spread over time; if a breaker opens after one minute and sends 80% to fallback, primary load falls to roughly 200/minute plus probes. Sensitivity: if failure probability is 80%, three retries multiply load by $1+0.8+0.64+0.512=2.952$, nearly tripling pressure, while ultimate success is only $1-0.8^4=59\%$. That asymmetry is the quantitative case for breakers. If fallback capacity is only 400/minute, opening fully merely moves overload, so shed low-priority traffic or queue it instead.

Edge cases include 429 responses whose `Retry-After` exceeds the user deadline, streams that fail after partial tool calls, and timeouts where the provider completed generation and billed it despite the client disconnecting. Retrying a non-idempotent agent step can duplicate emails, payments or database writes even when the model call itself is repeatable. Clock skew can make deadline propagation reject valid work. A breaker keyed only by provider may open for one bad model or region and block healthy routes; keying too finely leaves too few samples. Content refusals, schema-validation failures and truncation need prompt or parameter changes, not identical retries, although a bounded repair attempt with the validation error can help.

Decision rules: retry 429, selected 5xx and connection failures; never retry 400/401/403 unchanged. Use two or three retries maximum for interactive calls, honour `Retry-After`, and stop when the deadline cannot fit another attempt. Set connect, first-token, inter-token and total timeouts from p99 stage latencies plus margin, not from averages. Open a breaker after, for example, at least 20 calls with over 50% failures in one minute; cool down 30–60 seconds, then admit a small probe fraction. Retry at one architectural layer only, with idempotency keys for side effects. Predefine degradation—fallback model, cached answer, smaller context, queue, or honest error—by feature criticality.

Retry policy should also account for cost and quota, not only latency: each attempt may consume tokens, rate-limit allowance and provider capacity, so budgets belong in the same dashboard as error rates. Idempotency keys must be generated before the first attempt and reused across retries, with server-side deduplication windows longer than the maximum retry horizon. For streaming, decide whether partial output is shown, discarded or resumed; silently restarting can repeat text, while continuing after a gap can omit a critical qualifier. Health signals should distinguish provider-wide failure from a bad deployment, expired key or malformed prompt introduced by one feature, otherwise the breaker punishes healthy traffic. Chaos tests should include slow success, not only errors, because latency faults trigger timeouts, queue buildup and breaker behaviour differently. After an incident, review attempt counts, breaker open duration, fallback quality and deadline expiries together; tuning one threshold in isolation often moves failure elsewhere. Document which errors page a human immediately—auth failures and sustained breaker opens—versus those handled automatically, so resilience machinery does not become a way to hide a broken integration for days.

### Sources
- [RFC 9110: HTTP Semantics](https://datatracker.ietf.org/doc/html/rfc9110)
- [AWS Architecture Blog: Exponential Backoff and Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)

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
