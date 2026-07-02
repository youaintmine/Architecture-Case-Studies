# DNS Infrastructure: The Internet's In-Memory Directory

## Overview

The Domain Name System (DNS) is the internet's phone book, translating human-readable domain names (google.com) to IP addresses (142.250.80.46). **Every DNS server loads its entire zone data into memory at startup** and serves all queries from RAM - handling millions of queries per second with sub-millisecond latency.

## The Problem They Solved

### DNS Query Volume

```
┌─────────────────────────────────────────────────────────────────┐
│              DNS Query Scale                                    │
└─────────────────────────────────────────────────────────────────┘

Every internet action starts with DNS:
  - You type "google.com" → DNS lookup
  - Email to user@gmail.com → DNS lookup (MX record)
  - API call to api.stripe.com → DNS lookup
  - Every image, script, CSS file → DNS lookup

Global DNS query volume:
  - ~2 trillion DNS queries per day
  - ~25 million queries per second average
  - ~100 million queries per second peak

Single resolver (Cloudflare 1.1.1.1):
  - 1+ trillion queries per day
  - 15+ million queries per second
  - Must respond in <10ms or users notice
```

### Why Disk-Based DNS Would Fail

```
┌─────────────────────────────────────────────────────────────────┐
│              If DNS Used Disk Storage                           │
└─────────────────────────────────────────────────────────────────┘

User types "google.com"
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│ DNS Server (hypothetical disk-based)                            │
│                                                                 │
│   Query: "google.com" → find IP                                │
│                                                                 │
│   1. Parse query                     0.01 ms                   │
│   2. Seek to index on disk           10-50 ms  ← Problem!      │
│   3. Read zone file                  5-20 ms   ← Problem!      │
│   4. Parse record                    0.01 ms                   │
│   5. Return response                 0.01 ms                   │
│                                                                 │
│   Total: 15-70ms per query                                     │
│                                                                 │
│   At 15M queries/second:                                       │
│   Server capacity needed: 15M × 50ms = 750,000 CPU-seconds/sec │
│   = 750,000 servers (impossible)                               │
└─────────────────────────────────────────────────────────────────┘
```

## DNS Solution: Everything in Memory

### How DNS Servers Work

```
┌─────────────────────────────────────────────────────────────────┐
│              DNS Server Architecture                            │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    DNS Authoritative Server                     │
│                  (e.g., Cloudflare, AWS Route53)                │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   Zone Data (In Memory)                   │  │
│  │                                                           │  │
│  │   HashMap<DomainName, Vec<Record>>                       │  │
│  │                                                           │  │
│  │   "google.com" → [                                       │  │
│  │       A     142.250.80.46                                │  │
│  │       A     142.250.80.47                                │  │
│  │       AAAA  2607:f8b0:4004:800::200e                    │  │
│  │       MX    10 smtp.google.com                          │  │
│  │       NS    ns1.google.com                              │  │
│  │       TXT   "v=spf1 include:_spf.google.com ~all"       │  │
│  │   ]                                                      │  │
│  │                                                           │  │
│  │   "www.google.com" → [                                   │  │
│  │       CNAME google.com                                   │  │
│  │   ]                                                      │  │
│  │                                                           │  │
│  │   "mail.google.com" → [                                  │  │
│  │       A     142.250.80.50                                │  │
│  │   ]                                                      │  │
│  │                                                           │  │
│  │   ... millions of records                                │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Query processing:                                              │
│  1. Receive UDP packet           │                             │
│  2. Parse query                  │ ~1μs                        │
│  3. Hash lookup in memory        │                             │
│  4. Build response               │ ~1μs                        │
│  5. Send UDP packet              │                             │
│                                  Total: ~2-5μs                  │
│                                                                 │
│  No disk I/O. Pure memory.                                     │
└─────────────────────────────────────────────────────────────────┘
```

### Startup: Loading Zone Files

