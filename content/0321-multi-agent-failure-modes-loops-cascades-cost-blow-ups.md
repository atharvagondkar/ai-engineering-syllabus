---
title: Multi-agent failure modes: loops, cascades, cost blow-ups
group: Latest — Dec 2026 update
order: 321
---
# Multi-agent failure modes: loops, cascades, cost blow-ups

## Definition

Multi-agent systems fail in ways single agents cannot: delegation loops where agents hand work in circles, error cascades where one agent's mistake becomes every downstream agent's premise, duplicated work where several agents unknowingly do the same subtask, and cost blow-ups where fan-out multiplies spend beyond any budget. These are system-level failures — each agent may behave locally reasonably while the ensemble burns money, time or correctness.

## Intuition

Traffic jams are not caused by one bad driver; they emerge from many reasonable drivers interacting. Likewise, agent A delegating to B, B asking C, C delegating back to A is locally polite and globally infinite. The engineering response mirrors traffic engineering: limits, signals and circuit breakers designed at system level, because no individual agent can see the jam it is part of.

## How it works / Formal theory

Catalogue the mechanisms. **Loops:** cyclic delegation or handoffs; detect via delegation-chain tracking (an agent may not delegate to an ancestor in its own chain), depth caps and repeated-state detection. **Cascades:** a wrong fact or artifact propagates because downstream agents trust upstream output; mitigate with verification at boundaries, provenance and confidence that decays across hops rather than resetting to certainty. **Duplication:** overlapping briefs; mitigate with a task registry claiming subtasks atomically. **Cost blow-ups:** exponential fan-out (each agent spawns three, depth four = 81 leaves) or retry storms; mitigate with global budgets enforced by the harness, per-node caps, backpressure (bounded queues, concurrency limits) and circuit breakers that open when error rates cross thresholds.

```text
global budget B: Σ spend(all agents) <= B, harness-enforced, hard stop
fan-out bound: branching b, depth d => leaves b^d; cap b and d explicitly
circuit breaker: if error_rate(window) > 20% -> open 60s, fail fast
loop guard: delegation chain must be acyclic; max depth e.g. 4
graceful degradation: partial results + labelled gaps, never silent hang
```

The design principle is bounded everything: steps, depth, fan-out, spend, wall-clock, retries. Unbounded parameters in a multi-agent system are not flexibility; they are unpriced options the system will eventually exercise against you.

## Diagram

