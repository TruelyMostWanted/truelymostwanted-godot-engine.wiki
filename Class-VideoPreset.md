# VideoPreset

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A graphics preset: a name and the settings it sets in the four video settings domains.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [get_domain_settings](#get_domain_settings)<br>
&emsp;5.2\. [get_domains](#get_domains)<br>
&emsp;5.3\. [has_domain_settings](#has_domain_settings)<br>
&emsp;5.4\. [set_domain_settings](#set_domain_settings)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [preset_name](#preset_name)<br>
&emsp;6.2\. [video_effect](#video_effect)<br>
&emsp;6.3\. [video_quality](#video_quality)<br>
&emsp;6.4\. [video_shadow](#video_shadow)<br>
&emsp;6.5\. [video_texture](#video_texture)
<!-- /toc -->

## Description

A [VideoPreset](Class-VideoPreset) bundles the settings that `VideoPresetSettingsServer.apply_preset()` sets in the settings domains `"video_quality"` ([VideoQualitySettingsServer](Class-VideoQualitySettingsServer)), `"video_texture"` ([VideoTextureSettingsServer](Class-VideoTextureSettingsServer)), `"video_shadow"` ([VideoShadowSettingsServer](Class-VideoShadowSettingsServer)) and `"video_effect"` ([VideoEffectSettingsServer](Class-VideoEffectSettingsServer)). Each domain has a typed resource of the class the domain stores ([VideoQualitySettings](Class-VideoQualitySettings), [VideoTextureSettings](Class-VideoTextureSettings), [VideoShadowSettings](Class-VideoShadowSettings), [VideoEffectSettings](Class-VideoEffectSettings)), so the Inspector shows its enums and ranges. A domain resource sets *all* values of its domain; a `null` resource leaves the domain as it is, so a preset can cover only some domains.

The four built-in presets are created with `VideoPresetSettingsServer.create_builtin_preset()`. To replace or add presets, save a [VideoPreset](Class-VideoPreset) as a `.tres` file and add it to `ProjectSettings.settings/video_preset/presets`, or call `VideoPresetSettingsServer.add_preset()` at runtime. The window settings ([VideoWindowSettingsServer](Class-VideoWindowSettingsServer)) are not part of a preset.

**GDScript**
```gdscript
var preset = VideoPresetSettingsServer.create_builtin_preset("High")
preset.preset_name = "Cinematic"
preset.video_effect.dof_blur_quality = RenderingServer.DOF_BLUR_QUALITY_HIGH
preset.video_quality.scaling_3d_scale = 1.5
VideoPresetSettingsServer.add_preset(preset)
```

**C#**
```csharp
VideoPreset preset = VideoPresetSettingsServer.CreateBuiltinPreset("High");
preset.PresetName = "Cinematic";
preset.VideoEffect.DofBlurQuality = RenderingServer.DofBlurQuality.High;
preset.VideoQuality.Scaling3DScale = 1.5f;
VideoPresetSettingsServer.AddPreset(preset);
```

**Note:** Use values a domain accepts unchanged (for example powers of two for shadow atlas sizes). A value the domain clamps or rounds no longer matches the preset after it is applied, so the next change of any value of the preset shows `"Custom"`.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_effect_settings.hpp>
#include <godot_cpp/classes/video_preset.hpp>
#include <godot_cpp/classes/video_preset_settings_server.hpp>

Ref<VideoPreset> preset = VideoPresetSettingsServer::create_builtin_preset("High");
preset->set_preset_name("Cinematic");
preset->get_video_effect()->set_dof_blur_quality(RenderingServer::DOF_BLUR_QUALITY_HIGH);
preset->set_video_quality(Ref<VideoQualitySettings>()); // Keep the player's quality settings.
VideoPresetSettingsServer::get_singleton()->add_preset(preset);
```

## Tutorials

- [Guide: Video-Presets](Video-Presets)
- [Guide: Settings-Servers](Settings-Servers)

## Properties

| Type | Name | Default |
|---|---|---|
| `String` | [preset_name](#preset_name) | `""` |
| `VideoEffectSettings` | [video_effect](#video_effect) |  |
| `VideoQualitySettings` | [video_quality](#video_quality) |  |
| `VideoShadowSettings` | [video_shadow](#video_shadow) |  |
| `VideoTextureSettings` | [video_texture](#video_texture) |  |

## Methods

| Return | Signature |
|---|---|
| `Resource` | [get_domain_settings](#get_domain_settings)(domain: `StringName`) const |
| `PackedStringArray` | [get_domains](#get_domains)() static |
| `bool` | [has_domain_settings](#has_domain_settings)(domain: `StringName`) const |
| `void` | [set_domain_settings](#set_domain_settings)(domain: `StringName`, settings: `Resource`) |

## Method Descriptions

### get_domain_settings
`Resource` **get_domain_settings**(domain: `StringName`) const

Returns the settings resource of the domain `domain` (one of `get_domains()`), for example `video_quality` for `"video_quality"`, or `null` if the preset doesn't touch the domain. Prints an error and returns `null` for another domain.

### get_domains
`PackedStringArray` **get_domains**() static

Returns the settings domains a preset covers, in the order `VideoPresetSettingsServer.apply_preset()` applies them: `["video_quality", "video_texture", "video_shadow", "video_effect"]`.

### has_domain_settings
`bool` **has_domain_settings**(domain: `StringName`) const

Returns `true` if the preset has a settings resource for the domain `domain`, that is, if applying the preset sets the values of that domain.

### set_domain_settings
`void` **set_domain_settings**(domain: `StringName`, settings: `Resource`)

Sets the settings resource of the domain `domain` (one of `get_domains()`). `settings` must be the class of the domain (for example [VideoShadowSettings](Class-VideoShadowSettings) for `"video_shadow"`) or `null`; otherwise an error is printed and the preset doesn't change.

## Property Descriptions

### preset_name
`String` **preset_name** = `""`
- `void set_preset_name(value: String)`
- `String get_preset_name()`

The name of the preset, for example `"High"`. [VideoPresetSettingsServer](Class-VideoPresetSettingsServer) finds presets by this name and stores it as the player's choice. It can't be empty or `"Custom"` (see `VideoPresetSettingsServer.get_custom_preset_name()`). Translate it in the user interface with `Object.tr()`.

### video_effect
`VideoEffectSettings` **video_effect**
- `void set_video_effect(value: VideoEffectSettings)`
- `VideoEffectSettings get_video_effect()`

The settings of the domain `"video_effect"` ([VideoEffectSettingsServer](Class-VideoEffectSettingsServer)): all its values are set when the preset is applied. If `null`, the preset leaves the domain as it is.

### video_quality
`VideoQualitySettings` **video_quality**
- `void set_video_quality(value: VideoQualitySettings)`
- `VideoQualitySettings get_video_quality()`

The settings of the domain `"video_quality"` ([VideoQualitySettingsServer](Class-VideoQualitySettingsServer)): all its values are set when the preset is applied. If `null`, the preset leaves the domain as it is.

### video_shadow
`VideoShadowSettings` **video_shadow**
- `void set_video_shadow(value: VideoShadowSettings)`
- `VideoShadowSettings get_video_shadow()`

The settings of the domain `"video_shadow"` ([VideoShadowSettingsServer](Class-VideoShadowSettingsServer)): all its values are set when the preset is applied. If `null`, the preset leaves the domain as it is.

### video_texture
`VideoTextureSettings` **video_texture**
- `void set_video_texture(value: VideoTextureSettings)`
- `VideoTextureSettings get_video_texture()`

The settings of the domain `"video_texture"` ([VideoTextureSettingsServer](Class-VideoTextureSettingsServer)): all its values are set when the preset is applied. If `null`, the preset leaves the domain as it is.
