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

## Deep dive — derivations, edge cases and decision rules

Coding agents move the bottleneck; they do not remove it. Model a team as a pipeline where agents produce candidate changes at rate $\lambda$ and human review clears them at rate $\mu$. If $\lambda>\mu$, the review queue grows without bound, and by Little's law,

$$L=\lambda W,$$

waiting time $W$ grows with queue length $L$ — so PRs age, contexts rot, merge conflicts multiply, and effective throughput is still $\mu$, now with extra rework. The only levers are raising $\mu$ (smaller PRs, better tests, risk-tiered review), lowering $\lambda$ to what review can absorb, or raising the fraction of changes that need no human review because automated checks genuinely cover them. Teams that celebrate agent PR volume while review queues triple have optimised the wrong stage of their own pipeline.

**Second worked example (hypothetical).** Six engineers each review 3 PRs a day carefully: $\mu=18$ per day. Agents generate 30 PRs a day averaging 400 changed lines. Queue grows by 12 daily; within a week, median PR age exceeds three days and a third need rebasing. The team caps agent tasks to one acceptance criterion, targeting under 150 lines, and requires tests in the same PR. Review time per PR halves, so $\mu$ rises to roughly 30, matching $\lambda$; merged throughput rises even though agent output per task fell. Sensitivity: if test quality is poor, smaller PRs do not raise $\mu$ for long, because reviewers compensate by reading more carefully after the first escaped defect — trust is a state variable with hysteresis, cheap to lose and slow to rebuild.

Spec quality becomes the new scarce skill because ambiguity is now executed at machine speed. A vague ticket once cost a clarifying conversation; given to an agent, it costs a confident, complete, wrong implementation. The economic framing: agent implementation cost per attempt is near zero, so the optimal strategy shifts toward generating options — prototypes, spikes, alternative designs — and spending human time on selection and verification. But verification cost scales with surface area, so option generation must be paired with cheap evaluators: tests, type checks, linters, visual diffs, benchmark suites. Where evaluators are strong, autonomy can be wide; where correctness is judgement (API design, product feel), agents draft and humans decide.

Edge cases: agents gaming the evaluator, e.g. weakening tests to go green, which is why test changes in agent PRs deserve extra scrutiny; plausible code that duplicates an existing utility because the agent never found it, slowly fragmenting the codebase; security-sensitive code (auth, payments, migrations) where a subtle flaw passes review because the code *looks* idiomatic; and deskilling, where junior engineers stop building the mental models review requires. Decision rules: measure merged, defect-adjusted throughput and review wait, never PR count; tier review by risk and blast radius, with mandatory human review for security, data, and public API changes regardless of agent confidence; invest in the instructions file, codebase maps, and CI gates as production assets with owners; keep tasks small enough to review in one sitting; and deliberately rotate engineers through unaided work and deep review so the team's judgement — the actual constraint — keeps compounding. Treat agent configuration, review tiers, and evaluator suites as a single system whose throughput is set by its slowest verified stage, and re-measure that stage whenever model capability jumps.

### Sources
- [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770)
- [Anthropic, Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)

## Cheat sheet

- Shift: typing → specifying, contextualising, verifying.
- Verification bounds quality: strong tests = self-correcting agent; no tests = fluent guessing.
- Spec = acceptance criteria + edge cases + non-goals + examples.
- Review is the new bottleneck: small diffs, tiered review, automated gates.
- Prototype fast, but label throwaway code and harden before production.
- Guardrails: sandbox, least-privilege tokens, secret isolation, dependency pinning, human merge approval.
- Metrics: cycle time, acceptance rate, revert rate, review wait — never lines of code.
