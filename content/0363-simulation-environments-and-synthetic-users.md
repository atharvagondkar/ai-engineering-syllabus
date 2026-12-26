---
title: Simulation environments and synthetic users
group: Latest — Dec 2026 update
order: 363
---
# Simulation environments and synthetic users

## Definition

Simulation-based evaluation runs an agent against a simulated world instead of real users and systems: synthetic users (LLM personas with goals, knowledge limits and behavioural quirks) converse multi-turn with the agent, while simulated tools/environments maintain state (orders, accounts, calendars) and respond to actions, including errors. The episode ends with programmatic checks on final state — was the refund issued, the booking made, the ticket resolved — plus trajectory scoring. τ-bench is the well-known exemplar: retail/airline domains, user simulators with task instructions, database state checks, and pass^k reliability reporting. Simulation makes multi-turn, stateful agent behaviour testable at scale without endangering real customers or data.

## Intuition

Single-turn evals cannot catch failures that emerge over a conversation: the agent that forgets a constraint from turn 2, confirms the wrong item at turn 5, or loops asking for information already given. Real-user testing catches these but is slow, expensive, privacy-laden and unrepeatable. A simulator trades fidelity for repeatability: the same scenario can run fifty times to measure reliability, edge personas can be summoned on demand (impatient, confused, adversarial, non-native speaker), and dangerous actions happen to fake accounts. The central question is always how much simulator behaviour diverges from real humans — conclusions are only as good as that gap is understood.

## How it works / Formal theory

Components: (1) **environment** — stateful mock backend with deterministic business rules and an API mirroring production tools; (2) **user simulator** — LLM prompted with a persona, a goal, private information it reveals gradually, and instructions to behave like a user (not help the agent); (3) **task suite** — scenarios with initial state, goal conditions and state-based success checks; (4) **runner** — alternates agent/simulator turns with step budgets, logs full traces; (5) **scoring** — final-state assertions, policy-violation checks, turn/cost efficiency, judge-scored conversation quality as a secondary signal.

Design decisions that determine validity:

```
Simulator knowledge: must NOT know agent internals or gold actions;
  reveals info only when asked, may misunderstand, may change mind (scripted)
Persona diversity:   expertise, language proficiency, patience, adversarial intent
State checks:        programmatic assertions on DB state, not judge opinion
Repeat runs:         k runs per task -> pass@k / pass^k reliability estimates
Fidelity validation: compare simulator behaviour/outcomes vs real transcripts
  on matched scenarios; report divergence, recalibrate personas
```

Known simulator pathologies: excessive cooperativeness (answering questions real users would not understand), leaking task instructions, sycophantic agreement with agent errors, and unrealistic persistence or abandonment. Mitigations include persona prompts grounded in real transcript analysis, simulator models from a different family than the agent, and human spot-checks of simulated dialogues.

## Diagram

```text
+--------------------------------------------------------------------+
| Simulation environments and synthetic users                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Stateful mock environment + persona user simulator +            |
| programmatic state checks                                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Repeat runs: pass@k (capability) vs pass^k (reliability)        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Gradual information reveal and realistic ignorance make or      |
| break fidelity                                                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Validate against real transcripts                               |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: airline rebooking agent. Suite of 120 tasks: missed connections, fare-class constraints, travelling with infants, refund-vs-voucher choices. Each task runs 4 times with varied personas. Results: pass@4 = 0.92 (succeeds at least once almost always) but pass^4 = 0.61 (succeeds every time only 61% of tasks) — reliability, not capability, is the gap. Failure clustering: agent offers flights violating a constraint stated early (context loss over long dialogues) in 18% of episodes; simulator personas who volunteer all details upfront mask this, while gradual-reveal personas expose it. Fix: structured constraint tracking in agent state. Re-run: pass^4 rises to 0.74. A human validation sample of 30 matched real chats shows similar constraint-loss failures, supporting simulator fidelity for this failure class.

## Comparisons & trade-offs

| Method | Multi-turn realism | Repeatability | Cost per episode | Risk |
|---|---|---|---|---|
| Single-turn golden set | None | High | Low | Misses emergent failures |
| Simulation (synthetic users) | Moderate | High | Moderate (LLM turns) | Simulator divergence, gaming |
| Human testers / beta users | High | Low | High | Slow, privacy, small samples |
| Production A/B | Highest | Low | Traffic + risk | Users absorb failures |

## Failure modes & traps

- **Simulator gaming:** agent learns (via prompt tuning against the suite) to exploit simulator quirks — e.g. asking leading questions the simulator always confirms. Rotate personas, hold out scenarios, validate against humans.
- **Cooperative-user illusion:** simulator supplies perfect information, so agents look better than with real users who misremember booking references. Script realistic ignorance and errors.
- **State-check gaps:** success defined only by final DB state misses policy violations en route (offered unauthorised compensation, then corrected). Add trajectory policy checks.
- **Environment drift:** mock backend rules diverge from production; agent passes simulation, fails live. Generate mocks from production schemas/rules where possible; contract-test them.
- **Judge-scored success:** letting an LLM judge decide task completion instead of state assertions imports judge bias into the headline metric.

## Interview follow-ups

**Q: How do you validate simulator fidelity?** A: Matched-scenario comparison with real transcripts: distributions of turns-to-resolution, information-reveal patterns, failure classes. Report where simulation is trusted (relative comparisons, failure discovery) versus not (absolute success-rate prediction).

**Q: Why run each task multiple times?** A: Agent stochasticity means one run measures luck; repeated runs yield pass@k capability and pass^k reliability, which drive launch decisions differently.

**Q: How do you stop the simulator helping the agent?** A: Persona instructions with private goals, no access to gold actions, penalties in simulator prompt for volunteering unasked details, and transcript audits for leakage.

**Q: Simulation vs production shadow testing?** A: Simulation first for breadth and safety; shadow/canary later for fidelity on real distribution. They answer different questions and compose in sequence.

## Cheat sheet

- Stateful mock environment + persona user simulator + programmatic state checks.
- Repeat runs: pass@k (capability) vs pass^k (reliability).
- Gradual information reveal and realistic ignorance make or break fidelity.
- Validate against real transcripts; hold out scenarios against gaming.
- Judge scores are secondary; DB-state assertions are the headline.
