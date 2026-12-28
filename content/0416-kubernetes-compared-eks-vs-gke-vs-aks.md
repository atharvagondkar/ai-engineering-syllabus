---
title: Kubernetes compared: EKS vs GKE vs AKS
group: Latest — Dec 2026 update
order: 416
---
# Kubernetes compared: EKS vs GKE vs AKS

> L18. Cloud deployment I: AWS vs Google Cloud vs Azure foundations (2026)

## Definition

Managed Kubernetes — Amazon EKS, Google GKE, Azure AKS — runs containerised AI services (agent APIs, inference servers, tool workers) with cloud-operated control planes, node pools including GPU nodes, autoscaling, ingress and workload identity integration. The choice is mostly ecosystem and operational defaults; the Kubernetes API is the portable layer.

## Intuition

Kubernetes gives scheduling, self-healing, rolling deploys and resource management for long-running GPU/CPU services that serverless cannot host. Managed control planes remove etcd/API-server operations; what remains is node/GPU capacity, networking, upgrades and cost — which is still plenty.

## How it works / Formal theory

Components: control plane (managed), node pools (CPU/GPU, spot/on-demand, autoscaling via cluster autoscaler/Karpenter on AWS, GKE node auto-provisioning, AKS cluster autoscaler), pod autoscaling (HPA on CPU/custom metrics like queue depth or tokens/s; KEDA for event-driven), ingress/gateway (ALB, GKE Gateway, App Gateway/AGIC), workload identity (IRSA/EKS Pod Identity, GKE Workload Identity, Azure Workload Identity) binding pods to cloud IAM without static keys, CSI storage, and GPU scheduling (device plugins, node labels/taints, MIG partitioning, gang scheduling for distributed jobs where needed).

```text
pod_capacity: requests/limits for CPU/mem; GPU as extended resource (whole or MIG slice)
scaling_signal for inference: queue depth / TTFT SLO, not CPU
node_cost = GPU node hourly x hours; utilisation = busy GPU time / provisioned GPU time
upgrade_cadence: control plane + node pools, version skew policy, drain behaviour for GPU pods
```

AI specifics: GPU node scarcity and quota per region/zone, image size (CUDA stacks multi-GB) slowing scale-out, model-weight loading time before readiness, readiness probes that reflect model-loaded state, pod disruption budgets protecting inference capacity during upgrades.

## Diagram

