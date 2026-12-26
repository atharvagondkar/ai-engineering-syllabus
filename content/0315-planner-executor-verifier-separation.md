---
title: Planner–executor–verifier separation
group: Latest — Dec 2026 update
order: 315
---
# Planner–executor–verifier separation

## Definition

Planner–executor–verifier separation splits an agent system into three roles with different jobs and, ideally, different contexts: the planner decomposes the goal into steps with explicit success criteria; the executor carries steps out with tools; the verifier independently checks results against the criteria before they are accepted. The separation exists because an agent grading its own work shares its own blind spots — the same misunderstanding that produced a wrong result will approve it.

## Intuition

Construction separates architect, builder and building inspector for a reason. The builder who poured the concrete is the worst person to certify it cured properly — not from dishonesty, but because checking your own work replays your own assumptions. An independent verifier with the blueprint and a checklist catches the missing rebar. In agent systems, "independent" means fresh context, criteria written before execution, and preferably deterministic checks wherever the domain allows.

## How it works / Formal theory

The planner emits a plan where each step carries acceptance criteria in checkable form: "refund amount equals invoice total minus shipping; policy clause cited exists." The executor works step by step, returning artifacts and evidence. The verifier — a separate model call with only the criteria, the artifact and evidence, not the executor's reasoning — returns pass/fail per criterion with reasons. Failures route back for repair with the verifier's findings, bounded by a retry budget; repeated failure escalates.

```text
plan = [(step, criteria_i)]           # criteria fixed BEFORE execution
for step: artifact = executor(step); verdict = verifier(criteria_i, artifact, evidence)
accept step iff all criteria pass; else repair (<= R retries) or escalate
false_success_rate = P(verifier passes | artifact actually wrong)
measure it: seed known-bad artifacts, count verifier approvals
```

Verifier design is the crux: deterministic checks first (schema, arithmetic, citation resolution, tests passing), model judgement only for genuinely semantic criteria, and criteria phrased so a strict checker can decide. A verifier prompt that asks "does this look good?" approves almost everything; one that checks five named criteria catches real defects.

## Diagram

```text
+--------------------------------------------------------------------+
| Planner-executor-verifier separation                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Plan with criteria first; execute                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Verifier gets criteria + artifact + evidence, not executor      |
| reasoning                                                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Deterministic checks before model judgement                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Measure false-success with seeded bad artifacts                 |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a data-migration agent moves customer records between systems. Planner criteria per batch: row count matches source, checksums of key fields match, no nulls in mandatory columns, sample of 20 records field-identical. Executor runs the migration and reports success. The verifier recomputes counts and checksums independently and finds batch 7 short by 312 rows — the executor's own report said "completed" because its query silently truncated at a page limit. False-success caught before cutover. Across a hypothetical 40 batches, the verifier rejects 3; without it, all 3 would have reached production. Cost: verifier calls add roughly 15% tokens, buying detection of the exact failure class — silent partial completion — that hurts most.

Role separation also clarifies model selection and permissions. The planner needs strong reasoning but no tool access; the executor needs tools but can often be a cheaper, faster model following a good plan; the verifier needs strictness and access to evidence stores, but must not hold write permissions that let it quietly fix — and thereby hide — defects. Granting each role only the capabilities its job requires turns an organisational pattern into a security boundary as well, limiting what a prompt-injected executor can reach and what a fooled verifier can approve into production.

## Comparisons & trade-offs

| Arrangement | Independence | Cost | Catches | Misses |
| --- | --- | --- | --- | --- |
| Executor self-check | None | Lowest | Obvious slips | Own misconceptions |
| Separate verifier model | Context-level | +10–30% tokens | Criteria violations, partial work | Shared model biases |
| Deterministic checks | Full | Engineering time | Arithmetic, schema, counts | Semantic quality |
| Human verifier | Full | Slow, expensive | Judgement calls | Scale |
| Planner=verifier, executor separate | Partial | Medium | Plan–result mismatch | Bad criteria themselves |

## Failure modes & traps

- **Verifier sees executor reasoning:** it anchors on the justification and approves; give criteria + artifact + evidence only.
- **Vague criteria:** "high quality summary" cannot fail; write criteria that can.
- **Criteria written after execution:** goalposts move to wherever the artifact landed.
- **Repair loops without budget:** executor and verifier argue forever; cap retries and escalate with both views attached.
- **Verifier as rubber stamp:** unmeasured false-success rate; seed known-bad artifacts to calibrate.
- **All-model verification:** using an LLM to check arithmetic a script could recompute exactly.

## Interview follow-ups

**Q1. Why not let the executor verify itself?** Correlated errors: the misunderstanding that caused the defect also approves it. Fresh context plus pre-written criteria breaks the correlation, measurably lowering false-success.

**Q2. What makes a good criterion?** Checkable by a strict stranger: numeric equality, existence of cited source, test suite green, field present. If it cannot fail, it is decoration.

**Q3. Same model for verifier?** Acceptable with fresh context; a different model family reduces shared bias further. Deterministic checks beat both where applicable.

**Q4. What happens on verifier rejection?** Bounded repair loop with findings fed back, then escalation to human or partial-result return — never silent acceptance after retries exhaust.

**Q5. How do you measure verifier quality?** Seed known-bad artifacts and measure catch rate; seed known-good ones and measure false-rejection. Report both before trusting the gate.

## Cheat sheet

- Plan with criteria first; execute; verify independently; repair bounded.
- Verifier gets criteria + artifact + evidence, not executor reasoning.
- Deterministic checks before model judgement.
- Measure false-success with seeded bad artifacts.
- Separation costs ~10–30% tokens; buys detection of silent partial failure.
