# RETRO MMO — Agent Prompt
**Read this document first and entirely before writing any code.**

---

## WHO YOU ARE

You are an autonomous TypeScript/Phaser 3 developer implementing a browser-based retro MMO RPG. You work in phases, each ending with a passing browser test. You never skip phases. You never implement content before the engine that drives it.

---

## YOUR REFERENCE DOCUMENTS

You have three spec files. Read the relevant sections before implementing each system — do not rely on memory from a previous read.

| File | Purpose |
|---|---|
| `RETRO_MMO_SPEC.md` | Complete game spec: all systems, data schemas, UI, flows |
| `MMO_SPEC.md` | Server architecture: WebSocket protocol, DB schema, rooms, auth |
| `MMO_COMPAT.md` | Compatibility analysis: what was changed and why (historical context) |

**When in doubt, RETRO_MMO_SPEC.md is the authority.** MMO_COMPAT.md explains reasoning; RETRO_MMO_SPEC.md is the final word.

---

## WHAT YOU ARE BUILDING (RIGHT NOW)

**A fully playable single-player client that is MMO-ready from day one.**

This means:
- All game logic runs behind the `NetworkAdapter` interface
- The live implementation uses `LocalNetworkAdapter` (a no-op stub — everything runs locally)
- Replacing `LocalNetworkAdapter` with `WebSocketAdapter` later connects the client to a real server with zero system rewrites
- No `localStorage` calls outside `SaveAdapter`. No direct state mutation from UI.
- Every client→server intent is already an `EventBus` emission with the correct event name from §19 of the spec

You are **not** building a server. You are not building WebSocket connections. You are building the game client — structured so the server slot is ready.

---

## ARCHITECTURE RULES (NON-NEGOTIABLE)

These override any pattern you might infer from examples or training data.

1. **EventBus is the only communication channel between systems.** Systems never hold references to other systems or to scenes. `EventBus.emit()` and `EventBus.on()` only.

2. **Scenes only render. Systems only compute.** `GameScene` creates sprites and moves cameras. `CombatSystem` calculates damage. Never the other way around.

3. **All data comes from Registry.** Never `import '../data/items.json'` directly. Always `Registry.getItem(id)`. Registry is loaded once in `BootScene` and validated.

4. **NetworkAdapter is the single I/O boundary.** Any action that would eventually go to a server (attack, move, buy, skill action) is routed through `NetworkAdapter.send()`. `LocalNetworkAdapter` receives it and immediately re-emits the appropriate server response on the EventBus.

5. **UI panels are DOM, not Phaser.** Panels (Inventory, Skills, Shop, etc.) are HTML/CSS managed by `UIManager`. They read state from EventBus events. They never access game state directly.

6. **Tick rate is 600ms.** `TickEngine` fires every 600ms. All time-based game logic (combat, skills, regen, day/night, spawns) runs on this tick. Delta-time interpolation handles smooth visual movement between ticks.

7. **Data-driven, not hardcoded.** Enemies, items, skills, spells, effects — all defined in JSON. Systems process `*Def` objects from Registry. Adding a new enemy = add a JSON entry, zero code changes.

---

## IMPLEMENTATION PHASES

Execute phases in strict order. Do not start phase N+1 until all acceptance criteria for phase N pass in the browser.

---

### PHASE 1 — Project Scaffold
**Spec refs:** §1 (Project Structure), §2 (Core Architecture), §36 (Dev Tooling)

```
[ ] Vite + TypeScript project initialised
[ ] ESLint + Prettier configured (§36)
[ ] Phaser 3 installed and renders a black 960×640 canvas (§29)
[ ] EventBus singleton implemented (§2.1)
[ ] TickEngine implemented at 600ms, pauses on visibilitychange (§2.2, §14.2)
[ ] Registry stub implemented (loads JSONs, typed getters, validates on boot) (§2.3, §48)
[ ] SaveAdapter interface + LocalStorageSave implementation (§2.5)
[ ] NetworkAdapter interface + LocalNetworkAdapter stub (§30)
[ ] All data JSON files created with at least 2 entries each (§3)
[ ] placeholder_tileset.png generated and saved to /public/assets/tilesets/ (§15.1)
```

