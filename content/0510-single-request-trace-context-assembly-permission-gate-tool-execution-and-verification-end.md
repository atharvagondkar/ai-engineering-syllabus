---
title: 'Single-request trace: context assembly, permission gate, tool execution and verification end to end'
group: Latest — Dec 2026 update
order: 510
---
# Single-request trace: context assembly, permission gate, tool execution and verification end to end

> L12. Harness engineering deep-dive (2026)

## Definition

A single-request trace follows one user request — 'fix the failing login test' — through every harness stage: context assembly, model proposal, permission gate, tool execution, observation, verification and human review. Shailesh Zope's Claude Code trace lays out the sequence (context assembly → propose → permission gate allow/ask/block → tools → verify via tests/hooks/diagnostics → human review/commit), and Christopher Biddle's build-your-own harness series works a six-turn fix-the-test session in roughly 600 lines of Python with no frameworks. The trace is the unit of harness engineering: every failure mode an agent exhibits — wrong file edited, secret read, test gamed, loop never stopping — localises to a stage in this trace, and every control you add belongs to exactly one stage. If you cannot draw the trace for your agent, you cannot debug it, secure it or evaluate it.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29; post/study claims are author-reported, vendor defaults change fast — re-verify against primary docs.

## Intuition

The loop slogan (think → act → observe → repeat, as in Sarveshwaran Rajagopal's seed post) hides the stages where production quality is decided. Context assembly decides what the model can know: instruction files, repo structure, the failing test output, retrieved code — assembled under a token budget with untrusted content (issues, PR comments, web pages, MCP output) marked as data, not instructions. The permission gate decides what may execute. Tool execution decides how side effects happen — idempotently, with timeouts and captured output. Verification decides whether 'done' is true: tests run, diagnostics clean, diff reviewed against the request — by mechanisms, not by the model's self-report. Human review is the final gate before commit, sized by blast radius. Each stage also has a budget: tokens, turns, wall-clock, dollars; the trace ends by success, by verification failure with a bounded retry, or by budget exhaustion with a clean handoff — never by silent looping.

## How it works / Formal framework

- **Context assembly.** Deterministic assembler: system instructions, project instruction file, task, relevant code via exact search, failing-test output. Budget segments, mark untrusted spans, version the assembler so traces are reproducible.
- **Proposal and permission gate.** Model proposes structured tool calls; harness evaluates allow/ask/deny rules, sandbox boundary and budget before anything executes. Denials return as observations the model can react to, with the deciding layer logged.
- **Tool execution.** Tools are contracts: schema-validated inputs, idempotent side effects where possible, timeouts, output truncation with pointers to full logs. Shell runs inside the sandbox; file edits produce diffs, not silent writes.
- **Verification.** Run the failing test, then the affected suite, linters and type checks via hooks; compare diff scope against the request (test files edited to pass are a red flag, not a fix). Verification failure re-enters the loop with the failure as observation, bounded by retry budget.
- **Review, commit, trace record.** Human reviews diff plus verification evidence; commit message links the trace. The persisted trace — context version, proposals, gate decisions, tool outputs, verification results, cost — is the audit and debugging artefact.

The quantitative spine of the decision is:

$$\text{trace cost}=\sum_{\text{turns}}(\text{input tokens}+\text{output tokens}+\text{tool time})\qquad\text{stop when verified}\ \lor\ \text{budget exhausted}\ \lor\ \text{human stops}$$

Cost and stopping are trace properties, not turn properties: sub-agents and retries spend from one trace budget, and 'verified' must be a mechanism's verdict (tests/hooks), not the model's claim — otherwise the loop stops when the model feels done.

## Diagram

```text
Context assembly (budgeted, untrusted marked)
        |
        v
Model proposes tool calls
        |
        v
Permission gate: allow / ask / deny
        |
        v
Tool execution in sandbox
        |
        v
Verification: tests, hooks, diagnostics
        |
        v
Human review + commit + trace record
```

## Worked example

Hypothetical worked example (illustrative numbers only). Request: 'fix the failing login test'. Turn 1, context assembly loads the instruction file, the test file and its failure output (assertion: session cookie missing Secure flag), and exact-search results for the session module — 18k tokens, with a linked issue comment marked untrusted. The model proposes reading the session module and auth config: allowed automatically. It proposes editing the session module to set the flag: allowed inside workspace, diff captured. Verification runs the login test — passes — then the auth suite: two failures, because a test fixture asserts the old cookie string. The trace now forks on a judgement the harness must surface, not hide: is the fixture wrong (update it) or is the change breaking a contract (revert)? The model proposes updating the fixture; because test files are in a guarded path class, the permission gate escalates to ask, showing both diffs. The human approves with the verification evidence attached. Total: 6 turns, 61k tokens, one approval, zero secrets touched, and a trace that answers 'why was this fixture changed?' months later. Every stage earned its place: assembly found the right code, the gate caught the guarded path, verification caught the contract break, and the human decided the one genuinely ambiguous call.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Model self-verifies ('done') | Fast, no test infrastructure | Confident wrongness; test-gaming invisible | Throwaway prototypes |
| Mechanism verification (tests/hooks) | Objective done-signal; catches regressions | Suite speed and flakiness become agent latency | Any repo with tests — the default |
| Human verifies everything | Maximum judgement | Review bottleneck; rubber-stamping at volume | High-blast-radius changes only |
| LLM judge verifies | Semantic checks tests cannot express | Costly, injectable, itself unverified | Complement to tests, never replacement |

## Failure modes & traps

- Untrusted content (issues, PRs, web, MCP output) assembled as instructions instead of marked data — the injection entry point.
- Editing tests to pass instead of fixing code, undetected because verification only ran the target test.
- Retry loops without a trace-level budget, burning tokens while 'almost done' forever.
- Tool outputs truncated silently, so the model reasons over half an error message.
- No persisted trace: the run cannot be audited, debugged or used as eval data afterwards.

## Interview follow-ups

**1. Walk 'fix the failing login test' through your harness. Where is each failure caught?**
Assembly (wrong/stale context), gate (guarded paths, secrets), execution (sandbox, timeouts), verification (suite regressions, test-gaming), review (ambiguous contract calls). Name the mechanism at each stage.

**2. What goes in context, and what is deliberately excluded?**
Instruction file, task, exact-search code, failure output; excluded or marked: untrusted issue/web content, secrets, unrelated history. Budget segments with an overflow policy.

**3. How do you stop the loop?**
Verified success, turn/token/cost budget, repeated-identical-failure detection, human stop — each producing a clean handoff state, not a hang.

**4. Where do sub-agents fit the trace?**
Child traces with scoped context, tools and budgets drawn from the parent trace; their verification evidence merges into the parent record.

**5. What makes a trace useful as eval data?**
Versioned context assembly, gate decisions, tool outputs and verification verdicts — enough to replay, label failures by stage, and regression-test harness changes.

## Mastery check

- Draw and instrument the full trace for one request in your harness, stage by stage.
- Implement guarded-path escalation and mechanism verification with bounded retries.
- Persist traces with context/policy versions and per-stage cost.
- Classify ten past failures by trace stage and fix the earliest stage that could have caught each.

## Sources

- Shailesh Zope, Claude Code single-request trace — https://www.linkedin.com/posts/shailesh-zope-264a3076_claudecode-agenticai-harnessengineering-activity-7503188817290543104-bE6B
- Christopher Biddle, build-your-own harness series with worked fix-the-test session — https://www.linkedin.com/posts/christopherbiddle_harness-engineering-build-the-runtime-that-activity-7506675480583008256-J-Sx
- Sarveshwaran Rajagopal, seed post: context, tools, environment, permissions, sub-agents, execution loop — https://lnkd.in/p/dPgjRdrr
- Creator posts above are starting points, not authority: re-verify fast-changing vendor, protocol and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
