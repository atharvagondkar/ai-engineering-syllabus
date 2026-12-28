---
title: Hybrid connectivity: Direct Connect vs Cloud Interconnect vs ExpressRoute (+ VPN)
group: Latest — Dec 2026 update
order: 415
---
# Hybrid connectivity: Direct Connect vs Cloud Interconnect vs ExpressRoute (+ VPN)

> L18. Cloud deployment I: AWS vs Google Cloud vs Azure foundations (2026)

## Definition

Hybrid connectivity links on-premises networks to cloud: dedicated circuits (AWS Direct Connect, Google Cloud Interconnect, Azure ExpressRoute) or IPsec VPN over internet, organised in hub-spoke/transit topologies. For AI, it feeds on-prem document corpora, databases and identity into cloud inference/training without exposing them publicly or hauling data over the open internet.

## Intuition

Enterprises rarely move all data to cloud before wanting AI on it. The link becomes part of the product: its bandwidth decides ingestion freshness, its latency decides whether cloud agents can query on-prem systems interactively, and its redundancy decides availability. Treat it as production infrastructure, not a cable.

## How it works / Formal theory

Dedicated links: provisioned bandwidth (1–100 Gbps tiers), private routing (BGP), consistent latency, MACsec/IPsec encryption options depending on provider/service; lead times and colocation/carrier dependencies apply. VPN: encrypted tunnels over internet, fast to provision, variable latency/throughput, per-tunnel bandwidth caps requiring multiple tunnels/ECMP for scale. Topologies: hub-spoke with transit gateway/virtual WAN/network connectivity center aggregating many VPCs/VNets and on-prem sites; route segmentation separates prod/dev/data traffic.

```text
ingestion_time = corpus_bytes / effective_bandwidth   (10 TB at 5 Gbps effective ~= 4.4 hours)
interactive_budget: RTT on-prem<->cloud + query time must fit agent tool-call SLO
redundancy: dual circuits, diverse carriers/paths, BGP failover tested, VPN as backup
```

AI patterns: (1) batch ingestion — replicate corpus to cloud storage on schedule, inference fully cloud; (2) federated query — cloud agent calls on-prem APIs/tools over link, data stays on-prem; (3) split inference — embeddings/retrieval on-prem near data, generation in cloud; (4) training data gravity — train where data lives, ship model. Choice driven by data volume, freshness, latency and sovereignty.

## Diagram