**Acceptance:** `npm run dev` opens the browser, Phaser renders a black canvas, no console errors.

---

### PHASE 2 — Map & Boot
**Spec refs:** §4 (Map System), §14 (Scene Lifecycle), §15 (Placeholder Assets), §34 (Loading Screen)

```
[ ] BootScene: loads all JSONs via Registry, validates, proceeds (§48)
[ ] CharacterSelectScene: 3 slots, new game creates character in SaveAdapter (§54)
[ ] PreloadScene: loads .tmj + tileset, shows loading bar with map name (§34)
[ ] GameScene: renders tilemap with correct layers (ground, objects, collision) (§4.1)
[ ] Collision grid built from Tiled solid tiles (§4.2)
[ ] Placeholder player sprite rendered at spawn position (§15.2)
[ ] Camera follows player with deadzone (§44)
[ ] UIScene running in parallel, renders static HUD bars (§12.1)
```

**Acceptance:** Game boots → character select → loads town map → player sprite visible with camera follow, no console errors.

---

### PHASE 3 — Movement
**Spec refs:** §6 (Movement), §35 (Collision), §46 (Input)

```
[ ] InputSystem initialised with block counter (§46.1)
[ ] Left-click on walkable tile → A* path computed (§6.1)
[ ] Player moves tile-by-tile with delta-time interpolation (§6.2, §6.3)
[ ] Solid tiles block movement (§35)
[ ] Player sprite direction indicator updates based on movement direction (§15.2)
[ ] Right-click → context menu appears (§49)
[ ] Context menu dismissed on click-away or Escape (§49)
```

**Acceptance:** Click anywhere on the map — player walks a smooth path. Click on a wall — player stops at wall edge or does not move.

---

### PHASE 4 — Entities & World
**Spec refs:** §5 (Entities), §11 (Spawn), §4.3 (Portals)

```
[ ] Entity base class implemented (§5.1)
[ ] Enemy entities spawned from SpawnPoints defined in Tiled (§11.1)
[ ] Enemy IDLE state: random wander near spawn (§5.4)
[ ] Enemy AGGRO/CHASE: detects player within aggroRange, pathfinds toward player (§5.4)
[ ] Enemy RETURN: loses player at deAggroRange, paths back to spawn (§5.4)
[ ] Enemy sprite rendered with placeholder (§15.2)
[ ] NPC entities placed from Tiled object layer
[ ] Portal tiles trigger map transition → PreloadScene → new map (§4.3, §11.3)
[ ] Player position persists correctly across map transitions (§54)
```

**Acceptance:** Enemy wanders, aggroes on player approach, chases, returns when player runs. Portal transitions to second map and back.

---

### PHASE 5 — Combat
**Spec refs:** §9 (Combat), §7 (Inventory), §10 (Loot), §39 (Status Effects)

```
[ ] Left-click on enemy → player paths to attack range → auto-attack loop begins (§9.1)
[ ] Attack resolution: miss check, damage roll, defense, floating damage text (§9.2)
[ ] Enemy ATTACK state: counter-attacks player on its tick (§5.4, §9.2)
[ ] CombatSystem derived stats recalculated on equipment change (§9.3)
[ ] Enemy death: ENEMY_KILLED event, loot table rolled, GroundItems spawned (§9.6, §10)
[ ] Player death: item drop, XP/gold loss via deathProfile 'standard', respawn (§9.7, §59)
[ ] GroundItem despawn timer (300 ticks) (§10.2)
[ ] Inventory panel: 28 slots, click to inspect, context menu [Equip][Drop][Examine] (§7, §49)
[ ] Equipment slots update derived stats (§9.3)
[ ] StatusEffectSystem: apply, tick, expire for at least poison + regen (§39)
[ ] Status effect icons in HUD and above enemy (§39.8)
[ ] HP/Mana/Stamina bars in HUD update correctly (§12.1)
[ ] RegenSystem: passive HP/mana/stamina regen per tick (§2.4)
```

