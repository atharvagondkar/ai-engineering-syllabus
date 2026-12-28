---
title: MCP tool-schema token bloat: budgeting and cutting tool surfaces
group: Latest — Dec 2026 update
order: 463
---
# MCP tool-schema token bloat: budgeting and cutting tool surfaces

> L9. MCP deep-dive: protocol, transports, auth & security (2026)

## Definition

MCP tool-schema token bloat is the accumulation of context-window cost from tool definitions exposed through Model Context Protocol servers: every connected server advertises its tools with names, descriptions, and JSON Schemas for parameters, and in many clients all of those definitions are injected into the model's context before the user says anything. With several servers connected, the surface can reach well over a hundred tools and tens of thousands of schema tokens. Schema budgeting is the practice of measuring that cost per server and per tool, setting an explicit token budget for the tool surface, and cutting — pruning, merging, deferring, or rewriting tools — until the surface fits, while proving with evaluations that task success and tool-selection accuracy have not degraded.

## Intuition

Tool schemas are a fixed tax on every conversation. They consume context that could hold the user's documents, they are re-sent (or re-cached) on every turn, and — less obviously — they degrade selection quality: the more similar tools compete, the more often the model picks the wrong one or calls one unnecessarily. A bloated surface is therefore simultaneously a cost problem, a latency problem, and an accuracy problem. The counter-intuition is that descriptions cannot simply be deleted: the model chooses tools based on names and descriptions, so cutting must preserve discriminative information. Budgeting forces the right conversation — which tools earn their tokens through usage and task value, and which are speculative surface area nobody calls.

## How it works / Formal theory

Measure first. Tokenise each tool's serialised definition exactly as the client presents it, and sum per server and overall:

$$T_{surface} = \sum_{servers} \sum_{tools} T(tool)$$

Rank tools by schema tokens against observed usage from traces: call frequency, task success contribution, and error rate. The long tail is usually stark — a minority of tools accounts for most calls, while many tools are never selected yet tax every request. Also measure selection confusion: which tool pairs get mistaken for each other in evaluation.

Cutting levers, roughly in order of safety. First, concise descriptions: remove marketing prose, duplicated parameter explanations, and examples that do not change selection, keeping purpose, when-to-use, and when-not-to-use cues. Second, parameter trimming: drop optional parameters the model rarely needs, shorten enum lists, avoid deeply nested schemas, and replace verbose type descriptions with clear names. Third, merging near-duplicate tools into one tool with a mode parameter, where the merged schema is smaller than the sum and selection becomes easier. Fourth, pruning: remove tools with no usage and no strategic need, or move them behind a separate profile enabled per task. Fifth, lazy or deferred loading: expose a small core surface plus a discovery mechanism, loading full schemas only for relevant tool groups; this changes the tax from fixed to per-need, at the cost of an extra selection step that must itself be evaluated.

Prompt caching softens but does not eliminate the tax: a stable schema prefix may be cached at reduced price, yet it still occupies context, still affects attention, and cache invalidation follows any surface change. Budget in tokens, not money, and state both: for example, tool surface at most 10 per cent of the context window, or an absolute cap chosen from your latency and cost objectives.

Validation is what separates budgeting from vandalism. Build an evaluation set of representative tasks with expected tool selections, run it before and after cuts, and compare task success, selection accuracy, turns to completion, and total tokens per successful task. A cut that saves 20,000 schema tokens but drops selection accuracy is a loss; a cut that saves tokens and improves selection — common when confusing duplicates merge — is the prize.

## Diagram

```text
6 MCP servers -> 130 tools -> ~45k schema tokens (illustrative)
        |
        v
Audit: tokens per tool vs usage from traces
        |
        +--> Rewrite descriptions (keep discriminators)
        +--> Trim parameters / enums / nesting
        +--> Merge near-duplicates
        +--> Prune unused tools / per-task profiles
        +--> Defer loading of rare tool groups
        |
        v
Budget check: surface <= cap (tokens & % of context)
        |
        v
Eval: task success & selection accuracy before / after
```

