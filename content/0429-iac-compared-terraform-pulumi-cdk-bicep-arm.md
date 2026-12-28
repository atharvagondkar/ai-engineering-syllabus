---
title: IaC compared: Terraform, Pulumi, CDK, Bicep/ARM
group: Latest — Dec 2026 update
order: 429
---
# IaC compared: Terraform, Pulumi, CDK, Bicep/ARM

> L19. Cloud deployment II: AI platforms, IaC, CI/CD, FinOps & vLLM on cloud (2026)

## Definition

Infrastructure as Code (IaC) declares cloud resources — networks, clusters, databases, model endpoints, IAM — in versioned files that a tool reconciles against reality. Terraform (HashiCorp, HCL, multi-cloud providers) and Pulumi (general-purpose languages) are cloud-agnostic; AWS CDK synthesises CloudFormation, Azure Bicep compiles to ARM templates, and Google Cloud uses Deployment Manager successors such as Config Connector or Terraform. For AI stacks, IaC modules typically bundle an agent service, vector store, secrets, queues, and observability as one repeatable unit per environment or tenant.

## Intuition

Clicking through a console creates infrastructure nobody can reproduce, review, or delete safely. IaC turns infrastructure into software: diffs in pull requests, identical staging and production, and disaster recovery by re-applying code. The catch is state: the tool must remember what it created, and that state file becomes a critical, sensitive asset. Multi-cloud portability is the most oversold benefit — the language is portable, but every resource definition is still cloud-specific.

## How it works / Formal theory

Terraform's model is declarative desired state plus a state file mapping resources to real IDs; plan computes the diff, apply executes it, and drift detection (refresh/plan in CI) reveals out-of-band changes. State must live in a locked, versioned, encrypted remote backend (S3 + DynamoDB lock, GCS, Azure Blob) — never on a laptop. Modules package reusable patterns with variables and outputs; workspaces or separate state per environment limit blast radius. Policy-as-code (OPA/Conftest, Sentinel, cloud-native policy) checks plans before apply: no public buckets, encryption required, approved regions only, GPU instance types capped. Pulumi trades HCL for TypeScript/Python/Go, gaining loops, types, and testing ecosystems, with its own state service or self-managed backend. CDK/Bicep optimise for single-cloud depth: CDK constructs can encode AWS best-practice patterns; Bicep is a cleaner syntax over ARM with native Azure integration and no state file, since ARM tracks deployment state in Azure itself.

```text
plan  = diff(desired_state_in_code, recorded_state, refreshed_reality)
apply = execute plan in dependency order; update state atomically
drift = refreshed_reality - recorded_state   # console edits, auto-scaling side effects
blast radius ~ state file scope: one state per env/service beats one giant state
module contract: inputs (variables) -> resources -> outputs (endpoints, ARNs, ids)
```

AI-specific IaC concerns: GPU node pools and quotas are not created by code alone (quota requests are manual), model deployments and prompt versions belong in the same review flow as infra, secrets are referenced from secret managers never written as literals, and vector-store indexes often need post-provisioning jobs that IaC triggers but does not itself perform.

## Diagram

