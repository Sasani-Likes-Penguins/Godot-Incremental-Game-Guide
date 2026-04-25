# Complete Guide: Building a Melvor Idle-Style Game in Godot 4

Who this is for: A developer with zero Godot experience who wants to build a deep,
Melvor Idle-style incremental RPG with skills, mastery, combat, crafting, idle mechanics,
custom UI, and original art.

Engine: Godot 4.6.2 (latest stable)
Language: GDScript (beginner-friendly, Python-like)
Reference game: Melvor Idle (depth and complexity)

---

## Table of Contents

1. [Why Godot?](#1-why-godot)
2. [Installing Godot and Setting Up a Project](#2-installing-godot)
3. [Understanding Incremental Games](#3-understanding-incremental-games)
4. [What Makes Melvor Idle Special](#4-melvor-idle-analysis)
5. [Game Architecture](#5-architecture)
6. [Skills and Progression Systems](#6-skills-and-progression)
7. [Combat System](#7-combat)
8. [Crafting and Resources](#8-crafting-and-resources)
9. [Building the UI](#9-building-the-ui)
10. [Idle Mechanics and Offline Progress](#10-idle-and-offline)
11. [GitHub Setup and Workflow](#11-github)
12. [Creating Art with Affinity Designer 2 and Photo 2](#12-art)
13. [First Milestone: A Working Prototype](#13-first-milestone)
14. [What to Build Next](#14-what-next)

---

## 1. Why Godot?

Godot 4 is free, open-source, and MIT-licensed. There are no royalties, no subscription
fees, and no per-seat costs. Its node-based system and GDScript language are among the most
beginner-friendly in any game engine.

GDScript is Python-like. Many developers report going from zero to a working prototype in
a single weekend. Godot 4.6.2, the current stable release, includes Jolt Physics as default
and significant UI improvements over earlier 4.x versions. ⁽[²](citations.md#2)⁾

**Full reference:** [01: Godot Basics](reference/01-godot-basics.md)

---

## 2. Installing Godot and Setting Up a Project

### Install (5 minutes)

1. Go to [godotengine.org/download](https://godotengine.org/download/)
2. Download **Godot Engine Standard** (not .NET) for the target OS ⁽[¹](citations.md#1)⁾
3. Extract the ZIP; it is a single executable, no installer needed
4. Run it

### Create a Project

1. Click **New Project**
2. Name: `MyIdleGame`
3. Create a new folder for it
4. Click **Create and Edit**

### The Editor at a Glance

```
Scene Panel (left)    -- the node tree for the current scene
Viewport (center)     -- visual scene editor
Inspector (right)     -- properties of the selected node
FileSystem (bottom-left) -- project files
Output (bottom)       -- print statements and errors
```

### GDScript in 2 Minutes

```gdscript
extends Node                     # every script starts with this

var player_name = "Hero"         # variable
const MAX_LEVEL = 99             # constant (never changes)

func _ready():                   # runs once at start
    print("Hello ", player_name)

func _process(delta):            # runs every frame
    pass                         # do nothing (for now)

func add_xp(amount: int) -> void:  # custom function
    print("Gained ", amount, " XP")
```

**Full reference:** [01: Godot Basics](reference/01-godot-basics.md)

---

## 3. Understanding Incremental Games

An incremental game is built on one insight: the loop. A player takes an action, receives
a reward, spends the reward to act faster, and repeats. ⁽[¹⁵](citations.md#15)⁾

For a Melvor-style game, multiple interlocking loops are needed: ⁽[¹⁷](citations.md#17)⁾

- Woodcutting produces Logs, used for Firemaking XP or sold for gold
- Mining produces Ore, used in Smithing to create equipment for Combat
- Combat requires Cooking output (food for Auto Eat), which requires Fishing
- Every skill feeds into every other skill

**Idle vs Active:** Active play should be more efficient than idle play, but idle play
should still feel meaningful. If progress only happens when the player is at the screen,
burnout follows. If idle play gives identical results to active play, active play loses
purpose. ⁽[¹⁶](citations.md#16)⁾

**Offline progress:** Save a timestamp when the player leaves. On return, simulate
everything that would have happened. Show a summary. Make the player feel they accomplished
something even while away. ⁽[⁴⁰](citations.md#40)⁾

**Full reference:** [02: Incremental Design](reference/02-incremental-design.md)

---

## 4. What Makes Melvor Idle Special

Melvor Idle is an idle RPG inspired by RuneScape. Its depth comes from three design choices.

### Two Progression Tracks Per Skill

Every non-combat skill has skill XP (raises skill level, unlocks new content) AND per-item
mastery (raises mastery on specific items, gives bonuses for that item). ⁽[²³](citations.md#23)⁾

This means a player can reach level 99 Woodcutting and still have meaningful progression
by raising mastery from 1 to 99 on every tree type.

### Skills Are Interconnected

Nothing stands alone. Fishing provides raw food. Cooking processes it into combat food.
Combat provides gold. Gold buys equipment from the Shop. Better equipment makes Combat
faster, which generates more gold for everything else. Cut any link and the game becomes
shallower.

### Combat Is the Final Destination

"Progression in Melvor Idle primarily revolves around combat; while there is of course
progression in all of the non-combat skills, that progression all serves to make you
better at combat." ⁽[²⁵](citations.md#25)⁾

This gives the game a spine. Every non-combat skill exists to make combat more effective.

**Full reference:** [03: Melvor Analysis](reference/03-melvor-analysis.md)

---

## 5. Game Architecture

A Melvor-style game has many systems that must communicate. Without a clear structure,
the code becomes unmaintainable. The recommended pattern uses one autoload as a central
service registry. ⁽[³⁰](citations.md#30)⁾

### The Service Layer

```gdscript
# Services.gd (add as autoload in Project Settings)
extends Node

var skills: SkillService
var inventory: InventoryService
var combat: CombatService
var crafting: CraftingService
var save: SaveService
var events: EventBus

func _ready() -> void:
    events = EventBus.new()
    skills = SkillService.new()
    inventory = InventoryService.new()
    crafting = CraftingService.new()
    combat = CombatService.new()
    save = SaveService.new()
    save.load_game()
```

Any script anywhere uses: `Services.skills.add_xp("woodcutting", 25)`

### The EventBus

Instead of UI directly calling game logic, all communication flows through a central
signal hub. Game logic emits signals. UI listens to signals. Neither knows about the
other directly.

```gdscript
# EventBus.gd
class_name EventBus
extends RefCounted

signal skill_xp_gained(skill_id: String, amount: float, new_total: float)
signal skill_level_up(skill_id: String, new_level: int)
signal item_added(item_id: String, quantity: int)
signal enemy_defeated(enemy_id: String, loot: Dictionary)
signal offline_progress_calculated(elapsed_seconds: float, summary: Dictionary)
```

### Resource Files for Game Data

All item, skill, and enemy definitions live as `.tres` Resource files:

```gdscript
# ItemData.gd
class_name ItemData
extends Resource

@export var resource_id: String = ""
@export var display_name: String = ""
@export var icon: Texture2D
@export var stack_size: int = 999
@export var sell_value: int = 0
```

**Full reference:** [04: Architecture](reference/04-architecture.md)

---

## 6. Skills and Progression Systems

### The XP Table

Use a RuneScape-style XP table. It creates the right pacing: fast early levels, a steep
wall at 90+, and maximum satisfaction when level 99 is reached. ⁽[³³](citations.md#33)⁾

```gdscript
# XPSystem.gd -- static utility
class_name XPSystem

static var _xp_table: Array = []

static func _ensure_table() -> void:
    if _xp_table.size() > 0:
        return
    _xp_table.resize(120)
    _xp_table[0] = 0
    var running: float = 0.0
    for n in range(1, 120):
        running += floor(n + 300.0 * pow(2.0, float(n) / 7.0))
        _xp_table[n] = int(floor(running / 4.0))

static func xp_to_reach_level(level: int) -> int:
    _ensure_table()
    return _xp_table[clamp(level, 1, 120) - 1]

static func level_from_xp(total_xp: float) -> int:
    _ensure_table()
    for lvl in range(119, 0, -1):
        if total_xp >= _xp_table[lvl]:
            return lvl + 1
    return 1
```

### Gathering Skill Loop

```gdscript
# Core of any gathering skill:
func tick(delta: float) -> void:
    if not is_active:
        return
    action_timer -= delta
    if action_timer <= 0.0:
        _complete_action()    # roll loot, grant XP, grant mastery XP
        action_timer = _get_action_time()  # mastery reduces this
```

### Starting Skill Set (8 skills for version 1.0)

1. Woodcutting: logs (for Firemaking)
2. Mining: ores (for Smithing)
3. Fishing: raw fish (for Cooking)
4. Cooking: cooked food (essential for Combat)
5. Smithing: equipment (ore to bar to weapon or armor)
6. Firemaking: burn logs for XP and bonuses
7. Crafting: jewelry and leather armor
8. Combat: fight monsters, get gold, level Attack, Strength, Defence, and HP

**Full reference:** [05: Skills and Progression](reference/05-skills-progression.md)

---

## 7. Combat System

### Tick-Based Auto-Combat

Combat runs on a 0.6-second tick. ⁽[²⁴](citations.md#24)⁾ Both player and enemy have attack bars
that fill up over time. When full: attack, deal damage, empty bar, repeat.

```gdscript
const COMBAT_TICK: float = 0.6

func _run_combat_tick() -> void:
    player_attack_bar += COMBAT_TICK / player_attack_speed
    enemy_attack_bar  += COMBAT_TICK / enemy_attack_speed

    if player_attack_bar >= 1.0:
        player_attack_bar = 0.0
        _player_attack()

    if enemy_attack_bar >= 1.0:
        enemy_attack_bar = 0.0
        _enemy_attack()

    _check_auto_eat()  # heal from food if HP drops below threshold
```

### Damage Formula

```
accuracy = attack_level + weapon_attack_bonus
max_hit  = strength_level + weapon_strength_bonus (scaled)
hit_chance = accuracy vs enemy_defence (RuneScape-style formula)
damage = random(0, max_hit) * hit_chance check * damage_reduction
```

### Equipment

Equipment carries stat bonuses (attack, strength, defence, damage reduction) and requires
minimum skill levels. Items are equipped via `Services.equipment.equip("iron_sword")`.

### Auto Eat

When player HP drops below a threshold (default 40%), the system automatically eats food
from a designated food slot. This is what makes combat idleable: set it up correctly and
leave it running.

### Dungeons

A dungeon is a fixed sequence of enemies followed by a boss. Food and equipment cannot
be changed mid-dungeon. Completion rewards guaranteed items.

**Full reference:** [06: Combat](reference/06-combat.md)

---

## 8. Crafting and Resources

### Resource Chains

No item goes from raw resource to finished product in one step:

```
Copper Ore + Tin Ore -> Bronze Bar -> Bronze Sword (Smithing level 1)
Iron Ore             -> Iron Bar   -> Iron Sword   (Smithing level 15)
Oak Logs             -> Arrow Shafts -> Oak Arrows (Fletching levels 20 and 25)
```

Every step requires a different skill level, creating interdependency.

### Recipe Data

```gdscript
class_name RecipeData
extends Resource

@export var resource_id: String = ""
@export var skill_id: String = ""
@export var required_level: int = 1
@export var ingredients: Dictionary = {}  # { "copper_ore": 1, "tin_ore": 1 }
@export var output_item_id: String = ""
@export var output_quantity: int = 1
@export var base_craft_time: float = 2.0
@export var xp_per_craft: float = 12.5
```

### Crafting Queue

Players can queue up to 100 crafts. The game automatically consumes ingredients and
produces output until the queue is empty or ingredients run out.

**Full reference:** [07: Crafting and Resources](reference/07-crafting-resources.md)

---

## 9. Building the UI

### Layout: TabContainer

The entire game UI is one `TabContainer` with 5-6 tabs:
Skills, Combat, Crafting, Bank, Shop, Settings ⁽[³⁸](citations.md#38)⁾

### Custom Theme

Create one `.theme` file with `StyleBoxFlat` resources for all buttons, panels,
and progress bars. Apply to the root Control node and everything inherits it. ⁽[³⁶](citations.md#36)⁾

```gdscript
var panel_bg = StyleBoxFlat.new()
panel_bg.bg_color = Color(0.12, 0.14, 0.18)   # dark navy
panel_bg.corner_radius_top_left = 6
panel_bg.border_color = Color(0.3, 0.35, 0.45)
theme.set_stylebox("panel", "Panel", panel_bg)
```

### Number Formatting

Large numbers must always be formatted for readability: ⁽[¹⁶](citations.md#16)⁾

```gdscript
static func format(value: float) -> String:
    if value >= 1_000_000.0:
        return "%.2fM" % (value / 1_000_000.0)
    elif value >= 10_000.0:
        return "%.1fK" % (value / 1_000.0)
    else:
        return str(int(value))
# 1234567 -> "1.23M"    42500 -> "42.5K"    999 -> "999"
```

### Live Updates via EventBus

UI never polls game state. It connects to signals and updates only when events occur:

```gdscript
func _ready() -> void:
    Services.events.skill_xp_gained.connect(_on_xp_gained)
    Services.events.skill_level_up.connect(_on_level_up)
```

**Full reference:** [08: UI/UX](reference/08-ui-ux.md)

---

## 10. Idle Mechanics and Offline Progress

### The Tick Engine

```gdscript
# Main scene _process drives everything:
func _process(delta: float) -> void:
    Services.skills.tick(delta)    # gathering skill timers
    Services.crafting.tick(delta)  # artisan skill timers
    Services.combat.tick(delta)    # combat tick
    _autosave_timer += delta
    if _autosave_timer >= 30.0:
        _autosave_timer = 0.0
        Services.save.save_game()
```

### Offline Progress

```gdscript
# On game load:
var elapsed = Time.get_unix_time_from_system() - last_save_timestamp
elapsed = min(elapsed, 86400.0)  # 24-hour cap

if elapsed > 5.0:
    # Simulate all active skills for elapsed time
    # Show welcome-back summary screen
```

The formula: ⁽[⁴⁰](citations.md#40)⁾

```
offline_gains = floor(elapsed / action_time) * rate_per_action
```

**Full reference:** [09: Idle Mechanics](reference/09-idle-mechanics.md)

---

## 11. GitHub Setup and Workflow

### `.gitignore` for Godot

```
.godot/
.import/
export.cfg
export_presets.cfg
*.translation
.DS_Store
Thumbs.db
```

### Daily Workflow

```bash
git add .
git commit -m "feat: add woodcutting skill with oak trees"
git push
```

Keep commits small and messages descriptive. One feature per commit. ⁽[⁴³](citations.md#43)⁾

**Full reference:** [10: GitHub Workflow](reference/10-github-workflow.md)

---

## 12. Creating Art with Affinity Designer 2 and Photo 2

### Icons (Affinity Designer 2)

- Document size: 64x64 px, transparent background ⁽[⁴⁶](citations.md#46)⁾
- Enable: Snap to Pixels and Pixel Preview (View menu)
- Method: combine geometric shapes using Boolean operations (Add, Subtract, Intersect)
- Color strategy: Global Colors for the palette; change once and it updates everywhere ⁽[⁴⁹](citations.md#49)⁾
- Export: Export Persona, slice each icon, PNG format

### Shape Assembly: Axe Icon

1. Rectangle, then drag nodes into a trapezoid shape for the blade
2. Rotate rectangle 20 degrees for the handle
3. Subtract a triangle from the blade edge for a cutting notch
4. Apply linear gradient to blade (dark, light, dark = steel)
5. Apply brown fill to handle
6. Add 1px dark stroke outline to everything

### Backgrounds (Affinity Photo 2)

1. Find a free stock photo (pexels.com, unsplash.com) ⁽[⁴⁸](citations.md#48)⁾
2. Open in Affinity Photo 2
3. Add HSL adjustment layer and reduce saturation to -40
4. Add Curves layer to shift color channels toward the game's palette
5. Add vignette (black layer with mask and Gaussian blur)
6. Export as PNG 1920x1080

### Free Resources for Non-Artists

- **game-icons.net:** 4,000+ SVG game icons (CC BY 3.0)
- **kenney.nl:** complete icon and UI packs (CC0, completely free)
- **pexels.com:** stock photos for backgrounds (free)

**Full reference:** [11: Graphics (Affinity)](reference/11-graphics-affinity.md)

---

## 13. First Milestone: A Working Prototype

Build in this order. Each step teaches something needed for the next.

### Milestone 1: One Working Skill (Weeks 1-2)

Goal: Woodcutting that works end-to-end.

1. Set up project folder structure (scenes/, autoloads/, data/, assets/)
2. Create `Services.gd` and `EventBus.gd` as autoloads
3. Create `SkillService.gd` with add_xp() and get_level()
4. Create `InventoryService.gd` with add_item() and has_item()
5. Create `ItemData.tres` for "Logs" and "Oak Logs"
6. Create `ActionData.tres` for "Chop Tree" and "Chop Oak Tree"
7. Create `GatheringSkill.gd` with tick(), start(), stop()
8. Build a minimal UI: one Button (start/stop), one Label (XP), one ProgressBar
9. Wire button to Services.skills; listen to EventBus for updates

Checkpoint: A functional woodcutting skill that gains XP, levels up, produces logs,
and updates the UI in real time.

### Milestone 2: Save and Load, Second Skill (Weeks 2-3)

1. Implement `SaveService` with save_game() and load_game()
2. Add Unix timestamp to save data
3. Add Mining as a second skill (same code structure, different data)
4. Add `SkillPanel` scene that displays level and XP bar
5. Instance two SkillPanels in a VBoxContainer

Checkpoint: Save, close, reopen. Levels and XP are restored correctly.

### Milestone 3: Crafting, First Combat (Weeks 3-4)

1. Add Smithing (artisan; consumes input, produces output)
2. Add `CraftingService` with start_craft(), queue, and output
3. Add a simple enemy (Goblin: 50 HP, low damage)
4. Add auto-combat that fights the goblin, grants XP, drops gold
5. Connect Cooking output (food) to Auto Eat in combat

Checkpoint: Mine ore, smelt bars, craft a weapon, equip it, fight goblins with
Auto Eat keeping the character alive.

### Milestone 4: Offline Progress, Visual Polish (Weeks 4-5)

1. Implement offline simulation for all active skills
2. Add `OfflineSummaryScreen` that shows on game load
3. Add floating "+XP" popups on skill actions
4. Apply `NumberFormatter` to all labels
5. Create the first icon set in Affinity Designer 2

Checkpoint: Leave the game for an hour, return, and see a summary of everything earned.

---

## 14. What to Build Next

Once the core loop is working, depth comes from adding layers to each system.

### More Skills

- Fishing plus Cooking dependency
- Firemaking (simple; burns logs for XP)
- Thieving (alternative gold income)
- Farming (passive, uses a separate timer per plot)

### Combat Depth

- Ranged and Magic combat styles
- Multiple enemy areas with increasing difficulty
- First dungeon (3 enemies plus a boss)
- Slayer tasks (targeted enemy kills for bonus XP)

### Mastery System

- Per-item mastery XP in all gathering skills
- Mastery bonuses (reduced action time, increased yield)
- Mastery pool checkpoints with skill-wide bonuses

### Quality of Life

- Completion log (track every item collected, every action mastered)
- Achievements system
- Settings (offline cap toggle, auto-save interval)

### Prestige (Advanced)

- Reset skill levels in exchange for permanent multiplier bonuses
- Adds significant long-term replayability

---

## References

[1] godotengine.org/download
[2] github.com/godotengine/godot/releases
[15] en.wikipedia.org/wiki/Incremental_game
[16] apptrove.com/how-to-make-an-idle-game
[17] medium.com/tindalos-games/idle-vs-incremental-vs-tycoon
[23] wiki.melvoridle.com/w/Mastery
[24] wiki.melvoridle.com/w/Combat
[25] wiki.melvoridle.com/w/Combat_Guide
[30] manuelsanchezdev.com/blog/godot-singletons-to-service-architecture
[33] davideaversa.it/blog/gamedesign-math-rpg-level-based-progression
[36] artofstyleframe.com/blog/godot-game-art-visual-design-guide
[38] school.gdquest.com/courses all_the_containers
[40] edvins.io/rebuilding-the-welcome-back-mechanic-from-idle-games
[43] anchorpoint.app/blog/git-version-control-for-godot
[46] design.tutsplus.com/tutorials/how-to-create-an-icon-in-affinity-designer
[48] design.tutsplus.com/tutorials/affinity-photo-for-beginners
[49] pixelbuddha.net/journal/tutorials/icon-set-in-affinity-designer

All sources with full details in [docs/citations.md](citations.md)

---

Guide version 1.0.1 -- April 2026
See [CHANGELOG.md](../CHANGELOG.md) for revision history.
