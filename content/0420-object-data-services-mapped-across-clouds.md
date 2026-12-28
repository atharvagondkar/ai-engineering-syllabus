---
title: Object/data services mapped across clouds
group: Latest — Dec 2026 update
order: 420
---
# Object/data services mapped across clouds

> L18. Cloud deployment I: AWS vs Google Cloud vs Azure foundations (2026)

## Definition

Object/data services are the managed storage and database layer of a cloud: object stores for unstructured files (Amazon S3, Google Cloud Storage, Azure Blob Storage), relational databases (RDS/Aurora, Cloud SQL/AlloyDB, Azure SQL), key-value/document stores (DynamoDB, Firestore/Bigtable, Cosmos DB), and analytical warehouses (Redshift, BigQuery, Azure Synapse/Fabric). Mapping them across clouds means matching each AI workload — documents for RAG, agent state, usage analytics — to the service whose consistency model, query shape, and scaling behaviour fit, rather than translating product names one-to-one.

## Intuition

An AI system keeps four kinds of memory. The filing cabinet holds raw documents and model weights: cheap, durable, read in bulk — object storage. The notebook holds conversation and agent state: small items, read and written by key, latency-sensitive — a key-value store. The ledger holds accounts, billing, and permissions: relational, transactional, joins matter. The warehouse holds history for analysis: append-heavy, scanned in aggregate — a columnar analytics engine. Most architecture mistakes come from using one memory for another's job, such as querying analytics from the transactional database or storing agent checkpoints as blobs with no conditional writes.

## How it works / Formal theory

Object stores offer effectively unlimited capacity, 11-nines-style durability claims, versioning, lifecycle tiering to colder classes, and strong read-after-write consistency on all three clouds today. Relational services differ in scaling: Aurora and AlloyDB separate storage from compute for faster failover and read replicas; Azure SQL Hyperscale does similar tiering. DynamoDB is a partitioned key-value store priced per request or provisioned capacity, with single-digit-millisecond latency and no joins; Firestore is document-oriented with real-time listeners; Cosmos DB offers tunable consistency levels from strong to eventual and multi-region writes. BigQuery is serverless columnar analytics billed largely by bytes scanned; Redshift is a provisioned or serverless warehouse with distribution/sort keys; Fabric/Synapse unifies lakehouse and warehouse over OneLake/ADLS.

```text
RAG corpus bytes      = docs x avg_doc_bytes x (1 + parsed_text + embedding_overhead)
embedding storage     = chunks x dims x 4 bytes        # 10M chunks x 1536 dims = ~61 GB FP32
DynamoDB-style cost   = reads_millions x price_per_million + writes_millions x price + GB-months
warehouse scan cost   = bytes_scanned_per_query x price_per_TB   # partition/cluster to cut this
egress cost           = GB_leaving_cloud x price_per_GB          # often the silent line item
```

Access patterns decide. Point lookups by partition key suit DynamoDB/Cosmos; ad-hoc SQL with joins suits relational; full scans and aggregations suit BigQuery/Redshift; large immutable artefacts suit object storage with pre-signed URLs so application servers never proxy bytes. Consistency needs stating explicitly: agent state usually wants conditional writes (compare-and-swap on a version) to avoid two workers overwriting a checkpoint, while usage analytics happily tolerates minutes of staleness.

## Diagram