```text
+--------------------------------------------------------------------+
| Kubernetes compared: EKS vs GKE vs AKS                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Managed control plane; you still own nodes, GPU capacity,       |
| upgrades, cost                                                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Workload identity per pod; no static keys                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Scale inference on queue/TTFT, nodes on pending pods            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Readiness = model loaded and warm, not process started          |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: containerised agent API + vLLM inference on EKS (mapping to GKE/AKS analogous). CPU node pool for API/tools, GPU pool (g5/p-class) tainted for inference, Karpenter provisions GPU nodes on pending pods, HPA scales API on request rate, inference replicas scale on queue-depth custom metric with min floor for cold-start cover. IRSA gives inference pods read-only model-bucket access; private subnets, internal ALB, WAF at edge. Rolling upgrade: new model image canary 10% traffic via ingress weights, readiness gate on model load + warmup, PDB ensures capacity. Failure drill: zone loss — GPU capacity in remaining zones and quota headroom decide whether SLO holds.

## Comparisons & trade-offs

| Dimension | EKS | GKE | AKS |
|---|---|---|---|
| Control plane | Managed, per-cluster fee | Managed, Autopilot option (Google manages nodes) | Managed, free/paid tiers |
| Node autoscaling | Karpenter / cluster autoscaler | Node auto-provisioning, Autopilot | Cluster autoscaler, node auto-provisioning |
| Workload identity | IRSA / Pod Identity | Workload Identity | Azure Workload Identity (Entra) |
| Ingress | AWS LB Controller (ALB/NLB) | GKE Gateway / Ingress | App Gateway / AGIC, NGINX |
| GPU support | EC2 GPU instances, Karpenter | GPU node pools, TPUs adjacent | GPU VM series, MIG |
| Ecosystem pull | AWS services integration | Most mature K8s ops, Autopilot | Azure/Entra integration |

## Failure modes & traps

- GPU quota/capacity absent in chosen zones; cluster scales CPU fine and inference never schedules.
- Readiness probe passing before model weights load, traffic hits unready replicas.
- HPA on CPU for GPU inference; queue/TTFT signals ignored.
- Image pull + weight load making scale-out minutes-slow; pre-pull, node-local cache, warm floor.
- Upgrades draining GPU nodes without PDB/capacity headroom, breaching SLO.
- Static cloud keys in pods instead of workload identity.
- Spot GPU nodes for latency-critical inference without interruption handling.

## Interview follow-ups

**Q1. Deploy agent API on managed K8s.** Model answer: separate CPU/GPU pools, workload identity, private ingress, HPA/KEDA on queue metrics, readiness on model load, PDBs, canary deploys.

**Q2. EKS vs GKE vs AKS?** Model answer: ecosystem gravity first (IAM, networking, adjacent AI services), then ops model (Autopilot/Karpenter), GPU availability/quota in regions.

**Q3. Autoscaling inference?** Model answer: queue depth/TTFT-driven replica scaling plus node provisioning; account cold start with warm floor and predictive capacity.

**Q4. GPU sharing?** Model answer: MIG slices for small models, time-slicing with caution, whole GPU for large/latency-critical; measure interference.

**Q5. Upgrade strategy?** Model answer: version-skew-aware control plane then node pools, PDBs, canary workloads, rollback via GitOps.

## Deep dive — derivations, edge cases and decision rules

### Derivation: bin-packing GPUs and the utilisation–latency trade

Inference replicas are bin-packing with indivisible GPUs: a model needing 40 GB on an 80 GB GPU wastes half the device unless MIG partitioning or multi-model packing reclaims it, and fragmentation across nodes strands capacity that aggregate dashboards call free. Utilisation and latency trade through queueing: as GPU utilisation $\rho$ approaches 1, waiting time grows roughly as $\rho/(1-\rho)$, so running at 90% utilisation implies about nine service-times of queueing delay versus one at 50%. Autoscaling on queue depth rather than CPU follows directly — the controlled variable should be waiting requests per replica, with replica count set so that $\rho$ stays where the latency SLO survives bursts. Cold-start arithmetic bounds scale-out speed: node provisioning plus image pull (multi-GB CUDA images) plus weight loading can take minutes, during which existing replicas absorb the burst or shed it.

$$W_q \propto \frac{\rho}{1-\rho}\times \text{service time}, \qquad \text{replicas} \ge \frac{\text{peak concurrent requests}}{\text{concurrency per replica at target } \rho}$$

Pod IP and node-count ceilings from the networking layer reappear here as scheduling constraints: a cluster can have GPU quota and still fail to scale because subnet IPs or node-pool maximums bind first.

### Second quantified hypothetical

Second quantified hypothetical (distinct from the worked example above): a vLLM service handles 120 requests/second at peak, each replica sustaining 15 requests/second at target latency, so 8 replicas are needed at peak and 2 at overnight trough. GPU nodes cost a hypothetical \$3.50/hour each with one replica per node. Running 8 replicas around the clock costs about \$672/day; autoscaling between 2 and 8 with a daily shape averaging 4.5 replicas costs about \$378/day, saving roughly 44%. Sensitivity: if scale-out takes 6 minutes (node plus image plus weights) and traffic ramps in 2 minutes, the queue during ramp reaches roughly $4\ \text{minutes}\times$ excess demand; holding 2 extra warm replicas during ramp hours costs about \$28/day and may be cheaper than breached SLOs. If the model fits a MIG half-slice, packing two replicas per GPU halves node cost but couples their latency under contention — the saving is real only if p99 latency still holds at combined peak, which must be load-tested, not assumed.

### Edge cases and failure signatures

GPU nodes in zones without capacity: the cluster autoscales CPU pools happily while inference pods stay pending, and alerts watch the wrong pool. Readiness probes passing on process start, routing traffic to replicas still loading weights and causing cascading timeouts that look like model slowness. Pod disruption budgets set to protect all replicas, blocking node upgrades indefinitely; or absent, letting upgrades evict every replica in a zone. Spot GPU reclamation during peak with no on-demand floor. Image-pull storms after a deploy, where every node pulls a 15 GB image simultaneously and registry bandwidth becomes the rollout bottleneck.

### Decision rules

- If p99 latency matters, then target GPU utilisation around 50–70% at peak, not 90%; queueing maths punishes the last increment of utilisation.
- If scale-out time exceeds traffic ramp time, then hold warm minimum replicas sized to the ramp, or pre-pull images and pre-load weights.
- If a model uses under ~60% of GPU memory, then evaluate MIG or packing with load tests at combined peak before banking the saving.
- If inference pods can be pending while dashboards look green, then alert on pending-pod age and GPU quota headroom per zone specifically.
- If upgrades cannot drain GPU nodes within the maintenance window, then fix disruption budgets and replica spread before the next Kubernetes version deadline forces it.

Cluster upgrades deserve a rehearsed cadence rather than deadline panic: upgrade staging first, watch inference latency and error budgets through a full traffic cycle, then roll node pools zone by zone. GPU driver and device-plugin compatibility with the new Kubernetes version is the usual surprise, so validate a GPU pod scheduling and running a real inference smoke test on upgraded nodes before declaring the version safe.

### Sources

- [Amazon EKS — what is EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)
- [Google Kubernetes Engine — overview](https://cloud.google.com/kubernetes-engine/docs/concepts/kubernetes-engine-overview)

## Cheat sheet

- Managed control plane; you still own nodes, GPU capacity, upgrades, cost.
- Workload identity per pod; no static keys.
- Scale inference on queue/TTFT, nodes on pending pods.
- Readiness = model loaded and warm, not process started.
- GPU quota/zone capacity is the real constraint; plan headroom.
- PDBs + canaries protect SLO during upgrades/deploys.

GitOps discipline (declarative manifests in git, automated sync, drift detection) is what makes multi-cluster Kubernetes operable for AI platforms: model versions, resource requests, autoscaling thresholds and ingress weights all become reviewable, rollback-able changes. Clusters managed by imperative kubectl edits diverge silently until an incident reveals nobody knows the actual configuration.


Multi-cluster and multi-region operation follows naturally once GitOps exists: identical platform manifests with per-cluster overlays for GPU pools, quotas and ingress, plus traffic management shifting load between regions for capacity or failover. Design cluster-level blast radius deliberately — one cluster per region/environment is a common boundary — rather than discovering shared-fate couplings during an outage.


Capacity reservations and committed-use discounts for predictable GPU baselines, combined with on-demand or spot capacity for bursts, usually beat pure on-demand economics once inference traffic stabilises.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
