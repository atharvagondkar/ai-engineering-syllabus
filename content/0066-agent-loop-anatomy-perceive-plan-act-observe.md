---
title: Agent loop anatomy (perceive–plan–act–observe)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 66
---
# Agent loop anatomy (perceive–plan–act–observe)

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition
The agent loop is the repeating cycle of perceive (observe state and inputs), plan (decide next action), act (call tools or emit output), and observe (incorporate results), until a termination condition. Its anatomy includes state representation, context assembly each iteration, tool execution, error handling, budgets, and stopping rules — the harness around the model that turns text generation into task execution.

## Intuition
The model is a brain in a jar that can only read and write text. The loop is its body and senses: each iteration shows it the current situation, lets it choose an action, executes that action in the world, and reports back what happened. Most agent reliability lives in this loop's engineering, not in the model's cleverness.

## How it works / Formal theory
Each iteration: assemble context (goal, state summary, recent observations, available tools), model emits either a tool call or a final answer, runtime validates and executes, observation is appended, budgets decrement. Variants include ReAct (interleaved reasoning and acting), plan-then-execute (upfront plan, then steps), and reflection loops (critique before continuing). State management decides what persists verbatim versus summarised as iterations grow.

```
loop: while not done and steps < max_steps and cost < budget:
        action = model(context(state, history, tools))
        if action is final: break
        observation = execute(action)  # validated, timed out, sandboxed
        state = update(state, action, observation)
termination: goal check, step/cost budget, no-progress detection, human stop
```

No-progress detection — repeated identical tool calls, oscillating states — prevents infinite loops. Error observations should be informative ("file not found, similar files: …") so the model can recover rather than retry blindly.

## Diagram

```text
+------------------------------+
| Goal + state                 |
+------------------------------+
                |
                v
+------------------------------+
| Perceive context             |
+------------------------------+
                |
                v
+------------------------------+
| Plan next action             |
+------------------------------+
                |
                v
+------------------------------+
| Act via tool                 |
+------------------------------+
                |
                v
+------------------------------+
| Observe result, update state |
+------------------------------+
                |
              <-- repeat until stop condition / budget
```

## Worked example
Hypothetical: a data-analysis agent answers "why did churn spike in March?" Iteration 1: queries monthly churn by segment. Observation: spike concentrated in one plan. Iteration 2: queries that plan's cohort and pricing-change dates. Observation: price rise preceded spike by two weeks. Iteration 3: checks support-ticket volume for the segment. Then final answer synthesising evidence with numbers. Six tool calls, each informed by the previous observation — the loop's value is sequential information gathering that a single prompt cannot pre-specify.

## Comparisons & trade-offs
| Loop style | Strength | Weakness |
|---|---|---|
| ReAct (reason-act interleaved) | Adaptive, simple | Myopic, verbose, drift |
| Plan-then-execute | Coherent, parallelisable steps | Plan invalidated by surprises |
| Plan + replan | Balance of both | Complexity |
| Reflection/critic loop | Catches errors | Extra cost, may loop |
| Fixed workflow | Predictable | Cannot adapt path |

## Failure modes & traps
- No step, cost, or time budget; loops run until someone notices the bill.
- Observations dumped raw and huge, crowding context within a few iterations.
- Identical retry loops on persistent errors with no backoff or escalation.
- Goal drift: model optimises a sub-task and forgets the original objective.
- Termination by model declaration only, with no independent goal check.
- Tool errors swallowed silently, so the model reasons from false state.

## Practical playbook
Engineer the loop as production software: typed state, structured observations projected to relevant fields, per-tool timeouts, and budgets enforced in code. Log every iteration — context summary, action, observation, cost — so trajectories can be replayed and evaluated; agent debugging without trajectory logs is guesswork. Implement no-progress and repetition detectors, and a graceful escalation path that hands state and history to a human or a simpler fallback. Test the loop with simulated tool failures and adversarial observations, not only happy paths. Tune context policy per iteration: keep goal and constraints pinned, summarise old observations, and restate remaining budget so the model can pace itself. Measure success rate, steps to success, and cost per success on a task suite for every loop or model change.

Keep the loop implementation framework-light where possible; understanding and controlling iteration, state, and error paths matters more than framework features, and opaque abstractions hinder exactly the debugging agents require.

Concurrency and interruption handling separate toy loops from production ones: users cancel, servers restart, tools hang. The loop must persist state so a restarted process resumes or fails cleanly, honour cancellation promptly, and never leave side effects half-applied without record. Timeouts at loop level, not only tool level, bound total task duration. Designing these behaviours early is far cheaper than retrofitting them after the first stuck agent blocks a queue of real work.

Observability hooks — tracing spans per iteration with token and latency attribution — let teams find whether cost concentrates in planning calls, tool execution, or observation processing, and optimise the right component.

