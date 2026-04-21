# Godot Incremental Game Guide
## Purpose
This is a study of one of my favorite idle games, Melvor Idle, and the game engine Godot to learn how to create unique in-depth incremental games. I choose Melvor Idle because it is an excellent game offering both idle and non-idle activities as well as having a massive amount of skills and gameplay mechanics.

## About
A complete, beginner-friendly guide to building a Melvor Idle-style incremental game in Godot 4.

This guide assumes zero prior Godot or game development experience. It walks through
installing Godot and proceeds through building complex interconnected systems: skills,
mastery, combat, crafting, idle mechanics, custom UI, and original game art. No generative
AI is used for any asset creation.

Target engine: Godot 4.6.2 (latest stable, April 2026)
Depth reference: Melvor Idle (29 skills, tick-based combat, mastery, dungeons, offline progress)

---

## Navigation

| Document | Contents |
|----------|---------|
| [Complete Guide](docs/complete-guide.md) | The full guide; read this from top to bottom |
| [01: Godot Basics](docs/reference/01-godot-basics.md) | Install, interface, nodes, scenes, GDScript |
| [02: Incremental Design](docs/reference/02-incremental-design.md) | Game loops, scaling math, idle vs active |
| [03: Melvor Analysis](docs/reference/03-melvor-analysis.md) | How Melvor's systems actually work |
| [04: Architecture](docs/reference/04-architecture.md) | Autoloads, signals, resources, services |
| [05: Skills and Progression](docs/reference/05-skills-progression.md) | XP curves, skill unlocks, mastery |
| [06: Combat](docs/reference/06-combat.md) | Auto-combat, stats, equipment, dungeons |
| [07: Crafting and Resources](docs/reference/07-crafting-resources.md) | Recipe trees, production, unlocks |
| [08: UI/UX](docs/reference/08-ui-ux.md) | Godot themes, panels, tooltips, number format |
| [09: Idle Mechanics](docs/reference/09-idle-mechanics.md) | Tick engine, offline progress |
| [10: GitHub Workflow](docs/reference/10-github-workflow.md) | Repo setup, .gitignore, commit habits |
| [11: Graphics (Affinity)](docs/reference/11-graphics-affinity.md) | Icons, logos, UI art, backgrounds |
| [Citations](docs/citations.md) | All 54 sources cited in this guide |
| [CHANGELOG](CHANGELOG.md) | Goal tracking, revisions, file history |

---

## What the Game Will Include

A game with Melvor Idle's depth:

- **Skills system:** 10+ skills (Woodcutting, Mining, Fishing, Smithing, Combat, etc.), each
  with its own XP track up to level 99 and above, with unlock gates and item drops
- **Mastery system:** Per-item mastery levels within each skill providing specific bonuses
- **Combat:** Tick-based auto-combat with melee and ranged and magic styles, equipment slots,
  enemy zones, dungeons, and special attacks
- **Crafting:** Multi-step recipe chains (ore to bar to sword), production queues
- **Idle and Active:** Play actively or leave it running; offline progress calculated on return
- **UI:** Tabbed interface, skill panels, inventory and bank, tooltips, progress bars
- **Original art:** All icons, UI frames, and backgrounds created in Affinity Designer 2 and Photo 2

---

## Quick Start

1. Download Godot 4.6.2 from [godotengine.org](https://godotengine.org/download/)
2. Create a new 2D project named `MyIdleGame`
3. Clone or copy this repository for reference alongside the project
4. Begin with [01-godot-basics.md](docs/reference/01-godot-basics.md)

---

Guide version 1.0.0 - April 2026
See [CHANGELOG.md](CHANGELOG.md) for full revision history.
