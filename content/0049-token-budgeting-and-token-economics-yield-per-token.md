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

## Deep dive — derivations, edge cases and decision rules

Yield per token is a marginal concept, and the optimisation it implies is a knapsack with diminishing returns. Let quality $Q(t_1,\dots,t_k)$ depend on tokens allocated to each context block. At an interior optimum, the marginal quality per token is equal across blocks and equal to the shadow price of the budget:

$$\frac{\partial Q}{\partial t_1}=\frac{\partial Q}{\partial t_2}=\dots=\lambda$$

If retrieved chunks return 0.9 points per thousand tokens at the margin while history returns 0.1, moving a thousand tokens from history to chunks gains quality at constant cost. Teams rarely estimate these derivatives, but ablation approximates them: shrink or remove one block, measure $\Delta Q$ on a fixed eval set, divide by tokens saved. Two measurement warnings matter. First, blocks interact — removing history hurts more when retrieval is weak — so ablate at the operating point you actually run. Second, quality deltas of a few tenths of a point need large eval sets to distinguish from noise; report yield with uncertainty, and treat statistically indistinguishable blocks as candidates for cutting on cost alone.

Money and latency price tokens differently. Input tokens are processed in parallel during prefill, so their latency cost is modest and sublinear in practice; output tokens are generated sequentially, each requiring a full decode step, so output length dominates both price — output is typically billed several times input — and user-perceived latency. A verbose reasoning trace or a JSON schema with long field names taxes the expensive side. Prompt caching inverts part of the input economics: a long stable prefix billed at cache-read rates can be cheaper than a short prefix re-sent uncached, but only if the prefix is byte-identical and reused within the cache lifetime, and cache writes may cost more than ordinary input. Break-even for caching a prefix of $n$ tokens reused $m$ times, with write multiplier $w$ and read multiplier $r$ relative to input price, is roughly $w + m r < m + 1$; at $w=1.25$ and $r=0.1$, a single reuse already wins, while at low reuse or short TTLs the write premium is wasted.

Hypothetical sensitivity analysis: a support assistant spends 9,000 input and 700 output tokens per request. Ablation yields per thousand tokens: system prompt, essential and uncuttable; retrieved chunks 1–3, +6.0 points; chunks 4–10, +0.09 points; raw history, +0.15 points; a 500-token history summary, +0.14 points at a quarter of the size. Cutting chunks 4–10 and summarising history saves about 5,900 input tokens for 0.7 points. Separately, constraining answers to a tighter schema cuts output from 700 to 420 tokens with no quality change, saving more money than the input cuts because of the output price multiplier, and reducing p95 latency from 5.8s to 3.4s. If traffic is spiky with long idle gaps, cache hit rates fall and the long system prompt should shrink; if traffic is steady, caching makes the same prompt nearly free. The right budget is a function of traffic shape, not just content.

Edge cases include tokeniser surprises — code, URLs, non-English text and numbers tokenise inefficiently, so character-based estimates mislead — and tool schemas that dwarf the visible prompt. Per-user or per-tenant budgets prevent one heavy workload from consuming shared rate limits. Cost regressions often arrive disguised as quality improvements when a prompt edit lengthens outputs; gate releases on cost per successful task, not cost per request, since a cheaper request that fails and retries is not cheaper.

Decision rules: measure marginal yield by ablation at the operating point and fund blocks in descending yield until marginal yield crosses your cost threshold; price output tokens separately and attack verbosity before input length; cache only stable, frequently reused prefixes and verify hit rates in production logs; set hard per-request and per-tenant token ceilings with graceful degradation. Recompute yields after model changes, because a stronger model often needs fewer exemplars and less retrieved context to reach the same quality, quietly shifting the optimum.

### Sources

- Anthropic, "Prompt caching" documentation — https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- Kwon et al., "Efficient Memory Management for Large Language Model Serving with PagedAttention" — https://arxiv.org/abs/2309.06180

## Cheat sheet
- Yield/1k tokens = quality delta ÷ tokens; measure by ablation.
- Diminishing returns: optimal context is below window size.
- Output tokens: priciest and slowest; budget them.
- Stable prefix first for cache hits.
- Headline metric: cost per successful task, not cost per token.
