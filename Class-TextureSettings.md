# TextureSettings

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)

**Inherits:** [Settings](Class-Settings) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [TextureSettingsServer](Class-TextureSettingsServer): texture filtering and Canvas2D.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [anisotropic_filtering_level](#anisotropic_filtering_level)<br>
&emsp;3.2\. [canvas_item_default_texture_filter](#canvas_item_default_texture_filter)<br>
&emsp;3.3\. [canvas_item_default_texture_repeat](#canvas_item_default_texture_repeat)<br>
&emsp;3.4\. [canvas_shadow_atlas_size](#canvas_shadow_atlas_size)<br>
&emsp;3.5\. [decal_filter](#decal_filter)<br>
&emsp;3.6\. [light_projector_filter](#light_projector_filter)<br>
&emsp;3.7\. [sdf_oversize](#sdf_oversize)<br>
&emsp;3.8\. [sdf_scale](#sdf_scale)<br>
&emsp;3.9\. [snap_2d_transforms_to_pixel](#snap_2d_transforms_to_pixel)<br>
&emsp;3.10\. [snap_2d_vertices_to_pixel](#snap_2d_vertices_to_pixel)<br>
&emsp;3.11\. [texture_mipmap_bias](#texture_mipmap_bias)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

The data of the settings domain `"texture"`. [TextureSettingsServer](Class-TextureSettingsServer) keeps three copies of it (defaults, applied and pending values, see [`SettingsServer.get_settings()`](Class-SettingsServer#get_settings)) and stores it in `user://settings/texture.ini`. Change the values through the methods of [TextureSettingsServer](Class-TextureSettingsServer) or [`SettingsServer.set_value()`](Class-SettingsServer#set_value), not on the resource, so that they are validated and applied.

The setters store values as they are; [TextureSettingsServer](Class-TextureSettingsServer) clamps values out of range and replaces invalid enum values with the default, with a warning, when they are set or loaded. Values the current renderer ignores are stored too, so that the same file works with every renderer.

It can also be used as the project defaults of the domain: save a `TextureSettings` as a `.tres` file and name it in the project setting `settings/texture/defaults`.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `Viewport.AnisotropicFiltering` | [anisotropic_filtering_level](#anisotropic_filtering_level) | `2` |
| 0.1.0 | `Viewport.DefaultCanvasItemTextureFilter` | [canvas_item_default_texture_filter](#canvas_item_default_texture_filter) | `1` |
| 0.1.0 | `Viewport.DefaultCanvasItemTextureRepeat` | [canvas_item_default_texture_repeat](#canvas_item_default_texture_repeat) | `0` |
| 0.1.0 | `int` | [canvas_shadow_atlas_size](#canvas_shadow_atlas_size) | `2048` |
| 0.1.0 | `RenderingServer.DecalFilter` | [decal_filter](#decal_filter) | `3` |
| 0.1.0 | `RenderingServer.LightProjectorFilter` | [light_projector_filter](#light_projector_filter) | `3` |
| 0.1.0 | `Viewport.SDFOversize` | [sdf_oversize](#sdf_oversize) | `1` |
| 0.1.0 | `Viewport.SDFScale` | [sdf_scale](#sdf_scale) | `1` |
| 0.1.0 | `bool` | [snap_2d_transforms_to_pixel](#snap_2d_transforms_to_pixel) | `false` |
| 0.1.0 | `bool` | [snap_2d_vertices_to_pixel](#snap_2d_vertices_to_pixel) | `false` |
| 0.1.0 | `float` | [texture_mipmap_bias](#texture_mipmap_bias) | `0.0` |

## Property Descriptions

### anisotropic_filtering_level
`Viewport.AnisotropicFiltering` **anisotropic_filtering_level** = `2`
- `void set_anisotropic_filtering_level(value: Viewport.AnisotropicFiltering)`
- `Viewport.AnisotropicFiltering get_anisotropic_filtering_level()`

The anisotropic filtering level of 3D textures that use mipmaps with anisotropic filtering, pushed to `Viewport.anisotropic_filtering_level`. Higher levels keep textures at grazing angles sharp (floors, roads) and cost GPU memory bandwidth. Works in every renderer; the Compatibility renderer needs the `GL_EXT_texture_filter_anisotropic` extension (available on most desktop GPUs and in most browsers).

### canvas_item_default_texture_filter
`Viewport.DefaultCanvasItemTextureFilter` **canvas_item_default_texture_filter** = `1`
- `void set_canvas_item_default_texture_filter(value: Viewport.DefaultCanvasItemTextureFilter)`
- `Viewport.DefaultCanvasItemTextureFilter get_canvas_item_default_texture_filter()`

The texture filter of canvas items (2D nodes and [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)s) whose `CanvasItem.texture_filter` is `CanvasItem.TEXTURE_FILTER_PARENT_NODE` up to the viewport, pushed to `Viewport.canvas_item_default_texture_filter`. `Viewport.DEFAULT_CANVAS_ITEM_TEXTURE_FILTER_NEAREST` keeps pixel art crisp. Works in every renderer.

### canvas_item_default_texture_repeat
`Viewport.DefaultCanvasItemTextureRepeat` **canvas_item_default_texture_repeat** = `0`
- `void set_canvas_item_default_texture_repeat(value: Viewport.DefaultCanvasItemTextureRepeat)`
- `Viewport.DefaultCanvasItemTextureRepeat get_canvas_item_default_texture_repeat()`

The texture repeat mode of canvas items whose `CanvasItem.texture_repeat` is `CanvasItem.TEXTURE_REPEAT_PARENT_NODE` up to the viewport, pushed to `Viewport.canvas_item_default_texture_repeat`. Works in every renderer.

### canvas_shadow_atlas_size
`int` **canvas_shadow_atlas_size** = `2048`
- `void set_canvas_shadow_atlas_size(value: int)`
- `int get_canvas_shadow_atlas_size()`

The size in pixels of the texture that holds the shadows of [Light2D](https://docs.godotengine.org/en/stable/classes/class_light2d.html)s, pushed to `RenderingServer.canvas_set_shadow_texture_size()`. The renderer rounds it to the nearest power of two (and to the GPU's maximum texture size). Larger values give sharper 2D shadows and use more VRAM. Global, not per viewport. Valid range: `128` to `16384`. Works in every renderer.

### decal_filter
`RenderingServer.DecalFilter` **decal_filter** = `3`
- `void set_decal_filter(value: RenderingServer.DecalFilter)`
- `RenderingServer.DecalFilter get_decal_filter()`

The texture filter of [Decal](https://docs.godotengine.org/en/stable/classes/class_decal.html) textures, pushed to `RenderingServer.decals_set_filter()`. Global, not per viewport. Forward+ and Mobile only: the Compatibility renderer has no decals (stored, not pushed).

### light_projector_filter
`RenderingServer.LightProjectorFilter` **light_projector_filter** = `3`
- `void set_light_projector_filter(value: RenderingServer.LightProjectorFilter)`
- `RenderingServer.LightProjectorFilter get_light_projector_filter()`

The texture filter of light projectors (the `Light3D.light_projector` textures), pushed to `RenderingServer.light_projectors_set_filter()`. Global, not per viewport. Forward+ and Mobile only: the Compatibility renderer ignores it (stored, not pushed).

### sdf_oversize
`Viewport.SDFOversize` **sdf_oversize** = `1`
- `void set_sdf_oversize(value: Viewport.SDFOversize)`
- `Viewport.SDFOversize get_sdf_oversize()`

How far the 2D signed distance field reaches beyond the viewport, pushed to `Viewport.sdf_oversize`. Larger values keep SDF effects (GPUParticles2D collision, `texture_sdf()` in shaders) correct at the screen edges and cost more GPU time. Works in every renderer.

### sdf_scale
`Viewport.SDFScale` **sdf_scale** = `1`
- `void set_sdf_scale(value: Viewport.SDFScale)`
- `Viewport.SDFScale get_sdf_scale()`

The resolution of the 2D signed distance field relative to the viewport, pushed to `Viewport.sdf_scale`. `Viewport.SDF_SCALE_100_PERCENT` is the most precise and the slowest. Works in every renderer.

### snap_2d_transforms_to_pixel
`bool` **snap_2d_transforms_to_pixel** = `false`
- `void set_snap_2d_transforms_to_pixel(value: bool)`
- `bool is_snap_2d_transforms_to_pixel_enabled()`

If `true`, 2D nodes are drawn at whole pixel positions, pushed to `Viewport.snap_2d_transforms_to_pixel`. Avoids blurry or jittering pixel art; movement can look less smooth. Works in every renderer.

### snap_2d_vertices_to_pixel
`bool` **snap_2d_vertices_to_pixel** = `false`
- `void set_snap_2d_vertices_to_pixel(value: bool)`
- `bool is_snap_2d_vertices_to_pixel_enabled()`

If `true`, the vertices of 2D polygons and lines are snapped to whole pixels, pushed to `Viewport.snap_2d_vertices_to_pixel`. Works in every renderer.

### texture_mipmap_bias
`float` **texture_mipmap_bias** = `0.0`
- `void set_texture_mipmap_bias(value: float)`
- `float get_texture_mipmap_bias()`

The mipmap LOD bias of 3D textures, pushed to `Viewport.texture_mipmap_bias`. Negative values make textures sharper (and more prone to shimmering), positive values blurrier. Valid range: `-2.0` to `2.0`. Works in every renderer.

## Example

**GDScript**
```gdscript
var applied: TextureSettings = TextureSettingsServer.get_applied_settings()
print("Anisotropy: ", applied.anisotropic_filtering_level, ", pixel snap: ", applied.snap_2d_transforms_to_pixel)
```

**C#**
```csharp
var applied = (TextureSettings)TextureSettingsServer.Singleton.GetAppliedSettings();
GD.Print("Anisotropy: ", applied.AnisotropicFilteringLevel, ", pixel snap: ", applied.Snap2DTransformsToPixel);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/texture_settings.hpp>
#include <godot_cpp/classes/texture_settings_server.hpp>

Ref<TextureSettings> applied = TextureSettingsServer::get_singleton()->get_applied_settings();
UtilityFunctions::print("Anisotropy: ", applied->get_anisotropic_filtering_level(), ", pixel snap: ", applied->is_snap_2d_transforms_to_pixel_enabled());
```

## Guides

- [Guide: Texture-Settings](Texture-Settings)
- [Guide: Settings-Servers](Settings-Servers)