```
┌─────────────────────────────────────────────────────────────────┐
│              DNS Server Startup (BIND example)                  │
└─────────────────────────────────────────────────────────────────┘

Server starts (BIND, PowerDNS, Knot, etc.)
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 1: Read Configuration                                     │
│                                                                 │
│ /etc/named.conf:                                                │
│   zone "example.com" {                                          │
│       type master;                                              │
│       file "/var/named/example.com.zone";                      │
│   };                                                            │
│   zone "google.com" { ... };                                   │
│   zone "cloudflare.com" { ... };                               │
│   ... hundreds of zones                                         │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 2: Parse and Load Zone Files                              │
│                                                                 │
│ Loading zone: example.com                                       │
│   Reading /var/named/example.com.zone                          │
│   Parsing 50,000 records...                                    │
│   Building in-memory index...                                   │
│   Done: 50,000 records loaded                                  │
│                                                                 │
│ Loading zone: google.com                                        │
│   Reading /var/named/google.com.zone                           │
│   Parsing 10,000,000 records...                                │
│   Building in-memory index...                                   │
│   Done: 10,000,000 records loaded                              │
│                                                                 │
│ ... repeat for all zones                                        │
│                                                                 │
│ Total records loaded: 500,000,000                              │
│ Memory used: 50 GB                                              │
│ Elapsed: 45 seconds                                             │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 3: Open Sockets and Serve                                 │
│                                                                 │
│ Binding to UDP/53 and TCP/53...                                │
│ Ready to serve queries                                          │
│                                                                 │
│ Total startup time: 47 seconds                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Zone File Format

```
┌─────────────────────────────────────────────────────────────────┐
│              Example Zone File (on disk)                        │
└─────────────────────────────────────────────────────────────────┘

/var/named/example.com.zone:
─────────────────────────────────────────────────────────────────
$TTL 3600
@       IN      SOA     ns1.example.com. admin.example.com. (
                        2024070201 ; Serial
                        3600       ; Refresh
                        600        ; Retry
                        604800     ; Expire
                        3600       ; Minimum TTL
                )

; Name servers
@       IN      NS      ns1.example.com.
@       IN      NS      ns2.example.com.

; A records
@       IN      A       93.184.216.34
www     IN      A       93.184.216.34
api     IN      A       93.184.216.35
mail    IN      A       93.184.216.36

; AAAA records (IPv6)
@       IN      AAAA    2606:2800:220:1:248:1893:25c8:1946

; Mail records
@       IN      MX      10 mail.example.com.
@       IN      MX      20 mail-backup.example.com.

; CNAME records
blog    IN      CNAME   www.example.com.
shop    IN      CNAME   shopify.example.com.

; TXT records
@       IN      TXT     "v=spf1 include:_spf.google.com ~all"
_dmarc  IN      TXT     "v=DMARC1; p=reject; rua=mailto:dmarc@example.com"

─────────────────────────────────────────────────────────────────

This file is:
  1. Read at startup
  2. Parsed into in-memory data structures
  3. Never read again (until reload/restart)
  4. All queries served from memory
```

## Major DNS Providers

### Cloudflare DNS (1.1.1.1)

```
┌─────────────────────────────────────────────────────────────────┐
│              Cloudflare DNS Architecture                        │
└─────────────────────────────────────────────────────────────────┘

Global Infrastructure:
  - 300+ data centers worldwide
  - Every data center runs DNS
  - Anycast routing (same IP, nearest server responds)

┌─────────────────────────────────────────────────────────────────┐
│                   Single Cloudflare PoP                         │
│                   (Point of Presence)                           │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                  DNS Resolver Cluster                     │  │
│  │                                                           │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐           │  │
│  │  │ Resolver 1 │ │ Resolver 2 │ │ Resolver N │           │  │
│  │  │            │ │            │ │            │           │  │
│  │  │ ┌────────┐ │ │ ┌────────┐ │ │ ┌────────┐ │           │  │
│  │  │ │ Cache  │ │ │ │ Cache  │ │ │ │ Cache  │ │           │  │
│  │  │ │ (RAM)  │ │ │ │ (RAM)  │ │ │ │ (RAM)  │ │           │  │
│  │  │ │        │ │ │ │        │ │ │ │        │ │           │  │
│  │  │ │ 100M+  │ │ │ │ 100M+  │ │ │ │ 100M+  │ │           │  │
│  │  │ │records │ │ │ │records │ │ │ │records │ │           │  │
│  │  │ └────────┘ │ │ └────────┘ │ │ └────────┘ │           │  │
│  │  └────────────┘ └────────────┘ └────────────┘           │  │
│  │                                                           │  │
│  │  Query flow:                                              │  │
│  │  1. Check local cache (memory) → 99% hit rate            │  │
│  │  2. If miss → query authoritative server                 │  │
│  │  3. Cache response → serve future queries                │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Performance:                                                   │
│  - Query latency: 5-15ms (including network)                   │
│  - Cache lookup: <1ms                                          │
│  - Queries handled: millions per second per PoP               │
└─────────────────────────────────────────────────────────────────┘

