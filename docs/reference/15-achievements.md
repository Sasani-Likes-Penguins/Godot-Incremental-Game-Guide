# Reference 15: Achievements System

Covers: Achievement data design, the AchievementService, standard and incremental
achievement types, the completion log, UI display, and save integration.

---

## 15.1 Achievement Design Principles

Achievements serve three purposes in an idle RPG. ⁽[²²⁶](citations.md#226)⁾ ⁽[²²⁷](citations.md#227)⁾

First, they give players goals beyond the main progression path. Hitting level 99 in
Woodcutting is a milestone; having collected every log type to mastery 99 is an
achievement that extends engagement significantly.

Second, they reward behaviours the designer wants to encourage: training all skills,
clearing every dungeon, collecting rare drops.

Third, they form the **completion log**, a feature central to Melvor Idle's appeal.
Showing what percentage of content the player has completed motivates completionists
and provides long-term direction.

### Achievement Categories for an Idle RPG

| Category | Examples |
|----------|---------|
| Skill milestones | Reach level 10, 50, 99 in any skill |
| Mastery milestones | Reach mastery 99 on any single item |
| Collection | Obtain every item of a category |
| Combat | Defeat 100 enemies, clear first dungeon, defeat a boss |
| Crafting | Craft 500 items total |
| Economy | Accumulate 1 million gold |
| Completionist | Reach level 99 in all skills, fill the bank |

---

## 15.2 Achievement Data Resource

```gdscript
# AchievementData.gd -- defines one achievement
class_name AchievementData
extends Resource

@export var resource_id: String = ""
@export var display_name: String = ""
@export var description: String = ""
@export var icon: Texture2D

# Achievement type
enum Type { STANDARD, INCREMENTAL }
@export var achievement_type: Type = Type.STANDARD

# For INCREMENTAL achievements: target and what stat to track
@export var target_value: float = 1.0         # goal (e.g. 100 enemies killed)
@export var stat_key: String = ""             # e.g. "enemies_killed", "woodcutting_xp"

# Reward (optional)
@export var reward_item_id: String = ""
@export var reward_quantity: int = 0

# Whether the achievement is hidden until unlocked
@export var is_hidden: bool = false
```

---

## 15.3 Complete AchievementService

```gdscript
# AchievementService.gd
class_name AchievementService
extends RefCounted

# State for each achievement: { achievement_id: { unlocked, progress } }
var _state: Dictionary = {}

# All achievement definitions loaded from GameData
var _definitions: Dictionary = {}  # achievement_id -> AchievementData

func _init() -> void:
    _load_definitions()
    _connect_stat_events()

func _load_definitions() -> void:
    # Load all AchievementData resources from data/achievements/
    _definitions = GameData.achievements

    # Initialize state for any achievement not yet in save data
    for ach_id in _definitions:
        if not _state.has(ach_id):
            _state[ach_id] = {"unlocked": false, "progress": 0.0}

# --- CONNECTING TO EVENTS ---
# The achievement system listens to the EventBus and updates progress automatically

func _connect_stat_events() -> void:
    Services.events.skill_level_up.connect(_on_skill_level_up)
    Services.events.enemy_defeated.connect(_on_enemy_defeated)
    Services.events.dungeon_cleared.connect(_on_dungeon_cleared)
    Services.events.craft_completed.connect(_on_craft_completed)
    Services.events.mastery_level_up.connect(_on_mastery_level_up)

func _on_skill_level_up(skill_id: String, new_level: int) -> void:
    # Check all skill milestone achievements
    var stat_key = skill_id + "_level"
    _update_stat(stat_key, new_level)

func _on_enemy_defeated(enemy_id: String, _loot: Dictionary) -> void:
    _increment_stat("enemies_defeated", 1)
    _increment_stat("enemy_" + enemy_id + "_defeated", 1)

func _on_dungeon_cleared(dungeon_id: String, _rewards: Dictionary) -> void:
    _unlock_standard("dungeon_" + dungeon_id + "_cleared")

func _on_craft_completed(recipe_id: String, _qty: int) -> void:
    _increment_stat("total_crafts", 1)
    _increment_stat("recipe_" + recipe_id + "_crafted", 1)

func _on_mastery_level_up(skill_id: String, item_id: String, new_level: int) -> void:
    if new_level >= 99:
        _unlock_standard("mastery_99_" + skill_id + "_" + item_id)

# --- STAT TRACKING ---

func _increment_stat(stat_key: String, amount: float) -> void:
    _update_stat(stat_key, _get_stat(stat_key) + amount)

func _get_stat(stat_key: String) -> float:
    return _state.get("stat_" + stat_key, {}).get("progress", 0.0)

func _update_stat(stat_key: String, new_value: float) -> void:
    # Check all INCREMENTAL achievements linked to this stat
    for ach_id in _definitions:
        var ach: AchievementData = _definitions[ach_id]
        if ach.achievement_type == AchievementData.Type.INCREMENTAL \
                and ach.stat_key == stat_key:
            var entry = _state[ach_id]
            if entry["unlocked"]:
                continue  # already done
            entry["progress"] = new_value
            if new_value >= ach.target_value:
                _unlock(ach_id)

func _unlock_standard(ach_id: String) -> void:
    if not _definitions.has(ach_id):
        return
    if _state[ach_id]["unlocked"]:
        return
    _unlock(ach_id)

func _unlock(ach_id: String) -> void:
    _state[ach_id]["unlocked"] = true
    var ach: AchievementData = _definitions[ach_id]

    # Grant reward if any
    if ach.reward_item_id != "":
        Services.inventory.add_item(ach.reward_item_id, ach.reward_quantity)

    # Notify the UI
    Services.events.achievement_unlocked.emit(ach_id, ach.display_name)
    print("Achievement unlocked: ", ach.display_name)

# --- QUERIES ---

func is_unlocked(ach_id: String) -> bool:
    return _state.get(ach_id, {}).get("unlocked", false)

func get_progress(ach_id: String) -> float:
    return _state.get(ach_id, {}).get("progress", 0.0)

func get_completion_percent() -> float:
    if _definitions.is_empty():
        return 0.0
    var unlocked_count = 0
    for ach_id in _state:
        if _state[ach_id].get("unlocked", false):
            unlocked_count += 1
    return float(unlocked_count) / float(_definitions.size()) * 100.0

# --- SERIALIZATION ---

func serialize() -> Dictionary:
    return _state.duplicate(true)

func deserialize(data: Dictionary) -> void:
    _state = data.duplicate(true)
    _load_definitions()  # ensure new achievements added after save are initialized
```

Add to `EventBus.gd`:

```gdscript
# Add this signal to EventBus.gd:
signal achievement_unlocked(achievement_id: String, display_name: String)
```

Add to `Services.gd`:

```gdscript
# In Services._ready():
achievements = AchievementService.new()
```

---

## 15.4 Completion Log UI

The completion log shows every achievement as a grid of icons. Locked achievements
appear as gray silhouettes. Hidden achievements show as question marks until unlocked.

```gdscript
# AchievementsPanel.gd
extends ScrollContainer

@onready var grid = $GridContainer

func _ready() -> void:
    Services.events.achievement_unlocked.connect(_on_achievement_unlocked)
    _populate()

func _populate() -> void:
    for child in grid.get_children():
        child.queue_free()

    var all_achievements = GameData.achievements.values()
    # Sort: unlocked first, then by category
    all_achievements.sort_custom(func(a, b):
        var a_done = Services.achievements.is_unlocked(a.resource_id)
        var b_done = Services.achievements.is_unlocked(b.resource_id)
        return a_done and not b_done
    )

    for ach in all_achievements:
        var cell = _create_achievement_cell(ach)
        grid.add_child(cell)

    # Update the completion header
    var pct = Services.achievements.get_completion_percent()
    # (assumes a CompletionLabel node at the top of the panel)
    # completion_label.text = "Completion: %.1f%%" % pct

func _create_achievement_cell(ach: AchievementData) -> Control:
    var unlocked = Services.achievements.is_unlocked(ach.resource_id)
    var is_hidden = ach.is_hidden and not unlocked

    var panel = PanelContainer.new()
    panel.custom_minimum_size = Vector2(64, 64)

    var icon_rect = TextureRect.new()
    icon_rect.expand_mode = TextureRect.EXPAND_FIT_WIDTH_PROPORTIONAL
    icon_rect.stretch_mode = TextureRect.STRETCH_KEEP_ASPECT_CENTERED

    if is_hidden:
        # Show a question mark placeholder
        icon_rect.modulate = Color(0.3, 0.3, 0.3)
    elif unlocked:
        icon_rect.texture = ach.icon
        icon_rect.modulate = Color(1.0, 1.0, 1.0)
    else:
        # Locked but visible: show icon in grayscale
        icon_rect.texture = ach.icon
        icon_rect.modulate = Color(0.4, 0.4, 0.4)

    panel.add_child(icon_rect)

    # Tooltip on hover
    var display = ach.display_name if not is_hidden else "???"
    var desc = ach.description if not is_hidden else "Complete more content to reveal this."

    # Add progress display for incremental achievements
    var tooltip_extra = ""
    if ach.achievement_type == AchievementData.Type.INCREMENTAL and not unlocked:
        var progress = Services.achievements.get_progress(ach.resource_id)
        tooltip_extra = "%s / %s" % [
            NumberFormatter.format(progress),
            NumberFormatter.format(ach.target_value)
        ]

    # (TooltipTrigger is the component from Reference 08)
    # tooltip_trigger.tooltip_title = display
    # tooltip_trigger.tooltip_description = desc
    # tooltip_trigger.tooltip_extra = tooltip_extra

    return panel

func _on_achievement_unlocked(_ach_id: String, _name: String) -> void:
    _populate()  # refresh the grid to show the newly unlocked achievement
```

---

## 15.5 Sample Achievement Definitions

Create `.tres` files for each, or load from JSON with the modding system:

| resource_id | display_name | Type | Stat Key | Target |
|-------------|-------------|------|---------|--------|
| `wc_level_10` | Lumberjack | Incremental | `woodcutting_level` | 10 |
| `wc_level_99` | Master Woodcutter | Incremental | `woodcutting_level` | 99 |
| `first_kill` | First Blood | Standard | -- | -- |
| `kill_100` | Pest Control | Incremental | `enemies_defeated` | 100 |
| `kill_10000` | Slayer | Incremental | `enemies_defeated` | 10000 |
| `first_dungeon` | Dungeon Delver | Standard | -- | -- |
| `craft_1000` | Artisan | Incremental | `total_crafts` | 1000 |
| `all_skills_50` | Jack of All Trades | Standard | (checked on each level-up) | -- |
| `mastery_99_wc_oak` | Oak Master | Standard | -- | -- |

---

## Sources

[226] gamedeveloper.com/design/designing-and-building-a-robust-comprehensive-achievement-system -- achievement architecture
[227] developer.android.com/games/pgs/achievements -- incremental vs standard achievement design

---

*Back to [Modding Support](14-modding.md) | Next: [Prestige System](16-prestige.md)*
