---
title: Trajectory logging and evaluation
group: TRACK C — AI Engineering (builder track)
order: 157
---
# Trajectory logging and evaluation

## Definition
Trajectory logging records the full sequence of an agent run — each model call, tool invocation, observation, decision, and cost — as structured, queryable events. Trajectory evaluation judges that sequence, not just the final answer: did it choose sensible tools, avoid redundant calls, recover from errors, respect budgets, and reach the goal by an acceptable path? Two runs can produce identical final answers where one is efficient and safe and the other nearly caused an incident; outcome-only scoring cannot tell them apart.

## Intuition
Grading only the final answer is like grading a pilot only on whether the plane landed. You also want to know if they ignored warnings, burned excess fuel, or got lucky. Trajectories are the flight recorder: they make failures debuggable, regressions visible, and "the agent works" a claim with evidence rather than vibes from a demo.

## How it works / Formal theory
Emit one event per step with a fixed schema: run id, step index, timestamp, event type (model_call, tool_call, tool_result, approval, error), tool name, argument hash, token counts, latency, cost, and outcome status. Store full payloads in object storage with references from the event stream; keep the stream itself lean for querying. Evaluation layers stack:

```text
Deterministic checks: step count, repeated calls, budget breaches,
                      forbidden tools, schema-invalid arguments
Reference comparison: tool-set precision/recall vs a gold trajectory
                      (order-insensitive where order does not matter)
Model-graded rubric:  goal progress per step, error recovery quality,
                      unnecessary actions (sampled, calibrated)
Outcome:              task success verified against ground truth state
```

Aggregate metrics that matter: success rate, mean steps to success, cost per successful task, loop rate, tool error rate by tool, and recovery rate after first error. Slice by task type and model/prompt version so regressions localise.

## Diagram

```text
  agent run
    step1 model call --+   step2 tool call --+   step3 model call
                       v                      v
              +--------------------------------------------------+
              | trajectory log: inputs, tool args/results,       |
              | tokens, latency, cost, guardrail decisions       |
              +-----------------------+--------------------------+
                                      v
              graders: outcome | step validity | policy | efficiency
                                      v
              failure clusters --> fix harness/prompt --> re-eval
```

## Worked example
Hypothetical: a research agent evaluated on 200 tasks. Outcome success was 78%. Trajectory analysis showed successful runs averaged 9 steps, but 15% of all runs contained a repeated identical search call, and runs with a tool error succeeded only 41% of the time versus 86% without — the agent rarely recovered. Fixing error messages to include corrective hints raised post-error recovery to 63% and overall success to 84%, a gain invisible if you only tracked the headline number without the path data.

## Comparisons & trade-offs
| Evaluation style | Sees | Misses | Cost |
|---|---|---|---|
| Final-answer only | Outcome quality | Dangerous or wasteful paths | Low |
| Deterministic trajectory checks | Loops, budgets, forbidden actions | Semantic quality of choices | Low, runs on every run |
| Gold-trajectory comparison | Deviation from known-good path | Valid alternative paths | Needs curated references |
| Model-graded trajectory rubric | Reasoning quality, recovery | Judge bias, inconsistency | Per-run judging cost |

## Failure modes & traps
Logging prompts and tool outputs verbatim into analytics stores, leaking PII and secrets — redact and hash. Sampling only failures, which destroys base rates. Gold trajectories treated as the only correct path, penalising valid creativity; compare tool sets and constraints, not exact sequences. Judge models grading trajectories from their own family leniently. Metric gaming: optimising step count until the agent skips verification steps. And schema churn: if event fields change every sprint, longitudinal comparison dies; version the schema.

## Interview follow-ups
**Q: Why not just evaluate final answers?** A: Path determines cost, safety, and luck. Trajectory data localises failures to a step and a cause; outcomes only say pass/fail.
**Q: Which trajectory metrics do you dashboard?** A: Success rate, steps and cost per success, loop rate, tool error and recovery rates, budget breaches — sliced by version and task type.
**Q: How do you use gold trajectories without over-constraining?** A: Compare required tool sets and forbidden actions, allow order flexibility, and treat deviations as review candidates, not automatic failures.
**Q: How much do you log in production?** A: Structured events for 100% of runs, full payloads sampled or retained short-term with redaction, longer for failures and audited actions.
**Q: A regression appears. How do trajectories help?** A: Diff step distributions between versions: which tool, which step, which error class changed — then replay stored inputs against the new version.

## Implementation notes
Adopt an existing tracing convention such as OpenTelemetry spans with agent-specific attributes rather than inventing a bespoke format; you inherit tooling for storage, querying, and visualisation. Propagate a single trace id across model calls, tool calls, and downstream services so one run can be followed end to end. Build a replay capability: given a stored trajectory, re-run the same inputs against a new prompt or model version and diff the paths — this turns anecdotal regressions into controlled experiments. For human review, present trajectories as a readable timeline with expandable payloads, and let reviewers label the first bad step; first-bad-step labels are far more actionable than a thumbs-down on the whole run, and they accumulate into a dataset for targeted fixes. Watch for distribution shift in task mix before concluding quality changed: if harder tasks grew as a share of traffic, success rate falls without any regression. Segment every metric by task type, user cohort, and version, and keep a fixed benchmark set of trajectories re-scored on every release.

## Cheat sheet
- Log events, not blobs: run id, step, type, tool, hashes, tokens, latency, cost, status.
- Evaluate outcome + path: success, steps/cost per success, loops, recovery rate.
- Deterministic checks on every run; model-graded rubrics on samples.
- Redact payloads; version the event schema.
- Slice by prompt/model version or regressions stay invisible.
