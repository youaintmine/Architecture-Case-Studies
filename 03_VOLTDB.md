# VoltDB: In-Memory ACID Database for Telecom & Finance

## Overview

VoltDB is an in-memory, ACID-compliant relational database designed for applications requiring **millions of transactions per second** with strict consistency guarantees. It's used by telecom giants, financial institutions, and gaming companies where every transaction must be correct and fast.

## The Problem They Solved

### Telecom Billing Challenge

```
┌─────────────────────────────────────────────────────────────────┐
│              Telecom Real-Time Billing                          │
└─────────────────────────────────────────────────────────────────┘

Scenario: Mobile carrier with 100 million subscribers

Every phone call, text, data usage:
  1. Check subscriber balance
  2. Calculate cost
  3. Deduct from balance
  4. If balance low → throttle/block
  5. All in real-time

Volume:
  - 100M subscribers
  - Average 50 events/day/subscriber
  - = 5 billion events/day
  - = 58,000 events/second AVERAGE
  - = 500,000 events/second PEAK

Traditional database:
  - 500K TPS × 5ms per transaction = needs 2,500 CPU cores
  - Lock contention kills performance
  - "Hot" accounts (enterprises) serialize all transactions
```

### The Consistency Problem

```
┌─────────────────────────────────────────────────────────────────┐
│              Why ACID Matters in Billing                        │
└─────────────────────────────────────────────────────────────────┘

User balance: $10.00
Two calls happen simultaneously:

Without ACID:
  Thread 1: Read balance ($10.00)
  Thread 2: Read balance ($10.00)
  Thread 1: Deduct $5.00, write balance ($5.00)
  Thread 2: Deduct $6.00, write balance ($4.00)  ← Overwrites Thread 1!

  Result: User spent $11, but balance shows $4
          Carrier lost $6

With ACID:
  Thread 1: Read balance ($10.00), LOCK
  Thread 1: Deduct $5.00, write balance ($5.00), UNLOCK
  Thread 2: Read balance ($5.00), LOCK
  Thread 2: Deduct $6.00 → BLOCKED (insufficient funds)

  Result: Correct behavior, but locks = slow
```

## VoltDB Solution: Partitioned In-Memory ACID

### Core Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    VoltDB Architecture                          │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                      VoltDB Cluster                             │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   Client Interface                       │   │
│  │  Connections from billing systems, apps, etc.           │   │
│  └────────────────────────┬────────────────────────────────┘   │
│                           │                                     │
│                           │ Route by partition key              │
│                           │ (e.g., subscriber_id % N)           │
│                           │                                     │
│  ┌────────────────────────▼────────────────────────────────┐   │
│  │                   Partition Layer                        │   │
│  │                                                          │   │
│  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐     │   │
│  │  │ Partition 0  │ │ Partition 1  │ │ Partition 2  │ ... │   │
│  │  │              │ │              │ │              │     │   │
│  │  │ Subscribers  │ │ Subscribers  │ │ Subscribers  │     │   │
│  │  │ 0-999,999    │ │ 1M-1.99M     │ │ 2M-2.99M     │     │   │
│  │  │              │ │              │ │              │     │   │
│  │  │ ┌──────────┐ │ │ ┌──────────┐ │ │ ┌──────────┐ │     │   │
│  │  │ │ In-Memory│ │ │ │ In-Memory│ │ │ │ In-Memory│ │     │   │
│  │  │ │ Tables   │ │ │ │ Tables   │ │ │ │ Tables   │ │     │   │
│  │  │ │          │ │ │ │          │ │ │ │          │ │     │   │
│  │  │ │ accounts │ │ │ │ accounts │ │ │ │ accounts │ │     │   │
│  │  │ │ usage    │ │ │ │ usage    │ │ │ │ usage    │ │     │   │
│  │  │ │ plans    │ │ │ │ plans    │ │ │ │ plans    │ │     │   │
│  │  │ └──────────┘ │ │ └──────────┘ │ │ └──────────┘ │     │   │
│  │  │              │ │              │ │              │     │   │
│  │  │ SINGLE       │ │ SINGLE       │ │ SINGLE       │     │   │
│  │  │ THREAD       │ │ THREAD       │ │ THREAD       │     │   │
│  │  └──────────────┘ └──────────────┘ └──────────────┘     │   │
│  │                                                          │   │
│  │  Each partition: single-threaded, no locks needed        │   │
│  │  Cross-partition: distributed transaction (rare)         │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   Durability Layer                        │  │
│  │                                                           │  │
│  │  Command Log ──► Synchronous write before commit          │  │
│  │  Snapshots   ──► Periodic full state dump                 │  │
│  │  Replication ──► K-safety (K copies of each partition)    │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Stored Procedures: The Secret Weapon

