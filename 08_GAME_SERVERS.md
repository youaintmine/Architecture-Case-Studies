# Game Servers: Real-Time State at 60 FPS

## Overview

Multiplayer game servers keep **entire game state in memory** and update it **30-60 times per second**. Every player position, health bar, inventory item, and bullet trajectory exists in RAM and is processed without any database involvement during gameplay.

## The Problem They Solved

### Real-Time Simulation Requirements

```
┌─────────────────────────────────────────────────────────────────┐
│              Game Server Timing Constraints                     │
└─────────────────────────────────────────────────────────────────┘

A typical multiplayer game runs at 60 "ticks" per second:
  - 1 tick = 16.67 milliseconds
  - In that time, must:
    1. Receive input from all players
    2. Process physics (movement, collisions)
    3. Process game logic (damage, spawns, abilities)
    4. Update all entity states
    5. Send state to all players

If ANY of these steps takes too long → lag, rubber-banding, unfair gameplay

Database query timing:
  - Simple read: 5-50ms
  - Write: 5-20ms

Game tick budget: 16.67ms TOTAL

Database operations would consume MULTIPLE ticks.
Solution: Everything in memory.
```

### Scale of State

```
┌─────────────────────────────────────────────────────────────────┐
│              Fortnite Battle Royale Example                     │
└─────────────────────────────────────────────────────────────────┘

100 players in a match, each with:
  - Position (x, y, z): 12 bytes
  - Rotation (pitch, yaw, roll): 12 bytes
  - Velocity: 12 bytes
  - Health, shield: 8 bytes
  - Inventory (5 slots × item data): ~200 bytes
  - Building materials: 12 bytes
  - Animation state: 50 bytes
  - Network state: 100 bytes
  - Other metadata: 100 bytes

  Per player: ~500 bytes
  100 players: ~50 KB

Plus:
  - Storm circle state: 100 bytes
  - 10,000 dropped items: ~200 KB
  - 50,000 player-built structures: ~500 KB
  - Vehicles: ~50 KB
  - NPCs: ~100 KB

Total match state: ~1 MB

Must process ALL of this 30 times per second.
Database? Impossible. Pure memory.
```

## Game Server Architecture

### Core Game Loop

```
┌─────────────────────────────────────────────────────────────────┐
│              Game Server Main Loop                              │
└─────────────────────────────────────────────────────────────────┘

fn main() {
    // Load map and initial state into memory
    let mut game_state = GameState::load_map("battle_royale_island");

    // Pre-allocate all data structures
    let mut players: HashMap<PlayerId, Player> = HashMap::with_capacity(100);
    let mut projectiles: Vec<Projectile> = Vec::with_capacity(10000);
    let mut structures: SpatialHash<Structure> = SpatialHash::new();

    let tick_duration = Duration::from_micros(16667); // 60 FPS

    loop {
        let tick_start = Instant::now();

        // Phase 1: Receive all player inputs (from network buffers)
        for (player_id, input) in receive_player_inputs() {
            players.get_mut(&player_id).unwrap().pending_input = input;
        }

        // Phase 2: Process physics (all in memory)
        for player in players.values_mut() {
            player.apply_movement(input);
            player.check_collisions(&structures);
            player.apply_gravity();
        }

        // Phase 3: Process game logic
        process_projectiles(&mut projectiles, &mut players);
        process_damage(&mut players);
        update_storm_circle(&mut game_state);
        process_eliminations(&mut players);

        // Phase 4: Update all entity states
        for player in players.values_mut() {
            player.update_animation_state();
            player.regenerate_shield();
        }

        // Phase 5: Send state updates to clients
        let snapshot = build_snapshot(&players, &projectiles, &game_state);
        broadcast_to_all_clients(snapshot);

        // Phase 6: Sleep until next tick
        let elapsed = tick_start.elapsed();
        if elapsed < tick_duration {
            thread::sleep(tick_duration - elapsed);
        } else {
            warn!("Tick overrun: {:?}", elapsed);
        }
    }
}

// Note: ZERO database queries in this loop
// Everything operates on in-memory data structures
```

### Player State Structure

