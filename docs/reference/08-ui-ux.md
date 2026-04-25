# Reference 08: UI/UX for Incremental Games in Godot 4

Covers: Godot's theme system, TabContainer layout, StyleBoxFlat, tooltips,
progress bars, number formatting, notification popups, and responsive design.

---

## 8.1 Godot's Theme System

Godot's theme works like CSS for game UI. ⁽[³⁶](citations.md#36)⁾ ⁽[³⁷](citations.md#37)⁾ A single `.theme` file is
defined once, and every Control node in the scene inherits from it.

### Creating the Game Theme

1. In the FileSystem, right-click `res://theme/`, then New Resource, then select **Theme**.
2. Save as `main_theme.theme`.
3. In the root Control node's Inspector, drag the theme file onto the **Theme** property.
4. Every child Control inherits the theme automatically.

### StyleBoxFlat

`StyleBoxFlat` is Godot's CSS box model. ⁽[³⁶](citations.md#36)⁾ It handles background color, rounded
corners, border, shadows, and padding:

```gdscript
# ThemeBuilder.gd -- build the game theme via code
# Call from an autoload to apply the theme at startup

static func create_game_theme() -> Theme:
    var theme = Theme.new()

    # --- PANEL BACKGROUND ---
    var panel_bg = StyleBoxFlat.new()
    panel_bg.bg_color = Color(0.12, 0.14, 0.18)         # dark navy background
    panel_bg.corner_radius_top_left = 6
    panel_bg.corner_radius_top_right = 6
    panel_bg.corner_radius_bottom_left = 6
    panel_bg.corner_radius_bottom_right = 6
    panel_bg.border_width_left = 1
    panel_bg.border_width_right = 1
    panel_bg.border_width_top = 1
    panel_bg.border_width_bottom = 1
    panel_bg.border_color = Color(0.3, 0.35, 0.45)
    panel_bg.content_margin_left = 8
    panel_bg.content_margin_right = 8
    panel_bg.content_margin_top = 8
    panel_bg.content_margin_bottom = 8
    theme.set_stylebox("panel", "Panel", panel_bg)

    # --- BUTTON NORMAL ---
    var btn_normal = StyleBoxFlat.new()
    btn_normal.bg_color = Color(0.2, 0.35, 0.55)
    btn_normal.corner_radius_top_left = 4
    btn_normal.corner_radius_top_right = 4
    btn_normal.corner_radius_bottom_left = 4
    btn_normal.corner_radius_bottom_right = 4
    btn_normal.content_margin_left = 12
    btn_normal.content_margin_right = 12
    btn_normal.content_margin_top = 6
    btn_normal.content_margin_bottom = 6
    theme.set_stylebox("normal", "Button", btn_normal)

    # --- BUTTON HOVER ---
    var btn_hover = btn_normal.duplicate()
    btn_hover.bg_color = Color(0.3, 0.45, 0.65)
    theme.set_stylebox("hover", "Button", btn_hover)

    # --- BUTTON PRESSED ---
    var btn_pressed = btn_normal.duplicate()
    btn_pressed.bg_color = Color(0.15, 0.25, 0.45)
    theme.set_stylebox("pressed", "Button", btn_pressed)

    # --- BUTTON DISABLED ---
    var btn_disabled = btn_normal.duplicate()
    btn_disabled.bg_color = Color(0.15, 0.15, 0.18)
    btn_disabled.border_color = Color(0.25, 0.25, 0.3)
    theme.set_stylebox("disabled", "Button", btn_disabled)

    # --- PROGRESS BAR (XP bars) ---
    var pb_bg = StyleBoxFlat.new()
    pb_bg.bg_color = Color(0.1, 0.1, 0.14)
    pb_bg.corner_radius_top_left = 3
    pb_bg.corner_radius_top_right = 3
    pb_bg.corner_radius_bottom_left = 3
    pb_bg.corner_radius_bottom_right = 3
    theme.set_stylebox("background", "ProgressBar", pb_bg)

    var pb_fill = StyleBoxFlat.new()
    pb_fill.bg_color = Color(0.2, 0.75, 0.35)            # green XP fill
    pb_fill.corner_radius_top_left = 3
    pb_fill.corner_radius_top_right = 3
    pb_fill.corner_radius_bottom_left = 3
    pb_fill.corner_radius_bottom_right = 3
    theme.set_stylebox("fill", "ProgressBar", pb_fill)

    # --- LABEL COLORS ---
    theme.set_color("font_color", "Label", Color(0.9, 0.9, 0.95))

    return theme
```

---

## 8.2 Main Layout with TabContainer

