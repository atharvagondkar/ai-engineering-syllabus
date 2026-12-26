---
title: Tokenisation (BPE), word embeddings to contextual embeddings
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 18
---
# Tokenisation (BPE), word embeddings to contextual embeddings

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition
Tokenisation splits text into units (tokens) a model consumes: characters, subwords, or words. Byte-pair encoding (BPE) learns merges of frequent adjacent symbol pairs, yielding a vocabulary (often 32k–256k tokens) where common words are single tokens and rare words decompose into subwords. Word embeddings map tokens to vectors; contextual embeddings make that vector depend on surrounding text via transformer layers.

## Intuition
Tokenisation is the model's alphabet and its blind spots. Numbers split inconsistently ("12345" → "123"+"45" or digit-by-digit depending on tokenizer), which hurts arithmetic. Languages underrepresented in tokenizer training fragment into many tokens, costing more and performing worse. "Token" ≈ 0.75 English words is a rule of thumb, not a law: code, JSON, and non-English text tokenise far less efficiently.

## How it works / Formal theory
BPE training: start with byte/character vocabulary, repeatedly merge the most frequent adjacent pair, record merge order; encoding applies merges greedily by rank. Variants: WordPiece (likelihood-based merges, BERT), SentencePiece/Unigram (probabilistic, language-agnostic, treats space as ▁), byte-level BPE (GPT family, handles any UTF-8, no unknown tokens). Vocabulary size trades sequence length vs embedding parameters: embedding matrix = vocab × d_model (e.g., 128k × 4096 ≈ 524M parameters — a large slice of a small model).

Static embeddings (word2vec, GloVe): one vector per word type, trained by context prediction/co-occurrence; polysemy collapsed ("bank" river/finance one vector). Contextual embeddings (ELMo → BERT → modern encoders/decoders): token vector = f(token, full context) through transformer layers; "bank" differs by sentence. This shift — representation as function of context — is the core of modern NLP. Pooling token vectors (mean, CLS) gives sentence embeddings for retrieval/classification.

Engineering consequences: context window measured in tokens, pricing per token, latency roughly linear in tokens processed. Tokenizer choice affects multilingual fairness: hypothetical same sentence might be 20 tokens in English, 45 in Hindi, 60 in Tamil with an English-centric tokenizer — 2–3× cost and shorter effective context for those users.

## Diagram

```text
+-----------------------+
| Raw text              |
+-----------------------+
            |
            v
+-----------------------+
| BPE tokeniser         |
+-----------------------+
            |
            v
+-----------------------+
| Token IDs             |
+-----------------------+
            |
            v
+-----------------------+
| Embedding lookup      |
+-----------------------+
            |
            v
+-----------------------+
| Contextual layers     |
+-----------------------+
            |
            v
+-----------------------+
| Token representations |
+-----------------------+
```

## Worked example
Hypothetical: support chatbot with 8k context. System prompt 600 tokens, retrieved docs 4×700=2,800, history capped 2,000, user message ~80, output budget 500: total ~5,980 — fits. But pasted logs/JSON tokenise at ~2 chars/token vs English ~4, so a 4,000-character log dump costs ~2,000 tokens, not 1,000, evicting history. Mitigations: truncate/summarise logs before prompting, count tokens with the actual tokenizer (tiktoken-style) not character heuristics, reserve output budget explicitly. A second example: fine-tuning on product SKUs like "AX-90210-B" — BPE splits into fragments; consistent formatting in training data lets the model learn the pattern, while random spacing variants destroy it.

Practical tokenizer hygiene: never hand-roll token counting; use the model's official tokenizer library and pin its version alongside model version. Normalisation (Unicode NFC, whitespace handling) must match training exactly — invisible character differences change tokenisation and can shift behaviour. For fine-tuning, check that domain terms, codes, and formatted numbers tokenise consistently; consider adding special tokens for frequent domain entities only with enough training examples to learn their embeddings, since a newly added token starts random. Prompt engineering is partly token engineering: delimiters, capitalisation, and spacing variants that look identical to humans can tokenise differently and change outputs, which is why prompt regression tests should run on exact strings.

Multilingual token fertility should be measured per supported language before launch and included in cost forecasts; a pricing model built on English token counts will understate costs for fragmented languages by multiples.

Contextual embeddings also changed feature engineering for text: instead of hand-built lexicons and n-gram counts, a frozen encoder plus logistic regression is a strong baseline for classification with a few thousand labels, and fine-tuning the encoder end-to-end usually adds further gains when labels reach tens of thousands. The choice between frozen and fine-tuned is a data/compute/maintenance trade-off, revisited as label volume grows.

## Comparisons & trade-offs
| Scheme | Vocab | Unknown words | Strength | Weakness |
|---|---|---|---|---|
| Word-level | 100k+ | UNK token | Interpretable | Sparse, huge embedding |
| Character/byte | 256 | None | Universal | Very long sequences |
| BPE subword | 32k–256k | None (byte-level) | Compact, generalises | Number/multilingual quirks |
| WordPiece | ~30k | [UNK] possible | BERT ecosystem | Similar quirks |
| Unigram/SentencePiece | Configurable | Byte fallback | Multilingual-friendly | Probabilistic encoding |

## Failure modes & traps
Counting characters/words instead of tokens for context/cost budgeting; assuming tokenizers transfer between model families (they do not — prompts optimised for one may fragment in another); special-token injection via user text containing literal control strings; truncation cutting instructions at the end of long prompts (truncation side matters); evaluating multilingual quality only in English while token fertility silently degrades other languages. Also: embeddings from different tokenizers/models are incomparable spaces.

## Interview follow-ups
**Q1. Why subwords over words/characters?** Balance: compact sequences, no UNK, morphological generalisation for rare words.
**Q2. Why do LLMs struggle with arithmetic/spelling?** Numbers/letters are merged into chunks; model sees tokens, not digits/characters, unless tokenizer splits digits.
**Q3. Static vs contextual embeddings?** Static: one vector per type. Contextual: vector function of sentence; resolves polysemy, powers modern NLP.
**Q4. Vocab size trade-off?** Larger vocab: shorter sequences, more embedding parameters, rarer tokens undertrained.
**Q5. Token budget management in production?** Count with real tokenizer, reserve output, truncate/summarise lowest-value context first, monitor tokens/request by language/segment.

## Cheat sheet
- BPE: iterative frequent-pair merges; byte-level variant has no UNK.
- ~4 chars/token English prose; code/JSON/non-English far denser — measure, don't assume.
- Embedding matrix = vocab × d_model; tokenizer defines cost, context, blind spots.
- Contextual embeddings: vector = f(token, context); static collapses polysemy.
- Budget tokens with the actual tokenizer; reserve output space explicitly.
