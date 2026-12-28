---
title: Context compaction and summarisation strategies
group: Latest — Dec 2026 update
order: 326
---
# Context compaction and summarisation strategies

## Definition

Context compaction compresses a growing agent context — history, tool results, reasoning — into a smaller representation so long tasks fit the window and cost less, while preserving what future steps need. Strategies range from rolling free-text summaries, to structured state extraction (decisions, facts, open items as typed fields), to sub-agent isolation where bulky subtask context never enters the main window at all. Every compaction loses information; the craft is choosing what to lose and measuring the loss.

## Intuition

Meeting notes versus a transcript. A good note-taker captures decisions, owners and deadlines, and discards small talk — but if the dispute later turns on exact wording, notes fail where the transcript would not. Compaction is note-taking under uncertainty about future questions. Structured extraction is notes with a template; free-text summary is prose notes; sub-agent isolation is sending someone else to the meeting and reading only their report.

## How it works / Formal theory

Trigger compaction by threshold (for example at 70% of window) rather than at the limit, leaving headroom for the summary operation itself. Preserve verbatim: system instructions, current task specification, unresolved commitments, identifiers (IDs, amounts, dates), and recent turns. Compress: old tool outputs (extract findings, drop payloads), exploratory dead ends (one line: tried X, failed because Y), and repetitive history.

Structured state extraction beats free-text for anything checkable: a schema of {goal, decisions[], facts{}, open_items[], artifacts[]} survives repeated compaction with less drift than prose summaries of summaries, which progressively hallucinate and drop qualifiers. Hybrid is common: structured state plus a short narrative summary. Information-loss evaluation is mandatory: run tasks with and without compaction at matched budgets and compare success, plus probe questions about early-context details after compaction.

```text
trigger: context_tokens > 0.7 x window
preserve verbatim: instructions, task spec, IDs/amounts/dates, open commitments, last k turns
compress: old tool payloads -> findings; dead ends -> one-liners; history -> structured state + summary
loss_eval: success_rate(compacted) vs success_rate(full); probe early-detail recall
sub-agent isolation: bulky subtask in fresh context; return distilled report only
```

Repeated compaction compounds loss; cap compactions per run or re-derive state from durable artifacts when possible.

## Diagram

