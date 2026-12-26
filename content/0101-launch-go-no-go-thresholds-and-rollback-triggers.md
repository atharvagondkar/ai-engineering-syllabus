---
title: Launch go/no-go thresholds and rollback triggers
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 101
---
# Launch go/no-go thresholds and rollback triggers

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Launch go/no-go thresholds are pre-agreed, measurable criteria a system must meet before release: quality metrics on eval suites, guardrail limits for safety and segments, operational budgets for latency and cost. Rollback triggers are the corresponding production rules: conditions under which a launched change is automatically or immediately reverted. Together they convert launch and incident decisions from negotiations under pressure into evidence checks defined while everyone was calm.

## Intuition

Deciding launch criteria after seeing results invites motivated reasoning: the metric that missed becomes "not the important one," the slice that regressed becomes "small anyway." Thresholds written in advance, with named owners and no-go authority, protect the team from its own deadline. Rollback triggers do the same at 2 a.m.: the on-call engineer should execute a decision already made, not convene a debate while users absorb harm.

## How it works / Formal theory

Thresholds derive from baselines, user impact, and risk. Primary quality metric: at or above baseline (or target improvement) on the launch suite with confidence interval considered, not just point estimate. Guardrails: zero tolerance for gate failures (safety, legal, PII), bounded regression per protected slice, refusal/escalation rates within bands. Operational: p95 latency, error rate, cost per request within budget. Each threshold names its measurement source, sample size, and owner.

```text
GO requires ALL of:
  primary metric >= threshold (paired eval, CI lower bound considered)
  gate cases: 0 failures | slice regressions <= slice_tolerance
  shadow/canary signals within bands | latency/cost/error budgets met
  rollback plan tested, feature flag verified, on-call briefed
ROLLBACK (automatic where feasible) if ANY of:
  gate violation rate > x | error rate > y for z minutes
  quality proxy (acceptance/escalation) breaches band sustained
  cost velocity > budget multiple | sev-1 incident attributed to change
```

Rollback mechanics matter as much as triggers: feature-flag instant revert, previous model/prompt/index versions kept deployable, data migrations reversible or backward-compatible, and a tested runbook. A rollback that has never been rehearsed is a hypothesis. Decision rights are explicit: who can call no-go, who can override a trigger, and how overrides are logged and reviewed afterwards. Overrides will happen for genuine business reasons; the system makes them deliberate and visible rather than ambient.

Threshold calibration balances two errors: launching a harmful system versus blocking a beneficial one indefinitely. Risk-tier the strictness — irreversible, high-stakes features get conservative gates and slow rollouts; low-stakes, reversible features ship faster with monitoring. Thresholds also expire: as baselines improve, yesterday's bar becomes today's floor.

## Diagram

```text
+------------------------------+
| Release candidate            |
+------------------------------+
                |
                v
+------------------------------+
| Go/no-go thresholds all met? |
+------------------------------+
                |
                v
+------------------------------+
| Launch with flags            |
+------------------------------+
                |
                v
+------------------------------+
| Rollback triggers armed      |
+------------------------------+
                |
              `-- fail / no: block, escalate, or roll back
```

## Worked example

Hypothetical: launching an AI summary in a finance app. Pre-agreed go criteria: faithfulness ≥97% on a 500-case suite with zero fabricated-number gate failures, no language slice below 92%, p95 latency under 2.5 s, cost per summary under $0.01. First candidate scores faithfulness 96.2% with two fabricated figures — no-go, despite deadline pressure, because criteria were written before results. A numeric-claim verifier is added; second candidate passes all gates and enters canary. Rollback triggers armed: fabricated-number rate in sampled production above 0.5%, error rate above 2% for 10 minutes, or cost velocity triple baseline. During canary, a data-pipeline fault spikes errors; automatic rollback fires in four minutes, users see the previous version, and the incident review credits the trigger rather than debating blame.

## Comparisons & trade-offs

| Decision style | Speed | Risk control | Failure mode |
|---|---|---|---|
| Pre-registered thresholds + gates | Medium | High | Thresholds poorly calibrated initially |
| Launch review meeting judgement | Fast | Variable | Motivated reasoning under deadline |
| Canary-only, no offline gates | Fast | Medium | Rare harms reach real users first |
| Automatic rollback triggers | Instant response | High | False triggers if bands too tight |
| Manual rollback decision | Slow | Depends on who is awake | Debate while harm continues |

## Failure modes & traps

- Thresholds negotiated after results: every miss redefined as unimportant. Write criteria before measuring the candidate.
- Point estimates without uncertainty: 90.1% versus a 90% bar on 100 cases is noise, not a pass. Consider intervals and sample sizes.
- No slice guardrails: headline passes while a language or tier regresses badly.
- Untested rollback: flag exists but flipping it breaks a migration or nobody has permissions. Rehearse it.
- Triggers without owners: alerts fire, nobody is empowered to act. Name decision rights and on-call authority.
- Permanent thresholds: bars set for launch v1 governing v5, either blocking progress or certifying mediocrity. Review per release cycle.

## Interview follow-ups

**Q1. How do you set launch thresholds?** From baseline performance, user-impact analysis, and risk tier; primary metric plus gate/slice/operational guardrails, each with source, sample size, and owner — written before candidate results.

**Q2. What makes a good rollback trigger?** Observable in production, tied to user harm, with sustained-breach windows to avoid noise, automatic execution where feasible, and a tested revert path.

**Q3. Candidate misses one threshold narrowly before a deadline. What happens?** The pre-agreed process: no-go or explicit logged override by the named owner with mitigation — not silent redefinition of the bar.

**Q4. How do thresholds differ by risk?** Irreversible/high-stakes: conservative gates, slow phased rollout, automatic rollback. Low-stakes/reversible: lighter gates, faster rollout, monitoring-led.

**Q5. How do you know thresholds are calibrated well?** Track launch outcomes: incidents that gates missed, good launches gates blocked, override frequency — and adjust bars per cycle.

## Cheat sheet

- Write go criteria before seeing candidate results; name owners and no-go authority.
- GO = primary metric + zero gate failures + slice guardrails + ops budgets + tested rollback.
- Consider confidence intervals, not point estimates alone.
- Rollback triggers: observable, harm-linked, sustained-breach windows, automatic where feasible.
- Feature-flag revert, rehearsed; overrides logged and reviewed.
- Risk-tier strictness; review thresholds as baselines improve.
