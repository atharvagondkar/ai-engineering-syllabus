---
title: Coding agents and what they change for product & engineering teams (spec quality, review, prototyping velocity)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 78
---
# Coding agents and what they change for product & engineering teams (spec quality, review, prototyping velocity)

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition

A coding agent is a model in a loop with repository tools — read/search files, edit, run tests, execute shell commands, open pull requests — that carries a task from a written specification to a reviewed change. Autocomplete suggests the next line; a coding agent plans across files, iterates against compiler and test feedback, and produces a diff a human accepts, edits, or rejects. The unit of work shifts from keystrokes to specifications, context, and verification.

## Intuition

The bottleneck moves. When generating code becomes cheap, the scarce skills become stating precisely what should exist, supplying the right context (conventions, constraints, examples), and checking the result. A vague ticket that a human engineer would clarify in conversation becomes, for an agent, a licence to build the wrong thing fluently and quickly. Teams that treat specs as the product — acceptance criteria, edge cases, non-goals — get leverage; teams that paste one-line requests get plausible diffs and review debt.

## How it works / Formal theory

The loop is: assemble context (repo map, relevant files, instructions file such as AGENTS.md, failing test), plan, edit, run verification (typecheck, lint, unit tests), read failures, repair, repeat, then present a diff with a summary. Verification quality bounds agent quality: an agent iterating against a strong test suite self-corrects; an agent with no tests merely produces confident text.

```text
value = (human hours saved) - (spec time + review time + rework + incident cost)
acceptance rate, diff size, test pass rate, revert rate  -> team-level signals
```

Three workflow changes follow. First, prototyping velocity: a PM or engineer can produce a working spike in hours, so discovery shifts from mockups to behaviour — users react to something that runs. The trap is prototype code silently becoming production code without hardening. Second, review becomes the constraint: if agents open five times more PRs, senior review capacity, not typing speed, sets throughput. Responses include smaller diffs, agent-written tests, automated checks (lint, security scan, eval suites), and risk-tiered review where mechanical changes get lighter scrutiny. Third, spec quality becomes measurable: tasks with acceptance criteria and examples succeed at visibly higher rates than chat-style requests, so writing the ticket well is now an engineering input, not bureaucracy.

Context engineering matters as much as prompting: a maintained instructions file (build commands, architecture rules, "never edit generated files"), good module boundaries, and searchable code all raise agent success. Conversely, sprawling files, hidden side effects, and flaky tests degrade it — agents expose codebase health.

## Diagram

```text
+--------------------------+
| Spec + repo context      |
+--------------------------+
              |
              v
+--------------------------+
| Coding agent drafts diff |
+--------------------------+
              |
              v
+--------------------------+
| Tests + CI               |
+--------------------------+
              |
              v
+--------------------------+
| Human review             |
+--------------------------+
              |
              v
+--------------------------+
| Merge or revise          |
+--------------------------+
```

## Worked example

Hypothetical: a team of six engineers adopts coding agents for migration and feature work. In month one, PR volume rises 80%, but median PR size doubles and review wait time triples; merged throughput barely moves. The team then caps agent tasks at one acceptance criterion each, requires tests in the same PR, and adds an instructions file plus CI gates. Hypothetical month-three numbers: PR volume up 60% over baseline, median diff down to 180 lines, first-pass acceptance 55%, revert rate unchanged at 2%, cycle time down 30%. The lesson is not the percentages — invented here — but the mechanism: gains arrived when spec and verification discipline caught up with generation speed.

## Comparisons & trade-offs

| Mode | Human role | Strength | Risk |
|---|---|---|---|
| Autocomplete | Author, line by line | Low risk, immediate | Small leverage |
| Chat assistant | Author, pasting snippets | Explains, drafts | Context loss, manual glue |
| Coding agent (supervised) | Specifier + reviewer | Multi-file tasks, test loop | Review bottleneck, subtle wrongness |
| Autonomous agent on tickets | Approver of PRs | Throughput on routine work | Silent drift, security exposure |
| Prototype generation | Explorer | Fast learning from running software | Throwaway code shipped as product |

## Failure modes & traps

- Plausible-but-wrong diffs: code that passes shallow tests while violating an unstated invariant. Mitigate with acceptance tests written before generation and review of behaviour, not style.
- Review fatigue: rubber-stamping large agent PRs. Cap diff size; split tasks; automate mechanical checks so humans spend attention on logic.
- Context poisoning: stale instructions files, outdated docs, or malicious content in issues/repos steering the agent. Treat repo instructions as code — review changes to them.
- Secret and supply-chain leakage: agents with shell access can read .env files or install typosquatted packages. Sandbox execution, restrict network, pin dependencies, scan diffs.
- Skill atrophy and ownership gaps: nobody understands code nobody wrote. Rotate reviewers, require the requester to explain the change, keep architecture decisions human.
- Measuring lines or PRs instead of outcomes: generation metrics reward volume. Track cycle time, revert/incident rate, and accepted-change rate.

## Interview follow-ups

**Q1. What changes for PMs when coding agents arrive?** Spec quality becomes leverage: acceptance criteria, edge cases, and examples directly determine success. PMs can also prototype behaviour themselves, shifting discovery earlier — but must distinguish prototype from production.

**Q2. Why doesn't 5× code generation give 5× throughput?** Review, verification, integration, and decision-making become constraints. Throughput rises only when specs, tests, CI, and review capacity scale with generation.

**Q3. How do you make a repo agent-friendly?** Instructions file with commands and rules, modular boundaries, fast deterministic tests, typed interfaces, and examples of good changes. Agent success rate is a codebase-health metric.

**Q4. How do you govern autonomous coding agents?** Sandboxed execution, least-privilege tokens, branch protection, required human approval, dependency allowlists, and audit logs of commands run.

**Q5. What metrics prove value?** Cycle time, first-pass acceptance, revert and incident rates, review wait time, and cost per merged change — not lines generated.

## Cheat sheet

- Shift: typing → specifying, contextualising, verifying.
- Verification bounds quality: strong tests = self-correcting agent; no tests = fluent guessing.
- Spec = acceptance criteria + edge cases + non-goals + examples.
- Review is the new bottleneck: small diffs, tiered review, automated gates.
- Prototype fast, but label throwaway code and harden before production.
- Guardrails: sandbox, least-privilege tokens, secret isolation, dependency pinning, human merge approval.
- Metrics: cycle time, acceptance rate, revert rate, review wait — never lines of code.
