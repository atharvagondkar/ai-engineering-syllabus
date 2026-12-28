---
title: Discovery and workflow mapping with customers
group: Latest — Dec 2026 update
order: 439
---
# Discovery and workflow mapping with customers

> L20. Forward Deployed Engineering (FDE) syllabus (2026)

## Definition

Discovery and workflow mapping is the FDE's structured investigation of how work actually happens inside a customer: stakeholder interviews, shadowing users, tracing documents and data through systems, and quantifying where time, cost, and errors concentrate. The output is a workflow map — steps, actors, systems, inputs/outputs, decision points, exception paths, and volumes — plus a ranked list of measurable pains that an AI system could plausibly relieve. It precedes scoping: you cannot scope a pilot for a workflow you have only seen in a sales deck.

## Intuition

Organisations describe their processes as designed; users execute them as survived. The designed process says claims are triaged in the case system; the survived process involves a shared spreadsheet, two email threads, and one person who knows which codes actually matter. AI built on the designed process automates a fiction. Discovery finds the real workflow, including shadow tools and exception handling, because that is where the time goes and where adoption will be won or lost.

## How it works / Formal theory

Run discovery in layers. Sponsor layer: business outcome, budget, constraints, success definition, decision rights. Manager layer: team metrics, quality standards, staffing, exception rates. User layer: shadowing and think-aloud sessions on real cases, capturing tools touched, waits, rework, and judgement calls. Data/systems layer: where inputs live, access paths, data quality, integration options, security constraints. Quantify each step: volume, handling time, wait time, error/rework rate, and cost — a simple time-and-volume table usually reveals that two steps consume most of the pain.

```text
workflow step record:
  actor | system(s) | input -> output | volume/day | touch time | wait time
  error/rework % | decision rules (explicit vs tacit) | exception paths
pain score ~ volume x touch_time x (1 + rework_rate) x strategic_weight
AI fit test per step: input availability, output verifiability, error tolerance,
  latency need, integration path, data permission
```

Interview technique matters: ask for the last specific case, not generalities ("walk me through yesterday's hardest ticket"); ask what happens when it goes wrong; ask what they check before trusting an output. Triangulate: sponsor claims versus user behaviour versus system data (ticket timestamps, queue depths). End discovery with a playback session: present the workflow map and pain ranking to users and sponsors together, and let them correct it — corrections at this stage are cheap and build ownership.

## Diagram

