# Engine settings

`EngineSettingsServer` (domain `engine`) is a ready-made settings domain on the base of [Settings-Servers](Settings-Servers). It is an engine singleton, started automatically. It loads `user://settings/engine.ini` when the `SceneTree` exists, before the main scene is loaded, and pushes every change to the engine at once.

| Setting | Engine target | Simulation value |
|---|---|---|
| `max_fps` | `Engine.max_fps` (`0` = unlimited) | |
| `time_scale` | `Engine.time_scale` | yes |
| `physics_ticks_per_second`, `max_physics_steps_per_frame`, `physics_jitter_fix` | `Engine.*` | yes |
| `physics_interpolation` | `SceneTree.physics_interpolation` | |
| `audio_playback_speed_scale` | `AudioServer.playback_speed_scale` | yes |
| `low_processor_mode`, `low_processor_mode_sleep_usec` | `OS.low_processor_usage_mode*` | |

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Simulation values](#simulation-values)<br>
3\. [Behavior](#behavior)<br>
4\. [Platforms](#platforms)
<!-- /toc -->

## Quick start

**GDScript**
```gdscript
func _ready():
	$MaxFps.value = EngineSettingsServer.get_max_fps()
	$BatterySaver.button_pressed = EngineSettingsServer.is_low_processor_mode_enabled()


func _on_max_fps_value_changed(value):
	EngineSettingsServer.set_max_fps(int(value)) # Applied and saved at once.


func _on_battery_saver_toggled(enabled):
	EngineSettingsServer.set_low_processor_mode_enabled(enabled)
```

**C#**
```csharp
public override void _Ready()
{
    GetNode<SpinBox>("MaxFps").Value = EngineSettingsServer.GetMaxFps();
    GetNode<CheckBox>("BatterySaver").ButtonPressed = EngineSettingsServer.IsLowProcessorModeEnabled();
}

private void OnMaxFpsValueChanged(double value) => EngineSettingsServer.SetMaxFps((int)value);

private void OnBatterySaverToggled(bool enabled) => EngineSettingsServer.SetLowProcessorModeEnabled(enabled);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine_settings_server.hpp>

EngineSettingsServer *engine_settings = EngineSettingsServer::get_singleton();
engine_settings->set_max_fps(60);
engine_settings->set_low_processor_mode_enabled(true);
```

## Simulation values

`time_scale`, `physics_ticks_per_second`, `max_physics_steps_per_frame`, `physics_jitter_fix` and `audio_playback_speed_scale` change how the game behaves: jump heights, collisions, determinism, network sync. They stay at the project values unless the project setting `settings/engine/allow_simulation_values` is enabled. While locked, `set_value()` and a hand-edited file are ignored with a warning and `is_value_supported()` returns `false`, so a menu can hide the option.

```gdscript
# Project Settings > Settings > Engine > Allow Simulation Values = true
$GameSpeed.visible = EngineSettingsServer.is_value_supported(&"time_scale")
EngineSettingsServer.set_time_scale(0.75) # Accessibility: slower game.
```

```csharp
GetNode<Control>("GameSpeed").Visible = EngineSettingsServer.Singleton.IsValueSupported("time_scale");
EngineSettingsServer.SetTimeScale(0.75);
```

`get_simulation_setting_names()`, `is_simulation_setting(name)` and `is_simulation_locked()` are static.

## Behavior

- **Order:** command line > player's file > project settings. `--max-fps` and `--time-scale` are session overrides: applied (also when the simulation values are locked), never saved.
- **Defaults** are the project settings (`application/run/max_fps`, `physics/common/*`, `application/run/low_processor_mode*`), `1.0` for time scale and audio speed. An `EngineSettings` resource named in `settings/defaults/engine` replaces them.
- **Ranges:** values out of range are clamped with a warning: `max_fps` >= 0, `time_scale` 0.01-100, physics rate 1-1000, physics steps 1-100, jitter fix 0-2, audio speed 0.01-4, sleep 0-1000000 µs.
- **Storage:** one record in the format of `settings/storage/format` (INI by default; never CSV). `read_from_engine()` reads the engine back, except values held by a session override.
- In C#, the methods of `SettingsServer` are called through `EngineSettingsServer.Singleton`.

## Platforms

| | Windows | Linux | macOS | Android | iOS | Web |
|---|---|---|---|---|---|---|
| `max_fps`, time scale, physics, interpolation | yes | yes | yes | yes | yes | yes |
| Audio speed | yes | yes | yes | yes | yes | yes |
| Low-processor mode | yes | yes | yes | yes | yes | redraw only |
| Low-processor sleep | yes | yes | yes | yes | yes | no (browser schedules frames) |
| Command line | yes | yes | yes | no | no | no |

`is_value_supported()` reports what the running platform can apply.

Classes: [EngineSettingsServer](Class-EngineSettingsServer), [EngineSettings](Class-EngineSettings), [SettingsServer](Class-SettingsServer).
Issue: #26
