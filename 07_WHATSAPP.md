# WhatsApp: 2 Billion Users, 50 Engineers

## Overview

WhatsApp handles **100 billion messages per day** for **2 billion users** with a remarkably small engineering team (~50 engineers at peak). The secret? **Erlang processes that keep user state in memory**, eliminating database queries from the critical message delivery path.

## The Problem They Solved

### Message Delivery at Scale

```
┌─────────────────────────────────────────────────────────────────┐
│              WhatsApp Message Volume                            │
└─────────────────────────────────────────────────────────────────┘

Daily traffic:
  - 100 billion messages
  - 2 billion users
  - 1 billion daily active users

Per-second at peak:
  - ~5 million messages/second
  - ~100 million presence updates/second
  - Delivered in <500ms

Traditional database approach:

  Send message to user_B:
    1. Query DB: Is user_B online?         → 5-50ms
    2. Query DB: What's user_B's device?   → 5-50ms
    3. Query DB: Get encryption keys       → 5-50ms
    4. Write to DB: Store message          → 5-20ms
    5. Push to device                      → variable

  Total: 20-170ms just for database operations
  At 5M msg/sec: Need 100,000+ database connections

  This doesn't scale.
```

### The WhatsApp Constraint

```
┌─────────────────────────────────────────────────────────────────┐
│              Engineering Efficiency                             │
└─────────────────────────────────────────────────────────────────┘

WhatsApp philosophy:
  - Tiny team (50 engineers for 2B users)
  - Minimal infrastructure
  - Maximum simplicity

If they used traditional architecture:
  - Hundreds of microservices
  - Complex orchestration
  - Thousands of engineers

Instead:
  - Monolithic Erlang application
  - User state in Erlang processes
  - Simple, predictable, fast
```

## WhatsApp Solution: Erlang Processes Per User

### Core Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│              WhatsApp User Process Model                        │
└─────────────────────────────────────────────────────────────────┘

Each online user has an Erlang process holding their state:

┌─────────────────────────────────────────────────────────────────┐
│                    WhatsApp Server Node                         │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │            User Process: +1-555-123-4567                 │  │
│  │                                                           │  │
│  │   -record(user_state, {                                  │  │
│  │       phone = "+15551234567",                            │  │
│  │       device_id = "abc123",                              │  │
│  │       push_token = "fcm:xyz...",                         │  │
│  │       encryption_keys = #{...},                          │  │
│  │       status = online,                                   │  │
│  │       last_seen = {{2024,7,2}, {10,30,0}},              │  │
│  │       pending_messages = [                               │  │
│  │           #msg{from="+15559876543", body="Hey!", ...},  │  │
│  │           #msg{from="+15551111111", body="Hi", ...}     │  │
│  │       ],                                                 │  │
│  │       pending_acks = [msg_id_1, msg_id_2],              │  │
│  │       blocked_users = ["+15550000000"],                 │  │
│  │       typing_to = undefined,                             │  │
│  │       presence_subscribers = [pid1, pid2, ...]          │  │
│  │   }).                                                    │  │
│  │                                                           │  │
│  │   % All state in memory                                  │  │
│  │   % No database queries for normal operations            │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │            User Process: +1-555-987-6543                 │  │
│  │   -record(user_state, {...}).                           │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │            User Process: +1-555-111-1111                 │  │
│  │   -record(user_state, {...}).                           │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ... millions of user processes per node                       │
└─────────────────────────────────────────────────────────────────┘
```

### Message Send Flow

```
┌─────────────────────────────────────────────────────────────────┐
│              Message Delivery (All In-Memory)                   │
└─────────────────────────────────────────────────────────────────┘

User A sends "Hello!" to User B
              │
              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 1: User A's device sends message                          │
