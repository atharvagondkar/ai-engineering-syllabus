---
title: Context engineering as the broader discipline
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 44
---
# Context engineering as the broader discipline

> B4. Prompt and context engineering [P0/L2, P1/L3]

## Definition
Context engineering is the discipline of assembling everything a model sees at inference time — system instructions, retrieved documents, conversation history, tool results, memory, and user input — within a token budget, so the model has the right information, in the right form and order, at the right moment. Prompt engineering designs the instruction; context engineering designs the whole information environment.

## Intuition
A model is a brilliant analyst handed a briefing pack. Prompt design writes the cover memo; context engineering decides which documents go in the pack, in what order, with what summaries, and what gets left out. Most "model is dumb" complaints in production are briefing-pack failures: the decisive fact was absent, buried, stale, or contradicted by an older document in the same pack.

## How it works / Formal theory
The context window is a budget to allocate: system/policy (fixed), task instruction, retrieved evidence, history, tool outputs, and reserved output tokens. A typical allocation for a support assistant might be 10% system, 50% retrieved evidence, 20% history, 20% reserved output. Techniques: retrieval with relevance and recency ranking; compression/summarisation of history; structured state (slots, summaries) instead of raw transcript; ordering with key evidence near start and end; deduplication; provenance tags so the model can cite and distinguish sources; and just-in-time loading — fetch detail via tools only when needed rather than stuffing everything upfront.

```
usable = window - reserved_output - safety_margin
allocate by expected value: rank chunks by relevance x authority x freshness / tokens
yield per token = quality gain attributable to a context block / its token count
```

Measure context quality directly: evidence recall (was the needed fact present?), distraction rate (irrelevant chunks present), and answer accuracy conditioned on evidence presence. If accuracy is high when evidence is present but low overall, fix retrieval/assembly, not the prompt wording.

## Diagram

```text
+-------------------------+
| System + tools + memory |
+-------------------------+
             |
             v
+-------------------------+
| Retrieved evidence      |
+-------------------------+
             |
             v
+-------------------------+
| History, compressed     |
+-------------------------+
             |
             v
+-------------------------+
| Token budget allocation |
+-------------------------+
             |
             v
+-------------------------+
| Model context window    |
+-------------------------+
```

## Worked example
Hypothetical: a policy assistant stuffs the top 20 retrieved chunks (16,000 tokens) into every request. Accuracy 74%, cost high, latency 6s. Analysis shows the gold chunk is present in 88% of cases but often ranked 12th–20th, amid near-duplicate older policy versions. Redesign: deduplicate by document version, keep top 5 chunks (4,000 tokens), add effective-date tags, restate the question after evidence. Accuracy rises to 83%, latency halves, token cost drops ~70%. Less context, better chosen, beat more context.

## Comparisons & trade-offs
| Approach | Strength | Weakness |
|---|---|---|
| Stuff everything | Simple, high recall | Cost, distraction, lost-in-middle |
| Top-k retrieval | Focused, cheap | Misses evidence if ranking poor |
| Summarised history | Bounded growth | Detail loss, summary errors |
| Structured state/slots | Precise, queryable | Schema design effort |
| Just-in-time tool loading | Fresh, minimal | Extra round trips, tool failures |
| Long-context model | Less assembly logic | Price, latency, still distractible |

## Failure modes & traps
- Treating window size as a target to fill; irrelevant context actively degrades answers.
- Mixing stale and current document versions without dates or authority markers.
- Raw transcript history growing until it crowds out evidence and instructions.
- Tool outputs dumped verbatim (10k tokens of JSON) instead of projected to needed fields.
- No token accounting per block, so one component silently starves the rest.
- Untrusted retrieved text presented with the same authority as system instructions — injection path.
- Optimising prompt wording while evidence recall is the real bottleneck.

## Practical playbook
Instrument context assembly as a first-class component with its own logs: which blocks were included, their token counts, source IDs and versions, retrieval scores, and what was dropped by the budget. Without that trace, debugging a wrong answer means guessing what the model saw. Build a context viewer for support and QA so a human can replay the exact assembled input; this single tool resolves most "why did it say that" investigations in minutes.

Set explicit policies per source: maximum age for retrieved documents, authority ranking when sources conflict (current policy over archived policy, system over retrieved text), and redaction rules for personal data entering context. Review these policies when a new source is added, because each new source is a new injection and staleness surface. Periodically run ablation evals — remove one block at a time and measure quality change — to find blocks that cost tokens without earning their place, and blocks whose absence is catastrophic and therefore deserve redundancy. Context engineering maturity shows up as these measurements existing, not as a clever prompt.

