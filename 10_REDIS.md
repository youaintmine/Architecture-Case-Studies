# Redis: The Canonical In-Memory Data Store

## Overview

Redis is the most widely-used in-memory data structure store, serving as a database, cache, and message broker. It **loads entire datasets into RAM at startup** and keeps all data in memory during operation, achieving **sub-millisecond latency** for millions of operations per second.

## The Problem They Solved

### The Caching Gap

```
┌─────────────────────────────────────────────────────────────────┐
│              Before Redis: The Memcached Era                    │
└─────────────────────────────────────────────────────────────────┘

Web application with database bottleneck:

  Request ──► App Server ──► Database
                               │
                               │ Every read = disk I/O
                               │ 5-50ms per query
                               │ Limited connections
                               ▼
                          BOTTLENECK

Solution attempt: Memcached (simple key-value cache)

  Request ──► App Server ──► Memcached ──► Database
                               │              │
                               │              │ Cache miss
                               │◄─────────────┘
                               │
                          Fast (1ms)

Problems with Memcached:
  - Only strings (no data structures)
  - No persistence (restart = empty cache)
  - No replication
  - Limited operations (get/set only)
```

### Redis Solution

```
┌─────────────────────────────────────────────────────────────────┐
│              Redis: More Than a Cache                           │
└─────────────────────────────────────────────────────────────────┘

Redis provides:
  1. Rich data structures (not just strings)
  2. Persistence (RDB snapshots, AOF log)
  3. Replication (master-replica)
  4. Pub/Sub messaging
  5. Lua scripting
  6. Transactions

All while being:
  - In-memory (microsecond operations)
  - Single-threaded (no lock contention)
  - Simple protocol (easy to implement clients)
```

## Redis Memory Architecture

### Data Structures in Memory

```
┌─────────────────────────────────────────────────────────────────┐
│              Redis In-Memory Data Structures                    │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    Redis Server Memory                          │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   Main Dictionary                         │  │
│  │                                                           │  │
│  │   HashMap<Key, RedisObject>                              │  │
│  │                                                           │  │
│  │   "user:1001" ──────► String("John Doe")                │  │
│  │   "session:abc123" ─► String("{\"user_id\":1001}")      │  │
│  │   "user:1001:friends"► Set([1002, 1003, 1004])          │  │
│  │   "leaderboard" ────► SortedSet([                       │  │
│  │                          (1000, "player_a"),             │  │
│  │                          (950, "player_b"),              │  │
│  │                          (900, "player_c")               │  │
│  │                       ])                                  │  │
│  │   "user:1001:profile"► Hash({                           │  │
│  │                          "name": "John",                 │  │
│  │                          "email": "john@...",            │  │
│  │                          "age": "30"                      │  │
│  │                       })                                  │  │
│  │   "notifications" ──► List([msg1, msg2, msg3])          │  │
│  │   "active_users" ───► HyperLogLog(~100000 unique)       │  │
│  │   "geo:restaurants" ► GeoSet([                          │  │
│  │                          (lat, lng, "pizza_place"),      │  │
│  │                          (lat, lng, "sushi_bar")         │  │
│  │                       ])                                  │  │
│  │                                                           │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   Expires Dictionary                      │  │
│  │                                                           │  │
│  │   HashMap<Key, ExpirationTime>                           │  │
│  │                                                           │  │
│  │   "session:abc123" ──► 1720000000 (Unix timestamp)       │  │
│  │   "cache:product:42" ► 1719999000                        │  │
│  │                                                           │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Memory overhead per key: ~70 bytes + key + value              │
│  1 million keys × 1KB values = ~1.1 GB                         │
└─────────────────────────────────────────────────────────────────┘
```

### Memory Optimization Techniques

