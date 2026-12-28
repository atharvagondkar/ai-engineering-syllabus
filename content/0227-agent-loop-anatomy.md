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

## Deep dive — derivations, edge cases and decision rules

An agent loop is best modelled as a noisy state machine whose context is rewritten at every turn. Write the state after step $t$ as $s_t$, the observation returned by a tool as $o_t$, and the harness transformation that compresses, truncates or annotates that observation as $f(o_t)$. Then $s_{t+1}=g(s_t, f(o_t))$, and the next action is sampled from a policy conditioned on $s_{t+1}$. This decomposition separates three faults that are often conflated. A bad action may reflect a weak policy, a lossy $f$ that deleted the decisive evidence, or a state representation $g$ that buried a constraint under thousands of irrelevant tokens. Debugging therefore starts by replaying one trace and asking, at the first wrong step, whether the needed fact was present, salient and still believed. If it was absent, fix retrieval or observation handling; if present but ignored, fix ordering, summarisation or instruction hierarchy; only then consider changing models.

Cost growth supplies a second derivation. Suppose each iteration appends an average of $a$ tokens and the whole history is resent, with input price $p$ per token. Cumulative input tokens over $n$ steps grow approximately as

$$T(n) \approx n s_0 + a\frac{n(n-1)}{2}$$

for initial context $s_0$, because early observations are paid for again on every later call. Prompt caching softens the constant, not the quadratic shape, and latency follows a similar accumulation when tool results are verbose. This is why apparently harmless 4,000-token observations become the dominant expense in long research or debugging runs, and why summarising into a compact findings ledger can beat a cheaper model.

Take a hypothetical procurement agent comparing supplier quotes. It runs a median of 14 steps, starts with 3,000 tokens, appends 2,500 tokens per step, and pays $\$3$ per million input tokens without caching. The formula gives $14(3000)+2500(91)=269{,}500$ input tokens, about $\$0.81$ before output charges. Sensitivity check: halving each observation to 1,250 tokens through structured extraction cuts cumulative input to $42{,}000+113{,}750=155{,}750$ tokens, saving roughly 42%, whereas cutting steps from 14 to 12 at the original verbosity saves only about 26%. Observation discipline is therefore the stronger lever in this regime. If caching discounts repeated prefixes by 90%, absolute savings shrink, yet ranking verbose tools by marginal information per token remains useful.

Pathological loops have signatures worth instrumenting separately. Exact-repeat detection misses paraphrased searches, so hash the semantic intent plus normalised arguments rather than raw strings. A model may alternate between two tools, each undoing the other's premise, which appears as a period-two cycle in state hashes. Tool errors phrased as success payloads teach the policy to continue on false premises. Parallel calls can race when one call depends on another's identifier, producing retries that look like reasoning failures. Termination based solely on step count also fails when each step is cheap but useless, or when a nearly finished task needs one verification call beyond an arbitrary cap.

Decision rules should bind budgets to progress, not merely elapsed effort. If three consecutive steps add no new verified fact, completed sub-goal or changed artefact, then force synthesis, replanning or escalation instead of another exploratory call. If cumulative context exceeds 60% of the window before half the sub-goals are closed, then compact into a ledger preserving citations, constraints and open questions. If a write tool times out, then query its status or replay with the same idempotency key; never issue a fresh write blindly. If malformed tool arguments occur twice for the same schema, then constrain decoding or simplify the schema rather than adding another apologetic prompt paragraph. If projected remaining cost exceeds the task's value threshold, then return partial results with explicit gaps instead of silently consuming the full allowance.

### Sources
- Yao et al., ReAct: Synergizing Reasoning and Acting in Language Models: https://arxiv.org/abs/2210.03629
- Anthropic, Building Effective Agents: https://www.anthropic.com/engineering/building-effective-agents

## Cheat sheet

- Loop stages: assemble → call → parse → validate → execute → observe → terminate-check.
- Budgets on steps, tokens/cost and time; graceful escalation on exhaustion.
- Curate state; summarise observations; tag untrusted content.
- Idempotency for writes; structured errors, not raw dumps.
- Trace every iteration — loop bugs are the common case.
