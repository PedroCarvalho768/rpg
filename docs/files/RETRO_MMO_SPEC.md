# RETRO MMO — Technical Specification
**Version:** 6.0
**For:** AI Agent (Autonomous Implementation)
**Stack:** Phaser 3 · TypeScript · Vite
**Paradigm:** Systems-first. Build engines, not content.

> **v6.0 changelog:** Incorporated MMO compatibility analysis. Added: Threat System (§60), Spell System (§56), Boss Script System (§57), World Event System (§58), Death Profiles (§59), Checkpoint System (§61), Raid Group (§62), instanced loot. Updated: EnemyDef, MapDef, Enemy entity, death/respawn flow, Magic combat, HUD, Context Menu, Project Structure.

---

## 0. DECISIONS & RATIONALE

All architectural decisions not explicitly answered are resolved here. Read before implementing anything.

| Decision | Choice | Reason |
|---|---|---|
| Language | TypeScript | Type safety critical for data-driven game with JSON schemas |
| Bundler | Vite | Fast HMR, native TS, zero config for Phaser 3 |
| Architecture | Client-side now, server-ready structure | Isolate all game logic behind interfaces that can swap localStorage → WebSocket later without rewriting systems |
| Map authoring | Tiled Editor (.tmj) | Hand-crafted world feel, deterministic, version-controllable |
| Map size | Medium: 100×100 tiles per map | Balance between world density and load time |
| Map transitions | Fade out → load → fade in | Simplest reliable approach; seamless requires chunk streaming (future) |
| Movement | Click = A* pathfind to tile | Classic MMORPG feel; supports future server authoritative movement |
| Perspective | Top-down orthogonal | Matches asset pack (32rogues), simplest rendering |
| Zoom | 2× default, toggle 1×/2×/3× with `+`/`-` | Pixel art must never blur; fixed steps prevent half-pixel rendering |
| Combat | Tick-based auto-attack | Tibia/RPG MO feel; fits the global tick system |
| Enemy AI | State machine, simple states by default | Extensible: add states without rewriting the machine |
| Entities per map | Up to 100, basic spatial grid | Reasonable for retro MMO; spatial grid is cheap to implement |
| UI rendering | Phaser for world HUD, DOM for panels | DOM panels (inventory, skills, shop) are easier to build, style, and extend than Phaser UI |
| Action log | Always visible | Tibia style; core feedback loop |
| Minimap | Toggle with `M` | Saves screen space, reduces initial complexity |
| Data format | JSON + TypeScript interfaces | JSONs are editable without touching code; interfaces enforce shape at compile time |
| Persistence | localStorage now, interface-abstracted | `SaveAdapter` interface means swapping to server is a one-file change |
| Tick rate | 600ms global tick | Matches Tibia's feel; all game logic (combat, skills, regen) runs on this pulse |
| Inter-system comms | **EventEmitter (pub/sub)** | See §3.4 for full explanation |

---

## 1. PROJECT STRUCTURE

```
/
├── index.html
├── vite.config.ts
├── tsconfig.json
├── package.json
├── eslint.config.mjs
├── .prettierrc
│
├── public/
│   ├── assets/
│   │   ├── tilesets/             ← PNG tilesets referenced by Tiled maps
│   │   │   └── placeholder_tileset.png  ← generated once, committed to repo
│   │   ├── sprites/              ← character, enemy, NPC, item icon sprites
│   │   └── audio/
│   │       ├── sfx/              ← .ogg + .mp3 pairs
│   │       └── music/            ← .ogg + .mp3 pairs
│   ├── maps/                     ← .tmj files exported from Tiled
│   └── data/                     ← all JSON data files (never import directly — use Registry)
│       ├── items.json
│       ├── enemies.json
│       ├── npcs.json
│       ├── skills.json
│       ├── spells.json           ← SpellDef — all magic spells with targeting
│       ├── recipes.json
│       ├── shops.json
│       ├── quests.json
│       ├── statusEffects.json
│       ├── projectiles.json
│       ├── worldEvents.json      ← WorldEventDef — scheduled and triggered events
│       ├── deathProfiles.json    ← DeathProfileDef — death rules by zone context
│       └── world.json
│
└── src/
    ├── main.ts                   ← Phaser game config, scene list, boot
    ├── Config.ts                 ← all named constants (TICK_RATE_MS, TILE_SIZE, etc.)
    ├── AudioKeys.ts              ← SFX_* and MUSIC_* string constants
    │
    ├── core/                     ← Zero Phaser dependency. Pure TypeScript.
    │   ├── EventBus.ts           ← singleton pub/sub, typed payloads
    │   ├── TickEngine.ts         ← 600ms heartbeat, visibilitychange pause
    │   ├── Registry.ts           ← loads + validates all JSON, typed getters
    │   ├── SaveAdapter.ts        ← interface + LocalStorageSave implementation
    │   └── NetworkAdapter.ts     ← interface + LocalNetworkAdapter (no-op)
    │
    ├── systems/                  ← All game logic. EventBus only — no Scene refs.
    │   ├── MovementSystem.ts
    │   ├── CombatSystem.ts
    │   ├── ThreatSystem.ts       ← threat tables, aggro resolution (§60)
    │   ├── SpellSystem.ts        ← spell casting, ally targeting (§56)
    │   ├── BossScriptSystem.ts   ← boss phases, special attacks, telegraph (§57)
    │   ├── WorldEventSystem.ts   ← scheduled + triggered world events (§58)
    │   ├── CheckpointSystem.ts   ← dungeon checkpoints, contextual respawn (§61)
    │   ├── RaidSystem.ts         ← raid groups, instanced loot distribution (§62)
    │   ├── SkillSystem.ts
    │   ├── FarmingSystem.ts
    │   ├── InventorySystem.ts
    │   ├── EntitySystem.ts
    │   ├── WorldSystem.ts
    │   ├── SpawnSystem.ts
    │   ├── LootSystem.ts
    │   ├── ShopSystem.ts
    │   ├── CraftingSystem.ts
    │   ├── QuestSystem.ts
    │   ├── BankSystem.ts
    │   ├── StatusEffectSystem.ts
    │   ├── ProjectileSystem.ts
    │   ├── DayNightSystem.ts
    │   ├── AudioSystem.ts
    │   ├── InputSystem.ts
    │   └── RegenSystem.ts
    │
    ├── entities/                 ← Data containers. No system logic.
    │   ├── Entity.ts             ← base: id, type, position, pixelPosition, sprite
    │   ├── Player.ts
    │   ├── Enemy.ts
    │   ├── NPC.ts
    │   ├── GroundItem.ts
    │   └── ProjectileEntity.ts
    │
    ├── scenes/                   ← Phaser Scenes. Rendering + input only.
    │   ├── BootScene.ts          ← global assets, all JSON via Registry, validation
    │   ├── CharacterSelectScene.ts ← new game / load save (3 slots)
    │   ├── PreloadScene.ts       ← map-specific assets, loading screen
    │   ├── GameScene.ts          ← tilemap, entity sprites, camera, world input
    │   ├── UIScene.ts            ← Phaser HUD (bars, floating text) — parallel
    │   ├── TransitionScene.ts    ← fade out/in between maps
    │   └── DebugScene.ts         ← dev-only overlays (DEV build only)
    │
    ├── ui/                       ← DOM panels. EventBus-driven. Never poll game state.
    │   ├── UIManager.ts          ← panel stack (LIFO), toggle, block/unblock
    │   ├── panels/
    │   │   ├── InventoryPanel.ts
    │   │   ├── SkillsPanel.ts
    │   │   ├── CharacterPanel.ts
    │   │   ├── ShopPanel.ts
    │   │   ├── BankPanel.ts
    │   │   ├── CraftingPanel.ts
    │   │   ├── QuestLogPanel.ts
    │   │   ├── DialoguePanel.ts
    │   │   ├── MinimapPanel.ts
    │   │   ├── SettingsPanel.ts
    │   │   └── ActionLog.ts
    │   └── components/           ← reusable DOM primitives
    │       ├── ItemSlot.ts
    │       ├── ProgressBar.ts
    │       ├── ContextMenu.ts
    │       ├── Tooltip.ts
    │       └── StatusEffectBar.ts
    │
    ├── pathfinding/
    │   └── AStar.ts              ← standalone, no dependencies, 4-directional
    │
    ├── pools/
    │   └── ObjectPool.ts         ← generic pool: get(), release(), destroy()
    │
    └── types/                    ← TypeScript interfaces only. No logic.
        ├── data.types.ts         ← ItemDef, EnemyDef, NPCDef, SkillDef, etc.
        ├── events.types.ts       ← all EventBus event name constants + payload types
        ├── save.types.ts         ← SaveState, SlotInfo, MigrationService
        └── game.types.ts         ← TileCoord, Result<T>, PlayerState, EnemyState, etc.
```

---

## 2. CORE ARCHITECTURE

### 2.1 The Layered Model

```
┌─────────────────────────────────────────────┐
│              PHASER SCENES                  │  ← Rendering, input, camera
│     GameScene   UIScene   TransitionScene   │
├─────────────────────────────────────────────┤
│                 SYSTEMS                     │  ← All game logic lives here
│  Movement  Combat  Skills  Spawn  World...  │
├─────────────────────────────────────────────┤
│                 ENTITIES                    │  ← Data + state containers
│       Player    Enemy    NPC    Item        │
├─────────────────────────────────────────────┤
│                   CORE                      │  ← No game knowledge
│     EventBus   TickEngine   Registry        │
├─────────────────────────────────────────────┤
│                 DATA (JSON)                 │  ← Static definitions
│   items.json  enemies.json  skills.json...  │
└─────────────────────────────────────────────┘
```

**Rule:** Each layer may only depend on layers below it. Scenes talk to Systems via EventBus. Systems talk to Entities directly. No System imports a Scene. No Entity imports a System.

---

### 2.2 TickEngine

The TickEngine is the heartbeat of the game. It fires a global `TICK` event every **600ms** regardless of frame rate. All time-sensitive game logic (combat, skill progress, regeneration, spawn timers, day/night) subscribes to this tick rather than running in `update()`.

```
TICK fires every 600ms
  └── CombatSystem.onTick()    ← resolve auto-attacks
  └── SkillSystem.onTick()     ← advance skill progress
  └── SpawnSystem.onTick()     ← check respawn timers
  └── EntitySystem.onTick()    ← enemy AI state transitions
  └── DayNightSystem.onTick()  ← advance time of day
  └── RegenSystem.onTick()     ← HP/mana/stamina regen
```

Movement and animations run on `update()` (delta time) for smoothness. A* path execution (walking between tiles) is delta-time driven with a configurable `walkSpeed` (tiles per second), but the decision to start walking originates from a tick or a click event.

**Tick counter:** The engine maintains an integer tick counter (increments forever). Systems that need "every 5 ticks" simply check `tick % 5 === 0`.

---

### 2.3 EventBus

**Why EventBus over direct references:**  
In a game with many interconnected systems (combat affects skills, skills affect inventory, inventory affects UI, etc.), direct references create a dependency web that breaks when you add new systems. EventBus means every system is a black box — it emits events and reacts to events. Adding a new system never requires modifying existing ones.

