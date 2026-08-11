# PART 9 — Scaling SQL

> Prerequisite: Parts 7–8 (internals, replication basics, HA).
> This Part is where one server stops being enough: replication at scale, sharding, and distributed SQL systems.

---

## 1. What You Will Learn

- Replication in depth: synchronous vs asynchronous, logical vs physical, replication lag, read/write splitting.
- Sharding: vertical vs horizontal partitioning, shard keys, consistent hashing, cross-shard queries, distributed transactions.
- Distributed SQL: distributed query execution, distributed joins/transactions, consensus (Raft/Paxos), CAP, eventual consistency, global databases.

After this Part you can reason about multi-node architectures: when a second server is the answer, when ten are, and what each step costs.

---

## 2. Why This Matters in the Real World

The arc of every successful product:

```text
10k users   → one server is fine
1M users    → reads overwhelm the primary → read replicas
10M users   → storage/compute beyond one machine → sharding
global      → latency around the world, region failures → distributed/global databases
```

Each step is a *trade-off*, not a win: replicas add lag, sharding adds cross-shard complexity, distribution adds consistency risk. Senior engineers know the order (replicas → partitioning → sharding → distributed) and know that most systems stop at replicas + partitioning. This Part teaches the reasoning, not just the buzzwords.

---

## 3. Mental Model

```text
One server                    → scale up (vertical): bigger machine, simpler
Primary + read replicas       → scale reads (horizontal-lite)
Partitioning (Part 7)         → manage one table's size
Sharding                      → scale total storage/compute: split data across servers
Distributed SQL               → sharding with the consistency/availability machinery built in
```

```text
               App
              /    \
       writes        reads (routed)
          |              |
      Primary ───────► Replica 1
          │            Replica 2   ← lag matters!
          │
      Shard 0          Shard 1          Shard 2   (sharding: each server has a subset)
```

---

## 4. Concepts

### 4.1 Replication (in depth)

#### Synchronous vs Asynchronous

```text
Synchronous:  COMMIT waits until ≥1 replica has durable ack
              → zero data loss, primary stalls if a replica is slow/absent

Asynchronous: COMMIT returns immediately; replica catches up
              → faster, but a failover can lose the last committed writes
```

The trade is RPO vs latency (Part 8). Production pattern: **quorum commit** — wait for a majority (or "at least 1" via `synchronous_standby_names = 'ANY 1 (...)'`), giving zero-loss with a configurable latency cost.

#### Logical vs Physical

| | Physical (streaming WAL) | Logical (row events) |
|---|---|---|
| What's streamed | byte-level WAL records | decoded row changes (INSERT/UPDATE/DELETE) |
| Version compatibility | same major version | across versions |
| Can filter | no | yes (subset of tables/rows) |
| Use cases | HA, hot standby, read replicas | migrations between versions, data pipelines, CDC (Part 10), multi-master-ish designs |

Logical replication is how PostgreSQL talks to data pipelines (Debezium, Kafka), and how you can replicate to a *different* engine — at the cost of more moving parts.

#### Replication Lag

The replica's delay behind the primary (seconds → minutes → hours under load). Consequences:

- Read-after-write consistency: "I just placed the order; why isn't it in my list?" — the read hit a lagging replica.
- Dashboards showing stale numbers.
- Failover losing the un-replicated tail.

Monitoring: `pg_stat_replication.replay_lag` (PG 10+). Mitigations: route recent-data reads to the primary or wait-for-catchup; bound lag with alerts; prefer `synchronous_standby_names` where the tail is precious.

#### Read/Write Splitting

Proxy/pooler routes `SELECT` → replicas, everything else → primary. Rules:

- Session consistency: pin a session to one node, or route the first read after a write to the primary.
- Transaction reads: a transaction that wrote must read from the primary (or see its own writes — replicas can't know).
- `SELECT ... FOR UPDATE` and `nextval()` (sequences) must go to the primary.

The `pgbouncer`/`ProxySQL`/cloud proxies handle this at the connection level; the app layer decides when strict consistency matters.

---

### 4.2 Partitioning & Sharding

#### Vertical Partitioning

Splitting a *table's columns* across tables/stores: hot columns on fast storage, big blobs in object storage, rarely-read columns separate (Part 4's 1:1 pattern). Not a scale-out tool — a hygiene tool.

