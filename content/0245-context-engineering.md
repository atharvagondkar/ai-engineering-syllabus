---
title: Context engineering
group: Latest — Dec 2026 update
order: 245
---
# Context engineering

> L3. Context & memory engineering (2026)

## Definition

Context engineering is the discipline of deciding what information occupies a model's context window at each step — system instructions, tool definitions, retrieved documents, conversation history, tool results, memory, examples — and in what order, format, and freshness, so the model can actually use it. Prompt engineering writes the instruction; context engineering manages the whole information supply chain feeding each call. The unit of merit is yield per token: task-relevant signal divided by tokens spent.

## Intuition

A context window is a desk, not a warehouse. Everything on it competes for the model's attention, and models attend unevenly: beginnings and endings get more weight than middles (lost-in-the-middle), stale instructions from forty turns ago fight current ones, and a 30k-token tool dump buries the one line that matters. Bigger windows did not repeal this; they moved the failure point. The craft is curation — the smallest set of high-signal tokens that makes the next decision easy.

## How it works / Formal theory

Budget the window explicitly. For a 200k window, a sane allocation might be: system + tools 6k, task instructions 1k, retrieved context 20–40k, history summary 4k, recent turns verbatim 8k, tool results capped per call, and reserved output headroom. Costs scale with input tokens, and latency too: prefill time grows with prompt length, so bloated context is slower and pricier on every single call, not just once.

```
yield_per_token = P(correct next action | context) / tokens(context)
context_rot: accuracy degrades as irrelevant/stale tokens accumulate,
             well before the hard window limit
ordering: instructions first, evidence next, question/task last;
          critical constraints repeated near the end for long contexts
```

Authority and freshness labelling: mark sources with provenance and timestamps ("policy doc, updated 2026-11-02", "tool result, just now", "user said earlier") so the model can resolve conflicts toward fresher, higher-authority sources instead of averaging them. Instruction hierarchy — system > developer > user > tool/environment content — must be reinforced structurally: untrusted retrieved text wrapped and labelled as data, never interleaved as if it were instruction.

Techniques: retrieval-on-demand instead of stuffing (tools to fetch detail when needed); summarise-and-drop history with pinned facts; compress tool results server-side (ids + key fields, not full records); deduplicate retrieved chunks; place few-shot examples only when they change behaviour measurably; keep a stable prefix (system, tools, examples) for prompt-cache hits and put volatile content last. Measure with evals that vary context size/composition — accuracy vs tokens curves tell you where rot begins for your task.

## Diagram

```text
  context engineering: what enters the window, in what order
  [system+policy] [tools] [retrieved docs] [memory] [history]
  [current task]  -- budgeted per section, provenance-labelled
  levers: selection, compression, ordering (recency/primacy),
  formatting; context is a scarce, priced, attackable resource
```

## Worked example

Hypothetical: a contract-review agent initially stuffs the full 90k-token contract plus 40k of playbook into every call. Accuracy on clause-risk questions: 71%, cost $0.42/question, latency 18 s. Redesign: structure-aware retrieval pulls the 6 relevant clauses (~4k tokens) with section paths, playbook rules for those clause types only (~1.5k), a pinned summary of defined terms (800 tokens), question last. Accuracy rises to 86% — less distraction, evidence adjacent to the question — cost falls to $0.05, latency 4 s. A second iteration adds authority labels and effective-date stamps to resolve amendment conflicts, gaining another 3 points on amended-contract questions. The model never changed; the desk got tidier.

## Comparisons & trade-offs

| Strategy | Token cost | Accuracy effect | Risk |
|---|---|---|---|
| Stuff everything (long context) | Highest | Degrades past rot threshold | Lost-in-middle, stale conflicts |
| Retrieval-on-demand | Low, per-need | High when retrieval is good | Retrieval misses become blind spots |
| Summarise history | Low | Preserves gist | Detail loss, summary errors compound |
| Pin key facts + recent verbatim | Medium | Stable constraints | Pin list grows stale |
| Compress tool results | Low | Focus preserved | Over-compression drops needed fields |
| Stable prefix + cache | Lower effective cost | Neutral | Cache invalidation on edits |
| Subagent isolation | Higher total, lower per-context | Clean synthesis context | Handoff summary loss |

## Failure modes & traps

- Treating window size as a target: filling 180k because it fits, then wondering why accuracy and margins fell.
- Stale instructions persisting in history after the user changed requirements; the model averages old and new. Restate current constraints, drop superseded turns.
- Unlabelled source mixing: retrieved text, user text, and system rules blended so injection in a document reads as instruction.
- Tool results dumped raw (full JSON records, HTML pages) — thousands of tokens for three useful fields.
- Few-shot examples that teach format but also leak wrong content patterns; examples are context too, audit them.
- No output headroom: context so full the answer truncates mid-JSON. Budget output tokens explicitly.

## Interview follow-ups

**Q1. Prompt engineering vs context engineering?** Prompt engineering crafts instructions; context engineering manages everything in the window — retrieval, history, tools, memory, ordering, freshness — as a budgeted system.

**Q2. What is context rot and how do you detect it?** Accuracy decay as context grows with irrelevant/stale material, before hard limits. Detect via evals sweeping context size/composition and watching accuracy-per-token.

**Q3. Long context or RAG for a 500-page corpus?** Usually retrieval: cheaper, fresher, permission-aware, less rot. Long-context stuffing suits small static corpora or tasks needing global cross-references — and even then, measure.

**Q4. How do you order a long context?** Instructions and role first, evidence in the middle with clear delimiters/provenance, task/question last, critical constraints restated near the end. Stable prefix first for caching.

**Q5. How do you handle conflicting sources in context?** Label authority and timestamps, instruct precedence rules, and where conflicts matter, surface them rather than letting the model silently average.

## Cheat sheet

- Budget the window: system/tools, evidence, history, headroom — yield per token is the metric.
- Lost-in-the-middle + context rot: more tokens can mean worse answers.
- Label provenance/freshness; untrusted text is data, wrapped and marked.
- Retrieve on demand, compress tool results, pin facts, summarise history.
- Stable prefix for prompt cache; volatile content last; question at the end.
