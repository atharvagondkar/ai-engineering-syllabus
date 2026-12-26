---
title: Serverless containers compared: ECS/Fargate vs Cloud Run vs Azure Container Apps
group: Latest — Dec 2026 update
order: 417
---
# Serverless containers compared: ECS/Fargate vs Cloud Run vs Azure Container Apps

> L18. Cloud deployment I: AWS vs Google Cloud vs Azure foundations (2026)

## Definition

Serverless container platforms — AWS ECS on Fargate, Google Cloud Run, Azure Container Apps — run containers without managing nodes: you supply image, CPU/memory, concurrency and scaling rules; the platform provisions, scales (including to zero on some), load-balances and bills per use. For AI they host agent APIs, tool services and orchestration layers, and increasingly GPU-backed inference in limited forms.

## Intuition

Kubernetes power comes with cluster operations. Serverless containers trade some control (node choice, daemonsets, exotic networking) for near-zero platform toil and scale-to-zero economics. For spiky, low-to-moderate traffic agent services, paying only during requests beats idle replicas; for sustained GPU inference, dedicated capacity usually wins.

## How it works / Formal theory

Unit of deployment: service/task with container image, vCPU/memory sizing, environment/secrets, IAM identity (task role, service account, managed identity), ingress (HTTPS endpoint, custom domain, internal-only options), autoscaling on concurrency/requests/CPU, min/max instances. Cold start: image pull (cached layers help), container start, app init, model/client warmup. Concurrency model differs: Cloud Run multiplexes many requests per instance (configurable concurrency), Fargate tasks typically one service process scaling by task count, Container Apps scales replicas by HTTP/KEDA rules.

```text
cost ~= instance_seconds x (vCPU_rate + memory_rate) + requests + egress
break_even vs always-on: utilisation_threshold = serverless_unit_cost / dedicated_unit_cost
cold_start_penalty = P(cold) x cold_latency; minimise with min_instances for SLO routes
```

Long-running agent limits: request timeouts (platform caps, often 15–60 min class), streaming support (SSE/WebSocket), background work after response, and GPU availability (Cloud Run GPU, Container Apps GPU profiles, Fargate no GPU — ECS on EC2 for GPU). Check current limits; they evolve.

## Diagram

```text
+--------------------------------------------------------------------+
| Serverless containers compared: ECS/Fargate vs Cloud Run vs Azure  |
| Container Apps                                                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Containers without nodes; pay per instance-second/request       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Scale-to-zero wins spiky traffic                                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Cold start + timeout + streaming limits are design constraints  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Concurrency setting drives cost and overload behaviour          |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: internal agent API, traffic 20 req/s peak, 0.5 req/s overnight, each request 4 s orchestration (mostly waiting on model/tool APIs). Always-on: 3 replicas x 2 vCPU 24x7. Serverless: concurrency 20/instance, scales to ~4 instances peak, zero overnight with min=1 for cold-start cover. Hypothetical saving 60–75% versus always-on, cold starts ~800 ms on scale-up absorbed by min instance and queueing. Same service at sustained 500 req/s around the clock: serverless per-second pricing likely exceeds reserved Kubernetes/VM capacity, and control needs (custom networking, sidecars) grow — migrate threshold crossed. Measure cost at your traffic shape, not list-price intuition.

## Comparisons & trade-offs

| Dimension | ECS/Fargate | Cloud Run | Azure Container Apps |
|---|---|---|---|
| Model | Tasks/services, ALB integration | Services/jobs, request concurrency | Apps, KEDA scaling, Dapr optional |
| Scale to zero | No (tasks min) | Yes | Yes |
| GPU | No (ECS on EC2 instead) | GPU instances available | GPU workload profiles |
| Identity | IAM task roles | Service accounts | Managed identities |
| Networking | VPC subnets, security groups | VPC connector / Direct VPC egress | VNet integration |
| Strength | AWS ecosystem, fine task control | Simplicity, concurrency economics | Azure ecosystem, event scaling |
| Limit watch | No GPU, task startup time | Request timeout, instance caps | Platform maturity/features per region |

Verify GPU, timeout and scaling limits per platform/region at design time.

## Failure modes & traps

- Cold starts on latency-critical routes without min instances or warmup design.
- Request timeout shorter than agent task duration; need async job pattern instead of held HTTP request.
- Streaming responses buffered by platform/proxy, breaking token streaming UX.
- Concurrency mis-set: too high overloads instance memory/CPU, too low wastes money.
- Assuming GPU availability/quota in region; serverless GPU capacity is constrained.
- Egress/NAT costs and VPC connector throughput overlooked in cost model.
- Secrets in environment plaintext instead of secret manager references with identity access.

## Interview follow-ups

**Q1. Serverless containers vs Kubernetes?** Model answer: serverless for spiky/simple services, scale-to-zero, low ops; K8s for sustained GPU, custom scheduling/networking, platform control.

**Q2. Cold-start mitigation?** Model answer: min instances on SLO routes, slim images, lazy init, keep-alive traffic patterns, measure p95 cold contribution.

**Q3. Long-running agent design?** Model answer: async job + queue + status/streaming channel; HTTP request only submits and polls/subscribes.

**Q4. Cost break-even?** Model answer: model instance-seconds at traffic shape versus dedicated capacity; sustained high utilisation favours dedicated/reserved.

**Q5. Platform differences that matter?** Model answer: scale-to-zero, concurrency model, GPU availability, timeout/streaming limits, identity and VPC integration.

## Cheat sheet

- Containers without nodes; pay per instance-second/request.
- Scale-to-zero wins spiky traffic; sustained load favours dedicated.
- Cold start + timeout + streaming limits are design constraints.
- Concurrency setting drives cost and overload behaviour.
- GPU serverless exists but constrained; verify region/quota.
- Identity per service; secrets via manager, not plaintext env.

Deployment practice mirrors other platforms: immutable image tags, canary/traffic-split revisions (native on Cloud Run/Container Apps, weighted target groups on ECS), health-gated rollout and instant rollback to previous revision. Serverless removes node operations, not release engineering; teams that skip canaries because deployment is easy discover that easy deployment also makes easy breakage.


Observability must be platform-aware: cold-start rate, instance count, concurrency saturation and per-revision error rates explain serverless behaviour that CPU graphs hide. Alert on scaling limits approaching (max instances, quota) before traffic hits them, since serverless ceilings fail abruptly at exactly the peak moment the platform was chosen to absorb.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
