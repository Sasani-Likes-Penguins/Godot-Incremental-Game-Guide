# Citations

All sources cited in this guide, numbered sequentially.
Every factual claim traces to a URL visited during research for this guide.

---

## Engine and Language

## [1]
**godotengine.org/download/windows**
Godot official download page. Confirms self-contained executable, no installation needed.
Accessed: April 2026.

## [2]
**github.com/godotengine/godot/releases**
Confirms Godot 4.6.2 as latest stable maintenance release as of April 2026.
Also lists 4.5.x and 4.4.x branches.

## [3]
**gamedevacademy.org/godot-4-game-tutorial**
Beginner tutorial covering editor interface: Scene panel, Inspector, FileSystem, viewport.
Used for editor layout descriptions.

## [4]
**gotut.net/scenes-nodes-and-scripts-in-godot-4**
Detailed explanation of nodes, scenes, and script attachment in Godot 4.
Used for node and scene fundamentals.

## [5]
**gdquest.com/library/first_3d_game_godot4_arena_fps**
GDQuest first 3D game tutorial. Used for GDScript type hints guidance.

## [6]
**school.gdquest.com/glossary/singleton**
GDQuest glossary entry for Autoload and Singleton pattern. Covers anti-patterns and best practices.
Used for autoload guidance and the "when not to use singletons" advice.

## [7]
**github.com/thedivergentai/gd-agentic-skills autoload-architecture.md**
Expert autoload rules: initialization order, anti-patterns, thread safety.
Used for the "never access autoloads in _init()" rule.

## [8]
**medium.com/@sfmayke/resource-based-architecture-for-godot-4**
Explains using Custom Resources as data containers with emit_changed() pattern.
Used for Resource architecture section.

## [9]
**generalistprogrammer.com/tutorials/godot-4-complete-tutorial**
Comprehensive Godot 4 tutorial. Used for project structure guidance and migration notes.

## [10]
**kodeco.com/37604834-godot-4-getting-started**
Kodeco beginner guide. Used for Project Manager and editor overview.

## [11]
**gdscript.com/solutions/how-to-save-and-load-godot-game-data**
GDScript.com save and load tutorial. Used for JSON vs Resource comparison.

## [12]
**gdquest.com/library/save_game_godot4**
GDQuest save system guide. Confirms resources are safer than JSON for most game data.
Used for save system architecture.

## [13]
**kidscancode.org/godot_recipes/4.x/basics/file_io**
FileAccess tutorial. Used for save and load code examples.

## [14]
**seacreaturegame.com/blog/basic-saving-loading-godot-4**
Binary save system with store_var(). Source of the SaveSystem.gd example pattern.

---

## Incremental Game Design

## [15]
**en.wikipedia.org/wiki/Incremental_game**
Genre definition, history (Cookie Clicker 2013), genre sub-types, prestige systems.
Used for genre overview and definitions.

## [16]
**apptrove.com/how-to-make-an-idle-game**
Idle game design guide: UI patterns, core loop structure, complexity layering.
Used for idle vs active balance and UI best practices.

## [17]
**medium.com/tindalos-games/idle-vs-incremental-vs-tycoon**
Explains differences between idle, incremental, and tycoon styles.
Used for type comparison table.

## [18]
**blog.kongregate.com/the-math-of-idle-games-part-i**
Deep mathematical analysis of idle game cost formulas and prestige.
Used for generator cost formula and prestige formula.

## [19]
**medium.com/@tommcfly2025/clicker-games-incremental-system-architecture**
Technical architecture of clicker games. Used for prestige formula and psychology notes.

## [20]
**gamedeveloper.com/design/lessons-of-my-first-incremental-game**
Developer post-mortem on building an idle game. Used for scope and design lessons.

## [21]
**missionszanx.com/guides/progression-and-scaling-in-incremental-games**
Progression and scaling systems explained. Used for scaling discussion.

---

## Melvor Idle Analysis

## [22]
**wiki.melvoridle.com/w/Skills**
Official Melvor Idle wiki. Skills page confirms: 9 combat skills, 20 non-combat skills,
max level 120 at 104,273,167 XP, abyssal level 60.

## [23]
**wiki.melvoridle.com/w/Mastery**
Official Melvor mastery documentation: per-item mastery, mastery pool, 25% pool contribution,
pool checkpoints at 10%, 25%, 50%, 95%, and pool cap formula.

## [24]
**wiki.melvoridle.com/w/Combat**
Official Melvor combat page: attack bar mechanics, combat styles, XP rates (HP XP equals 1.3%
of damage), special attacks, damage reduction, critical hits.

