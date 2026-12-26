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

## Cheat sheet
- Draft proposes k tokens; target verifies in one pass; rejection sampling keeps distribution exact.
- Speedup driven by acceptance rate α and draft/target cost ratio.
- Best: structured, predictable, low-temperature, latency-sensitive traffic.
- Can hurt throughput at high batch saturation.
- Variants: small draft, Medusa/EAGLE heads, n-gram lookup.
