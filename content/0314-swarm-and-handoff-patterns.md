---
title: Swarm and handoff patterns
group: Latest — Dec 2026 update
order: 314
---
# Swarm and handoff patterns

## Definition

In swarm and handoff patterns, peer agents pass control of a conversation or task directly to each other. The currently active agent decides — usually by calling a transfer tool naming the next agent — that another specialist should take over, handing along shared context (conversation history, state variables). There is no central supervisor; routing emerges from agents' own decisions, and whichever agent holds control speaks to the user.

## Intuition

A good hospital reception does not chair a committee for your visit; it sends you to triage, triage sends you to radiology, radiology sends you back with results. Handoffs feel natural for conversations that change topic or expertise mid-stream: sales to support, support to billing, billing to a human. The danger is equally familiar — being bounced between departments, each asking you to repeat yourself, nobody owning your case.

## How it works / Formal theory

Each agent has its own instructions, tools and handoff targets. A handoff is typically a tool call (`transfer_to_billing(reason, summary)`) that swaps the active agent while preserving conversation state. Design variables: what context travels (full history vs summary plus structured state), whether the receiving agent sees the handoff reason, and loop control — a maximum handoff budget and detection of cycles (A→B→A→B). Ownership of the final answer belongs to the last holder, which makes accountability fuzzy unless the system logs the full handoff chain.

```text
state = {history, variables, active_agent, handoff_count}
handoff(to, reason): allowed iff to ∈ targets(active)
                     AND handoff_count < max_handoffs (e.g. 5)
                     AND (to, topic) not in recent_handoffs  # loop guard
cost ≈ Σ turns across agents; context grows unless summarised at handoff
```

Capability routing quality depends on agent descriptions and handoff criteria being crisp: overlapping scopes ("support handles refunds" and "billing handles refunds") guarantee ping-ponging. Evals should measure routing accuracy and handoffs-per-resolution, not only final answer quality.

## Diagram

