---
title: How LLMs work
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 28
---
# How LLMs work

> B3. LLM and foundation-model fluency [P0/L2]

## Definition
A large language model is a transformer neural network trained to predict the next token given previous tokens, over massive text corpora, then adapted with instruction tuning and preference optimisation. At inference it generates text token by token, sampling from a probability distribution over the vocabulary at each step, conditioned on the prompt/context window.

## Intuition
An LLM is an extraordinarily good autocomplete that, at scale, internalises grammar, facts, reasoning patterns, and style — without a database, explicit rules, or grounded world model. Everything it "knows" is compressed into weights from training data up to a cutoff; everything in the current conversation is context it attends to. Fluency comes from the training objective; truthfulness does not automatically follow.

## How it works / Formal theory
```
P(x₁..x_T) = Π_t P(x_t | x_<t; θ)     training: maximise log-likelihood of corpus tokens
Generation: sample x_t ~ softmax(logits_t / temperature), filtered by top-k / top-p
```
Temperature scales randomness: T→0 greedy/deterministic-ish, T=1 samples model distribution, T>1 flattens toward uniform. Top-p (nucleus) keeps smallest token set with cumulative probability ≥ p (e.g. 0.9); top-k keeps k highest. Context window (8k–1M+ tokens depending on model) bounds prompt+output; attention cost grows quadratically in prefill, KV cache memory linearly. Hallucinations arise because the objective rewards plausible continuation, not verified truth: rare facts, fabricated citations, and confident errors on underspecified questions are predictable failure shapes. Knowledge cutoff: weights freeze at training-data date; retrieval/tools supply current/private facts. Emergent behaviours (in-context learning, chain-of-thought benefits) appear with scale and instruction tuning, but remain statistical pattern completion — powerful, brittle under distribution shift, adversarial prompting, and long-context distraction.

Sampling variance means identical prompts yield different outputs at T>0; even T=0 can vary slightly across hardware/batching. Reproducibility requires pinned model version, temperature, seed where supported, and logged prompts/outputs.

Token economics: input tokens processed in parallel (prefill), output tokens sequential (decode) — output typically priced several times input, latency dominated by output length. Prompt caching discounts repeated prefixes.

## Diagram

```text
+---------------------------+
| Prompt tokens             |
+---------------------------+
              |
              v
+---------------------------+
| Transformer layers        |
+---------------------------+
              |
              v
+---------------------------+
| Next-token distribution   |
+---------------------------+
              |
              v
+---------------------------+
| Sample one token          |
+---------------------------+
              |
              v
+---------------------------+
| Append, repeat until stop |
+---------------------------+
              |
            <-- repeat until stop condition / budget
```

## Worked example
Hypothetical: customer-support assistant. Prompt: system instructions 400 tokens + retrieved policy docs 1,500 + conversation history 800 + question 60 ≈ 2,760 input tokens; answer 220 output tokens at ~60 tokens/s ≈ 3.7 s generation. Temperature 0.2 for factual consistency. Failure observed: model cites a refund-policy clause that does not exist — hallucinated citation in fluent format. Fixes: retrieval-grounded answers with citation-to-chunk requirements, "answer only from provided docs, else escalate" instruction, post-generation citation verification against retrieved chunk IDs, escalation path. Accuracy on eval set (300 labelled questions): grounded-correct 71% → 88%; unanswerable questions correctly escalated 54% → 81%. The model did not change; the system around it did.

System design around LLMs follows from these mechanics: stream tokens to cut perceived latency, cache repeated prompt prefixes, cap output length, validate structured outputs, log prompts/completions/versions for debugging and eval mining, and set timeouts/retries with cost ceilings. Capability evaluation belongs on task-specific eval sets with graded rubrics, refreshed as models and prompts change, because public benchmarks saturate, contaminate, and misrepresent product distributions. The model is a component; reliability is a system property.

Multimodal LLMs extend token prediction to image/audio tokens or encoder embeddings, but the same principles hold: probabilistic generation, grounding needs, evaluation discipline.

Prompt design is context design: instructions, examples, retrieved facts, and format specification arranged so next-token prediction lands where the product needs it.

## Comparisons & trade-offs
| Knob | Lower | Higher |
|---|---|---|
| Temperature | Deterministic, repetitive | Diverse, error-prone |
| Top-p | Focused nucleus | Wider tail sampling |
| Context length | Cheaper, faster, focused | More info, cost, distraction |
| Model size | Cheaper/faster, weaker reasoning | Stronger, slower, pricier |
| Output length | Latency/cost down | Completeness/detail up |

| Approach for facts | Strength | Weakness |
|---|---|---|
| Weights only | Simple | Cutoff, hallucination |
| Retrieval (RAG) | Current, citable, private data | Retrieval errors, complexity |
| Tools/APIs | Live exact data, actions | Integration, error handling |
| Fine-tuning | Behaviour/format mastery | Knowledge stales, cost |

## Failure modes & traps
Treating outputs as database lookups; no eval set, judging by demo prompts; temperature left at defaults for factual tasks; context stuffed with irrelevant documents degrading attention; prompt injection via user/retrieved text overriding instructions; leaking sensitive data into prompts to external providers; ignoring cutoff for time-sensitive answers; cost surprises from verbose outputs and retry loops. Also anthropomorphism: confident tone calibrated to style, not correctness — uncertainty must be engineered via grounding, verification, and escalation.

## Interview follow-ups
**Q1. Why do LLMs hallucinate?** Next-token objective rewards plausibility; no truth verification in generation; rare/underspecified facts get confabulated fluently.
**Q2. Temperature/top-p guidance?** Factual/extraction: low T. Creative: higher T, top-p ~0.9. Always evaluate on task set.
**Q3. Knowledge cutoff mitigation?** Retrieval, tools, date-stamped prompts; fine-tuning is poor for fresh facts.
**Q4. Why output tokens cost more?** Sequential decode vs parallel prefill; latency and pricing follow.
**Q5. Determinism for production?** Low/zero temperature, pinned version, structured outputs, logged prompts; still validate outputs.

## Cheat sheet
- Next-token prediction at scale + instruction/preference tuning = LLM.
- Sampling: temperature, top-p/top-k control variance; T≈0 for factual tasks.
- Context window bounds memory; cutoff bounds weight knowledge; retrieval/tools ground facts.
- Hallucination is objective-shaped: plausibility ≠ truth. Verify citations/numbers.
- Prefill parallel, decode sequential: output length drives latency/cost.
