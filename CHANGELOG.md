# CHANGELOG

Purpose: This file serves as the persistent memory log for this guide project.
It tracks the original goal, all revisions and additions, and a running log of
changes made to the repository. Update this file every time the guide is revised
or expanded.

---

## Original Goal (Session 1, April 2026)

Create a detailed and complete guide for building a Melvor Idle-style incremental game
in Godot, targeting someone with zero prior Godot experience, covering:

- Full Godot 4 beginner foundations (install, interface, GDScript, scenes, nodes)
- Incremental game design theory (loops, scaling, prestige, idle vs active)
- Melvor Idle system analysis (skills, mastery, combat, crafting, dungeons)
- Godot project architecture for large games (autoloads, signals, resources, services)
- Skills and XP progression systems
- Combat systems (tick-based, auto-combat, equipment, stats)
- Crafting and resource systems (recipe trees, production queues, unlocks)
- UI/UX design in Godot (TabContainer, StyleBox, themes, tooltips, number formatting)
- Idle mechanics and offline progress (tick engine, timestamps, welcome-back screen)
- GitHub workflow for solo developers (repo setup, .gitignore, commit conventions)
- Graphics creation in Affinity Designer 2 and Affinity Photo 2 (no generative AI)
  for logos, icons, UI elements, and backgrounds, targeting developers with low artistic skill

Target Godot version: Godot 4.6.2 (latest stable as of April 2026)
Code style: Complete, copy-paste-ready GDScript snippets with heavy comments
Depth reference: Melvor Idle (depth and complexity, not art style)

---

## Revisions and Additions Log

| Number | Date       | Type        | Description                                                                                                                                                                                                                |
| ------ | ---------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1      | 2026-04-14 | Addition    | Added Dimension 11: Graphics art creation in Affinity Designer 2 and Affinity Photo 2. Covers icons, logos, UI panels, backgrounds, and export for Godot. No generative AI. Targets developers with little artistic skill. |
| 2      | 2026-04-14 | Rule change | Removed all em dashes from every file.                                                                                                                                                                                     |
| 3      | 2026-04-14 | Rule change | Removed all emojis from every file.                                                                                                                                                                                        |
| 4      | 2026-04-14 | Rule change | Converted all second-person language (you, your) to third person throughout.                                                                                                                                               |
| 5      | 2026-04-14 | Rule change | Converted all inline citations from bracket style [N] to superscript footnote style. Each citation in citations.md now has its own heading anchor for direct linking.                                                      |

---

## File Change Log

| Date | File | Action | Notes |
|------|------|--------|-------|
| 2026-04-14 | CHANGELOG.md | Created | Initial project memory file |
| 2026-04-14 | README.md | Created | Project overview and navigation |
| 2026-04-14 | docs/complete-guide.md | Created | Master guide covering all 11 dimensions |
| 2026-04-14 | docs/citations.md | Created | All 54 sources with heading anchors for direct linking |
| 2026-04-14 | docs/reference/01-godot-basics.md | Created | Godot 4 fundamentals for beginners |
| 2026-04-14 | docs/reference/02-incremental-design.md | Created | Incremental game design theory |
| 2026-04-14 | docs/reference/03-melvor-analysis.md | Created | Melvor Idle system deep-dive |
| 2026-04-14 | docs/reference/04-architecture.md | Created | Godot project architecture |
| 2026-04-14 | docs/reference/05-skills-progression.md | Created | Skills, XP, mastery systems |
| 2026-04-14 | docs/reference/06-combat.md | Created | Combat system implementation |
| 2026-04-14 | docs/reference/07-crafting-resources.md | Created | Crafting and resource chains |
| 2026-04-14 | docs/reference/08-ui-ux.md | Created | UI/UX in Godot: themes, layout, formatting |
| 2026-04-14 | docs/reference/09-idle-mechanics.md | Created | Idle tick engine and offline progress |
| 2026-04-14 | docs/reference/10-github-workflow.md | Created | GitHub setup and workflow |
| 2026-04-14 | docs/reference/11-graphics-affinity.md | Created | Graphics with Affinity Designer 2 and Photo 2 |
| 2026-04-14 | docs/audit/citation-audit.md | Created | Citation verification report |
| 2026-04-14 | docs/audit/consistency-review.md | Created | Consistency review report |
| 2026-04-14 | All files | Revised | Applied rule changes 2-5: removed em dashes, emojis, and second-person language; updated citation style throughout |

---

## Planned Future Additions

- Audio design: music and SFX workflow for Godot (free CC0 resources, AudioStreamPlayer)
- Mobile export: packaging for Android with touch UI considerations
- Modding support: exposing JSON data files for community modding
- Achievements system: in-game completion log
- Prestige system: deep-dive on reset loops with permanent bonuses
- Shop and economy system: in-game gold economy, shop UI
- Dungeons: procedural or fixed dungeon structure, boss fights

---

Last updated: 2026-04-14
Guide version: 1.0.1
