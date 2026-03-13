# RETRO MMO — Multiplayer Architecture Specification
**Version:** 1.0
**Companion to:** RETRO_MMO_SPEC.md v5.0
**Target:** 10–50 concurrent players per map, PvE cooperative, indie scale

---

## 0. DECISIONS & RATIONALE

| Decision | Choice | Reason |
|---|---|---|
| Server runtime | Node.js + uWebSockets.js | Same language as client (TypeScript shared types), uWS is 10–15× faster than `ws` for raw WebSocket throughput |
| Database | PostgreSQL | Relational model fits player/item/quest data well; ACID guarantees prevent inventory duplication bugs |
| Auth | OAuth (Google + Discord + GitHub) | No password storage, no email verification flow; players trust these providers; Discord is the natural home of indie game communities |
| Map model | Hybrid: shared world, instanced dungeons | Shared world creates social presence; instanced dungeons prevent boss kill-stealing and scaling issues |
| Resource nodes | Soft-instancing per player | Every player has their own node state; no resource contention; still looks shared visually |
| Authority | Hybrid: movement predicted, combat authoritative | Movement prediction eliminates perceived input lag; authoritative combat prevents damage hacks |
| Anti-cheat | Basic server-side input validation | Sufficient for a small cooperative community; full anti-cheat is engineering-intensive and often futile at indie scale |
| Trading | Direct trade + Auction House | Direct trade for casual exchanges; AH for economy at scale |
| Deploy | Docker + Compose | Self-hostable on any VPS, reproducible environments, easy horizontal scaling when needed |

---

## 1. HIGH-LEVEL ARCHITECTURE

```
┌─────────────────────────────────────────────────────────────────┐
│  CLIENTS (Browser)                                               │
│  Phaser 3 + TypeScript                                           │
│  WebSocketAdapter (replaces LocalNetworkAdapter)                 │
│  Client-side movement prediction + reconciliation                │
└─────────────────────┬───────────────────────────────────────────┘
                      │ WSS (WebSocket Secure)
                      │
┌─────────────────────▼───────────────────────────────────────────┐
│  GAME SERVER  (Node.js + uWebSockets.js + TypeScript)            │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │ AuthService  │  │ RoomManager  │  │  TickEngine (600ms)  │   │
│  │ OAuth flow   │  │ Map sharding │  │  Authoritative loop  │   │
│  └──────────────┘  └──────────────┘  └──────────────────────┘   │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  Game Systems (server-side mirrors of client systems)    │    │
│  │  CombatSystem  SkillSystem  SpawnSystem  ChatSystem      │    │
│  │  PartySystem   TradeSystem  AuctionSystem  NodeSystem    │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐                              │
│  │  DB Pool     │  │  EventBus    │                              │
│  │  PostgreSQL  │  │  (server)    │                              │
│  └──────────────┘  └──────────────┘                              │
└─────────────────────────────────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────────┐
│  PostgreSQL                                                      │
│  accounts, characters, inventory, skills, quests, bank,          │
│  auction_listings, world_state                                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. SERVER PROJECT STRUCTURE

```
server/
├── package.json
├── tsconfig.json
├── Dockerfile
├── docker-compose.yml
│
├── src/
│   ├── main.ts                   ← entry point: init DB, start uWS server
│   │
│   ├── config/
│   │   ├── Config.ts             ← server constants (port, tick rate, etc.)
│   │   └── env.ts                ← typed process.env loader
│   │
│   ├── auth/
│   │   ├── OAuthService.ts       ← Google/Discord/GitHub OAuth flows
│   │   ├── SessionStore.ts       ← in-memory session map (sessionToken → accountId)
│   │   └── AuthMiddleware.ts     ← validate session token on WS upgrade
│   │
│   ├── network/
│   │   ├── WSServer.ts           ← uWebSockets.js setup, upgrade, open, message, close
│   │   ├── Connection.ts         ← per-client state (accountId, characterId, mapRoom)
│   │   ├── MessageRouter.ts      ← dispatch incoming messages to handlers
│   │   ├── MessageTypes.ts       ← all C→S and S→C message type constants
│   │   └── Serializer.ts         ← JSON ↔ typed message (replace with binary later)
│   │
│   ├── rooms/
│   │   ├── RoomManager.ts        ← create/destroy/find rooms by mapId
│   │   ├── MapRoom.ts            ← one per active map; holds all entities + tick state
│   │   ├── DungeonRoom.ts        ← extends MapRoom with instance lifecycle
│   │   └── AreaOfInterest.ts     ← spatial partitioning for selective broadcast
│   │
│   ├── systems/                  ← server-authoritative game logic
│   │   ├── ServerTickEngine.ts
│   │   ├── ServerCombatSystem.ts
│   │   ├── ServerSkillSystem.ts
│   │   ├── ServerSpawnSystem.ts
│   │   ├── ServerMovementSystem.ts
│   │   ├── ServerInventorySystem.ts
│   │   ├── ServerNodeSystem.ts   ← soft-instanced resource nodes
│   │   ├── ChatSystem.ts
│   │   ├── PartySystem.ts
│   │   ├── TradeSystem.ts
│   │   └── AuctionSystem.ts
│   │
│   ├── db/
│   │   ├── pool.ts               ← pg Pool instance
│   │   ├── migrations/           ← numbered SQL migration files
│   │   │   ├── 001_initial.sql
│   │   │   ├── 002_auction.sql
│   │   │   └── ...
│   │   └── queries/              ← typed query functions (no ORM)
│   │       ├── accounts.ts
│   │       ├── characters.ts
│   │       ├── inventory.ts
│   │       ├── skills.ts
│   │       ├── worldState.ts
│   │       └── auction.ts
│   │
│   └── shared/                   ← symlinked or copied from client types/
│       ├── data.types.ts
│       ├── game.types.ts
│       └── MessageTypes.ts
│
shared/                           ← TypeScript types shared by client + server
│   ├── MessageTypes.ts           ← C→S and S→C message schemas
│   ├── game.types.ts             ← TileCoord, ItemStack, etc.
│   └── data.types.ts             ← ItemDef, EnemyDef, etc. (server reads same JSONs)
```

---

## 3. DOCKER SETUP

### 3.1 docker-compose.yml

```yaml
version: '3.9'
services:
  game-server:
    build: ./server
    ports:
      - "3000:3000"     # WebSocket + HTTP (OAuth redirect)
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://mmo:${DB_PASSWORD}@postgres:5432/mmo
      - SESSION_SECRET=${SESSION_SECRET}
      - GOOGLE_CLIENT_ID=${GOOGLE_CLIENT_ID}
      - GOOGLE_CLIENT_SECRET=${GOOGLE_CLIENT_SECRET}
      - DISCORD_CLIENT_ID=${DISCORD_CLIENT_ID}
      - DISCORD_CLIENT_SECRET=${DISCORD_CLIENT_SECRET}
      - GITHUB_CLIENT_ID=${GITHUB_CLIENT_ID}
      - GITHUB_CLIENT_SECRET=${GITHUB_CLIENT_SECRET}
      - OAUTH_REDIRECT_BASE=https://yourdomain.com
    depends_on:
      postgres:
        condition: service_healthy
    restart: unless-stopped

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: mmo
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: mmo
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U mmo"]
      interval: 5s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./client/dist:/usr/share/nginx/html:ro   ← built Vite output
      - certbot-data:/etc/letsencrypt
    depends_on:
      - game-server
    restart: unless-stopped