```
┌─────────────────────────────────────────────────────────────────┐
│              In-Memory Player State                             │
└─────────────────────────────────────────────────────────────────┘

struct Player {
    // Identity
    id: PlayerId,
    username: String,
    team_id: Option<TeamId>,

    // Transform
    position: Vec3,
    rotation: Quat,
    velocity: Vec3,

    // Combat
    health: f32,           // 0-100
    shield: f32,           // 0-100
    is_alive: bool,
    kills: u32,
    last_damage_time: Instant,
    last_damage_source: Option<PlayerId>,

    // Inventory (all in memory)
    inventory: [Option<Item>; 5],
    equipped_slot: usize,
    wood: u32,
    brick: u32,
    metal: u32,
    ammo: HashMap<AmmoType, u32>,

    // Animation/Visual
    animation_state: AnimationState,
    is_crouching: bool,
    is_sprinting: bool,
    is_aiming: bool,

    // Network
    connection: TcpStream,
    last_input_sequence: u64,
    pending_input: PlayerInput,
    latency_ms: u32,
    last_heartbeat: Instant,

    // Spatial indexing (for efficient queries)
    current_grid_cell: (i32, i32),
}

// 100 players × ~500 bytes = ~50 KB
// Fits in L3 cache of modern CPUs
// Every access is a memory read, not DB query
```

### Spatial Indexing for Collision

```
┌─────────────────────────────────────────────────────────────────┐
│              Spatial Hash Grid (In-Memory)                      │
└─────────────────────────────────────────────────────────────────┘

// Map divided into grid cells for efficient proximity queries

struct SpatialHash<T> {
    cell_size: f32,
    cells: HashMap<(i32, i32), Vec<T>>,
}

impl SpatialHash<PlayerId> {
    // Find all players near a position - O(1) average
    fn query_radius(&self, pos: Vec3, radius: f32) -> Vec<PlayerId> {
        let min_cell = self.to_cell(pos - radius);
        let max_cell = self.to_cell(pos + radius);

        let mut results = Vec::new();
        for x in min_cell.0..=max_cell.0 {
            for y in min_cell.1..=max_cell.1 {
                if let Some(entities) = self.cells.get(&(x, y)) {
                    results.extend(entities.iter()
                        .filter(|id| distance(players[id].position, pos) <= radius));
                }
            }
        }
        results
    }
}

// Usage in damage calculation:
fn process_explosion(pos: Vec3, damage: f32, radius: f32) {
    // Find nearby players in O(1) - no DB query
    let nearby = spatial_hash.query_radius(pos, radius);

    for player_id in nearby {
        let player = players.get_mut(&player_id).unwrap();
        let dist = distance(player.position, pos);
        let falloff = 1.0 - (dist / radius);
        player.take_damage(damage * falloff);
    }
}
```

## Startup: Loading Game World

### Map/World Loading

```
┌─────────────────────────────────────────────────────────────────┐
│              Game Server Startup                                │
└─────────────────────────────────────────────────────────────────┘

Server process starts:
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 1: Load Map Data                                          │
│                                                                 │
│ Loading map: battle_royale_island                              │
│                                                                 │
│   Terrain heightmap: ████████████████████ [256 MB]            │
│   Static meshes:     ████████████████████ [1.2 GB]            │
│   Collision data:    ████████████████████ [500 MB]            │
│   Navigation mesh:   ████████████████████ [200 MB]            │
│   Spawn points:      ████████████████████ [1 MB]              │
│   Loot tables:       ████████████████████ [10 MB]             │
│                                                                 │
│ Total loaded: 2.1 GB                                           │
│ Elapsed: 15 seconds                                             │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 2: Initialize Game Systems                                │
│                                                                 │
│ Initializing physics engine...                                 │
│ Building spatial hash grid...                                  │
│ Pre-allocating entity pools...                                 │
│ Warming up JIT (if applicable)...                              │
│                                                                 │
│ Elapsed: 5 seconds                                              │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 3: Ready for Matchmaking                                  │
│                                                                 │
│ Server registered with matchmaking service                     │
│ Listening for player connections                               │
│ Memory usage: 2.5 GB                                           │
│                                                                 │
│ Total startup: 20 seconds                                       │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phase 4: Match Start                                            │
│                                                                 │
│ 100 players connected                                          │
│ Spawning players at bus/plane...                               │
│ Match state: WARMUP → IN_PROGRESS                              │
│                                                                 │
│ Game loop running at 30 ticks/second                           │
│ All game logic operating on in-memory state                    │
└─────────────────────────────────────────────────────────────────┘
```

### Match Lifecycle

