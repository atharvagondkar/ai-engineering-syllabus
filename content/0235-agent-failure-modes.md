---
title: Agent failure modes
group: Latest — Dec 2026 update
order: 235
---
# Agent failure modes

> L1. Agent runtime & harness engineering (2026)

## Definition

Agent failure modes are the characteristic ways autonomous LLM systems go wrong over multi-step tasks: looping without progress, misusing tools, compounding small errors into confident wrong outcomes, declaring success without evidence (false green), and runaway cost. They differ from single-call failures (a hallucinated fact) because the loop amplifies them: each step's output becomes the next step's input, so errors are not just made, they are built upon.

## Intuition

A chatbot that errs gives you one wrong paragraph. An agent that errs at step 3 spends steps 4–20 diligently executing a plan based on that error, spending money and possibly changing real systems, then reports success. Reliability engineering for agents is therefore about detection and containment inside the loop — progress checks, budgets, verification gates — rather than hoping the model gets smarter. Assume every step can fail; design so failures are caught early, cheaply, and reversibly.

## How it works / Formal theory

Compounding arithmetic drives everything. With per-step success p and n steps, end-to-end success ≈ p^n absent recovery: p = 0.95, n = 20 → 36%. Recovery mechanisms (verify, retry, re-plan) convert step failures into extra steps instead of task failure, at cost. The taxonomy to instrument:

```
looping:        same action/state repeats; detect via state-hash cycles
tool misuse:    wrong tool, wrong args, ignored error returns
compounding:    early wrong assumption never re-checked
false green:    success claimed without verification evidence
runaway cost:   steps/tokens/spend exceed budget; no hard stop
goal drift:     optimising a proxy (tests pass) over intent (feature works)
context rot:    early constraints forgotten as transcript grows
```

Stop conditions are a designed set, not a single max-steps: step cap, token/cost cap, wall-clock cap, no-progress detection (identical tool call + identical result k times), success verification by an independent check, and escalation triggers (irreversible action, repeated tool errors, low confidence). Budgets should be enforced by the harness in code — a prompt saying "be economical" does not stop a loop at 3 a.m.

Detection needs telemetry per step: tool name, arguments hash, result status, tokens, cost, latency. With that, loop detection is a string comparison, cost runaway is a sum, and post-mortems are possible. Without per-step traces, agent failures are anecdotes.

## Diagram

```text
  agent failure modes map:
  planning: loops, premature done, goal drift
  tools: wrong tool/args, error misread, duplicate side effects
  context: overflow, stale memory, injected instructions
  system: cost runaway, timeout, partial completion left dangling
  each needs a named detector + recovery, not a better prompt alone
```

## Worked example

Hypothetical: a data-cleaning agent tasked with deduplicating 10,000 customer records. Failure cascade: it misreads a column (step 2), merges records on email alone ignoring account type (steps 3–9), hits an API error it interprets as success (step 10), and reports "10,000 records cleaned, 1,240 duplicates merged". False green plus compounding plus tool-error misreading. Redesigned harness: dry-run mode first producing a merge plan; deterministic validator checks plan invariants (no merge across account types, merged count within expected 3–8% band — 12.4% triggers review); merges execute in batches of 100 with checkpoint and undo log; final verification recounts records and samples 50 merges for a judge/human check. The same model now fails safely: the validator rejects the plan, the agent revises its matching rule, and no irreversible merge happens on a bad assumption.

## Comparisons & trade-offs

| Failure mode | Detection signal | Containment | Cost of defence |
|---|---|---|---|
| Looping | Repeated state/action hash | No-progress stop, re-plan prompt | Low |
| Tool misuse | Schema errors, error returns ignored | Validation, error-aware retries | Low–medium |
| Compounding errors | Checkpoint invariants violated | Dry-run plans, validators | Medium |
| False green | No verification artefact | Independent success check | Medium |
| Runaway cost | Spend/step counters | Hard harness budgets | Low |
| Goal drift | Proxy metric ↑, outcome flat | Outcome evals, human sampling | Medium–high |
| Context rot | Constraint violations late in run | Compaction, pinned instructions | Medium |
| Injection-driven action | Action outside task scope | Policy authorisation layer | Medium |

## Failure modes & traps

- Raising max-steps to "let it finish" — converts a contained failure into an expensive one. Fix the cause; keep caps tight.
- Retrying identical failing tool calls: same arguments, same error, five times. Require argument changes or escalate after two identical failures.
- Trusting the agent's self-report as the success metric in evals. Measure the world state (file exists, tests pass, record count correct), not the transcript's confidence.
- Error messages the model cannot act on ("Error 500") with no retry guidance. Tool errors should say what failed and what to try differently.
- No undo path for irreversible actions taken mid-run. Batch, checkpoint, and keep inverse operations where the domain allows.
- Debugging by re-running and hoping: nondeterminism means the bug vanishes. Replay from recorded traces with stubbed tools.

## Interview follow-ups

**Q1. Why do agents fail more than chatbots on the same model?** Compounding: p^n over steps, errors feeding forward as premises, plus side effects that make failures consequential rather than textual.

**Q2. What stop conditions do you implement?** Step, cost, and time caps in harness code; no-progress detection via repeated state hashes; independent success verification; escalation on irreversible actions and repeated tool errors.

**Q3. How do you catch false green?** Require evidence artefacts — test output, query results, file hashes — checked by code or a separate verifier, and reconcile counts against independent sources.

**Q4. Agent loops on a failing tool call. Fix?** Detect identical call+error repetition, return richer error guidance, cap retries per tool, then force re-plan or escalate with the trace attached.

**Q5. How do you prioritise which failure mode to fix first?** Instrument traces, cluster failures by mode, multiply frequency by cost/harm, fix the biggest cluster, re-measure. Error analysis beats intuition here.

## Cheat sheet

- p^n compounding: 0.95^20 ≈ 36% without recovery. Verify and retry inside the loop.
- Stops: steps, cost, time, no-progress, verified success, escalation — enforced in code.
- Success = world state checked independently, never the agent's claim.
- Dry-run plans + invariant validators before irreversible batches; keep undo logs.
- Per-step traces (tool, args hash, status, cost) make failures debuggable.