```text
+--------------------------------------------------------------------+
| Multi-agent failure modes: loops, cascades, cost blow-ups          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Bound everything: depth, fan-out, steps, spend, time, retries   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Global budget harness-enforced                                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Acyclic delegation chains; subtask registry against duplication |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Confidence decays across hops                                   |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example

Hypothetical: a research system where a supervisor spawns workers that may spawn sub-workers. A worker hitting an ambiguous source spawns three sub-workers; each, finding the same ambiguity, spawns three more. Depth was uncapped: 1→3→9→27 agents, spend reaching a hypothetical ₹6,800 before an operator killed the run, producing no synthesis. Fixes applied together: max depth 2, global budget ₹500 with harness hard-stop, subtask registry preventing duplicate claims, and a rule that ambiguity returns as a question to the parent instead of spawning. Re-run: 7 agents, ₹310, completed report with the ambiguity flagged. A chaos test then injects a worker that always errors: the circuit breaker opens after 5 failures, the supervisor synthesises from remaining workers and labels the gap.

## Comparisons & trade-offs

| Failure | Detection | Primary defence | Cost of defence |
| --- | --- | --- | --- |
| Delegation loop | Chain/depth tracking | Acyclic chain, depth cap | Legit deep chains blocked |
| Error cascade | Boundary verification failures | Provenance, confidence decay, checks | Verification tokens/latency |
| Duplicated work | Task registry collisions | Atomic subtask claiming | Registry complexity |
| Cost blow-up | Spend metering vs budget | Global + per-node caps, fan-out limits | Truncated exploration |
| Retry storm | Request rate spikes | Backoff, jitter, circuit breaker | Slower recovery |
| Deadlock (agents waiting) | No-progress watchdog | Timeouts, partial-result return | Premature abandonment |

## Failure modes & traps

- **Prompt-only limits:** asking agents to "be economical" instead of harness-enforced budgets; models cannot see global spend.
- **Retry without backoff:** every agent retrying a failing tool simultaneously, converting an outage into a self-inflicted DDoS.
- **Confidence reset:** each hop treating upstream output as certain, so a guess becomes gospel by the third agent.
- **No partial-result path:** systems that can only succeed completely or hang; degradation must be designed.
- **Invisible fan-out:** sub-agent spawning not logged, so cost attribution and loop detection are impossible.
- **Testing only the happy path:** never injecting a failing, looping or slow worker before production does it for you.

## Interview follow-ups

**Q1. What is your first defence against cost blow-ups?** A harness-enforced global budget with per-node caps and fan-out/depth limits. Prompts request; harnesses enforce.

**Q2. How do you detect delegation loops?** Track the delegation chain per task; forbid delegating to an ancestor, cap depth, and watch for repeated states or subtask hashes.

**Q3. How do cascades start and how are they stopped?** One agent's wrong output becomes others' premise. Boundary verification, provenance and decaying confidence stop a guess hardening into fact.

**Q4. What does graceful degradation look like?** Circuit breaker opens, supervisor synthesises from completed work, gaps labelled, user informed — within budget, without hanging.

**Q5. How do you test these failures?** Chaos injection: a worker that loops, one that always errors, one that is slow, one that returns confident nonsense; assert budget, latency and partial-result behaviour.

## Deep dive — derivations, edge cases and decision rules

Multi-agent failures compound because each agent is both a worker and a potential source of new work. If an agent spawns on average $\mu$ further agents or retries, total work follows a branching process: finite and modest when $\mu<1$, explosive when $\mu\ge1$. Error cascades have the same shape — if one bad output induces downstream agents to produce further bad outputs with reproduction number above one, correction at the end cannot keep up. Cost blow-ups are usually branching failures wearing a billing costume, which is why caps must bind on total descendants, total tokens, and wall-clock, not only on depth or per-agent steps.

$$E[N]=\frac{1}{1-\mu}\ \ (\mu<1),\qquad C_{\text{total}}\approx c\cdot E[N],\qquad P(\text{no cascade})\approx\prod_i (1-\epsilon_i)$$

At $\mu=0.8$, expected total agents per root is 5; at $\mu=0.95$ it is 20; at $\mu=1.05$ the process does not self-terminate and only an external budget stops it. Small changes in retry or spawn propensity near one therefore have outsized cost effects, and monitoring should estimate $\mu$ live rather than count agents after the fact.

**Second hypothetical (distinct from the research-spawning example above).** A code-review system lets reviewer agents request additional specialist reviews. Initially each review spawns a follow-up with probability 0.35 and retries on tool failure with probability 0.2, giving $\mu\approx0.55$ and about 2.2 agent-runs per pull request at a hypothetical ₹140 each, or ₹308. A prompt change makes reviewers more "thorough": follow-up probability rises to 0.7 and retry to 0.25, so $\mu\approx0.95$ and expected runs jump to 20, or ₹2,800 per pull request, with latency dominated by chains of marginal reviews. Sensitivity: capping total descendants at six truncates the tail and brings expected cost to roughly ₹750 in this hypothetical, while a deduplication check that halves follow-ups on already-reviewed files restores $\mu$ near 0.6 without a hard cap. The prompt change looked like a quality improvement in isolation and was a branching-process change in system terms.

Edge cases: two agents politely wait for each other, deadlocking without consuming budget, so cost alarms stay silent; a retry storm synchronises after an outage and overwhelms a recovering tool; partial failures leave side effects (tickets created, messages sent) that a rerun duplicates; a summariser compresses away the one warning that would have stopped the cascade; and cost caps kill a run mid-transaction, leaving state worse than either completing or not starting. Observability itself can fail when logs record each agent locally but no trace joins parent to descendants.

Decision rules: if live-estimated $\mu$ exceeds 0.85, then freeze spawning and require coordinator approval for new agents. If total descendants, tokens, or wall-clock hit their caps, then stop with a partial-results report rather than silently truncating. If retries exceed two for the same tool error, then back off exponentially and mark the source unavailable. If an agent's output triggers side effects, then require idempotency keys before any retry is permitted. If cost per resolved task rises 30% week over week without quality gain, then audit spawn and retry propensities before touching model choice.

Blast-radius controls should be designed before the first incident. Give every run a global budget envelope covering tokens, tool calls, spawned agents, and side-effecting actions, enforced outside the agents themselves so a confused agent cannot negotiate with its own limit. Circuit breakers per tool and per downstream service stop retry storms from converting a partial outage into a total one. Kill switches need rehearsal: an operator should be able to halt spawning while letting in-flight work reach a safe checkpoint, and to quarantine a misbehaving agent version without stopping the whole system. If these controls have never been exercised in a game day, assume they will not work during a real cascade.

### Sources
- [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155)
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)

## Cheat sheet

- Bound everything: depth, fan-out, steps, spend, time, retries.
- Global budget harness-enforced; prompts cannot see global spend.
- Acyclic delegation chains; subtask registry against duplication.
- Confidence decays across hops; verify at boundaries.
- Circuit breakers + partial results = graceful degradation.