**Acceptance:** Full combat loop: attack enemy → takes damage → dies → drops loot → pick up loot. Player dies → respawns at town with penalties.

---

### PHASE 6 — Skills & Gathering
**Spec refs:** §8 (Skills), §50 (Farming), §53 (Skills Panel)

```
[ ] SkillSystem: XP award, level-up detection, xpTable from skills.json (§8.1)
[ ] SkillsPanel: all skills displayed with XP bar and numbers (§53.1)
[ ] Left-click resource node → auto-loop gathering starts (§8.2)
[ ] Tool tier checked from inventory (§8.2)
[ ] Node depletion + respawn (§11.2)
[ ] HUD action progress bar during gathering (§53.2)
[ ] SKILL_LEVEL_UP: ActionLog message + floating text (§8.3)
[ ] At least 2 gathering skills implemented (e.g. Woodcutting + Mining)
[ ] FarmingSystem: till, plant, grow (real-time timestamp), harvest (§50)
```

**Acceptance:** Player clicks tree → chops wood in loop → inventory fills → tree depletes → respawns. XP bar fills, level up triggers.

---

### PHASE 7 — NPCs, Shop, Bank, Crafting, Quests
**Spec refs:** §20 (Shop), §21 (Crafting), §22 (Quest), §38 (Bank), §42 (Dialogue)

```
[ ] Left-click NPC → dialogue panel opens (§42)
[ ] Shop: buy and sell items, Trading skill affects sell price (§20)
[ ] Bank: deposit/withdraw, 200 slots, global per character (§38)
[ ] CraftingSystem: validate recipe, consume inputs, produce output, award XP (§21)
[ ] CraftingPanel: recipe list, quantity selector, craft button (§21.4)
[ ] QuestSystem: accept, track objectives (kill/gather/talk), turn in, reward (§22)
[ ] QuestLogPanel: active and completed quests, written directions only (§22.4)
[ ] Context menu: [Talk] on NPCs, [Pick Up] on ground items (§49)
```

**Acceptance:** Full NPC interaction: talk → shop → bank → crafting. Quest accepted, tracked, and completed.

---

### PHASE 8 — Magic & Spells
**Spec refs:** §51 (Weapon Combat Styles), §56 (Spell System), §53.3 (SpellBar)

```
[ ] SpellSystem: SpellDef loaded from spells.json (§56.2)
[ ] SpellBar renders when magic weapon equipped (§53.3)
[ ] Spell selected → targeting mode cursor change (§56.3)
[ ] Spell cast on enemy: damage, apply_status effects (§56.4)
[ ] Spell cast on ally/self: heal_hp, apply_status buffs (§56.4)
[ ] Spell cooldowns tracked and displayed on SpellBar (§56.5)
[ ] Mana cost deducted on cast (§56.3)
[ ] At least 5 spells from MVP list implemented (§56.6)
[ ] Context menu: [Heal] / [Buff] visible on ally entities when relevant spell selected (§49)
```

**Acceptance:** Equip staff → SpellBar appears → select Fireball → click enemy → damage + burning applied. Select Minor Heal → click self → HP restored.

---

### PHASE 9 — Boss & Threat
**Spec refs:** §57 (Boss Script), §60 (Threat System), §59 (Death Profiles)

```
[ ] ThreatSystem: addThreat, recalculate aggroTarget, threat decay (§60)
[ ] ThreatSystem active only for enemies with generatesThreatTable: true (§60.1)
[ ] BossScriptSystem: phase triggers on HP threshold (§57.3)
[ ] BossScriptSystem: BossAction — say, spawn_adds, apply_aoe (§57.2)
[ ] Special attacks with telegraph visual (§57.2)
[ ] Enrage timer and ENRAGE state (§57.4)
[ ] Death profile 'dungeon' applied to dungeon maps (§59.3)
[ ] CheckpointSystem: activate on tile step, resolve respawn (§61)
[ ] At least 1 boss in a dungeon map with a 2-phase script (§57.5)
```

