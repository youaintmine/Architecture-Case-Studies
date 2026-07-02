# Discord: Real-Time Communication at Scale

## Overview

Discord is a real-time communication platform serving **200+ million monthly active users** across millions of servers (guilds). Each server's state - members, channels, permissions, presence - is **kept entirely in memory** using Elixir/Erlang processes, enabling real-time message delivery and instant permission checks.

## The Problem They Solved

### Real-Time Requirements

```
┌─────────────────────────────────────────────────────────────────┐
│              Discord Real-Time Challenges                       │
└─────────────────────────────────────────────────────────────────┘

When you send a message in a server with 500,000 members:
  1. Verify you have permission to post (check roles, channel perms)
  2. Store the message
  3. Deliver to all online members in that channel
  4. Update presence ("User is typing...")
  5. Process @mentions, embeds, reactions

All of this must happen in <100ms or users notice lag.

Traditional approach (database per operation):
  - Check permission: 5-20ms (database query)
  - Store message: 5-10ms (database write)
  - Get online members: 50-200ms (database query, 500K members!)
  - Send to each: network latency

  Total: 200-500ms minimum = Unacceptably slow

Database queries for 500K members on every message = impossible
```

### Presence Updates at Scale

```
┌─────────────────────────────────────────────────────────────────┐
│              Presence Update Problem                            │
└─────────────────────────────────────────────────────────────────┘

User goes from "Online" to "Away":
  - User is in 100 servers
  - Average 10,000 members per server who might see the update
  - = 1,000,000 potential presence updates

If this requires database queries:
  - Query each server's member list
  - Determine who's online and subscribed
  - Send updates

  Database approach: Seconds of delay, massive load

Discord approach:
  - User's presence is in memory
  - Each server process knows its online members (in memory)
  - Update propagates through in-memory processes
  - <100ms total
```

## Discord Solution: Erlang/Elixir Processes

### Core Architecture: One Process Per Guild

```
┌─────────────────────────────────────────────────────────────────┐
│              Discord Guild Process Architecture                 │
└─────────────────────────────────────────────────────────────────┘

Each Discord server (guild) is a separate Erlang process:

┌─────────────────────────────────────────────────────────────────┐
│                    Elixir/Erlang VM                             │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Guild Process: "Gaming Squad"               │   │
│  │                                                          │   │
│  │   %Guild{                                                │   │
│  │     id: "123456789",                                     │   │
│  │     name: "Gaming Squad",                                │   │
│  │     owner_id: "user_001",                               │   │
│  │                                                          │   │
│  │     members: %{                                          │   │
│  │       "user_001" => %Member{                            │   │
│  │         nickname: "Admin",                               │   │
│  │         roles: ["admin", "moderator"],                  │   │
│  │         joined_at: ~U[2023-01-15 10:30:00Z],           │   │
│  │         presence: :online,                               │   │
│  │         status: "Playing Valorant"                      │   │
│  │       },                                                 │   │
│  │       "user_002" => %Member{...},                       │   │
│  │       "user_003" => %Member{...},                       │   │
│  │       ... (500,000 members)                             │   │
│  │     },                                                   │   │
│  │                                                          │   │
│  │     channels: %{                                         │   │
│  │       "general" => %Channel{                            │   │
│  │         type: :text,                                     │   │
│  │         permissions: [...],                              │   │
│  │         topic: "Welcome!"                               │   │
│  │       },                                                 │   │
│  │       "voice-1" => %Channel{                            │   │
│  │         type: :voice,                                    │   │
│  │         connected_users: ["user_003", "user_007"]       │   │
│  │       }                                                  │   │
│  │     },                                                   │   │
│  │                                                          │   │
│  │     roles: %{                                            │   │
│  │       "admin" => %Role{permissions: 0xFFFFFFFF},        │   │
│  │       "moderator" => %Role{permissions: 0x00000F00},    │   │
│  │       "member" => %Role{permissions: 0x00000001}        │   │
│  │     },                                                   │   │
│  │                                                          │   │
│  │     emojis: [...],                                       │   │
│  │     settings: %{...}                                    │   │
│  │   }                                                      │   │
│  │                                                          │   │
│  │   # All state in memory, single process                 │   │
│  │   # No database queries for reads                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Guild Process: "Tech Talk"                  │   │
│  │   %Guild{...}  # Another independent process            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Guild Process: "Art Community"              │   │
│  │   %Guild{...}  # Another independent process            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ... millions of guild processes                               │
└─────────────────────────────────────────────────────────────────┘
```

