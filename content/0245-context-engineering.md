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

## Deep dive — derivations, edge cases and decision rules

Attention gives a concrete reason why context quality beats context quantity. In a transformer, every token can attend to every other token, so $n$ tokens induce $n^2$ pairwise relationships, while the attention weights for a given query must sum to one. Adding irrelevant tokens does not merely add cost; it dilutes the weight available to relevant tokens and gives the model more plausible-looking distractors to retrieve from, especially in the middle positions that receive less effective attention. A practical model is to score each candidate block $i$ by expected utility $u_i$ — the probability it changes the answer for the better, times the value of that change — against its token cost $c_i$, then fill the budget greedily by density:

$$\text{include blocks in decreasing } \frac{u_i}{c_i} \text{ until } \sum c_i \le B$$

where $B$ reserves room for instructions and output. This framing explains why a 300-token pinned fact sheet routinely beats a 30,000-token dump: density, not volume, is the objective, and blocks whose utility is speculative should lose to blocks whose utility is demonstrated by evals.

Consider a hypothetical insurance claims assistant answering coverage questions. Version one loads the full 140,000-token policy library section plus 25,000 tokens of claim history into every call: accuracy 68%, input cost dominating at, say, \$0.31 per question. Version two retrieves the six most relevant clauses (3,600 tokens), pins definitions (700 tokens), summarises history to 1,200 tokens, and keeps instructions and tools at 4,500 tokens — about 10,000 tokens total — reaching 84% accuracy at roughly \$0.03 per question. Sensitivity check: double the retrieved clauses from six to twelve, adding 3,600 tokens. If recall of the decisive clause rises from 91% to 94% but two of the extra clauses are near-duplicate exclusions that occasionally flip answers, net accuracy might move only to 85% while cost rises about a third. The marginal token is buying less and less, and past some point the distraction term dominates: at twenty clauses the same system could plausibly fall back below 82% despite containing strictly more information. The curve to measure is accuracy against tokens, and its peak, not the window size, sets the budget.

Edge cases arise when context components disagree or age. A retrieved clause from a superseded policy year and a current endorsement can both look authoritative; without effective-date labels the model averages them into a confident error. Conversation history can contain the user's earlier, abandoned instruction, which competes with the current one unless superseded turns are dropped or explicitly marked. Tool results that embed web text turn data into apparent instructions, so provenance wrapping is a security control, not formatting fussiness. Few-shot examples leak content patterns: examples all drawn from one product line teach the model to answer as if every claim were that product. Output headroom is the silent failure — a context filled to 98% of the window truncates the answer mid-structure, converting a correct reasoning trace into an unparseable response.

Thresholds that work in practice: if a block cannot justify its tokens on an accuracy-versus-tokens eval, then cut or compress it. If retrieved evidence exceeds roughly a third of the window for a routine question, then retrieval is probably too loose and should be tightened or reranked. If sources can conflict, then label authority and dates and state precedence explicitly rather than hoping the model infers it. If content is volatile, then place it after the stable prefix so prompt caching survives; if a block changes every call, then it never belongs in the prefix. If the corpus is small, static, and fits comfortably with headroom, then long-context stuffing is acceptable — but only after an eval shows it matching retrieval, not before.

### Sources

- Anthropic, Effective context engineering for AI agents: https://www.anthropic.com/research/effective-context-engineering-for-ai-agents
- Lost in the Middle: How Language Models Use Long Contexts: https://arxiv.org/abs/2307.03172

## Cheat sheet

- Budget the window: system/tools, evidence, history, headroom — yield per token is the metric.
- Lost-in-the-middle + context rot: more tokens can mean worse answers.
- Label provenance/freshness; untrusted text is data, wrapped and marked.
- Retrieve on demand, compress tool results, pin facts, summarise history.
- Stable prefix for prompt cache; volatile content last; question at the end.
