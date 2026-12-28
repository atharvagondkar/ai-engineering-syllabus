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

## Deep dive — derivations, edge cases and decision rules

Failure analysis becomes quantitative once recovery is priced. Let a run contain $n$ consequential steps, each failing with probability $f$, and let a detector catch a fraction $d$ of failures before they propagate. The probability of at least one undetected consequential failure is approximately

$$P_{\text{escape}} = 1 - (1 - f(1-d))^n$$

assuming independence, which is optimistic when a single wrong assumption corrupts many steps. Two levers follow. Reducing $f$ through better tools and context helps linearly inside the exponent, while raising $d$ through validators, dry runs and independent checks attacks the residual that actually harms users. Teams often invert this priority, polishing generation while leaving detection to the agent's own summary. Self-report is the weakest detector available because the same misconception that caused the error usually certifies the result.

Taxonomy determines which detector to build. Looping needs state-hash cycle detection. Tool misuse needs schema validation and error-aware retry rules. Compounding needs invariant checkpoints that re-derive expectations from source data. False green needs world-state verification independent of transcript claims. Runaway cost needs hard budgets enforced by the harness, not requested in a prompt. Goal drift needs outcome sampling against the original intent, since proxy metrics can improve while usefulness decays. Context rot needs pinned constraints and compaction that preserves decisions, not just recent tokens.

Suppose a hypothetical migration agent performs 40 consequential record transformations, each with a 2.5% failure probability, and existing checks catch 55% of failures. Undetected-failure probability per step is $0.025 \times 0.45 = 0.01125$, so $P_{\text{escape}} = 1 - 0.98875^{40} \approx 36.4\%$ per run. Sensitivity check: halving step failures to 1.25% through better tooling reduces escape risk to about 20.2%. Raising detection from 55% to 85% at the original failure rate reduces it to roughly 14.0%, because the residual per step falls to 0.375%. Combining both gives about 7.3%. Detection investment dominates in this regime, and batching with undo logs further converts escapes from catastrophes into recoverable incidents.

Correlated failures break the tidy formula in instructive ways. A misread column header poisons every downstream merge, so steps are not independent trials. A flaky dependency makes retries amplify load. An evaluator sharing the generator's assumptions approves systematic errors. Silent truncation drops the one record that would falsify a conclusion. Human reviewers, presented with confident summaries and time pressure, become part of the failure chain rather than a safeguard. Incident review should therefore record not only what failed, but which detector was expected to catch it and why that detector was blind.

Encode containment rules before the next incident. If an action is irreversible, then require a dry-run plan, invariant validation and an undo or compensation path, or else human approval. If the same tool fails twice with identical arguments, then forbid a third identical attempt and force replanning or escalation. If claimed completion lacks a verification artefact, such as test output, record counts or a fetched receipt, then treat the run as incomplete. If spend reaches 70% of budget with under half the sub-goals verified, then stop exploring and synthesise partial results with gaps stated. If sampled human review finds outcome quality diverging from proxy metrics by more than ten points, then freeze optimisation against the proxy until the metric is repaired.

### Sources
- Shinn et al., Reflexion: Language Agents with Verbal Reinforcement Learning: https://arxiv.org/abs/2303.11366
- OWASP, Top 10 for Large Language Model Applications: https://owasp.org/www-project-top-10-for-large-language-model-applications/

## Cheat sheet

- p^n compounding: 0.95^20 ≈ 36% without recovery. Verify and retry inside the loop.
- Stops: steps, cost, time, no-progress, verified success, escalation — enforced in code.
- Success = world state checked independently, never the agent's claim.
- Dry-run plans + invariant validators before irreversible batches; keep undo logs.
- Per-step traces (tool, args hash, status, cost) make failures debuggable.
