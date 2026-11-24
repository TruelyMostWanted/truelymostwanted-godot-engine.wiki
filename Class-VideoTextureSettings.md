# VideoTextureSettings

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [VideoTextureSettingsServer](Class-VideoTextureSettingsServer): texture filtering and Canvas2D.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [anisotropic_filtering_level](#anisotropic_filtering_level)<br>
&emsp;5.2\. [canvas_item_default_texture_filter](#canvas_item_default_texture_filter)<br>
&emsp;5.3\. [canvas_item_default_texture_repeat](#canvas_item_default_texture_repeat)<br>
&emsp;5.4\. [canvas_shadow_atlas_size](#canvas_shadow_atlas_size)<br>
&emsp;5.5\. [decal_filter](#decal_filter)<br>
&emsp;5.6\. [light_projector_filter](#light_projector_filter)<br>
&emsp;5.7\. [sdf_oversize](#sdf_oversize)<br>
&emsp;5.8\. [sdf_scale](#sdf_scale)<br>
&emsp;5.9\. [snap_2d_transforms_to_pixel](#snap_2d_transforms_to_pixel)<br>
&emsp;5.10\. [snap_2d_vertices_to_pixel](#snap_2d_vertices_to_pixel)<br>
&emsp;5.11\. [texture_mipmap_bias](#texture_mipmap_bias)
<!-- /toc -->

## Description

The data of the settings domain `"video_texture"`. [VideoTextureSettingsServer](Class-VideoTextureSettingsServer) keeps three copies of it (defaults, applied and pending values, see `SettingsServer.get_settings()`) and stores it in `user://settings/video_texture.ini`. Change the values through the methods of [VideoTextureSettingsServer](Class-VideoTextureSettingsServer) or `SettingsServer.set_value()`, not on the resource, so that they are validated and applied.

The setters store values as they are; [VideoTextureSettingsServer](Class-VideoTextureSettingsServer) clamps values out of range and replaces invalid enum values with the default, with a warning, when they are set or loaded. Values the current renderer ignores are stored too, so that the same file works with every renderer.

It can also be used as the project defaults of the domain: save a [VideoTextureSettings](Class-VideoTextureSettings) as a `.tres` file and name it in the project setting `settings/defaults/video_texture`.

**GDScript**
```gdscript
var applied: VideoTextureSettings = VideoTextureSettingsServer.get_applied_settings()
print("Anisotropy: ", applied.anisotropic_filtering_level, ", pixel snap: ", applied.snap_2d_transforms_to_pixel)
```

**C#**
```csharp
var applied = (VideoTextureSettings)VideoTextureSettingsServer.Singleton.GetAppliedSettings();
GD.Print("Anisotropy: ", applied.AnisotropicFilteringLevel, ", pixel snap: ", applied.Snap2DTransformsToPixel);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_texture_settings.hpp>
#include <godot_cpp/classes/video_texture_settings_server.hpp>

Ref<VideoTextureSettings> applied = VideoTextureSettingsServer::get_singleton()->get_applied_settings();
UtilityFunctions::print("Anisotropy: ", applied->get_anisotropic_filtering_level(), ", pixel snap: ", applied->is_snap_2d_transforms_to_pixel_enabled());
```

## Tutorials

- [Guide: Video-Texture-Settings](Video-Texture-Settings)
- [Guide: Settings-Servers](Settings-Servers)

## Properties

| Type | Name | Default |
|---|---|---|
| `int` (`Viewport.AnisotropicFiltering`) | [anisotropic_filtering_level](#anisotropic_filtering_level) | `2` |
| `int` (`Viewport.DefaultCanvasItemTextureFilter`) | [canvas_item_default_texture_filter](#canvas_item_default_texture_filter) | `1` |
| `int` (`Viewport.DefaultCanvasItemTextureRepeat`) | [canvas_item_default_texture_repeat](#canvas_item_default_texture_repeat) | `0` |
| `int` | [canvas_shadow_atlas_size](#canvas_shadow_atlas_size) | `2048` |
| `int` (`RenderingServer.DecalFilter`) | [decal_filter](#decal_filter) | `3` |
| `int` (`RenderingServer.LightProjectorFilter`) | [light_projector_filter](#light_projector_filter) | `3` |
| `int` (`Viewport.SDFOversize`) | [sdf_oversize](#sdf_oversize) | `1` |
| `int` (`Viewport.SDFScale`) | [sdf_scale](#sdf_scale) | `1` |
| `bool` | [snap_2d_transforms_to_pixel](#snap_2d_transforms_to_pixel) | `false` |
| `bool` | [snap_2d_vertices_to_pixel](#snap_2d_vertices_to_pixel) | `false` |
| `float` | [texture_mipmap_bias](#texture_mipmap_bias) | `0.0` |

## Methods

None besides the property accessors.

## Property Descriptions

### anisotropic_filtering_level
`int` **anisotropic_filtering_level** = `2`
- `void set_anisotropic_filtering_level(value: Viewport.AnisotropicFiltering)`
- `Viewport.AnisotropicFiltering get_anisotropic_filtering_level()`

The anisotropic filtering level of 3D textures that use mipmaps with anisotropic filtering, pushed to `Viewport.anisotropic_filtering_level`. Higher levels keep textures at grazing angles sharp (floors, roads) and cost GPU memory bandwidth. Works in every renderer; the Compatibility renderer needs the `GL_EXT_texture_filter_anisotropic` extension (available on most desktop GPUs and in most browsers).

### canvas_item_default_texture_filter
`int` **canvas_item_default_texture_filter** = `1`
- `void set_canvas_item_default_texture_filter(value: Viewport.DefaultCanvasItemTextureFilter)`
- `Viewport.DefaultCanvasItemTextureFilter get_canvas_item_default_texture_filter()`

The texture filter of canvas items (2D nodes and [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) nodes) whose `CanvasItem.texture_filter` is `CanvasItem.TEXTURE_FILTER_PARENT_NODE` up to the viewport, pushed to `Viewport.canvas_item_default_texture_filter`. `Viewport.DEFAULT_CANVAS_ITEM_TEXTURE_FILTER_NEAREST` keeps pixel art crisp. Works in every renderer.

### canvas_item_default_texture_repeat
`int` **canvas_item_default_texture_repeat** = `0`
- `void set_canvas_item_default_texture_repeat(value: Viewport.DefaultCanvasItemTextureRepeat)`
- `Viewport.DefaultCanvasItemTextureRepeat get_canvas_item_default_texture_repeat()`

The texture repeat mode of canvas items whose `CanvasItem.texture_repeat` is `CanvasItem.TEXTURE_REPEAT_PARENT_NODE` up to the viewport, pushed to `Viewport.canvas_item_default_texture_repeat`. Works in every renderer.

### canvas_shadow_atlas_size
`int` **canvas_shadow_atlas_size** = `2048`
- `void set_canvas_shadow_atlas_size(value: int)`
- `int get_canvas_shadow_atlas_size()`

The size in pixels of the texture that holds the shadows of [Light2D](https://docs.godotengine.org/en/stable/classes/class_light2d.html) nodes, pushed to `RenderingServer.canvas_set_shadow_texture_size()`. The renderer rounds it to the nearest power of two (and to the GPU's maximum texture size). Larger values give sharper 2D shadows and use more VRAM. Global, not per viewport. Valid range: `128` to `16384`. Works in every renderer.

### decal_filter
`int` **decal_filter** = `3`
- `void set_decal_filter(value: RenderingServer.DecalFilter)`
- `RenderingServer.DecalFilter get_decal_filter()`

The texture filter of [Decal](https://docs.godotengine.org/en/stable/classes/class_decal.html) textures, pushed to `RenderingServer.decals_set_filter()`. Global, not per viewport. Forward+ and Mobile only: the Compatibility renderer has no decals (stored, not pushed).

### light_projector_filter
`int` **light_projector_filter** = `3`
- `void set_light_projector_filter(value: RenderingServer.LightProjectorFilter)`
- `RenderingServer.LightProjectorFilter get_light_projector_filter()`

The texture filter of light projectors (the `Light3D.light_projector` textures), pushed to `RenderingServer.light_projectors_set_filter()`. Global, not per viewport. Forward+ and Mobile only: the Compatibility renderer ignores it (stored, not pushed).

### sdf_oversize
`int` **sdf_oversize** = `1`
- `void set_sdf_oversize(value: Viewport.SDFOversize)`
- `Viewport.SDFOversize get_sdf_oversize()`

How far the 2D signed distance field reaches beyond the viewport, pushed to `Viewport.sdf_oversize`. Larger values keep SDF effects (GPUParticles2D collision, `texture_sdf()` in shaders) correct at the screen edges and cost more GPU time. Works in every renderer.

### sdf_scale
`int` **sdf_scale** = `1`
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
