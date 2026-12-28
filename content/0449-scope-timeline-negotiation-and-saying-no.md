---
title: Scope/timeline negotiation and saying no
group: Latest — Dec 2026 update
order: 449
---
# Scope/timeline negotiation and saying no

> L20. Forward Deployed Engineering (FDE) syllabus (2026)

## Definition

Scope and timeline negotiation is the FDE skill of handling requests that exceed the agreed pilot or deployment scope — new workflows, integrations, user groups, or accelerated dates — through explicit trade-off conversations and change control. Saying no is part of it, but the professional form is rarely a flat refusal: it is options with costs, sequencing proposals, and protection of quality gates under deadline pressure, documented so all parties share the same understanding.

## Intuition

Scope creep is usually enthusiasm, not malice: the pilot works, so every adjacent problem looks solvable by Friday. Each addition, however, dilutes measurement, strains data access and security review, and risks the core success criteria that justify expansion. The FDE protects the pilot's decision quality while keeping the relationship warm — by making trade-offs visible and letting sponsors choose with full information, rather than silently absorbing work until quality or timeline breaks.

## How it works / Formal theory

Anchor on the agreed SOW: scope, non-goals, success metrics, go/no-go date. For each new request, classify it: in-scope clarification, small addition (absorb if truly marginal), scope change (requires trade-off), or new phase (backlog for expansion). Cost scope changes honestly across build, data access, security review, eval design, training, and timeline — not just engineering days. Present options in a consistent frame: add and extend timeline, add and drop something else, defer to phase 2 with a committed evaluation point, or decline with rationale. Protect non-negotiables: eval gates, security controls, and approval design do not trade away for dates; instead scope or timeline moves.

```text
change-control frame per request:
  request + requester + business reason
  impact: build days, dependencies (data/security/integration), eval/training load,
          effect on success metrics and go/no-go date
  options: A) add + extend  B) add + swap out  C) phase 2 backlog  D) decline
  recommendation + decision owner + decision date; log the outcome
negotiation principle: trade scope, timeline, or resources -- never quality gates
```

Timeline pressure tactics include phased launches (cohort by cohort), scope slicing by workflow variant, and parallel-tracking dependencies. What does not work: compressing evaluation, skipping security review, or launching to all users to hit a date. Document decisions in a change log shared with sponsors; verbal agreements evaporate. Escalate through steering committee when requesters bypass agreed process, framing it as protecting their success criteria.

## Diagram

