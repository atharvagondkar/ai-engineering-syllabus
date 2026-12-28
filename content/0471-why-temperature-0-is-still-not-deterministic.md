---
title: Why temperature 0 is still not deterministic
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 471
---
# Why temperature 0 is still not deterministic

> B3. LLM and foundation-model fluency [P0/L2]

## Definition

Temperature controls how sharply a language model's next-token distribution is peaked before sampling; at temperature 0, providers typically switch to greedy decoding, always choosing the highest-probability token. It is widely assumed this makes outputs deterministic and reproducible. It does not guarantee either. Greedy choice is deterministic only if the computed logits are identical on every run, and in production serving they often are not: floating-point arithmetic is not associative, kernels vary with batch composition, mixture-of-experts routing can differ, and providers change models, caching and infrastructure behind a stable-looking API. Near-tie tokens flip, and one flipped token changes the context for everything after it.

## Intuition

Imagine two candidate tokens whose true probabilities differ by one part in a million. Greedy decoding picks the larger — but the computed values carry tiny numerical noise from the order in which thousands of floating-point additions were performed, and that noise can exceed the gap. The winner then depends on incidental conditions: how many other requests shared the batch, which kernel the serving stack selected, which hardware the request landed on. Temperature 0 removes deliberate randomness from sampling; it does nothing about numerical and systems nondeterminism underneath. The right mental model is "usually stable, occasionally flips at near-ties", and the engineering response is to measure the flip rate and design systems — structured outputs, validation, evaluation over repeated runs — that tolerate it.

## How it works / Formal theory

Sampling divides logits $z_i$ by temperature $T$ before the softmax, $p_i = \exp(z_i/T) / \sum_j \exp(z_j/T)$. As $T \rightarrow 0$ the distribution concentrates on the maximum logit, so implementations special-case temperature 0 as $\arg\max_i z_i$. The fragility is in computing $z$ itself. Floating-point addition is not associative: $(a+b)+c \neq a+(b+c)$ in finite precision, so parallel reductions on GPUs, which sum in tree orders that depend on batch size, sequence length and kernel choice, produce slightly different results run to run. Serving stacks batch requests dynamically for throughput; a request processed alone and the same request batched with others may take different kernel paths with different reduction orders, especially with reduced-precision arithmetic. Attention and matrix-multiplication kernels also vary by hardware generation and library version.

Mixture-of-experts models add another mechanism: tokens are routed to a subset of experts, routing decisions near boundaries can flip with tiny numerical differences, and capacity limits may drop or reroute tokens depending on batchmates. Provider-side factors compound this: silent model or tokenizer updates behind an alias, speculative decoding, prefix caching that changes computation paths, and load balancing across heterogeneous hardware. A fixed seed, where offered, constrains sampling randomness; it does not freeze batching, kernels or model version, which is why seed-plus-temperature-0 is best-effort reproducibility, not a guarantee.

A related cost fact belongs in the same fluency: self-attention computes scores between every pair of positions, so for sequence length $n$ and head dimension $d$ the score matrix costs $O(n^2 d)$ time and, if materialised, $O(n^2)$ memory per head. Doubling context length roughly quadruples attention work, which is why long contexts are expensive and why serving systems batch and cache so aggressively — the very optimisations that introduce numerical variation.

## Diagram

```text
Same prompt, temperature 0, two runs
Run A: batch of 1   -> logits [5.000001, 5.000000] -> token X
Run B: batch of 32  -> logits [4.999999, 5.000000] -> token Y
                              ^ near-tie flipped by
                                reduction order / kernel path
Context now differs -> all subsequent tokens may diverge

Sources: float non-associativity, batching-dependent kernels,
MoE routing, caching, provider model/infra changes
```

## Worked example

