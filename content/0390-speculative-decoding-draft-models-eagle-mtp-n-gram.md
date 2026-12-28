---
title: Speculative decoding: draft models, EAGLE, MTP, n-gram
group: Latest — Dec 2026 update
order: 390
---
# Speculative decoding: draft models, EAGLE, MTP, n-gram

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

Speculative decoding accelerates generation by drafting several future tokens cheaply — with a small draft model, extra prediction heads (EAGLE-style, multi-token prediction/MTP), or n-gram lookup from the prompt/history — then verifying them in one parallel forward pass of the target model. Accepted tokens are kept; the first rejected position is resampled from the target distribution, preserving the target model's output distribution when implemented correctly.

## Intuition

Decode is slow because each token requires a full weight-reading forward pass, yet the GPU has spare compute at small batch. Drafting guesses the next few tokens; verification checks them all at once for roughly the cost of one step. When guesses are good, you get several tokens per expensive pass; when bad, you lose only the cheap drafting cost.

## How it works / Formal theory

Let draft length be `k` and per-token acceptance probability `alpha` (roughly, agreement between draft and target). Expected tokens per verification step:

```text
E[tokens/step] = (1 - alpha^(k+1)) / (1 - alpha)     # includes bonus token
speedup ~= E[tokens/step] / (1 + k x draft_cost/target_cost + verify_overhead)
```

With `alpha=0.8, k=5`: expected tokens ≈ `(1-0.8^6)/0.2 ≈ 3.7`. If drafting costs 5% of target per token, denominator ≈1.25, speedup ≈3x before overheads — optimistic; real gains are lower and workload-dependent. EAGLE drafts from target hidden states with a lightweight head, raising acceptance. MTP heads trained into the model predict multiple offsets directly. N-gram speculation copies likely continuations from context — excellent for code editing, RAG quoting and structured repetition, useless for novel prose. Tree drafting verifies branching candidates with tree attention, trading verify compute for higher acceptance.

Speculation shines at low batch (latency-bound, spare compute) and fades at large batch, where the GPU is already compute-saturated and draft/verify overhead steals throughput. Acceptance drops with high temperature, creative tasks, and domain mismatch between draft and target.

## Diagram