## [25]
**wiki.melvoridle.com/w/Combat_Guide**
Combat progression guide: "progression revolves around combat" quote, stage progression.

## [26]
**wiki.melvoridle.com/w/Offline_Progression**
Offline progression documentation: 24-hour cap, tick-based simulation, farming limitation,
welcome-back summary.

## [27]
**wiki.melvoridle.com/w/What_to_level_first**
Content gate examples, recommended skill order, mastery unlocks.

## [28]
**store.steampowered.com/app/3218350**
Melvor Idle 2 Steam page: skill count (29), quest system, mastery guilds, early access status.

## [29]
**steamcommunity.com/sharedfiles/filedetails/?id=3404904606**
Steam community guide to Melvor Idle: mastery checkpoint bonuses, combat triangle,
skill categories.

---

## Architecture

## [30]
**manuelsanchezdev.com/blog/godot-singletons-to-service-architecture**
Service pattern for Godot. Source of the Services autoload pattern with one entry point.

## [31]
**generalistprogrammer.com/tutorials/game-design-patterns-complete-guide**
Game design patterns guide. Used for singleton vs service architecture comparison.

## [32]
**themetalvortex.com/godot-4-3-developer-cheatsheet**
Godot 4.3 architecture cheatsheet. Used for ECS-like patterns and memory management.

---

## Skills and XP

## [33]
**davideaversa.it/blog/gamedesign-math-rpg-level-based-progression**
Game design math: RuneScape XP curve formula, inverted function, progression analysis.
Used for XP table math.

## [34]
**pavcreations.com/level-systems-and-character-growth-in-rpg-games**
XP curve types: polynomial, exponential, sigmoid. Used for formula comparison.

## [35]
**nationalcalculatorauthority.com/player-progression-curve-calculator**
XP formula reference table. Used for formula type comparison.

---

## UI and UX

## [36]
**artofstyleframe.com/blog/godot-game-art-visual-design-guide**
Godot 4 visual design guide. StyleBoxFlat reference, resolution settings (1920x1080).

## [37]
**school.gdquest.com/courses/learn_2d_gamedev_godot_4 all_theme_editor_areas**
Complete theme editor guide: color, font, StyleBox, custom types.

## [38]
**school.gdquest.com/courses all_the_containers**
Container types overview: TabContainer, PanelContainer, ScrollContainer use cases.

---

## Idle Mechanics and Offline

## [39]
**gdscript.com/solutions/godot-timing-tutorial**
Delta-based timing in Godot. Used for tick engine implementation.

## [40]
**edvins.io/rebuilding-the-welcome-back-mechanic-from-idle-games**
Offline progress formula: gained = floor((now - last_saved) / tick_ms) * rate.
Used for offline calculation math.

## [41]
**gist.github.com/HipHopHuman/3e9b4a94b30ac9387d9a99ef2d29eb1a**
Game loop for idle games: total_time approach for offline progress.

## [42]
**gamedevacademy.org/timer-in-godot-complete-guide**
Godot Timer node guide. Used for Timer vs delta comparison.

---

## GitHub and Version Control

## [43]
**anchorpoint.app/blog/git-version-control-for-godot**
Godot Git setup guide: .gitignore setup, Git LFS for binary assets.

## [44]
**github.com/github/gitignore/blob/main/Godot.gitignore**
Official Godot .gitignore template. Used as basis for the .gitignore in this guide.

## [45]
**github.com/godotengine/godot-demo-projects/.gitignore**
Godot Engine own demo projects gitignore. Confirms .godot/ should be ignored.

---

## Graphics and Affinity

## [46]
**design.tutsplus.com/tutorials/how-to-create-an-icon-in-affinity-designer**
Icon design tutorial: base grid setup, pixel-perfect workflow, size considerations.

## [47]
**skillshare.com/en/blog/affinity-designer-beginners-guide**
Beginner guide: Pen Tool, Personas, Export Persona for slices.

## [48]
**design.tutsplus.com/tutorials/affinity-photo-for-beginners**
Affinity Photo beginner tutorial: adjustment layers, layer modes, photo manipulation.

## [49]
**pixelbuddha.net/journal/tutorials/icon-set-in-affinity-designer**
Icon set creation: Global Colors, pixel preview, Boolean operations, Export Persona workflow.

## [50]
**frankentoonstudio.com/design-school/using-textures-in-affinity-designer**
Texture techniques: Pixel Persona, clipping pixel layers, blend modes.

## [51]
**design.tutsplus.com/tutorials/affinity-designer-2-get-to-know-the-interface**
Interface overview: three Personas (Designer, Pixel, Export), context bar.

