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

## Deep dive — derivations, edge cases and decision rules

Cost per task is an expectation over a workflow, and its variance matters as much as its mean. If a task makes a random number of model calls — agent loops, retries, escalations — total cost is a sum of random terms, and heavy-tailed call counts produce heavy-tailed costs. Formally, with per-attempt cost $c$ and success probability $s$ per attempt, retries until success give expected attempts $1/s$ and expected model cost $c/s$; at $s = 0.8$ that is a 25% uplift, at $s = 0.5$ it doubles. Dividing by overall task success rate to get cost per successful task applies the same logic once more. Teams that budget on the median task systematically underfund the tail that actually generates the invoice.

$$E[C_{\text{task}}] = \sum_i E[\text{tokens}_i] \cdot p_i + \frac{c_{\text{attempt}}}{s} \cdot \mathbb{1}_{\text{retry}} + r \cdot C_{\text{review}}, \qquad C_{\text{1k success}} = \frac{1000 \cdot E[C_{\text{task}}]}{S}$$

Fixed costs enter through amortisation: a fine-tuning run or evaluation programme costing $F$ spread over $V$ tasks adds $F/V$ per task, which is why unit economics at pilot volume look nothing like unit economics at scale, and why make-versus-buy comparisons must state volume. Human review, with rate $r$ and cost $C_{\text{review}}$ typically orders of magnitude above token cost, is usually the dominant term and the dominant lever.

Hypothetical worked example: a support-ticket drafting workflow uses two model calls averaging 2,200 input and 500 output tokens in total. At hypothetical prices of \$2 per million input and \$8 per million output tokens, model cost is $2200 \times 2\times10^{-6} + 500 \times 8\times10^{-6} = \$0.0044 + \$0.004 = \$0.0084$ per task. Retrieval adds \$0.001, retries at 10% add about \$0.0009, and human review on 8% of tasks at \$1.50 per review adds \$0.12. Total is roughly \$0.130 per task; at 94% success, cost per 1k successful tasks is $1000 \times 0.130/0.94 \approx \$138$. Sensitivity: halving model prices saves \$0.0042 per task, about 3% of total. Cutting review rate from 8% to 4% through better confidence routing saves \$0.06 per task, about 46%. Doubling output length adds \$0.004, again minor. If success rate falls to 85%, cost per 1k successes rises to about \$153 even with identical spend — quality regressions are cost regressions. The sensitivity ranking, not the point estimate, is the deliverable.

Edge cases: free-tier abuse and looping integrations concentrating cost in a few accounts, so per-customer caps matter. Cache hit rates assumed from vendor examples rather than measured. Price cuts or deprecations invalidating last quarter's model. Self-hosting comparisons omitting engineering, on-call and idle-capacity costs, or double-counting them against APIs. Currency and regional pricing differences in global rollouts.

Decision rules: (1) Report cost per 1k successful tasks with p50 and p95 task cost, never token price alone. (2) Rank drivers by sensitivity; fund optimisation of the top driver first, which is often review or escalation rate. (3) State volume, success definition and price date on every model; re-run on model, prompt or routing changes. (4) Set per-feature and per-customer budget alerts at roughly 120% of modelled spend. (5) Reconcile against invoices monthly and investigate variance above 5% before trusting the model for pricing.

Attribution turns the cost model into a management tool. Tagging per-task cost records by feature, customer segment, model version and prompt version lets teams see whether a spend increase came from volume, token growth, escalation rate or price changes — four causes with four different owners. Without attribution, every invoice surprise becomes an argument; with it, the conversation starts from a waterfall chart. The same tags power chargeback or showback for internal platform teams, which changes incentives: product teams that see their per-task cost weekly make different prompt-length decisions than teams that never see a number.

### Sources
- [OpenAI API pricing](https://openai.com/api/pricing/)
- [Anthropic pricing documentation](https://docs.anthropic.com/en/docs/about-claude/pricing)

## Cheat sheet
- Cost per 1k successful tasks = all-in task cost ÷ success rate × 1000.
- Include retries, tools, retrieval, human review, rework.
- Human review and escalation rates often dominate token costs.
- Compare architectures at equal quality; state volume assumptions.
- Reconcile against invoices; date-stamp price assumptions.
