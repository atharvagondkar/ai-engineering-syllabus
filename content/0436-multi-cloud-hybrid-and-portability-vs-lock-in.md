---
title: Multi-cloud, hybrid and portability vs lock-in
group: Latest — Dec 2026 update
order: 436
---
# Multi-cloud, hybrid and portability vs lock-in

> L19. Cloud deployment II: AI platforms, IaC, CI/CD, FinOps & vLLM on cloud (2026)

## Definition

Multi-cloud architecture runs workloads across two or more cloud providers; hybrid combines cloud with on-premises or edge. Portability is the degree to which a system can move between environments without major rework, and lock-in is the cost — technical, contractual, and operational — of leaving. For AI systems the portable layers are typically containers/Kubernetes, OpenTelemetry, MCP/A2A protocols, and open model weights; the locking layers are managed agent platforms, proprietary data services, IAM models, and model catalogues. The engineering task is choosing lock-in deliberately, layer by layer, with exit costs estimated.

## Intuition

Every managed service is a trade: velocity and reliability now, migration cost later. Multi-cloud as insurance against a provider failure or price rise sounds prudent, but running everything twice doubles operational surface and usually means using the lowest common denominator of both clouds. The pragmatic pattern is portable core, native edges: keep agent code, prompts, evals, and data formats portable; use managed services where they clearly win; and maintain a credible exit plan for the layers that would hurt most — data and identity — rather than pretending the whole stack is cloud-agnostic.

## How it works / Formal theory

Score lock-in per layer: compute (containers portable; serverless/functions less so), orchestration (Kubernetes portable-ish, managed agent runtimes not), data (open formats — Parquet, Iceberg/Delta, Postgres — portable; DynamoDB/Cosmos/BigQuery semantics not), AI platform (model APIs differ in behaviour even behind similar schemas; prompts tuned per model), identity (IAM models fundamentally different), observability (OTel portable), networking (egress pricing punishes cross-cloud data flow), and commercial terms (commitments, egress fees on exit). Migration cost estimation includes data transfer out, dual-running period, re-platforming engineering, re-evaluation of model behaviour, and re-certification/compliance evidence.

```text
lock_in_score(layer) = migration_engineering + data_egress + dual_run_cost
                     + behaviour_revalidation (evals) + compliance_rework
portability investments with best return:
  containers + Kubernetes manifests, OTel instrumentation, MCP tool contracts,
  open table formats, prompts/evals in Git, model-abstraction layer with eval gates
anti-pattern: abstraction layer over every cloud API -> you maintain a private cloud
egress math: TB_to_move x price_per_GB can exceed a year of compute savings
```

Legitimate multi-cloud drivers: customer-mandated deployment in their cloud (common for FDE-style enterprise AI), residency/sovereignty coverage, GPU capacity availability, acquisition inheritance, and negotiating leverage. Hybrid drivers: data gravity on-prem, latency at edge, regulatory isolation. In each case the architecture usually partitions by tenant/region/workload rather than splitting one workload's hot path across clouds, because cross-cloud latency, egress, and consistency costs punish chatty designs.

## Diagram

```text
+--------------------------------------------------------------------+
| Multi-cloud, hybrid and portability vs lock-in                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Portable: containers/K8s, OTel, MCP/A2A, open formats           |
| (Parquet/Iceberg), prompts/evals in Git                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Locking: managed agent platforms, proprietary data services,    |
| IAM, model catalogues/behaviour                                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Exit cost = engineering + egress + dual-run + revalidation +    |
| compliance                                                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Partition multi-cloud by tenant/region/workload                 |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: an agent vendor audits portability layer by layer. Agent code runs in containers with MCP tools: portable, 2 weeks to redeploy elsewhere. Prompts/evals in Git: portable, but model behaviour revalidation needs a 3-week eval programme per new model. Data: documents in object storage (portable formats), state in DynamoDB (key design portable to Cosmos/Firestore with rework), analytics in BigQuery (SQL dialect and pricing model differ). Identity: IAM roles and policies — full rewrite per cloud. Managed agent runtime and memory: proprietary, replacement is a build project. Egress: 180 TB of documents at a hypothetical $0.05/GB is about $9,000 — trivial beside engineering. Total credible exit estimate: 4–6 months for a small team. Decision: stay single-cloud for the core product, invest in the portable layers (containers, OTel, MCP, open formats), and support customer-cloud deployment as a packaged variant — the audit converts lock-in anxiety into a priced, monitored risk.

## Comparisons & trade-offs

| Strategy | Benefit | Cost | When it wins |
|---|---|---|---|
| Single cloud, native services | Velocity, depth, discounts | Highest exit cost | Most products, early/mid stage |
| Portable core, native edges | Credible exit, most velocity | Abstraction discipline | Default recommendation |
| Active multi-cloud | Resilience, leverage, coverage | 2x ops, LCD features | Regulated/global, customer-mandated |
| Hybrid (cloud + on-prem/edge) | Data gravity, latency, isolation | Operational complexity | Enterprise/industrial deployments |
| Customer-cloud deployment | Sales unlock, data stays put | Per-customer ops burden | Enterprise AI vendors |

## Failure modes & traps

- **Lowest-common-denominator architecture**: avoiding every managed service to stay portable, shipping slower forever to save a hypothetical migration.
- **Abstraction-layer trap**: building a private cloud API over three providers; maintenance exceeds lock-in cost.
- **Data gravity ignored**: compute ports in weeks, petabytes and egress fees take quarters.
- **Model behaviour assumed portable**: same prompt, different model, different quality; re-evaluation is mandatory.
- **Cross-cloud hot path**: chatty calls between clouds add latency, egress, and failure modes.
- **Commitment lock-in**: multi-year spend commitments signed without exit analysis.

## Interview follow-ups

**Q1. Should we go multi-cloud for resilience?** Rarely for resilience alone: multi-region within one cloud covers most failures cheaper. Multi-cloud wins for customer mandate, sovereignty, capacity, or leverage — priced against doubled ops.

**Q2. Which layers do you keep portable?** Containers, OTel, MCP tool contracts, open data formats, prompts/evals in Git; accept native services at the edges with documented exit costs.

**Q3. How do you estimate lock-in?** Per layer: engineering, egress, dual-run, model revalidation, compliance rework — summed into an exit timeline leadership can weigh.

**Q4. What breaks when moving an agent between clouds?** Identity model, managed runtime/memory, data-service semantics, model behaviour; agent code and tools port if built on containers and MCP.

**Q5. How does hybrid change the design?** Partition by data gravity and latency; keep hot paths local, sync asynchronously, and design for disconnected operation at the edge.

## Cheat sheet

- Portable: containers/K8s, OTel, MCP/A2A, open formats (Parquet/Iceberg), prompts/evals in Git.
- Locking: managed agent platforms, proprietary data services, IAM, model catalogues/behaviour.
- Exit cost = engineering + egress + dual-run + revalidation + compliance.
- Partition multi-cloud by tenant/region/workload; never split the hot path.
- Default: single cloud, portable core, native edges, priced exit plan.
- Customer-cloud and sovereignty are the strongest multi-cloud drivers.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
