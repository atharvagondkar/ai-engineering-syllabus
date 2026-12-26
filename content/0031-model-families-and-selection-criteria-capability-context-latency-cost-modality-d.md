---
title: Model families and selection criteria (capability, context, latency, cost, modality, data residency, licence)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 31
---
# Model families and selection criteria (capability, context, latency, cost, modality, data residency, licence)

> B3. LLM and foundation-model fluency [P0/L2]

## Definition
Model selection is choosing among foundation-model families (frontier closed APIs, open-weight models, small/specialised models, embedding/reranker/guardrail models) against criteria: task capability on your evals, context length, latency (time-to-first-token, tokens/second), cost per request at volume, modality support, data residency/privacy terms, licence, reliability/SLA, and operational fit.

## Intuition
There is no best model, only best fit for a workload profile. A frontier reasoning model is wasted on ticket classification; a small model is dangerous for open-ended legal drafting. Selection is an engineering procurement exercise: define workload, build eval set, bake off candidates, compute unit economics at forecast volume, check legal/residency constraints, plan fallback and migration.

## How it works / Formal theory
Unit economics:
```
Cost/request = (input_tokens × p_in + output_tokens × p_out)/1e6   (+ cached-input discounts)
Monthly cost = cost/request × volume × (1 + retry_rate)
Latency ≈ TTFT + output_tokens / decode_rate
```
Capability evaluation: task-specific golden set (200–1000 cases) with rubric/exact scoring, slice analysis (language, difficulty, edge cases), safety/refusal checks. Public benchmarks are screening signals only — contamination and distribution mismatch are routine. Context needs: measure actual prompt+output token distributions (p50/p95/p99), not headline window size; long-context quality degrades before the limit. Modality: text, image, audio, document understanding quality varies sharply by family. Data residency: where prompts are processed/stored, training-use opt-outs, retention, regional endpoints (e.g., EU/India regions), VPC/private deployment options. Licence: open-weight licences range permissive (Apache-2.0/MIT) to custom terms restricting scale/use; closed API terms govern output ownership, competing-model training restrictions, rate limits. Reliability: uptime SLA, rate-limit headroom at peak, version pinning/deprecation policy, fallback model routing.

Portfolio pattern: router sends easy/high-volume traffic to small/cheap models, hard cases to frontier; embedding + reranker + generator + guardrail models each selected separately. Re-evaluate quarterly: prices/capabilities shift fast; abstraction layer over providers reduces switching cost but must not hide model-specific behaviour differences (prompts need re-validation per model).

## Diagram

```text
+----------------------------+
| Task requirements          |
+----------------------------+
               |
               v
+----------------------------+
| Candidate model families   |
+----------------------------+
               |
               v
+----------------------------+
| Eval: quality/cost/latency |
+----------------------------+
               |
               v
+----------------------------+
| Licence + residency check  |
+----------------------------+
               |
               v
+----------------------------+
| Select + fallback          |
+----------------------------+
```

## Worked example
Hypothetical: document Q&A, 2M requests/month, avg 3,000 input / 400 output tokens. Frontier model at hypothetical $3/$15 per 1M in/out tokens: cost/request = (3000×3+400×15)/1e6 = $0.015 → $30k/month, eval accuracy 89%, p95 latency 6 s. Mid-tier model $0.30/$1.20: $0.00138/request → $2.8k/month, accuracy 84%, p95 2.5 s. Small fine-tuned open model self-hosted: infra $4k/month fixed, accuracy 82% on narrow domain, data never leaves VPC. Routed design: mid-tier default, frontier for low-confidence/complex (12% traffic): blended accuracy 87.5%, cost ~$6.1k/month. Residency requirement (financial documents, India region processing) eliminates one candidate regardless of score. Decision documented with eval set, economics, and re-evaluation date.

Selection governance should produce a short decision record: candidates considered, eval set version, scores by slice, economics at forecast volume, constraint checks, chosen model plus fallback, and re-evaluation trigger (date, volume, or price change). This prevents re-litigating choices from memory and makes migration a planned event. Rate-limit and quota headroom at peak traffic, support escalation paths, and incident history belong in scoring for customer-facing workloads. Where two models tie on quality, prefer the one with better versioning discipline, regional availability, and contractual clarity — operational maturity is a capability.

Include human-review cost in comparisons: a cheaper model needing twice the review rate may cost more end-to-end.

Revisit selection when workload mix shifts; yesterday's optimal model rarely stays optimal.

Document rejected candidates and reasons; constraints change, and yesterday's reject may become tomorrow's fit.

## Comparisons & trade-offs
| Criterion | Frontier closed | Mid/small API | Open-weight self-hosted |
|---|---|---|---|
| Capability | Highest, reasoning/multimodal | Good for bounded tasks | Varies; fine-tunable |
| Cost at volume | Highest per token | Low | Fixed infra, utilisation-sensitive |
| Latency | Moderate, provider-dependent | Fast | Controlled, hardware-bound |
| Data residency | Regional endpoints, terms vary | Similar | Full control |
| Licence/ownership | API terms | API terms | Licence-specific, weights held |
| Ops burden | Minimal | Minimal | Serving, scaling, patching |
| Lock-in | Prompt/behaviour coupling | Similar | Lower, but ecosystem coupling |

## Failure modes & traps
Selecting on public benchmarks/demo prompts; ignoring output-token cost dominance; headline context window mistaken for usable quality; residency/licence checked after build; single-provider dependency without fallback or version pinning (silent model updates change behaviour); rate limits discovered at launch peak; eval set too small/easy to distinguish candidates; total cost ignoring retries, guardrails, embeddings, and human review. Also capability creep: using frontier model everywhere because selection work felt expensive — at volume, selection pays for itself monthly.

## Interview follow-ups
**Q1. Bake-off design?** Golden eval set from real traffic, rubric scoring, slice analysis, latency/cost measurement, safety checks, pre-registered decision criteria.
**Q2. Cost modelling essentials?** Token distributions p50/p95, input/output prices, cache discounts, retries, volume forecast, guardrail/embedding add-ons.
**Q3. Residency/licence checks?** Processing region, retention/training-use terms, output ownership, open-weight licence restrictions, audit rights.
**Q4. Router portfolio rationale?** Match spend to difficulty; blended accuracy/cost beats single-model extremes on mixed traffic.
**Q5. Migration readiness?** Provider abstraction, pinned versions, portable eval set, prompt re-validation per model, fallback routing tested.

## Cheat sheet
- Select on your evals + unit economics + residency/licence, not leaderboards.
- Cost/request from token distributions; output tokens dominate latency and often cost.
- Portfolio routing: small default, frontier escalation, separate embedding/guardrail choices.
- Pin versions, plan fallback, re-evaluate quarterly.
- Constraints (residency, licence, SLA) eliminate candidates before scoring.
