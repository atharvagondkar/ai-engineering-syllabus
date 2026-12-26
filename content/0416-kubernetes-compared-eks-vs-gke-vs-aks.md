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
