# Aerospike: In-Memory NoSQL for AdTech & Fraud Detection

## Overview

Aerospike is a distributed NoSQL database that keeps **all data in memory** (with optional SSD persistence) and is specifically designed for use cases requiring **sub-millisecond latency at massive scale**. It powers real-time decisioning at PayPal, Airtel, Flipkart, and major advertising platforms.

## The Problem They Solved

### Real-Time Bidding (RTB) Challenge

```
┌─────────────────────────────────────────────────────────────────┐
│              Real-Time Bidding Timeline                         │
└─────────────────────────────────────────────────────────────────┘

User loads webpage
       │
       │ t=0ms
       ▼
┌─────────────────┐
│ Ad Exchange     │ "I have an ad slot, who wants to bid?"
└───────┬─────────┘
        │
        │ Bid request sent to 10+ ad platforms
        │ t=2ms
        ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Your Ad Platform                              │
│                                                                 │
│   Must do ALL of this in <10ms:                                │
│                                                                 │
│   1. Look up user profile (who is this user?)                  │
│   2. Check campaign budgets (do we have money to spend?)       │
│   3. Get user's browsing history (what are they interested in?)│
│   4. Check frequency caps (have we shown this ad too much?)    │
│   5. Run ML model (what's the predicted click probability?)    │
│   6. Calculate bid price                                        │
│   7. Return bid response                                        │
│                                                                 │
│   If you're late → you lose the auction                        │
│   If you're slow → you can't bid on enough impressions         │
└───────┬─────────────────────────────────────────────────────────┘
        │
        │ Your bid: $2.50 CPM
        │ t=8ms (must respond by t=10ms)
        ▼
┌─────────────────┐
│ Ad Exchange     │ Highest bidder wins, ad is shown
└─────────────────┘

Volume:
  - 10+ million bid requests per second globally
  - Each request needs user lookup
  - Traditional database: 5-50ms per lookup = IMPOSSIBLE
```

### Fraud Detection Challenge

```
┌─────────────────────────────────────────────────────────────────┐
│              PayPal Fraud Detection                             │
└─────────────────────────────────────────────────────────────────┘

User clicks "Pay $500"
       │
       │ Must decide in <100ms total
       ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Fraud Detection Pipeline                      │
│                                                                 │
│   Required lookups:                                             │
│                                                                 │
│   1. User profile                                               │
│      - Account age, typical transaction size                   │
│      - Historical fraud flags                                   │
│                                                                 │
│   2. Device fingerprint                                         │
│      - Have we seen this device before?                        │
│      - Is it associated with fraud?                            │
│                                                                 │
│   3. IP reputation                                              │
│      - Is this IP known for fraud?                             │
│      - Geolocation vs user's normal location                   │
│                                                                 │
│   4. Merchant risk profile                                      │
│      - Is this merchant high-risk?                             │
│      - Chargeback history                                       │
│                                                                 │
│   5. Velocity checks                                            │
│      - How many transactions in last hour?                     │
│      - How many failed attempts?                               │
│                                                                 │
│   6. ML model scoring                                           │
│      - Combine all features                                     │
│      - Output: fraud probability                               │
│                                                                 │
│   All 6 lookups + ML model < 50ms                              │
└───────┬─────────────────────────────────────────────────────────┘
        │
        ▼
   APPROVE or DECLINE

PayPal scale:
  - 1000+ transactions per second
  - Billions of user profiles
  - Trillions of device fingerprints
  - Cannot afford false negatives (fraud) or false positives (decline good users)
```

## Aerospike Solution: Hybrid Memory Architecture

