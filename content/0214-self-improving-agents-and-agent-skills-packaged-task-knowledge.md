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

## Deep dive — derivations, edge cases and decision rules

### Improvement as a statistical claim, not a vibe

Treat a skill library as a hypothesis: version $v+1$ should raise task success probability from $p_v$ to $p_{v+1}$ on tasks drawn from the real workload distribution. The evaluation suite estimates these probabilities, and the estimate carries binomial noise. With $n$ independent tasks, the standard error of an observed success rate near $p = 0.8$ is $\sqrt{p(1-p)/n}$, which at $n = 100$ is 4 percentage points. A proposed skill edit that lifts the suite score from 80% to 84% is therefore within roughly one standard error of no change; shipping it on that evidence alone is coin-flipping with extra steps. Paired evaluation helps: running both versions on identical tasks and counting only discordant outcomes (McNemar-style) removes task-difficulty variance, so the same 4-point gain can become meaningful if it comes from many flips in one direction and few in the other. Mechanism matters as much as statistics. A skill helps through three channels: it reduces search (the agent stops rediscovering known procedures), it encodes constraints the base model would violate (naming conventions, approval rules), and it supplies verification steps that catch errors before they compound. Each channel has a cost in context tokens, and long skills dilute attention, so net benefit is an empirical curve, not a monotonic good.

A useful accounting identity keeps the loop honest:

$$
\text{net gain} = (\Delta p \cdot V) - (C_{tokens} + C_{review} + C_{regression\ risk})
$$

where $V$ is the value of one additional successful task. Edits that raise $p$ slightly while doubling context cost can easily be net negative.

### Worked numbers: when is a proposed edit worth merging?

Suppose a hypothetical support agent runs 2,000 tasks monthly, each success worth about \$6 in avoided human handling. A reflection-generated skill revision scores 83.5% versus 80.0% for the incumbent on a paired 200-task suite, with 14 tasks flipping to success and 7 flipping to failure. The point estimate implies $0.035 \times 2000 \times \$6 = \$420$ monthly gain. But the discordant split 14-to-7 is not statistically decisive, and the new skill adds 900 context tokens per run, costing perhaps \$55 monthly, plus an hour of review. Sensitivity: if the true gain is only 1 point rather than 3.5, monthly value falls to \$120, still above token cost but thin against review effort and regression risk; if the true gain is zero or negative — plausible given the noise — the edit is pure cost. The rational move is neither blind merge nor rejection, but a larger paired run or a shadow deployment on 10% of traffic with success tracked per version.

### Failure modes specific to self-editing systems

Reflection has a bias toward plausible stories: an agent may attribute failure to a missing rule when the real cause was a flaky tool, then encode a rule that harms future runs. Skills can also conflict, with two packages giving contradictory instructions and behaviour depending on load order. Memory entries retrieved by similarity may import another tenant's specifics or stale facts that outrank current documentation. Automated optimisation against a fixed suite gradually teaches to the test, especially when the optimiser can see failure details. And provenance decay — edits whose originating trajectory was deleted — makes later debugging archaeology rather than engineering.

### Decision rules

- If a proposed edit's paired-suite gain is under about 2 standard errors, then gather more evidence or shadow-deploy instead of merging outright.
- If a skill exceeds roughly 2,000 tokens, then split it or move detail into referenced files loaded on demand; measure whether trimming changes success.
- If two skills can trigger on the same task, then define precedence explicitly and add a conflict test to the suite.
- If an edit originates from a single failure, then require corroborating failures or human confirmation before it becomes a standing rule.
- If success rises but cost per successful task also rises for two consecutive versions, then freeze additions and prune the library before adding more.

### Sources

- Wang et al., Voyager: An Open-Ended Embodied Agent with Large Language Models: https://arxiv.org/abs/2305.16291
- Shinn et al., Reflexion: Language Agents with Verbal Reinforcement Learning: https://arxiv.org/abs/2303.11366

## Cheat sheet

- Skills = packaged, versioned task knowledge loaded on demand.
- Self-improvement loop: trajectory → reflection → proposal → validation → versioned deploy.
- Governance: review, regression tests, provenance, rollback, tenant isolation.
- Poisoned skills/memory are persistent injection — treat as code.
- Measure success-rate gains per version; beware eval overfitting.
