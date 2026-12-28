---
title: Load testing an LLM endpoint
group: TRACK C — AI Engineering (builder track)
order: 177
---
# Load testing an LLM endpoint

## Definition
Load testing an LLM endpoint measures latency, throughput, and error behaviour under controlled concurrent demand with realistic prompt and output lengths. Unlike stateless APIs, LLM endpoints degrade non-linearly: batching, KV-cache pressure, and queueing mean doubling concurrency can triple tail latency. The goal is finding capacity at your latency SLO — maximum sustained tokens/sec or requests/sec before p95 breaches target — plus failure behaviour beyond it.

## Intuition
Testing an LLM endpoint with one request at a time is like judging a bridge by walking across it alone. The interesting behaviour appears under load: queues form, batches swell, memory fills, and the system either degrades gracefully or falls off a cliff. Load testing finds the cliff in staging so production traffic does not find it for you during a launch.

## How it works / Formal theory
Design the workload from production traces: distributions of input tokens, output tokens, concurrency pattern (steady, ramp, spike), and streaming versus non-streaming. Use open-loop generation (fixed arrival rate) to expose queueing; closed-loop (fixed virtual users) hides it by slowing arrivals as latency grows — the coordinated omission problem. Ramp stepwise, holding each level to steady state, and record:

```text
per level: offered RPS, completed RPS, p50/p95/p99 TTFT and total,
           output tokens/sec, queue depth, error/timeout rate,
           GPU utilisation, KV-cache utilisation, batch size
capacity = highest level where p95 TTFT <= SLO and errors < 0.1%
```

Include soak testing (hours at expected peak) for memory leaks and thermal throttling, and spike tests for autoscaling behaviour. Test the whole path — gateway, auth, rate limits — not just the engine, and test with cache-cold and cache-warm prompts separately.

## Diagram

```text
  load generator: ramp RPS, realistic prompt/output mix
        |
        v
  [LLM endpoint] --> measure TTFT, inter-token latency, tok/s,
        |            error rate, queue depth per load level
        v
  capacity = highest load with p95 TTFT <= SLO and errors < 0.1%
  beyond knee: queueing explodes latency before throughput rises
```

## Worked example
Hypothetical: an endpoint SLO of p95 TTFT under 1.5 s. Single-request TTFT was 280 ms. Ramp test with production-like lengths (median 900 input, 250 output tokens): at 20 RPS p95 TTFT 640 ms; 35 RPS, 1.2 s; 45 RPS, 2.9 s with queue depth growing unboundedly and KV utilisation at 97% — the cliff. Capacity per replica ≈ 38 RPS at SLO. Peak forecast 110 RPS implied 3 replicas plus headroom, so 4 — a number no single-request benchmark could have produced. A spike test also showed autoscaling lag of 6 minutes, prompting warm minimum capacity.

## Comparisons & trade-offs
| Test type | Reveals | Misses |
|---|---|---|
| Single-request benchmark | Best-case latency | Queueing, batching effects |
| Closed-loop (fixed users) | Behaviour at set concurrency | True arrival-rate capacity |
| Open-loop ramp | Capacity at SLO, cliff location | Long-duration leaks |
| Soak (hours at peak) | Leaks, throttling, drift | Spike response |
| Spike/burst | Autoscaling, backpressure | Steady-state economics |

## Failure modes & traps
Synthetic prompts far shorter than production, flattering capacity severalfold. Fixed output lengths hiding variance; a few 4k-token generations stall batches. Testing only the engine, missing gateway timeouts shorter than generation time. Coordinated omission from closed-loop tools reporting healthy latencies while queues explode. No warm-up period, mixing model-load and cache-cold effects into results. Load generators themselves saturating (CPU, connections) and becoming the bottleneck. Testing in a quiet staging environment whose GPU or network differs from production. And no error budget: discovering the cliff but not testing that overload produces clean 429s instead of cascading timeouts.

## Interview follow-ups
**Q: Why open-loop?** A: Fixed arrival rate exposes queueing; closed-loop generators back off as latency rises, hiding overload — coordinated omission.
**Q: Capacity definition?** A: Highest sustained load meeting latency SLO and error budget, with headroom — not peak tokens/sec.
**Q: What workload parameters matter most?** A: Input/output token distributions, concurrency pattern, streaming, cache state — drawn from production traces.
**Q: Signs of the cliff?** A: Queue depth growing unboundedly, p95 TTFT inflecting sharply, KV utilisation near 100%, rising preemptions/errors.
**Q: Beyond capacity behaviour?** A: Backpressure: bounded queues, 429s with retry guidance, load shedding by priority — tested, not hoped.

## Implementation notes
Build a replayable workload from sampled production requests, scrubbed of PII, preserving length distributions and task mix. Automate ramps in CI for engine or model changes, with capacity regression alerts. Test streaming endpoints by time-to-first-token and inter-token latency, not just total time. Include dependency failures during load — a slow vector database or tool API changes endpoint behaviour under concurrency. Record cost per 1k tasks at each load level; the cheapest operating point is usually below maximum throughput. Validate autoscaling signals (queue depth beats GPU utilisation for LLM workloads) and warm-pool sizing against measured scale-up lag. Share results as a capacity model — replicas needed per traffic forecast — that product and finance can plan against. Re-run after quantisation, engine upgrades, or prompt changes that alter token lengths; capacity is a property of the whole configuration.

