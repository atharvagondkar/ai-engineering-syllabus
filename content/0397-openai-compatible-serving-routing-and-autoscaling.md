---
title: OpenAI-compatible serving, routing and autoscaling
group: Latest — Dec 2026 update
order: 397
---
# OpenAI-compatible serving, routing and autoscaling

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

OpenAI-compatible serving exposes chat/completions/embeddings APIs in the de-facto OpenAI request/response format (as `vllm serve` and similar engines do), behind a router/load balancer that distributes requests across replicas, with autoscaling driven by queue depth, latency SLOs and GPU capacity signals rather than CPU utilisation.

## Intuition

Compatibility buys ecosystem: SDKs, agent frameworks and eval tools speak this API, so swapping models or vendors is a base-URL change. The hard part is not the JSON shape; it is routing requests to replicas holding warm prefix caches, shedding load before queues explode, and scaling GPU replicas whose cold start is measured in minutes.

## How it works / Formal theory

The API layer handles auth, rate limits, request validation, streaming (SSE) and usage accounting. Routers can be round-robin, least-queue, or prefix/KV-cache-aware: hash prompt prefixes to replicas likely holding cached blocks, balanced against queue length. Session affinity helps multi-turn cache reuse but risks hot spots.

Autoscaling signals: waiting queue depth and queue time, TTFT/ITL percentiles, running sequences vs capacity, KV utilisation, tokens/s per replica. CPU is nearly irrelevant. Scale-up must anticipate cold start: image pull, weight download/load, compile/graph capture, warmup — often 2–10 minutes for large models unless weights are cached on node-local disk and images pre-pulled.

```text
required_replicas = ceil(peak_token_demand_per_s / goodput_tokens_per_s_per_replica x headroom)
queue_time_budget = TTFT_SLO - prefill_time - network_time
scale_trigger: predicted queue time > budget for N minutes, or queue depth > threshold
```

Admission control protects SLOs: bounded queues, per-tenant concurrency/token quotas, load shedding with 429/503 and retry-after, priority classes for interactive vs batch traffic.

## Diagram

