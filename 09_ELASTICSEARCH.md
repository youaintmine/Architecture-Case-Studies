# Elasticsearch: Search at Scale with In-Memory Acceleration

## Overview

Elasticsearch is a distributed search engine that achieves sub-second query performance across petabytes of data by **loading indexes and frequently-accessed data into memory at startup**. While data lives on disk, the critical path for search goes through carefully managed in-memory structures.

## The Problem They Solved

### Search Performance Challenge

```
┌─────────────────────────────────────────────────────────────────┐
│              Search Query Complexity                            │
└─────────────────────────────────────────────────────────────────┘

User searches: "red shoes size 10 under $100"

Traditional database:
  SELECT * FROM products
  WHERE color = 'red'
    AND category = 'shoes'
    AND size = 10
    AND price < 100
  ORDER BY relevance;

  - Full table scan of millions of products
  - Multiple B-tree index lookups
  - Slow sorting
  - Result: 500ms - 5 seconds

Elasticsearch:
  - Pre-built inverted indexes (in memory)
  - Boolean operations on posting lists
  - Pre-computed relevance scores
  - Result: 10-50ms
```

### The Index Structure

```
┌─────────────────────────────────────────────────────────────────┐
│              Inverted Index (Core Concept)                      │
└─────────────────────────────────────────────────────────────────┘

Documents:
  Doc 1: "red leather shoes for men"
  Doc 2: "blue running shoes"
  Doc 3: "red high heels"
  Doc 4: "men's red sneakers"

Inverted Index (maps terms → documents):

  ┌────────────┬─────────────────────────────┐
  │ Term       │ Posting List (Doc IDs)      │
  ├────────────┼─────────────────────────────┤
  │ red        │ [1, 3, 4]                   │
  │ blue       │ [2]                         │
  │ shoes      │ [1, 2]                      │
  │ leather    │ [1]                         │
  │ running    │ [2]                         │
  │ heels      │ [3]                         │
  │ sneakers   │ [4]                         │
  │ men        │ [1, 4]                      │
  │ high       │ [3]                         │
  └────────────┴─────────────────────────────┘

Query: "red shoes"
  1. Look up "red" → [1, 3, 4]       (O(1) hash lookup)
  2. Look up "shoes" → [1, 2]        (O(1) hash lookup)
  3. Intersect: [1, 3, 4] ∩ [1, 2] = [1]
  4. Return Doc 1

Time: ~1 microsecond (if index is in memory)
```

## Elasticsearch Memory Architecture

### What Lives in Memory