volumes:
  pgdata:
  certbot-data:
```

### 3.2 Server Dockerfile

```dockerfile
FROM node:22-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:22-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY public/data ./public/data    ← server reads the same JSONs as client
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

### 3.3 nginx.conf (key directives)

```nginx
# WebSocket proxy
location /ws {
    proxy_pass http://game-server:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 86400;     # keep WS alive
}

# OAuth redirect handler
location /auth {
    proxy_pass http://game-server:3000;
}

# Serve built Vite client
location / {
    root /usr/share/nginx/html;
    try_files $uri $uri/ /index.html;
}
```

---

## 4. AUTHENTICATION

### 4.1 OAuth Flow

The server handles OAuth entirely. The client never touches OAuth credentials.

```
1. Client opens: GET /auth/login?provider=discord
2. Server redirects to Discord OAuth authorization URL
3. Player authorizes on Discord
4. Discord redirects to: GET /auth/callback/discord?code=...
5. Server exchanges code for access token
6. Server fetches player profile (id, username, avatar)
7. Server upserts account in DB:
     accounts table: { provider, providerId, displayName, avatarUrl }
8. Server creates session token (crypto.randomUUID())
9. Server stores: sessionStore.set(token, accountId)
10. Server redirects to client with token in URL fragment:
      https://yourdomain.com/#session=<token>
11. Client reads token from URL fragment, stores in memory (NOT localStorage)
12. Client sends token on WS upgrade handshake
```

### 4.2 WS Authentication on Connect

Session token is passed as a query parameter on the WebSocket upgrade:
```
wss://yourdomain.com/ws?session=<token>
```

`AuthMiddleware` runs in the `upgrade` handler (before the socket is opened):
```
upgrade handler:
  token = req.getQuery('session')
  accountId = SessionStore.get(token)
  If not found → reject upgrade with HTTP 401
  If found → attach accountId to userData, call res.upgrade()
```

Sessions expire after 24h of inactivity. Reconnecting refreshes the TTL.

### 4.3 Account vs Character

```
accounts:     one per OAuth identity (one Discord account = one game account)
characters:   up to 3 per account (matching single-player save slots)
```

On first login after OAuth, if no character exists → client shows character creation. If characters exist → character selection screen.

---

## 5. WEBSOCKET PROTOCOL

### 5.1 Message Format

All messages are JSON strings with this envelope:
```json
{ "type": "MESSAGE_TYPE", "payload": { ... }, "seq": 1234 }
```

- `type`: string constant from `MessageTypes.ts`
- `payload`: type-specific data
- `seq`: monotonic sequence number (client increments on send; server echoes on ack)

Future optimization: replace JSON with MessagePack or a custom binary format. The `Serializer.ts` abstraction makes this a one-file change.

### 5.2 Client → Server Messages

```
AUTH
  SESSION_RESUME        { characterId }         ← rejoin after disconnect

MOVEMENT
  MOVE_REQUEST          { targetTile, seq }      ← player clicks tile
  MOVE_CANCEL           {}

COMBAT
  ATTACK_REQUEST        { targetId }
  STOP_ATTACK           {}

SKILLS
  NODE_INTERACT         { nodeType, tileCoord }
  SKILL_ACTION_CANCEL   {}

INVENTORY
  ITEM_PICKUP           { groundItemId }
  ITEM_DROP             { slotIndex, qty }
  ITEM_MOVE_SLOT        { fromIndex, toIndex }
  ITEM_USE              { slotIndex }
  ITEM_EQUIP            { slotIndex }
  ITEM_UNEQUIP          { equipSlot }

SHOP
  SHOP_BUY              { shopId, itemId, qty }
  SHOP_SELL             { shopId, itemId, qty }

BANK
  BANK_DEPOSIT          { itemId, qty }
  BANK_WITHDRAW         { itemId, qty }

CRAFTING
  CRAFT_REQUEST         { recipeId, qty }

TRADE (direct)
  TRADE_INVITE          { targetPlayerId }
  TRADE_ACCEPT          { tradeId }
  TRADE_DECLINE         { tradeId }
  TRADE_OFFER_ITEM      { tradeId, slotIndex, qty }
  TRADE_REMOVE_ITEM     { tradeId, slotIndex }
  TRADE_OFFER_GOLD      { tradeId, amount }
  TRADE_LOCK            { tradeId }              ← "I'm ready"
  TRADE_CONFIRM         { tradeId }              ← final confirm (both needed)
  TRADE_CANCEL          { tradeId }

AUCTION
  AH_LIST_ITEM          { itemId, qty, pricePerUnit, durationHours }
  AH_CANCEL_LISTING     { listingId }
  AH_BUY_LISTING        { listingId, qty }
  AH_BROWSE             { category?, search?, page }
  AH_MY_LISTINGS        {}
  AH_COLLECT_GOLD       {}                       ← collect sold-item gold

CHAT
  CHAT_SEND             { channel: 'global'|'local'|'party'|'whisper', message, targetPlayerId? }

PARTY
  PARTY_INVITE          { targetPlayerId }
  PARTY_ACCEPT          { partyId }
  PARTY_DECLINE         { partyId }
  PARTY_LEAVE           {}
  PARTY_KICK            { memberId }
  PARTY_TRANSFER_LEAD   { memberId }

DUNGEON
  DUNGEON_ENTER         { dungeonId }
  DUNGEON_LEAVE         {}

QUEST
  QUEST_ACCEPT          { questId }
  QUEST_TURNIN          { questId, npcId }
```

