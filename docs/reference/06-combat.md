# Reference 06: Combat System

Covers: Tick-based auto-combat, stats calculation, equipment system, enemy data,
combat areas, dungeons, special attacks, Auto Eat, and offline combat simulation.

---

## 6.1 Combat Architecture Overview

Melvor's combat is tick-based, not real-time. ⁽[²⁴](citations.md#24)⁾ Every 0.6 seconds (the attack tick),
each combatant checks whether its attack bar is full, then attacks. This makes the math
predictable and offline simulation trivial.

```
Combat Loop (runs every tick = 0.6 seconds):
  1. Player attack bar += player_attack_speed * tick
     -> If full: player attacks -> deal damage -> empty bar
  2. Enemy attack bar += enemy_attack_speed * tick
     -> If full: enemy attacks -> deal damage -> empty bar
  3. Check Auto Eat threshold -> heal if HP below threshold
  4. Check death conditions -> stop combat if either side is dead
  5. Check enemy HP -> if 0: process loot, start next enemy
```

---

## 6.2 Combat Stats and Formulas

```gdscript
# CombatStats.gd -- calculates all derived combat stats
class_name CombatStats

# --- ACCURACY (chance to hit) ---
# Higher attack level plus better weapon equals higher accuracy
static func calculate_accuracy(attack_level: int, weapon_attack_bonus: int) -> int:
    # RuneScape-style formula (simplified)
    # "Effective level" = actual level + equipment bonus
    var effective_level = attack_level + weapon_attack_bonus
    return int(0.5 * effective_level * (effective_level + 64))

# --- MAX HIT (maximum damage per attack) ---
static func calculate_max_hit(strength_level: int, weapon_strength_bonus: int) -> int:
    var effective_strength = strength_level + weapon_strength_bonus
    return int(0.5 * effective_strength * (effective_strength + 64) / 640.0)

# --- CHANCE TO HIT (0.0 to 1.0) ---
static func calculate_hit_chance(attacker_accuracy: int, defender_defence: int) -> float:
    if attacker_accuracy > defender_defence:
        return 1.0 - (defender_defence + 2.0) / (2.0 * attacker_accuracy + 2.0)
    else:
        return attacker_accuracy / (2.0 * defender_defence + 2.0)

# --- DAMAGE REDUCTION ---
static func apply_damage_reduction(raw_damage: int, damage_reduction_percent: float) -> int:
    return int(raw_damage * (1.0 - damage_reduction_percent / 100.0))

# --- CALCULATE ACTUAL DAMAGE FOR ONE HIT ---
static func roll_damage(max_hit: int, hit_chance: float, crit_chance: float = 0.0) -> int:
    # Did the attack land?
    if randf() > hit_chance:
        return 0  # miss

    # Roll damage between 0 and max_hit
    var damage = randi_range(0, max_hit)

    # Critical hit (50% bonus damage)
    if randf() < crit_chance:
        damage = int(damage * 1.5)

    return damage
```

---

## 6.3 Equipment System

```gdscript
# EquipmentData.gd -- defines a piece of equipment
class_name EquipmentData
extends Resource

@export var resource_id: String = ""
@export var display_name: String = ""
@export var description: String = ""
@export var icon: Texture2D

# Equipment slot
enum Slot { HELMET, BODY, LEGS, GLOVES, BOOTS, WEAPON, SHIELD, AMMO, RING, AMULET }
@export var slot: Slot = Slot.WEAPON

# Combat stat bonuses
@export var attack_bonus: int = 0
@export var strength_bonus: int = 0
@export var defence_bonus: int = 0
@export var ranged_attack_bonus: int = 0
@export var ranged_strength_bonus: int = 0
@export var magic_attack_bonus: int = 0
@export var magic_damage_bonus: float = 0.0
@export var damage_reduction: float = 0.0   # percentage

# Special attack
@export var has_special_attack: bool = false
@export var special_attack_chance: float = 0.0
@export var special_attack_id: String = ""

# Requirements
@export var required_attack_level: int = 1
@export var required_defence_level: int = 1
```

