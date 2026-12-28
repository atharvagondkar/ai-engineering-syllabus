---
title: VMs and GPU instances across clouds
group: Latest — Dec 2026 update
order: 419
---
# VMs and GPU instances across clouds

> L18. Cloud deployment I: AWS vs Google Cloud vs Azure foundations (2026)

## Definition

A virtual machine (VM) is a rented slice of a physical host — vCPUs, RAM, local or network storage, and optionally accelerators — billed per second or minute and controlled through an API. The three hyperscalers name the same idea differently: Amazon EC2, Google Compute Engine, and Azure Virtual Machines. GPU instances are VM families whose distinguishing resource is an attached accelerator: for example AWS P5 (NVIDIA H100) and G6 (L4), Google A3 (H100), A2 (A100) and G2 (L4), and Azure NC/ND series (A100/H100-class). For AI engineering the VM question is rarely "which CPU" and usually "can I obtain scarce GPU capacity, in the right region, at a price and interruption risk my workload tolerates?"

## Intuition

Think of GPU capacity as airline seats on a popular route rather than electricity from a socket. On-demand is the walk-up fare: flexible, expensive, and sometimes sold out. Spot/preemptible capacity is standby: 60–90% cheaper, but you can be bumped with short notice. Reservations and committed-use discounts are season tickets: you guarantee seats by promising to pay whether or not you fly. Quotas are the airline's per-customer booking limit, granted per region and instance family, and they are the first wall most teams hit — long before any technical limit.

## How it works / Formal theory

Three procurement modes recur on every cloud. **On-demand**: full price, no commitment, capacity subject to availability. **Spot** (AWS Spot Instances, Google Spot VMs, Azure Spot VMs): spare capacity at a steep discount, reclaimable by the provider — AWS typically gives a two-minute interruption notice, Google about 30 seconds, Azure about 30 seconds. **Committed/reserved**: AWS Capacity Reservations and Capacity Blocks for ML, Google reservations plus committed-use discounts, Azure capacity reservation groups and reserved instances; you trade a 1- or 3-year commitment (or a fixed block of days for training) for guaranteed capacity and discounts often in the 30–60% range.

Sizing starts from model memory. Weights, KV cache, activations and framework overhead must fit in GPU HBM:

```text
weight_bytes      = params x bytes_per_param   # 70B in FP16 = 140 GB; FP8 = 70 GB; INT4 = 35 GB
gpus_needed       >= ceil((weight_bytes + kv_cache + overhead) / usable_HBM_per_gpu)
cost_per_1M_tokens = (gpu_hourly_price x num_gpus) / (tokens_per_second x 3600) x 1e6
utilisation       = busy_gpu_hours / provisioned_gpu_hours   # the FinOps denominator
```

A single H100 provides 80 GB HBM; an L4 provides 24 GB and is far cheaper per hour, which is why small-model inference often belongs on L4/A10G-class cards (AWS G5/G6, Google G2, Azure NV/NCas T4-class) while frontier training and large-model serving need H100/H200/GB200-class nodes with NVLink. Provider silicon changes the calculus: AWS Trainium/Inferentia, Google TPUs, and Azure Maia are cheaper per FLOP inside their own clouds but lock you to that vendor's compiler stack.

Quota management is an operational discipline: request increases weeks before a launch, per region and per family (vCPU quotas for GPU families are separate from general compute), and spread across availability zones because capacity is zonal even when quotas are regional. Autoscaling groups / managed instance groups replace interrupted spot nodes, and checkpointing converts an interruption from lost work into a restart cost.

## Diagram