### 5.3 Server → Client Messages

```
CONNECTION
  CONNECTED             { characterId, mapId, position, worldState }
  DISCONNECT_REASON     { reason: 'kicked'|'timeout'|'server_shutdown' }
  ERROR                 { code, message }

WORLD STATE (on map join)
  MAP_STATE             { mapId, entities[], groundItems[], nodeStates[], players[] }

PLAYER UPDATES (broadcast to room)
  PLAYER_JOINED         { playerId, name, position, equipment, level }
  PLAYER_LEFT           { playerId }
  PLAYER_MOVED          { playerId, fromTile, toTile, path }
  PLAYER_STATE_CHANGED  { playerId, state }
  PLAYER_EQUIPMENT      { playerId, equipment }

ENTITY UPDATES
  ENTITY_SPAWNED        { entityId, defId, position, hp }
  ENTITY_DESPAWNED      { entityId }
  ENTITY_MOVED          { entityId, fromTile, toTile }
  ENTITY_STATE          { entityId, state }
  ENTITY_HP             { entityId, hp, maxHp }

COMBAT
  DAMAGE_EVENT          { attackerId, defenderId, damage, isMiss }
  HEAL_EVENT            { entityId, amount }
  PLAYER_DIED           { playerId, position }
  PLAYER_RESPAWNED      { playerId, position, hp, mana }
  ENEMY_KILLED          { entityId, killerId }

SKILL / NODE
  NODE_STATE            { tileCoord, mapId, state, respawnAtMs }    ← per-player
  SKILL_TICK            { skillId, ticksRemaining }
  SKILL_COMPLETE        { skillId, xpGained, items }
  SKILL_LEVEL_UP        { skillId, newLevel }
  XP_GAINED             { skillId, amount }

INVENTORY
  INVENTORY_SYNC        { slots[] }              ← full sync on join/trade
  INVENTORY_SLOT        { index, item | null }   ← delta update
  EQUIPMENT_SYNC        { equipment }
  GOLD_SYNC             { amount }
  GROUND_ITEM_SPAWNED   { groundItemId, itemId, qty, position }
  GROUND_ITEM_DESPAWNED { groundItemId }

SHOP / BANK
  SHOP_RESULT           { success, reason?, goldDelta?, item? }
  BANK_SYNC             { slots[] }
  BANK_SLOT             { index, item | null }

STATUS EFFECTS
  STATUS_APPLIED        { entityId, effectId, durationTicks, stacks }
  STATUS_REMOVED        { entityId, effectId }
  STATUS_TICKED         { entityId, effectId, value }

CHAT
  CHAT_MESSAGE          { channel, senderName, senderId, message, timestamp }
  WHISPER_RECEIVED      { senderName, senderId, message }

PARTY
  PARTY_CREATED         { partyId, leaderId, members[] }
  PARTY_UPDATED         { partyId, members[] }
  PARTY_DISSOLVED       {}
  PARTY_INVITE_RECEIVED { partyId, inviterName }
  PARTY_XP_SHARE        { skillId, amount, fromPlayerId }
  PARTY_MEMBER_HP       { playerId, hp, maxHp }     ← for party frames

TRADE
  TRADE_INVITED         { tradeId, initiatorName }
  TRADE_STATE           { tradeId, myOffer, theirOffer, myLocked, theirLocked }
  TRADE_COMPLETED       { tradeId }
  TRADE_CANCELLED       { tradeId, reason }

AUCTION
  AH_LISTINGS           { listings[], totalPages }
  AH_MY_LISTINGS        { listings[] }
  AH_LISTING_RESULT     { success, reason?, listingId? }
  AH_BUY_RESULT         { success, reason?, goldSpent? }
  AH_GOLD_COLLECTED     { amount }

DUNGEON
  DUNGEON_INSTANCE      { instanceId, mapId, expiresAt }
  DUNGEON_PLAYER_COUNT  { count }

RECONCILIATION
  MOVE_ACK              { seq, serverTile }       ← confirms or corrects client position
```

---

## 6. SERVER TICK ENGINE

### 6.1 Architecture

The server runs one `ServerTickEngine` per `MapRoom`. Each engine fires at **600ms** (same as client). All authoritative game logic runs on this tick.

```
MapRoom.tick():
  ServerSpawnSystem.tick()
  ServerCombatSystem.tick()
  ServerSkillSystem.tick()
  ServerNodeSystem.tick()         ← node respawn timers (global, not per-player)
  ServerMovementSystem.tick()     ← validate/correct player positions
  StatusEffectSystem.tick()
  DayNightSystem.tick()           ← one global instance, all rooms sync to it
  broadcastDirtyState()           ← send only changed state to affected clients
```

### 6.2 Dirty State Broadcasting

Instead of broadcasting everything every tick, each system marks entities as "dirty" when their state changes. `broadcastDirtyState()` collects all dirty entities and sends minimal delta updates to relevant clients (filtered by AoI).

```
dirtyEntities: Set<entityId>
dirtyPlayers:  Set<playerId>

On state change: dirtyEntities.add(entityId)
After tick:
  For each dirty entity:
    Build minimal update message
    Broadcast to all clients in AoI of entity
  Clear dirty sets
```

---

## 7. AREA OF INTEREST (AoI)

### 7.1 Why AoI

At 50 players per map, broadcasting every entity update to every player is wasteful and leaks information (players shouldn't know what's happening across the map). AoI limits each player to only receiving updates about entities within their visible range.

### 7.2 AoI Range

```
AoI_RADIUS = 20 tiles   (Config.SERVER_AOI_RADIUS)
```

This covers the visible viewport (15×10 at 2× zoom) plus a 5-tile buffer for smooth entry/exit. Updates outside this radius are not sent.

### 7.3 AoI Implementation

`AreaOfInterest` uses the same spatial grid as `EntitySystem` (cell = 3 tiles). For each player, AoI is all entities in cells within `ceil(AoI_RADIUS / 3)` cells of the player's cell.

```
On player joins room:
  Send MAP_STATE with only entities within AoI
  Subscribe player to AoI cells

On entity enters player AoI:
  Send ENTITY_SPAWNED / PLAYER_JOINED to player

On entity leaves player AoI:
  Send ENTITY_DESPAWNED / PLAYER_LEFT to player

On broadcast: filter recipients by AoI overlap
```

