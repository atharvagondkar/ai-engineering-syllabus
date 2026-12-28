---
title: Subagents and context isolation
group: Latest — Dec 2026 update
order: 329
---
# Subagents and context isolation

## Definition

Subagents are child agents spawned by a main agent to handle a bounded subtask in a fresh, isolated context window, returning a distilled result. Isolation is the point: the subagent's exploration — file dumps, search results, dead ends — never pollutes the main context, and the main agent's history does not bias or bloat the subagent's work. The main agent briefs, budgets and integrates; the subagent executes and reports.

## Intuition

A senior engineer delegating research to an intern: "Find how our three competitors price enterprise tiers; bring me a table with sources." The intern reads forty pages; the engineer reads one table. If instead the engineer read all forty pages personally, their working memory for the actual decision would be crowded out. Subagents protect the main context for judgement by pushing volume work into disposable contexts.

## How it works / Formal theory

The brief is a contract: objective, inputs, constraints, output format, budget (steps/tokens/time) and what evidence to cite. The subagent runs its own loop with its own tools — often a cheaper model suffices for search/extraction — and returns a structured report. The parent verifies (citations resolve, schema valid, spot-checks) before integrating, because a distilled report can distil errors as efficiently as facts.

```text
parent context cost without subagent: O(all exploration tokens), retained all run
with subagent: brief (~200 tokens) + report (~500-1500 tokens)
subagent cost: exploration tokens at subagent model price, then discarded
win iff report quality adequate AND parent context saved > coordination overhead
parallel subagents: latency = max(subagent latencies) + integration
```

Choose subagents for volume-heavy, self-contained subtasks: research sweeps, codebase exploration, log analysis, document extraction. Keep tightly-coupled, iterative work in the main context where shared state changes every step.

## Diagram

