# Engine settings

`EngineSettingsServer` (domain `engine`) covers frame pacing and simulation: frame rate limit, time scale, physics rate, maximum physics steps, jitter fix, physics interpolation, audio playback speed and the low-processor mode. It applies to `Engine`, `SceneTree`, `AudioServer` and `OS` in the startup phase. Values that change how the game behaves (time scale, physics, audio speed) stay at the project values unless `settings/engine/allow_simulation_values` is enabled.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Values](#values)<br>
3\. [Methods worth knowing](#methods-worth-knowing)<br>
4\. [Signals](#signals)<br>
5\. [Storage](#storage)<br>
6\. [Notes](#notes)<br>
7\. [UI binding](#ui-binding)
<!-- /toc -->

## Quick start

Read, change, apply and save through the server. In C#, the methods of `SettingsServer` go through `Singleton`.

**GDScript**
```gdscript
EngineSettingsServer.apply_mode = SettingsServer.APPLY_MODE_MANUAL  # optional, default applies at once
print(EngineSettingsServer.get_max_fps())                           # read
EngineSettingsServer.set_max_fps(60)                                # change (pending)
EngineSettingsServer.set_low_processor_mode_enabled(true)
if EngineSettingsServer.is_value_supported(&"time_scale"):          # simulation values may be locked
	EngineSettingsServer.set_time_scale(0.75)
EngineSettingsServer.apply()
EngineSettingsServer.save()
```

**C#**
```csharp
EngineSettingsServer.Singleton.ApplyMode = SettingsServer.ApplyModeEnum.Manual;
GD.Print(EngineSettingsServer.GetMaxFps());
EngineSettingsServer.SetMaxFps(60);
EngineSettingsServer.SetLowProcessorModeEnabled(true);
if (EngineSettingsServer.Singleton.IsValueSupported("time_scale"))
{
    EngineSettingsServer.SetTimeScale(0.75);
}
EngineSettingsServer.Singleton.Apply();
EngineSettingsServer.Singleton.Save();
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine_settings_server.hpp>
using namespace godot;

EngineSettingsServer *engine = EngineSettingsServer::get_singleton();
engine->set_apply_mode(SettingsServer::APPLY_MODE_MANUAL);
engine->set_max_fps(60);
engine->set_low_processor_mode_enabled(true);
if (engine->is_value_supported("time_scale")) {
	engine->set_time_scale(0.75);
}
engine->apply();
engine->save();
```

## Values

One record, `EngineSettings`. Simulation values are marked (S): while locked, `set_value()` and a hand-edited file are ignored with a warning and `is_value_supported()` returns `false`. Values out of range are clamped with a warning.

| Name | Type | Default | Applied to | Restart | Unsupported on |
|---|---|---|---|---|---|
| `max_fps` | `int`, 0 = unlimited | project setting | `Engine.max_fps` | no | - |
| `time_scale` (S) | `float`, 0.01 to 100 | `1.0` | `Engine.time_scale` | no | - |
| `physics_ticks_per_second` (S) | `int`, 1 to 1000 | `60` (project setting) | `Engine.physics_ticks_per_second` | no | - |
| `max_physics_steps_per_frame` (S) | `int`, 1 to 100 | `8` | `Engine.max_physics_steps_per_frame` | no | - |
| `physics_jitter_fix` (S) | `float`, 0 to 2 | `0.5` | `Engine.physics_jitter_fix` | no | - |
| `physics_interpolation` | `bool` | project setting | `SceneTree.physics_interpolation` | no | - |
| `audio_playback_speed_scale` (S) | `float`, 0.01 to 4 | `1.0` | `AudioServer.playback_speed_scale` | no | - |
| `low_processor_mode` | `bool` | project setting | `OS.low_processor_usage_mode` | no | Web: redraw only |
| `low_processor_mode_sleep_usec` | `int`, 0 to 1000000 | `6900` | `OS.low_processor_usage_mode_sleep_usec` | no | Web (the browser schedules frames) |


## Methods worth knowing

| Method | Use |
|---|---|
| `get/set_max_fps()`, `get/set_time_scale()`, `get/set_physics_ticks_per_second()`, `get/set_max_physics_steps_per_frame()`, `get/set_physics_jitter_fix()` | frame rate and simulation |
| `is/set_physics_interpolation_enabled()`, `get/set_audio_playback_speed_scale()` | interpolation, audio speed |
| `is/set_low_processor_mode_enabled()`, `get/set_low_processor_mode_sleep_usec()` | battery saver |
| `is_simulation_locked()`, `is_simulation_setting(name)`, `get_simulation_setting_names()` | static: which values are locked by the project |
| `is_value_supported(name)`, `apply()`, `revert()`, `reset_to_defaults()`, `reset_value()`, `save()` | from `SettingsServer`; in C# through `Singleton` |


## Signals

The signals of `SettingsServer`; the domain adds none.

| Signal | When it fires | Typical use |
|---|---|---|
| `value_changed(name, value)` | a pending value changed (in manual mode before it is applied) | update the control of that value |
| `applied(names)` | values were pushed to the engine, also when a canceled confirmation restores the old ones | refresh dependent UI |
| `reset()` | after `reset_to_defaults()` | reload all controls |
| `loaded()` | `load()` finished, also without a file | fill the menu at startup |
| `saved()` | `save()` wrote the file | show a "saved" hint |
| `read_from_engine_finished()` | `read_from_engine()` finished | resync the menu with the engine |
| `restart_required(names)` | a restart-flagged value differs from the one the engine started with | show a restart hint |
| `confirmation_requested(timeout_sec)`, `confirmation_finished(kept)` | `apply_with_confirmation()` started or ended | countdown dialog with keep and revert |


## Storage

| | |
|---|---|
| File | `user://settings/engine.ini` |
| Format | one record: INI (default), JSON, XML or TOML, never CSV |
| Project defaults | `application/run/max_fps`, `physics/common/*`, `application/run/low_processor_mode*`; `1.0` for time scale and audio speed; a resource in `settings/defaults/engine` replaces them |
| Related project setting | `settings/engine/allow_simulation_values` (unlocks the simulation values) |

Order of precedence: command line > player's file > project settings. `--max-fps` and `--time-scale` are session overrides: applied (also when the simulation values are locked), never saved.

<!-- storage: per-domain path pending #15 -->

Other project settings: `settings/storage/format` (INI by default), `settings/storage/autosave` (default `true`, saves at the end of the frame after a change). All settings of the base: [Settings-Servers](Settings-Servers#project-settings).

## Notes

- `read_from_engine()` reads the engine back, except values held by a session override.
- Platforms: all values work on Windows, Linux, macOS, Android and iOS; on the Web low-processor mode redraws only and the sleep time has no effect. The command line is available on desktop only.

## UI binding

A frame-limit spin box and a battery-saver check box call the typed setters; hide simulation options with `is_value_supported()`. Menus with Apply and Cancel, confirmation dialogs and option lists: [Settings-Servers](Settings-Servers#apply-modes-and-the-options-menu).

Classes: [EngineSettingsServer](Class-EngineSettingsServer), [EngineSettings](Class-EngineSettings), [SettingsServer](Class-SettingsServer).
Issue: #26
