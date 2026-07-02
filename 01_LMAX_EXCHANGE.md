# LMAX Exchange: In-Memory Trading System

## Overview

LMAX Exchange is a London-based financial exchange that revolutionized high-frequency trading by processing **6 million transactions per second** with **sub-microsecond latency** using a fully in-memory architecture.

## The Problem They Solved

### Traditional Exchange Architecture (Pre-LMAX)

```
┌─────────────────────────────────────────────────────────────────┐
│              Traditional Trading System                         │
└─────────────────────────────────────────────────────────────────┘

  Order arrives
       │
       ▼
  ┌─────────┐     ┌─────────┐     ┌─────────┐
  │ Gateway │────►│ App     │────►│Database │
  │         │     │ Server  │     │         │
  └─────────┘     └─────────┘     └─────────┘
                       │               │
                       │◄──────────────┘
                       │          Query matching orders
                       │          Update order status
                       │          Record trade
                       ▼
                  Response: ~10-100ms

Problems:
  - Database I/O: 5-50ms per query
  - Lock contention: Multiple threads fighting for same data
  - Network latency: App server ↔ Database
  - Unpredictable latency spikes (GC, disk flush, etc.)
```

### Why This Was Unacceptable

In trading:
- 1 millisecond delay = potential loss of millions
- Price changes 1000+ times per second
- Traders use latency as competitive advantage
- Regulatory requirement: FIFO order matching (strict ordering)

## LMAX Solution: The Disruptor Architecture

### Core Principle: Single-Threaded In-Memory Processing

```
┌─────────────────────────────────────────────────────────────────┐
│                    LMAX Architecture                            │
└─────────────────────────────────────────────────────────────────┘

                         Network I/O
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Input Disruptor                              │
│                   (Lock-Free Ring Buffer)                        │
│                                                                  │
│   Producer ──► [0][1][2][3][4][5][6][7] ──► Consumer            │
│                     ▲                                            │
│                     │                                            │
│              Pre-allocated slots                                 │
│              No garbage collection                               │
│              Cache-line optimized                                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ Single Thread
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              Business Logic Processor (BLP)                      │
│                                                                  │
│                    ┌─────────────────┐                          │
│                    │   ORDER BOOK    │                          │
│                    │   (In Memory)   │                          │
│                    │                 │                          │
│   AAPL ──────────► │  BIDS    ASKS  │                          │
│                    │  -----   ----- │                          │
│   GOOGL ─────────► │  150.05  150.10│                          │
│                    │  150.04  150.11│                          │
│   MSFT ──────────► │  150.03  150.12│                          │
│                    │   ...     ...  │                          │
│                    └─────────────────┘                          │
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │  fn process_order(order: Order) -> Vec<Event> {          │  │
│   │      let book = self.books.get_mut(order.symbol);        │  │
│   │                                                          │  │
│   │      match order.side {                                  │  │
│   │          Side::Buy => {                                  │  │
│   │              while let Some(ask) = book.best_ask() {     │  │
│   │                  if ask.price <= order.price {           │  │
│   │                      let trade = self.match(order, ask); │  │
│   │                      events.push(TradeExecuted(trade));  │  │
│   │                  } else { break; }                       │  │
│   │              }                                           │  │
│   │              if order.remaining > 0 {                    │  │
│   │                  book.bids.insert(order);                │  │
│   │                  events.push(OrderAccepted(order));      │  │
│   │              }                                           │  │
│   │          }                                               │  │
│   │          // ... similar for Sell                         │  │
│   │      }                                                   │  │
│   │      events                                              │  │
│   │  }                                                       │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│   NO LOCKS - Single thread owns all state                       │
│   NO DATABASE - Everything in memory                            │
│   NO GC PAUSES - Pre-allocated objects                          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Output Disruptor                              │
│                                                                  │
│   Events fan out to multiple consumers in parallel:             │
│                                                                  │
│   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│   │  Journaler  │  │  Replicator │  │  Publisher  │             │
│   │  (Disk)     │  │  (Standby)  │  │  (Clients)  │             │
│   └─────────────┘  └─────────────┘  └─────────────┘             │
└─────────────────────────────────────────────────────────────────┘
```

## Startup Process: Loading Everything Into Memory

### Journal-Based Recovery

