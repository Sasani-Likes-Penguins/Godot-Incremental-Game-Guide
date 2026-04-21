# Citations

All sources cited in this guide, numbered sequentially.
Every factual claim traces to a URL visited during research for this guide.

---

## Engine and Language

## 1
[Godot official download page](https://godotengine.org/download/windows). Confirms self-contained executable, no installation needed.
Accessed: April 2026.

## 2
Confirms [Godot 4.6.2](https://github.com/godotengine/godot/releases) as latest stable maintenance release as of April 2026.
Also lists 4.5.x and 4.4.x branches.

## 3
[Beginner tutorial](https://gamedevacademy.org/godot-4-game-tutorial) covering editor interface: Scene panel, Inspector, FileSystem, viewport.
Used for editor layout descriptions.

## 4
[Detailed explanation](https://gotut.net/scenes-nodes-and-scripts-in-godot-4) of nodes, scenes, and script attachment in Godot 4.
Used for node and scene fundamentals.

## 5
[GDQuest first 3D game tutorial](https://gdquest.com/library/first_3d_game_godot4_arena_fps). Used for GDScript type hints guidance.

## 6
[GDQuest glossary entry](https://school.gdquest.com/glossary/singleton) for Autoload and Singleton pattern. Covers anti-patterns and best practices.
Used for autoload guidance and the "when not to use singletons" advice.

## 7
[autoload-architecture.md](https://github.com/thedivergentai/gd-agentic-skills)
Expert autoload rules: initialization order, anti-patterns, thread safety.
Used for the "never access autoloads in _init()" rule.

## 8
[Explains using Custom Resources as data containers](https://medium.com/@sfmayke/resource-based-architecture-for-godot-4) with emit_changed() pattern.
Used for Resource architecture section.

## 9
[Comprehensive Godot 4 tutorial](https://generalistprogrammer.com/tutorials/godot-4-complete-tutorial). Used for project structure guidance and migration notes.

## 10
[Kodeco beginner guide](https://kodeco.com/37604834-godot-4-getting-started). Used for Project Manager and editor overview.

## 11
[GDScript.com save and load tutorial](https://gdscript.com/solutions/how-to-save-and-load-godot-game-data). Used for JSON vs Resource comparison.

## 12
[GDQuest save system guide](https://gdquest.com/library/save_game_godot4). Confirms resources are safer than JSON for most game data.
Used for save system architecture.

## 13
[FileAccess tutorial](https://kidscancode.org/godot_recipes/4.x/basics/file_io). Used for save and load code examples.

## 14
[Binary save system](https://seacreaturegame.com/blog/basic-saving-loading-godot-4) with store_var(). Source of the SaveSystem.gd example pattern.

---

## Incremental Game Design

## 15
[Genre definition](https://en.wikipedia.org/wiki/Incremental_game), history (Cookie Clicker 2013), genre sub-types, prestige systems.
Used for genre overview and definitions.

## 16
[Idle game design guide](https://apptrove.com/how-to-make-an-idle-game): UI patterns, core loop structure, complexity layering.
Used for idle vs active balance and UI best practices.

## 17
[Explains differences](https://medium.com/tindalos-games/idle-vs-incremental-vs-tycoon) between idle, incremental, and tycoon styles.
Used for type comparison table.

## 18
[Deep mathematical analysis](https://blog.kongregate.com/the-math-of-idle-games-part-i) of idle game cost formulas and prestige.
Used for generator cost formula and prestige formula.

## 19
[Technical architecture of clicker games](https://medium.com/@tommcfly2025/clicker-games-incremental-system-architecture). Used for prestige formula and psychology notes.

## 20
[Developer post-mortem on building an idle game](https://gamedeveloper.com/design/lessons-of-my-first-incremental-game). Used for scope and design lessons.

## 21
[Progression and scaling systems explained](https://missionszanx.com/guides/progression-and-scaling-in-incremental-games). Used for scaling discussion.

---

## Melvor Idle Analysis

## 22
[Official Melvor Idle wiki](https://wiki.melvoridle.com/w/Skills). Skills page confirms: 9 combat skills, 20 non-combat skills,
max level 120 at 104,273,167 XP, abyssal level 60.

## 23
[Official Melvor mastery documentation](https://wiki.melvoridle.com/w/Mastery): per-item mastery, mastery pool, 25% pool contribution,
pool checkpoints at 10%, 25%, 50%, 95%, and pool cap formula.

## 24
[Official Melvor combat page](https://wiki.melvoridle.com/w/Combat): attack bar mechanics, combat styles, XP rates (HP XP equals 1.3%
of damage), special attacks, damage reduction, critical hits.

## 25
[Combat progression guide](https://wiki.melvoridle.com/w/Combat_Guide): "progression revolves around combat" quote, stage progression.

## 26
[Offline progression documentation](https://wiki.melvoridle.com/w/Offline_Progression): 24-hour cap, tick-based simulation, farming limitation,
welcome-back summary.

## 27
[Content gate examples, recommended skill order, mastery unlocks](https://wiki.melvoridle.com/w/What_to_level_first).

## 28
[Melvor Idle 2 Steam page](https://store.steampowered.com/app/3218350): skill count (29), quest system, mastery guilds, early access status.

## 29
[Steam community guide to Melvor Idle](https://steamcommunity.com/sharedfiles/filedetails/?id=3404904606): mastery checkpoint bonuses, combat triangle,
skill categories.

---

## Architecture

## 30
[Service pattern for Godot](https://manuelsanchezdev.com/blog/godot-singletons-to-service-architecture). Source of the Services autoload pattern with one entry point.

## 31
[Game design patterns guide](https://generalistprogrammer.com/tutorials/game-design-patterns-complete-guide). Used for singleton vs service architecture comparison.

## 32
[Godot 4.3 architecture cheatsheet](https://themetalvortex.com/godot-4-3-developer-cheatsheet). Used for ECS-like patterns and memory management.

---

## Skills and XP

## 33
[Game design math](https://davideaversa.it/blog/gamedesign-math-rpg-level-based-progression): RuneScape XP curve formula, inverted function, progression analysis.
Used for XP table math.

## 34
[XP curve types](https://pavcreations.com/level-systems-and-character-growth-in-rpg-games): polynomial, exponential, sigmoid. Used for formula comparison.

## 35
[XP formula reference table](https://nationalcalculatorauthority.com/player-progression-curve-calculator). Used for formula type comparison.

---

## UI and UX

## 36
[Godot 4 visual design guide](https://artofstyleframe.com/blog/godot-game-art-visual-design-guide). StyleBoxFlat reference, resolution settings (1920x1080).

## 37
[Complete theme editor guide](https://school.gdquest.com/courses/learn_2d_gamedev_godot_4): color, font, StyleBox, custom types.

## 38
[Container types overview](https://school.gdquest.com/courses): TabContainer, PanelContainer, ScrollContainer use cases.

---

## Idle Mechanics and Offline

## 39
[Delta-based timing](https://gdscript.com/solutions/godot-timing-tutorial) in Godot. Used for tick engine implementation.

## 40
[Offline progress formula](https://edvins.io/rebuilding-the-welcome-back-mechanic-from-idle-games): gained = floor((now - last_saved) / tick_ms) * rate.
Used for offline calculation math.

## 41
[Game loop for idle games](https://gist.github.com/HipHopHuman/3e9b4a94b30ac9387d9a99ef2d29eb1a): total_time approach for offline progress.

## 42
[Godot Timer node guide](https://gamedevacademy.org/timer-in-godot-complete-guide). Used for Timer vs delta comparison.

---

## GitHub and Version Control

## 43
[Godot Git setup guide](https://anchorpoint.app/blog/git-version-control-for-godot): .gitignore setup, Git LFS for binary assets.

## 44

[Official Godot .gitignore template](https://github.com/github/gitignore/blob/main/Godot.gitignore). Used as basis for the .gitignore in this guide.

## 45
[Godot Engine own demo projects gitignore](https://github.com/godotengine/godot-demo-projects/.gitignore). Confirms .godot/ should be ignored.

---

## Graphics and Affinity

## 46
[Icon design tutorial](https://design.tutsplus.com/tutorials/how-to-create-an-icon-in-affinity-designer): base grid setup, pixel-perfect workflow, size considerations.

## 47
[Beginner guide](https://skillshare.com/en/blog/affinity-designer-beginners-guide): Pen Tool, Personas, Export Persona for slices.

## 48
[Affinity Photo beginner tutorial](https://design.tutsplus.com/tutorials/affinity-photo-for-beginners): adjustment layers, layer modes, photo manipulation.

## 49
[Icon set creation](https://pixelbuddha.net/journal/tutorials/icon-set-in-affinity-designer): Global Colors, pixel preview, Boolean operations, Export Persona workflow.

## 50
[Texture techniques](https://frankentoonstudio.com/design-school/using-textures-in-affinity-designer): Pixel Persona, clipping pixel layers, blend modes.

## 51
[Interface overview](https://design.tutsplus.com/tutorials/affinity-designer-2-get-to-know-the-interface): three Personas (Designer, Pixel, Export), context bar.

## 52
[Seamless texture creation in Affinity Designer and Photo](https://duitdesign.com/how-to-use-affinity-designer-to-produce-smooth-textures).

## 53
[Official Godot image import documentation](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_images.html): supported formats, filter settings.

## 54
[Godot SVG limitations via NanoSVG](https://github.com/godotengine/godot/issues/16180). Recommends PNG export from Affinity Designer.

---

Total sources: 54
All URLs accessed and verified during research session, April 2026.
