---
title: Adoption and change management
group: Latest — Dec 2026 update
order: 447
---
# Adoption and change management

> L20. Forward Deployed Engineering (FDE) syllabus (2026)

## Definition

Adoption and change management is the work of getting eligible users to actually use a deployed AI system in their real workflow, repeatedly, instead of reverting to prior habits or shadow processes. Mechanisms include champion users, role-based training, workflow redesign (removing old steps, not just adding a tool), in-product guidance, feedback loops, and adoption measurement: weekly active users over eligible users, task completion through the system, and impact metrics per cohort. For FDEs, adoption is where pilot value is realised or quietly lost.

## Intuition

Users do not resist AI in the abstract; they resist extra work, loss of control, and tools that fail in front of customers. If the agent adds a step without removing one, if its errors are harder to catch than doing the task manually, or if using it signals replaceability, rational users route around it. Adoption design therefore starts from user incentives and workflow economics: make the new path faster, safer, and visibly credited, and make the old path unnecessary rather than forbidden.

## How it works / Formal theory

Segment users by role, volume, and influence; recruit champions — respected practitioners, not only enthusiasts — who co-design, pilot first, and teach peers. Redesign the workflow so AI output lands where work already happens (inside the CRM/case system, not a separate portal), approvals are one click, and manual steps are retired on a published schedule. Training is role-based and case-based: 45 minutes on real examples including failure modes and escalation, plus office hours during rollout. Feedback loops are visible: users report bad outputs in-product, see fixes ship, and learn the system's boundaries. Measure adoption as a funnel: eligible → aware/trained → tried → weekly active → workflow-integrated (majority of eligible tasks through the system), segmented by team to find pockets of resistance and their causes.

```text
adoption rate        = weekly_active_users / eligible_users
workflow penetration = tasks_via_system / eligible_tasks
impact per cohort    = baseline_cycle_time - current_cycle_time (adopters vs not)
resistance diagnosis: extra steps? error recovery cost? trust? incentives?
                      access/training gaps? manager signals?
intervention ladder: fix workflow friction -> champion support -> training
                     -> manager reinforcement -> retire old path (last, with notice)
```

Manager alignment matters: if team leads still ask for the old spreadsheet, the spreadsheet wins. Agree with managers which reports and rituals move to the new system, and report adoption and impact in their existing operating reviews. Handling resistance means diagnosing before persuading: shadow processes usually encode a real requirement the system misses.

## Diagram

```text
+--------------------------------------------------------------------+
| Adoption and change management                                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Adoption = weekly active/eligible                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Embed in the workflow; remove steps, do not add a portal        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Champions: respected practitioners, co-design, teach peers      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Training: role-based, real cases, failure modes and escalation  |
| included                                                           |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a contract-review assistant launches to 200 legal-operations staff; week-two adoption is 31% despite strong eval scores. Diagnosis via funnel segmentation and user interviews finds three causes: the tool lives in a separate portal (extra login and copy-paste), reviewers cannot see citations inline so verification takes as long as manual review, and two team leads still require the old checklist spreadsheet. Fixes: embed the assistant in the document system with inline citations, one-click accept/edit, champions run 30-minute case clinics per team, and leads agree the spreadsheet retires once penetration passes 70% for two consecutive weeks. Adoption reaches 74% by week eight, median review time falls 38%, and the spreadsheet retires on schedule. In this hypothetical, no model improvement was needed; workflow integration and manager alignment were the adoption levers.

## Comparisons & trade-offs

| Lever | Effect | Cost/risk | Notes |
|---|---|---|---|
| Workflow embedding | Removes extra steps | Integration effort | Highest-impact lever |
| Champion programme | Peer trust, local support | Champion time | Recruit respected practitioners |
| Role-based training | Competence, boundary awareness | Scheduling | Real cases, failure modes included |
| Manager alignment | Rituals/reports move | Political effort | Without it, old path wins |
| Feedback loop visibility | Trust through responsiveness | Triage capacity | Ship fixes visibly |
| Mandating use | Fast nominal adoption | Shadow processes, resentment | Last resort, with old path retired |

## Failure modes & traps

- **Tool beside the workflow**: separate portal, copy-paste tax; users revert under time pressure.
- **Training as feature tour**: no real cases, no failure modes; first error destroys trust.
- **Champions chosen for enthusiasm**: peers discount them; choose respected sceptics won over by evidence.
- **Adoption unmeasured by cohort**: averages hide teams at 0% and their fixable causes.
- **Old path never retired**: dual running forever; impact metrics diluted, costs doubled.
- **Resistance treated as ignorance**: shadow process encodes a missed requirement; diagnose first.

## Interview follow-ups

**Q1. Design an adoption plan for a pilot expansion.** Segment users, recruit champions, embed in workflow, role-based case training, manager alignment on rituals, funnel measurement by cohort, scheduled retirement of old path.

**Q2. Adoption stalls at 30%. Diagnose.** Funnel segmentation, user interviews, friction audit (extra steps, verification cost), manager signals, trust incidents; fix workflow before persuading.

**Q3. How do you measure adoption properly?** Weekly active/eligible, workflow penetration of eligible tasks, impact per cohort — not logins or licences.

**Q4. When do you mandate use?** After friction is fixed and value proven, with notice and old-path retirement; mandates before that breed shadow processes.

**Q5. What makes champions effective?** Practitioner credibility, early involvement in design, time allocated to teach, and a direct feedback channel that visibly ships fixes.

## Cheat sheet

- Adoption = weekly active/eligible; penetration = tasks via system/eligible tasks.
- Embed in the workflow; remove steps, do not add a portal.
- Champions: respected practitioners, co-design, teach peers.
- Training: role-based, real cases, failure modes and escalation included.
- Managers move rituals/reports; old path retires on a published trigger.
- Diagnose resistance as information before treating it as opposition.