```gdscript
# EquipmentManager.gd -- manages equipped items
class_name EquipmentManager

var _equipped: Dictionary = {}

func _init() -> void:
    for slot in EquipmentData.Slot.values():
        _equipped[slot] = null

func equip(item_id: String) -> bool:
    var item_data = GameData.get_item(item_id)
    if not item_data is EquipmentData:
        return false

    # Check requirements
    if Services.skills.get_level("attack") < item_data.required_attack_level:
        return false
    if Services.skills.get_level("defence") < item_data.required_defence_level:
        return false

    # Return current item in that slot to the bank
    var current = _equipped[item_data.slot]
    if current != null:
        Services.inventory.add_item(current, 1)

    # Equip new item (remove from bank)
    if not Services.inventory.remove_item(item_id, 1):
        return false

    _equipped[item_data.slot] = item_id
    return true

func unequip(slot: EquipmentData.Slot) -> void:
    var item_id = _equipped[slot]
    if item_id == null:
        return
    Services.inventory.add_item(item_id, 1)
    _equipped[slot] = null

func get_equipped(slot: EquipmentData.Slot) -> String:
    return _equipped.get(slot, "")

func get_total_bonus(stat_name: String) -> int:
    var total: int = 0
    for slot in _equipped:
        var item_id = _equipped[slot]
        if item_id == null:
            continue
        var item_data = GameData.get_item(item_id)
        if item_data is EquipmentData:
            total += item_data.get(stat_name, 0)
    return total

func serialize() -> Dictionary:
    return _equipped.duplicate()

func deserialize(data: Dictionary) -> void:
    _equipped = data.duplicate()
```

---

## 6.4 Enemy Data

```gdscript
# EnemyData.gd
class_name EnemyData
extends Resource

@export var resource_id: String = ""
@export var display_name: String = ""
@export var icon: Texture2D
@export var combat_level: int = 1

# Stats
@export var max_hp: int = 10
@export var attack_level: int = 1
@export var strength_level: int = 1
@export var defence_level: int = 1
@export var attack_speed: float = 2.4     # seconds per attack
@export var attack_bonus: int = 0
@export var strength_bonus: int = 0
@export var defence_bonus: int = 0
@export var damage_reduction: float = 0.0

# Loot table
@export var loot_table: Array[LootEntry] = []
@export var guaranteed_gold_min: int = 1
@export var guaranteed_gold_max: int = 5

@export var area_id: String = ""
```

---

## 6.5 Complete CombatService

