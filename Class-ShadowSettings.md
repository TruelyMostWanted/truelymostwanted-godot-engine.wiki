# ShadowSettings

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)

**Inherits:** [Settings](Class-Settings) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [ShadowSettingsServer](Class-ShadowSettingsServer): shadow atlases and soft shadow quality.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [directional_shadow_16_bits](#directional_shadow_16_bits)<br>
&emsp;4.2\. [directional_shadow_atlas_size](#directional_shadow_atlas_size)<br>
&emsp;4.3\. [directional_soft_shadow_filter_quality](#directional_soft_shadow_filter_quality)<br>
&emsp;4.4\. [positional_shadow_atlas_16_bits](#positional_shadow_atlas_16_bits)<br>
&emsp;4.5\. [positional_shadow_atlas_quad_0](#positional_shadow_atlas_quad_0)<br>
&emsp;4.6\. [positional_shadow_atlas_quad_1](#positional_shadow_atlas_quad_1)<br>
&emsp;4.7\. [positional_shadow_atlas_quad_2](#positional_shadow_atlas_quad_2)<br>
&emsp;4.8\. [positional_shadow_atlas_quad_3](#positional_shadow_atlas_quad_3)<br>
&emsp;4.9\. [positional_shadow_atlas_size](#positional_shadow_atlas_size)<br>
&emsp;4.10\. [positional_soft_shadow_filter_quality](#positional_soft_shadow_filter_quality)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [get_positional_shadow_atlas_quadrant_subdiv](#get_positional_shadow_atlas_quadrant_subdiv)<br>
&emsp;5.2\. [set_positional_shadow_atlas_quadrant_subdiv](#set_positional_shadow_atlas_quadrant_subdiv)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

The data of the settings domain `"shadow"`. [ShadowSettingsServer](Class-ShadowSettingsServer) keeps three copies of it (defaults, applied and pending values, see [`SettingsServer.get_settings()`](Class-SettingsServer#get_settings)) and stores it in `user://settings/shadow.ini`. Change the values through the methods of [ShadowSettingsServer](Class-ShadowSettingsServer) or [`SettingsServer.set_value()`](Class-SettingsServer#set_value), not on the resource, so that they are validated and applied.

The setters store values as they are; [ShadowSettingsServer](Class-ShadowSettingsServer) rounds atlas sizes up to a power of two, clamps them to `256` to `16384` and replaces invalid enum values with the default, with a warning, when they are set or loaded.

It can also be used as the project defaults of the domain: save a `ShadowSettings` as a `.tres` file and name it in the project setting `settings/shadow/defaults`.


**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/shadow_settings.hpp>
#include <godot_cpp/classes/shadow_settings_server.hpp>

Ref<ShadowSettings> applied = ShadowSettingsServer::get_singleton()->get_applied_settings();
UtilityFunctions::print("Sun shadow: ", applied->get_directional_shadow_atlas_size(), " px, quality ", applied->get_directional_soft_shadow_filter_quality());
```

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [directional_shadow_16_bits](#directional_shadow_16_bits) | `true` |
| 0.1.0 | `int` | [directional_shadow_atlas_size](#directional_shadow_atlas_size) | `4096` |
| 0.1.0 | `RenderingServer.ShadowQuality` | [directional_soft_shadow_filter_quality](#directional_soft_shadow_filter_quality) | `2` |
| 0.1.0 | `bool` | [positional_shadow_atlas_16_bits](#positional_shadow_atlas_16_bits) | `true` |
| 0.1.0 | `Viewport.PositionalShadowAtlasQuadrantSubdiv` | [positional_shadow_atlas_quad_0](#positional_shadow_atlas_quad_0) | `2` |
| 0.1.0 | `Viewport.PositionalShadowAtlasQuadrantSubdiv` | [positional_shadow_atlas_quad_1](#positional_shadow_atlas_quad_1) | `2` |
| 0.1.0 | `Viewport.PositionalShadowAtlasQuadrantSubdiv` | [positional_shadow_atlas_quad_2](#positional_shadow_atlas_quad_2) | `3` |
| 0.1.0 | `Viewport.PositionalShadowAtlasQuadrantSubdiv` | [positional_shadow_atlas_quad_3](#positional_shadow_atlas_quad_3) | `4` |
| 0.1.0 | `int` | [positional_shadow_atlas_size](#positional_shadow_atlas_size) | `4096` |
| 0.1.0 | `RenderingServer.ShadowQuality` | [positional_soft_shadow_filter_quality](#positional_soft_shadow_filter_quality) | `2` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Viewport.PositionalShadowAtlasQuadrantSubdiv` | [get_positional_shadow_atlas_quadrant_subdiv](#get_positional_shadow_atlas_quadrant_subdiv)(quadrant: `int`) const |
| 0.1.0 | `void` | [set_positional_shadow_atlas_quadrant_subdiv](#set_positional_shadow_atlas_quadrant_subdiv)(quadrant: `int`, subdiv: `Viewport.PositionalShadowAtlasQuadrantSubdiv`) |

## Property Descriptions

### directional_shadow_16_bits
`bool` **directional_shadow_16_bits** = `true`
- `void set_directional_shadow_16_bits(value: bool)`
- `bool is_directional_shadow_16_bits_enabled()`

If `true`, the shadow map of [DirectionalLight3D](https://docs.godotengine.org/en/stable/classes/class_directionallight3d.html)s uses 16-bit depth, pushed to `RenderingServer.directional_shadow_atlas_set_size()`. `false` uses 32-bit depth (24-bit in the Compatibility renderer): fewer shadow acne artifacts at large distances, twice the memory and bandwidth. Global, not per viewport. Works in every renderer.

**Note:** Forward+ and Mobile precompile the shadow pipelines only for the bit depths in the project settings; switching to another one compiles them on first use (one longer hitch).

### directional_shadow_atlas_size
`int` **directional_shadow_atlas_size** = `4096`
- `void set_directional_shadow_atlas_size(value: int)`
- `int get_directional_shadow_atlas_size()`

The size in pixels of the shadow map of [DirectionalLight3D](https://docs.godotengine.org/en/stable/classes/class_directionallight3d.html)s, pushed to `RenderingServer.directional_shadow_atlas_set_size()`. Larger values give sharper directional shadows and use more VRAM (`4096` at 16 bits: 32 MiB). Global, not per viewport. Rounded up to a power of two; valid range: `256` to `16384`. Changing it reallocates the shadow map on the next frame (a short hitch). Works in every renderer.

### directional_soft_shadow_filter_quality
`RenderingServer.ShadowQuality` **directional_soft_shadow_filter_quality** = `2`
- `void set_directional_soft_shadow_filter_quality(value: RenderingServer.ShadowQuality)`
- `RenderingServer.ShadowQuality get_directional_soft_shadow_filter_quality()`

The soft shadow filter quality of [DirectionalLight3D](https://docs.godotengine.org/en/stable/classes/class_directionallight3d.html)s, pushed to `RenderingServer.directional_soft_shadow_filter_set_quality()`. Higher qualities give smoother shadow edges and cost more GPU time. Global. Works in every renderer; the Compatibility renderer has three levels only: `RenderingServer.SHADOW_QUALITY_HARD` and `RenderingServer.SHADOW_QUALITY_SOFT_VERY_LOW` are hard, `RenderingServer.SHADOW_QUALITY_SOFT_LOW` and `RenderingServer.SHADOW_QUALITY_SOFT_MEDIUM` use 5 samples, `RenderingServer.SHADOW_QUALITY_SOFT_HIGH` and `RenderingServer.SHADOW_QUALITY_SOFT_ULTRA` use 13 samples.

### positional_shadow_atlas_16_bits
`bool` **positional_shadow_atlas_16_bits** = `true`
- `void set_positional_shadow_atlas_16_bits(value: bool)`
- `bool is_positional_shadow_atlas_16_bits_enabled()`

If `true`, the shadow atlas of [OmniLight3D](https://docs.godotengine.org/en/stable/classes/class_omnilight3d.html)s and [SpotLight3D](https://docs.godotengine.org/en/stable/classes/class_spotlight3d.html)s uses 16-bit depth, pushed to `Viewport.positional_shadow_atlas_16_bits`. Works in every renderer. See `directional_shadow_16_bits`.

### positional_shadow_atlas_quad_0
`Viewport.PositionalShadowAtlasQuadrantSubdiv` **positional_shadow_atlas_quad_0** = `2`
- `void set_positional_shadow_atlas_quadrant_subdiv(value: Viewport.PositionalShadowAtlasQuadrantSubdiv)`
- `Viewport.PositionalShadowAtlasQuadrantSubdiv get_positional_shadow_atlas_quadrant_subdiv()`

The subdivision of the first quadrant of the positional shadow atlas, pushed to `Viewport.positional_shadow_atlas_quad_0`. More subdivisions allow more shadowed lights at once, each with a smaller shadow. Works in every renderer.

### positional_shadow_atlas_quad_1
`Viewport.PositionalShadowAtlasQuadrantSubdiv` **positional_shadow_atlas_quad_1** = `2`
- `void set_positional_shadow_atlas_quadrant_subdiv(value: Viewport.PositionalShadowAtlasQuadrantSubdiv)`
- `Viewport.PositionalShadowAtlasQuadrantSubdiv get_positional_shadow_atlas_quadrant_subdiv()`

The subdivision of the second quadrant of the positional shadow atlas, pushed to `Viewport.positional_shadow_atlas_quad_1`. Works in every renderer.

### positional_shadow_atlas_quad_2
`Viewport.PositionalShadowAtlasQuadrantSubdiv` **positional_shadow_atlas_quad_2** = `3`
- `void set_positional_shadow_atlas_quadrant_subdiv(value: Viewport.PositionalShadowAtlasQuadrantSubdiv)`
- `Viewport.PositionalShadowAtlasQuadrantSubdiv get_positional_shadow_atlas_quadrant_subdiv()`

The subdivision of the third quadrant of the positional shadow atlas, pushed to `Viewport.positional_shadow_atlas_quad_2`. Works in every renderer.

### positional_shadow_atlas_quad_3
`Viewport.PositionalShadowAtlasQuadrantSubdiv` **positional_shadow_atlas_quad_3** = `4`
- `void set_positional_shadow_atlas_quadrant_subdiv(value: Viewport.PositionalShadowAtlasQuadrantSubdiv)`
- `Viewport.PositionalShadowAtlasQuadrantSubdiv get_positional_shadow_atlas_quadrant_subdiv()`

The subdivision of the fourth quadrant of the positional shadow atlas, pushed to `Viewport.positional_shadow_atlas_quad_3`. Works in every renderer.

### positional_shadow_atlas_size
`int` **positional_shadow_atlas_size** = `4096`
- `void set_positional_shadow_atlas_size(value: int)`
- `int get_positional_shadow_atlas_size()`

The size in pixels of the shadow atlas of [OmniLight3D](https://docs.godotengine.org/en/stable/classes/class_omnilight3d.html)s and [SpotLight3D](https://docs.godotengine.org/en/stable/classes/class_spotlight3d.html)s, pushed to `Viewport.positional_shadow_atlas_size`. Larger values give sharper shadows and use more VRAM. `0` disables positional shadows entirely (a cheap "off" option for low-end devices). Rounded up to a power of two; valid range: `0`, or `256` to `16384`. Changing it reallocates the atlas on the next frame (a short hitch). Works in every renderer.

### positional_soft_shadow_filter_quality
`RenderingServer.ShadowQuality` **positional_soft_shadow_filter_quality** = `2`
- `void set_positional_soft_shadow_filter_quality(value: RenderingServer.ShadowQuality)`
- `RenderingServer.ShadowQuality get_positional_soft_shadow_filter_quality()`

The soft shadow filter quality of [OmniLight3D](https://docs.godotengine.org/en/stable/classes/class_omnilight3d.html)s and [SpotLight3D](https://docs.godotengine.org/en/stable/classes/class_spotlight3d.html)s, pushed to `RenderingServer.positional_soft_shadow_filter_set_quality()`. Global. Works in every renderer; the Compatibility renderer has three levels only (see `directional_soft_shadow_filter_quality`).

## Method Descriptions

### get_positional_shadow_atlas_quadrant_subdiv
`Viewport.PositionalShadowAtlasQuadrantSubdiv` **get_positional_shadow_atlas_quadrant_subdiv**(quadrant: `int`) const

Returns the subdivision of the quadrant `quadrant` (`0` to `3`) of the positional shadow atlas. See `positional_shadow_atlas_quad_0`.

### set_positional_shadow_atlas_quadrant_subdiv
`void` **set_positional_shadow_atlas_quadrant_subdiv**(quadrant: `int`, subdiv: `Viewport.PositionalShadowAtlasQuadrantSubdiv`)

Sets the subdivision of the quadrant `quadrant` (`0` to `3`) of the positional shadow atlas. See `positional_shadow_atlas_quad_0`.

## Example
**GDScript**
```gdscript
var applied: ShadowSettings = ShadowSettingsServer.get_applied_settings()
print("Sun shadow: ", applied.directional_shadow_atlas_size, " px, quality ", applied.directional_soft_shadow_filter_quality)
```

**C#**
```csharp
var applied = (ShadowSettings)ShadowSettingsServer.Singleton.GetAppliedSettings();
GD.Print("Sun shadow: ", applied.DirectionalShadowAtlasSize, " px, quality ", applied.DirectionalSoftShadowFilterQuality);
```
## Guides

- [Guide: Shadow-Settings](Shadow-Settings)
- [Guide: Settings-Servers](Settings-Servers)