**How it works:**  
A singleton `EventBus` (extending Node's `EventEmitter` or a simple custom implementation) is imported anywhere in the codebase. Systems emit named events with typed payloads. Other systems and UI components listen to those events.

```
EventBus flow example — player kills an enemy:

CombatSystem         EventBus              SkillSystem
     │                  │                      │
     │── emit ─────────►│── ENEMY_KILLED ──────►│ awards combat XP
                        │                      │
                        │── ENEMY_KILLED ──────►│ LootSystem: roll drops
                        │                      │
                        │── ENEMY_KILLED ──────►│ SpawnSystem: start respawn timer
                        │                      │
                        │── ENEMY_KILLED ──────►│ UIScene: show floating text
```

**All event names are defined as string constants** in `events.types.ts`. No magic strings anywhere.

**Event payload rule:** Every event carries a typed payload object. Never emit bare primitives. This makes events self-documenting and forward-compatible.

---

### 2.4 Registry

The Registry loads all JSON data files on boot and exposes typed getter methods. It is the single source of truth for static game data.

```
Registry.getItem('iron_sword')      → ItemDef
Registry.getEnemy('goblin_warrior') → EnemyDef
Registry.getSkill('mining')         → SkillDef
Registry.getRecipe('iron_bar')      → RecipeDef
Registry.getMap('forest_edge')      → MapDef
```

Systems never read JSON directly. They always go through Registry. This means data can later come from a server response without changing any system code.

---

### 2.5 SaveAdapter

The SaveAdapter is an interface with two implementations: `LocalStorageSave` (now) and `ServerSave` (future). All persistence goes through this interface.

```
SaveAdapter interface:
  save(slot: number, state: SaveState): Promise<void>
  load(slot: number): Promise<SaveState | null>
  listSlots(): Promise<SlotInfo[]>
  delete(slot: number): Promise<void>
```

`SaveState` is a plain serializable object defined in `save.types.ts`. It contains everything needed to reconstruct the game: player stats, position, inventory, skill XP, world state (respawn timers, ground items), and settings.

Auto-save fires every **30 ticks** (~18 seconds). Manual save on map transition and on browser `beforeunload`.

---

## 3. DATA LAYER

### 3.1 JSON Schema Conventions

Every JSON data file has a corresponding TypeScript interface in `data.types.ts`. The agent must define all interfaces first, then create the JSON files conforming to them.

**Naming convention:** Definition types end in `Def` (e.g., `ItemDef`, `EnemyDef`). Runtime instances end in nothing or are prefixed (e.g., `Item`, `EnemyInstance`).

### 3.2 Data Files — Required Shape

**items.json** — array of `ItemDef`
```
Each item has:
  id:           string       ← unique key
  name:         string
  type:         ItemType     ← see valid types below
  subtype:      string       ← e.g. 'sword', 'axe', 'staff', 'bow', 'helmet', 'ring'
  icon:         string       ← sprite key (frame from item icon sheet)
  stackable:    boolean
  maxStack:     number       ← 1 if not stackable
  value:        number       ← base sell price in gold
  examine:      string       ← shown in tooltip examine line
  levelReq:     number       ← 0 = no requirement
  skillReq:     string | null ← which skill the levelReq applies to (null = any)
  equipSlot:    EquipSlot | null  ← which slot it occupies when equipped
  stats:        ItemStats | null  ← { attack, defense, speed, magicAttack, magicDefense }
  toolTier:     number | null ← 1-5 for tools; determines which nodes can be used
  combatStyle:  CombatStyle | null ← 'melee' | 'ranged' | 'magic' (for weapons only)
  projectileId: string | null ← for ranged/magic weapons: which projectile they fire
  onUse:        ItemUseEffect | null ← for consumables (see §50)

Valid ItemType values:
  'weapon'      ← equippable, has combatStyle
  'armor'       ← equippable, has equipSlot (helmet/chest/legs/feet/gloves)
  'accessory'   ← equippable, has equipSlot (ring/amulet)
  'tool'        ← equippable or in inventory, has toolTier
  'consumable'  ← usable item (food, potion, scroll)
  'resource'    ← raw material (ore, log, fish, herb)
  'quest_item'  ← cannot be dropped, sold, or destroyed
  'recipe_book' ← unlocks a recipe on use
  'ammo'        ← consumed by ranged weapons (arrows, bolts)

Valid EquipSlot values:
  'weapon' | 'offhand' | 'helmet' | 'chest' | 'legs' | 'feet' | 'gloves' | 'ring' | 'amulet'
```

**enemies.json** — array of `EnemyDef`
```
Each enemy has:
  id:            string
  name:          string
  sprite:        string
  hp:            number
  attack:        number       ← base damage before randomization
  defense:       number       ← flat damage reduction
  speed:         number       ← movement speed in tiles/second (e.g. 3.0)
  attackRange:   number       ← tiles. 1 = melee-adjacent. 3+ = ranged (fires projectile)
  attackProjectile: string | null ← projectileId for ranged enemies (null = melee)
  missChance:    number       ← 0.0–1.0, default 0. Probability this enemy's attacks miss.
  aggroRange:    number       ← tiles to detect player
  deAggroRange:  number       ← tiles at which enemy gives up chase
  respawnTime:   number       ← ticks until respawn after death
  xpReward:      number       ← XP awarded to each active skill in combat
  nocturnal:     boolean      ← aggroRange +2 at night if true
  nightOnly:     boolean      ← only spawns during night phase
  generatesThreatTable: boolean   ← if true, uses ThreatSystem (bosses + elites). false = single aggro target (simple enemies)
  bossScript:   BossScriptDef | null  ← only for isBoss: true (see §57)
  isBoss:        boolean      ← triggers camera shake on spawn, larger HP bar, boss music
  lootTable:     array of { itemId, chance, minQty, maxQty }
  behavior:      'passive' | 'patrol' | 'aggressive'
  onHitEffects:  string[]     ← statusEffectIds applied to player on hit
```

**skills.json** — array of `SkillDef`
```
Each skill has:
  id:       string
  name:     string
  icon:     string
  category: 'combat' | 'gathering' | 'production' | 'support'
  maxLevel: 200
  xpTable:  array of 200 numbers (cumulative XP required for each level)
  actions:  array of SkillActionDef

Each SkillActionDef:
  id:           string
  name:         string
  levelReq:     number
  toolTier:     number | null  ← minimum tool tier in inventory (null = no tool needed)
  nodeType:     string | null  ← which Tiled node type triggers this action (null = manual)
  xpReward:     number
  durationTicks: number        ← ticks per action cycle
  sfxKey:       string | null  ← AudioKeys constant for action sound
  produces:     array of { itemId, qty, chance }
  continuous:   boolean        ← if true, auto-loops until interrupted
```

**npcs.json** — array of `NPCDef`
```
Each NPC has:
  id:            string
  name:          string
  sprite:        string
  role:          array of ('merchant' | 'quest' | 'trainer' | 'banker')
  shopId:        string | null
  questIds:      string[]      ← quests this NPC offers
  closesAtNight: boolean
  dialogue:
    greeting:    string        ← shown when dialogue opens
    shopText:    string | null ← one-liner before shop opens (null = open immediately)
    noQuestText: string        ← shown when QUEST clicked but nothing available
    closedText:  string        ← shown when interacted at night while closed
    lines:       string[]      ← ambient lines (future use)
  examine:       string
```

**recipes.json** — array of `RecipeDef`
```
Each recipe has:
  id:            string
  skillId:       string
  levelReq:      number
  stationReq:    string | null ← interactable type id required nearby
  inputs:        array of { itemId, qty }
  outputs:       array of { itemId, qty }
  xpReward:      number
  durationTicks: number
  discovery:     'always' | 'level_up' | 'recipe_book'
```

**shops.json** — array of `ShopDef`
```
Each shop has:
  id:     string
  name:   string
  tier:   number  ← 1-5
  stock:  array of { itemId, buyPrice, sellPrice, unlimited: boolean, qty?: number }
```

**quests.json** — array of `QuestDef`
```
Each quest has:
  id:            string
  name:          string
  giverNpcId:    string
  description:   string
  prerequisiteQuestIds: string[]
  objectives:    array of QuestObjective
  rewards:       { xp: Record<skillId, number>, items: [{itemId, qty}], gold: number, unlocks: string[] }
  repeatable:    boolean

QuestObjective:
  id:     string
  type:   'GATHER' | 'KILL' | 'REACH' | 'VISIT' | 'DELIVER' | 'TALK'
  target: string   ← itemId / enemyId / mapId / npcId depending on type
  qty:    number
  description: string
```

**world.json** — world registry
```
starterMapId:  string       ← id of the map new players spawn in
maps:          array of MapDef
connections:   array of { fromMapId, toMapId, fromPortalId, toPortalId }

MapDef:
  id:           string
  file:         string      ← path to .tmj relative to /public/maps/
  displayName:  string
  musicTrack:   string      ← AudioKeys MUSIC_* constant
  loadingTip:   string | null
  respawnMapId: string      ← map the player respawns in after dying here (fallback if no deathProfile checkpoint)
  respawnTile:  TileCoord   ← { tileX, tileY } fallback respawn position
  zone:         string      ← 'town' | 'forest' | 'dungeon' | 'cave' | 'raid' | etc.
  lootMode:     'shared_fcs' | 'instanced'   ← 'shared_fcs' = first-come-first-served (default). 'instanced' = each player gets private loot roll
  deathProfile: string      ← references DeathProfileDef.id (see §59). Default: 'standard'
```

---

## 4. MAP SYSTEM

### 4.1 Tiled Map Convention

All maps are created in Tiled and exported as `.tmj` (JSON). Every map **must** follow this exact layer structure or the engine will reject it:

```
Layers (bottom to top):
  1. ground          ← base terrain tiles (always passable)
  2. decoration      ← visual only (grass tufts, flowers) — passable
  3. objects         ← trees, rocks, walls — solid by default
  4. above_player    ← rooftops, tree canopy — renders above entities
  5. [object layer] portals     ← Tiled Object Layer, not tile layer
  6. [object layer] spawns      ← enemy/NPC spawn points
  7. [object layer] interacts   ← resource nodes, doors, chests
```

Tilesets must be embedded or use relative paths resolvable from `/public/assets/tilesets/`.

### 4.2 Tile Properties

Tiles in the `objects` layer can have custom properties set in Tiled:

```
solid: boolean          ← blocks movement
interactable: string    ← links to an interactable definition id
resourceNode: string    ← links to a resource node type id
```

On map load, the engine reads these properties and builds a **collision grid** (2D boolean array) and an **interactable map** (tile coord → interaction data) used by all systems at runtime.

### 4.3 Portals (Map Transitions)

Portals are Tiled Object Layer objects of type `portal`. Required properties:

```
id: string              ← unique within map
targetMapId: string     ← id from world.json
targetPortalId: string  ← which portal to appear at in target map
```

When the player steps on a portal tile:
1. `WorldSystem` emits `MAP_TRANSITION_START` with target map data
2. `TransitionScene` runs fade-out (300ms)
3. Current `GameScene` unloads: despawns entities, saves world state to SaveAdapter
4. `PreloadScene` loads new map assets if not cached
5. New `GameScene` starts with player positioned at target portal
6. `TransitionScene` runs fade-in (300ms)
7. `MAP_TRANSITION_COMPLETE` event fires

### 4.4 World Map (Continent Structure)

```
CONTINENT STRUCTURE — logical grouping only, all maps connect via portals

  Continent A (starter)        Continent B (mid)
  ┌──────────────────┐         ┌──────────────────┐
  │ town_start       │─────────│ port_harrow       │
  │ forest_edge      │         │ swamp_depths      │
  │ mine_entrance    │         │ ruins_west        │
  │ mine_level1      │         │ ruins_east        │
  └──────────────────┘         └──────────────────┘
           │                            │
  Continent C (hard)           Continent D (endgame)
  ┌──────────────────┐         ┌──────────────────┐
  │ volcanic_fields  │─────────│ shadowrealm_gate  │
  │ dungeon_fire     │         │ ...               │
  └──────────────────┘         └──────────────────┘
```

Map connections are defined only in `world.json`. The map files themselves have no knowledge of each other — they only know their own portal IDs.

---

## 5. ENTITY SYSTEM

### 5.1 Entity Base

All interactive game objects (player, enemies, NPCs, ground items) extend `Entity`. An Entity is a **data container** — it holds state but contains no game logic. Systems operate on entities.

```
Entity base fields:
  id: string (uuid)
  type: 'player' | 'enemy' | 'npc' | 'groundItem'
  position: TileCoord { tileX, tileY }
  pixelPosition: { x, y }   ← for smooth movement interpolation
  mapId: string
  sprite: Phaser.GameObjects.Sprite (set by GameScene after creation)
```

### 5.2 Player Entity

```
Extends Entity, adds:
  stats: { hp, maxHp, mana, maxMana, stamina, maxStamina }
  gold: number
  inventory: Inventory       ← see §7
  equipment: Equipment       ← see §7
  skills: Record<skillId, { level, xp }>
  activeTarget: Entity | null
  movePath: TileCoord[]      ← current A* path
  state: PlayerState   ← 'idle' | 'walking' | 'attacking' | 'gathering' | 'crafting' | 'trading' | 'dead' | 'stunned'
  activeEffects: ActiveEffect[]    ← see §39
  flags: Record<string, boolean>   ← quest flags, discovered maps, etc.
```

### 5.3 Enemy Entity

```
Extends Entity, adds:
  defId: string              ← reference to EnemyDef in Registry
  currentHp: number
  state: EnemyState          ← managed by EntitySystem state machine
  spawnPoint: TileCoord
  aggroTarget: string | null ← playerId of current primary target (highest threat)
  threatTable: Map<string, number>  ← playerId → accumulated threat value
                                       Only populated if EnemyDef.generatesThreatTable = true
                                       Simple enemies: threatTable empty, aggroTarget = first player who engaged
  pathToTarget: TileCoord[]
  respawnAt: number | null   ← tick number when to respawn (null = alive)
  bossPhase: number          ← current boss phase index (0 = not in any phase yet)
  enrageAt: number | null    ← tick when enrage triggers (null = no enrage timer)
```

### 5.4 Enemy State Machine

Each enemy runs a simple state machine. States are objects with `enter()`, `tick()`, and `exit()` methods. EntitySystem calls `tick()` on each enemy's current state every game tick.

```
States:
  IDLE           → wanders randomly near spawn (low frequency)
  AGGRO          → acquired a target; begin pathfinding toward it
  CHASE          → following path to target
  ATTACK         → target in range; execute attack on tick
  SPECIAL_ATTACK → executing a boss special attack (see §57); movement may be locked
  RETURN         → lost target or target died; path back to spawn
  ENRAGE         → all stats ×2, cannot be kited; only for isBoss = true
  DEAD           → sprite hidden; waiting for respawn tick

Transitions:
  IDLE           → AGGRO          : player enters aggroRange
  AGGRO          → CHASE          : path computed
  CHASE          → ATTACK         : target within enemy.attackRange tiles
  CHASE          → RETURN         : target left deAggroRange AND threatTable empty
  ATTACK         → CHASE          : target moved away
  ATTACK         → SPECIAL_ATTACK : BossScriptSystem triggers special attack cooldown
  SPECIAL_ATTACK → ATTACK         : special attack complete
  ATTACK         → RETURN         : all threats cleared (target died / left deAggroRange)
  ATTACK         → DEAD           : hp ≤ 0
  ATTACK         → ENRAGE         : enrageAt tick reached (boss only)
  ENRAGE         → DEAD           : hp ≤ 0
  RETURN         → IDLE           : reached spawn point
  DEAD           → IDLE           : respawnAt tick reached
```

For enemies with `generatesThreatTable: false` (simple enemies), SPECIAL_ATTACK and ENRAGE are never entered. The state machine is identical to v5.0 for these enemies.

---

## 6. MOVEMENT SYSTEM

### 6.1 A* Pathfinding

`AStar.ts` is a standalone module with no dependencies on Phaser or any system. It takes a collision grid, a start `TileCoord`, and an end `TileCoord`, and returns an array of `TileCoord` (the path) or null (no path found).

Optimizations required from the start:
- Max path length cap (e.g., 50 tiles) — refuse to compute cross-map paths
- Cache the collision grid reference (rebuilt only on map load)
- Diagonal movement: disabled (4-directional only, classic retro MMO feel)

### 6.2 Player Movement Flow

```
1. Player clicks tile (X, Y) on canvas
2. GameScene converts screen coords → tile coords
3. If tile is solid → ignore click
4. If tile has interactable/entity → route to appropriate system (not MovementSystem)
5. Else → MovementSystem.requestPath(player, targetTile)
6. A* runs → returns path array
7. Path stored on Player entity as movePath
8. Each frame (update): MovementSystem.stepAlongPath(player, delta)
   - Interpolates pixel position toward next tile center
   - When center reached: advance to next tile in path
   - When path empty: player.state = 'idle'
```

### 6.3 Walk Speed

All entity speeds are specified in **tiles/second** in JSON data. The MovementSystem converts to pixels per frame using delta time: `pixelsToMove = (TILE_SIZE × speed × delta) / 1000`. This produces smooth animation at any framerate.

```
Default player speed:  6.0 tiles/sec  (Config.PLAYER_WALK_SPEED)
Enemy speed:           defined per enemy in enemies.json (e.g. 3.0, 4.5)
Speed with haste buff: clamped 1.0–12.0 tiles/sec (see §39 stat_modify)
```

Never store speed in tiles/tick. The tick rate may change in config; tiles/second is stable and intuitive.

---

## 7. INVENTORY SYSTEM

### 7.1 Inventory Model

```
Inventory:
  slots: Array<ItemStack | null>   ← fixed size (28 slots)
  maxSlots: number

ItemStack:
  itemId: string
  quantity: number
```

The inventory is purely data. No Phaser objects. The DOM `InventoryPanel` reads from the Player's inventory and renders it. All modifications go through `InventorySystem` which emits `INVENTORY_CHANGED` events after every mutation.

### 7.2 Inventory Operations

All operations are atomic and validated:

```
addItem(itemId, qty) → Result
  - Stack onto existing stack if stackable and not full
  - Find empty slot if no existing stack
  - Return { success: false, reason: 'FULL' } if no room

removeItem(itemId, qty) → Result
  - Find stacks, reduce quantity
  - Return { success: false, reason: 'NOT_ENOUGH' } if insufficient

hasItem(itemId, qty) → boolean

moveSlot(fromIndex, toIndex) → void   ← drag-and-drop support

splitStack(slotIndex, qty) → void     ← shift+click behavior
```

### 7.3 Equipment

```
Equipment slots: head, chest, legs, feet, hands, weapon, offhand, ring, amulet

equip(itemId) → Result
  - Validates itemId is equippable type
  - Checks level requirement against player skill levels
  - Swaps current item back to inventory if slot occupied
  - Emits EQUIPMENT_CHANGED

unequip(slot) → void
  - Returns item to inventory
  - Emits EQUIPMENT_CHANGED
```

`EQUIPMENT_CHANGED` causes `CombatSystem` to recalculate derived stats (effective attack, defense).

---

## 8. SKILL SYSTEM

### 8.1 Skill Architecture

Skills are defined entirely in `skills.json`. The `SkillSystem` is generic — it does not contain code for "fishing" or "mining" specifically. It processes `SkillActionDef` objects.

```
SkillSystem responsibilities:
  - Maintain progress timers for active skill actions
  - Award XP on action completion
  - Calculate level from total XP (binary search on xpTable)
  - Emit level-up events
  - Validate pre-conditions (tool equipped, level met, near correct resource)
```

### 8.2 Skill Action Flow

```
1. Player clicks a resource node (tree, rock, fishing spot)
2. InputSystem emits NODE_INTERACT_REQUESTED { nodeType, tileCoord }
3. SkillSystem validates:
   a. Player has required skill level (SkillActionDef.levelReq)
   b. If SkillActionDef.toolTier > 0: player has ANY tool of that tier or higher
      anywhere in inventory (does NOT need to be equipped)
   c. Player is within 1 tile of the node
4. If invalid: SKILL_ACTION_INTERRUPTED with reason, ActionLog message
5. If valid:
   a. Player pathfinds adjacent to node if not already there
   b. player.state = 'gathering'
   c. SKILL_ACTION_STARTED emitted
   d. HUD action progress bar appears
6. Every tick: SkillSystem decrements action timer, emits SKILL_ACTION_TICK
7. Timer reaches 0:
   a. Roll produces table → add items to inventory via InventorySystem
   b. Award XP via SkillSystem.awardXP()
   c. Emit SKILL_ACTION_COMPLETE
   d. If node has depletion chance: roll — if depleted, emit NODE_DEPLETED,
      swap tile visual, SpawnSystem schedules respawn
   e. If SkillActionDef.continuous = true AND node still active AND player
      has not moved/clicked elsewhere: restart timer (auto-loop)
   f. If not continuous: player.state = 'idle', bar disappears
```

**Auto-loop behavior:** Gathering actions are continuous by default (`continuous: true` in SkillActionDef). The player clicks once to start; the action repeats automatically until:
- The player clicks to move somewhere else
- The player clicks a different target
- The node depletes and does not respawn immediately
- The player dies
- An enemy attacks the player (combat interrupts gathering)

Crafting and production actions are **not** auto-loop by default — they use the quantity selector in CraftingPanel instead.

### 8.3 XP & Leveling

XP table in `skills.json` defines cumulative XP required per level (200 entries). Levels are derived at read time — the player stores only raw total XP per skill. Level is computed as `findLevelForXP(skill.xp, xpTable)` via binary search.

On level-up:
- Emit `SKILL_LEVEL_UP { skillId, newLevel }`
- UIScene shows floating level-up text over player
- DOM `SkillsPanel` refreshes the skill row
- ActionLog records the event

---

## 9. COMBAT SYSTEM

### 9.1 Combat Flow

```
1. Player LEFT-CLICKS an enemy
   → InputSystem resolves click target as enemy entity
   → Emits ATTACK_REQUESTED { attackerId: playerId, targetId: enemyId }

2. CombatSystem.onAttackRequested():
   a. Determine combat style from equipped weapon:
      weapon.combatStyle = 'melee'  → melee attack (see §9.4)
      weapon.combatStyle = 'ranged' → ranged attack (see §9.5)
      weapon.combatStyle = 'magic'  → magic attack (see §9.5)
      no weapon equipped            → bare-hands melee (combatStyle = 'melee', attack = 1)
   b. Set player.activeTarget = enemy
   c. Emit COMBAT_TARGET_SET

3. Player pathfinds to within weapon's effective range of target:
   melee:  1 tile (adjacent)
   ranged/magic: weapon's attackRange field (default 5 tiles)

4. Every tick while target is valid and in range:
   CombatSystem.resolveAttack(player, enemy)
```

### 9.2 Attack Resolution

```
resolveAttack(attacker, defender):

  1. Miss check:
     missRoll = Math.random()
     if missRoll < defender.missChance:
       emit DAMAGE_DEALT { isMiss: true, damage: 0 }
       ActionLog: "Your attack misses."
       return

  2. Damage roll:
     baseDamage = attacker.effectiveAttack - defender.effectiveDefense
     baseDamage = Math.max(1, baseDamage)
     damage = Math.floor(random(baseDamage * 0.8, baseDamage * 1.2))

  3. Apply onHitEffects from weapon (if any):
     weapon.onHitEffects.forEach(id => StatusEffectSystem.apply(defender, id, attacker.id))

  4. Reduce defender HP
  5. Emit DAMAGE_DEALT { attackerId, defenderId, damage, isMiss: false }
  6. If ranged/magic: ProjectileSystem fires visual projectile (cosmetic only — damage
     is already resolved. Projectile hits on arrival.)

  7. Enemy counter-attack (if in range on their tick):
     Same resolution, roles reversed. Enemy missChance from EnemyDef.
```

### 9.3 Derived Combat Stats

Recalculated on `EQUIPMENT_CHANGED` and `STATUS_EFFECT_APPLIED/REMOVED`:

```
effectiveAttack  = floor(relevantSkillLevel * 0.6 + relevantSkillLevel / 10)
                 + (weapon?.stats.attack ?? 1)
                 + sum(stat_modify 'attack' effects)

  relevantSkillLevel:
    combatStyle 'melee'  → Melee skill level
    combatStyle 'ranged' → Ranged skill level
    combatStyle 'magic'  → Magic skill level

effectiveDefense = floor(defenseLevel * 0.6 + defenseLevel / 10)
                 + sum(equipped armor stats.defense)
                 + sum(stat_modify 'defense' effects)
```

### 9.4 Melee Combat

Player must be 1 tile adjacent to the target (no diagonal). Path is recalculated if enemy moves. Attack fires every tick while adjacent. Moving away cancels auto-attack.

### 9.5 Ranged & Magic Combat

Determined by equipped weapon's `combatStyle` field:
- `weapon.combatStyle = 'ranged'` → fires the projectile defined by `weapon.projectileId`
- `weapon.combatStyle = 'magic'` → fires the projectile defined by `weapon.projectileId`

Player can attack from up to `weapon.attackRange` tiles away (default 5 if not set). Player does **not** need to be adjacent — they stop pathfinding once within range. If the enemy moves out of range, the player chases to get back in range.

Damage is resolved instantly on the tick (authoritative). The projectile sprite is cosmetic — it flies to the target and plays the hit effect, but has no game-logic purpose beyond visuals.

For ranged weapons: one ammo item (`weapon.ammoItemId`) is consumed per shot. If inventory has no ammo, combat is cancelled with ActionLog: "You have no arrows."

### 9.6 Enemy Death

```
If enemy.hp ≤ 0:
  1. Emit ENEMY_KILLED { enemyId, killerId, position }
  2. LootSystem rolls and spawns ground items
  3. SkillSystem awards XP for relevant combat skill
  4. SpawnSystem schedules respawn (enemy.respawnTime ticks)
  5. CombatSystem clears player.activeTarget
  6. player.state = 'idle'
```

### 9.7 Player Death & Respawn

Death behavior is determined by the current map's `deathProfile` field (see §59). The default profile `'standard'` matches the original design.

```
On player.hp ≤ 0:
  1. Emit PLAYER_DIED
  2. player.state = 'dead'
  3. InputSystem.block()
  4. Camera shake: duration 400ms, intensity 0.020

  Load deathProfile = Registry.getDeathProfile(currentMap.deathProfile ?? 'standard')

  Item handling (if deathProfile.dropItems = true):
    a. Sort inventory by item value (descending)
    b. Keep top 3 items (move to temp array)
    c. Drop remaining inventory items as GroundItems at player's tile
    d. Equipped items are KEPT (only unequipped inventory is dropped)
    e. Restore kept 3 items to inventory
  If deathProfile.dropItems = false:
    Inventory untouched.

  Resource penalties:
    f. Lose floor(gold × deathProfile.goldLossPercent / 100). Banked gold unaffected.
    g. For each skill with XP > 0:
         xpLoss = floor(xpInCurrentLevel × deathProfile.xpLossPercent / 100)
         Subtract xpLoss (never drops below current level floor — cannot level down)

  Respawn:
    h. After 3 seconds (or deathProfile.softRespawnTicks × TICK_RATE_MS):
       Switch by deathProfile.respawnType:
         'town'             → transition to world.json[currentMap].respawnMapId at respawnTile
         'dungeon_entrance' → transition to dungeon entrance tile of current dungeon
         'checkpoint'       → CheckpointSystem.getCheckpoint(playerId, mapId) or fallback to entrance
         'same_tile'        → respawn in place (safe zones)
    i. Restore HP to floor(maxHp × deathProfile.respawnHpPercent / 100)
    j. Restore mana to 50% maxMana
    k. player.state = 'idle'
    l. InputSystem.unblock()
    m. Emit PLAYER_RESPAWNED { position }
```

---

## 10. LOOT SYSTEM

### 10.1 Loot Tables

Defined in `enemies.json` per enemy. Each entry: `{ itemId, chance (0.0–1.0), minQty, maxQty }`.

On `ENEMY_KILLED`:
1. Roll each loot table entry independently
2. Collect results
3. Create `GroundItem` entities at enemy's tile position
4. GroundItems persist for **3 minutes** (300 ticks) then auto-despawn
5. Emit `LOOT_DROPPED { groundItemIds, position }`

### 10.2 Ground Items

`GroundItem` entity: `{ itemId, quantity, position, despawnAtTick }`.

Player clicks a GroundItem → `InventorySystem.addItem()` → if success, remove GroundItem entity and its sprite. If inventory full, show "Inventory full" in ActionLog.

---

## 11. WORLD/SPAWN SYSTEM

### 11.1 Spawn Points

Defined in Tiled as Object Layer objects of type `spawn`. Required properties:
```
enemyId: string      ← which enemy to spawn
maxCount: number     ← max concurrent of this enemy near this point
radius: number       ← how far from point they can wander (IDLE state)
```

On map load, SpawnSystem reads all spawn points and creates initial enemy instances.

### 11.2 Respawn

When an enemy dies:
1. SpawnSystem records `{ spawnPointId, respawnAtTick: currentTick + enemy.respawnTime }`
2. Every tick, SpawnSystem checks pending respawns
3. When tick reached: create new Enemy entity at spawn point, add to scene

### 11.3 Resource Node Respawn

Same mechanism. Node types defined in tile properties (`resourceNode: 'oak_tree'`). Each node type has a `respawnTicks` value in `skills.json`. When depleted:
1. Tile visual changes (stump/empty rock — via tile index swap)
2. SpawnSystem schedules respawn
3. When tick reached: tile reverts, node is interactable again

---

## 12. UI ARCHITECTURE

### 12.1 Two-Layer UI

```
┌─────────────────────────────────────────────────┐
│  DOM Layer (position: absolute, pointer-events)  │  ← Panels
│  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │
│  │ Skills   │  │Inventory │  │  Action Log   │  │
│  └──────────┘  └──────────┘  └───────────────┘  │
│  ┌──────┐                    ┌───────────────┐   │
│  │ Char │                    │  Shop/Craft   │   │
│  └──────┘                    └───────────────┘   │
├─────────────────────────────────────────────────┤
│  Phaser UIScene (fixed camera, always on top)    │  ← HUD
│  HP bar, Mana bar, Stamina bar, floating text,  │
│  skill progress bar, day/night indicator         │
├─────────────────────────────────────────────────┤
│  Phaser GameScene (world camera, scrolling)      │  ← World
│  Tilemap, entities, ground items, name tags      │
└─────────────────────────────────────────────────┘
```

### 12.2 UIManager

`UIManager` is a class instantiated once. It:
- Holds references to all panel instances
- Subscribes to EventBus events and delegates to panels
- Handles panel open/close toggling (keyboard shortcuts and button clicks)
- Ensures only one "modal" panel (shop, craft) open at a time

Keyboard shortcuts:
```
I → toggle InventoryPanel
S → toggle SkillsPanel
C → toggle CharacterPanel
M → toggle MinimapPanel
```

### 12.3 ActionLog

Always visible. Fixed-height scrollable div, bottom-left of screen. Max 100 entries (oldest removed). Entries are color-coded:
```
white  → general info ("You chop an oak log.")
green  → XP gain ("Woodcutting: +12 XP")
yellow → level up ("Woodcutting level: 16!")
red    → damage received ("A goblin hits you for 8 damage.")
cyan   → loot ("You pick up: Iron Ore x2")
gray   → system ("Game saved.")
```

### 12.4 Context Menu

Right-click on any entity or item shows a context menu (DOM absolutely positioned at cursor). Options depend on target type:

```
Enemy:    [Attack] [Examine]
NPC:      [Talk] [Examine]
Item (ground): [Pick up] [Examine]
Item (inventory slot): [Use/Equip] [Drop] [Examine]
Tile (walkable): [Walk here]
Resource node: [<skill action name>] [Examine]
```

Context menu dismisses on any click outside it.

### 12.5 Floating Text

Rendered in `UIScene` (Phaser). On receiving events:
- `DAMAGE_DEALT` → red number at entity world position
- `SKILL_ACTION_COMPLETE` → teal "+XX XP" at player position  
- `SKILL_LEVEL_UP` → large yellow "LEVEL UP!" at player position
- `PLAYER_DIED` → large red "YOU DIED" center screen

All floating texts animate: appear at world position, drift upward 40px over 1.2s, fade out. Uses Phaser tweens.

---

## 13. DAY/NIGHT SYSTEM

A dark overlay rectangle is rendered inside **GameScene only**, at depth `DEPTH_OVERLAY` (100). It covers the scrolling world but does **not** affect UIScene. The HUD remains at full brightness at all times — only the game world darkens.

```
One full cycle = 20 real minutes = 2000 ticks

Alpha per phase:
  Day  (ticks 0–800):      alpha 0.0          (full brightness)
  Dusk (ticks 800–900):    alpha 0.0 → 0.55   (gradual ramp)
  Night (ticks 900–1700):  alpha 0.55         (dark)
  Dawn (ticks 1700–2000):  alpha 0.55 → 0.0  (gradual ramp)
```

The overlay is a Phaser `Graphics` object. On each tick during dusk/dawn, `DayNightSystem` recalculates the alpha and updates `graphics.setAlpha(alpha)`. During stable day/night it is only set once on phase entry, not every tick.

Night effects (each system listens to `DAY_NIGHT_CHANGED`):
- `EntitySystem`: `aggroRange += 2` for all enemies flagged `nocturnal: true`
- `SpawnSystem`: activate spawn points flagged `nightOnly: true`
- `SkillSystem`: fishing nodes flagged `nightFish: true` become interactable
- `ShopSystem`: NPCs with `closesAtNight: true` become non-interactive; sprite shows "CLOSED" tint

The HUD shows a sun/moon icon and a day-cycle progress bar. The icon and progress bar update on `DAY_NIGHT_CHANGED`. UIScene is never affected by the overlay.

---

## 14. SCENE LIFECYCLE

### 14.1 Boot & Load Order

```
BootScene
  └── Preload: global spritesheets, UI assets, fonts, placeholder_tileset.png
  └── Load + validate: all JSON via Registry (hard error on failure — see §48)
  └── Determine: new game or continue?
       → If no save slots exist: start CharacterSelectScene (new game only)
       → If saves exist: start CharacterSelectScene (shows all 3 slots)

CharacterSelectScene
  └── Shows 3 save slots (see §54)
  └── New Game: character name + appearance → saves slot → PreloadScene(starterMapId)
  └── Continue: load slot → PreloadScene(savedMapId)
  └── Delete: confirm → delete slot → refresh

PreloadScene (receives: targetMapId)
  └── Shows loading screen (§34)
  └── Loads: .tmj for targetMapId + referenced tilesets
  └── Minimum 800ms display time
  └── On complete → start GameScene + UIScene (parallel)

GameScene
  └── onCreate: parse tilemap, build grids, spawn entities, place player
  └── onUpdate: MovementSystem.step(), ProjectileSystem.update(), sprites, camera
  └── onShutdown: serialize world state, cleanup (§33)

UIScene (parallel, fixed camera, never restarts on map transition)
  └── onCreate: HUD bars, EventBus listeners
  └── onUpdate: update bar fills, floating texts

TransitionScene
  └── Brief: fade out (300ms) → signal → fade in (300ms)

DebugScene (DEV only, parallel)
  └── Toggle with backtick key
  └── Overlays, inspector, FPS counter
```

### 14.2 TickEngine Pause Behavior

`TickEngine` listens to `document.addEventListener('visibilitychange')`.

```
On tab-out (document.hidden = true):
  TickEngine.pause()
  → clearInterval on the 600ms timer
  → Store pausedAtTick and pausedAtTimestamp

On tab-back (document.hidden = false):
  TickEngine.resume()
  → Restart 600ms interval from current tick
  → Emit GAME_PAUSED_DURATION { ms } for systems that use real-time timers
  → FarmingSystem uses this to advance farm plots (see §50)
```

This means: combat, skill actions, enemy AI, respawn timers, and day/night all **pause** when the tab is inactive. Only farm plot growth continues in real-time (tracked by Unix timestamp, not ticks — see §50.5).

### 14.3 Scene Communication

GameScene and UIScene communicate **only via EventBus**. UIScene never holds a reference to GameScene. UIScene does not restart on map transitions — it persists and refreshes state via EventBus events.

---

## 15. PLACEHOLDER ASSET SYSTEM

Until real assets are integrated, the engine uses pre-generated placeholder PNGs. These are committed to the repository so Tiled maps can reference them by real file paths.

### 15.1 Placeholder Tileset

`/public/assets/tilesets/placeholder_tileset.png` — a 288×32px PNG (9 tiles wide, 1 tile tall). Generated once using an offline Node.js script (`scripts/generate_placeholders.ts`) and committed. **Not generated at runtime** — Tiled .tmj files reference it by path and Phaser loads it normally.

```
Tile index → color mapping:
  0  → #2d5a1b  (grass)
  1  → #6b4c2a  (dirt)
  2  → #1a3a5c  (water)
  3  → #555555  (stone)
  4  → #3d2b10  (tree — solid)
  5  → #aaaaaa  (path)
  6  → #b8963e  (sand)
  7  → #111111  (cave floor)
  8  → #4a1010  (dungeon floor)
```

### 15.2 Placeholder Sprites

Each entity type uses a Phaser `Graphics` object converted to texture via `scene.textures.addCanvas()`. Generated once in `BootScene` and reused.

```
Player     → white circle 28px diameter, small direction line
Enemy      → red circle (size scales with enemy tier: tier1=20px, tier3=28px)
NPC        → yellow circle 24px
GroundItem → cyan square 14×14px
Projectile → small white circle 6px
```

Sprites are stored in `BootScene` as texture keys prefixed `ph_` (e.g., `ph_player`, `ph_enemy_small`).

### 15.3 Swapping Real Assets

When `32rogues` assets are ready:
1. Add spritesheets to `public/assets/sprites/`
2. Update `BootScene` preload calls (replace `ph_*` texture generation with `load.spritesheet()`)
3. Update entity sprite assignments in `GameScene` (change texture key only)
4. Replace `placeholder_tileset.png` with the real tileset PNG at the same path
5. Update Tiled maps to reference real tileset frames

Zero system logic changes. Asset keys are the only coupling point.

---

## 16. MVP DELIVERABLE

The MVP is all systems wired up and functional with placeholder graphics. No content is required — the point is that adding content (new enemies, skills, maps) requires only editing JSON files.

### MVP Acceptance Checklist

```
CORE
[ ] Vite + Phaser 3 + TypeScript project boots with no errors
[ ] EventBus functional, events logged to console in dev mode
[ ] TickEngine firing at 600ms, tick counter incrementing
[ ] Registry loads all JSON files, getters return typed data

WORLD
[ ] One Tiled map loads and renders correctly with placeholder tileset
[ ] Collision grid built correctly from tile properties
[ ] Camera follows player
[ ] At least one portal exists and map transition works (fade + load)

PLAYER
[ ] Player spawns at correct position
[ ] Click-to-move with A* pathfinding works
[ ] Player walks smoothly between tiles (pixel interpolation)
[ ] Player cannot walk through solid tiles

ENTITIES
[ ] At least 2 enemy types defined in enemies.json
[ ] Enemies spawn at spawn points on map load
[ ] Enemy state machine runs: idle wander, aggro on player, chase, attack, return
[ ] Enemies respawn after configured ticks

COMBAT
[ ] Player can click enemy to auto-attack
[ ] Damage calculated and applied each tick
[ ] Floating damage numbers appear
[ ] Enemy dies, loot drops as ground items
[ ] Player can pick up ground items
[ ] Player can die, items drop, respawn at town

SKILLS
[ ] At least 2 skills defined in skills.json (e.g., Woodcutting, Mining)
[ ] Resource nodes on map are interactable
[ ] Clicking node starts skill action with progress timer
[ ] Action completes, item added to inventory, XP awarded
[ ] Level-up detection and event firing works

INVENTORY
[ ] Inventory holds 28 slots
[ ] Items stack correctly
[ ] InventoryPanel renders all slots
[ ] Right-click context menu on inventory items works

UI
[ ] HP / Mana / Stamina bars update in real time
[ ] ActionLog receives and displays color-coded entries
[ ] SkillsPanel shows all skills with level and XP bar
[ ] InventoryPanel opens/closes with I key
[ ] Floating text (damage, XP, level up) renders and animates

PERSISTENCE
[ ] Game auto-saves every 30 ticks
[ ] Save/load correctly restores: position, inventory, skill XP, gold
[ ] On first load with no save: character creation screen (name input)

DAY/NIGHT
[ ] Overlay alpha changes over time correctly
[ ] Sun/moon HUD indicator updates
```

---

## 17. EXTENSIBILITY GUIDE

This section tells future agents how to add content without touching engine code.

### Add a new enemy
1. Add entry to `enemies.json` following `EnemyDef` shape
2. Place spawn point object in any Tiled map with `enemyId` matching new entry
3. Done — no code changes

### Add a new skill
1. Add entry to `skills.json` with actions, XP table, level requirements
2. Define the `resourceNode` types it uses as tile properties in Tiled
3. Done — SkillSystem handles it generically

### Add a new item
1. Add entry to `items.json`
2. Reference it in loot tables, shop stock, or recipe outputs
3. Done

### Add a new map
1. Create map in Tiled following the layer convention (§4.1)
2. Export as `.tmj` to `public/maps/`
3. Add entry to `world.json` maps array
4. Add connection entries to `world.json` connections array
5. Add matching portal objects in both maps
6. Done

### Add a new system
1. Create `src/systems/NewSystem.ts`
2. Subscribe to relevant EventBus events in constructor
3. Emit new events as needed (add types to `events.types.ts`)
4. Instantiate in `GameScene.onCreate()`
5. Existing systems are unaffected

---

## 18. CONFIGURATION

All tunable constants live in `src/core/Config.ts` — a single plain object. No magic numbers in system code.

```
TICK_RATE_MS: 600
TILE_SIZE: 32
PLAYER_WALK_SPEED: 6          ← tiles per second
DEFAULT_ZOOM: 2
INVENTORY_SLOTS: 28
BANK_SLOTS: 200
MAX_PATH_LENGTH: 50
LOOT_DESPAWN_TICKS: 300       ← 3 minutes at 600ms/tick
AUTOSAVE_INTERVAL_TICKS: 30
DEATH_ITEM_KEEP_COUNT: 3
DEATH_GOLD_LOSS_PERCENT: 0.5
DEATH_XP_LOSS_PERCENT: 0.05
DAY_CYCLE_TICKS: 2000
AGGRO_CHECK_INTERVAL_TICKS: 2 ← check aggro every 2 ticks, not every tick
```

---

## 19. EVENTBUS — COMPLETE EVENT REGISTRY

All event names are string constants exported from `src/types/events.types.ts`. No magic strings anywhere in the codebase. Format: `CATEGORY_ACTION` in SCREAMING_SNAKE_CASE.

### 19.1 Movement Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `MOVE_REQUESTED` | GameScene (click) | MovementSystem | `{ entityId, targetTile: TileCoord }` |
| `MOVE_PATH_FOUND` | MovementSystem | GameScene (animate) | `{ entityId, path: TileCoord[] }` |
| `MOVE_PATH_FAILED` | MovementSystem | UIScene (log) | `{ entityId, reason: 'NO_PATH' \| 'TOO_FAR' \| 'SOLID' }` |
| `MOVE_TILE_ENTERED` | MovementSystem | WorldSystem, EntitySystem | `{ entityId, tile: TileCoord }` |
| `MOVE_COMPLETED` | MovementSystem | CombatSystem, SkillSystem | `{ entityId, finalTile: TileCoord }` |
| `MOVE_CANCELLED` | MovementSystem | UIScene | `{ entityId, reason: string }` |

### 19.2 Combat Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `ATTACK_REQUESTED` | GameScene (click) | CombatSystem | `{ attackerId, targetId }` |
| `ATTACK_CANCELLED` | CombatSystem | UIScene | `{ attackerId, reason: string }` |
| `DAMAGE_DEALT` | CombatSystem | UIScene (float text), ActionLog | `{ attackerId, defenderId, damage, isMiss: bool }` |
| `ENTITY_HEALED` | CombatSystem, SkillSystem | UIScene (float text) | `{ entityId, amount }` |
| `ENEMY_KILLED` | CombatSystem | LootSystem, SpawnSystem, SkillSystem, ActionLog | `{ enemyId, killerId, position: TileCoord }` |
| `PLAYER_DIED` | CombatSystem | UIScene, InventorySystem, SaveAdapter | `{ playerId, position: TileCoord }` |
| `PLAYER_RESPAWNED` | CombatSystem | GameScene, UIScene | `{ playerId, position: TileCoord }` |
| `COMBAT_TARGET_SET` | CombatSystem | UIScene (target frame) | `{ attackerId, targetId }` |
| `COMBAT_TARGET_CLEARED` | CombatSystem | UIScene | `{ attackerId }` |

### 19.3 Skill Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `SKILL_ACTION_STARTED` | SkillSystem | UIScene (progress bar), ActionLog | `{ playerId, skillId, actionId, durationTicks }` |
| `SKILL_ACTION_TICK` | SkillSystem | UIScene (progress bar) | `{ playerId, skillId, ticksRemaining }` |
| `SKILL_ACTION_COMPLETE` | SkillSystem | InventorySystem, ActionLog | `{ playerId, skillId, actionId, xpGained, itemsProduced }` |
| `SKILL_ACTION_INTERRUPTED` | SkillSystem | UIScene, ActionLog | `{ playerId, skillId, reason: string }` |
| `SKILL_XP_GAINED` | SkillSystem | UIScene (float text), ActionLog | `{ playerId, skillId, amount, totalXp }` |
| `SKILL_LEVEL_UP` | SkillSystem | UIScene (level-up fx), ActionLog, SkillsPanel | `{ playerId, skillId, newLevel }` |
| `NODE_INTERACT_REQUESTED` | GameScene (click) | SkillSystem | `{ playerId, nodeType, tileCoord }` |
| `NODE_DEPLETED` | SkillSystem | SpawnSystem, GameScene (tile swap) | `{ tileCoord, nodeType, mapId }` |
| `NODE_RESPAWNED` | SpawnSystem | GameScene (tile swap) | `{ tileCoord, nodeType, mapId }` |

### 19.4 Inventory Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `INVENTORY_ITEM_ADDED` | InventorySystem | InventoryPanel, ActionLog | `{ playerId, itemId, qty, slotIndex }` |
| `INVENTORY_ITEM_REMOVED` | InventorySystem | InventoryPanel | `{ playerId, itemId, qty, slotIndex }` |
| `INVENTORY_FULL` | InventorySystem | ActionLog, UIScene | `{ playerId, rejectedItemId }` |
| `INVENTORY_CHANGED` | InventorySystem | InventoryPanel (re-render), CraftingSystem | `{ playerId }` |
| `EQUIPMENT_CHANGED` | InventorySystem | CharacterPanel, CombatSystem (recalc stats) | `{ playerId, slot, itemId \| null }` |
| `ITEM_PICKUP_REQUESTED` | GameScene (click) | InventorySystem | `{ playerId, groundItemId }` |
| `ITEM_DROPPED` | InventorySystem | GameScene (spawn ground item) | `{ playerId, itemId, qty, position: TileCoord }` |
| `GROUND_ITEM_SPAWNED` | LootSystem | GameScene (sprite), UIScene | `{ groundItemId, itemId, qty, position }` |
| `GROUND_ITEM_DESPAWNED` | SpawnSystem | GameScene (remove sprite) | `{ groundItemId }` |

### 19.5 World / Map Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `MAP_TRANSITION_START` | WorldSystem | TransitionScene, GameScene (unload) | `{ fromMapId, toMapId, targetPortalId }` |
| `MAP_TRANSITION_READY` | TransitionScene | PreloadScene | `{ toMapId, targetPortalId }` |
| `MAP_TRANSITION_COMPLETE` | GameScene (new map) | UIScene, MinimapPanel, ActionLog | `{ mapId, mapDisplayName }` |
| `PORTAL_ENTERED` | MovementSystem | WorldSystem | `{ playerId, portalId, mapId }` |
| `MAP_LOADED` | GameScene | SpawnSystem, WorldSystem | `{ mapId }` |
| `MAP_UNLOADED` | GameScene | SpawnSystem (clear state) | `{ mapId }` |

### 19.6 Entity / Spawn Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `ENTITY_SPAWNED` | SpawnSystem | GameScene (create sprite) | `{ entityId, type, defId, position }` |
| `ENTITY_DESPAWNED` | SpawnSystem | GameScene (destroy sprite) | `{ entityId }` |
| `ENTITY_STATE_CHANGED` | EntitySystem | GameScene (animate) | `{ entityId, oldState, newState }` |
| `ENTITY_MOVED` | MovementSystem | EntitySystem (AI), GameScene | `{ entityId, fromTile, toTile }` |
| `SPAWN_SCHEDULED` | SpawnSystem | — (internal) | `{ spawnPointId, atTick }` |

### 19.7 Shop / Economy Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `SHOP_OPEN_REQUESTED` | GameScene (NPC click) | ShopSystem | `{ npcId, playerId }` |
| `SHOP_OPENED` | ShopSystem | ShopPanel (mount) | `{ shopId, shopDef, playerGold, playerInventory }` |
| `SHOP_CLOSED` | ShopPanel | ShopSystem | `{ shopId }` |
| `SHOP_BUY_REQUESTED` | ShopPanel | ShopSystem | `{ shopId, itemId, qty }` |
| `SHOP_SELL_REQUESTED` | ShopPanel | ShopSystem | `{ shopId, itemId, qty }` |
| `SHOP_TRANSACTION_COMPLETE` | ShopSystem | ShopPanel, InventorySystem, ActionLog | `{ type: 'buy'\|'sell', itemId, qty, goldDelta }` |
| `SHOP_TRANSACTION_FAILED` | ShopSystem | ShopPanel, ActionLog | `{ reason: 'NOT_ENOUGH_GOLD'\|'INVENTORY_FULL'\|'ITEM_NOT_IN_STOCK' }` |
| `GOLD_CHANGED` | ShopSystem, LootSystem | CharacterPanel, HUD | `{ playerId, newTotal, delta }` |

### 19.8 Crafting Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `CRAFT_PANEL_OPENED` | UIManager | CraftingPanel (mount) | `{ playerId }` |
| `CRAFT_REQUESTED` | CraftingPanel | CraftingSystem | `{ playerId, recipeId, qty }` |
| `CRAFT_STARTED` | CraftingSystem | CraftingPanel, ActionLog | `{ recipeId, durationTicks }` |
| `CRAFT_COMPLETE` | CraftingSystem | InventorySystem, ActionLog | `{ recipeId, outputs, xpGained }` |
| `CRAFT_FAILED` | CraftingSystem | CraftingPanel, ActionLog | `{ recipeId, reason: string }` |

### 19.9 Quest Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `QUEST_OFFERED` | GameScene (NPC click) | QuestSystem | `{ npcId, questId }` |
| `QUEST_ACCEPTED` | QuestSystem | QuestLog, ActionLog | `{ questId }` |
| `QUEST_DECLINED` | QuestSystem | — | `{ questId }` |
| `QUEST_PROGRESS` | QuestSystem | QuestLog | `{ questId, objectiveId, current, required }` |
| `QUEST_COMPLETED` | QuestSystem | ActionLog, QuestLog, InventorySystem | `{ questId, rewards }` |
| `QUEST_FAILED` | QuestSystem | ActionLog, QuestLog | `{ questId, reason }` |

### 19.11 Status Effect Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `STATUS_EFFECT_APPLIED` | StatusEffectSystem | UIScene (icons), CombatSystem (recalc stats), ActionLog | `{ entityId, effectId, stacks, durationTicks }` |
| `STATUS_EFFECT_REMOVED` | StatusEffectSystem | UIScene (icons), CombatSystem (recalc stats) | `{ entityId, effectId, reason: 'expired'\|'dispelled' }` |
| `STATUS_EFFECT_TICKED` | StatusEffectSystem | UIScene (floating text for DoT) | `{ entityId, effectId, behaviorType, value }` |

### 19.12 Projectile Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `PROJECTILE_FIRED` | ProjectileSystem | GameScene (sprite) | `{ ownerId, defId, fromTile, direction }` |
| `PROJECTILE_HIT` | ProjectileSystem | CombatSystem (apply damage), AudioSystem | `{ projectileId, targetId, damage }` |
| `PROJECTILE_HIT_WALL` | ProjectileSystem | GameScene (despawn sprite) | `{ projectileId, tile }` |
| `PROJECTILE_MISSED` | ProjectileSystem | GameScene (despawn sprite) | `{ projectileId }` |

### 19.13 Bank Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `BANK_OPEN_REQUESTED` | GameScene (interactable) | BankSystem | `{ playerId }` |
| `BANK_OPENED` | BankSystem | BankPanel (mount) | `{ contents: ItemStack[], inventorySlots: ItemStack[] }` |
| `BANK_CLOSED` | BankPanel | BankSystem | `{}` |
| `BANK_DEPOSIT_REQUESTED` | BankPanel | BankSystem | `{ itemId, qty }` |
| `BANK_WITHDRAW_REQUESTED` | BankPanel | BankSystem | `{ itemId, qty }` |
| `BANK_CHANGED` | BankSystem | BankPanel (re-render) | `{ contents: ItemStack[] }` |

### 19.14 Dialogue Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `DIALOGUE_REQUESTED` | InputSystem (left-click NPC) | DialoguePanel | `{ npcId }` |
| `DIALOGUE_OPENED` | DialoguePanel | InputSystem (block) | `{ npcId }` |
| `DIALOGUE_CLOSED` | DialoguePanel | InputSystem (unblock) | `{ npcId }` |
| `NPC_SHOP_OPENED_FROM_DIALOGUE` | DialoguePanel | ShopSystem | `{ npcId }` |
| `NPC_QUEST_OPENED_FROM_DIALOGUE` | DialoguePanel | QuestSystem | `{ npcId }` |

### 19.15 Consumable & Item Use Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `ITEM_USE_REQUESTED` | InventoryPanel (context menu) | InventorySystem | `{ playerId, itemId, slotIndex }` |
| `ITEM_USED` | InventorySystem | ActionLog, AudioSystem | `{ playerId, itemId }` |
| `CONSUMABLE_EFFECT_APPLIED` | InventorySystem | UIScene (float text), ActionLog | `{ playerId, itemId, effectType, value }` |

### 19.16 Camera Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `CAMERA_SHAKE` | CombatSystem, SpawnSystem | UIScene (shake call) | `{ duration: number, intensity: number }` |

### 19.17 Input Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `INPUT_BLOCKED` | InputSystem | — (internal tracking) | `{ reason: string }` |
| `INPUT_UNBLOCKED` | InputSystem | — (internal tracking) | `{}` |

### 19.18 Farming Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `FARM_PLOT_TILLED` | FarmingSystem | GameScene (tile swap) | `{ tileCoord, mapId }` |
| `FARM_PLOT_PLANTED` | FarmingSystem | GameScene (tile update) | `{ tileCoord, seedItemId, growthStage: 0 }` |
| `FARM_PLOT_GREW` | FarmingSystem | GameScene (tile update), ActionLog | `{ tileCoord, growthStage }` |
| `FARM_PLOT_READY` | FarmingSystem | GameScene (tile update), ActionLog | `{ tileCoord, cropItemId }` |
| `FARM_PLOT_HARVESTED` | FarmingSystem | InventorySystem, SkillSystem, GameScene | `{ tileCoord, cropItemId, qty, xpGained }` |
| `FARM_PLOT_WITHERED` | FarmingSystem | GameScene (tile update), ActionLog | `{ tileCoord }` |

### 19.19 Save System Events

| Event | Emitted By | Listened By | Payload |
|---|---|---|---|
| `GAME_SAVED` | SaveAdapter | ActionLog | `{ slot, timestamp }` |
| `GAME_LOADED` | SaveAdapter | All systems (restore state) | `{ slot, state: SaveState }` |
| `SAVE_FAILED` | SaveAdapter | ActionLog | `{ slot, reason: string }` |
| `GAME_PAUSED_DURATION` | TickEngine | FarmingSystem | `{ ms: number }` |

---

## 20. SHOP SYSTEM

### 20.1 NPC Merchant Tiers

Merchants are placed by hand in Tiled maps. Each merchant NPC has a `tierLevel` property (1–5) set in Tiled. The tier controls what stock the shop carries — higher tier shops stock better tools, gear, and materials. Tiers map loosely to skill level ranges:

```
Tier 1 (levelReq: 0)   → Basic tools, starter gear, common seeds/bait
Tier 2 (levelReq: 20)  → Iron-level tools and weapons, better consumables
Tier 3 (levelReq: 40)  → Steel-level gear, rare materials, potions
Tier 4 (levelReq: 60)  → Mithril-level gear, high-end crafting materials
Tier 5 (levelReq: 80)  → Endgame stock, unique items, rare recipes
```

Tier merchants are scattered across the world map — the player must explore to find them. A tier-3 merchant will not appear in the starter town. This creates natural progression through exploration, not gating.

Merchants with `closesAtNight: true` in their NPCDef become non-interactable during night phase. Their sprite plays an "indoors" animation or shows a "CLOSED" label.

### 20.2 Shop UI Layout

The ShopPanel is a DOM overlay divided into two columns:

```
┌─────────────────────────────────────────────────┐
│  🏪  MERCHANT NAME              [X] Close        │
│  Gold: 4,821g                                    │
├────────────────────┬────────────────────────────┤
│   SHOP STOCK       │   YOUR INVENTORY           │
│ ┌──┐┌──┐┌──┐┌──┐  │  ┌──┐┌──┐┌──┐┌──┐          │
│ │  ││  ││  ││  │  │  │  ││  ││  ││  │          │
│ └──┘└──┘└──┘└──┘  │  └──┘└──┘└──┘└──┘          │
│  Iron Axe    240g  │   Oak Log x14   14g/ea     │
├────────────────────┴────────────────────────────┤
│  [Selected: Iron Axe]  Qty: [1] [+][-]          │
│  Cost: 240g            [BUY]                     │
│  Your gold after: 4,581g                         │
└─────────────────────────────────────────────────┘
```

Left column = shop stock. Right column = player inventory (sellable items only — resources, weapons, armor). Clicking an item selects it and populates the bottom action bar. The bottom bar shows item name, quantity adjuster, total cost/revenue, and the BUY or SELL button.

### 20.3 Buy Flow

```
1. Player clicks item in shop stock column → item selected, shown in action bar
2. Player adjusts quantity (capped by gold and inventory space)
3. Player clicks BUY
4. ShopPanel emits SHOP_BUY_REQUESTED { shopId, itemId, qty }
5. ShopSystem validates:
   a. player.gold >= totalCost  → else TRANSACTION_FAILED: NOT_ENOUGH_GOLD
   b. inventory has room for qty items → else TRANSACTION_FAILED: INVENTORY_FULL
   c. item is in stock (unlimited items always pass) → else NOT_IN_STOCK
6. Deduct gold, add items to inventory
7. Emit SHOP_TRANSACTION_COMPLETE
8. ShopPanel refreshes both columns and gold display
9. ActionLog: "Bought Iron Axe x1 for 240g."
```

### 20.4 Sell Flow

```
1. Player clicks item in inventory column → item selected
2. Player adjusts quantity
3. Player clicks SELL
4. ShopPanel emits SHOP_SELL_REQUESTED { shopId, itemId, qty }
5. ShopSystem validates:
   a. player has qty of item → else TRANSACTION_FAILED
   b. item type is sellable (equipped items cannot be sold directly)
6. Remove items from inventory, add gold
7. Sell price = item.value (base) — no dynamic pricing for now
8. Emit SHOP_TRANSACTION_COMPLETE
9. ActionLog: "Sold Oak Log x14 for 196g."
```

### 20.5 Trading Skill Integration

The Trading skill passively improves sell prices. Formula:
```
effectiveSellPrice = floor(item.value * (1 + tradingLevel * 0.003))
```
At Trading level 1 the bonus is negligible (+0.3%). At level 100 it's +30%. At level 200 it's +60%. This makes Trading worth grinding for dedicated merchants without making it mandatory.

---

## 21. CRAFTING SYSTEM

### 21.1 Architecture

Crafting is driven entirely by `recipes.json`. The `CraftingSystem` is generic — it reads `RecipeDef` objects and processes them. No recipe logic is hardcoded.

A recipe has:
- `skillId` + `levelReq` — which skill and what level gates this recipe
- `stationReq` — optional; if set (`'furnace'`, `'alchemy_station'`, etc.) the player must be adjacent to that station type on the current map
- `inputs` — array of `{ itemId, qty }` consumed on craft
- `outputs` — array of `{ itemId, qty }` produced
- `durationTicks` — how many ticks the craft takes
- `xpReward` — XP awarded to `skillId` on completion

### 21.2 Recipe Discovery

Recipes are not all visible by default. Each recipe has a `discovered: boolean` flag in player save state. Recipes become visible in the crafting panel when:
- `alwaysKnown: true` in the RecipeDef (basic recipes) — visible from the start
- Player reaches `levelReq` for the skill (auto-discovered on level-up)
- Player reads a "Recipe Book" item (sets specific recipe discovered flag)

Undiscovered recipes are hidden entirely — no "???" placeholders. This rewards exploration and leveling.

### 21.3 Crafting Panel UI

```
┌────────────────────────────────────────────────┐
│  🔨 CRAFTING             [Filter: All ▼]  [X]  │
├──────────────┬─────────────────────────────────┤
│ SKILLS       │  RECIPES                        │
│ ─────────    │  ───────                        │
│ Smithing  42 │  ○ Iron Bar          (Smelt)    │
│ Woodwork  31 │  ○ Steel Bar         (Smelt)    │
│ Crafting  18 │  ● Iron Sword        (Forge)    │  ← ● = can craft now
│ Tailoring 12 │  ○ Iron Axe          (Forge)    │
│ Alchemy    7 │  ○ Health Potion     (Alchemy)  │
│              │  ─ Oak Bow           lv 25 WW   │  ← ─ = locked (level)
│              │  ─ Steel Plate       lv 50 SM   │
├──────────────┴─────────────────────────────────┤
│  [Selected: Iron Sword]                        │
│  Requires: Iron Bar x2, Leather x1             │
│  Have:     Iron Bar x5 ✓, Leather x0 ✗        │
│  Produces: Iron Sword x1                       │
│  XP: +45 Smithing    Station: Anvil            │
│  Duration: 3 ticks                             │
│  Qty: [1] [+][-]    [CRAFT]                    │
└────────────────────────────────────────────────┘
```

Recipes are listed per skill. Filter dropdown lets player show all or filter by skill. Each recipe row shows: icon, name, station label. Dot indicator: `●` craftable now, `○` known but missing materials or station, `─` locked by level.

Bottom action bar shows full detail for selected recipe. Missing materials shown in red with ✗. Station requirement shown — if not adjacent to required station, CRAFT button is greyed with tooltip "Requires: Anvil (nearby)".

### 21.4 Craft Flow

```
1. Player opens CraftingPanel (key: K, or via right-click "Craft" on station)
2. Player selects recipe
3. If stationReq: CraftingSystem checks player is within 2 tiles of that station
4. Player clicks CRAFT
5. CraftingPanel emits CRAFT_REQUESTED { recipeId, qty }
6. CraftingSystem validates:
   a. Player meets skillId levelReq
   b. Player has all inputs (qty * recipe.inputs)
   c. Player is near required station (if any)
   d. Inventory has room for outputs
7. If valid:
   a. Consume input items from inventory (INVENTORY_ITEM_REMOVED events)
   b. Start progress timer (durationTicks)
   c. Emit CRAFT_STARTED
   d. UIScene shows progress bar in HUD (same as skill action bar)
8. Each tick: timer decrements
9. On complete:
   a. Add output items to inventory
   b. Award XP
   c. Emit CRAFT_COMPLETE
   d. ActionLog: "You craft an Iron Sword. (+45 Smithing XP)"
10. If qty > 1: immediately start next craft if materials still available
```

### 21.5 Batch Crafting

When qty > 1, crafting runs as a sequential loop — craft one, start next, until qty reached or materials run out. The progress bar shows `(2/5)` to indicate batch progress. Cancelling mid-batch refunds no materials for the current in-progress item but stops the loop.

---

## 22. QUEST SYSTEM

### 22.1 Architecture

Quests are defined in `quests.json`. The `QuestSystem` is generic — it does not contain logic for specific quests. It processes `QuestDef` objects.

Each quest has:
- `id`, `name`, `description`
- `giverNpcId` — which NPC gives the quest
- `prerequisites` — array of `{ type: 'quest', questId }` or `{ type: 'skill', skillId, level }` required to be offered the quest
- `objectives` — array of `ObjectiveDef`
- `rewards` — `{ gold, xp: { skillId, amount }[], items: { itemId, qty }[], unlocks: string[] }`
- `repeatable: boolean`

### 22.2 Objective Types

```
GATHER    { itemId, qty }          ← collect X of item
KILL      { enemyId, qty }         ← kill X of enemy type
REACH     { skillId, level }       ← reach skill level X
VISIT     { mapId }                ← enter a specific map
DELIVER   { itemId, qty, npcId }   ← bring item to NPC
TALK      { npcId }                ← talk to NPC
```

The QuestSystem subscribes to EventBus events and automatically advances objectives:
- `INVENTORY_ITEM_ADDED` → check GATHER objectives
- `ENEMY_KILLED` → check KILL objectives
- `SKILL_LEVEL_UP` → check REACH objectives
- `MAP_TRANSITION_COMPLETE` → check VISIT objectives
- `NPC_TALKED` → check TALK and DELIVER objectives

### 22.3 Quest Flow

```
OFFER:
1. Player talks to NPC (right-click → Talk)
2. If NPC has a quest available and prerequisites met:
   QuestSystem emits QUEST_OFFERED
3. Dialogue panel shows quest name, description, objectives, rewards
4. Player accepts → QUEST_ACCEPTED → quest added to active list in SaveState
5. Player declines → QUEST_DECLINED

PROGRESS:
1. Player performs actions in the world
2. QuestSystem listens to relevant events, matches against active objectives
3. On objective progress: QUEST_PROGRESS emitted, QuestLog panel updates
4. All objectives complete → QUEST_COMPLETED auto-triggered (no need to return to NPC unless objective type is DELIVER or TALK)

COMPLETE:
1. QUEST_COMPLETED emitted
2. Rewards distributed: gold added, items added to inventory, XP awarded per skill
3. `unlocks` array processed — can unlock map portals, shop stock, new quests
4. Quest moved from `active` to `completed` in SaveState
5. If repeatable: moved back to available after a cooldown
6. ActionLog: "Quest complete: [Name]! Rewards: 500g, +200 Mining XP"

FAIL:
1. Quests without explicit fail conditions cannot fail
2. Timed quests (have `timeLimitTicks`) fail if timer expires
3. QUEST_FAILED emitted, quest moved to `failed` list in SaveState
```

### 22.4 Quest Log Panel

```
┌────────────────────────────────────────────┐
│  📜 QUEST LOG                          [X] │
├──────────────────────────────────────────  │
│  [Active (3)] [Completed (7)] [Failed (1)] │
├────────────────────────────────────────────┤
│  ▼ A Miner's Request              (Mining) │
│    Collect 20x Iron Ore  [12/20]  ████░░   │
│    Deliver to Old Bram   [0/1]    ░░░░░░   │
│                                            │
│  ▼ Goblin Problem                 (Combat) │
│    Kill 10 Goblins       [7/10]   ███░░░   │
│                                            │
│  ▶ The Sunken Ship               (Fishing) │  ← collapsed
└────────────────────────────────────────────┘
```

Active quests are expanded by default. Click header to collapse/expand. Completed objectives show a ✓ checkmark. Progress bars are visual only.

### 22.5 NPC Quest Indicator

In GameScene, NPCs with an available quest show a `?` sprite above their head (yellow = new quest, gray = quest in progress, `!` = quest ready to complete). This is rendered in Phaser as a small floating sprite parented to the NPC.

---

## 23. ERROR HANDLING

Every critical path has an explicit failure mode. Errors are never silent. All user-facing errors route to the ActionLog with a red entry.

### 23.1 Pathfinding Failures

| Condition | Handling |
|---|---|
| Target tile is solid | Do not run A*. Emit `MOVE_PATH_FAILED { reason: 'SOLID' }`. Log: "You can't walk there." |
| No path exists (enclosed area) | A* returns null. Emit `MOVE_PATH_FAILED { reason: 'NO_PATH' }`. Log: "You can't reach there." |
| Path exceeds MAX_PATH_LENGTH | Cap and emit `MOVE_PATH_FAILED { reason: 'TOO_FAR' }`. Log: "Too far away." |
| Target tile is occupied by entity | Pathfind to adjacent tile instead. Never fail for this reason alone. |

### 23.2 Inventory Failures

| Condition | Handling |
|---|---|
| Add item to full inventory | `addItem` returns `{ success: false, reason: 'FULL' }`. Caller must handle. Emit `INVENTORY_FULL`. Log: "Your inventory is full." |
| Remove item not present | Return `{ success: false, reason: 'NOT_FOUND' }`. Log error to console (dev), silent to user. |
| Remove more than available | Return `{ success: false, reason: 'NOT_ENOUGH' }`. Never partially consume. |
| Equip item without level req | Return `{ success: false, reason: 'LEVEL_TOO_LOW' }`. Log: "You need level X [skill] to equip that." |

All inventory operations return a `Result<T>` type. Callers must check `result.success` before proceeding. Unchecked results emit a console warning in dev mode.

### 23.3 Save/Load Failures

| Condition | Handling |
|---|---|
| localStorage quota exceeded | Catch `QuotaExceededError`. Show modal: "Save failed: storage full. Clear old saves or browser data." Do not crash. |
| Save data is malformed JSON | `JSON.parse` throws. Catch, log error, show modal: "Save file corrupted. Start new game or restore backup." Offer to wipe slot. |
| Save version mismatch | Compare `saveVersion` field. If mismatch: attempt migration via `MigrationService`. If migration fails: warn user, offer to wipe. Never silently load broken state. |
| `localStorage` unavailable (private mode) | Detect on boot. Show non-blocking banner: "Storage unavailable — progress will not be saved." Game still runs. |

SaveState has a `saveVersion: number` field. Increment this whenever the shape of SaveState changes. Write a migration function for each version bump in `SaveMigrations.ts`.

### 23.4 Map Load Failures

| Condition | Handling |
|---|---|
| `.tmj` file not found (404) | Catch in PreloadScene. Show error screen: "Map failed to load. Return to last safe map." Reload from last valid save position. |
| Tileset PNG not found | Phaser logs warning. Substitute placeholder tileset automatically. Log to ActionLog: "Missing assets — using placeholders." |
| Map has no player spawn point | Fallback to tile (5, 5). Log console warning. |
| Portal references non-existent map | Log error to console. Portal becomes non-interactive. No crash. |

### 23.5 Combat / Skill Edge Cases

| Condition | Handling |
|---|---|
| Attack target that died between ticks | Check `enemy.state !== 'DEAD'` before resolving attack. If dead, clear `activeTarget` silently. |
| Skill action interrupted by movement | `MOVE_REQUESTED` while gathering → `SkillSystem` emits `SKILL_ACTION_INTERRUPTED`. Progress lost. No item awarded. |
| Resource node interacted while on cooldown | SkillSystem checks `node.isActive`. If not active: Log: "That [tree/rock/etc] is depleted." |
| Craft started without required station | CraftingSystem returns `{ success: false, reason: 'NO_STATION' }`. Log: "You need to be near a [station]." |
| Player dies during craft | `PLAYER_DIED` → CraftingSystem listens, cancels active craft, no materials refunded (already consumed). |

---

## 24. PERFORMANCE GUIDELINES

### 24.1 Spatial Grid

The spatial grid is a 2D array of entity buckets, used to speed up proximity queries (aggro checks, loot pickup range, interaction range). Cell size = 3 tiles (96px). On every `ENTITY_MOVED` event, the entity is removed from its old cell and inserted into its new cell.

```
Grid operations (all O(1)):
  insert(entity)          → add to cell at entity.tileX / cellSize, entity.tileY / cellSize
  remove(entity)          → remove from current cell
  getNeighbors(tile, r)   → return all entities in cells within radius r tiles
```

Use `getNeighbors` for:
- Aggro detection (every AGGRO_CHECK_INTERVAL_TICKS ticks, not every tick)
- Loot pickup range check (on click)
- NPC interaction range check (on click)
- AoE spell targeting (future)

Never iterate over all entities on the map for proximity checks.

### 24.2 Sprite Culling

Entities and ground items outside the camera viewport are not rendered. Phaser handles this for tilemaps automatically. For entity sprites, check visibility on each `update()`:

```
if (!camera.worldView.contains(entity.pixelX, entity.pixelY)) {
  entity.sprite.setVisible(false)
} else {
  entity.sprite.setVisible(true)
}
```

Add a margin of 2 tiles around the viewport before culling to prevent pop-in.

### 24.3 Object Pooling

Ground item sprites are pooled — a pool of 50 pre-created sprites is maintained. On `GROUND_ITEM_SPAWNED`, a sprite is taken from the pool and configured. On `GROUND_ITEM_DESPAWNED`, the sprite is returned to the pool (invisible, repositioned off-screen). This avoids the cost of `scene.add.sprite()` and `sprite.destroy()` during gameplay.

Apply the same pool pattern to:
- Floating text objects (pool of 20)
- Enemy HP bar graphics (pool of 30)

### 24.4 Tick Budget

Each tick (600ms), the total logic budget is generous, but keep per-system costs low:

```
AI state updates:     only active (non-DEAD) enemies
Aggro checks:         every 2 ticks, not every tick (AGGRO_CHECK_INTERVAL_TICKS = 2)
Respawn checks:       every 5 ticks (RESPAWN_CHECK_INTERVAL_TICKS = 5)
Day/night update:     every tick (cheap: single alpha calc)
Save auto-save:       every 30 ticks (heavy: do not run more often)
```

### 24.5 A* Cost Control

A* is the most expensive operation. Rules:
- MAX_PATH_LENGTH = 50 tiles hard cap — abort and fail if path would exceed this
- Only the player and enemies in AGGRO/CHASE state run A* — idle enemies never pathfind
- Enemy paths are recalculated at most every 3 ticks (not every tick)
- Cache the collision grid on map load — never re-read tile properties at runtime
- If two entities request A* in the same tick, process them in separate ticks using a request queue (prevents frame spikes)

### 24.6 DOM Panel Performance

DOM panels (Inventory, Skills, Shop) must not re-render every frame. They only update on receiving their specific EventBus events:
- InventoryPanel re-renders only on `INVENTORY_CHANGED`
- SkillsPanel re-renders only on `SKILL_XP_GAINED` or `SKILL_LEVEL_UP`
- CharacterPanel re-renders only on `EQUIPMENT_CHANGED` or `GOLD_CHANGED`

Never poll game state from DOM panels. Always push updates via EventBus.

---

## 25. VISUAL STYLE GUIDE

### 25.1 Color Palette

All colors defined as CSS variables in a single `:root` block. Never use raw hex values outside this block.

```css
:root {
  /* Backgrounds */
  --color-bg-deepest:    #080804;   /* page background / void */
  --color-bg-panel:      #141208;   /* panel fill */
  --color-bg-panel-alt:  #1c1a10;   /* alternate panel rows */
  --color-bg-input:      #0e0d07;   /* text inputs, dropdowns */

  /* Borders */
  --color-border-gold:   #8a6a1a;   /* panel borders */
  --color-border-bright: #c8a227;   /* highlighted / active borders */
  --color-border-dark:   #3a2e0a;   /* subtle dividers */

  /* Text */
  --color-text-primary:  #e8dcc8;   /* main body text */
  --color-text-gold:     #c8a227;   /* headings, gold values, highlights */
  --color-text-muted:    #7a6a4a;   /* disabled, placeholder text */
  --color-text-white:    #ffffff;   /* critical emphasis only */

  /* Status bars */
  --color-hp-fill:       #cc2222;
  --color-hp-bg:         #3a0a0a;
  --color-mp-fill:       #2255cc;
  --color-mp-bg:         #0a1a3a;
  --color-stamina-fill:  #22aa44;
  --color-stamina-bg:    #0a2a14;
  --color-xp-fill:       #22aacc;
  --color-xp-bg:         #0a2a30;

  /* Action Log colors */
  --log-default:         #e8dcc8;
  --log-xp:             #22aacc;
  --log-levelup:        #c8a227;
  --log-damage-in:      #cc4444;
  --log-damage-out:     #e8e8e8;
  --log-loot:           #44ccaa;
  --log-system:         #7a6a4a;

  /* Floating text */
  --float-damage:        #ff4444;
  --float-xp:           #44ccff;
  --float-levelup:      #ffdd22;
  --float-heal:         #44ff88;
}
```

### 25.2 Typography

Only two fonts in the entire game:

```
Primary (all UI text):   "Press Start 2P" (Google Fonts, 8px base)
Fallback:                monospace

NEVER use: Inter, Roboto, Arial, system-ui, or any sans-serif
```

Font size scale:
```
6px  — tiny labels (item quantity badges, minimap labels)
8px  — body text, action log entries, tooltip text (base size)
10px — panel headers, skill names, item names
12px — section titles, NPC names above heads
16px — panel titles, level-up announcements
24px — "YOU DIED" / critical full-screen messages
```

All text is rendered with `image-rendering: pixelated` at exact integer sizes. No sub-pixel rendering. Line height: 1.6 × font size.

### 25.3 Panel Styling

All DOM panels share these rules:

```css
.panel {
  background:    var(--color-bg-panel);
  border:        2px solid var(--color-border-gold);
  box-shadow:    inset 0 0 0 1px var(--color-border-dark),
                 0 4px 16px rgba(0,0,0,0.8);
  font-family:   'Press Start 2P', monospace;
  color:         var(--color-text-primary);
  font-size:     8px;
  image-rendering: pixelated;
}

.panel-header {
  background:    var(--color-bg-panel-alt);
  border-bottom: 2px solid var(--color-border-gold);
  color:         var(--color-text-gold);
  font-size:     10px;
  padding:       8px 12px;
  text-transform: uppercase;
  letter-spacing: 2px;
}

.panel-close-btn {
  background:    none;
  border:        1px solid var(--color-border-gold);
  color:         var(--color-text-gold);
  font-family:   'Press Start 2P', monospace;
  cursor:        pointer;
  padding:       4px 6px;
  font-size:     8px;
}

.panel-close-btn:hover {
  background:    var(--color-border-gold);
  color:         var(--color-bg-deepest);
}
```

Item slots are 40×40px boxes:
```css
.item-slot {
  width:         40px;
  height:        40px;
  background:    var(--color-bg-input);
  border:        1px solid var(--color-border-dark);
  position:      relative;
  cursor:        pointer;
}

.item-slot:hover {
  border-color:  var(--color-border-bright);
}

.item-slot.selected {
  border-color:  var(--color-text-gold);
  box-shadow:    0 0 0 1px var(--color-text-gold);
}

.item-qty {
  position:      absolute;
  bottom:        2px;
  right:         3px;
  font-size:     6px;
  color:         var(--color-text-white);
}
```

### 25.4 HUD Layout (Phaser UIScene)

Fixed to screen (camera-independent). All values in logical pixels at 1× zoom; Phaser scales with zoom.

```
Screen: 960 × 640 logical pixels (scales to window)

┌──────────────────────────────────────────────────────┐ 0
│ ☀ DAY [████████░░] 08:30     [M] Minimap            │ 16px top bar
├──────────────────────────────────────────────────────┤
│                                                      │
│                                                      │
│              GAME WORLD CANVAS                       │
│                  (Phaser GameScene)                  │
│                                                      │
│                                                      │
├──────────────────────────────────────────────────────┤
│ HP  [████████░░░░░░] 142/220                        │ 
│ MP  [█████░░░░░░░░░] 48/120                         │ bottom HUD
│ STM [████████████░░] 88/100                         │ 64px tall
│ XP  [████░░░░░░░░░░] Woodcutting 34 (1,240/3,200)  │
└──────────────────────────────────────────────────────┘

DOM Panels (positioned absolute, outside canvas):
  Left sidebar:   Skills panel (collapsible, ~200px wide)
  Right sidebar:  Character/Equipment panel (collapsible, ~200px wide)
  Bottom-left:    Action log (always visible, 320px wide × 160px tall)
  Center overlay: Shop / Craft / Quest panels (modal-style, centered)
```

Status bar dimensions: 180px wide × 8px tall. Border: 1px solid matching `--color-*-bg`. Fill animates with Phaser tween on change (not instant snap).

### 25.5 Floating Text Style

All floating texts are Phaser Text objects (not DOM). Properties:

```
Damage (incoming):  color #ff4444, size 14px, bold, origin: (0.5, 1)
Damage (outgoing):  color #ffffff, size 12px, origin: (0.5, 1)
XP gain:            color #44ccff, size 10px, prefix "+", origin: (0.5, 1)
Level up:           color #ffdd22, size 16px, text "LEVEL UP!", origin: (0.5, 0.5)
Heal:               color #44ff88, size 12px, prefix "+", origin: (0.5, 1)
Miss:               color #888888, size 10px, text "MISS", origin: (0.5, 1)

Animation (all):    tween from spawn position, dy = -40px over 1200ms
                    alpha: 1.0 → 0.0 starting at 600ms
                    easing: Phaser.Math.Easing.Quadratic.Out
```

Level-up text also triggers: screen flash (white rectangle, alpha 0.3 → 0, 400ms) and skill icon pulse (scale 1.0 → 1.4 → 1.0, 500ms).

### 25.6 Tile Rendering Rules

```
image-rendering: pixelated   ← on Phaser canvas element AND all img tags
zoom levels:     1×, 2×, 3×  ← only integers, never 1.5× or 2.5×
default zoom:    2×
antialias:       false        ← in Phaser game config
pixelArt:        true         ← in Phaser game config (sets all relevant flags)
```

Entity name tags above sprites: `Press Start 2P`, 6px, white, with 1px black drop shadow. Rendered in GameScene (not UIScene) so they scroll with the world.

---

## 26. AGENT WORKFLOW

### 26.1 Guiding Principle

Build one system at a time. Never start the next system until the current one passes its checkpoint. Each checkpoint is a browser-visible, manually testable state — not just "code compiles."

### 26.2 Implementation Phases

---

**PHASE 0 — Project Shell**
```
Tasks:
  [ ] vite + phaser 3 + typescript project initialized
  [ ] tsconfig configured (strict: true)
  [ ] src/ folder structure created (all empty files with correct exports)
  [ ] index.html with canvas container and CSS reset
  [ ] Phaser game config boots (black screen is acceptable)
  [ ] EventBus singleton created and importable
  [ ] Config.ts created with all constants

Checkpoint:
  Browser shows black canvas. No console errors.
  EventBus.emit('TEST', {}) logs to console from BootScene.
```

---

**PHASE 1 — Data Layer**
```
Tasks:
  [ ] All TypeScript interfaces defined in types/
  [ ] Minimal JSON files created (2 items, 1 enemy, 1 skill, 1 map entry)
  [ ] Registry.ts loads and caches all JSONs
  [ ] Registry getters return correctly typed objects

Checkpoint:
  In browser console: Registry.getItem('test_item') returns the correct object.
  Registry.getEnemy('test_enemy') returns correct object.
  No 404s on JSON loads.
```

---

**PHASE 2 — Map Rendering**
```
Tasks:
  [ ] One Tiled map created with all required layers (ground, decoration, objects, portals, spawns, interacts)
  [ ] Placeholder tileset PNG generated programmatically
  [ ] GameScene loads and renders the .tmj map
  [ ] Collision grid built from tile properties
  [ ] Camera set up (no follow yet, static)

Checkpoint:
  Map visible in browser. Correct tiles in correct positions.
  Log collision grid to console — solid tiles marked correctly.
  No visual glitches or missing tiles.
```

---

**PHASE 3 — Player & Movement**
```
Tasks:
  [ ] Player entity created with placeholder sprite
  [ ] Player spawns at correct position from Tiled object layer
  [ ] A* pathfinding working on collision grid
  [ ] Click-to-move: click tile → A* → path stored → player walks
  [ ] Pixel interpolation: player moves smoothly between tiles
  [ ] Camera follows player
  [ ] Player cannot walk through solid tiles

Checkpoint:
  Click any walkable tile. Player walks there smoothly.
  Click a solid tile. Player does not move. ActionLog shows "You can't walk there."
  Click a far tile. Player walks the full path without stuttering.
  Player does not phase through trees/walls.
```

---

**PHASE 4 — Entity System & Enemy AI**
```
Tasks:
  [ ] Enemy entity with placeholder sprite (red circle)
  [ ] EnemyDef loaded from enemies.json
  [ ] SpawnSystem reads spawn points from Tiled, creates enemies
  [ ] State machine: IDLE, AGGRO, CHASE, ATTACK, RETURN, DEAD
  [ ] IDLE: random wander near spawn
  [ ] AGGRO/CHASE: pathfind to player
  [ ] RETURN: path back to spawn on deaggro
  [ ] Spatial grid built and updated on entity move
  [ ] Aggro check uses spatial grid (not full entity scan)

Checkpoint:
  Enemies spawn. They wander slowly.
  Walk player near enemy. Enemy aggroes and chases.
  Walk player out of range. Enemy returns to spawn.
  Enemy does not walk through walls.
```

---

**PHASE 5 — Combat**
```
Tasks:
  [ ] Right-click enemy → CombatSystem sets activeTarget
  [ ] Player pathfinds to adjacent tile of enemy
  [ ] Auto-attack resolves every tick
  [ ] Damage calculated with formula
  [ ] Floating damage numbers (Phaser text + tween)
  [ ] Enemy HP bar above sprite
  [ ] Enemy death: state = DEAD, sprite hides, respawn scheduled
  [ ] Player takes damage from enemy attacks
  [ ] Player HP bar in HUD updates
  [ ] Player death: items drop, respawn at spawn point

Checkpoint:
  Click enemy. Player walks to it and auto-attacks.
  Floating red numbers appear on enemy.
  Enemy dies and disappears.
  Player takes damage. HP bar decreases.
  Let player die. Items appear on ground. Player respawns at town.
```

---

**PHASE 6 — Inventory & Loot**
```
Tasks:
  [ ] Inventory data model (28 slots)
  [ ] InventorySystem: addItem, removeItem, hasItem
  [ ] LootSystem: rolls drops on ENEMY_KILLED
  [ ] GroundItem entities with placeholder sprites
  [ ] Click ground item → pick up → added to inventory
  [ ] InventoryPanel DOM UI renders all slots
  [ ] Stack display (quantity badge)
  [ ] I key toggles InventoryPanel
  [ ] Right-click item slot → context menu (Examine, Drop)
  [ ] Inventory full handling

Checkpoint:
  Kill enemy. Items appear on ground.
  Click items. They appear in inventory panel.
  Kill many enemies until inventory full. "Inventory full" message appears.
  Right-click item. Context menu shows. Drop returns item to ground.
```

---

**PHASE 7 — Skills & Resource Nodes**
```
Tasks:
  [ ] SkillSystem: progress timer, XP award, level calculation
  [ ] At least 2 skills in skills.json (Woodcutting, Mining)
  [ ] Resource nodes on map (tree tiles, rock tiles)
  [ ] Click node → skill action starts → progress bar in HUD
  [ ] Action complete → item in inventory + XP
  [ ] Node depletes → visual change (tile swap)
  [ ] Node respawns after configured ticks
  [ ] XP floating text on completion
  [ ] SkillsPanel DOM UI shows all skills with level + XP bar
  [ ] Level-up detection, event, floating text, screen flash

Checkpoint:
  Click tree. Progress bar fills. Log shows "You chop a log."
  Inventory shows Oak Log. Skills panel shows Woodcutting XP increase.
  Grind to level up. Level-up animation plays. Skills panel updates.
  Tree disappears after chops. Respawns after ~30 seconds.
```

---

**PHASE 8 — Map Transitions**
```
Tasks:
  [ ] Portal objects in Tiled with required properties
  [ ] Second map created (minimal)
  [ ] WorldSystem detects player stepping on portal tile
  [ ] TransitionScene: fade out, load new map, fade in
  [ ] Player appears at correct portal in new map
  [ ] Map state serialized before unload
  [ ] ActionLog: "You enter [Map Name]."

Checkpoint:
  Walk to portal. Fade out occurs. New map loads. Fade in occurs.
  Player at correct entry position.
  Walk back through return portal. Original map loads. Player at correct position.
  Resource node depleted on map A → leave → return → still depleted (if respawn timer not elapsed).
```

---

**PHASE 9 — Shop System**
```
Tasks:
  [ ] NPC entities with placeholder sprites (yellow circles)
  [ ] NPCs defined in npcs.json with shopId
  [ ] shops.json with at least 1 shop
  [ ] Right-click NPC → "Talk" → ShopPanel opens
  [ ] ShopPanel: stock column + inventory column + action bar
  [ ] Buy flow: validate → deduct gold → add item
  [ ] Sell flow: validate → remove item → add gold
  [ ] GOLD_CHANGED events update HUD

Checkpoint:
  Walk to NPC. Right-click → Talk. Shop opens.
  Buy an item. Gold decreases. Item in inventory.
  Sell an item. Item removed. Gold increases.
  Try to buy with insufficient gold. Error message in log.
```

---

**PHASE 10 — Crafting System**
```
Tasks:
  [ ] recipes.json with at least 3 recipes (1 per skill)
  [ ] CraftingSystem: validate, consume inputs, timer, produce outputs
  [ ] CraftingPanel DOM UI (skill list, recipe list, detail bar)
  [ ] Recipe discovery tied to skill level
  [ ] Station requirement check (proximity)
  [ ] Batch crafting
  [ ] K key toggles CraftingPanel

Checkpoint:
  Open crafting panel. See available recipes.
  Select recipe with materials. Craft. Progress bar. Item appears.
  Select recipe without materials. CRAFT button disabled.
  Try to craft item requiring station while not near it. Error message.
```

---

**PHASE 11 — Quest System**
```
Tasks:
  [ ] quests.json with at least 2 quests (gather + kill type)
  [ ] QuestSystem: accept, track objectives, complete, rewards
  [ ] Quest indicator above NPC (? sprite)
  [ ] Dialogue panel for quest offer/accept/decline
  [ ] QuestLog panel DOM UI
  [ ] Automatic objective tracking via EventBus
  [ ] Reward distribution on completion

Checkpoint:
  Talk to NPC with quest. Dialogue shows. Accept.
  Quest appears in Quest Log with 0/N progress.
  Perform required action. Progress updates in real time.
  Complete quest. Rewards received. Log entry.
  Quest marked complete in Quest Log.
```

---

**PHASE 12 — Persistence**
```
Tasks:
  [ ] SaveState type defined
  [ ] LocalStorageSave implementation
  [ ] Auto-save every 30 ticks (ActionLog: "Game saved.")
  [ ] Manual save on map transition and beforeunload
  [ ] Load on boot (resume from save)
  [ ] Character creation screen on first load (placeholder: just name input)
  [ ] Save version field and mismatch warning

Checkpoint:
  Play for 2 minutes. Refresh browser. Game resumes from same position.
  Inventory, gold, skill XP all restored correctly.
  Corrupt localStorage manually. Game shows error modal, does not crash.
```

---

**PHASE 13 — Polish & Day/Night**
```
Tasks:
  [ ] DayNightSystem: alpha overlay, phase events
  [ ] Sun/moon HUD indicator
  [ ] Night: enemy aggro range +2 tiles
  [ ] Object pooling: ground items, floating text, HP bars
  [ ] Sprite culling outside viewport
  [ ] ActionLog color coding for all event types
  [ ] Context menu on all interactables
  [ ] All placeholder sprites have correct name tags
  [ ] Full MVP checklist (§16) passes

Checkpoint:
  All MVP checklist items pass.
  Day/night cycle visible. Screen darkens at night.
  Performance: 60fps with 50 enemies on screen (browser dev tools).
```

---

### 26.3 Rules for the Agent

1. **Never skip a phase.** Each phase depends on the previous one being stable.
2. **Never refactor while building.** Complete the phase, pass the checkpoint, then clean up if needed.
3. **Checkpoint = browser test, not compile success.** TypeScript compiling does not mean the checkpoint passes.
4. **One system per commit.** Commit message format: `[PHASE N] SystemName: what was done`.
5. **All TODO items go in a `TODO.md` file**, not inline code comments. Keep code clean.
6. **If a phase takes more than 3 implementation attempts without passing the checkpoint**, add a `BLOCKED.md` entry with what failed and why, then move on to the next phase and return.
7. **Data before code.** Before implementing any system, ensure the JSON data and TypeScript interfaces for that system are defined and valid.
8. **Never hardcode content.** Enemy names, item names, skill names, map names — all from JSON. Zero exceptions.

---

---

## 27. SPRITE & ANIMATION SYSTEM

### 27.1 Decided Behavior

Sprites use a **single idle frame per entity** with **horizontal flip for left/right direction**. No walk cycle animation in the MVP. This decision keeps the asset requirement minimal and lets the 32rogues pack work without requiring multi-frame spritesheets.

### 27.2 Direction Tracking

Every entity tracks a `facing` property: `'left' | 'right' | 'up' | 'down'`.

On each tile step, `MovementSystem` updates `entity.facing` based on movement delta:
```
dx < 0 → 'left'   → sprite.setFlipX(true)
dx > 0 → 'right'  → sprite.setFlipX(false)
dy < 0 → 'up'     → no flip change (up/down use same sprite, no flip)
dy > 0 → 'down'   → no flip change
```

Up/down movement does not change the horizontal flip. The sprite always faces the last horizontal direction it moved. If the entity has only moved vertically, it defaults to `'right'` (flipX false).

### 27.3 Placeholder Sprite States

Placeholder sprites (colored circles/rectangles) use a tint shift to indicate state — no animation frames needed:

```
Player:
  idle/walking  → white tint    (#ffffff)
  attacking     → orange tint   (#ff8800)
  gathering     → green tint    (#44ff88)
  dead          → gray tint     (#444444), alpha 0.4

Enemy:
  idle          → red tint      (#cc2222)
  aggro/chase   → bright red    (#ff4444)
  attack        → orange-red    (#ff6600)
  dead          → hidden (setVisible false, not destroyed)

NPC:
  active        → yellow tint   (#ffdd22)
  closed/night  → dark yellow   (#886611)
```

Tint is applied via `sprite.setTint(color)`. Tint changes are instant — no tween needed.

### 27.4 Real Asset Spritesheet Convention

When 32rogues assets are integrated, each character sprite must be loaded as a spritesheet with frame size 32×32. Even if only 1 frame is used per state in the MVP, the loader must reference frame indices — not raw images — so multi-frame animations can be added later by only changing frame ranges, not the loading code.

```
Phaser.Loader.spritesheet('player', 'assets/sprites/player.png', {
  frameWidth: 32, frameHeight: 32
})

// Use frame 0 for idle/walk, tint for state
sprite.setFrame(0)
```

---

## 28. AUDIO SYSTEM

### 28.1 Architecture

Audio is managed by a dedicated `AudioSystem` class, not scattered across systems. All other systems emit events — `AudioSystem` listens and plays sounds. No system ever calls `scene.sound.play()` directly.

`AudioSystem` is instantiated in `GameScene.onCreate()` and subscribes to EventBus events. It holds a reference to the Phaser sound manager.

### 28.2 File Format & Loading

All audio files must be provided in both `.ogg` (primary) and `.mp3` (fallback) formats. Phaser automatically selects the format the browser supports.

Files are placed in `public/assets/audio/sfx/` and `public/assets/audio/music/`. All audio is preloaded in `BootScene` using the Phaser loader:

```
scene.load.audio('sfx_hit_melee',    ['audio/sfx/hit_melee.ogg',    'audio/sfx/hit_melee.mp3'])
scene.load.audio('sfx_xp_gain',      ['audio/sfx/xp_gain.ogg',      'audio/sfx/xp_gain.mp3'])
scene.load.audio('music_town',       ['audio/music/town.ogg',        'audio/music/town.mp3'])
```

### 28.3 Sound Registry

All sound keys are string constants defined in `src/core/AudioKeys.ts`. No magic strings in `AudioSystem`.

```
SFX keys (minimum required for MVP):
  SFX_HIT_MELEE       ← melee attack lands
  SFX_HIT_MISS        ← attack misses
  SFX_ENEMY_DEATH     ← enemy killed
  SFX_PLAYER_HURT     ← player takes damage
  SFX_PLAYER_DEATH    ← player dies
  SFX_XP_GAIN         ← skill XP awarded
  SFX_LEVEL_UP        ← skill level up
  SFX_ITEM_PICKUP     ← ground item picked up
  SFX_ITEM_DROP       ← item dropped
  SFX_CHOP_WOOD       ← woodcutting tick
  SFX_MINE_ROCK       ← mining tick
  SFX_CAST_SPELL      ← magic spell cast
  SFX_SHOP_BUY        ← buy transaction complete
  SFX_SHOP_SELL       ← sell transaction complete
  SFX_CRAFT_COMPLETE  ← crafting finishes
  SFX_PORTAL_ENTER    ← portal stepped on
  SFX_UI_OPEN         ← panel opens
  SFX_UI_CLOSE        ← panel closes
  SFX_SAVE            ← auto-save completes

MUSIC keys:
  MUSIC_TOWN          ← plays in town maps
  MUSIC_FOREST        ← plays in forest maps
  MUSIC_DUNGEON       ← plays in dungeon maps
  MUSIC_COMBAT        ← plays when player has active combat target
  MUSIC_NIGHT         ← overrides zone music at night
```

### 28.4 EventBus → Audio Mapping

`AudioSystem.registerListeners()` maps events to sounds:

```
DAMAGE_DEALT (player is attacker)    → SFX_HIT_MELEE (or SFX_HIT_MISS if isMiss)
DAMAGE_DEALT (player is defender)    → SFX_PLAYER_HURT
ENEMY_KILLED                         → SFX_ENEMY_DEATH
PLAYER_DIED                          → SFX_PLAYER_DEATH
SKILL_ACTION_COMPLETE                → SFX_XP_GAIN (+ skill-specific sfx if defined)
SKILL_LEVEL_UP                       → SFX_LEVEL_UP
ITEM_PICKUP_REQUESTED (success)      → SFX_ITEM_PICKUP
ITEM_DROPPED                         → SFX_ITEM_DROP
SHOP_TRANSACTION_COMPLETE (buy)      → SFX_SHOP_BUY
SHOP_TRANSACTION_COMPLETE (sell)     → SFX_SHOP_SELL
CRAFT_COMPLETE                       → SFX_CRAFT_COMPLETE
PORTAL_ENTERED                       → SFX_PORTAL_ENTER
PANEL_TOGGLE (opening)               → SFX_UI_OPEN
PANEL_TOGGLE (closing)               → SFX_UI_CLOSE
GAME_SAVED                           → SFX_SAVE
```

For skill action SFX (chop, mine, fish), play on `SKILL_ACTION_COMPLETE` using the skill's `sfxKey` field in `SkillDef`.

### 28.5 Music System

Music is handled separately from SFX. Rules:

- Only one music track plays at a time
- Track changes use a 1-second crossfade (tween volume of outgoing track to 0, start incoming at volume 0, tween to target volume)
- `COMBAT_TARGET_SET` → crossfade to `MUSIC_COMBAT`
- `COMBAT_TARGET_CLEARED` (after 3 seconds of no combat) → crossfade back to zone music
- `MAP_TRANSITION_COMPLETE` → play music for new map's zone type (defined in `MapDef.musicTrack`)
- `DAY_NIGHT_CHANGED` phase = 'night' → crossfade to `MUSIC_NIGHT` (overrides zone)
- `DAY_NIGHT_CHANGED` phase = 'dawn' → crossfade back to zone music

All music loops (`loop: true`). Music volume is controlled by the Settings `musicVolume` setting (0.0–1.0).

### 28.6 Volume Control

Two independent volume channels:
```
sfxVolume:   0.0–1.0   (applies to all SFX sounds)
musicVolume: 0.0–1.0   (applies to all music tracks)
```

Applied via `scene.sound.setVolume()` per channel. Values persisted in `SaveState.settings`.

### 28.7 Missing Audio Graceful Handling

If an audio file fails to load (404), Phaser logs a warning. `AudioSystem` wraps all `scene.sound.play()` calls in a try/catch. A missing sound is silently skipped — the game never crashes due to audio. Log missing audio keys to console in dev mode only.

---

## 29. CANVAS & WINDOW

### 29.1 Fixed Canvas Size

The game canvas is always **960×640 logical pixels**, regardless of window size. It is centered in the browser window with black (#000000) bars on all sides if the window is larger. It never stretches beyond 960×640.

Phaser config:
```
width:  960
height: 640
scale: {
  mode:       Phaser.Scale.FIT,
  autoCenter: Phaser.Scale.CENTER_BOTH
}
backgroundColor: '#000000'
```

`FIT` mode scales the canvas up or down to fit within the window while maintaining aspect ratio. The logical resolution stays 960×640 — only the display scale changes. `pixelArt: true` in Phaser config ensures crisp scaling.

### 29.2 Default Zoom

Default game zoom is **2×** (32px tiles render as 64px). The visible tile area at 2× zoom is:
```
960 / (32 * 2) = 15 tiles wide
640 / (32 * 2) = 10 tiles tall
```

This is the primary play area. UI panels (DOM overlays) sit outside the canvas in the surrounding page.

### 29.3 Zoom Toggle

Keys `+` / `-` cycle through zoom levels: **1× → 2× → 3× → 1×**. Zoom is applied via `this.cameras.main.setZoom(level)`. Never set a non-integer zoom. On zoom change:
- Camera zoom updates instantly (no tween)
- DOM panels reposition if necessary (their CSS `position: fixed` already handles this)
- Emit `SETTINGS_CHANGED { key: 'zoom', value: newZoom }` so UIScene can adjust HUD element positions if needed

### 29.4 Page Layout

```html
body {
  margin: 0;
  padding: 0;
  background: #000000;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
}

#game-container {
  position: relative;
  width: 960px;
  height: 640px;
}

canvas {
  display: block;
  image-rendering: pixelated;
}

#ui-overlay {
  position: absolute;
  top: 0; left: 0;
  width: 100%; height: 100%;
  pointer-events: none;   ← pass clicks through to canvas by default
}

.panel {
  pointer-events: all;    ← re-enable clicks for panels specifically
}
```

All DOM UI panels are children of `#ui-overlay`, positioned with `position: absolute` relative to `#game-container`.

---

## 30. SERVER-READY ARCHITECTURE

### 30.1 Philosophy

The game is client-only now. But every system that will eventually need to communicate with a server must be written against an **interface**, not an implementation. When the server is ready, only the implementation swaps — no system logic changes.

Three layers require abstraction:

```
1. SaveAdapter      ← already specified (§2.5)
   Now:   LocalStorageSave
   Later: ServerSave (REST or WebSocket)

2. NetworkAdapter   ← new (this section)
   Now:   LocalNetworkAdapter (no-op, single player)
   Later: WebSocketAdapter (multiplayer)

3. AuthAdapter      ← stub only in MVP
   Now:   LocalAuthAdapter (auto-login as "Player")
   Later: ServerAuthAdapter (JWT, session)
```

### 30.2 NetworkAdapter Interface

```
NetworkAdapter interface:
  connect(): Promise<void>
  disconnect(): void
  isConnected(): boolean

  send(type: string, payload: object): void
  onMessage(type: string, handler: (payload: object) => void): void
  offMessage(type: string, handler: Function): void

  onDisconnect(handler: () => void): void
  onReconnect(handler: () => void): void
```

`LocalNetworkAdapter` (MVP implementation): All methods are no-ops. `isConnected()` returns `true`. `send()` does nothing. This lets all systems call `network.send()` freely without any `if (multiplayer)` guards polluting game logic.

### 30.3 What Gets Sent Over the Network (Future Reference)

When the server is added, these are the message types that will flow. Document them now so the system boundaries are clear:

**Client → Server:**
```
PLAYER_MOVE          { tileX, tileY }
PLAYER_ATTACK        { targetId }
PLAYER_INTERACT      { objectId, type }
PLAYER_CHAT          { message }
INVENTORY_MOVE_SLOT  { fromIndex, toIndex }
SHOP_BUY             { shopId, itemId, qty }
SHOP_SELL            { shopId, itemId, qty }
CRAFT_REQUEST        { recipeId, qty }
QUEST_ACCEPT         { questId }
```

**Server → Client:**
```
WORLD_STATE          { entities[], groundItems[], nodeStates[] }
ENTITY_MOVED         { entityId, tileX, tileY }
ENTITY_SPAWNED       { entityDef, position }
ENTITY_DESPAWNED     { entityId }
DAMAGE_EVENT         { attackerId, defenderId, damage, isMiss }
CHAT_MESSAGE         { playerId, playerName, message }
INVENTORY_SYNC       { slots[] }
GOLD_SYNC            { amount }
SKILLS_SYNC          { skills{} }
```

The EventBus events defined in §19 map 1:1 to these server messages. The `WebSocketAdapter` will receive server messages and re-emit them on the local EventBus — existing systems require zero changes.

### 30.4 Reconnection Strategy (Future)

`WebSocketAdapter` will implement:
- Exponential backoff reconnect (1s, 2s, 4s, 8s, max 30s)
- On disconnect: pause game tick, show "Connection lost..." overlay
- On reconnect: request `WORLD_STATE` sync, resume tick
- Session token stored in `localStorage` (never in memory only)

Document this now so the MVP `LocalNetworkAdapter` stubs these methods correctly.

### 30.5 Entity Authority Model (Future)

Define now to avoid architectural debt:
- **Server is authoritative** for all entity positions, HP, inventory, skill XP
- **Client predicts** movement locally (show movement immediately, reconcile on server response)
- **Client never trusts** its own damage calculations — server rolls combat, client only displays results

Systems in the current client-only build already respect this model: systems emit "requested" events (e.g., `MOVE_REQUESTED`, `ATTACK_REQUESTED`) rather than directly modifying state. The server adapter will intercept these and send them upstream. State changes only happen when the response comes back.

---

## 31. SETTINGS SYSTEM

### 31.1 Settings State

Settings are stored in `SaveState.settings` and persisted with the save file. They are also mirrored to `localStorage` separately so they survive a save wipe.

```
SettingsState:
  sfxVolume:      number   (0.0–1.0, default 0.8)
  musicVolume:    number   (0.0–1.0, default 0.6)
  zoom:           number   (1 | 2 | 3, default 2)
  fullscreen:     boolean  (default false)
  keybinds:       KeybindMap
```

```
KeybindMap (default values):
  inventory:      'KeyI'
  skills:         'KeyS'
  character:      'KeyC'
  questlog:       'KeyL'
  minimap:        'KeyM'
  craftingpanel:  'KeyK'
  zoomIn:         'Equal'       (+ key)
  zoomOut:        'Minus'       (- key)
  fullscreen:     'KeyF'
```

Key codes use the `KeyboardEvent.code` standard (layout-independent). Never use `KeyboardEvent.key`.

### 31.2 Settings Panel UI

Opened via an ESC menu or a gear icon in the HUD corner. It is a modal DOM panel:

```
┌─────────────────────────────────────────┐
│  ⚙ SETTINGS                        [X] │
├─────────────────────────────────────────┤
│  AUDIO                                  │
│  SFX Volume    [━━━━━━━━━━━━░░░] 80%    │
│  Music Volume  [━━━━━━━━░░░░░░░] 60%    │
│                                         │
│  DISPLAY                                │
│  Zoom          [1×] [2×●] [3×]          │
│  Fullscreen    [ENTER FULLSCREEN]        │
│                                         │
│  KEYBINDS                               │
│  Inventory     [I]  ← click to rebind   │
│  Skills        [S]                      │
│  Character     [C]                      │
│  Quest Log     [L]                      │
│  Minimap       [M]                      │
│  Crafting      [K]                      │
│  Zoom In       [+]                      │
│  Zoom Out      [-]                      │
│  Fullscreen    [F]                      │
│                                         │
│  [RESET DEFAULTS]          [CLOSE]      │
└─────────────────────────────────────────┘
```

### 31.3 Keybind Rebinding Flow

```
1. Player clicks a keybind button (e.g., [I])
2. Button text changes to "PRESS KEY..."
3. All other keybinds temporarily disabled
4. Next `keydown` event captured:
   a. If Escape → cancel, restore old binding
   b. If already bound to another action → show "Key in use" and cancel
   c. Otherwise → update KeybindMap, emit SETTINGS_CHANGED
5. Button text updates to new key name
6. Settings auto-saved
```

### 31.4 Fullscreen

```
Enter: document.documentElement.requestFullscreen()
Exit:  document.exitFullscreen()
Toggle key: keybinds.fullscreen (default F)

On fullscreen change:
  Phaser.Scale.refresh() called to re-center canvas
  Settings.fullscreen updated
  Settings auto-saved
```

### 31.5 Settings Application

`SETTINGS_CHANGED` event triggers immediate application:
```
sfxVolume changed    → AudioSystem updates SFX channel volume
musicVolume changed  → AudioSystem updates music channel volume
zoom changed         → cameras.main.setZoom(value)
fullscreen changed   → requestFullscreen / exitFullscreen
keybind changed      → InputSystem updates key mapping
```

---

## 32. Z-ORDERING & DEPTH

### 32.1 Fixed Depth Layers

Depth is set explicitly on every game object. Never rely on creation order.

```
Depth constants (defined in Config.ts):

DEPTH_GROUND_TILES:     0      ← Phaser tilemap layer: ground
DEPTH_DECORATION_TILES: 1      ← Phaser tilemap layer: decoration
DEPTH_OBJECT_TILES:     2      ← Phaser tilemap layer: objects (trees, rocks)
DEPTH_GROUND_ITEMS:     10     ← GroundItem sprites
DEPTH_SHADOWS:          15     ← entity drop shadows (optional)
DEPTH_ENEMIES:          20     ← enemy sprites
DEPTH_NPCS:             25     ← NPC sprites
DEPTH_PLAYER:           30     ← player sprite
DEPTH_ENTITY_OVERHEAD:  40     ← HP bars, name tags, quest indicators
DEPTH_ABOVE_TILES:      50     ← Phaser tilemap layer: above_player (rooftops)
DEPTH_FLOATING_TEXT:    60     ← damage/XP floating numbers
DEPTH_OVERLAY:          100    ← day/night alpha overlay
DEPTH_UI_HUD:           200    ← Phaser UIScene elements (HP bars, skill bar)
```

DOM panels sit above the canvas entirely via CSS `z-index`. They are not part of the Phaser depth system.

### 32.2 Application Rules

Every `sprite.setDepth(DEPTH_*)` call must use a named constant, never a raw number. When creating a sprite, depth is set immediately after creation — never left at the default (0).

HP bars and name tags are separate Phaser Graphics/Text objects parented to their entity sprite and given `DEPTH_ENTITY_OVERHEAD`. They move with the sprite automatically via `scene.add.existing()` with a container, or manual offset in `update()`.

The `above_player` tilemap layer (rooftops, tree canopies) renders at depth 50, which is above all entities. This creates the effect of players and enemies walking under trees and building rooftops.

---

## 33. MEMORY MANAGEMENT & SCENE CLEANUP

### 33.1 The Problem

Phaser scenes persist event listeners if not explicitly removed. The EventBus is a singleton — listeners registered in one scene lifecycle survive into the next unless explicitly removed. This causes ghost listeners, duplicate events, and memory leaks when transitioning between maps.

Every system and scene that registers EventBus listeners **must** track and remove them on cleanup.

### 33.2 EventBus Listener Pattern

Every class that subscribes to EventBus must implement this pattern:

```
class SomeSystem {
  private listeners: Array<{ event: string, handler: Function }> = []

  private on(event: string, handler: Function) {
    EventBus.on(event, handler)
    this.listeners.push({ event, handler })
  }

  destroy() {
    this.listeners.forEach(({ event, handler }) => {
      EventBus.off(event, handler)
    })
    this.listeners = []
  }
}
```

Every system must expose a `destroy()` method. `GameScene.shutdown()` calls `destroy()` on every system it owns.

### 33.3 GameScene Cleanup Checklist

On `GameScene` shutdown (called before every map transition):

```
[ ] All systems: system.destroy() called (removes EventBus listeners)
[ ] All enemy sprites: sprite.destroy()
[ ] All NPC sprites: sprite.destroy()
[ ] All ground item sprites: returned to pool or destroyed
[ ] All floating text objects: destroy() or return to pool
[ ] All HP bar graphics: destroy()
[ ] All name tag text objects: destroy()
[ ] Tilemap: tilemap.destroy()
[ ] Entity arrays: cleared (set to [])
[ ] Spatial grid: cleared
[ ] Spawn system state: serialized to SaveAdapter, then cleared
[ ] Physics world (if used): cleared
```

### 33.4 UIScene Cleanup

UIScene runs in parallel with GameScene and does **not** shut down on map transitions. It only shuts down when the game exits. However, it must re-sync its displayed state on `MAP_TRANSITION_COMPLETE` (new map may have different conditions).

DOM panels are **not destroyed** on map transition. They persist and refresh their data via EventBus events. This is intentional — it avoids re-mounting costs.

### 33.5 Object Pool Lifecycle

Pools are created once when the scene initializes and destroyed when the scene shuts down.

```
Pool.create(size):
  Pre-allocate N objects (sprites, text, graphics)
  Set all to inactive (setVisible(false), setActive(false))
  Store in available[] array

Pool.get():
  If available.length > 0: pop from available[], activate, return
  Else: log warning "Pool exhausted: [poolName]", return null
  Caller must handle null (skip the effect)

Pool.release(object):
  Reset object state (position, alpha, scale to defaults)
  setVisible(false), setActive(false)
  Push to available[]

Pool.destroy():
  available.forEach(obj => obj.destroy())
  active.forEach(obj => obj.destroy())
  Clear both arrays
```

Pool sizes (defined in Config.ts):
```
POOL_GROUND_ITEMS:    50
POOL_FLOATING_TEXT:   20
POOL_ENEMY_HP_BARS:   30
POOL_PROJECTILES:     20    ← for future ranged/magic
```

### 33.6 Phaser Texture Cleanup

Tilesets and spritesheets loaded for a specific map must be tracked and removed from Phaser's texture cache when that map is unloaded, unless they are shared with other maps.

```
On PreloadScene:
  Record which textures were loaded for this map in mapTextureKeys[]

On GameScene.shutdown:
  For each key in mapTextureKeys:
    If key is not in globalTextureKeys (loaded in BootScene):
      scene.textures.remove(key)
```

Global textures (loaded in BootScene, never unloaded): player sprite, UI elements, shared tilesets, all item icons.

---

## 34. LOADING SCREEN

### 34.1 Appearance

The loading screen appears during every map transition after the fade-out completes. It is rendered in `PreloadScene` as a Phaser scene (not DOM).

```
┌────────────────────────────────────────────┐
│                                            │
│                                            │
│            ENTERING                        │
│         DARKWOOD FOREST                    │  ← map displayName
│                                            │
│   [████████████████░░░░░░░░░░░░░░░]  52%  │  ← progress bar
│                                            │
│   "Beware the wolves at night..."          │  ← loading tip (optional)
│                                            │
└────────────────────────────────────────────┘
```

Background: `#080804` (matches `--color-bg-deepest`). All text: `Press Start 2P`, colors from the style guide.

### 34.2 Progress Bar

The bar tracks actual Phaser loader progress via `scene.load.on('progress', (value) => { ... })`. It is a Phaser Graphics object:

```
Bar dimensions: 400px wide × 12px tall, centered on screen
Background: #1c1a10 (matches --color-bg-panel-alt), border 1px #8a6a1a
Fill: #c8a227 (gold), width = 400 * progress
```

### 34.3 Loading Tips

Each `MapDef` in `world.json` has an optional `loadingTip: string` field. If present, it is shown below the progress bar. If absent, no tip line is shown. Tips are flavor text — short, max 60 characters, written in the world's voice.

### 34.4 Minimum Display Time

The loading screen shows for a **minimum of 800ms** even if assets load faster. This prevents a jarring flash. Use a `Promise.all([assetLoadPromise, minTimePromise])` where `minTimePromise = new Promise(resolve => setTimeout(resolve, 800))`.

### 34.5 Load Failure

If any required asset fails to load, `PreloadScene` catches the error and shows:

```
   LOAD ERROR
   Failed to load: maps/darkwood.tmj
   
   [RETURN TO LAST MAP]
```

`RETURN TO LAST MAP` loads the previous map from `SaveState.player.lastMapId`. If that also fails, load the default starter map.

---

## 35. ENTITY COLLISION

### 35.1 Exclusive Tile Occupancy

All entities (player, enemies, NPCs) occupy tiles exclusively — no two entities can occupy the same tile simultaneously. This matches Tibia's behavior and creates natural tactical positioning.

### 35.2 Entity Collision Grid

A separate `entityGrid: Map<string, string>` is maintained in `EntitySystem` alongside the tile collision grid. Key = `"tileX,tileY"`, value = `entityId`.

```
On entity enters tile:
  entityGrid.set(`${tileX},${tileY}`, entity.id)

On entity leaves tile:
  entityGrid.delete(`${tileX},${tileY}`)

isTileOccupied(tileX, tileY): boolean
  return entityGrid.has(`${tileX},${tileY}`)
```

### 35.3 Movement Blocking

Before any entity moves to a tile, `MovementSystem` checks:

```
canMoveTo(tileX, tileY):
  return !collisionGrid[tileY][tileX]     ← not a solid tile
    && !isTileOccupied(tileX, tileY)      ← not occupied by another entity
```

If both checks pass, the move proceeds. The entity grid is updated atomically — remove from old tile, add to new tile in the same operation.

### 35.4 A* and Occupied Tiles

A* pathfinding treats **currently occupied tiles as passable** when computing paths. Occupation is dynamic — a tile that is blocked now may be free by the time the entity arrives. Blocking occupied tiles in A* would cause pathfinding failures in crowded areas.

The occupation check only happens at the moment of **actual movement execution** (when the entity is about to step onto the next tile). If the tile is occupied at that moment, the entity waits 1 tick and retries. After 3 failed retries, A* is recalculated from the current position.

### 35.5 Push-Through Exception

Ground items (`GroundItem`) do **not** participate in the entity collision grid. Multiple ground items can share a tile. The player can walk over tiles with ground items — picking up requires a click, not proximity.

NPCs do participate in collision. The player cannot walk through NPCs — they must path around them.

---

## 36. DEV TOOLING

*(Decision: Include ESLint + Prettier. A project of this size with multiple agent sessions needs enforced consistency to avoid style drift between phases.)*

### 36.1 ESLint Config

`eslint.config.mjs` using flat config format:

```
Rules (non-exhaustive, key ones):
  no-explicit-any:        error    ← no `any` types ever
  no-unused-vars:         error    ← no dead code
  no-console:             warn     ← console.log only in dev, never in prod
  prefer-const:           error    ← let only when re-assigned
  no-magic-numbers:       warn     ← all numbers must be named constants
  no-duplicate-imports:   error
  eqeqeq:                 error    ← no == anywhere, always ===
  @typescript-eslint/explicit-function-return-type: warn
```

### 36.2 Prettier Config

`.prettierrc`:
```json
{
  "semi": false,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100,
  "endOfLine": "lf"
}
```

### 36.3 Package.json Scripts

```json
"scripts": {
  "dev":      "vite",
  "build":    "tsc && vite build",
  "preview":  "vite preview",
  "lint":     "eslint src/",
  "lint:fix": "eslint src/ --fix",
  "format":   "prettier --write src/",
  "typecheck":"tsc --noEmit"
}
```

The agent must run `npm run typecheck` and `npm run lint` before marking any phase checkpoint as passed. A phase is not complete if either command produces errors.

---

## 37. ITEM TOOLTIP

*(Decision: Full tooltip — nome + tipo + stats + valor + examine text. This is the primary way players learn about items without a wiki. Old-school games used Examine text for this.)*

### 37.1 Trigger

Hovering an item slot (inventory, shop, ground item label) for 400ms shows the tooltip. It dismisses immediately on mouse leave. Tooltip never shows while a context menu is open.

### 37.2 Layout

```
┌──────────────────────────────┐
│  Iron Sword                  │  ← item name (gold color)
│  Weapon — Melee              │  ← type + subtype (muted color)
├──────────────────────────────┤
│  Attack:    +24              │  ← stats (white, only shown if non-zero)
│  Speed:     Medium           │
│  Level req: 20 Melee         │  ← shown in red if player doesn't meet req
├──────────────────────────────┤
│  Value: 180g                 │  ← base sell value (muted gold)
├──────────────────────────────┤
│  A well-balanced sword       │  ← examine text (italic, muted)
│  favored by iron miners      │
│  who need protection.        │
└──────────────────────────────┘
```

Width: 220px fixed. Height: auto. Font: `Press Start 2P` 6px for all content except item name (8px).

### 37.3 Positioning

Tooltip appears to the right of the cursor. If it would overflow the right edge of the game container, it appears to the left instead. If it would overflow the bottom, it appears above the cursor instead. Never clips outside the `#game-container` bounds.

### 37.4 Data Source

Tooltip data comes entirely from `Registry.getItem(itemId)`. No runtime calculations are shown in tooltips — derived stats (effective attack after level bonuses) are shown in the `CharacterPanel`, not in item tooltips.

---

## 38. BANK SYSTEM

*(Decision: Global bank — same contents accessible from any Bank Chest in the world. This is the standard MMO convention and avoids the frustration of items being stuck on another continent.)*

### 38.1 Architecture

Bank contents are stored in `SaveState.bank`: an array of `ItemStack | null` with 200 slots. The bank is part of the global save, not tied to any map.

`BankSystem` exposes:
```
deposit(itemId, qty) → Result
withdraw(itemId, qty) → Result
hasItem(itemId, qty) → boolean
getContents() → Array<ItemStack | null>
```

All bank operations emit `BANK_CHANGED` on completion. `BankPanel` re-renders only on `BANK_CHANGED`.

### 38.2 Bank Panel UI

Opens when player interacts with a Bank Chest object in the world (Tiled interactable type: `bank`). Layout mirrors the shop panel structure:

```
┌────────────────────────────────────────────────┐
│  🏦 BANK STORAGE              200 slots  [X]   │
├──────────────────────┬─────────────────────────┤
│  BANK (200 slots)    │  INVENTORY (28 slots)   │
│  [ ][ ][ ][ ][ ]...  │  [ ][ ][ ][ ][ ]...     │
│  [ ][ ][ ][ ][ ]...  │  [ ][ ][ ][ ][ ]...     │
│                      │                         │
├──────────────────────┴─────────────────────────┤
│  Click item to move between bank ↔ inventory   │
│  [DEPOSIT ALL]              [WITHDRAW ALL]      │
└────────────────────────────────────────────────┘
```

Single click on an item moves it entirely (or 1 stack). Shift+click moves half a stack. Right-click shows context menu with quantity selector for partial transfers.

`DEPOSIT ALL` moves every non-equipped item from inventory to bank (stops if bank is full, logs how many were deposited). `WITHDRAW ALL` does the reverse.

Gold is **not** stored in the bank — gold is always on the player. The bank only stores items. (This prevents trivially circumventing the death gold-loss mechanic by banking all gold before a fight — that's intentional design.)

---

## 39. STATUS EFFECTS SYSTEM

### 39.1 Architecture

Status effects are data-driven. Every effect is defined in `statusEffects.json`. The `StatusEffectSystem` is generic — it processes `StatusEffectDef` objects without hardcoded knowledge of specific effects. Adding a new effect requires only a JSON entry and, if needed, a new `EffectBehavior` handler function.

Each entity has a `activeEffects: ActiveEffect[]` array on its runtime state. The system processes this array every tick.

### 39.2 StatusEffectDef Schema

```
statusEffects.json — array of StatusEffectDef:

id:             string          ← unique key (e.g. 'poison', 'haste')
name:           string          ← display name
icon:           string          ← sprite key for HUD icon
category:       'debuff' | 'buff' | 'neutral'
stackable:      boolean         ← can multiple instances stack?
maxStacks:      number          ← max concurrent stacks (1 if not stackable)
durationTicks:  number          ← how many ticks the effect lasts (-1 = permanent until removed)
tickInterval:   number          ← how often the effect fires its behavior (in ticks, 0 = on apply/remove only)
behaviors:      EffectBehavior[]

EffectBehavior:
  trigger:  'onApply' | 'onTick' | 'onExpire' | 'onRemove'
  type:     'damage' | 'heal' | 'stat_modify' | 'stat_override' | 'prevent_action' | 'emit_event'
  params:   object              ← type-specific parameters
```

### 39.3 Behavior Types

**`damage`** — deals damage to the affected entity each `tickInterval` ticks
```
params: { amount: number, damageType: 'poison' | 'fire' | 'pure' }
```
Pure damage ignores defense. Poison/fire can be resisted (future).

**`heal`** — restores HP each tick
```
params: { amount: number }
```

**`stat_modify`** — adds a flat or percentage bonus/penalty to a stat while active
```
params: { stat: 'speed' | 'attack' | 'defense' | 'attackSpeed', value: number, mode: 'flat' | 'percent' }
```
All `stat_modify` effects from all active effects are summed and applied on top of base stats. CombatSystem recalculates derived stats on every `STATUS_EFFECT_APPLIED` and `STATUS_EFFECT_REMOVED` event.

**`prevent_action`** — blocks specific action types
```
params: { blocks: ('move' | 'attack' | 'gather' | 'cast')[] }
```
`stun` blocks all. `root` blocks only `move`. `silence` blocks only `cast`.

**`emit_event`** — fires an EventBus event on trigger (extensibility hook)
```
params: { event: string, payload: object }
```

### 39.4 Built-in Effects (MVP minimum)

Define these in `statusEffects.json` at minimum:

| id | Category | Duration | Behavior |
|---|---|---|---|
| `poison` | debuff | 10 ticks | damage 3 pure per tick |
| `burning` | debuff | 5 ticks | damage 5 fire per tick |
| `bleeding` | debuff | 8 ticks | damage 2 pure per tick |
| `stun` | debuff | 2 ticks | prevent_action: all |
| `root` | debuff | 3 ticks | prevent_action: move |
| `slow` | debuff | 6 ticks | stat_modify: speed -40% |
| `haste` | buff | 8 ticks | stat_modify: speed +50% |
| `strength` | buff | 20 ticks | stat_modify: attack +20% |
| `defense_up` | buff | 20 ticks | stat_modify: defense +20% |
| `regen` | buff | 10 ticks | heal 5 per tick |
| `well_fed` | buff | 30 ticks | heal 2 per tick, regen from food |

### 39.5 ActiveEffect Runtime Object

```
ActiveEffect:
  defId:        string        ← references StatusEffectDef.id
  sourceId:     string        ← entity that applied it (for attribution)
  stackCount:   number        ← current stacks
  ticksRemaining: number      ← countdown to expiry
  ticksSinceLastBehavior: number  ← for tickInterval tracking
```

### 39.6 Apply / Remove Flow

```
StatusEffectSystem.apply(targetEntity, effectId, sourceId):
  1. Load StatusEffectDef from Registry
  2. Check if effect already active on entity:
     a. If stackable and under maxStacks → add new ActiveEffect entry
     b. If stackable and at maxStacks → refresh duration of oldest stack
     c. If not stackable → refresh duration of existing effect (no double-stack)
  3. Fire onApply behaviors
  4. Emit STATUS_EFFECT_APPLIED { entityId, effectId, stacks }
  5. UIScene: add icon to entity's status bar

StatusEffectSystem.onTick(tick):
  For each entity with activeEffects:
    For each activeEffect:
      Decrement ticksRemaining
      If tickInterval > 0 and tick % tickInterval === 0:
        Fire onTick behaviors
      If ticksRemaining <= 0:
        Fire onExpire behaviors
        Remove effect
        Emit STATUS_EFFECT_REMOVED { entityId, effectId }
        UIScene: remove icon

StatusEffectSystem.remove(targetEntity, effectId):
  Fire onRemove behaviors
  Remove from activeEffects
  Emit STATUS_EFFECT_REMOVED
```

### 39.7 Events

| Event | Emitted By | Payload |
|---|---|---|
| `STATUS_EFFECT_APPLIED` | StatusEffectSystem | `{ entityId, effectId, stacks, durationTicks }` |
| `STATUS_EFFECT_REMOVED` | StatusEffectSystem | `{ entityId, effectId, reason: 'expired'\|'dispelled' }` |
| `STATUS_EFFECT_TICKED` | StatusEffectSystem | `{ entityId, effectId, behaviorType, value }` |

### 39.8 HUD Display

Active effects on the player are shown as 16×16 icon badges in a row below the stamina bar in the HUD. Each badge shows a small countdown number. Debuffs have a red tint overlay; buffs have a green tint. Hovering a badge shows the effect name and ticks remaining in a small tooltip.

Enemies show status effect icons floating above their HP bar (max 4 visible; extras hidden).

---

## 40. PROJECTILE SYSTEM

### 40.1 Architecture

Projectiles are first-class entities managed by `ProjectileSystem`. They are not visual-only — they have tile-based logic, collision detection, and can carry status effects.

All projectile types are defined in `projectiles.json`. No projectile logic is hardcoded.

### 40.2 ProjectileDef Schema

```
projectiles.json — array of ProjectileDef:

id:             string          ← e.g. 'arrow', 'fireball', 'ice_shard'
name:           string
sprite:         string          ← sprite key
speed:          number          ← tiles per second (float, not tied to tick)
range:          number          ← max tiles before despawn
damageBase:     number          ← base damage on hit
damageType:     'physical' | 'fire' | 'ice' | 'poison' | 'pure'
piercesTargets: boolean         ← passes through hit entities or stops
onHitEffects:   string[]        ← array of statusEffectIds to apply on hit
onHitSound:     string          ← audio key
aoe:            AoEDef | null   ← if set, explodes in radius on hit

AoEDef:
  radius:       number          ← tiles
  falloff:      boolean         ← damage reduced at edges
```

### 40.3 Projectile Runtime Object

```
ProjectileEntity extends Entity:
  defId:          string
  ownerId:        string        ← entity that fired it (for damage attribution)
  targetId:       string | null ← homing projectiles track a target
  targetTile:     TileCoord | null ← ground-targeted projectiles
  direction:      { dx: number, dy: number }  ← normalized vector
  tilesTraveled:  number
  pixelX:         number        ← sub-tile position for smooth movement
  pixelY:         number
```

### 40.4 Movement

Projectiles move in **pixel space** (not tile-by-tile) using delta time, at `def.speed` tiles per second. This gives smooth diagonal movement.

```
Each update():
  pixelX += direction.dx * speed * tileSize * delta / 1000
  pixelY += direction.dy * speed * tileSize * delta / 1000
  tilesTraveled = distance(origin, currentPixelPos) / tileSize

  If tilesTraveled >= range → despawn (missed)
  If currentTile is solid tile → despawn (hit wall)
  If currentTile contains an entity that is not the owner → check hit
```

### 40.5 Hit Detection

Projectile hit detection runs in `update()` (frame-rate), not on tick, for responsiveness.

```
On potential hit:
  1. Get entity at current tile via entityGrid
  2. If entity is valid target (enemy for player projectiles, player for enemy projectiles):
     a. Calculate damage: projectile.damageBase − target.effectiveDefense (min 1)
     b. Emit DAMAGE_DEALT { attackerId: ownerId, defenderId: entityId, damage }
     c. Apply onHitEffects via StatusEffectSystem
     d. Play onHitSound
     e. If aoe: apply AoE damage to all entities in radius
     f. If not piercesTargets: despawn projectile
```

### 40.6 Firing a Projectile

`CombatSystem` calls `ProjectileSystem.fire()` when a ranged or magic attack resolves:

```
ProjectileSystem.fire(ownerId, projectileDefId, fromTile, toTileOrTargetId):
  1. Get ProjectileDef from Registry
  2. Check owner has required ammo in inventory (for arrows, not magic)
     If missing: emit ATTACK_CANCELLED { reason: 'NO_AMMO' }, return
  3. Consume ammo (if required)
  4. Calculate direction vector from fromTile to target
  5. Create ProjectileEntity, add to active projectiles array
  6. Get sprite from projectile pool
  7. Emit PROJECTILE_FIRED { ownerId, defId, fromTile }
```

### 40.7 Ammo System

Arrow-type projectiles require ammo items. The `ProjectileDef` has an optional `ammoItemId` field. If set, one item of that type is consumed per shot. Magic projectiles use mana instead — the `ProjectileDef` has an optional `manaCost` field.

```
Ranged attack validation (before firing):
  1. If ammoItemId set: check inventory.hasItem(ammoItemId, 1)
     Fail → "You have no arrows."
  2. If manaCost set: check player.mana >= manaCost
     Fail → "Not enough mana."
  3. Both pass → deduct ammo/mana → fire
```

### 40.8 Object Pool

Projectile sprites use a pool (size: `POOL_PROJECTILES: 20` from Config). Projectiles that despawn return to the pool. If the pool is exhausted, the fire request is silently dropped. 20 simultaneous projectiles is the hard cap.

### 40.9 Events

| Event | Emitted By | Payload |
|---|---|---|
| `PROJECTILE_FIRED` | ProjectileSystem | `{ ownerId, defId, fromTile, direction }` |
| `PROJECTILE_HIT` | ProjectileSystem | `{ projectileId, targetId, damage }` |
| `PROJECTILE_HIT_WALL` | ProjectileSystem | `{ projectileId, tile }` |
| `PROJECTILE_MISSED` | ProjectileSystem | `{ projectileId }` |

---

## 41. DEBUG MODE

### 41.1 Activation

Debug mode is toggled with **`` ` `` (backtick)** key in-game. It is only available when `import.meta.env.DEV === true` (Vite dev mode). In production builds, the keybind does nothing and all debug rendering is stripped via tree-shaking.

### 41.2 Debug Overlay

When active, a `DebugScene` runs in parallel with `GameScene` and `UIScene` (higher priority, always on top). It renders directly to the Phaser canvas with a fixed camera.

```
Top-left panel (always visible in debug mode):
┌─────────────────────────────┐
│ FPS: 60  |  Tick: 4821      │
│ Tick rate: 600ms            │
│ Entities: 23  Active: 18    │
│ Pool GI: 12/50  FT: 3/20   │
│ Map: forest_edge            │
│ Player: (42, 31)  facing: R │
│ State: walking              │
│ ActiveTarget: goblin_3      │
│ ActiveEffect: poison(4t)    │
└─────────────────────────────┘
```

### 41.3 Collision Grid Overlay

Toggle with **`F1`** while in debug mode. Renders a semi-transparent red tile over every solid tile in the collision grid. Occupied entity tiles shown in orange.

Implementation: Phaser Graphics object, redrawn on `MAP_LOADED`. Not redrawn per-frame unless `ENTITY_MOVED` triggers a partial redraw.

### 41.4 Entity Inspector

**Hover** any entity in debug mode to show its full runtime state in a floating panel:

```
┌────────────────────────────────┐
│ [enemy] goblin_warrior         │
│ id: ent_0047                   │
│ defId: goblin_warrior          │
│ tile: (44, 29)                 │
│ state: CHASE                   │
│ hp: 18 / 40                   │
│ aggroTarget: player_0          │
│ path: [(43,29),(42,29),(41,29)]│
│ activeEffects: none            │
│ spawnPoint: sp_003             │
└────────────────────────────────┘
```

**Click** any entity to pin the inspector (stops following hover).

### 41.5 Spatial Grid Overlay

Toggle with **`F2`** while in debug mode. Draws grid cell boundaries with a dim blue line. Each cell shows its entity count as a number.

### 41.6 Path Overlay

Toggle with **`F3`** while in debug mode. Draws the current A* path of every entity that has one as a series of connected tile outlines (green for player, yellow for enemies).

### 41.7 Event Log

Toggle with **`F4`** while in debug mode. A scrollable DOM panel lists the last 100 EventBus events with timestamp, event name, and payload summary. Useful for tracing unexpected behavior.

### 41.8 Tick Inspector

Toggle with **`F5`**. Shows a timeline of the last 10 ticks with per-tick breakdown:
```
Tick 4820 (601ms):
  CombatSystem:      1.2ms
  SkillSystem:       0.3ms
  EntitySystem:      2.1ms
  SpawnSystem:       0.1ms
  StatusEffects:     0.4ms
  Total:             4.1ms
```
Measured with `performance.now()` around each system's `onTick()` call.

---

## 42. NPC DIALOGUE SYSTEM

### 42.1 Dialogue Flow

Right-clicking an NPC shows a context menu with "Talk" option. Clicking Talk opens the Dialogue panel — a DOM overlay that blocks all game input while open.

### 42.2 Dialogue Panel UI

```
┌───────────────────────────────────────────┐
│  [NPC PORTRAIT]   OLD BRAM                │
│                   Merchant · Lv 1 Shop    │
├───────────────────────────────────────────┤
│                                           │
│  "Welcome, traveler. Haven't seen a       │
│   fresh face in these parts for a         │
│   long while. What can I do for you?"     │
│                                           │
├───────────────────────────────────────────┤
│  [ SHOP ]    [ QUEST ]    [ GOODBYE ]     │
└───────────────────────────────────────────┘
```

Buttons shown depend on NPC role flags in `NPCDef`. An NPC with `role: 'merchant'` shows SHOP. An NPC with a quest available shows QUEST (highlighted gold if new, dim if in-progress). All NPCs show GOODBYE.

### 42.3 NPCDef Dialogue Schema

```
NPCDef.dialogue:
  greeting:       string          ← shown when dialogue opens
  noQuestText:    string          ← shown when QUEST clicked but no quests available
  shopText:       string          ← shown when SHOP clicked (one line before shop opens)
  closedText:     string          ← shown if interacted at night when closed
  lines:          string[]        ← random ambient lines (future use)
```

### 42.4 Button Actions

```
SHOP:
  1. Show NPCDef.shopText for 1.5 seconds (or skip if null)
  2. Close dialogue panel
  3. Emit SHOP_OPEN_REQUESTED { npcId }

QUEST:
  1. If NPC has available quest → close dialogue, open quest offer panel (§22.3)
  2. If quest in progress → show progress reminder text
  3. If quest complete and pending turnin → show completion text, trigger QUEST_COMPLETED
  4. If no quests → show NPCDef.noQuestText

GOODBYE:
  1. Close dialogue panel
  2. Resume all input
```

### 42.5 Input Blocking

While dialogue panel is open:
- All movement input blocked
- All combat input blocked
- ESC key = same as GOODBYE
- Click outside dialogue panel = same as GOODBYE
- Phaser input disabled (`scene.input.enabled = false`)

On close: `scene.input.enabled = true`, `INPUT_UNBLOCKED` event emitted.

---

## 43. MINIMAP

### 43.1 Rendering

The minimap is a DOM canvas element (`<canvas id="minimap">`) positioned in the top-right corner of `#ui-overlay`. It is **not** a Phaser scene — it is a standard 2D canvas drawn with the browser Canvas API.

Minimap size: **160×160px** (fixed). Toggles with **M** key.

### 43.2 Tile Color Map

The minimap renders each map tile as a 1×1 or 2×2 pixel block (scale depends on map size vs 160px canvas). Tile colors are derived from the tile's layer and index:

```
ground layer tiles:
  grass variant    → #2d5a1b
  dirt variant     → #6b4c2a
  water variant    → #1a3a5c
  sand variant     → #b8963e
  stone variant    → #555555
  cave floor       → #222222

objects layer tiles:
  tree/bush        → #1a3d0a   (dark green)
  rock/wall        → #444444
  building         → #8b5e3c

portals:           → #cc44cc   (purple dot)
```

Colors are defined as a static lookup table in `MinimapPanel.ts` keyed by tile index range. If a tile index is not in the table, it renders as `#333333`.

### 43.3 Entity Icons

Drawn on top of tile layer each time the minimap refreshes:

```
Player:    white 3×3 dot
Enemies:   red 2×2 dot (only shown within 10 tiles of player — "fog of war")
NPCs:      yellow 2×2 dot
Portals:   purple 2×2 dot (always shown regardless of distance)
```

Enemies beyond 10 tiles are not shown on the minimap. This is intentional — the player should explore, not meta-track enemies.

### 43.4 Refresh Rate

The minimap redraws on:
- `MAP_LOADED` — full redraw of tile layer + entities
- `ENTITY_MOVED` — partial redraw (only entity dots, not tile layer)
- `ENTITY_SPAWNED` / `ENTITY_DESPAWNED` — partial redraw
- `PLAYER_RESPAWNED` — full redraw

The tile layer is cached to an offscreen canvas on `MAP_LOADED`. Entity dot pass composites on top. This avoids re-rendering all tiles on every entity move.

### 43.5 Viewport Indicator

A white rectangle outline on the minimap shows the current camera viewport area. Updates every frame (or every 3 frames — acceptable for minimap).

---

## 44. CAMERA SYSTEM

### 44.1 Follow Behavior

The main camera follows the player with a **deadzone**: the player can move within a 3×3 tile center region before the camera adjusts. This prevents constant micro-jitter from every step.

```
Phaser camera config:
  setDeadzone(96, 96)         ← 3 tiles × 32px = 96px deadzone
  setLerp(1.0, 1.0)           ← instant follow (no smoothing — old school feel)
  setBounds(0, 0, mapWidth * tileSize, mapHeight * tileSize)
```

No camera smoothing/lerp. The camera snaps immediately when the player exits the deadzone. Lerp 1.0 = instant. This matches Tibia's camera behavior.

### 44.2 Camera Bounds

Camera is clamped to map bounds — it never shows the void outside the map. Set via `camera.setBounds()` on every map load, using the tilemap's pixel dimensions.

### 44.3 Camera Shake

Shake is applied via Phaser's `cameras.main.shake(duration, intensity)`.

| Trigger | Duration | Intensity |
|---|---|---|
| Player takes damage (>10% maxHP) | 120ms | 0.006 |
| Player takes damage (>30% maxHP) | 200ms | 0.012 |
| Player dies | 400ms | 0.020 |
| Boss entity spawns | 600ms | 0.015 |
| AoE explosion hits player | 150ms | 0.008 |

Shake events are emitted from their respective systems:
- `CombatSystem` → emits `CAMERA_SHAKE` with duration and intensity
- `SpawnSystem` → emits `CAMERA_SHAKE` when a boss-flagged enemy spawns

`UIScene` (or `GameScene`) listens to `CAMERA_SHAKE` and calls `cameras.main.shake()`.

```
CAMERA_SHAKE event payload: { duration: number, intensity: number }
```

Shakes do not stack — if a shake is already in progress, the new shake is ignored unless it is stronger (higher intensity). Compare against current shake intensity before applying.

### 44.4 Zoom and Camera

When zoom changes, camera bounds remain in tile coordinates — no recalculation needed. `cameras.main.setZoom(level)` handles the rest. The deadzone pixel values scale with zoom automatically.

---

## 45. CHARACTER PANEL

### 45.1 Layout

```
┌──────────────────────────────────────────┐
│  ⚔ CHARACTER                        [X] │
├──────────────────────────────────────────┤
│  IRONCLAD                                │  ← player name
│  Total Level: 347  (sum of all skills)   │
│  Gold: 4,821g                            │
├─────────────────┬────────────────────────┤
│  EQUIPMENT      │  DERIVED STATS         │
│                 │                        │
│  [HEAD   ]      │  Attack:      48       │
│  [NECK   ]      │  Defense:     31       │
│  [CHEST  ]      │  Magic Atk:   12       │
│  [HANDS  ]      │  Magic Def:   8        │
│  [LEGS   ]      │  Speed:       6 t/s    │
│  [FEET   ]      │  Attack Spd:  1.0/tick │
│  [WEAPON ]      │  HP Regen:    2/tick   │
│  [OFFHAND]      │  MP Regen:    1/tick   │
│  [RING   ]      │                        │
│  [AMULET ]      │  Max HP:      220      │
│                 │  Max MP:      120      │
│                 │  Max Stamina: 100      │
├─────────────────┴────────────────────────┤
│  Active Effects: [poison][haste]         │
└──────────────────────────────────────────┘
```

### 45.2 Derived Stats Calculation

All derived stats are recalculated and re-rendered on `EQUIPMENT_CHANGED` and `STATUS_EFFECT_APPLIED/REMOVED`:

```
effectiveAttack  = floor(meleeLevel * 0.6 + meleeLevel / 10)
                 + equippedWeapon?.stats.attack ?? 0
                 + sum(stat_modify effects for 'attack')

effectiveDefense = floor(defenseLevel * 0.6 + defenseLevel / 10)
                 + sum(armor pieces stats.defense)
                 + sum(stat_modify effects for 'defense')

effectiveSpeed   = Config.PLAYER_WALK_SPEED
                 * (1 + sum(percent stat_modify effects for 'speed'))
                 (clamped: min 1.0, max 12.0 tiles/sec)

hpRegen          = floor(defenseLevel / 20) + well_fed_bonus
mpRegen          = floor(magicLevel / 25)
```

### 45.3 Equipment Slots

Each equipment slot is a 40×40 item slot (same component as inventory). Clicking an equipped item opens a context menu: `[Unequip] [Examine]`. Dragging an inventory item onto an equipment slot equips it if valid.

Equipment slots show the item icon when occupied, or a faint silhouette icon of the slot type when empty.

### 45.4 Total Level

Total Level = sum of all skill levels across all skills. This is a vanity stat visible to the player and used nowhere in gameplay calculations. It is shown as a flex metric in the CharacterPanel.

---

## 46. INPUT SYSTEM

### 46.1 InputSystem Class

`InputSystem` is a dedicated class (not scattered in scenes) that owns all input handling. It is instantiated in `GameScene` and holds references to Phaser's keyboard and pointer managers.

It maintains:
- `blocked: boolean` — when true, all game input is suppressed
- `keybinds: KeybindMap` — from Settings, updated on `SETTINGS_CHANGED`
- `inputQueue: InputEvent[]` — queued inputs processed at start of each tick

### 46.2 Blocking

`InputSystem.block()` sets `blocked = true`. `InputSystem.unblock()` sets `blocked = false`.

All input checks start with:
```
if (this.blocked) return
```

Block/unblock is called by:
- `WorldSystem` on `MAP_TRANSITION_START` → block; on `MAP_TRANSITION_COMPLETE` → unblock
- `UIManager` on dialogue open → block Phaser input only (DOM panels still receive clicks); on dialogue close → unblock
- `CombatSystem` on player death → block; on `PLAYER_RESPAWNED` → unblock

Blocking is layered — a counter, not a boolean, to handle nested blocks:
```
blockCount: number = 0
block():    blockCount++
unblock():  blockCount = Math.max(0, blockCount - 1)
get blocked(): return blockCount > 0
```

### 46.3 Click Handling

All clicks on the Phaser canvas are processed by `InputSystem.onPointerDown(pointer)`:

```
1. Convert screen coords → world coords → tile coords
2. Determine click target (priority order):
   a. Entity at tile (check entityGrid) → highest priority
   b. Interactable at tile (check interactableMap) → second priority
   c. Ground item at tile → third priority
   d. Walkable tile → lowest priority

3. Left click:
   Entity (enemy)    → ATTACK_REQUESTED
   Entity (NPC)      → DIALOGUE_REQUESTED (same as right-click Talk)
   Interactable      → NODE_INTERACT_REQUESTED
   Ground item       → ITEM_PICKUP_REQUESTED
   Walkable tile     → MOVE_REQUESTED

4. Right click:
   Any target        → CONTEXT_MENU_REQUESTED { x, y, target }
```

### 46.4 DOM vs Canvas Click Priority

DOM panels intercept clicks before the Phaser canvas. This is correct — clicking inside a panel should not trigger game actions.

`#ui-overlay` has `pointer-events: none` globally. Individual `.panel` elements have `pointer-events: all`. This means clicks on empty `#ui-overlay` space pass through to the canvas.

### 46.5 Keyboard Input

All keyboard handling goes through the keybinds map. Never hardcode key checks:

```
InputSystem.onKeyDown(event):
  const code = event.code   ← always KeyboardEvent.code, never .key

  if (code === keybinds.inventory)  → UIManager.toggle('inventory')
  if (code === keybinds.skills)     → UIManager.toggle('skills')
  if (code === keybinds.character)  → UIManager.toggle('character')
  if (code === keybinds.questlog)   → UIManager.toggle('questlog')
  if (code === keybinds.minimap)    → UIManager.toggle('minimap')
  if (code === keybinds.crafting)   → UIManager.toggle('crafting')
  if (code === keybinds.zoomIn)     → Settings.cycleZoom(+1)
  if (code === keybinds.zoomOut)    → Settings.cycleZoom(-1)
  if (code === keybinds.fullscreen) → Settings.toggleFullscreen()
  if (code === 'Backquote')         → DebugMode.toggle() (dev only)
  if (code === 'Escape')            → UIManager.closeTopPanel()
```

ESC closes the topmost open panel (LIFO stack). If no panels open, ESC opens the Settings panel.

### 46.6 Input During Loading

During `MAP_TRANSITION_START` → `MAP_TRANSITION_COMPLETE`, `InputSystem.block()` is called. No clicks, no keydowns reach game systems. The only exception: the ESC key always closes panels even when blocked (safety escape).

---

## 47. ITEM STACK & PARTIAL PICKUP

### 47.1 Partial Pickup Rule

When picking up a stackable ground item where the player's inventory cannot hold the full quantity, the system picks up the **maximum possible** and leaves the remainder on the ground.

```
InventorySystem.addItem(itemId, qty) flow:

1. Find existing stack of itemId in inventory
   a. If found and not full: calculate space = maxStack - existingStack.qty
      Add min(qty, space) to stack
      qty -= space added
   b. If qty still > 0 and empty slots available:
      New stack in empty slot with min(qty, maxStack)
      qty -= amount placed
   c. Repeat until qty = 0 or no more space

2. Return { success: true, placed: totalPlaced, remainder: qty }
   (remainder > 0 means not everything fit)

3. Caller (LootSystem / ItemPickupHandler) must handle remainder:
   If remainder > 0:
     Update ground item quantity to remainder
     Emit INVENTORY_FULL only if placed === 0 (nothing fit at all)
     If placed > 0: no INVENTORY_FULL event — partial success is not an error
     ActionLog: "You pick up Iron Ore x7." (not x10 if only 7 fit)
```

### 47.2 Non-Stackable Items

Non-stackable items (weapons, armor, tools) require one inventory slot each.

```
addItem(itemId, qty=1) for non-stackable:
  For each unit in qty:
    Find first empty slot
    If found: place item
    Else: stop, return remainder

Caller handles remainder as above.
```

### 47.3 Stack Splitting

Shift+click on an inventory item stack opens a quantity input:

```
┌──────────────────┐
│  Split Stack     │
│  Iron Ore x14    │
│  Amount: [7 ]    │
│  [SPLIT]  [CANCEL]│
└──────────────────┘
```

`SPLIT` creates a second stack of the entered amount in the next empty slot. If no empty slot, SPLIT is disabled.

---

## 48. DATA VALIDATION

### 48.1 Boot Validation

On `BootScene`, after all JSON files are loaded by Phaser and passed to `Registry`, each JSON array is validated against its TypeScript interface shape before the game proceeds.

`Registry.validate()` is called once after all data is loaded. It checks:

```
For each data file:
  1. Is it a valid array? (not null, not object)
  2. Does each entry have all required fields?
  3. Are field types correct? (string where string expected, number where number expected)
  4. Are cross-references valid? (e.g., recipe.skillId exists in skills.json)
  5. Are no duplicate ids present?
```

### 48.2 Validation Failure Behavior

Validation errors are **not silent**. On failure:

```
Hard errors (game cannot run):
  Missing required field, wrong type, duplicate id, broken cross-reference
  → Stop boot, show validation error screen:

  ┌─────────────────────────────────────────────┐
  │  DATA ERROR — Cannot start game             │
  │                                             │
  │  File: enemies.json                         │
  │  Entry: goblin_warrior (index 2)            │
  │  Error: Missing required field: 'hp'        │
  │                                             │
  │  Fix the data file and reload.              │
  └─────────────────────────────────────────────┘

Soft errors (game can run with warning):
  Optional field missing, unknown extra field
  → Log to console, continue boot
  → In debug mode: show in debug overlay
```

Hard errors only occur in development. In production builds, validation is stripped and the game trusts the data.

### 48.3 Cross-Reference Checks

On boot, Registry validates:
```
recipes.json     → all skillId values exist in skills.json
recipes.json     → all input/output itemIds exist in items.json
enemies.json     → all lootTable itemIds exist in items.json
shops.json       → all stock itemIds exist in items.json
npcs.json        → all shopIds exist in shops.json
quests.json      → all giverNpcIds exist in npcs.json
quests.json      → all prerequisite questIds exist in quests.json
world.json       → all connection mapIds exist in world.json maps array
statusEffects.json → all ids referenced in items.json onUseEffects exist
projectiles.json → all onHitEffects exist in statusEffects.json
```

### 48.4 Runtime Validation

At runtime (not boot), `Registry.get*()` methods return `null` if an id is not found, rather than throwing. Callers must handle null returns. Any system receiving a null from Registry logs a `console.error` with the missing id and skips the operation gracefully.

---

## 49. CONTEXT MENU — COMPLETE SPECIFICATION

### 49.1 Trigger

Right-click on any game object. The context menu is a DOM element, not Phaser — it positions at cursor coordinates relative to `#game-container`.

At most one context menu is open at any time. Any new right-click dismisses the current menu and opens a new one.

Dismissed by:
- Left-click anywhere outside the menu
- Right-click anywhere (opens new menu)
- ESC key
- Any panel opens
- Map transition starts

### 49.2 Context Menu by Target

**Enemy (alive):**
```
▶ Attack         → ATTACK_REQUESTED
  Examine        → show examine text in ActionLog
```

**Enemy (dead / corpse):**
```
  Examine        → "The remains of a [name]."
```

**NPC:**
```
▶ Talk           → DIALOGUE_REQUESTED
  Examine        → NPC examine text
```

**Ground Item:**
```
▶ Pick up [name] → ITEM_PICKUP_REQUESTED
  Examine        → item examine text
```

**Inventory Item Slot (occupied):**
```
▶ Use / Equip    → context-dependent (equip if equippable, use if consumable)
  Examine        → show full item tooltip as ActionLog entry
  Drop           → ITEM_DROPPED (with qty selector if stack > 1)
```
For stackable items, "Drop" opens a quantity input dialog before dropping.

**Inventory Item Slot (empty):**
```
(no menu shown — right-click on empty slot does nothing)
```

**Equipment Slot (occupied):**
```
▶ Unequip        → unequip and return to inventory
  Examine        → item examine text
```

**Resource Node (active):**
```
▶ [Action name]  → NODE_INTERACT_REQUESTED  e.g. "Chop" / "Mine" / "Fish"
  Examine        → node examine text + level requirement
```

**Resource Node (depleted):**
```
  Examine        → "[Name] — depleted. Respawning soon."
```

**Walkable Tile (no object):**
```
▶ Walk here      → MOVE_REQUESTED
```

**Solid Tile (wall/water):**
```
  Examine        → tile examine text (e.g. "A dense thicket of thorns.")
```

### 49.3 Styling

```css
.context-menu {
  position:         absolute;
  background:       var(--color-bg-panel);
  border:           1px solid var(--color-border-gold);
  font-family:      'Press Start 2P', monospace;
  font-size:        8px;
  color:            var(--color-text-primary);
  padding:          4px 0;
  min-width:        140px;
  z-index:          1000;
  box-shadow:       2px 2px 0px #000;
}

.context-menu-item {
  padding:          6px 12px;
  cursor:           pointer;
  white-space:      nowrap;
}

.context-menu-item:hover {
  background:       var(--color-border-dark);
  color:            var(--color-text-gold);
}

.context-menu-item.primary::before {
  content:          '▶ ';
  color:            var(--color-text-gold);
}
```

The first item in every menu is marked `.primary` (shown with `▶`). This is the default action — double-clicking the target (instead of right-clicking) triggers the primary action directly.

### 49.4 Positioning

```
Default: menu appears at (cursorX + 4, cursorY + 4)
Overflow right: if menu right edge > container right → shift left
Overflow bottom: if menu bottom edge > container bottom → shift up
Never clips outside #game-container bounds.
```

---

---

## 50. FARMING SYSTEM

### 50.1 Overview

Farming is a production skill that operates on **farm plots** — special tiles in Tiled maps. Unlike other skills which are action-based, farming is time-based: the player tills soil, plants a seed, waits for real-time growth, then harvests. Farm plot growth continues even when the player is offline (tracked by Unix timestamp).

### 50.2 Farm Plot Tiles in Tiled

Farm plots are defined in the `objects` layer with the tile property `resourceNode: 'farm_plot'`. They have an additional property `plotId: string` (unique within the map).

Farm plot states and their visual tile indices:
```
untilled   → dry earth tile (solid = false, walkable)
tilled     → dark furrowed earth tile
planted    → furrowed tile with small green sprout
growing    → tile with visible young plant
ready      → tile with full-grown crop (highlighted border)
withered   → dried-up tile (missed harvest window)
```

Tile swaps use the same mechanism as node depletion — `GameScene` listens for `FARM_PLOT_*` events and swaps tile indices at the given coordinate.

### 50.3 Farm Plot SaveState

Each farm plot that has been tilled is tracked in `SaveState.farmPlots`:

```
FarmPlotState:
  plotId:        string
  mapId:         string
  tileCoord:     TileCoord
  state:         'untilled' | 'tilled' | 'planted' | 'growing' | 'ready' | 'withered'
  seedItemId:    string | null
  plantedAt:     number | null    ← Unix timestamp (ms) when seed was planted
  growthStages:  number           ← total stages from seed to ready
  currentStage:  number           ← 0 = just planted
  harvestWindow: number           ← ms after ready before crop withers (default 24h)
```

### 50.4 Farming Actions

Farming actions are defined in `skills.json` under the `farming` skill:

```
action 'till':
  levelReq:     1
  toolTier:     1 (hoe)
  nodeType:     'farm_plot' (untilled state only)
  durationTicks: 2
  produces:     []
  continuous:   false

action 'plant':
  levelReq:     1
  toolTier:     null
  nodeType:     'farm_plot' (tilled state only)
  durationTicks: 1
  produces:     []     ← seed consumed from inventory, not "produced"
  continuous:   false
  Note: FarmingSystem checks inventory for any seed item, prompts selection if multiple

action 'harvest':
  levelReq:     defined per crop in crop data
  toolTier:     null
  nodeType:     'farm_plot' (ready state only)
  durationTicks: 2
  produces:     defined per crop
  continuous:   false
  xpReward:     defined per crop
```

Seed items have a `cropData` field in `ItemDef`:
```
cropData:
  growthTimeMs:   number    ← total real-time ms from plant to ready
  growthStages:   number    ← visual stages (e.g. 4)
  harvestItemId:  string    ← what is produced
  harvestQtyMin:  number
  harvestQtyMax:  number
  harvestXp:      number
  levelReq:       number    ← farming level needed to harvest
  witherWindowMs: number    ← ms after ready before withering (default 86400000 = 24h)
```

### 50.5 Real-Time Growth

Farm plot growth uses **Unix timestamps**, not ticks. This means growth continues even when the tab is closed or the game is paused.

```
On GAME_PAUSED_DURATION { ms }:
  FarmingSystem.advancePlots(ms)
  → For each planted plot:
       elapsed = Date.now() - plot.plantedAt
       newStage = floor(elapsed / (cropData.growthTimeMs / growthStages))
       newStage = clamp(newStage, 0, growthStages)
       If newStage > plot.currentStage:
         plot.currentStage = newStage
         emit FARM_PLOT_GREW
       If newStage >= growthStages:
         If elapsed - growthTimeMs > witherWindowMs:
           plot.state = 'withered'
           emit FARM_PLOT_WITHERED
         Else:
           plot.state = 'ready'
           emit FARM_PLOT_READY

On MAP_LOADED:
  Same advancePlots() call — catches up any growth that happened while map was unloaded.
```

### 50.6 Harvest Flow

```
1. Player left-clicks ready farm plot → NODE_INTERACT_REQUESTED { nodeType: 'farm_plot' }
2. FarmingSystem validates: plot.state = 'ready', player meets levelReq
3. 2-tick harvest action
4. On complete:
   a. Roll harvestQty between min/max
   b. InventorySystem.addItem(harvestItemId, qty)
   c. SkillSystem.awardXP('farming', cropData.harvestXp)
   d. Reset plot to 'tilled' state (not untilled — soil stays ready to replant)
   e. Emit FARM_PLOT_HARVESTED
```

---

## 51. WEAPON COMBAT STYLES & WEAPON TYPES

### 51.1 How Combat Style Is Determined

The player's active combat style is determined entirely by the equipped weapon's `combatStyle` field in `ItemDef`. There is no mode toggle, hotbar, or separate setting.

```
Equipped weapon          → combat style
─────────────────────────────────────────
None (bare hands)        → melee (1 base attack)
Sword, axe, dagger, mace → melee
Staff, wand, tome        → magic
Bow, crossbow            → ranged
```

The `weapon.combatStyle` field is one of: `'melee' | 'ranged' | 'magic'`.

### 51.2 Weapon Types (ItemDef.subtype)

All weapon subtypes and their properties:

| Subtype | CombatStyle | Notes |
|---|---|---|
| `sword` | melee | Balanced attack/speed |
| `axe` | melee | Higher damage, slower |
| `dagger` | melee | Lower damage, faster (future: attack speed multiplier) |
| `mace` | melee | High defense penetration |
| `spear` | melee | Attack range 2 tiles (extended melee) |
| `bow` | ranged | Requires `ammo` item type (arrows) |
| `crossbow` | ranged | Requires `ammo` item type (bolts), slower but higher damage |
| `staff` | magic | Uses `manaCost` on the projectile, no ammo |
| `wand` | magic | Faster cast, lower damage |
| `tome` | magic | Area-effect spells (AoE projectile) |

### 51.3 Weapon ItemDef Fields

```
For melee weapons:
  combatStyle:  'melee'
  attackRange:  1 (or 2 for spear)
  stats.attack: number
  projectileId: null

For ranged weapons:
  combatStyle:   'ranged'
  attackRange:   number (typically 5–8)
  ammoItemId:    string    ← item that is consumed per shot
  projectileId:  string    ← which projectile is fired visually
  stats.attack:  number

For magic weapons:
  combatStyle:   'magic'
  attackRange:   number (typically 4–7)
  projectileId:  string    ← default auto-attack projectile
  stats.magicAttack: number
  Note: equipping a magic weapon enables the SpellBar HUD (see §56.3)
        Spells available = all SpellDef where levelReq ≤ player's Magic level
        manaCost is per SpellDef, not per weapon
```

### 51.4 Switching Combat Style

The player switches style by equipping a different weapon. No other action is required. `CombatSystem` reads `equippedWeapon.combatStyle` on each attack resolution. `CharacterPanel` reflects the active style. ActionLog confirms on equip: `"You equip the Oak Staff. Combat style: Magic."`

---

## 52. CONSUMABLE SYSTEM

### 52.1 Overview

Consumables are items with `type: 'consumable'` in `ItemDef`. They have an `onUse` field that defines what happens instantly when used. Usage is always instantaneous — no cast time, no channel.

### 52.2 ItemUseEffect Schema

```
ItemDef.onUse: ItemUseEffect | null

ItemUseEffect:
  type:       'heal_hp' | 'heal_mana' | 'heal_stamina' | 'apply_status' | 'teleport' | 'unlock_recipe'
  value:      number | null      ← flat amount (for heal types)
  statusEffectId: string | null  ← for 'apply_status'
  targetMapId: string | null     ← for 'teleport' (teleports to respawnTile of that map)
  recipeId:   string | null      ← for 'unlock_recipe'
```

### 52.3 Use Flow

```
1. Player right-clicks consumable in inventory → context menu [Use]
   OR player double-clicks consumable slot
2. InventoryPanel emits ITEM_USE_REQUESTED { itemId, slotIndex }
3. InventorySystem.useItem(itemId):
   a. Get ItemDef, check onUse is not null
   b. Check player.state — cannot use consumable while dead or stunned
   c. Apply effect immediately:
      'heal_hp':      player.hp = min(player.hp + value, player.maxHp)
                      emit ENTITY_HEALED { entityId, amount: value }
      'heal_mana':    player.mana = min(player.mana + value, player.maxMana)
      'heal_stamina': player.stamina = min(player.stamina + value, player.maxStamina)
      'apply_status': StatusEffectSystem.apply(player, statusEffectId, 'self')
      'teleport':     WorldSystem.transitionTo(targetMapId, respawnTile)
      'unlock_recipe': CraftingSystem.unlockRecipe(recipeId)
   d. Remove 1 from item stack (InventorySystem.removeItem)
   e. Emit ITEM_USED { itemId }
   f. Emit CONSUMABLE_EFFECT_APPLIED { effectType, value }
   g. ActionLog: e.g. "You drink a Health Potion. +80 HP."
   h. Play AudioKeys.SFX_ITEM_USE sound
```

### 52.4 Quest Items

Items with `type: 'quest_item'` have no `onUse`. They cannot be used, dropped, sold, or destroyed. They appear in inventory with a gold border. Context menu shows only `[Examine]`. They are removed automatically when a quest objective requiring them is completed.

---

## 53. SKILLS PANEL & HUD SKILL DISPLAY

### 53.1 SkillsPanel Layout

```
┌──────────────────────────────────────────────────────┐
│  ⚔ SKILLS                  Total Level: 347     [X] │
├──────────────────────────────────────────────────────┤
│  COMBAT                                              │
│  [⚔] Melee      Lv 47  [████████████░░░] 14,820/18k │
│  [🛡] Defense   Lv 39  [██████████░░░░░] 9,100/12k  │
│  [🏹] Ranged    Lv 12  [████░░░░░░░░░░░] 1,200/2.4k │
│  [✨] Magic      Lv  8  [███░░░░░░░░░░░░] 480/900    │
├──────────────────────────────────────────────────────┤
│  GATHERING                                           │
│  [🌲] Woodcutting Lv 31  [████████░░░░░░] ...       │
│  [⛏] Mining     Lv 28  [███████░░░░░░░] ...        │
│  [🎣] Fishing    Lv 19  [█████░░░░░░░░░] ...        │
│  [🌿] Foraging   Lv  5  [██░░░░░░░░░░░░] ...        │
├──────────────────────────────────────────────────────┤
│  PRODUCTION                                          │
│  [🌾] Farming    Lv 22  ...                          │
│  [🍳] Cooking    Lv 15  ...                          │
│  ... (all production skills)                         │
├──────────────────────────────────────────────────────┤
│  SUPPORT                                             │
│  [🏗] Building   Lv  3  ...                          │
│  [💰] Trading    Lv 11  ...                          │
│  [🗺] Exploration Lv 8  ...                          │
└──────────────────────────────────────────────────────┘
```

Each skill row:
- **Icon** (16×16 from skill icon sheet)
- **Name** (left-aligned)
- **Level** (right of name, 3 chars wide, right-aligned: `Lv 47`)
- **XP bar** (fills proportionally between current level XP floor and next level XP)
- **XP numbers** (`currentXpInLevel / xpToNextLevel`, abbreviated: `14,820/18k`)

Skills are always shown — even at level 1 with 0 XP. Skills the player has never trained show in a muted gray.

### 53.2 HUD Skill Action Bar

When the player is actively gathering or crafting, the HUD shows an **action progress bar** below the stamina bar. This shows the current **action timer** (0 → 100% as the action completes), not XP progress.

```
Layout (in UIScene, Phaser Graphics):

  [Woodcutting]  [████████░░░░] 2/3 ticks
   skill name     action timer   ticks remaining
```

The bar updates on every `SKILL_ACTION_TICK` event. It appears on `SKILL_ACTION_STARTED` and disappears on `SKILL_ACTION_COMPLETE` or `SKILL_ACTION_INTERRUPTED`.

### 53.3 SpellBar (Magic Only)

When the player equips a weapon with `combatStyle = 'magic'`, a **SpellBar** appears above the action log. It is hidden when any other combat style is equipped.

```
Layout:
┌──────────────────────────────────────────┐
│  [🔥][💚][⚡][🛡][  ][  ][  ][  ]      │
│   1   2   3   4   5   6   7   8          │
└──────────────────────────────────────────┘
```

- 8 slots, each bound to keys `1`–`8`
- Player drags spells from SkillsPanel to SpellBar slots to assign
- Available spells = all SpellDef where `levelReq ≤ player.skills.magic.level`
- Active/selected spell shows a highlight border
- Spell on cooldown shows a dark overlay with remaining ticks countdown
- No spell selected = magic weapon auto-attacks with weapon's default projectile
- Clicking a spell slot selects it; next left-click on a valid target casts it (see §56)

### 53.4 Single Active Skill

Only **one skill action** can be active at any time. Starting a new action (clicking a different node, opening crafting and starting a recipe) cancels the current action first. `SkillSystem` emits `SKILL_ACTION_INTERRUPTED { reason: 'new_action_started' }` before starting the new one. No background crafting, no multitasking.

This simplifies the architecture significantly: `SkillSystem` maintains exactly one `activeAction: SkillActionState | null`.

---

## 54. SAVE SYSTEM

### 54.1 Save Slots

The game has **3 save slots**. Each slot can hold one character's complete state. Slots are displayed in `CharacterSelectScene`.

Slot display:
```
┌────────────────────────────────────────┐
│  SLOT 1                                │
│  IRONCLAD             Total Lv: 347    │
│  Played: 42h 18m      [LOAD] [DELETE]  │
├────────────────────────────────────────┤
│  SLOT 2                                │
│  SYLVARA              Total Lv: 112    │
│  Played: 8h 04m       [LOAD] [DELETE]  │
├────────────────────────────────────────┤
│  SLOT 3                                │
│  ─── Empty ───         [NEW GAME]      │
└────────────────────────────────────────┘
```

Delete requires a confirmation dialog: `"Delete IRONCLAD? This cannot be undone. [DELETE] [CANCEL]"`.

### 54.2 SaveState Schema

```
SaveState:
  saveVersion:   number               ← for migration
  slot:          number               ← 1, 2, or 3
  createdAt:     number               ← Unix timestamp
  lastSavedAt:   number               ← Unix timestamp
  playTimeMs:    number               ← total play time in milliseconds

  player:
    name:        string
    mapId:       string               ← current map
    tileX:       number
    tileY:       number
    hp:          number
    mana:        number
    stamina:     number
    gold:        number
    skills:      Record<skillId, number>   ← total XP per skill
    inventory:   Array<{ itemId, qty } | null>  ← 28 slots
    equipment:   Record<EquipSlot, itemId | null>
    flags:       Record<string, boolean>

  bank:          Array<{ itemId, qty } | null>  ← 200 slots

  world:
    groundItems: Array<{ itemId, qty, tileX, tileY, mapId, despawnAtTick }>
    nodeStates:  Array<{ tileCoord, mapId, depletedUntilTick }>
    spawnTimers: Array<{ spawnPointId, mapId, respawnAtTick }>

  farmPlots:     Array<FarmPlotState>   ← see §50.3

  quests:
    active:      Array<{ questId, objectives: Record<objectiveId, number> }>
    completed:   string[]
    failed:      string[]

  settings:      SettingsState          ← see §31.1
```

### 54.3 Auto-Save

Auto-save fires every **30 ticks** (~18 seconds) and on:
- Every map transition (before unload)
- `beforeunload` browser event

Auto-save always writes to the current active slot. If the save fails (quota exceeded, localStorage unavailable), `SAVE_FAILED` is emitted and ActionLog shows: `"Auto-save failed. Storage may be full."`.

### 54.4 Play Time Tracking

Play time is tracked by recording `sessionStartTimestamp` when the game loads. On every save, `playTimeMs += Date.now() - sessionStartTimestamp; sessionStartTimestamp = Date.now()`. Tab-out time is excluded because TickEngine pauses (but timestamp still advances — handled by subtracting known pause duration using `GAME_PAUSED_DURATION` events).

---

## 55. V5.0 DECISIONS LOG

All decisions made autonomously for questions answered "n sei":

| # | Topic | Decision | Rationale |
|---|---|---|---|
| 1 | TickEngine tab-out | Pause everything | No offline farming by default — prevents passive progression while AFK that unbalances the game. Only farm plots use real-time (intentional design) |
| 2 | Save slots | 3 slots | Classic JRPG convention; enough for experimentation without complexity of unlimited slots |
| 3 | Day/Night overlay scope | GameScene only, HUD unaffected | HUD going dark impairs readability and is just annoying |
| 4 | Miss chance | `missChance` field on EnemyDef (default 0) | Flexible — some enemies dodge, most don't; avoids blanket miss system that frustrates early players |
| 5 | Enemy attack range | `attackRange` field on EnemyDef | Necessary for ranged enemy types to work; melee = 1, ranged = 3–6 |
| 6 | Status effect icons | Both HUD and above entity | HUD = player's own effects at a glance; above entity = see what debuffs enemies have |
| 7 | Panel positions | Fixed positions defined in spec | Draggable panels are non-trivial to implement and add no core gameplay value |
| 8 | SkillsPanel | Full row per skill with XP bar | Information density matters; XP bar makes progression visible |
| 9 | HUD skill progress | Action timer bar (0→100%) | Most immediate feedback loop; XP bar is in SkillsPanel |
| 10 | Multiple concurrent skills | 1 at a time | Simpler architecture, simpler balance, simpler UX |
| 11 | Two enemies on same tile | Enemies share tiles, only player is exclusive | Avoids enemy AI deadlocks in crowded areas; feels fine visually at this scale |
| 12 | Player attacking NPCs | NPCs are invulnerable | No PvE reason to attack NPCs; avoids NPC-hostile-state complexity |
| 13 | Farm plots off-map | Real-time growth (Unix timestamp) | Farming is the point of the skill; stopping growth off-map would make it tedious |

*End of Specification v5.0 core sections. New sections §56–§62 follow (v6.0 additions).*

---

## 56. SPELL SYSTEM

### 56.1 Overview

The Spell System handles all magic actions that target specific entities (allies, enemies, self, or ground positions). It is separate from the auto-attack loop in `CombatSystem`. A player casts a spell by selecting it in the SpellBar and clicking a valid target.

### 56.2 SpellDef Schema

```
spells.json — array of SpellDef:

id:             string
name:           string
description:    string
icon:           string          ← sprite key
skillId:        'magic'
levelReq:       number          ← Magic skill level required
manaCost:       number
cooldownTicks:  number          ← per-spell cooldown (independent of attack speed)
castTimeTicks:  number          ← 0 = instant; >0 = channeled (interruptable)
range:          number          ← max tiles from caster to target
targetType:     SpellTargetType ← see below
projectileId:   string | null   ← visual projectile (null = instant flash effect)
effects:        SpellEffect[]
sfxKey:         string | null

SpellTargetType:
  'enemy'    ← hostile entities only
  'ally'     ← other players only (cannot target self with 'ally')
  'self'     ← caster only
  'any'      ← any entity
  'ground'   ← tile position (AoE origin)

SpellEffect:
  type:           'heal_hp' | 'heal_mana' | 'damage' | 'apply_status' | 'aoe' | 'revive'
  value:          number
  statusEffectId: string | null   ← for 'apply_status'
  radius:         number | null   ← for 'aoe' (tiles)
  hitTargetType:  SpellTargetType | null  ← for 'aoe': who gets hit in radius
```

### 56.3 Cast Flow

```
1. Player selects a spell in SpellBar (click slot or press 1-8)
   → SpellSystem.selectSpell(spellId)
   → InputSystem enters 'spell_targeting' mode
   → Cursor changes visual (crosshair)
   → SpellBar slot highlighted

2. Player clicks a target tile or entity
   → InputSystem resolves click:
       If targetType 'enemy':  target must be an enemy entity
       If targetType 'ally':   target must be another player entity
       If targetType 'self':   ignored — cast immediately on self
       If targetType 'ground': any tile
   → Validate target type matches SpellDef.targetType
   → If mismatch: ActionLog "Invalid target." — stay in targeting mode

3. Emit SPELL_CAST_REQUEST { spellId, targetId?, targetTile? }

4. SpellSystem.resolveSpell(playerId, spellId, target):
   a. Validate mana ≥ manaCost → if not: "Not enough mana."
   b. Validate cooldown = 0 → if not: "Spell not ready. (X ticks)"
   c. Validate range: distance(player, target) ≤ range → if not: "Out of range."
   d. Validate target still exists
   e. Deduct manaCost from player.mana
   f. Set spellCooldowns[spellId] = cooldownTicks
   g. If castTimeTicks > 0: begin cast channel, emit SPELL_CAST_STARTED
      → Any damage to caster during channel interrupts it
      → On complete: proceed to h
   h. Apply each SpellEffect in order (see 56.4)
   i. If projectileId: fire cosmetic projectile
   j. Emit SPELL_CAST_COMPLETE { spellId, casterId, targetId, effects }

5. InputSystem exits 'spell_targeting' mode
   SpellBar selection clears (back to auto-attack)
```

### 56.4 SpellEffect Application

```
'heal_hp':
  target.hp = min(target.hp + value, target.maxHp)
  Emit ENTITY_HEALED { entityId: targetId, amount: value, sourceId: casterId }
  Floating text: "+{value}" in green above target

'heal_mana':
  target.mana = min(target.mana + value, target.maxMana)

'damage':
  Apply after defense calculation (same formula as CombatSystem.resolveAttack)
  Emit DAMAGE_DEALT { attackerId: casterId, defenderId: targetId, damage }

'apply_status':
  StatusEffectSystem.apply(target, statusEffectId, casterId)

'aoe':
  Find all entities within radius tiles of target position
  Filter by hitTargetType
  Apply nested effects to each entity found

'revive':
  Only valid on ally with state 'dead'
  Set target.hp = floor(target.maxHp × value / 100)   ← value is % of max HP
  Set target.state = 'idle'
  Emit PLAYER_RESPAWNED at current position
  ActionLog (global): "{casterName} revived {targetName}!"
```

### 56.5 Spell Cooldowns

Each player has a `spellCooldowns: Record<spellId, number>` map (ticks remaining). `SpellSystem.onTick()` decrements all cooldowns every tick. Cooldowns are not persisted to save state — they reset on logout.

### 56.6 MVP Spell List

Defined in `spells.json` at minimum:

| id | levelReq | targetType | Effect |
|---|---|---|---|
| `magic_bolt` | 1 | enemy | damage 15 |
| `minor_heal` | 5 | ally/self | heal_hp 30 |
| `fireball` | 10 | enemy | damage 25 + apply_status burning |
| `group_heal` | 15 | ground | aoe r=3, heal_hp 20 allies |
| `haste_ally` | 20 | ally | apply_status haste |
| `frost_bolt` | 25 | enemy | damage 20 + apply_status slow |
| `shield` | 30 | ally/self | apply_status defense_up |
| `chain_lightning` | 40 | enemy | aoe r=2, damage 18 enemies |
| `resurrection` | 50 | ally | revive at 25% HP |
| `mass_heal` | 60 | ground | aoe r=5, heal_hp 40 allies |

---

## 57. BOSS SCRIPT SYSTEM

### 57.1 Overview

`BossScriptSystem` runs in parallel with the enemy state machine. It monitors boss HP and tick timers, triggers phase transitions and special attacks, and fires telegraph warnings before attacks land. It only activates for enemies with `isBoss: true` and a non-null `bossScript` field.

### 57.2 BossScriptDef Schema

Embedded in `EnemyDef.bossScript`:

```
BossScriptDef:
  enrageTimerTicks:  number | null   ← ticks from spawn until enrage. null = no enrage
  phases:            BossPhase[]

BossPhase:
  id:                string
  triggerHpPercent:  number          ← phase activates when currentHp ≤ (maxHp × X / 100)
  triggerOnce:       boolean         ← if true, phase activates only the first time threshold is crossed
  onEnter:           BossAction[]    ← immediate actions when phase starts
  specialAttacks:    SpecialAttack[] ← available special attacks during this phase

BossAction:
  type:    'say' | 'spawn_adds' | 'apply_aoe' | 'enrage' | 'heal_percent'
  params:  object

  'say':          { text: string }                        ← broadcast to ActionLog for all in AoI
  'spawn_adds':   { enemyId: string, count: number, radius: number }
  'apply_aoe':    { effectId: string, radius: number }    ← AoE status effect on players in radius
  'enrage':       {}                                      ← immediately transition to ENRAGE state
  'heal_percent': { amount: number }                      ← heal boss X% of max HP

SpecialAttack:
  id:             string
  cooldownTicks:  number
  targetType:     'aggro_target' | 'random_player' | 'all_players'
  projectileId:   string | null
  effects:        SpellEffect[]     ← same schema as §56.2
  telegraph:      TelegraphDef | null

TelegraphDef:
  durationTicks:  number            ← warning shown this many ticks before attack
  shape:          'circle' | 'cone' | 'line' | 'room'
  radius:         number            ← for circle/cone
  color:          string            ← '#ff4444' = danger red, '#ffaa00' = warning orange
  message:        string            ← shown in ActionLog during telegraph window
```

### 57.3 Phase Transition Flow

```
BossScriptSystem.onTick(boss, tick):

  1. Check enrage timer:
     If enrageTimerTicks set and (tick - boss.spawnTick) >= enrageTimerTicks:
       If boss.state != ENRAGE:
         Enter ENRAGE: boss.attack ×2, boss.speed ×2, boss.state = ENRAGE
         Broadcast ACTION_LOG "The boss has enraged!"

  2. Check phase triggers (in order, index 0 = first phase):
     For each phase in bossScript.phases where not yet triggered:
       If boss.currentHp ≤ (boss.maxHp × phase.triggerHpPercent / 100):
         TriggerPhase(boss, phase)

  3. Tick special attack cooldowns
     For each specialAttack in currentPhase.specialAttacks:
       Decrement cooldown
       If cooldown = 0:
         TriggerSpecialAttack(boss, specialAttack)

TriggerPhase(boss, phase):
  boss.bossPhase = phase index
  Emit BOSS_PHASE_CHANGED { bossId, phaseId }
  Execute each action in phase.onEnter
  Reset special attack cooldowns for this phase
  Broadcast ACTION_LOG message

TriggerSpecialAttack(boss, attack):
  1. If attack.telegraph:
     Emit BOSS_TELEGRAPH { bossId, attackId, shape, radius, color, durationTicks }
     ActionLog: attack.telegraph.message
     Wait telegraph.durationTicks
  2. Resolve targets based on attack.targetType
  3. Apply attack.effects to each target (same as SpellEffect application §56.4)
  4. Reset cooldown
```

### 57.4 ENRAGE State

When in ENRAGE:
- Boss attack damage ×2
- Boss move speed ×2
- Boss cannot be rooted or slowed (immune to movement-impairing effects)
- Visual: boss sprite gets red tint overlay
- Music: switch to enrage music track

### 57.5 Minimum Boss Example

```json
{
  "id": "dungeon_boss_crawler",
  "isBoss": true,
  "generatesThreatTable": true,
  "enrageTimerTicks": 600,
  "bossScript": {
    "enrageTimerTicks": 600,
    "phases": [
      {
        "id": "phase_2",
        "triggerHpPercent": 50,
        "triggerOnce": true,
        "onEnter": [
          { "type": "say", "params": { "text": "You cannot stop me!" } },
          { "type": "spawn_adds", "params": { "enemyId": "cave_spider", "count": 3, "radius": 4 } }
        ],
        "specialAttacks": [
          {
            "id": "venom_spit",
            "cooldownTicks": 8,
            "targetType": "random_player",
            "projectileId": "proj_venom",
            "effects": [{ "type": "apply_status", "value": 0, "statusEffectId": "poison" }],
            "telegraph": { "durationTicks": 2, "shape": "circle", "radius": 2, "color": "#44ff44", "message": "The Crawler prepares to spit venom!" }
          }
        ]
      }
    ]
  }
}
```

---

## 58. WORLD EVENT SYSTEM

### 58.1 Overview

`WorldEventSystem` manages server-wide events: monster invasions, world boss spawns, seasonal competitions. Events have two trigger types — **scheduled** (cron-like, at a specific game time) and **triggered** (fires when a condition is met, like a kill count).

### 58.2 WorldEventDef Schema

```
worldEvents.json — array of WorldEventDef:

id:             string
name:           string
description:    string          ← shown in announcement banner
triggerType:    'scheduled' | 'kill_count' | 'player_count' | 'manual'
triggerParams:  object

  For 'scheduled':
    intervalTicks:  number      ← repeat every N ticks (e.g. 2000 = every day/night cycle)
    offsetTicks:    number      ← start offset within the interval

  For 'kill_count':
    targetEnemyId:  string
    count:          number      ← global server kills to trigger

  For 'player_count':
    count:          number      ← players online simultaneously

duration:       number          ← ticks the event is active (0 = instant)
mapId:          string | null   ← if set, event is confined to this map
phases:         WorldEventPhase[]
rewards:        EventReward[]

WorldEventPhase:
  id:             string
  durationTicks:  number | null    ← null = until objective complete
  objective:      EventObjective
  onComplete:     WorldEventAction[]
  onFail:         WorldEventAction[]    ← fires if durationTicks expires without completion

EventObjective:
  type:     'kill' | 'survive' | 'collect'
  target:   string              ← enemyId or itemId
  count:    number              ← total needed (server-wide, not per player)

WorldEventAction:
  type:     'spawn_boss' | 'spawn_wave' | 'broadcast_message' | 'end_event' | 'start_phase'
  params:   object

EventReward:
  type:             'xp' | 'item' | 'gold'
  skillId:          string | null    ← for 'xp'
  value:            number
  allParticipants:  boolean          ← if true: all players who contributed get reward
                                        if false: only top contributor
```

### 58.3 Event Lifecycle

```
WorldEventSystem.tick(tick):
  For each inactive event:
    Check trigger condition
    If met: StartEvent(eventDef)

  For each active event:
    Tick current phase timer
    Check phase objective progress
    If objective met: CompletePhase → StartNextPhase or EndEvent
    If phase timer expired without completion: FailPhase

StartEvent(eventDef):
  Broadcast EVENT_STARTED { eventId, name, description, mapId? } to ALL players
  Client: show banner overlay for 5 seconds, global chat gets gold announcement
  Begin phase 0

EndEvent(eventDef, success):
  If success: distribute rewards to eligible participants (tracked by contribution)
  Broadcast EVENT_ENDED { eventId, success }
  Clean up spawned entities
```

### 58.4 Event Contribution Tracking

```
EventParticipant:
  playerId:         string
  damageDealt:      number
  killsContributed: number
  itemsCollected:   number
  firstContribTick: number

WorldEventSystem maintains activeParticipants: Map<eventId, Map<playerId, EventParticipant>>

On ENEMY_KILLED (event add):  increment killsContributed for all attackers in room
On ITEM_PICKUP (event add):   increment itemsCollected if item is event-related
On EVENT_ENDED:               distribute rewards, clear participants
```

### 58.5 Built-in Events (MVP minimum)

| id | Trigger | Description |
|---|---|---|
| `night_invasion` | scheduled every night phase | Wave of nocturnal enemies invades the starting town. Players defend for 200 ticks. Reward: XP bonus. |
| `world_boss_weekly` | kill_count: 500 forest enemies | Announces a world boss spawn on a public map for 30 minutes. Reward: rare item loot table. |

---

## 59. DEATH PROFILES

### 59.1 Schema

```
deathProfiles.json — array of DeathProfileDef:

id:                 string
dropItems:          boolean       ← true: drop inventory items on death
keptItemSlots:      number        ← if dropItems true: keep top N items by value (default 3)
xpLossPercent:      number        ← 0–100: % of current-level accumulated XP lost
goldLossPercent:    number        ← 0–100: % of carried gold lost
respawnType:        'town' | 'dungeon_entrance' | 'checkpoint' | 'same_tile'
respawnHpPercent:   number        ← 10–100: HP restored on respawn as % of max
respawnManaPercent: number        ← HP restored on respawn as % of max (default 50)
softRespawnTicks:   number        ← delay before respawn in ticks (3 ticks ≈ 1.8s)
```

### 59.2 Built-in Profiles

| id | dropItems | xpLoss | goldLoss | respawnType | respawnHP |
|---|---|---|---|---|---|
| `standard` | true (keep 3) | 5% | 50% | town | 50% |
| `dungeon` | false | 3% | 0% | dungeon_entrance | 30% |
| `raid` | false | 1% | 0% | checkpoint | 20% |
| `safe_zone` | false | 0% | 0% | same_tile | 100% |
| `hardcore` | true (keep 0) | 10% | 100% | town | 25% |

### 59.3 MapDef Defaults

```
Suggested assignment by zone:
  'town'     → deathProfile: 'safe_zone'
  'forest'   → deathProfile: 'standard'
  'cave'     → deathProfile: 'standard'
  'dungeon'  → deathProfile: 'dungeon'
  'raid'     → deathProfile: 'raid'
```

---

## 60. THREAT SYSTEM

### 60.1 Overview

`ThreatSystem` manages threat tables for bosses and elite enemies (`generatesThreatTable: true`). For simple enemies, aggro works as before — first player who attacks becomes the single target.

### 60.2 Threat Generation

```
ThreatSystem.addThreat(enemyId, playerId, amount):
  enemy.threatTable.set(playerId, (enemy.threatTable.get(playerId) ?? 0) + amount)
  Recalculate aggroTarget

Threat sources:
  Melee/ranged/magic damage to enemy   → + damageDealt × 1.0
  Healing an ally in combat            → + healAmount × 0.5  (threat goes to healer)
  Applying buff to ally                → + SpellDef.threatValue (default 5)
  Taunt effect (status: 'taunt')       → set caster threat to (currentMax × 1.2)

aggroTarget recalculation:
  top = playerId with highest threat value
  If top ≠ current aggroTarget AND top.threat > currentAggroTarget.threat × 1.1:
    aggroTarget = top    ← 10% lead required to switch (prevents ping-pong)
```

### 60.3 Threat Decay

```
Every 10 ticks:
  For each player in threatTable not currently attacking:
    threat × 0.95   ← 5% passive decay (encourages staying in fight)

On player dies:
  threatTable.set(playerId, 0)   ← threat zeroed but not removed (keeps them in table)

On player leaves deAggroRange:
  threatTable.delete(playerId)

On all threats cleared (table empty or all zero):
  Enemy transitions to RETURN
```

### 60.4 Taunt Effect

Add to `statusEffects.json`:

```json
{
  "id": "taunt",
  "name": "Taunted",
  "category": "debuff",
  "stackable": false,
  "durationTicks": 5,
  "tickInterval": 0,
  "behaviors": [
    {
      "trigger": "onApply",
      "type": "emit_event",
      "params": {
        "event": "THREAT_SET_MAX",
        "payload": { "sourceIsTarget": true }
      }
    }
  ]
}
```

`ThreatSystem` listens for `THREAT_SET_MAX` and sets the source player's threat to `currentMax × 1.2` on the targeted enemy.

---

## 61. CHECKPOINT SYSTEM

### 61.1 Overview

Checkpoints allow players to respawn inside dungeons instead of at the entrance. Relevant when `deathProfile.respawnType = 'checkpoint'`.

### 61.2 Checkpoint Tiles

Defined in Tiled `objects` layer with properties:
```
type:    'checkpoint'
id:      string         ← unique within the map
mapId:   string         ← which map this checkpoint is on (must match the .tmj)
tileX:   number
tileY:   number
```

### 61.3 Activation

```
On player steps on a checkpoint tile (movement system detects via object layer):
  CheckpointSystem.activate(playerId, checkpointId, mapId, tileCoord):
    If player already has a checkpoint further into the dungeon (higher index): skip
    Else: store checkpoint for player
    Emit CHECKPOINT_ACTIVATED { playerId, checkpointId }
    ActionLog: "Checkpoint reached."
    Play AudioKeys.SFX_CHECKPOINT
```

### 61.4 Respawn Resolution

```
CheckpointSystem.getCheckpoint(playerId, mapId):
  Return stored { mapId, tileX, tileY } for player in this dungeon
  If none: return null → CombatSystem falls back to dungeon entrance tile

On player leaves dungeon (map transition out):
  CheckpointSystem.clearCheckpoints(playerId, dungeonMapId)
```

Checkpoints are in-memory only (not persisted). Logging out and back in clears them.

---

## 62. RAID GROUP SYSTEM

### 62.1 Overview

A Raid Group is a collection of up to 4 parties (max 24 players total) that can enter raid dungeons together and share loot distribution. The raid leader is the party leader of the first party.

### 62.2 Raid Model

```
RaidGroup:
  id:         string (uuid)
  leaderId:   playerId          ← must be a party leader
  parties:    Party[]           ← 2–4 parties
  maxPlayers: 24
  lootRules:  'instanced'       ← always instanced for raids (see §63)
```

### 62.3 Raid Actions

```
RAID_CREATE:
  Player must be a party leader
  Converts their party to a raid (creates RaidGroup with their party as first)
  Emits RAID_CREATED { raidId, leaderId }

RAID_INVITE_PARTY { targetPartyId }:
  Raid leader only
  Target party leader receives RAID_PARTY_INVITED
  On accept: party added to raid group
  Broadcast RAID_UPDATED to all raid members

RAID_LEAVE:
  Entire party leaves the raid group
  If leader's party leaves: disband raid
  Broadcast RAID_UPDATED or RAID_DISSOLVED

RAID_ENTER_DUNGEON { dungeonMapId }:
  All raid members in the same map are teleported to a shared DungeonRoom instance
  Each party maintains its own party chat
```

### 62.4 Raid UI

When in a raid, the left-side panel shows all parties in compact rows:

```
┌─ RAID ──────────────────────────────────────────────────┐
│  Party 1 (Ironclad ★)                                   │
│  ⚔ Ironclad    HP [████████░░]   ✨ Darkhen  HP [████]  │
│  🛡 Thornwick   HP [████░░░░░░]  🏹 Sylvara  HP [████]  │
├─────────────────────────────────────────────────────────┤
│  Party 2 (Arketh)                                       │
│  ⚔ Arketh      HP [██████████]  🌿 Vira     HP [███░]   │
└─────────────────────────────────────────────────────────┘
```

★ = raid leader. `PARTY_MEMBER_HP` events cover all raid members.

### 62.5 Instanced Loot in Raids

When `MapDef.lootMode = 'instanced'`:

```
On enemy killed:
  Eligible players = all who dealt damage to this enemy OR healed an ally during this fight
  For each eligible player:
    Roll loot table independently
    Spawn GroundItems with ownerId = playerId
    Emit GROUND_ITEM_SPAWNED only to that player
    Items despawn after 300 ticks if not picked up
```

`GroundItem` entity gains:
```
ownerId: string | null   ← null = visible to all (shared world). string = private to that player
```

Server filters `GROUND_ITEM_SPAWNED` broadcasts by `ownerId`. Client renders only items it receives events for.

---

*End of Specification v6.0*



