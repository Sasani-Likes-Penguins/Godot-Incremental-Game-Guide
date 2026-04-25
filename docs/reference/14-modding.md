# Reference 14: Modding Support via JSON Data Files

Covers: Designing the game's data layer for moddability, loading JSON item and skill
definitions at runtime, a folder-based mod structure, and merging mod data safely.

---

## 14.1 Why JSON for Mods

The game's internal data (items, skills, enemies, recipes) currently uses `.tres` Resource
files. These are ideal during development because they integrate natively with Godot's
editor and type system.

For community modding, JSON is preferred because: ⁽[²²⁴](citations.md#224)⁾

- It is human-readable and editable in any text editor
- It does not require Godot to be installed
- It can be placed in the `user://mods/` folder outside the game's read-only `res://` directory
- Players can share mod files without redistributing game binaries

The approach: keep internal data as `.tres` files for development. At startup, scan
`user://mods/` for any JSON override files and merge them into `GameData`.

---

## 14.2 JSON Data Format

Design the JSON schema to mirror the Resource class properties exactly.

### Item definition (`items/iron_sword.json`)

```json
{
  "resource_id": "iron_sword",
  "display_name": "Iron Sword",
  "description": "A basic iron sword. Better than nothing.",
  "item_type": "equipment",
  "slot": "WEAPON",
  "attack_bonus": 8,
  "strength_bonus": 4,
  "defence_bonus": 0,
  "damage_reduction": 0.0,
  "attack_speed": 2.4,
  "required_attack_level": 15,
  "required_defence_level": 1,
  "sell_value": 350
}
```

### Enemy definition (`enemies/goblin.json`)

```json
{
  "resource_id": "goblin",
  "display_name": "Goblin",
  "combat_level": 5,
  "max_hp": 60,
  "attack_level": 5,
  "strength_level": 4,
  "defence_level": 3,
  "attack_speed": 2.4,
  "attack_bonus": 2,
  "strength_bonus": 2,
  "defence_bonus": 0,
  "damage_reduction": 0.0,
  "area_id": "goblin_forest",
  "loot_table": [
    { "item_id": "gold",    "min_quantity": 3,  "max_quantity": 12, "chance": 1.0 },
    { "item_id": "bones",   "min_quantity": 1,  "max_quantity": 1,  "chance": 0.9 },
    { "item_id": "iron_ore","min_quantity": 1,  "max_quantity": 3,  "chance": 0.2 }
  ]
}
```

---

## 14.3 JSON Loading in GameData

Extend `GameData.gd` to load from both the internal resource files and any mod JSON files:

```gdscript
# GameData.gd (additions for mod support)
extends Node

var items: Dictionary = {}
var enemies: Dictionary = {}
var skills: Dictionary = {}
var recipes: Dictionary = {}

const MODS_PATH = "user://mods/"

func _ready() -> void:
    _load_all_data()
    _load_mods()

func _load_all_data() -> void:
    _load_folder("res://data/items/", items)
    _load_folder("res://data/enemies/", enemies)
    _load_folder("res://data/skills/", skills)
    _load_folder("res://data/recipes/", recipes)

func _load_folder(path: String, target_dict: Dictionary) -> void:
    var dir = DirAccess.open(path)
    if not dir:
        return
    dir.list_dir_begin()
    var filename = dir.get_next()
    while filename != "":
        if filename.ends_with(".tres") or filename.ends_with(".res"):
            var resource = ResourceLoader.load(path + filename)
            if resource and resource.get("resource_id") != null:
                target_dict[resource.resource_id] = resource
        filename = dir.get_next()

# --- MOD LOADING ---

func _load_mods() -> void:
    if not DirAccess.dir_exists_absolute(MODS_PATH):
        # No mods folder; silently skip
        return

    var dir = DirAccess.open(MODS_PATH)
    if not dir:
        return

    dir.list_dir_begin()
    var mod_folder = dir.get_next()
    while mod_folder != "":
        if dir.current_is_dir() and not mod_folder.begins_with("."):
            _load_mod(MODS_PATH + mod_folder + "/")
        mod_folder = dir.get_next()

func _load_mod(mod_path: String) -> void:
    print("Loading mod from: ", mod_path)
    _load_json_folder(mod_path + "items/",   items)
    _load_json_folder(mod_path + "enemies/", enemies)
    _load_json_folder(mod_path + "skills/",  skills)
    _load_json_folder(mod_path + "recipes/", recipes)

func _load_json_folder(path: String, target_dict: Dictionary) -> void:
    if not DirAccess.dir_exists_absolute(path):
        return  # this mod does not include this category

    var dir = DirAccess.open(path)
    if not dir:
        return

    dir.list_dir_begin()
    var filename = dir.get_next()
    while filename != "":
        if filename.ends_with(".json"):
            var parsed = _parse_json_file(path + filename)
            if parsed and parsed.has("resource_id"):
                # Convert the dictionary to a data object and store it
                target_dict[parsed["resource_id"]] = parsed
                print("Mod loaded: ", parsed["resource_id"])
        filename = dir.get_next()

func _parse_json_file(filepath: String) -> Dictionary:
    var file = FileAccess.open(filepath, FileAccess.READ)
    if not file:
        push_error("Could not open mod file: " + filepath)
        return {}

    var json_string = file.get_as_text()
    file.close()

    var parsed = JSON.parse_string(json_string)
    if parsed == null:
        push_error("JSON parse error in: " + filepath)
        return {}

    return parsed
```

Note: when a JSON mod entry has the same `resource_id` as a built-in resource, the mod
version **overwrites** the original. This allows mods to modify existing content.
New `resource_id` values add new content.

---

## 14.4 Accessing JSON-Loaded Data in Systems

The current `SkillService`, `CombatService`, and `CraftingService` call `GameData.get_item()`
and similar methods. These methods return `.tres` Resource objects. When a JSON mod replaces
an entry, the same method now returns a plain `Dictionary`.

To handle both transparently, use a small helper:

```gdscript
# DataAccessor.gd -- helper to read fields from either a Resource or a Dictionary
class_name DataAccessor

static func get_field(data: Variant, field: String, default = null) -> Variant:
    if data is Resource:
        return data.get(field) if data.get(field) != null else default
    elif data is Dictionary:
        return data.get(field, default)
    return default
```

Usage in combat or skill systems:

```gdscript
var enemy_data = GameData.get_enemy("goblin")
var enemy_hp = DataAccessor.get_field(enemy_data, "max_hp", 10)
var enemy_name = DataAccessor.get_field(enemy_data, "display_name", "Unknown Enemy")
```

This approach keeps all existing code working while transparently supporting JSON mod data.

---

## 14.5 Mod Folder Structure

A mod author creates the following folder structure and drops it into `user://mods/`:

```
user://mods/
+-- my_iron_age_mod/
    +-- mod.json              <- optional metadata (name, version, author)
    +-- items/
    |   +-- obsidian_sword.json
    |   +-- obsidian_bar.json
    +-- enemies/
    |   +-- obsidian_golem.json
    +-- recipes/
        +-- smelt_obsidian_bar.json
```

### mod.json (optional metadata)

```json
{
  "name": "Iron Age Expansion",
  "version": "1.0.0",
  "author": "ModderName",
  "description": "Adds obsidian-tier equipment and a new golem enemy."
}
```

The game can display this in a Mods tab in Settings, showing all loaded mods.

---

## 14.6 Safety Considerations

Loading external JSON from `user://mods/` is safe because JSON cannot execute code.
Unlike `.tres` or `.tscn` files (which can embed GDScript), plain JSON only stores data. ⁽[²²⁵](citations.md#225)⁾

Validate critical fields before using mod data:

```gdscript
func _validate_enemy_data(data: Dictionary) -> bool:
    var required = ["resource_id", "display_name", "max_hp", "combat_level"]
    for field in required:
        if not data.has(field):
            push_error("Mod enemy missing required field: " + field)
            return false
    if data["max_hp"] <= 0:
        push_error("Mod enemy has invalid max_hp: " + str(data["max_hp"]))
        return false
    return true
```

---

## Sources

[224] gdquest.com/library/save_game_godot4 -- JSON vs Resource tradeoffs for external data
[225] docs.godotengine.org/fr/stable/tutorials/io/runtime_file_loading_and_saving -- runtime file loading safety

---

*Back to [Mobile Export](13-mobile-export.md) | Next: [Achievements](15-achievements.md)*