```
┌─────────────────────────────────────────────────────────────────┐
│              Elasticsearch Memory Layout                        │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                   Elasticsearch Node (64 GB heap)               │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    JVM Heap (31 GB)                       │  │
│  │                                                           │  │
│  │  ┌────────────────────────────────────────────────────┐  │  │
│  │  │ Field Data Cache (10 GB)                           │  │  │
│  │  │                                                     │  │  │
│  │  │ Used for:                                          │  │  │
│  │  │   - Sorting results                                │  │  │
│  │  │   - Aggregations (facets)                          │  │  │
│  │  │   - Script field access                            │  │  │
│  │  │                                                     │  │  │
│  │  │ Contains:                                           │  │  │
│  │  │   price: [99.99, 149.99, 79.99, ...]              │  │  │
│  │  │   category: ["shoes", "shirts", ...]              │  │  │
│  │  │   brand: ["nike", "adidas", ...]                  │  │  │
│  │  └────────────────────────────────────────────────────┘  │  │
│  │                                                           │  │
│  │  ┌────────────────────────────────────────────────────┐  │  │
│  │  │ Query Cache (5 GB)                                 │  │  │
│  │  │                                                     │  │  │
│  │  │ Cached filter results:                             │  │  │
│  │  │   "category:shoes" → BitSet[1,0,1,0,1,1,0,...]    │  │  │
│  │  │   "price<100" → BitSet[1,1,0,1,0,0,1,...]         │  │  │
│  │  └────────────────────────────────────────────────────┘  │  │
│  │                                                           │  │
│  │  ┌────────────────────────────────────────────────────┐  │  │
│  │  │ Request Cache (2 GB)                               │  │  │
│  │  │                                                     │  │  │
│  │  │ Full query results:                                │  │  │
│  │  │   hash(query) → [doc1, doc2, doc3, ...]           │  │  │
│  │  └────────────────────────────────────────────────────┘  │  │
│  │                                                           │  │
│  │  ┌────────────────────────────────────────────────────┐  │  │
│  │  │ Other (14 GB)                                      │  │  │
│  │  │   - Indexing buffers                               │  │  │
│  │  │   - Network buffers                                │  │  │
│  │  │   - Query execution                                │  │  │
│  │  └────────────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │             OS Page Cache (33 GB)                         │  │
│  │                                                           │  │
│  │  Lucene segment files memory-mapped:                     │  │
│  │                                                           │  │
│  │  ┌─────────────────────────────────────────────────────┐ │  │
│  │  │ Inverted Index (.tip, .tim, .doc)                   │ │  │
│  │  │                                                      │ │  │
│  │  │ Term dictionary: HashMap<Term, TermInfo>            │ │  │
│  │  │ Posting lists: Compressed doc ID arrays            │ │  │
│  │  │ Frequencies: Term occurrence counts                 │ │  │
│  │  │ Positions: Where terms appear in documents          │ │  │
│  │  └─────────────────────────────────────────────────────┘ │  │
│  │                                                           │  │
│  │  ┌─────────────────────────────────────────────────────┐ │  │
│  │  │ Doc Values (.dvd, .dvm)                             │ │  │
│  │  │                                                      │ │  │
│  │  │ Column-oriented storage for sorting/aggregations    │ │  │
│  │  │ price: [99.99, 149.99, 79.99, ...]                 │ │  │
│  │  │ date: [2024-01-01, 2024-01-02, ...]                │ │  │
│  │  └─────────────────────────────────────────────────────┘ │  │
│  │                                                           │  │
│  │  ┌─────────────────────────────────────────────────────┐ │  │
│  │  │ Stored Fields (.fdt)                                │ │  │
│  │  │                                                      │ │  │
│  │  │ Original document content (compressed)              │ │  │
│  │  └─────────────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Memory-Mapped Files (The Secret)

```
┌─────────────────────────────────────────────────────────────────┐
│              Memory-Mapped Lucene Segments                      │
└─────────────────────────────────────────────────────────────────┘

Elasticsearch uses memory-mapped files (mmap):

┌─────────────────────────────────────────────────────────────────┐
│                    How mmap Works                               │
│                                                                 │
│   Application          Virtual Memory          Disk             │
│   ────────────         ──────────────          ────             │
│                                                                 │
│   index.read()  ──►   [Page Table]  ──►   index.lucene         │
│                           │                                     │
│                           ▼                                     │
│                       ┌───────┐                                │
│                       │ Page  │◄── If page in RAM, return      │
│                       │ Cache │                                │
│                       └───────┘                                │
│                           │                                     │
│                           ▼                                     │
│                       [Page Fault]──► Load from disk           │
│                                       Cache in RAM              │
│                                       Return to app             │
│                                                                 │
│   Result: App code looks like memory access                    │
│           OS handles caching transparently                     │
│           Hot data stays in RAM automatically                  │
└─────────────────────────────────────────────────────────────────┘

Why this works:
  - Index file = 100 GB on disk
  - Available RAM = 64 GB
  - OS caches most frequently accessed pages
  - 80% of queries hit 20% of data (hot data in RAM)
  - Query for popular terms: ~1ms (cached)
  - Query for rare terms: ~10ms (page fault, disk read)
```

## Startup: Loading Indexes

### Node Startup Sequence

```
┌─────────────────────────────────────────────────────────────────┐
│              Elasticsearch Node Startup                         │
└─────────────────────────────────────────────────────────────────┘