```
┌─────────────────────────────────────────────────────────────────┐
│              VoltDB Stored Procedures                           │
└─────────────────────────────────────────────────────────────────┘

Instead of:
  client.query("SELECT balance FROM accounts WHERE id = ?", [id])
  // Network round trip
  client.query("UPDATE accounts SET balance = ? WHERE id = ?", [newBal, id])
  // Another network round trip

VoltDB:
  // Define procedure ONCE
  @ProcInfo(partitionInfo = "accounts.subscriber_id")
  public class ChargeAccount extends VoltProcedure {
      public long run(long subscriberId, double amount) {
          // Runs INSIDE the database, single-threaded
          voltQueueSQL(getBalance, subscriberId);
          VoltTable result = voltExecuteSQL()[0];
          double balance = result.fetchRow(0).getDouble(0);

          if (balance >= amount) {
              voltQueueSQL(updateBalance, balance - amount, subscriberId);
              voltQueueSQL(insertUsageRecord, subscriberId, amount, now());
              voltExecuteSQL();
              return SUCCESS;
          }
          return INSUFFICIENT_FUNDS;
      }
  }

  // Client just calls:
  client.callProcedure("ChargeAccount", subscriberId, 5.00);
  // ONE network round trip, atomic execution
```

## Startup Process: Loading Into Memory

### Snapshot + Command Log Recovery

```
┌─────────────────────────────────────────────────────────────────┐
│                   VoltDB Startup Sequence                       │
└─────────────────────────────────────────────────────────────────┘

Cluster starts (8 nodes, 64 partitions total)
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 1: Initialize Partitions                                  │
│                                                                 │
│ Node 1: Initializing partitions 0-7...                         │
│ Node 2: Initializing partitions 8-15...                        │
│ Node 3: Initializing partitions 16-23...                       │
│ ...                                                             │
│ Node 8: Initializing partitions 56-63...                       │
│                                                                 │
│ Creating in-memory tables for each partition...                │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 2: Load Snapshots (Parallel)                              │
│                                                                 │
│ Each node loads its partition snapshots:                       │
│                                                                 │
│ Partition 0:  accounts_p0.vpt ██████████████████████ [500 MB]  │
│ Partition 1:  accounts_p1.vpt ██████████████████████ [500 MB]  │
│ Partition 2:  accounts_p2.vpt ██████████████████████ [500 MB]  │
│ ...                                                             │
│                                                                 │
│ Snapshot timestamp: 2024-07-02 05:00:00                        │
│ Total data loaded: 32 GB per node (256 GB cluster)             │
│ Elapsed: 90 seconds (parallel loading)                         │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 3: Replay Command Logs                                    │
│                                                                 │
│ Replaying transactions since snapshot...                       │
│                                                                 │
│ Partition 0: Replaying 125,000 commands ████████████████ done  │
│ Partition 1: Replaying 130,000 commands ████████████████ done  │
│ Partition 2: Replaying 128,000 commands ████████████████ done  │
│ ...                                                             │
│                                                                 │
│ Time range: 05:00:00 - 06:15:00 (1 hour 15 min of txns)       │
│ Elapsed: 45 seconds                                             │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 4: Cluster Formation                                      │
│                                                                 │
│ Nodes joining cluster...                                        │
│ Establishing replication links...                               │
│ Verifying partition checksums...                               │
│ Electing partition leaders...                                   │
│                                                                 │
│ Elapsed: 15 seconds                                             │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 5: Ready                                                  │
│                                                                 │
│ Cluster Status: RUNNING                                         │
│ Nodes: 8/8 online                                               │
│ Partitions: 64/64 active                                        │
│ Data in memory: 256 GB                                          │
│ Total startup time: 2 minutes 30 seconds                        │
│                                                                 │
│ Ready to accept connections                                     │
└─────────────────────────────────────────────────────────────────┘
```