```
┌─────────────────────────────────────────────────────────────────┐
│              Redis Memory Optimizations                         │
└─────────────────────────────────────────────────────────────────┘

1. Small Integer Sharing
   ───────────────────────────────────────────────────────────────
   Integers 0-9999 are pre-allocated and shared:

   SET counter1 100  ──► Points to shared "100" object
   SET counter2 100  ──► Points to SAME shared object

   Memory saved: Millions of objects for common values


2. Small Collections Use Compact Encoding
   ───────────────────────────────────────────────────────────────
   Small lists/sets/hashes use ziplist (contiguous memory):

   HSET user name "John" age "30"

   Full HashMap: ~200 bytes overhead
   Ziplist:      ~50 bytes total

   Threshold configurable:
     hash-max-ziplist-entries 512
     hash-max-ziplist-value 64


3. String Encoding
   ───────────────────────────────────────────────────────────────
   SET key "12345"

   If parseable as integer: Store as integer (8 bytes)
   If short string: Embed in object header
   If long string: Allocate separate buffer


4. LRU/LFU Approximation
   ───────────────────────────────────────────────────────────────
   Instead of exact LRU (expensive), Redis samples:

   maxmemory-samples 5  # Check 5 random keys
   Evict the least recently used among samples

   Good enough for cache eviction, uses 24 bits per key
```

## Startup: Loading Data from Disk

### RDB Snapshot Loading

```
┌─────────────────────────────────────────────────────────────────┐
│              Redis Startup with RDB                             │
└─────────────────────────────────────────────────────────────────┘

Redis starts:
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 1: Check for Persistence Files                            │
│                                                                 │
│ Looking for dump.rdb...                                        │
│ Found: /var/lib/redis/dump.rdb (10 GB)                        │
│ RDB version: 9                                                  │
│ Created: 2024-07-02 05:00:00                                   │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 2: Load RDB into Memory                                   │
│                                                                 │
│ Loading RDB file...                                             │
│                                                                 │
│ Progress: ████████████████████████████████████████ 100%        │
│                                                                 │
│ Keys loaded: 50,000,000                                        │
│ Memory used: 35 GB                                              │
│ Load time: 45 seconds                                           │
│                                                                 │
│ Note: RDB is compact binary format                             │
│       10 GB file → 35 GB in memory (includes overhead)         │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 3: Ready to Serve                                         │
│                                                                 │
│ Server initialized                                              │
│ Accepting connections on port 6379                             │
│                                                                 │
│ DB 0: 50000000 keys                                            │
│ Memory: 35 GB used                                              │
│ Startup complete in 47 seconds                                  │
└─────────────────────────────────────────────────────────────────┘
```

### AOF (Append-Only File) Loading

```
┌─────────────────────────────────────────────────────────────────┐
│              Redis Startup with AOF                             │
└─────────────────────────────────────────────────────────────────┘

AOF contains every write command:

appendonly.aof:
  *3\r\n$3\r\nSET\r\n$4\r\nkey1\r\n$5\r\nvalue\r\n
  *3\r\n$3\r\nSET\r\n$4\r\nkey2\r\n$5\r\nvalue\r\n
  *2\r\n$4\r\nINCR\r\n$7\r\ncounter\r\n
  ... millions of commands ...

Startup with AOF:
┌─────────────────────────────────────────────────────────────────┐
│ Loading AOF file (50 GB, 500M commands)                        │
│                                                                 │
│ Replaying commands:                                             │
│ ████████████████████████████████████████ 100%                  │
│                                                                 │
│ Commands replayed: 500,000,000                                 │
│ Final keys: 50,000,000 (many overwrites)                       │
│ Load time: 10 minutes                                           │
│                                                                 │
│ AOF is slower but more durable (every write logged)           │
└─────────────────────────────────────────────────────────────────┘

Hybrid (RDB + AOF):
  1. Load RDB snapshot (fast, ~45 seconds)
  2. Replay AOF from after snapshot (~30 seconds)
  3. Total: ~75 seconds (best of both worlds)
```

### Background Persistence