Chat local channel also uses AoI radius for message delivery.

---

## 8. MOVEMENT: PREDICTION + RECONCILIATION

### 8.1 Philosophy

The client predicts movement locally for zero perceived input lag. The server validates and corrects. For a cooperative indie MMO at 10–50 players, this is the right balance — authoritative combat prevents exploits, predicted movement keeps the game feeling responsive.

### 8.2 Client Side

```
On player click:
  1. Client runs A* locally → gets path
  2. Client immediately starts moving the player sprite (prediction)
  3. Client sends MOVE_REQUEST { targetTile, seq } to server
  4. Client stores pending moves: pendingMoves[seq] = { path, startTile }

On MOVE_ACK received:
  If serverTile matches predicted position:
    Remove from pendingMoves (confirmed)
  Else (mismatch — server corrected):
    Snap player to serverTile
    Rerun A* from serverTile to original destination
    Re-send MOVE_REQUEST with new seq
```

### 8.3 Server Side

```
On MOVE_REQUEST { targetTile, seq }:
  1. Validate targetTile is reachable (not solid, within map)
  2. Validate player is not stunned/dead
  3. Run A* on server's authoritative collision grid
  4. If path found:
       Update server-side player position along path (one tile per tick)
       Broadcast PLAYER_MOVED to room (AoI-filtered)
       Send MOVE_ACK { seq, serverTile: currentPosition }
  5. If invalid (no path, solid tile, speed hack detected):
       Send MOVE_ACK { seq, serverTile: lastKnownGoodPosition }
       Client snaps back
```

### 8.4 Speed Hack Detection

Server tracks `lastMoveTick` per player. If a player sends movement faster than `TILE_SIZE / speed` ticks per tile, the server rejects the move and sends a correction.

```
expectedMinTicksPerTile = floor(1 / (playerSpeed * TICK_RATE_S))
if (currentTick - lastMoveTick) < expectedMinTicksPerTile:
  reject move, log warning
```

Three rejections in 10 seconds → flag account for review (not auto-ban in basic anti-cheat).

---

## 9. COMBAT: AUTHORITATIVE SERVER

### 9.1 Philosophy

All combat resolution happens on the server. The client sends an intent (`ATTACK_REQUEST`), the server resolves damage, and broadcasts the result. The client never calculates or applies damage — it only displays what the server tells it.

### 9.2 Server Combat Flow

```
On ATTACK_REQUEST { targetId }:
  1. Validate:
     a. Attacker is alive and not stunned
     b. Target exists in the same room
     c. Target is an enemy (NPCs and other players are not attackable)
     d. Target is within weapon's attackRange
  2. Set attacker.activeTarget = targetId
  3. On each tick while conditions hold:
     a. Roll miss (EnemyDef.missChance)
     b. Calculate damage (same formula as single-player spec)
     c. Apply server-side status effects
     d. Reduce target HP
     e. Broadcast DAMAGE_EVENT to room (AoI-filtered)
  4. On kill:
     a. Run loot table
     b. Spawn ground items (visible to all players in room)
     c. Award XP via XP-sharing rules (§13)
     d. Broadcast ENEMY_KILLED
```

### 9.3 Anti-Cheat Validations

```
On each combat tick, server rejects and logs if:
  - Damage claimed > max possible for player's level + equipment (client can't claim damage)
  - Attack rate faster than weapon speed allows
  - Attack on target outside range (teleport hack)
  - Attack on invalid entity type (NPC, other player)
  - Skill XP gain rate exceeds maximum possible per tick
  - Item duplication (item exists in two places simultaneously)
  - Gold amount exceeds server-tracked total

Threshold for action:
  3 violations in 60s → send WARNING_DETECTED event to client (silent)
  10 violations in 60s → disconnect with DISCONNECT_REASON { reason: 'kicked' }
  Log all violations to DB for manual review
```

---

## 10. RESOURCE NODES: SOFT INSTANCING

### 10.1 Concept

Every player has their own independent node state. When Player A mines a rock, Player B still sees an intact rock and can mine it too. Visually the world looks shared; mechanically each player has private access to every node.

This eliminates resource contention entirely while preserving the social feel of a shared world.

### 10.2 Implementation

`ServerNodeSystem` maintains a map:
```
nodeStates: Map<`${playerId}:${mapId}:${tileX},${tileY}`, NodeState>
```

```
NodeState:
  state:          'active' | 'depleted'
  depletedAt:     number (Unix ms)
  respawnTimeMs:  number
```

On `NODE_INTERACT` from player:
```
1. Check nodeStates.get(`${playerId}:${mapId}:${tile}`)
   If depleted and not yet respawned → reject, send "Node is depleted"
   If depleted and respawned → reset to active
2. Run skill action (server-side timer, same tick logic as single-player)
3. On completion:
   a. Roll produces table
   b. InventorySystem.addItem() → broadcast INVENTORY_SLOT
   c. SkillSystem.awardXP() → broadcast XP_GAINED
   d. If node depletes: set nodeState to depleted, broadcast NODE_STATE to this player only
4. Other players in the room do NOT receive this node depletion broadcast
```

The client renders node state purely based on `NODE_STATE` messages it receives. Other players' actions never change your node's visual state.

---

## 11. MAP ROOMS & INSTANCED DUNGEONS

### 11.1 Shared World Maps

One `MapRoom` instance per map ID. All players on the same map are in the same room and see each other (filtered by AoI).

```
RoomManager.getOrCreateRoom(mapId: string): MapRoom
  If room exists: return it
  Else: create new MapRoom, start its tick engine, load spawn points
```

Map rooms are never destroyed while players are in them. Empty rooms persist for 5 minutes then shut down (saves CPU).

### 11.2 Instanced Dungeons

Dungeons have `instanced: true` in their `MapDef`. Each party that enters a dungeon gets their own private `DungeonRoom`.

```
On DUNGEON_ENTER from a player:
  1. If player is in a party:
       Check if party already has an active DungeonRoom for this dungeon
       If yes: add player to existing instance
       If no: create new DungeonRoom, register for party
  2. If player is solo:
       Create new DungeonRoom for this player
  3. Move player to DungeonRoom
  4. Send DUNGEON_INSTANCE { instanceId, mapId, expiresAt }
```