```text
+--------------------------------------------------------------------+
| Object/data services mapped across clouds                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Filing cabinet = S3/GCS/Blob                                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Embedding bytes = chunks x dims x bytes                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Warehouse cost scales with bytes scanned: partition and cluster |
| aggressively                                                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Agent state needs conditional writes + TTL                      |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a RAG assistant over 2 million documents averaging 200 KB is 400 GB in S3/GCS/Blob — trivially cheap, with lifecycle rules moving superseded versions to infrequent-access tiers. Chunking yields 18 million chunks; embeddings at 1,536 dimensions in FP32 are about 110 GB, or 55 GB in FP16, stored in the vector index rather than the object store. Agent state: 50,000 sessions/day, each writing 30 checkpoints of 4 KB, is 1.5 million writes/day — a DynamoDB/Firestore/Cosmos workload costing a few dollars daily on-demand, with TTLs expiring sessions after 30 days. Usage analytics: 5 million events/day at 1 KB is 5 GB/day into BigQuery/Redshift; a dashboard query scanning one day's partition reads ~5 GB, while an unpartitioned scan of a year reads ~1.8 TB and costs hundreds of times more. The mapping exercise is exactly this: same design, three vocabularies, with partition keys and lifecycle rules re-derived per cloud.

## Comparisons & trade-offs

| Workload | AWS | Google Cloud | Azure | Deciding factor |
|---|---|---|---|---|
| Documents/weights | S3 | Cloud Storage | Blob Storage | Lifecycle tiers, egress, event notifications |
| Relational/ledger | RDS, Aurora | Cloud SQL, AlloyDB | Azure SQL | Failover speed, read scaling, licensing |
| Agent state/key-value | DynamoDB | Firestore, Bigtable | Cosmos DB | Conditional writes, TTL, multi-region |
| Analytics | Redshift | BigQuery | Synapse/Fabric | Bytes-scanned pricing vs provisioned |
| Lake files | S3 + Lake Formation | GCS + BigLake | ADLS/OneLake | Open table formats (Iceberg/Delta) |

## Failure modes & traps

- **Hot partition**: all agent state keyed by one tenant id; throughput caps per partition throttle the busiest customer first. Add write-sharding suffixes.
- **Analytics on the OLTP database**: dashboard scans evict the buffer cache and slow checkout; replicate to a warehouse.
- **Embeddings in object storage queried by scan**: fine for batch, hopeless for interactive retrieval; use a vector index.
- **Egress blindness**: multi-cloud designs that move terabytes daily between clouds pay more in transfer than compute.
- **No TTL/versioning policy**: checkpoints and document versions grow forever; storage looks cheap until the bill and the restore time arrive.
- **Consistency assumed, not chosen**: Cosmos eventual consistency or async replicas serving stale permissions after a revocation.

## Interview follow-ups

**Q1. Where do you store agent checkpoints, and why?** A key-value store with conditional writes and TTL (DynamoDB, Firestore, Cosmos DB): point access by session id, version-checked updates prevent lost writes, TTL cleans up. Object storage lacks cheap conditional-update semantics per item.

**Q2. DynamoDB vs Aurora for a new AI product?** Aurora if access patterns are relational and evolving; DynamoDB if patterns are known, key-based, and scale is spiky. DynamoDB punishes unplanned queries; Aurora punishes extreme write scale.

**Q3. How do you cut BigQuery costs?** Partition by date, cluster by tenant, select only needed columns, materialise repeated aggregates, and set maximum-bytes-billed guardrails per query.

**Q4. What breaks when moving S3 to GCS?** Event notification semantics, IAM model, consistency history, signed-URL details, and egress during migration; the API surface looks similar but identity and lifecycle rules need rework.

**Q5. How do you design for data you may need to delete per user?** Tenant/user keys on every record, crypto-shredding or per-user key deletion for blobs, and deletion propagation jobs into warehouses and vector indexes — designed in, not bolted on.

## Deep dive — derivations, edge cases and decision rules

### Storage and egress cost, derived

Object, key-value, relational and warehouse tiers price different things: bytes stored, requests, scanned bytes, and bytes leaving the cloud. The egress term is the one teams forget. If each answer ships $r$ bytes to users or another cloud at price $p_e$ per GB, monthly egress is $30 \cdot Q \cdot r \cdot p_e$ for $Q$ answers/day, which can exceed storage of the entire corpus. Warehouse cost is scanned bytes, so partitioning and clustering change cost by the selectivity factor: a query touching one day of a year of data should scan $\approx 1/365$ of the table if partition pruning works.

$$C_{month}=S\,p_s + N_{req}\,p_{req} + B_{scan}\,p_{scan} + B_{egress}\,p_e,\qquad B_{scan}\approx B_{table}\times \text{selectivity}$$

Key-value session stores invert the profile: storage is trivial, writes dominate, and a hot partition key (one celebrity tenant, one global counter) caps throughput regardless of total provisioned capacity, because per-partition limits apply before table limits. Lifecycle tiering obeys a break-even: moving bytes to a colder class saves $(p_{hot}-p_{cold})S$ per month but adds retrieval fees and minimum-duration charges, so it pays only if access probability per month stays below the ratio of saving to retrieval cost.

### Second hypothetical (distinct from the worked example)

Hypothetical: a media-grounded assistant stores 8 TB of source PDFs and returns 2 million answers/month, each embedding a 3 MB page image fetched cross-cloud to the model endpoint. Egress is $2\times10^6 \times 3\text{ MB}=6$ TB/month; at a hypothetical \$0.09/GB that is about \$540/month, versus roughly \$184/month to store 8 TB at \$0.023/GB — moving bytes costs triple keeping them. Co-locating the endpoint with the bucket, or sending a 200 KB downscaled image, cuts egress to about \$36/month. Sensitivity: if answers grow tenfold while corpus size is fixed, egress dominates everything and architecture (region placement, caching, response size) matters more than storage class; if instead the corpus grows to 800 TB with flat traffic, lifecycle tiering of cold originals becomes the lever and egress is noise.

### Edge cases and failure modes

Small-object overheads punish naive chunking: millions of 4 KB objects incur per-request and per-object metadata costs and slow listing/replication, so pack chunks into larger files with an index. Eventual consistency windows (now narrow on major object stores, wider on some replicas) cause read-after-write surprises in ingestion pipelines that list-then-process. Cross-region replication silently doubles storage and adds transfer charges, and versioning without lifecycle expiry retains every superseded embedding forever. Warehouse "cheap storage" hides scan cost from unpartitioned dashboard queries and from `SELECT *` in agent-generated SQL; enforce partition filters and byte caps per query. Finally, deleting the object does not delete derived copies — indexes, caches and backups need their own expiry to honour erasure requests.

### Decision rules

- If monthly egress exceeds storage cost, then co-locate compute with data or shrink responses before optimising storage class.
- If a query pattern scans more than ~10× the bytes it returns, then partition/cluster or pre-aggregate; if selectivity is already high, leave it alone.
- If access probability per object-month is below ~1% and retrieval latency of hours is acceptable, then archive tiering pays; if audits need instant recall, use infrequent-access instead.
- If one partition key would take over ~10% of writes, then shard the key (tenant + bucket suffix) before launch, not after throttling.

### Sources

- [AWS — Understanding and managing Amazon S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
- [Google Cloud — Cloud Storage storage classes](https://cloud.google.com/storage/docs/storage-classes)

## Cheat sheet

- Filing cabinet = S3/GCS/Blob; notebook = DynamoDB/Firestore/Cosmos; ledger = Aurora/AlloyDB/Azure SQL; warehouse = Redshift/BigQuery/Fabric.
- Embedding bytes = chunks x dims x bytes; 10M x 1536 x 4 ≈ 61 GB.
- Warehouse cost scales with bytes scanned: partition and cluster aggressively.
- Agent state needs conditional writes + TTL; analytics tolerates staleness.
- Watch hot partitions, egress fees, and unbounded version growth.
- Choose by access pattern and consistency need, not by product-name symmetry.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