The core UI for an idle RPG is a **TabContainer** with one tab per major system. ⁽[³⁸](citations.md#38)⁾

```gdscript
# MainUI.gd -- root of the entire game UI
extends Control

@onready var tab_container = $TabContainer

func _ready() -> void:
    # The TabContainer automatically creates tabs from its children names.
    # Use set_tab_title() to customize the display name:
    tab_container.set_tab_title(0, "Skills")
    tab_container.set_tab_title(1, "Combat")
    tab_container.set_tab_title(2, "Crafting")
    tab_container.set_tab_title(3, "Bank")
    tab_container.set_tab_title(4, "Shop")
    tab_container.set_tab_title(5, "Settings")
```

Scene tree structure:

```
MainUI (Control, fills screen)
+-- TabContainer (anchored: full rect)
    +-- SkillsTab (VBoxContainer)
    +-- CombatTab (HBoxContainer)
    +-- CraftingTab (HSplitContainer)
    +-- BankTab (GridContainer)
    +-- ShopTab (ScrollContainer)
    +-- SettingsTab (VBoxContainer)
```

---

## 8.3 Skill Panel Component

Each skill gets its own reusable panel scene:

```gdscript
# SkillPanel.gd -- displays one skill's info and current action
extends PanelContainer

@export var skill_id: String = ""

@onready var skill_icon = $HBoxContainer/SkillIcon
@onready var skill_name_label = $HBoxContainer/VBoxContainer/SkillNameLabel
@onready var level_label = $HBoxContainer/VBoxContainer/LevelLabel
@onready var xp_bar = $HBoxContainer/VBoxContainer/XPBar
@onready var xp_label = $HBoxContainer/VBoxContainer/XPLabel

func _ready() -> void:
    if skill_id == "":
        return

    var skill_data = GameData.get_skill(skill_id)
    if skill_data:
        skill_name_label.text = skill_data.display_name
        skill_icon.texture = skill_data.icon

    Services.events.skill_xp_gained.connect(_on_xp_gained)
    Services.events.skill_level_up.connect(_on_level_up)

    _update_display()

func _update_display() -> void:
    var level = Services.skills.get_level(skill_id)
    var current_xp = Services.skills.get_xp(skill_id)
    var xp_this_level = current_xp - XPSystem.xp_to_reach_level(level)
    var xp_for_next = XPSystem.xp_to_next_level(level, current_xp)

    level_label.text = "Level " + str(level)

    xp_bar.min_value = 0.0
    xp_bar.max_value = xp_for_next + xp_this_level
    xp_bar.value = xp_this_level

    xp_label.text = NumberFormatter.format(xp_this_level) + \
        " / " + NumberFormatter.format(xp_for_next + xp_this_level) + " XP"

func _on_xp_gained(gained_skill_id: String, _amount: float, _total: float) -> void:
    if gained_skill_id != skill_id:
        return
    _update_display()
    _show_xp_popup(_amount)

func _on_level_up(gained_skill_id: String, new_level: int) -> void:
    if gained_skill_id != skill_id:
        return
    level_label.text = "Level " + str(new_level)
    _show_level_up_effect()

func _show_xp_popup(amount: float) -> void:
    # Create a floating "+37 XP" label that fades out
    var popup = Label.new()
    popup.text = "+" + NumberFormatter.format(amount) + " XP"
    popup.add_theme_color_override("font_color", Color(0.4, 1.0, 0.5))
    add_child(popup)
    popup.position = Vector2(size.x * 0.5, 0)

    var tween = create_tween()
    tween.parallel().tween_property(popup, "position:y", -40.0, 0.8)
    tween.parallel().tween_property(popup, "modulate:a", 0.0, 0.8)
    tween.tween_callback(popup.queue_free)

func _show_level_up_effect() -> void:
    # Flash the panel gold on level up
    var tween = create_tween()
    tween.tween_property(self, "modulate", Color(1.5, 1.3, 0.3), 0.2)
    tween.tween_property(self, "modulate", Color(1.0, 1.0, 1.0), 0.5)
```

---

## 8.4 Tooltips

```gdscript
# Tooltip.gd -- global tooltip that follows the mouse
# Add as a child of a CanvasLayer that is always on top
extends PanelContainer

@onready var title_label = $VBoxContainer/TitleLabel
@onready var description_label = $VBoxContainer/DescriptionLabel
@onready var stats_label = $VBoxContainer/StatsLabel

func _ready() -> void:
    hide()

func show_tooltip(title: String, description: String, extra: String = "") -> void:
    title_label.text = title
    description_label.text = description
    stats_label.text = extra
    stats_label.visible = extra != ""
    show()

func hide_tooltip() -> void:
    hide()

func _process(_delta: float) -> void:
    if visible:
        var mouse = get_viewport().get_mouse_position()
        var screen_size = get_viewport_rect().size
        var tooltip_size = size

        var pos = mouse + Vector2(16, 16)
        pos.x = min(pos.x, screen_size.x - tooltip_size.x - 8)
        pos.y = min(pos.y, screen_size.y - tooltip_size.y - 8)
        global_position = pos
```

```gdscript
# TooltipTrigger.gd -- attach to any node to give it a tooltip
extends Control

@export var tooltip_title: String = ""
@export var tooltip_description: String = ""
@export var tooltip_extra: String = ""

func _ready() -> void:
    mouse_entered.connect(_on_mouse_entered)
    mouse_exited.connect(_on_mouse_exited)

func _on_mouse_entered() -> void:
    TooltipLayer.show_tooltip(tooltip_title, tooltip_description, tooltip_extra)

func _on_mouse_exited() -> void:
    TooltipLayer.hide_tooltip()
```

---

## 8.5 Number Formatting

Large numbers must be formatted for readability. ⁽[¹⁶](citations.md#16)⁾

```gdscript
# NumberFormatter.gd
class_name NumberFormatter

static func format(value: float) -> String:
    var abs_val = abs(value)
    var sign = "-" if value < 0 else ""

    if abs_val >= 1_000_000_000_000.0:
        return sign + "%.2fT" % (abs_val / 1_000_000_000_000.0)
    elif abs_val >= 1_000_000_000.0:
        return sign + "%.2fB" % (abs_val / 1_000_000_000.0)
    elif abs_val >= 1_000_000.0:
        return sign + "%.2fM" % (abs_val / 1_000_000.0)
    elif abs_val >= 10_000.0:
        return sign + "%.1fK" % (abs_val / 1_000.0)
    elif abs_val >= 1_000.0:
        return sign + "%s" % _add_commas(int(abs_val))
    else:
        return sign + str(int(abs_val))

# Formats integer with comma separators: 1234567 -> "1,234,567"
static func _add_commas(value: int) -> String:
    var s = str(value)
    var result = ""
    var count = 0
    for i in range(s.length() - 1, -1, -1):
        if count > 0 and count % 3 == 0:
            result = "," + result
        result = s[i] + result
        count += 1
    return result

# Format rate: "1.23K XP/hr"
static func format_rate(value_per_second: float, unit: String = "") -> String:
    var per_hour = value_per_second * 3600.0
    return format(per_hour) + (" " + unit if unit != "" else "") + "/hr"

# Format time: 3661 -> "1h 1m 1s"
static func format_time(seconds: float) -> String:
    var s = int(seconds)
    var hours = s / 3600
    var minutes = (s % 3600) / 60
    var secs = s % 60

    if hours > 0:
        return "%dh %dm %ds" % [hours, minutes, secs]
    elif minutes > 0:
        return "%dm %ds" % [minutes, secs]
    else:
        return "%ds" % secs
```

---

## 8.6 Notification System

```gdscript
# NotificationManager.gd -- shows popup notifications (level up, rare drop, etc.)
# Add as autoload or CanvasLayer child
extends CanvasLayer

const NOTIFICATION_SCENE = preload("res://scenes/ui/components/Notification.tscn")

var _notification_queue: Array = []
var _showing = false

func show_notification(text: String, color: Color = Color.WHITE, duration: float = 2.5) -> void:
    _notification_queue.append({"text": text, "color": color, "duration": duration})
    if not _showing:
        _show_next()

func _show_next() -> void:
    if _notification_queue.is_empty():
        _showing = false
        return

    _showing = true
    var data = _notification_queue.pop_front()

    var notif = NOTIFICATION_SCENE.instantiate()
    add_child(notif)
    notif.setup(data.text, data.color)

    await get_tree().create_timer(data.duration).timeout
    notif.queue_free()
    _show_next()
```

---

## 8.7 Progress Bar with Rate Display

```gdscript
# ActionProgressBar.gd -- shows progress for a running skill action
extends Control

@onready var bar = $ProgressBar
@onready var time_label = $TimeLabel
@onready var rate_label = $RateLabel

var _xp_per_action: float = 25.0

func set_action(action: ActionData) -> void:
    bar.max_value = action.base_action_time
    bar.value = 0.0
    _xp_per_action = action.xp_per_action
    rate_label.text = NumberFormatter.format_rate(
        action.xp_per_action / action.base_action_time, "XP"
    )

func _process(delta: float) -> void:
    if bar.value < bar.max_value:
        bar.value += delta
        var remaining = bar.max_value - bar.value
        time_label.text = "%.1fs" % remaining
    else:
        bar.value = 0.0
```

---

## 8.8 Responsive Design

- **Anchor and Margin:** Use the Anchor presets (Full Rect for full-screen panels)
- **Containers:** Use `VBoxContainer`, `HBoxContainer`, and `GridContainer` instead of manual positioning; they arrange children automatically ⁽[³⁸](citations.md#38)⁾
- **Minimum Size:** Set custom minimum sizes on nodes to prevent UI from collapsing
- **ScrollContainer:** Wrap long skill and recipe lists in a `ScrollContainer`
- **Base resolution:** 1920x1080. Set in Project Settings under Display then Window. Use `canvas_items` stretch mode for consistent scaling across resolutions. ⁽[³⁶](citations.md#36)⁾

```
Project Settings -> Display -> Window:
  Width: 1920
  Height: 1080
  Stretch Mode: canvas_items
  Stretch Aspect: expand
```

---

## Sources

[16] apptrove.com/how-to-make-an-idle-game -- number display, idle game UI best practices
[36] artofstyleframe.com/blog/godot-game-art-visual-design-guide -- theme system, StyleBoxFlat, resolution
[37] school.gdquest.com/courses all_theme_editor_areas -- theme editor deep dive
[38] school.gdquest.com/courses all_the_containers -- container types overview

---

*Back to [Crafting and Resources](07-crafting-resources.md) | Next: [Idle Mechanics](09-idle-mechanics.md)*
