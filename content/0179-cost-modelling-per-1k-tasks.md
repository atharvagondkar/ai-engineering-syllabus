---
title: Cost modelling per 1k tasks
group: TRACK C — AI Engineering (builder track)
order: 179
---
# Cost modelling per 1k tasks

## Definition
Cost modelling per 1k tasks estimates the fully loaded cost of completing a thousand units of user-visible work — a resolved ticket, an extracted document, a generated report — rather than per token or per API call. It aggregates model tokens across all calls in the workflow, retries, tool and retrieval costs, infrastructure, human review, and failure rework, divided by successful tasks. This is the number that decides pricing, routing, fine-tuning, and whether a feature survives finance review.

## Intuition
Per-token prices are ingredient costs; per-task cost is the price of the meal including the chef, the wasted attempts, and the dishes sent back. Agent workflows make this vivid: a task might take nine model calls, two retries, and a human approval, so quoting the model's token price understates reality by an order of magnitude. Teams that model per task make calm decisions; teams that model per token get surprised by invoices.

## How it works / Formal theory
Build the model bottom-up from measured workflow traces:

```text
cost_per_task = Σ_calls (input_tokens×p_in + output_tokens×p_out)
              + retrieval/tool fees + infra allocation
              + P(human review) × review_cost
              + P(failure) × rework_cost
cost_per_1k_successful = 1000 × cost_per_task / success_rate
```

Use distributions, not means alone: p95 task cost matters for margins on heavy users. Separate fixed costs (fine-tuning, evaluation, engineering amortised) from marginal costs, and state the volume assumption — unit cost at 10k tasks/month differs from 10M. Sensitivity analysis over the big drivers: output length, escalation rate in cascades, cache hit rate, retry rate, human-review percentage. Compare architectures on cost per successful task at equal quality, since a cheaper system with lower success may cost more per success.

## Diagram

```text
  cost/task = SUM over calls (in_tokens x p_in + out_tokens x p_out)
            + retrieval/tools + retries + human review share
  cost/1k tasks = 1000 x cost/task   (report p50 and p95, not mean)
  levers: smaller model, caching, shorter context, fewer retries,
          batch/async where latency allows
```

## Worked example
Hypothetical: an invoice-extraction feature. Per task: OCR $0.004, extraction call 1,800 input / 350 output tokens at blended prices $0.006, validation call $0.002, retries on 8% of tasks adding $0.0006 average, human review on 5% at $0.80 per review adding $0.04 — review dominates. Total ≈ $0.053 per task; success rate 96% gives ≈ $55 per 1k successful extractions. Cutting review to 2% via better confidence routing saves more than any model swap; switching extraction to a fine-tuned small model saves $0.0045/task. The model tells you where to optimise: review policy first, model second.

## Comparisons & trade-offs
| Cost view | Good for | Blind spot |
|---|---|---|
| Per-token price | Comparing models roughly | Workflow multipliers, failures |
| Per-call cost | API budgeting | Multi-call tasks, retries |
| Per-1k tasks | Pricing, architecture choices | Needs trace data |
| Per-1k successful tasks | True unit economics | Success definition discipline |
| Fully loaded (incl. humans) | Make/buy, staffing | Allocation arguments |

## Failure modes & traps
Counting only model tokens while human review, support, and rework dominate. Using mean tokens when a heavy tail of agent loops drives spend; cap and measure p95. Ignoring failed tasks' costs — they consumed tokens too. Cache hit rates assumed from benchmarks rather than measured. Price changes and model deprecations invalidating the model silently; date-stamp assumptions. Engineering time excluded from self-hosting comparisons, or double-counted against APIs. Currency, tax, and regional pricing ignored in global rollouts. And optimising cost per task by degrading quality until success rate quietly eats the saving.

## Interview follow-ups
**Q: Why per task not per token?** A: Users buy outcomes; workflows multiply calls, retries, tools, and human review. Per-task exposes the real drivers.
**Q: Biggest cost drivers typically?** A: Output tokens, escalation/review rates, retry loops, and long prompts — measured from traces, not assumed.
**Q: How do you compare architectures fairly?** A: Cost per successful task at equal quality, same eval set, including failure and rework costs.
**Q: Fixed versus marginal costs?** A: State volume assumptions; fine-tuning and infra amortise, tokens and review scale linearly.
**Q: How do you keep the model honest?** A: Reconcile monthly against actual invoices and trace data; investigate variance beyond a few percent.

## Implementation notes
Instrument workflows to emit per-task cost records: tokens by call, model, cache hits, retries, review outcome. Without traces, cost modelling is astrology. Build a small spreadsheet or notebook model with explicit drivers and sensitivity tables that product and finance can interrogate. Set budgets and alerts per feature and per customer segment; a single abusive or looping integration should trip alarms before the monthly invoice. Price tiers and rate limits should derive from per-task costs with margin for tail behaviour. Re-run the model on every model, prompt, or routing change — changes that look free in quality reviews move unit economics. Include evaluation and monitoring costs in fixed costs; quality infrastructure is part of the product. Finally, present ranges with assumptions rather than false-precision point estimates, and name the two or three drivers that would change the decision.

Present cost models with the decision they inform: the volume at which fine-tuning breaks even, the review rate at which human oversight dominates, the cache hit rate needed to justify its complexity. Sensitivity tables over two or three drivers communicate more than a precise-looking single figure. Also separate costs you control from pass-through costs, and track realised savings after optimisation work against the model's prediction; a model never validated against outcomes drifts into fiction. When pricing a product, add margin for the tail: heavy users and pathological tasks concentrate cost, so per-user caps or fair-use limits protect unit economics.

## Cheat sheet
- Cost per 1k successful tasks = all-in task cost ÷ success rate × 1000.
- Include retries, tools, retrieval, human review, rework.
- Human review and escalation rates often dominate token costs.
- Compare architectures at equal quality; state volume assumptions.
- Reconcile against invoices; date-stamp price assumptions.
