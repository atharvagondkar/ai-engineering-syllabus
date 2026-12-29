---
title: 'Instruction-file content hygiene: only non-inferable rules, emphasis inflation, and auditing CLAUDE.md/AGENTS.md like code'
group: Latest — Dec 2026 update
order: 537
---
# Instruction-file content hygiene: only non-inferable rules, emphasis inflation, and auditing CLAUDE.md/AGENTS.md like code

> Claude Code guidance · AI Engineering

## Definition

Instruction-file content hygiene is the discipline of deciding what earns a place in CLAUDE.md or AGENTS.md: only rules the model cannot infer by reading the repository, or would waste time rediscovering every session. Everything else — folder tours, inferable conventions, stale commands, ALL-CAPS emphasis from an older-model era — is noise every session pays tokens and attention for. The file is context, not enforced configuration: a never/always line is still model judgment, and contradictions between files may be resolved arbitrarily.

> Evidence note: seed post by Shirin Khosravi Jam, 2026-12-28. Neighbouring numbers are vendor-run (the auto-mode study: humans 13.6%, 143/1053; auto 89%, 937/1053; planted dangerous prompt, purpose-built env) and are not evidence about instruction files. For instruction removal specifically, the seed's blanket no-benchmark claim is partly wrong: a toy vendor benchmark exists (44 support tickets, planted anti-patterns, about 23% cost-per-ticket cut across eight patterns, accuracy 99.1% to 99.9%, called illustrative by Anthropic) — vendor-run, planted, and not a CLAUDE.md-length or ALL-CAPS trial. No public benchmark isolating ALL-CAPS wording was found; that mechanism is team guidance. Hypothetical numbers below are labelled.

## Intuition

Instruction files decay in one direction: every incident adds a line, no incident removes one. A year later the file is a museum of older models' weaknesses — emphatic IMPORTANT/MUST lines written when models needed shouting, workarounds for bugs fixed two releases ago, a tour of folders the model can list itself. Current models apply emphatic lines too widely: the guide's example is an auth-helper rule in capitals that drags unrelated work off track. The correction is widely misquoted, so state it exactly: de-emphasise, do not delete the rule. Keep the rule as a normal sentence with the why attached, and promote the truly unbreakable part out of prose into a deny rule, hook or CI check where enforcement actually lives. Shorter is not the goal; every remaining line being non-inferable, current and correctly placed is the goal — a short file that dropped the one invisible decision is worse than a longer honest one.

## How it works / Formal framework

- **The inclusion test.** A line stays only if it passes: would the model plausibly get this wrong without it, and can it not infer the answer from the code? Keep exact test/typecheck/lint commands, misleading legacy code warnings, off-repo decisions (why the odd architecture exists), and items the model has been corrected on twice. Delete inferable structure tours, restated language conventions, and rules whose reason nobody remembers. Target under 200 lines per file; imports do not save context, they only organise it — path-scoped rules files are the tool for conditional content.
- **De-emphasise, then place.** Rewrite ALL-CAPS/IMPORTANT lines as plain sentences with the why ("use the auth helper for session checks because token refresh lives there"). Then sort by consequence: preferences stay in prose; costly rules become hooks; unbreakable rules become deny rules or CI. Forty hooks and deny rules signal preferences dressed as rules — keep the enforced set small and real.
- **Audit like code, on a cadence.** `/doctor prompt-audit` exists (Claude Code v2.1.283+, alias `/checkup prompt-audit`): it audits CLAUDE.md, CLAUDE.local.md and AGENTS.md plus rules, skills, commands, subagents and output styles under `.claude/` and `~/.claude/` against the current model — older-model wording, stale paths and commands, contradictions — proposes edits, and changes nothing until approved. It runs via the bundled `/claude-api` skill, so it is unavailable if that skill is disabled; plain `/doctor` is a different installation checkup. Audit proposals are model-generated and can be wrong: review the diff like any other, with an owner and a cadence tied to model upgrades, because rule decay is driven by models improving.
- **Evaluate the change, not the vibe.** A rule edit is a behaviour change: run task-success ablation before/after on a labelled set (tasks the rule exists for, plus neighbours it might distort). The toy vendor benchmark's shape is instructive — planted anti-patterns, cost and accuracy both reported — and its limits are the lesson: illustrative, vendor-run, not your repo. "Shorter rules work better" stays a hypothesis until your ablation says so.
- **Mind the trust boundary.** Repo instruction files are authored context that a cloned repository brings with it; the companion hierarchy/trust topic covers precedence and untrusted repos. Hygiene includes checking that a file you inherited is not quietly loosening sandbox or permission settings — content audit and settings audit are the same review.

