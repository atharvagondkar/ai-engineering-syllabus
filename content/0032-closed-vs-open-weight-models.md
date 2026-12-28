---
title: Closed vs open-weight models
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 32
---
# Closed vs open-weight models

> B3. LLM and foundation-model fluency [P0/L2]

## Definition
Closed models are accessed via API; weights, training data, and architecture details are proprietary. Open-weight models publish downloadable weights under some licence (not necessarily open-source: training code/data may remain closed). The choice trades capability ceiling and operational simplicity against control, customisation, data residency, and cost structure.

## Intuition
Closed = renting a managed service with the strongest models and someone else's GPUs. Open-weight = owning the engine: run it in your VPC, fine-tune freely, inspect behaviour, but you operate serving, scaling, security patching, and capability gaps. Many production systems mix both: open models for high-volume/private workloads, closed frontier for hardest reasoning.

## How it works / Formal theory
Economics: closed pricing per token scales linearly with usage, zero fixed cost; self-hosting has fixed GPU infra cost, marginal cost near zero until utilisation saturates:
```
Break-even volume ≈ monthly_infra_cost / (api_cost_per_request − marginal_selfhost_cost)
```
Utilisation is decisive: GPUs idle at night waste fixed cost; batching/quantisation (int8/int4, AWQ/GPTQ) raise throughput per GPU. Serving stack: vLLM/TensorRT-LLM-style continuous batching, KV-cache management, tensor parallelism for large models. Fine-tuning freedom: full FT/LoRA on open weights vs provider-limited fine-tuning APIs for closed. Reproducibility: open weights pin exactly; closed APIs may update/deprecate versions. Safety: closed providers ship alignment, filters, abuse monitoring; open deployments own guardrails and misuse prevention, and weights can be fine-tuned to remove refusals — a governance consideration for release and internal use. Licence spectrum: Apache-2.0/MIT permissive; custom licences with user-count/commercial restrictions; research-only terms. "Open" claims require licence reading.

Capability gap dynamics: frontier closed models typically lead open weights by months on hardest reasoning/multimodal tasks, while open models often suffice for bounded production tasks, especially fine-tuned. Evaluation on your tasks, not leaderboard gaps, decides.

## Diagram