### K-Safety: Replication for Fault Tolerance

```
┌─────────────────────────────────────────────────────────────────┐
│              K-Safety Replication                               │
└─────────────────────────────────────────────────────────────────┘

K=1 (each partition has 2 copies):

  Node 1                      Node 2
  ┌──────────────────┐       ┌──────────────────┐
  │ Partition 0      │◄─────►│ Partition 0      │
  │ (LEADER)         │ sync  │ (REPLICA)        │
  ├──────────────────┤       ├──────────────────┤
  │ Partition 1      │◄─────►│ Partition 1      │
  │ (REPLICA)        │ sync  │ (LEADER)         │
  └──────────────────┘       └──────────────────┘

If Node 1 dies:
  - Partition 0: Node 2's replica becomes leader
  - Partition 1: Already on Node 2 as leader
  - Zero data loss
  - Automatic failover

On Node 1 recovery:
  - Rejoins cluster
  - Receives snapshot from current leader
  - Replays command log to catch up
  - Becomes replica again
```

## Real-World Use Cases

### Nokia: Telecom Billing

```
┌─────────────────────────────────────────────────────────────────┐
│              Nokia / VoltDB Deployment                          │
└─────────────────────────────────────────────────────────────────┘

Use case: Real-time charging for mobile network

Scale:
  - 500+ million subscribers
  - 1+ million transactions per second
  - Sub-millisecond latency required

Architecture:
  ┌────────────────┐
  │ Mobile Network │
  │ (calls, data)  │
  └───────┬────────┘
          │
          ▼
  ┌────────────────────────────────────────────────────────────┐
  │                   Policy Engine                             │
  │  "Can this subscriber make a call?"                        │
  │  "How much data can they use?"                             │
  └───────┬────────────────────────────────────────────────────┘
          │
          ▼
  ┌────────────────────────────────────────────────────────────┐
  │                   VoltDB Cluster                            │
  │                                                             │
  │  ┌───────────────────────────────────────────────────────┐ │
  │  │                In-Memory State                        │ │
  │  │                                                       │ │
  │  │  subscriber_accounts:                                 │ │
  │  │    subscriber_id | balance  | plan_id | data_used    │ │
  │  │    ─────────────────────────────────────────────────  │ │
  │  │    +1234567890   | $45.00   | UNLIM   | 15.2 GB     │ │
  │  │    +0987654321   | $12.50   | PREPAID | 2.1 GB      │ │
  │  │    ...           | ...      | ...     | ...          │ │
  │  │    (500M rows, ~100 GB in memory)                    │ │
  │  │                                                       │ │
  │  │  rate_plans:                                          │ │
  │  │    plan_id | data_rate | voice_rate | sms_rate       │ │
  │  │    ─────────────────────────────────────────────────  │ │
  │  │    UNLIM   | $0.00     | $0.00      | $0.00          │ │
  │  │    PREPAID | $0.01/MB  | $0.05/min  | $0.02          │ │
  │  │                                                       │ │
  │  └───────────────────────────────────────────────────────┘ │
  │                                                             │
  │  Stored procedure: ChargeUsage                             │
  │  Latency: <2ms p99                                         │
  │  Throughput: 1.2M TPS                                      │
  └────────────────────────────────────────────────────────────┘
```

### Gaming: In-Game Economy

