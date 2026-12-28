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

## Deep dive — derivations, edge cases and decision rules

### Derivation: break-even utilisation and concurrency economics

Serverless containers price instance-seconds; always-on capacity prices provisioned instance-hours regardless of use. Break-even utilisation $u^*$ is where the two costs cross: if serverless unit cost per busy second is $k$ times dedicated cost per provisioned second, serverless wins whenever average utilisation is below $1/k$. With $k$ often in the 1.5–3 range once requests and egress are included, the threshold sits around 33–67% sustained utilisation — spiky agent APIs live far below it, steady inference far above. Concurrency per instance shifts the curve: an instance handling $c$ concurrent mostly-waiting requests (typical agent orchestration waiting on model APIs) divides its per-second cost across $c$ requests, so high concurrency makes serverless dramatically cheaper for I/O-bound agents and irrelevant for CPU-bound ones, where concurrency just queues.

$$u^* = \frac{\text{dedicated cost per provisioned second}}{\text{serverless cost per busy second}}, \qquad \text{cost/request} \approx \frac{\text{instance-second price}\times\text{duration}}{\text{concurrency}}$$

Cold-start expected penalty is $P(\text{cold})\times\text{cold latency}$; minimum instances buy down $P(\text{cold})$ at a flat hourly price, so the decision is comparing that price against SLO-violation cost on the affected route, not against zero.

### Second quantified hypothetical

Second quantified hypothetical (distinct from the worked example above): a document-processing agent API averages 3 requests/second over 24 hours but peaks at 40/second for two hours; each request runs 6 seconds, mostly waiting on model calls, at concurrency 25 per instance. Average concurrent requests are $3\times6=18$, under one instance at full concurrency; peak needs $40\times6/25\approx10$ instances. Serverless bills roughly the integral of instances: assume an average of 1.2 instances over the day at a hypothetical \$0.00005 per instance-second for the chosen size — about \$5.18/day plus request fees. Always-on capacity sized for peak with redundancy (12 instances) at a hypothetical \$0.09/instance-hour costs about \$25.92/day. Sensitivity: if average load grows to a sustained 30 requests/second, concurrency demand is 180, needing about 8 instances continuously; serverless cost rises to roughly \$34.56/day while dedicated capacity for 10 instances stays near \$21.60/day — the crossover arrives through average load, not peak. Monitoring average utilisation against $u^*$ monthly catches the migration point before finance does.

### Edge cases and failure signatures

Request timeouts shorter than agent task duration, forcing async job patterns that teams discover after building synchronous flows. Streaming responses buffered by platform or proxy layers, destroying token-streaming UX while health checks pass. Background work after the response is returned being frozen or killed, so audit writes and cache updates silently vanish. Egress and cross-region data charges dwarfing instance cost for document-heavy agents. Scale-to-zero interacting with connection pools and downstream rate limits: a burst of fresh instances each opening pools can stampede a database that steady replicas never threatened.

### Decision rules

- If sustained utilisation exceeds roughly 50–60% of provisioned-equivalent capacity, then price dedicated Kubernetes/VM capacity; serverless premium likely dominates.
- If requests are I/O-bound waiting on model/tool APIs, then set concurrency high and verify downstream limits; if CPU-bound, keep concurrency near vCPU count.
- If task duration approaches platform request timeouts, then design async job plus polling/webhook from the start, not as a retrofit.
- If cold starts affect a latency-SLO route, then set minimum instances for that route and treat the cost as SLO insurance with a named budget.
- If GPU inference is required, then verify per-platform GPU availability, quota and cold-start weight-loading in the target region before committing; CPU serverless success does not transfer.

Observability must be designed for ephemeral instances: structured logs with request and trace IDs shipped off-instance immediately, metrics aggregated by service rather than instance, and cold-start counts tracked as their own signal. When an instance disappears after serving one slow request, the only evidence is what was emitted during its life, so local log files and instance-level dashboards are forensics dead ends.

### Sources

- [Google Cloud Run — what is Cloud Run](https://cloud.google.com/run/docs/overview/what-is-cloud-run)
- [AWS Fargate — Amazon ECS developer guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)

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
