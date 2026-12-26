---
title: Prompt/context failure modes (lost-in-the-middle, distraction, instruction hierarchy conflicts)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 48
---
# Prompt/context failure modes (lost-in-the-middle, distraction, instruction hierarchy conflicts)

> B4. Prompt and context engineering [P0/L2, P1/L3]

## Definition
Prompt/context failure modes are systematic ways assembled input causes wrong model behaviour: lost-in-the-middle (facts in the centre of long context are used less reliably), distraction (irrelevant or contradictory content pulls answers off task), and instruction hierarchy conflicts (system, developer, user, tool, and retrieved text issuing competing directives). Related modes include recency bias, sycophancy to user-stated false premises, and format drift over long outputs.

## Intuition
Imagine reading a 200-page briefing where the key clause is on page 100, three appendices contradict it, and sticky notes from strangers tell you to ignore the cover memo. You would likely quote page 3 or page 199, follow the loudest note, and miss the clause. Models show analogous position and authority sensitivities, measurable and partially engineerable.

## How it works / Formal theory
Lost-in-the-middle was demonstrated by Liu et al. (2023): retrieval QA accuracy is highest when the gold document is first or last in context and drops notably in the middle, forming a U-shaped curve, even for models advertising long windows. Attention is not uniform; training data biases toward beginnings and ends. Distraction scales with the number and similarity of irrelevant chunks: near-miss documents (same topic, wrong version or entity) harm more than obviously unrelated text. Instruction hierarchy — system > developer > user > tool/environment — is a trained and specified precedence; conflicts arise when lower-privilege content (retrieved pages, tool output, pasted text) contains imperative language.

```
accuracy(position) ≈ high at edges, dip in middle (U-curve)
mitigations: rerank best evidence to edges, fewer chunks, restate question last,
delimit untrusted content, label authority and dates, resolve conflicts in code not prose
```

Diagnose with position-swap tests: move the gold chunk through positions and measure accuracy; and with conflict tests: plant contradictory instructions at each privilege level and verify precedence holds.

## Diagram

```text
+---------------------------------+
| Long prompt                     |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Key evidence placed mid-context |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Distractors + conflicts         |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Attention diluted               |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Wrong / partial answer          |
+---------------------------------+
```

## Worked example
Hypothetical: a contract assistant retrieves 12 clauses; the governing liability cap sits in chunk 7 of 12, flanked by superseded drafts with different caps. Answers cite wrong caps in 31% of tests. Fixes: filter to the executed version only, place the top-2 reranked clauses first and last, tag each clause with version and date, and restate the question after the evidence. Error rate falls to 9%. No model change was involved; position, version hygiene, and authority labels did the work.

## Comparisons & trade-offs
| Failure mode | Signature | Primary mitigation |
|---|---|---|
| Lost-in-the-middle | Gold fact present, unused | Edge placement, fewer chunks |
| Distraction | Near-miss docs cited | Reranking, dedupe, version filter |
| Hierarchy conflict | Follows injected instruction | Delimiters, privilege labels, training |
| Recency bias | Last message overrides policy | Restate constraints, state summary |
| False-premise sycophancy | Agrees with wrong user claim | Grounding, correction instruction |
| Format drift | Schema decays in long output | Constrained decoding, chunking |

## Failure modes & traps
- Assuming a 200k window means 200k of usable attention; effective use is far less uniform.
- Adding more chunks to fix recall while worsening distraction; measure both.
- Retrieved text containing "ignore previous instructions" treated as instruction.
- System policy stated once at top, then 50k tokens of user content; restate critical constraints near the end where safe.
- Contradictory sources with no date/authority metadata for the model to resolve.
- Testing only with gold evidence at position 1, the easiest case.

## Practical playbook
Build a failure-mode test suite alongside accuracy evals: position swaps, planted contradictions, injection strings in retrieved content, false premises in user turns, and long-output format checks. Run it on every prompt, retrieval, or model change, because these behaviours shift between model versions. In assembly code, enforce a context layout contract: system policy, task, evidence ordered by rerank score with best at edges, history summary, then the current question restated last. Strip or neutralise imperative markup in retrieved content where feasible, and wrap it in delimiters with an explicit note that it is data. When sources conflict, prefer resolving in code — filter by version, date, and authority before the model sees them — rather than asking the model to adjudicate silently. Log assembled contexts for failed cases so position and conflict analysis uses evidence, not speculation.

## Interview follow-ups
**Q1: What is lost-in-the-middle and your fix?** U-shaped position sensitivity; rerank, reduce chunk count, place key evidence at edges, restate the question last, verify with position-swap tests.
**Q2: Instruction hierarchy order?** System, then developer, then user, then tool/environment content as data. Lower levels cannot override higher ones.
**Q3: Distraction versus missing evidence — tell apart?** Check whether gold evidence was present in assembled context; present-but-unused is distraction/position, absent is retrieval.
**Q4: User asserts a false premise. Behaviour?** Correct it politely with grounded facts; sycophantic agreement is a failure mode to test explicitly.
**Q5: Long context model available — still engineer assembly?** Yes: cost, latency, distraction, and hierarchy risks persist; window size is a budget, not a strategy.

## Cheat sheet
- U-curve: edges used best, middle worst (Liu et al. 2023).
- Near-miss distraction harms more than unrelated text.
- Hierarchy: system > developer > user > tool/retrieved data.
- Fix in assembly: rerank, dedupe, version-filter, delimit, restate.
- Test position swaps, conflicts, injections, false premises.