```
DungeonRoom lifecycle:
  Created when first player enters
  expiresAt = now + DUNGEON_MAX_DURATION (default: 2 hours)
  On all players leaving: schedule destruction in 10 minutes
    (gives time to re-enter if disconnected)
  On expiry: force-teleport remaining players to dungeon entrance, destroy room
```

### 11.3 Map Transition (Server Side)

```
On player portal step (detected via MOVE_REQUEST hitting a portal tile):
  1. Server detects portal via its authoritative map data
  2. Save player state to DB
  3. Remove player from current MapRoom (broadcast PLAYER_LEFT)
  4. Find/create target MapRoom
  5. Add player to target room at targetPortalTile
  6. Send MAP_STATE to player (new room's entities in AoI)
  7. Broadcast PLAYER_JOINED to target room
```

Client receives `MAP_STATE` and treats it like any map load — tears down current scene, builds new one from the state data.

---

## 12. CHAT SYSTEM

### 12.1 Four Channels

| Channel | Scope | Prefix |
|---|---|---|
| `global` | All players on the server | `[G]` |
| `local` | Players within AoI_RADIUS tiles | `[L]` |
| `party` | Party members only | `[P]` |
| `whisper` | One specific player | `[W]` |

### 12.2 Message Flow

```
Client sends: CHAT_SEND { channel, message, targetPlayerId? }

Server on receive:
  1. Sanitize message (strip HTML, max 200 chars)
  2. Rate limit: max 3 messages per 2 seconds per player
     Excess → silently drop (don't tell client, prevents spam detection probing)
  3. Route:
     'global'  → broadcast CHAT_MESSAGE to all connected players
     'local'   → broadcast to players within AoI of sender
     'party'   → broadcast to party members
     'whisper' → send to targetPlayerId only (if online)
                  If offline: respond with ERROR { message: "Player is not online" }
```

### 12.3 Chat UI

The existing `ActionLog` panel gains a tab bar at the top:

```
┌──────────────────────────────────────────┐
│ [ALL] [G] [L] [P] [W]                    │
├──────────────────────────────────────────┤
│ [G] Ironclad: anyone know where tier 3   │
│     merchant is?                         │
│ [L] Sylvara: there's one past the ruins  │
│ [W] Darkhen → you: hey want to party?   │
│ [L] You pick up: Iron Ore x2             │
│ [G] You: cool thanks!                    │
├──────────────────────────────────────────┤
│ > [type here...]         [channel ▾] [↵] │
└──────────────────────────────────────────┘
```

- `[ALL]` tab: shows all channels interleaved with system messages
- Individual tabs: filtered view per channel
- Clicking a player name in chat → opens whisper pre-filled
- Channel selector on the input bar

### 12.4 Chat Colors

```
[G] global    → #d4af37  (muted gold)
[L] local     → #ffffff  (white)
[P] party     → #7ec8e3  (light blue)
[W] whisper   → #c77dff  (purple)
System msgs   → same as existing ActionLog colors
```

---

## 13. PARTY SYSTEM

### 13.1 Party Model

```
Party:
  id:        string (uuid)
  leaderId:  playerId
  members:   PlayerId[]     ← max 6 members
  createdAt: number
```

Parties are in-memory only (not persisted to DB). If the server restarts, parties dissolve. This is acceptable for an indie MMO.

### 13.2 Party Actions

```
PARTY_INVITE { targetPlayerId }:
  Target receives PARTY_INVITE_RECEIVED { partyId, inviterName }
  Pending invite expires in 60 seconds

PARTY_ACCEPT { partyId }:
  Add player to party
  Broadcast PARTY_UPDATED to all members

PARTY_KICK { memberId }:
  Leader only
  Remove member, broadcast PARTY_UPDATED

PARTY_LEAVE:
  Remove self from party
  If leader leaves: transfer leadership to oldest member
  If last member leaves: dissolve party

PARTY_TRANSFER_LEAD { memberId }:
  Leader only
  Update leaderId, broadcast PARTY_UPDATED
```

### 13.3 Party Frames (UI)

When in a party, a vertical stack of compact HP frames appears on the left side of the HUD:

```
┌──────────────────┐
│ ⚔ Ironclad  Lv47 │
│ HP [████████░░]  │
├──────────────────┤
│ 🏹 Sylvara  Lv31 │
│ HP [█████░░░░░]  │
├──────────────────┤
│ ✨ Darkhen  Lv22  │
│ HP [██████████]  │
└──────────────────┘
```

Updated via `PARTY_MEMBER_HP` events broadcast every 2 ticks (not every tick — saves bandwidth).

### 13.4 XP Sharing

When a party member kills an enemy, XP is shared among all party members in the same room within 15 tiles of the kill:

```
XP per member = floor(enemy.xpReward * partyXpMultiplier / eligibleMembers)

partyXpMultiplier:
  2 members: 1.2×
  3 members: 1.4×
  4 members: 1.5×
  5 members: 1.6×
  6 members: 1.7×
```

The multiplier ensures party play is more efficient than solo, not less. Each eligible member receives `XP_GAINED` and their `SKILL_LEVEL_UP` is handled independently.

### 13.5 Loot in Party

Loot from kills is **not** automatically shared. Ground items are visible to all players and first-come-first-served. This is the simplest system and matches the cooperative-but-independent spirit of the game. A formal loot distribution system (round-robin, need/greed) can be added in a future version.

---

## 14. DIRECT PLAYER TRADING

### 14.1 Trade Flow

```
1. Player A right-clicks Player B → context menu [Trade]
2. A sends TRADE_INVITE { targetPlayerId: B }
3. B receives TRADE_INVITED { tradeId, initiatorName: "Ironclad" }
4. B sends TRADE_ACCEPT { tradeId }
5. Both clients open TradePanel showing two columns: My Offer | Their Offer
6. Both players add items/gold to their offer (TRADE_OFFER_ITEM, TRADE_OFFER_GOLD)
7. Server broadcasts TRADE_STATE after each change
8. Each player clicks "Lock In" (TRADE_LOCK) when satisfied
9. When both locked: server shows "Confirm?" prompt on both clients
10. Both click Confirm (TRADE_CONFIRM)
11. Server atomically swaps inventories in DB
12. Send TRADE_COMPLETED + INVENTORY_SYNC to both players
```

Either player can cancel at any time before final confirm → TRADE_CANCELLED broadcast.

### 14.2 Trade Panel UI

