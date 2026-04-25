# Reference 07: Crafting and Resource Systems

Covers: Recipe data structures, multi-step resource chains, the crafting queue,
item tiers, unlock gates, and designing interconnected resource economies.

---

## 7.1 The Resource Chain Model

Idle RPGs derive depth from multi-step production chains. No item should go directly
from raw resource to final product in one step. Each step creates an opportunity for
a skill interaction.

```
MINING (level 1)           SMITHING (level 1)          SMITHING (level 15)
Copper Ore ---------------> Bronze Bar ---------------> Bronze Sword
Tin Ore ----------------->

FISHING (level 1)           COOKING (level 5)
Raw Shrimp ----------------> Cooked Shrimp (food for combat)

WOODCUTTING (level 25)      FLETCHING (level 20)        FLETCHING (level 25)
Willow Logs --------------> Willow Arrow Shaft ---------> Willow Arrow (+ Iron Tips)

MINING + SMITHING + CRAFTING
Iron Ore -> Iron Bar -> Iron Ring (requires Crafting level 20)
```

Rule of thumb: every tier of equipment should require skills at roughly the same level.
If bronze gear needs level 1, iron gear should need level 15-20 in both Mining and Smithing.

---

## 7.2 Recipe Data Resource

```gdscript
# RecipeData.gd -- defines one craftable recipe
class_name RecipeData
extends Resource

@export var resource_id: String = ""
@export var display_name: String = ""
@export var icon: Texture2D
@export var skill_id: String = ""            # which skill crafts this: "smithing"

# Requirements
@export var required_level: int = 1
@export var required_mastery: int = 0        # mastery level for bonus (optional)

# Ingredients
@export var ingredients: Dictionary = {}     # { "copper_ore": 1, "tin_ore": 1 }

# Output
@export var output_item_id: String = ""
@export var output_quantity: int = 1

# Timing and XP
@export var base_craft_time: float = 2.0
@export var xp_per_craft: float = 12.5
@export var mastery_xp_per_craft: float = 1.0

# UI display
@export var category: String = "bars"
@export var unlock_description: String = ""
```

---

## 7.3 Item Tiers and Economy Design

Structure resources in tiers so progression direction is always clear.

### Tier 1 (Levels 1-14)

| Resource | Source | Use |
|----------|--------|-----|
| Logs | Woodcutting 1 | Firemaking, arrow shafts |
| Copper Ore | Mining 1 | Bronze Bar |
| Tin Ore | Mining 1 | Bronze Bar |
| Bronze Bar | Smithing 1 | Bronze equipment |
| Raw Shrimp | Fishing 1 | Cooked food |
| Cooked Shrimp | Cooking 1 | Heals 3 HP in combat |

### Tier 2 (Levels 15-29)

| Resource | Source | Use |
|----------|--------|-----|
| Oak Logs | Woodcutting 15 | Better Firemaking XP |
| Iron Ore | Mining 15 | Iron Bar |
| Iron Bar | Smithing 15 | Iron equipment |
| Raw Herring | Fishing 10 | Cooked food (heals 5 HP) |

### Tier 3 (Levels 30-49)

| Resource | Source | Use |
|----------|--------|-----|
| Willow Logs | Woodcutting 30 | Fletching arrow shafts |
| Coal | Mining 30 | Steel Bar (Iron plus Coal) |
| Steel Bar | Smithing 30 | Steel equipment |
| Raw Tuna | Fishing 30 | Heals 10 HP |

---

## 7.4 Complete CraftingService

```gdscript
# CraftingService.gd
class_name CraftingService
extends RefCounted

# Active crafting sessions per skill
# skill_id -> session dictionary
var _active_sessions: Dictionary = {}

func start_craft(skill_id: String, recipe_id: String, quantity: int = 1) -> bool:
    var recipe = GameData.get_recipe(recipe_id)
    if recipe == null or recipe.skill_id != skill_id:
        push_error("Recipe not found or wrong skill: " + recipe_id)
        return false

    var player_level = Services.skills.get_level(skill_id)
    if player_level < recipe.required_level:
        return false

    if not Services.inventory.has_all_items(recipe.ingredients):
        Services.events.craft_failed.emit(recipe_id, "missing_ingredients")
        return false

    # Consume first batch of ingredients
    Services.inventory.remove_all_items(recipe.ingredients)

    _active_sessions[skill_id] = {
        "recipe": recipe,
        "timer": recipe.base_craft_time,
        "queue_remaining": max(0, quantity - 1),
    }
    return true

func stop_craft(skill_id: String) -> void:
    _active_sessions.erase(skill_id)

func is_crafting(skill_id: String) -> bool:
    return _active_sessions.has(skill_id)

func tick(delta: float) -> void:
    for skill_id in _active_sessions.keys():
        var session = _active_sessions[skill_id]
        session["timer"] -= delta

        if session["timer"] <= 0.0:
            _complete_craft(skill_id, session)

func _complete_craft(skill_id: String, session: Dictionary) -> void:
    var recipe: RecipeData = session["recipe"]

    Services.inventory.add_item(recipe.output_item_id, recipe.output_quantity)
    Services.skills.add_xp(skill_id, recipe.xp_per_craft)
    Services.skills.add_mastery_xp(skill_id, recipe.resource_id, recipe.mastery_xp_per_craft)

    Services.events.craft_completed.emit(recipe.resource_id, 1)

    if session["queue_remaining"] > 0 and Services.inventory.has_all_items(recipe.ingredients):
        session["queue_remaining"] -= 1
        Services.inventory.remove_all_items(recipe.ingredients)
        session["timer"] = recipe.base_craft_time
    else:
        _active_sessions.erase(skill_id)
        if session["queue_remaining"] > 0:
            Services.events.craft_failed.emit(recipe.resource_id, "ran_out_of_materials")

func simulate_offline(skill_id: String, elapsed_seconds: float) -> Dictionary:
    if not _active_sessions.has(skill_id):
        return {}

    var session = _active_sessions[skill_id]
    var recipe: RecipeData = session["recipe"]
    var num_crafts = 0
    var time_remaining = elapsed_seconds

    while time_remaining >= recipe.base_craft_time:
        if not Services.inventory.has_all_items(recipe.ingredients):
            break
        Services.inventory.remove_all_items(recipe.ingredients)
        Services.inventory.add_item(recipe.output_item_id, recipe.output_quantity)
        Services.skills.add_xp(skill_id, recipe.xp_per_craft)
        num_crafts += 1
        time_remaining -= recipe.base_craft_time

    return {"skill": skill_id, "recipe": recipe.resource_id, "quantity": num_crafts}

func serialize() -> Dictionary:
    var data = {}
    for skill_id in _active_sessions:
        var session = _active_sessions[skill_id]
        data[skill_id] = {
            "recipe_id": session["recipe"].resource_id,
            "timer": session["timer"],
            "queue_remaining": session["queue_remaining"],
        }
    return data

func deserialize(save_data: Dictionary) -> void:
    for skill_id in save_data:
        var session_data = save_data[skill_id]
        var recipe = GameData.get_recipe(session_data["recipe_id"])
        if recipe:
            _active_sessions[skill_id] = {
                "recipe": recipe,
                "timer": session_data["timer"],
                "queue_remaining": session_data["queue_remaining"],
            }
```