```text
+--------------------------+
| Model sourcing           |
+--------------------------+
              |
              v
+- [Closed API: vendor hosts]
+- [Open-weight: you host]
`- [Hybrid: route by task]
```

## Worked example
Hypothetical: internal document processing, 5M requests/month, sensitive data, avg 2,000 in / 300 out tokens. Closed mid-tier API at hypothetical $0.50/$1.50 per 1M: cost/request=(2000×0.5+300×1.5)/1e6=$0.00145 → $7,250/month, plus residency review for external processing. Open 32B-class model self-hosted: 4×H100-class GPUs ≈ $14k/month cloud, utilisation 55% at peak-shaped traffic, fine-tuned accuracy matches API on narrow task, data stays in VPC. At 5M requests API is cheaper; at 15M requests self-host wins and residency simplifies. Decision: API now with abstraction layer, self-host pilot in parallel, revisit at volume trigger. Break-even arithmetic, not ideology, drives the roadmap.

Security posture differs by route: closed APIs concentrate risk in data-sharing terms, provider breach impact, and prompt-log retention; self-hosting concentrates risk in your own serving stack — unpatched dependencies, model-file supply chain, GPU infrastructure access. Threat-model both honestly. Portability work — abstraction layers, portable eval sets, prompt templates separated from model-specific quirks — buys negotiating leverage and migration options whichever route starts. Many teams deliberately run a small open model in production alongside closed APIs to keep self-hosting competence warm before they need it at scale.

Benchmark open candidates after quantisation and with production serving stack; paper scores at bf16 single-stream mislead capacity planning.

Contract terms for closed models should cover version deprecation notice, data retention, sub-processors, and exit assistance; for open models, archive weights, tokenizer, and licence text with the deployment so future audits can reconstruct exactly what ran.

Energy and carbon accounting increasingly enters procurement: self-hosting efficiency depends on utilisation and hardware generation, while API providers vary in reporting transparency.

Talent and on-call burden belong in total cost of ownership for self-hosting, explicitly estimated.

A staged strategy reduces risk: start closed for speed and capability proof, instrument usage and evals, then migrate proven high-volume slices to open models where economics/residency justify, keeping frontier API for hard tail. Each migration slice reuses the same golden eval set, so quality deltas are measured rather than assumed, and rollback remains a routing change.

## Comparisons & trade-offs
| Dimension | Closed API | Open-weight self-hosted |
|---|---|---|
| Capability ceiling | Frontier, fastest updates | Lags frontier, fine-tune closes task gaps |
| Cost shape | Per-token variable | Fixed infra, utilisation-sensitive |
| Data control | Provider terms/regions | Full residency control |
| Customisation | Prompting, limited FT APIs | Full FT/LoRA, architecture access |
| Ops burden | Minimal | Serving, scaling, patching, on-call |
| Reproducibility | Version pinning varies | Exact weights pinned |
| Safety tooling | Provider filters/alignment | Build your own guardrails |
| Licence risk | Terms changes, deprecation | Licence terms per model |

## Failure modes & traps
Self-hosting without utilisation maths (idle GPUs cost more than API); assuming open-weight = open-source licence freedom; ignoring serving engineering (batching, quantisation, observability) in cost estimates; closed-API dependency without fallback/deprecation plan; data-residency assumptions without reading retention/training-use terms; fine-tuning open model and losing safety alignment unnoticed. Also talent: operating GPU serving reliably needs skills the API route avoids.

## Interview follow-ups
**Q1. Break-even logic?** Fixed infra vs per-token API cost at forecast volume/utilisation; include ops labour and fine-tuning value.
**Q2. When open-weight clearly wins?** Strict residency, high steady volume, deep customisation, reproducibility/audit needs.
**Q3. When closed clearly wins?** Frontier capability, spiky/low volume, small team, fastest time-to-market.
**Q4. Licence diligence?** Commercial use, scale thresholds, redistribution, output restrictions; "open-weight" ≠ Apache-2.0.
**Q5. Hybrid portfolio?** Open for volume/private, closed for hard cases, router + shared eval set governing both.

## Deep dive — derivations, edge cases and decision rules

The economics reduce to fixed versus variable cost, but only after utilisation is made explicit. Let a self-hosted deployment cost $F$ per month all-in — GPUs, storage, networking, serving platform, on-call and patching time — with marginal cost $v$ per request for power and wear, while an API charges $p$ per request at your token mix. Break-even volume is

$$Q^* = \frac{F}{p-v}, \qquad \text{self-host wins only if sustained } Q > Q^* \text{ at acceptable latency.}$$

The qualifier matters: $F$ buys a fixed throughput ceiling. If peak demand exceeds that ceiling you must either over-provision (raising $F$) or queue (raising latency), whereas an API converts peaks into variable spend subject to rate limits. Effective cost per request for self-hosting is $F/Q+v$, which explodes as utilisation falls; a cluster sized for the weekday peak and idle at night may run at 25% average utilisation, quadrupling the fixed cost attributed to each request. Quantisation and continuous batching shift the ceiling: moving weights from bf16 to int4 roughly quarters weight memory, letting a larger model fit or more replicas share a GPU, but the quality cost of quantisation is slice-dependent and must be measured on reasoning, code and low-resource-language subsets, not just average perplexity.

**Second worked example (hypothetical).** A support workload can use a closed API at an effective \$0.006/request, or self-host an open-weight model on a cluster costing \$18,000/month in GPUs plus \$6,000/month of platform and on-call time, so $F=\$24{,}000$, with $v=\$0.001$. Break-even is $24{,}000/(0.006-0.001)=4.8$M requests/month. At 3M requests the API costs \$18,000 against \$27,000 self-hosted; at 8M the API costs \$48,000 against \$32,000, so self-hosting saves \$16,000/month. Sensitivity to utilisation is brutal, however: if the cluster's latency-safe capacity is 10M requests/month, 8M implies 80% average utilisation, leaving little headroom for bursts — queueing delay grows roughly like $1/(1-\rho)$ in utilisation $\rho$, so moving from $\rho=0.7$ to $\rho=0.9$ triples waiting time. A safer 60% ceiling caps useful volume at 6M requests, where self-hosting costs \$30,000 versus \$36,000 for the API — still ahead, but by \$6,000, not \$16,000. Memory arithmetic bounds the design before economics begin: a 70B-parameter model needs about 140 GB for bf16 weights alone, about 70 GB at int8 and 35 GB at int4, before KV cache, activations and fragmentation; fitting on one 80 GB GPU therefore forces quantisation or tensor parallelism across GPUs, each with its own latency and failure profile.

Failure modes differ by side. Closed APIs expose you to silent version changes, deprecation timelines, regional outages, rate-limit cuts and terms that may restrict using outputs to train competing models; your prompts and data leave your boundary under the provider's retention policy. Open weights expose you to your own serving bugs, unpatched inference-stack vulnerabilities, licence traps — some "open" licences impose monthly-active-user thresholds, attribution, acceptable-use clauses or field-of-use limits — and the safety burden: alignment behaviour you fine-tune away is yours to defend, and anyone with the weights can remove refusals, which matters for internal misuse controls. Reproducibility cuts the other way: pinned open weights plus a pinned serving stack reproduce behaviour exactly, valuable for regulated audit, while an API alias may not. Capability gaps are also time-varying; last year's conclusion that open models lag on tool use or long-context reasoning expires quickly, so the comparison has a shelf life.

Decision rules: (1) if data cannot leave your boundary, or you need weight-level fine-tuning or exact reproducibility, self-host or use a private deployment and treat cost as secondary; (2) choose the API when volume is uncertain, spiky, or below roughly $1.5\,Q^*$, because the option value of zero fixed cost outweighs unit savings; (3) self-host when sustained volume exceeds $Q^*$ at no more than about 60–70% latency-safe utilisation and you can staff serving and security patching; (4) read the actual licence for scale thresholds and output-use restrictions before architecture work, not after; (5) hybrid routing — open model for high-volume bounded tasks, closed frontier for the hard tail — is the default when neither side dominates. Revisit quarterly, since API price cuts move $Q^*$ as surely as your own growth does.

### Sources
- Meta, Llama 3.3 Community License Agreement: https://dev.meta.ai/llama/llama3_3/license
- Apache Software Foundation, Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0

## Cheat sheet
- Closed: capability + simplicity, per-token cost, provider terms. Open: control + customisation, fixed infra + ops.
- Break-even = infra / (API cost − marginal cost); utilisation decides.
- Read the licence; open-weight ≠ open-source.
- Pin versions either way; plan fallback and migration.
- Mix by workload; evaluate on your tasks.
