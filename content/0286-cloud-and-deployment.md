---
title: Cloud and deployment
group: Latest — Dec 2026 update
order: 286
---
# Cloud and deployment

> L8. Software & data foundations for AI engineering

## Definition
Cloud and deployment for AI engineering covers packaging services in Docker, orchestrating them (Kubernetes basics or managed container platforms), provisioning GPU instances, managing secrets and IAM, building CI/CD pipelines, and gating releases on evaluations. The goal is repeatable, observable, reversible deployment of AI systems whose behaviour depends on code, prompts, model versions and data — all of which must version and roll back together.

## Intuition
Deploying an AI feature is not deploying a web page: the artefact includes prompts, model identifiers, retrieval indexes and guardrail configs, any of which can change behaviour as surely as code. GPU capacity is scarce and slow to start, model loading takes minutes, and a bad prompt can degrade quality without crashing anything. Deployment discipline therefore means treating quality as a release criterion and rollback as a first-class, rehearsed operation.

## How it works
Containerise: slim images, pinned dependencies, non-root user, health checks, config via environment, secrets injected from a manager at runtime — never baked into images. Compute choices: managed container services (Cloud Run/ECS/Fargate/Azure Container Apps style) for APIs and workers; Kubernetes (EKS/GKE/AKS) when you need scheduling control, GPU node pools, or platform standardisation; VMs for specialised GPU serving. GPU instances: match memory to model plus KV cache, consider spot/preemptible for batch with checkpointing, reserve capacity for latency-critical serving, and keep warm pools because cold starts include model download and load. IAM: least-privilege roles per service, workload identity instead of static keys, separate accounts/projects/subscriptions for blast-radius control, private networking for data stores and model endpoints. CI/CD: build, unit/contract tests, eval suite against golden sets, security scans, image signing, then progressive delivery — shadow mode (mirror traffic, compare), canary (small percentage), phased rollout with automatic rollback on error, latency, cost or quality-guardrail breaches. Infrastructure as code (Terraform/Pulumi/Bicep) versions the environment; GitOps reconciles desired state. Observability: metrics, logs, traces with model/prompt versions attached, dashboards per release, alerts tied to SLOs.

```
release = code + prompt_version + model_version + index_version + guardrail_config
promote if: tests pass AND eval_score >= threshold AND canary guardrails healthy
rollback: previous release bundle redeployed as one unit, rehearsed regularly
```

Cost governance: tags per team/feature, budgets and alerts, autoscaling on queue/KV signals for GPU services, scale-to-zero only where cold-start latency is acceptable.

## Diagram

```text
  cloud & deployment (verify current service names/quotas):
  app --> [container service / serverless] --> [managed LLM API
          or self-hosted GPU endpoints] --> [vector store, queues,
          object storage, secret manager, observability]
  AWS / GCP / Azure equivalents exist for each box; choose by
  data residency, GPU availability, egress cost, team fluency
```

## Worked example (hypothetical)
Hypothetical: a support assistant ships a new prompt and model version. Old process: deploy Friday, quality complaints Monday, no way to tell which change hurt. New process: CI runs 600-case eval; candidate scores 91.2% vs current 90.4% with no slice regressions; shadow mode mirrors 10% of traffic for a day comparing outputs; canary at 5% watches task success, escalation rate, p95 latency and cost per conversation; automatic rollback triggers if escalation rises 2 points. The canary catches a billing-slice regression the golden set under-weighted; rollback completes in 4 minutes because the previous bundle is one artefact. GPU serving for an internal model uses a warm pool of two replicas plus queue-based autoscaling, after cold-start measurements showed 6-minute model loads. All figures hypothetical; the pattern is standard.

Reliability practice completes deployment: SLOs and error budgets for AI features, game days rehearsing provider outage and rollback, and capacity planning ahead of marketing launches that spike traffic. Multi-region decisions follow data-residency and latency needs, with tested failover rather than theoretical diagrams. Keep deployment frequency high and batch size small; AI changes are behaviour changes and deserve the same incremental discipline as code.

## Comparisons & trade-offs
| Platform | Strength | Weakness | Wins when |
|---|---|---|---|
| Managed containers | Fast start, low ops, scale to zero | Less GPU/scheduling control | APIs, workers, most AI services |
| Kubernetes | Control, GPU scheduling, portability | Operational overhead | Platform teams, complex serving |
| VMs | Full control, GPU choice | You own patching/scaling | Specialised inference |
| Serverless functions | Event glue, zero idle cost | Timeouts, cold starts | Webhooks, light preprocessing |
| Managed AI platforms | Integrated models/tools | Lock-in, cost | Speed, regulated hosting needs |

## Failure modes & traps
Secrets in images, env files in repos, or over-privileged service accounts. Eval gates skipped under deadline pressure, then quality regressions ship silently. Prompt/model changes deployed without versioning, making incidents undebuggable. Autoscaling GPU services on CPU while queues grow. Cold starts ignored in latency SLOs. Rollback that restores code but not prompt/index versions. Single-region deployment for a business-critical assistant with no failover plan. Untagged spend discovered at invoice time.

