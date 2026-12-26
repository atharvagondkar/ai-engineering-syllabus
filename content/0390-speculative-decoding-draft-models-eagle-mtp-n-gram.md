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
