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

## Deep dive — derivations, edge cases and decision rules

A span tree encodes causality through parent pointers, and its cost and usefulness both follow from tree shape. If an agent performs $d$ sequential steps and each step fans out to $b$ parallel tool or subagent spans, total spans grow as roughly $d(b+1)$ for flat fan-out but multiplicatively when subagents themselves fan out, approaching $(b^{d+1}-1)/(b-1)$ in a full tree. Storage cost is spans multiplied by average attribute bytes, yet debugging value is not linear in span count: the critical path, the longest chain of dependent spans determining wall-clock latency, usually matters more than total work. Self-time for a span is its duration minus the union of child intervals, which distinguishes a slow model call from a parent merely waiting on children. Overlapping siblings must be unioned rather than summed, otherwise parallel tool calls double-count and self-time can go negative. Trace completeness also has a sampling dimension: head sampling that keeps one percent of traces uniformly will keep roughly one percent of rare failure modes, which may be zero examples in a week.

$$T_{\text{self}}=T_{\text{span}}-\left|\bigcup_i T_{\text{child},i}\right|,\qquad N_{\text{spans}}\approx\frac{b^{d+1}-1}{b-1}$$

Take a second hypothetical, distinct from the fabricated-statistic report: a procurement agent runs 18 steps, each spawning three supplier-lookup tools in parallel, for about 72 spans per trace and 2.1 million traces monthly. At an average 1.8 kilobytes of attributes per span, raw span payload approaches 273 gigabytes monthly before indexing, yet the critical path shows one supplier API dominating latency while the other two finish early. Sensitivity analysis on attribute size is decisive: attaching full tool responses averaging 12 kilobytes to every span multiplies storage nearly sevenfold, while storing response references plus a 300-character summary preserves debuggability at a fraction of the cost. Sampling sensitivity matters too. Keeping all error traces plus two percent of successes retains every failure example while cutting volume by roughly ninety percent when errors are rare, but it biases latency percentiles unless sampling weights travel with the data.

Edge cases arise when context propagation breaks across queues, retries create sibling spans that look like independent decisions, or a subagent runs in another process and its spans arrive after the root closes. Clock skew between services can make children appear to start before parents. Extremely deep recursion produces trees that renderers truncate exactly where the failure lives. Orphan spans from crashed processes are evidence, not noise, and discarding them hides the crash boundary.

Decision rules can be mechanical. If self-time exceeds fifty percent of root duration for a model span, then optimise that call before parallelising tools. If span count per trace grows more than twenty percent week over week without a feature launch, then suspect retry loops or fan-out bugs. If attribute payload per span exceeds a budgeted ceiling such as four kilobytes, then move content to referenced storage. If error traces are sampled below one hundred percent, then justify why rare failures can be discarded. If orphan spans exceed one percent of volume, then fix context propagation before trusting tree-based diagnosis.

Trace design should plan for the questions asked during incidents, not only for completeness. Root spans need outcome, user-visible error class and total cost so traces can be filtered before opening trees. Span events mark retries, guardrail interventions and human approvals inside long spans where separate child spans would fragment the story. Links connect traces that are causally related but not parent-child, such as a background job spawned by a request or an evaluation run scoring a production trace. Retention tiers can keep full trees briefly and sampled or error trees longer, provided the sampling policy is documented where analysts will see it before drawing conclusions about frequency.

### Sources

- [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [OpenInference](https://github.com/Arize-ai/openinference)

## Cheat sheet

- One trace per run; spans for agent/model/tool/retrieval/subagent; parent IDs encode causality.
- Attributes: tokens (incl. cache/reasoning), timing, status, versions, errors.
- Content capture opt-in, redacted, sampled; failures retained longer.
- Trace = debugging unit, eval input, cost ledger, incident record.
- Propagate context across async/subagent boundaries or the tree breaks.

## Primary sources & fact-check

- [OpenTelemetry semantic conventions (GenAI conventions now live in their own repository; pin the version you emit)](https://opentelemetry.io/docs/specs/semconv/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
