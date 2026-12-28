---
title: MCP evaluation
group: Latest — Dec 2026 update
order: 240
---
# MCP evaluation

> L2. Protocols: MCP, A2A, AG-UI (2026)

## Definition

MCP evaluation measures whether a server actually works when driven by real models in real hosts: tool selection accuracy (right tool chosen), argument correctness (right values, valid schema), task completion over multi-call sequences, protocol conformance, and regression stability across server, model, and host updates. It sits at the intersection of API testing and LLM evals — deterministic contract tests plus probabilistic behaviour tests.

## Intuition

A server can pass every unit test and still fail in production because models pick the wrong tool from a list of twelve, pass dates in the wrong format, or loop calling search with slightly different queries. Those failures live in the interaction between your descriptions/schemas and model behaviour, so they only appear when you eval with models in the loop. Conversely, a model upgrade can break a previously fine server — descriptions that one model interpreted crisply, another reads loosely. Evaluation is how you notice before users do.

## How it works / Formal theory

Four layers. (1) Conformance: official protocol test suites — handshake, list/call round-trips, error shapes, transport behaviour, capability negotiation. Deterministic, runs in CI. (2) Contract/unit: each tool against mocked downstreams — schema validation, pagination, idempotency, auth scoping, timeout behaviour. (3) Model-in-loop evals: golden prompts with expected tool + argument assertions, run across the models/hosts you support. Metrics:

```
selection_accuracy = prompts where chosen tool == expected / total
argument_accuracy  = calls with all required args correct / total calls
task_success       = scenarios completed end-to-end / total scenarios
recovery_rate      = induced tool errors followed by correct retry / induced errors
```

(4) Adversarial/robustness: poisoned tool results, huge payloads, slow downstreams, ambiguous prompts that should trigger elicitation or clarification rather than a guessed destructive call. Report per-tool confusion: which tool pairs get mixed up tells you which descriptions to rewrite. Because model behaviour is stochastic, run each golden prompt multiple times (e.g. 3–5) and report pass rates with counts, not single-run verdicts; a tool at 3/5 is a different problem from 0/5.

Cost and latency belong in the eval: tokens consumed by tool descriptions in context (12 tools × 150 tokens = 1,800 tokens before the user speaks), average result size, calls per task. A server that doubles task success but triples context cost may still lose.

## Diagram

```text
  evaluating MCP servers/clients:
  conformance: protocol revision, transports, error shapes
  tool quality: schema clarity, description accuracy, error hints
  behaviour: model task success with/without server, token overhead
  security: injection via tool results, permission scope, updates
  score per revision claimed; SDK version pinned in the report
```

> Primary source: Model Context Protocol specification, revision 2026-07-28 (current as of Dec 2026) — https://modelcontextprotocol.io/specification/2026-07-28/changelog — verify current docs before building.

## Worked example

Hypothetical: a CRM MCP server with 9 tools. Golden set: 120 prompts across selection, arguments, multi-step tasks, and 15 adversarial cases (ambiguous customer names, requests outside scope). Baseline with the production model: selection 86%, argument accuracy 81%, task success 74%. Confusion analysis shows `search_customers` vs `get_customer` mixed up in 11 cases — descriptions rewritten to state the id-known vs id-unknown rule, plus an example in each. Argument failures cluster on date ranges (model passes "last month" literally); schema gains explicit `start_date`/`end_date` ISO fields with format constraints and the description gains a worked example. Re-run: selection 94%, arguments 92%, task success 85%. Adversarial: ambiguous-name prompts now trigger a clarifying question in 13/15 instead of guessing. The eval set becomes a CI gate: server changes must not drop selection below 92% on the pinned model, and a weekly run against the newest model catches drift early.

## Comparisons & trade-offs

| Eval layer | Catches | Deterministic? | Run when |
|---|---|---|---|
| Protocol conformance | Handshake, framing, error shapes | Yes | Every commit |
| Tool contract/unit | Schema, pagination, idempotency, auth | Yes | Every commit |
| Golden-prompt model-in-loop | Selection, arguments, task success | No — repeat runs | Every server/prompt change |
| Multi-host matrix | Host-specific rendering/approval quirks | Partly | Before release |
| Adversarial set | Injection handling, ambiguity, oversize results | Partly | Before release, monthly |
| Production telemetry | Real failure distribution | Observational | Continuously, feeds golden set |

## Failure modes & traps

- Evaling with one model and shipping to hosts running others; selection behaviour varies by model and by how the host presents tools.
- Golden prompts written by the server author in the server's own vocabulary — unrealistically easy. Source phrasings from real user requests and support tickets.
- Single-run pass/fail on stochastic behaviour; noise masquerades as regression or improvement. Repeat and report rates.
- Testing tools in isolation only: multi-call tasks fail at sequencing and result interpretation, which single-call evals never see.
- No negative cases: prompts where no tool should be called, or clarification is correct. Servers that always act look good on naive evals and dangerous in production.
- Ignoring context cost: descriptions and results bloating every request. Track tokens per task alongside accuracy.