Design a hypothetical determinism harness: take 200 representative prompts, run each 20 times at temperature 0 across different times of day, and record exact-match rate of full outputs, first-divergence position, and, where logprobs are exposed, the margin between the top two tokens at divergence. Suppose, illustratively, 192 prompts are perfectly stable, 8 diverge at least once, and divergences concentrate where the top-two logprob margin is below 0.01 — evidence for the near-tie mechanism rather than sampling randomness. Varying batch conditions, where controllable in self-hosting, tests the batching hypothesis directly. The engineering decisions follow from the measured flip rate: pin an exact model version rather than an alias where the provider allows; use structured outputs with schema validation and retry-on-invalid so a flipped token cannot corrupt downstream parsing; cache responses for idempotent, high-stakes prompts; and write evaluations that run cases repeatedly and score distributions, not single samples. If a workflow truly requires bit-identical output — some audit or regression contexts — run a pinned model on controlled infrastructure with fixed batching, accepting the throughput cost. These numbers are illustrative, not measured.

## Comparisons & trade-offs

| Approach | Reproducibility gained | Cost or limit | Prefer when |
|---|---|---|---|
| Temperature 0 alone | High stability, occasional flips | None | Default for factual, structured tasks |
| Temperature 0 plus fixed seed | Constrains sampling only | Provider-dependent; still not guaranteed | Debugging, best-effort replay |
| Pinned model version | Removes silent model changes | Misses provider improvements; deprecation risk | Regulated or regression-sensitive systems |
| Structured outputs plus validation | Flips cannot break format | Schema design; retries on invalid | Machine-consumed outputs |
| Response caching | Identical output for identical input | Staleness; storage; invalidation design | Idempotent, repeated prompts |
| Self-hosted, fixed batching and kernels | Strongest control | Throughput and operations burden | Bit-identical output genuinely required |
| Accept variance, evaluate distributions | Honest quality measurement | More evaluation compute | Most product quality decisions |

## Failure modes & traps

The core trap is building systems that assume determinism: snapshot tests that fail intermittently and get ignored, caches keyed on assumed-stable outputs, downstream parsers with no validation, and incident investigations that cannot reproduce a reported output and conclude it never happened. A second trap is misdiagnosis — attributing flips to "the model being random" and raising or lowering temperature, when the mechanism is numerical and the fix is margins, validation or pinning. Evaluation traps include scoring a single temperature-0 run as ground truth for a prompt or model change, when run-to-run variance may exceed the effect being measured. Cost traps follow from the quadratic attention term: assuming doubling context doubles cost, or stuffing prompts because temperature 0 feels "precise", while latency and spend grow superlinearly. Finally, seeds and system fingerprints, where offered, are hints for reproducibility, not contracts; treating them as guarantees in compliance or audit design is a category error.

## Interview follow-ups

**1. Why is temperature 0 not deterministic in production?** Greedy decoding picks the argmax of computed logits, but floating-point non-associativity, batching-dependent kernels, MoE routing, caching and provider changes make those logits vary slightly, flipping near-tie tokens.

**2. Does a fixed seed fix it?** No. A seed constrains sampling randomness; it does not freeze batch composition, kernel paths, hardware or model version.

**3. How would you quantify nondeterminism for a workload?** Repeated runs of representative prompts, exact-match and first-divergence analysis, logprob margins at divergence, and variation across time and batch conditions.

**4. How do you make a pipeline robust to flips?** Structured outputs with schema validation and bounded retries, idempotent downstream handling, caching where appropriate, pinned model versions, and evaluations over repeated runs.

**5. Why does attention cost grow quadratically with sequence length?** Every position attends to every other, giving an $n \times n$ score matrix; doubling $n$ roughly quadruples attention computation, before optimisations such as FlashAttention reduce memory traffic.

## Mastery check

- Explain the near-tie flip mechanism and name four sources of logit variation.
- Design a determinism harness with metrics that distinguish sampling randomness from numerical flips.
- Decide, for a stated use case, between pinning, caching, structured outputs and accepting variance.
- Compute how attention cost scales when context grows from 8k to 32k tokens.

## Sources

- Source: Chandra Sekhar — https://www.linkedin.com/posts/v-chandra-sekhar_interview-experience-ai-engineer-deloitte-activity-7531903403648700416-Eq_d
