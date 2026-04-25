# Consistency Review

Purpose: Cross-check numerical values and terminology across all guide files.

---

## Numerical Consistency Checks

| Value | Source File | Matches Citations? |
|-------|------------|-------------------|
| Godot version 4.6.2 | All files | Consistent |
| Max skill level 99 (guide game) / 120 (Melvor reference) | 05, 03 | Consistent; guide uses 99 as its cap, Melvor reference correctly states 120 |
| Offline cap 24 hours / 86400 seconds | 09, 03 | Consistent |
| Combat tick 0.6 seconds | 06 | Consistent with Melvor wiki |
| Mastery pool contribution 25% | 05, 03 | Consistent |
| Auto Eat threshold 40% default | 06 | Consistent with Melvor default |
| HP = level * 10 formula | 06 | Simplified from Melvor (Melvor uses Hitpoints skill differently). Clearly labeled as a custom formula for this guide's game. |
| Icon size 64x64 px | 11 | Consistent |
| Base resolution 1920x1080 | 08, 11 | Consistent |

## Terminology Consistency

| Term | Used Consistently? |
|------|-------------------|
| skill_id (lowercase snake_case) | Yes, all files |
| resource_id for data Resources | Yes, all files |
| Services.xxx for service access | Yes, all files |
| EventBus for signal hub | Yes, files 04, 05, 06, 09 |
| XPSystem utility class | Yes, defined in 05, referenced in 04 |
| NumberFormatter utility class | Yes, files 02, 08, 09 |
| GameData autoload for static data | Yes, files 04, 06, 07 |

## Style Rule Consistency

| Rule | Status |
|------|--------|
| No em dashes | Applied to all files |
| No emojis | Applied to all files |
| Third person throughout | Applied to all files |
| Superscript citations with links to citations.md anchors | Applied to all files |

## Architecture Consistency

- Service layer introduced in 04, used consistently in 05, 06, 07, 09
- EventBus signals defined in 04, connected in 05 (SkillPanel), 08 (UI components)
- Save and load timestamps in 04 (SaveService) match offline calculation in 09
- Loot table structure (LootEntry resource) used consistently in 05, 06, 07

---

Status: PASSED
All cross-file references are consistent. Simplified formulas are labeled.
All style rules applied throughout.
Review completed: April 2026