```
┌─────────────────────────────────────────────────────────────────┐
│                    LMAX Startup Sequence                        │
└─────────────────────────────────────────────────────────────────┘

Step 1: Initialize Empty State
─────────────────────────────────────────────────────────────────
  let mut order_books: HashMap<Symbol, OrderBook> = HashMap::new();
  let mut positions: HashMap<Account, Position> = HashMap::new();
  let mut sequence_number: u64 = 0;

Step 2: Open Journal File
─────────────────────────────────────────────────────────────────
  Journal file contains ALL events ever processed:

  journal.dat:
  ┌─────────────────────────────────────────────────────────────┐
  │ [seq=1] OrderSubmitted { symbol: AAPL, side: Buy, ... }    │
  │ [seq=2] TradeExecuted { buyer: A, seller: B, price: 150 }  │
  │ [seq=3] OrderCancelled { order_id: 12345 }                 │
  │ [seq=4] OrderSubmitted { symbol: GOOGL, side: Sell, ... }  │
  │ ...                                                         │
  │ [seq=50000000] OrderSubmitted { ... }                      │
  └─────────────────────────────────────────────────────────────┘

Step 3: Replay All Events
─────────────────────────────────────────────────────────────────
  fn recover() {
      let journal = Journal::open("journal.dat");

      for event in journal.read_all() {
          // Apply each event to rebuild state
          match event {
              OrderSubmitted(order) => {
                  self.books[order.symbol].insert(order);
              }
              TradeExecuted(trade) => {
                  self.books[trade.symbol].remove(trade.maker_order);
                  self.positions[trade.buyer].add(trade);
                  self.positions[trade.seller].subtract(trade);
              }
              OrderCancelled(id) => {
                  self.books.remove_order(id);
              }
          }
          self.sequence_number = event.sequence;
      }

      println!("Recovered to sequence {}", self.sequence_number);
  }

Step 4: Ready to Accept New Orders
─────────────────────────────────────────────────────────────────
  // Now serving with full state in memory
  // Typical recovery: 50M events in ~60-90 seconds
```

### Snapshot Optimization

```
┌─────────────────────────────────────────────────────────────────┐
│              Snapshot + Journal Recovery                        │
└─────────────────────────────────────────────────────────────────┘

Without snapshots:
  Replay 5 years of events = hours of startup

With snapshots:
  1. Load snapshot (point-in-time state dump)
  2. Replay only events AFTER snapshot

  snapshot_2024_01_01.dat ──► [OrderBook state at midnight]
                                        │
  journal.dat (events after snapshot) ──┼──► Full current state
                                        │
  Startup time: ~60-90 seconds
```

## Why Single-Threaded?

### The Counter-Intuitive Insight

```
┌─────────────────────────────────────────────────────────────────┐
│         Multi-threaded vs Single-threaded                       │
└─────────────────────────────────────────────────────────────────┘

Multi-threaded (traditional):

  Thread 1 ──► acquire_lock() ──► read/write ──► release_lock()
                    │
                    │ BLOCKED waiting for lock
                    ▼
  Thread 2 ──► acquire_lock() ──► read/write ──► release_lock()
                    │
                    │ BLOCKED waiting for lock
                    ▼
  Thread 3 ──► acquire_lock() ──► read/write ──► release_lock()

  Problems:
  - Context switches: ~5000 cycles each
  - Cache invalidation: Data moves between CPU cores
  - Lock contention: Threads wait instead of work
  - Complexity: Deadlocks, race conditions

Single-threaded (LMAX):

  Thread 1 ──► process ──► process ──► process ──► process ──►

  - No locks needed (single owner of state)
  - Data stays in L1/L2 cache (same CPU core)
  - No context switches
  - Deterministic, reproducible behavior
```

### Mechanical Sympathy

LMAX coined the term "mechanical sympathy" - understanding hardware to write faster software:

```
┌─────────────────────────────────────────────────────────────────┐
│                  CPU Cache Architecture                         │
└─────────────────────────────────────────────────────────────────┘

  ┌─────────────────────────────────────────────────────────────┐
  │                         CPU Core 0                          │
  │  ┌─────────────┐                                            │
  │  │  L1 Cache   │  32KB, ~4 cycles latency                  │
  │  │  (private)  │                                            │
  │  └──────┬──────┘                                            │
  │         │                                                    │
  │  ┌──────▼──────┐                                            │
  │  │  L2 Cache   │  256KB, ~12 cycles latency                │
  │  │  (private)  │                                            │
  │  └──────┬──────┘                                            │
  └─────────┼───────────────────────────────────────────────────┘
            │
  ┌─────────▼───────────────────────────────────────────────────┐
  │         L3 Cache (shared)  8MB, ~40 cycles latency         │
  └─────────┬───────────────────────────────────────────────────┘
            │
  ┌─────────▼───────────────────────────────────────────────────┐
  │         Main Memory (RAM)  ~200 cycles latency              │
  └─────────────────────────────────────────────────────────────┘

LMAX optimization:
  - Keep order book in L1/L2 cache (~6GB fits in modern systems)
  - Single thread = no cache line bouncing between cores
  - Pre-fetch data before needed
  - Avoid false sharing (pad data structures to cache line size)
```

