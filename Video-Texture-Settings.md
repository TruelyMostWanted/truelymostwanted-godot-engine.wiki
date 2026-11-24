# Video texture settings

Two domains: `VideoTextureSettingsServer` (domain `video_texture`) covers texture filtering (anisotropic filtering, mipmap bias, light projector and decal filter) and Canvas2D (default texture filter and repeat, pixel snapping, 2D SDF, 2D shadow atlas). `VideoTextureStreamingSettingsServer` (domain `video_texture_streaming`) covers texture streaming (on or off, VRAM budget, mip levels). They apply to the root viewport and `RenderingServer` in `APPLY_PHASE_SCENE`.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Values](#values)<br>
3\. [Methods worth knowing](#methods-worth-knowing)<br>
4\. [Signals](#signals)<br>
5\. [Storage](#storage)<br>
6\. [Notes](#notes)<br>
7\. [UI binding](#ui-binding)
<!-- /toc -->

## Quick start

Read, change, apply and save through the server. In C#, the methods of `SettingsServer` go through `Singleton`.

**GDScript**
```gdscript
VideoTextureSettingsServer.apply_mode = SettingsServer.APPLY_MODE_MANUAL  # optional, default applies at once
print(VideoTextureSettingsServer.get_anisotropic_filtering_level())        # read
VideoTextureSettingsServer.set_anisotropic_filtering_level(Viewport.ANISOTROPY_8X)  # change (pending)
VideoTextureSettingsServer.set_snap_2d_transforms_to_pixel(true)
VideoTextureSettingsServer.apply()
VideoTextureSettingsServer.save()
if Engine.has_singleton("VideoTextureStreamingSettingsServer"):             # module may be missing (Web)
	VideoTextureStreamingSettingsServer.set_memory_budget_mb(1024)
```

**C#**
```csharp
VideoTextureSettingsServer.Singleton.ApplyMode = SettingsServer.ApplyModeEnum.Manual;
GD.Print(VideoTextureSettingsServer.GetAnisotropicFilteringLevel());
VideoTextureSettingsServer.SetAnisotropicFilteringLevel(Viewport.AnisotropicFiltering.Anisotropy8X);
VideoTextureSettingsServer.SetSnap2DTransformsToPixel(true);
VideoTextureSettingsServer.Singleton.Apply();
VideoTextureSettingsServer.Singleton.Save();
if (Engine.HasSingleton("VideoTextureStreamingSettingsServer"))
{
    Engine.GetSingleton("VideoTextureStreamingSettingsServer").Call("set_memory_budget_mb", 1024);
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_texture_settings_server.hpp>
using namespace godot;

VideoTextureSettingsServer *texture = VideoTextureSettingsServer::get_singleton();
texture->set_apply_mode(SettingsServer::APPLY_MODE_MANUAL);
texture->set_anisotropic_filtering_level(Viewport::ANISOTROPY_8X);
texture->set_snap_2d_transforms_to_pixel(true);
texture->apply();
texture->save();
```

## Values

`VideoTextureSettings` (first block) and `VideoTextureStreamingSettings` (second block). Defaults are the matching project settings; `get_unsupported_setting_names()` lists what the running renderer ignores.

| Name | Type | Default | Applied to | Restart | Unsupported on |
|---|---|---|---|---|---|
| `anisotropic_filtering_level` | `Viewport.AnisotropicFiltering` | `2` (4x) | `Viewport.anisotropic_filtering_level` | no | Web needs `GL_EXT_texture_filter_anisotropic` |
| `texture_mipmap_bias` | `float`, -2 to 2 | `0.0` | `Viewport.texture_mipmap_bias` | no | - |
| `canvas_item_default_texture_filter` | `Viewport.DefaultCanvasItemTextureFilter` | `1` (linear) | `Viewport.canvas_item_default_texture_filter` | no | - |
| `canvas_item_default_texture_repeat` | `Viewport.DefaultCanvasItemTextureRepeat` | `0` (disabled) | `Viewport.canvas_item_default_texture_repeat` | no | - |
| `snap_2d_transforms_to_pixel`, `snap_2d_vertices_to_pixel` | `bool` | `false` | `Viewport.snap_2d_*_to_pixel` | no | - |
| `sdf_oversize`, `sdf_scale` | `Viewport` enums | `1`, `1` | `Viewport.sdf_oversize`, `sdf_scale` | no | - |
| `canvas_shadow_atlas_size` | `int`, 128 to 16384 (rounded to a power of two) | `2048` | `RenderingServer.canvas_set_shadow_texture_size()` | no | - |
| `decal_filter` | `RenderingServer.DecalFilter` | project setting | `RenderingServer.decals_set_filter()` (global) | no | Compatibility, Web (stored only) |
| `light_projector_filter` | `RenderingServer.LightProjectorFilter` | project setting | `RenderingServer.light_projectors_set_filter()` (global) | no | Compatibility, Web (stored only) |
| `enabled` (streaming) | `bool` | `false` | `rendering/textures/streaming/enabled`, read when the renderer starts | **yes** | Compatibility; Web (module missing) |
| `memory_budget_enabled` (streaming) | `bool` | `false` | `rendering/textures/streaming/memory_budget_enabled`, read at start | **yes** | Compatibility; Web |
| `memory_budget_mb` (streaming) | `int`, 0 to 65535 | `512` | `TextureStreaming.memory_budget_mb_override` | no | Compatibility; Web |
| `min_lod`, `max_lod` (streaming) | `int`, 0 to 13 | `0`, `3` | `TextureStreaming.min_lod_override`, `max_lod_override` | no | Compatibility; Web |


## Methods worth knowing

| Method | Use |
|---|---|
| `get/set_anisotropic_filtering_level()`, `get/set_texture_mipmap_bias()` | 3D texture filtering |
| `get/set_canvas_item_default_texture_filter()`, `..._repeat()`, `is/set_snap_2d_*_to_pixel()` | Canvas2D |
| `get/set_sdf_scale()`, `get/set_sdf_oversize()`, `get/set_canvas_shadow_atlas_size()` | 2D SDF and shadow atlas |
| `get/set_decal_filter()`, `get/set_light_projector_filter()` | global filters |
| `get_unsupported_setting_names()`, `is_renderer_supported(name)` | gray out what the renderer ignores |
| Streaming: `is/set_enabled()`, `get/set_memory_budget_mb()`, `get/set_min_lod()`, `get/set_max_lod()`, `get_memory_budget_bytes_used()` | streaming server; `is_renderer_supported()` takes no argument |
| `add_viewport(viewport)`, `remove_viewport()`, `has_viewport()` | give extra viewports (a `SubViewport` for the game world) the per-viewport values; the root and every viewport in `get_viewport_group()` get them automatically |
| `is_value_supported(name)`, `apply()`, `revert()`, `reset_to_defaults()`, `reset_value()`, `save()` | from `SettingsServer`; in C# through `Singleton` |


## Signals

The signals of `SettingsServer`; the domain adds none.

| Signal | When it fires | Typical use |
|---|---|---|
| `value_changed(name, value)` | a pending value changed (in manual mode before it is applied) | update the control of that value |
| `applied(names)` | values were pushed to the engine, also when a canceled confirmation restores the old ones | refresh dependent UI |
| `reset()` | after `reset_to_defaults()` | reload all controls |
| `loaded()` | `load()` finished, also without a file | fill the menu at startup |
| `saved()` | `save()` wrote the file | show a "saved" hint |
| `read_from_engine_finished()` | `read_from_engine()` finished | resync the menu with the engine |
| `restart_required(names)` | a restart-flagged value differs from the one the engine started with | show a restart hint |
| `confirmation_requested(timeout_sec)`, `confirmation_finished(kept)` | `apply_with_confirmation()` started or ended | countdown dialog with keep and revert |


## Storage

| | `video_texture` | `video_texture_streaming` |
|---|---|---|
| File | `user://settings/video_texture.ini` | `user://settings/video_texture_streaming.ini` |
| Format | one record: INI (default), JSON, XML or TOML, never CSV | same |
| Project defaults | `rendering/textures/default_filters/*`, `rendering/textures/light_projectors/filter`, `rendering/textures/decals/filter`, `rendering/textures/canvas_textures/*`, `rendering/2d/snap/*`, `rendering/2d/sdf/*`, `rendering/2d/shadow_atlas/size`; `settings/defaults/video_texture` replaces them | `rendering/textures/streaming/*`; `settings/defaults/video_texture_streaming` replaces them |

Order of precedence: player's file > project settings; there are no command-line options.

<!-- storage: per-domain path pending #15 -->

Other project settings: `settings/storage/format` (INI by default), `settings/storage/autosave` (default `true`, saves at the end of the frame after a change). All settings of the base: [Settings-Servers](Settings-Servers#project-settings).

## Notes

- Turning streaming or the memory budget on or off is written to the project settings before the renderers start, so it takes effect at the next start: `restart_required` fires and `get_restart_required_names()` lists it. The budget and the mip levels take effect at once.
- Out-of-range values are clamped with a warning; invalid enum values fall back to the default. A game that sets these properties on the root viewport itself overwrites the player's values until they are applied again.
- Platforms: all values work on every platform except those in the table above. Streaming needs Forward+ or Mobile (Mobile with Vulkan on Android, Metal on iOS) and is missing from the Web export; the other values work in the single-threaded Web export.
- Not covered: per-material or per-texture settings.

## UI binding

Quality option buttons and a pixel-art check box call the typed setters. Menus with Apply and Cancel, confirmation dialogs and option lists: [Settings-Servers](Settings-Servers#apply-modes-and-the-options-menu).

Classes: [VideoTextureSettingsServer](Class-VideoTextureSettingsServer), [VideoTextureSettings](Class-VideoTextureSettings), [VideoTextureStreamingSettingsServer](Class-VideoTextureStreamingSettingsServer), [VideoTextureStreamingSettings](Class-VideoTextureStreamingSettings), [SettingsServer](Class-SettingsServer). See also [Video-Quality-Settings](Video-Quality-Settings).
Issue: #22