### Core Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                   Aerospike Architecture                        │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                      Aerospike Cluster                          │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   Data Distribution                       │  │
│  │                                                           │  │
│  │   Data is partitioned into 4096 partitions               │  │
│  │   Each partition replicated to N nodes (configurable)    │  │
│  │                                                           │  │
│  │   Key "user_123" → hash → partition 2847 → Node 3        │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐│
│  │  Node 1    │  │  Node 2    │  │  Node 3    │  │  Node 4    ││
│  │            │  │            │  │            │  │            ││
│  │ ┌────────┐ │  │ ┌────────┐ │  │ ┌────────┐ │  │ ┌────────┐ ││
│  │ │ RAM    │ │  │ │ RAM    │ │  │ │ RAM    │ │  │ │ RAM    │ ││
│  │ │ Index  │ │  │ │ Index  │ │  │ │ Index  │ │  │ │ Index  │ ││
│  │ │        │ │  │ │        │ │  │ │        │ │  │ │        │ ││
│  │ │ 64 byte│ │  │ │ 64 byte│ │  │ │ 64 byte│ │  │ │ 64 byte│ ││
│  │ │ per key│ │  │ │ per key│ │  │ │ per key│ │  │ │ per key│ ││
│  │ └────────┘ │  │ └────────┘ │  │ └────────┘ │  │ └────────┘ ││
│  │     │      │  │     │      │  │     │      │  │     │      ││
│  │     ▼      │  │     ▼      │  │     ▼      │  │     ▼      ││
│  │ ┌────────┐ │  │ ┌────────┐ │  │ ┌────────┐ │  │ ┌────────┐ ││
│  │ │ Data   │ │  │ │ Data   │ │  │ │ Data   │ │  │ │ Data   │ ││
│  │ │ Store  │ │  │ │ Store  │ │  │ │ Store  │ │  │ │ Store  │ ││
│  │ │        │ │  │ │        │ │  │ │        │ │  │ │        │ ││
│  │ │ RAM or │ │  │ │ RAM or │ │  │ │ RAM or │ │  │ │ RAM or │ ││
│  │ │ SSD    │ │  │ │ SSD    │ │  │ │ SSD    │ │  │ │ SSD    │ ││
│  │ └────────┘ │  │ └────────┘ │  │ └────────┘ │  │ └────────┘ ││
│  └────────────┘  └────────────┘  └────────────┘  └────────────┘│
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Storage Modes

```
┌─────────────────────────────────────────────────────────────────┐
│              Aerospike Storage Modes                            │
└─────────────────────────────────────────────────────────────────┘

Mode 1: All Data in Memory (like your architecture)
─────────────────────────────────────────────────────────────────
  namespace user_profiles {
    storage-engine memory    # All in RAM
    replication-factor 2     # 2 copies
    memory-size 256G         # 256GB per node
  }

  Performance: <1ms reads, <1ms writes
  Durability: Replication only (if all replicas die, data lost)
  Use case: Cache, session data, real-time counters


Mode 2: Index in Memory, Data on SSD (Hybrid)
─────────────────────────────────────────────────────────────────
  namespace user_profiles {
    storage-engine device {
      device /dev/nvme0n1    # Data on SSD
    }
    data-in-memory false     # Only index in RAM
    memory-size 64G          # Index: 64 bytes per record
  }

  Performance: <1ms reads (index hit), ~100μs SSD read
  Durability: Full (data persisted)
  Use case: Large datasets, need persistence


Mode 3: All Data in Memory + SSD Persistence
─────────────────────────────────────────────────────────────────
  namespace user_profiles {
    storage-engine device {
      device /dev/nvme0n1
    }
    data-in-memory true      # Data in RAM AND on SSD
    memory-size 256G
  }

  Performance: <1ms (reads from RAM)
  Durability: Full (writes go to SSD)
  Use case: Your use case - fast reads, durable storage
```

## Startup Process: Loading Into Memory

### Cold Start with Data-in-Memory

```
┌─────────────────────────────────────────────────────────────────┐
│                 Aerospike Startup (data-in-memory true)         │
└─────────────────────────────────────────────────────────────────┘

Node starts with 256GB RAM, 2TB SSD
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 1: Initialize Namespaces                                  │
│                                                                 │
│ Creating namespace: user_profiles                               │
│   storage-engine: device                                        │
│   data-in-memory: true                                          │
│   memory-size: 256G                                             │
│   replication-factor: 2                                         │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 2: Load Data from SSD into RAM                            │
│                                                                 │
│ Scanning SSD for records...                                     │
│                                                                 │
│ Loading records into memory:                                    │
│ ████████████████████████████████████████ 100%                  │
│                                                                 │
│ Records loaded: 2,500,000,000 (2.5 billion)                    │
│ Index memory used: 160 GB (64 bytes × 2.5B records)            │
│ Data memory used: 220 GB                                        │
│                                                                 │
│ SSD read throughput: 3 GB/s                                     │
│ Total data: 600 GB (compressed on disk)                        │
│ Elapsed: 3 minutes 20 seconds                                   │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 3: Cluster Formation                                      │
│                                                                 │
│ Joining cluster...                                              │
│ Discovering peers: node2, node3, node4                         │
│ Negotiating partition ownership...                              │
│ Receiving partition migrations (if any)...                     │
│                                                                 │
│ Elapsed: 30 seconds                                             │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 4: Ready                                                  │
│                                                                 │
│ Node Status: ONLINE                                             │
│ Cluster Size: 4 nodes                                           │
│ Total Records: 2.5 billion (this node)                         │
│ Memory Used: 240 GB / 256 GB                                    │
│                                                                 │
│ Ready to serve requests                                         │
│ Total startup time: ~4 minutes                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Index Structure: Why 64 Bytes Per Record

```
┌─────────────────────────────────────────────────────────────────┐
│              Aerospike Primary Index (in RAM)                   │
└─────────────────────────────────────────────────────────────────┘

