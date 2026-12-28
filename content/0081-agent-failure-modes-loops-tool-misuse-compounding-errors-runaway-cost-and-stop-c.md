---
title: Agent failure modes (loops, tool misuse, compounding errors, runaway cost) and stop conditions
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 81
---
# Agent failure modes (loops, tool misuse, compounding errors, runaway cost) and stop conditions

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition

Agent failure modes are the characteristic ways a model–tool loop goes wrong over multiple steps: it loops without progress, calls tools with wrong arguments or for wrong purposes, builds later steps on earlier mistakes, or spends unbounded tokens, time, and money. Stop conditions are the externally enforced rules — step caps, budgets, progress checks, approval gates — that terminate or escalate a run regardless of what the model wants to do next. The pair belongs together: autonomy without engineered stopping is an incident waiting for a trigger.

## Intuition

A single LLM call fails once, in one place, visibly. An agent fails dynamically: a misread tool result becomes a false premise, the next three actions elaborate it, and by the time a human looks, the system has sent emails based on a hallucinated order number. Worse, the agent often reports success. Think of it as a junior employee with infinite stamina, no embarrassment, and a company card — supervision must be structural, not conversational. You do not prompt your way out of loops; you build fences.

## How it works / Formal theory

Classify failures by mechanism. Loops: repeating the same tool call with identical or near-identical arguments, oscillating between two states, or re-planning without acting. Tool misuse: wrong tool selected, malformed arguments, correct tool with semantically wrong values (right API, wrong customer id), or using a write tool when a read was intended. Compounding errors: an early mistake enters context as fact and later reasoning trusts it; with per-step accuracy p over n steps, clean-run probability falls as p^n. Runaway cost: context grows each step so later calls cost more, retries multiply calls, and parallel subagents fan out spend. Context rot compounds all of these: as history lengthens, the original goal and constraints get diluted.

```text
stop if: steps > N_max
      or tokens/cost > budget  or wall_time > T_max
      or same (tool,args) seen k times  or no state-progress in m steps
      or action risk tier >= threshold -> human approval
      or verifier(postcondition) == true -> success exit
expected cost ≈ sum over steps of (context_tokens_t * price)  # grows ~quadratically if history resends
```

Defences layer. Prevention: typed tool schemas with validation, allowlisted tools per task, least-privilege credentials, read/write tool separation. Detection: duplicate-call hashing, progress metrics (new information gained, subgoals completed), anomaly alerts on spend velocity. Containment: hard caps enforced in the harness — never ask the model to respect a budget it cannot count — plus circuit breakers, sandboxed side effects, and dry-run modes. Recovery: checkpoint state so a failed run resumes or rolls back, idempotency keys so retries do not double-apply, and escalation packets that hand a human the trajectory, not just an error string.

## Diagram

```text
+-----------------------------+
| Agent loop                  |
+-----------------------------+
               |
               v
+-----------------------------+
| Progress + budget checks    |
+-----------------------------+
               |
               v
+-----------------------------+
| Loop / misuse detected?     |
+-----------------------------+
               |
               v
+-----------------------------+
| Stop, escalate, or continue |
+-----------------------------+
               |
             `-- fail / no: block, escalate, or roll back
