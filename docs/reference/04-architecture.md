# Reference 04: Godot Architecture for a Large Incremental Game

Covers: Autoloads, the Service Layer pattern, signals, Resources as data, the EventBus,
scene structure, and keeping code maintainable as the game grows.

---

## 4.1 The Architecture Challenge

A Melvor-style idle RPG has dozens of systems that all need to communicate:

- Combat needs to know the Cooking skill level (for Auto Eat healing)
- The UI needs to update whenever any skill's XP changes
- The save system needs to serialize every system's state

Without a clear architecture, the code becomes a tangle where everything calls
everything and one change breaks something unexpected. This is the classic
"God Object" problem. ⁽[³¹](citations.md#31)⁾

---

## 4.2 The Service Layer Pattern

Inspired by enterprise software patterns and adapted for Godot ⁽[³⁰](citations.md#30)⁾, the Service Layer
uses a single Autoload entry point that owns all game systems as plain class instances:

```gdscript
# Services.gd -- the one autoload in the game
# Add this as an autoload in Project Settings with the name "Services"
extends Node

# Each system is a "service" -- a plain GDScript class (not a Node)
# They are created once and live here for the entire session
var skills: SkillService
var inventory: InventoryService
var combat: CombatService
var crafting: CraftingService
var save: SaveService
var events: EventBus

func _ready() -> void:
    # Create all services in dependency order
    # EventBus first -- everything else may emit signals
    events = EventBus.new()

    # Then data and state services
    skills = SkillService.new()
    inventory = InventoryService.new()
    crafting = CraftingService.new()
    combat = CombatService.new()

    # Save last -- it needs all others to exist first
    save = SaveService.new()

    # Load saved game if it exists
    save.load_game()

    print("All services initialized.")
```

Any script anywhere in the project can now access systems cleanly:

```gdscript
# From any script in the project:
Services.skills.add_xp("woodcutting", 25)
Services.inventory.add_item("logs", 1)
Services.combat.start_fight("goblin")
```

Advantages of this pattern over 12 separate autoloads ⁽[³⁰](citations.md#30)⁾:

- No circular dependency problems at startup
- Initialization order is explicit and predictable
- Services can reference each other cleanly via `Services.xxx`
- Any single service is simpler to test in isolation

---

## 4.3 The EventBus

The **EventBus** is a central signal hub. ⁽[³⁰](citations.md#30)⁾ Instead of UI directly referencing
game logic and vice versa, everything communicates through the bus:

```gdscript
# EventBus.gd -- define all game-wide signals here
class_name EventBus
extends RefCounted  # Not a Node; does not need the scene tree

# --- SKILL SIGNALS ---
signal skill_xp_gained(skill_id: String, amount: float, new_total: float)
signal skill_level_up(skill_id: String, new_level: int)
signal mastery_xp_gained(skill_id: String, item_id: String, amount: float)
signal mastery_level_up(skill_id: String, item_id: String, new_level: int)

# --- INVENTORY SIGNALS ---
signal item_added(item_id: String, quantity: int)
signal item_removed(item_id: String, quantity: int)
signal bank_full()

# --- COMBAT SIGNALS ---
signal combat_started(enemy_id: String)
signal combat_tick(player_attack: int, enemy_attack: int, player_hp: int, enemy_hp: int)
signal player_attacked(damage: int, new_hp: int)
signal enemy_defeated(enemy_id: String, loot: Dictionary)
signal player_died()
signal dungeon_cleared(dungeon_id: String, rewards: Dictionary)

# --- CRAFTING SIGNALS ---
signal craft_completed(recipe_id: String, quantity: int)
signal craft_failed(recipe_id: String, reason: String)

# --- GAME STATE SIGNALS ---
signal game_saved()
signal game_loaded()
signal offline_progress_calculated(elapsed_seconds: float, summary: Dictionary)

# --- UI SIGNALS (from UI to game logic) ---
signal skill_action_selected(skill_id: String, action_id: String)
signal combat_action_selected(area_id: String)
signal craft_requested(recipe_id: String)
signal stop_action_requested()
```

Emitting an event from game logic:

```gdscript
# Inside SkillService.gd
func add_xp(skill_id: String, amount: float) -> void:
    var skill = _skills[skill_id]
    skill.xp += amount
    # Notify the whole project; UI will update automatically
    Services.events.skill_xp_gained.emit(skill_id, amount, skill.xp)
    _check_level_up(skill_id)

func _check_level_up(skill_id: String) -> void:
    var skill = _skills[skill_id]
    while skill.xp >= XPSystem.xp_for_level(skill.level + 1):
        skill.level += 1
        Services.events.skill_level_up.emit(skill_id, skill.level)
```

Listening to an event from the UI:

```gdscript
# Inside UI/SkillPanel.gd
func _ready() -> void:
    # Connect to EventBus; UI auto-updates whenever any XP changes
    Services.events.skill_xp_gained.connect(_on_xp_gained)
    Services.events.skill_level_up.connect(_on_level_up)

func _on_xp_gained(skill_id: String, amount: float, new_total: float) -> void:
    if skill_id != _my_skill_id:
        return  # not this panel's skill; ignore
    _update_xp_bar(new_total)

func _on_level_up(skill_id: String, new_level: int) -> void:
    if skill_id != _my_skill_id:
        return
    _show_level_up_animation(new_level)
```

---

## 4.4 Service Examples

### SkillService.gd

```gdscript
# SkillService.gd
# Manages all skill levels, XP, and mastery
class_name SkillService
extends RefCounted

# Internal skill state -- one entry per skill
var _skills: Dictionary = {}

func _init() -> void:
    _initialize_skills()

func _initialize_skills() -> void:
    var skill_ids = [
        "woodcutting", "mining", "fishing", "cooking",
        "smithing", "firemaking", "crafting",
        "attack", "strength", "defence", "hitpoints"
    ]
    for skill_id in skill_ids:
        _skills[skill_id] = {
            "level": 1,
            "xp": 0.0,
            "mastery": {},
            "mastery_pool_xp": 0.0,
        }

# --- SKILL XP ---

func get_level(skill_id: String) -> int:
    if not _skills.has(skill_id):
        push_error("Unknown skill: " + skill_id)
        return 1
    return _skills[skill_id]["level"]

func get_xp(skill_id: String) -> float:
    return _skills.get(skill_id, {}).get("xp", 0.0)

func add_xp(skill_id: String, amount: float) -> void:
    if not _skills.has(skill_id):
        push_error("Unknown skill: " + skill_id)
        return

    var skill = _skills[skill_id]
    skill["xp"] += amount

    Services.events.skill_xp_gained.emit(skill_id, amount, skill["xp"])
    _process_level_ups(skill_id)

func _process_level_ups(skill_id: String) -> void:
    var skill = _skills[skill_id]
    # Keep checking until no further level ups remain
    while skill["level"] < 99 and skill["xp"] >= XPSystem.xp_for_level(skill["level"] + 1):
        skill["level"] += 1
        Services.events.skill_level_up.emit(skill_id, skill["level"])

# --- MASTERY ---

func init_mastery(skill_id: String, item_id: String) -> void:
    if not _skills[skill_id]["mastery"].has(item_id):
        _skills[skill_id]["mastery"][item_id] = {"level": 1, "xp": 0.0}

func add_mastery_xp(skill_id: String, item_id: String, amount: float) -> void:
    var mastery = _skills[skill_id]["mastery"]
    if not mastery.has(item_id):
        init_mastery(skill_id, item_id)

    mastery[item_id]["xp"] += amount

    # 25% of mastery XP goes to the pool
    _skills[skill_id]["mastery_pool_xp"] += amount * 0.25

    Services.events.mastery_xp_gained.emit(skill_id, item_id, amount)
    _check_mastery_level_up(skill_id, item_id)

func _check_mastery_level_up(skill_id: String, item_id: String) -> void:
    var item_mastery = _skills[skill_id]["mastery"][item_id]
    while item_mastery["level"] < 99:
        var xp_needed = XPSystem.xp_for_mastery_level(item_mastery["level"] + 1)
        if item_mastery["xp"] >= xp_needed:
            item_mastery["level"] += 1
            Services.events.mastery_level_up.emit(skill_id, item_id, item_mastery["level"])
        else:
            break

func get_mastery_level(skill_id: String, item_id: String) -> int:
    var mastery = _skills[skill_id].get("mastery", {})
    return mastery.get(item_id, {}).get("level", 1)

# --- SERIALIZATION ---

func serialize() -> Dictionary:
    return _skills.duplicate(true)

func deserialize(data: Dictionary) -> void:
    _skills = data.duplicate(true)
    _initialize_skills()  # adds any new skills that did not exist in the save
```

### InventoryService.gd

```gdscript
# InventoryService.gd
# Manages the player's bank (all collected items)
class_name InventoryService
extends RefCounted

# Bank is a dictionary: { item_id: quantity }
var _bank: Dictionary = {}
var _max_slots: int = 50   # can be upgraded in-game

# --- ADDING AND REMOVING ---

func add_item(item_id: String, quantity: int = 1) -> bool:
    if quantity <= 0:
        return false

    # Check if this is a new item and the bank is full
    if not _bank.has(item_id) and _bank.size() >= _max_slots:
        Services.events.bank_full.emit()
        return false

    _bank[item_id] = _bank.get(item_id, 0) + quantity
    Services.events.item_added.emit(item_id, quantity)
    return true

func remove_item(item_id: String, quantity: int = 1) -> bool:
    if not has_item(item_id, quantity):
        return false

    _bank[item_id] -= quantity
    if _bank[item_id] <= 0:
        _bank.erase(item_id)

    Services.events.item_removed.emit(item_id, quantity)
    return true

func has_item(item_id: String, quantity: int = 1) -> bool:
    return _bank.get(item_id, 0) >= quantity

func get_quantity(item_id: String) -> int:
    return _bank.get(item_id, 0)

# --- MULTI-ITEM OPERATIONS ---

func has_all_items(requirements: Dictionary) -> bool:
    for item_id in requirements:
        if not has_item(item_id, requirements[item_id]):
            return false
    return true

func remove_all_items(items: Dictionary) -> bool:
    # Only remove if all items are present (atomic operation)
    if not has_all_items(items):
        return false
    for item_id in items:
        remove_item(item_id, items[item_id])
    return true

# --- SERIALIZATION ---

func serialize() -> Dictionary:
    return {"bank": _bank.duplicate(), "max_slots": _max_slots}

func deserialize(data: Dictionary) -> void:
    _bank = data.get("bank", {})
    _max_slots = data.get("max_slots", 50)
```

---

## 4.5 Save System

Using Godot's `FileAccess` with binary serialization via `store_var()`. ⁽[¹²](citations.md#12)⁾ ⁽[¹⁴](citations.md#14)⁾

```gdscript
# SaveService.gd
class_name SaveService
extends RefCounted

const SAVE_PATH = "user://savegame.bin"
const BACKUP_PATH = "user://savegame_backup.bin"

func save_game() -> void:
    var save_data = {
        "version": 1,
        "timestamp": Time.get_unix_time_from_system(),
        "skills": Services.skills.serialize(),
        "inventory": Services.inventory.serialize(),
        "combat": Services.combat.serialize(),
        "crafting": Services.crafting.serialize(),
    }

    # Write backup of previous save first
    if FileAccess.file_exists(SAVE_PATH):
        var src = FileAccess.open(SAVE_PATH, FileAccess.READ)
        var backup = FileAccess.open(BACKUP_PATH, FileAccess.WRITE)
        if src and backup:
            backup.store_buffer(src.get_buffer(src.get_length()))

    # Write new save
    var file = FileAccess.open(SAVE_PATH, FileAccess.WRITE)
    if file:
        file.store_var(save_data)
        file.close()
        Services.events.game_saved.emit()
    else:
        push_error("Failed to open save file for writing!")

func load_game() -> bool:
    if not FileAccess.file_exists(SAVE_PATH):
        print("No save file found. Starting new game.")
        return false

    var file = FileAccess.open(SAVE_PATH, FileAccess.READ)
    if not file:
        push_error("Failed to open save file!")
        return false

    var data = file.get_var()
    file.close()

    if typeof(data) != TYPE_DICTIONARY:
        push_error("Save file corrupted!")
        return false

    # Restore all services
    Services.skills.deserialize(data.get("skills", {}))
    Services.inventory.deserialize(data.get("inventory", {}))
    Services.combat.deserialize(data.get("combat", {}))
    Services.crafting.deserialize(data.get("crafting", {}))

    # Calculate offline progress
    _calculate_offline_progress(data.get("timestamp", 0))

    Services.events.game_loaded.emit()
    return true

func _calculate_offline_progress(last_save_timestamp: float) -> void:
    var current_time = Time.get_unix_time_from_system()
    var elapsed = current_time - last_save_timestamp

    # Cap at 24 hours (86400 seconds)
    elapsed = min(elapsed, 86400.0)

    if elapsed < 10.0:
        return  # too short to be worth simulating

    var summary = Services.combat.simulate_offline(elapsed)
    Services.events.offline_progress_calculated.emit(elapsed, summary)
```

Auto-save every 30 seconds:

```gdscript
# In the main game scene (Main.gd):
extends Node

var _save_timer: float = 0.0
const AUTOSAVE_INTERVAL: float = 30.0

func _process(delta: float) -> void:
    _save_timer += delta
    if _save_timer >= AUTOSAVE_INTERVAL:
        _save_timer = 0.0
        Services.save.save_game()
```

---

## 4.6 GameData -- The Item and Enemy Database

All static game data (item definitions, enemy stats, recipe data) lives in Resource files
that are preloaded at startup. ⁽[⁸](citations.md#8)⁾

```gdscript
# GameData.gd -- autoload that holds all static definitions
# Add as autoload named "GameData" in Project Settings
extends Node

var items: Dictionary = {}
var skills: Dictionary = {}
var enemies: Dictionary = {}
var recipes: Dictionary = {}

func _ready() -> void:
    _load_all_data()

func _load_all_data() -> void:
    _load_folder("res://data/items/", items)
    _load_folder("res://data/skills/", skills)
    _load_folder("res://data/enemies/", enemies)
    _load_folder("res://data/recipes/", recipes)
    print("GameData loaded: ", items.size(), " items, ",
          enemies.size(), " enemies, ", recipes.size(), " recipes")

func _load_folder(path: String, target_dict: Dictionary) -> void:
    var dir = DirAccess.open(path)
    if not dir:
        push_warning("GameData: folder not found: " + path)
        return

    dir.list_dir_begin()
    var filename = dir.get_next()
    while filename != "":
        if filename.ends_with(".tres") or filename.ends_with(".res"):
            var resource = ResourceLoader.load(path + filename)
            if resource and resource.has_method("get") and resource.get("resource_id") != null:
                target_dict[resource.resource_id] = resource
        filename = dir.get_next()

func get_item(item_id: String) -> ItemData:
    if not items.has(item_id):
        push_error("GameData: unknown item_id: " + item_id)
        return null
    return items[item_id]

func get_enemy(enemy_id: String) -> EnemyData:
    if not enemies.has(enemy_id):
        push_error("GameData: unknown enemy_id: " + enemy_id)
        return null
    return enemies[enemy_id]
```

---

## 4.7 Scene Structure

```
Main.tscn (root scene)
+-- Services (autoload; not a scene child; runs globally)
+-- GameData (autoload)
+-- CanvasLayer (UI layer; always on top)
|   +-- MainUI.tscn (instanced)
|       +-- TabContainer
|       |   +-- SkillsTab.tscn
|       |   +-- CombatTab.tscn
|       |   +-- CraftingTab.tscn
|       |   +-- InventoryTab.tscn
|       |   +-- SettingsTab.tscn
|       +-- TooltipLayer (floating tooltips)
|       +-- NotificationLayer (popup messages)
+-- GameWorld (empty for a pure UI idle game)
```

Each tab scene listens to EventBus signals and updates its own UI.
No tab directly calls another tab. No UI directly calls game logic.
All communication flows through `Services.events`.

---

## Sources

[8] medium.com/@sfmayke resource-based-architecture-for-godot-4 -- resource architecture
[12] gdquest.com/library/save_game_godot4 -- resource-based saves
[14] seacreaturegame.com/blog/basic-saving-loading-godot-4 -- binary save system with store_var
[30] manuelsanchezdev.com/blog/godot-singletons-to-service-architecture -- service layer pattern
[31] generalistprogrammer.com/tutorials/game-design-patterns-complete-guide -- singleton vs service
[32] themetalvortex.com/godot-4-3-developer-cheatsheet -- architecture cheatsheet

---

*Back to [Melvor Analysis](03-melvor-analysis.md) | Next: [Skills and Progression](05-skills-progression.md)*
