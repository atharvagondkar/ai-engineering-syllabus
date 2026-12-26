---
title: Context engineering for harnesses
group: Latest — Dec 2026 update
order: 324
---
# Context engineering for harnesses

## Definition

Context engineering is the harness discipline of deciding, at every step, exactly what enters the model's context window: system prompt, tool schemas, retrieved documents, conversation history, scratchpad and tool results — in what order, with what authority labels, and at what token cost. It supersedes prompt engineering as the operative skill because in agent systems the prompt is a small, static fraction of a large, dynamically assembled context.

## Intuition

A surgeon's tray: the right instruments, laid out in order, nothing extraneous, sharps handled with care. Dumping the whole supply cupboard on the tray does not make surgery better; it makes the right tool harder to find and contamination likelier. Models behave similarly — irrelevant or stale context dilutes attention, contradictory instructions confuse, and untrusted text placed where instructions live becomes instructions.

## How it works / Formal theory

Inventory the context budget by component and measure yield per token: which components actually change decisions? Typical assembly order: system instructions (highest authority), tool schemas, task specification, retrieved evidence (labelled untrusted data), history (summarised as it ages), recent tool results, current observation. Authority labelling is security-critical: content from tools, documents and web pages is data, never instructions, and the harness marks it as such structurally, not by hoping the model infers it.

Freshness and ordering matter: models attend unevenly across long contexts (lost-in-the-middle effects), so critical constraints belong at the start and end, evidence near the question it supports. Tool schemas for 40 tools can consume thousands of tokens every step; load schemas on demand or prune to relevant tools per phase. History management — summarise, extract structured state, drop raw tool outputs after extracting findings — keeps the window for signal.

```text
context = system + tools(relevant subset) + task + evidence(labelled data)
        + history(summarised) + recent_results + observation
yield_per_token(component) = quality_delta_when_removed / tokens(component)
optimise: cut lowest-yield components first; re-eval after each cut
hard rules: untrusted content labelled data; constraints at edges;
            secrets never enter context; PII minimised per step
```

Instrument composition per step — token counts by component, logged with the trace — or optimisation is guesswork.

## Diagram

```text
+--------------------------------------------------------------------+
| Context engineering for harnesses                                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Assemble context deliberately per step                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Authority labels: system > user > tool/document data (never     |
| instructions)                                                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Prune tool schemas, summarise history, cap and rerank evidence  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Constraints at context edges                                    |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a support agent's context averaged 28k tokens per step: system 2k, 46 tool schemas 9k, full history 8k, retrieved docs 6k, tool results 3k. Instrumentation plus ablation showed: pruning tool schemas to the 8 relevant per phase saved 7k with no quality change; summarising history older than 6 turns saved 5k; capping retrieved docs at 4 chunks with reranking saved 2k and slightly improved accuracy. Result: 14k tokens per step, hypothetical 48% cost reduction, latency down, eval pass rate unchanged at 87%. The exercise — cut tokens 30% without quality loss — succeeded because measurement preceded cutting.

Context assembly should be versioned like code: templates, ordering rules and pruning policies change behaviour as surely as model swaps, so they belong in version control with eval gates on changes. When quality regresses, the first diagnostic question is what the context actually contained at the failing step — which is answerable only if composition snapshots are stored with traces, redacted appropriately.

## Comparisons & trade-offs

| Component | Typical bloat | Control | Risk if cut too far |
| --- | --- | --- | --- |
| Tool schemas | All tools, every step | Phase-based subsets, on-demand load | Model cannot find needed tool |
| History | Raw transcript forever | Summarise + structured state | Lost commitments/details |
| Retrieved docs | Top-20 chunks unfiltered | Rerank, cap, dedupe | Missing key evidence |
| Tool results | Full payloads verbatim | Shape/truncate, extract findings | Lost detail for follow-ups |
| System prompt | Accumulated rules | Periodic pruning, evals | Removed rule prevented a past incident* |

*Test removals against evals; rules often exist because of a past incident.

## Failure modes & traps

- **Untrusted text as instructions:** tool/document content entering context unlabelled, enabling injection.
- **Schema bloat:** dozens of tool definitions crowding out evidence and confusing tool choice.
- **Stale history dominance:** early conversation outweighing current task state; summarise and extract state.
- **Middle burial:** critical constraints placed mid-context where attention is weakest.
- **Secrets/PII in context:** credentials or full customer records pasted in "for completeness", then logged in traces.
- **Cutting blind:** token reduction without ablation evals, discovering quality loss from users.

## Interview follow-ups

**Q1. Context engineering vs prompt engineering?** Prompt engineering crafts static instructions; context engineering manages the full dynamic window per step — composition, order, authority, freshness and cost.

**Q2. How do you find what to cut?** Instrument tokens by component, ablate one component at a time against an eval set, cut lowest yield-per-token first.

**Q3. How do you handle untrusted content?** Structural labelling as data, instruction hierarchy enforcement, and policy checks before tool calls — never relying on the model to distinguish.

**Q4. Where do constraints go in a long context?** At the edges — system prompt and near the current task — with evidence adjacent to the question it supports.

**Q5. How many tools should be in context?** As few as the phase needs; large tool sets degrade selection accuracy and burn tokens. Route or load on demand.

## Cheat sheet

- Assemble context deliberately per step; instrument by component.
- Authority labels: system > user > tool/document data (never instructions).
- Prune tool schemas, summarise history, cap and rerank evidence.
- Constraints at context edges; evidence near its question.
- Optimise yield per token with ablation evals, not vibes.
