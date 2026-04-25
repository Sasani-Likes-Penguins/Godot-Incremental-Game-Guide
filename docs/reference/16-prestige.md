# Reference 16: Prestige System

Covers: Prestige design theory, what resets and what persists, the prestige currency
formula, a complete PrestigeService implementation, and balancing multiple prestige cycles.

---

## 16.1 What Prestige Is

Prestige is a voluntary reset of the player's progress in exchange for permanent bonuses
that persist across all future runs. ⁽[²²⁸](citations.md#228)⁾ ⁽[²²⁹](citations.md#229)⁾

The Wikipedia definition: ⁽[²²⁸](citations.md#228)⁾

> "Some incremental games feature a system where one can reset their progress to gain
> some advantage on their next playthrough. This concept is similar to the New Game Plus
> feature of games in other genres, with the difference being that incremental games
> typically provide special prestige rewards that do not disappear, even after subsequent
> resets."

The result is a new gameplay loop: when progress slows, the player resets to make
future runs faster. The game is completed many times, each run shorter and more
powerful than the last.

---

## 16.2 What Resets vs What Persists

Designing what survives a prestige reset requires care. Too much carries over and the
reset feels meaningless. Too little and the reset feels punishing.

### Typically resets

- All skill levels (back to 1)
- All item mastery levels (back to 1)
- All inventory and bank items
- All crafted equipment (unequipped and removed)
- Gold
- Combat area progress (back to earliest area)

### Typically persists

- Prestige currency (the reward for resetting)
- Prestige upgrades purchased with prestige currency
- Achievements (completion log remains intact)
- Any one-time cosmetic unlocks
- The player's understanding of the game (runs feel fast because the player already knows the efficient path)

A good rule of thumb: anything that represents player skill and knowledge persists;
anything that represents in-game resources resets. ⁽[²³⁰](citations.md#230)⁾

---

## 16.3 Prestige Currency Formula

The standard prestige formula from Kongregate's math series: ⁽[²³¹](citations.md#231)⁾

```
prestige_currency = floor( (lifetime_xp_earned ^ exponent) * multiplier )
```

Recommended values:

- `exponent` = 0.5 to 0.8 (values closer to 0.5 create diminishing returns that
  encourage multiple cycles; values closer to 1.0 reward grinding a single long run)
- `multiplier` = tuned to produce 1-10 prestige currency on a fresh first run,
  scaling to hundreds on later runs

The mathematical consequence: ⁽[²³¹](citations.md#231)⁾ to double the prestige currency earned,
the player must earn four times as much total XP (for exponent 0.5). This means short
early resets are always worthwhile relative to a single long run.

```gdscript
# In PrestigeService.gd
static func calculate_prestige_currency(lifetime_xp: float) -> int:
    # exponent = 0.6, multiplier = 0.001 (tune to taste)
    # With these values: 100,000 lifetime XP -> floor(100000^0.6 * 0.001) = floor(2.5) = 2
    # With 10,000,000 XP -> floor(10000000^0.6 * 0.001) = floor(63) = 63
    var exponent: float = 0.6
    var multiplier: float = 0.001
    return int(floor(pow(lifetime_xp, exponent) * multiplier))
```

---

## 16.4 Complete PrestigeService

```gdscript
# PrestigeService.gd
class_name PrestigeService
extends RefCounted

# Persistent state (survives resets)
var prestige_count: int = 0            # how many times prestige has been performed
var prestige_currency: int = 0         # current unspent prestige tokens
var total_prestige_currency_earned: int = 0
var purchased_upgrades: Dictionary = {}  # upgrade_id -> level

# Calculated at prestige time
var lifetime_xp_earned: float = 0.0   # accumulated across all runs

func _init() -> void:
    pass

# --- PRESTIGE CALCULATION ---

func get_prestige_preview() -> int:
    # Show the player how much prestige currency a reset would give right now
    _update_lifetime_xp()
    return calculate_prestige_currency(lifetime_xp_earned)

func _update_lifetime_xp() -> void:
    # Sum XP across all skills
    var total: float = 0.0
    var skill_ids = ["woodcutting", "mining", "fishing", "cooking",
                     "smithing", "firemaking", "crafting",
                     "attack", "strength", "defence", "hitpoints"]
    for skill_id in skill_ids:
        total += Services.skills.get_xp(skill_id)
    lifetime_xp_earned += total  # add this run's XP to the lifetime total

static func calculate_prestige_currency(lifetime_xp: float) -> int:
    var exponent: float = 0.6
    var multiplier: float = 0.001
    return int(floor(pow(max(lifetime_xp, 1.0), exponent) * multiplier))

# --- PERFORMING A PRESTIGE RESET ---

func perform_prestige() -> void:
    var earned = get_prestige_preview()
    if earned <= 0:
        # Not enough progress to be worth resetting
        print("Not enough progress for a meaningful prestige.")
        return

    # Grant prestige currency
    prestige_currency += earned
    total_prestige_currency_earned += earned
    prestige_count += 1

    # Reset all non-persistent game state
    _reset_game_state()

    # Notify the UI
    Services.events.prestige_performed.emit(prestige_count, earned)
    print("Prestige #", prestige_count, " performed. Earned ", earned, " prestige tokens.")

func _reset_game_state() -> void:
    # Reset all skills to level 1 with 0 XP
    Services.skills.reset_all()

    # Clear the bank entirely
    Services.inventory.clear_all()

    # Reset combat
    Services.combat.stop_combat()

    # Clear crafting queues
    Services.crafting.stop_all()

    # Notify other systems that a reset occurred
    Services.events.game_reset.emit()

# --- PRESTIGE UPGRADES ---

func get_upgrade_level(upgrade_id: String) -> int:
    return purchased_upgrades.get(upgrade_id, 0)

func can_afford_upgrade(upgrade_id: String) -> bool:
    var upgrade = GameData.get_prestige_upgrade(upgrade_id)
    if upgrade == null:
        return false
    var current_level = get_upgrade_level(upgrade_id)
    var cost = upgrade.get_cost(current_level)
    return prestige_currency >= cost

func purchase_upgrade(upgrade_id: String) -> bool:
    if not can_afford_upgrade(upgrade_id):
        return false
    var upgrade = GameData.get_prestige_upgrade(upgrade_id)
    var current_level = get_upgrade_level(upgrade_id)
    var cost = upgrade.get_cost(current_level)
    prestige_currency -= cost
    purchased_upgrades[upgrade_id] = current_level + 1
    Services.events.prestige_upgrade_purchased.emit(upgrade_id, current_level + 1)
    return true

# Returns a multiplier for the given stat, based on purchased prestige upgrades
func get_bonus_multiplier(stat: String) -> float:
    var multiplier: float = 1.0
    for upgrade_id in purchased_upgrades:
        var upgrade = GameData.get_prestige_upgrade(upgrade_id)
        if upgrade and upgrade.stat == stat:
            var level = purchased_upgrades[upgrade_id]
            multiplier += upgrade.bonus_per_level * level
    return multiplier

# --- SERIALIZATION ---

func serialize() -> Dictionary:
    return {
        "prestige_count": prestige_count,
        "prestige_currency": prestige_currency,
        "total_prestige_currency_earned": total_prestige_currency_earned,
        "lifetime_xp_earned": lifetime_xp_earned,
        "purchased_upgrades": purchased_upgrades.duplicate(),
    }

func deserialize(data: Dictionary) -> void:
    prestige_count = data.get("prestige_count", 0)
    prestige_currency = data.get("prestige_currency", 0)
    total_prestige_currency_earned = data.get("total_prestige_currency_earned", 0)
    lifetime_xp_earned = data.get("lifetime_xp_earned", 0.0)
    purchased_upgrades = data.get("purchased_upgrades", {}).duplicate()
```

Add the new signals to `EventBus.gd`:

```gdscript
signal prestige_performed(prestige_count: int, currency_earned: int)
signal prestige_upgrade_purchased(upgrade_id: String, new_level: int)
signal game_reset()
```

Add required reset methods to `SkillService` and `InventoryService`:

```gdscript
# In SkillService.gd:
func reset_all() -> void:
    _initialize_skills()  # re-initializes all skills to level 1 with 0 XP

# In InventoryService.gd:
func clear_all() -> void:
    _bank.clear()

# In CraftingService.gd:
func stop_all() -> void:
    _active_sessions.clear()
```

---

## 16.5 Prestige Upgrade Examples

Design upgrades that make future runs meaningfully faster:

| Upgrade ID | Stat Affected | Bonus per Level | Max Level | Cost (first level) |
|-----------|--------------|----------------|-----------|-------------------|
| `xp_multiplier` | All skill XP | +10% | 10 | 5 tokens |
| `action_speed` | All action times | -5% | 10 | 5 tokens |
| `bank_slots` | Max bank slots | +25 | 5 | 3 tokens |
| `starting_level` | Starting skill level | +1 | 10 | 10 tokens |
| `gold_multiplier` | Gold from combat | +15% | 10 | 5 tokens |
| `mastery_speed` | Mastery XP rate | +10% | 10 | 8 tokens |

Apply prestige bonuses in `SkillService.add_xp()`:

```gdscript
func add_xp(skill_id: String, amount: float) -> void:
    if not _skills.has(skill_id):
        return
    # Apply prestige XP multiplier
    var multiplied = amount * Services.prestige.get_bonus_multiplier("xp_multiplier")
    _skills[skill_id]["xp"] += multiplied
    Services.events.skill_xp_gained.emit(skill_id, multiplied, _skills[skill_id]["xp"])
    _process_level_ups(skill_id)
```

---

## 16.6 When to Suggest Prestige to the Player

A prestige prompt should appear when the player's progress meaningfully slows down.
A practical trigger:

```gdscript
# Check in the global tick (every 60 seconds)
func _check_prestige_suggestion() -> void:
    var preview = Services.prestige.get_prestige_preview()
    if preview < 1:
        return  # not enough for even one token

    # Suggest prestige if the player would gain at least 3 tokens
    # and has been playing this run for at least 30 minutes
    var run_time = Services.prestige.get_current_run_time()
    if preview >= 3 and run_time > 1800.0:  # 1800 seconds = 30 minutes
        Services.events.prestige_suggested.emit(preview)
```

---

## Sources

[228] wikipedia.org/wiki/Incremental_game -- prestige definition and New Game Plus comparison
[229] gridinc.co.za/blog/idle-games-best-practices -- prestige timing and strategy
[230] medium.com/@tommcfly2025 clicker-games-incremental-system-architecture -- prestige implementation
[231] blog.kongregate.com/the-math-of-idle-games-part-iii -- prestige currency formula and math

---

*Back to [Achievements](15-achievements.md) | Next: [Shop and Economy](17-shop-economy.md)*
