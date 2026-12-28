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

## Deep dive — derivations, edge cases and decision rules

**Mechanism and derivation.** Serving economics are set by memory. Weights occupy a fixed footprint; the KV cache grows per token per request at $2 \times L \times H_{\mathrm{kv}} \times d_{\mathrm{head}} \times b$ bytes, where $L$ is layers, $H_{\mathrm{kv}}$ key-value heads, $d_{\mathrm{head}}$ head dimension, and $b$ bytes per element. Whatever GPU memory remains after weights bounds total cached tokens, hence concurrency at a given context length. Decode is memory-bandwidth-bound: each step streams the weights from HBM, so a single sequence cannot exceed roughly bandwidth divided by weight bytes in tokens per second, and batching amortises that stream across sequences until compute or KV capacity binds. Prefill is the opposite regime, compute-bound over the prompt, setting time-to-first-token. Little's law, $L = \lambda W$, connects arrival rate $\lambda$ and residence time $W$ to mean concurrency, which is what the KV budget must support at peak, not on average.

$$M_{\mathrm{KV/token}} = 2\,L\,H_{\mathrm{kv}}\,d_{\mathrm{head}}\,b, \qquad L_{\mathrm{conc}} = \lambda W, \qquad \text{decode tok/s} \lesssim \frac{\text{HBM bandwidth}}{\text{weight bytes}} \times \text{batch}$$

**Second worked example (hypothetical).** A fine-tuned 8B model has 32 layers, 8 KV heads, head dimension 128, served with FP8 KV cache ($b=1$): KV cost is $2 \times 32 \times 8 \times 128 = 65{,}536$ bytes, about 64KB per token. At 800 tokens average total context, each request holds roughly 51MB of KV. Traffic peaks at 25 requests/second with mean residence 1.6 seconds, so Little's law gives 40 concurrent requests and about 2.0GB of KV — comfortable beside 8GB of FP8 weights on an 80GB card. Decode demand is $25 \times 120 = 3{,}000$ output tokens/second against a measured 4,200 tokens/second at that batch size, 71% utilisation. Sensitivity: a marketing spike at 1.8 times peak pushes demand to 5,400 tokens/second, above capacity, and queues grow without bound until traffic falls; doubling context to 1,600 tokens doubles KV per request and halves the concurrency the cache supports. Headroom, not average throughput, is the capacity plan.

**Edge cases and failure modes.** Long-tail prompts evict KV blocks and trigger preemption or recomputation, so p99 latency is set by your longest contexts, not your median. Adapter switching fragments batches in multi-tenant serving. Quantisation that looked free on benchmarks can erase the fine-tune's edge on the target task. Cold starts include weight loading, CUDA graph capture, and warmup; a replica passing a shallow health check may still be minutes from real capacity. Spot-instance reclamation during peak converts savings into an outage without a fallback. Utilisation averaged over 24 hours hides the idle night fleet that destroys unit economics.

**Decision rules.** Size for peak concurrency from Little's law with at least 1.5–2 times headroom on decode throughput, and verify with load tests using production prompt-length distributions. Keep warm baseline replicas; autoscale on queue depth, accepting that scale-up lags minutes. Re-run the task eval after any quantisation or engine change, treating model plus adapter plus engine plus precision as one artefact. Build provider-API fallback for overflow and outage from day one, with schema checks on fallback outputs. Recompute cost per 1k tasks monthly including idle capacity and engineering time; if utilisation stays under roughly 30%, the API was probably cheaper.

**Operations note.** Treat the serving stack as a product with an error budget: define latency and availability objectives, alert on queue depth and KV-cache utilisation before users feel them, and rehearse replica loss. Rolling deployments must warm new replicas fully before draining old ones, and rollback must restore the previous model-adapter-engine combination as a unit. Log per-request token counts, adapter identity, queue wait, and generation time separately, so capacity problems are diagnosable from data rather than guesswork. The teams that regret self-hosting usually regret missing operations, not the model; budget for that work explicitly when comparing against an API invoice.

### Sources
- Kwon et al., Efficient Memory Management for Large Language Model Serving with PagedAttention: https://arxiv.org/abs/2309.06180
- Yu et al., Orca: A Distributed Serving System for Transformer-Based Generative Models: https://arxiv.org/abs/2206.01386

## Cheat sheet
- Continuous batching + paged KV cache are the throughput engines.
- Memory = weights + KV cache; context length eats concurrency.
- TTFT from prefill; token rate from decode bandwidth.
- Warm capacity, queue-based scaling, API fallback.
- Utilisation decides economics — idle GPUs lose to APIs.