## Data Structures: The Order Book

```
┌─────────────────────────────────────────────────────────────────┐
│                  In-Memory Order Book                           │
└─────────────────────────────────────────────────────────────────┘

struct OrderBook {
    symbol: Symbol,

    // Bids sorted by price DESC, then time ASC (FIFO)
    bids: BTreeMap<(Price, Timestamp), Order>,

    // Asks sorted by price ASC, then time ASC (FIFO)
    asks: BTreeMap<(Price, Timestamp), Order>,

    // Fast lookup by order ID
    orders_by_id: HashMap<OrderId, OrderLocation>,

    // Last trade price
    last_price: Price,

    // Statistics
    volume_24h: u64,
    high_24h: Price,
    low_24h: Price,
}

// Example state:
OrderBook {
    symbol: "AAPL",

    bids: {
        (150.05, t1): Order { id: 1, qty: 1000, account: "A" },
        (150.05, t2): Order { id: 2, qty: 500, account: "B" },
        (150.04, t3): Order { id: 3, qty: 2500, account: "C" },
        (150.03, t4): Order { id: 4, qty: 800, account: "D" },
        // ... thousands of orders
    },

    asks: {
        (150.10, t5): Order { id: 5, qty: 500, account: "E" },
        (150.11, t6): Order { id: 6, qty: 1200, account: "F" },
        (150.12, t7): Order { id: 7, qty: 3000, account: "G" },
        // ... thousands of orders
    },

    orders_by_id: {
        1 => (Bids, 150.05, t1),
        2 => (Bids, 150.05, t2),
        // ... for O(1) cancel operations
    }
}
```

## Performance Numbers

```
┌─────────────────────────────────────────────────────────────────┐
│                  LMAX Performance Metrics                       │
└─────────────────────────────────────────────────────────────────┘

Throughput:
  - 6 million business transactions per second
  - On a single thread
  - On commodity hardware (not specialized trading hardware)

Latency:
  - Average: < 1 microsecond (μs)
  - 99th percentile: < 10 microseconds
  - Worst case: < 100 microseconds

For comparison:
  - Blinking your eye: 100,000 microseconds
  - Network round-trip to DB: 1,000-10,000 microseconds
  - LMAX processes 1000 orders in time of 1 DB query

Memory:
  - Entire order book: ~6 GB
  - Journal replay: 50M events in 60-90 seconds
```

## Fault Tolerance

```
┌─────────────────────────────────────────────────────────────────┐
│                  LMAX Replication                               │
└─────────────────────────────────────────────────────────────────┘

  Primary (Active)                    Secondary (Standby)
  ┌─────────────────┐                 ┌─────────────────┐
  │   Order Book    │                 │   Order Book    │
  │   (In Memory)   │                 │   (In Memory)   │
  │                 │                 │                 │
  │ Process orders  │─── Events ────► │ Apply events    │
  │ (LEADER)        │                 │ (FOLLOWER)      │
  └────────┬────────┘                 └─────────────────┘
           │
           │ Journal
           ▼
  ┌─────────────────┐
  │   Disk          │
  │   (Durability)  │
  └─────────────────┘

Failover:
  1. Primary dies
  2. Secondary already has same state (replicated)
  3. Secondary becomes Primary
  4. Continues processing from exact same sequence number
  5. Zero data loss (events were replicated before ack)
```

## Relevance to Your Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│              LMAX vs Verona Feed Service                        │
└─────────────────────────────────────────────────────────────────┘

Similarities:
  ✓ Load all state into memory at startup
  ✓ Serve reads entirely from RAM
  ✓ Persist events for recovery (Journal = Kafka + MongoDB)
  ✓ Replay to rebuild state
  ✓ Single source of truth in memory

Differences:
  - LMAX: Single-threaded (financial ordering requirement)
  - You: Multi-threaded OK (eventual consistency acceptable)

  - LMAX: Custom journal format
  - You: MongoDB + Kafka

  - LMAX: Microsecond latency critical
  - You: Millisecond latency acceptable

The pattern is the same. LMAX just pushed it to the extreme.
```

## Key Takeaways

1. **Memory is the database**: Order book lives entirely in RAM
2. **Single thread beats multi-thread**: When data fits in cache
3. **Journal for durability**: Not for reads, only for recovery
4. **Mechanical sympathy**: Understand hardware to write fast software
5. **Startup is acceptable**: Minutes of recovery for microsecond performance

## References

- [LMAX Architecture - Martin Fowler](https://martinfowler.com/articles/lmax.html)
- [Disruptor: High Performance Alternative to Bounded Queues](https://lmax-exchange.github.io/disruptor/)
- [LMAX Exchange Technical Paper](https://www.lmax.com/exchange)
