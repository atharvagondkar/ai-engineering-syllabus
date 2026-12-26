---
title: Encoder vs decoder vs encoder–decoder models
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 21
---
# Encoder vs decoder vs encoder–decoder models

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition
Encoder-only models (BERT family) read input bidirectionally and produce representations for classification, extraction, and embeddings. Decoder-only models (GPT family) generate tokens autoregressively with causal masking. Encoder–decoder models (T5, BART, Whisper-style) encode a source sequence and decode a target sequence conditioned on it via cross-attention.

## Intuition
Encoder = reader, decoder = writer, encoder–decoder = translator with separate reading and writing stacks. Reading benefits from seeing the whole input, including what follows a word; writing must not see the future it is predicting. Architecture follows task shape: label/extract/embed → encoder; open-ended generation/chat → decoder; transform one sequence into another (translate, summarise, transcribe) → encoder–decoder or decoder with the source in context.

## How it works / Formal theory
```
Encoder: bidirectional self-attention, no causal mask; pretrain masked-LM: predict masked tokens
Decoder: causal mask; pretrain next-token: max Σ log P(x_t | x_<t)
Enc–Dec: encoder bidirectional; decoder causal + cross-attention (Q from decoder, K/V from encoder)
```
Pretraining objectives shape abilities: masked-LM gives strong representations but no generation; causal LM gives generation and, at scale, in-context learning; span-corruption (T5) bridges both. Parameter/compute allocation differs: encoder–decoder spends parameters on both stacks; decoder-only spends all on one stack and treats source as prompt prefix, which at large scale proved simpler and more general — hence modern LLMs are overwhelmingly decoder-only, while encoders persist for embeddings/classification where bidirectional reading and small size win on cost/latency. Inference: encoder = one forward pass, fixed cost; decoder = sequential generation, cost per output token; encoder–decoder = one encode + sequential decode.

Fine-tuning heads: encoder + classification head (CLS pooling), token-classification head (NER), span heads (extractive QA); decoder fine-tuning is just continued next-token training on formatted examples (instruction tuning). Embedding models are usually encoders (or decoder last-token pooling) trained contrastively.

Context handling differs too: decoder-only models must fit source + target in one context window, so long-document summarisation competes with output budget; encoder–decoder separates source length (encoder) from target length (decoder), historically better for very long inputs. Modern long-context decoders narrowed this advantage, at quadratic prefill cost.

## Diagram

```text
+----------------------------+
| Transformer family         |
+----------------------------+
               |
               v
+- [Encoder: bidirectional]
+- [Decoder: causal, generates]
`- [Enc-Dec: cross-attention]
```

## Worked example
Hypothetical: three product needs. (1) Classify 2M support tickets/day into 40 categories, latency 50 ms: fine-tuned encoder (110M params), one forward pass, ~8 ms on GPU batch, macro-F1 0.87, cost negligible vs LLM API. (2) Draft agent replies: decoder LLM, generation quality matters, 600 output tokens, seconds latency acceptable. (3) Translate help-centre articles EN→HI with terminology control: encoder–decoder translation model or large decoder LLM; evaluation on terminology accuracy and fluency decides; encoder–decoder often cheaper per article at volume. One organisation, three architectures — chosen by task shape and unit economics, not fashion.

Serving profiles reinforce the split: encoders batch efficiently and run on modest GPUs or CPUs with quantisation, suiting embedded classification inside existing services; decoders need KV-cache management, continuous batching, and GPU fleets. Architecture selection therefore appears in infrastructure budgets, not only accuracy tables. Multimodal models blur lines — vision encoder feeding a decoder LLM is encoder–decoder in spirit — but the reading/writing distinction still clarifies where compute and latency accumulate.

A practical selection heuristic: if output length is bounded and label space fixed, start encoder; if output is open-ended language, start decoder; if input and output are both sequences in different modalities/languages with fidelity requirements, evaluate encoder–decoder against decoder-with-context on faithfulness and unit cost. Revisit as volume grows — prototypes favour decoder flexibility, production volume often favours specialised encoders.

## Comparisons & trade-offs
| Aspect | Encoder-only | Decoder-only | Encoder–decoder |
|---|---|---|---|
| Attention | Bidirectional | Causal | Bidirectional + causal + cross |
| Pretraining | Masked LM | Next-token LM | Span corruption / denoising |
| Best at | Classify, extract, embed | Generate, chat, reason, code | Translate, summarise, ASR |
| Inference cost | One pass | Per output token | Encode once + per token |
| Examples | BERT, ModernBERT, embedding models | GPT, Llama, Claude-class | T5, BART, Whisper |
| Scaling story | Representations plateau for generation | Dominant at frontier scale | Strong for conditioned transforms |

## Failure modes & traps
Using a frontier decoder LLM for high-volume classification an encoder does cheaper, faster, and more consistently; using encoder embeddings from a model never trained for retrieval similarity; assuming decoder-only prompting beats fine-tuned encoder on narrow extraction with abundant labels — often it does not, on accuracy or cost; ignoring output-length cost in decoder designs; cross-attention models fed source longer than encoder limit silently truncating. Also label-space drift: encoder classifiers need retraining for new categories, while decoder prompting adapts instantly — flexibility has value where taxonomy churns.

## Interview follow-ups
**Q1. Why are frontier LLMs decoder-only?** Single stack, simple scaling, generation + in-context learning; source-as-prefix generalises across tasks.
**Q2. When encoder over LLM?** High-volume classification/extraction/embeddings: latency, cost, determinism, calibrated probabilities.
**Q3. Cross-attention role?** Decoder queries attend to encoder keys/values, conditioning generation on source representation.
**Q4. Masked vs causal pretraining?** Masked: bidirectional representation. Causal: generation. Objective determines downstream strengths.
**Q5. Summarise 200-page document — architecture?** Long-context decoder with chunking/retrieval, or encoder–decoder with hierarchical encoding; evaluate faithfulness, not just fluency.

## Cheat sheet
- Encoder reads bidirectionally (classify/embed); decoder writes causally (generate); enc–dec transforms.
- Objectives: masked-LM vs next-token vs span corruption.
- Cost: encoder one pass; decoder per output token — unit economics drive choice.
- Narrow task + labels + volume → fine-tuned encoder often beats prompted LLM.
- Taxonomy churn favours decoder prompting flexibility.
