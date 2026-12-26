---
title: Context compression/summarisation
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 45
---
# Context compression/summarisation

> B4. Prompt and context engineering [P0/L2, P1/L3]

## Definition
Context compression reduces the token size of material placed in a model's context window while preserving the information needed for the task. Summarisation is the generative form: a model rewrites history or documents into a shorter text. Other forms include extractive selection (keeping key sentences or chunks), structured state extraction (facts, decisions, open items), and token pruning. Compression trades fidelity for budget, latency, and cost.

## Intuition
It is note-taking during a long meeting. Good notes capture decisions, numbers, owners, and unresolved questions, and drop pleasantries and repetition. Bad notes paraphrase everything evenly, so the one critical constraint gets the same weight as small talk and may vanish. The art is knowing, in advance, what future questions the notes must answer.

## How it works / Formal theory
Trigger compression by budget, not by turn count: when history exceeds, say, 40–60% of its allocation, compress the oldest portion and keep recent turns verbatim, because recency carries pronouns, corrections, and tone. Use a summarisation prompt that demands structured output — entities, facts with values, decisions, constraints, open questions, verbatim quotes for numbers, dates, and IDs — since free prose summaries drift and drop exact values. Recursive summarisation (summarising summaries) compounds loss; instead keep a rolling structured state updated incrementally, plus pointers to original messages for retrieval if detail is needed.

```
compression ratio = original_tokens / compressed_tokens (define direction explicitly; achievable ratio is task-dependent)
cost saved per later turn = tokens_removed x input_price; summarisation cost is one-off
break-even turns = summarisation_cost / saving_per_turn
```

Evaluate compression with probe questions: generate questions answerable from the original, then test whether they remain answerable from the compressed version alone. Report probe accuracy at each ratio; that curve, not vibes, sets your operating point. Extractive methods preserve exact wording and suit legal or policy text; abstractive summaries suit conversational history; structured extraction suits task state.

## Diagram

```text
+----------------------------+
| Long history               |
+----------------------------+
               |
               v
+----------------------------+
| Extract facts + decisions  |
+----------------------------+
               |
               v
+----------------------------+
| Summarise older turns      |
+----------------------------+
               |
               v
+----------------------------+
| Keep verbatim recent turns |
+----------------------------+
               |
               v
+----------------------------+
| Compact context            |
+----------------------------+
```

## Worked example
Hypothetical: a 60-turn support chat reaches 18,000 tokens of history. Compressing turns 1–45 into a 1,200-token structured summary (issue, account facts, steps tried, promises made) while keeping the last 15 turns verbatim cuts history to about 5,700 tokens. At 30 further turns, input savings are roughly 12,300 × 30 ≈ 369,000 tokens. Probe testing on 100 questions from the original shows 94% still answerable; the misses are exact timestamps, which the summary template then adds as a required field.

## Comparisons & trade-offs
| Method | Fidelity | Cost | Best for |
|---|---|---|---|
| Truncation (drop oldest) | Loses early facts silently | Free | Low-stakes chat |
| Abstractive summary | Good gist, value drift risk | One model call | Long conversations |
| Extractive selection | Exact wording kept | Cheap scoring | Policy/legal text |
| Structured state | Precise on schema fields | Schema design | Task/agent state |
| Retrieval over originals | Full detail on demand | Index + lookup | Audit-heavy work |

## Failure modes & traps
- Summarising away negations and constraints: "not eligible for refund" becomes "discussed refund".
- Numbers, dates, and IDs paraphrased or rounded; require verbatim preservation.
- Summary written by a weak model introducing facts never stated, then treated as ground truth downstream.
- Compressing the system instructions or current task along with history.
- Recursive summarisation each turn, compounding distortion.
- No pointer back to originals, so a disputed summary cannot be checked.
- Compressing too late, after history already crowded out retrieved evidence.

## Practical playbook
Keep three layers: verbatim recent turns, a structured running summary, and retrievable originals. Update the summary incrementally with each compression event and store it with a version and the range of turns it covers, so bugs are reproducible. Instruct the summariser to mark uncertainty explicitly rather than smoothing contradictions — if the user gave two different addresses, the summary should record both with timestamps, not pick one. Test compression on your longest, messiest real conversations, not synthetic tidy ones, and include probe questions about promises made by the assistant, since forgotten commitments are the failure users notice most. Set a hard floor: never compress below the point where probe accuracy on critical fact types (amounts, dates, eligibility) drops under your threshold, even if token savings tempt you.

## Interview follow-ups
**Q1: Summary versus truncation?** Truncation is free but loses early constraints silently; summarisation preserves gist at a model-call cost and some distortion risk. For task state, structured extraction beats both.
**Q2: How do you evaluate a summariser?** Probe questions from the original answered from the summary alone, sliced by fact type; also check for introduced facts not in the source.
**Q3: What must never be paraphrased?** Amounts, dates, IDs, eligibility decisions, and commitments — carry them verbatim or as typed fields.
**Q4: When does compression hurt quality?** When the task needs exact wording (legal clauses, code) or when ratio is pushed past the probe-accuracy cliff.
**Q5: Who summarises — same model or smaller?** A smaller, cheaper model often suffices with a strict template, but validate probe accuracy; errors here poison every later turn.

## Cheat sheet
- Compress by budget trigger; keep recent turns verbatim.
- Structured summary: facts, decisions, constraints, open items, verbatim numbers.
- Probe-question accuracy sets the safe compression ratio.
- Keep pointers to originals; avoid summarising summaries.
- Break-even: one-off summary cost versus per-turn token savings.
