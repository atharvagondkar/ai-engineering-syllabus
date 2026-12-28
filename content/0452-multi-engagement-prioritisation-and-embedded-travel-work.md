---
title: Multi-engagement prioritisation and embedded/travel work
group: Latest — Dec 2026 update
order: 452
---
# Multi-engagement prioritisation and embedded/travel work

> L20. Forward Deployed Engineering (FDE) syllabus (2026)

## Definition

Multi-engagement prioritisation is how an FDE allocates finite time across several customer deployments at different stages, plus embedded/travel work, without dropping quality gates or burning out. It combines portfolio management (stage, risk, value per engagement), weekly planning against milestones, context-switching discipline, and sustainable pace practices. Postings commonly involve substantial travel — often up to roughly half the time — because embedding with customers is core to the role.

## Intuition

FDE work is bursty: a launch week, an incident, and a steering committee can collide across three accounts. Without explicit prioritisation, the loudest customer wins and quiet engagements drift until they become emergencies. The discipline is treating attention as the scarce resource: allocate by milestone criticality and risk, protect deep-work blocks for building, communicate availability honestly, and keep every engagement's next milestone and blocker visible in one portfolio view.

## How it works / Formal theory

Maintain a portfolio board per engagement: stage (discovery, pilot, launch, expansion, handover), next milestone with date, top risk/blocker, sponsor health, and hours needed this week. Prioritise with a simple scoring pass: deadline criticality, value at stake (expansion, renewal, reference), risk if neglected, and unblocking leverage (one hour that frees a customer team for a week). Plan weeks around fixed points first — customer meetings, launch windows, travel — then protect build blocks; batch context switches by dedicating half/full days per engagement rather than interleaving hourly. Travel cadence is designed, not endured: cluster on-site days around workshops, launches, and relationship moments; remote for build and routine syncs; buffer recovery after heavy travel weeks.

```text
weekly allocation sketch:
  list engagements: milestone, date, risk, value, hours needed
  score ~ deadline_pressure x value_at_stake x neglect_risk
  allocate: fixed customer commitments -> critical-path work -> build blocks
            -> feedback/assets -> buffer (15-20% unallocated for incidents)
  communicate: each sponsor knows this week's focus and next milestone
context-switch cost: each switch ~30-60 min refocus; batch by half-days
sustainable pace: cap concurrent active pilots (often 2-3), travel clusters,
  no-heroics rule: escalate overload before quality gates slip
```

Escalation is part of the system: when portfolio load exceeds capacity, options are sequencing engagements, adding FDE/pod support, renegotiating milestones, or declining new scope — raised early with evidence from the portfolio board, not after a missed launch. Documentation habits (decision logs, status notes per engagement) reduce switch cost and make cover possible during leave or illness.

## Diagram