```text
+--------------------------------------------------------------------+
| Speculative decoding: draft models, EAGLE, MTP, n-gram             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Draft cheap, verify in parallel, keep accepted prefix plus      |
| bonus token                                                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. E[tokens] = (1-alpha^(k+1))/(1-alpha)                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Best at low batch/latency-bound                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. EAGLE/MTP: higher acceptance, needs trained heads               |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: target step 30 ms, draft model step 3 ms, k=4, acceptance 0.75. Expected tokens/step = `(1-0.75^5)/0.25 ≈ 3.05`. Cycle time = `4x3 + 30 = 42 ms` for ~3 tokens vs 90 ms for 3 plain tokens: about 2.1x latency improvement. At batch 128, suppose target step is compute-bound and verification of 5 positions per sequence raises step cost 60% while acceptance stays 0.75: tokens/step rises 3x but step time and draft cost eat most of it, and total throughput may fall. Hence engines often enable speculation adaptively by batch size or route latency-sensitive traffic to speculative replicas.

## Comparisons & trade-offs

| Method | Draft cost | Acceptance | Extra training/memory | Best for |
|---|---|---|---|---|
| Small draft model | Separate model forwards | Medium, domain-dependent | Draft weights + KV | General chat, matched model family |
| EAGLE / feature drafting | Tiny head | High | Trained head per target | Latency-critical serving |
| MTP heads | Built into model | High where trained | Model must support it | Models shipped with MTP |
| N-gram / prompt lookup | ~Zero | High only when text repeats | None | Code edits, extraction, quoting |
| Tree speculation | Branching verify | Higher effective | Tree attention complexity | Low-batch, high-value latency |

## Failure modes & traps

- Enabling speculation at high batch and losing aggregate throughput while celebrating single-request latency.
- Draft/target tokenizer or vocabulary mismatch silently destroying acceptance.
- Reporting speedup at temperature 0 only; sampling settings change acceptance materially.
- Ignoring draft KV memory and scheduling complexity in capacity planning.
- Incorrect rejection sampling that biases output distribution — correctness requires the standard accept/resample procedure, tested statistically.
- Structured-output/grammar constraints interacting with drafted tokens, causing invalid sequences or wasted verification.

## Interview follow-ups

**Q1. Why is output distribution preserved?** Model answer: verification accepts draft tokens with probability based on target/draft probability ratio and resamples rejections from the residual target distribution; the result matches target sampling exactly in theory.

**Q2. When does speculation lose?** Model answer: large batch/compute saturation, low acceptance (creative/high-temperature/domain shift), expensive draft, or long verify overheads. Measure tokens/s and ITL at production batch.

**Q3. EAGLE vs draft model?** Model answer: EAGLE reuses target hidden states with a small trained head — cheaper and higher acceptance, but needs training per target; draft models are plug-and-play if a suitable small sibling exists.

**Q4. How choose k?** Model answer: sweep k measuring accepted tokens/step and cycle time; optimum rises with acceptance and falls with draft cost. Adaptive k by recent acceptance is better still.

**Q5. N-gram speculation use case?** Model answer: workloads copying from context — code refactoring, document editing, extraction — where continuations literally appear in the prompt; near-zero draft cost.

## Deep dive — derivations, edge cases and decision rules

Speculative decoding drafts $k$ tokens cheaply, then asks the target model to verify them in one parallel pass. If each draft token is accepted with probability $\alpha$, assumed independent for a first model, the expected number of tokens produced per cycle includes the bonus token sampled after a rejection or after all drafts accept. That expectation is $(1-\alpha^{k+1})/(1-\alpha)$. Speedup divides expected tokens by cycle cost measured in target-step units: draft cost $k c$, where $c$ is draft step time relative to target, plus verification cost, which is near one target step at small batch but grows when verification positions compete for compute. The independence assumption is optimistic when a draft model systematically misunderstands a domain, because rejections then cluster.

$$\mathbb{E}[\text{tokens/cycle}]=\frac{1-\alpha^{k+1}}{1-\alpha},\qquad \text{speedup}\approx\frac{\mathbb{E}[\text{tokens/cycle}]}{1+kc}$$

**Second hypothetical (distinct from the worked example).** Let acceptance be $\alpha=0.62$ and each draft step cost $c=0.08$ of a target step. With $k=5$, expected tokens are $(1-0.62^6)/0.38\approx2.48$, cycle cost is $1+5\cdot0.08=1.40$, and speedup is about $1.77\times$. With $k=3$, expected tokens fall to about 2.24 but cycle cost falls to 1.24, giving roughly $1.81\times$ — the shorter draft wins. Sensitivity to acceptance is nonlinear: at $\alpha=0.85$ and $k=5$, expected tokens rise to about 4.15 and speedup approaches $2.96\times$ under the same cost model. Conversely, if batching makes verification cost 1.5 target units rather than 1, the $\alpha=0.62$, $k=5$ speedup drops to about $2.48/1.90=1.31\times$, before draft KV memory is considered.

Method choice changes where acceptance comes from. A separate draft model is simple but must stay aligned with the target's tokenizer and distribution; EAGLE-style feature-level drafters and multi-token prediction heads can accept more often but couple deployment to target-model training or checkpoints. N-gram drafting costs almost nothing and shines on repetitive code, logs and structured text, yet collapses on open-ended prose. Correct sampling requires rejection-sampling rules that preserve the target distribution; greedy acceptance shortcuts can silently change outputs. Structured generation adds another constraint, because a drafted token may be probable yet invalid under a grammar. At high batch size, speculation can reduce total throughput even while improving single-request latency, since verification multiplies positions per sequence in a compute-bound regime.

Enable speculation by measured acceptance and batch regime. If $\alpha$ is under about 0.5 for a traffic slice, then shorten $k$ to two or three, or disable drafting for that slice. If $\alpha$ exceeds roughly 0.8 and draft cost stays under a tenth of target cost, then try $k=5$ to $7$ and measure tail latency, not only mean tokens/s. If batch size is large enough that verification raises step time by more than the expected token gain, then route bulk traffic to non-speculative replicas. If output must match a grammar or tool schema, then verify acceptance under the constrained decoder before enabling it. If a target-model update ships, then re-measure acceptance before rollout, because a stale drafter can turn a latency feature into a tax.

Acceptance should be monitored as a production metric by slice, not assumed from a benchmark. Code completion, chat, summarisation and tool calling can have radically different acceptance rates on the same target model, and a prompt change can shift the distribution overnight. Log drafted tokens, accepted tokens, cycle time and batch size together, so speedup claims can be audited against the formula rather than inferred from tokens/s alone. Adaptive controllers can raise draft length when acceptance is high and shrink it when rejections cluster, but they need hysteresis to avoid oscillation. The safest rollout enables speculation for latency-sensitive slices first and expands only where measured goodput improves.

Tree-structured drafting extends the same arithmetic: several candidate continuations are verified together, raising the chance that one path survives, but verification positions and attention-mask complexity grow with tree width, so the optimum is empirical rather than maximal.

### Sources

- [SpecInfer: speculative inference and verification (arXiv:2305.09781)](https://arxiv.org/abs/2305.09781)
- [Medusa: multiple decoding heads (arXiv:2401.10774)](https://arxiv.org/abs/2401.10774)

## Cheat sheet

- Draft cheap, verify in parallel, keep accepted prefix plus bonus token.
- `E[tokens] = (1-alpha^(k+1))/(1-alpha)`; acceptance is everything.
- Best at low batch/latency-bound; can hurt throughput at high batch.
- EAGLE/MTP: higher acceptance, needs trained heads. N-gram: free, repetition only.
- Sweep k and measure at production temperature, batch and domain.
- Verify distribution correctness; speculation must not change outputs statistically.

Before committing, run a controlled comparison on identical traffic replay: same prompts, arrival pattern, SLO thresholds and GPU count, reporting goodput, cost per successful request and p95/p99 latencies for each candidate configuration. Architectural elegance is not evidence; the replay either shows an SLO or cost advantage worth the operational complexity, or it does not.

## Primary sources & fact-check

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
