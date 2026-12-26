---
title: Agent loop anatomy
group: Latest — Dec 2026 update
order: 227
---
# Agent loop anatomy

> L1. Agent runtime & harness engineering (2026)

## Definition

The agent loop is the repeating cycle at the heart of every agent system: assemble context, call the model, parse its decision (answer, tool call, or delegation), validate and execute, append the observation, and repeat until a termination condition fires. Anatomy means knowing each stage's responsibilities, failure modes and control points — because production agent quality is determined less by the model than by how the loop is engineered around it.

## Intuition

The model is an engine; the loop is the drivetrain, steering and brakes. The same engine in a well-built chassis finishes journeys; bolted to a shopping cart it crashes. Every agent bug you will debug — infinite loops, forgotten instructions, runaway cost, repeated tool calls — is a loop bug with a specific stage responsible.

## How it works / Formal theory

Canonical loop stages:

1. **Context assembly:** system prompt, task, conversation history, retrieved memory/documents, tool definitions, state summary. Decisions: what to include, order, compression/summarisation when context fills, marking untrusted content.
2. **Model call:** parameters (temperature, max tokens, reasoning effort), structured output/tool-choice constraints, streaming, timeouts, retry policy for provider errors.
3. **Decision parsing:** extract tool calls/arguments or final answer; handle malformed output with repair prompts or constrained decoding; detect refusal/clarification intents.
4. **Validation and authorisation:** schema checks, policy rules, permission checks, approval gates for consequential actions — deterministic code, never model discretion.
5. **Execution:** tool invocation with timeouts, sandboxing, idempotency keys for write operations, error capture as structured observations (not stack traces dumped raw).
6. **Observation handling:** truncate/summarise large tool outputs, redact secrets/PII, tag provenance (trusted vs untrusted), append to history/state.
7. **Termination checks:** task complete, max steps, token/cost budget, wall-clock limit, repeated-action detection, human escalation triggers.

```
state = init(task)
while not done(state) and steps < max_steps and cost < budget:
    context = assemble(state)            # compress if needed
    decision = model(context)            # answer | tool_call
    if decision is answer: return verify(decision)
    result = validate_and_execute(decision)   # may require approval
    state = update(state, decision, result)
escalate(state)  # graceful exit with summary + trace
```

State management choices matter: full history vs summarised state vs structured scratchpad; persistence across sessions; checkpointing for resume after crashes or human approval waits. Observability: trace every iteration with context size, decision, validation outcome, tool latency/cost — the loop is where debugging happens.

## Diagram

```text
  agent loop anatomy:
  [observe: context+state] --> [model: decide next action]
        ^                              |
        |                              v
  [append result to state] <-- [harness: validate, approve?,
                                 execute tool, enforce caps]
  exit: verifier says done | cap hit | human stops | error budget
```

## Worked example

Hypothetical debugging story: a research agent intermittently loops, calling the same search tool 20+ times and burning $3 per task. Traces show the loop stage at fault: observation handling truncates search results to 200 characters, cutting off the key finding, so the model reasonably searches again with slightly different queries; repeated-action detection only catches identical calls. Fixes at three stages: observation summarisation preserving findings with citations (context assembly), a progress tracker in state listing questions answered vs open (state management), and a soft budget warning injected at 70% of step limit telling the model to synthesise now (termination design). Loop rate falls from 18% to 2% of tasks, median cost from $0.84 to $0.31, answer quality unchanged. The model never changed — the loop did.

Loop variants deserve explicit comparison in design reviews. A reactive loop decides step by step and adapts well but can wander; a plan-first loop commits to steps upfront, enabling human plan review and parallel execution, but replanning logic is needed when reality diverges. Reflection loops add a critic pass after each action or at completion, trading cost for error detection. Sub-agent delegation turns one loop into a tree, gaining parallelism and context isolation while multiplying coordination and failure modes. The right choice depends on task length, verifiability and cost of error, and mature harnesses mix them: deterministic nodes for known steps, reactive loops for exploration, reflection before irreversible actions. Naming the variant and justifying it signals deliberate design rather than framework default.

## Comparisons & trade-offs

| Loop design | Strength | Weakness |
|---|---|---|
| Free-form ReAct loop | Flexible, handles novelty | Hard to bound; loops, drift |
| Plan-then-execute | Predictable, reviewable plan | Brittle when plan is wrong |
| Deterministic workflow + LLM nodes | Control, auditability | Less adaptive |
| Multi-agent loop (supervisor/workers) | Specialisation, parallelism | Coordination cost, failure modes multiply |
| Single-call with tools pre-fetched | Fast, cheap, predictable | No adaptive information gathering |

## Failure modes & traps

- **No termination discipline:** missing step/cost/time budgets; loops burn money silently.
- **Context rot:** history grows with stale, contradictory or truncated observations; model loses the thread. Compress and curate state.
- **Raw error dumping:** stack traces and huge tool outputs flood context; return structured, summarised observations.
- **Validation skipped for speed:** tool arguments executed as proposed; injection becomes action.
- **Non-idempotent writes retried:** duplicate emails/payments after timeouts; use idempotency keys.
- **No tracing:** failures undebuggable; every iteration must be replayable from logs.

## Interview follow-ups

1. **Walk me through an agent loop.** Context assembly, model call, parse, validate/authorise, execute, observation handling, termination — with control points at each stage.
2. **How do you prevent infinite loops?** Step/cost/time budgets, repeated-action and no-progress detection, soft warnings, graceful escalation.
3. **How do you manage context over long tasks?** Summarisation, structured state/scratchpad, observation truncation with finding preservation, memory retrieval.
4. **Where does safety live in the loop?** Validation/authorisation stage in deterministic code, approval gates, sandboxing, provenance tagging of observations.
5. **How do you debug a misbehaving agent?** Per-iteration traces: context, decision, validation, tool result, cost; identify the stage at fault before touching prompts.

## Cheat sheet

- Loop stages: assemble → call → parse → validate → execute → observe → terminate-check.
- Budgets on steps, tokens/cost and time; graceful escalation on exhaustion.
- Curate state; summarise observations; tag untrusted content.
- Idempotency for writes; structured errors, not raw dumps.
- Trace every iteration — loop bugs are the common case.
