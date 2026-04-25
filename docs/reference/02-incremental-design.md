# Reference 02: Incremental Game Design Theory

Covers: What makes incremental and idle games work, core loops, idle vs active balance,
progression curves, prestige, the math of scaling, and design principles for Melvor-style depth.

---

## 2.1 What Is an Incremental Game?

An incremental game is defined by gradual, often exponential accumulation of resources
through repetitive actions or automation. ⁽[¹⁵](citations.md#15)⁾ The genre has several sub-types:

| Type | Interaction | Examples |
|------|-------------|---------|
| Clicker | Active; clicking generates resources | Cookie Clicker |
| Idle | Passive; automation and check-ins | AdVenture Capitalist |
| Idle RPG | Both; active play alongside idle progress | Melvor Idle, RuneScape |

Melvor Idle combines all three: the player can act actively (choosing actions, managing
equipment, manual eating in combat) or leave the game running in the background.

The core loop from Wikipedia ⁽[¹⁵](citations.md#15)⁾:

> "The resulting gameplay loop often consists of periodically returning to the game to allocate
> accumulated currency toward upgrades, automation features, or progression milestones."

---

## 2.2 The Core Feedback Loop

Every incremental game is built on a core loop that the player repeats hundreds or thousands
of times. The loop must deliver instant feedback at every stage. ⁽[¹⁶](citations.md#16)⁾

```
+------------------------------------------------------+
|                    CORE LOOP                          |
|                                                       |
|   ACTION --> RESOURCE GAINED --> SPEND/INVEST        |
|      ^                                |               |
|      +------- STRONGER / FASTER <----+               |
|                                                       |
|  Example (Woodcutting):                               |
|  Chop tree -> Get Logs -> Use logs for Firemaking XP  |
|      ^                                |               |
|      +-- Higher Woodcutting = faster chop <----------+|
+------------------------------------------------------+
```

For a Melvor-style game, multiple interlocking loops are needed, not just one. ⁽[¹⁷](citations.md#17)⁾

- **Skill loop:** Train skill, get resources, craft equipment, train faster
- **Combat loop:** Fight enemies, get gold and drops, buy better food, fight stronger enemies
- **Mastery loop:** Repeat actions, raise mastery, unlock bonuses, repeat more efficiently
- **Meta loop:** Reach goals, unlock new content, repeat with new depth

---

## 2.3 Idle vs Active Balance

The best idle games offer value both when played actively and when left idle. ⁽[¹⁶](citations.md#16)⁾

| Mode | What the Player Does | What Makes It Feel Good |
|------|---------------------|------------------------|
| Active | Manually select actions, manage food in combat, choose crafting priority | Optimization, efficiency, discovery |
| Idle | Leave game running or close it | Returning to see progress, the "pile of loot" moment |
| Offline | Close game entirely | Welcome-back screen with a summary of gains |

Key design rule: active play should be more efficient than idle play, but idle play should
still feel meaningful. If active play is required to make any progress at all, players will
burn out. If idle play gives the same results as active play, active play has no purpose.

Melvor's solution ⁽[²²](citations.md#22)⁾ ⁽[²⁶](citations.md#26)⁾: most skills can run idle at full efficiency, but combat
requires food management and can result in death during offline sessions if not set up
correctly, so combat rewards active attention.

---

## 2.4 The Math of Idle Game Scaling

### Generator Cost Formula

From Kongregate's math analysis ⁽[¹⁸](citations.md#18)⁾, idle game costs follow exponential scaling:

```
cost_next = cost_base * growth_rate ^ owned
```

Example: Lemonade Stand in AdVenture Capitalist:

- `cost_base` = 3.738 gold
- `growth_rate` = 1.07 (7% more expensive each purchase)
- If 10 are owned: `cost_next = 3.738 * 1.07^10` which is approximately 7.35 gold

This creates a seesaw dynamic: early on, generators are affordable; late game, costs become
prohibitive and force strategic decisions.

### XP Curve Formula

For skill leveling in an idle RPG ⁽[³³](citations.md#33)⁾ ⁽[³⁴](citations.md#34)⁾:

```
xp_for_level(n) = base_xp * n^exponent
```

Popular choices ⁽[³⁵](citations.md#35)⁾:

- `exponent = 1.5`: moderate growth (suitable for idle RPGs with many skills)
- `exponent = 2.0`: quadratic (used in many JRPGs, steeper wall)
- `exponent = 1.2`: gentle growth (suitable for mastery systems)

Melvor Idle reaches level 99 at exactly 104,273,167 total XP. ⁽[²²](citations.md#22)⁾ This is achieved
with a formula close to RuneScape's published XP table.

**GDScript implementation:**

```gdscript
# XPSystem.gd
class_name XPSystem

# Returns XP required to reach a specific level from level 1
# Uses a RuneScape-inspired formula scaled for faster progression
static func xp_for_level(level: int) -> int:
    # Polynomial formula: sum of floor(n + 300 * 2^(n/7)) for n = 1 to level-1
    # Simplified version for cleaner numbers:
    var total: int = 0
    for n in range(1, level):
        total += floor(n + 300 * pow(2.0, float(n) / 7.0))
    return int(floor(total / 4.0))

# Returns what level a player is at given their total XP
static func level_for_xp(total_xp: int) -> int:
    for level in range(1, 100):  # check levels 1-99
        if xp_for_level(level + 1) > total_xp:
            return level
    return 99  # cap at 99

# Returns XP needed to go from current level to next
static func xp_to_next_level(current_level: int) -> int:
    if current_level >= 99:
        return 0  # maxed out
    return xp_for_level(current_level + 1) - xp_for_level(current_level)
```

### Prestige Formula

If prestige is implemented (optional but adds replay depth) ⁽[¹⁸](citations.md#18)⁾ ⁽[¹⁹](citations.md#19)⁾:

```
prestige_currency = (total_lifetime_earned ^ exponent) * multiplier
```

- Exponent typically 0.5 to 0.8 (diminishing returns encourages multiple cycles)
- Common approach: players earn 1 prestige token per N lifetime resources

---

## 2.5 Progression Curve Design

Visualizing the progression is essential for balance. ⁽[²⁰](citations.md#20)⁾ ⁽[³³](citations.md#33)⁾

| Stage | Hours Played | What Should Be Happening |
|-------|-------------|--------------------------|
| Early | 0-2h | Everything unlocks fast; constant "aha!" moments |
| Mid | 2-20h | Systems interact; complexity builds; goals are clear |
| Late | 20-100h | Slow mastery grind; optimization; completionism |
| End | 100h+ | Final goals, prestige, or expansion content |

A common design mistake is a "grind wall" where nothing interesting happens for multiple hours.
The solution is to space unlocks evenly across play time rather than tying them only to skill level.

Melvor's approach ⁽[²⁷](citations.md#27)⁾: every 10 levels in a skill unlocks a new item tier or ability.
Even within a single hour of play, the player unlocks something new.

---

## 2.6 Resource Economy Design

Multiple interacting resources create meaningful decisions. ⁽[¹⁷](citations.md#17)⁾

```
PRIMARY RESOURCES (abundant, used for everything):
  Logs, Fish, Ores, Herbs, Runes

SECONDARY RESOURCES (require processing):
  Bars (from ores), Potions (from herbs)

TERTIARY RESOURCES (rare, gate progression):
  Equipment, rare drops, dungeon items

CURRENCY (universal exchange):
  Gold
```

Key principle: every resource should have at least two uses.

- Logs: Firemaking XP, Fletching arrows, or sell for gold
- Fish: Cooking food (HP regen) or sell for gold

This creates interesting decisions: process this material or sell it; train Firemaking now
or save logs for Fletching.

---

## 2.7 Unlocking Content

Gate progression by skill level, not by time alone. ⁽[²⁷](citations.md#27)⁾ This gives players agency
over their own progression path.

```gdscript
# ContentGate.gd
# Check if a player meets the requirements to unlock or access content
static func can_access(skill_name: String, required_level: int) -> bool:
    return SkillManager.get_skill_level(skill_name) >= required_level

# Examples of gates in Melvor style:
# Mining level 1:  Rocks (Copper/Tin)
# Mining level 10: Iron Rocks
# Mining level 20: Coal Rocks
# Mining level 30: Mithril Rocks
# Woodcutting level 1:  Normal Trees
# Woodcutting level 25: Willow Trees
# Woodcutting level 45: Teak Trees
```

Locked content should be shown grayed out with the requirement visible. This gives players
goals to work toward and motivates continued play.

---

## 2.8 Making Numbers Feel Satisfying

Incremental games depend on making numbers feel satisfying to watch grow. ⁽[¹⁹](citations.md#19)⁾ ⁽[¹⁶](citations.md#16)⁾

1. **Format large numbers well.** Show "1.23M" not "1230000".
2. **Animate number changes.** A quick "+42 XP" popup feels better than a silent update.
3. **Show rates.** "42 Logs/hour" or "1.2k XP/hr" helps players understand progression.
4. **Frequent milestones.** A level-up every 10 minutes early on, not once a day.
5. **Completion logs.** Show how close the player is to 100% completion.

```gdscript
# NumberFormatter.gd -- utility for formatting large numbers
class_name NumberFormatter

static func format(value: float) -> String:
    if value >= 1_000_000_000:
        return "%.2fB" % (value / 1_000_000_000.0)
    elif value >= 1_000_000:
        return "%.2fM" % (value / 1_000_000.0)
    elif value >= 1_000:
        return "%.1fK" % (value / 1_000.0)
    else:
        return str(int(value))

# Usage:
# NumberFormatter.format(1234567) -> "1.23M"
# NumberFormatter.format(42500)   -> "42.5K"
# NumberFormatter.format(999)     -> "999"
```

---

## Sources

[15] en.wikipedia.org/wiki/Incremental_game -- definition, genre history
[16] apptrove.com/how-to-make-an-idle-game -- idle vs active balance, UI best practices
[17] medium.com/tindalos-games idle-vs-incremental-vs-tycoon -- design philosophy
[18] blog.kongregate.com/the-math-of-idle-games-part-i -- cost formulas, prestige math
[19] medium.com/@tommcfly2025 clicker-games-incremental-system-architecture -- numbers, psychology
[20] gamedeveloper.com/design/lessons-of-my-first-incremental-game -- designer lessons
[22] wiki.melvoridle.com/w/Skills -- skill count and level caps
[26] wiki.melvoridle.com/w/Offline_Progression -- offline system documentation
[27] wiki.melvoridle.com/w/What_to_level_first -- content gate examples from Melvor
[33] davideaversa.it/blog/gamedesign-math-rpg-level-based-progression -- XP curve math
[34] pavcreations.com/level-systems-and-character-growth-in-rpg-games -- curve types
[35] nationalcalculatorauthority.com/player-progression-curve-calculator -- formula reference

---

*Back to [Godot Basics](01-godot-basics.md) | Next: [Melvor Analysis](03-melvor-analysis.md)*
