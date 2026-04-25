# Reference 13: Mobile Export and Touch UI

Covers: Setting up Godot for Android export, touch input handling, adapting
the idle game UI for touchscreens, and performance considerations for mobile.

---

## 13.1 Android Export Prerequisites

The official Godot documentation lists the following requirements for Android export. ⁽[²²¹](citations.md#221)⁾

1. **Install OpenJDK 17** (required for the Android build tools)
2. **Install Android Studio** (provides the Android SDK)
3. In Android Studio: install Android SDK and Android Build-Tools
4. In Godot: go to **Editor, Editor Settings, Export, Android** and set the paths
   to the Java SDK and Android SDK locations
5. Download Android export templates: **Project, Export, Manage Export Templates**

A one-time setup taking approximately 30 minutes. Once configured, export is a
single click from the Export dialog.

---

## 13.2 Project Settings for Mobile

Before building for Android, adjust several project settings. ⁽[²²²](citations.md#222)⁾

```
Project Settings -> Display -> Window:
  Width: 1080
  Height: 1920         (portrait orientation for most idle games)
  Mode: window         (or fullscreen for release builds)
  Stretch Mode: canvas_items
  Stretch Aspect: expand

Project Settings -> Display -> Window -> Handheld:
  Orientation: portrait  (or landscape if UI suits it better)
```

For an idle RPG, portrait orientation works well: it matches how most mobile users
hold their phone and gives a tall panel for skill lists and combat logs.

---

## 13.3 Touch Input

Godot maps touch events to `InputEventScreenTouch` and `InputEventScreenDrag`. ⁽[²²³](citations.md#223)⁾

For an idle game, the UI is almost entirely button-based, so Godot's built-in Control
nodes handle touch automatically. Buttons, scroll containers, and sliders respond to
touch without any additional code.

For custom touch areas:

```gdscript
# Handling touch input in a custom Control node
func _input(event: InputEvent) -> void:
    if event is InputEventScreenTouch:
        if event.pressed:
            # Finger pressed down at event.position
            _handle_touch_start(event.position)
        else:
            # Finger lifted
            _handle_touch_end(event.position)

    elif event is InputEventScreenDrag:
        # Finger moving; event.position is current, event.relative is movement delta
        _handle_touch_drag(event.position, event.relative)
```

### Emulating Touch in the Editor

During development on desktop, enable touch emulation to test mobile behaviour
without a physical device:

**Project Settings, Input Devices, Pointing: Emulate Touch From Mouse = enabled**

This makes mouse clicks behave like single-finger touches.

---

## 13.4 Adapting the Idle Game UI for Mobile

The existing TabContainer layout works well on mobile with a few adjustments. ⁽[²²³](citations.md#223)⁾

### Minimum Touch Target Sizes

Buttons and interactive elements should be at least 80-120 pixels on a 1080p base
resolution to be reliably tappable. ⁽[²²³](citations.md#223)⁾

```gdscript
# In ThemeBuilder.gd, increase content margins for mobile:
btn_normal.content_margin_left = 20    # was 12
btn_normal.content_margin_right = 20
btn_normal.content_margin_top = 14     # was 6
btn_normal.content_margin_bottom = 14
```

### ScrollContainer for Long Lists

Skill lists, recipe lists, and enemy lists should always be inside a `ScrollContainer`
on mobile. Godot's ScrollContainer supports touch swipe scrolling automatically.

```
VBoxContainer
 +-- ScrollContainer (fill remaining height)
      +-- VBoxContainer (skills list, recipes, etc.)
```

### Font Sizes

Text that is readable at 14px on a 1080p desktop may be too small on a phone held
at arm's length. Increase base font sizes by 20-30% for the mobile build, or use
a separate mobile theme:

```gdscript
# In ThemeBuilder.gd -- optional mobile_mode parameter
static func create_game_theme(mobile_mode: bool = false) -> Theme:
    var theme = Theme.new()
    var base_font_size = 18 if mobile_mode else 14
    theme.set_default_font_size(base_font_size)
    # ... rest of theme setup
    return theme
```

### Tab Icons vs Tab Text

On small screens, tab text may be too small or too crowded. Consider using icons
rather than text for the tab bar:

```gdscript
# Set tab icons instead of text titles
tab_container.set_tab_icon(0, preload("res://assets/icons/ui/tab_skills.png"))
tab_container.set_tab_icon(1, preload("res://assets/icons/ui/tab_combat.png"))
# ... etc.
# Also clear the text titles so only icons show:
tab_container.set_tab_title(0, "")
tab_container.set_tab_title(1, "")
```

---

## 13.5 Performance Considerations

Mobile devices have more limited resources than desktop. ⁽[²²²](citations.md#222)⁾

- **Texture compression:** In the Import tab, set Compress Mode to VRAM Compressed
  for all textures used in the game. This reduces GPU memory usage significantly.
- **Limit active nodes:** The idle game's UI-only design means very few nodes are
  active at once, which is already well-suited for mobile.
- **Avoid per-frame logic in _process when idle:** The tick engine already accumulates
  delta and only does meaningful work at action-time intervals, which is efficient.
- **Use `OS.get_ticks_msec()` for timestamps**, not `Time.get_datetime_string_from_system()`,
  when saving the offline timestamp. The former is always available, the latter may
  behave differently across platforms.

---

## 13.6 Exporting the APK

Once the Android prerequisites are installed:

1. Go to **Project, Export**
2. Click **Add, Android**
3. Fill in:
   - Package: unique reverse-domain name (e.g. `com.yourname.mygame`)
   - Version Name: human-readable (e.g. `1.0.0`)
   - Version Code: integer increment per release (e.g. `1`)
4. Under **Keystore**: create or provide a keystore file for signing
   (required for Google Play; optional for personal testing)
5. Click **Export Project** to generate an APK file
6. Install on a physical device via ADB: `adb install MyGame.apk`

For distribution on Google Play, the APK must be signed with a release keystore.
Godot's export dialog has fields for the keystore path and passwords.

---

## Sources

[221] docs.godotengine.org/en/stable/tutorials/export/exporting_for_android -- official Android export guide
[222] developer.android.com/games/engines/godot/godot-formfactor -- form factor and resolution guide
[223] inairspace.com/blogs/learn-with-inair/godot-touch-controls-for-mobile -- touch target sizes, touch input

---

*Back to [Audio](12-audio.md) | Next: [Modding Support](14-modding.md)*
