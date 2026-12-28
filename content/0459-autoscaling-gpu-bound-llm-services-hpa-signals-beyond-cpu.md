---
title: Autoscaling GPU-bound LLM services: HPA signals beyond CPU
group: Latest — Dec 2026 update
order: 459
---
# Autoscaling GPU-bound LLM services: HPA signals beyond CPU

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

Autoscaling GPU-bound LLM services means sizing a fleet of inference replicas — typically one model server such as vLLM per GPU or GPU group, orchestrated on Kubernetes — using signals that actually predict user-visible latency, rather than the default Horizontal Pod Autoscaler signal of CPU utilisation. The relevant signals are queue depth and waiting requests, KV-cache utilisation, running sequences relative to the configured maximum, token throughput, and latency service-level objectives for time to first token (TTFT) and inter-token latency (ITL). The goal is to add replicas early enough to protect those objectives despite slow cold starts, without paying for idle GPUs.

## Intuition

CPU is the wrong gauge because the bottleneck is the GPU and, more subtly, the memory and scheduling capacity of the inference engine. A replica can show modest CPU while its request queue grows and TTFT collapses; conversely CPU can spike during tokenisation while the GPU has headroom. LLM serving also differs from stateless web serving: requests are long-lived, heterogeneous in prompt and output length, and share a KV cache whose capacity limits concurrency. Adding a replica is not instant either — scheduling a GPU node, pulling an image, loading model weights, and warming caches can take minutes. Autoscaling here is therefore closer to capacity planning with a lag: you scale on leading indicators of queueing, keep deliberate headroom, and treat scale-to-zero as an economic decision with a latency price.

## How it works / Formal theory

Model each replica by its sustainable throughput under your latency objectives. Serving parameters set the envelope: maximum concurrent sequences, maximum batched tokens per step, and KV-cache capacity in tokens. A request with prompt length $P$ and output length $O$ occupies KV cache growing from $P$ to $P+O$ tokens, so concurrency is bounded by cache as well as compute. Little's law relates concurrency, arrival rate, and latency:

$$L = \lambda W$$

where $L$ is mean requests in system, $\lambda$ arrival rate, and $W$ mean time in system. If mean generation takes 20 seconds and arrivals are 2 requests per second, mean concurrency is 40; a replica capped at 32 sequences cannot sustain that alone, regardless of CPU.

Queueing delay is the enemy of TTFT. When utilisation $\rho = \lambda / (c \mu)$ for $c$ replicas each serving at rate $\mu$ approaches 1, waiting time grows non-linearly. Practical autoscaling therefore targets a utilisation band — for example scaling when waiting requests per replica exceed a small threshold for a sustained window, or when KV-cache utilisation crosses a level beyond which preemption and recomputation begin. HPA can consume custom or external metrics: waiting requests, running sequences, KV-cache utilisation, tokens per second, and TTFT percentiles, via a metrics adapter. The standard HPA formula still applies:

$$desired = \left\lceil current \times \frac{metric}{target} \right\rceil$$

but the metric choice and stabilisation windows do the real work. Scale-up should be fast and somewhat aggressive because cold-start lag means late scaling is paid in queueing; scale-down should be slow, with a long stabilisation window, because terminating a replica destroys its KV cache, forces in-flight requests to finish or fail, and re-adding capacity is expensive. Pod disruption budgets, graceful draining, and readiness gates that only pass after model load and warmup complete are essential; a replica that receives traffic before weights are loaded converts scale-up into errors.

Cold start deserves its own budget: node provisioning, image pull, weight download or load from local cache, CUDA graph capture or compilation, and warmup requests. Mitigations include keeping model weights on node-local storage, pre-pulling images, maintaining a warm pool for predictable peaks, and predictive scaling on time-of-day patterns. Scale-to-zero suits sporadic, latency-tolerant workloads; for interactive traffic the first-request penalty usually disqualifies it unless a small warm replica remains.

## Diagram

```text
Requests -> Load balancer -> [vLLM replica: GPU, KV cache]
                          -> [vLLM replica: GPU, KV cache]
                          -> [vLLM replica: GPU, KV cache]
Metrics: waiting reqs, running seqs, KV-cache %, TTFT/ITL p95
                          |
                          v
              HPA (custom metrics, fast up / slow down)
                          |
                          v
        New replica: schedule -> pull -> load weights
                     -> warmup -> readiness -> traffic
```