#### Horizontal Partitioning (Sharding)

Each shard is a full database holding a **subset of rows** of a table, on its own server:

```sql
-- Logical shard key: customer_id → shard = hash(customer_id) % N
-- Shard 0: customers with hash % 4 = 0, Shard 1: % 4 = 1, ...
```

```text
Shard 0 (customers 0,4,8...)    Shard 1 (1,5,9...)    ...
   orders by those customers       orders by those customers
```

#### Shard Keys — the single most important decision

Everything about a sharded system follows from the shard key:

- **Pick a key that all hot queries include.** For an e-commerce system: `customer_id` (or `tenant_id`). Most queries are "this customer's orders" → colocated, single-shard, fast.
- **Co-locate related data.** Orders for customer 5 live on the same shard as customer 5 — no cross-shard join for the common path.
- **Avoid keys that hot queries don't have.** "Find order by order_id" with a customer-keyed shard requires a global lookup index (order_id → shard) or a query to *every* shard.
- **Resharding is brutal.** Changing N or the key = moving huge data volumes. Choose once, choose well; over-partition (N higher than needed) to defer the pain.

#### Consistent Hashing

Why not `hash(key) % N`? When N changes (add/remove shard), almost every key maps to a new shard → massive data movement. **Consistent hashing** maps keys onto a ring; adding a shard only moves ~1/N of keys. Used by Dynamo-style systems and caching layers. For SQL sharding you often accept a manual mapping table (key range → shard) for explicit control, but consistent hashing is the standard answer for "add shards without rebalancing everything".

#### Cross-Shard Queries

The tax of sharding:

- **Aggregation across shards:** sum per shard, then combine (map-reduce style) — the app or a query router does the final merge.
- **Joins across shards:** either colocate (both sides keyed the same) or fetch-and-join in the app layer. Cross-shard joins are slow; design around them.
- **Global unique IDs:** `order_id` can't be a plain SERIAL per shard (collisions). Solutions: UUIDs, `(shard_id, local_id)` composite, or a centralized sequence service.

The senior test: **every query that matters must resolve to one shard.** If your system constantly needs cross-shard work, either the shard key is wrong or sharding was premature.

#### Distributed Transactions

Updating data on multiple shards atomically:

- **Two-phase commit (2PC):** prepare on all shards, then commit. Correct, but slow, blocking, and coordinator-dependent — the reason most systems avoid it.
- **Saga pattern:** per-shard transactions + compensating actions on failure (app-level). Eventual, not atomic — but available and fast.
- **Outbox pattern:** write the intent inside the *local* transaction (same DB as the data) → a relay ships it to the other systems — atomic local writes, reliable propagation.

Production reality: most teams avoid cross-shard transactions entirely by designing the shard key so single-shard transactions cover the hot paths, and use sagas/outbox for the rare cross-shard case.

---

### 4.3 Distributed SQL

#### What Is It?

A new generation of databases (CockroachDB, YugabyteDB, TiDB, Spanner) that present a **single SQL interface** over a distributed, sharded, replicated storage layer. You write normal SQL; the database handles sharding, replication, and consistency.

| | Traditional sharding | Distributed SQL |
|---|---|---|
| Interface | app must route by shard key | any query, any table |
| Transactions | app-managed (or none) | ACID across nodes (2PC/consensus-based) |
| Consistency | eventually consistent by default | strong (serializable) by default |
| Cost | operational complexity in your hands | engine complexity in your hands |
| When | control, existing stack, cost | strong consistency + scale + less ops |

#### Distributed Query Execution

- The optimizer splits a query across shards: each shard executes its slice, results are merged at the coordinator.
- Range/point lookups hit one shard (fast); unkeyed aggregations hit all shards (fan-out) — the same "is my query single-shard?" test as hand-rolled sharding, now with the database doing the merging.

