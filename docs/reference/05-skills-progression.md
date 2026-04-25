# Reference 05: Skills and Progression Systems

Covers: XP tables, skill actions, action timers, item drops, mastery bonuses,
skill unlocks, and complete GDScript implementations for a gathering skill and an artisan skill.

---

## 5.1 XP System

Use a RuneScape-inspired XP table, scaled for the game's intended pace. ⁽[³³](citations.md#33)⁾ ⁽[³⁴](citations.md#34)⁾

```gdscript
# XPSystem.gd -- static utility class for all XP calculations
class_name XPSystem

# Cached XP table to avoid recalculating every frame
# Holds total XP required to reach each level (index 0 = level 1 = 0 XP)
static var _xp_table: Array = []
static var _mastery_table: Array = []

# Build the XP table on first use
static func _ensure_table() -> void:
    if _xp_table.size() > 0:
        return  # already built

    # RuneScape-style formula: sum of floor(n + 300 * 2^(n/7)) / 4
    # Creates the characteristic curve: slow early, very steep at 90+
    _xp_table.resize(120)  # support up to level 120
    _xp_table[0] = 0       # level 1 = 0 total XP
    var running_total: float = 0.0
    for n in range(1, 120):
        running_total += floor(n + 300.0 * pow(2.0, float(n) / 7.0))
        _xp_table[n] = int(floor(running_total / 4.0))

    # Mastery table -- gentler, designed for per-item grind
    # Uses a simpler polynomial: base * level^1.2
    _mastery_table.resize(100)
    _mastery_table[0] = 0
    for level in range(1, 100):
        _mastery_table[level] = int(100.0 * pow(level, 1.2))

# Returns total XP required to reach a given level
static func xp_to_reach_level(level: int) -> int:
    _ensure_table()
    level = clamp(level, 1, 120)
    return _xp_table[level - 1]

# Returns current level given total accumulated XP
static func level_from_xp(total_xp: float) -> int:
    _ensure_table()
    for lvl in range(119, 0, -1):
        if total_xp >= _xp_table[lvl]:
            return lvl + 1
    return 1

# XP still needed to reach the next level
static func xp_to_next_level(current_level: int, current_xp: float) -> float:
    if current_level >= 120:
        return 0.0
    return xp_to_reach_level(current_level + 1) - current_xp

# Mastery system (per-item, separate table)
static func mastery_xp_to_reach_level(level: int) -> int:
    _ensure_table()
    level = clamp(level, 1, 99)
    return _mastery_table[level - 1]

static func mastery_level_from_xp(xp: float) -> int:
    _ensure_table()
    for lvl in range(98, 0, -1):
        if xp >= _mastery_table[lvl]:
            return lvl + 1
    return 1
```

Quick reference for approximate XP per level:

| Level | XP to Reach | XP per Level |
|-------|------------|--------------|
| 1 | 0 | -- |
| 10 | 1,154 | ~115 |
| 20 | 4,470 | ~330 |
| 30 | 13,363 | ~890 |
| 50 | 101,333 | ~4,400 |
| 70 | 737,627 | ~30,000 |
| 90 | 5,346,332 | ~250,000 |
| 99 | 13,034,431 | ~700,000 |

---

## 5.2 Skill Data Resource

```gdscript
# SkillData.gd -- defines a skill's static properties
class_name SkillData
extends Resource

@export var resource_id: String = ""       # "woodcutting"
@export var display_name: String = ""      # "Woodcutting"
@export var description: String = ""       # tooltip text
@export var icon: Texture2D
@export var skill_type: String = "gathering"  # "gathering", "artisan", "combat", "support"

# The actions available in this skill, keyed by action_id
@export var actions: Array[ActionData] = []

# Mastery milestone bonuses (unlocked when mastery pool reaches these percentages)
@export var mastery_checkpoints: Array[MasteryCheckpoint] = []
```

```gdscript
# ActionData.gd -- one specific action within a skill
# For example, "Chop Oak Trees" is an action in Woodcutting
class_name ActionData
extends Resource

@export var resource_id: String = ""      # "oak_tree"
@export var display_name: String = ""     # "Oak Trees"
@export var icon: Texture2D

# Requirements to unlock this action
@export var required_level: int = 1
@export var required_items: Dictionary = {}  # items needed (artisan skills)

# Timing
@export var base_action_time: float = 3.0  # seconds per action

# Rewards
@export var xp_per_action: float = 37.5
@export var mastery_xp_per_action: float = 1.0

# Loot table
@export var loot_table: Array[LootEntry] = []
```