```text
+--------------------------------------------------------------------+
| Subagents and context isolation                                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Fresh context per subtask; parent receives distilled report     |
| only                                                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Brief = objective + inputs + schema + evidence + budget         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Parallelise independent subagents                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Cheaper models for volume work                                  |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a main agent drafting an investment memo spawns three subagents in parallel — financials extraction, competitor scan, regulatory scan — each briefed with schema and 15-step budget on a mid-tier model. Each explores 30–60k tokens of source material; reports return at roughly 1k tokens each with citations. Parent context grows by ~3.5k tokens instead of ~140k, synthesis quality improves because the parent reasons over findings rather than raw dumps, and wall-clock is 2 minutes versus a hypothetical 7 serially. Total spend is higher than a single-agent run that truncates sources, but lower than a single frontier-model run reading everything — and the eval shows fewer missed regulatory items.

Nested spawning needs a depth limit for the same reason delegation does: subagents spawning subagents multiplies cost and dilutes accountability. Most harnesses cap depth at one or two and require the parent to approve deeper fan-out explicitly, with budgets subdivided at each level so the total remains bounded by the original run's cap.

## Comparisons & trade-offs

| Approach | Parent context | Cost | Latency | Risk |
| --- | --- | --- | --- | --- |
| Main agent does everything | Bloated by exploration | Frontier tokens for volume work | Serial | Context overflow, distraction |
| Subagents (isolated) | Brief + distilled report | Cheaper model for volume | Parallelisable | Report omits crucial nuance |
| Context compaction | Compressed history | Summary calls | Serial | Loss compounds over repeats |
| Retrieval into main context | Chunks injected | Embedding + tokens | Fast | Retrieval misses, chunk bloat |
| Supervisor–workers (persistent roles) | Reports funnel | 2–5× | Parallel | Heavier machinery than needed |

## Failure modes & traps

- **Vague briefs:** "research competitors" returns unusable prose; specify questions, schema, sources and budget.
- **Unverified reports:** integrating subagent findings without citation checks imports hallucinations at one remove.
- **Subagent sprawl:** spawning for trivial subtasks where coordination costs more than doing it inline.
- **Context leakage into briefs:** pasting the parent's whole history into the brief, defeating isolation and leaking sensitive data.
- **No budget per subagent:** one child's exploration spiral consumes the run's spend.
- **Serial spawning:** launching subagents one at a time when they are independent, paying latency for no reason.

## Interview follow-ups

**Q1. Subagent or compaction?** Subagents prevent bloat; compaction cures it. Volume-heavy subtasks go to subagents; the main thread compacts as it grows.

**Q2. What goes in a brief?** Objective, inputs, constraints, output schema, evidence requirements and budget — self-contained, because the subagent cannot see parent context.

**Q3. Which model for subagents?** Sized to subtask: cheaper models for search/extraction, stronger for analysis. Parent keeps the strongest reasoning for integration.

**Q4. How do you trust the report?** Schema validation, citation resolution, spot-checks against sources, and confidence/gap fields required in the report format.

**Q5. When do subagents hurt?** Tightly-coupled iterative work, tiny subtasks, or when nuance loss in distillation outweighs context saved.

## Deep dive — derivations, edge cases and decision rules

Isolation pays when the parent's retained context, not total token spend, is the scarce resource. Let a subtask require exploring $E$ tokens of source material, let the brief cost $B$ tokens, and let the report return $R$ tokens. Done inline, the parent carries roughly $E$ extra tokens through every subsequent reasoning step, so its cost compounds across the remaining $s$ steps of the run; delegated, the parent carries $B+R$ while $E$ is paid once, possibly at a cheaper model's price. A crude break-even, pricing parent tokens at $c_p$ per token-step and subagent tokens at $c_c$, is:

$$\text{delegate iff } (E - B - R)\, s\, c_p \;>\; E\, c_c + \text{coordination cost}.$$

The left side grows with remaining steps $s$, which is why early, volume-heavy exploration in a long run delegates well while the same subtask near the end does not. Latency has its own arithmetic: $n$ parallel subagents finish at the maximum of their durations, not the mean, so adding workers yields diminishing returns and a fat tail. If each subagent independently has a 10% chance of a slow spiral, the chance at least one of eight spirals is $1-0.9^8 \approx 57\%$ — parallelism converts rare individual stalls into routine makespan stalls unless per-subagent budgets and deadlines truncate the tail.

Second, hypothetical example: auditing a monorepo before a framework migration, a parent spawns six subagents, one per service, each reading about 45k tokens of code and returning a 900-token report against a 250-token brief. Parent context grows by roughly $6 \times 1{,}150 \approx 6.9$k tokens instead of 270k, and with perhaps 15 parent steps remaining, the retained-context saving dwarfs the cheaper-model exploration bill. Sensitivity check: if reports balloon to 6k tokens each because the brief failed to demand a schema, parent growth becomes about 37.5k tokens and, worse, the parent must now re-read six mini-essays with overlapping caveats — the isolation win shrinks toward the coordination cost. Conversely, if each service held only 4k tokens of relevant code, inline reading would cost 24k parent tokens once, and spawning six agents would mostly purchase overhead; the break-even formula, fed honest $E$ and $R$, separates these regimes before the run rather than after the invoice.

Edge cases: subagents that share a mutable workspace can overwrite each other's findings or race on the same files, so isolation should extend to write scopes, not just context. A brief that omits a constraint the parent considered obvious — a deadline, a forbidden source, a definition of done — produces a polished report answering the wrong question, and the parent cannot see the omission from the report alone. Correlated errors are subtler: six subagents on the same model with similar briefs may all miss the same class of issue, and their agreement then masquerades as independent confirmation. Finally, reports that cite sources the parent never opens transfer trust without evidence; citation resolution should be mechanical, checking that quoted text exists at the cited location.

Decision rules with thresholds:

- If expected exploration exceeds roughly 15k tokens and the report can be schema-bound under 1.5k, then delegate; if exploration is under about 5k tokens, then read inline.
- If subtasks share state that changes between steps, then keep them in the parent even when they are voluminous.
- If fan-out exceeds about eight parallel subagents, then require per-subagent deadlines and a partial-results policy, because tail latency dominates the makespan.
- If a report's claims cannot be spot-checked against cited sources within a few minutes, then reject the brief design, not just the report.
- If two subagents return materially conflicting findings, then spawn a targeted verification pass or read the disputed source directly instead of averaging the reports.

### Sources

- [Anthropic, How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Claude Code sub-agents documentation](https://code.claude.com/docs/en/sub-agents)

## Cheat sheet

- Fresh context per subtask; parent receives distilled report only.
- Brief = objective + inputs + schema + evidence + budget.
- Parallelise independent subagents; verify citations before integrating.
- Cheaper models for volume work; parent context reserved for judgement.
- Isolation prevents bloat; compaction manages what remains.

A useful accounting habit: report context saved alongside spend. Teams often track subagent cost but not the parent-context tokens avoided, which biases decisions against isolation even when total cost and quality both improve. Measure both sides of the ledger on the same eval set, including synthesis quality, before setting spawn thresholds in the harness.
