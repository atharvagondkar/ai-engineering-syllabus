---
title: Speculative decoding awareness
group: TRACK C — AI Engineering (builder track)
order: 174
---
# Speculative decoding awareness

## Definition
Speculative decoding accelerates autoregressive generation by having a small, fast draft model propose several tokens, which the large target model verifies in one parallel forward pass, accepting the longest correct prefix and resampling at the first disagreement. With rejection sampling done correctly, the output distribution is mathematically identical to sampling from the target model alone — speed without quality change, when acceptance rates are high enough to offset draft cost.

## Intuition
A junior drafter writes the next few words; the senior editor checks them all at a glance, approving the good run and fixing the first mistake. Checking five words takes barely longer than writing one from scratch, because the editor reads in parallel. When the drafter guesses the editor's style well — predictable text, code, structured output — pages fly. When the text is surprising, drafts get rejected and little is gained.

## How it works / Formal theory
Draft model q proposes tokens x1..xk autoregressively. Target model p scores all positions in one pass. Each token is accepted with probability min(1, p(xi)/q(xi)); on first rejection, resample from the adjusted distribution norm(max(0, p − q)), preserving exactness. Expected tokens per target pass depends on acceptance rate α:

```text
E[tokens per verification] ≈ (1 - α^(k+1)) / (1 - α)
α=0.8, k=5 -> ~3.7 tokens/pass;  α=0.5 -> ~1.9;  α=0.3 -> ~1.4
speedup ≈ E[tokens] / (1 + k × draft_cost/target_cost)
```

Draft sources: a small model from the same family/tokeniser, a distilled draft head (Medusa-style multiple heads, EAGLE-style feature prediction), or n-gram lookup from the prompt itself — effective for code editing and summarisation where output copies input spans. Verification is compute-parallel but memory still reads target weights once per pass, which is exactly the bottleneck being amortised.

## Diagram

```text
  draft model (small, fast) proposes k tokens:  t1 t2 t3 t4
                                  |
                                  v
  target model verifies all k in ONE parallel forward pass
     accept t1 t2 | reject t3 --> resample t3' from target dist.
  output distribution = target model's exactly; speed = acceptance
  rate x draft cheapness. Works when draft and target agree often.
```

## Worked example
Hypothetical: serving a 70B model at 28 tokens/sec per sequence. Adding an 8B draft with k=5 and measured acceptance 0.72 gave ~3.1 tokens per verification pass and 64 tokens/sec effective — 2.3× faster — at the cost of draft GPU memory and some throughput at high batch sizes, where the target GPU was already compute-saturated and speculation helped less. For JSON extraction traffic, acceptance hit 0.88 (predictable structure) and speedup reached 3×; for open-ended brainstorming at high temperature, acceptance fell to 0.45 and the feature was disabled for that route.

## Comparisons & trade-offs
| Variant | Draft source | Acceptance | Overhead |
|---|---|---|---|
| Small-model draft | Separate model, same tokeniser | Good if aligned | Extra memory, serving complexity |
| Medusa/EAGLE heads | Trained heads on target | Often higher | Training, engine support |
| N-gram/prompt lookup | Input text spans | High for copy-heavy tasks | Minimal; useless elsewhere |
| Self-speculative (layer skip) | Target's early layers | Moderate | Implementation complexity |

## Failure modes & traps
Enabling speculation at high batch sizes where verification compute competes with throughput — latency per user improves while total capacity falls. Draft and target tokeniser mismatch making verification invalid. Incorrect rejection sampling implementations that subtly change output distribution, breaking quality or safety tuning. Acceptance measured on benchmarks, not production traffic with its temperature and task mix. Draft model memory crowding KV cache, reducing concurrency enough to net-lose. And assuming speedup for short outputs where fixed overheads dominate.

## Interview follow-ups
**Q: Why is output distribution preserved?** A: Rejection sampling accepts draft tokens with probability min(1, p/q) and resamples rejections from the residual distribution — provably equivalent to target sampling.
**Q: When does it not help?** A: Low acceptance (high temperature, surprising text), compute-saturated high-batch serving, or draft cost too high relative to target.
**Q: Draft model choice?** A: Same tokeniser, much cheaper per token, distribution close to target — often a distilled or smaller sibling; or trained heads/n-gram lookup.
**Q: Effect on throughput vs latency?** A: Primarily latency per sequence; at saturation it can reduce total throughput, so gate by batch size or route.
**Q: Key metric?** A: Acceptance rate per workload and effective tokens/sec at production batch sizes, not in isolation.

## Implementation notes
Measure acceptance by route and temperature before enabling broadly; predictable structured traffic benefits most. Tune speculation length k empirically — longer drafts waste verification when acceptance is modest. Ensure the engine's implementation is distribution-exact if you rely on quality equivalence, and verify with output-distribution tests after upgrades. Account memory honestly: draft weights plus reduced KV headroom may lower max concurrency. Consider prompt-lookup for copy-heavy features since it needs no draft model. Monitor effective speedup in production dashboards alongside batch size, and auto-disable where it regresses. Speculative decoding composes with quantisation and prefix caching, but each combination needs its own latency and quality check. Treat it as a latency optimisation with a capacity price, and decide per workload which currency matters.

