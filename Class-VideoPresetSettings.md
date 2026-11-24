# VideoPresetSettings

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [VideoPresetSettingsServer](Class-VideoPresetSettingsServer): the name of the chosen graphics preset.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [preset](#preset)
<!-- /toc -->

## Description

The data of the settings domain `"video_preset"`. [VideoPresetSettingsServer](Class-VideoPresetSettingsServer) keeps three copies of it (defaults, applied and pending values, see `SettingsServer.get_settings()`) and stores it in `user://settings/video_preset.ini`. The values of the preset itself are stored by the video domains ([VideoQualitySettingsServer](Class-VideoQualitySettingsServer), [VideoTextureSettingsServer](Class-VideoTextureSettingsServer), [VideoShadowSettingsServer](Class-VideoShadowSettingsServer), [VideoEffectSettingsServer](Class-VideoEffectSettingsServer)), so a `"Custom"` state keeps its values without duplicates.

Change the preset with `VideoPresetSettingsServer.apply_preset()`, not on the resource.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_preset_settings.hpp>
#include <godot_cpp/classes/video_preset_settings_server.hpp>

Ref<VideoPresetSettings> stored = VideoPresetSettingsServer::get_singleton()->get_settings();
String chosen = stored->get_preset(); // "" until the player picks a preset or changes a value.
```

## Tutorials

- [Guide: Video-Presets](Video-Presets)
- [Guide: Settings-Servers](Settings-Servers)

## Properties

| Type | Name | Default |
|---|---|---|
| `String` | [preset](#preset) | `""` |

## Methods

None.

## Property Descriptions

### preset
`String` **preset** = `""`
- `void set_preset(value: String)`
- `String get_preset()`

The name of the preset the player picked, `"Custom"` after a change of a single value, or empty if no preset was picked yet (then `VideoPresetSettingsServer.get_current_preset()` detects it from the values).