```gdscript
# LootEntry.gd -- one entry in a loot table
class_name LootEntry
extends Resource

@export var item_id: String = ""
@export var min_quantity: int = 1
@export var max_quantity: int = 1
@export var chance: float = 1.0     # 0.0 to 1.0 (1.0 = always drops)
```

---

## 5.3 A Complete Gathering Skill

```gdscript
# GatheringSkill.gd
# Handles one gathering skill (Woodcutting, Mining, Fishing, etc.)
class_name GatheringSkill

var skill_id: String
var current_action: ActionData = null
var action_timer: float = 0.0
var is_active: bool = false

func _init(p_skill_id: String) -> void:
    skill_id = p_skill_id

# Called every frame from SkillService or a scene's _process
func tick(delta: float) -> void:
    if not is_active or current_action == null:
        return

    action_timer -= delta

    if action_timer <= 0.0:
        _complete_action()
        action_timer = _get_action_time()  # reset for next action

func start(action: ActionData) -> bool:
    # Check level requirement
    var player_level = Services.skills.get_level(skill_id)
    if player_level < action.required_level:
        return false

    current_action = action
    action_timer = _get_action_time()
    is_active = true
    return true

func stop() -> void:
    is_active = false
    current_action = null
    action_timer = 0.0

func _complete_action() -> void:
    if current_action == null:
        return

    # Roll loot table
    var items_found = _roll_loot(current_action.loot_table)

    # Add items to inventory
    for item_id in items_found:
        Services.inventory.add_item(item_id, items_found[item_id])

    # Grant skill XP
    Services.skills.add_xp(skill_id, current_action.xp_per_action)

    # Grant mastery XP
    Services.skills.add_mastery_xp(
        skill_id,
        current_action.resource_id,
        current_action.mastery_xp_per_action
    )

func _get_action_time() -> float:
    if current_action == null:
        return 3.0

    var base_time = current_action.base_action_time
    var mastery_level = Services.skills.get_mastery_level(skill_id, current_action.resource_id)

    # Mastery reduces action time: at mastery 99, action is 15% faster
    var mastery_reduction = (mastery_level - 1) / 98.0 * 0.15
    return base_time * (1.0 - mastery_reduction)

func _roll_loot(loot_table: Array) -> Dictionary:
    var results: Dictionary = {}

    for entry in loot_table:
        if randf() <= entry.chance:
            var quantity = randi_range(entry.min_quantity, entry.max_quantity)
            results[entry.item_id] = results.get(entry.item_id, 0) + quantity

    return results

# Simulate time offline (called by SaveService on game load)
func simulate_offline(elapsed_seconds: float) -> Dictionary:
    if not is_active or current_action == null:
        return {}

    var action_time = _get_action_time()
    var num_actions = int(elapsed_seconds / action_time)

    var total_items: Dictionary = {}
    var total_xp: float = 0.0

    for _i in range(num_actions):
        var loot = _roll_loot(current_action.loot_table)
        for item_id in loot:
            total_items[item_id] = total_items.get(item_id, 0) + loot[item_id]
            Services.inventory.add_item(item_id, loot[item_id])
        total_xp += current_action.xp_per_action

    if total_xp > 0:
        Services.skills.add_xp(skill_id, total_xp)

    return {"actions": num_actions, "xp": total_xp, "items": total_items}
```

---

## 5.4 Artisan Skill (Smithing and Crafting)

Artisan skills consume input items to produce output items, rather than producing
resources directly from the world:

```gdscript
# ArtisanSkill.gd
# Smithing, Cooking, Crafting, Fletching, Runecrafting, Herblore, etc.
class_name ArtisanSkill

var skill_id: String
var current_recipe: RecipeData = null
var action_timer: float = 0.0
var queue_remaining: int = 0
var is_active: bool = false

func _init(p_skill_id: String) -> void:
    skill_id = p_skill_id

func tick(delta: float) -> void:
    if not is_active or current_recipe == null:
        return

    action_timer -= delta

    if action_timer <= 0.0:
        _complete_craft()

        if queue_remaining > 0:
            if _can_craft(current_recipe):
                queue_remaining -= 1
                action_timer = current_recipe.base_craft_time
            else:
                stop()
        else:
            stop()

func start_craft(recipe: RecipeData, quantity: int = 1) -> bool:
    var player_level = Services.skills.get_level(skill_id)
    if player_level < recipe.required_level:
        return false

    if not _can_craft(recipe):
        return false

    current_recipe = recipe
    queue_remaining = max(0, quantity - 1)  # -1 because first craft starts immediately
    action_timer = recipe.base_craft_time
    is_active = true

    # Consume ingredients for first craft immediately
    _consume_ingredients(recipe)
    return true

func stop() -> void:
    is_active = false
    current_recipe = null
    queue_remaining = 0

func _can_craft(recipe: RecipeData) -> bool:
    return Services.inventory.has_all_items(recipe.ingredients)

func _consume_ingredients(recipe: RecipeData) -> void:
    Services.inventory.remove_all_items(recipe.ingredients)

func _complete_craft() -> void:
    Services.inventory.add_item(current_recipe.output_item_id, current_recipe.output_quantity)

    Services.skills.add_xp(skill_id, current_recipe.xp_per_craft)
    Services.skills.add_mastery_xp(
        skill_id,
        current_recipe.resource_id,
        current_recipe.mastery_xp_per_craft
    )

    Services.events.craft_completed.emit(current_recipe.resource_id, 1)
```

