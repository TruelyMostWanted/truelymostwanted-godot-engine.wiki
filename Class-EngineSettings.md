# EngineSettings

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#26](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/26)

**Inherits:** [Settings](Class-Settings) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [EngineSettingsServer](Class-EngineSettingsServer): frame rate limit, time scale, physics rate, audio speed and low-processor mode.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [audio_playback_speed_scale](#audio_playback_speed_scale)<br>
&emsp;3.2\. [low_processor_mode](#low_processor_mode)<br>
&emsp;3.3\. [low_processor_mode_sleep_usec](#low_processor_mode_sleep_usec)<br>
&emsp;3.4\. [max_fps](#max_fps)<br>
&emsp;3.5\. [max_physics_steps_per_frame](#max_physics_steps_per_frame)<br>
&emsp;3.6\. [physics_interpolation](#physics_interpolation)<br>
&emsp;3.7\. [physics_jitter_fix](#physics_jitter_fix)<br>
&emsp;3.8\. [physics_ticks_per_second](#physics_ticks_per_second)<br>
&emsp;3.9\. [time_scale](#time_scale)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

The data of the settings domain `"engine"`. [EngineSettingsServer](Class-EngineSettingsServer) keeps three copies of it (defaults, applied and pending values, see [`SettingsServer.get_settings()`](Class-SettingsServer#get_settings)) and stores it in `user://settings/engine.ini`. Change the values through the methods of [EngineSettingsServer](Class-EngineSettingsServer) or [`SettingsServer.set_value()`](Class-SettingsServer#set_value), not on the resource, so that they are clamped and applied.

The setters store values as they are; [EngineSettingsServer](Class-EngineSettingsServer) clamps values out of range with a warning when they are set or loaded. The Inspector shows the usual range of each value.

It can also be used as the project defaults of the domain: save an `EngineSettings` as a `.tres` file and name it in the project setting `settings/engine/defaults`.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `float` | [audio_playback_speed_scale](#audio_playback_speed_scale) | `1.0` |
| 0.1.0 | `bool` | [low_processor_mode](#low_processor_mode) | `false` |
| 0.1.0 | `int` | [low_processor_mode_sleep_usec](#low_processor_mode_sleep_usec) | `6900` |
| 0.1.0 | `int` | [max_fps](#max_fps) | `0` |
| 0.1.0 | `int` | [max_physics_steps_per_frame](#max_physics_steps_per_frame) | `8` |
| 0.1.0 | `bool` | [physics_interpolation](#physics_interpolation) | `false` |
| 0.1.0 | `float` | [physics_jitter_fix](#physics_jitter_fix) | `0.5` |
| 0.1.0 | `int` | [physics_ticks_per_second](#physics_ticks_per_second) | `60` |
| 0.1.0 | `float` | [time_scale](#time_scale) | `1.0` |

## Property Descriptions

### audio_playback_speed_scale
`float` **audio_playback_speed_scale** = `1.0`
- `void set_audio_playback_speed_scale(value: float)`
- `float get_audio_playback_speed_scale()`

The playback speed of all audio, pushed to `AudioServer.playback_speed_scale`. Valid range: `0.01` to `4.0`. A simulation value, see `ProjectSettings.settings/engine/allow_simulation_values`.

### low_processor_mode
`bool` **low_processor_mode** = `false`
- `void set_low_processor_mode_enabled(value: bool)`
- `bool is_low_processor_mode_enabled()`

If `true`, the engine only redraws when something changes and sleeps between frames, pushed to [`OS.low_processor_usage_mode`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-property-low-processor-usage-mode). Saves power in menus and calm scenes, but a game that animates every frame gains little.

### low_processor_mode_sleep_usec
`int` **low_processor_mode_sleep_usec** = `6900`
- `void set_low_processor_mode_sleep_usec(value: int)`
- `int get_low_processor_mode_sleep_usec()`

The time the engine sleeps between frames in low-processor mode, in microseconds, pushed to [`OS.low_processor_usage_mode_sleep_usec`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-property-low-processor-usage-mode-sleep-usec). Valid range: `0` to `1000000`. Has no effect in the Web export.

### max_fps
`int` **max_fps** = `0`
- `void set_max_fps(value: int)`
- `int get_max_fps()`

The frame rate limit, pushed to [`Engine.max_fps`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-property-max-fps). `0` means unlimited. Negative values are clamped to `0`.

### max_physics_steps_per_frame
`int` **max_physics_steps_per_frame** = `8`
- `void set_max_physics_steps_per_frame(value: int)`
- `int get_max_physics_steps_per_frame()`

The maximum number of physics steps per rendered frame, pushed to [`Engine.max_physics_steps_per_frame`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-property-max-physics-steps-per-frame). Valid range: `1` to `100`. A simulation value.

### physics_interpolation
`bool` **physics_interpolation** = `false`
- `void set_physics_interpolation_enabled(value: bool)`
- `bool is_physics_interpolation_enabled()`

If `true`, physics objects are drawn between two physics ticks, pushed to `SceneTree.physics_interpolation`. Smooths motion when the frame rate and the physics rate differ.

### physics_jitter_fix
`float` **physics_jitter_fix** = `0.5`
- `void set_physics_jitter_fix(value: float)`
- `float get_physics_jitter_fix()`

The physics jitter fix threshold, pushed to [`Engine.physics_jitter_fix`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-property-physics-jitter-fix). Valid range: `0.0` to `2.0`. A simulation value.

### physics_ticks_per_second
`int` **physics_ticks_per_second** = `60`
- `void set_physics_ticks_per_second(value: int)`
- `int get_physics_ticks_per_second()`

The physics rate, pushed to [`Engine.physics_ticks_per_second`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-property-physics-ticks-per-second). Valid range: `1` to `1000`. A simulation value: changing it changes how the game behaves.

### time_scale
`float` **time_scale** = `1.0`
- `void set_time_scale(value: float)`
- `float get_time_scale()`

The game speed, pushed to [`Engine.time_scale`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-property-time-scale). Valid range: `0.01` to `100.0`; `0` is not allowed as a stored value. A simulation value.

## Example

**GDScript**
```gdscript
var applied: EngineSettings = EngineSettingsServer.get_applied_settings()
print("Max FPS: ", applied.max_fps, ", battery saver: ", applied.low_processor_mode)
```

**C#**
```csharp
var applied = (EngineSettings)EngineSettingsServer.Singleton.GetAppliedSettings();
GD.Print("Max FPS: ", applied.MaxFps, ", battery saver: ", applied.LowProcessorMode);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine_settings.hpp>
#include <godot_cpp/classes/engine_settings_server.hpp>

Ref<EngineSettings> applied = EngineSettingsServer::get_singleton()->get_applied_settings();
UtilityFunctions::print("Max FPS: ", applied->get_max_fps(), ", battery saver: ", applied->is_low_processor_mode_enabled());
```

## Guides

- [Guide: Engine-Settings](Engine-Settings)
- [Guide: Settings-Servers](Settings-Servers)
