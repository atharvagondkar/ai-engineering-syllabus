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

## Cheat sheet

- Fresh context per subtask; parent receives distilled report only.
- Brief = objective + inputs + schema + evidence + budget.
- Parallelise independent subagents; verify citations before integrating.
- Cheaper models for volume work; parent context reserved for judgement.
- Isolation prevents bloat; compaction manages what remains.

A useful accounting habit: report context saved alongside spend. Teams often track subagent cost but not the parent-context tokens avoided, which biases decisions against isolation even when total cost and quality both improve. Measure both sides of the ledger on the same eval set, including synthesis quality, before setting spawn thresholds in the harness.