---

## 7.5 Recipe UI

```gdscript
# CraftingPanel.gd -- UI for one crafting skill's recipe list
extends VBoxContainer

@export var skill_id: String = "smithing"

@onready var recipe_list = $ScrollContainer/RecipeList
@onready var craft_button = $CraftButton
@onready var quantity_spin = $QuantitySpinBox

var selected_recipe: RecipeData = null

func _ready() -> void:
    Services.events.skill_level_up.connect(_on_level_up)
    Services.events.item_added.connect(_on_inventory_changed)
    Services.events.item_removed.connect(_on_inventory_changed)
    _populate_recipes()

func _populate_recipes() -> void:
    for child in recipe_list.get_children():
        child.queue_free()

    var player_level = Services.skills.get_level(skill_id)

    var all_recipes = GameData.get_recipes_for_skill(skill_id)
    all_recipes.sort_custom(func(a, b): return a.required_level < b.required_level)

    for recipe in all_recipes:
        var btn = _create_recipe_button(recipe, player_level)
        recipe_list.add_child(btn)

func _create_recipe_button(recipe: RecipeData, player_level: int) -> Button:
    var btn = Button.new()
    var is_unlocked = player_level >= recipe.required_level
    var can_craft = is_unlocked and Services.inventory.has_all_items(recipe.ingredients)

    btn.text = recipe.display_name
    btn.disabled = not is_unlocked

    if not is_unlocked:
        btn.text += "  (Requires level " + str(recipe.required_level) + ")"
        btn.modulate = Color(0.5, 0.5, 0.5)
    elif not can_craft:
        btn.modulate = Color(0.8, 0.6, 0.6)

    btn.pressed.connect(_on_recipe_selected.bind(recipe))
    return btn

func _on_recipe_selected(recipe: RecipeData) -> void:
    selected_recipe = recipe
    craft_button.disabled = not Services.inventory.has_all_items(recipe.ingredients)
    _show_recipe_details(recipe)

func _on_craft_button_pressed() -> void:
    if selected_recipe == null:
        return
    var quantity = int(quantity_spin.value)
    Services.crafting.start_craft(skill_id, selected_recipe.resource_id, quantity)

func _on_level_up(_skill: String, _level: int) -> void:
    _populate_recipes()

func _on_inventory_changed(_item_id: String, _qty: int) -> void:
    _populate_recipes()
```

---

## 7.6 The Cooking Skill

Cooking is special because its output (cooked food) is consumed directly during combat.
This creates a critical dependency: the Cooking skill must be trained to survive harder
combat areas.

```gdscript
# FoodData.gd -- extends Resource for food items
class_name FoodData
extends Resource

@export var resource_id: String = ""
@export var display_name: String = ""
@export var icon: Texture2D
@export var item_type: String = "food"
@export var heal_amount: int = 3
@export var stack_size: int = 999
@export var sell_value: int = 1
```

Cooking recipes follow the same pattern as Smithing but output FoodData items:

| Recipe | Level | Input | Output | Heals |
|--------|-------|-------|--------|-------|
| Cook Shrimp | 1 | Raw Shrimp | Cooked Shrimp | 3 HP |
| Cook Herring | 5 | Raw Herring | Cooked Herring | 5 HP |
| Cook Tuna | 30 | Raw Tuna | Cooked Tuna | 10 HP |
| Cook Swordfish | 45 | Raw Swordfish | Cooked Swordfish | 14 HP |
| Cook Shark | 80 | Raw Shark | Cooked Shark | 20 HP |

---

## Sources

Crafting system built from Melvor wiki analysis (see Reference 03) and GDScript
architecture patterns (see Reference 04). No additional external sources.

---

*Back to [Combat](06-combat.md) | Next: [UI/UX](08-ui-ux.md)*