```
┌─────────────────────────────────────────────────────────────────┐
│              Match Lifecycle (Fortnite Example)                 │
└─────────────────────────────────────────────────────────────────┘

MATCH START
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│ Pre-game Lobby (60 seconds)                                     │
│                                                                 │
│ State in memory:                                                │
│   - 100 Player structs (spawned at lobby island)               │
│   - No loot, no storm, no building                             │
│                                                                 │
│ Players join, select skins, emote                              │
│ All state changes are in-memory                                │
└─────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│ Battle Bus (90 seconds)                                         │
│                                                                 │
│ State changes:                                                  │
│   - Bus entity created (position, trajectory)                  │
│   - Players attached to bus                                    │
│   - Storm circle generated                                      │
│   - Loot spawned at all POIs (~10,000 items in memory)         │
│                                                                 │
│ Memory usage increases by ~200 KB (loot items)                 │
└─────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│ Active Gameplay (15-25 minutes)                                 │
│                                                                 │
│ Per tick (every 33ms for 30 tick):                             │
│   - Read 100 player inputs from network buffers                │
│   - Update 100 player positions                                │
│   - Process ~1000 active projectiles                           │
│   - Check collisions against ~50,000 structures                │
│   - Update storm circle damage                                  │
│   - Process eliminations, respawns                             │
│   - Build state snapshot                                        │
│   - Send to 100 clients                                         │
│                                                                 │
│ State constantly changing:                                      │
│   - Players building: structures added to memory               │
│   - Players looting: items removed from world                  │
│   - Players eliminated: respawn timer started                  │
│                                                                 │
│ Peak memory: ~5-10 MB for dynamic state                        │
│ All operations: Pure memory, no DB                             │
└─────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│ Match End                                                       │
│                                                                 │
│ Victory Royale! Winner determined.                             │
│                                                                 │
│ NOW we touch the database:                                      │
│   - Record match results                                        │
│   - Update player stats (wins, kills, etc.)                    │
│   - Record replay data (if enabled)                            │
│   - Award XP, battle pass progress                             │
│                                                                 │
│ Database operations (async, non-blocking):                     │
│   INSERT INTO matches (...)                                    │
│   UPDATE players SET wins = wins + 1 WHERE id = ?              │
│   INSERT INTO match_stats (...)                                │
│                                                                 │
│ Server resets state, ready for next match                      │
└─────────────────────────────────────────────────────────────────┘
```

## Specific Game Examples

### Minecraft Server

```
┌─────────────────────────────────────────────────────────────────┐
│              Minecraft Server Architecture                      │
└─────────────────────────────────────────────────────────────────┘

Minecraft world = potentially infinite, but:
  - Only loaded chunks are in memory
  - Chunks around players: ~500 chunks per player
  - Each chunk: 16x256x16 blocks = 65,536 blocks

Memory structure:
  ┌────────────────────────────────────────────────────────────┐
  │ World State (In Memory)                                    │
  │                                                            │
  │ loaded_chunks: HashMap<ChunkCoord, Chunk>                 │
  │                                                            │
  │ Chunk {                                                    │
  │     blocks: [[[BlockId; 16]; 256]; 16],  // 64KB          │
  │     block_light: [[[u8; 16]; 256]; 16],  // 64KB          │
  │     sky_light: [[[u8; 16]; 256]; 16],    // 64KB          │
  │     entities: Vec<Entity>,                                │
  │     tile_entities: HashMap<BlockPos, TileEntity>,         │
  │     dirty: bool,  // Needs saving?                        │
  │ }                                                          │
  │                                                            │
  │ 100 players × 500 chunks × 200KB = ~10 GB RAM            │
  │                                                            │
  │ Plus:                                                      │
  │   - Player inventories                                    │
  │   - Entity states (mobs, items, projectiles)              │
  │   - Redstone state machines                               │
  └────────────────────────────────────────────────────────────┘

Chunk loading/unloading:
  - Player moves → load new chunks → unload distant chunks
  - Async chunk loading from disk
  - Dirty chunks saved periodically (autosave)
  - Pure memory during gameplay
```

### League of Legends

```
┌─────────────────────────────────────────────────────────────────┐
│              League of Legends Server                           │
└─────────────────────────────────────────────────────────────────┘

Match state:
  ┌────────────────────────────────────────────────────────────┐
  │ Game State (~5 MB total)                                   │
  │                                                            │
  │ players: [Player; 10] {                                   │
  │     champion: Champion,                                    │
  │     position: Vec2,                                        │
  │     health: f32,                                           │
  │     mana: f32,                                             │
  │     level: u8,                                             │
  │     abilities: [Ability; 4],                              │
  │     cooldowns: [f32; 4],                                  │
  │     items: [Item; 6],                                     │
  │     stats: Stats,                                          │
  │     buffs: Vec<Buff>,                                     │
  │     gold: u32,                                             │
  │     ...                                                    │
  │ }                                                          │
  │                                                            │
  │ minions: Vec<Minion>           // ~100 active            │
  │ jungle_camps: [JungleCamp; 12]                           │
  │ turrets: [Turret; 22]                                    │
  │ inhibitors: [Inhibitor; 6]                               │
  │ nexuses: [Nexus; 2]                                      │
  │ projectiles: Vec<Projectile>   // Hundreds active        │
  │ vision_state: [[bool; 256]; 256]  // Fog of war          │
  │                                                            │
  │ Tick rate: 30 per second                                  │
  │ Match duration: 25-40 minutes                             │
  │ Database touched: Only at match end                       │
  └────────────────────────────────────────────────────────────┘
```