---

## 5.5 Mastery Bonus Queries

Mastery levels on individual items provide specific bonuses. ⁽[²³](citations.md#23)⁾ Here is how to query them:

```gdscript
# MasteryBonuses.gd -- helper to get mastery bonuses for skill actions
class_name MasteryBonuses

# Returns action time multiplier based on mastery level (0.85 to 1.0)
static func get_action_time_modifier(skill_id: String, item_id: String) -> float:
    var level = Services.skills.get_mastery_level(skill_id, item_id)
    # Linear reduction: 0% at mastery 1, 15% at mastery 99
    return 1.0 - ((level - 1) / 98.0 * 0.15)

# Returns yield multiplier (gathering skills only)
static func get_yield_bonus(skill_id: String, item_id: String) -> float:
    var level = Services.skills.get_mastery_level(skill_id, item_id)
    if level >= 99:
        return 1.10
    elif level >= 50:
        return 1.0 + (level - 50) / 49.0 * 0.07
    elif level >= 25:
        return 1.0 + (level - 25) / 24.0 * 0.03
    return 1.0

# Mastery pool checkpoint bonuses (skill-wide)
static func get_pool_bonus(skill_id: String, bonus_type: String) -> float:
    var pool_percent = Services.skills.get_mastery_pool_percent(skill_id)
    match bonus_type:
        "xp_multiplier":
            if pool_percent >= 95.0: return 1.10
            elif pool_percent >= 50.0: return 1.05
            elif pool_percent >= 25.0: return 1.03
            elif pool_percent >= 10.0: return 1.01
    return 1.0
```

---

## 5.6 Skill Content Reference

### Woodcutting Actions

| Action | Level | XP/Action | Action Time | Drop |
|--------|-------|-----------|-------------|------|
| Normal Trees | 1 | 25 | 3.0s | 1 Logs |
| Oak Trees | 15 | 37.5 | 3.0s | 1 Oak Logs |
| Willow Trees | 30 | 67.5 | 3.5s | 1 Willow Logs |
| Maple Trees | 45 | 100 | 4.0s | 1 Maple Logs |
| Yew Trees | 60 | 175 | 5.0s | 1 Yew Logs |
| Magic Trees | 75 | 250 | 7.0s | 1 Magic Logs |

### Mining Actions

| Action | Level | XP/Action | Action Time | Drop |
|--------|-------|-----------|-------------|------|
| Copper Rocks | 1 | 17.5 | 3.0s | 1 Copper Ore |
| Tin Rocks | 1 | 17.5 | 3.0s | 1 Tin Ore |
| Iron Rocks | 15 | 35 | 3.0s | 1 Iron Ore |
| Coal Rocks | 30 | 50 | 3.5s | 1 Coal |
| Mithril Rocks | 45 | 80 | 4.0s | 1 Mithril Ore |
| Gold Rocks | 40 | 65 | 3.5s | 1 Gold Ore |

### Smithing Recipes

| Recipe | Level | XP | Ingredients | Output |
|--------|-------|-----|------------|--------|
| Bronze Bar | 1 | 12.5 | 1 Copper + 1 Tin | 1 Bronze Bar |
| Iron Bar | 15 | 12.5 | 1 Iron Ore | 1 Iron Bar |
| Bronze Dagger | 1 | 12.5 | 1 Bronze Bar | 1 Bronze Dagger |
| Bronze Sword | 1 | 25 | 2 Bronze Bars | 1 Bronze Sword |
| Iron Dagger | 15 | 25 | 1 Iron Bar | 1 Iron Dagger |

---

## Sources

[23] wiki.melvoridle.com/w/Mastery -- mastery bonus documentation
[33] davideaversa.it/blog/gamedesign-math-rpg-level-based-progression -- XP formula theory
[34] pavcreations.com/level-systems-and-character-growth-in-rpg-games -- XP curve types

---

*Back to [Architecture](04-architecture.md) | Next: [Combat](06-combat.md)*
