# Reference 01: Godot 4 Fundamentals for Beginners

Covers: Installing Godot 4.6.2, the editor interface, nodes and scenes, GDScript syntax,
signals, autoloads, and first project setup.

---

## 1.1 Installing Godot 4.6.2

Godot is free, open-source, and requires no installation. It runs as a single executable. ⁽[¹](citations.md#1)⁾

### Steps

1. Go to [godotengine.org/download](https://godotengine.org/download/)
2. Download **Godot Engine Standard** for the target OS (Windows 64-bit recommended on PC). Do not download the .NET/C# version; this guide uses GDScript.
3. Extract the ZIP. The result is a single `.exe` (Windows) or `.app` (macOS).
4. Double-click to run. No installer is needed.

Godot 4.6.2 is the current latest stable release as of April 2026. It includes Jolt
Physics as the default physics engine and a new modern UI theme. All code in this guide
targets 4.6.x. ⁽[²](citations.md#2)⁾

---

## 1.2 The Project Manager

When Godot opens, the **Project Manager** appears as a hub for all projects. ⁽[³](citations.md#3)⁾

- **New Project** button (top-right): creates a blank project in a chosen folder
- **Local Projects** tab: lists all projects on the machine
- **Asset Library Projects** tab: demo projects available to download and study

### Creating a First Project

1. Click **New Project**
2. Name it `MyIdleGame`
3. Click **Browse** and choose or create a folder (e.g. `C:\GodotProjects\MyIdleGame`)
4. Click **Create Folder**, then **Create and Edit**

---

## 1.3 The Editor Interface

The Godot editor has five main areas: ⁽[³](citations.md#3)⁾

```
+-----------------------------------------------------------+
|  MENU BAR  |  SCREEN TABS  |  PLAYTEST BUTTONS            |
+----------+--------------------------------+----------------+
|  SCENE   |                               |   INSPECTOR    |
|  PANEL   |      VIEWPORT (CENTER)        |   (properties) |
|  (tree)  |                               |                |
+----------+                               +----------------+
|  FILE    |                               |   NODE / CONN  |
|  SYSTEM  |                               |   (signals)    |
+----------+--------------------------------+----------------+
|              BOTTOM PANEL (Output, Debugger)              |
+-----------------------------------------------------------+
```

| Area | Purpose |
|------|---------|
| Scene Panel (top-left) | Shows the node tree for the current scene |
| FileSystem (bottom-left) | Project files; drag assets in here |
| Viewport (center) | Visual editor; drag nodes, see layout |
| Inspector (right) | Edit properties of the selected node |
| Node tab (right, next to Inspector) | Connect signals between nodes |
| Output (bottom) | Print statements and error messages |
| Playtest buttons (top) | Play, Stop, and Pause the game |

---

## 1.4 Nodes and Scenes

Godot is built entirely on **nodes** and **scenes**. ⁽[⁴](citations.md#4)⁾ ⁽[⁵](citations.md#5)⁾

### What is a Node?

A **node** is a single object in the game. Everything is a node:

- A button on the UI: `Button` node
- A piece of text: `Label` node
- A container that holds other things: `VBoxContainer` node
- A timer: `Timer` node
- A background image: `TextureRect` node

Each node type does one specific thing. Complexity comes from combining them.

### What is a Scene?

A **scene** is a saved collection of nodes arranged in a tree (parent and children). ⁽[⁴](citations.md#4)⁾

Example scene tree for a Skill Panel:

```
SkillPanel (PanelContainer)          <- root node of this scene
 +-- VBoxContainer                   <- arranges children vertically
      +-- SkillIcon (TextureRect)    <- shows the skill icon
      +-- SkillName (Label)          <- "Woodcutting"
      +-- LevelLabel (Label)         <- "Level 42"
      +-- XPBar (ProgressBar)        <- shows XP progress
```

Scenes can be **instanced**, meaning the same scene is used as a reusable template.
A `SkillPanel` scene can be instanced ten times, once for each skill.

### Scene Files

Scenes are saved as `.tscn` files in the project folder. They can be opened by
double-clicking in the FileSystem panel.

---

## 1.5 GDScript

GDScript is Godot's built-in language, similar in syntax to Python. ⁽[⁴](citations.md#4)⁾

### Attaching a Script to a Node

1. Select a node in the Scene panel.
2. Click the scroll icon at the top of the Scene panel (or right-click and choose Attach Script).
3. Accept the default path and click **Create**.

The script file opens in the code editor.

### GDScript Fundamentals

```gdscript
# Every script starts with an 'extends' declaration telling Godot
# what type of node this script is attached to
extends Node

# --- VARIABLES ---
# Variables store data. Use 'var' to declare them.
var player_name = "Hero"        # String (text)
var player_level = 1            # Integer (whole number)
var player_xp = 0.0             # Float (decimal number)
var is_alive = true             # Boolean (true or false)
var inventory = []              # Array (list of items)
var stats = {}                  # Dictionary (key:value pairs)

# Typed variables (recommended: catches errors early)
var skill_level: int = 1
var xp_progress: float = 0.0
var skill_name: String = "Woodcutting"

# Constants (values that never change; ALL_CAPS by convention)
const MAX_LEVEL: int = 99
const BASE_XP_REQUIREMENT: int = 100


# --- BUILT-IN FUNCTIONS ---
# _ready() is called once when the node enters the scene tree
func _ready() -> void:
    print("Game started!")
    print("Player name: ", player_name)

# _process(delta) is called every frame (60 times per second by default)
# delta = seconds since last frame (approximately 0.0167 at 60fps)
func _process(delta: float) -> void:
    # This runs every frame.
    # For an idle game, Timers are used instead (more efficient).
    pass


# --- CUSTOM FUNCTIONS ---
# Define custom functions with 'func'
func add_xp(amount: int) -> void:
    # void means this function returns nothing
    xp_progress += amount
    print("Gained ", amount, " XP. Total: ", xp_progress)
    check_level_up()

func get_xp_required_for_level(level: int) -> int:
    # This function returns a value (int)
    # Classic RPG XP formula: base * level^1.5
    return int(BASE_XP_REQUIREMENT * pow(level, 1.5))

func check_level_up() -> void:
    var xp_needed = get_xp_required_for_level(skill_level)
    if xp_progress >= xp_needed:
        skill_level += 1
        xp_progress -= xp_needed   # carry over extra XP
        print("LEVEL UP! Now level: ", skill_level)


# --- IF / ELSE ---
func describe_level() -> String:
    if skill_level < 10:
        return "Beginner"
    elif skill_level < 50:
        return "Intermediate"
    elif skill_level < 99:
        return "Advanced"
    else:
        return "Master"


# --- LOOPS ---
func print_first_10_levels() -> void:
    # for loop
    for i in range(1, 11):   # 1 through 10 (range is exclusive of end)
        var xp = get_xp_required_for_level(i)
        print("Level ", i, " requires ", xp, " XP")

    # while loop (use with care; can loop forever if not carefully written)
    var count = 0
    while count < 5:
        print("Count: ", count)
        count += 1


# --- ARRAYS ---
func array_examples() -> void:
    var items = ["Logs", "Oak Logs", "Maple Logs"]

    print(items[0])            # "Logs" -- index starts at 0
    items.append("Yew Logs")   # add to end
    items.pop_back()           # remove from end
    print(items.size())        # number of items

    # Loop through all items
    for item in items:
        print(item)


# --- DICTIONARIES ---
func dictionary_examples() -> void:
    # A dictionary maps keys to values; great for item and skill data
    var woodcutting = {
        "name": "Woodcutting",
        "level": 1,
        "xp": 0,
        "icon": "res://assets/icons/woodcutting.png"
    }

    print(woodcutting["name"])          # "Woodcutting"
    print(woodcutting.get("level", 0))  # safer access with default value
    woodcutting["level"] = 5            # update a value
    woodcutting["unlocked"] = true       # add a new key
```

---

## 1.6 Signals

Signals are Godot's event system. ⁽[⁴](citations.md#4)⁾ Instead of nodes directly calling each
other's functions (tight coupling), nodes emit signals that other nodes can listen to.
The model is: "When X happens, notify everyone who cares."

```gdscript
# ===== IN THE EMITTING SCRIPT (e.g. SkillManager.gd) =====
extends Node

# Declare custom signals
signal level_up(skill_name: String, new_level: int)
signal xp_gained(skill_name: String, amount: int)

func train_skill(skill_name: String) -> void:
    var xp_amount = 10
    # Emit the signal; any connected listeners will be notified
    xp_gained.emit(skill_name, xp_amount)

    if check_level_up_occurred(skill_name):
        var new_level = get_skill_level(skill_name)
        level_up.emit(skill_name, new_level)


# ===== IN A LISTENING SCRIPT (e.g. UI/SkillPanel.gd) =====
extends PanelContainer

func _ready() -> void:
    # Connect to the SkillManager signal
    # SkillManager is an Autoload (globally accessible -- see Section 1.7)
    SkillManager.level_up.connect(_on_level_up)
    SkillManager.xp_gained.connect(_on_xp_gained)

func _on_level_up(skill_name: String, new_level: int) -> void:
    print("UI updated: ", skill_name, " is now level ", new_level)

func _on_xp_gained(skill_name: String, amount: int) -> void:
    # Update XP bar display
    pass
```

Signals can also be connected in the editor (no code required) via the Node tab
in the Inspector. For beginners, editor connections work well for UI buttons.

---

## 1.7 Autoloads (Singletons)

An **Autoload** is a script that loads once when the game starts and stays active for the
entire session, accessible from any other script by name. ⁽[⁶](citations.md#6)⁾ ⁽[⁷](citations.md#7)⁾

Use autoloads for global systems that every part of the game needs:

- `GameData`: all item, skill, and enemy definitions
- `SkillManager`: player skill levels and XP
- `InventoryManager`: player inventory and bank
- `SaveManager`: save and load game data
- `EventBus`: a central signal hub

### Creating an Autoload

1. Create a script, e.g. `res://autoloads/SkillManager.gd`
2. Go to **Project > Project Settings > AutoLoad** tab
3. Click the folder icon, select the script
4. Set a **name** (e.g. `SkillManager`); this is how it is accessed everywhere
5. Click **Add**

Any script can now call `SkillManager.add_xp("Woodcutting", 10)` without needing a reference.

### Autoload Best Practices ⁽[⁶](citations.md#6)⁾

- Use autoloads for global, singular systems (save, skills, inventory).
- Do not use autoloads for scene-specific UI; put that in the scene itself.
- Do not access autoloads in `_init()`; they may not exist yet during initialization.
- Avoid circular dependencies (A needs B, B needs A will cause the game to hang on startup).

---

## 1.8 Resources as Data Objects

A `Resource` in Godot is a data container that can be saved to disk, shared between nodes,
and referenced multiple times. ⁽[⁸](citations.md#8)⁾

For an idle game, Resources work well for defining:

- `ItemData`: name, icon, stack size, sell value
- `SkillData`: name, max level, icon, XP table
- `EnemyData`: name, HP, attack, loot table
- `RecipeData`: ingredients, output, XP reward

```gdscript
# ItemData.gd -- a custom Resource class for items
class_name ItemData
extends Resource

@export var item_id: String = ""           # unique identifier e.g. "oak_logs"
@export var display_name: String = ""      # "Oak Logs"
@export var description: String = ""       # tooltip text
@export var icon: Texture2D               # the item icon image
@export var stack_size: int = 999          # max per inventory slot
@export var sell_value: int = 0            # gold when sold
@export var item_type: String = "material" # "material", "equipment", "food"
```

Instances are created in the editor (right-click in FileSystem > New Resource > ItemData),
filled in via the Inspector, and saved as `.tres` files. Loading in code:

```gdscript
# Loading a resource
var oak_logs: ItemData = preload("res://data/items/oak_logs.tres")
print(oak_logs.display_name)  # "Oak Logs"

# Or load dynamically (for large databases)
var item = ResourceLoader.load("res://data/items/" + item_id + ".tres")
```

---

## 1.9 Project Folder Structure

Recommended structure for an idle game: ⁽[⁹](citations.md#9)⁾

```
MyIdleGame/
+-- project.godot           <- Godot project file
+-- .gitignore              <- Git ignore rules
+-- autoloads/              <- Global manager scripts
|   +-- GameData.gd         <- Item, skill, enemy databases
|   +-- SkillManager.gd     <- Skill XP and levels
|   +-- InventoryManager.gd <- Player bank and inventory
|   +-- CombatManager.gd    <- Auto-combat system
|   +-- SaveManager.gd      <- Save and load system
|   +-- EventBus.gd         <- Central signal hub
+-- scenes/                 <- Scene files (.tscn)
|   +-- main/               <- Main game scene
|   +-- ui/                 <- UI panels and widgets
|   |   +-- skill_panel/
|   |   +-- inventory/
|   |   +-- combat/
|   |   +-- crafting/
|   +-- components/         <- Reusable scene pieces
+-- scripts/                <- Standalone script files
+-- data/                   <- Resource files (.tres)
|   +-- items/
|   +-- skills/
|   +-- enemies/
|   +-- recipes/
+-- assets/                 <- Art and audio
|   +-- icons/              <- 32x32 or 64x64 PNG icons
|   +-- ui/                 <- UI panel images, backgrounds
|   +-- fonts/              <- .ttf or .otf fonts
|   +-- audio/              <- .ogg sound files
+-- theme/                  <- Godot theme files
    +-- main_theme.theme
```

---

## 1.10 The Play Buttons

- **Play**: Run the whole project from the Main Scene
- **Play Scene**: Run only the currently open scene
- **Pause**: Pause execution (useful for debugging)
- **Stop**: Stop the game

**Play Scene** is the most frequently used during development; it is faster than running
the whole game every time a change is made.

---

## Sources

[1] godotengine.org/download -- official download page
[2] github.com/godotengine/godot/releases -- version 4.6.2 confirmed latest stable
[3] gamedevacademy.org/godot-4-game-tutorial -- editor interface overview
[4] gotut.net/scenes-nodes-and-scripts-in-godot-4 -- nodes, scenes, scripts fundamentals
[5] gdquest.com/library/first_3d_game_godot4 -- GDScript type hints and best practices
[6] school.gdquest.com/glossary/singleton -- autoload/singleton patterns and anti-patterns
[7] gd-agentic-skills autoload-architecture.md -- expert autoload rules
[8] medium.com/@sfmayke resource-based-architecture-for-godot-4 -- resource architecture
[9] generalistprogrammer.com/tutorials/godot-4-complete-tutorial -- project structure guidance

---

*Back to [complete guide](../complete-guide.md) | Next: [Incremental Design](02-incremental-design.md)*
