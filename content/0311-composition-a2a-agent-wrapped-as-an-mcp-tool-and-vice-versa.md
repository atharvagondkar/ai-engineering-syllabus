---
title: Composition: A2A agent wrapped as an MCP tool (and vice versa)
group: Latest — Dec 2026 update
order: 311
---
# Composition: A2A agent wrapped as an MCP tool (and vice versa)

## Definition

Wrapper composition bridges protocol ecosystems. An A2A agent wrapped as an MCP tool appears to an MCP-only host as a single callable tool — say `research_company(name)` — while internally the wrapper creates an A2A task, waits or polls, handles pauses, and returns the artifact as the tool result. Conversely, an MCP server can delegate to A2A agents behind one of its tools. The wrapper's real job is impedance matching: mapping a synchronous, schema-bound tool call onto an asynchronous, stateful task lifecycle without lying about either.

## Intuition

It is a power adapter between plug standards. The adapter does not change the electricity, but it must handle voltage differences honestly or something burns. A tool call expects an answer in seconds with a typed result; an A2A task may pause for human input, run for an hour, or fail partially. A wrapper that pretends the task is a quick function call will time out, duplicate work on retry, or silently drop the clarifying question the remote agent asked.

## How it works / Formal theory

The mapping decisions: **Invocation** — tool arguments become the A2A message; include an idempotency key derived from the tool-call ID so host retries do not spawn duplicate tasks. **Waiting** — block with a deadline for short tasks, or return a task handle immediately and expose a companion `get_result(task_id)` tool for long ones; streaming progress can map to MCP progress notifications where supported. **Pauses** — input-required cannot be answered inside a tool call, so either fail with a structured "needs input: …" result the host model can relay, or hold the task and let a follow-up tool call resume it. **Errors** — translate task failure states into MCP tool errors with codes the host can act on, distinguishing retryable (timeout, rate limit) from terminal (rejected, invalid input).

```text
tool_call(args, call_id) -> create A2A task(idempotency=call_id)
  wait up to T_block (e.g. 25s):
    completed  -> return artifact (schema-checked)
    input/auth-required -> return structured pause result + task_id
    still working -> return {status: running, task_id}  # poll via get_result
  host retry with same call_id -> same task, no duplicate side effects
```

The reverse wrapper — MCP server delegating via A2A — suits hosts that want one governed endpoint: the server enforces auth, budgets and allowlists centrally, then fans out to specialist agents.

## Diagram

```text
+--------------------------------------------------------------------+
| Composition: A2A agent wrapped as an MCP tool (and vice versa)     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Wrapper = impedance matching: sync tool call async task         |
| lifecycle                                                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Start/poll/answer tool trio for long or pausable tasks          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Idempotency key per tool call                                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Translate errors preserving retryable/terminal/pause            |
| distinctions                                                       |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: your IDE assistant speaks only MCP, but the compliance-checking agent your team built speaks A2A and takes 2–8 minutes per review. Wrapped naively as a blocking tool, every call hits the host's 60-second timeout and the model retries, creating three duplicate review tasks. Wrapped properly: `start_compliance_review(diff)` returns a task handle in under a second; `get_review(task_id)` polls; when the agent pauses to ask "is this customer-facing?", the poll result carries the question and `answer_review(task_id, answer)` resumes it. Hypothetical result: zero duplicate tasks, review latency unchanged, and the host model can do other work while waiting.

## Comparisons & trade-offs

| Aspect | Native A2A | A2A wrapped as MCP tool | MCP server delegating via A2A |
| --- | --- | --- | --- |
| Host requirement | A2A client | Any MCP host | Any MCP host |
| Async/pauses | First-class states | Mapped to handles/pause results | Hidden behind server logic |
| Latency overhead | Baseline | Polling interval adds delay | Extra hop, central control |
| Failure clarity | Rich task states | Compressed into tool errors | Server translates |
| Governance | Per-client | Wrapper enforces | Centralised auth/budget |
| Best for | Agent-to-agent products | Reaching MCP-only hosts fast | Enterprise gateway pattern |

## Failure modes & traps

- **Blocking forever:** holding the tool call open for a long task until host timeout and duplicate retries.
- **No idempotency:** each retry creates a new task with new side effects and new cost.
- **Swallowing pauses:** converting input-required into a generic error, so the clarifying question never reaches a human.
- **Schema drift:** artifact shape changes break the tool's declared output schema; version both sides together.
- **Credential confusion:** wrapper forwards host credentials to the remote agent instead of using its own scoped identity.
- **Orphaned tasks:** host abandons the handle; wrapper must expire or cancel tasks nobody polls.

## Interview follow-ups

**Q1. When is wrapping worth it versus native A2A?** When the host ecosystem is MCP-only or you need one governed gateway. You pay with compressed error semantics and polling latency; if both sides speak A2A, skip the adapter.

**Q2. How do you map async tasks to tool calls?** Handle pattern: start returns task_id, poll returns status/artifact/pause-question, answer resumes. Block only under a short deadline for genuinely fast tasks.

**Q3. How do retries stay safe?** Idempotency key from the tool-call ID stored with the task; a retry returns the existing task instead of creating a new one.

**Q4. What errors must survive translation?** Retryable vs terminal, pause questions, and budget/deadline exhaustion — the host model needs these to decide its next step.

**Q5. Who owns auth in the wrapper?** The wrapper authenticates to the A2A agent with its own scoped credentials and authorises MCP callers separately; credentials do not pass through.

## Cheat sheet

- Wrapper = impedance matching: sync tool call ↔ async task lifecycle.
- Start/poll/answer tool trio for long or pausable tasks; block only briefly.
- Idempotency key per tool call; expire orphaned tasks.
- Translate errors preserving retryable/terminal/pause distinctions.
- Wrapper holds its own credentials; nothing passes through.

## Primary sources & fact-check

Fact-check (2026-12-26): same MCP revision note as 0310 — 2026-07-28 removes the handshake/session model and deprecates sampling/roots/logging, so a wrapper must not assume a long-lived MCP session unless it pins a legacy (<=2025-11-25) revision.

- [A2A Protocol specification (v1.0.0; `spec/a2a.proto` is the normative data model)](https://a2a-protocol.org/dev/specification/)
- [A2A Protocol — Agent Discovery / Agent Card](https://a2a-protocol.org/latest/topics/agent-discovery/)
- [Model Context Protocol — Architecture overview (host/client/server; tools, resources, prompts; elicitation)](https://modelcontextprotocol.io/docs/draft/learn/architecture)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