Acceptance rates also vary within a single response: boilerplate openings and code syntax are highly predictable, while the substantive middle is not, so adaptive speculation length — extending drafts when recent acceptance is high, shortening when it falls — outperforms fixed k. Some engines implement this; where they do not, per-route configuration captures most of the value. Draft models must also be maintained: when the target model is upgraded or fine-tuned, a stale draft's acceptance decays, quietly eroding the speedup. Monitor acceptance as a production metric with alerts, treating a drop as a signal that traffic, temperature, or model versions have shifted.

## Deep dive — derivations, edge cases and decision rules

Speculative decoding is exact because of a rejection-sampling identity. The draft proposes token $x$ from distribution $q$; the target distribution is $p$. Accepting with probability $\min(1, p(x)/q(x))$ and, on rejection, resampling from the normalised positive part of $p - q$ yields samples distributed exactly as $p$. Intuitively, tokens the draft over-proposes relative to the target are thinned back, and the resampling step tops up exactly the mass the draft under-proposed. No approximation is involved; any quality change in production indicates an implementation bug or a deliberately approximate variant, not the algorithm itself.

$$P(\text{accept } x) = \min\left(1, \frac{p(x)}{q(x)}\right), \qquad x_{\text{resample}} \sim \frac{\max(0, p - q)}{\sum_y \max(0, p(y) - q(y))}$$

Expected progress depends on the per-token acceptance rate $\alpha$. With draft length $k$, the expected number of tokens produced per target verification pass (including the bonus token sampled when all drafts accept, or the resampled token after a rejection) is $(1 - \alpha^{k+1})/(1 - \alpha)$. This saturates: even infinite $k$ caps progress at $1/(1-\alpha)$ tokens per pass, while draft cost grows linearly in $k$. Hence an optimal finite $k$ exists for every $\alpha$ and draft-to-target cost ratio $c$, maximising $(1-\alpha^{k+1})/((1-\alpha)(1+kc))$.

Hypothetical worked example: target-only decoding runs at 30 tokens/s. A draft costing $c = 0.08$ of a target pass per token proposes $k = 5$ tokens, with measured $\alpha = 0.75$. Expected tokens per pass: $(1 - 0.75^6)/0.25 = (1 - 0.178)/0.25 \approx 3.29$. Cost per pass is $1 + 5 \times 0.08 = 1.40$ target-equivalents, so speedup is $3.29/1.40 \approx 2.35\times$, giving about 70 tokens/s. Sensitivity: at $\alpha = 0.5$, expected tokens fall to $(1-0.5^6)/0.5 \approx 1.97$ and speedup to $1.41\times$; at $\alpha = 0.35$, $(1-0.35^6)/0.65 \approx 1.54$, speedup $1.10\times$ — barely worth the complexity. Raising $k$ to 8 at $\alpha = 0.75$ gives $(1-0.75^9)/0.25 \approx 3.70$ tokens but cost $1.64$, speedup $2.26\times$, worse than $k=5$. Longer drafts are not free.

Edge cases: at high batch sizes the target GPU is compute-saturated, so verifying $k+1$ positions per sequence competes with serving other sequences; per-user latency improves while fleet throughput falls. Tree-structured drafts raise acceptance but complicate verification masks. Draft and target must share a tokeniser, or token-level verification is meaningless. High temperature flattens $p$, lowering $\alpha$; the same route can be profitable at temperature 0 and loss-making at temperature 1. Fine-tuning the target without refreshing the draft silently decays $\alpha$ over weeks.

Decision rules: (1) Enable speculation per route only where measured $\alpha \ge 0.6$ at production temperature; below 0.45, disable. (2) Tune $k$ by maximising measured speedup, typically 3–6; never copy a benchmark's $k$ blindly. (3) Gate by batch size: disable or shorten drafts when running batch exceeds the point where throughput, not latency, is the binding SLO. (4) Budget draft memory against KV headroom; if max concurrency drops more than 10%, re-justify. (5) Alert on $\alpha$ drift of more than 5 points week over week as a signal of traffic or model change.

Draft-model economics also include training and maintenance. A distilled draft head or small sibling model must be retrained or revalidated whenever the target changes, and its acceptance advantage decays as the target is fine-tuned on new data. Prompt-lookup drafting avoids that maintenance entirely for copy-heavy workloads such as code editing, summarisation and retrieval-grounded answering, where output spans appear verbatim in the input; its acceptance can exceed a learned draft precisely because the answer is already in the prompt. Choosing the draft source is therefore a workload question first and a modelling question second, and hybrid setups that try lookup before falling back to a draft model are increasingly common.

### Sources
- [Fast Inference from Transformers via Speculative Decoding (arXiv:2211.17192)](https://arxiv.org/abs/2211.17192)
- [Accelerating Large Language Model Decoding with Speculative Sampling (arXiv:2302.01318)](https://arxiv.org/abs/2302.01318)

## Cheat sheet
- Draft proposes k tokens; target verifies in one pass; rejection sampling keeps distribution exact.
- Speedup driven by acceptance rate α and draft/target cost ratio.
- Best: structured, predictable, low-temperature, latency-sensitive traffic.
- Can hurt throughput at high batch saturation.
- Variants: small draft, Medusa/EAGLE heads, n-gram lookup.
