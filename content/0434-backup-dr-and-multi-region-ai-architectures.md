---
title: Backup, DR and multi-region AI architectures
group: Latest — Dec 2026 update
order: 434
---
# Backup, DR and multi-region AI architectures

> L19. Cloud deployment II: AI platforms, IaC, CI/CD, FinOps & vLLM on cloud (2026)

## Definition

Backup, disaster recovery (DR), and multi-region architecture define how an AI system survives failures from a single availability zone to a full region loss. Key parameters are RPO (recovery point objective: maximum data loss, in time) and RTO (recovery time objective: maximum downtime). For AI systems the assets to protect go beyond databases: vector indexes and their source documents, agent state and memory, prompts and eval datasets, model artefacts and fine-tunes, secrets/keys, and the IaC that rebuilds everything. Strategies range from backup-and-restore and pilot-light to warm standby and active-active multi-region.

## Intuition

A region outage during an agent run is not like a web server dying: in-flight tasks hold state, tool calls may have partially executed, and users expect the agent to resume, not restart from zero. DR design therefore splits into data (what must not be lost), compute (where work resumes), and in-flight execution (how partial side effects are reconciled). The cheapest correct answer is usually asymmetric: strong protection for irreplaceable data (documents, state, prompts), fast rebuild for derivable assets (indexes can be re-embedded, at a price), and idempotent design so resumed work does not double-execute.

## How it works / Formal theory

Classify assets by rebuild cost. Source documents and databases: replicate or back up cross-region with RPO in minutes. Vector indexes: either replicate (managed search cross-region features vary) or rebuild from source documents — rebuild time equals re-embedding throughput, which for tens of millions of chunks can be hours and real money, often justifying index snapshots/replication. Agent state: checkpoint to a replicated store so sessions resume in the failover region; tool side effects need idempotency keys so replay is safe. Model endpoints: managed APIs fail over by routing to another region's deployment (subject to model availability and residency); self-hosted models need GPU capacity in the DR region, which is the expensive part — pilot-light keeps minimal GPU footprint and scales on failover, accepting capacity-availability risk. Prompts, evals, and IaC live in Git, replicated by nature; secrets/keys need cross-region replication with residency-aware key placement.

```text
RPO = max acceptable data loss (time);  RTO = max acceptable downtime
rebuild_time_index = chunks / embedding_throughput_per_second  (+ index build time)
DR cost tiers: backup-restore < pilot-light < warm standby < active-active
failover decision: automated for AZ loss; human-confirmed for region loss
                   (split-brain risk if the "dead" region is merely partitioned)
game day metric: measured RTO/RPO in drill vs objectives; gap = backlog
```

Active-active multi-region adds data-consistency complexity: multi-region writes for agent state (DynamoDB global tables, Cosmos multi-region, Spanner-class systems) with conflict resolution, and routing that keeps a user's session in one region. Many teams choose active-passive with tested promotion instead. Residency constraints bound failover geography: the DR region must be inside the same legal boundary as the primary.

## Diagram