```

## Worked example

Hypothetical: a research agent is asked to compile competitor pricing. Without caps, it re-searches near-identical queries, opens the same pages, and each step resends a growing context; one run reaches 214 steps and a hypothetical $38 before a human notices. With fences — 40-step cap, $3 budget, duplicate query hashing, and a progress check requiring a new source or extracted price every 5 steps — the same task terminates at step 37 having spent $2.41, escalating with a partial table and a note on which competitors were missing. Task quality barely changed; cost variance collapsed. That variance, not the average, is what finance and on-call actually fear.

## Comparisons & trade-offs

| Failure | Signature in traces | Primary defence |
|---|---|---|
| Loop | Repeated (tool,args), oscillating URLs | Dedup hashing, no-progress stop |
| Tool misuse | Schema errors, wrong-entity writes | Typed schemas, validation, read/write split |
| Compounding error | Confident chain from false premise | Verify postconditions, checkpoint subgoals |
| Runaway cost | Rising tokens/step, retry storms | Hard budget in harness, circuit breaker |
| Goal drift | Actions plausible, objective forgotten | Restate goal, subgoal checklist, verifier |
| Premature stop | "Done" with postcondition false | Independent success check, not self-report |

## Failure modes & traps

- Trusting self-reported completion: the model says done because stopping is a likely token sequence, not because the task is done. Verify in the environment.
- Soft limits in the prompt: "use at most 10 searches" is a suggestion the model cannot reliably count. Enforce limits in code.
- Retry without change: identical retries of a failing call, sometimes against rate limits, turning a fault into a ban. Require changed arguments or backoff, cap attempts.
- Cost blindness: optimising per-call price while context growth makes step 30 cost ten times step 1. Track cost per completed task, including failures.
- Approval fatigue as a failure mode: gating everything trains humans to click approve, removing the fence where it matters. Gate by risk tier.
- No kill switch: if stopping a misbehaving fleet requires a deploy, you do not have a stop condition. One-click halt, tested.

## Interview follow-ups

**Q1. Your agent loops in production. First three fixes?** Duplicate (tool,args) detection, no-progress termination, and a hard step cap in the harness — then inspect traces for why the model saw no path forward, often missing tool feedback or an unreachable goal.

**Q2. How do you bound agent cost?** Per-run token/money/time budgets enforced outside the model, context summarisation to fight quadratic growth, spend-velocity alerts, and circuit breakers. Report cost per successful task, not per call.

**Q3. How do compounding errors change design?** Shorten chains, checkpoint subgoals with verified state, re-ground facts from tools instead of trusting history, and put verification where errors are cheapest to catch.

**Q4. When should an agent escalate instead of retrying?** When retries repeat without new information, when action risk exceeds its tier, when confidence signals disagree, or when budget for the subgoal is spent. Escalate with trajectory and partial results.

**Q5. What stop conditions are non-negotiable?** Step cap, budget cap, wall-clock cap, loop detection, risk-tier approval gate, and a working kill switch.

## Deep dive — derivations, edge cases and decision rules

### Why small per-step error rates become large run failure rates

Model a trajectory as $n$ consequential steps, where step $i$ is correct with probability $p_i$ conditional on everything before it. A completely clean run requires every step to be correct, so by the chain rule $P(\text{clean})=\prod_{i=1}^{n} p_i$, which reduces to $p^n$ when the $p_i$ are equal. The logarithm makes the compounding visible: $\log P(\text{clean})=n\log p$, so reliability decays exponentially in horizon, not linearly. Recovery changes the model rather than merely improving $p$: if a verifier catches a fraction $r$ of errors before they enter state, the effective per-step survival becomes $p+(1-p)r$, and checkpointing converts one $n$-step gamble into independent segments whose failures can be retried without discarding verified work. This is why inserting a cheap postcondition check after a write is often worth more than a marginal model upgrade: it raises the exponent's base at exactly the steps where errors become premises for later reasoning.

Cost compounds through a different mechanism. If each step appends $a$ tokens of tool output to a resent history starting at $c_0$ tokens, step $t$ costs roughly $c_0+at$ input tokens, and total input over $n$ steps is the arithmetic series below. Doubling the horizon therefore roughly quadruples resent-context spend once $an$ dominates $c_0$, even at a constant per-token price. Retries and parallel subagents multiply this further, and a loop is the pathological case where $n$ itself is unbounded, so no per-step price discipline can rescue the total.

$$
C_{\text{input}}(n)=\sum_{t=0}^{n-1}(c_0+at)=nc_0+a\frac{n(n-1)}{2},\qquad P(\text{clean})=\prod_{i=1}^{n}p_i
$$

### Second worked example (hypothetical sensitivity analysis)

Hypothetical: an invoice-processing agent takes 25 consequential steps. At $p=0.98$ per step, clean-run probability is $0.98^{25}\approx0.60$; at $p=0.95$ it falls to $0.28$, and at $p=0.90$ to $0.07$. Now add verification after every fifth step that catches 80% of accumulated errors and triggers a segment retry. Treating each five-step segment independently, segment success before retry at $p=0.95$ is $0.95^5\approx0.77$; with detection-and-retry the chance a segment eventually passes cleanly rises toward $0.77/(0.77+0.23\times0.2)\approx0.94$, and five such segments give roughly $0.74$ overall instead of $0.28$, at the price of extra verifier calls and occasional rework. Sensitivity to horizon is equally stark on cost: with $c_0=2{,}000$ and $a=800$ tokens, 25 steps resend about $290{,}000$ input tokens, while a 100-step loop resends about $4.16$ million — fourteen times more for four times the steps. The tail of the step distribution, not the median run, is decision-relevant.

### Edge cases and failure analysis

Duplicate-call detection has false positives: polling a job-status endpoint, paging through results, and retrying after a transient 503 all repeat a tool legitimately, so hash on arguments plus relevant state version, and exempt declared polling tools with their own interval and deadline. Oscillation evades exact hashing when the agent alternates between two pages or paraphrases the same search query; near-duplicate detection needs semantic similarity over arguments or a progress measure, such as new entities extracted per five steps. A subtler failure is the successful-looking loop: each step changes state (creating drafts, tickets, files) so progress metrics fire, yet none of the changes advance the goal, which is why progress should be defined against subgoals or postconditions rather than state churn. Budget caps also interact badly with partial side effects: stopping mid-sequence can leave a payment authorised but unrecorded, so caps must trigger a safe-abort path — finish or roll back the current atomic unit, then stop — rather than a hard kill. Finally, a verifier that shares the agent's false premise (for example, checking a total against the same misread invoice) certifies compounding errors instead of catching them; independence of the check matters as much as its existence.

### Decision rules and thresholds

Set caps from the distribution of successful trajectories, not from intuition: a step cap near the p95 of successful runs plus headroom, a cost cap derived from value per task, and a wall-clock cap from the user's latency tolerance, all enforced in the harness. Require a progress signal — subgoal completed, new verified fact, postcondition advanced — within a window sized to the task, and escalate with the full trajectory when it is absent. Treat repeated identical write calls as a hard stop after two attempts, since writes are where loops become damage, while allowing more latitude for idempotent reads. Route any action whose blast radius exceeds a pre-set tier to approval regardless of remaining budget, and make the success exit depend on an independent postcondition check, never on the model declaring itself done. Review cap-hit runs weekly: a rising rate signals a tool, prompt, or environment change, not a need for a bigger cap.

### Sources

- Anthropic, [Building effective agents](https://www.anthropic.com/research/building-effective-agents) — agent loop patterns and guardrail guidance.
- OWASP, [Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — excessive agency and related failure categories.

## Cheat sheet

- Failures: loops, tool misuse, compounding errors (p^n), runaway cost, goal drift, premature stop.
- Enforce caps in the harness, never in the prompt.
- Verify success via postconditions, not model narration.
- Detect: duplicate-call hashing, no-progress windows, spend velocity.
- Contain: budgets, circuit breakers, sandbox, idempotency, checkpoints.
- Escalate with trajectory + partial result, not a bare error.
- Kill switch: one click, tested regularly.
