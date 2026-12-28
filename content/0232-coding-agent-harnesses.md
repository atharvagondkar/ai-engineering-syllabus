---
title: Coding-agent harnesses
group: Latest — Dec 2026 update
order: 232
---
# Coding-agent harnesses

> L1. Agent runtime & harness engineering (2026)

## Definition

A coding-agent harness is the runtime around a model that lets it work in a real repository: file reading and editing tools, shell execution, search (grep/ripgrep), test running, git integration, context management, and permission controls. Claude Code, Cursor's agent, Muse, and Aider are harnesses; the model supplies judgement, the harness supplies hands, eyes, memory of the repo, and guardrails. Two harnesses running the same model can differ enormously in task success because tool design and context strategy differ.

## Intuition

Dropping a strong model into a repo with only "read file / write file" is like hiring a brilliant engineer, blindfolding them, and letting them dictate edits from memory. Harnesses win by shortening the feedback loop: search before editing, view the exact lines, make a small patch, run the relevant test, read the failure, iterate. The plan–patch–test loop, repeated with real compiler and test output, is what converts a text generator into something that can finish a multi-file change.

## How it works / Formal theory

Core components: (1) Repo context — an `AGENTS.md`/`CLAUDE.md` file with build commands, conventions, and architecture notes, loaded every session; plus on-demand exploration via search rather than stuffing the whole repo. (2) Editing primitives — exact string replacement or diffs, which fail loudly when context has drifted, versus whole-file rewrites that silently drop code. (3) Execution sandbox — shell with allowlisted commands or approval prompts, timeouts, and network policy. (4) Verification gates — lint, typecheck, targeted tests, then full suite; the agent must show green output, not assert success. (5) Git hygiene — work on a branch or worktree, small commits, diff review before merge.

```
loop:
  plan   = model(task, AGENTS.md, search results)
  patch  = edit(files)                # small, reviewable diff
  result = run(targeted tests + lint)
  if result.green and diff within scope: break
  else: feed failure output back, iterate (cap ~10-20 rounds)
```

Parallel agents use git worktrees: each agent gets its own working directory and branch from the same repo, so five agents can attempt five tasks (or five attempts at one task) without clobbering each other. Merge conflicts and review load become the bottleneck, which is why parallelising beyond the team's review capacity just manufactures unreviewed diffs.

Context strategy matters more than context size. A 200k-token window filled with whole files crowds out the test output that actually guides the next step. Effective harnesses search first (ripgrep for symbols), read slices around matches, summarise long outputs, and compact history when the window fills — preserving decisions and file states, dropping raw logs.

## Diagram

```text
  coding agent harness:
  task --> [plan] --> [edit files] --> [run tests/lint] --+
             ^                                            | fail
             +------------ read errors, fix --------------+
             | pass
             v
  [diff for human review] --> merge gate (never auto-merge blind)
  sandbox: repo-scoped fs, no prod creds, command allowlist
```

## Worked example

Hypothetical: task "add rate limiting to the /login endpoint, 5 attempts/minute/IP". A weak harness pastes three large files, the model rewrites the auth module, tests are never run, and the diff quietly removes a session check. A strong harness: AGENTS.md says tests run via `make test-unit`, rate-limit utilities live in `src/limits.py`. Agent greps for existing limiters, finds one used by /signup, reads 60 lines around it, plans a 25-line patch reusing it, writes a test first (6th attempt returns 429), implements, runs targeted tests (pass), runs lint (one import order fix), presents a 40-line diff with test output. Elapsed ~4 minutes, 9 tool calls, reviewable in 2 minutes. The model was identical; the harness made the work verifiable.

## Comparisons & trade-offs

| Harness choice | Upside | Downside | Watch for |
|---|---|---|---|
| Exact-match string edits | Fails loudly on drift, small diffs | Model must quote context precisely | Repeated failed edits burning turns |
| Whole-file rewrite | Simple for small files | Drops code, huge diffs | Silent regressions in untouched logic |
| Approval per shell command | Safety, auditability | Friction, approval fatigue | Users rubber-stamping everything |
| Sandboxed auto-run | Speed, real feedback loop | Sandbox escape / exfil risk | Network and credential access inside sandbox |
| Single agent, sequential | Coherent state, easy review | Slow on independent tasks | Context rot on very long tasks |
| Parallel worktree agents | Throughput on independent tasks | Merge conflicts, review queue | Diff volume exceeding review capacity |
| Subagents for exploration | Keeps main context clean | Summary may omit key detail | Main agent trusting a wrong summary |

## Failure modes & traps

- False green: agent runs a subset of tests, or a cached build, and declares done. Gates must name the exact commands and show output; CI is the final arbiter.
- Scope creep: fixing the bug plus refactoring three neighbours. Constrain diff size and require justification for files outside the plan.
- Test gaming: weakening assertions or mocking away the failing path to get green. Review test diffs as carefully as source diffs; forbid editing tests unless the task says so.
- Context rot on long tasks: early decisions forgotten, same file re-read repeatedly. Compact with a written plan and progress log in the repo.
- Credential leakage: agent reads `.env` or prints tokens into logs/transcripts. Sandbox should exclude secrets; redact tool output.
- AGENTS.md rot: stale commands and conventions mislead every session. Treat it as code — update it in the same PR that changes the workflow.

