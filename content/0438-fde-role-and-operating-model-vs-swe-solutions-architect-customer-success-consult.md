---
title: FDE role and operating model vs SWE, solutions architect, customer success, consulting
group: Latest — Dec 2026 update
order: 438
---
# FDE role and operating model vs SWE, solutions architect, customer success, consulting

> L20. Forward Deployed Engineering (FDE) syllabus (2026)

## Definition

A Forward Deployed Engineer (FDE) is an engineer embedded with a customer to take frontier AI models into production inside that customer's workflows: owning discovery, problem decomposition, system design, build, evaluation, deployment, and adoption. The role originated at Palantir and is now used by frontier AI labs and AI product companies whose models need deep integration to deliver value. Success is measured by production adoption and workflow impact — hours saved, cycle time cut, revenue or risk moved — not by demos delivered or features shipped into a roadmap.

## Intuition

Frontier models are general; enterprise value is specific. The gap between "the model can summarise documents" and "claims adjusters trust and use this every day inside their case system" is filled with workflow knowledge, data plumbing, evaluation, security review, and change management. FDEs exist to close that gap at customer speed, while feeding what they learn back into the product. The role blends engineer, product manager, and consultant, but the differentiator is that the FDE writes and ships production code and stays accountable for outcomes after launch.

## How it works / Formal theory

The operating model has three loops. The customer loop: embed with users and sponsors, map workflows, scope a pilot with measurable success criteria, build and evaluate iteratively, deploy into the customer's environment, drive adoption, and expand to adjacent workflows. The product loop: convert repeated field patterns into platform features, reference implementations, and model feedback; flag where bespoke work should become product or be refused. The commercial loop: tie technical milestones to contract value — pilot success criteria, expansion triggers, renewal evidence — in partnership with account teams.

```text
FDE engagement arc:
  discover (workflow, data, constraints, measurable pain)
  -> scope pilot (non-goals, eval gates, SOW, go/no-go)
  -> build + evaluate (golden set, hardening, security review)
  -> deploy + adopt (training, champions, usage metrics)
  -> expand or hand over (runbooks, reusable assets, roadmap feedback)
success metric stack: adoption (weekly active users / eligible users),
  workflow impact (cycle time, cost per case), quality (eval + escalation rate),
  commercial (expansion, renewal) -- in that causal order
```

Staffing models vary: one FDE per strategic customer, pods pairing FDE with product/ML engineers, or a central FDE team rotating across accounts. Travel and on-site embedding are common in postings (often up to roughly half the time), because trust and workflow access are built in person. The role's tension is deliberate: customer-specific urgency versus product generality. Good FDE organisations make that tension explicit with criteria for bespoke work and a path for field learnings to change the roadmap.

## Diagram