Every record has a 64-byte index entry in RAM:

┌─────────────────────────────────────────────────────────────────┐
│                    Index Entry (64 bytes)                       │
├─────────────────────────────────────────────────────────────────┤
│ Digest (20 bytes)     │ Hash of (namespace + set + key)        │
│ Partition ID (2 bytes)│ Which partition owns this record       │
│ Tree location (8 bytes)│ Pointer within the index tree         │
│ Generation (4 bytes)  │ Version number for conflicts           │
│ TTL (4 bytes)         │ Time-to-live expiration                │
│ Storage location      │ Where data lives (RAM address or       │
│ (16 bytes)            │ SSD block/offset)                      │
│ Flags (4 bytes)       │ Record metadata                        │
│ Reserved (6 bytes)    │ Future use                             │
└─────────────────────────────────────────────────────────────────┘

Why this matters:

2.5 billion records × 64 bytes = 160 GB of index
  - Always in RAM
  - Single memory lookup to find any record
  - O(1) access time

If data is also in memory:
  - Index lookup → RAM address → direct memory access
  - Total: ~1 memory access = <1 microsecond

If data is on SSD:
  - Index lookup → SSD block address → single SSD read
  - Total: ~100 microseconds (still very fast)
```

## Real-World Deployments

### PayPal: Fraud Detection

```
┌─────────────────────────────────────────────────────────────────┐
│              PayPal Aerospike Deployment                        │
└─────────────────────────────────────────────────────────────────┘

Use case: Real-time fraud risk scoring

Data stored:
  ┌────────────────────────────────────────────────────────────┐
  │ user_profiles (300M records)                               │
  │   user_id → {                                              │
  │     account_age, avg_transaction, fraud_history,          │
  │     typical_merchants, home_location, ...                  │
  │   }                                                        │
  │                                                            │
  │ device_fingerprints (5B records)                          │
  │   device_hash → {                                          │
  │     first_seen, users_associated, fraud_flags,            │
  │     browser_signature, ...                                 │
  │   }                                                        │
  │                                                            │
  │ ip_reputation (500M records)                              │
  │   ip_address → {                                           │
  │     risk_score, fraud_count, proxy_detected,              │
  │     geolocation, ...                                       │
  │   }                                                        │
  │                                                            │
  │ velocity_counters (real-time)                             │
  │   user:hour → transaction_count                           │
  │   device:day → transaction_count                          │
  └────────────────────────────────────────────────────────────┘

Cluster:
  - 40+ nodes
  - 2TB RAM per node (80TB total RAM)
  - 6 billion records
  - 1M+ reads/second
  - <1ms p99 latency

Query flow:
  Transaction request arrives
        │
        │ Parallel lookups (all <1ms each):
        ├──► Get user profile
        ├──► Get device fingerprint
        ├──► Get IP reputation
        ├──► Get velocity counters
        │
        ▼
  ML model scoring (<10ms)
        │
        ▼
  APPROVE/DECLINE (<50ms total)
```

### Flipkart: Session & Cart Management

```
┌─────────────────────────────────────────────────────────────────┐
│              Flipkart Aerospike Deployment                      │
└─────────────────────────────────────────────────────────────────┘

Use case: Shopping cart and session state

Challenge: Big Billion Days sale
  - 100M+ users shopping simultaneously
  - Each user: session, cart, wishlist, recently viewed
  - Must not lose cart data
  - Must be fast (users leave if slow)

Data model:
  ┌────────────────────────────────────────────────────────────┐
  │ sessions (100M active)                                     │
  │   session_id → {                                           │
  │     user_id, login_time, device, location,                │
  │     preferences, A/B test groups, ...                     │
  │   }                                                        │
  │   TTL: 30 minutes                                          │
  │                                                            │
  │ carts (50M active)                                        │
  │   user_id → {                                              │
  │     items: [{sku, qty, price, added_at}, ...],           │
  │     saved_address, payment_method, ...                    │
  │   }                                                        │
  │   TTL: 30 days                                             │
  │                                                            │
  │ product_views (500M daily)                                │
  │   user:date → [sku1, sku2, sku3, ...]                    │
  │   TTL: 7 days                                              │
  └────────────────────────────────────────────────────────────┘