Node process starts:
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 1: JVM Initialization                                     │
│                                                                 │
│ Starting JVM with -Xms31g -Xmx31g...                           │
│ Pre-allocating heap...                                          │
│ Loading Elasticsearch classes...                               │
│                                                                 │
│ Elapsed: 10 seconds                                             │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 2: Open Lucene Indexes (mmap)                             │
│                                                                 │
│ Opening index: products                                         │
│   Shard 0: 50 GB, 10M documents ████████████████████ [mmap]    │
│   Shard 1: 48 GB, 9.5M documents ████████████████████ [mmap]   │
│   Shard 2: 52 GB, 10.5M documents ████████████████████ [mmap]  │
│   ...                                                           │
│                                                                 │
│ Opening index: logs-2024-07                                    │
│   Shard 0: 100 GB, 500M documents ████████████████████ [mmap]  │
│   ...                                                           │
│                                                                 │
│ Total shards: 500                                               │
│ Total index size: 2 TB                                          │
│ Memory mapped: 2 TB (virtual, not physical)                    │
│                                                                 │
│ Elapsed: 30 seconds (just opening files, not loading)          │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 3: Join Cluster                                           │
│                                                                 │
│ Discovering master node...                                      │
│ Joining cluster: production-search                             │
│ Receiving cluster state...                                      │
│ Shard allocation in progress...                                │
│                                                                 │
│ Elapsed: 20 seconds                                             │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 4: Warm Up (Optional but Recommended)                     │
│                                                                 │
│ Pre-loading hot data into page cache:                          │
│                                                                 │
│ Warming index: products                                         │
│   Loading term dictionaries: ████████████████████ done         │
│   Loading doc values (price, category): ████████████████████   │
│   Priming field data cache: ████████████████████ done          │
│                                                                 │
│ Elapsed: 5 minutes                                              │
│                                                                 │
│ After warmup:                                                   │
│   OS page cache: 60 GB utilized                                │
│   Query latency: 10-50ms (vs 200ms+ cold)                      │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 5: Ready to Serve                                         │
│                                                                 │
│ Node status: GREEN                                              │
│ Cluster: production-search (10 nodes)                          │
│ Indices: 50                                                     │
│ Total docs: 5 billion                                           │
│ Total size: 20 TB                                               │
│                                                                 │
│ Total startup: ~6 minutes                                       │
│ (First queries may still be slower until cache warms up)       │
└─────────────────────────────────────────────────────────────────┘
```

### Index Warmup API

```
┌─────────────────────────────────────────────────────────────────┐
│              Elasticsearch Warmup                               │
└─────────────────────────────────────────────────────────────────┘

// Force load specific fields into memory

// Warm up field data (for sorting/aggregations)
POST /products/_cache/field_data
{
  "fields": ["price", "category", "brand", "rating"]
}

// Run representative queries to warm query cache
POST /products/_search
{
  "query": { "match_all": {} },
  "size": 0,
  "aggs": {
    "categories": { "terms": { "field": "category" } },
    "price_ranges": { "range": { "field": "price", "ranges": [...] } }
  }
}

// Pre-warm specific filters
POST /products/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term": { "in_stock": true } },
        { "range": { "price": { "lt": 100 } } }
      ]
    }
  },
  "size": 0
}

// After warmup:
// - Field data loaded: 10 GB in JVM heap
// - Common queries cached: 5 GB in query cache
// - Index files in page cache: 60 GB
// - First query to any cached data: <10ms
```

## Query Execution: Memory-First

```
┌─────────────────────────────────────────────────────────────────┐
│              Query Execution Path                               │
└─────────────────────────────────────────────────────────────────┘

User searches: "nike running shoes" with filter price < 100