```
┌─────────────────────────────────────────────────────────────────┐
│              Gaming Platform (VoltDB)                           │
└─────────────────────────────────────────────────────────────────┘

Use case: Virtual currency, items, trading

Why in-memory matters:
  - Player buys item: Must be instant
  - Trading between players: Must be atomic
  - Fraud prevention: Real-time balance checks

  ┌────────────────────────────────────────────────────────────┐
  │                   In-Memory State                          │
  │                                                            │
  │  player_wallets:                                           │
  │    player_id | gold   | gems   | premium_currency         │
  │    ────────────────────────────────────────────────        │
  │    player_1  | 50000  | 120    | 500                       │
  │    player_2  | 12000  | 45     | 0                         │
  │                                                            │
  │  player_inventory:                                         │
  │    player_id | item_id    | quantity                       │
  │    ────────────────────────────────────────────────        │
  │    player_1  | sword_epic | 1                              │
  │    player_1  | potion_hp  | 50                             │
  │                                                            │
  │  market_orders:                                            │
  │    order_id | seller | item_id | price | quantity          │
  │    ────────────────────────────────────────────────        │
  │    order_1  | player_2 | sword_rare | 5000 | 1            │
  │                                                            │
  └────────────────────────────────────────────────────────────┘

  Trade execution:
    1. Verify buyer has funds (memory lookup)
    2. Verify seller has item (memory lookup)
    3. Transfer funds (memory update, atomic)
    4. Transfer item (memory update, atomic)
    5. Log to command log (durability)

  All in <5ms, ACID guaranteed
```

## Performance Characteristics

```
┌─────────────────────────────────────────────────────────────────┐
│              VoltDB Performance                                 │
└─────────────────────────────────────────────────────────────────┘

┌──────────────────────┬──────────────────────────────────────────┐
│ Metric               │ Value                                    │
├──────────────────────┼──────────────────────────────────────────┤
│ Transactions/second  │ 1-3 million (per cluster)               │
│ Latency (avg)        │ <1 ms                                    │
│ Latency (p99)        │ <5 ms                                    │
│ Data size            │ Up to 1 TB per cluster                   │
│ Startup time         │ 2-5 minutes (depending on data size)    │
│ Recovery time        │ Same as startup (snapshot + replay)      │
│ Nodes supported      │ Up to 30+ nodes                          │
└──────────────────────┴──────────────────────────────────────────┘

Comparison to traditional RDBMS:

Operation: "Deduct $5 from account, insert usage record"

PostgreSQL (on SSD):
  - Query 1: SELECT balance WHERE id = ? → 0.5ms
  - Query 2: UPDATE balance WHERE id = ? → 1ms
  - Query 3: INSERT INTO usage → 1ms
  - Commit → 2ms (fsync)
  - Total: ~5ms per transaction
  - Max TPS (single connection): ~200
  - Max TPS (connection pool + sharding): ~50,000

VoltDB:
  - Stored procedure (in-memory): 0.5ms
  - Commit (to command log): 0.5ms
  - Total: ~1ms per transaction
  - Max TPS per partition: ~50,000
  - Max TPS (64 partitions): ~3,000,000
```

## Relevance to Your Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│              VoltDB vs Verona Feed Service                      │
└─────────────────────────────────────────────────────────────────┘

Similarities:
  ✓ Load all data into memory at startup
  ✓ Serve reads entirely from RAM
  ✓ Partitioned data model
  ✓ Single-threaded per partition (eliminates locks)
  ✓ Snapshot + log for durability

Differences:
  - VoltDB: General-purpose SQL database
  - You: Purpose-built caching layer

  - VoltDB: ACID transactions required
  - You: Eventual consistency acceptable

  - VoltDB: Stored procedures for logic
  - You: Business logic in Rust application

Your architecture is actually simpler:
  - You don't need ACID across users
  - Each user's data is independent
  - Kafka provides the event log
  - MongoDB provides the snapshot
```

## Key Takeaways

1. **Partitioning eliminates locks**: Single-threaded per partition = no contention
2. **Stored procedures reduce latency**: Logic runs inside the database
3. **Snapshot + log = fast recovery**: Minutes, not hours
4. **ACID is achievable at scale**: 1M+ TPS with full consistency
5. **Telecom/finance trusts this**: Mission-critical systems run on in-memory

## References

- [VoltDB Documentation](https://docs.voltdb.com/)
- [VoltDB Architecture Overview](https://www.voltdb.com/product/features/)
- [Nokia Case Study](https://www.voltdb.com/customers/)
- [VoltDB vs Traditional RDBMS](https://www.voltdb.com/blog/)