```text
+--------------------------------------------------------------------+
| Backup, DR and multi-region AI architectures                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. RPO = data loss budget; RTO = downtime budget                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Protect: documents, databases, vector index (snapshot vs re-    |
| embed math), agent state, prompts/evals (Git), keys                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Idempotency keys make resumed agent work safe                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. DR region must satisfy residency and actually serve your models |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a document-intelligence platform runs primary in one region with RPO 15 minutes and RTO 2 hours. Documents replicate cross-region continuously (RPO ~1 minute in practice); the vector index (24 million chunks) snapshots every 6 hours to the DR region because full re-embedding at a hypothetical 8,000 chunks/second would take about 50 minutes plus index build — acceptable within RTO but snapshot restore is faster and cheaper. Agent state checkpoints replicate with the database; in-flight jobs requeue on failover with idempotency keys preventing duplicate downstream writes. Model access fails over to the same managed model in the DR region, verified quarterly because catalogue availability changes. Pilot-light GPU capacity (for a self-hosted reranker) scales from 2 to 16 nodes on failover, with the capacity risk explicitly accepted and mitigated by a small reservation. A game day kills the primary region in staging: measured RTO is 74 minutes, inside objective, but DNS TTLs and a forgotten queue configuration add 20 avoidable minutes — exactly the class of finding drills exist to produce.

## Comparisons & trade-offs

| Strategy | RTO | RPO | Cost | Complexity | Fit |
|---|---|---|---|---|---|
| Backup & restore | Hours | Backup interval | Lowest | Low | Internal tools, derivable data |
| Pilot-light | Tens of minutes–hours | Minutes (replication) | Low-medium | Medium | Most production AI systems |
| Warm standby | Minutes | Seconds-minutes | Medium-high | Medium-high | Customer-facing, strict SLO |
| Active-active | Near zero | Near zero | Highest | Highest (consistency) | Global, revenue-critical |
| Multi-AZ only | Minutes (AZ loss) | Near zero | Low | Low | Baseline; no region protection |

## Failure modes & traps

- **Untested backups**: restore never rehearsed; the first real restore discovers corruption, missing keys, or 9-hour timelines.
- **Index forgotten**: documents backed up but vector index rebuild time exceeds RTO; snapshot or replicate the index.
- **Failover breaks residency**: DR region outside the legal boundary; compliance breach during an incident.
- **Model unavailable in DR region**: catalogue differs; failover design assumes a model that is not served there.
- **Split-brain promotion**: partitioned primary keeps accepting writes while secondary promotes; fencing and human confirmation for region failover.
- **GPU capacity assumed**: pilot-light scale-up fails because the DR region has no spare GPUs that day; reserve a floor.

## Interview follow-ups

**Q1. Design DR for a RAG + agent platform.** Replicate documents/state with minute-level RPO, snapshot or replicate the index, checkpoint agent state with idempotent replay, fail model routing to a verified in-boundary region, pilot-light GPU, and drill quarterly.

**Q2. RPO/RTO — how do you choose values?** From business impact per hour of downtime/data loss, then pick the cheapest strategy tier meeting them; do not default to active-active.

**Q3. Rebuild or replicate the vector index?** Compare re-embedding time/cost against snapshot/replication cost and RTO; large corpora usually justify snapshots.

**Q4. What happens to in-flight agent runs on region loss?** State checkpoints resume sessions in the DR region; idempotency keys make tool replay safe; users see delay, not duplicated side effects.

**Q5. Why human-confirm region failover?** To avoid split-brain when the primary is partitioned rather than dead; automate AZ failover, confirm region promotion.

## Deep dive — derivations, edge cases and decision rules

Recovery objectives become concrete when expressed as data-loss windows and catch-up dynamics. If a system accepts $w$ writes per minute and replication lags by $L$ minutes at failure, expected lost writes are $wL$; the RPO is simply the largest $L$ you contractually tolerate. Catch-up after a partition or restore obeys a queueing identity: a backlog $B$ accumulated while inbound rate exceeded outbound rate drains at the difference of rates, so

$$T_{\text{catch-up}} = \frac{B}{r_{\text{out}} - r_{\text{in}}}, \qquad B = \int (r_{\text{in}} - r_{\text{out}})^{+} dt,$$

which diverges as $r_{\text{out}}$ approaches $r_{\text{in}}$ — a replica provisioned at exactly production throughput never catches up. The same arithmetic sizes index rebuilds: re-embedding $N$ chunks at throughput $r$ takes $N/r$ before index construction, and if that exceeds the RTO budget, snapshots or continuous index replication are mandatory rather than optional. Availability compounds similarly: two regions each at 99.9% with independent failures and perfect failover give roughly $1-(0.001)^2$, but correlated failure modes — a bad deploy pushed globally, a shared identity provider, a poisoned dataset replicated faithfully — dominate the real figure, so multi-region maths must discount for common-cause probability.

Second hypothetical: a claims-intake agent writes 800 records per minute at peak, with cross-region replication lagging 40 seconds typically and 5 minutes at the p99 during batch imports. Typical loss on regional failure is about 530 records; the p99 case loses 4,000, including claim documents customers believe were submitted. The team sets RPO at 1 minute, which forces synchronous or near-synchronous replication for the intake ledger while leaving the vector index asynchronous, because re-embedding a 40-million-chunk index at 10,000 chunks per second takes about 67 minutes — inside a 2-hour RTO only if GPU capacity in the DR region is pre-reserved. Sensitivity: if write rate triples during a storm-surge claims event, the same 5-minute lag loses 12,000 records, and catch-up with replication throughput only 20% above inbound takes over four hours to drain a one-hour backlog.

Edge cases are where DR plans quietly fail. Backups that have never been restored are hypotheses; restore drills routinely surface missing keys, expired certificates and snapshot formats the new engine version rejects. Failover to a region where the managed model version differs changes agent behaviour precisely during an incident. Split-brain writes during a partition create conflicting agent memories that no merge rule reconciles cleanly. Deletion obligations conflict with immutable backups: a GDPR erasure honoured in production but resurrected by a restore is a compliance incident. Vector indexes restored from snapshot may reference documents deleted since, leaking content through retrieval until tombstones replay.

Decision rules: if $w \times \text{RPO}$ exceeds the number of records the business can reconstruct manually, pay for synchronous replication on that store. If rebuild time $N/r$ exceeds half the RTO, snapshot or replicate the index continuously. If failover has not been drilled within the quarter, report RTO as unproven rather than as designed. If a data class carries erasure duties, then restores must replay deletion tombstones before serving traffic. If both regions deploy from one pipeline with no soak delay, treat them as one failure domain for change-induced outages and stagger releases.

Multi-region design also interacts with model supply: quota, model availability and rate limits differ by region, so failover capacity must be reserved and load-tested rather than assumed from the primary region's limits. Data-residency constraints may forbid the obvious DR pairing, forcing in-country zone redundancy with a weaker failure model that should be acknowledged in the RTO commitment. Backup encryption keys are part of the recovery path; keys held only in the failed region convert intact backups into ciphertext. Finally, recovery sequencing matters: identity, then data stores, then indexes, then agent workers, with traffic admitted in stages so that a half-restored index does not serve confident answers from partial knowledge.

### Sources

- [AWS whitepaper — disaster recovery options in the cloud](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html)
- [Microsoft Learn — Azure Site Recovery overview](https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-overview)

## Cheat sheet

- RPO = data loss budget; RTO = downtime budget. Strategy tiers: backup-restore, pilot-light, warm standby, active-active.
- Protect: documents, databases, vector index (snapshot vs re-embed math), agent state, prompts/evals (Git), keys.
- Idempotency keys make resumed agent work safe.
- DR region must satisfy residency and actually serve your models; reserve GPU floor.
- Game days measure real RTO/RPO; untested DR is a hypothesis.
- Multi-AZ is baseline, not region DR.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
