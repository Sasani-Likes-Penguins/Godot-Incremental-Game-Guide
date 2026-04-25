# Reference 18: Dungeons

Covers: Fixed dungeon design, the dungeon sequence system, boss fights, dungeon-specific
loot, UI flow, and how dungeons gate late-game content.

---

## 18.1 What Dungeons Do

Dungeons serve as structured challenges that sit above normal combat area farming. ⁽[²³⁴](citations.md#234)⁾
Where farming an area repeats one enemy indefinitely, a dungeon asks the player to defeat
a specific sequence of enemies, culminating in a boss, without changing equipment or food
mid-run.

This creates a distinct challenge mode:

- The player must plan their loadout before entering
- The combat length is fixed (no option to stop after one kill and collect loot)
- Completion guarantees specific rare rewards that cannot be obtained elsewhere
- Difficulty is clearly communicated by the requirement level displayed on the dungeon

---

## 18.2 Dungeon Data Structure

```gdscript
# DungeonData.gd
class_name DungeonData
extends Resource

@export var resource_id: String = ""
@export var display_name: String = ""
@export var description: String = ""
@export var icon: Texture2D

# Requirements
@export var required_combat_level: int = 1      # combat level to attempt
@export var recommended_food_id: String = ""    # shown as UI hint

# Enemy sequence
@export var enemy_sequence: Array[String] = []  # enemy_ids in order
@export var boss_id: String = ""                # final enemy (displayed separately)

# Completion rewards (roll on clear)
@export var rewards: Array[LootEntry] = []

# Whether this dungeon has been cleared by the player
# (stored in save data, not here; this is static definition only)

# Time estimate (UI hint only; calculated from enemy HP totals)
@export var estimated_minutes: int = 5
```

---

## 18.3 Dungeon Encounter Types

A well-paced dungeon varies the types of enemies encountered:

```
Example: Goblin Stronghold (required level 20)

Wave 1:  Goblin Warrior x1    (fast, low HP -- tutorial enemy)
Wave 2:  Goblin Warrior x1    (same enemy, player gains confidence)
Wave 3:  Goblin Ranger x1     (ranged attack -- new mechanic introduced)
Wave 4:  Goblin Warrior x1    + Goblin Ranger x1  (dual threat -- first real challenge)
Boss:    Goblin Chieftain      (high HP, special attack at 50% HP threshold)
```

In the idle RPG context, "waves" are sequential single enemies. The player fights
one at a time, in order, without any pause between them.

---

## 18.4 Extended CombatService for Dungeons

The dungeon logic from Reference 06 is extended here with pre-run validation
and a post-clear state:

```gdscript
# Additional methods in CombatService.gd for dungeon management

var dungeon_progress: Dictionary = {}  # dungeon_id -> { cleared: bool, clears: int }

func can_attempt_dungeon(dungeon_id: String) -> Dictionary:
    # Returns { can_attempt: bool, reason: String }
    var dungeon = GameData.get_dungeon(dungeon_id)
    if dungeon == null:
        return {"can_attempt": false, "reason": "Dungeon not found."}

    # Check combat level requirement
    var combat_level = _estimate_combat_level()
    if combat_level < dungeon.required_combat_level:
        return {
            "can_attempt": false,
            "reason": "Requires combat level %d (current: %d)." % [
                dungeon.required_combat_level, combat_level
            ]
        }

    # Check food supply
    if food_item_id == "" or Services.inventory.get_quantity(food_item_id) < 5:
        return {
            "can_attempt": false,
            "reason": "Bring food before entering a dungeon."
        }

    return {"can_attempt": true, "reason": ""}

func _estimate_combat_level() -> int:
    # Simplified combat level: average of attack, strength, defence, hitpoints
    var attack = Services.skills.get_level("attack")
    var strength = Services.skills.get_level("strength")
    var defence = Services.skills.get_level("defence")
    var hp = Services.skills.get_level("hitpoints")
    return int((attack + strength + defence + hp) / 4.0)

func start_dungeon(dungeon_id: String) -> bool:
    var check = can_attempt_dungeon(dungeon_id)
    if not check["can_attempt"]:
        Services.events.dungeon_attempt_failed.emit(dungeon_id, check["reason"])
        return false

    var dungeon = GameData.get_dungeon(dungeon_id)
    current_dungeon = dungeon
    dungeon_enemies_remaining = dungeon.enemy_sequence.duplicate()
    dungeon_enemies_remaining.append(dungeon.boss_id)
    _start_next_dungeon_enemy()
    Services.events.dungeon_started.emit(dungeon_id)
    return true

func _dungeon_cleared() -> void:
    var dungeon_id = current_dungeon.resource_id

    # Record the clear
    if not dungeon_progress.has(dungeon_id):
        dungeon_progress[dungeon_id] = {"cleared": false, "clears": 0}
    dungeon_progress[dungeon_id]["cleared"] = true
    dungeon_progress[dungeon_id]["clears"] += 1

    # Roll guaranteed rewards
    var reward_summary: Dictionary = {}
    for reward_entry in current_dungeon.rewards:
        if randf() <= reward_entry.chance:
            var qty = randi_range(reward_entry.min_quantity, reward_entry.max_quantity)
            Services.inventory.add_item(reward_entry.item_id, qty)
            reward_summary[reward_entry.item_id] = \
                reward_summary.get(reward_entry.item_id, 0) + qty

    current_dungeon = null
    is_in_combat = false

    Services.events.dungeon_cleared.emit(dungeon_id, reward_summary)
    print("Dungeon cleared: ", dungeon_id)

func has_cleared_dungeon(dungeon_id: String) -> bool:
    return dungeon_progress.get(dungeon_id, {}).get("cleared", false)

func get_dungeon_clear_count(dungeon_id: String) -> int:
    return dungeon_progress.get(dungeon_id, {}).get("clears", 0)
```

Add to `EventBus.gd`:

```gdscript
signal dungeon_started(dungeon_id: String)
signal dungeon_attempt_failed(dungeon_id: String, reason: String)
```

---

## 18.5 Boss Fight Mechanics

The boss is the final enemy in the sequence and should feel distinct from regular combat.
Options for differentiation (all implemented within the existing tick-based combat loop):

### High damage reduction threshold
The boss has 0% damage reduction until HP drops below 50%, then gains 20% DR.
This creates a phase-like feel without requiring a separate combat mode.

```gdscript
# EnemyData.gd addition:
@export var phase_threshold: float = 0.5     # HP % where phase 2 begins
@export var phase_2_damage_reduction: float = 0.0

# In CombatService._player_attack():
var effective_dr = current_enemy.damage_reduction
if current_enemy.phase_threshold > 0.0:
    var hp_percent = float(enemy_hp) / float(current_enemy.max_hp)
    if hp_percent <= current_enemy.phase_threshold:
        effective_dr = current_enemy.phase_2_damage_reduction
damage = CombatStats.apply_damage_reduction(damage, effective_dr)
```

### Special attack on low HP
The boss fires a guaranteed high-damage hit when first crossing the 50% HP threshold.

```gdscript
# Track whether the phase 2 trigger has already fired
var _boss_phase2_triggered: bool = false

func _check_boss_phase2(enemy_hp_before: int, enemy_hp_after: int) -> void:
    if _boss_phase2_triggered:
        return
    if current_enemy.phase_threshold <= 0.0:
        return
    var threshold_hp = int(current_enemy.max_hp * current_enemy.phase_threshold)
    if enemy_hp_before > threshold_hp and enemy_hp_after <= threshold_hp:
        # Boss just crossed the threshold; fire special attack
        _boss_phase2_triggered = true
        var special_damage = int(current_enemy.max_hp * 0.15)  # 15% of boss max HP
        special_damage = CombatStats.apply_damage_reduction(
            special_damage,
            Services.equipment.get_total_bonus("damage_reduction")
        )
        player_hp = max(0, player_hp - special_damage)
        Services.events.boss_special_attack.emit(special_damage)
        if player_hp <= 0:
            _player_died()
```

---

## 18.6 Dungeon UI Panel

```gdscript
# DungeonPanel.gd
extends VBoxContainer

func _ready() -> void:
    Services.events.dungeon_cleared.connect(_on_dungeon_cleared)
    _populate()

func _populate() -> void:
    for child in get_children():
        child.queue_free()

    var all_dungeons = GameData.dungeons.values()
    all_dungeons.sort_custom(func(a, b):
        return a.required_combat_level < b.required_combat_level
    )

    for dungeon in all_dungeons:
        var row = _create_dungeon_row(dungeon)
        add_child(row)

func _create_dungeon_row(dungeon: DungeonData) -> HBoxContainer:
    var row = HBoxContainer.new()

    var name_label = Label.new()
    name_label.text = dungeon.display_name
    name_label.size_flags_horizontal = Control.SIZE_EXPAND_FILL
    row.add_child(name_label)

    var req_label = Label.new()
    req_label.text = "Req. level %d" % dungeon.required_combat_level
    row.add_child(req_label)

    # Show clear count if the player has completed it before
    var clears = Services.combat.get_dungeon_clear_count(dungeon.resource_id)
    if clears > 0:
        var clear_label = Label.new()
        clear_label.text = "Cleared x%d" % clears
        clear_label.modulate = Color(0.4, 1.0, 0.5)
        row.add_child(clear_label)

    var enter_btn = Button.new()
    enter_btn.text = "Enter"
    var check = Services.combat.can_attempt_dungeon(dungeon.resource_id)
    enter_btn.disabled = not check["can_attempt"]
    if not check["can_attempt"]:
        enter_btn.tooltip_text = check["reason"]
    enter_btn.pressed.connect(
        func(): Services.combat.start_dungeon(dungeon.resource_id)
    )
    row.add_child(enter_btn)

    return row

func _on_dungeon_cleared(_dungeon_id: String, _rewards: Dictionary) -> void:
    _populate()
```

---

## 18.7 Dungeon Progression Ladder

Structure dungeons so each one unlocks access to a new tier of content:

| Dungeon | Required Level | Unique Reward | Content Unlocked |
|---------|---------------|--------------|-----------------|
| Goblin Stronghold | 20 | Goblin Shield | Goblin-area farming |
| Ice Cavern | 40 | Frost Ring | Ice-area enemies |
| Bandit Fortress | 55 | Bandit's Blade | Bandit-area enemies |
| Volcano Keep | 70 | Lava Core | Tier 4 Smithing ore |
| Final Citadel | 90 | Champion's Amulet | Endgame content |

Ensuring each dungeon's unique reward is used in at least one crafting recipe or provides
a meaningful stat bonus keeps the dungeons relevant beyond a single clear.

---

## Sources

[234] wiki.melvoridle.com/w/Combat_Guide -- dungeon structure and progression stages in Melvor

---

*Back to [Shop and Economy](17-shop-economy.md) | Back to [complete guide](../complete-guide.md)*
