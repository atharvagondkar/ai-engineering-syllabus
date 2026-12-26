---
title: Cloud basics (one cloud: compute, storage, managed AI services, IAM/secrets)
group: TRACK C — AI Engineering (builder track)
order: 112
---
# Cloud basics (one cloud: compute, storage, managed AI services, IAM/secrets)

> C1. Software engineering foundations [P1/L3]

## Definition

Cloud basics means fluency in one provider's core building blocks — AWS, GCP, or Azure — sufficient to deploy and operate an AI service: compute (virtual machines, containers, serverless functions), storage (object storage, managed databases), networking essentials, managed AI services (hosted model APIs, embeddings, vector search), and identity/access management with secrets handling. Depth in one cloud transfers conceptually to the others; shallow tourism across all three deploys nothing.

## Intuition

The cloud rents you a data centre with an API. Every service is a trade: managed services exchange money and some control for not operating undifferentiated infrastructure at 3 a.m. The beginner's job is a working mental map — where code runs, where data lives, how identity decides who may touch what, and where the bill comes from. IAM is the concept everything else rests on: most cloud breaches are permission failures, not exotic hacks.

## How it works / Formal theory

Compute spectrum: VMs (full control, you patch and scale) → containers on managed orchestrators (package once, platform schedules) → serverless functions/containers (pay per request, scale to zero, cold starts and time limits). AI workloads add GPU instances for self-hosted models — scarce, expensive, quota-managed — versus managed model APIs that hide all of that behind per-token pricing.

Storage: object storage (S3/GCS/Blob) for files, datasets, model artefacts — cheap and durable; consistency semantics vary by provider/service, so verify current provider docs; managed relational databases for transactional data with automated backups; managed vector/search services where offered. Networking basics: VPCs, subnets, security groups/firewalls, load balancers, DNS, TLS certificates.

```text
IAM model: identity (user/role/service account) + policy (allow/deny actions on resources)
           -> least privilege: grant minimum actions, on minimum resources, for minimum time
secrets: managed secret store / KMS encryption; inject at runtime; never in code or images
cost: compute hours + storage GB-months + requests + data egress + managed AI tokens
```

IAM discipline: humans get SSO with MFA and role assumption, workloads get service accounts/roles with scoped policies, long-lived access keys are avoided and rotated where unavoidable. Secrets live in the provider's secret manager, encrypted with KMS, injected as environment variables or mounted files at runtime, with access audited. Infrastructure as code (Terraform or provider-native) makes environments reproducible and reviewable; console clicking creates unrepeatable snowflakes. Budgets, alerts, and tagging by project prevent the surprise bill that ends cloud learning early.

## Diagram

```text
+----------------------+
| Cloud account        |
+----------------------+
            |
            v
+----------------------+
| IAM roles + secrets  |
+----------------------+
            |
            v
+----------------------+
| Compute + storage    |
+----------------------+
            |
            v
+----------------------+
| Managed AI services  |
+----------------------+
            |
            v
+----------------------+
| Deploy, monitor cost |
+----------------------+
```

## Worked example

Hypothetical: deploying an AI document-QA service on one cloud. FastAPI backend in a managed container service scaling 1–10 instances, documents in object storage, Postgres managed database with pgvector, model calls to a managed AI API, secrets in the secret manager injected at runtime, service account permitted only to read its bucket prefix and call the model API. Infrastructure defined in Terraform; budget alert at 80% of monthly cap. Hypothetical first month: traffic spikes handled by autoscaling, a leaked developer key is useless because workloads use roles, and the bill is dominated by model tokens — visible per-tag, prompting caching work. Each cloud concept earned its place by solving a named problem.

## Comparisons & trade-offs

| Layer | Managed option | Self-managed option | Trade |
|---|---|---|---|
| Compute | Serverless/containers platform | VMs you patch and scale | Convenience vs control/cost at scale |
| Database | Managed Postgres | Postgres on VM | Backups/HA handled vs tuning freedom |
| AI models | Managed model API | Self-hosted on GPU instances | Per-token simplicity vs unit cost/control |
| Secrets | Secret manager + KMS | .env files on servers | Audit/rotation vs breach waiting to happen |
| Infrastructure | Terraform/IaC | Console clicking | Reproducible/reviewable vs quick and unrepeatable |
| Identity | Roles/service accounts | Long-lived access keys | Scoped/revocable vs leak-prone |

## Failure modes & traps

- Over-privileged identities: admin policies on service accounts turning one bug into full account compromise. Least privilege, scoped resources.
- Secrets in code, images, or env files in git: the classic breach. Secret manager plus scanning; rotate on exposure.
- Public storage buckets: datasets and documents readable by the internet through one checkbox. Block public access at account level; audit.
- No budget alerts: a runaway loop or forgotten GPU instance producing a four-figure surprise. Budgets, alerts, auto-shutdown for experiments.
- Console-built snowflakes: environments nobody can reproduce or review. Infrastructure as code from the start.
- Region and egress blindness: data residency violations and surprise transfer bills from chatty cross-region architecture.

## Interview follow-ups

**Q1. How would you deploy an AI API service on one cloud?** Containerised FastAPI on managed compute with autoscaling, object storage for artefacts, managed database, managed model API, IAM roles per workload, secrets injected, IaC, budget alerts.

**Q2. Explain IAM least privilege practically.** Each identity gets minimum actions on minimum resources; humans via SSO/MFA and assumed roles, workloads via service accounts, no long-lived keys where avoidable.

**Q3. Managed model API versus self-hosting on GPUs?** Managed for speed, scale, no ops, per-token cost; self-host for unit-cost at volume, data control, or customisation — paying in GPU scarcity and operations.

**Q4. How do you handle secrets?** Provider secret manager with KMS encryption, runtime injection, scoped access, audit logs, rotation; never code, images, or git.

**Q5. How do you prevent surprise cloud bills?** Budgets with alerts, resource tagging, autoscaling caps, experiment auto-shutdown, and per-feature cost dashboards including model tokens.

## Cheat sheet

- One cloud deeply: compute spectrum, object storage, managed DB, managed AI APIs.
- IAM: least privilege identities and policies; roles over long-lived keys; MFA for humans.
- Secrets in secret manager + KMS, injected at runtime, audited, rotated.
- Infrastructure as code; console clicking makes snowflakes.
- Budgets, alerts, tags, autoscaling caps — cost is an architecture property.
- Block public storage; mind region, residency, and egress.