```text
+--------------------------------------------------------------------+
| OpenAI-compatible serving, routing and autoscaling                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. OpenAI-compatible API is the ecosystem interface                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Route for cache warmth with queue guardrails                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Autoscale on queue time and SLO goodput, never CPU              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Cold start is minutes: pre-warm, cache weights, keep a replica  |
| floor                                                              |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: peak 300 requests/s, average 800 prompt + 250 output tokens, replica goodput at SLO is 6,000 output tokens/s with TTFT p95 under 600 ms. Output demand is 75,000 tokens/s, needing ~13 replicas plus headroom → 16. Cold start 4 minutes means autoscaling reacting to queue depth alone breaches TTFT during a 2x traffic spike; mitigation is predictive/pre-warmed capacity for known peaks, minimum replica floor, and shedding batch traffic first. Prefix-aware routing raising cache hit rate from 40% to 70% cuts prefill demand materially, effectively adding replicas for free — measure hit rate by route.

## Comparisons & trade-offs

| Routing/scaling approach | Strength | Weakness | Use when |
|---|---|---|---|
| Round-robin | Simple, even load | Destroys prefix-cache locality | Stateless short prompts |
| Least-queue / latency-aware | Protects TTFT | Ignores cache warmth | Heterogeneous replica load |
| Prefix-cache-aware | Higher hit rate, less prefill | Hot spots, router complexity | Shared system prompts, multi-turn |
| Session affinity | Warm KV/history | Imbalance, failover pain | Stateful chat |
| Queue/SLO autoscaling | Scales on real bottleneck | Cold-start lag | GPU fleets generally |
| CPU-based autoscaling | Familiar | Wrong signal entirely | Never for GPU inference |

## Failure modes & traps

- Compatibility assumed complete: tool-call formats, structured-output fields, logprobs, seed and streaming chunk details differ across engines; contract-test your clients.
- Autoscaling on GPU utilisation: a GPU can be 100% busy while queues breach SLO, or busy with preemption thrash producing little goodput.
- Unbounded queues converting overload into universal timeout instead of fast rejection for some requests.
- Cold-start blindness: scale-out decisions ignoring weight-load/compile minutes.
- Streaming connections held through load balancers with idle timeouts killing long generations.
- Token accounting gaps: usage fields must reconcile for billing/quotas, including cached tokens and reasoning tokens.

## Interview follow-ups

**Q1. Routing strategy for agent traffic?** Model answer: prefix-aware with queue-length guardrails — score replicas by cached-prefix match minus queue penalty; cap affinity to avoid hot spots.

**Q2. Autoscaling signal?** Model answer: queue time/depth plus TTFT SLO burn and per-replica goodput; predictive floor for known peaks given cold-start lag.

**Q3. Overload behaviour?** Model answer: bounded queues, priority shedding (batch first), per-tenant quotas, fast 429 with retry-after; protect interactive SLO goodput.

**Q4. Cold-start reduction?** Model answer: node-local weight cache, pre-pulled images, compile/graph cache in image, warmup requests, minimum warm replicas.

**Q5. Compatibility risks?** Model answer: tool calling, structured outputs, streaming semantics and usage accounting vary; maintain contract tests against the exact engine version.

## Deep dive — derivations, edge cases and decision rules

An OpenAI-compatible surface is a compatibility contract, not a capacity model: identical request JSON can hide wildly different token counts, cache states and sampling costs. Capacity planning must therefore convert requests into token work. By Little's law, mean concurrency equals arrival rate times mean residence time, and residence time for generation is dominated by output tokens divided by per-sequence decode rate, which itself falls as batch grows. Autoscaling on request rate or GPU utilisation alone misses this, because a replica at 100% utilisation may be delivering excellent goodput or may be queueing so deeply that every request misses its latency objective.

$$C=\lambda W,\qquad \lambda_{\mathrm{out}}=\lambda\,\mathbb{E}[T_{\mathrm{out}}],\qquad N_{\mathrm{replicas}}\geq \frac{\lambda_{\mathrm{out}}}{G_{\mathrm{replica}}(SLO)}\times(1+\mathrm{headroom})$$

Here $G_{\mathrm{replica}}(SLO)$ is measured goodput: output tokens per second while meeting TTFT and inter-token latency targets at a representative prompt-length mix. Routing interacts with capacity through prefix cache locality; sending a request to the replica holding its system prompt or conversation prefix converts prefill compute into a cache hit, effectively raising $G$. But affinity routing concentrates load, so the router must balance cache benefit against queue depth, typically with a score combining estimated wait and prefix match length. Streaming responses complicate load balancing because connections are long-lived and a replica can look idle in request count while carrying many active generations.

**Second hypothetical (distinct from the worked example).** Imagine an internal platform at 120 requests/s with mean 1,500 prompt and 400 output tokens, where one replica sustains 4,800 output tokens/s inside SLO. Output demand is 48,000 tokens/s, requiring 10 replicas before headroom, or 13 with 30% headroom. Mean residence time at 35 tokens/s per sequence is about 11.4 s, so Little's law implies roughly 1,370 concurrent generations, a number that surprises teams who sized connection pools for hundreds. Sensitivity: if a product change doubles mean output length to 800 tokens, replica need doubles even though request rate is flat; if prefix-aware routing lifts cache hit rate enough to cut effective prefill by 40%, goodput per replica might rise to about 6,000 tokens/s and replica need falls to 11; if cold start is 6 minutes and traffic can double in 3 minutes, reactive autoscaling mathematically cannot hold SLO without a warm floor.

Edge cases live in protocol semantics. Clients assume streaming chunks, finish reasons, usage accounting and error shapes; a gateway that buffers streams, miscounts cached tokens, or returns a different error code breaks SDK retries and billing reconciliation. Retries are a load amplifier: a client retrying a timed-out generation duplicates token work, and idempotency keys rarely exist for completions, so gateway timeouts must exceed realistic generation time or shed load explicitly. Model name aliasing is another trap, where silently rerouting a pinned model name to a newer checkpoint changes behaviour for every tenant at once. Multi-tenant fairness needs token-based quotas, because one tenant sending 100k-token prompts can starve others while staying under a request-rate limit.

Decision rules with thresholds:

- If autoscaling signals disagree, then scale on queued token work and SLO goodput, not raw GPU utilisation or request count.
- If cold start exceeds the traffic ramp time, then maintain a warm floor or predictive pre-warming for known peaks; reactive scaling alone will breach TTFT.
- If prefix cache hit rate differs by more than about 20 points between routing policies, then adopt cache-aware routing with a queue-depth guardrail.
- If p95 output length is more than 3 times the mean, then capacity-plan on token percentiles and cap max tokens per tenant tier.
- If retry traffic exceeds roughly 5% of generations, then fix timeouts, backoff and load shedding before adding replicas.

### Sources

- [OpenAI API reference](https://platform.openai.com/docs/api-reference)
- [vLLM documentation](https://docs.vllm.ai/)

## Cheat sheet

- OpenAI-compatible API is the ecosystem interface; verify tool/structured/streaming details.
- Route for cache warmth with queue guardrails; affinity without caps hot-spots.
- Autoscale on queue time and SLO goodput, never CPU.
- Cold start is minutes: pre-warm, cache weights, keep a replica floor.
- Bounded queues and priority shedding beat universal timeouts.
- Reconcile token usage including cached/reasoning tokens.

Multi-model and multi-version serving adds another routing dimension: canary deployments send a small percentage of traffic to a new model/engine version, shadow traffic duplicates requests for comparison without user impact, and per-tenant model pinning keeps regulated customers on validated versions. Each needs its own capacity accounting — shadow traffic is real GPU load, canaries need enough volume for statistically meaningful latency and quality comparison, and pinned tenants fragment the fleet. Rollback must be a routing change, not a redeployment, which means keeping the previous version warm until the canary is proven. Version every response with model and engine build identifiers in headers or metadata so client bug reports can be tied to the exact serving stack that produced them.


Client-side resilience completes the serving contract: SDKs and agent frameworks should implement bounded retries with jitter only for idempotent requests, respect retry-after signals, and surface queueing delays distinctly from generation errors. A perfectly tuned server fleet still fails users if clients retry storms amplify overload or treat a 429 shed-load response as a fatal error instead of a scheduling signal.

## Primary sources & fact-check

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