```
┌─────────────────────────────────────────────────────────────────┐
│              Redis Persistence (While Running)                  │
└─────────────────────────────────────────────────────────────────┘

RDB Snapshot (point-in-time):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   Main Process              Fork                               │
│   (serving clients)         (background save)                   │
│        │                         │                              │
│        │───── fork() ───────────►│                              │
│        │                         │                              │
│        │  Continues serving      │  Writes memory to disk      │
│        │  Copy-on-Write          │  dump.rdb.temp              │
│        │                         │                              │
│        │                         │  Progress: ████████ 100%    │
│        │                         │                              │
│        │                         │  Rename to dump.rdb         │
│        │◄──── exit ─────────────│                              │
│        │                                                        │
│   Zero downtime during save                                     │
│   Memory overhead: Only modified pages copied                   │
└─────────────────────────────────────────────────────────────────┘

AOF (continuous log):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   Client: SET key value                                        │
│        │                                                        │
│        ▼                                                        │
│   1. Execute in memory                                         │
│   2. Append to AOF buffer                                      │
│   3. Return OK to client                                       │
│        │                                                        │
│        ▼                                                        │
│   Background: fsync AOF buffer to disk                         │
│   (configurable: every second, every write, or never)          │
│                                                                 │
│   appendfsync everysec  ← Recommended (1 second data loss max) │
└─────────────────────────────────────────────────────────────────┘
```

## Single-Threaded Model

```
┌─────────────────────────────────────────────────────────────────┐
│              Why Single-Threaded Works                          │
└─────────────────────────────────────────────────────────────────┘

Redis is single-threaded for command execution:

┌─────────────────────────────────────────────────────────────────┐
│                   Event Loop                                    │
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │  while (true) {                                         │  │
│   │      // Check for network events (non-blocking)        │  │
│   │      events = epoll_wait(fd, ...);                     │  │
│   │                                                         │  │
│   │      for (event in events) {                           │  │
│   │          if (event.type == READ) {                     │  │
│   │              command = parse_command(event.data);      │  │
│   │              result = execute_command(command);        │  │
│   │              queue_response(event.client, result);     │  │
│   │          }                                              │  │
│   │          if (event.type == WRITE) {                    │  │
│   │              send_response(event.client);              │  │
│   │          }                                              │  │
│   │      }                                                  │  │
│   │                                                         │  │
│   │      // Process time events (expiry, etc.)             │  │
│   │      process_time_events();                            │  │
│   │  }                                                      │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│   Why this is FAST:                                            │
│   - No locks (single thread owns all data)                     │
│   - No context switches                                        │
│   - CPU cache stays hot                                        │
│   - Simple, predictable performance                            │
│                                                                 │
│   Throughput: 100,000+ ops/sec on single core                  │
│   Latency: <1ms for most operations                            │
└─────────────────────────────────────────────────────────────────┘

Recent versions (6.0+) have I/O threads:
  - Main thread: Execute commands (still single-threaded)
  - I/O threads: Read from network, write to network
  - Result: Higher throughput, same consistency model
```

## Real-World Use Cases

### Session Store

```
┌─────────────────────────────────────────────────────────────────┐
│              Redis as Session Store                             │
└─────────────────────────────────────────────────────────────────┘

// Store session on login
SET session:abc123 '{"user_id":1001,"role":"admin"}' EX 3600

// Check session on every request (1ms)
GET session:abc123

// Extend session on activity
EXPIRE session:abc123 3600

Scale:
  - 10 million active sessions
  - 1 KB per session
  - Total: 10 GB RAM
  - 100,000 session checks per second
  - P99 latency: <1ms
```

### Real-Time Leaderboard

```
┌─────────────────────────────────────────────────────────────────┐
│              Redis Sorted Set Leaderboard                       │
└─────────────────────────────────────────────────────────────────┘

// Add/update player score
ZADD leaderboard 1500 player_123

// Get player rank (O(log N))
ZREVRANK leaderboard player_123
// Result: 42 (43rd place)

// Get top 10 (O(log N + 10))
ZREVRANGE leaderboard 0 9 WITHSCORES
// Result: [(player_1, 2500), (player_2, 2400), ...]

// Get players around you
ZREVRANGE leaderboard 40 50 WITHSCORES

Scale:
  - 100 million players
  - Updates: 10,000/sec
  - Queries: 50,000/sec
  - Memory: ~4 GB
  - Operations: <1ms each
```

### Rate Limiting