## [52]
**duitdesign.com/how-to-use-affinity-designer-to-produce-smooth-textures**
Seamless texture creation in Affinity Designer and Photo.

## [53]
**docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_images.html**
Official Godot image import documentation: supported formats, filter settings.

## [54]
**github.com/godotengine/godot/issues/16180**
Godot SVG limitations via NanoSVG. Recommends PNG export from Affinity Designer.

---

Total sources: 54
All URLs accessed and verified during research session, April 2026.

---

## Audio Design

## [217]
**dev.to/christinec_dev/lets-learn-godot-4-by-making-an-rpg-part-21-music-sound-effects**
Tutorial covering AudioStreamPlayer, AudioStreamPlayer2D, and AudioStreamPlayer3D nodes in Godot 4.
Used for audio node type descriptions and code patterns.

## [218]
**hackingtons.com/free-game-audio**
Comprehensive guide to free game audio resources and format guidance.
Confirms Godot prefers OGG over MP3; WAV recommended for short SFX.
Used for format comparison table and free resource list.

## [219]
**uhiyama-lab.com/en/notes/godot/godot-audio-management-basics-audiostreamplayer-audiobus**
Detailed coverage of AudioBus layout design and AudioService singleton pattern.
Used for bus architecture and GDScript AudioServer API.

## [220]
**shaggydev.com/2023/05/22/volume-sliders**
Volume slider implementation using linear_to_db conversion.
Used for VolumeSlider.gd example and the explanation of logarithmic volume perception.

---

## Mobile Export

## [221]
**docs.godotengine.org/en/stable/tutorials/export/exporting_for_android**
Official Godot documentation for Android export prerequisites and APK generation.
Used for Android export setup steps.

## [222]
**developer.android.com/games/engines/godot/godot-formfactor**
Android developer guide for Godot form factor and screen size support.
Used for project settings, resolution, and anchor/margin guidance.

## [223]
**inairspace.com/blogs/learn-with-inair/godot-touch-controls-for-mobile**
Comprehensive guide to touch controls in Godot 4 for mobile.
Used for minimum touch target sizes (80-120px), CanvasLayer structure, and InputEventScreenTouch.

---

## Modding Support

## [224]
**gdquest.com/library/save_game_godot4**
GDQuest save system guide discussing JSON vs Resource tradeoffs.
Used for the rationale for using JSON for external mod data vs .tres for internal data.

## [225]
**docs.godotengine.org/fr/stable/tutorials/io/runtime_file_loading_and_saving**
Official Godot documentation on runtime file loading.
Used for the safety note: JSON cannot execute code, making it safe for community mods.

---

## Achievements System

## [226]
**gamedeveloper.com/design/designing-and-building-a-robust-comprehensive-achievement-system**
Cogmind developer post-mortem on building a comprehensive achievement system.
Used for achievement architecture and the stat-based tracking pattern.

## [227]
**developer.android.com/games/pgs/achievements**
Android developer documentation on achievement design guidelines.
Used for incremental vs standard achievement distinction and design principles.

---

## Prestige System

## [228]
**wikipedia.org/wiki/Incremental_game**
Wikipedia article on incremental games, prestige definition and New Game Plus comparison.
Used for the prestige definition quotation and genre context.

## [229]
**gridinc.co.za/blog/idle-games-best-practices**
Idle games best practices guide covering prestige timing.
Used for the rule of thumb on when to prestige.

## [230]
**medium.com/@tommcfly2025/clicker-games-incremental-system-architecture**
Technical architecture guide for incremental games.
Used for prestige implementation pattern and what resets vs persists.

## [231]
**blog.kongregate.com/the-math-of-idle-games-part-iii**
Kongregate math series part 3: prestige currency formula.
Used for the prestige currency formula (exponent 0.5-0.8) and the doubling-requires-4x observation.

---

## Shop and Economy

## [232]
**medium.com/1kxnetwork/sinks-faucets-lessons-on-designing-effective-virtual-game-economies**
Analysis of faucets and sinks in virtual economies with RuneScape examples.
Used for faucet and sink design framework.

## [233]
**medium.com/@msahinn21/designing-game-economies-inflation-resource-management-and-balance**
Game economy design covering inflation, resource management, and balance.
Used for tier-based pricing framework and economy balance principles.

---

## Dungeons

## [234]
**wiki.melvoridle.com/w/Combat_Guide**
Official Melvor combat guide covering dungeon structure and progression.
Used for dungeon design rationale and the progression ladder concept.