```gdscript
# CombatService.gd
class_name CombatService
extends RefCounted

const COMBAT_TICK: float = 0.6

# Current state
var is_in_combat: bool = false
var current_enemy: EnemyData = null
var player_hp: int = 0
var enemy_hp: int = 0
var player_attack_bar: float = 0.0
var enemy_attack_bar: float = 0.0
var tick_timer: float = 0.0

# Dungeon state (null if not in a dungeon)
var current_dungeon: DungeonData = null
var dungeon_enemies_remaining: Array = []

# Auto Eat settings
var auto_eat_threshold: float = 0.4
var food_item_id: String = ""

func _init() -> void:
    player_hp = _get_max_hp()

func tick(delta: float) -> void:
    if not is_in_combat:
        return

    tick_timer += delta

    while tick_timer >= COMBAT_TICK:
        tick_timer -= COMBAT_TICK
        _run_combat_tick()

func _run_combat_tick() -> void:
    var player_speed = _get_player_attack_speed()
    var enemy_speed = current_enemy.attack_speed

    player_attack_bar += COMBAT_TICK / player_speed
    enemy_attack_bar += COMBAT_TICK / enemy_speed

    if player_attack_bar >= 1.0:
        player_attack_bar = 0.0
        _player_attack()

    if enemy_attack_bar >= 1.0:
        enemy_attack_bar = 0.0
        _enemy_attack()

    _check_auto_eat()

func _player_attack() -> void:
    var attack_lvl = Services.skills.get_level("attack")
    var strength_lvl = Services.skills.get_level("strength")
    var weapon_attack_bonus = Services.equipment.get_total_bonus("attack_bonus")
    var weapon_strength_bonus = Services.equipment.get_total_bonus("strength_bonus")

    var accuracy = CombatStats.calculate_accuracy(attack_lvl, weapon_attack_bonus)
    var max_hit = CombatStats.calculate_max_hit(strength_lvl, weapon_strength_bonus)
    var defence = CombatStats.calculate_accuracy(
        current_enemy.defence_level, current_enemy.defence_bonus
    )
    var hit_chance = CombatStats.calculate_hit_chance(accuracy, defence)

    var damage = CombatStats.roll_damage(max_hit, hit_chance)
    damage = CombatStats.apply_damage_reduction(damage, current_enemy.damage_reduction)

    enemy_hp = max(0, enemy_hp - damage)

    _grant_combat_xp(damage)

    Services.events.combat_tick.emit(damage, 0, player_hp, enemy_hp)

    if enemy_hp <= 0:
        _enemy_died()

func _enemy_attack() -> void:
    var enemy_accuracy = CombatStats.calculate_accuracy(
        current_enemy.attack_level, current_enemy.attack_bonus
    )
    var enemy_max_hit = CombatStats.calculate_max_hit(
        current_enemy.strength_level, current_enemy.strength_bonus
    )
    var player_defence_lvl = Services.skills.get_level("defence")
    var player_defence_bonus = Services.equipment.get_total_bonus("defence_bonus")
    var player_defence = CombatStats.calculate_accuracy(player_defence_lvl, player_defence_bonus)
    var player_dr = Services.equipment.get_total_bonus("damage_reduction")

    var hit_chance = CombatStats.calculate_hit_chance(enemy_accuracy, player_defence)
    var damage = CombatStats.roll_damage(enemy_max_hit, hit_chance)
    damage = CombatStats.apply_damage_reduction(damage, player_dr)

    player_hp = max(0, player_hp - damage)
    Services.events.player_attacked.emit(damage, player_hp)
    Services.events.combat_tick.emit(0, damage, player_hp, enemy_hp)

    if player_hp <= 0:
        _player_died()

func _check_auto_eat() -> void:
    if food_item_id == "" or food_item_id == null:
        return

    var max_hp = _get_max_hp()
    var hp_threshold = int(max_hp * auto_eat_threshold)

    if player_hp < hp_threshold:
        var food_data = GameData.get_item(food_item_id)
        if food_data and Services.inventory.has_item(food_item_id):
            Services.inventory.remove_item(food_item_id, 1)
            player_hp = min(max_hp, player_hp + food_data.get("heal_amount", 10))

func _grant_combat_xp(damage: int) -> void:
    # HP XP equals 1.3% of damage dealt
    Services.skills.add_xp("hitpoints", damage * 0.013)
    Services.skills.add_xp("attack", damage * 0.3)
    Services.skills.add_xp("strength", damage * 0.3)

func _enemy_died() -> void:
    var loot = _roll_loot(current_enemy.loot_table)
    var gold = randi_range(current_enemy.guaranteed_gold_min, current_enemy.guaranteed_gold_max)
    loot["gold"] = loot.get("gold", 0) + gold

    for item_id in loot:
        Services.inventory.add_item(item_id, loot[item_id])

    Services.events.enemy_defeated.emit(current_enemy.resource_id, loot)

    if current_dungeon != null:
        _advance_dungeon()
    else:
        # Restart with same enemy for area farming
        enemy_hp = current_enemy.max_hp
        player_attack_bar = 0.0
        enemy_attack_bar = 0.0

func _player_died() -> void:
    is_in_combat = false
    current_enemy = null
    player_hp = _get_max_hp()
    Services.events.player_died.emit()

func _get_max_hp() -> int:
    var hp_level = Services.skills.get_level("hitpoints")
    return hp_level * 10  # 10 HP per level; level 1 = 10 HP, level 99 = 990 HP

func _get_player_attack_speed() -> float:
    var weapon_id = Services.equipment.get_equipped(EquipmentData.Slot.WEAPON)
    if weapon_id == "":
        return 2.4  # unarmed
    var weapon = GameData.get_item(weapon_id)
    return weapon.get("attack_speed", 2.4)

func _roll_loot(loot_table: Array) -> Dictionary:
    var results: Dictionary = {}
    for entry in loot_table:
        if randf() <= entry.chance:
            results[entry.item_id] = results.get(entry.item_id, 0) + \
                randi_range(entry.min_quantity, entry.max_quantity)
    return results

# --- PUBLIC API ---

func start_fight(enemy_id: String) -> void:
    var enemy_data = GameData.get_enemy(enemy_id)
    if enemy_data == null:
        return
    current_enemy = enemy_data
    enemy_hp = enemy_data.max_hp
    player_attack_bar = 0.0
    enemy_attack_bar = 0.0
    is_in_combat = true
    Services.events.combat_started.emit(enemy_id)

func stop_combat() -> void:
    is_in_combat = false
    current_enemy = null

# --- OFFLINE SIMULATION ---

func simulate_offline(elapsed_seconds: float) -> Dictionary:
    if not is_in_combat or current_enemy == null:
        return {}

    var player_dps = _estimate_player_dps()
    var enemy_effective_hp = current_enemy.max_hp

    var time_per_kill = enemy_effective_hp / max(player_dps, 0.001)
    var kills = int(elapsed_seconds / time_per_kill)

    var total_loot: Dictionary = {}
    var total_xp_gained: float = 0.0

    for _i in range(kills):
        var loot = _roll_loot(current_enemy.loot_table)
        for item_id in loot:
            Services.inventory.add_item(item_id, loot[item_id])
            total_loot[item_id] = total_loot.get(item_id, 0) + loot[item_id]
        var avg_damage = enemy_effective_hp * 1.2
        Services.skills.add_xp("hitpoints", avg_damage * 0.013)
        total_xp_gained += avg_damage * 0.013

    return {"kills": kills, "loot": total_loot, "xp": total_xp_gained}

func _estimate_player_dps() -> float:
    var strength_lvl = Services.skills.get_level("strength")
    var max_hit = CombatStats.calculate_max_hit(
        strength_lvl, Services.equipment.get_total_bonus("strength_bonus")
    )
    var weapon_speed = _get_player_attack_speed()
    return (max_hit * 0.5) / weapon_speed

# --- SERIALIZATION ---

func serialize() -> Dictionary:
    return {
        "is_in_combat": is_in_combat,
        "current_enemy_id": current_enemy.resource_id if current_enemy else "",
        "player_hp": player_hp,
        "food_item_id": food_item_id,
        "auto_eat_threshold": auto_eat_threshold,
    }

func deserialize(data: Dictionary) -> void:
    player_hp = data.get("player_hp", _get_max_hp())
    food_item_id = data.get("food_item_id", "")
    auto_eat_threshold = data.get("auto_eat_threshold", 0.4)

    var enemy_id = data.get("current_enemy_id", "")
    if data.get("is_in_combat", false) and enemy_id != "":
        start_fight(enemy_id)
```