### Counter-Strike 2

```
┌─────────────────────────────────────────────────────────────────┐
│              CS2 Server (128 Tick)                              │
└─────────────────────────────────────────────────────────────────┘

Ultra-competitive = ultra-demanding:
  - 128 ticks per second (7.8ms per tick!)
  - 10 players
  - Pixel-perfect hit detection required

State:
  ┌────────────────────────────────────────────────────────────┐
  │ Server State (~500 KB)                                     │
  │                                                            │
  │ players: [Player; 10] {                                   │
  │     position: Vec3,        // Sub-millimeter precision   │
  │     velocity: Vec3,                                        │
  │     eye_angles: Vec2,      // Mouse look direction       │
  │     weapon: Weapon,                                        │
  │     health: u8,                                            │
  │     armor: u8,                                             │
  │     money: u32,                                            │
  │     is_scoped: bool,                                       │
  │     is_crouching: bool,                                    │
  │     hitboxes: [Hitbox; 8], // Precise collision shapes   │
  │ }                                                          │
  │                                                            │
  │ grenades: Vec<Grenade>     // Active nades               │
  │ bullets: Vec<Bullet>       // Projectiles (for wallbangs)│
  │ bomb: BombState            // Planted? Timer?            │
  │                                                            │
  │ Tick budget: 7.8ms total                                  │
  │   - Input processing: 0.5ms                               │
  │   - Movement: 1ms                                          │
  │   - Hit detection: 2ms                                     │
  │   - Game logic: 1ms                                        │
  │   - Snapshot: 2ms                                          │
  │   - Network: 1ms                                           │
  │                                                            │
  │ Any DB query = match ruined                               │
  └────────────────────────────────────────────────────────────┘
```

## When Database IS Used

```
┌─────────────────────────────────────────────────────────────────┐
│              Database Usage in Games                            │
└─────────────────────────────────────────────────────────────────┘

Database is used for PERSISTENCE, not gameplay:

┌─────────────────────────────────────────────────────────────────┐
│ BEFORE MATCH (login):                                           │
│   - Authenticate player (DB query)                             │
│   - Load player profile, stats, inventory (DB query)          │
│   - Load into memory → no more DB during match                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ DURING MATCH:                                                   │
│   - Zero database operations                                   │
│   - All state in memory                                        │
│   - Maybe periodic checkpoint (async, non-blocking)            │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ AFTER MATCH:                                                    │
│   - Save match results (async DB write)                        │
│   - Update rankings/MMR (async DB write)                       │
│   - Save replay data (async write to storage)                  │
│   - Award progression (async DB write)                         │
│                                                                 │
│   Player doesn't wait for any of this                          │
└─────────────────────────────────────────────────────────────────┘
```

## Relevance to Your Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│              Game Servers vs Verona Feed Service                │
└─────────────────────────────────────────────────────────────────┘

Similarities:
  ✓ All active state in memory
  ✓ Database only for persistence
  ✓ Real-time updates (games: network, you: Kafka)
  ✓ Startup loads initial state
  ✓ Performance-critical reads

Your service is essentially "slower game server":
  - Games: 16ms tick budget
  - You: 100-1000ms acceptable latency
  - Same principle: Memory for speed, DB for persistence

Differences:
  - Games: State is transient (match ends, state discarded)
  - You: State is persistent (users/connections are permanent)

  - Games: Bounded duration (match length)
  - You: Runs indefinitely

  - Games: Load map at startup
  - You: Load users at startup
```

## Key Takeaways

1. **16ms budget demands memory**: No time for DB queries
2. **Spatial data structures**: Enable efficient proximity queries
3. **Pre-allocation**: Avoid allocations during gameplay
4. **DB at boundaries only**: Login and match end
5. **State is temporary**: Can afford to lose it (match just restarts)

## References

- [Gaffer On Games: Networked Physics](https://gafferongames.com/post/networked_physics_2004/)
- [Unreal Engine: Networking Architecture](https://docs.unrealengine.com/en-US/InteractiveExperiences/Networking/)
- [Valve: Source Multiplayer Networking](https://developer.valvesoftware.com/wiki/Source_Multiplayer_Networking)
- [Riot Games: League of Legends Server Architecture](https://technology.riotgames.com/)
