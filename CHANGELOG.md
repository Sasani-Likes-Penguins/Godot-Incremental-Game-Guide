# CHANGELOG

Purpose: This file serves as the persistent memory log for this guide project.
It tracks the original goal, all revisions and additions, and a running log of changes
made to the repository. This file should be updated whenever the guide is revised or expanded.

---

## Original Goal (Session 1, April 2026)

Create a detailed and complete guide for building a Melvor Idle-style incremental game in
Godot, targeting a developer with zero prior Godot experience, covering:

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

| Number | Date | Type | Description |
|--------|------|------|-------------|
| 1 | 2026-04-14 | Addition | Added Dimension 11: Graphics art creation in Affinity Designer 2 and Affinity Photo 2. Covers icons, logos, UI panels, backgrounds, and export for Godot. No generative AI. Targets developers with little artistic skill. |
| 2 | 2026-04-14 | Rule change | Removed all em dashes from every file. |
| 3 | 2026-04-14 | Rule change | Removed all emojis from every file. |
| 4 | 2026-04-14 | Rule change | Converted all second-person language (you, your) to third person throughout. |
| 5 | 2026-04-14 | Rule change | Converted all inline citations from bracket style [N] to superscript footnote style with heading anchors in citations.md for direct linking. |
| 6 | 2026-04-14 | Addition | Added Reference 12: Audio design. Covers AudioStreamPlayer nodes, the AudioBus system, an AudioService singleton, volume slider UI, and free CC0 audio resources. |
| 7 | 2026-04-14 | Addition | Added Reference 13: Mobile export. Covers Android export prerequisites, project settings for portrait orientation, touch input handling, touch-friendly UI sizing, and APK export workflow. |
| 8 | 2026-04-14 | Addition | Added Reference 14: Modding support. Covers JSON data format for mod files, runtime loading from user://mods/, a folder-based mod structure, and safe validation of external data. |
| 9 | 2026-04-14 | Addition | Added Reference 15: Achievements system. Covers AchievementData resource, AchievementService with EventBus integration, the completion log UI, incremental and standard achievement types. |
| 10 | 2026-04-14 | Addition | Added Reference 16: Prestige system. Covers the prestige design philosophy, what resets vs persists, the prestige currency formula (exponent 0.5-0.8), PrestigeService with full reset logic, and upgrade examples. |
| 11 | 2026-04-14 | Addition | Added Reference 17: Shop and economy. Covers faucets and sinks, gold pricing by tier, ShopItemData resource, ShopService, shop panel UI, and sample shop contents. |
| 12 | 2026-04-14 | Addition | Added Reference 18: Dungeons. Covers fixed dungeon design, DungeonData resource, extended CombatService with dungeon management, boss phase mechanics, dungeon UI panel, and a progression ladder. |
| 13 | 2026-04-14 | Update | Updated README.md to include all 18 reference files in the navigation table. Updated guide version to 1.1.0. |
| 14 | 2026-04-14 | Update | Updated citations.md: added 18 new entries (217-234) for audio, mobile, modding, achievements, prestige, shop economy, and dungeon sources. Total citations: 72. |
| 15 | 2026-04-14 | Update | Updated complete-guide.md to include the 7 new dimensions in the table of contents and summary sections. |
| 16 | 2026-04-14 | Update | Cleared all 7 items from Planned Future Additions (all now implemented). |

---

## File Change Log

| Date | File | Action | Notes |
|------|------|--------|-------|
| 2026-04-14 | CHANGELOG.md | Created | Initial project memory file |
| 2026-04-14 | README.md | Created | Project overview and navigation |
| 2026-04-14 | docs/complete-guide.md | Created | Master guide covering all 11 dimensions |
| 2026-04-14 | docs/citations.md | Created | All 54 sources with heading anchors |
| 2026-04-14 | docs/reference/01-godot-basics.md | Created | Godot 4 fundamentals |
| 2026-04-14 | docs/reference/02-incremental-design.md | Created | Incremental game design theory |
| 2026-04-14 | docs/reference/03-melvor-analysis.md | Created | Melvor Idle system deep-dive |
| 2026-04-14 | docs/reference/04-architecture.md | Created | Godot project architecture |
| 2026-04-14 | docs/reference/05-skills-progression.md | Created | Skills, XP, mastery systems |
| 2026-04-14 | docs/reference/06-combat.md | Created | Combat system implementation |
| 2026-04-14 | docs/reference/07-crafting-resources.md | Created | Crafting and resource chains |
| 2026-04-14 | docs/reference/08-ui-ux.md | Created | UI/UX in Godot |
| 2026-04-14 | docs/reference/09-idle-mechanics.md | Created | Idle tick engine and offline progress |
| 2026-04-14 | docs/reference/10-github-workflow.md | Created | GitHub setup and workflow |
| 2026-04-14 | docs/reference/11-graphics-affinity.md | Created | Graphics with Affinity Designer 2 and Photo 2 |
| 2026-04-14 | docs/audit/citation-audit.md | Created | Citation verification report |
| 2026-04-14 | docs/audit/consistency-review.md | Created | Consistency review report |
| 2026-04-14 | All files (01-11) | Revised | Applied rule changes 2-5: no em dashes, no emojis, third person, superscript citations |
| 2026-04-14 | docs/reference/12-audio.md | Created | Audio design: nodes, buses, AudioService, free resources |
| 2026-04-14 | docs/reference/13-mobile-export.md | Created | Android export and touch UI |
| 2026-04-14 | docs/reference/14-modding.md | Created | JSON modding support |
| 2026-04-14 | docs/reference/15-achievements.md | Created | Achievements system and completion log |
| 2026-04-14 | docs/reference/16-prestige.md | Created | Prestige reset system |
| 2026-04-14 | docs/reference/17-shop-economy.md | Created | Shop and gold economy |
| 2026-04-14 | docs/reference/18-dungeons.md | Created | Dungeon design and boss fights |
| 2026-04-14 | README.md | Updated | Added references 12-18 to navigation table; version 1.1.0 |
| 2026-04-14 | docs/citations.md | Updated | Added citations 217-234; total now 72 |
| 2026-04-14 | docs/complete-guide.md | Updated | Added 7 new dimensions to ToC and summary |
| 2026-04-14 | CHANGELOG.md | Updated | Logged additions 6-16; cleared planned future additions |

---

## Planned Future Additions

All planned additions from version 1.0.0 have been implemented in version 1.1.0.
The following topics are candidates for future expansion:

- Farming skill: detailed plot-by-plot timer system, seed unlock progression
- Magic skill: rune cost system, spell selection, spellbook UI
- Ranged skill: ammo types, ranging guild, bolt crafting
- Slayer skill: task assignment system, slayer points, exclusive rewards
- Township system: passive resource income from a managed town
- Cloud save: syncing save data across devices
- Localisation: multi-language support in Godot 4

---

Last updated: 2026-04-14
Guide version: 1.1.0