---

## 6.6 Dungeon System

```gdscript
# DungeonData.gd
class_name DungeonData
extends Resource

@export var resource_id: String = ""
@export var display_name: String = ""
@export var description: String = ""
@export var required_level: int = 1
@export var enemy_sequence: Array[String] = []
@export var boss_id: String = ""
@export var rewards: Array[LootEntry] = []
```

```gdscript
# In CombatService, dungeon management:
func start_dungeon(dungeon_id: String) -> void:
    var dungeon = GameData.get_dungeon(dungeon_id)
    if dungeon == null:
        return
    current_dungeon = dungeon
    dungeon_enemies_remaining = dungeon.enemy_sequence.duplicate()
    dungeon_enemies_remaining.append(dungeon.boss_id)  # boss is last
    _start_next_dungeon_enemy()

func _start_next_dungeon_enemy() -> void:
    if dungeon_enemies_remaining.is_empty():
        _dungeon_cleared()
        return
    var next_enemy_id = dungeon_enemies_remaining.pop_front()
    start_fight(next_enemy_id)

func _advance_dungeon() -> void:
    _start_next_dungeon_enemy()

func _dungeon_cleared() -> void:
    for reward_entry in current_dungeon.rewards:
        if randf() <= reward_entry.chance:
            Services.inventory.add_item(
                reward_entry.item_id,
                randi_range(reward_entry.min_quantity, reward_entry.max_quantity)
            )
    Services.events.dungeon_cleared.emit(current_dungeon.resource_id, {})
    current_dungeon = null
    is_in_combat = false
```

---

## Sources

[24] wiki.melvoridle.com/w/Combat -- tick-based combat, attack mechanics, XP rates
[25] wiki.melvoridle.com/w/Combat_Guide -- progression stages, gear recommendations

---

*Back to [Skills and Progression](05-skills-progression.md) | Next: [Crafting and Resources](07-crafting-resources.md)*