│                                                                 │
│   {send_message, To = "+15559876543", Body = "Hello!"}        │
│                                                                 │
│   Received by User A's process                                 │
└─────────────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 2: Route to User B's process                              │
│                                                                 │
│   % Find User B's process (in-memory registry)                 │
│   case whereis({user, "+15559876543"}) of                      │
│       undefined ->                                              │
│           % User offline, queue message                        │
│           mnesia:write(#offline_msg{...});                     │
│       Pid ->                                                    │
│           % User online, send directly                         │
│           Pid ! {message, From, Body, Timestamp}               │
│   end                                                           │
│                                                                 │
│   Process lookup: O(1), ~1 microsecond                         │
└─────────────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 3: User B's process receives message                      │
│                                                                 │
│   handle_info({message, From, Body, Ts}, State) ->             │
│       % Check if sender is blocked (in-memory check)           │
│       case lists:member(From, State#user_state.blocked) of     │
│           true -> {noreply, State};  % Ignore                  │
│           false ->                                              │
│               % Forward to device via persistent connection    │
│               push_to_device(State#user_state.socket, Msg),    │
│               {noreply, State}                                 │
│       end.                                                      │
│                                                                 │
│   Blocked check: O(n) on small list, ~1 microsecond            │
│   Push to device: Uses existing WebSocket/TCP connection       │
└─────────────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 4: Persistence (async, non-blocking)                      │
│                                                                 │
│   % Store in Mnesia for delivery receipts, history             │
│   spawn(fun() ->                                                │
│       mnesia:write(#message{id=MsgId, from=From, ...})         │
│   end)                                                          │
│                                                                 │
│   User B already received the message                          │
│   Persistence is for reliability, not delivery                 │
└─────────────────────────────────────────────────────────────────┘

Total message delivery time (online users): <100ms
  - Process lookup: <0.01ms
  - Permission checks: <0.01ms
  - Network to device: 50-100ms (the real latency)
```

### Offline Message Handling

```
┌─────────────────────────────────────────────────────────────────┐
│              Offline Message Queue                              │
└─────────────────────────────────────────────────────────────────┘

When User B is offline:

┌─────────────────────────────────────────────────────────────────┐
│ User A sends message to offline User B                         │
│                                                                 │
│   % User B has no process (offline)                            │
│   case whereis({user, "+15559876543"}) of                      │
│       undefined ->                                              │
│           % Store in Mnesia (disk-backed)                      │
│           mnesia:write(#offline_msg{                           │
│               to = "+15559876543",                             │
│               from = "+15551234567",                           │
│               body = "Hello!",                                 │
│               timestamp = now()                                 │
│           }),                                                   │
│           % Send push notification                             │
│           apns:push(UserB_Token, "New message from A")         │
│   end                                                           │
└─────────────────────────────────────────────────────────────────┘

When User B comes online:

┌─────────────────────────────────────────────────────────────────┐
│ User B connects                                                 │
│                                                                 │
│   init([Phone]) ->                                              │
│       % Load offline messages from Mnesia                      │
│       Messages = mnesia:read(offline_msg, Phone),              │
│                                                                 │
│       % Deliver all pending messages                           │
│       lists:foreach(fun(Msg) ->                                │
│           push_to_device(Socket, Msg)                          │
│       end, Messages),                                          │
│                                                                 │
│       % Delete from offline queue                              │
│       mnesia:delete(offline_msg, Phone),                       │
│                                                                 │
│       % Process now holds user state                           │
│       {ok, #user_state{phone = Phone, ...}}.                   │
└─────────────────────────────────────────────────────────────────┘
```

### Mnesia: Erlang's Built-In Database

```
┌─────────────────────────────────────────────────────────────────┐
│              Mnesia: In-Memory + Disk Persistence               │
└─────────────────────────────────────────────────────────────────┘

WhatsApp uses Mnesia for persistent storage:

┌─────────────────────────────────────────────────────────────────┐
│                    Mnesia Architecture                          │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    RAM Tables                             │  │
│  │                                                           │  │
│  │   user_sessions:     (phone -> pid mapping)              │  │
│  │   presence_cache:    (phone -> online/offline/typing)    │  │
│  │   group_members:     (group_id -> [phones])              │  │
│  │                                                           │  │
│  │   Access: O(1), ~microseconds                            │  │
│  │   Durability: None (recreated on restart)                │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │               RAM + Disk Tables                           │  │
│  │                                                           │  │
│  │   offline_messages:  (queued messages for offline users) │  │
│  │   user_profiles:     (phone -> profile data)             │  │
│  │   contacts:          (phone -> contact list)             │  │
│  │                                                           │  │
│  │   Access: O(1), ~microseconds (from RAM copy)            │  │
│  │   Durability: Full (written to disk)                     │  │
│  │   Recovery: Load from disk on startup                    │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Replication:                                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │   Mnesia tables replicated across nodes                  │  │
│  │   Node 1 ◄──────────► Node 2 ◄──────────► Node 3        │  │
│  │   Write to any node, automatically synced               │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## Startup and Recovery

### Node Startup

```
┌─────────────────────────────────────────────────────────────────┐
│              WhatsApp Node Startup                              │
└─────────────────────────────────────────────────────────────────┘

Erlang node starts:
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 1: Start Mnesia                                           │
│                                                                 │
│ Loading Mnesia tables from disk...                             │
│   offline_messages: 50M records, 10GB                          │
│   user_profiles: 200M records, 100GB                           │
│   contacts: 500M records, 50GB                                 │
│                                                                 │
│ Loading into RAM: ████████████████████ 100%                    │
│ Elapsed: 2 minutes                                              │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 2: Join Cluster                                           │
│                                                                 │
│ Connecting to cluster nodes...                                 │
│ Syncing Mnesia tables...                                       │
│ Registering with load balancer...                              │
│                                                                 │
│ Elapsed: 30 seconds                                             │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 3: Accept Connections                                     │
│                                                                 │
│ Opening ports for user connections...                          │
│ Ready to serve                                                  │
│                                                                 │
│ Note: User processes are NOT pre-loaded                        │
│ They start when users connect                                  │
│ This is lazy loading - no eager loading of user state          │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Total Startup: ~2-3 minutes                                     │
│                                                                 │
│ User connects → User process created → State loaded from Mnesia│
│ First message: ~50ms (includes state load)                     │
│ Subsequent messages: <10ms (all in memory)                     │
└─────────────────────────────────────────────────────────────────┘
```

### Process Lifecycle

```
┌─────────────────────────────────────────────────────────────────┐
│              User Process Lifecycle                             │
└─────────────────────────────────────────────────────────────────┘

User opens WhatsApp app:
  ┌───────────────────────────────────────────────────────────┐
  │ TCP connection established                                │
  │                                                           │
  │ Supervisor spawns user process:                          │
  │   init([Socket, "+15551234567"]) ->                      │
  │       % Load user data from Mnesia                       │
  │       Profile = mnesia:read(user_profiles, Phone),       │
  │       Contacts = mnesia:read(contacts, Phone),           │
  │       OfflineMsgs = mnesia:read(offline_messages, Phone),│
  │                                                           │
  │       % Deliver offline messages                         │
  │       deliver_offline(Socket, OfflineMsgs),              │
  │       mnesia:delete(offline_messages, Phone),            │
  │                                                           │
  │       % Register in global registry                      │
  │       register({user, Phone}, self()),                   │
  │                                                           │
  │       % Notify contacts that user is online              │
  │       broadcast_presence(Contacts, online),              │
  │                                                           │
  │       {ok, #state{phone=Phone, socket=Socket, ...}}.     │
  └───────────────────────────────────────────────────────────┘

User actively using app:
  ┌───────────────────────────────────────────────────────────┐
  │ Process handles messages, calls, presence                │
  │ All state in process memory                              │
  │ Periodic checkpoint to Mnesia (every few minutes)        │
  └───────────────────────────────────────────────────────────┘

User closes app:
  ┌───────────────────────────────────────────────────────────┐
  │ TCP connection closes                                    │
  │                                                           │
  │ terminate(Reason, State) ->                              │
  │     % Save final state to Mnesia                         │
  │     mnesia:write(user_profiles, State#state.profile),    │
  │                                                           │
  │     % Unregister from global registry                    │
  │     unregister({user, State#state.phone}),               │
  │                                                           │
  │     % Broadcast offline presence                         │
  │     broadcast_presence(State#state.contacts, offline),   │
  │                                                           │
  │     ok.                                                   │
  │                                                           │
  │ Process terminates, memory freed                         │
  │ Future messages go to offline queue                      │
  └───────────────────────────────────────────────────────────┘
```

## Infrastructure Scale

```
┌─────────────────────────────────────────────────────────────────┐
│              WhatsApp Infrastructure (Pre-Meta)                 │
└─────────────────────────────────────────────────────────────────┘

Servers:
  - ~550 servers total (at 450M users)
  - Mix of commodity hardware
  - Each server: 100GB+ RAM, SSD storage

Software:
  - FreeBSD (custom patched)
  - Erlang/OTP
  - Mnesia (in-memory + disk)
  - Custom XMPP-like protocol

Per server:
  - 2-3 million concurrent user connections
  - Millions of Erlang processes
  - 50-100GB RAM for user state

Efficiency:
  - ~50 engineers for 450M users
  - ~9 million users per engineer
  - Simple architecture, simple operations
```

## Relevance to Your Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│              WhatsApp vs Verona Feed Service                    │
└─────────────────────────────────────────────────────────────────┘

Similarities:
  ✓ State in memory for fast access
  ✓ Database for persistence, not real-time reads
  ✓ Event-driven updates
  ✓ Simple architecture, small team

Differences:
  - WhatsApp: Lazy loading (load when user connects)
  - You: Eager loading (load all users at startup)

  - WhatsApp: Per-user processes (2B potential processes)
  - You: Single cache (simpler, all users always accessible)

  - WhatsApp: Erlang process isolation
  - You: Rust shared memory

Why your approach works better for you:
  - Matching requires access to ALL users
  - Can't lazy load when any user might match any other
  - Your dataset fits comfortably in RAM
  - Single cache is simpler to reason about
```

## Key Takeaways

1. **Per-user processes scale**: Billions of users, millions concurrent
2. **50 engineers for 2B users**: Simplicity enables small teams
3. **Mnesia for hybrid storage**: RAM speed + disk durability
4. **Lazy loading for connections**: Don't load until user connects
5. **Persistence is async**: User sees message before DB write

## References

- [WhatsApp Architecture (HighScalability)](http://highscalability.com/blog/2014/2/26/the-whatsapp-architecture-facebook-bought-for-19-billion.html)
- [Rick Reed: Scaling to Millions of Simultaneous Connections](https://www.youtube.com/watch?v=c12cYAUTXXs)
- [Erlang Factory: WhatsApp Story](https://www.erlang-factory.com/conference/SFBay2012/speakers/RickReed)
- [How WhatsApp Scaled to 1 Billion](https://www.wired.com/2015/09/whatsapp-serves-900-million-users-50-engineers/)
