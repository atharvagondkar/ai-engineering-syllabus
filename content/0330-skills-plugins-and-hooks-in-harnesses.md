---
title: Skills, plugins and hooks in harnesses
group: Latest — Dec 2026 update
order: 330
---
# Skills, plugins and hooks in harnesses

## Definition

Skills are packaged procedural knowledge — typically a `SKILL.md`-style document with instructions, examples and optional scripts — that an agent loads when a task matches, rather than carrying in its system prompt permanently. Plugins bundle skills, tools and configuration into installable units. Hooks are deterministic code executed at lifecycle points (before/after tool calls, on session start, on compaction) that can inspect, modify or block actions. Skills inform the model; hooks constrain it.

## Intuition

Skills are recipe cards pulled from the box when cooking that dish; hooks are the kitchen's safety interlocks — the oven that will not run with the door open regardless of what the recipe says. Progressive disclosure is the recipe-box principle: the agent sees skill names and one-line descriptions always (cheap), and loads full instructions only when relevant (expensive but focused). A system prompt containing every recipe ever written leaves no counter space to cook.

## How it works / Formal theory

A skill declares a name, a trigger description ("use when preparing regulatory filings"), instructions, and optionally bundled scripts/resources. The harness lists available skills compactly; the model (or a router) selects matching skills and loads their full text into context. Good skills are narrow, tested, and versioned, with examples of correct output. Plugins package multiple skills plus MCP servers/tools and settings, distributed through marketplaces or internal registries — which makes plugin trust a supply-chain question: a plugin's skill text is instructions your agent will follow, and its scripts are code your harness will run.

Hooks execute outside the model at defined points: pre-tool hooks can block dangerous commands, enforce policy or rewrite arguments; post-tool hooks can redact secrets from results, log, or trigger follow-ups; session hooks can inject context or run checks. Hooks are deterministic and testable — the right place for rules that must hold even if the model is jailbroken.

```text
context cost: skill index (names+descriptions, ~50 tokens each) always
              + full skill text (500-3000 tokens) only when triggered
hook(pre_tool): if command matches deny pattern -> block + structured reason
hook(post_tool): redact secrets/PII from result before context entry
plugin = skills + tools + hooks + config; treat as code: review, pin versions, sign
```

## Diagram