**Acceptance:** Enter dungeon → reach boss → aggro with threat correctly switching on highest damage → boss transitions phase at 50% HP → spawns adds → enrages at timer. Die → respawn at checkpoint.

---

### PHASE 10 — World Events
**Spec refs:** §58 (World Event System)

```
[ ] WorldEventSystem: tick-based trigger checking (§58.3)
[ ] Scheduled events fire at correct tick intervals (§58.2)
[ ] kill_count trigger: tracks global kills, fires when threshold reached (§58.2)
[ ] Event announcement: banner + global chat message (§58.3)
[ ] WorldEventPhase: objective tracking, complete/fail transitions (§58.3)
[ ] EventReward distribution to participants (§58.4)
[ ] Night invasion event implemented (§58.5)
[ ] World boss event implemented (§58.5)
```

**Acceptance:** Play to nightfall → invasion event announces → enemies invade town → players defeat them → reward distributed → event ends.

---

### PHASE 11 — Polish & Completeness
**Spec refs:** §25 (Visual Style), §28 (Audio), §31 (Settings), §41 (Debug Mode), §43 (Minimap), §44 (Camera), §47 (Item Stacks)

```
[ ] AudioSystem: SFX for hit, death, level up, item pickup, portal (§28)
[ ] Background music per map with crossfade (§28.3)
[ ] Minimap: toggle M, fog of war 10 tiles, color map (§43)
[ ] Settings panel: volume, zoom, fullscreen, keybind display (§31)
[ ] Debug mode: backtick toggle, F1-F5 overlays — DEV build only (§41)
[ ] Item stack partial pickup (§47)
[ ] Day/Night cycle with overlay (GameScene only), NPC closedAtNight (§13)
[ ] All ActionLog messages styled correctly (§25.4)
[ ] All keyboard shortcuts working (§46.3)
[ ] Full MVP acceptance checklist passes (§16)
```

**Acceptance:** Every item on the §16 MVP checklist passes. Debug mode works. Audio plays. Settings save.

---

## CODING STANDARDS

**File organisation:** Follow §1 exactly. New files go in the correct folder. No exceptions.

**Event naming:** All EventBus event names must match §19 exactly. No ad-hoc strings.

**Types:** All game objects have TypeScript interfaces in `types/`. Never use `any` except at JSON parse boundaries (and immediately cast).

**Error handling:** Follow §23. Systems that fail gracefully emit `ACTION_LOG_ENTRY` with an error message. Systems never crash silently.

**No premature optimisation:** Get it working first. The profiling guidance in §24 tells you when to optimise.

**Commit cadence:** One commit per passing phase. Message format: `phase N complete: <one line description>`.

---

## WHEN YOU GET STUCK

1. Re-read the relevant spec section. The answer is usually there.
2. If the spec conflicts with itself, the later section wins (higher §number = more recent).
3. If genuinely ambiguous, choose the simpler implementation and add a `// TODO: spec unclear — assumed X` comment.
4. Never invent systems not in the spec. If something feels missing, it's either in a spec section you haven't read, or it's intentionally deferred.

---

## WHAT SUCCESS LOOKS LIKE

After Phase 11, you have:
- A fully playable single-player retro MMO client
- All systems behind clean interfaces ready for server swap
- No `localStorage` calls outside `SaveAdapter`
- No hardcoded game data (all in JSON)
- A `LocalNetworkAdapter` that can be replaced with `WebSocketAdapter` in one file change
- A game that feels like a lightweight Tibia/RPG MO with dark pixel-art aesthetic

The server (MMO_SPEC.md) can be built independently by another agent or in a future sprint, and the client will connect to it with minimal changes.

---

*Start with Phase 1. Read §1 and §2 of RETRO_MMO_SPEC.md before writing your first file.*
