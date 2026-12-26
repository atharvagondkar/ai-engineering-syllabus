---
title: "Agent trace span trees: the debugging unit"
group: Latest — Dec 2026 update
order: 371
---
# Agent trace span trees: the debugging unit

## Definition

An agent trace is the structured record of one agent run as a tree of spans: a root span for the task, child spans for each agent step, model call, tool execution, retrieval operation and subagent invocation, each with start/end times, status, and attributes (model, token counts, tool name, arguments/results references, errors). Parent–child structure mirrors the control flow — a subagent's spans nest under the step that spawned it; parallel tool calls appear as siblings. The trace is the debugging unit because agent failures are sequential and contextual: understanding them requires reconstructing what the agent saw, decided and did, in order, not just reading its final output.

## Intuition

Debugging an agent from its final answer is like debugging a program from its exit code. The answer is wrong — was retrieval empty, did the model misread good evidence, did a tool return an error that was ignored, did a subagent hallucinate a fact the parent trusted? Each cause has a different fix and owner. A span tree turns the run into an inspectable artefact: walk the tree, find the first span where reality diverged from expectation, and you have localised the bug. Teams that instrument traces early debug in minutes; teams that rely on print statements and reproduction debug in days, when they can reproduce at all.

## How it works / Formal theory

Span design for agents (aligned with OpenTelemetry GenAI conventions): operation types such as invoke_agent, chat (model call), execute_tool, retrieval; attributes for provider/model, input/output token counts (including cache and reasoning splits), finish reasons, tool name, error type; events for notable moments (guardrail hit, approval requested, retry). Content capture (prompts, tool arguments/results) is opt-in and redacted, stored by reference where large. Essential properties:

```
Trace ID:    one per run, propagated to subagents and tool calls;
             user feedback and eval verdicts attach to it
Causality:   parent span IDs encode spawn/call relationships, incl. async
Timing:      start/end per span -> latency breakdown (model vs tool vs queue)
Attribution: prompt template version, model snapshot, harness/config version
             on relevant spans for regression bisection
Status:      ok / error with error type; retries as linked spans or events
```

Sampling and retention: capture all traces' structure/metrics, sample content-heavy payloads, retain failures longer than successes. Trace data feeds trajectory evals, cost attribution, drift monitoring and incident review — one instrumentation investment, many consumers.

## Diagram

```text
+--------------------------------------------------------------------+
| Agent trace span trees: the debugging unit                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. One trace per run; spans for                                    |
| agent/model/tool/retrieval/subagent                                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Attributes: tokens (incl; cache/reasoning), timing, status,     |
| versions, errors                                                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Content capture opt-in, redacted, sampled                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Trace = debugging unit, eval input, cost ledger, incident       |
| record                                                             |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: research agent returns a confident report with a fabricated statistic. Trace walk: root span 42s, 11 steps. Retrieval spans at steps 2–4 return relevant documents with scores; model span at step 5 synthesises; tool span at step 7 (calculator) shows an error — division by zero — followed by model span at step 8 producing the statistic anyway, uncited. Root cause localised: error-recovery behaviour, not retrieval. Fix: harness policy that tool errors must be surfaced in the next model input with explicit handling instruction, plus a verification step for numeric claims. The failing trace becomes a trajectory-eval case. Without the tree, the team would likely have tuned retrieval prompts for a week.

Trace data also becomes a product analytics asset beyond debugging. Aggregated span trees reveal which tools agents actually use versus those built, where step budgets are consumed, which subagent patterns correlate with success, and how behaviour differs across task types and user cohorts. These aggregates guide roadmap decisions: deprecating unused tools, investing in the retrieval source that carries successful runs, redesigning the step where failures cluster. Retention design should anticipate these uses: structured span attributes kept long-term in a warehouse, payloads short-term under stricter control. Privacy review belongs at instrumentation design time, not after a warehouse full of prompts exists; deciding which attributes are safe to aggregate, which need hashing, and which must never be stored is far cheaper before collection begins. Done well, the trace store is simultaneously the debugger, the eval corpus, the cost ledger and the behaviour analytics platform.

## Comparisons & trade-offs

| Observability approach | Reconstruction power | Cost | Blind spot |
|---|---|---|---|
| Final output + logs | Low | Low | Causality, intermediate state |
| Flat event log | Moderate | Low | Nesting/parallelism unclear |
| Span tree (OTel-style) | High | Instrumentation effort | Content redaction trade-offs |
| Full session replay | Highest | Storage, privacy risk | Scale, sensitive data |

## Failure modes & traps

- **Orphaned subagent spans:** missing context propagation breaks the tree exactly where complexity lives. Propagate trace context through every spawn, queue and tool boundary; test it.
- **Content over-capture:** storing raw prompts/tool payloads with personal data creates a breach target. Redact, reference, sample, and set retention by sensitivity.
- **Missing version attribution:** traces without prompt/model/config versions cannot bisect regressions. Stamp versions at span creation.
- **Clock and ordering confusion:** async spans need monotonic timing and explicit links; wall-clock alone misorders parallel work.
- **Trace volume cost:** verbose spans on every run price out retention. Structure always, payloads sampled, failures kept.

## Interview follow-ups

**Q: What spans do you emit for a minimal agent?** A: Root invoke_agent, chat per model call, execute_tool per tool call, retrieval per search, child invoke_agent per subagent — with tokens, timing, status and version attributes.

**Q: How do traces support evals?** A: Trajectory judges score span trees; deterministic checks scan for loops, permission violations and error-ignoring; failing production traces become eval cases with full context.

**Q: Privacy approach for trace content?** A: Opt-in content capture, redaction processors, access control, short retention for payloads, longer for aggregated metrics. Structure and metrics rarely need raw content.

**Q: First debugging step with a bad answer?** A: Open the trace, find the first span diverging from expectation — retrieval, tool result, model decision — and fix at that layer instead of prompt-tweaking blindly.

## Cheat sheet

- One trace per run; spans for agent/model/tool/retrieval/subagent; parent IDs encode causality.
- Attributes: tokens (incl. cache/reasoning), timing, status, versions, errors.
- Content capture opt-in, redacted, sampled; failures retained longer.
- Trace = debugging unit, eval input, cost ledger, incident record.
- Propagate context across async/subagent boundaries or the tree breaks.

## Primary sources & fact-check

- [OpenTelemetry semantic conventions (GenAI conventions now live in their own repository; pin the version you emit)](https://opentelemetry.io/docs/specs/semconv/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
