---
title: Self-improving agents and agent skills/packaged task knowledge
group: TRACK C — AI Engineering (builder track)
order: 214
---
# Self-improving agents and agent skills/packaged task knowledge

> C12. Frontier and advanced awareness [P2/L1]

## Definition

Self-improving agents are agent systems that get better at tasks over time by accumulating experience — storing successful strategies, writing and refining their own tools/prompts, and learning from feedback — rather than remaining frozen between model releases. Agent skills are the packaging mechanism: versioned bundles of instructions, scripts, references and examples that encode how to perform a task, loaded on demand so an agent gains expertise without retraining the base model.

## Intuition

A new employee improves by keeping notes: "for refund cases, check X first; this API needs Y header." Skills are those notes, formalised and shareable; self-improvement is the habit of writing better notes after each job. The base model is general intelligence; skills are institutional memory. The risk mirrors the human case: notes can be wrong, outdated or malicious, and an employee who rewrites their own handbook unsupervised needs review.

## How it works / Formal theory

Mechanisms, from safest to most autonomous:

1. **Packaged skills:** a skill is a folder/bundle with a description (when to use it), instructions, optional scripts and reference files. The agent sees skill descriptions, loads relevant ones into context (progressive disclosure), and follows them. Skills are versioned, reviewed and tested like code; they encode procedures, domain rules, output formats and tool usage patterns.
2. **Memory accumulation:** episodic memory of past runs (what worked, what failed), semantic memory of distilled facts/preferences, retrieved at task time. Requires curation: deduplication, expiry, contradiction handling, per-user isolation.
3. **Reflection and self-critique:** after a task, the agent analyses its trajectory against outcome/feedback and proposes improvements — a new skill, an edited prompt, a helper script — for human or automated validation.
4. **Automated optimisation:** prompt/skill variants evaluated against a task suite, keeping winners (evolutionary or hill-climbing search over instructions and code). Guarded by held-out tests to prevent overfitting to the eval.
5. **Fine-tuning on trajectories:** successful runs become training data, baking skills into weights — powerful but slower, costlier and harder to roll back than text skills.

Governance is the difference between improvement and drift: proposed skill changes go through review, regression tests on a task suite, versioning with rollback, and provenance (who/what authored this, from which experiences). Security review matters because a skill is instructions the agent will follow — a poisoned skill is persistent prompt injection.

```
loop: run task -> capture trajectory + outcome
      -> reflect: propose skill/memory update
      -> validate: eval suite + review -> version & deploy or discard
```

## Diagram

```text
  agent attempts task --> [reflect: what worked / failed]
        ^                          |
        |                          v
  next run better <--- [skill library: SKILL.md packages,
                        versioned, tested, reviewed]
  self-improvement loop needs: evals before a skill ships,
  provenance, rollback -- unreviewed self-edits drift silently
```

## Worked example

Hypothetical: a data-analysis agent repeatedly fails on a company's warehouse schema — joining the wrong tables, misreading timezone conventions. Engineers package a "warehouse-analytics" skill: schema map, join patterns, timezone rules, example queries, and a validation script that checks row counts. Task success rises from 58% to 84% with no model change. Then the loop: failed runs are logged; weekly, the agent proposes skill edits (three new join patterns, one corrected rule); each proposal must pass a 120-task regression suite and human review before merging. Over a quarter, success reaches 91%, and the skill's changelog shows exactly which experience produced which rule. When a schema migration breaks two patterns, rollback to the previous skill version takes minutes — unlike a fine-tune.

## Comparisons & trade-offs

| Mechanism | Speed of improvement | Risk | Rollback |
|---|---|---|---|
| Human-authored skills | Immediate, targeted | Staleness | Version revert |
| Agent-proposed, human-reviewed skills | Fast, compounding | Review burden | Version revert |
| Memory accumulation | Continuous | Pollution, contradictions, privacy | Curate/expire entries |
| Automated prompt/skill optimisation | Fast at scale | Eval overfitting | Keep prior version |
| Fine-tuning on trajectories | Deep, durable | Cost, catastrophic drift | Redeploy old model |
| Fully autonomous self-modification | Fastest in theory | Unbounded drift/security | Hard |

## Failure modes & traps

- **Skill poisoning:** a malicious or erroneous skill persists across sessions, steering every future run; review and sign skills like code.
- **Memory pollution:** one bad experience (or injected content) stored as fact and retrieved forever; provenance and expiry required.
- **Eval overfitting:** optimisation hill-climbs the test suite while real performance stagnates; hold out tasks and rotate them.
- **Silent drift:** accumulated edits gradually change behaviour with no single reviewable step; version and diff everything.
- **Cross-user leakage:** skills/memory learned from one tenant applied to another; isolate by tenant/user.
- **Improvement theatre:** more notes, longer context, higher cost — without measured task-success gains.

## Interview follow-ups

1. **What is an agent skill?** A versioned bundle of instructions/scripts/references for a task, loaded on demand via progressive disclosure — institutional memory without retraining.
2. **How do agents improve safely?** Capture trajectories/outcomes, propose updates, validate on regression suites with review, version with rollback.
3. **Skills vs fine-tuning?** Skills are editable, auditable, instantly rollback-able text; fine-tuning bakes behaviour into weights at higher cost and slower iteration.
4. **What are the security risks?** Poisoned skills/memory as persistent injection; cross-tenant leakage; unaudited self-modification. Treat skills as code.
5. **How do you measure improvement?** Task-success rate, cost and latency on held-out suites over time, attributed to skill versions.

## Cheat sheet

- Skills = packaged, versioned task knowledge loaded on demand.
- Self-improvement loop: trajectory → reflection → proposal → validation → versioned deploy.
- Governance: review, regression tests, provenance, rollback, tenant isolation.
- Poisoned skills/memory are persistent injection — treat as code.
- Measure success-rate gains per version; beware eval overfitting.