### Message Sending Flow

```
┌─────────────────────────────────────────────────────────────────┐
│              Message Send Flow (All In-Memory)                  │
└─────────────────────────────────────────────────────────────────┘

User sends "Hello everyone!" to #general
              │
              │
              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 1: Gateway receives WebSocket message                      │
│                                                                 │
│   %Message{                                                     │
│     guild_id: "123456789",                                      │
│     channel_id: "general",                                      │
│     author_id: "user_001",                                      │
│     content: "Hello everyone!"                                  │
│   }                                                             │
└─────────────────────────────────────────────────────────────────┘
              │
              │ Route to guild process
              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 2: Guild process handles message                           │
│                                                                 │
│   def handle_message(message, state) do                        │
│     # Check permissions (in-memory lookup)                     │
│     member = state.members[message.author_id]     # O(1)       │
│     channel = state.channels[message.channel_id]  # O(1)       │
│                                                                 │
│     if can_send_message?(member, channel) do      # In-memory  │
│       # Get members who can see this channel                   │
│       recipients = state.members                               │
│         |> Enum.filter(&can_view_channel?(&1, channel))        │
│         |> Enum.filter(&(&1.presence != :offline))             │
│                                                                 │
│       # All operations on in-memory data                       │
│       # No database queries                                     │
│                                                                 │
│       # Dispatch to recipients                                  │
│       Enum.each(recipients, &send_to_gateway/1)                │
│                                                                 │
│       # Persist asynchronously (don't block)                   │
│       Task.async(fn -> persist_to_cassandra(message) end)      │
│     end                                                         │
│   end                                                           │
└─────────────────────────────────────────────────────────────────┘
              │
              │ Async persistence
              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 3: Cassandra write (background, non-blocking)             │
│                                                                 │
│   # User already saw the message                                │
│   # This is just for durability and history                    │
│   INSERT INTO messages (...) VALUES (...)                      │
└─────────────────────────────────────────────────────────────────┘

Total latency (user to recipients): <50ms
  - Permission check: <1ms (memory)
  - Find recipients: <10ms (memory scan)
  - Dispatch: <30ms (network to gateways)

Database write happens AFTER user sees message.
```

### Startup: Lazy Loading

```
┌─────────────────────────────────────────────────────────────────┐
│              Discord Lazy Loading Strategy                      │
└─────────────────────────────────────────────────────────────────┘

Discord does NOT load all guilds at startup.
Instead: Load on first access.

Server starts:
  ┌───────────────────────────────────────────────────────────┐
  │ Guild Supervisor starting...                              │
  │ No guilds loaded yet                                      │
  │ Memory: 500MB (base system)                              │
  │ Ready to accept connections                               │
  └───────────────────────────────────────────────────────────┘

User opens Discord, in guild "Gaming Squad":
  ┌───────────────────────────────────────────────────────────┐
  │ Request for guild 123456789                               │
  │ Guild not in memory, loading...                          │
  │                                                           │
  │ Loading from Cassandra:                                   │
  │   - Guild metadata                                        │
  │   - Channels                                              │
  │   - Roles                                                 │
  │   - Members (500,000 records)                            │
  │                                                           │
  │ Load time: 200ms                                          │
  │ Memory used: 150MB                                        │
  │                                                           │
  │ Guild 123456789 now in memory                            │
  └───────────────────────────────────────────────────────────┘

Second user accesses same guild:
  ┌───────────────────────────────────────────────────────────┐
  │ Request for guild 123456789                               │
  │ Guild found in memory                                     │
  │ Response time: <1ms                                       │
  └───────────────────────────────────────────────────────────┘

Guild inactive for 30 minutes:
  ┌───────────────────────────────────────────────────────────┐
  │ Guild 123456789 inactive, evicting...                    │
  │ Saving state to Cassandra (if changed)                   │
  │ Memory freed: 150MB                                       │
  │                                                           │
  │ Next access will reload from database                    │
  └───────────────────────────────────────────────────────────┘
```

