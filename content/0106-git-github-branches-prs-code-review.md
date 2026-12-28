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


## Deep dive — derivations, edge cases and decision rules

Git's model is a directed acyclic graph of immutable commit objects, each naming its tree and its parents, with branches as movable references to commits. That single design decision derives most daily behaviour. A merge finds the merge base — the best common ancestor of two branch tips — and performs a three-way merge: for each file, compare base against each side; changes on only one side apply cleanly, changes on both sides in overlapping regions conflict, and identical changes on both sides converge. Rebase instead replays your commits onto a new base, creating new commit objects with new hashes, which is why rebasing a shared branch forces everyone else into divergence: their copies of the old commits and your rewritten ones are different objects describing similar changes. Revert is the safe inverse on shared history precisely because it adds a new commit rather than rewriting existing ones. Bisect exploits the graph plus a monotone predicate: if a regression was introduced once in a range of $n$ commits and the test reliably separates good from bad, binary search identifies the culprit in $\lceil \log_2 n \rceil$ checks, provided the predicate is actually monotone — flaky tests or two independent regressions break the assumption and produce confident nonsense.

Code review has its own arithmetic. Defect detection by a reviewer falls as diff size grows, because attention per line is the scarce resource; splitting one large change into stacked small PRs keeps each unit reviewable but adds integration risk if the stack's intermediate states are not each tested. The practical optimum is the smallest PR that is independently correct and revertible, which is a property of the change decomposition, not a line-count fetish.

$$\text{bisect checks} = \lceil \log_2 n \rceil, \qquad \text{conflict} \iff \text{both sides changed overlapping regions vs.\ base}$$

Hypothetical worked example: an eval smoke suite starts failing and the regression window contains 1,024 commits merged over three weeks. Linear inspection at even ten minutes per commit is a working week; bisect needs $\lceil \log_2 1024 \rceil = 10$ suite runs, and if each run takes four minutes the culprit is isolated inside an hour, mostly unattended. Sensitivity: if the smoke suite is flaky with a 10% false-fail rate, a single bad verdict early in the search discards the half containing the true culprit, and the search converges on an innocent commit — the fix is rerunning borderline verdicts or using a deterministic subset of cases for bisection, trading a few extra runs for a trustworthy predicate. A second sensitivity: if prompts live outside the repo, the bisect range silently excludes the actual change, and the search "succeeds" by blaming the nearest code commit, which is why behavioural artefacts must be versioned for the mathematics to apply to the real system.

Edge cases: cherry-picking a commit that later arrives via merge creates duplicate-change conflicts that confuse both humans and tools; prefer merging the branch or reverting cleanly. Large binary files and datasets bloat every clone forever because history is immutable — Git LFS stores pointers in the repo and objects elsewhere, but an LFS object deleted at the remote breaks old checkouts, so retention is part of the decision. Shallow clones cannot bisect beyond their depth and may lack the merge base for clean merges. Force-pushing your own PR branch after review invalidates comment anchors and can hide changes reviewers already approved; pushing fixup commits and squashing at merge preserves the review trail. Secrets committed and then removed remain in every existing clone and in the reflog; rotation is the only real remedy, history rewriting is merely tidiness.

Decision rules: branch from current main, keep branches alive for days not weeks, and merge small PRs behind feature flags rather than accumulating a long-lived feature branch; require CI — tests, lint, and an eval smoke suite for prompt or model-config changes — as a merge gate, with branch protection enforcing it rather than convention; write PR descriptions stating what changed, why, how it was verified, and the rollback note, because that text becomes the incident record later; use revert on shared branches, rebase only on private ones, and never force-push a branch others have based work on; route sensitive paths (prompts, eval data, auth code) through CODEOWNERS so review by the accountable team is structural, not remembered.

### Sources

- Git documentation, "git-bisect" — https://git-scm.com/docs/git-bisect
- GitHub Docs, "About pull requests" — https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests

## Cheat sheet

- Commits = snapshots with what+why; branches = pointers; PRs = reviewed merge proposals.
- Trunk-based, small PRs, feature flags; review quality dies as diffs grow.
- CI gates merges: tests, lint, eval smoke suite for prompt changes.
- Revert on shared branches; never force-push them.
- Prompts, evals, config in the repo; secrets never — rotate if leaked.
- .gitignore/LFS for generated and large files.