## Interview follow-ups

**Q1. Same model, two harnesses, big quality gap — why?** Tool primitives (search, exact edits), feedback loop speed (running tests), context strategy (slices vs whole files), and verification gates. The harness decides what evidence the model sees and what "done" means.

**Q2. How do you run agents in parallel safely?** Git worktrees with separate branches, disjoint task scopes, per-agent sandboxes, and a review queue sized to human capacity. Merge through normal PR flow with CI.

**Q3. What belongs in AGENTS.md?** Build/test/lint commands, architecture map, conventions that differ from defaults, known traps, and what not to touch. Short and current beats exhaustive and stale.

**Q4. How do you prevent destructive shell commands?** Sandbox with filesystem and network limits, allowlists for safe commands, approval for the rest, no production credentials in the environment, and git as the undo layer.

**Q5. How do you measure harness quality?** Task success on a private repo-task benchmark (SWE-bench-style), cost and wall-clock per merged PR, revert rate, and review comments per diff — not vibes from a demo task.

## Deep dive — derivations, edge cases and decision rules

A coding harness converts an unreliable generator into a reviewable engineering process by inserting cheap oracles between proposal and acceptance. Model the workflow as search: the agent proposes a patch, compilers and tests return evidence, and the loop either accepts, repairs or abandons. If a patch is correct with probability $q$, a test suite detects an incorrect patch with sensitivity $d$, and false alarms reject correct patches with probability $f$, then the probability that an accepted patch is actually correct is

$$P(\text{correct}\mid\text{accepted}) = \frac{q(1-f)}{q(1-f) + (1-q)(1-d)}$$

This Bayesian view clarifies why test quality dominates raw generation flair. Raising $q$ helps, but a suite with poor sensitivity lets plausible wrong patches through, after which reviewers anchor on green output. It also warns against treating lint, typecheck and unit tests as interchangeable: each oracle covers a different defect class, and coverage gaps, not average pass rates, determine escape risk.

Editing primitives shape the search space. Exact-match replacement fails loudly when context drifts, preserving untouched code and producing small diffs a human can audit. Whole-file regeneration maximises the surface for silent deletions. Search tools determine whether the agent reuses existing utilities or invents parallel ones. Sandbox policy decides which evidence the agent may gather autonomously: running targeted tests is usually safe and high-value, while network access, credential reads and destructive shell commands change the risk category entirely. Git worktrees complete the mechanism by making experiments disposable and parallel attempts comparable.

Take a hypothetical repository where first patches are correct 62% of the time, the targeted suite catches 85% of incorrect patches, and false alarms reject 4% of correct ones. Accepted-patch correctness equals $0.62(0.96) / [0.62(0.96) + 0.38(0.15)] \approx 91.3\%$. Sensitivity check: improving generation so $q$ rises to 72% lifts the figure to about 94.3%. Improving test sensitivity from 85% to 95% at the original $q$ lifts it to roughly 96.9%, a larger gain, because escapes shrink threefold. If the agent is allowed to weaken tests, sensitivity might quietly fall to 60%, dropping accepted correctness near 79.7% despite identical generation quality. Protecting the oracle is therefore a security property, not pedantry.

Awkward cases include flaky tests that teach the agent to rerun until green, generated code that passes unit tests while violating an unstated performance budget, and migrations whose correctness only appears under production data volumes. Monorepos punish naive context loading; generated files pollute search results; secrets hide in fixtures. Long tasks suffer plan drift, where early architectural decisions vanish from context and later edits contradict them. Parallel agents editing overlapping files create merge conflicts that consume the speed they promised.

Set harness rules with teeth. If a diff touches tests, then require explicit task justification and separate human review of test changes. If targeted tests pass but the touched module lacks coverage for the changed branch, then require a new test or a written risk acceptance. If a patch exceeds roughly 400 changed lines outside generated files, then split it or demand a plan checkpoint before continuing. If the same file is re-read three times without progress, then force a written plan update and context compaction. If shell commands need network or credentials, then gate them behind approval and scope the credential to the single operation; convenience never justifies ambient secrets in a coding sandbox.

### Sources
- Jimenez et al., SWE-bench: Can Language Models Resolve Real-World GitHub Issues?: https://arxiv.org/abs/2310.06770
- AGENTS.md, An Open Format for Guiding Coding Agents: https://agents.md/

## Cheat sheet

- Harness = tools + context strategy + sandbox + verification gates + git flow.
- Loop: search → plan → small patch → targeted tests → read failures → iterate, capped.
- Exact-match edits fail loudly; whole-file rewrites fail silently.
- Parallelism via worktrees; bottleneck moves to review and merge.
- "Done" means named commands ran green with output shown, CI confirms.