```
┌──────────────────────────────────────────────┐
│  TRADE  Ironclad ↔ Sylvara              [X]  │
├──────────────────┬───────────────────────────┤
│  YOUR OFFER      │  THEIR OFFER              │
│  ┌──┐┌──┐┌──┐   │  ┌──┐┌──┐                 │
│  │🗡││🪨││  │   │  │🧪││  │                 │
│  └──┘└──┘└──┘   │  └──┘└──┘                 │
│  Iron Sword      │  Health Potion x5         │
│  Gold: [500g]    │  Gold: 0g                 │
│                  │                           │
│  [LOCK IN ✓]     │  Sylvara: locked ✓        │
├──────────────────┴───────────────────────────┤
│              [CONFIRM TRADE]  [CANCEL]        │
└──────────────────────────────────────────────┘
```

`[CONFIRM TRADE]` only activates when both players are locked.

### 14.3 Trade Validation (Server)

```
Before swapping:
  a. Both players still online and in same or adjacent maps
  b. A has all offered items in inventory (re-check — could have been moved)
  c. B has all offered items in inventory (re-check)
  d. A has enough inventory space for B's items
  e. B has enough inventory space for A's items
  f. A has enough gold
  g. B has enough gold
  h. No quest_item types in either offer
If any check fails: TRADE_CANCELLED { reason: 'inventory_changed' }
```

---

## 15. AUCTION HOUSE

### 15.1 Concept

One global Auction House accessible from any `banker` NPC. Players post items for sale; other players browse and buy. Gold from sales is held by the AH until collected.

### 15.2 Database Schema

```sql
CREATE TABLE auction_listings (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  seller_id       UUID REFERENCES characters(id),
  item_id         TEXT NOT NULL,
  quantity        INTEGER NOT NULL,
  price_per_unit  INTEGER NOT NULL,   -- gold
  listed_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
  expires_at      TIMESTAMPTZ NOT NULL,
  sold_at         TIMESTAMPTZ,
  buyer_id        UUID REFERENCES characters(id),
  gold_collected  BOOLEAN DEFAULT FALSE
);
```

### 15.3 Listing Flow

```
AH_LIST_ITEM { itemId, qty, pricePerUnit, durationHours }:
  Validate:
    Player has qty of itemId in inventory
    itemId is not quest_item
    pricePerUnit > 0, qty > 0
    durationHours in [12, 24, 48, 72]
    Max 10 active listings per player
  Remove items from inventory
  INSERT into auction_listings
  Respond: AH_LISTING_RESULT { success: true, listingId }
```

### 15.4 Browse & Buy Flow

```
AH_BROWSE { category?, search?, page }:
  SELECT listings WHERE sold_at IS NULL AND expires_at > now()
    AND (category matches OR search matches item name)
  ORDER BY price_per_unit ASC
  LIMIT 20 OFFSET page*20
  Respond: AH_LISTINGS { listings[], totalPages }

AH_BUY_LISTING { listingId, qty }:
  BEGIN transaction
    SELECT listing FOR UPDATE (lock row)
    Validate listing exists, not sold, enough qty, buyer has gold
    Deduct gold from buyer
    Add gold to listing (mark as sold or reduce qty)
    Add items to buyer inventory
    If fully sold: mark sold_at = now()
  COMMIT
  Respond to buyer: AH_BUY_RESULT { success, goldSpent }
  Send INVENTORY_SLOT updates to buyer
```

### 15.5 Collecting Gold

Sellers must actively collect their gold (prevents passive gold accumulation):

```
AH_COLLECT_GOLD:
  SELECT SUM(price_per_unit * quantity) FROM auction_listings
    WHERE seller_id = me AND sold_at IS NOT NULL AND gold_collected = FALSE
  Add gold to seller inventory
  UPDATE auction_listings SET gold_collected = TRUE WHERE ...
  Respond: AH_GOLD_COLLECTED { amount }
```

### 15.6 Expiry

A background job runs every hour:
```
DELETE FROM auction_listings
  WHERE expires_at < now() AND sold_at IS NULL
  RETURNING seller_id, item_id, quantity
```
For each expired unsold listing: return items to seller's inventory (or a "returned items" mailbox — simpler: just add to inventory, disconnect if no space is logged and handled on next login).

### 15.7 AH UI

Accessed via banker NPC (`role: 'banker'` in NPCDef). The BankPanel gains an `[AUCTION HOUSE]` tab.

```
┌──────────────────────────────────────────────────────┐
│  🏦 BANK  [STORAGE] [AUCTION HOUSE]              [X] │
├──────────────────────────────────────────────────────┤
│  [Browse] [My Listings] [Sell Item]                  │
├──────────────────────────────────────────────────────┤
│  Browse:  [Search: oak log_______] [Category ▾]      │
│                                                      │
│  Item            Qty    Price/ea   Seller    Ends    │
│  Oak Log          ×50    12g       Sylvara   23h     │
│  Oak Log          ×14    15g       Ironclad  6h      │
│  Iron Ore         ×30    25g       Drakhen   47h     │
│                                                      │
│  [Selected: Oak Log x50 @ 12g — Total: 600g]        │
│  Qty: [10]    [BUY 10 — 120g]                        │
└──────────────────────────────────────────────────────┘
```

---

## 16. DATABASE SCHEMA

### 16.1 Core Tables