## Worked example

Hypothetical figures. One replica sustains 1,800 output tokens per second while holding ITL objectives, and the average request generates 450 output tokens, so throughput is about 4 requests per second per replica at full utilisation. Targeting 70 per cent utilisation to bound queueing gives roughly 2.8 requests per second of planned capacity per replica. Peak traffic is 14 requests per second, so required replicas are 14 / 2.8 = 5. If cold start takes 4 minutes and traffic ramps at 1 request per second per minute, demand grows by 4 requests per second during one scale-up — more than one replica's planned capacity — so scaling must trigger on queue growth early or keep one replica of headroom. Cost the headroom: at a hypothetical USD 2.50 per GPU-hour, one extra replica held for a 3-hour peak costs USD 7.50, trivial against breaching TTFT objectives for thousands of requests. Conversely, holding 5 replicas overnight at 0.5 requests per second wastes about 4 × USD 2.50 × 8 = USD 80 per night, which scale-down with a long stabilisation window should reclaim. The numbers are invented; the method — derive per-replica capacity at an objective-compliant utilisation, divide peak demand, then price headroom against lag — is the transferable skill.

## Comparisons & trade-offs

| Signal | What it predicts | Weakness | Use |
|---|---|---|---|
| CPU utilisation | Host pressure | Weakly related to GPU queueing | Guardrail only |
| Waiting requests | TTFT queueing directly | Noisy at small scale | Primary scale-up trigger |
| KV-cache utilisation | Concurrency headroom, preemption risk | Depends on prompt-length mix | Capacity ceiling signal |
| Running sequences | Scheduler saturation | Ignores sequence lengths | Secondary signal |
| Tokens per second | Throughput saturation | Mix-dependent | Capacity planning |
| TTFT / ITL percentiles | Objective compliance | Lagging indicator | Alerting and validation |

## Failure modes & traps

Scaling on CPU and declaring the service elastic while queues grow. Setting thresholds so high that replicas arrive after the peak. Flapping: rapid scale-down followed by expensive scale-up, thrashing KV caches. Readiness probes passing before weights load. Ignoring prompt-length mix — a shift to long prompts exhausts KV cache at unchanged request rate. Treating maximum sequences as free concurrency; beyond a point, larger batches raise ITL for everyone. Scale-to-zero for interactive traffic without pricing the cold-start penalty. Finally, load-testing with uniform short prompts and discovering production's long-tail mix in the first incident. Load tests should reproduce arrival patterns, prompt and output length distributions, and measure scale-up lag end to end.

## Interview follow-ups

**1. Why not scale on GPU utilisation?** GPU compute can read near 100 per cent under continuous batching even when latency is healthy, and can look moderate while KV cache or queueing is the binding constraint. Waiting requests and cache utilisation predict user latency better.

**2. How do you choose the waiting-request threshold?** From TTFT objectives and per-replica service rate: allowable queue is roughly service rate times allowable wait, validated by load test, with a sustained window to avoid reacting to noise.

**3. Scale-up takes four minutes. How do you protect a spiky workload?** Headroom replicas, predictive scaling, warm pools, faster weight loading, and admission control or queueing with honest timeouts as the last line.

**4. When is scale-to-zero right?** Sporadic, batch, or latency-tolerant workloads where idle GPU cost dominates and cold-start delay is acceptable or hidden by asynchronous processing.

**5. A prompt-length shift broke latency at constant request rate. Explain.** KV-cache occupancy per request rose, cutting effective concurrency and causing preemption or queueing; request-rate-based scaling was blind to it, cache-utilisation scaling would not be.

## Mastery check

- Derive per-replica capacity from token throughput, output-length distribution, and a utilisation target, using Little's law.
- Choose primary and secondary HPA signals and justify thresholds from TTFT and ITL objectives.
- Budget cold start end to end and price the headroom needed to cover ramp during scale-up.
- Design a load test that measures scale-up lag with a realistic length mix.

## Sources

- Chandra Sekhar, LinkedIn post: https://www.linkedin.com/posts/v-chandra-sekhar_interview-experience-agentic-ai-engineer-activity-7510162622067924992-LieU