```text
+--------------------------------------------------------------------+
| VMs and GPU instances across clouds                                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. EC2 = AWS, Compute Engine = Google, Azure VMs = Microsoft       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Spot discounts 60-90%; notice ~2 min (AWS), ~30 s               |
| (Google/Azure)                                                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Reservations/commitments: 30-60% discounts, guaranteed          |
| capacity, mismatch risk                                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Memory math: params x bytes/param                               |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: an inference service for a 32B-parameter model in FP8 needs roughly 32 GB of weights plus KV cache, so one 80 GB H100 or two 24 GB L4s per replica. Traffic averages 40 requests/second with a 3x peak for two hours daily. You reserve baseline capacity for 12 H100s on a 1-year commitment at a hypothetical $2.10/GPU-hour effective, and burst with spot at a hypothetical $1.40/GPU-hour when available, falling back to on-demand at $3.90. Baseline cost is 12 x 24 x $2.10 ≈ $605/day. Peak needs 24 extra GPUs for 2 hours: spot costs about $67, on-demand about $187. If spot succeeds 80% of days, expected peak cost is roughly $91/day, saving about $96/day against pure on-demand — but only because requests are stateless and a replica loss just shifts traffic. The same spot strategy for a synchronous training job without frequent checkpoints would be reckless.

## Comparisons & trade-offs

| Dimension | AWS EC2 | Google Compute Engine | Azure VMs |
|---|---|---|---|
| GPU families | P5/P4 (H100/A100), G5/G6 (A10G/L4), Trainium/Inferentia | A3/A2 (H100/A100), G2 (L4), TPU pods | ND/NC (H100/A100), NV (visualisation/inference) |
| Interruptible | Spot, ~2 min notice | Spot VMs, ~30 s notice | Spot, ~30 s notice |
| Guarantee mechanism | Capacity Reservations, Capacity Blocks for ML | Reservations, committed-use discounts | Capacity reservation groups, reserved instances |
| Billing granularity | Per second (most families) | Per second, 1-min minimum | Per minute/second depending on series |
| Typical trap | Quota per family per region; zonal capacity | Reservation must match zone/machine type exactly | Quota split by VM family and region; spot eviction policy choice |

## Failure modes & traps

- **Quota surprise**: the launch plan assumes 64 H100s; the account quota is 8 vCPUs of that family in that region. Request early, in every candidate region.
- **Spot for stateful serving**: interruptions drain replicas mid-request; without connection draining and headroom, p99 latency explodes.
- **Reservation mismatch**: a reservation for the wrong zone, family, or tenancy sits unused while on-demand bills accumulate beside it.
- **Oversized GPUs**: serving a 7B model on an H100 at 15% utilisation; an L4 would cut cost per token several-fold.
- **Single-AZ placement**: capacity exists in the region but not your zone; multi-AZ node pools are the fix.
- **Ignoring data gravity**: cheap GPUs in a distant region add latency and egress cost to every request.

## Interview follow-ups

**Q1. How do you choose between spot, on-demand, and reserved GPU capacity?** By interruption tolerance and utilisation profile: steady baseline on reservations, stateless burst and batch on spot, latency-critical unpredictable peaks on on-demand. Quantify with expected cost including interruption probability, not headline discount.

**Q2. A 70B model must serve at low latency. How many GPUs?** FP16 weights are 140 GB, so at least two 80 GB H100s before KV cache; in practice 4-way tensor parallelism for headroom and throughput, or FP8 quantisation to fit two GPUs with quality validation.

**Q3. Spot capacity keeps disappearing during your peak. What now?** Diversify instance families and zones, add on-demand fallback in the autoscaling policy, shift deferrable batch work off-peak, and reserve the predictable slice of peak.

**Q4. Why is cost per GPU-hour the wrong metric?** Because throughput per GPU varies with batching, quantisation, and model fit. Cost per 1M tokens or per completed request at a latency SLO is the decision metric.

**Q5. How do quotas shape architecture?** They force multi-region or multi-family designs and early capacity planning; treat quota headroom as a monitored resource like CPU.

## Deep dive — derivations, edge cases and decision rules

### GPU memory fit, derived

Whether a model fits a GPU is arithmetic before it is procurement. Weights cost $P \times b$ bytes for $P$ parameters at $b$ bytes each (2 for FP16/BF16, 1 for FP8/INT8, 0.5 for INT4). The KV cache usually dominates at long context: per token it stores key and value vectors for every layer, so with $n_l$ layers, hidden size $d$, grouped-query factor $g$ (KV heads relative to query heads) and $b_{kv}$ bytes, cache per token is $2 n_l d g b_{kv}$. Activations, CUDA context, fragmentation and the serving framework's workspace need a further reserve, conventionally 10–20% of device memory.

$$M_{total}=P b + B \cdot S \cdot 2 n_l d g b_{kv} + M_{overhead} \le \eta M_{GPU},\qquad \eta\approx0.85$$

Here $B$ is concurrent sequences and $S$ context length; note $B \cdot S$ is the real capacity variable, so doubling context halves concurrency at fixed memory. Throughput then follows from decode being memory-bandwidth-bound: each decode step streams the weights once, so tokens/second $\approx$ HBM bandwidth divided by weight bytes, multiplied by batch efficiency — which is why quantisation speeds decode roughly in proportion to bytes saved, while prefill remains compute-bound in FLOPs.

### Second hypothetical (distinct from the worked example)

Hypothetical: a 70B model in FP8 needs about 70 GB of weights, already near an 80 GB H100 before any KV cache, so one GPU per replica is infeasible once overhead and cache are added; tensor-parallel across 2×H100 leaves roughly 45 GB per GPU for cache and overhead. Suppose $n_l=80$, $d=8192$, $g=1/8$, $b_{kv}=1$ byte (FP8 cache): cache per token is $2\cdot80\cdot8192/8=160$ KB, so 90 GB of aggregate cache holds about 560k tokens — e.g. 28 concurrent sequences at 20k context, or 140 at 4k. Sensitivity: switching the cache to FP16 halves those sequence counts; moving weights to INT4 (35 GB) would fit one H100 but leaves only ~30 GB of cache and risks quality on reasoning-heavy traffic, so the decision hinges on measured context-length distribution, not parameter count alone.

### Edge cases and failure modes

Quota, not price, is the usual binding constraint: new accounts often have zero GPU quota in the desired region, and capacity reservations/committed-use discounts require lead time. Spot/preemptible GPUs can be reclaimed with short notice, and a tensor-parallel replica dies if any one GPU is lost, so preemption probability compounds across the group. Host bottlenecks bite quietly — insufficient CPU, RAM or NVMe for weight loading stretches cold start to minutes, and PCIe (non-NVLink) interconnect throttles tensor parallelism. Driver/CUDA/framework version skew across clouds breaks the same container image that ran elsewhere; pin and smoke-test per cloud. MIG partitions help small models but cap memory per slice, reintroducing the fit problem at slice granularity.

### Decision rules

- If $M_{total} > 0.85 M_{GPU}$ at your p95 $B \cdot S$, then quantise, shard, or step up a GPU class — do not rely on swap/offload for interactive latency.
- If utilisation of a reserved GPU would stay below roughly 40% over the commitment term, then prefer on-demand/spot or a managed endpoint; above ~60% sustained, commitments usually win.
- If the workload is checkpointable and restart cost is under ~5% of job length, then spot is rational; if it is synchronous serving without spare replicas, then it is not.
- If cold start (image pull + weight load) exceeds your scale-out SLO, then pre-pull images and cache weights on local NVMe, or keep a warm minimum fleet.

### Sources

- [Google Cloud — GPU machine types (Compute Engine)](https://docs.cloud.google.com/compute/docs/gpus)
- [AWS — Accelerated computing instances (Amazon EC2)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/accelerated-computing-instances.html)

## Cheat sheet

- EC2 = AWS, Compute Engine = Google, Azure VMs = Microsoft; GPU families: P/G (AWS), A/G + TPU (Google), ND/NC/NV (Azure).
- Spot discounts 60–90%; notice ~2 min (AWS), ~30 s (Google/Azure). Checkpoint or be stateless.
- Reservations/commitments: 30–60% discounts, guaranteed capacity, mismatch risk.
- Memory math: params x bytes/param; 70B FP16 = 140 GB > one 80 GB H100.
- Decision metric: cost per 1M tokens at SLO, and utilisation = busy/provisioned GPU-hours.
- Quotas are per region and per family; request weeks ahead, spread across zones.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