## Worked example

Hypothetical figures, using the illustrative scale above. Six servers expose 130 tools totalling 45,000 schema tokens. The context window is 200,000 tokens, so schemas alone claim 22.5 per cent before system prompt, history, or documents. At a hypothetical input price of USD 3 per million tokens, the surface costs USD 0.135 per request uncached; across 100,000 requests monthly that is USD 13,500 attributable to tool definitions, before any useful work. Even with caching at one tenth price, it is USD 1,350 monthly plus the context and selection costs. Audit finds 40 tools never called in 30 days of traces, averaging 380 tokens each: pruning them saves 15,200 tokens. Rewriting descriptions on the 50 most-used tools saves a further 6,000 tokens; merging eight near-duplicate pairs saves 3,500. The surface falls to about 20,300 tokens — a 55 per cent cut — freeing roughly 12 per cent of the context window. Evaluation on 300 labelled tasks shows selection accuracy unchanged or slightly improved, because merged duplicates no longer compete. That before-and-after evidence, not the token count alone, is the deliverable.

## Comparisons & trade-offs

| Lever | Token saving | Risk | Effort | Notes |
|---|---|---|---|---|
| Concise descriptions | Moderate | Losing discriminators | Low | Keep when-to-use cues |
| Parameter trimming | Moderate | Missing needed options | Low–medium | Check trace usage per parameter |
| Merging duplicates | High | Mode parameter confusion | Medium | Often improves selection too |
| Pruning unused tools | High | Rare-but-critical tool removed | Low | Use profiles for rare needs |
| Deferred loading | Highest fixed-tax cut | Extra selection step fails | Medium–high | Evaluate discovery accuracy |
| Per-task profiles | High | Wrong profile chosen | Medium | Router quality is key |

## Failure modes & traps

Cutting descriptions until tools become indistinguishable, then blaming the model for mis-selection. Pruning by usage alone and deleting the rare tool that handles a critical incident path — use profiles instead. Counting tokens with a different tokeniser or serialisation than the client actually sends. Forgetting that schema changes invalidate prompt caches, so frequent surface churn has its own cost. Adding a server for one useful tool and importing its entire surface unexamined. Evaluating cuts on token savings only, with no task-success comparison. Treating deferred loading as free: the discovery step can fail, adds latency, and needs its own evaluation. Finally, no ownership: surfaces regrow unless a budget, an audit cadence, and an owner exist.

## Interview follow-ups

**1. Your agent's context is full before the user speaks. Diagnose.** Audit tool-surface tokens per server and tool as serialised to the model; compare against usage traces; the fixed schema tax is the usual culprit when many MCP servers are connected.

**2. How do you cut 45,000 schema tokens to a 20,000 budget safely?** Prune unused tools, merge duplicates, rewrite descriptions preserving discriminators, trim parameters, defer rare groups — then prove task success and selection accuracy on a labelled set before and after.

**3. Does prompt caching make bloat irrelevant?** No: caching reduces price for a stable prefix but schemas still occupy context, affect selection, and invalidate on change. Budget tokens as well as money.

**4. When is deferred tool loading the wrong choice?** When tasks need broad tools unpredictably and discovery errors cost more than the saved tax, or when latency cannot afford the extra step; measure discovery accuracy first.

**5. How do you stop regrowth?** A named owner, a token budget checked in review when servers or tools are added, periodic usage audits, and per-task profiles instead of one maximal surface.

## Mastery check

- Audit a tool surface: tokens per tool and server, ranked against trace usage.
- Set a token budget from context, latency, and cost objectives, and justify it.
- Apply at least three cutting levers and describe the risk each introduces.
- Design the before-and-after evaluation that proves cuts did not hurt selection or task success.

## Sources

- Akhila G, LinkedIn post: https://www.linkedin.com/posts/akhila-g_agentic-ai-activity-7530453846482034688-hH7u
