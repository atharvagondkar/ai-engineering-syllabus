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
