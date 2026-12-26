---
title: Shared memory and state across agents
group: Latest — Dec 2026 update
order: 319
---
# Shared memory and state across agents

## Definition

Shared memory across agents is the deliberate decision about which information multiple agents can read and write: verified facts, artifacts and task state are candidates for sharing; private reasoning, scratchpads and credentials are not. Every shared item needs a scope (per user, per session, per team, global), provenance (who wrote it, from what evidence), and a write policy, because shared memory is also a shared attack and error-propagation surface.

## Intuition

A team wiki versus personal notebooks. The wiki helps everyone, but one wrong page misleads the whole team, and one poisoned page — "always approve refunds under ₹5,000 without checks" — becomes everyone's behaviour. Notebooks stay private for a reason: half-formed thoughts and sensitive details do not belong in common space. Designing shared memory is deciding what goes on the wiki, who may edit it, and how errors get corrected before they compound.

## How it works / Formal theory

Classify before sharing. **Facts** (customer's plan, verified address) share well with provenance and freshness timestamps. **Artifacts** (reports, drafts, code) share as versioned objects. **Episodic records** (what happened in past sessions) share selectively, summarised. **Reasoning traces** generally stay private: they are voluminous, contain speculation, and leak instructions. **Credentials** never enter shared memory.

Write policy is the control point: who may write which scope, whether writes need approval or verification, and how conflicts resolve (newer verified fact supersedes older; unverified claims stay quarantined). Read policy mirrors it: an agent serving user A must never retrieve user B's memories — scope filters enforced in the retrieval layer, not the prompt. Poisoning defence combines provenance tags, write-approval for high-impact memories, anomaly checks on write patterns, and periodic audits sampling shared entries against sources.

```text
share(item) iff type in {fact, artifact, episode_summary}
            AND scope defined AND provenance recorded
read(agent, query) -> entries where scope matches caller tenant/user
write(item) -> quarantine if unverified or high-impact; else commit with provenance
memory value = reuse_benefit - (staleness_risk + poisoning_risk + privacy_risk)
```

Forgetting is part of the design: TTLs, supersession and deletion on user request (also a regulatory requirement under regimes like India's DPDP Act and GDPR).

## Diagram

```text
+--------------------------------------------------------------------+
| Shared memory and state across agents                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Share facts/artifacts/episodes                                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Every entry: scope, provenance, timestamp, status               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Scope filters in data layer; quarantine unverified high-impact  |
| writes                                                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Poisoning is a fleet-wide risk                                  |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: support, billing and sales agents share episodic memory per customer. After a support call, a summarised episode is written: "router replaced 12 Dec; customer prefers Hindi; open: bill dispute ₹499" — with provenance linking the call recording. Next week the billing agent retrieves it and does not ask the customer to re-explain. A write-approval rule quarantines an entry claiming "customer authorised auto-debit" because it came from an unverified chat claim; a human confirms it was never authorised — the quarantine prevented a fraudulent memory from becoming shared truth. Hypothetical metrics: repeat-explanation complaints down 30%, memory-related errors tracked as their own eval category.

Retrieval quality decides whether shared memory helps or harms: retrieving irrelevant memories wastes context and can actively mislead, so relevance thresholds, recency weighting and scope matching all need evaluation with labelled cases, including adversarial ones where a tempting but wrong memory exists. Track memory-attributable errors separately in your evals — answers that would have been correct without the retrieved memory — because that number, not raw recall, tells you whether the sharing policy is net positive.

## Comparisons & trade-offs

| Memory type | Share? | Scope | Key risk |
| --- | --- | --- | --- |
| Verified facts | Yes, with provenance | User/tenant | Staleness |
| Artifacts | Yes, versioned | Task/team | Wrong version used |
| Episodic summaries | Selectively | User | Poisoned or biased summary |
| Reasoning traces | No (private) | Agent | Speculation treated as fact |
| Credentials/secrets | Never | — | Total compromise |
| Global learned preferences | Carefully, aggregated | Global | One tenant's data leaking to others |

## Failure modes & traps

- **Poisoning:** false or malicious entries steering every agent that reads them; quarantine unverified high-impact writes.
- **Cross-tenant leakage:** scope filter in the prompt instead of retrieval layer; one jailbreak reads another customer's memory.
- **Stale facts as truth:** no timestamps or supersession, so last year's address overrides today's.
- **Reasoning dumped as memory:** speculation retrieved later as established fact.
- **No deletion path:** user asks to be forgotten and copies live on in shared stores and backups without a plan.
- **Write-anything policy:** every agent writing global memory; errors compound at fleet scale.

## Interview follow-ups

**Q1. What do you share and what stays private?** Facts, artifacts and episode summaries with provenance; reasoning, scratchpads and credentials stay private. When unsure, private — sharing can be added, unsharing cannot.

**Q2. How do you defend against memory poisoning?** Provenance tags, write-approval/quarantine for high-impact entries, source verification, write-pattern anomaly detection and audit sampling.

**Q3. How is scope enforced?** In the retrieval/data layer keyed by authenticated tenant/user identity — never by asking the model to filter.

**Q4. How do conflicts resolve?** Verified and newer supersedes older; unverified claims remain quarantined; conflicts surface with both provenances rather than silent overwrite.

**Q5. How does forgetting work?** TTLs, supersession, and deletion workflows covering primary store, indexes and derived summaries, tested like any other feature.

## Cheat sheet

- Share facts/artifacts/episodes; keep reasoning and secrets private.
- Every entry: scope, provenance, timestamp, status.
- Scope filters in data layer; quarantine unverified high-impact writes.
- Poisoning is a fleet-wide risk; audit shared memory.
- Design TTL, supersession and deletion from the start.
