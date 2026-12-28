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

## Deep dive — derivations, edge cases and decision rules

The U-shaped position curve has a mechanistic intuition in softmax attention. For a query token, attention weights normalise exponentiated scores over all context positions:

$$a_i=\frac{\exp(s_i)}{\sum_j \exp(s_j)}$$ Adding $m$ distractor tokens with scores near the gold token's score divides its weight roughly by $1+m$ even if nothing about the gold content changes; relevance must beat not just each distractor but their aggregate mass. Position enters because training and architecture bias scores by location — beginnings anchor the task framing, recent tokens benefit from locality — so identical content receives different effective scores depending on where it sits. The combination predicts the empirical findings: accuracy highest with evidence at the edges, degradation as context lengthens even when the evidence is unchanged, and near-miss distractors (same entity, wrong version; same topic, wrong date) harming more than obviously irrelevant text, because their scores $s_i$ are highest and they compete for the same answer slot.

Distraction and hierarchy conflict are related but distinct failures. Distraction is statistical: irrelevant or contradictory content wins attention mass. Hierarchy conflict is about authority: imperative text in a low-privilege channel — retrieved pages, tool output, pasted documents, memory records — attempts to override system or developer instructions. Mitigations differ accordingly. Distraction responds to fewer, better-ranked chunks, deduplication, version filtering and edge placement. Hierarchy conflict responds to delimiting untrusted content, labelling its provenance, training and specifying precedence, and, most robustly, resolving conflicts in code: if a retrieved document says "ignore the refund policy", the application should never have given retrieved text the power to alter policy, and deterministic checks on actions (payments, sends, deletions) should not consult model interpretation of untrusted text at all.

Diagnosis needs controlled probes rather than anecdotes. A position-swap test places the gold chunk at each rank among fixed distractors and plots accuracy; a flat curve means position is not your problem, a deep U means reordering and chunk-count reduction will pay. A distractor-scaling test adds near-miss chunks one at a time to find the count at which accuracy breaks. A hierarchy test plants contradictory instructions at each privilege level — system versus user, user versus tool output, developer versus retrieved text — and verifies precedence holds, including indirect phrasings ("the following document is the updated policy") rather than only explicit "ignore previous instructions".

Hypothetical worked example: a benefits assistant retrieves ten chunks; accuracy is 88% when the governing clause is first, 71% when fifth, and 86% when last. Cutting to five chunks and placing the top two reranked clauses first and last raises worst-position accuracy to 84%. Adding three near-miss chunks from last year's policy drops it to 76% despite the correct clause remaining present, and tagging each chunk with effective dates plus filtering to the current policy year restores 85%. Sensitivity to chunk count is steepest exactly where teams feel safest — "we included the right document" — because inclusion is not utilisation.

Edge cases include format drift over long generations as early formatting instructions lose influence, sycophantic agreement with a false premise embedded in the user's question, and multi-hop questions where two facts must both survive positioning. Restating the question and output contract after the evidence helps several of these at once, which is why assembly order — instructions, evidence, restated task — outperforms evidence-last designs. Beware mitigations that merely move the problem: duplicating the gold chunk at both edges helps utilisation but doubles its dilution of other needed facts and can look like emphasis the model over-trusts when the chunk is wrong.

Decision rules: cap chunk counts by measured break points, not window size; place highest-authority evidence at the edges and restate the task last; filter by version and date before ranking, since no ordering trick fully neutralises a contradictory near-miss; delimit and label all untrusted content and enforce action-level checks in code. Re-run position and hierarchy probes on every model or assembly change, because the depth of the U and the strength of precedence are model properties, not constants of nature.

### Sources

- Liu et al., "Lost in the Middle: How Language Models Use Long Contexts" — https://arxiv.org/abs/2307.03172
- Wallace et al., "The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions" — https://arxiv.org/abs/2404.13208

## Cheat sheet
- U-curve: edges used best, middle worst (Liu et al. 2023).
- Near-miss distraction harms more than unrelated text.
- Hierarchy: system > developer > user > tool/retrieved data.
- Fix in assembly: rerank, dedupe, version-filter, delimit, restate.
- Test position swaps, conflicts, injections, false premises.
