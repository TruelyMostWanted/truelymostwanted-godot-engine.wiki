# ShadowSettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)

**Inherits:** [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for the shadow atlases (size, bit depth, quadrant subdivisions) and the soft shadow filter quality.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [directional_shadow_atlas_size_changed(size: `int`)](#directional_shadow_atlas_size_changedsize-int)<br>
&emsp;4.2\. [directional_soft_shadow_filter_quality_changed(quality: `RenderingServer.ShadowQuality`)](#directional_soft_shadow_filter_quality_changedquality-renderingservershadowquality)<br>
&emsp;4.3\. [positional_shadow_atlas_size_changed(size: `int`)](#positional_shadow_atlas_size_changedsize-int)<br>
&emsp;4.4\. [positional_soft_shadow_filter_quality_changed(quality: `RenderingServer.ShadowQuality`)](#positional_soft_shadow_filter_quality_changedquality-renderingservershadowquality)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [viewport_target](#viewport_target)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_viewport](#add_viewport)<br>
&emsp;6.2\. [get_directional_shadow_atlas_size](#get_directional_shadow_atlas_size)<br>
&emsp;6.3\. [get_directional_soft_shadow_filter_quality](#get_directional_soft_shadow_filter_quality)<br>
&emsp;6.4\. [get_positional_shadow_atlas_quadrant_subdiv](#get_positional_shadow_atlas_quadrant_subdiv)<br>
&emsp;6.5\. [get_positional_shadow_atlas_size](#get_positional_shadow_atlas_size)<br>
&emsp;6.6\. [get_positional_soft_shadow_filter_quality](#get_positional_soft_shadow_filter_quality)<br>
&emsp;6.7\. [get_unsupported_setting_names](#get_unsupported_setting_names)<br>
&emsp;6.8\. [get_viewport_group](#get_viewport_group)<br>
&emsp;6.9\. [has_viewport](#has_viewport)<br>
&emsp;6.10\. [is_directional_shadow_16_bits_enabled](#is_directional_shadow_16_bits_enabled)<br>
&emsp;6.11\. [is_positional_shadow_atlas_16_bits_enabled](#is_positional_shadow_atlas_16_bits_enabled)<br>
&emsp;6.12\. [is_renderer_supported](#is_renderer_supported)<br>
&emsp;6.13\. [remove_viewport](#remove_viewport)<br>
&emsp;6.14\. [set_directional_shadow_16_bits](#set_directional_shadow_16_bits)<br>
&emsp;6.15\. [set_directional_shadow_atlas_size](#set_directional_shadow_atlas_size)<br>
&emsp;6.16\. [set_directional_soft_shadow_filter_quality](#set_directional_soft_shadow_filter_quality)<br>
&emsp;6.17\. [set_positional_shadow_atlas_16_bits](#set_positional_shadow_atlas_16_bits)<br>
&emsp;6.18\. [set_positional_shadow_atlas_quadrant_subdiv](#set_positional_shadow_atlas_quadrant_subdiv)<br>
&emsp;6.19\. [set_positional_shadow_atlas_size](#set_positional_shadow_atlas_size)<br>
&emsp;6.20\. [set_positional_soft_shadow_filter_quality](#set_positional_soft_shadow_filter_quality)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

`ShadowSettingsServer` is the settings domain `"shadow"`: it stores the directional shadow map (`RenderingServer.directional_shadow_atlas_set_size()`), the positional shadow atlas of omni and spot lights (`Viewport.positional_shadow_atlas_size`, `Viewport.positional_shadow_atlas_16_bits`, `Viewport.positional_shadow_atlas_quad_0` to `Viewport.positional_shadow_atlas_quad_3`) and the soft shadow filter quality (`RenderingServer.directional_soft_shadow_filter_set_quality()`, `RenderingServer.positional_soft_shadow_filter_set_quality()`) for the player. Every value takes effect at once. The settings resource is a [ShadowSettings](Class-ShadowSettings); the file is `user://settings/shadow.ini` by default, in the format of `ProjectSettings.settings/general/default_format` (or of its domain group `settings/<domain>/`). If it does not exist yet, the file of the former domain name (`user://settings/video_shadow.ini`) is read once at startup and written under the new name; the old file is kept.

When the game starts, the stored values are applied in `SettingsServer.APPLY_PHASE_SCENE`, after the root viewport exists and before the main scene is loaded. Values set earlier wait until then. The defaults are the project settings (`ProjectSettings.rendering/lights_and_shadows/directional_shadow/size`, `ProjectSettings.rendering/lights_and_shadows/directional_shadow/16_bits`, `ProjectSettings.rendering/lights_and_shadows/directional_shadow/soft_shadow_filter_quality`, `ProjectSettings.rendering/lights_and_shadows/positional_shadow/atlas_size`, `ProjectSettings.rendering/lights_and_shadows/positional_shadow/atlas_16_bits`, `ProjectSettings.rendering/lights_and_shadows/positional_shadow/atlas_quadrant_0_subdiv` to `ProjectSettings.rendering/lights_and_shadows/positional_shadow/atlas_quadrant_3_subdiv`, `ProjectSettings.rendering/lights_and_shadows/positional_shadow/soft_shadow_filter_quality`), with their feature overrides such as `.mobile`.

**Further viewports:** the positional atlas values also go to the viewports added with `add_viewport()` and, by `viewport_target`, to every [Viewport](https://docs.godotengine.org/en/stable/classes/class_viewport.html) in the group `get_viewport_group()` (the default) or to every viewport in [ViewportServer](Class-ViewportServer), for example a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) that renders the 3D world. The directional shadow map and both filter qualities are global.

**Atlas sizes:** rounded up to a power of two, like the renderers do, so the stored value is the size the atlas gets. Values out of range are clamped to `256` to `16384` with a warning; `positional_shadow_atlas_size` also accepts `0`, which disables positional shadows. An enum value out of range is replaced by the default. Changing a size or a bit depth reallocates the atlas on the next frame that draws shadows (a short hitch); setting the same value again costs nothing.

**Renderers:** Forward+, Mobile and Compatibility (default in the Web export) use every value, so `get_unsupported_setting_names()` is empty. The Compatibility renderer has three filter levels only (see [`ShadowSettings.directional_soft_shadow_filter_quality`](Class-ShadowSettings#directional_soft_shadow_filter_quality)).


**Note:** In C#, the static class `ShadowSettingsServer` only has the methods of this class. The methods of [SettingsServer](Class-SettingsServer) are called through `ShadowSettingsServer.Singleton`.

**Note:** A game that sets these properties on the root viewport itself overwrites the player's values until they are applied again. Shadow settings per light (distance, splits) belong to the scene and are not part of this domain. The domain is never applied to the editor itself.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/shadow_settings_server.hpp>

ShadowSettingsServer *shadow = ShadowSettingsServer::get_singleton();
shadow->set_directional_shadow_atlas_size(2048);
shadow->set_directional_soft_shadow_filter_quality(RenderingServer::SHADOW_QUALITY_SOFT_LOW);
shadow->set_positional_shadow_atlas_size(0); // No omni and spot light shadows.
shadow->set_positional_shadow_atlas_quadrant_subdiv(0, Viewport::SHADOW_ATLAS_QUADRANT_SUBDIV_4);
```

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `SettingsServer.ViewportTargetMode` | [viewport_target](#viewport_target) |  |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [add_viewport](#add_viewport)(viewport: `Viewport`) |
| 0.1.0 | `int` | [get_directional_shadow_atlas_size](#get_directional_shadow_atlas_size)() const |
| 0.1.0 | `RenderingServer.ShadowQuality` | [get_directional_soft_shadow_filter_quality](#get_directional_soft_shadow_filter_quality)() const |
| 0.1.0 | `Viewport.PositionalShadowAtlasQuadrantSubdiv` | [get_positional_shadow_atlas_quadrant_subdiv](#get_positional_shadow_atlas_quadrant_subdiv)(quadrant: `int`) const |
| 0.1.0 | `int` | [get_positional_shadow_atlas_size](#get_positional_shadow_atlas_size)() const |
| 0.1.0 | `RenderingServer.ShadowQuality` | [get_positional_soft_shadow_filter_quality](#get_positional_soft_shadow_filter_quality)() const |
| 0.1.0 | `PackedStringArray` | [get_unsupported_setting_names](#get_unsupported_setting_names)() const |
| 0.1.0 | `StringName` | [get_viewport_group](#get_viewport_group)() static |
| 0.1.0 | `bool` | [has_viewport](#has_viewport)(viewport: `Viewport`) const |
| 0.1.0 | `bool` | [is_directional_shadow_16_bits_enabled](#is_directional_shadow_16_bits_enabled)() const |
| 0.1.0 | `bool` | [is_positional_shadow_atlas_16_bits_enabled](#is_positional_shadow_atlas_16_bits_enabled)() const |
| 0.1.0 | `bool` | [is_renderer_supported](#is_renderer_supported)(name: `StringName`) static |
| 0.1.0 | `void` | [remove_viewport](#remove_viewport)(viewport: `Viewport`) |
| 0.1.0 | `void` | [set_directional_shadow_16_bits](#set_directional_shadow_16_bits)(enabled: `bool`) |
| 0.1.0 | `void` | [set_directional_shadow_atlas_size](#set_directional_shadow_atlas_size)(size: `int`) |
| 0.1.0 | `void` | [set_directional_soft_shadow_filter_quality](#set_directional_soft_shadow_filter_quality)(quality: `RenderingServer.ShadowQuality`) |
| 0.1.0 | `void` | [set_positional_shadow_atlas_16_bits](#set_positional_shadow_atlas_16_bits)(enabled: `bool`) |
| 0.1.0 | `void` | [set_positional_shadow_atlas_quadrant_subdiv](#set_positional_shadow_atlas_quadrant_subdiv)(quadrant: `int`, subdiv: `Viewport.PositionalShadowAtlasQuadrantSubdiv`) |
| 0.1.0 | `void` | [set_positional_shadow_atlas_size](#set_positional_shadow_atlas_size)(size: `int`) |
| 0.1.0 | `void` | [set_positional_soft_shadow_filter_quality](#set_positional_soft_shadow_filter_quality)(quality: `RenderingServer.ShadowQuality`) |

## Signals

### directional_shadow_atlas_size_changed(size: `int`)

Emitted once when a changed [`ShadowSettings.directional_shadow_atlas_size`](Class-ShadowSettings#directional_shadow_atlas_size) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### directional_soft_shadow_filter_quality_changed(quality: `RenderingServer.ShadowQuality`)

Emitted once when a changed [`ShadowSettings.directional_soft_shadow_filter_quality`](Class-ShadowSettings#directional_soft_shadow_filter_quality) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### positional_shadow_atlas_size_changed(size: `int`)

Emitted once when a changed [`ShadowSettings.positional_shadow_atlas_size`](Class-ShadowSettings#positional_shadow_atlas_size) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it for a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) with omni or spot light shadows.

### positional_soft_shadow_filter_quality_changed(quality: `RenderingServer.ShadowQuality`)

Emitted once when a changed [`ShadowSettings.positional_soft_shadow_filter_quality`](Class-ShadowSettings#positional_soft_shadow_filter_quality) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

## Property Descriptions

### viewport_target
`SettingsServer.ViewportTargetMode` **viewport_target**
- `void set_viewport_target(value: SettingsServer.ViewportTargetMode)`
- `SettingsServer.ViewportTargetMode get_viewport_target()`

Which viewports get the positional atlas values besides the root viewport and the viewports added with `add_viewport()`: `SettingsServer.VIEWPORT_TARGET_GROUP` (the default) the viewports in the group `get_viewport_group()`, `SettingsServer.VIEWPORT_TARGET_ALL_VIEWPORTS` every viewport in [ViewportServer](Class-ViewportServer), `SettingsServer.VIEWPORT_TARGET_ROOT_ONLY` no others. Viewports that enter the tree later get the values if they are targets.

When the target changes, the viewports that are targets now get the current values at once; viewports that stop being targets keep the values they have. This is a choice of the game, not a player setting: it is not stored in the settings file. Set it in an autoload, for example. In the editor, `SettingsServer.VIEWPORT_TARGET_ALL_VIEWPORTS` also reaches the editor's own viewports.

## Method Descriptions

### add_viewport
`void` **add_viewport**(viewport: `Viewport`)

Adds a further viewport (for example a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) that renders the 3D world) that gets the positional atlas values at once and every later change, like the root viewport. The directional shadow map and the filter qualities are global, not per viewport. A freed viewport is dropped on its own. See also `get_viewport_group()`.

### get_directional_shadow_atlas_size
`int` **get_directional_shadow_atlas_size**() const

Returns the pending size of the directional shadow map. See [`ShadowSettings.directional_shadow_atlas_size`](Class-ShadowSettings#directional_shadow_atlas_size).

### get_directional_soft_shadow_filter_quality
`RenderingServer.ShadowQuality` **get_directional_soft_shadow_filter_quality**() const

Returns the pending soft shadow filter quality of directional lights. See [`ShadowSettings.directional_soft_shadow_filter_quality`](Class-ShadowSettings#directional_soft_shadow_filter_quality).

### get_positional_shadow_atlas_quadrant_subdiv
`Viewport.PositionalShadowAtlasQuadrantSubdiv` **get_positional_shadow_atlas_quadrant_subdiv**(quadrant: `int`) const

Returns the pending subdivision of the quadrant `quadrant` (`0` to `3`) of the positional shadow atlas. See [`ShadowSettings.positional_shadow_atlas_quad_0`](Class-ShadowSettings#positional_shadow_atlas_quad_0).

### get_positional_shadow_atlas_size
`int` **get_positional_shadow_atlas_size**() const

Returns the pending size of the positional shadow atlas. See [`ShadowSettings.positional_shadow_atlas_size`](Class-ShadowSettings#positional_shadow_atlas_size).

### get_positional_soft_shadow_filter_quality
`RenderingServer.ShadowQuality` **get_positional_soft_shadow_filter_quality**() const

Returns the pending soft shadow filter quality of omni and spot lights. See [`ShadowSettings.positional_soft_shadow_filter_quality`](Class-ShadowSettings#positional_soft_shadow_filter_quality).

### get_unsupported_setting_names
`PackedStringArray` **get_unsupported_setting_names**() const

Returns the names of the values the current renderer ignores, for example to gray out their options in a settings menu. Empty with every current renderer; kept for the same API as the other video domains. See [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported).

### get_viewport_group
`StringName` **get_viewport_group**() static

Returns the group `&"shadow_settings"`. With `viewport_target` `SettingsServer.VIEWPORT_TARGET_GROUP` (the default), every [Viewport](https://docs.godotengine.org/en/stable/classes/class_viewport.html) in this group gets the positional atlas values when it enters the tree and every later change while it is in the tree, without `add_viewport()`.

### has_viewport
`bool` **has_viewport**(viewport: `Viewport`) const

Returns `true` if `viewport` was added with `add_viewport()`.

### is_directional_shadow_16_bits_enabled
`bool` **is_directional_shadow_16_bits_enabled**() const

Returns `true` if the pending directional shadow map uses 16-bit depth. See [`ShadowSettings.directional_shadow_16_bits`](Class-ShadowSettings#directional_shadow_16_bits).

### is_positional_shadow_atlas_16_bits_enabled
`bool` **is_positional_shadow_atlas_16_bits_enabled**() const

Returns `true` if the pending positional shadow atlas uses 16-bit depth. See [`ShadowSettings.positional_shadow_atlas_16_bits`](Class-ShadowSettings#positional_shadow_atlas_16_bits).

### is_renderer_supported
`bool` **is_renderer_supported**(name: `StringName`) static

Returns `true` if the current renderer uses the value `name`. Forward+, Mobile and Compatibility use every value of this domain. Unlike [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported), it does not check that the domain has the value.

### remove_viewport
`void` **remove_viewport**(viewport: `Viewport`)

Removes a viewport added with `add_viewport()`. It keeps its current values.

### set_directional_shadow_16_bits
`void` **set_directional_shadow_16_bits**(enabled: `bool`)

Sets the bit depth of the directional shadow map (setting `"directional_shadow_16_bits"`). See [`ShadowSettings.directional_shadow_16_bits`](Class-ShadowSettings#directional_shadow_16_bits).

### set_directional_shadow_atlas_size
`void` **set_directional_shadow_atlas_size**(size: `int`)

Sets the size of the directional shadow map (setting `"directional_shadow_atlas_size"`). See [`ShadowSettings.directional_shadow_atlas_size`](Class-ShadowSettings#directional_shadow_atlas_size).

### set_directional_soft_shadow_filter_quality
`void` **set_directional_soft_shadow_filter_quality**(quality: `RenderingServer.ShadowQuality`)

Sets the soft shadow filter quality of directional lights (setting `"directional_soft_shadow_filter_quality"`). See [`ShadowSettings.directional_soft_shadow_filter_quality`](Class-ShadowSettings#directional_soft_shadow_filter_quality).

### set_positional_shadow_atlas_16_bits
`void` **set_positional_shadow_atlas_16_bits**(enabled: `bool`)

Sets the bit depth of the positional shadow atlas (setting `"positional_shadow_atlas_16_bits"`). See [`ShadowSettings.positional_shadow_atlas_16_bits`](Class-ShadowSettings#positional_shadow_atlas_16_bits).

### set_positional_shadow_atlas_quadrant_subdiv
`void` **set_positional_shadow_atlas_quadrant_subdiv**(quadrant: `int`, subdiv: `Viewport.PositionalShadowAtlasQuadrantSubdiv`)

Sets the subdivision of the quadrant `quadrant` (`0` to `3`) of the positional shadow atlas (settings `"positional_shadow_atlas_quad_0"` to `"positional_shadow_atlas_quad_3"`). See [`ShadowSettings.positional_shadow_atlas_quad_0`](Class-ShadowSettings#positional_shadow_atlas_quad_0).

### set_positional_shadow_atlas_size
`void` **set_positional_shadow_atlas_size**(size: `int`)

Sets the size of the positional shadow atlas (setting `"positional_shadow_atlas_size"`). `0` disables positional shadows. See [`ShadowSettings.positional_shadow_atlas_size`](Class-ShadowSettings#positional_shadow_atlas_size).

### set_positional_soft_shadow_filter_quality
`void` **set_positional_soft_shadow_filter_quality**(quality: `RenderingServer.ShadowQuality`)

Sets the soft shadow filter quality of omni and spot lights (setting `"positional_soft_shadow_filter_quality"`). See [`ShadowSettings.positional_soft_shadow_filter_quality`](Class-ShadowSettings#positional_soft_shadow_filter_quality).

## Example
**GDScript**
```gdscript
func _ready():
	$ShadowSize.value = ShadowSettingsServer.get_directional_shadow_atlas_size()
	$ShadowQuality.selected = ShadowSettingsServer.get_directional_soft_shadow_filter_quality()

func _on_shadow_size_value_changed(value):
	ShadowSettingsServer.set_directional_shadow_atlas_size(int(value))
	ShadowSettingsServer.set_positional_shadow_atlas_size(int(value))

func _on_shadow_quality_item_selected(index):
	ShadowSettingsServer.set_directional_soft_shadow_filter_quality(index as RenderingServer.ShadowQuality)
	ShadowSettingsServer.set_positional_soft_shadow_filter_quality(index as RenderingServer.ShadowQuality)
```

**C#**
```csharp
public override void _Ready()
{
    GetNode<SpinBox>("ShadowSize").Value = ShadowSettingsServer.GetDirectionalShadowAtlasSize();
    GetNode<OptionButton>("ShadowQuality").Selected = (int)ShadowSettingsServer.GetDirectionalSoftShadowFilterQuality();
}

private void OnShadowQualityItemSelected(long index)
{
    ShadowSettingsServer.SetDirectionalSoftShadowFilterQuality((RenderingServer.ShadowQuality)index);
    ShadowSettingsServer.SetPositionalSoftShadowFilterQuality((RenderingServer.ShadowQuality)index);
    // Methods of the base class are called through Singleton.
    ShadowSettingsServer.Singleton.Save();
}
```
## Guides

- [Guide: Shadow-Settings](Shadow-Settings)
- [Guide: Settings-Servers](Settings-Servers)
- [Render Quality Settings](Render-Quality-Settings)
- [Viewport registry](Viewport-Registry)