```text
+--------------------------------------------------------------------+
| Skills, plugins and hooks in harnesses                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Skills = packaged procedures, progressively disclosed           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Hooks = deterministic enforcement outside the model             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Plugins = supply chain: review, pin, sandbox, eval              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Index cheap always; full skill text only when triggered         |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a finance agent with 30 skills (reconciliation, tax filing, audit prep…) would need roughly 45k tokens if all loaded; with progressive disclosure the index costs ~1.5k and the two triggered skills add 3k. A pre-tool hook blocks shell commands matching deletion patterns outside the workspace and any command containing credential-file paths; a post-tool hook redacts account numbers from tool results. In testing, a jailbreak attempt persuades the model to attempt a blocked command; the hook stops it deterministically and the attempt is logged. A third-party plugin update is pinned and diff-reviewed before rollout after a skill-text change is found to alter approval behaviour — supply-chain discipline applied to prose.

## Comparisons & trade-offs

| Mechanism | Nature | Loaded when | Enforcement strength |
| --- | --- | --- | --- |
| System prompt rules | Static instructions | Always | Model goodwill |
| Skills (SKILL.md) | Procedural knowledge | On task match | Model follows; testable outputs |
| Plugins | Bundled skills/tools/hooks | Installed, versioned | Depends on contents; supply-chain risk |
| Hooks | Deterministic code | Lifecycle events | Hard enforcement outside model |
| Fine-tuning | Baked behaviour | Always | Strong but slow to change |

## Failure modes & traps

- **Skill bloat in prompt:** loading all skills always, recreating the context problem skills solve.
- **Vague trigger descriptions:** skills firing on wrong tasks or never firing; test trigger accuracy.
- **Unreviewed plugins:** third-party skill text instructing your agent, scripts running with your permissions.
- **Hooks as suggestions:** policy implemented in skill text instead of a pre-tool hook that can actually block.
- **Unversioned skills:** behaviour changes silently; pin, diff and eval skill updates like code.
- **Hook side effects:** slow or buggy hooks breaking every tool call; hooks need timeouts, tests and fail-safe defaults.

## Interview follow-ups

**Q1. Skill or system prompt?** Skill when knowledge is task-specific and occasionally needed; system prompt for universal rules. Progressive disclosure keeps context for the task.

**Q2. Skill or hook for a safety rule?** Hook, always: deterministic enforcement outside the model. Skills can explain the rule; hooks guarantee it.

**Q3. How do you trust a plugin?** Review skill text and scripts, pin versions, verify signatures/source, run in sandbox with least privilege, eval before rollout.

**Q4. How do you test skills?** Trigger accuracy on labelled tasks, output quality evals with/without the skill, and regression tests on updates.

**Q5. What belongs in a hook?** Blocking dangerous commands, redacting secrets, enforcing budgets/policy, audit logging — deterministic checks at lifecycle points.

## Deep dive — derivations, edge cases and decision rules

Progressive disclosure is a bet on trigger accuracy, and the bet can be priced. Suppose a harness offers $N$ skills whose index entries cost $d$ tokens each, whose full bodies average $s$ tokens, and a task genuinely needs $k$ of them. Loading everything costs $Ns$ on every task; disclosure costs $Nd + ks$ when triggering is perfect. The saving, $(N-k)s - Nd$, is large precisely when the catalogue is broad and each task is narrow. Imperfect triggering taxes both sides: a false trigger wastes $s$ tokens and may actively mislead, while a missed trigger costs whatever quality the skill would have added, which is usually the larger term. If trigger recall is $r$ and the skill's absence raises task failure probability by $\Delta$, the expected failure cost per relevant task is $(1-r)\Delta$, a quantity that should be measured on labelled tasks rather than assumed from description quality:

$$\text{disclosure cost} \approx Nd + ks + f s, \qquad \text{miss risk} = (1-r)\Delta,$$

where $f$ is the expected number of false triggers. Hooks obey different arithmetic: they run serially on the critical path, so $h$ hooks averaging $t$ milliseconds add $ht$ to every tool call, and a hook that itself calls a model converts a deterministic guard into a probabilistic, latency-bearing one — sometimes justified, never free.

Second, hypothetical example: a contract-review agent carries 80 skills averaging $s=1{,}800$ tokens with $d=45$-token index entries, and a typical matter triggers $k=3$. Full loading would cost 144k tokens per task; disclosure costs $80 \times 45 + 3 \times 1{,}800 = 9{,}000$ tokens, a sixteen-fold reduction that leaves room for the contracts themselves. Sensitivity check: let trigger recall fall to $r=0.8$ for the jurisdiction-specific skills, where absence raises the chance of a missed clause from 4% to 19%, so $\Delta=0.15$ and miss risk is $0.2 \times 0.15 = 3$ extra failures per hundred matters. At that point rewriting descriptions and adding trigger examples buys more than any token saving, and for the two highest-stakes jurisdictions, force-loading the skill regardless of trigger judgement is rational despite breaking the disclosure pattern. The same sensitivity logic caps hook budgets: ten hooks at 30 ms each add 300 ms to every call, noticeable across a forty-call matter.

Edge cases: two skills with overlapping triggers can both load and contradict each other, leaving precedence to whichever text the model happens to weight; the harness needs explicit conflict resolution or merged skills. A skill whose bundled script writes outside the workspace turns a knowledge package into an unreviewed tool, so scripts deserve tool-level permissions. Hooks that mutate arguments silently make traces lie about what the model proposed, harming debugging; log both versions. Plugin updates that change only prose can still change behaviour as surely as code changes, and a marketplace rating is not a substitute for diffing the skill text. Finally, a hook with a fail-open timeout is a guard that disables itself under load, exactly when abuse is likeliest.

Decision rules with thresholds:

- If the catalogue exceeds about 20 skills or full loading would exceed 15% of the context window, then progressive disclosure is mandatory and trigger accuracy becomes a tracked metric.
- If measured trigger recall for a high-stakes skill falls below 95% on labelled tasks, then force-load it for its task class until descriptions are fixed.
- If a rule must hold under jailbreak or model confusion, then implement it as a hook; skill text may explain it but never carries it alone.
- If total hook latency exceeds roughly 100 ms per tool call at p95, then profile and prune hooks before adding more.
- If a plugin update changes skill text, scripts, or requested permissions, then require diff review and an eval pass before rollout, pinned to the previous version until then.

### Sources

- [Claude Code skills documentation](https://code.claude.com/docs/en/skills)
- [Claude Code hooks documentation](https://code.claude.com/docs/en/hooks)

## Cheat sheet

- Skills = packaged procedures, progressively disclosed.
- Hooks = deterministic enforcement outside the model.
- Plugins = supply chain: review, pin, sandbox, eval.
- Index cheap always; full skill text only when triggered.
- Safety rules live in hooks, explanations live in skills.

Skill authoring quality shows in examples: one worked example with correct output teaches format and judgement better than pages of abstract instruction, and a short "common mistakes" section prevents the errors previous runs actually made. Treat skills as living documents fed by failure traces, reviewed on the same cadence as code.