┌─────────────────────────────────────────────────────────────────┐
│ Step 1: Query Cache Check (0.1ms)                               │
│                                                                 │
│   hash("nike running shoes + price<100") → cache lookup         │
│   Result: MISS (query not cached)                              │
└─────────────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 2: Filter Cache Check (0.2ms)                              │
│                                                                 │
│   cache.get("price<100") → BitSet found!                       │
│   [1,0,1,1,0,0,1,0,1,1,...] (10M bits)                        │
│                                                                 │
│   Cached from previous query                                   │
└─────────────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 3: Term Dictionary Lookup (0.5ms)                          │
│                                                                 │
│   Memory-mapped term index (.tip file)                         │
│                                                                 │
│   "nike" → TermInfo { docFreq: 50000, postings: offset_1 }    │
│   "running" → TermInfo { docFreq: 120000, postings: offset_2 } │
│   "shoes" → TermInfo { docFreq: 500000, postings: offset_3 }  │
│                                                                 │
│   All in page cache → memory speed                             │
└─────────────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 4: Posting List Intersection (1ms)                         │
│                                                                 │
│   Load posting lists (doc IDs with term):                      │
│   "nike": [1, 5, 12, 45, 89, 102, ...]                        │
│   "running": [2, 5, 7, 12, 45, 78, ...]                       │
│   "shoes": [1, 3, 5, 12, 45, 67, ...]                         │
│                                                                 │
│   Intersect: [5, 12, 45, ...] (docs with ALL terms)           │
│   Apply filter: AND with price<100 BitSet                      │
│   Result: [5, 45, ...] (1000 matching docs)                   │
└─────────────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 5: Scoring (2ms)                                           │
│                                                                 │
│   For each matching doc, calculate BM25 score:                 │
│   score = Σ(tf * idf * fieldLength)                            │
│                                                                 │
│   Frequencies loaded from .doc files (in page cache)           │
│   Field norms from memory-mapped files                         │
│                                                                 │
│   Top 10 by score: [45, 5, 102, 89, 12, ...]                  │
└─────────────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 6: Fetch Documents (1ms)                                   │
│                                                                 │
│   Load stored fields (.fdt) for top 10 docs                    │
│   Decompress JSON source                                        │
│   Build response                                                │
│                                                                 │
│   Total query time: ~5ms                                        │
└─────────────────────────────────────────────────────────────────┘
```

## Real-World Scale

```
┌─────────────────────────────────────────────────────────────────┐
│              Elasticsearch at Scale                             │
└─────────────────────────────────────────────────────────────────┘

Example: E-commerce search (like Amazon)

Cluster:
  - 50 data nodes
  - 1 TB RAM each (50 TB total)
  - 10 TB SSD each (500 TB total)

Data:
  - 1 billion products
  - 100 fields per product
  - 500 GB index size
  - Replicated 2x = 1 TB actual

Query volume:
  - 50,000 searches per second
  - P50 latency: 15ms
  - P99 latency: 100ms

Memory utilization:
  - JVM heap: 31 GB per node (field data, caches)
  - Page cache: 900+ GB per node (indexes)
  - Most queries served entirely from RAM
```

## Relevance to Your Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│              Elasticsearch vs Verona Feed Service               │
└─────────────────────────────────────────────────────────────────┘

Similarities:
  ✓ Load data into memory at startup (warmup)
  ✓ Serve queries from memory-resident data
  ✓ Accept startup delay for query performance
  ✓ Memory-mapped/page cache for large datasets

Differences:
  - ES: Disk-based with memory acceleration
  - You: Pure in-memory (smaller dataset)

  - ES: Generic search engine
  - You: Purpose-built matching

  - ES: Complex query language (DSL)
  - You: Simple cache lookups

Your architecture is simpler because:
  - Dataset fits entirely in RAM
  - No need for mmap/page cache complexity
  - Direct data structure access (faster)
```

## Key Takeaways

1. **Memory-mapped files**: Let OS manage caching transparently
2. **Warmup matters**: Cold caches = slow queries
3. **Multiple cache layers**: Field data, query cache, request cache
4. **Inverted indexes**: Enable O(1) term lookups
5. **Pre-computation**: Build indexes ahead of query time

## References

- [Elasticsearch: The Definitive Guide](https://www.elastic.co/guide/en/elasticsearch/guide/current/index.html)
- [Lucene Internals](https://lucene.apache.org/core/documentation.html)
- [Elasticsearch Memory Management](https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-fielddata.html)
- [Elasticsearch Performance Tuning](https://www.elastic.co/guide/en/elasticsearch/reference/current/tune-for-search-speed.html)
