# Reference 09: Idle Mechanics and Offline Progress

Covers: The game tick engine, saving timestamps, offline progress calculation,
the welcome-back summary screen, and balancing idle vs active rewards.

---

## 9.1 The Tick Engine

An idle game needs a tick engine: a regular heartbeat that drives all skill actions,
combat, and crafting. In Godot, this means using `_process(delta)` with delta accumulation
rather than a `Timer` node, which gives more predictable results and makes offline
simulation straightforward. ⁽[³⁹](citations.md#39)⁾

```gdscript
# TickEngine.gd -- the heartbeat of the game
# Add this as a Node child of the main scene, or as an autoload
extends Node

# How often global updates fire (rate display, autosave triggers, etc.)
const GLOBAL_TICK_INTERVAL: float = 1.0

var _global_tick_timer: float = 0.0

signal global_tick(tick_number: int)

var _tick_count: int = 0

func _process(delta: float) -> void:
    # Tick all active systems every frame (they manage their own timers internally)
    Services.skills.tick(delta)
    Services.crafting.tick(delta)
    Services.combat.tick(delta)

    # Global tick for rate display updates, autosave checks, etc.
    _global_tick_timer += delta
    if _global_tick_timer >= GLOBAL_TICK_INTERVAL:
        _global_tick_timer -= GLOBAL_TICK_INTERVAL
        _tick_count += 1
        global_tick.emit(_tick_count)
```

---

## 9.2 Saving Timestamps for Offline Progress

The core of offline progress is a single formula: ⁽[⁴⁰](citations.md#40)⁾ ⁽[⁴¹](citations.md#41)⁾

```
offline_gains = floor(elapsed_seconds / action_time) * rate_per_action
```

The `SaveService` must record the current Unix timestamp every time it saves:

```gdscript
# In SaveService.save_game():
var save_data = {
    "version": 1,
    "timestamp": Time.get_unix_time_from_system(),  # <-- critical
    "skills": Services.skills.serialize(),
    # ... etc.
}
```

On load, the elapsed time is calculated and capped at 24 hours:

```gdscript
# In SaveService.load_game():
var last_timestamp: float = data.get("timestamp", Time.get_unix_time_from_system())
var current_time: float = Time.get_unix_time_from_system()
var elapsed: float = current_time - last_timestamp

# Cap at 24 hours (86400 seconds), matching Melvor's offline design
elapsed = min(elapsed, 86400.0)

if elapsed > 5.0:
    _run_offline_simulation(elapsed)
```

---

## 9.3 Offline Simulation

```gdscript
# OfflineProgressSystem.gd
# Calculates and applies all offline gains
class_name OfflineProgressSystem

static func simulate(elapsed_seconds: float) -> Dictionary:
    var summary = {
        "elapsed_seconds": elapsed_seconds,
        "elapsed_formatted": NumberFormatter.format_time(elapsed_seconds),
        "skills": {},
        "items": {},
        "kills": 0,
    }

    # --- SIMULATE GATHERING SKILLS ---
    for skill_id in ["woodcutting", "mining", "fishing"]:
        var skill_result = _simulate_gathering(skill_id, elapsed_seconds)
        if skill_result.actions > 0:
            summary.skills[skill_id] = skill_result
            for item_id in skill_result.items:
                summary.items[item_id] = summary.items.get(item_id, 0) + skill_result.items[item_id]

    # --- SIMULATE ARTISAN SKILLS ---
    for skill_id in ["cooking", "smithing", "crafting", "fletching", "firemaking"]:
        var craft_result = Services.crafting.simulate_offline(skill_id, elapsed_seconds)
        if craft_result.get("quantity", 0) > 0:
            summary.skills[skill_id] = craft_result

    # --- SIMULATE COMBAT ---
    var combat_result = Services.combat.simulate_offline(elapsed_seconds)
    if combat_result.get("kills", 0) > 0:
        summary.kills = combat_result.kills
        for item_id in combat_result.get("loot", {}):
            summary.items[item_id] = summary.items.get(item_id, 0) + combat_result.loot[item_id]

    return summary

static func _simulate_gathering(skill_id: String, elapsed_seconds: float) -> Dictionary:
    var active_action = Services.skills.get_active_action(skill_id)
    if active_action == null:
        return {"actions": 0, "xp": 0.0, "items": {}}

    var action_time = active_action.base_action_time
    var num_actions = int(elapsed_seconds / action_time)

    if num_actions == 0:
        return {"actions": 0, "xp": 0.0, "items": {}}

    var total_xp = active_action.xp_per_action * num_actions
    var total_items: Dictionary = {}

    for _i in range(num_actions):
        for entry in active_action.loot_table:
            if randf() <= entry.chance:
                var qty = randi_range(entry.min_quantity, entry.max_quantity)
                total_items[entry.item_id] = total_items.get(entry.item_id, 0) + qty

    # Apply results to game state
    Services.skills.add_xp(skill_id, total_xp)
    for item_id in total_items:
        Services.inventory.add_item(item_id, total_items[item_id])

    return {
        "actions": num_actions,
        "xp": total_xp,
        "items": total_items,
    }
```

---

## 9.4 Welcome-Back Summary Screen

```gdscript
# OfflineSummaryScreen.gd
# Show this popup after loading a save with meaningful offline progress
extends PanelContainer

@onready var title_label = $VBoxContainer/TitleLabel
@onready var time_label = $VBoxContainer/TimeLabel
@onready var skills_list = $VBoxContainer/ScrollContainer/SkillsList
@onready var items_list = $VBoxContainer/ScrollContainer2/ItemsList
@onready var close_button = $VBoxContainer/CloseButton

func _ready() -> void:
    Services.events.offline_progress_calculated.connect(_on_offline_progress)
    close_button.pressed.connect(hide)
    hide()

func _on_offline_progress(elapsed_seconds: float, summary: Dictionary) -> void:
    if elapsed_seconds < 30.0:
        return  # not worth showing for very short gaps

    title_label.text = "Welcome Back!"
    time_label.text = "Away for " + NumberFormatter.format_time(elapsed_seconds)

    # Clear previous content
    for child in skills_list.get_children():
        child.queue_free()
    for child in items_list.get_children():
        child.queue_free()

    # Show skill gains
    for skill_id in summary.skills:
        var skill_data = summary.skills[skill_id]
        var label = Label.new()
        var skill_ref = GameData.get_skill(skill_id)
        var skill_name = skill_ref.display_name if skill_ref else skill_id
        label.text = skill_name + ": +" + NumberFormatter.format(skill_data.get("xp", 0.0)) + " XP"
        skills_list.add_child(label)

    # Show item gains sorted by quantity, capped at top 10
    var item_entries = []
    for item_id in summary.items:
        item_entries.append({"id": item_id, "qty": summary.items[item_id]})
    item_entries.sort_custom(func(a, b): return a.qty > b.qty)

    for entry in item_entries.slice(0, 10):
        var item_data = GameData.get_item(entry.id)
        var item_name = item_data.display_name if item_data else entry.id
        var label = Label.new()
        label.text = item_name + ": x" + NumberFormatter.format(entry.qty)
        items_list.add_child(label)

    if summary.kills > 0:
        var kill_label = Label.new()
        kill_label.text = "Enemies defeated: " + str(summary.kills)
        skills_list.add_child(kill_label)

    show()
    await get_tree().process_frame
    position = (get_viewport_rect().size - size) * 0.5
```

---

## 9.5 Rate Display

Players appreciate seeing current efficiency figures. ⁽[¹⁶](citations.md#16)⁾ Displaying rates for
active actions helps them understand their progression speed:

```gdscript
# RateDisplay.gd -- shows XP/hr and items/hr for the active action
extends HBoxContainer

@onready var xp_rate_label = $XPRateLabel
@onready var item_rate_label = $ItemRateLabel

func set_action(action: ActionData) -> void:
    var xp_per_hour = (action.xp_per_action / action.base_action_time) * 3600.0
    xp_rate_label.text = NumberFormatter.format(xp_per_hour) + " XP/hr"

    var items_per_hour = (1.0 / action.base_action_time) * 3600.0
    item_rate_label.text = NumberFormatter.format(items_per_hour) + "/hr"
```

---

## 9.6 Balancing Idle vs Active

| System | Active Advantage | Idle Behavior |
|--------|-----------------|---------------|
| Gathering skills | Switching to higher-tier actions happens immediately | Runs on whatever was last selected |
| Artisan skills | Queuing 100 crafts and switching recipes happens in real time | Runs through queue then stops |
| Combat | Manual eating wastes less food; optimal setup vs each enemy | Auto-eat fires automatically; death risk if underprepared |
| Farming | Multiple crop types planted in sequence | Grows while idle; does not auto-replant ⁽[²⁶](citations.md#26)⁾ |

The 24-hour cap ensures players always have a reason to check in. ⁽[²⁶](citations.md#26)⁾ Without a cap,
players could log in once a week without feeling behind, which reduces daily engagement.

---

## 9.7 Idle-Friendly Tab Indicators

Tabs should communicate which systems are currently active:

```gdscript
# Update tab titles to show which systems are running
func _update_tab_activity() -> void:
    for i in range(tab_container.get_tab_count()):
        var tab_name = tab_container.get_tab_title(i).trim_suffix(" *")
        var is_active = false
        match tab_name:
            "Skills":
                is_active = Services.skills.any_skill_active()
            "Combat":
                is_active = Services.combat.is_in_combat
            "Crafting":
                is_active = Services.crafting.any_craft_active()

        # Append an asterisk to active tabs as a simple indicator
        tab_container.set_tab_title(i, tab_name + " *" if is_active else tab_name)
```

---

## Sources

[16] apptrove.com/how-to-make-an-idle-game -- rate display, engagement patterns
[26] wiki.melvoridle.com/w/Offline_Progression -- 24-hour cap, Melvor implementation
[39] gdscript.com/solutions/godot-timing-tutorial -- delta-based timing patterns
[40] edvins.io/rebuilding-the-welcome-back-mechanic-from-idle-games -- offline formula
[41] gist.github.com/HipHopHuman game loop for idle games -- total_time approach

---

*Back to [UI/UX](08-ui-ux.md) | Next: [GitHub Workflow](10-github-workflow.md)*
