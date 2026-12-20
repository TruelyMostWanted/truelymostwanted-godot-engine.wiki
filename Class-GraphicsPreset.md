# GraphicsPreset

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A graphics preset: a name and the settings it sets in the four video settings domains.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [preset_name](#preset_name)<br>
&emsp;4.2\. [render_effect](#render_effect)<br>
&emsp;4.3\. [render_quality](#render_quality)<br>
&emsp;4.4\. [shadow](#shadow)<br>
&emsp;4.5\. [texture](#texture)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [get_domain_settings](#get_domain_settings)<br>
&emsp;5.2\. [get_domains](#get_domains)<br>
&emsp;5.3\. [has_domain_settings](#has_domain_settings)<br>
&emsp;5.4\. [set_domain_settings](#set_domain_settings)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

A `GraphicsPreset` bundles the settings that [`GraphicsPresetSettingsServer.apply_preset()`](Class-GraphicsPresetSettingsServer#apply_preset) sets in the settings domains `"render_quality"` ([RenderQualitySettingsServer](Class-RenderQualitySettingsServer)), `"texture"` ([TextureSettingsServer](Class-TextureSettingsServer)), `"shadow"` ([ShadowSettingsServer](Class-ShadowSettingsServer)) and `"render_effect"` ([RenderEffectSettingsServer](Class-RenderEffectSettingsServer)). Each domain has a typed resource of the class the domain stores ([RenderQualitySettings](Class-RenderQualitySettings), [TextureSettings](Class-TextureSettings), [ShadowSettings](Class-ShadowSettings), [RenderEffectSettings](Class-RenderEffectSettings)), so the Inspector shows its enums and ranges. A domain resource sets *all* values of its domain; a `null` resource leaves the domain as it is, so a preset can cover only some domains.

The four built-in presets are created with [`GraphicsPresetSettingsServer.create_builtin_preset()`](Class-GraphicsPresetSettingsServer#create_builtin_preset). To replace or add presets, save a `GraphicsPreset` as a `.tres` file and add it to `ProjectSettings.settings/graphics_preset/presets`, or call [`GraphicsPresetSettingsServer.add_preset()`](Class-GraphicsPresetSettingsServer#add_preset) at runtime. The window settings ([WindowSettingsServer](Class-WindowSettingsServer)) are not part of a preset.

**Note:** Use values a domain accepts unchanged (for example powers of two for shadow atlas sizes). A value the domain clamps or rounds no longer matches the preset after it is applied, so the next change of any value of the preset shows `"Custom"`.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/render_effect_settings.hpp>
#include <godot_cpp/classes/graphics_preset.hpp>
#include <godot_cpp/classes/graphics_preset_settings_server.hpp>

Ref<GraphicsPreset> preset = GraphicsPresetSettingsServer::create_builtin_preset("High");
preset->set_preset_name("Cinematic");
preset->get_render_effect()->set_dof_blur_quality(RenderingServer::DOF_BLUR_QUALITY_HIGH);
preset->set_render_quality(Ref<RenderQualitySettings>()); // Keep the player's quality settings.
GraphicsPresetSettingsServer::get_singleton()->add_preset(preset);
```

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `String` | [preset_name](#preset_name) | `""` |
| 0.1.0 | `RenderEffectSettings` | [render_effect](#render_effect) |  |
| 0.1.0 | `RenderQualitySettings` | [render_quality](#render_quality) |  |
| 0.1.0 | `ShadowSettings` | [shadow](#shadow) |  |
| 0.1.0 | `TextureSettings` | [texture](#texture) |  |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Resource` | [get_domain_settings](#get_domain_settings)(domain: `StringName`) const |
| 0.1.0 | `PackedStringArray` | [get_domains](#get_domains)() static |
| 0.1.0 | `bool` | [has_domain_settings](#has_domain_settings)(domain: `StringName`) const |
| 0.1.0 | `void` | [set_domain_settings](#set_domain_settings)(domain: `StringName`, settings: `Resource`) |

## Property Descriptions

### preset_name
`String` **preset_name** = `""`
- `void set_preset_name(value: String)`
- `String get_preset_name()`

The name of the preset, for example `"High"`. [GraphicsPresetSettingsServer](Class-GraphicsPresetSettingsServer) finds presets by this name and stores it as the player's choice. It can't be empty or `"Custom"` (see [`GraphicsPresetSettingsServer.get_custom_preset_name()`](Class-GraphicsPresetSettingsServer#get_custom_preset_name)). Translate it in the user interface with `Object.tr()`.

### render_effect
`RenderEffectSettings` **render_effect**
- `void set_render_effect(value: RenderEffectSettings)`
- `RenderEffectSettings get_render_effect()`

The settings of the domain `"render_effect"` ([RenderEffectSettingsServer](Class-RenderEffectSettingsServer)): all its values are set when the preset is applied. If `null`, the preset leaves the domain as it is.

### render_quality
`RenderQualitySettings` **render_quality**
- `void set_render_quality(value: RenderQualitySettings)`
- `RenderQualitySettings get_render_quality()`

The settings of the domain `"render_quality"` ([RenderQualitySettingsServer](Class-RenderQualitySettingsServer)): all its values are set when the preset is applied. If `null`, the preset leaves the domain as it is.

### shadow
`ShadowSettings` **shadow**
- `void set_shadow(value: ShadowSettings)`
- `ShadowSettings get_shadow()`

The settings of the domain `"shadow"` ([ShadowSettingsServer](Class-ShadowSettingsServer)): all its values are set when the preset is applied. If `null`, the preset leaves the domain as it is.

### texture
`TextureSettings` **texture**
- `void set_texture(value: TextureSettings)`
- `TextureSettings get_texture()`

The settings of the domain `"texture"` ([TextureSettingsServer](Class-TextureSettingsServer)): all its values are set when the preset is applied. If `null`, the preset leaves the domain as it is.

## Method Descriptions

### get_domain_settings
`Resource` **get_domain_settings**(domain: `StringName`) const

Returns the settings resource of the domain `domain` (one of `get_domains()`), for example `render_quality` for `"render_quality"`, or `null` if the preset doesn't touch the domain. Prints an error and returns `null` for another domain.

### get_domains
`PackedStringArray` **get_domains**() static

Returns the settings domains a preset covers, in the order [`GraphicsPresetSettingsServer.apply_preset()`](Class-GraphicsPresetSettingsServer#apply_preset) applies them: `["render_quality", "texture", "shadow", "render_effect"]`.

### has_domain_settings
`bool` **has_domain_settings**(domain: `StringName`) const

Returns `true` if the preset has a settings resource for the domain `domain`, that is, if applying the preset sets the values of that domain.

### set_domain_settings
`void` **set_domain_settings**(domain: `StringName`, settings: `Resource`)

Sets the settings resource of the domain `domain` (one of `get_domains()`). `settings` must be the class of the domain (for example [ShadowSettings](Class-ShadowSettings) for `"shadow"`) or `null`; otherwise an error is printed and the preset doesn't change.

## Example

**GDScript**
```gdscript
var preset = GraphicsPresetSettingsServer.create_builtin_preset("High")
preset.preset_name = "Cinematic"
preset.render_effect.dof_blur_quality = RenderingServer.DOF_BLUR_QUALITY_HIGH
preset.render_quality.scaling_3d_scale = 1.5
GraphicsPresetSettingsServer.add_preset(preset)
```

**C#**
```csharp
GraphicsPreset preset = GraphicsPresetSettingsServer.CreateBuiltinPreset("High");
preset.PresetName = "Cinematic";
preset.RenderEffect.DofBlurQuality = RenderingServer.DofBlurQuality.High;
preset.RenderQuality.Scaling3DScale = 1.5f;
GraphicsPresetSettingsServer.AddPreset(preset);
```

## Guides

- [Guide: Graphics-Presets](Graphics-Presets)
- [Guide: Settings-Servers](Settings-Servers)