Numbers:
  - 1+ trillion queries per day
  - 25% of the internet's DNS queries
  - <15ms average response time
  - All served from in-memory cache
```

### Google Public DNS (8.8.8.8)

```
┌─────────────────────────────────────────────────────────────────┐
│              Google Public DNS                                  │
└─────────────────────────────────────────────────────────────────┘

Scale:
  - 400+ billion queries per day
  - Second largest public resolver
  - Global anycast network

Architecture:
  ┌────────────────────────────────────────────────────────────┐
  │                                                            │
  │   Client                                                   │
  │      │                                                     │
  │      │ Query: "google.com"                                │
  │      ▼                                                     │
  │   ┌──────────────────┐                                    │
  │   │ Google Edge PoP  │ ◄── Anycast routes to nearest     │
  │   │                  │                                    │
  │   │ ┌──────────────┐ │                                    │
  │   │ │ L1 Cache     │ │ ◄── Hot cache, ~90% hit rate      │
  │   │ │ (per-server) │ │     Most popular domains          │
  │   │ └──────┬───────┘ │                                    │
  │   │        │ miss    │                                    │
  │   │        ▼         │                                    │
  │   │ ┌──────────────┐ │                                    │
  │   │ │ L2 Cache     │ │ ◄── Shared cache, ~9% hit rate    │
  │   │ │ (per-PoP)    │ │     Less common domains           │
  │   │ └──────┬───────┘ │                                    │
  │   └────────┼─────────┘                                    │
  │            │ miss (~1% of queries)                        │
  │            ▼                                               │
  │   ┌──────────────────┐                                    │
  │   │ Recursive        │                                    │
  │   │ Resolution       │ ◄── Query authoritative servers   │
  │   │ (if cache miss)  │     Cache result for next time    │
  │   └──────────────────┘                                    │
  │                                                            │
  └────────────────────────────────────────────────────────────┘

All caches are in-memory:
  - L1: 10-100GB per server
  - L2: 1TB+ per PoP
  - 99%+ queries served from cache
```

### Root DNS Servers

```
┌─────────────────────────────────────────────────────────────────┐
│              Root DNS Server Network                            │
└─────────────────────────────────────────────────────────────────┘

The 13 root server identities (A through M):
  - Actually 1000+ physical servers (anycast)
  - Each loads entire root zone into memory
  - Root zone: ~2MB (very small, fits easily)

Root zone contains:
  - All TLD delegations (com, org, net, uk, jp, ...)
  - ~1500 TLDs total
  - NS records pointing to TLD servers

  ┌────────────────────────────────────────────────────────────┐
  │ Root Zone (in memory, every root server)                   │
  │                                                            │
  │ com.    IN NS a.gtld-servers.net.                         │
  │ com.    IN NS b.gtld-servers.net.                         │
  │ ...                                                        │
  │                                                            │
  │ org.    IN NS a0.org.afilias-nst.info.                   │
  │ org.    IN NS a2.org.afilias-nst.info.                   │
  │ ...                                                        │
  │                                                            │
  │ uk.     IN NS dns1.nic.uk.                               │
  │ uk.     IN NS dns2.nic.uk.                               │
  │ ...                                                        │
  │                                                            │
  │ Total: ~1500 TLDs, ~2MB data                             │
  └────────────────────────────────────────────────────────────┘

Query flow (resolving www.example.com):
  1. Query root server: "Where is .com?"
  2. Query .com server: "Where is example.com?"
  3. Query example.com server: "What is www.example.com?"

All responses come from in-memory data.
```

## Startup and Reload Mechanisms

### BIND (Most Common DNS Server)

```
┌─────────────────────────────────────────────────────────────────┐
│              BIND Startup Process                               │
└─────────────────────────────────────────────────────────────────┘

$ systemctl start named

┌─────────────────────────────────────────────────────────────────┐
│ named[1234]: starting BIND 9.18.0                              │
│ named[1234]: loading configuration from '/etc/named.conf'      │
│ named[1234]: using up to 4096 sockets                          │
│ named[1234]: loading zones                                      │
│                                                                 │
│ named[1234]: zone example.com/IN: loaded serial 2024070201    │
│ named[1234]: zone example.org/IN: loaded serial 2024070201    │
│ named[1234]: zone example.net/IN: loaded serial 2024070201    │
│ ... (thousands of zones)                                        │
│                                                                 │
│ named[1234]: all zones loaded                                  │
│ named[1234]: running                                           │
│ named[1234]: listening on IPv4 interface eth0, 10.0.0.1#53    │
│ named[1234]: listening on IPv6 interface eth0, 2001:db8::1#53 │
└─────────────────────────────────────────────────────────────────┘

