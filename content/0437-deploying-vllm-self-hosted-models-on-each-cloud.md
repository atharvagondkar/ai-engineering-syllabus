---
title: Deploying vLLM/self-hosted models on each cloud
group: Latest — Dec 2026 update
order: 437
---
# Deploying vLLM/self-hosted models on each cloud

> L19. Cloud deployment II: AI platforms, IaC, CI/CD, FinOps & vLLM on cloud (2026)

## Definition

Deploying vLLM on cloud means self-hosting open-weight LLMs with the vLLM inference engine on GPU node pools — typically Kubernetes on EKS (AWS), GKE (Google), or AKS (Azure) — instead of calling a managed model API. vLLM provides PagedAttention KV-cache management, continuous batching, and an OpenAI-compatible server; the cloud provides GPU instances, container orchestration, model storage, ingress, and autoscaling. The decision is an economics-and-control trade: per-token cost and data control versus operating GPU capacity, upgrades, and reliability yourself.

## Intuition

A managed API rents you tokens; self-hosting rents you GPUs and makes you the inference provider. At low or spiky volume the API wins because idle GPUs burn money. At sustained high volume with a stable open model, self-hosting can cut cost per token severalfold and keeps data inside your VPC — but you inherit capacity planning, CUDA/driver/model compatibility, autoscaling on queue depth, and 3 a.m. pages. The crossover is computable, and computing it honestly, including utilisation, is the core skill.

## How it works / Formal theory

Reference architecture per cloud: GPU node pool (EKS managed node groups with NVIDIA device plugin, GKE GPU node pools, AKS GPU node pools) with taints so only inference pods schedule there; model weights stored in object storage (S3/GCS/Blob) or a PVC, loaded at pod start (large models take minutes — pre-pull or snapshot strategies matter); vLLM pods exposed via a gateway/ingress with request routing; autoscaling on queue depth, waiting requests, or TTFT rather than CPU, using KEDA or custom metrics; scale-to-zero only where cold-start model loading is acceptable. Quantisation (FP8/AWQ) and tensor parallelism size the deployment to GPU memory; prefix caching helps shared system prompts.

```text
cost_per_1M_tokens = (gpu_price_per_hour x num_gpus) / (sustained_tokens_per_sec x 3600) x 1e6
                     adjusted by utilisation: divide by utilisation_fraction
break_even vs API:  self_hosted_cost_per_1M at realistic utilisation < api_price_per_1M
capacity: replicas = ceil(peak_tokens_per_sec / per_replica_tokens_per_sec_at_SLO)
autoscale signal: waiting_queue_depth and TTFT p95, not GPU utilisation alone
cold start = image pull + weight download (GB / bandwidth) + engine warmup
```

Cloud specifics: AWS offers Capacity Blocks/reservations and EKS with Karpenter for GPU provisioning; GKE has strong GPU/TPU integration and DWS (Dynamic Workload Scheduler) for batch capacity; AKS integrates Azure GPU SKUs and confidential computing options. Spot/preemptible GPUs cut cost for batch inference with checkpoint-free stateless replicas. Observability must include vLLM metrics (running/waiting requests, KV-cache usage, TTFT/TPOT histograms) exported to Prometheus/OTel, plus the same quality evals as any model change — self-hosting makes model version your responsibility.

## Diagram