## Interview follow-ups

**Q1. How do you eval an MCP server beyond unit tests?** Golden prompts with expected tool/argument assertions across supported models and hosts, multi-step task scenarios, adversarial cases, and conformance suites — with repeated runs for stochastic stability.

**Q2. Selection accuracy dropped after adding three tools. Why and fix?** More tools tax discrimination, especially overlapping ones. Check the confusion matrix, sharpen descriptions with when-to-use rules and examples, consider merging or removing tools.

**Q3. How do you handle eval flakiness?** Run each case k times, gate on pass-rate thresholds with enough cases to matter, pin model versions for CI, and track trends rather than single deltas.

**Q4. What belongs in the adversarial set?** Ambiguous entities, out-of-scope requests, injection payloads in tool results, oversized/slow downstream responses, and destructive requests that must be refused or approval-gated.

**Q5. How do production failures feed evals?** Log tool calls and outcomes, cluster failures, promote representative cases into the golden set with expected behaviour, and verify fixes against the whole set — the flywheel that keeps evals honest.

## Deep dive — derivations, edge cases and decision rules

Evaluating an MCP server means estimating rates under stochastic callers, so sample size discipline comes first. For an observed success proportion $\hat{p}$ over $n$ independent prompts, the standard error is approximately

$$\text{SE} \approx \sqrt{\frac{\hat{p}(1-\hat{p})}{n}}$$

which implies that small golden sets cannot certify small improvements. A jump from 88% to 92% on 100 prompts sits within noise, while the same jump on 800 prompts begins to mean something. Repeated runs per prompt add another variance component, because the same prompt may succeed or fail across samples; reporting only one run conflates prompt difficulty with sampling luck. Sound evaluation therefore separates deterministic layers, such as protocol conformance and schema validation, from model-in-loop layers where rates, intervals and repeat counts belong in every claim.

Coverage design matters as much as statistics. Selection, argument accuracy, multi-step sequencing, recovery from induced errors, refusal or clarification on ambiguous requests, and behaviour under oversized results each fail differently and need dedicated strata. Prompts written in the server's own vocabulary flatter selection scores; phrasings harvested from support tickets, logs and adversarial review expose the boundaries users actually hit. Host variation belongs in the matrix too, because truncation, approval rendering and tool presentation differ across clients and can change model behaviour without any server change.

Take a hypothetical shipping server evaluated on 240 golden prompts, scoring 91% task success. The standard error is $\sqrt{0.91 \times 0.09 / 240} \approx 1.85\%$, so a 95% interval spans roughly $\pm 3.6$ points. Sensitivity check: quadrupling the set to 960 prompts halves the interval to about $\pm 1.8$ points, making a three-point regression detectable. If instead the team keeps 240 prompts but runs each five times, prompt-level uncertainty remains while sampling noise shrinks, which helps compare server versions on identical prompts yet says less about unseen phrasings. Choosing between more prompts and more repeats depends on whether the risk is coverage or stochasticity, and mature suites budget for both.

Failure modes in evaluation itself are common. Golden answers encode one valid tool path and penalise equivalent alternatives. Judges reward fluent summaries over correct side effects. Adversarial cases are added once and never refreshed as attacks evolve. Production telemetry is ignored, so the suite drifts away from real failure distribution. Gates set at a single aggregate threshold let selection improve while destructive-tool safety regresses unnoticed. Each trap produces confident numbers attached to the wrong question.

Set gates per layer and per risk class. If a change claims under a three-point improvement, then require enough prompts or repeats for the interval to exclude noise before calling it progress. If destructive or externally visible tools lack dedicated adversarial cases, then block release regardless of aggregate score. If a new host or model will serve users, then rerun the model-in-loop suite on that combination before rollout. If production failures reveal a class absent from the golden set, then add representative cases within one release cycle and track the class separately. If evaluation cost tempts the team toward single runs, then shrink scope to high-risk strata rather than pretending one sample per prompt measures reliability.

Telemetry closes the loop between suite and reality. Log tool chosen, argument validity, result size, latency, approval outcome and eventual task completion, then sample production traces weekly for new phrasings and failure classes. A server whose golden score climbs while production clarification requests also climb is being tuned to the test, and that divergence itself should trigger investigation before the next release.

### Sources
- Model Context Protocol Inspector: https://github.com/modelcontextprotocol/inspector
- Liang et al., Holistic Evaluation of Language Models: https://arxiv.org/abs/2211.09110

## Cheat sheet

- Layers: conformance → contract → model-in-loop golden prompts → adversarial → telemetry.
- Metrics: selection accuracy, argument accuracy, task success, recovery rate, tokens/task.
- Confusion pairs tell you which descriptions to rewrite; date/format errors tell you to tighten schemas.
- Repeat stochastic evals; gate on rates, pin models in CI, test across hosts.
- Include negative cases: no-call and clarify-first are correct behaviours.