```text
+--------------------------------------------------------------------+
| IaC compared: Terraform, Pulumi, CDK, Bicep/ARM                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Terraform (HCL, multi-cloud), Pulumi (real languages),          |
| CDK->CloudFormation, Bicep->ARM, Config Connector (GCP/K8s)        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. State: remote, locked, versioned, encrypted                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Plan before apply; policy-as-code gates (regions, encryption,   |
| public access)                                                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Drift detection on a schedule                                   |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a team writes a Terraform module `agent-stack` deploying, on one cloud, a container service for the agent, a managed vector store, a queue plus DLQ, secrets references, IAM roles scoped per component, dashboards, and alarms. Inputs: environment name, region, model id, instance sizing, tenant isolation flag. Staging and production instantiate the module with different variables; a new enterprise tenant needing isolation gets its own state file and stack in 40 minutes instead of a week of console work. Policy checks in CI reject plans with public ingress, unencrypted storage, or regions outside the approved list. Drift job runs nightly: it catches a manual security-group edit made during an incident, which the team either codifies or reverts the next morning. In this hypothetical, the module is later ported to a second cloud — the interface (variables/outputs) survives, but roughly 80% of resource code is rewritten, which is the honest portability number to quote in interviews.

## Comparisons & trade-offs

| Tool | Language | State | Cloud scope | Strength | Weakness |
|---|---|---|---|---|---|
| Terraform | HCL | Remote backend you manage | Multi-cloud providers | Ecosystem, modules, plan maturity | HCL limits, state care required |
| Pulumi | TS/Python/Go/C# | Pulumi Cloud or self-managed | Multi-cloud | Real programming, testing | Smaller module ecosystem |
| AWS CDK | TS/Python/etc. | CloudFormation in AWS | AWS only | Constructs, AWS depth | Synthesised templates can surprise |
| Bicep/ARM | Bicep DSL | Azure tracks state | Azure only | Native, no state file | Azure-only, ARM quirks beneath |
| Config Connector | Kubernetes YAML | K8s etcd | Google Cloud | GitOps-native | GCP-only, CRD learning curve |

## Failure modes & traps

- **State file loss or corruption**: resources become unmanaged orphans; version, lock, and back up state, and test recovery.
- **Secrets in code or state**: state files contain sensitive values in plaintext; encrypt, restrict access, reference secret managers.
- **One giant state**: every apply risks everything and locks block all teams; split by environment and service.
- **Drift ignored**: console fixes during incidents never codified; next apply reverts the fix and reopens the incident.
- **Portability fantasy**: assuming Terraform code moves clouds unchanged; resources, IAM, and networking models differ fundamentally.
- **Apply without plan review**: destructive replacements (database, cluster) slip through; require plan approval for production.

## Interview follow-ups

**Q1. Terraform or Pulumi for an AI platform team?** Terraform for ecosystem and hiring pool; Pulumi if the team wants general-purpose languages, unit tests, and complex logic. Either beats console clicking; state discipline matters more than syntax.

**Q2. How do you structure state and modules?** Remote locked state per environment/service, modules for repeatable stacks (agent service + vector store + secrets), variables for environment differences, outputs as the contract.

**Q3. How do you detect and handle drift?** Scheduled plan/refresh in CI, alert on non-empty diffs, codify or revert promptly; policy-as-code prevents the dangerous changes in the first place.

**Q4. What does IaC not solve for AI systems?** GPU quotas, model behaviour, prompt quality, data pipelines' contents — IaC provisions the stage; evals and data engineering still run the show.

**Q5. How portable is multi-cloud IaC really?** The workflow and module interfaces port; resource definitions mostly do not. Budget a rewrite per cloud and isolate cloud-specifics behind module boundaries.

## Deep dive — derivations, edge cases and decision rules

### Blast radius and change risk, derived

IaC tools differ less in syntax than in state and blast radius. A plan/apply cycle touches $n$ resources; if each resource change carries independent failure probability $q$ (quota, naming collision, dependency ordering), the probability of a clean apply is $(1-q)^n\approx e^{-nq}$, so monolithic stacks with hundreds of resources fail applies routinely even when each change is safe. Splitting state by lifecycle and blast radius — network, data, application, per-tenant — keeps $n$ per apply small and lets teams change the agent service without planning the database. Drift accumulates at a rate proportional to manual console access; a nightly drift check converts unknown divergence into a reviewed diff, and its value is the mean time to detect, not the tool brand.

$$\Pr[\text{clean apply}]\approx(1-q)^n,\qquad E[\text{rework}]\propto nq\times T_{rollback}$$

Policy-as-code (OPA/Sentinel/Azure Policy/Organization policies) shifts checks left: a plan-time rejection costs minutes, the same violation found in audit costs a remediation project. The portability claim also quantifies: interface layers (variables, outputs, module boundaries) transfer across clouds, resource implementations largely do not, so multi-cloud IaC abstraction pays only when the same stack is genuinely deployed to multiple clouds repeatedly.

### Second hypothetical (distinct from the worked example)

Hypothetical: a platform team runs one Terraform state with $n=420$ resources for an agent platform; at $q=0.002$ per resource-change, clean-apply probability is $e^{-0.84}\approx43\%$, and applies take 25 minutes, so engineers batch changes and fear deploying. Splitting into six stacks averaging $n=70$ raises clean-apply probability per stack to about $87\%$ and cuts plan time to ~5 minutes, at the cost of cross-stack references that must be versioned. Sensitivity: if the team instead moves to Pulumi/CDK with the same monolithic state, nothing about $n$ or $q$ changes — language choice does not fix blast radius; conversely Bicep/ARM removes state-file management on Azure but ties the stack to one cloud, which is fine if the residency strategy already commits there. If tenant count grows to hundreds of isolated stacks, apply orchestration and state locking become the bottleneck and need automation, not more modules.

### Edge cases and failure modes

State files contain secrets in plaintext for many providers — encrypt, lock and access-control remote state like a credential store, and never commit it. Renaming a resource in code can plan as destroy-plus-recreate for stateful resources (databases, buckets, queues with messages); use moved/import blocks and review plans for deletions explicitly in CI. Provider version upgrades change defaults and force replacements; pin providers and upgrade deliberately with plan diffs. AI-specific resources add sharp edges: model deployments, vector indexes and agent identities have quotas and regional availability that plans cannot see until apply. Finally, IaC that provisions an agent but not its evals, dashboards, alarms and budget alerts ships an unobservable system — include observability in the module contract.

### Decision rules

- If a stack exceeds roughly 100–150 resources or applies regularly exceed ~10 minutes, then split state by lifecycle/blast radius before changing tools.
- If a plan contains any destroy of a stateful resource, then require explicit human approval with the plan attached; never auto-apply destroys.
- If the same stack truly deploys to two or more clouds at least quarterly, then a portable tool (Terraform/Pulumi) earns its abstraction; if single-cloud for the foreseeable future, then native tooling (Bicep/CDK) is defensible.
- If manual console changes are possible in production, then run scheduled drift detection and treat unexplained drift as an incident signal.

### Sources

- [HashiCorp — Terraform state](https://developer.hashicorp.com/terraform/language/state)
- [Microsoft Learn — Bicep overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview)

## Cheat sheet

- Terraform (HCL, multi-cloud), Pulumi (real languages), CDK→CloudFormation, Bicep→ARM, Config Connector (GCP/K8s).
- State: remote, locked, versioned, encrypted; split per environment/service to bound blast radius.
- Plan before apply; policy-as-code gates (regions, encryption, public access).
- Drift detection on a schedule; codify incident fixes or revert them.
- Secrets referenced, never literal; state files are sensitive.
- Portability: interfaces yes, resource code mostly no (~80% rewrite per cloud).

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