```text
+--------------------------------------------------------------------+
| Context compaction and summarisation strategies                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Trigger ~70% window; preserve instructions/IDs/commitments      |
| verbatim                                                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Structured state + short summary beats prose-only over repeats  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Shape tool results continuously                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Measure loss: success delta and early-detail probes             |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a coding agent on a long refactor, 200k window. Without compaction it hits the limit at step 60 and fails. With compaction at 70%: tool outputs (test logs, file dumps) reduced to findings, structured state tracking {files_changed, decisions, failing_tests, open_todos}. The run completes in 95 steps with three compactions. Evaluation across 30 hypothetical tasks: success 73% compacted versus 70% for a truncated-history baseline and 76% for an oracle with unlimited context — compaction recovers most of the gap at roughly 40% lower token cost than carrying full history. Probe failures cluster on exact error-message wording from early steps, so error strings for unresolved failures join the preserve-verbatim list.

Compaction interacts with caching and cost in ways worth measuring: a compacted context invalidates prefix caches, so compacting too frequently can raise latency even as tokens fall. Batch compaction at natural boundaries — subtask completion, phase changes — rather than mid-reasoning, and keep the preserved prefix (instructions, task spec) byte-stable so cache reuse survives across compactions.

## Comparisons & trade-offs

| Strategy | Loss profile | Cost | Best for |
| --- | --- | --- | --- |
| Rolling free-text summary | Qualifiers, exact values drift | One call per compaction | Conversational continuity |
| Structured state extraction | Schema-bounded; misses unlisted fields | Extraction call + schema design | Tasks with decisions/facts/open items |
| Tool-result shaping only | Low; payloads dropped after findings | Cheap, continuous | Tool-heavy loops |
| Sub-agent isolation | Report-level only | Sub-agent run cost | Bulky research/exploration subtasks |
| Truncation (drop oldest) | Arbitrary, silent | Free | Almost nothing; last resort |
| Retrieval over full history | Depends on retrieval | Index + query cost | Very long horizons with sparse relevance |

## Failure modes & traps

- **Summary of summaries drift:** each compaction invents slightly more; anchor with structured state and verbatim identifiers.
- **Losing commitments:** "user approved ₹5,000 cap" summarised away, agent later exceeds it.
- **Compacting at the limit:** no headroom left to perform compaction or continue; trigger at ~70%.
- **Preserving payloads, dropping decisions:** keeping raw logs while summarising away what was decided — exactly backwards.
- **Unmeasured loss:** shipping compaction because tokens fell, without task-success comparison.
- **Compacting instructions:** system/task spec must never be summarised by the model it constrains.

## Interview follow-ups

**Q1. When do you compact?** At a threshold like 70% of window, or proactively when tool payloads bloat context; always with headroom to complete the operation.

**Q2. Structured extraction or free-text summary?** Structured for checkable state (decisions, facts, IDs, open items); short narrative alongside for nuance. Prose-only drifts over repeated compactions.

**Q3. What is preserved verbatim?** Instructions, task spec, identifiers, amounts, dates, open commitments and recent turns.

**Q4. How do you measure information loss?** Task success with vs without compaction at matched budget, plus probe questions on early-context details.

**Q5. Compaction or sub-agent isolation?** Isolation prevents bloat entering the main context — preferable for bulky subtasks. Compaction manages bloat already present. Mature harnesses use both.

## Deep dive — derivations, edge cases and decision rules

Compaction trades recall for room. If a history of $H$ tokens is compressed to $\alpha H$, the freed space is $(1-\alpha)H$, but the probability that any particular early detail survives depends on whether it was recognised as important before its importance was known. Repeated compaction compounds loss: after $m$ rounds, a detail that survives each round with probability $s$ remains with probability $s^m$, and summaries of summaries drift because qualifiers, negations, and exact values are the first casualties. Structured state extraction raises $s$ for checkable fields by copying them verbatim, while prose summarisation keeps narrative coherence at the price of precision.

$$P(\text{detail survives }m\text{ rounds})=s^m,\qquad \text{effective window}\approx W-( \alpha H + P)$$

where $W$ is the window and $P$ the preserved prefix. Triggering compaction at a fixed fill fraction is crude: the right trigger depends on growth rate per step and the cost of a cache-invalidating rewrite. Compact too late and the model reasons in a nearly full, distraction-heavy context; compact too often and each rewrite loses detail and breaks prefix caching.

**Second hypothetical (distinct from the coding-refactor example above).** A research agent with a 128k window accumulates about 6k tokens per source it examines. Without compaction it can examine roughly 18 sources before history crowds out synthesis. Compacting at 70% fill with $\alpha=0.25$ reduces a 90k history to about 22.5k, freeing room for roughly 11 more sources per cycle. In this hypothetical, probe questions about early sources are answered correctly 88% after one compaction, 79% after two, and 68% after three when using prose summaries; structured extraction of claims, figures, and citations raises those figures to 94%, 90%, and 85%. Sensitivity: if sources are mostly redundant, aggressive compaction with $\alpha=0.15$ barely changes synthesis quality and saves about 30% of input tokens; if each source contains unique figures, the same ratio drops probe accuracy below 60% by the second round. The safe ratio is a property of redundancy in the material.

Edge cases: compaction runs mid-reasoning and drops the hypothesis being tested; an unresolved error string is paraphrased so later search cannot match it; commitments made to the user ("I will check X") vanish from the summary; two entities with similar names merge into one; and the summary asserts a conclusion the evidence only suggested, which later steps treat as established. Adversarial content can also survive compaction preferentially if it is phrased as an instruction, while surrounding caveats are summarised away.

Decision rules: if probe accuracy on early-context details falls below 85% after compaction, then move checkable fields to structured verbatim state. If compaction would be the third or later round, then prefer retrieval over the raw archive to further summarisation. If growth per step exceeds about 5% of the window, then trigger compaction at 60–70% fill rather than waiting for 90%. If a detail is an identifier, amount, date, negation, or open commitment, then preserve it verbatim outside the summary. If cache invalidation cost exceeds token savings at the current compaction frequency, then batch compaction at subtask boundaries.

Compaction quality needs its own evaluation harness. Build probe sets from real long tasks: questions whose answers sit early, mid, and late in the history, including exact values, negations, and open commitments, then measure probe accuracy after each compaction round and ratio. Pair that with end-task success, since a summary can preserve trivia while losing the goal. Also compare against alternatives at equal token budget — retrieval over the raw archive, sliding window with pinned state, hierarchical summaries — because compaction is one point in a design space. Choose per workload; a support conversation and a research synthesis rarely share the same optimum.

### Sources
- [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560)
- [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172)

## Cheat sheet

- Trigger ~70% window; preserve instructions/IDs/commitments verbatim.
- Structured state + short summary beats prose-only over repeats.
- Shape tool results continuously; compact history periodically.
- Measure loss: success delta and early-detail probes.
- Sub-agent isolation prevents bloat; compaction cures it.