```
┌─────────────────────────────────────────────────────────────────┐
│              Redis Rate Limiter                                 │
└─────────────────────────────────────────────────────────────────┘

// Sliding window rate limit: 100 requests per minute

function is_rate_limited(user_id):
    key = f"ratelimit:{user_id}"
    now = current_timestamp_ms()
    window_start = now - 60000  // 1 minute ago

    // Atomic operations via MULTI/EXEC or Lua script
    MULTI
    ZREMRANGEBYSCORE key 0 window_start  // Remove old entries
    ZADD key now now                      // Add current request
    ZCARD key                             // Count requests in window
    EXPIRE key 60                         // Cleanup
    EXEC

    count = result[2]
    return count > 100  // Rate limited if > 100

Scale:
  - 1 million users
  - 100,000 requests/sec
  - Each check: <0.5ms
  - Memory: ~500 MB
```

### Pub/Sub Messaging

```
┌─────────────────────────────────────────────────────────────────┐
│              Redis Pub/Sub                                      │
└─────────────────────────────────────────────────────────────────┘

Publisher:
  PUBLISH notifications:user_1001 "You have a new message!"

Subscribers (connected clients):
  SUBSCRIBE notifications:user_1001

  // Client receives:
  // ["message", "notifications:user_1001", "You have a new message!"]

Use case: Real-time notifications
  - 1 million connected subscribers
  - 10,000 messages/second
  - Delivery: <10ms to all subscribers

Note: Pub/Sub is fire-and-forget (no persistence)
      For durable queues, use Redis Streams
```

## Replication and Clustering

```
┌─────────────────────────────────────────────────────────────────┐
│              Redis Cluster (Sharding)                           │
└─────────────────────────────────────────────────────────────────┘

16384 hash slots distributed across nodes:

┌─────────────────────────────────────────────────────────────────┐
│                   Redis Cluster (6 nodes)                       │
│                                                                 │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐   │
│  │ Master 1       │  │ Master 2       │  │ Master 3       │   │
│  │ Slots 0-5460   │  │ Slots 5461-10922│ │ Slots 10923-16383│  │
│  │                │  │                │  │                │   │
│  │ 20M keys       │  │ 18M keys       │  │ 22M keys       │   │
│  │ 50 GB RAM      │  │ 45 GB RAM      │  │ 55 GB RAM      │   │
│  └───────┬────────┘  └───────┬────────┘  └───────┬────────┘   │
│          │                   │                   │             │
│          ▼                   ▼                   ▼             │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐   │
│  │ Replica 1      │  │ Replica 2      │  │ Replica 3      │   │
│  │ (async copy)   │  │ (async copy)   │  │ (async copy)   │   │
│  └────────────────┘  └────────────────┘  └────────────────┘   │
│                                                                 │
│  Total: 60M keys, 150 GB RAM, 600K ops/sec                    │
└─────────────────────────────────────────────────────────────────┘

Key routing:
  slot = CRC16(key) % 16384
  node = slot_to_node[slot]
  // Client redirected if wrong node
```

## Relevance to Your Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│              Redis vs Verona Feed Service                       │
└─────────────────────────────────────────────────────────────────┘

Similarities:
  ✓ All data in memory
  ✓ Load from persistence at startup
  ✓ Sub-millisecond operations
  ✓ Single-threaded command execution
  ✓ Persistence is async/background

Key Difference:
  - Redis: Separate process, network hop required
  - You: In-process memory, no network hop

Performance comparison:
  - Redis GET: ~0.1-0.5ms (includes network)
  - Your cache.get(): ~0.001ms (direct memory)

  Your approach is faster for your use case because:
  - No serialization/deserialization
  - No network round-trip
  - Native Rust data structures

When to use Redis instead:
  - Multiple services need same data
  - Data doesn't fit in single server
  - Need Redis-specific features (pub/sub, Lua, etc.)
```

## Key Takeaways

1. **Memory-first, persist second**: All ops on RAM, disk is backup
2. **Single-threaded simplicity**: No locks, predictable performance
3. **Rich data structures**: Not just key-value, sets/lists/sorted sets
4. **RDB for speed, AOF for durability**: Choose your trade-off
5. **Fork for snapshots**: Zero-downtime persistence

## References

- [Redis Documentation](https://redis.io/documentation)
- [Redis Internals](https://redis.io/topics/internals)
- [Redis Persistence](https://redis.io/topics/persistence)
- [Redis Cluster Specification](https://redis.io/topics/cluster-spec)
- [Antirez (Redis creator) Blog](http://antirez.com/)