### Erlang Process Model: Why It Works

```
┌─────────────────────────────────────────────────────────────────┐
│              Erlang Process Model                               │
└─────────────────────────────────────────────────────────────────┘

Erlang processes are NOT OS processes/threads:
  - Lightweight: ~2KB per process
  - Millions of processes per server
  - Isolated memory (no shared state)
  - Message passing for communication

┌─────────────────────────────────────────────────────────────────┐
│                    Single Erlang Node                           │
│                                                                 │
│   ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐     │
│   │ Process 1 │ │ Process 2 │ │ Process 3 │ │ Process 4 │     │
│   │           │ │           │ │           │ │           │     │
│   │ Guild A   │ │ Guild B   │ │ User X    │ │ User Y    │     │
│   │ state     │ │ state     │ │ session   │ │ session   │     │
│   │           │ │           │ │           │ │           │     │
│   │ Mailbox:  │ │ Mailbox:  │ │ Mailbox:  │ │ Mailbox:  │     │
│   │ [msg,msg] │ │ []        │ │ [msg]     │ │ []        │     │
│   └───────────┘ └───────────┘ └───────────┘ └───────────┘     │
│                                                                 │
│   Communication via message passing:                           │
│   send(guild_a_pid, {:message, "Hello"})                       │
│                                                                 │
│   Process 1 receives message, updates its state                │
│   No locks needed - each process owns its state                │
└─────────────────────────────────────────────────────────────────┘

Why this scales:
  - No locks: Each guild process owns its state exclusively
  - Isolation: Crash in one guild doesn't affect others
  - Distribution: Processes can run on any node in cluster
  - Hot code reload: Update code without stopping service
```

### Fault Tolerance: Let It Crash

```
┌─────────────────────────────────────────────────────────────────┐
│              Erlang "Let It Crash" Philosophy                   │
└─────────────────────────────────────────────────────────────────┘

Guild process encounters error:

┌─────────────────────────────────────────────────────────────────┐
│ Guild process 123456789 crashed!                                │
│                                                                 │
│   ** (RuntimeError) something went wrong                        │
│   Process terminated                                            │
│                                                                 │
│ Supervisor detects crash:                                       │
│   - Automatically restarts process                              │
│   - New process starts fresh                                    │
│   - Loads state from Cassandra                                  │
│                                                                 │
│ Recovery time: ~500ms                                           │
│                                                                 │
│ Users in guild:                                                 │
│   - Brief reconnection                                          │
│   - No data loss (Cassandra has truth)                         │
│   - Other guilds unaffected                                     │
└─────────────────────────────────────────────────────────────────┘

Supervision tree:
  ┌─────────────────────────────────────────────────────────────┐
  │                     Application                              │
  │                          │                                   │
  │           ┌──────────────┼──────────────┐                   │
  │           │              │              │                   │
  │           ▼              ▼              ▼                   │
  │     ┌──────────┐  ┌──────────┐  ┌──────────┐               │
  │     │ Gateway  │  │  Guild   │  │ Presence │               │
  │     │Supervisor│  │Supervisor│  │Supervisor│               │
  │     └────┬─────┘  └────┬─────┘  └────┬─────┘               │
  │          │             │             │                      │
  │     ┌────┼────┐   ┌────┼────┐   ┌────┼────┐                │
  │     ▼    ▼    ▼   ▼    ▼    ▼   ▼    ▼    ▼                │
  │   GW1  GW2  GW3  G1   G2   G3  P1   P2   P3                │
  │                                                              │
  │   If G1 crashes, GuildSupervisor restarts it               │
  │   Other processes unaffected                                │
  └─────────────────────────────────────────────────────────────┘
```