Report load-test results as a capacity curve, not a single number: latency percentiles and error rates at each offered load, with the SLO crossing marked. That curve lets product and finance trade headroom against cost with eyes open. Repeat tests after changes that alter token economics — prompt growth, new tools, reasoning modes, quantisation — because capacity is a property of the whole configuration. Finally, include failure injection during load: kill a replica at peak and verify latency and errors stay within budget, since capacity that evaporates when one node dies was never really capacity for a production service.

## Deep dive — derivations, edge cases and decision rules

Queueing theory explains the cliff. Model a replica as a server with mean service time $1/\mu$ and arrival rate $\lambda$; utilisation is $\rho = \lambda/\mu$. Even in the simplest M/M/1 model, mean waiting time grows as $\rho/(1-\rho)$ times service time, so latency does not degrade linearly — it explodes as $\rho \to 1$. LLM serving softens this with batching, which raises $\mu$ with concurrency, but KV-cache limits cap batch size, after which the same divergence returns. This is why capacity must be defined at a latency SLO with headroom: running at $\rho = 0.95$ leaves almost no room for arrival bursts, and tail latency is dominated by queueing, not generation.

$$W_q \approx \frac{\rho}{1-\rho} \cdot \frac{1}{\mu}, \qquad \rho = \frac{\lambda}{\mu}, \qquad L = \lambda W \;\; \text{(Little's Law)}$$

Coordinated omission is the measurement counterpart. A closed-loop generator with $N$ virtual users offers load $\lambda \approx N/W$; when latency $W$ doubles, offered load halves automatically, so the test reports stable latency at a load the system chose, not the load production will impose. Open-loop generation fixes $\lambda$ independently of completions, exposing queue growth. Any load tool must also timestamp from intended send time, not actual send time, or client-side queueing hides the same effect.

Hypothetical worked example: a replica completes a mean request in 2.0 s at low load, so $\mu = 0.5$ requests/s per sequence slot; with effective batching it sustains 40 RPS at p95 TTFT within SLO. Offered load rises to 48 RPS during a launch, 20% over capacity. The queue then grows at $48 - 40 = 8$ requests/s; after 5 minutes, 2,400 requests are queued and a new arrival waits roughly $2400/40 = 60$ s before service — timeouts cascade and retries add load. Sensitivity: at 38 RPS ($\rho = 0.95$ of the 40 RPS knee), the M/M/1 factor $\rho/(1-\rho) = 19$ warns that burst absorption is minimal; at 30 RPS ($\rho = 0.75$) the factor is 3, giving far calmer tails for a 25% capacity sacrifice. If output lengths double, $\mu$ roughly halves and the knee moves to about 20 RPS, so a prompt or product change can halve capacity without any code change.

Edge cases: load generators saturate on CPU, sockets or TLS before the endpoint does, producing false cliffs. Cache-warm tests overstate capacity versus cold-start production after deploys. A small fraction of very long generations stalls batch slots and dominates p99 while medians look fine. Gateway timeouts shorter than generation time convert slow successes into errors and retries. Autoscaling on GPU utilisation reacts late because utilisation saturates before queue depth signals distress.

Decision rules: (1) Use open-loop ramps with production token-length distributions; hold each step at least 5–10 minutes to reach steady state. (2) Define capacity as the highest offered load with p95 TTFT within SLO, errors below 0.1%, and queue depth stable, then plan production at no more than 70–80% of that knee. (3) Always test beyond capacity to verify bounded queues and clean 429 shedding rather than cascading timeouts. (4) Soak at expected peak for at least 2 hours before launches; watch memory, preemptions and thermal throttling. (5) Re-run the full ramp after model, quantisation, engine or prompt changes that shift token lengths by more than about 10%.

Workload realism is the highest-leverage choice in the whole exercise. Token-length distributions should be sampled from production traces including the long tail, because a test built on median lengths can overstate capacity severalfold. Task mix matters too: reasoning-heavy prompts, tool calls and structured outputs exercise different engine paths. Where production traces are unavailable, construct a synthetic mix deliberately pessimistic — longer prompts, longer outputs, burstier arrivals than expected — so that surprises in production are pleasant. A load test that flatters the system is worse than none, because it converts uncertainty into false confidence.

### Sources
- [Grafana k6 documentation](https://grafana.com/docs/k6/latest/)
- [vLLM documentation](https://docs.vllm.ai/en/latest/)

## Cheat sheet
- Open-loop ramp, production-like token distributions, steady-state holds.
- Capacity = max load at p95 SLO with error budget, plus headroom.
- Watch queue depth, KV utilisation, TTFT percentiles for the cliff.
- Soak for leaks, spike for autoscaling, overload for backpressure.
- Closed-loop tests hide queueing — coordinated omission.