$$ \text{line value} \approx P(\text{model errs without it}) \times \text{cost of that error} \;-\; \text{attention tax on every session} \;-\; P(\text{misapplied elsewhere}) \times \text{distortion cost} $$

Emphasis inflation is the third term growing: each capitalised line raises misapplication probability for the others, which is why de-emphasising is a correctness fix, not a style preference.

## Diagram

```text
Every line in CLAUDE.md / AGENTS.md
    |
    v
Inferable from the code? --yes--> delete (model can read the repo)
    | no
    v
Still true for the current model? --no--> delete or rewrite (rule decay)
    | yes
    v
ALL-CAPS / IMPORTANT? --yes--> de-emphasise: plain sentence + why
    |                              (do NOT delete the rule)
    v
Consequence if broken?
    |-- preference ------> stays in prose
    |-- costly ----------> hook (deterministic, harness-enforced)
    |-- unbreakable -----> deny rule / CI (classifier cannot override)
    v
Ablate: task success before/after, incl. neighbouring tasks
Cadence: re-audit on model upgrade; /doctor prompt-audit (v2.1.283+)
```

## Worked example

Hypothetical numbers, labelled as such: a 412-line CLAUDE.md is audited line by line. Hypothetical outcome: 140 lines of folder tour and inferable conventions deleted; 38 ALL-CAPS lines de-emphasised into plain sentences with whys (none deleted outright); 9 rules promoted out of prose — 5 to hooks (format, typecheck, test-on-stop), 4 to deny rules (secret paths, force-push, production deploy, test-file edits); 23 stale commands and paths fixed; the file lands at 186 lines. Ablation on 60 labelled tasks (hypothetical): success 52/60 before, 55/60 after, with the three gains on tasks the capitalised auth rule used to distort, and no regression on tasks the deleted lines supposedly protected. The numbers are invented — one creator's 412-to-186 example in the sweep is likewise illustrative — but the classification ritual and the ablation gate are the transferable method, and the only measured anchor nearby is the toy vendor benchmark, labelled vendor-run and planted.

## Comparisons & trade-offs

| Placement | Enforcement | Right for | Failure shape |
|---|---|---|---|
| Prose rule | Model judgment | Preferences, why-context | Skipped or over-applied |
| Emphatic prose | Louder judgment | Almost nothing now | Applied too widely, distorts neighbours |
| Skill / path-scoped rule | Loaded when relevant | Conditional procedures | Not loaded when needed |
| Hook | Harness, deterministic | Must-run checks | Exit-code traps, latency |
| Deny rule / CI | Hard block | Unbreakable rules | Text matching, bypass spellings |

## Failure modes & traps

- Deleting the rule instead of de-emphasising it — the misquote that loses the invisible decision.
- Treating `/doctor prompt-audit` output as truth: proposals are model-generated; approve diffs, do not auto-apply.
- Citing the toy vendor benchmark as proof shorter CLAUDE.md files work: planted anti-patterns, support-desk tickets, illustrative per Anthropic.
- Auditing once and never again: rule decay resumes at the next model upgrade.
- Moving everything into hooks/deny rules until preferences wear enforcement costumes and the real rules drown.
- Forgetting imports do not save context — a tidy 600-line import tree is still 600 lines of tax.

## Mastery check

- Classify twenty lines from a real file as keep / de-emphasise / promote / delete with one-line reasons.
- Explain why emphasis inflation is a correctness problem, with the misapplication term.
- Run or simulate a prompt-audit and review its diff critically, naming one wrong proposal.
- Design an ablation that could falsify "this rule helps", including neighbouring tasks.

One final habit ties the topic together: treat every instruction-file change as a reviewed code change with an owner, a reason, an ablation result and an expiry or re-audit date, because unowned prose accumulates exactly like unowned code — quietly, plausibly, and at everyone's expense.

## Sources

- Shirin Khosravi Jam, 2026-12-28, https://lnkd.in/p/d2xSkY3W (seed; neighbouring study vendor-run 13.6% 143/1053 vs 89% 937/1053, planted prompt, purpose-built env)
- Lydia Hallie (Anthropic, Claude Code team), Rethinking Claude Code best practices, https://claude.dev/blog/rethinking-claude-code-best-practices/
- Claude Code docs, how Claude remembers your project, https://code.claude.com/docs/en/memory
- Claude Code docs, best practices, https://code.claude.com/docs/en/best-practices?search=rules
- Anthropic, Auto mode is now the default in Claude Code (vendor-run study), https://claude.com/resources/articles/auto-mode-default-in-claude-code