Reload without restart (pick up zone changes):
$ rndc reload

┌─────────────────────────────────────────────────────────────────┐
│ named[1234]: received control channel command 'reload'         │
│ named[1234]: loading zones                                      │
│ named[1234]: zone example.com/IN: loaded serial 2024070202    │
│ named[1234]: zone example.org/IN: zone is up to date          │
│ ... (only changed zones reloaded)                              │
│ named[1234]: reload complete                                   │
└─────────────────────────────────────────────────────────────────┘

Zero downtime. Queries continue during reload.
```

### Knot DNS (High Performance)

```
┌─────────────────────────────────────────────────────────────────┐
│              Knot DNS Startup                                   │
└─────────────────────────────────────────────────────────────────┘

Knot DNS is used by many TLD operators for high performance.

Key features:
  - Multi-threaded zone loading
  - Memory-mapped zone storage option
  - On-the-fly zone compilation

Startup:
  $ knotd

  ┌───────────────────────────────────────────────────────────┐
  │ info: Knot DNS 3.2.0 starting                            │
  │ info: loaded 500 zones                                    │
  │ info: server started in 2.5 seconds                      │
  │ info: listening on 0.0.0.0@53 (UDP)                      │
  │ info: listening on 0.0.0.0@53 (TCP)                      │
  │ info: server is running                                   │
  └───────────────────────────────────────────────────────────┘

Performance:
  - 1M+ queries per second per server
  - Sub-millisecond response times
  - Used by: .cz, .nl, .eu TLD operators
```

## Performance Numbers

```
┌─────────────────────────────────────────────────────────────────┐
│              DNS Server Performance                             │
└─────────────────────────────────────────────────────────────────┘

┌────────────────────────┬────────────────────────────────────────┐
│ Server                 │ Queries/Second (QPS)                   │
├────────────────────────┼────────────────────────────────────────┤
│ BIND (single core)     │ ~50,000 QPS                           │
│ BIND (multi-core)      │ ~200,000 QPS                          │
│ Knot DNS               │ ~1,000,000 QPS                        │
│ PowerDNS               │ ~500,000 QPS                          │
│ Unbound (resolver)     │ ~100,000 QPS                          │
└────────────────────────┴────────────────────────────────────────┘

┌────────────────────────┬────────────────────────────────────────┐
│ Provider               │ Daily Queries                          │
├────────────────────────┼────────────────────────────────────────┤
│ Cloudflare (1.1.1.1)   │ 1+ trillion                           │
│ Google (8.8.8.8)       │ 400+ billion                          │
│ Quad9 (9.9.9.9)        │ 100+ billion                          │
│ Root servers (total)   │ 100+ billion                          │
└────────────────────────┴────────────────────────────────────────┘

All of this is served from in-memory data structures.
```

## Relevance to Your Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│              DNS vs Verona Feed Service                         │
└─────────────────────────────────────────────────────────────────┘

Similarities:
  ✓ Load all data into memory at startup
  ✓ Serve all reads from RAM
  ✓ Reload without restart (like your Kafka updates)
  ✓ Startup delay acceptable for runtime performance
  ✓ Simple key-value style lookups

Differences:
  - DNS: Read-only (zone files edited externally)
  - You: Read-write (Kafka updates state)

  - DNS: Simple lookup (domain → IP)
  - You: Complex matching/scoring

  - DNS: UDP/TCP protocol
  - You: HTTP/gRPC

The principle is identical:
  "Load everything into memory, serve from RAM"

DNS has proven this works at:
  - Trillions of queries per day
  - Sub-millisecond latency
  - 40+ years of reliability
```

## Key Takeaways

1. **DNS proves the pattern at global scale**: Trillions of queries/day
2. **Zone files → Memory**: Exactly like your MongoDB → Cache
3. **Startup delay is fine**: Seconds to minutes, then microsecond queries
4. **Critical infrastructure uses this**: The entire internet depends on it
5. **Simple is powerful**: Hash table lookups at wire speed

## References

- [BIND 9 Administrator Reference Manual](https://bind9.readthedocs.io/)
- [Cloudflare DNS Architecture](https://blog.cloudflare.com/dns-resolver-1-1-1-1/)
- [Root Server Technical Operations](https://root-servers.org/)
- [Knot DNS Documentation](https://www.knot-dns.cz/docs/)