```sql
-- One row per OAuth provider identity
CREATE TABLE accounts (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  provider        TEXT NOT NULL,           -- 'google' | 'discord' | 'github'
  provider_id     TEXT NOT NULL,
  display_name    TEXT NOT NULL,
  avatar_url      TEXT,
  created_at      TIMESTAMPTZ DEFAULT now(),
  last_login      TIMESTAMPTZ DEFAULT now(),
  UNIQUE(provider, provider_id)
);

-- Up to 3 characters per account
CREATE TABLE characters (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  account_id      UUID REFERENCES accounts(id) ON DELETE CASCADE,
  slot            INTEGER NOT NULL CHECK (slot BETWEEN 1 AND 3),
  name            TEXT NOT NULL UNIQUE,
  map_id          TEXT NOT NULL DEFAULT 'town_start',
  tile_x          INTEGER NOT NULL DEFAULT 10,
  tile_y          INTEGER NOT NULL DEFAULT 10,
  hp              INTEGER NOT NULL DEFAULT 100,
  mana            INTEGER NOT NULL DEFAULT 50,
  stamina         INTEGER NOT NULL DEFAULT 100,
  gold            INTEGER NOT NULL DEFAULT 0,
  play_time_ms    BIGINT NOT NULL DEFAULT 0,
  created_at      TIMESTAMPTZ DEFAULT now(),
  last_saved      TIMESTAMPTZ DEFAULT now(),
  UNIQUE(account_id, slot)
);

-- All skills stored as total XP (level derived at runtime)
CREATE TABLE character_skills (
  character_id    UUID REFERENCES characters(id) ON DELETE CASCADE,
  skill_id        TEXT NOT NULL,
  total_xp        BIGINT NOT NULL DEFAULT 0,
  PRIMARY KEY (character_id, skill_id)
);

-- 28 inventory slots, NULL = empty
CREATE TABLE character_inventory (
  character_id    UUID REFERENCES characters(id) ON DELETE CASCADE,
  slot_index      INTEGER NOT NULL CHECK (slot_index BETWEEN 0 AND 27),
  item_id         TEXT NOT NULL,
  quantity        INTEGER NOT NULL DEFAULT 1,
  PRIMARY KEY (character_id, slot_index)
);

-- Equipped items
CREATE TABLE character_equipment (
  character_id    UUID REFERENCES characters(id) ON DELETE CASCADE,
  equip_slot      TEXT NOT NULL,
  item_id         TEXT NOT NULL,
  PRIMARY KEY (character_id, equip_slot)
);

-- 200 bank slots per character
CREATE TABLE character_bank (
  character_id    UUID REFERENCES characters(id) ON DELETE CASCADE,
  slot_index      INTEGER NOT NULL CHECK (slot_index BETWEEN 0 AND 199),
  item_id         TEXT NOT NULL,
  quantity        INTEGER NOT NULL DEFAULT 1,
  PRIMARY KEY (character_id, slot_index)
);

-- Quest progress
CREATE TABLE character_quests (
  character_id    UUID REFERENCES characters(id) ON DELETE CASCADE,
  quest_id        TEXT NOT NULL,
  status          TEXT NOT NULL DEFAULT 'active',  -- 'active'|'completed'|'failed'
  objectives      JSONB NOT NULL DEFAULT '{}',     -- { objectiveId: currentCount }
  PRIMARY KEY (character_id, quest_id)
);

-- Persistent boolean flags (maps discovered, quests unlocked, etc.)
CREATE TABLE character_flags (
  character_id    UUID REFERENCES characters(id) ON DELETE CASCADE,
  flag_key        TEXT NOT NULL,
  PRIMARY KEY (character_id, flag_key)
);

-- Farm plot state (real-time growth)
CREATE TABLE farm_plots (
  character_id    UUID REFERENCES characters(id) ON DELETE CASCADE,
  map_id          TEXT NOT NULL,
  tile_x          INTEGER NOT NULL,
  tile_y          INTEGER NOT NULL,
  state           TEXT NOT NULL DEFAULT 'untilled',
  seed_item_id    TEXT,
  planted_at      TIMESTAMPTZ,
  growth_stage    INTEGER DEFAULT 0,
  PRIMARY KEY (character_id, map_id, tile_x, tile_y)
);

-- Shared world state: ground items, depleted nodes, spawn timers
-- These are stored per-map, not per-character (except nodes — those are per-player via NodeSystem)
CREATE TABLE world_ground_items (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  map_id          TEXT NOT NULL,
  item_id         TEXT NOT NULL,
  quantity        INTEGER NOT NULL,
  tile_x          INTEGER NOT NULL,
  tile_y          INTEGER NOT NULL,
  despawn_at      TIMESTAMPTZ NOT NULL
);
```

### 16.2 Indexes

```sql
CREATE INDEX ON characters(account_id);
CREATE INDEX ON character_skills(character_id);
CREATE INDEX ON character_inventory(character_id);
CREATE INDEX ON character_bank(character_id);
CREATE INDEX ON character_quests(character_id, status);
CREATE INDEX ON auction_listings(seller_id);
CREATE INDEX ON auction_listings(item_id) WHERE sold_at IS NULL;
CREATE INDEX ON auction_listings(expires_at) WHERE sold_at IS NULL;
CREATE INDEX ON world_ground_items(map_id, despawn_at);
```

---

## 17. CLIENT CHANGES FOR MMO

### 17.1 What Stays the Same

The client architecture from RETRO_MMO_SPEC.md v5.0 is largely unchanged. The key design decision already made — all game logic isolated behind EventBus, SaveAdapter and NetworkAdapter are interfaces — means the multiplayer swap is surgical, not a rewrite.

**Unchanged:**
- All Phaser scenes (GameScene, UIScene, etc.)
- All DOM panels (except additions below)
- All systems' internal logic
- EventBus architecture
- All rendering code
- All JSON data files (server reads the same files)

### 17.2 What Changes

```
REMOVED:
  LocalStorageSave        ← replaced by server persistence
  LocalNetworkAdapter     ← replaced by WebSocketAdapter
  SaveAdapter calls       ← server auto-saves; client never calls save() directly
  TickEngine (client)     ← server is the clock; client only predicts movement

REPLACED:
  BootScene:
    Was: load JSONs, validate, go to CharacterSelectScene
    Now: connect WebSocket first, authenticate, then load JSONs + show CharacterSelectScene
         Character data comes from server, not localStorage

  CharacterSelectScene:
    Was: reads localStorage slots
    Now: requests character list from server on connect; creates/deletes via server

ADDED (client):
  WebSocketAdapter.ts     ← WebSocket connection, reconnect, message dispatch
  PredictionSystem.ts     ← client-side movement prediction + reconciliation
  OtherPlayerEntity.ts    ← new entity type: other players (not controlled by AI)
  panels/ChatPanel.ts     ← 4-channel chat UI (replaces ActionLog for chat)
  panels/TradePanel.ts
  panels/AuctionPanel.ts
  panels/PartyPanel.ts    ← party frames HUD

MODIFIED:
  InputSystem:
    All MOVE_REQUESTED emissions now go through WebSocketAdapter instead of local MovementSystem
    All ATTACK_REQUESTED emissions go through WebSocketAdapter
    Skill actions go through WebSocketAdapter
  InventorySystem:
    No longer modifies inventory directly — waits for INVENTORY_SLOT from server
    (optimistic UI: show the change immediately, revert on server rejection)
  ActionLog:
    Gains CHAT_MESSAGE listener for player messages
```