Why Aerospike:
  - All data in memory: <1ms access
  - Automatic expiration (TTL): No cleanup needed
  - Survives node failures: Replicated
  - Horizontal scaling: Add nodes for capacity
```

### AdTech: User Profile Store

```
┌─────────────────────────────────────────────────────────────────┐
│              AdTech Platform (Generic)                          │
└─────────────────────────────────────────────────────────────────┘

Use case: Real-time bidding user lookup

Data:
  ┌────────────────────────────────────────────────────────────┐
  │ cookie_profiles (10B records globally)                     │
  │                                                            │
  │   cookie_id → {                                            │
  │     segments: ["tech_enthusiast", "luxury_buyer", ...],   │
  │     recent_sites: ["cnn.com", "amazon.com", ...],         │
  │     demographics: {age_range: "25-34", gender: "M"},      │
  │     purchase_intent: ["electronics", "travel"],           │
  │     frequency_caps: {                                      │
  │       "nike_campaign_123": {shown: 3, limit: 5},          │
  │       "amex_campaign_456": {shown: 1, limit: 3}           │
  │     }                                                      │
  │   }                                                        │
  │                                                            │
  │   Average record size: 2 KB                               │
  │   Total data: 20 TB                                        │
  └────────────────────────────────────────────────────────────┘

Architecture:
  - 100+ Aerospike nodes globally
  - Index in memory, data on NVMe SSD
  - Cross-datacenter replication
  - 10M+ reads/second
  - <1ms p99 latency

Why not Redis?
  - 20TB doesn't fit economically in RAM
  - Aerospike hybrid mode: Index in RAM (640GB), data on SSD
  - Still sub-millisecond with NVMe
```

## Performance Characteristics

```
┌─────────────────────────────────────────────────────────────────┐
│              Aerospike Performance                              │
└─────────────────────────────────────────────────────────────────┘

┌────────────────────────┬────────────────────────────────────────┐
│ Configuration          │ Read Latency (p99)                     │
├────────────────────────┼────────────────────────────────────────┤
│ Data in memory         │ <1 ms (typically 200-500 μs)          │
│ Index in memory,       │ <1 ms (typically 500-800 μs)          │
│ data on NVMe SSD       │                                        │
│ Index in memory,       │ 1-5 ms                                 │
│ data on SATA SSD       │                                        │
└────────────────────────┴────────────────────────────────────────┘

┌────────────────────────┬────────────────────────────────────────┐
│ Metric                 │ Typical Values                         │
├────────────────────────┼────────────────────────────────────────┤
│ Ops/second (per node)  │ 200K - 1M+                             │
│ Ops/second (cluster)   │ 10M+                                   │
│ Records per node       │ 1-10 billion                           │
│ Startup time           │ 2-10 minutes (data-in-memory)         │
│ Replication lag        │ <10 ms                                 │
└────────────────────────┴────────────────────────────────────────┘
```

## Relevance to Your Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│              Aerospike vs Verona Feed Service                   │
└─────────────────────────────────────────────────────────────────┘

Similarities:
  ✓ Load all data into memory at startup
  ✓ Sub-millisecond reads
  ✓ Persistent storage for durability
  ✓ Horizontal partitioning
  ✓ Real-time updates (like your Kafka consumers)

Differences:
  - Aerospike: Generic key-value store
  - You: Purpose-built matching engine

  - Aerospike: Network calls for each lookup
  - You: In-process memory (even faster)

  - Aerospike: Automatic TTL expiration
  - You: Manual cache management

Your architecture is actually optimal for your use case:
  - No network hop to cache
  - Custom data structures for matching
  - Simpler operational model
```

## Key Takeaways

1. **Hybrid memory works**: Index in RAM + data on SSD = fast + large capacity
2. **64 bytes per key**: Enables billions of records with manageable RAM
3. **Sub-millisecond at scale**: 10M+ ops/second is achievable
4. **Real-time decisioning**: AdTech and fraud detection prove it works
5. **Startup is acceptable**: Minutes of loading for microsecond reads

## References

- [Aerospike Architecture](https://aerospike.com/docs/architecture/)
- [PayPal Case Study](https://aerospike.com/customers/paypal/)
- [Flipkart Case Study](https://aerospike.com/customers/flipkart/)
- [Real-Time Bidding with Aerospike](https://aerospike.com/solutions/adtech/)
