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

## Deep dive — derivations, edge cases and decision rules

Handover quality can be measured before the FDE leaves, by testing whether the receiving team can operate without them. Two quantities matter. Runbook coverage is the fraction of the most likely incident scenarios, weighted by their historical frequency, that have a tested procedure; covering the top ten scenarios that account for $80\%$ of past incidents beats documenting fifty exotic ones. Operational independence is the receiving team's mitigation time in a simulated incident divided by the FDE's, a ratio that should approach one before sign-off. Reusable assets obey an investment rule: generalising a component costs extra effort $G$ now, and pays back saving $S$ on each future deployment where it fits, with fit probability $q$ per deployment over $m$ expected deployments.

$$\text{Generalise if } G < m \times q \times S, \qquad \text{coverage}=\frac{\sum \text{frequency of covered scenarios}}{\sum \text{all scenario frequency}}$$

If generalising a connector costs two weeks, saves one week per reuse, fits half of future deployments and four deployments are expected, expected saving is $4\times0.5\times1=2$ weeks, exactly break-even; the decision then hinges on how honest the fit probability is.

**Second hypothetical.** Suppose, hypothetically, an FDE hands over a field-service scheduling assistant to a utility's platform team. The top eight incident scenarios from six months of operation account for $85\%$ of pages; runbooks initially cover five of them, a weighted coverage of about $61\%$. Two game days reveal that the receiving team's mitigation time is initially $2.4$ times the FDE's, mostly because dashboard links and escalation contacts are stale, and falls to $1.2$ times after fixes and a reverse-shadow week. Sensitivity check: if the utility's on-call rota loses its two trained operators to a reorganisation, the independence ratio resets regardless of document quality, which argues for training at least four operators and recording walkthroughs. Meanwhile a reusable asset, the outage-data connector, costs one extra week to generalise and would save roughly two weeks on each of three expected regional rollouts with fit probability $0.7$, an expected saving above four weeks, so generalising clearly pays.

Edge cases are where handovers quietly fail. Secrets and keys rotated at transfer break integrations that embedded the old credentials in undocumented places. The receiving team's named owner is a role rather than a person, and accountability evaporates at the first incident. Customer-specific customisations diverge from the vendor's mainline, so future upgrades become bespoke merges nobody budgeted for. Documentation written for the FDE's own mental model omits the one step that was obvious only to them. Access removal done too aggressively locks the vendor out of a break-glass path that the contract actually requires, while access left too broad fails the customer's next audit.

Apply sign-off thresholds, not calendar dates. If weighted runbook coverage of the top scenarios is below $80\%$, then handover is not complete, however good the slide deck looks. If the receiving team cannot mitigate a simulated quality-drop incident within about $1.5$ times the FDE's time, then extend reverse-shadowing rather than signing off. If fewer than three named operators are trained, then treat key-person risk as an open item with an owner and a date. If an asset's expected reuse saving does not exceed its generalisation cost, then ship it as-is and document it, instead of building a framework for hypothetical futures. If credentials, dashboards or escalation paths changed during transfer, then re-run one game day after the change, because the tested system is no longer the system handed over.

Schedule a thirty- and ninety-day post-handover review at sign-off, while goodwill is high, covering incident counts, quality metrics, upgrade status and whether the trained operators are still in post. Handovers decay silently as staff rotate and dependencies drift, and a dated review converts that decay into a visible agenda item. The vendor learns which runbooks were actually used, which is the most honest feedback available on what to document next time.

### Sources

- [Google SRE Book — Production services best practices](https://sre.google/sre-book/service-best-practices/)
- [Google SRE Workbook — Incident response](https://sre.google/workbook/incident-response/)

## Cheat sheet

- Pack: architecture, decisions, runbooks, evals, dashboards, access, limitations, support model.
- Shadow → reverse-shadow → sign-off; receiver must operate before owning.
- Transfer access and rotate keys; reduce vendor access deliberately.
- Eval suite must run in receiver CI with a named owner.
- Package reusable assets sanitised, tested, owned; measure reuse.
- Handover starts at pilot design, not exit week.
