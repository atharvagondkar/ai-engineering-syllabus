---
title: Git/GitHub (branches, PRs, code review)
group: TRACK C — AI Engineering (builder track)
order: 106
---
# Git/GitHub (branches, PRs, code review)

> C1. Software engineering foundations [P1/L3]

## Definition

Git is a distributed version-control system recording snapshots of a codebase as commits in a branching history. GitHub hosts repositories and adds collaboration workflow: branches for parallel work, pull requests (PRs) proposing merges, code review with comments and approvals, and CI checks gating merges. For AI work, the repository holds more than code — prompts, eval datasets, configuration, and documentation are versioned artefacts whose history explains why the system behaves as it does.

## Intuition

Version control is time travel plus a lab notebook. Every commit answers "what changed, who changed it, and why" — which, months later during an incident or a quality regression, is the difference between diagnosis and guessing. Branches let experiments proceed without endangering the main line; PRs turn merging into a reviewed, tested, discussable event. Teams that commit prompt changes with the same care as code changes can bisect quality regressions; teams that edit prompts in a web console cannot.

## How it works / Formal theory

Core model: working directory → staging area → commits (immutable snapshots with parent pointers) → branches (movable pointers to commits) → merges combining histories. Daily fluency means: status, diff, add, commit with meaningful messages, branch, checkout/switch, merge or rebase, log, and undo operations (restore, revert — safe, creates inverse commit — versus reset, which rewrites history and must never touch shared branches).

```text
workflow: branch from main -> small commits -> push -> open PR
          -> CI checks (tests, lint, eval smoke suite) -> review -> address comments
          -> squash-merge or merge commit -> delete branch
PR description: what + why + how verified (tests/evals) + risk/rollback note
```

Branching strategies range from trunk-based development (short-lived branches, frequent merges, feature flags for incomplete work) to GitFlow (long-lived develop/release branches). Modern product teams mostly favour trunk-based with small PRs: review quality collapses as diff size grows, and long-lived branches accumulate merge pain. Code review norms: review the change's behaviour and risk, not formatting (automate that); comment on code, not people; distinguish blocking issues from suggestions; author responds to every thread; approvals required per branch-protection rules, with CODEOWNERS routing sensitive areas.

AI-specific practice: version prompts, eval sets, and model configuration in the repo; PRs changing prompts include eval results; generated files and large datasets handled via .gitignore or Git LFS; secrets never committed — and if one is, rotate it, because history rewriting does not un-leak it.

## Diagram

```text
+----------------------+
| Branch from main     |
+----------------------+
            |
            v
+----------------------+
| Small commits        |
+----------------------+
            |
            v
+----------------------+
| Pull request + CI    |
+----------------------+
            |
            v
+----------------------+
| Code review          |
+----------------------+
            |
            v
+----------------------+
| Merge, delete branch |
+----------------------+
```

## Worked example

Hypothetical: an assistant's answer quality drops after a Friday deploy. Because prompts live in the repo, the team bisects: eval smoke suite runs against successive commits and identifies the culprit — a prompt edit that removed a citation instruction while fixing tone. The PR that introduced it had no eval results attached. Fixes: revert the commit (safe, auditable), re-apply the tone change with the citation instruction preserved, and add a CI gate requiring eval smoke results on prompt-changing PRs. Total diagnosis time in this hypothetical: one afternoon, most of it automated. Without versioned prompts, the same incident is folklore and guesswork.

## Comparisons & trade-offs

| Practice | Strength | Weakness |
|---|---|---|
| Trunk-based, small PRs | Fast integration, reviewable diffs | Needs feature flags, strong CI |
| GitFlow | Structured releases | Long-lived branches, merge pain |
| Squash merge | Clean main history | Loses per-commit detail |
| Merge commits | Full history preserved | Noisy log |
| Rebase before merge | Linear history | Rewrites branch history; care with shared branches |
| Direct commits to main | Zero friction | No review, no gate, no audit discussion |

## Failure modes & traps

- Giant PRs: 2,000-line diffs get rubber-stamped; review value per line collapses. Split by concern; stack small PRs.
- Meaningless commit messages ("fix stuff"): history becomes useless for bisecting regressions. Message = what and why.
- Secrets committed: keys in history forever, even after deletion. Rotate immediately; use secret scanning and pre-commit hooks.
- Force-pushing shared branches: rewriting teammates' history. Reserve history rewriting for your own unshared branches.
- Merge conflicts resolved by guessing: accepting one side wholesale, silently dropping changes. Understand both sides; run tests after.
- Prompts/config edited outside version control: behaviour changes with no history, no review, no rollback. Everything behavioural lives in the repo.

## Interview follow-ups

**Q1. Merge versus rebase?** Merge preserves history with a merge commit; rebase replays commits for linear history but rewrites them — fine on private branches, dangerous on shared ones.

**Q2. What makes a good PR?** Small, single-concern, descriptive title and body (what/why/verification/risk), tests or eval results attached, CI green, responsive author.

**Q3. How do you undo a bad commit on main?** Revert it — a new inverse commit — rather than resetting shared history; then fix forward.

**Q4. Why version prompts and eval sets in git?** Behavioural changes need history, review, bisectability, and rollback exactly like code; quality regressions become diagnosable.

**Q5. A secret was committed. Response?** Rotate/revoke immediately — history rewriting does not un-expose it — then purge, add scanning/hooks, and audit usage.

## Cheat sheet

- Commits = snapshots with what+why; branches = pointers; PRs = reviewed merge proposals.
- Trunk-based, small PRs, feature flags; review quality dies as diffs grow.
- CI gates merges: tests, lint, eval smoke suite for prompt changes.
- Revert on shared branches; never force-push them.
- Prompts, evals, config in the repo; secrets never — rotate if leaked.
- .gitignore/LFS for generated and large files.