```text
+--------------------------------------------------------------------+
| Scope/timeline negotiation and saying no                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Anchor on SOW: scope, non-goals, metrics, go/no-go date         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Cost changes fully: build, data, security, eval labelling,      |
| training, timeline                                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Options frame: extend, swap, phase 2, decline - with            |
| recommendation                                                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Trade scope/timeline/resources                                  |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: mid-pilot, a sponsor asks to add two more document types and a second department before the go/no-go date, citing executive enthusiasm. The FDE costs it: new document types need data access approval (2 weeks), golden-set labelling by customer experts (1 week), and eval rework; second department doubles training and support load. Options presented: (A) add both, go/no-go moves 4 weeks; (B) add document types only, drop the planned reporting feature, date holds; (C) keep pilot as agreed, phase-2 backlog with expansion decision at go/no-go. Recommendation is C, because pilot measurement cleanliness determines the expansion business case. Sponsor chooses B for one document type. Decision logged with revised scope. In this hypothetical, the negotiation strengthened trust: the sponsor saw costs and chose, rather than discovering slippage later.

## Comparisons & trade-offs

| Response | Relationship effect | Delivery effect | Use when |
|---|---|---|---|
| Silent absorption | Warm short-term | Quality/timeline break later | Never beyond truly marginal |
| Flat refusal | Friction, escalation risk | Scope protected | Non-negotiables (safety/security) |
| Options with costs | Trust, shared ownership | Informed trade-off | Default for scope changes |
| Phase-2 backlog with date | Enthusiasm preserved | Pilot protected | Expansion-shaped requests |
| Swap (add + drop) | Neutral-positive | Date protected | Fixed deadline, flexible scope |

## Failure modes & traps

- **Yes by default**: creep accumulates until pilot metrics are unmeasurable and date slips silently.
- **Trading eval/security gates for dates**: launch risk converted into trust-destroying incident.
- **Costing build only**: data access, labelling, security, and training loads ignored in estimates.
- **Verbal agreements**: scope decisions undocumented; memories diverge at review time.
- **Negotiating with the wrong owner**: requester cannot trade timeline/budget; route to decision owner.
- **No phase-2 path**: refusal without a future home for the request reads as obstruction.

## Interview follow-ups

**Q1. Sponsor requests scope creep mid-pilot. Walk through your response.** Anchor on SOW and success criteria, cost full impact, present options (extend, swap, phase 2, decline) with recommendation, log decision with owner/date.

**Q2. Deadline is fixed and scope grows. What moves?** Scope slices, cohort phasing, or resources — never eval gates, security review, or approval design.

**Q3. How do you say no without damaging trust?** Explain the trade-off against their success criteria, offer options and a phase-2 path, and let the decision owner choose with full costs visible.

**Q4. What belongs in change control?** Request, rationale, full impact costing, options, recommendation, decision owner/date, and a shared log.

**Q5. Executive pressure to launch before gates pass?** Present risk quantified, phased-launch alternatives, and consequences; escalate through steering with options, hold non-negotiables.

## Deep dive — derivations, edge cases and decision rules

Scope negotiation is capacity arithmetic with a political wrapper. A team with velocity $v$ points per week and $w$ weeks remaining has capacity $C=vw$; any addition of $\Delta S$ points, plus its integration and evaluation overhead, either consumes buffer, displaces existing scope, or moves the date by roughly $\Delta S/v$ weeks. The triangle of scope, date and quality is not a metaphor: fixing two corners determines the third, and pretending otherwise merely chooses quality as the silent variable, which for AI systems means thinner evals and a launch that discovers its failure modes in front of users. Coordination overhead makes additions superlinear, because each new document type, department or integration multiplies the test matrix; a useful correction is to price an addition at its build cost times $1.2$ to $1.5$ when it touches shared evaluation or training surfaces.

$$\Delta T \approx \frac{\Delta S \times (1+\text{overhead})}{v}, \qquad \text{utilisation}=\frac{\text{committed scope}}{vw}$$

Utilisation above about $85\%$ leaves no absorption capacity for incidents, access delays or the customer's own review cycles, so plans at $100\%$ utilisation are not ambitious but fragile.

**Second hypothetical.** Imagine, hypothetically, a hospital pilot adding discharge-summary drafting for two departments, with six weeks to a go/no-go review, velocity of ten points a week, and fifty-two points already committed, a utilisation near $87\%$. Mid-pilot, the sponsor asks to add a third department and a second language. The build is estimated at fourteen points, but the second language needs its own labelled eval set and clinician review, adding six points of overhead, so the true addition is twenty points, or two weeks at current velocity. Sensitivity check: if velocity drops $20\%$ because clinician reviewers are pulled into winter pressures, capacity falls to forty-eight points and even the original scope no longer fits, making the addition a three-week slip. The costed options write themselves: accept the addition and move go/no-go by two weeks, drop the planned analytics dashboard worth twelve points and add only the department, or defer both to phase two with the decision criteria agreed now.

Edge cases test whether the arithmetic survives contact with organisations. Regulatory or safety scope is not negotiable in the same currency; a required audit log cannot be traded for a dashboard. The person asking may lack authority to move the date, so agreement in the room dissolves later unless the actual decision-maker signs the trade. Sunk cost distorts judgement when a half-built feature argues for its own completion despite weak pilot signal. Enthusiasm from a successful demo generates requests that feel small because the demo hid the evaluation, training and support load behind each addition. Conversely, a flat refusal without costed options teaches sponsors to route around the FDE.

Use rules that make trades explicit. If utilisation already exceeds $85\%$, then any addition must displace at least $1.2$ times its own size in existing scope or move the date in writing. If the date is externally fixed, by a board meeting or regulatory deadline, then scope is the only variable and the cut list should be agreed before it is needed. If an addition touches evaluation, training or support, then price the overhead multiplier rather than the build alone. If the requester cannot authorise the corresponding date or scope change, then escalate the decision to whoever can, with the options costed. If quality gates would be the thing compressed, then say so plainly and quantify the launch risk, because that is the trade actually being proposed.

Log every agreed trade in a decision record the sponsor has seen, including what was dropped, what date moved and what risk was accepted. Memory of corridor conversations diverges within weeks, and the record is what prevents the dropped feature from reappearing as an assumed commitment at the next steering group. It also protects the sponsor, who can show their own leadership that the change was a priced choice rather than vendor slippage discovered after the fact.

### Sources

- [OpenAI — Forward Deployed Engineer role](<https://openai.com/careers/forward-deployed-engineer-(fde)-seattle-seattle/>)
- [Palantir — Architecture Center](https://www.palantir.com/docs/foundry/architecture-center)

## Cheat sheet

- Anchor on SOW: scope, non-goals, metrics, go/no-go date.
- Cost changes fully: build, data, security, eval labelling, training, timeline.
- Options frame: extend, swap, phase 2, decline — with recommendation.
- Trade scope/timeline/resources; never eval or security gates.
- Log decisions with owners and dates; verbal scope does not exist.
- Phase-2 backlog preserves enthusiasm while protecting the pilot.