## Interview follow-ups
**Q1: Anatomy of the agent loop?** Perceive state, plan action, act via tools, observe result; bounded by budgets and termination checks.
**Q2: ReAct versus plan-then-execute?** Interleaved adaptation versus upfront coherence; hybrids replan on surprises.
**Q3: Prevent infinite loops?** Step/cost budgets, repetition and no-progress detection, escalation path.
**Q4: Context management across iterations?** Pin goal/constraints, summarise old observations, project tool outputs.
**Q5: Termination criteria?** Independent goal verification plus budgets, not model declaration alone.

## Deep dive — derivations, edge cases and decision rules

Formally the loop is a policy acting under partial observability: at iteration $t$ the harness holds state $s_t$, assembles context $c_t = f(\text{goal}, s_t, \text{history})$, the model samples an action $a_t \sim \pi(\cdot \mid c_t)$, the environment returns observation $o_t$, and $s_{t+1} = u(s_t, a_t, o_t)$. Everything the model knows about the world arrives through $c_t$, so context assembly *is* state estimation: drop a constraint from $c_t$ and, from the policy's perspective, the constraint ceases to exist. This is why goal drift is usually a harness bug — summarisation that compresses away the original objective or a budget restatement that stops being included — rather than a model failure.

The cost derivation is quadratic if history is appended naively. With base context $B$ tokens and each observation adding $o$ tokens retained verbatim, iteration $t$ sends $B + t \cdot o$ input tokens, so total input over $n$ iterations is

$$\sum_{t=0}^{n-1} (B + t o) = nB + o\frac{n(n-1)}{2}.$$

The quadratic term dominates quickly, and it also degrades quality: stale observations compete for attention with the current decision. Projection (keeping only fields the next step needs), summarisation of old turns, and capping retained history convert the quadratic into a linear $n \cdot B'$ with bounded $B'$, at the price of possibly discarding a detail that later matters — which is why raw observations belong in durable storage the agent can re-fetch by ID, while context carries digests plus pointers. Termination is a detection problem with two error types: stopping early (false completion) wastes the run, stopping late burns budget and risks side effects; an independent goal check — tests passing, a record existing, a file matching a schema — drives false completion far lower than trusting the model's declaration, because declaration and error are correlated.

**Second worked example (hypothetical).** An agent with $B=3{,}000$ tokens runs $n=15$ iterations, each tool returning $o=1{,}500$ tokens kept verbatim. Total input is $15 \times 3{,}000 + 1{,}500 \times 105 = 202{,}500$ tokens, and the final call alone carries $24{,}000$ tokens of mostly stale history. With projection and summarisation capping context at $8{,}000$ tokens, total input falls to at most $120{,}000$ tokens and the final call sees a curated state. Sensitivity: at $n=30$ the naive design reaches $742{,}500$ cumulative input tokens versus $240{,}000$ capped — the gap grows quadratically, so a loop that is affordable in a five-step demo becomes the dominant cost at production trajectory lengths. If instead observations average $o=300$ tokens because tools return projected results, naive total at $n=15$ is only $76{,}500$ tokens: tool return design is a loop-cost lever as powerful as summarisation, and cheaper to reason about.

Edge cases: repeated identical calls signal a policy stuck at a fixed point; hash (tool, arguments) pairs and break after two repeats with an informative error rather than a third execution. Oscillating between two states defeats identical-call detection, so also track state hashes over a sliding window. Observations are untrusted text — a web page or ticket body inside $o_t$ can contain instructions, and the harness should delimit tool output as data, never merge it into the instruction channel. Resumption after a crash must reconcile side effects: if the process died after executing a write but before recording it, replaying the loop can duplicate the write, so actions need idempotency keys recorded *before* execution. Cancellation must propagate to in-flight tools, not just stop the next iteration. Finally, parallel tool calls within one iteration break the sequential state update; only batch calls whose observations are independent, and merge results deterministically.

Decision rules: set three budgets — steps, tokens or cost, wall-clock — enforced by the harness, with the model informed of remaining budget so it can pace. Trigger compaction at a fixed fraction of the context window (60–70% is a workable starting rule) rather than on overflow errors. Require an independent termination check wherever the goal is machine-verifiable, and a no-progress detector plus human escalation path where it is not. Log every $(c_t \text{ summary}, a_t, o_t, \text{cost})$ tuple; without trajectories, loop tuning is anecdote. Evaluate changes on success rate, steps-to-success, and cost per success together, since a loop change that raises success by spending triple the tokens is a trade-off, not an improvement.

### Sources

- Yao et al., "ReAct: Synergizing Reasoning and Acting in Language Models" — https://arxiv.org/abs/2210.03629
- Shinn et al., "Reflexion: Language Agents with Verbal Reinforcement Learning" — https://arxiv.org/abs/2303.11366

## Cheat sheet
- Loop: perceive → plan → act → observe, under budgets.
- Reliability lives in harness: state, errors, termination.
- Project observations; summarise history; pin the goal.
- Detect no-progress; escalate gracefully.
- Log trajectories; measure success, steps, cost per success.