## Distributed Architecture

### Cluster Topology

```
┌─────────────────────────────────────────────────────────────────┐
│              Discord Distributed System                         │
└─────────────────────────────────────────────────────────────────┘

                        ┌─────────────────┐
                        │   Load Balancer │
                        └────────┬────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Gateway 1     │    │   Gateway 2     │    │   Gateway 3     │
│                 │    │                 │    │                 │
│ WebSocket conns │    │ WebSocket conns │    │ WebSocket conns │
│ from users      │    │ from users      │    │ from users      │
└────────┬────────┘    └────────┬────────┘    └────────┬────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌────────────┼────────────┐
                    │            │            │
                    ▼            ▼            ▼
          ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
          │ Guild Node 1│ │ Guild Node 2│ │ Guild Node 3│
          │             │ │             │ │             │
          │ Guilds A-M  │ │ Guilds N-T  │ │ Guilds U-Z  │
          │ (in memory) │ │ (in memory) │ │ (in memory) │
          │             │ │             │ │             │
          │ 100K guilds │ │ 100K guilds │ │ 100K guilds │
          └─────────────┘ └─────────────┘ └─────────────┘
                    │            │            │
                    └────────────┼────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │        Cassandra        │
                    │    (Persistent Store)   │
                    │                         │
                    │ Messages, history,      │
                    │ guild data backup       │
                    └─────────────────────────┘

Routing:
  - Guild ID → hash → Guild Node
  - Gateway routes messages to correct node
  - Guild processes are location-transparent
```

## Performance Numbers

```
┌─────────────────────────────────────────────────────────────────┐
│              Discord Scale (2024)                               │
└─────────────────────────────────────────────────────────────────┘

Users:
  - 200+ million monthly active users
  - 19+ million weekly active servers
  - Millions concurrent at peak

Messages:
  - 4+ billion messages per day
  - Delivered in real-time (<100ms)

Infrastructure:
  - Thousands of Elixir nodes
  - Cassandra for persistence
  - ScyllaDB for some workloads

Performance:
  - Message delivery: <100ms p99
  - Permission check: <1ms
  - Presence updates: <100ms
```

## Relevance to Your Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│              Discord vs Verona Feed Service                     │
└─────────────────────────────────────────────────────────────────┘

Similarities:
  ✓ All state in memory for fast reads
  ✓ Database for durability, not reads
  ✓ Event-driven updates (Discord: WebSocket, You: Kafka)
  ✓ Lazy/eager loading from database
  ✓ Single "owner" of state (Discord: process, You: cache)

Differences:
  - Discord: Lazy loading (load when accessed)
  - You: Eager loading (load all at startup)

  - Discord: Process per guild (millions of processes)
  - You: Single cache (simpler)

  - Discord: Erlang/Elixir (process isolation)
  - You: Rust (shared state, locks if needed)

Your approach is simpler because:
  - Fewer entities (thousands, not millions)
  - All users need to be queryable (can't lazy load)
  - Single-instance acceptable for your scale
```

## Key Takeaways

1. **One process per entity**: Natural isolation and concurrency
2. **Memory is the source of truth**: Database is backup
3. **Lazy loading scales**: Don't load what you don't need
4. **Let it crash**: Simple recovery model
5. **Real-time at scale**: Millions of users, sub-100ms latency

## References

- [How Discord Scaled Elixir to 5 Million Concurrent Users](https://blog.discord.com/scaling-elixir-f9b8e1e7c29b)
- [How Discord Stores Billions of Messages](https://blog.discord.com/how-discord-stores-billions-of-messages-7fa6ec7ee4c7)
- [How Discord Handles Push Request Bursts](https://blog.discord.com/how-discord-handles-push-request-bursts-of-over-a-million-per-minute-with-elixir-69e90c5c7af)
- [Discord's Elixir at Scale](https://elixir-lang.org/blog/2020/10/08/real-time-communication-at-scale-with-elixir-at-discord/)
