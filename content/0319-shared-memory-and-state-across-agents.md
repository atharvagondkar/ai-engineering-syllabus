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

## Deep dive — derivations, edge cases and decision rules

Shared memory is a retrieval problem multiplied by a trust problem. An agent benefits only if a relevant memory is retrieved, is still true, and is permitted for this user and purpose. If retrieval recall is $R$, precision is $P$, and a fraction $\sigma$ of stored facts have gone stale, the probability that a surfaced memory actually helps is bounded by roughly $R(1-\sigma)$, while irrelevant or stale memories actively mislead because models tend to use provided context. Write policy matters as much as read policy: every low-value episode written dilutes future retrieval, so memory quality follows a signal-to-noise dynamic in which indiscriminate writing degrades the store it was meant to enrich.

$$P(\text{helpful})\lesssim R\,(1-\sigma),\qquad \sigma\approx1-e^{-\lambda a},\qquad \text{precision}=\frac{\text{relevant retrieved}}{\text{all retrieved}}$$

where $\lambda$ is the fact-change rate and $a$ memory age. Different fact classes need different half-lives: a customer's address, a stated preference, and a one-off mood should not share a retention rule. Provenance and write-time confidence let readers discount old or inferred memories instead of treating the store as ground truth.

**Second hypothetical (distinct from the support/billing/sales example above).** A tutoring system shares memory across maths, physics, and chemistry agents: misconceptions, mastered topics, and preferred explanation style. In a hypothetical term, 1,200 memories are written per student cohort; retrieval returns five memories per session with 70% precision. If 15% of mastery records are stale because the student has since learned the topic, about $5\times0.7\times0.85\approx3$ surfaced memories per session are both relevant and current, while roughly one is relevant-but-stale and prompts redundant re-teaching. Sensitivity: adding a 45-day expiry and a "superseded by later assessment" link cuts staleness to 5%, raising useful memories to about 3.3 and halving redundant re-teaching. Conversely, writing every session transcript as memory drops precision to a hypothetical 45%, and useful memories fall despite the store containing more information.

Edge cases: one user's memory leaks into another's session through a shared cache key; an inferred sensitive attribute is stored and later surfaced inappropriately; a poisoned or mistaken memory is repeatedly retrieved and reinforced because each use looks like confirmation; deletion requests remove the source record but not derived summaries or embeddings; and agents disagree about the same fact with no version order, so behaviour depends on retrieval luck. Consent scope is also an edge case — memory written for support may not be legitimate input to sales persuasion.

Decision rules: if retrieval precision on sampled sessions is below 60%, then tighten write policy and ranking before adding memory volume. If a fact class has $\lambda a>0.2$ at typical retrieval age, then expire, revalidate, or label it stale in context. If a memory lacks provenance, author, and timestamp, then do not share it across agents. If deletion cannot reach derived summaries and embeddings, then do not write that data class to shared memory. If two agents hold conflicting versions, then resolve by source authority and recency explicitly, never by retrieval order.

Write-time decisions should be auditable. For each memory, record who or what asserted it, whether it was stated, observed, or inferred, the consent scope, and the retention class, then sample writes weekly for accuracy the way one samples retrieval. Inferred memories deserve a lower default trust and, for sensitive classes, should not be written at all. Users also need a legible surface: what is remembered, why it was used in a given answer, and how to correct or delete it. Correction must propagate to summaries and embeddings, or the system will politely accept the correction and continue behaving from the old copy.

Retention schedules should be reviewed with the same seriousness as access control, because every month of unnecessary storage is a month of unnecessary exposure and retrieval noise.

### Sources
- [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442)
- [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560)

## Cheat sheet

- Share facts/artifacts/episodes; keep reasoning and secrets private.
- Every entry: scope, provenance, timestamp, status.
- Scope filters in data layer; quarantine unverified high-impact writes.
- Poisoning is a fleet-wide risk; audit shared memory.
- Design TTL, supersession and deletion from the start.
