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

## Deep dive — derivations, edge cases and decision rules

Separation pays only when verifier errors are sufficiently independent of executor errors. Let the executor produce a wrong artefact with probability $e$, and let the verifier catch a wrong artefact with sensitivity $s$ while falsely rejecting a correct one with probability $f$. A single pass ships an undetected error with probability $e(1-s)$. Rework loops change the arithmetic: false rejects add cost, missed errors add harm, and correlated blind spots cap the benefit. If both roles share the same mistaken interpretation, $s$ conditional on that error class is near zero however impressive aggregate verifier accuracy looks. Independence is therefore a property of information and incentives — different tools, raw sources, and criteria fixed before execution — not of having two prompts.

$$P(\text{bad ship})=e(1-s),\qquad E[\text{rounds}]\approx\frac{1}{1-ef-(1-e)f},\qquad \text{value}=e\,s\,L-C_v-\frac{f}{1-f}C_r$$

Here $L$ is loss from a shipped error, $C_v$ verification cost, and $C_r$ rework cost. The verifier is worthwhile when avoided loss exceeds its direct plus false-reject cost. This also explains why verifying cheap, reversible drafts with an expensive judge can destroy value, while verifying payments, deletions, or external messages is almost always justified.

**Second hypothetical (distinct from the data-migration example above).** A contract-redlining system drafts clauses, then a verifier checks defined terms, dates, liability caps, and cross-references against the source term sheet. Suppose 18% of drafts contain a material defect, the verifier catches 85% of defects, and it falsely flags 6% of clean drafts. Undetected defects fall from 18% to $0.18\times0.15=2.7\%$. If a material defect costs a hypothetical ₹80,000 in renegotiation and delay, expected loss falls from ₹14,400 to ₹2,160 per contract; against ₹900 verification and about ₹380 expected rework, separation is clearly positive. Sensitivity: if shared misreading of the term sheet cuts conditional sensitivity to 40%, undetected defects are 10.8% and expected loss ₹8,640 — still better, but the next rupee should buy an independent source extraction, not a second similar judge. If defect rate were only 2% and loss ₹10,000, avoided loss would be about ₹170, below verification cost.

Edge cases: the planner writes acceptance criteria so vague that any output passes; the executor optimises the checklist while violating the unstated goal; the verifier sees the executor's confident rationale and anchors on it; criteria are edited after seeing output, converting verification into rationalisation; the verifier checks format because format is easy, while semantic errors pass; and infinite repair loops oscillate between two defects, each fix reintroducing the other. A subtler failure is responsibility diffusion: the executor becomes sloppier because "the verifier will catch it," raising $e$ enough to offset $s$.

Decision rules: if $e\,s\,L < 2(C_v+fC_r)$, then use deterministic checks or sampling instead of full verification. If verifier and executor share model, context, and tools, then assume conditional sensitivity is at most half the measured headline until error-class audits prove otherwise. If false rejects exceed 10% of clean work, then fix criteria precision before adding repair rounds. If two repair rounds fail the same criterion, then escalate to a human or replan; do not run a third identical loop. If the action is irreversible or externally visible, then verify before execution regardless of average cost.

Criteria design deserves the same care as model choice. Each acceptance test should name the artefact, the source of truth, the tolerance, and the failure action, so verification is reproducible rather than impressionistic. Prefer deterministic checks — schemas, totals, link resolution, unit tests — wherever the property is mechanical, reserving model judgement for genuinely semantic criteria such as tone, completeness, or argument quality. That ordering also makes audits possible: when a bad artefact ships, the team can tell whether the criterion was missing, the check was wrong, or the executor ignored a correct rejection. Without that distinction, every incident produces the same vague remedy of adding another reviewer.

### Sources
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)

## Cheat sheet

- Plan with criteria first; execute; verify independently; repair bounded.
- Verifier gets criteria + artifact + evidence, not executor reasoning.
- Deterministic checks before model judgement.
- Measure false-success with seeded bad artifacts.
- Separation costs ~10–30% tokens; buys detection of silent partial failure.
