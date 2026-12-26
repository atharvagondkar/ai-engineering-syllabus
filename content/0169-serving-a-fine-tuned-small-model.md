---
title: Serving a fine-tuned small model
group: TRACK C — AI Engineering (builder track)
order: 169
---
# Serving a fine-tuned small model

## Definition
Serving a fine-tuned small model means running your own inference — typically a 3B–14B model, possibly with LoRA adapters — behind an API you operate, instead of calling a frontier provider. You own the stack: model artefact, inference engine (vLLM/SGLang-style), GPU capacity, scaling, observability, and uptime. The payoff is unit cost, latency, data control, and customisation; the price is operational responsibility that API providers previously absorbed.

## Intuition
Calling an API is renting a taxi; serving your own model is owning a car. Ownership wins when mileage is high and routes are predictable — steady traffic, stable task, strict data residency — and loses when you drive twice a month or need a different vehicle every week. Small fine-tuned models make ownership plausible because one modern GPU can serve thousands of requests per hour for a narrow task.

## How it works / Formal theory
Core serving concepts: continuous batching (requests join/leave the batch per token step, not per request), paged KV-cache management (attention memory allocated in blocks, enabling many concurrent sequences), quantisation (INT8/FP8 weights for throughput), and prefix caching for shared system prompts. Capacity arithmetic:

```text
throughput ≈ batch_tokens_per_sec / avg_tokens_per_request
KV cache per token ≈ 2 × layers × kv_heads × head_dim × bytes
example 8B model: ~128 KB/token FP16 -> 1k-token context ≈ 128 MB/request
GPU memory = weights (8B FP16 ≈ 16 GB) + KV cache + activations
```

Latency has two phases: time-to-first-token (prefill, compute-bound) and per-token decode (memory-bandwidth-bound). Autoscaling is slow because model loading takes minutes, so keep warm capacity for baseline and scale on queue depth. Multi-adapter serving lets one base model serve many LoRA tenants with per-request adapter selection.

## Diagram

```text
  client --> [gateway: auth, rate limit] --> [serving engine]
                                                  | continuous batching
  adapter registry --> load LoRA per tenant ----> [GPU: base weights
                                                  + KV cache]
  metrics: TTFT, tokens/s, GPU util, cost/1k --> autoscale replicas
```

## Worked example
Hypothetical: serving a fine-tuned 8B classifier/extractor on one 80GB GPU with vLLM, FP8 weights. Load test: 1,900 requests/minute sustained at p95 latency 620 ms for ~300-token inputs and 80-token outputs; GPU cost $2.40/hour hypothetical, giving roughly $0.021 per 1k requests in raw compute versus $0.90 per 1k via a comparable API — before counting engineering time, redundancy, and idle capacity at night. With 3× headroom for peaks and a standby replica, realistic cost lands near $0.09 per 1k, still tenfold cheaper at this volume.

## Comparisons & trade-offs
| Option | Unit cost at volume | Latency control | Ops burden | Flexibility |
|---|---|---|---|---|
| Frontier API | Highest | Provider's | Minimal | Swap models instantly |
| Managed fine-tune API | Medium | Provider's | Low | Provider's model menu |
| Self-hosted small model | Lowest | Full | High: GPUs, scaling, on-call | Total, incl. adapters |
| Serverless GPU endpoints | Medium, scale-to-zero | Cold starts | Medium | Good for spiky traffic |

## Failure modes & traps
Capacity planned on average traffic; p95 latency explodes when queues form because decode slows for everyone in the batch. KV-cache exhaustion causing preemptions and retries under long contexts. Cold starts measured in minutes breaking autoscaling assumptions. Single-replica deployments with no failover, where a GPU fault becomes an outage. Quantising aggressively for throughput and silently losing the fine-tune's quality edge — re-evaluate after quantisation. No fallback path: when your fleet is down, requests should degrade to a provider API rather than error. And ignoring utilisation economics: a GPU at 8% average utilisation is usually dearer than the API it replaced.

## Interview follow-ups
**Q: When does self-hosting win?** A: Steady high volume, stable narrow task, data-residency or latency needs, and team capacity to operate it — verified by utilisation maths.
**Q: Prefill vs decode?** A: Prefill processes the prompt (compute-bound, sets TTFT); decode generates tokens sequentially (bandwidth-bound, sets per-token latency).
**Q: How do you scale?** A: Warm baseline replicas, queue-depth autoscaling, continuous batching, and a provider fallback for overflow or outages.
**Q: Multi-tenant fine-tunes?** A: One base model plus per-tenant LoRA adapters, selected per request, with adapter-aware batching.
**Q: Key metrics?** A: p50/p95 TTFT and total latency, tokens/sec per GPU, queue depth, KV-cache utilisation, cost per 1k tasks, error rate.

## Implementation notes
Load-test with production-like prompt lengths and concurrency before committing; synthetic short prompts flatter throughput. Pin model, adapter, engine, and quantisation versions as one deployable artefact with a rollback path. Build the fallback to a hosted API from day one, including quality checks that fallback answers meet the same schema. Instrument per-request token counts and queue wait separately from generation time so capacity problems are diagnosable. Plan GPU procurement or cloud reservations against demand forecasts; spot capacity is cheap but interruptible, suiting batch work better than interactive traffic. Handle model-loading time in deployment: rolling updates with warm replicas, never restart the whole fleet at once. Secure the endpoint like any internal service — authentication, rate limits, request logging with PII controls. Revisit the decision quarterly as provider prices and open models move; self-hosting is a position to re-justify, not a permanent identity.

Capacity decisions should be revisited as traffic shape changes: a fleet sized for interactive daytime peaks may run batch evaluation or embedding jobs overnight to lift utilisation, provided preemption cannot starve morning traffic. Spot or preemptible GPU capacity suits those batch workloads and can halve their cost, while interactive replicas stay on reliable capacity. Also plan model-loading and warm-up in deployment pipelines — a replica is not capacity until weights are loaded, CUDA graphs captured, and a smoke request passes, which can take several minutes. Health checks must reflect that reality, or load balancers will route users to replicas still warming up and manufacture the latency spike you were scaling to avoid.

## Cheat sheet
- Continuous batching + paged KV cache are the throughput engines.
- Memory = weights + KV cache; context length eats concurrency.
- TTFT from prefill; token rate from decode bandwidth.
- Warm capacity, queue-based scaling, API fallback.
- Utilisation decides economics — idle GPUs lose to APIs.
