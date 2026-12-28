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

## Deep dive — derivations, edge cases and decision rules

Treat selection as constrained optimisation, not a leaderboard sort. For candidate $m$, measure task success $q_m$, p95 latency $L_m$, and fully loaded cost per request $c_m$ on the same frozen workload; residency, licence, modality and retention are usually non-compensatory gates, meaning a model that fails one is infeasible however cheap it is. Among feasible models, $m$ Pareto-dominates $n$ when it is at least as good on quality, latency and cost and strictly better on one. Only the Pareto frontier deserves debate. A scalar objective makes the remaining trade explicit:

$$\min_m \; c_m + \lambda_f(1-q_m) + \lambda_L \max(0, L_m-L_{\text{SLO}}) \quad \text{subject to gates}_m = \text{pass}$$

Here $\lambda_f$ is the expected cost of one failure — human review, refund, churn, rework — and $\lambda_L$ prices SLO breach. Teams that omit $\lambda_f$ systematically over-buy cheap tokens; teams that omit latency penalties discover that a reasoning tier which wins offline loses the interactive product. Estimate $c_m$ from token distributions, not averages alone: cost uses mean input and output tokens, but latency and rate-limit exposure are driven by p95/p99 output length, image counts, retry rate and cache-hit rate. Tokenisers also differ, so the identical document can bill materially different input counts across families; count tokens with each vendor's own tokeniser before comparing price sheets.

**Second worked example (hypothetical).** A claims-triage service sends 2M requests/month, averaging 1,800 input and 350 output tokens. Frontier model X costs \$2.50/\$10 per million input/output tokens, so $c_X=(1800\cdot2.5+350\cdot10)/10^6=\$0.0080$, or \$16,000/month. Small model Y at \$0.40/\$1.60 costs \$0.00128/request, or \$2,560/month. On the golden set X succeeds on 91% and Y on 87%. If each failure needs \$0.30 of human handling, failures add $180{,}000\cdot0.30=\$54{,}000$ for X and $260{,}000\cdot0.30=\$78{,}000$ for Y, giving totals of \$70,000 versus \$80,560: the frontier model wins despite costing 6.25 times more per token. Sensitivity flips the answer when failure is cheap: at \$0.05 per failure, totals are \$25,000 versus \$15,560 and Y wins clearly. The crossover is $\lambda_f^* = 13{,}440/80{,}000 = \$0.168$ per failure. Latency separates them further: with time-to-first-token 0.45 s and 55 tokens/s, X needs $0.45+350/55\approx6.8$ s typically and about 16.8 s at a 900-token p95, while Y at 0.18 s and 140 tokens/s needs 2.7 s and 6.6 s. If the product SLO is p95 under 8 s, X is infeasible for interactive traffic regardless of the cost calculation, but may still be right for the asynchronous queue.

Edge cases hide in the tails and in contract terms. A model with a 1M-token window but poor recall beyond 60k tokens fails the real context requirement; test effective context, not advertised context. Multimodal quality is slice-specific: chart reading, handwriting and low-resource languages can rank families differently from English text. Cached-input discounts only help if prefixes genuinely repeat and cache lifetime matches traffic; batch discounts only help deferrable work. Version pinning matters because an unpinned alias can change behaviour, refusal rates and output length overnight, invalidating both evals and unit economics. Data-residency gates must cover logs, abuse-monitoring retention, subprocessors and support access, not merely the inference region. Finally, rate limits are a capability: a cheaper model capped below peak requests-per-minute forces queueing or a second vendor, whose integration cost belongs in $c_m$.

Decision rules: (1) apply legal, residency, modality and licence gates before any scoring; (2) discard Pareto-dominated candidates; (3) compute $\lambda_f^*$ between the top two and ask whether the true failure cost is clearly above or below it — if it is near the crossover, prefer routing (small model first, escalate low-confidence or high-value cases) over a single-model bet; (4) require p95 latency headroom of at least 20–30% under SLO at forecast peak, not at average load; (5) re-run the bake-off on model-version change, price change, or a shift of more than roughly 10% in token mix, because each can move the crossover. Record the weights and thresholds used, so a later reversal is an auditable decision rather than a preference.

### Sources
- Anthropic, Claude models overview: https://platform.claude.com/docs/en/models/overview
- Liang et al., Holistic Evaluation of Language Models: https://arxiv.org/abs/2211.09110

## Cheat sheet
- Select on your evals + unit economics + residency/licence, not leaderboards.
- Cost/request from token distributions; output tokens dominate latency and often cost.
- Portfolio routing: small default, frontier escalation, separate embedding/guardrail choices.
- Pin versions, plan fallback, re-evaluate quarterly.
- Constraints (residency, licence, SLA) eliminate candidates before scoring.
