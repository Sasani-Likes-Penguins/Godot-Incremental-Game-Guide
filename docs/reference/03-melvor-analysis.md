# Reference 03: Melvor Idle System Analysis

Covers: How Melvor Idle's systems actually work, including skills, mastery, combat triangle,
dungeons, and offline progression, so those mechanics can be replicated in a new game.

---

## 3.1 Melvor Idle at a Glance

Melvor Idle is described as "a feature-rich, idle/incremental game combining a distinctly
familiar feel with a fresh gameplay experience." ⁽[²⁸](citations.md#28)⁾ It is heavily inspired by
RuneScape but reimagined as a single-player idle RPG.

Key figures ⁽[²²](citations.md#22)⁾:

- 29 skills total (9 combat, 20 non-combat) in the full game
- Each skill reaches **level 120** (104,273,167 total XP at max)
- Abyssal levels extend to **level 60** beyond that
- Every non-combat skill has a **Mastery** system on top of skill XP
- True offline progression up to 24 hours

---

## 3.2 The Two Skill Tracks

Every non-combat skill in Melvor has two parallel progression tracks. ⁽[²³](citations.md#23)⁾

### Track 1: Skill XP and Skill Level

- Gained by performing actions in that skill
- Increases skill level from 1 to 99, then to 120
- Higher skill level unlocks access to higher-tier content (better trees, ore, recipes)

### Track 2: Mastery (per-item)

- Each individual item within a skill has its own mastery level from 0 to 99 ⁽[²³](citations.md#23)⁾
- In Woodcutting, Oak Trees have their own mastery separate from Maple Trees
- Mastery level on an item gives that specific item bonuses:
  - Reduced action time
  - Increased resource yield
  - Reduced resource cost (for crafting skills)

This means even after reaching the maximum Woodcutting skill level, a player can still
meaningfully progress by raising mastery on every tree type.

### Mastery Pool

There is also a **Mastery Pool** per skill. ⁽[²³](citations.md#23)⁾

- 25% of all mastery XP earned goes into a shared pool for that skill
- The pool can be spent to level up mastery on any item in the skill
- Pool checkpoints at 10%, 25%, 50%, and 95% unlock skill-wide bonuses (for example, +5% XP globally for that skill)

The two-track system is what gives Melvor its extraordinary depth. Players find new mastery
goals long after hitting level 99 in a skill.

---

## 3.3 Non-Combat Skill Categories

### Gathering Skills (produce resources from the world)

| Skill | What It Does | Key Mechanic |
|-------|-------------|--------------|
| Woodcutting | Chop trees for logs | Nests containing rare bird eggs or gear |
| Mining | Mine rocks for ores and gems | Chance for gem drops |
| Fishing | Catch fish | Chance for treasure chests |
| Farming | Plant and harvest crops and herbs | Separate timer per plot |
| Thieving | Pickpocket NPCs for gold and items | Risk of stun or failure |
| Agility | Run obstacle courses | Passive bonuses per completed course |

### Artisan Skills (consume resources to create items)

| Skill | What It Does | Chain |
|-------|-------------|-------|
| Smithing | Bars into weapons and armor | Ore, smelt, bar, smith |
| Crafting | Leather and gems into jewelry and armor | Raw materials into finished gear |
| Fletching | Logs and feathers into arrows | Wood into arrow shafts, then tips added |
| Cooking | Raw food into cooked food | Critical for combat HP regeneration |
| Herblore | Herbs into potions | Provides skill and combat buffs |
| Runecrafting | Rune essence into runes | Provides runes for Magic skill |

### Support Skills

| Skill | What It Does |
|-------|-------------|
| Firemaking | Burn logs for XP and some bonuses |
| Astrology | Study constellations for global buffs to other skills |
| Township | Manage a town for passive resource income |

---

## 3.4 Combat System

Combat progression is the spine of Melvor; all other skills ultimately feed into making
combat more effective. ⁽[²⁵](citations.md#25)⁾ The combat guide states:

> "Progression in Melvor Idle primarily revolves around combat; while there is of course
> progression in all of the non-combat skills, that progression all serves to make you
> better at combat."

### Combat Skills (9 total)

| Skill | Role |
|-------|------|
| Attack | Melee accuracy (chance to hit) |
| Strength | Melee max hit (damage ceiling) |
| Defence | Damage reduction |
| Hitpoints | Maximum HP |
| Ranged | Ranged accuracy and damage |
| Magic | Magic accuracy and damage |
| Prayer | Prayer points for temporary combat buffs |
| Slayer | Unlocks slayer tasks and special areas |

HP XP is gained at 1.3% of damage dealt, regardless of combat style. ⁽[²⁴](citations.md#24)⁾

### Combat Level

Players start at combat level 3 and can reach level 126 (or 153 with expansions). ⁽[²⁴](citations.md#24)⁾
Combat level is an approximation of overall power, combining all combat skills.

### Attack Styles

Players choose one of three combat styles per fight. ⁽[²⁴](citations.md#24)⁾

- **Melee:** Uses Attack and Strength; highest single-target damage
- **Ranged:** Uses Ranged skill; requires arrows or ammo
- **Magic:** Uses Magic skill; requires runes from Runecrafting

### Auto-Combat Mechanics

Combat runs automatically. ⁽[²⁴](citations.md#24)⁾

1. The player selects an area or enemy and clicks Fight.
2. The attack bar fills up; when full, the player attacks.
3. The enemy's attack bar fills up; when full, the enemy attacks.
4. Auto Eat triggers if HP drops below a set threshold (upgradeable).
5. Combat continues until the enemy dies, the player dies, or the player runs away.

Special attacks are available on high-level weapons with a percent chance to proc. ⁽[²⁴](citations.md#24)⁾
Critical hits with specific equipment deal 50% bonus damage. ⁽[²⁴](citations.md#24)⁾

---

## 3.5 Dungeon Structure

Dungeons are special combat areas with a fixed enemy sequence and a boss. ⁽[²⁵](citations.md#25)⁾

- All enemies must be defeated in order
- Food and equipment cannot be changed mid-dungeon (unless an upgrade is purchased)
- Completion rewards guaranteed drops and dungeon-specific loot
- Compatible with offline play when set up correctly

Dungeon progression stages ⁽[²⁵](citations.md#25)⁾:

1. Pre-combat preparation (non-combat skills to approximately level 30)
2. Early dungeons (combat levels 1-60)
3. Mid dungeons (combat levels 60-90, the "God Dungeons")
4. Late dungeons (combat levels 90+, final story content)

---

## 3.6 Offline Progression

Melvor's offline system is a simulation-on-return approach. ⁽[²⁶](citations.md#26)⁾

> "When the game is closed, a record is taken of which skill was being trained and which
> action within that skill was being performed. Upon returning, the game will determine
> how long the player was gone for (up to a maximum of 24 hours) and will simulate the
> progression as if the game had been left open for that time period."

Key details:

- 24-hour maximum offline cap
- All skills (including combat) progress offline
- Mastery XP is also earned offline
- Farming does not auto-replant seeds offline
- Combat offline is dangerous if food or setup is insufficient

The player is shown a summary screen on return listing XP gained per skill, items found,
GP earned, and the total offline duration.

---

## 3.7 What to Replicate

### Recommended for Melvor-level depth

- Dual-track progression (skill XP plus item mastery)
- Mastery pool with milestone bonuses
- Multiple interlocking skills (crafting feeds combat feeds crafting)
- Auto-combat with equipment loadout
- Dungeons with boss fights and unique rewards
- True offline progression with a welcome-back summary
- Completion log (tracks what has been collected or achieved)

### Suitable simplifications for a first game

- Start with 5-8 skills instead of 29
- Start with 1 combat style before adding all three
- Farming can use a simpler plot system early on
- Township (complex passive management) can be added later

### Recommended starting skill set

A good minimal version for version 1.0:

1. Woodcutting
2. Mining
3. Fishing
4. Cooking
5. Smithing
6. Combat (Attack, Strength, Defence, and Hitpoints as one group)
7. Firemaking (simple; burn logs for XP)
8. Crafting

Eight skills give enough interconnection that they feel meaningful without creating
unmanageable scope for a solo developer.

---

## 3.8 Melvor Idle 2 (Reference)

Melvor Idle 2 launched in Early Access in 2025-2026 ⁽[²⁸](citations.md#28)⁾ and adds:

- Story-driven quests with quest bosses
- Day and night cycle with weather
- 29 skills (expanded from 25 in the base game)
- Mastery Guilds, a reimagined mastery system including combat skills
- New game modes

For game design reference, the original Melvor Idle is the cleaner starting point. Its
systems are fully documented and thoroughly analyzed by the community.

---

## Sources

[22] wiki.melvoridle.com/w/Skills -- skill count, level caps, XP requirements
[23] wiki.melvoridle.com/w/Mastery -- complete mastery system documentation
[24] wiki.melvoridle.com/w/Combat -- combat mechanics, special attacks, XP rates
[25] wiki.melvoridle.com/w/Combat_Guide -- combat progression stages
[26] wiki.melvoridle.com/w/Offline_Progression -- offline system documentation
[27] wiki.melvoridle.com/w/What_to_level_first -- content gate examples
[28] store.steampowered.com/app/3218350 -- Melvor Idle 2 Steam page

---

*Back to [Incremental Design](02-incremental-design.md) | Next: [Architecture](04-architecture.md)*