```text
+--------------------------------------------------------------------+
| Discovery and workflow mapping with customers                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Layers: sponsor, manager, user (shadowing), data/systems        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Record per step: actor, systems, volume, touch/wait time,       |
| rework, decision rules, exceptions                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Pain score ~ volume x touch time x (1 + rework)                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Ask about the last real case and the failure path, not          |
| generalities                                                       |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: discovery for a support-operations deployment. Sponsors believe agents spend most time drafting replies. Shadowing 12 agents over two days shows drafting is 18% of handling time; 34% is searching five systems for account context, 22% is waiting for approvals on refunds, and 15% is re-keying data between the CRM and billing tool. Ticket data confirms: median first-response time is 3.1 hours, of which queue wait is 2.2. The pain ranking flips the pilot scope from reply drafting to context assembly plus approval summarisation, with success measured as median handling time and first-response time on the pilot queue. In this hypothetical, building the originally requested drafting assistant would have optimised the smallest slice and missed the measurable win — the standard return on two days of shadowing.

## Comparisons & trade-offs

| Method | Reveals | Misses | Cost |
|---|---|---|---|
| Sponsor interviews | Outcomes, constraints, politics | Real workflow detail | Low |
| User shadowing | Actual steps, shadow tools, tacit rules | Scale/quantification | Medium (days) |
| System data analysis | Volumes, waits, error rates at scale | Why things happen | Low-medium |
| Process documentation review | Designed process, compliance needs | Lived reality | Low |
| Pilot instrumentation | True behaviour under AI assistance | Pre-pilot baseline if skipped | Built into pilot |

## Failure modes & traps

- **Deck-based discovery**: scoping from sales materials and org charts; the workflow map is fiction.
- **Only interviewing managers**: tacit rules and shadow tools stay invisible until adoption fails.
- **No quantification**: pain described in adjectives; pilot success becomes unmeasurable.
- **Ignoring exceptions**: happy path is 60% of volume; exception handling is where trust is decided.
- **Data access discovered late**: the key system needs a 3-month security review; pilot timeline collapses.
- **Playback skipped**: stakeholders first see the map in the pilot review and dispute the premise.

## Interview follow-ups

**Q1. How do you run discovery in the first two weeks?** Sponsor/manager/user interviews, shadowing on real cases, system-data quantification, workflow map with pain ranking, playback session for correction and buy-in.

**Q2. How do you find the measurable pain?** Volume x touch time x rework per step, triangulated across interviews, shadowing, and system timestamps; rank and pick where AI fit is also strong.

**Q3. Users and sponsors disagree on the problem. What then?** Present evidence (shadowing notes, data) in playback, quantify both candidate pains, and let the pilot scope test the larger measurable one with agreed metrics.

**Q4. What do you ask in user interviews?** Last specific case walkthroughs, exception handling, trust checks before using output, shadow tools, and what they would never delegate.

**Q5. What artefacts end discovery?** Workflow map, quantified pain ranking, data/systems inventory with access paths, constraints log, and pilot scope candidates with success metrics.

## Deep dive — derivations, edge cases and decision rules

Discovery is measurement under a small-sample budget, and its precision can be computed before anyone shadows a user. Estimating the share of time spent on an activity within margin $e$ at 95% confidence needs roughly

$$n \approx \frac{1.96^2\,p(1-p)}{e^2}$$

independent observations; for $p$ near 0.3 and $e=0.05$, that is about 323 timed observations, far more than two days of shadowing usually yields — which is why qualitative shadowing must be triangulated with system logs that already count queue waits, touches and rework. Agreement between two observers coding the same workflow should be checked with Cohen's kappa, $\kappa=(p_o-p_e)/(1-p_e)$; below about 0.6 the activity taxonomy itself is ambiguous and time shares built on it are fiction. The economic filter is equally explicit: an activity is worth automating only if volume times minutes times error cost exceeds build and change-management cost, and the binding constraint is often approval latency rather than task time, which no model accelerates.

Second hypothetical: discovery at a procurement team whose leaders believe buyers spend most time drafting purchase orders. Logging 410 timed observations across three weeks, corroborated by ERP timestamps, shows drafting at 14% of cycle time, while chasing supplier confirmations takes 31%, resolving invoice mismatches 24%, and waiting on budget approvals 19% of elapsed time. The pilot therefore targets confirmation chasing and mismatch explanation, with success measured as purchase-order cycle time rather than drafting speed. Sensitivity: if the observation sample had covered only month-end week, mismatch share would read near 38% and the team would over-build for a seasonal peak; stratifying observations across the calendar cycle protects the estimate. If kappa between the two observers coding mismatch subtypes is only 0.45, the taxonomy is merged before any sizing claim is made.

Edge cases are social as much as statistical. Users perform differently while shadowed, and senior operators' shortcuts may be policy violations the agent must not learn. Sponsors describe the official process; the real process lives in spreadsheets and chat threads that discovery must surface without shaming their owners. Pain expressed loudest in interviews is often low-volume, while high-volume drudgery is normalised and unreported. Data access promised in kickoff may take weeks of security review, so discovery should sequence work that needs no production data first. Finally, a workflow map without exception paths is a demo script: the 15% of cases that break the happy path usually carry most of the cost and risk.

Decision rules: if timed observations number under about 100, report shares as ranges and lean on system logs before committing scope. If observer kappa is below 0.6, fix the taxonomy and re-code rather than averaging disagreements. If waiting time exceeds hands-on time, target the approval or handoff design before automating the task itself. If an activity's volume-times-minutes product cannot repay build cost within two quarters, deprioritise it however painful interviews say it is. If exception cases exceed roughly a fifth of volume, map them as first-class paths in the pilot design.

Interview technique affects measurement quality: asking operators to walk through the last concrete case, rather than describing the process in general, surfaces exceptions and workarounds that abstract questions miss. Artefact collection — screenshots, spreadsheets, ticket exports — anchors the workflow map in evidence that sponsors cannot reinterpret later. Discovery should also inventory decision rights: who may approve, override or stop the process, because an agent design that ignores those rights will be routed around. A short written playback to operators, correcting the map before sponsors see it, both improves accuracy and builds the trust the pilot will later spend. The deliverable is not a diagram but a ranked, costed list of intervention points with the evidence behind each.

### Sources

- [OpenAI — forward deployed engineering for enterprise AI](https://openai.com/business/forward-deployed-engineering/)
- [Anthropic — building effective agents](https://www.anthropic.com/engineering/building-effective-agents)

## Cheat sheet

- Layers: sponsor, manager, user (shadowing), data/systems; triangulate claims against data.
- Record per step: actor, systems, volume, touch/wait time, rework, decision rules, exceptions.
- Pain score ~ volume x touch time x (1 + rework); check AI fit per step.
- Ask about the last real case and the failure path, not generalities.
- Playback the map for correction before scoping.
- Discovery output feeds pilot scope, eval design, and success metrics.