```text
+--------------------------------------------------------------------+
| Hybrid connectivity: Direct Connect vs Cloud Interconnect vs       |
| ExpressRoute (+ VPN)                                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Dedicated circuits for sustained gravity                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Ingestion time = bytes/effective bandwidth                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Dual diverse circuits + tested BGP failover                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Segment routes: sandbox must not reach on-prem prod             |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: 40 TB on-prem document corpus, cloud inference. Full replication over 10 Gbps dedicated link at 60% effective utilisation: `40 TB / 6 Gbps ≈ 14.8 hours` initial, then incremental sync of daily changes (200 GB ≈ 4.4 minutes). Interactive agent tool calls to on-prem CRM: link RTT 18 ms, query 120 ms, fine within tool timeout. Design: dual Direct Connect/ExpressRoute-class circuits via diverse carriers, VPN backup, hub-spoke transit, route segmentation so sandbox VPCs cannot route to on-prem prod, encryption in transit, bandwidth monitoring with ingestion SLO alerts. If corpus were 2 PB with strict sovereignty, federated/split pattern wins instead of replication.

## Comparisons & trade-offs

| Dimension | Direct Connect (AWS) | Cloud Interconnect (Google) | ExpressRoute (Azure) | VPN (all) |
|---|---|---|---|---|
| Medium | Dedicated/private circuit | Dedicated/partner interconnect | Private circuit via provider | Internet IPsec |
| Bandwidth | Up to 100 Gbps tiers | 10/100 Gbps class | Up to 100 Gbps tiers | Per-tunnel caps, aggregate via multipath |
| Latency consistency | High | High | High | Variable |
| Provisioning | Weeks, carrier/colocation | Carrier/partner dependent | Provider dependent | Hours |
| Encryption | MACsec/IPsec options | IPsec/MACsec options | MACsec/IPsec options | IPsec native |
| Best for | Sustained data gravity, prod hybrid | Same, Google-centric | Same, Azure-centric | Backup, small sites, fast start |

Verify current bandwidth/encryption options per provider and region before design sign-off.

## Failure modes & traps

- Single circuit, single carrier: fibre cut takes AI platform's data path down; redundancy untested until incident.
- Bandwidth sized for average, ingestion windows and re-sync after outage blow past freshness SLO.
- Route leaks/segmentation gaps letting dev/sandbox networks reach on-prem production.
- Encryption assumed: dedicated does not automatically mean encrypted; verify MACsec/IPsec configuration.
- Latency-sensitive tool calls designed as if on-prem were in-region; RTT plus jitter breaks agent timeouts.
- DNS split-horizon failures: cloud workloads resolving on-prem names publicly or not at all.

## Interview follow-ups

**Q1. Dedicated link vs VPN?** Model answer: sustained bandwidth, latency consistency and data-gravity workloads justify dedicated; VPN for backup, small scale, fast provisioning.

**Q2. Hybrid design for on-prem corpus + cloud inference.** Model answer: replicate incrementally to cloud storage over redundant circuits, or federate queries if sovereignty/volume dictates; segment routes, encrypt, monitor freshness SLO.

**Q3. Redundancy design?** Model answer: dual circuits, diverse paths/carriers, BGP failover, VPN backup, game-day failover tests.

**Q4. Latency budgeting for tool calls?** Model answer: measure RTT/jitter, set tool timeouts and retries accordingly, cache/reference data cloud-side where allowed.

**Q5. Topology at scale?** Model answer: hub-spoke transit aggregating VPCs/VNets and sites, route domains per environment, central firewall/inspection.

## Deep dive — derivations, edge cases and decision rules

### Derivation: bandwidth-delay, effective throughput and resync time

Link sizing starts from $T = \text{bytes}/\text{effective bandwidth}$, where effective bandwidth is provisioned rate times achievable utilisation — protocol overhead, encryption, single-flow limits and competing traffic typically leave 50–80%. Interactive use adds the bandwidth-delay product: in-flight data needed to fill a pipe is bandwidth times round-trip time, so a 10 Gbps link at 30 ms RTT needs about 37.5 MB in flight; a single TCP flow with a 1 MB window caps near 267 Mbps regardless of circuit size. Parallel streams or larger windows are therefore part of hybrid design, not tuning trivia. Availability compounds similarly: two circuits with independent 99.9% availability give about 99.9999% combined only if failures are truly independent — shared carrier, shared conduit or shared router collapses the exponent back to single-circuit reality.

$$T_{\text{transfer}}=\frac{\text{bytes}}{B_{\text{provisioned}}\times u}, \qquad \text{BDP}=B\times \text{RTT}, \qquad A_{\text{dual}}=1-(1-A_1)(1-A_2)\ \text{only if independent}$$

Resync after outage is the hidden sizing case: if data changes at rate $r$ and the link is down for $d$, backlog is $rd$, and catch-up time is $rd/(B_{\text{eff}}-r)$ — if effective bandwidth barely exceeds change rate, catch-up stretches toward infinity and freshness SLOs fail long after the link is restored.

### Second quantified hypothetical

Second quantified hypothetical (distinct from the worked example above): a hospital group replicates imaging metadata and reports — 6 TB initial, 300 GB daily change — to cloud for AI triage, over a 1 Gbps circuit at 60% effective utilisation (600 Mbps). Initial sync takes $6\times8\ \text{Tb}/0.6\ \text{Gbps}\approx22$ hours; daily change takes about 67 minutes. A 48-hour outage creates 600 GB backlog; catch-up at net $600\ \text{Mbps} - 28\ \text{Mbps average change}$ takes roughly 2.3 hours beyond normal sync. Sensitivity: if daily change grows to 1.5 TB (new scanner), daily sync alone needs about 5.6 hours and a 48-hour backlog needs about 13 hours to clear — the 1 Gbps circuit still works on average but freshness SLOs break after every incident. Upgrading to 10 Gbps cuts all times tenfold but, at a hypothetical fivefold circuit cost, may lose to prioritised sync (reports first, images lazy) that keeps the clinically urgent subset fresh on the smaller link.

### Edge cases and failure signatures

BGP route advertisements from on-prem leaking broader prefixes than intended, blackholing cloud traffic or exposing sandbox segments to production on-prem networks. Encryption assumed but not present: dedicated circuits are private, not automatically encrypted, and MACsec/IPsec availability varies by provider and port type. MTU mismatches causing fragmentation or silent drops for large payloads such as image uploads. Carrier diversity that is diverse on invoices but shares a physical conduit into the building. VPN backup with far lower bandwidth than the primary, so failover preserves connectivity while ingestion silently falls days behind.

### Decision rules

- If catch-up time after a plausible 48-hour outage exceeds the freshness SLO, then size bandwidth for resync, not steady state, or implement prioritised sync.
- If a single flow must fill the circuit, then verify window scaling/parallelism against the bandwidth-delay product before blaming the carrier.
- If circuits share carrier, conduit or router, then model availability as a single circuit for SLO purposes.
- If sandbox/dev segments can route to on-prem production, then fix route segmentation before any agent gets tool access across the link.
- If backup VPN bandwidth is under ~25% of primary, then define in advance which workloads shed load during failover.

Contract and carrier management are part of the engineering surface: know the circuit identifiers, demarcation points, escalation contacts and maintenance windows for every link, and rehearse opening a carrier ticket before an incident. Mean time to repair on physical circuits is measured in hours, so the runbook should assume the link stays down and specify which AI workloads degrade, queue or fail over to VPN in the meantime.

### Sources

- [AWS Direct Connect — user guide](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html)
- [Azure ExpressRoute — introduction](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-introduction)

## Cheat sheet

- Dedicated circuits for sustained gravity; VPN for backup/fast start.
- Ingestion time = bytes/effective bandwidth; size for re-sync, not average.
- Dual diverse circuits + tested BGP failover.
- Segment routes: sandbox must not reach on-prem prod.
- Dedicated ≠ encrypted; verify MACsec/IPsec.
- Patterns: replicate, federate, split, or train-where-data-lives.

Operational ownership must be explicit: carrier, cloud network team and application team each see part of the path, and hybrid incidents stall when nobody owns end-to-end measurement. Synthetic probes measuring RTT, throughput and route health from cloud workload to on-prem service, alerting on freshness of replicated data, turn hybrid connectivity from assumed plumbing into a managed service with SLOs.


Cost modelling for hybrid links includes circuit and port fees, carrier charges, data-transfer pricing differences versus internet egress, and the operational cost of managing BGP/routing. Dedicated links often reduce per-GB transfer cost at volume, but low-utilisation circuits are expensive insurance; utilisation forecasting with growth and failover headroom decides the tier.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
