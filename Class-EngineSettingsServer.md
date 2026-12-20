# EngineSettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#26](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/26)

**Inherits:** [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for the frame rate limit, time scale, physics rate, audio speed and low-processor mode.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [low_processor_mode_changed(enabled: `bool`)](#low_processor_mode_changedenabled-bool)<br>
&emsp;3.2\. [max_fps_changed(fps: `int`)](#max_fps_changedfps-int)<br>
&emsp;3.3\. [physics_interpolation_changed(enabled: `bool`)](#physics_interpolation_changedenabled-bool)<br>
&emsp;3.4\. [physics_ticks_per_second_changed(ticks: `int`)](#physics_ticks_per_second_changedticks-int)<br>
&emsp;3.5\. [time_scale_changed(scale: `float`)](#time_scale_changedscale-float)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [get_audio_playback_speed_scale](#get_audio_playback_speed_scale)<br>
&emsp;4.2\. [get_low_processor_mode_sleep_usec](#get_low_processor_mode_sleep_usec)<br>
&emsp;4.3\. [get_max_fps](#get_max_fps)<br>
&emsp;4.4\. [get_max_physics_steps_per_frame](#get_max_physics_steps_per_frame)<br>
&emsp;4.5\. [get_physics_jitter_fix](#get_physics_jitter_fix)<br>
&emsp;4.6\. [get_physics_ticks_per_second](#get_physics_ticks_per_second)<br>
&emsp;4.7\. [get_simulation_setting_names](#get_simulation_setting_names)<br>
&emsp;4.8\. [get_time_scale](#get_time_scale)<br>
&emsp;4.9\. [is_low_processor_mode_enabled](#is_low_processor_mode_enabled)<br>
&emsp;4.10\. [is_physics_interpolation_enabled](#is_physics_interpolation_enabled)<br>
&emsp;4.11\. [is_simulation_locked](#is_simulation_locked)<br>
&emsp;4.12\. [is_simulation_setting](#is_simulation_setting)<br>
&emsp;4.13\. [set_audio_playback_speed_scale](#set_audio_playback_speed_scale)<br>
&emsp;4.14\. [set_low_processor_mode_enabled](#set_low_processor_mode_enabled)<br>
&emsp;4.15\. [set_low_processor_mode_sleep_usec](#set_low_processor_mode_sleep_usec)<br>
&emsp;4.16\. [set_max_fps](#set_max_fps)<br>
&emsp;4.17\. [set_max_physics_steps_per_frame](#set_max_physics_steps_per_frame)<br>
&emsp;4.18\. [set_physics_interpolation_enabled](#set_physics_interpolation_enabled)<br>
&emsp;4.19\. [set_physics_jitter_fix](#set_physics_jitter_fix)<br>
&emsp;4.20\. [set_physics_ticks_per_second](#set_physics_ticks_per_second)<br>
&emsp;4.21\. [set_time_scale](#set_time_scale)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`EngineSettingsServer` is the settings domain `"engine"`: it stores the frame rate limit ([`Engine.max_fps`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-property-max-fps)), the time scale ([`Engine.time_scale`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-property-time-scale)), the physics rate and its limits ([`Engine.physics_ticks_per_second`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-property-physics-ticks-per-second), [`Engine.max_physics_steps_per_frame`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-property-max-physics-steps-per-frame), [`Engine.physics_jitter_fix`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-property-physics-jitter-fix)), physics interpolation (`SceneTree.physics_interpolation`), the audio playback speed (`AudioServer.playback_speed_scale`) and the low-processor mode ([`OS.low_processor_usage_mode`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-property-low-processor-usage-mode), [`OS.low_processor_usage_mode_sleep_usec`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-property-low-processor-usage-mode-sleep-usec)) for the player. Every value takes effect at once. The settings resource is an [EngineSettings](Class-EngineSettings); the file is `user://settings/engine.ini` by default, in the format of `ProjectSettings.settings/general/default_format` (or of its domain group `settings/<domain>/`); as a single record it is never stored as CSV.

When the game starts, the stored values are applied in `SettingsServer.APPLY_PHASE_SCENE`, after the [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html) exists and before the main scene is loaded. The defaults are the project settings (`ProjectSettings.application/run/max_fps`, `ProjectSettings.physics/common/physics_ticks_per_second`, `ProjectSettings.application/run/low_processor_mode` and the others), and `1.0` for the time scale and the audio speed.

**Simulation values:** `time_scale`, `physics_ticks_per_second`, `max_physics_steps_per_frame`, `physics_jitter_fix` and `audio_playback_speed_scale` change how the game behaves, not only how it looks: a different physics rate changes jump heights and collisions of fast bodies and breaks deterministic or networked games, a different speed can be a cheat. They stay at the project values unless `ProjectSettings.settings/engine/allow_simulation_values` is enabled; a game that offers a speed option (accessibility, slow motion for tests) enables it. See `is_simulation_locked()`.

Values out of range are clamped with a warning, whether they come from the API, a hand-edited file or the command line: `max_fps` at least `0`, `time_scale` `0.01` to `100`, `physics_ticks_per_second` `1` to `1000`, `max_physics_steps_per_frame` `1` to `100`, `physics_jitter_fix` `0` to `2`, `audio_playback_speed_scale` `0.01` to `4`, `low_processor_mode_sleep_usec` `0` to `1000000`.

The command-line options `--max-fps` and `--time-scale` win for the session: they become session overrides (see [`SettingsServer.set_session_override()`](Class-SettingsServer#set_session_override)), are pushed to the engine and are never saved.

**Note:** In C#, the static class `EngineSettingsServer` only has the methods of this class. The methods of [SettingsServer](Class-SettingsServer) are called through `EngineSettingsServer.Singleton`.

**Note:** A game that changes [`Engine.time_scale`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-property-time-scale) itself (slow motion, pause effects) overwrites the player's value until it is applied again; multiply with `get_time_scale()` instead of setting a fixed value.

**Note:** In the Web export, `low_processor_mode_sleep_usec` has no effect (the browser schedules the frames) and [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported) returns `false` for it. The domain is never applied to the editor itself.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `float` | [get_audio_playback_speed_scale](#get_audio_playback_speed_scale)() const |
| 0.1.0 | `int` | [get_low_processor_mode_sleep_usec](#get_low_processor_mode_sleep_usec)() const |
| 0.1.0 | `int` | [get_max_fps](#get_max_fps)() const |
| 0.1.0 | `int` | [get_max_physics_steps_per_frame](#get_max_physics_steps_per_frame)() const |
| 0.1.0 | `float` | [get_physics_jitter_fix](#get_physics_jitter_fix)() const |
| 0.1.0 | `int` | [get_physics_ticks_per_second](#get_physics_ticks_per_second)() const |
| 0.1.0 | `PackedStringArray` | [get_simulation_setting_names](#get_simulation_setting_names)() static |
| 0.1.0 | `float` | [get_time_scale](#get_time_scale)() const |
| 0.1.0 | `bool` | [is_low_processor_mode_enabled](#is_low_processor_mode_enabled)() const |
| 0.1.0 | `bool` | [is_physics_interpolation_enabled](#is_physics_interpolation_enabled)() const |
| 0.1.0 | `bool` | [is_simulation_locked](#is_simulation_locked)() static |
| 0.1.0 | `bool` | [is_simulation_setting](#is_simulation_setting)(name: `StringName`) static |
| 0.1.0 | `void` | [set_audio_playback_speed_scale](#set_audio_playback_speed_scale)(scale: `float`) |
| 0.1.0 | `void` | [set_low_processor_mode_enabled](#set_low_processor_mode_enabled)(enabled: `bool`) |
| 0.1.0 | `void` | [set_low_processor_mode_sleep_usec](#set_low_processor_mode_sleep_usec)(usec: `int`) |
| 0.1.0 | `void` | [set_max_fps](#set_max_fps)(max_fps: `int`) |
| 0.1.0 | `void` | [set_max_physics_steps_per_frame](#set_max_physics_steps_per_frame)(max_physics_steps: `int`) |
| 0.1.0 | `void` | [set_physics_interpolation_enabled](#set_physics_interpolation_enabled)(enabled: `bool`) |
| 0.1.0 | `void` | [set_physics_jitter_fix](#set_physics_jitter_fix)(threshold: `float`) |
| 0.1.0 | `void` | [set_physics_ticks_per_second](#set_physics_ticks_per_second)(ticks_per_second: `int`) |
| 0.1.0 | `void` | [set_time_scale](#set_time_scale)(time_scale: `float`) |

## Signals

### low_processor_mode_changed(enabled: `bool`)

Emitted once when a changed [`EngineSettings.low_processor_mode`](Class-EngineSettings#low_processor_mode) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### max_fps_changed(fps: `int`)

Emitted once when a changed [`EngineSettings.max_fps`](Class-EngineSettings#max_fps) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it to show the frame rate limit in the HUD.

### physics_interpolation_changed(enabled: `bool`)

Emitted once when a changed [`EngineSettings.physics_interpolation`](Class-EngineSettings#physics_interpolation) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### physics_ticks_per_second_changed(ticks: `int`)

Emitted once when a changed [`EngineSettings.physics_ticks_per_second`](Class-EngineSettings#physics_ticks_per_second) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### time_scale_changed(scale: `float`)

Emitted once when a changed [`EngineSettings.time_scale`](Class-EngineSettings#time_scale) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it for timers that ignore [`Engine.time_scale`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-property-time-scale).

## Method Descriptions

### get_audio_playback_speed_scale
`float` **get_audio_playback_speed_scale**() const

Returns the pending audio playback speed. See [`EngineSettings.audio_playback_speed_scale`](Class-EngineSettings#audio_playback_speed_scale).

### get_low_processor_mode_sleep_usec
`int` **get_low_processor_mode_sleep_usec**() const

Returns the pending sleep time between frames in low-processor mode, in microseconds.

### get_max_fps
`int` **get_max_fps**() const

Returns the pending frame rate limit; `0` means unlimited. A `--max-fps` session override is not included; see [`SettingsServer.has_session_override()`](Class-SettingsServer#has_session_override).

### get_max_physics_steps_per_frame
`int` **get_max_physics_steps_per_frame**() const

Returns the pending maximum number of physics steps per rendered frame.

### get_physics_jitter_fix
`float` **get_physics_jitter_fix**() const

Returns the pending physics jitter fix threshold.

### get_physics_ticks_per_second
`int` **get_physics_ticks_per_second**() const

Returns the pending physics rate in ticks per second.

### get_simulation_setting_names
`PackedStringArray` **get_simulation_setting_names**() static

Returns the names of the simulation values: `time_scale`, `physics_ticks_per_second`, `max_physics_steps_per_frame`, `physics_jitter_fix` and `audio_playback_speed_scale`.

### get_time_scale
`float` **get_time_scale**() const

Returns the pending time scale. A `--time-scale` session override is not included.

### is_low_processor_mode_enabled
`bool` **is_low_processor_mode_enabled**() const

Returns `true` if the low-processor mode is enabled in the pending settings.

### is_physics_interpolation_enabled
`bool` **is_physics_interpolation_enabled**() const

Returns `true` if physics interpolation is enabled in the pending settings.

### is_simulation_locked
`bool` **is_simulation_locked**() static

Returns `true` if the simulation values stay at the project values, that is, if `ProjectSettings.settings/engine/allow_simulation_values` is `false`.

### is_simulation_setting
`bool` **is_simulation_setting**(name: `StringName`) static

Returns `true` if `name` is one of the simulation values (see `get_simulation_setting_names()`).

### set_audio_playback_speed_scale
`void` **set_audio_playback_speed_scale**(scale: `float`)

Sets the playback speed of all audio, clamped to `0.01`–`4.0`. Ignored with a warning while `is_simulation_locked()` is `true`.

### set_low_processor_mode_enabled
`void` **set_low_processor_mode_enabled**(enabled: `bool`)

Enables or disables the low-processor mode (a battery saver): the engine only redraws when something changes.

### set_low_processor_mode_sleep_usec
`void` **set_low_processor_mode_sleep_usec**(usec: `int`)

Sets the sleep time between frames in low-processor mode, in microseconds, clamped to `0`–`1000000`.

### set_max_fps
`void` **set_max_fps**(max_fps: `int`)

Sets the frame rate limit; `0` means unlimited. Negative values become `0`. Replaces a `--max-fps` session override.

### set_max_physics_steps_per_frame
`void` **set_max_physics_steps_per_frame**(max_physics_steps: `int`)

Sets the maximum number of physics steps per rendered frame, clamped to `1`–`100`. Ignored with a warning while `is_simulation_locked()` is `true`.

### set_physics_interpolation_enabled
`void` **set_physics_interpolation_enabled**(enabled: `bool`)

Enables or disables physics interpolation of the [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html).

### set_physics_jitter_fix
`void` **set_physics_jitter_fix**(threshold: `float`)

Sets the physics jitter fix threshold, clamped to `0.0`–`2.0`. Ignored with a warning while `is_simulation_locked()` is `true`.

### set_physics_ticks_per_second
`void` **set_physics_ticks_per_second**(ticks_per_second: `int`)

Sets the physics rate, clamped to `1`–`1000`. Ignored with a warning while `is_simulation_locked()` is `true`. Changing the physics rate changes how the game behaves; consider enabling physics interpolation for rates that are not a multiple of the display refresh rate.

### set_time_scale
`void` **set_time_scale**(time_scale: `float`)

Sets the game speed, clamped to `0.01`–`100.0`. Ignored with a warning while `is_simulation_locked()` is `true`. Replaces a `--time-scale` session override.

## Example

**GDScript**
```gdscript
func _ready():
	$MaxFps.value = EngineSettingsServer.get_max_fps()
	$BatterySaver.button_pressed = EngineSettingsServer.is_low_processor_mode_enabled()
	$GameSpeed.visible = EngineSettingsServer.is_value_supported(&"time_scale")

func _on_max_fps_value_changed(value):
	EngineSettingsServer.set_max_fps(int(value))

func _on_battery_saver_toggled(enabled):
	EngineSettingsServer.set_low_processor_mode_enabled(enabled)
```

**C#**
```csharp
public override void _Ready()
{
    GetNode<SpinBox>("MaxFps").Value = EngineSettingsServer.GetMaxFps();
    GetNode<CheckBox>("BatterySaver").ButtonPressed = EngineSettingsServer.IsLowProcessorModeEnabled();
    // Methods of the base class are called through Singleton.
    GetNode<Control>("GameSpeed").Visible = EngineSettingsServer.Singleton.IsValueSupported("time_scale");
}

private void OnMaxFpsValueChanged(double value)
{
    EngineSettingsServer.SetMaxFps((int)value);
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine_settings_server.hpp>

EngineSettingsServer *engine_settings = EngineSettingsServer::get_singleton();
engine_settings->set_max_fps(60);
engine_settings->set_low_processor_mode_enabled(true);
if (!EngineSettingsServer::is_simulation_locked()) {
	engine_settings->set_time_scale(1.5);
}
```

## Guides

- [Guide: Engine-Settings](Engine-Settings)
- [Guide: Settings-Servers](Settings-Servers)
