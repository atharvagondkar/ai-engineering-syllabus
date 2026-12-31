---
title: 'AWS AI service selection in code: Bedrock, SageMaker, AgentCore, Quick and Kiro — boundaries, composition and migration paths'
group: Latest — Dec 2026 update
order: 558
---
# AWS AI service selection in code: Bedrock, SageMaker, AgentCore, Quick and Kiro — boundaries, composition and migration paths

> Cloud AI platforms · AI Engineering

## Definition

**Within-AWS service selection** is the engineering decision of which AWS AI layer owns which part of a system, given that the five headline services are not substitutes: **Amazon Bedrock** is managed foundation-model access (one API, many catalogue models, Knowledge Bases for managed RAG, Guardrails, model customisation, Custom Model Import); **Amazon SageMaker AI** is the build-your-own ML layer (train, fine-tune with full control, register, deploy and operate your own models, up to HyperPod-scale training); **Amazon Bedrock AgentCore** is the production agent runtime layer (13 modular services at the time of writing — Harness, Runtime, Memory, Gateway, Identity, Code Interpreter, Browser, Observability, Payments, Evaluations, Optimization, Policy, Registry — usable together or independently, with any framework and any model); **AWS Quick** is the employee-facing surface (Quick Sight BI, Research, Flows, Automate, Index — evolved from QuickSight, renamed from Amazon Quick Suite/Amazon Quick in November 2026); and **Kiro** is the developer surface (spec-driven agentic coding: prompts become requirements/design/tasks specs, then code, docs and tests). Bedrock-versus-AgentCore mechanics are already covered in [the Bedrock + AgentCore deep-dive](0425-amazon-bedrock-agentcore-deep-dive.html) and catalogue/deployment comparison in [model catalogues compared](0428-model-catalogues-and-deployment-types-compared.html); this lesson is the boundary map between all five, how they compose in one architecture, and how to migrate when a workload outgrows its layer.

