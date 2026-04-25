# Reference 12: Audio Design

Covers: AudioStreamPlayer nodes, the Audio Bus system, an AudioService for idle games,
volume controls, free CC0 audio resources, and audio format guidance for Godot 4.

---

## 12.1 Audio Node Types

Godot provides three AudioStreamPlayer node variants. ⁽[²¹⁷](citations.md#217)⁾

| Node | Use Case |
|------|---------|
| `AudioStreamPlayer` | Non-positional audio: background music, UI sounds, level-up fanfares |
| `AudioStreamPlayer2D` | Positional audio in a 2D scene: sound fades with distance from camera |
| `AudioStreamPlayer3D` | Positional audio in a 3D scene |

For an idle RPG with no spatial gameplay, `AudioStreamPlayer` handles everything.
All skill actions, combat events, and background music play at full volume regardless
of any position in the world.

---

## 12.2 Audio File Formats

Godot prefers specific formats depending on the audio type. ⁽[²¹⁸](citations.md#218)⁾

| Format | Best For | Notes |
|--------|---------|-------|
| `.ogg` | Background music, ambient loops | Preferred by Godot; royalty-free compressed format |
| `.wav` | Short sound effects (clicks, pops, level-up) | Uncompressed; instant playback with no decode delay |
| `.mp3` | Background music (alternative to OGG) | Supported; slightly less preferred than OGG |

Rule of thumb: use `.wav` for short sound effects, `.ogg` or `.mp3` for music and longer audio.

---

## 12.3 The Audio Bus System

Audio Buses are the routing layer for all sound in Godot, similar to a mixing console. ⁽[²¹⁹](citations.md#219)⁾ ⁽[²²⁰](citations.md#220)⁾

Every sound passes through at least the **Master** bus before reaching the speakers.
Custom buses are created in the **Audio** tab at the bottom of the Godot editor.

Recommended bus layout for an idle game:

```
Master (output to speakers)
 +-- BGM   (background music tracks)
 +-- SFX   (all sound effect events)
 +-- UI    (button clicks, menu sounds)
```

Each `AudioStreamPlayer` node has a **Bus** property in the Inspector. Setting it to `"SFX"`
routes all its output through the SFX bus, enabling per-category volume control.

### Controlling Bus Volume in Code

```gdscript
# AudioService.gd
# Manages all audio playback and volume control
class_name AudioService
extends RefCounted

# Store references to bus indices at init time (avoids repeated string lookups)
var _bgm_idx: int
var _sfx_idx: int
var _ui_idx: int

# The currently playing background music player
var _bgm_player: AudioStreamPlayer = null
var _bgm_parent: Node = null  # a Node in the scene tree to attach players to

func _init(parent_node: Node) -> void:
    _bgm_parent = parent_node
    _bgm_idx = AudioServer.get_bus_index("BGM")
    _sfx_idx = AudioServer.get_bus_index("SFX")
    _ui_idx  = AudioServer.get_bus_index("UI")

# --- VOLUME CONTROL ---
# value is 0.0 (silent) to 1.0 (full volume)
# AudioServer works in decibels, so linear_to_db converts the slider value

func set_bgm_volume(value: float) -> void:
    AudioServer.set_bus_volume_db(_bgm_idx, linear_to_db(value))

func set_sfx_volume(value: float) -> void:
    AudioServer.set_bus_volume_db(_sfx_idx, linear_to_db(value))

func set_ui_volume(value: float) -> void:
    AudioServer.set_bus_volume_db(_ui_idx, linear_to_db(value))

func mute_bgm(muted: bool) -> void:
    AudioServer.set_bus_mute(_bgm_idx, muted)

# --- BACKGROUND MUSIC ---

func play_bgm(stream: AudioStream, fade_in: bool = true) -> void:
    # Stop previous track
    if _bgm_player and _bgm_player.playing:
        _bgm_player.stop()
        _bgm_player.queue_free()

    # Create a new player for this track
    _bgm_player = AudioStreamPlayer.new()
    _bgm_player.stream = stream
    _bgm_player.bus = "BGM"
    _bgm_player.autoplay = false
    _bgm_parent.add_child(_bgm_player)
    _bgm_player.play()

    if fade_in:
        # Start silent and fade to full volume over 1.5 seconds
        _bgm_player.volume_db = -40.0
        var tween = _bgm_parent.create_tween()
        tween.tween_property(_bgm_player, "volume_db", 0.0, 1.5)

func stop_bgm(fade_out: bool = true) -> void:
    if not _bgm_player or not _bgm_player.playing:
        return
    if fade_out:
        var tween = _bgm_parent.create_tween()
        tween.tween_property(_bgm_player, "volume_db", -40.0, 1.0)
        tween.tween_callback(_bgm_player.stop)
    else:
        _bgm_player.stop()

# --- SOUND EFFECTS ---
# Best practice: create and destroy players dynamically for SFX
# This avoids the "sound cuts off if the same SFX plays twice" problem

func play_sfx(stream: AudioStream) -> void:
    if stream == null:
        return
    var player = AudioStreamPlayer.new()
    player.stream = stream
    player.bus = "SFX"
    _bgm_parent.add_child(player)
    player.play()
    # Automatically clean up after playback finishes
    player.finished.connect(player.queue_free)

func play_ui_sound(stream: AudioStream) -> void:
    if stream == null:
        return
    var player = AudioStreamPlayer.new()
    player.stream = stream
    player.bus = "UI"
    _bgm_parent.add_child(player)
    player.play()
    player.finished.connect(player.queue_free)
```

Add `AudioService` to `Services.gd`:

```gdscript
# In Services.gd _ready():
audio = AudioService.new(self)  # pass Services node as parent for AudioStreamPlayers
```

---

## 12.4 Idle Game Audio Events

For an idle RPG, the most important audio moments are:

```gdscript
# SoundLibrary.gd -- preloaded references to all game sounds
class_name SoundLibrary

# Background music
const BGM_MAIN    = preload("res://assets/audio/bgm/main_theme.ogg")
const BGM_COMBAT  = preload("res://assets/audio/bgm/combat.ogg")
const BGM_DUNGEON = preload("res://assets/audio/bgm/dungeon.ogg")

# Skill SFX
const SFX_CHOP      = preload("res://assets/audio/sfx/woodcutting_chop.wav")
const SFX_MINE      = preload("res://assets/audio/sfx/mining_pick.wav")
const SFX_CRAFT     = preload("res://assets/audio/sfx/crafting_complete.wav")
const SFX_LEVEL_UP  = preload("res://assets/audio/sfx/level_up_fanfare.wav")
const SFX_MASTERY_UP = preload("res://assets/audio/sfx/mastery_up.wav")

# Combat SFX
const SFX_HIT_MELEE  = preload("res://assets/audio/sfx/hit_melee.wav")
const SFX_HIT_MAGIC  = preload("res://assets/audio/sfx/hit_magic.wav")
const SFX_ENEMY_DIE  = preload("res://assets/audio/sfx/enemy_death.wav")
const SFX_PLAYER_DIE = preload("res://assets/audio/sfx/player_death.wav")
const SFX_LOOT_DROP  = preload("res://assets/audio/sfx/loot_drop.wav")

# UI SFX
const SFX_BUTTON_CLICK = preload("res://assets/audio/sfx/ui_click.wav")
const SFX_TAB_SWITCH   = preload("res://assets/audio/sfx/ui_tab.wav")
const SFX_BANK_FULL    = preload("res://assets/audio/sfx/bank_full.wav")
```

Connecting audio events to the EventBus:

```gdscript
# In AudioService._init() or a dedicated AudioEventListener node:
func _connect_events() -> void:
    Services.events.skill_level_up.connect(_on_level_up)
    Services.events.enemy_defeated.connect(_on_enemy_defeated)
    Services.events.player_died.connect(_on_player_died)
    Services.events.item_added.connect(_on_item_added)
    Services.events.bank_full.connect(_on_bank_full)

func _on_level_up(_skill_id: String, _level: int) -> void:
    play_sfx(SoundLibrary.SFX_LEVEL_UP)

func _on_enemy_defeated(_enemy_id: String, _loot: Dictionary) -> void:
    play_sfx(SoundLibrary.SFX_ENEMY_DIE)

func _on_player_died() -> void:
    play_sfx(SoundLibrary.SFX_PLAYER_DIE)

func _on_item_added(_item_id: String, _qty: int) -> void:
    play_sfx(SoundLibrary.SFX_LOOT_DROP)

func _on_bank_full() -> void:
    play_ui_sound(SoundLibrary.SFX_BANK_FULL)
```

---

## 12.5 Volume Slider UI

```gdscript
# VolumeSlider.gd -- attach to an HSlider node in the Settings tab
extends HSlider

@export var bus_name: String = "SFX"  # set per slider in the editor

func _ready() -> void:
    # HSlider should have Min Value = 0.0, Max Value = 1.0, Step = 0.01
    # Initialize the slider to match the current bus volume
    var bus_idx = AudioServer.get_bus_index(bus_name)
    value = db_to_linear(AudioServer.get_bus_volume_db(bus_idx))

    value_changed.connect(_on_value_changed)
    # Prevent slider from consuming input after the mouse leaves
    mouse_exited.connect(release_focus)

func _on_value_changed(new_value: float) -> void:
    var bus_idx = AudioServer.get_bus_index(bus_name)
    # linear_to_db converts the 0-1 range to decibels (logarithmic)
    # This makes volume changes sound proportional, not just linear
    AudioServer.set_bus_volume_db(bus_idx, linear_to_db(new_value))
    # Save the volume setting so it persists across sessions
    _save_volume_setting(bus_name, new_value)

func _save_volume_setting(bus: String, vol: float) -> void:
    var config = ConfigFile.new()
    config.load("user://settings.cfg")
    config.set_value("audio", bus.to_lower() + "_volume", vol)
    config.save("user://settings.cfg")
```

Loading saved audio settings on startup:

```gdscript
# In SaveService.load_game() or a dedicated SettingsService:
func load_audio_settings() -> void:
    var config = ConfigFile.new()
    if config.load("user://settings.cfg") != OK:
        return  # no settings file yet; use defaults
    for bus_name in ["BGM", "SFX", "UI"]:
        var key = bus_name.to_lower() + "_volume"
        var vol = config.get_value("audio", key, 1.0)
        var bus_idx = AudioServer.get_bus_index(bus_name)
        if bus_idx >= 0:
            AudioServer.set_bus_volume_db(bus_idx, linear_to_db(vol))
```

---

## 12.6 Free Audio Resources

All resources below are free for use in commercial projects. ⁽[²¹⁸](citations.md#218)⁾

| Resource | Content | License |
|----------|---------|---------|
| freesound.org | Massive CC-licensed sound effect database | Various CC licenses (filter by CC0) |
| opengameart.org | Game-focused music and SFX | Various CC licenses |
| incompetech.com (Kevin MacLeod) | Royalty-free music by genre and mood | CC BY 3.0 |
| kenney.nl/assets | Interface SFX packs, retro game audio | CC0 |
| itch.io/game-assets (filter: CC0, Sound effects) | Curated CC0 SFX packs | CC0 |

For an idle RPG, two or three background music tracks (calm exploration, active combat,
dungeon) are sufficient to start. Individual skill SFX can be as simple as a single short
click or strike sound per skill category.

---

## Sources

[217] dev.to/christinec_dev lets-learn-godot-4-rpg-music-sound-effects -- AudioStreamPlayer node types
[218] hackingtons.com/free-game-audio -- audio format guide (WAV vs OGG vs MP3 for Godot)
[219] uhiyama-lab.com godot-audio-management-basics -- AudioService singleton pattern, AudioBus
[220] shaggydev.com/2023/05/22/volume-sliders -- volume slider with linear_to_db conversion

---

*Back to [complete guide](../complete-guide.md) | Next: [Mobile Export](13-mobile-export.md)*