```text
+--------------------------------------------------------------------+
| Deploying vLLM/self-hosted models on each cloud                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. vLLM: PagedAttention, continuous batching, OpenAI-compatible    |
| API                                                                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Cost/1M tokens = GPU-hour cost / (tokens-per-sec x 3600) x 1e6, |
| divided by utilisation                                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Autoscale on queue depth/TTFT, not CPU                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Node pools: EKS/GKE/AKS GPU pools with taints                   |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a workload sustains 9,000 output tokens/second average, 16,000 peak, on a 32B open model in FP8. One H100 replica with vLLM sustains a hypothetical 2,600 output tokens/second at the latency SLO, so average needs 4 replicas, peak 7. H100 nodes cost a hypothetical $3.90/GPU-hour on-demand. Running 7 replicas around the clock costs 7 x 24 x $3.90 ≈ $655/day for 778M output tokens/day, about $0.84 per 1M output tokens at average utilisation — but autoscaling 4→7 with traffic cuts cost to roughly $520/day, about $0.67/1M. A managed API for a comparable model at a hypothetical $2.40/1M output tokens would cost about $1,867/day. Self-hosting saves roughly $1,300/day in this hypothetical, against which stand platform engineering time, on-call, and upgrade work. Sensitivity: if average volume fell to 2,000 tokens/second, utilisation collapses and the API wins; the decision flips on sustained throughput, not peak.

## Comparisons & trade-offs

| Dimension | vLLM on EKS (AWS) | vLLM on GKE (Google) | vLLM on AKS (Azure) | Managed model API |
|---|---|---|---|---|
| GPU access | P/G families, Capacity Blocks | A/G families, DWS, TPU alternative | ND/NC families | None needed |
| Autoscaling | Karpenter + KEDA/custom | GKE autoscaler + custom metrics | Cluster autoscaler + KEDA | Provider-side |
| Model storage | S3 / EBS snapshots | GCS / persistent disks | Blob / managed disks | N/A |
| Ops burden | Yours | Yours | Yours | Provider's |
| Cost shape | GPU-hours, utilisation-sensitive | Same | Same | Per token, no idle cost |
| Best when | AWS estate, sustained volume | GCP estate, GPU/TPU flexibility | Azure estate | Spiky/low volume, frontier quality |

## Failure modes & traps

- **Utilisation fantasy**: cost model assumes 90% GPU utilisation; real traffic shape delivers 35%, erasing savings.
- **CPU-based autoscaling**: GPU pods scale on the wrong signal; use queue depth/TTFT.
- **Cold-start blindness**: scale-up takes minutes (image + weights); peak arrives faster than replicas.
- **KV-cache OOM under long contexts**: memory sized for weights, not worst-case context concurrency; cap max_num_seqs and context.
- **No quality gate on model/engine upgrades**: vLLM or weight updates change outputs; eval before rollout, canary replicas.
- **Spot for latency-critical serving without headroom**: interruptions drain capacity at peak.

## Interview follow-ups

**Q1. When does self-hosting vLLM beat a managed API?** Sustained high throughput on a stable open model, data-control requirements, or customisation — proven by cost per 1M tokens at realistic utilisation, including ops cost.

**Q2. How do you autoscale vLLM?** On waiting-queue depth and TTFT p95 via KEDA/custom metrics, with GPU node provisioning (Karpenter-class) and pre-pulled weights to cut cold starts.

**Q3. EKS, GKE, or AKS for GPU serving?** Follow estate and GPU availability; mechanics are similar — node pools, device plugins, taints — while capacity mechanisms (Capacity Blocks, DWS, reservations) differ.

**Q4. How do you size replicas?** Per-replica tokens/second at latency SLO from load tests with your token mix, replicas = peak demand / per-replica throughput, plus headroom for node loss.

**Q5. What breaks first in production?** KV-cache memory under long contexts, cold-start lag during spikes, and quality drift after engine/model upgrades without eval gates.

## Deep dive — derivations, edge cases and decision rules

Sizing vLLM replicas is Little's law plus a memory budget. Concurrency $L$, arrival rate $\lambda$ and response time $W$ obey $L=\lambda W$; if requests arrive at 40 per second and each generation takes 6 seconds at the latency SLO, about 240 sequences are concurrently resident, and their KV cache must fit beside the weights. Per-token KV memory for a transformer is approximately

$$M_{\text{KV/token}} = 2 \times n_{\text{layers}} \times n_{\text{kv-heads}} \times d_{\text{head}} \times \text{bytes},$$

so a hypothetical 40-layer model with 8 KV heads, head dimension 128 and FP8 cache uses about 82 KB per token; 240 sequences averaging 3,000 cached tokens need roughly 59 GB of KV space, which may exceed what remains on an 80 GB card after weights and activations. That is why long-context workloads become memory-bound before they become compute-bound, and why prefix caching, chunked prefill and quantised KV change replica counts more than raw FLOPS marketing. Throughput per replica must be measured at your token mix: prefill-heavy document workloads and decode-heavy chat workloads stress different resources, and a benchmark with 128-token prompts says little about either.

Second hypothetical: a 14B coding-assistant model in FP8 serves 25 requests per second peak with 4.5-second generations, implying about 113 concurrent sequences. One replica sustains a measured 1,900 output tokens per second at the SLO against peak demand of 5,200, so three replicas cover peak and two cover the 3,100-token average. On hypothetical USD 1.90 GPU-hours, running three replicas around the clock costs about USD 137 daily; autoscaling between two and three with queue-depth triggers averages USD 112. Sensitivity: if average context grows from 6k to 16k tokens as repositories are indexed more deeply, KV pressure cuts per-replica throughput to an assumed 1,250 tokens per second, peak needs five replicas, and the self-hosting advantage over a managed API narrows by roughly 60% — context growth, not request growth, is the cost driver to forecast.

Edge cases differ by cloud in operationally important ways. GPU capacity is regional and quota-gated, so an autoscaling policy that works in one region may pend indefinitely in another during a capacity crunch; reservations and multi-zone node pools are the mitigation, not hope. Cold starts include image pull, weight download and CUDA graph capture, stretching to minutes unless weights are pre-pulled or snapshotted. Spot or preemptible GPUs suit batch embedding jobs but cause latency cliffs for interactive serving when reclaimed mid-generation. Engine upgrades change numerics and occasionally quality, so vLLM version bumps deserve the same eval gate as model swaps. Tensor parallelism across nodes adds network sensitivity that single-node replicas avoid.

Decision rules: if KV memory at target concurrency exceeds 70% of device memory after weights, reduce max context, quantise cache or add replicas before tuning batch sizes. If autoscaling signals use CPU rather than queue depth or time-to-first-token, replace them; GPU serving saturates silently on CPU metrics. If cold start exceeds the latency SLO budget, keep a warm minimum replica count and pre-pull weights. If a region cannot guarantee GPU capacity for peak plus one node failure, split across zones or clouds. If an engine or model upgrade has not passed the eval gate, canary it on one replica before fleet rollout.

Quantisation choices belong in the same sizing conversation: FP8 weights roughly halve memory versus BF16 and often raise throughput, but quality deltas are workload-specific and must pass the eval gate, especially for code and multilingual traffic. Speculative decoding can cut latency for predictable outputs while adding a draft model's memory footprint, trading the resource that long-context workloads are shortest on. Across clouds, the practical differences are GPU generations available per region, interconnect for tensor parallelism, and how quickly quota increases are granted; the vLLM configuration itself ports almost unchanged. Benchmarking on the target cloud with production-like prompts, rather than trusting published tokens-per-second, is what separates a sizing estimate from a capacity plan.

### Sources

- [vLLM documentation — quickstart](https://docs.vllm.ai/en/latest/getting_started/quickstart.html)
- [vLLM documentation — OpenAI-compatible server](https://docs.vllm.ai/en/latest/serving/openai_compatible_server.html)

## Cheat sheet

- vLLM: PagedAttention, continuous batching, OpenAI-compatible API; you operate GPUs and reliability.
- Cost/1M tokens = GPU-hour cost / (tokens-per-sec x 3600) x 1e6, divided by utilisation.
- Autoscale on queue depth/TTFT, not CPU; pre-pull weights against cold starts.
- Node pools: EKS/GKE/AKS GPU pools with taints; Karpenter/DWS/reservations for capacity.
- Spot GPUs for batch; reserved baseline for steady serving.
- Eval-gate every model/engine upgrade; canary replicas like any release.

## Primary sources & fact-check

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)
- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