> Evidence note: triggered by a seed post (Alok Sharan, 2026-12-29, https://lnkd.in/p/d7WCzmpH) whose four-layer framing matches AWS's own decision-guide layering; the post carries a standing book-promotion footer, so treat it as a pointer, not a source. Corrections that matter in code: AgentCore is 13 services, not the commonly listed 7; fine-tuning is **not** SageMaker-only (Bedrock offers model customisation and Custom Model Import — SageMaker AI is the deeper-control path); several familiar pieces are closed to new customers and must not be designed in as defaults — Bedrock Agents Classic (new agents go to AgentCore), SageMaker Model Monitor/Clarify/Debugger and friends, Amazon Q Business (migrate to Quick) and Q Developer IDE plugins (migrate to Kiro; console Q became the AWS assistant), all with 2026 closure dates in the sources below. Names lag even on AWS pages ("Amazon Quick Suite" still appears in the decision guide), so pin the current name and the former name in your runbooks.

## Intuition

Asking "Bedrock or SageMaker or AgentCore or Quick or Kiro?" is like asking "database or API server or dashboard or IDE?" — each answers a different question: *whose model, run how, for which user, built by whom?* Quick and Kiro are finished surfaces for employees and developers: no model to choose, no runtime to operate. Bedrock is a model API you build products on. AgentCore is where an agent you built runs in production with identity, memory, tools and policy. SageMaker AI is where a model that does not exist in any catalogue gets trained and served. A real estate usually needs several layers at once; the failures come from buying one layer to do another layer's job.

## How it works / Formal framework

- **Select per workload, most-managed first.** AWS's decision guide orders the layers by operational ownership: ready-to-use assistants (Quick, Kiro) → build apps/agents (Bedrock, AgentCore) → host/customise/train yourself (SageMaker AI → HyperPod → self-managed on EC2/EKS/ECS). Start at the most managed layer that meets the requirement; move down only when a named requirement — model control, latency, unit cost at volume, data residency, traffic shape, team ops capacity — forces it. "Use case" alone is not a criterion; cost model, Region/model availability and ops capacity are.
- **Boundary 1 — catalogue model vs your model.** If a catalogue model plus prompting, RAG (Knowledge Bases) and Guardrails meets the eval bar, stay on Bedrock: serverless, pay-per-use, no idle cost, cross-Region inference available. Cross to SageMaker AI when you need training on your data with full control of the loop, a non-catalogue architecture, custom inference economics at sustained volume, or classic ML (forecasting, fraud, ranking) that was never a foundation-model job. The middle rung is real: Bedrock model customisation and Custom Model Import let you tune or bring weights without owning serving — evaluate it before committing to endpoint operations.
- **Boundary 2 — model call vs agent runtime.** A Bedrock call is stateless inference; an agent needs session isolation, memory, tool access under identity and policy, tracing and evaluation. That is AgentCore's layer, and it is model- and framework-agnostic (Strands, LangGraph, CrewAI, Google ADK, OpenAI Agents SDK; models in or out of Bedrock; MCP and A2A). Do not rebuild Runtime/Gateway/Identity/Policy on raw Lambda/EKS unless a requirement AgentCore cannot meet is written down — that comparison is in [0425](0425-amazon-bedrock-agentcore-deep-dive.html); do not re-litigate it per project.
- **Boundary 3 — employee surface vs customer product.** Quick is for employees researching, analysing and automating internal work over company data (Index, Research, Flows, Automate, Quick Sight). The moment the user is your customer, the surface is your product: Bedrock for the model, AgentCore for the agent, your own UI, identity and billing. Building a customer-facing agent inside an employee BI surface strands you on the wrong identity model, branding, tenancy and pricing meter. Conversely, hand-building an internal analytics copilot on Bedrock + AgentCore when Quick already covers the job is months of undifferentiated work — compare against [analytics-agent engineering](0517-multi-step-analytics-agent-engineering-plan-explore-query-verify-and-drill-down.html) before building.
- **Boundary 4 — developer surface vs runtime.** Kiro (IDE/CLI/web forms; spec-driven workflow, steering files, agent hooks, MCP support, built on Bedrock) is where code gets written; it is not where production agents run. Its selection criterion versus generic coding-agent harnesses ([0232](0232-coding-agent-harnesses.html), [0460](0460-beyond-vibe-coding-disciplined-coding-agent-workflows.html)) is the spec artefact: requirements/design/tasks files that reviewers and CI can check, plus AWS-estate fit. Judge it on spec quality and review economics, not autocomplete speed.
- **Composition is the normal case.** The canonical hybrid: a catalogue model on Bedrock orchestrates, a specialist fine-tuned model on a SageMaker AI endpoint executes the narrow high-volume task, AgentCore runs the agent loop with Gateway-exposed tools (APIs/Lambda/MCP servers) under Identity + Policy, Quick serves employees the analytics view of the same data, and Kiro is how the team ships changes to all of it. Identity and data flow must be designed across the seams: who the agent acts as (AgentCore Identity, IdP-compatible), which data each layer may read (Knowledge Base sources vs Quick Index vs training data in S3), and where traces land (AgentCore Observability, OTEL-compatible).
- **Cost meters differ per layer — model them separately.** Bedrock on-demand is per-token with no idle cost; provisioned throughput trades flexibility for reserved capacity. SageMaker AI endpoints bill instance-hours whether traffic comes or not, which wins only above a utilisation break-even. AgentCore meters runtime/session and tool execution; Quick and Kiro are per-user productivity seats. A selection that compares only model price ignores the meter that actually dominates.

$$ C_{\text{Bedrock}} = T_{\text{in}} \cdot p_{\text{in}} + T_{\text{out}} \cdot p_{\text{out}} \qquad C_{\text{SageMaker}} = H_{\text{instance}} \cdot p_{\text{instance}} + C_{\text{storage}} $$

$$ \text{endpoint wins only if } \frac{\text{requests served}}{H_{\text{instance}}} > \frac{p_{\text{instance}}}{c_{\text{per-request, API}}} \qquad C_{\text{system}} = C_{\text{model}} + C_{\text{runtime}} + C_{\text{seats}} + C_{\text{ops}} $$

## Diagram

```text
Who is the user, and what job?
  |
  |-- Employee: research / BI / workflow -----> AWS Quick
  |      (Quick Sight, Research, Flows,        no model to manage
  |       Automate, Index)
  |
  |-- Developer: write / change code --------> Kiro
  |      (spec -> design -> tasks -> code)     not a production runtime
  |
  |-- Your product needs a model ------------> Amazon Bedrock
  |      (catalogue models, Knowledge Bases,   pay-per-token, serverless
  |       Guardrails, customisation, import)
  |
  |-- Your agent must run in production -----> Bedrock AgentCore
  |      (Runtime/Harness, Memory, Gateway,    any framework, any model
  |       Identity, Policy, Evals, Tracing)
  |
  |-- The model itself is yours to build ----> Amazon SageMaker AI
         (train, register, deploy, operate;    instance-hours, most control
          HyperPod for large-scale training)

Composition: Bedrock orchestrates + SageMaker specialist endpoint
             + AgentCore runtime/tools/policy + Quick for employees
             + Kiro for the team shipping it
Migration:   start most-managed -> move down one layer only when a
             named requirement (control, cost, latency, residency) forces it
```

## Worked example

Hypothetical (illustrative numbers only): a bank standardised on AWS needs (a) a customer support agent, (b) an employee analytics copilot, and (c) a custom fraud model. Selection by layer: (a) Bedrock catalogue model + Knowledge Bases over policy documents + Guardrails, run as an agent on AgentCore (Runtime session isolation, Gateway tools into account APIs, Identity so the agent acts as the authenticated customer, Policy rules for what it may never do, Evaluations on traces) — not Quick, because the user is a customer; not SageMaker, because no custom model is needed. (b) Quick over the warehouse with Quick Sight dashboards — refusing to build an internal copilot on Bedrock/AgentCore saves the team a quarter; the build-your-own path is revisited only if a requirement Quick cannot meet is named. (c) SageMaker AI: fraud is classic ML on proprietary labelled data, trained and registered there, served on an endpoint; later the support agent calls it as a Gateway tool, so the composed stack is Bedrock + AgentCore + SageMaker + Quick, shipped by a team using Kiro's spec files for the agent's tool contracts. Cost check for (c) vs a Bedrock call per transaction: at a hypothetical 40M transactions/month the endpoint's instance-hours are amortised to a fraction of per-token cost and latency is predictable; at 40k/month the same endpoint would idle and the API meter would win — the break-even inequality above, not model quality, decides. Migration trigger written down in advance: if the support agent's volume makes per-token cost exceed a provisioned/self-hosted path at equal eval scores, move the hot path down one layer (Bedrock provisioned throughput, then a SageMaker-hosted open model, then self-managed serving per [0437](0437-deploying-vllm-self-hosted-models-on-each-cloud.html)) and keep AgentCore unchanged — the runtime layer survives model-layer migrations, which is the point of separating them.

## Failure modes

- **Layer confusion, employee surface as product:** customer agent built in Quick/Q Business because it demoed fast; hits identity, tenancy, branding and meter walls in production. Defence: user test first — employee or customer?
- **Custom training where catalogue + RAG wins:** months of SageMaker pipeline for a task a Bedrock model with Knowledge Bases already passes evals on. Defence: eval the most-managed option first; training needs a named gap.
- **Fine-tuning split assumed clean:** team routes all tuning to SageMaker and misses Bedrock customisation/Custom Model Import, or vice versa. Defence: evaluate the middle rung explicitly.
- **Designing in closed services:** new build specifies Agents Classic, Model Monitor as the default drift step, Q Business or Q Developer IDE — all closed to new customers in 2026. Defence: check lifecycle status at design time; new agents → AgentCore, Q Business → Quick, Q Developer IDE → Kiro.
- **Partial AgentCore:** architecture uses only the famous 7 services and hand-builds code execution, browser, registry or optimisation that AgentCore already provides (13 total). Defence: check the full service list before building a component.
- **Meter blindness:** selection compares per-token price while endpoint idle hours, runtime sessions or per-seat costs dominate the bill. Defence: cost the system equation, per layer, at realistic utilisation.
- **Stale-name runbooks:** docs say QuickSight/Quick Suite/"SageMaker" (now the next-generation unified platform; the ML service is SageMaker **AI**) and on-call follows the wrong console. Defence: current name + former name pinned together.
- **Regulated-data shortcut:** "sensitive data, therefore SageMaker" (or the reverse) without checking controls — Bedrock runs in regulated settings with Guardrails, identity and residency configuration; the selector is requirements, not data label alone.

## Decision table

| Situation | Layer | Why |
|---|---|---|
| Employee research, BI, workflow automation | AWS Quick | Finished surface; no model/runtime to operate |
| Developer writing and changing code | Kiro | Spec artefacts + AWS-estate fit; judge on review economics |
| Product feature needs a foundation model | Bedrock (+ Knowledge Bases/Guardrails) | Catalogue choice, serverless, pay-per-use |
| Tuned/imported weights, still want managed serving | Bedrock customisation / Custom Model Import | Middle rung before owning endpoints |
| Agent in production: identity, memory, tools, policy, evals | AgentCore | Runtime layer; model/framework-agnostic |
| Custom ML model, full training/serving control | SageMaker AI (HyperPod at scale) | Your model, your loop, instance-hour economics |
| Sustained volume, endpoint utilisation above break-even | SageMaker/self-hosted hot path, AgentCore unchanged | Meter maths, not model fashion |
| New agent / employee copilot / coding tool in 2026+ | AgentCore / Quick / Kiro | Agents Classic, Q Business, Q Developer IDE closed to new customers |

## Sources

- Seed trigger: Alok Sharan, 2026-12-29, https://lnkd.in/p/d7WCzmpH — four-layer framing only; book-promotion footer noted; facts below are from AWS primary sources.
- Primary: AWS Decision Guide, Choosing a generative AI service (updated 2026-11-14) — layering, per-workload selection, Agents Classic closure. https://docs.aws.amazon.com/decision-guides/latest/decision-guides/genai-guide.html
- Primary: AgentCore overview (13 modular services) https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html ; FAQs https://aws.amazon.com/bedrock/agentcore/faqs
- Primary: AWS Quick rename (2026-11-09) https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-quick-aws-quick ; what is AWS Quick https://docs.aws.amazon.com/quick/latest/userguide/what-is.html ; Q Business availability change https://docs.aws.amazon.com/amazonq/latest/qbusiness-ug/qbusiness-availability-change.html
- Primary: Kiro documentation overview https://aws.amazon.com/documentation-overview/kiro ; Q Developer IDE end of support https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/q-developer-ide-end-of-support.html
- Primary: SageMaker AI rename / next-generation SageMaker https://aws.amazon.com/blogs/aws/introducing-the-next-generation-of-amazon-sagemaker-the-center-for-all-your-data-analytics-and-ai/ ; SageMaker AI feature lifecycle (Model Monitor et al. closed to new customers 2026-07-30) https://aws.amazon.com/sagemaker/ai/features
- Primary: Knowledge Bases + Guardrails https://aws.amazon.com/about-aws/whats-new/2024/05/knowledge-bases-amazon-bedrock-configure-guardrails/
- Cross-links in this site: [Bedrock + AgentCore deep-dive](0425-amazon-bedrock-agentcore-deep-dive.html), [model catalogues and deployment types compared](0428-model-catalogues-and-deployment-types-compared.html), [coding-agent harnesses](0232-coding-agent-harnesses.html), [beyond vibe coding](0460-beyond-vibe-coding-disciplined-coding-agent-workflows.html), [analytics-agent engineering](0517-multi-step-analytics-agent-engineering-plan-explore-query-verify-and-drill-down.html), [self-hosted vLLM per cloud](0437-deploying-vllm-self-hosted-models-on-each-cloud.html), [model persistence and serving](0131-model-persistence-and-serving-rest-endpoint.html).
- Cross-site companions: AI PM layer/user decision, https://atharvagondkar.github.io/ai-pm-syllabus/0527-choosing-inside-aws-bedrock-vs-sagemaker-ai-vs-agentcore-vs-aws-quick-vs-kiro-layer-user-and-composition.html · https://atharvagondkar.github.io/system-design-syllabus/ · https://atharvagondkar.github.io/ai-interview-questions/