```text
+--------------------------------------------------------------------+
| FDE role and operating model vs SWE, solutions architect, customer |
| success, consulting                                                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. FDE = embedded engineer owning discovery -> build -> eval ->    |
| deploy -> adoption                                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Three loops: customer, product feedback, commercial value       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Pilot needs measurable criteria, eval gates, non-goals, go/no-  |
| go before build                                                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Metrics stack: adoption, cycle time/cost per case,              |
| quality/escalation, expansion                                      |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: an FDE embeds with a logistics firm whose dispatchers manually re-plan routes after disruptions, taking about 50 minutes per incident across 120 incidents weekly. Discovery shows the pain is not route optimisation maths but gathering constraints scattered across email, a TMS, and spreadsheets. The pilot scopes one disruption type, with success defined as median re-plan time under 15 minutes and dispatcher acceptance above 70% within 8 weeks. The FDE builds an agent that assembles constraints, proposes re-plans with explanations, and writes back to the TMS only after dispatcher approval; evaluation uses 200 historical incidents as a golden set. Launch reaches 85% weekly adoption among eligible dispatchers and 13-minute median re-plan time. The field learning — constraint assembly, not optimisation, is the bottleneck — becomes a product feature for the next three customers. Measured this way, the engagement is a product investment with a customer attached, not consulting hours.

## Comparisons & trade-offs

| Role | Primary output | Owns code? | Success metric | Time horizon |
|---|---|---|---|---|
| Forward Deployed Engineer | Production AI in customer workflow | Yes, ships and operates | Adoption + workflow impact | Pilot to expansion |
| Software Engineer (product) | Platform/product features | Yes | Roadmap delivery, system quality | Quarters |
| Solutions Architect | Designs, proofs of concept, guidance | Sometimes prototypes | Deal technical win, architecture quality | Pre-sales cycle |
| Customer Success | Adoption, renewals, relationships | No | Retention, expansion, health scores | Contract term |
| Consultant | Recommendations, delivered projects | Varies | Billable delivery, client satisfaction | Engagement |
| ML/AI Engineer (central) | Models, evals, platform capability | Yes | Model quality, platform leverage | Quarters |

## Failure modes & traps

- **Demo-ware**: impressive prototype, no eval gates, security review, or adoption plan; dies after the steering committee.
- **Bespoke trap**: every customer request built as one-off code; the FDE becomes a contract dev shop and product learns nothing.
- **Sponsor-only discovery**: building for the executive's slide instead of the user's workflow; adoption fails quietly.
- **No measurable pilot**: success defined as "users like it"; expansion and renewal have no evidence base.
- **Heroics without handover**: system only the FDE can operate; departure equals outage.
- **Ignoring the commercial loop**: technical win that never converts to expansion because value was never quantified for buyers.

## Interview follow-ups

**Q1. How is an FDE different from a solutions architect or consultant?** The FDE owns production outcomes: discovers, builds, deploys, and drives adoption with code accountability, whereas architects design and advise and consultants deliver scoped projects without long-term product feedback duties.

**Q2. How do you measure FDE success?** Adoption among eligible users, workflow impact metrics, quality/escalation rates, then commercial expansion — in causal order, agreed before the pilot.

**Q3. When do you refuse bespoke customer work?** When it serves one customer, blocks platform leverage, or breaks eval/security standards; offer configuration, roadmap path, or a priced exception with explicit trade-offs.

**Q4. How do field learnings reach the product roadmap?** Structured feedback memos, repeated-pattern tracking across accounts, reference implementations, and direct collaboration with product/research on evals and features.

**Q5. What makes the role hard?** Ambiguity, stakeholder politics, messy data and legacy systems, deadline pressure against quality gates, and context switching across engagements.

## Deep dive — derivations, edge cases and decision rules

The FDE operating model can be priced as leverage: value created per embedded week, discounted by how much of the work generalises. For an engagement handling volume $V$ tasks weekly, saving $t$ minutes each at adoption rate $a$ and loaded labour cost $c$ per minute, gross weekly value is $V \cdot t \cdot a \cdot c$. Against it stand FDE cost and the opportunity cost of bespoke work that never becomes product. If a fraction $r$ of what is built is reusable for the next customer, the effective cost of the bespoke remainder is what the model must justify:

$$\text{net leverage} = \frac{V \cdot t \cdot a \cdot c}{\text{FDE weekly cost} + (1-r)\cdot\text{build cost amortised}}.$$

Healthy engagements show leverage well above one within a quarter and rising $r$ across engagements in the same vertical; a flat $r$ near zero signals a consultancy wearing FDE clothing, while $r$ near one with no customer-specific discovery signals a product team that should stop embedding. The role differs from adjacent functions in accountability: a solutions architect designs and hands over, customer success owns adoption of what exists, consulting sells hours against a statement of work, and a core SWE optimises for all customers at once. The FDE owns a measured outcome in one customer's production environment and feeds the generalisable residue back to product.

Second hypothetical: an FDE pair embeds with a regional insurer processing 9,000 first-notice-of-loss calls weekly. The agent drafts claim summaries and retrieves policy clauses, saving a measured 11 minutes per call at 65% adjuster adoption; at a loaded USD 0.90 per minute, gross value is about USD 58,000 weekly against roughly USD 14,000 in FDE and inference costs. Of the build, the clause-retrieval and summarisation components generalise to other insurers, while the integration with a 20-year-old claims system does not, putting $r$ near 0.6. Sensitivity: if adoption stalls at 30% because adjusters distrust clause citations, weekly value falls to about USD 27,000 and leverage halves, which is why citation quality, not model choice, becomes the FDE's critical path.

Edge cases define the role's failure modes. An FDE who becomes the customer's unpaid platform team never exits and blocks the next engagement. Success metrics chosen by the sponsor alone may reward deflection that harms end customers. Knowledge concentrated in one embedded engineer creates bus-factor risk on both sides; pairing with customer engineers and writing decision records is structural, not bureaucratic. The feedback loop to product fails when field learnings arrive as anecdotes rather than eval cases and reproducible failures. Commercial pressure to declare victory at demo time, before adoption data exists, converts the model into pre-sales theatre.

Decision rules: if measured weekly value has not exceeded fully loaded engagement cost by week eight, re-scope or exit rather than extending on narrative. If reusable fraction $r$ stays below about 0.3 across three engagements in a vertical, escalate to product leadership — the gap is a missing platform capability. If adoption is below 40% while accuracy gates pass, treat it as a workflow and trust problem, not a model problem. If the customer cannot name an owner who will run the system after exit, delay launch until they can. If an FDE has been embedded beyond two quarters without a handover plan, rotate or convert the role explicitly.

Staffing shape follows from the leverage maths: a small senior-heavy team outperforms a larger junior one in discovery-heavy work, because the scarce skill is deciding what to build inside an unfamiliar operation. Pairing each FDE with a customer engineer from week one converts handover from an event into a gradient, and the customer's engineer becomes the continuity the FDE cannot be. Internal product feedback should be scheduled like a deliverable — a written field report with eval cases and quantified gaps — or it evaporates into roadmap anecdotes. Compensation and promotion criteria must reward customer outcomes and reusable artefacts together; rewarding only billable presence manufactures the consultancy failure mode.

### Sources

- [OpenAI — what FDE means at OpenAI](https://openai.com/index/forward-deployed-engineering-means/)
- [OpenAI — forward deployed engineering for enterprise AI](https://openai.com/business/forward-deployed-engineering/)

## Cheat sheet

- FDE = embedded engineer owning discovery → build → eval → deploy → adoption; success is workflow impact.
- Three loops: customer, product feedback, commercial value.
- Pilot needs measurable criteria, eval gates, non-goals, go/no-go before build.
- Metrics stack: adoption, cycle time/cost per case, quality/escalation, expansion.
- Bespoke work needs explicit criteria; repeated patterns become product.
- Handover and reusable assets are part of the job, not an afterthought.