## Interview follow-ups
**Q: What makes AI deployment different?** A: Behaviour depends on prompts, models, indexes and data as well as code; quality evals join tests as release gates, and rollback restores the whole bundle.
**Q: Kubernetes or managed containers?** A: Managed by default for speed and ops; Kubernetes when GPU scheduling, platform standards or portability justify the overhead.
**Q: How do you roll out a model change safely?** A: Offline eval, shadow comparison, canary with quality/latency/cost guardrails, phased rollout, automatic rollback.
**Q: How do you handle GPU cold starts?** A: Warm pools, pre-pulled images/weights, readiness gates, queueing with deadlines, capacity reservations for critical paths.
**Q: How do you secure cloud AI workloads?** A: Least-privilege workload identity, secrets manager, private networking, separate accounts, signed images, audit logging.

## Deep dive — derivations, edge cases and decision rules

Capacity for a self-hosted model is a queueing problem before it is a purchasing problem. Little's law relates mean concurrency $L$, arrival rate $\lambda$ and mean time in system $W$ as $L=\lambda W$, and it holds regardless of the arrival distribution provided the averages are taken over a stable window. For GPU serving, $W$ must include queue wait plus generation time, not just time-to-first-token, because a request occupies KV-cache space from admission until its final token. If one replica can batch $B$ sequences while keeping p95 latency inside budget, and you refuse to plan above utilisation $\rho_{\max}$ (headroom for bursts and replica loss), the replica count follows directly:

$$
N=\left\lceil \frac{\lambda W}{B\,\rho_{\max}} \right\rceil, \qquad \text{warm pool} \ge N_{\text{peak}}-\lambda_{\text{scale}}\,t_{\text{cold}}
$$

The second expression is the part teams forget: autoscaling only helps if new capacity arrives before the queue does. If replicas appear at rate $\lambda_{\text{scale}}$ per minute and a cold start (image pull, weight download, graph capture, warmup) takes $t_{\text{cold}}$ minutes, then during a step-change in traffic you must already be running the difference. Pre-pulled weights on local NVMe, snapshot restore and readiness probes that only pass after a real generation all shrink $t_{\text{cold}}$; none of them shrink it to zero, which is why latency-critical paths keep a warm floor even when scale-to-zero looks cheaper on a spreadsheet.

Consider a hypothetical internal summarisation service, separate from any earlier example: peak $\lambda=9$ requests/s, mean $W=2.4$ s, comfortable batch $B=8$, $\rho_{\max}=0.7$. Then $L=21.6$ concurrent sequences and $N=\lceil 21.6/5.6\rceil=4$ replicas. Sensitivity check: a prompt change that lengthens outputs pushes $W$ to $3.6$ s, so $L=32.4$ and $N$ rises to $6$ — a 50% longer generation silently demands 50% more fleet, and a canary that only watches error rate will miss it until queues form. Conversely, halving output length through a tighter summary format drops $N$ to $2$, which is often a cheaper optimisation than any instance-type change. The same arithmetic sizes the canary itself: detecting an escalation-rate rise from 6% to 8% at 80% power needs roughly $n\approx 2{,}550$ conversations per arm, so a 5% canary on 20,000 daily conversations reaches a verdict in about 2.6 days, not in an afternoon.

Edge cases cluster around state that does not roll back with the container. A retrieval index rebuilt in place, a feature flag flipped outside the release bundle, or a provider-side model alias quietly repointed can all make the "previous version" behave differently after rollback. Spot capacity can be reclaimed simultaneously across zones during a regional event, so checkpointed batch jobs need idempotent writes, not just retries. Eval gates have a subtler failure: a golden set refreshed from production traffic can leak the very distribution shift it should detect, and a threshold set on aggregate score hides slice regressions, as billing-only failures demonstrate. Finally, secrets injected as environment variables leak into crash dumps and child processes; mounted files with short-lived workload tokens narrow that exposure.

Decision rules worth encoding in the pipeline: if $t_{\text{cold}}$ exceeds the queue-wait budget at p95, then keep a warm pool sized by the formula above rather than trusting autoscaling. If a canary slice with at least 300 observations regresses by more than 2 points on task success, then roll back automatically without waiting for aggregate significance. If eval score improves but cost per successful task rises over 15%, then require human approval, because quality bought at unbounded token spend is a pricing change in disguise. If a change touches prompt, model, index and guardrails simultaneously, then split it, since attribution after an incident is otherwise guesswork. If rollback has not been rehearsed within 30 days, then treat the next deploy as high-risk and halve its canary steps.

### Sources
- [Kubernetes Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [Google Cloud Run documentation](https://cloud.google.com/run/docs)

## Cheat sheet
- Release bundle: code + prompt + model + index + guardrails, versioned together.
- CI gates: tests, evals, scans; delivery: shadow → canary → phased, auto-rollback.
- IAM least privilege, workload identity, secrets injected at runtime.
- GPU: warm pools, queue/KV autoscaling, cold-start-aware SLOs.
- IaC for environments; tags, budgets and alerts for cost control.
