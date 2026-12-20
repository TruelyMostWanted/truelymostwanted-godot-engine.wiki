# TextureSettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)

**Inherits:** [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for texture filtering (anisotropic filtering, mipmap bias, projector and decal filter) and Canvas2D (texture filter, pixel snap, SDF, 2D shadow atlas).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [anisotropic_filtering_level_changed(level: `Viewport.AnisotropicFiltering`)](#anisotropic_filtering_level_changedlevel-viewportanisotropicfiltering)<br>
&emsp;4.2\. [canvas_item_default_texture_filter_changed(filter: `Viewport.DefaultCanvasItemTextureFilter`)](#canvas_item_default_texture_filter_changedfilter-viewportdefaultcanvasitemtexturefilter)<br>
&emsp;4.3\. [canvas_item_default_texture_repeat_changed(repeat: `Viewport.DefaultCanvasItemTextureRepeat`)](#canvas_item_default_texture_repeat_changedrepeat-viewportdefaultcanvasitemtexturerepeat)<br>
&emsp;4.4\. [texture_mipmap_bias_changed(bias: `float`)](#texture_mipmap_bias_changedbias-float)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [viewport_target](#viewport_target)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_viewport](#add_viewport)<br>
&emsp;6.2\. [get_anisotropic_filtering_level](#get_anisotropic_filtering_level)<br>
&emsp;6.3\. [get_canvas_item_default_texture_filter](#get_canvas_item_default_texture_filter)<br>
&emsp;6.4\. [get_canvas_item_default_texture_repeat](#get_canvas_item_default_texture_repeat)<br>
&emsp;6.5\. [get_canvas_shadow_atlas_size](#get_canvas_shadow_atlas_size)<br>
&emsp;6.6\. [get_decal_filter](#get_decal_filter)<br>
&emsp;6.7\. [get_light_projector_filter](#get_light_projector_filter)<br>
&emsp;6.8\. [get_sdf_oversize](#get_sdf_oversize)<br>
&emsp;6.9\. [get_sdf_scale](#get_sdf_scale)<br>
&emsp;6.10\. [get_texture_mipmap_bias](#get_texture_mipmap_bias)<br>
&emsp;6.11\. [get_unsupported_setting_names](#get_unsupported_setting_names)<br>
&emsp;6.12\. [get_viewport_group](#get_viewport_group)<br>
&emsp;6.13\. [has_viewport](#has_viewport)<br>
&emsp;6.14\. [is_renderer_supported](#is_renderer_supported)<br>
&emsp;6.15\. [is_snap_2d_transforms_to_pixel_enabled](#is_snap_2d_transforms_to_pixel_enabled)<br>
&emsp;6.16\. [is_snap_2d_vertices_to_pixel_enabled](#is_snap_2d_vertices_to_pixel_enabled)<br>
&emsp;6.17\. [remove_viewport](#remove_viewport)<br>
&emsp;6.18\. [set_anisotropic_filtering_level](#set_anisotropic_filtering_level)<br>
&emsp;6.19\. [set_canvas_item_default_texture_filter](#set_canvas_item_default_texture_filter)<br>
&emsp;6.20\. [set_canvas_item_default_texture_repeat](#set_canvas_item_default_texture_repeat)<br>
&emsp;6.21\. [set_canvas_shadow_atlas_size](#set_canvas_shadow_atlas_size)<br>
&emsp;6.22\. [set_decal_filter](#set_decal_filter)<br>
&emsp;6.23\. [set_light_projector_filter](#set_light_projector_filter)<br>
&emsp;6.24\. [set_sdf_oversize](#set_sdf_oversize)<br>
&emsp;6.25\. [set_sdf_scale](#set_sdf_scale)<br>
&emsp;6.26\. [set_snap_2d_transforms_to_pixel](#set_snap_2d_transforms_to_pixel)<br>
&emsp;6.27\. [set_snap_2d_vertices_to_pixel](#set_snap_2d_vertices_to_pixel)<br>
&emsp;6.28\. [set_texture_mipmap_bias](#set_texture_mipmap_bias)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

`TextureSettingsServer` is the settings domain `"texture"`: it stores the texture filtering (`Viewport.anisotropic_filtering_level`, `Viewport.texture_mipmap_bias`, `RenderingServer.light_projectors_set_filter()`, `RenderingServer.decals_set_filter()`) and the Canvas2D options (`Viewport.canvas_item_default_texture_filter`, `Viewport.canvas_item_default_texture_repeat`, `Viewport.snap_2d_transforms_to_pixel`, `Viewport.snap_2d_vertices_to_pixel`, `Viewport.sdf_oversize`, `Viewport.sdf_scale`, `RenderingServer.canvas_set_shadow_texture_size()`) for the player. Every value takes effect at once. The settings resource is a [TextureSettings](Class-TextureSettings); the file is `user://settings/texture.ini` by default, in the format of `ProjectSettings.settings/general/default_format` (or of its domain group `settings/<domain>/`). If it does not exist yet, the file of the former domain name (`user://settings/video_texture.ini`) is read once at startup and written under the new name; the old file is kept.

When the game starts, the stored values are applied in `SettingsServer.APPLY_PHASE_SCENE`, after the root viewport exists and before the main scene is loaded. Values set earlier wait until then. The defaults are the project settings (`ProjectSettings.rendering/textures/default_filters/anisotropic_filtering_level`, `ProjectSettings.rendering/textures/default_filters/texture_mipmap_bias`, `ProjectSettings.rendering/textures/light_projectors/filter`, `ProjectSettings.rendering/textures/decals/filter`, `ProjectSettings.rendering/textures/canvas_textures/default_texture_filter`, `ProjectSettings.rendering/textures/canvas_textures/default_texture_repeat`, `ProjectSettings.rendering/2d/snap/snap_2d_transforms_to_pixel`, `ProjectSettings.rendering/2d/snap/snap_2d_vertices_to_pixel`, `ProjectSettings.rendering/2d/sdf/oversize`, `ProjectSettings.rendering/2d/sdf/scale`, `ProjectSettings.rendering/2d/shadow_atlas/size`), with their feature overrides such as `.mobile`.

**Further viewports:** the per-viewport values also go to the viewports added with `add_viewport()` and, by `viewport_target`, to every [Viewport](https://docs.godotengine.org/en/stable/classes/class_viewport.html) in the group `get_viewport_group()` (the default) or to every viewport in [ViewportServer](Class-ViewportServer), for example a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) that renders a pixel-art game at a low resolution.

**Renderers:** every value works in every renderer, except the light projector filter and the decal filter, which the Compatibility renderer (default in the Web export) ignores. [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported) returns `false` for them there and `get_unsupported_setting_names()` lists them, so that a settings menu can gray them out. Such values are still stored, but not pushed; a warning names them once.

Values out of range are clamped with a warning: `texture_mipmap_bias` `-2.0` to `2.0`, `canvas_shadow_atlas_size` `128` to `16384`. An enum value out of range is replaced by the default.

Texture streaming has its own domain, [TextureStreamingSettingsServer](Class-TextureStreamingSettingsServer), which exists only when the engine is built with the `texture_streaming` module.

**Note:** In C#, the static class `TextureSettingsServer` only has the methods of this class. The methods of [SettingsServer](Class-SettingsServer) are called through `TextureSettingsServer.Singleton`.

**Note:** A game that sets these properties on the root viewport itself overwrites the player's values until they are applied again. The domain is never applied to the editor itself.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/texture_settings_server.hpp>

TextureSettingsServer *texture = TextureSettingsServer::get_singleton();
texture->set_anisotropic_filtering_level(Viewport::ANISOTROPY_8X);
texture->set_snap_2d_transforms_to_pixel(true);
if (TextureSettingsServer::is_renderer_supported("decal_filter")) {
	texture->set_decal_filter(RenderingServer::DECAL_FILTER_LINEAR);
}
```

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `SettingsServer.ViewportTargetMode` | [viewport_target](#viewport_target) |  |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [add_viewport](#add_viewport)(viewport: `Viewport`) |
| 0.1.0 | `Viewport.AnisotropicFiltering` | [get_anisotropic_filtering_level](#get_anisotropic_filtering_level)() const |
| 0.1.0 | `Viewport.DefaultCanvasItemTextureFilter` | [get_canvas_item_default_texture_filter](#get_canvas_item_default_texture_filter)() const |
| 0.1.0 | `Viewport.DefaultCanvasItemTextureRepeat` | [get_canvas_item_default_texture_repeat](#get_canvas_item_default_texture_repeat)() const |
| 0.1.0 | `int` | [get_canvas_shadow_atlas_size](#get_canvas_shadow_atlas_size)() const |
| 0.1.0 | `RenderingServer.DecalFilter` | [get_decal_filter](#get_decal_filter)() const |
| 0.1.0 | `RenderingServer.LightProjectorFilter` | [get_light_projector_filter](#get_light_projector_filter)() const |
| 0.1.0 | `Viewport.SDFOversize` | [get_sdf_oversize](#get_sdf_oversize)() const |
| 0.1.0 | `Viewport.SDFScale` | [get_sdf_scale](#get_sdf_scale)() const |
| 0.1.0 | `float` | [get_texture_mipmap_bias](#get_texture_mipmap_bias)() const |
| 0.1.0 | `PackedStringArray` | [get_unsupported_setting_names](#get_unsupported_setting_names)() const |
| 0.1.0 | `StringName` | [get_viewport_group](#get_viewport_group)() static |
| 0.1.0 | `bool` | [has_viewport](#has_viewport)(viewport: `Viewport`) const |
| 0.1.0 | `bool` | [is_renderer_supported](#is_renderer_supported)(name: `StringName`) static |
| 0.1.0 | `bool` | [is_snap_2d_transforms_to_pixel_enabled](#is_snap_2d_transforms_to_pixel_enabled)() const |
| 0.1.0 | `bool` | [is_snap_2d_vertices_to_pixel_enabled](#is_snap_2d_vertices_to_pixel_enabled)() const |
| 0.1.0 | `void` | [remove_viewport](#remove_viewport)(viewport: `Viewport`) |
| 0.1.0 | `void` | [set_anisotropic_filtering_level](#set_anisotropic_filtering_level)(level: `Viewport.AnisotropicFiltering`) |
| 0.1.0 | `void` | [set_canvas_item_default_texture_filter](#set_canvas_item_default_texture_filter)(filter: `Viewport.DefaultCanvasItemTextureFilter`) |
| 0.1.0 | `void` | [set_canvas_item_default_texture_repeat](#set_canvas_item_default_texture_repeat)(repeat: `Viewport.DefaultCanvasItemTextureRepeat`) |
| 0.1.0 | `void` | [set_canvas_shadow_atlas_size](#set_canvas_shadow_atlas_size)(size: `int`) |
| 0.1.0 | `void` | [set_decal_filter](#set_decal_filter)(filter: `RenderingServer.DecalFilter`) |
| 0.1.0 | `void` | [set_light_projector_filter](#set_light_projector_filter)(filter: `RenderingServer.LightProjectorFilter`) |
| 0.1.0 | `void` | [set_sdf_oversize](#set_sdf_oversize)(oversize: `Viewport.SDFOversize`) |
| 0.1.0 | `void` | [set_sdf_scale](#set_sdf_scale)(scale: `Viewport.SDFScale`) |
| 0.1.0 | `void` | [set_snap_2d_transforms_to_pixel](#set_snap_2d_transforms_to_pixel)(enabled: `bool`) |
| 0.1.0 | `void` | [set_snap_2d_vertices_to_pixel](#set_snap_2d_vertices_to_pixel)(enabled: `bool`) |
| 0.1.0 | `void` | [set_texture_mipmap_bias](#set_texture_mipmap_bias)(bias: `float`) |

## Signals

### anisotropic_filtering_level_changed(level: `Viewport.AnisotropicFiltering`)

Emitted once when a changed [`TextureSettings.anisotropic_filtering_level`](Class-TextureSettings#anisotropic_filtering_level) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it for a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) that renders the game.

### canvas_item_default_texture_filter_changed(filter: `Viewport.DefaultCanvasItemTextureFilter`)

Emitted once when a changed [`TextureSettings.canvas_item_default_texture_filter`](Class-TextureSettings#canvas_item_default_texture_filter) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it for a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) with 2D content.

### canvas_item_default_texture_repeat_changed(repeat: `Viewport.DefaultCanvasItemTextureRepeat`)

Emitted once when a changed [`TextureSettings.canvas_item_default_texture_repeat`](Class-TextureSettings#canvas_item_default_texture_repeat) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### texture_mipmap_bias_changed(bias: `float`)

Emitted once when a changed [`TextureSettings.texture_mipmap_bias`](Class-TextureSettings#texture_mipmap_bias) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

## Property Descriptions

### viewport_target
`SettingsServer.ViewportTargetMode` **viewport_target**
- `void set_viewport_target(value: SettingsServer.ViewportTargetMode)`
- `SettingsServer.ViewportTargetMode get_viewport_target()`

Which viewports get the per-viewport values besides the root viewport and the viewports added with `add_viewport()`: `SettingsServer.VIEWPORT_TARGET_GROUP` (the default) the viewports in the group `get_viewport_group()`, `SettingsServer.VIEWPORT_TARGET_ALL_VIEWPORTS` every viewport in [ViewportServer](Class-ViewportServer), `SettingsServer.VIEWPORT_TARGET_ROOT_ONLY` no others. Viewports that enter the tree later get the values if they are targets.

When the target changes, the viewports that are targets now get the current values at once; viewports that stop being targets keep the values they have. This is a choice of the game, not a player setting: it is not stored in the settings file. Set it in an autoload, for example. In the editor, `SettingsServer.VIEWPORT_TARGET_ALL_VIEWPORTS` also reaches the editor's own viewports.

## Method Descriptions

### add_viewport
`void` **add_viewport**(viewport: `Viewport`)

Adds a further viewport (for example a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) that renders the game world) that gets the per-viewport values at once and every later change, like the root viewport. The light projector filter, decal filter and canvas shadow atlas size are global, not per viewport. A freed viewport is dropped on its own. See also `get_viewport_group()`.

### get_anisotropic_filtering_level
`Viewport.AnisotropicFiltering` **get_anisotropic_filtering_level**() const

Returns the pending anisotropic filtering level. See [`TextureSettings.anisotropic_filtering_level`](Class-TextureSettings#anisotropic_filtering_level).

### get_canvas_item_default_texture_filter
`Viewport.DefaultCanvasItemTextureFilter` **get_canvas_item_default_texture_filter**() const

Returns the pending default canvas item texture filter. See [`TextureSettings.canvas_item_default_texture_filter`](Class-TextureSettings#canvas_item_default_texture_filter).

### get_canvas_item_default_texture_repeat
`Viewport.DefaultCanvasItemTextureRepeat` **get_canvas_item_default_texture_repeat**() const

Returns the pending default canvas item texture repeat mode. See [`TextureSettings.canvas_item_default_texture_repeat`](Class-TextureSettings#canvas_item_default_texture_repeat).

### get_canvas_shadow_atlas_size
`int` **get_canvas_shadow_atlas_size**() const

Returns the pending canvas shadow atlas size. See [`TextureSettings.canvas_shadow_atlas_size`](Class-TextureSettings#canvas_shadow_atlas_size).

### get_decal_filter
`RenderingServer.DecalFilter` **get_decal_filter**() const

Returns the pending decal filter. See [`TextureSettings.decal_filter`](Class-TextureSettings#decal_filter).

### get_light_projector_filter
`RenderingServer.LightProjectorFilter` **get_light_projector_filter**() const

Returns the pending light projector filter. See [`TextureSettings.light_projector_filter`](Class-TextureSettings#light_projector_filter).

### get_sdf_oversize
`Viewport.SDFOversize` **get_sdf_oversize**() const

Returns the pending SDF oversize. See [`TextureSettings.sdf_oversize`](Class-TextureSettings#sdf_oversize).

### get_sdf_scale
`Viewport.SDFScale` **get_sdf_scale**() const

Returns the pending SDF scale. See [`TextureSettings.sdf_scale`](Class-TextureSettings#sdf_scale).

### get_texture_mipmap_bias
`float` **get_texture_mipmap_bias**() const

Returns the pending texture mipmap bias. See [`TextureSettings.texture_mipmap_bias`](Class-TextureSettings#texture_mipmap_bias).

### get_unsupported_setting_names
`PackedStringArray` **get_unsupported_setting_names**() const

Returns the names of the values the current renderer ignores, for example to gray out their options in a settings menu. See [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported).

### get_viewport_group
`StringName` **get_viewport_group**() static

Returns the group `&"texture_settings"`. With `viewport_target` `SettingsServer.VIEWPORT_TARGET_GROUP` (the default), every [Viewport](https://docs.godotengine.org/en/stable/classes/class_viewport.html) in this group gets the per-viewport values when it enters the tree and every later change while it is in the tree, without `add_viewport()`.

### has_viewport
`bool` **has_viewport**(viewport: `Viewport`) const

Returns `true` if `viewport` was added with `add_viewport()`.

### is_renderer_supported
`bool` **is_renderer_supported**(name: `StringName`) static

Returns `true` if the current renderer uses the value `name`. Only `"light_projector_filter"` and `"decal_filter"` are unsupported, in the Compatibility renderer. Unlike [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported), it does not check that the domain has the value.

### is_snap_2d_transforms_to_pixel_enabled
`bool` **is_snap_2d_transforms_to_pixel_enabled**() const

Returns the pending snapping of 2D transforms to pixels. See [`TextureSettings.snap_2d_transforms_to_pixel`](Class-TextureSettings#snap_2d_transforms_to_pixel).

### is_snap_2d_vertices_to_pixel_enabled
`bool` **is_snap_2d_vertices_to_pixel_enabled**() const

Returns the pending snapping of 2D vertices to pixels. See [`TextureSettings.snap_2d_vertices_to_pixel`](Class-TextureSettings#snap_2d_vertices_to_pixel).

### remove_viewport
`void` **remove_viewport**(viewport: `Viewport`)

Removes a viewport added with `add_viewport()`. It keeps its current values.

### set_anisotropic_filtering_level
`void` **set_anisotropic_filtering_level**(level: `Viewport.AnisotropicFiltering`)

Sets the anisotropic filtering level (setting `"anisotropic_filtering_level"`). See [`TextureSettings.anisotropic_filtering_level`](Class-TextureSettings#anisotropic_filtering_level).

### set_canvas_item_default_texture_filter
`void` **set_canvas_item_default_texture_filter**(filter: `Viewport.DefaultCanvasItemTextureFilter`)

Sets the default canvas item texture filter (setting `"canvas_item_default_texture_filter"`). See [`TextureSettings.canvas_item_default_texture_filter`](Class-TextureSettings#canvas_item_default_texture_filter).

### set_canvas_item_default_texture_repeat
`void` **set_canvas_item_default_texture_repeat**(repeat: `Viewport.DefaultCanvasItemTextureRepeat`)

Sets the default canvas item texture repeat mode (setting `"canvas_item_default_texture_repeat"`). See [`TextureSettings.canvas_item_default_texture_repeat`](Class-TextureSettings#canvas_item_default_texture_repeat).

### set_canvas_shadow_atlas_size
`void` **set_canvas_shadow_atlas_size**(size: `int`)

Sets the canvas shadow atlas size (setting `"canvas_shadow_atlas_size"`). See [`TextureSettings.canvas_shadow_atlas_size`](Class-TextureSettings#canvas_shadow_atlas_size).

### set_decal_filter
`void` **set_decal_filter**(filter: `RenderingServer.DecalFilter`)

Sets the decal filter (setting `"decal_filter"`). See [`TextureSettings.decal_filter`](Class-TextureSettings#decal_filter).

### set_light_projector_filter
`void` **set_light_projector_filter**(filter: `RenderingServer.LightProjectorFilter`)

Sets the light projector filter (setting `"light_projector_filter"`). See [`TextureSettings.light_projector_filter`](Class-TextureSettings#light_projector_filter).

### set_sdf_oversize
`void` **set_sdf_oversize**(oversize: `Viewport.SDFOversize`)

Sets the SDF oversize (setting `"sdf_oversize"`). See [`TextureSettings.sdf_oversize`](Class-TextureSettings#sdf_oversize).

### set_sdf_scale
`void` **set_sdf_scale**(scale: `Viewport.SDFScale`)

Sets the SDF scale (setting `"sdf_scale"`). See [`TextureSettings.sdf_scale`](Class-TextureSettings#sdf_scale).

### set_snap_2d_transforms_to_pixel
`void` **set_snap_2d_transforms_to_pixel**(enabled: `bool`)

Sets the snapping of 2D transforms to pixels (setting `"snap_2d_transforms_to_pixel"`). See [`TextureSettings.snap_2d_transforms_to_pixel`](Class-TextureSettings#snap_2d_transforms_to_pixel).

### set_snap_2d_vertices_to_pixel
`void` **set_snap_2d_vertices_to_pixel**(enabled: `bool`)

Sets the snapping of 2D vertices to pixels (setting `"snap_2d_vertices_to_pixel"`). See [`TextureSettings.snap_2d_vertices_to_pixel`](Class-TextureSettings#snap_2d_vertices_to_pixel).

### set_texture_mipmap_bias
`void` **set_texture_mipmap_bias**(bias: `float`)

Sets the texture mipmap bias (setting `"texture_mipmap_bias"`). See [`TextureSettings.texture_mipmap_bias`](Class-TextureSettings#texture_mipmap_bias).

## Example

**GDScript**
```gdscript
func _ready():
	$Anisotropy.selected = TextureSettingsServer.get_anisotropic_filtering_level()
	$PixelSnap.button_pressed = TextureSettingsServer.is_snap_2d_transforms_to_pixel_enabled()
	$DecalFilter.disabled = not TextureSettingsServer.is_value_supported(&"decal_filter")

func _on_anisotropy_item_selected(index):
	TextureSettingsServer.set_anisotropic_filtering_level(index as Viewport.AnisotropicFiltering)

func _on_pixel_snap_toggled(toggled_on):
	TextureSettingsServer.set_snap_2d_transforms_to_pixel(toggled_on)
```

**C#**
```csharp
public override void _Ready()
{
    GetNode<OptionButton>("Anisotropy").Selected = (int)TextureSettingsServer.GetAnisotropicFilteringLevel();
    GetNode<CheckBox>("PixelSnap").ButtonPressed = TextureSettingsServer.IsSnap2DTransformsToPixelEnabled();
    // Methods of the base class are called through Singleton.
    GetNode<OptionButton>("DecalFilter").Disabled = !TextureSettingsServer.Singleton.IsValueSupported("decal_filter");
}

private void OnAnisotropyItemSelected(long index)
{
    TextureSettingsServer.SetAnisotropicFilteringLevel((Viewport.AnisotropicFiltering)index);
}
```

## Guides

- [Guide: Texture-Settings](Texture-Settings)
- [Guide: Settings-Servers](Settings-Servers)
- [Render Quality Settings](Render-Quality-Settings)
- [Viewport registry](Viewport-Registry)
