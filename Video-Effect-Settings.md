# Video effect settings

Players turn off effects they dislike (motion-heavy glow, fog) or that cost too much (SSAO, SSIL), and adjust brightness for their screen. `VideoEffectSettingsServer` is a ready-made [settings server](Settings-Servers) for this: the quality of SSAO, SSIL, SDFGI, VoxelGI, volumetric fog, subsurface scattering and depth of field, switches that turn effects off in every `Environment`, and global brightness, contrast and saturation.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Let the player turn off glow and fog](#let-the-player-turn-off-glow-and-fog)<br>
3\. [Add a brightness slider](#add-a-brightness-slider)<br>
4\. [Keep the menu background unchanged](#keep-the-menu-background-unchanged)<br>
5\. [React when the player changes the brightness](#react-when-the-player-changes-the-brightness)<br>
6\. [Set the effect quality](#set-the-effect-quality)<br>
7\. [Ship other defaults](#ship-other-defaults)<br>
8\. [Platforms](#platforms)<br>
9\. [Limitations](#limitations)
<!-- /toc -->

## How it works

`VideoEffectSettingsServer` (domain `video_effect`) is an engine singleton and every value takes effect at once. The **quality** values are global `RenderingServer` settings; their defaults are the matching project settings. The **switches** (`allow_glow`, `allow_ssao`, `allow_ssil`, `allow_ssr`, `allow_fog`, `allow_volumetric_fog`) and the brightness, contrast and saturation are applied at render time: your `Environment` resources keep what the level author set, environments of scenes loaded later are covered too, and switching an effect on again restores the authored value.

Full API: [VideoEffectSettingsServer](Class-VideoEffectSettingsServer), [VideoEffectSettings](Class-VideoEffectSettings).

## Let the player turn off glow and fog

**GDScript**
```gdscript
func _on_glow_toggled(on: bool) -> void:
	VideoEffectSettingsServer.set_allow_glow(on)

func _on_fog_toggled(on: bool) -> void:
	VideoEffectSettingsServer.set_allow_fog(on)
```

**C#**
```csharp
private void OnGlowToggled(bool on) => VideoEffectSettingsServer.SetAllowGlow(on);
private void OnFogToggled(bool on) => VideoEffectSettingsServer.SetAllowFog(on);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_effect_settings_server.hpp>

VideoEffectSettingsServer::get_singleton()->set_allow_glow(false);
VideoEffectSettingsServer::get_singleton()->set_allow_fog(false);
```

Turning fog off can reveal geometry that a level hides in fog.

## Add a brightness slider

Brightness, contrast and saturation multiply the adjustment of every environment (`1.0` keeps it).

**GDScript**
```gdscript
func _on_brightness_value_changed(value: float) -> void:
	VideoEffectSettingsServer.set_brightness(value)
```

**C#**
```csharp
private void OnBrightnessValueChanged(double value) => VideoEffectSettingsServer.SetBrightness((float)value);
```

**C++ (GDExtension)**
```cpp
VideoEffectSettingsServer::get_singleton()->set_brightness(1.2);
```

## Keep the menu background unchanged

A menu background or character preview should look the same whatever the player chose. Exclude its environment from the switches and adjustments.

**GDScript**
```gdscript
VideoEffectSettingsServer.set_environment_ignored($PreviewWorld.environment, true)
```

**C#**
```csharp
VideoEffectSettingsServer.SetEnvironmentIgnored(GetNode<WorldEnvironment>("PreviewWorld").Environment, true);
```

**C++ (GDExtension)**
```cpp
VideoEffectSettingsServer::get_singleton()->set_environment_ignored(preview_world->get_environment(), true);
```

## React when the player changes the brightness

`brightness_changed(brightness)` is emitted when the new value is in use.

**GDScript**
```gdscript
func _ready() -> void:
	VideoEffectSettingsServer.brightness_changed.connect(func(b): $BrightnessLabel.text = "%d %%" % roundi(b * 100.0))
```

**C#**
```csharp
VideoEffectSettingsServer.Singleton.BrightnessChanged +=
    b => GetNode<Label>("BrightnessLabel").Text = $"{Mathf.RoundToInt(b * 100)} %";
```

**C++ (GDExtension)**
```cpp
VideoEffectSettingsServer::get_singleton()->connect("brightness_changed",
		callable_mp(this, &VideoMenu::on_brightness_changed));
```

## Set the effect quality

**GDScript**
```gdscript
VideoEffectSettingsServer.set_ssao_quality(RenderingServer.ENV_SSAO_QUALITY_LOW)
VideoEffectSettingsServer.set_ssao_half_size(true)
```

**C#**
```csharp
VideoEffectSettingsServer.SetSsaoQuality(RenderingServer.EnvironmentSsaoQuality.Low);
VideoEffectSettingsServer.SetSsaoHalfSize(true);
```

**C++ (GDExtension)**
```cpp
VideoEffectSettingsServer::get_singleton()->set_ssao_quality(RenderingServer::ENV_SSAO_QUALITY_LOW);
```

All quality values in one step: [Video Presets](Video-Presets).

## Ship other defaults

Save a `VideoEffectSettings` resource as `.tres` and add the project setting `settings/defaults/video_effect` with its path. The same resource type is used in a [video preset](Video-Presets).

![Inspector of a VideoEffectSettings resource (upper part)](images/Video-Effect-Settings/insp-video-effect-settings.png)

## Platforms

| Platform (renderer) | Supported |
|---|---|
| Windows, Linux, macOS (Forward+) | everything |
| Android, iOS (Mobile) | VoxelGI quality, depth of field, glow, fog, brightness, contrast, saturation |
| Web (Compatibility) | glow, fog, brightness, contrast, saturation |

Other values are stored and skipped; `is_value_supported(name)` tells a menu what to hide.

## Limitations

- The quality values are global; there is no per-environment quality.
- The global values can't be read back from `RenderingServer`; `read_from_engine()` keeps what the server pushed.

Issues: #24, #173