```text
+--------------------------------------------------------------------+
| Multi-engagement prioritisation and embedded/travel work           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Portfolio board: stage, next milestone/date, top risk, value,   |
| hours needed                                                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Score by deadline pressure x value x neglect risk               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Batch by half-days; context switches cost 30-60 minutes each    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Cluster travel around workshops/launches                        |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: an FDE carries three engagements — a bank pilot at week 6 with go/no-go in 2 weeks, a retailer launching to 500 users next week, and a logistics discovery starting. Weekly planning scores the retailer launch highest (fixed date, user-facing risk), bank pilot second (decision deadline, expansion value), discovery third (flexible). Allocation: retailer gets launch-day presence on-site plus two build/fix blocks; bank gets eval-gate preparation and sponsor update; discovery gets one workshop day and interview scheduling, with its deeper work sequenced after launch. Buffer absorbs a retailer integration incident without touching bank milestones. Sponsor communication sets expectations: logistics sponsor knows discovery deepens the following week and why. In this hypothetical, all three milestones hold because prioritisation was explicit and communicated, not because the FDE worked heroic hours.

## Comparisons & trade-offs

| Approach | Strength | Weakness | Fit |
|---|---|---|---|
| Portfolio board + weekly scoring | Explicit trade-offs, early escalation | Planning overhead | Default for 2+ engagements |
| Loudest-customer-first | Feels responsive | Quiet engagements become emergencies | Never sustainable |
| Fixed days per engagement | Low switch cost, predictability | Inflexible during incidents | Stable portfolios |
| Pod/team coverage | Resilience, specialisation | Coordination cost | Strategic accounts |
| Single-engagement focus | Depth, relationships | Poor leverage, key-person risk | Largest deployments |

## Failure modes & traps

- **Overcommitment**: four active pilots, all milestones slip; cap concurrency and escalate early.
- **Context-switch shredding**: hourly interleaving destroys build productivity; batch by half-days.
- **Travel without design**: scattered on-site days, exhaustion, no recovery; cluster around value moments.
- **Silent neglect**: quiet engagement drifts; portfolio board makes neglect visible weekly.
- **Heroics as strategy**: quality gates and health traded for dates; unsustainable and risky.
- **No cover documentation**: leave or illness stalls engagements; decision logs enable handover.

## Interview follow-ups

**Q1. How do you prioritise across three engagements?** Portfolio board with stage/milestone/risk/value, weekly scoring by deadline pressure and neglect risk, protected build blocks, buffer for incidents, sponsor communication.

**Q2. How do you handle travel-heavy embedding sustainably?** Cluster on-site days around workshops/launches, remote build time, recovery buffers, honest availability setting.

**Q3. Two customers have same-week launches. Response?** Escalate early with portfolio evidence: sequence, add pod support, or renegotiate one milestone with options; never silently split attention.

**Q4. How do you reduce context-switching cost?** Half/full-day batching, per-engagement notes and decision logs, consistent tooling and templates.

**Q5. Signs you are overloaded, and what then?** Milestone slippage, gate shortcuts, sponsor surprises; escalate with options before quality drops.

## Deep dive — derivations, edge cases and decision rules

Multi-engagement prioritisation needs a score that can be argued with, because the alternative is whoever shouted last. A practical weighted score combines deadline rigidity, user-facing risk, strategic value and blocking dependencies, each rated one to five, with weights reflecting what the organisation actually punishes when missed. Effective capacity then disciplines the ranking: context switching between engagements costs ramp-up time each switch, so a week split across four customers in daily fragments delivers materially less than the same hours in two deep blocks. If each switch costs $c$ hours of re-immersion and the week contains $k$ switches, usable capacity is the nominal hours minus $kc$, minus travel, minus a buffer for the incidents that embedded work guarantees.

$$\text{Score}=0.35D+0.30R+0.20V+0.15B, \qquad H_{\mathrm{eff}}=H-kc-T_{\mathrm{travel}}-H_{\mathrm{buffer}}$$

With $H=40$ hours, six switches at $45$ minutes each, five hours of travel and a $15\%$ buffer, effective build capacity is roughly $40-4.5-5-6=24.5$ hours, a number that shocks sponsors until they see their own meeting load inside it.

**Second hypothetical.** Suppose, hypothetically, an FDE carries four engagements: a pharmaceutical validation deadline in nine days, a retail launch already live, a bank discovery phase, and a manufacturer asking for an urgent demo. Scoring deadline, risk, value and blocking from one to five gives the validation $0.35(5)+0.30(4)+0.20(4)+0.15(3)=4.2$, the retail launch $3.85$, the demo $2.9$ and discovery $2.35$. The week therefore protects validation and launch, gives the demo a bounded half-day using existing assets, and moves discovery interviews to the following week with the sponsor told why. Sensitivity check: if strategic value were weighted at $0.4$ and deadline at $0.2$, the bank discovery, with high expansion value, climbs above the demo, showing that the weights encode a genuine organisational choice rather than a fact. Publishing the weights to your manager before the crunch makes that choice explicit instead of relitigating it per request.

Edge cases are human and logistical. Travel fatigue degrades judgement precisely on the launch days that need it most, and back-to-back red-eyes are a reliability risk, not a badge. Confidentiality walls between customers mean notes, code and even anecdotes cannot cross engagements, which raises switching costs beyond the calendar arithmetic. Time zones can make a reasonable portfolio impossible if two customers' critical windows overlap daily. A quiet engagement is not necessarily a healthy one; discovery phases starved for three consecutive weeks lose sponsor momentum and restart from cold. Heroics that rescue one week by borrowing buffer create a debt that the next incident collects with interest.

Apply rules before the week fills. If an engagement's score leads the next by less than about $10\%$, then protect the one with the immovable external deadline and say so to both sponsors. If planned utilisation of effective capacity exceeds $90\%$, then shed or defer something explicitly, because incidents will make the decision otherwise. If switches exceed roughly six in a week, then consolidate days per customer even at the cost of slower replies elsewhere. If travel exceeds about a third of working hours for three consecutive weeks, then renegotiate cadence or staffing before quality slips. If an engagement receives no meaningful progress for two weeks, then either re-score it honestly upward or formally pause it with the sponsor, rather than letting it decay in silence.

Review the portfolio weekly with your manager using the same scores, and record where actual hours went against the plan. Persistent gaps between scored priority and spent time reveal either hidden demands, such as a sponsor who escalates daily, or your own avoidance of an unglamorous engagement. Either diagnosis is useful, and both are invisible if prioritisation lives only in your head and is reconstructed afterwards to match whatever happened.

### Sources

- [Anthropic — Forward Deployed Engineer role](https://job-boards.greenhouse.io/anthropic/jobs/5302966008)
- [OpenAI — Forward Deployed Engineer role](<https://openai.com/careers/forward-deployed-engineer-(fde)-seattle-seattle/>)

## Cheat sheet

- Portfolio board: stage, next milestone/date, top risk, value, hours needed.
- Score by deadline pressure x value x neglect risk; allocate weekly with 15–20% buffer.
- Batch by half-days; context switches cost 30–60 minutes each.
- Cluster travel around workshops/launches; protect recovery and build blocks.
- Cap concurrent active pilots; escalate overload with options early.
- Decision logs per engagement enable cover and reduce switch cost.