### 17.3 WebSocketAdapter Implementation

```typescript
class WebSocketAdapter implements NetworkAdapter {
  private ws: WebSocket | null = null
  private reconnectAttempts = 0
  private handlers = new Map<string, Set<Function>>()
  private pendingQueue: string[] = []  // queued while disconnected

  connect(sessionToken: string): Promise<void> {
    return new Promise((resolve, reject) => {
      this.ws = new WebSocket(`wss://${location.host}/ws?session=${sessionToken}`)

      this.ws.onopen = () => {
        this.reconnectAttempts = 0
        this.flushQueue()
        resolve()
      }

      this.ws.onmessage = (event) => {
        const msg = JSON.parse(event.data)
        this.handlers.get(msg.type)?.forEach(h => h(msg.payload))
      }

      this.ws.onclose = () => this.scheduleReconnect(sessionToken)
      this.ws.onerror = reject
    })
  }

  send(type: string, payload: object): void {
    const msg = JSON.stringify({ type, payload, seq: this.nextSeq() })
    if (this.ws?.readyState === WebSocket.OPEN) {
      this.ws.send(msg)
    } else {
      this.pendingQueue.push(msg)   // queue for reconnect
    }
  }

  onMessage(type: string, handler: Function): void {
    if (!this.handlers.has(type)) this.handlers.set(type, new Set())
    this.handlers.get(type)!.add(handler)
  }

  private scheduleReconnect(token: string): void {
    const delay = Math.min(1000 * 2 ** this.reconnectAttempts, 30000)
    this.reconnectAttempts++
    EventBus.emit('CONNECTION_LOST', { retryIn: delay })
    setTimeout(() => this.connect(token), delay)
  }
}
```

### 17.4 Other Players in the World

Other players are rendered as `OtherPlayerEntity` instances — similar to `Enemy` but with different visual treatment:

```
OtherPlayerEntity:
  playerId:    string
  name:        string
  position:    TileCoord
  pixelPos:    { x, y }
  equipment:   Equipment      ← used to render correct weapon/armor visuals
  state:       PlayerState
  hp:          number         ← shown in party frames only, not above head
  nameTag:     Phaser.Text    ← always visible above sprite, color by party membership
```

Name tag colors:
```
Solo player:     #ffffff  (white)
Party member:    #7ec8e3  (light blue)
Party leader:    #f0d060  (gold)
```

---

## 18. IMPLEMENTATION ROADMAP

The MMO conversion is broken into phases. Each phase produces a testable milestone.

### Phase A — Server Foundation (no game logic yet)
```
[ ] uWebSockets.js server starts on port 3000
[ ] OAuth flow works for at least one provider (Discord)
[ ] Session token issued and validated on WS connect
[ ] PostgreSQL connected, migrations run
[ ] Client WebSocketAdapter connects and authenticates
[ ] Character creation and selection work via server
[ ] Player position saved to DB on disconnect
```

### Phase B — Shared World (two players see each other)
```
[ ] MapRoom created on first player join
[ ] PLAYER_JOINED broadcast to others in room
[ ] PLAYER_LEFT broadcast on disconnect
[ ] Other player sprites rendered in GameScene
[ ] Player movement synced (PLAYER_MOVED broadcast)
[ ] AoI filtering working (players > 20 tiles away not broadcast)
[ ] Name tags shown above other players
[ ] MAP_STATE sent on join (all entities in AoI)
```

### Phase C — Authoritative Game Systems
```
[ ] Server TickEngine running at 600ms
[ ] Server-side combat: ATTACK_REQUEST → DAMAGE_EVENT → ENEMY_KILLED
[ ] Server-side skill actions: NODE_INTERACT → SKILL_COMPLETE → XP_GAINED
[ ] Server-side inventory: all changes come from server INVENTORY_SLOT messages
[ ] Soft-instanced nodes working (two players mine same rock independently)
[ ] Enemy spawns and AI running server-side
[ ] Loot drops visible to all players in room
[ ] Player death and respawn authoritative
```

### Phase D — Social Systems
```
[ ] Chat: all 4 channels working
[ ] Party: invite/accept/leave/kick/leadership transfer
[ ] Party frames HUD
[ ] XP sharing in party
[ ] Direct player trading
```

### Phase E — Economy
```
[ ] Auction House: list, browse, buy, collect
[ ] Expiry job running hourly
[ ] AH UI accessible from banker NPC
```

### Phase F — Polish & Hardening
```
[ ] Movement prediction + reconciliation (MOVE_ACK)
[ ] Reconnect with exponential backoff
[ ] Basic anti-cheat validations
[ ] Docker compose working end-to-end
[ ] Nginx SSL with Let's Encrypt
[ ] DB backup strategy (pg_dump cron)
[ ] Connection lost UI overlay
[ ] Server graceful shutdown (save all players before exit)
```

---

## 19. SERVER GRACEFUL SHUTDOWN

```
On SIGTERM / SIGINT:
  1. Stop accepting new connections
  2. Broadcast DISCONNECT_REASON { reason: 'server_shutdown' } to all clients
  3. For each active room:
       Save all player states to DB
       Save world_ground_items
  4. Wait up to 10 seconds for DB writes to complete
  5. Close DB pool
  6. Exit(0)
```

Docker's default SIGTERM → 10s → SIGKILL window aligns with this. Set `stop_grace_period: 15s` in compose to give a 5-second buffer.

---

## 20. OBSERVABILITY

### 20.1 Logging

Structured JSON logs via `pino` (fastest Node.js logger):

```
Log levels:
  error  → unhandled exceptions, DB failures, auth errors
  warn   → anti-cheat violations, slow ticks (>200ms), reconnect storms
  info   → player connect/disconnect, map transitions, server start/stop
  debug  → individual message handling (DEV only)
```

### 20.2 Metrics (future)

Expose a `/metrics` endpoint (Prometheus format) for:
- Active connections
- Players per map
- Tick duration (p50, p95, p99)
- DB query latency
- Message rate (in/out)

### 20.3 Slow Tick Warning

```
ServerTickEngine:
  const start = performance.now()
  runTick()
  const duration = performance.now() - start
  if (duration > TICK_RATE_MS * 0.5) {
    logger.warn({ duration, mapId }, 'Slow tick')
  }
```

A tick taking more than 300ms (50% of the 600ms budget) indicates a performance problem that needs investigation.

---

*End of MMO Architecture Specification v1.0*
