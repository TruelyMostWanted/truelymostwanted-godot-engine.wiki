# Engine settings

A frame rate limit saves power and heat, and a battery saver helps on laptops and phones. `EngineSettingsServer` is a ready-made [settings server](Settings-Servers) for the engine-wide options: the frame rate limit, low-processor mode, physics interpolation and, if your game allows it, the game speed and the physics rate.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Add a frame rate limit option](#add-a-frame-rate-limit-option)<br>
3\. [Offer a battery saver](#offer-a-battery-saver)<br>
4\. [React when the frame rate limit changes](#react-when-the-frame-rate-limit-changes)<br>
5\. [Offer a game speed option](#offer-a-game-speed-option)<br>
6\. [Platforms](#platforms)<br>
7\. [Limitations](#limitations)
<!-- /toc -->

## How it works

`EngineSettingsServer` (domain `engine`) is an engine singleton; every value takes effect at once. The defaults are the project settings (`application/run/max_fps`, `physics/common/physics_ticks_per_second`, …). The **simulation values** (`time_scale`, `physics_ticks_per_second`, `max_physics_steps_per_frame`, `physics_jitter_fix`, `audio_playback_speed_scale`) change how the game behaves, not only how it looks, so they stay at the project values unless **Settings > Engine > Allow Simulation Values** is on.

Full API: [EngineSettingsServer](Class-EngineSettingsServer), [EngineSettings](Class-EngineSettings).

## Add a frame rate limit option

**GDScript**
```gdscript
const LIMITS := [0, 30, 60, 120, 144] # 0 = unlimited

func _on_fps_limit_item_selected(index: int) -> void:
	EngineSettingsServer.set_max_fps(LIMITS[index])
```

**C#**
```csharp
private static readonly int[] Limits = { 0, 30, 60, 120, 144 };

private void OnFpsLimitItemSelected(long index) => EngineSettingsServer.SetMaxFps(Limits[index]);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine_settings_server.hpp>

EngineSettingsServer::get_singleton()->set_max_fps(60);
```

## Offer a battery saver

Low-processor mode redraws only when something changes, which suits menus and slow-paced games.

**GDScript**
```gdscript
EngineSettingsServer.set_low_processor_mode_enabled(true)
```

**C#**
```csharp
EngineSettingsServer.SetLowProcessorModeEnabled(true);
```

**C++ (GDExtension)**
```cpp
EngineSettingsServer::get_singleton()->set_low_processor_mode_enabled(true);
```

## React when the frame rate limit changes

`max_fps_changed(fps)` is emitted when the new limit is in use.

**GDScript**
```gdscript
func _ready() -> void:
	EngineSettingsServer.max_fps_changed.connect(func(fps): $FpsLabel.text = "Unlimited" if fps == 0 else str(fps))
```

**C#**
```csharp
EngineSettingsServer.Singleton.MaxFpsChanged +=
    fps => GetNode<Label>("FpsLabel").Text = fps == 0 ? "Unlimited" : fps.ToString();
```

**C++ (GDExtension)**
```cpp
EngineSettingsServer::get_singleton()->connect("max_fps_changed",
		callable_mp(this, &OptionsMenu::on_max_fps_changed));
```

## Offer a game speed option

For an accessibility speed option or slow motion in tests, enable **Allow Simulation Values** first; otherwise the setters are ignored with a warning.

![Project Settings, section Settings > Engine](images/Engine-Settings/ps-settings-engine.png)

**GDScript**
```gdscript
EngineSettingsServer.set_time_scale(0.75) # 0.01 … 100
```

**C#**
```csharp
EngineSettingsServer.SetTimeScale(0.75f);
```

**C++ (GDExtension)**
```cpp
EngineSettingsServer::get_singleton()->set_time_scale(0.75);
```

## Platforms

All values work on Windows, Linux, macOS, Android and iOS. On the Web, low-processor mode only skips redraws; the sleep time has no effect.

## Limitations

- A different physics rate changes jump heights and collisions and breaks deterministic or networked games; keep simulation values locked for such games.
- Command line options such as `--max-fps` win for the session and are not saved.

Issues: #26, #173
