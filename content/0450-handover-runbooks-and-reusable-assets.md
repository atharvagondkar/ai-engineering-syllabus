---
title: Handover, runbooks and reusable assets
group: Latest — Dec 2026 update
order: 450
---
# Handover, runbooks and reusable assets

> L20. Forward Deployed Engineering (FDE) syllabus (2026)

## Definition

Handover is the structured transfer of a deployed AI system from the FDE to the customer's team or the vendor's platform/steady-state team: runbooks, architecture and decision records, eval suites, dashboards, access and ownership transfer, training, and a defined support model. Reusable assets are the by-products packaged for the next engagement: reference implementations, prompt/tool libraries, integration connectors, eval templates, and deployment patterns. Handover quality decides whether a successful pilot becomes a durable system or decays when its builder leaves.

## Intuition

Every FDE engagement ends — expansion, rotation, or completion — and the system's value must survive that ending. Knowledge concentrated in one person's head is an operational risk customers can smell; it also traps the FDE in perpetual support for old engagements. A disciplined handover converts tacit knowledge into artefacts and trained owners, and converts one-off build effort into reusable assets that make the next deployment faster. Both directions compound.

## How it works / Formal theory

Handover pack contents: architecture diagram and data-flow map; decision log (why this model, thresholds, approval design); runbooks for common incidents (quality drop, integration outage, cost spike, access requests); eval suite with golden set ownership and refresh cadence; dashboards/alerts inventory with thresholds and rationale; access matrix (who owns which accounts, keys, and approvals) with transfer checklist; known limitations and backlog with priorities; support model (tiers, hours, escalation, SLAs) and commercial/renewal dates. Process: shadow period where the receiving team operates with FDE backup, reverse-shadow where they lead incidents and releases, then formal sign-off against a checklist. Training is role-based for operators, admins, and user champions, with recorded sessions and office hours tapering over weeks.

```text
handover readiness checklist:
  [ ] runbooks tested by receiver on a simulated incident
  [ ] eval suite runs in receiver's CI; golden set owner named
  [ ] dashboards/alerts owned; thresholds documented with rationale
  [ ] access transferred: accounts, keys rotated, vendor access removed/reduced
  [ ] decision log + known limitations + prioritised backlog delivered
  [ ] support model and escalation paths agreed and staffed
  [ ] shadow -> reverse-shadow -> sign-off dates met
reusable asset test: would this save the next FDE a week? package it with
  README, config surface, eval examples, and known limitations
```

Reusable assets need curation: generalise customer-specific code behind configuration, strip customer data and secrets, add tests and eval examples, and publish to an internal catalogue with owners. Prompt libraries and tool contracts version like code. The metric is reuse: how often assets are adopted and how much deployment time they save.

## Diagram

```text
+--------------------------------------------------------------------+
| Handover, runbooks and reusable assets                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Pack: architecture, decisions, runbooks, evals, dashboards,     |
| access, limitations, support model                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Shadow -> reverse-shadow -> sign-off                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Transfer access and rotate keys                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Eval suite must run in receiver CI with a named owner           |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: after expansion, an FDE hands a claims agent to the customer's platform team over four weeks. Week 1–2: pack assembly and operator training; the receiving team runs a simulated quality-drop incident from the runbook, finding two stale dashboard links fixed immediately. Week 3: reverse-shadow — customer team ships a prompt change through eval gates and canary while the FDE observes. Week 4: access transfer with key rotation, vendor break-glass access documented, sign-off against the checklist. Reusable assets extracted: the document-ingestion connector, approval-gate tool pattern, and eval template, each packaged with configuration and tests. In this hypothetical, the next insurance deployment reuses all three and reaches pilot launch three weeks faster; the original system runs two quarters without FDE intervention beyond quarterly reviews.

## Comparisons & trade-offs

| Handover element | Weak version | Strong version |
|---|---|---|
| Documentation | Wiki dump at exit | Pack built during engagement, tested |
| Runbooks | Written, untested | Receiver-executed in simulation |
| Evals | Files transferred | Running in receiver CI, owner named |
| Access | Shared accounts persist | Transferred, keys rotated, vendor access reduced |
| Training | One presentation | Role-based, shadow + reverse-shadow |
| Reuse | Code copied ad hoc | Curated assets with owners and metrics |

## Failure modes & traps

- **Exit-week documentation**: pack assembled from memory under time pressure; gaps surface in first incident.
- **Access never transferred**: vendor retains broad access; security finding and dependency.
- **Eval suite orphaned**: golden set stale, gates bypassed; quality decays silently.
- **No reverse-shadow**: receiver never operated the system before owning it.
- **Assets with customer data/secrets**: reuse package leaks; sanitise and review before publishing.
- **Support model undefined**: users keep calling the FDE; boundaries never form.

## Interview follow-ups

**Q1. What is in a handover pack for a deployed agent?** Architecture/data flows, decision log, tested runbooks, eval suite with owner, dashboards/alerts, access matrix, limitations/backlog, support model — verified by shadow and reverse-shadow.

**Q2. How do you know handover succeeded?** Receiver ships a change and handles a simulated incident unaided; sign-off checklist complete; system runs a quarter without builder intervention.

**Q3. How do you create reusable assets from bespoke work?** Generalise behind configuration, strip customer specifics, add tests/evals/README, publish with owner, track reuse.

**Q4. Customer team lacks AI skills for ownership. Options?** Training plan, phased transfer, vendor steady-state support tier, simplified operations surface; do not hand over into a vacuum.

**Q5. When do you start handover?** At pilot design: documentation, runbooks, and asset packaging are engagement habits, not exit tasks.

## Cheat sheet

- Pack: architecture, decisions, runbooks, evals, dashboards, access, limitations, support model.
- Shadow → reverse-shadow → sign-off; receiver must operate before owning.
- Transfer access and rotate keys; reduce vendor access deliberately.
- Eval suite must run in receiver CI with a named owner.
- Package reusable assets sanitised, tested, owned; measure reuse.
- Handover starts at pilot design, not exit week.
