---
title: Token budgeting and token economics (yield per token)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 49
---
# Token budgeting and token economics (yield per token)

> B4. Prompt and context engineering [P0/L2, P1/L3]

## Definition
Token budgeting allocates a finite context and cost budget across system instructions, retrieved evidence, history, tool outputs, and generated response. Token economics evaluates value per token — yield per token: the quality or revenue gained from each block of tokens relative to its cost in money, latency, and distraction risk. It turns context assembly from intuition into an optimisation problem.

## Intuition
Tokens are shelf space in a small shop. Every product stocked displaces another and costs rent. A 4,000-token document that raises accuracy by half a point may be worse stock than a 300-token summary raising it by two points. Yield per token asks, for each block: what does this earn, per unit of shelf it occupies?

## How it works / Formal theory
Costs scale with input plus output tokens at provider prices, with output typically priced several times input; latency grows with input length (prefill) and output length (decode, usually dominant). Prompt caching discounts repeated prefixes, changing the economics of long stable system prompts. Measure marginal yield by ablation: remove or shrink one block, measure quality delta on an eval set, divide by tokens saved.

```
yield_per_1k_tokens(block) = quality_delta_from_block / (tokens_block/1000)
cost_per_request = in_tokens*P_in + out_tokens*P_out (+ cache adjustments)
optimise: fund blocks in descending yield until budget or diminishing returns
```

Diminishing returns are the norm: the first retrieved chunk may add 20 points of accuracy, the tenth adds 0.2. The optimal context is where marginal yield crosses your cost threshold, rarely at the window limit. Apply the same logic to output: verbose reasoning and formatting consume the priciest tokens and user patience.

## Diagram

```text
+-----------------------------+
| Context blocks              |
+-----------------------------+
               |
               v
+-----------------------------+
| Measure yield per 1k tokens |
+-----------------------------+
               |
               v
+-----------------------------+
| Fund highest yield first    |
+-----------------------------+
               |
               v
+-----------------------------+
| Cut low-yield blocks        |
+-----------------------------+
               |
               v
+-----------------------------+
| Within token budget         |
+-----------------------------+
```

## Worked example
Hypothetical: a support assistant uses 9,000 input tokens per request. Ablation shows: system prompt 800 tokens (essential), retrieved chunks 6,000 tokens (top-3 chunks give +18 points, chunks 4–10 give +0.6), history 2,200 tokens (summary of 500 performs identically). Cutting to top-3 chunks plus history summary yields 3,100 input tokens, accuracy within 0.4 points, cost per request down roughly 60%, p95 latency from 5.8s to 3.1s. The removed tokens had near-zero or negative yield once distraction is counted.

## Comparisons & trade-offs
| Block | Typical yield | Cost driver | Optimisation |
|---|---|---|---|
| System/policy | High, fixed | Repeated every request | Cache prefix, trim prose |
| Retrieved evidence | High then diminishing | Chunk count × size | Rerank, top-k by yield |
| History | Medium, decays | Grows unbounded | Summarise, structured state |
| Tool outputs | Variable | Raw JSON dumps | Project needed fields |
| Reasoning/output | Task-dependent | Priciest tokens, latency | Budget thinking, terse format |
| Few-shot exemplars | High for format | Repeated | Cache, prune to diverse set |

## Failure modes & traps
- Filling the window because it exists; paying for distraction.
- Optimising token cost while ignoring failure cost: cheap wrong answers trigger human handling that dwarfs token spend.
- No per-block token accounting, so growth in one block silently starves others.
- Long outputs by default; verbosity is the most expensive habit.
- Ignoring cache economics: a stable long prefix may be nearly free, a varying one full price.
- Cutting evidence below the accuracy cliff to hit an arbitrary cost target.

## Practical playbook
Instrument every request with token counts per block, model, cache hit rate, latency, and outcome, then review yield monthly as prices and models change. Run ablation studies quarterly or on major changes: each block removed or halved, quality measured on the golden set with slices. Set budgets per route — a classification call and a research call deserve different envelopes — and enforce them in assembly code with truncation policies that drop lowest-yield content first. Negotiate and design around pricing structure: cache-friendly prompt layout (stable prefix first, variable content last), batch APIs for offline work at discounted rates, and smaller models for routing or summarisation steps. Report cost per successful task alongside token counts so finance and quality conversations share one number.

A useful discipline is a token budget table per feature, reviewed like a financial budget: allocation per block, actuals from production logs, variance explanations, and the quality effect of the last change. Teams that keep this table catch the common drift where a new retrieval source or longer system prompt quietly doubles cost over a quarter. Pair it with alerts on cost per successful task by route, so an expensive regression pages someone before the invoice does. When a cheaper model launches, re-run the yield analysis rather than assuming the old allocation still holds; relative prices change optimal design.

## Interview follow-ups
**Q1: Define yield per token.** Marginal quality gain attributable to a context block divided by its token count, measured by ablation; fund highest-yield blocks first.
**Q2: When is more context negative value?** When distraction, staleness, or contradiction outweighs added evidence; accuracy curves often peak then decline with chunk count.
**Q3: Output tokens cost more — implications?** Constrain verbosity, structure outputs, budget reasoning, and stream so perceived latency drops even if total tokens do not.
**Q4: How does caching change design?** Put stable content first to maximise prefix cache hits; keep variable user content at the end.
**Q5: Cost cut versus quality risk?** Compare against cost per successful task including human fallback; token savings that raise failures are false economy.

## Cheat sheet
- Yield/1k tokens = quality delta ÷ tokens; measure by ablation.
- Diminishing returns: optimal context is below window size.
- Output tokens: priciest and slowest; budget them.
- Stable prefix first for cache hits.
- Headline metric: cost per successful task, not cost per token.