#### Distributed Joins

- **Colocated joins** (same shard key on both tables) — local, fast. This is why distributed SQL systems want you to define interleaved/interleaved tables.
- **Broadcast join** — small table sent to all shards.
- **Repartition join** — data reshuffled by join key across nodes (expensive, like a shuffle in MapReduce).

#### Distributed Transactions & Consensus

- Across-shard transactions use **2PC over a consensus log**, or more precisely, consensus (Raft/Paxos) replicates the *intent* before committing.
- **Consensus basics:** a majority of nodes agree on every state change; a node that disagrees is ignored; a leader is elected by majority; the cluster can lose any minority and keep serving.

```text
Raft, in one paragraph:
  nodes elect a leader (majority votes)
  leader appends every change to its log and replicates to majority
  only after majority durably holds the entry is it committed
  → the system survives minority failures and never diverges
```

#### CAP Considerations

CAP is a *partition-time* theorem: when the network partitions, you choose **Consistency** (reject operations that can't be guaranteed correct — availability drops) or **Availability** (serve operations that may be stale/conflicting — consistency drops). Both are impossible simultaneously only *during a partition*; in normal operation you can have both.

```text
During a partition:
  CP system (Spanner, CockroachDB, PostgreSQL quorum): refuses writes that can't
      reach a majority → no divergence, some unavailability
  AP system (Cassandra, Dynamo): accepts writes anywhere → always available,
      but conflicts must be resolved later (last-writer-wins, etc.)
```

**Which to choose:** money, inventory, accounts → CP. Content feeds, counters, caches → AP. And note: **SQL ≠ CP.** Many SQL systems are AP in default modes; many NoSQL systems can be CP. The label is a config/design choice, not a taxonomy of SQL vs NoSQL.

#### Eventual Consistency

The AP-family trade: replicas converge eventually, not instantly. What "eventually" means is bounded by propagation + conflict resolution. Practical rules: design reads that tolerate staleness (dashboards), design writes that are idempotent (retries are safe), and use conflict-free data structures where possible (increment-only counters).

#### Global Databases

Databases spanning regions (Spanner, CockroachDB, Aurora Global, DynamoDB Global Tables, Azure Cosmos DB):

- **Replication:** data replicated to multiple regions; reads served locally.
- **Writes:** single-region writes (fast, but a region can't accept writes until it's a leader) vs multi-region writes (uses consensus across regions — correct but high cross-region latency).
- **The law of physics:** a strongly consistent write needs a majority *geographically* — latency ≈ round-trip across the consensus set. Global strong consistency is *expensive*, which is why real systems pick: strong within a region, async across regions, or leader-per-region with conflict handling.
- **Multi-region architecture** (Part 12) is usually the practical answer: data closest to its users, failover regions, RPO/RTO per region.

---

## 5. Common Mistakes — Part 9

### Beginner Mistakes

- Adding replicas to fix *write* throughput (replicas don't help writes).
- Ignoring replication lag until dashboards contradict the primary.
- Reading from replicas for read-after-write flows.

### Intermediate Mistakes

- Sharding before partitioning/replicas are genuinely exhausted (complexity is compounding).
- Bad shard key (queries that should be single-shard fan out to every shard).
- `hash % N` sharding with no plan for resharding (moves ~all data on N change).
- Sequence-generated IDs colliding across shards.

### Senior Mistakes

- Cross-shard transactions everywhere (2PC) instead of designing the key to avoid them.
- Choosing a distributed SQL engine for the wrong reason ("it's the future") when a primary + replicas was sufficient — the complexity tax is real.
- Believing CAP is "pick one and done" — it's a partition-time constraint; the real work is defining behavior during partitions, per operation.
- No read-after-write strategy after introducing replicas (users see missing data → tickets → panic).

---

## 6. Real-World Scenarios

### Scenario 1 — Read scaling done right

Problem: 95% reads, primary at 80% CPU. Fix: async read replicas ×2; app routing (ORM-level or proxy): writes + transactional reads + `FOR UPDATE` → primary; dashboard/analytics/report reads → replicas; session pins to primary after a write; lag alert at 30s. Result: primary CPU drops, reads scale, RPO = async tail risk accepted for dashboards.

### Scenario 2 — Sharding an orders system by tenant

- Shard key: `tenant_id` (B2B SaaS — every query scoped by tenant).
- All tenant tables (`orders`, `order_items`, `payments`) keyed and routed by `tenant_id` → single-shard transactions for the hot path.
- Global `order_id` = UUID (no collisions).
- Cross-shard admin report ("revenue across all tenants") = fan-out query tool (BI system) that runs per shard and merges — acceptable because it's rare and batch.
- Migration plan: start with logical shards as *separate schemas on one server*, then split servers when needed — sharding without the commitment.

### Scenario 3 — Choosing between CP and AP for the same stack

- Order placement (money): CP — synchronous replication/quorum; if the cluster can't form a quorum, fail closed (don't sell).
- Product view counters: AP — async increments, eventual display, acceptable staleness.

### Scenario 4 — Global SaaS with local reads

- Regions: EU, US, APAC. Primary in US, async replicas in each region.
- EU users read locally (10 ms vs 200 ms); EU writes go to US primary (acceptable for admin-heavy writes) or use a per-region write leader with async conflict handling if writes are user-facing.
- Failover: promote the region replica on US failure (RPO = async gap, RTO = minutes).

---

## 7. Interview Questions

**Q1 (Beginner).** What is the difference between partitioning and sharding?

**Q2 (Intermediate).** Why does read-after-write break with async replicas, and what are three mitigations?

**Q3 (Advanced).** Choose a shard key for a messaging system (users, conversations, messages) where the hot query is "all messages in a conversation". What breaks, and how do you design around it?

**Q4 (Advanced).** Explain CAP in terms of partitions. Is a "CP database" always consistent?

**Q5 (Senior).** Your team is evaluating a distributed SQL database for a 500 GB workload that fits on one server today. Give the decision framework.

### What a Strong Answer Should Mention

- **Q1:** partitioning splits a table within one server (pruning/manageability); sharding splits the dataset across servers (scale); orthogonal.
- **Q2:** a write commits on the primary; the replica hasn't seen it yet; mitigations: route writes+recent reads to primary, session pinning, wait-for-lag or synchronous commits for critical paths, client-side version checks.
- **Q3:** key by conversation_id (all messages of a conversation colocated → single-shard, ordered reads); users' inbox queries become fan-out (query all shards or maintain an inbox index table keyed by user_id); messages search needs a global index; these are the accepted taxes.
- **Q4:** CAP constrains partition behavior only — during a partition choose availability or consistency per operation; "CP database" means it picks consistency during partitions, not that it's always correct/available; mention monotonic reads, linearizability, and quorum sizes.
- **Q5:** framework — current bottlenecks (reads vs writes vs storage); did we exhaust replicas/partitioning/caching? consistency and transaction needs; single-node future growth (500 GB → 5 TB?); ops capability for distributed ops; cost; latency requirements; choose distributed SQL only when single-node scaling is provably insufficient AND strong consistency/transactions are required — otherwise replicas + partitioning.

---

## 8. Practice

**Level 1 — Understand.** Draw and label: primary + 2 read replicas + lag arrow. Mark where each of these goes: `INSERT order`, `SELECT order by id right after insert`, `monthly report`, `SELECT ... FOR UPDATE`.

**Level 2 — Apply.** You shard `orders` by `customer_id % 8`. Write the routing logic for (a) "all orders for customer 42", (b) "order 50001 by order_id", (c) "total revenue across all shards".

**Level 3 — Think.** Explain why `hash(key) % 8` resharding to `% 16` moves ~all data, while consistent hashing moves ~1/16. Why do teams still sometimes choose `% N`?

**Level 4 — Production.** Design sharding for a global ride-hailing system (rides by city, drivers, riders). Choose the shard key, handle "search for my ride history across cities", and define what happens when a city crosses a shard boundary.

### Solutions

**L1:** INSERT → primary; read-after-write → primary (or pinned session); monthly report → replica (stale OK); FOR UPDATE → primary (needs the real row + lock).

**L2:** (a) `shard = 42 % 8` → query that shard only; (b) needs a global index (order_id → customer_id/shard) or query all 8 shards and merge; (c) `SELECT SUM(revenue)` per shard, merge in the router — fan-out aggregation.

**L3:** `% N` remaps *every* key because N changes the modulus; consistent hashing assigns each key a position on a ring and each shard owns an arc — only keys whose arc moves (~1/N) relocate. Teams choose `% N` for simplicity and because they *plan* over-provisioned shards or accept one-time migrations — the simplicity is real until the first rebalance.

**L4:** shard by `city_id` (city = natural unit: drivers, rides, surge pricing are city-scoped; single-shard transactions per ride). Rider ride-history across cities → global rider index table (rider_id → cities) or accept fan-out for the rare cross-city history query. City growing past a shard → split that city's shard (sub-shard by rider_id hash within the city), or move whole cities to their own shards; the split is a big-data migration — design the key so growth is *adding shards for new cities*, not splitting existing ones.

---

## 9. Knowledge Check

1. Sync vs async replication: what does the primary do differently at COMMIT?
2. What does logical replication enable that physical doesn't?
3. What is replication lag, and which consistency property does it threaten?
4. What is a shard key, and what happens when queries can't use it?
5. What is consistent hashing for?
6. Name two ways to generate globally unique IDs across shards.
7. What is 2PC, and why do teams avoid it?
8. What is the outbox pattern?
9. What does Raft consensus guarantee with a majority?
10. During a network partition, what does a CP system do with a write that can't reach a majority?

### Answers

1. Sync waits for a replica's durable ack before committing (zero loss, latency cost); async returns immediately (lag possible).
2. Cross-version replication, filtering (subset of tables/rows), feeding CDC/data pipelines, replicating to different engines.
3. Replica's delay behind the primary; threatens read-after-write consistency and failover data loss.
4. The column(s) that determine which shard holds a row; queries without it fan out to every shard (slow) or need a global index.
5. Mapping keys to shards so adding/removing shards moves only ~1/N of keys instead of all.
6. UUIDs (v4/v7), `(shard_id, local_sequence)` composites, or centralized sequence services.
7. Two-phase commit — prepare on all participants, then commit; correct but blocking, coordinator-fragile, high latency; avoided via colocated single-shard transactions, sagas, and outboxes.
8. Writes are committed atomically *within the local transaction* to an outbox table; a relay then ships them to other systems — reliable local atomicity with async propagation.
9. A majority of nodes durably hold every committed change; the cluster survives minority failures without divergence.
10. It refuses the write (fails closed) to preserve consistency — availability drops during the partition rather than risk divergence.

---

## 10. Cheat Sheet

**Replication:** sync = zero-loss + stall risk; async = lag; quorum commit for the best of both; physical WAL for HA, logical for CDC/pipelines; read/write splitting must handle read-after-write and FOR UPDATE; monitor `replay_lag`.

**Sharding:** vertical = column hygiene; horizontal = rows across servers; shard key must match the hot queries (tenant/customer/city); colocate related tables; global index for key-less lookups; UUIDs for global IDs; consistent hashing eases rebalancing; avoid cross-shard transactions via sagas/outbox.

**Distributed SQL:** single SQL interface over sharded+replicated storage; colocated joins fast, broadcast/reshuffle expensive; 2PC over consensus for cross-shard ACID; CAP is partition-time (CP = refuse to diverge, AP = serve possibly-stale); global strong consistency costs cross-region round-trips.

**Order of scale:** optimize → replicas → partition → shard → distributed SQL. Each rung adds complexity; stop when the current rung provably fails.

**Senior takeaways:** the shard key is the architecture; "scale out" is a series of trade-offs (lag, consistency, ops), not a free lunch; most systems should stop at replicas + partitioning; the CAP question is "what should happen during a partition", answered per operation.

> Next: Part 10 — Analytics & Data Engineering: analytical SQL, ETL/ELT, data warehousing, and advanced analytics.