## Interview follow-ups
**Q1: Prompt versus context engineering?** Prompt is the instruction artefact; context is the full assembled input including retrieval, history, memory, and tool results, managed under a budget.
**Q2: Bigger window solves it?** It relaxes the budget but not distraction, staleness, cost, or ordering effects; assembly quality still decides outcomes.
**Q3: How do you debug a wrong answer?** Inspect the assembled context: was evidence present, current, authorised, and prominent? Classify as retrieval, assembly, or generation failure.
**Q4: How do you allocate the budget?** By measured yield per token per block on an eval set; reserve output first, then fund blocks by marginal quality gain.
**Q5: Where does memory fit?** Memory is one context source, retrieved selectively with provenance and expiry, not an ever-growing transcript.

## Deep dive — derivations, edge cases and decision rules

Context engineering is constrained optimisation under an attention budget. With $n$ tokens in the window, self-attention forms $O(n^2)$ pairwise relationships, and each additional token competes for a finite pool of attention mass. A block of context therefore has two costs: its token price, and the dilution it imposes on every other block. Formally, choose blocks $i$ with token counts $t_i$ and expected quality contributions $q_i$ to maximise $\sum_i q_i$ subject to $\sum_i t_i \le B$, where $B$ is the usable budget after reserving output space. Because $q_i$ is not additive — duplicate chunks contribute almost nothing jointly, and a contradictory stale chunk contributes negatively — the practical algorithm is greedy by marginal value density, re-estimated after each admission:

$$\text{admit next block maximising }\frac{\Delta Q(\text{block}\mid\text{already admitted})}{t_{\text{block}}}$$

The conditioning is the discipline. Relevance scores from a retriever estimate standalone value, not marginal value given what is already in the pack, which is why near-duplicate top-ranked chunks waste budget: the second copy's $\Delta Q$ is near zero while its dilution cost is full price. Deduplication, version filtering and diversity-aware selection are approximations to this marginal calculation. Authority and freshness enter as multipliers on $q_i$; a slightly less relevant clause from the current executed contract outranks a highly relevant clause from a superseded draft, because the draft's expected contribution, once the risk of citing it is priced in, is negative.

Diagnosis should decompose failure before redesigning assembly. Measure evidence recall $R$ (the needed fact was present), and accuracy conditional on presence $A\mid R$. Overall accuracy is bounded by roughly $R\cdot(A\mid R)$ plus lucky guesses. If $R=0.70$ and $A\mid R=0.95$, retrieval is the bottleneck and prompt edits are theatre. If $R=0.97$ and $A\mid R=0.75$, the fact is present but buried, contradicted or badly positioned, and ordering, tagging and compression are the levers. Teams that skip this decomposition routinely spend weeks polishing instructions for a problem located in the briefing pack.

Hypothetical worked example: a 32,000-token usable budget is initially split as 2,000 system, 18,000 retrieved chunks, 10,000 raw history and 2,000 tool output. Ablation on 500 cases shows chunks beyond the top six add 0.3 points for 9,000 tokens, while summarising history to 2,500 tokens loses 0.2 points, and adding a 400-token structured state block (open commitments, resolved facts) gains 2.1 points. Reallocating to 9,000 tokens of chunks, 2,500 of summary, 400 of state and leaving the rest unspent lifts accuracy from 78% to 84% at lower cost. The unspent budget is not waste; it is reduced dilution. Sensitivity check: doubling retrieved chunks again in the new design drops accuracy back to 82.5%, confirming the optimum is interior, not at the window limit.

Edge cases arise from state that context assembly forgets: tool schemas silently consuming thousands of tokens, timestamps that make cached prefixes miss, user profile facts injected without provenance so the model cannot weigh them, and retrieved text containing imperative language that competes with system instructions. Just-in-time loading trades latency for freshness and budget, but introduces a new failure mode — the model must decide to fetch, and may not. Hybrid designs preload the small set of always-needed facts and expose the long tail through tools, with the fetch decision itself evaluated.

Decision rules: budget explicitly per block type and alert when a block overruns; rank candidate context by marginal value density, not raw similarity; tag every block with source, date and authority so conflicts are resolvable by the model; place the highest-value evidence near the start and end and restate the task last. Re-run the $R$ versus $A\mid R$ decomposition after any assembly change, and treat "the window is bigger now" as a reason to re-measure the optimum, not to abandon budgeting.

### Sources

- Anthropic, "Effective context engineering for AI agents" — https://www.anthropic.com/research/effective-context-engineering-for-ai-agents
- Liu et al., "Lost in the Middle: How Language Models Use Long Contexts" — https://arxiv.org/abs/2307.03172

## Cheat sheet
- Budget: window − output reserve − margin; allocate by yield per token.
- Evidence recall and distraction rate diagnose assembly quality.
- Dedupe, date-tag, order key evidence first/last, restate question.
- Project tool outputs to needed fields; summarise history into state.
- Untrusted content gets delimiters and lower authority, always.