```text
+--------------------------------------------------------------------+
| Swarm and handoff patterns                                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Handoff = transfer tool swaps active agent, state travels       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Crisp, non-overlapping scopes with exclusion rules prevent      |
| ping-pong                                                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Cap handoffs (e.g; 5), detect cycles, escalate to human         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Carry structured state + summary                                |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a telecom assistant with agents for sales, technical support, billing and retention. A user starts with a slow-internet complaint (support), mentions the bill doubled (handoff to billing with summary: "fibre 200 Mbps, bill ₹999→₹1,999 after promo expiry, speed issue unresolved"), then threatens to cancel (handoff to retention, which offers a plan). Three handoffs, one conversation, no repetition because structured state travelled. In testing, an early version looped billing↔retention on discount requests; adding a rule — retention owns all discount decisions, billing must not re-accept discount topics — plus a max-5-handoffs cap with human escalation ended the loop. Hypothetical metrics: median 1.4 handoffs per resolved chat, loop rate under 0.5%.

Implementation detail that separates demos from production: handoff must be a structured event, not the model merely mentioning another agent in prose. Log source, target, reason, state snapshot and timestamp for every transfer, and make the transfer tool validate that the target exists and accepts this topic before switching. That log is your debugging surface when a user reports being bounced, and your analytics surface for finding scope overlaps: pairs of agents with frequent bidirectional handoffs almost always indicate a boundary that needs redrawing rather than a prompt that needs pleading with.

## Comparisons & trade-offs

| Aspect | Swarm/handoff | Supervisor–worker | Single agent + tools |
| --- | --- | --- | --- |
| Control | Distributed, emergent | Centralised | One agent |
| Conversation fit | Excellent; topic shifts | Awkward; workers hidden | Good until prompt bloats |
| Parallelism | Poor; one holder at a time | Excellent | None |
| Accountability | Last holder; log chain | Supervisor owns output | Clear |
| Main risk | Loops, context loss | Funnel, bottleneck | Instruction overload |
| Cost driver | Context carried each turn | Worker fan-out | Long single context |

## Failure modes & traps

- **Handoff loops:** two agents each believing the other owns the topic; needs loop detection and a handoff budget.
- **Context loss:** summary-only handoffs dropping the account number or the actual complaint; carry structured state fields explicitly.
- **Repetition tax:** receiving agent re-asks answered questions, signalling to the user that nobody is listening.
- **Overlapping scopes:** fuzzy agent boundaries causing misrouting; write exclusion rules ("billing never handles discounts").
- **No owner of outcome:** conversation ends with each agent assuming another resolved it; define terminal responsibility.
- **Silent capability change:** user does not know they moved departments; a brief "connecting you to billing" preserves trust.

## Interview follow-ups

**Q1. Swarm or supervisor?** Swarm for conversational topic-shifting with one active voice; supervisor for parallelisable work with a synthesised deliverable. They compose: a supervisor can hand off to a swarm.

**Q2. What context travels on handoff?** Structured state (IDs, verified facts, open issues) plus a short summary; full history only when token budget allows and privacy permits.

**Q3. How do you prevent loops?** Max handoff count, cycle detection on (agent, topic) pairs, exclusion rules in prompts, and escalation to a human or supervisor when the budget exhausts.

**Q4. How do you eval routing?** Labelled conversations with expected agent sequences; measure routing accuracy, handoffs per resolution, loop rate and repeat-question rate.

**Q5. Who is accountable for the final answer?** The system, via the logged handoff chain; design so the last holder confirms resolution explicitly rather than the chat merely ending.

## Deep dive — derivations, edge cases and decision rules

A handoff graph is a Markov chain over agents, not merely a user-interface convenience. Let $P_{ij}$ be the probability that agent $i$ transfers to agent $j$, let $c_i$ be the expected token cost of one visit to $i$, and let $r_i$ be the probability that a visit ends the task. Expected remaining cost $E_i$ satisfies a Bellman-style recursion because a transfer buys another visit rather than a guaranteed answer. If the spectral radius of the transfer submatrix approaches one, expected visits explode even when every individual reply is short; the familiar ping-pong loop is therefore a convergence failure, not just poor manners. Context makes it worse: if each holder appends $a$ tokens and no summary is written, the $n$-th holder reads roughly $na$ history tokens, so cumulative input grows quadratically in handoffs.

$$E_i=c_i+\sum_j P_{ij}E_j,\qquad \mathbf{E}=(\mathbf{I}-\mathbf{P})^{-1}\mathbf{c},\qquad C_{\text{hist}}(n)\approx a\frac{n(n+1)}{2}$$

The inverse exists only when absorption is eventually certain. Practically, estimate $\mathbf{P}$ from logged transfers per intent, solve for expected visits, and compare agents by cost-to-resolution rather than cost-per-turn. A cheap triage agent that transfers 70% of cases can be more expensive than a pricier generalist that closes them.

**Second hypothetical (distinct from the telecom example above).** A travel-disruption swarm has flight, hotel, refund, and human-escalation agents handling 10,000 disrupted itineraries. Flight closes 55% itself, transfers 30% to hotel and 15% to refund; hotel closes 80% but returns 10% to flight when rebooking changes dates; refund closes 90% and returns 5% to flight. Solving the visit equations gives about 1.38 agent-visits per case and, at a hypothetical ₹22 average model-plus-tool cost per visit, ₹30.4 per case before human time. Sensitivity: if hotel-to-flight returns rise from 10% to 25% because date changes are not written into shared state, visits rise to roughly 1.62 and cost to ₹35.6, a 17% increase caused by one missing field. If a structured itinerary object cuts that return rate to 4%, visits fall near 1.29. The lever is state completeness, not a larger router model.

Edge cases are specific. A user changes intent mid-transfer, so the receiving agent answers the previous question. Two agents each believe the other owns refunds under a threshold. A transfer tool fires with a summary but drops consent already given, forcing re-consent. The last holder apologises for a promise made by an earlier holder that was never logged. Language or accessibility needs are treated as topic routing and the user is bounced to a specialist who lacks the original task context. Finally, an adversarial user repeatedly triggers transfers to exhaust budget or reach a more permissive agent; handoff targets are a privilege boundary, not only a routing choice.

Decision rules: if expected visits per resolved case exceed 1.6, then merge the two most mutually transferring agents or add a supervisor for that intent. If any ordered pair $A\to B\to A$ exceeds 3% of sessions, then require new evidence or a changed structured field before the return transfer is allowed. If handoff count reaches 4, then stop peer transfer and escalate with the full chain. If summary fidelity on audited fields (amounts, dates, consent, open promise) is below 98%, then pass structured state verbatim and forbid summary-only transfer. If one agent receives transfers but closes under 40%, then narrow its advertised scope before adding prompt text.

Measurement should separate routing quality from resolution quality. Log the intent at entry, every transfer with its reason code, fields carried, fields dropped, and who closed the case; then report first-agent resolution, transfers per resolution, and repeat-contact rate together. A swarm can look efficient on transfers while failing users who return tomorrow with the same problem. Reason codes also reveal taxonomy defects: if "other" exceeds roughly 10% of transfers, the agent boundaries probably do not match real demand. Finally, test handoffs adversarially with users who change topic twice, contradict earlier statements, and ask the receiving agent to ignore prior constraints, because those are precisely the paths production traffic will find.

### Sources
- [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155)
- [CAMEL: Communicative Agents for "Mind" Exploration of Large Language Model Society](https://arxiv.org/abs/2303.17760)

## Cheat sheet

- Handoff = transfer tool swaps active agent, state travels.
- Crisp, non-overlapping scopes with exclusion rules prevent ping-pong.
- Cap handoffs (e.g. 5), detect cycles, escalate to human.
- Carry structured state + summary; never make users repeat themselves.
- Eval routing accuracy and loop rate, not just final answers.
