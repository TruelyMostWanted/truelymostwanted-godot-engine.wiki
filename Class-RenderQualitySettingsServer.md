# RenderQualitySettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)

**Inherits:** [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for 3D scaling (FSR), mesh LOD, anti-aliasing, variable rate shading and occlusion culling.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [fsr_sharpness_changed(sharpness: `float`)](#fsr_sharpness_changedsharpness-float)<br>
&emsp;4.2\. [mesh_lod_threshold_changed(threshold: `float`)](#mesh_lod_threshold_changedthreshold-float)<br>
&emsp;4.3\. [msaa_2d_changed(msaa: `Viewport.MSAA`)](#msaa_2d_changedmsaa-viewportmsaa)<br>
&emsp;4.4\. [msaa_3d_changed(msaa: `Viewport.MSAA`)](#msaa_3d_changedmsaa-viewportmsaa)<br>
&emsp;4.5\. [scaling_3d_mode_changed(mode: `Viewport.Scaling3DMode`)](#scaling_3d_mode_changedmode-viewportscaling3dmode)<br>
&emsp;4.6\. [scaling_3d_scale_changed(scale: `float`)](#scaling_3d_scale_changedscale-float)<br>
&emsp;4.7\. [screen_space_aa_changed(mode: `Viewport.ScreenSpaceAA`)](#screen_space_aa_changedmode-viewportscreenspaceaa)<br>
&emsp;4.8\. [use_debanding_changed(enabled: `bool`)](#use_debanding_changedenabled-bool)<br>
&emsp;4.9\. [use_taa_changed(enabled: `bool`)](#use_taa_changedenabled-bool)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [viewport_target](#viewport_target)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_viewport](#add_viewport)<br>
&emsp;6.2\. [get_fsr_sharpness](#get_fsr_sharpness)<br>
&emsp;6.3\. [get_mesh_lod_threshold](#get_mesh_lod_threshold)<br>
&emsp;6.4\. [get_msaa_2d](#get_msaa_2d)<br>
&emsp;6.5\. [get_msaa_3d](#get_msaa_3d)<br>
&emsp;6.6\. [get_occlusion_culling_build_quality](#get_occlusion_culling_build_quality)<br>
&emsp;6.7\. [get_occlusion_rays_per_thread](#get_occlusion_rays_per_thread)<br>
&emsp;6.8\. [get_scaling_3d_mode](#get_scaling_3d_mode)<br>
&emsp;6.9\. [get_scaling_3d_scale](#get_scaling_3d_scale)<br>
&emsp;6.10\. [get_screen_space_aa](#get_screen_space_aa)<br>
&emsp;6.11\. [get_unsupported_setting_names](#get_unsupported_setting_names)<br>
&emsp;6.12\. [get_viewport_group](#get_viewport_group)<br>
&emsp;6.13\. [get_vrs_mode](#get_vrs_mode)<br>
&emsp;6.14\. [has_viewport](#has_viewport)<br>
&emsp;6.15\. [is_renderer_supported](#is_renderer_supported)<br>
&emsp;6.16\. [is_scaling_3d_mode_supported](#is_scaling_3d_mode_supported)<br>
&emsp;6.17\. [is_using_debanding](#is_using_debanding)<br>
&emsp;6.18\. [is_using_occlusion_culling](#is_using_occlusion_culling)<br>
&emsp;6.19\. [is_using_taa](#is_using_taa)<br>
&emsp;6.20\. [remove_viewport](#remove_viewport)<br>
&emsp;6.21\. [set_fsr_sharpness](#set_fsr_sharpness)<br>
&emsp;6.22\. [set_mesh_lod_threshold](#set_mesh_lod_threshold)<br>
&emsp;6.23\. [set_msaa_2d](#set_msaa_2d)<br>
&emsp;6.24\. [set_msaa_3d](#set_msaa_3d)<br>
&emsp;6.25\. [set_occlusion_culling_build_quality](#set_occlusion_culling_build_quality)<br>
&emsp;6.26\. [set_occlusion_rays_per_thread](#set_occlusion_rays_per_thread)<br>
&emsp;6.27\. [set_scaling_3d_mode](#set_scaling_3d_mode)<br>
&emsp;6.28\. [set_scaling_3d_scale](#set_scaling_3d_scale)<br>
&emsp;6.29\. [set_screen_space_aa](#set_screen_space_aa)<br>
&emsp;6.30\. [set_use_debanding](#set_use_debanding)<br>
&emsp;6.31\. [set_use_occlusion_culling](#set_use_occlusion_culling)<br>
&emsp;6.32\. [set_use_taa](#set_use_taa)<br>
&emsp;6.33\. [set_vrs_mode](#set_vrs_mode)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description


`RenderQualitySettingsServer` is the settings domain `"render_quality"`: it stores the 3D scaling (`Viewport.scaling_3d_mode`, `Viewport.scaling_3d_scale`, `Viewport.fsr_sharpness`), the mesh LOD threshold (`Viewport.mesh_lod_threshold`), the anti-aliasing (`Viewport.msaa_2d`, `Viewport.msaa_3d`, `Viewport.screen_space_aa`, `Viewport.use_taa`, `Viewport.use_debanding`), variable rate shading (`Viewport.vrs_mode`) and occlusion culling (`Viewport.use_occlusion_culling`, `RenderingServer.viewport_set_occlusion_rays_per_thread()`, `RenderingServer.viewport_set_occlusion_culling_build_quality()`) for the player. Every value takes effect at once on the root viewport. The settings resource is a [RenderQualitySettings](Class-RenderQualitySettings); the file is `user://settings/render_quality.ini` by default, in the format of `ProjectSettings.settings/general/default_format` (or of its domain group `settings/<domain>/`). If it does not exist yet, the file of the former domain name (`user://settings/video_quality.ini`) is read once at startup and written under the new name; the old file is kept.

When the game starts, the stored values are applied in `SettingsServer.APPLY_PHASE_SCENE`, after the root viewport exists and before the main scene is loaded. Values set earlier wait until then. The defaults are the project settings (`ProjectSettings.rendering/scaling_3d/mode`, `ProjectSettings.rendering/anti_aliasing/quality/msaa_3d`, `ProjectSettings.rendering/mesh_lod/lod_change/threshold_pixels`, `ProjectSettings.rendering/vrs/mode`, `ProjectSettings.rendering/occlusion_culling/use_occlusion_culling` and the others), with their feature overrides such as `.mobile`.

**Further viewports:** the per-viewport values also go to the viewports added with `add_viewport()` and, by `viewport_target`, to every [Viewport](https://docs.godotengine.org/en/stable/classes/class_viewport.html) in the group `get_viewport_group()` (the default) or to every viewport in [ViewportServer](Class-ViewportServer), for example a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) that renders the 3D world of a pixel-art game.

**Renderers:** the Compatibility renderer (default in the Web export) only scales with Bilinear or Nearest and has no FSR, FXAA/SMAA, TAA, debanding or variable rate shading. The Mobile renderer has no FSR and no TAA. Variable rate shading needs GPU support, MetalFX needs Metal (macOS, iOS), occlusion culling needs the `raycast` module. [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported) returns `false` for such values and `get_unsupported_setting_names()` lists them, so that a settings menu can gray them out. Such values are still stored, but not pushed; a warning names them once. A 3D scaling mode the renderer can't use is stored, and bilinear scaling is used.

Values out of range are clamped with a warning: `scaling_3d_scale` `0.1` to `2.0`, `fsr_sharpness` `0` to `2`, `mesh_lod_threshold` `0` to `1024`, `occlusion_rays_per_thread` `1` to `2048`. An enum value out of range is replaced by the default.

**Note:** In C#, the static class `RenderQualitySettingsServer` only has the methods of this class. The methods of [SettingsServer](Class-SettingsServer) are called through `RenderQualitySettingsServer.Singleton`.

**Note:** A game that sets these properties on the root viewport itself overwrites the player's values until they are applied again. The domain is never applied to the editor itself.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/render_quality_settings_server.hpp>

RenderQualitySettingsServer *quality = RenderQualitySettingsServer::get_singleton();
quality->set_scaling_3d_scale(0.75);
quality->set_msaa_3d(Viewport::MSAA_4X);
if (RenderQualitySettingsServer::is_scaling_3d_mode_supported(Viewport::SCALING_3D_MODE_FSR2)) {
	quality->set_scaling_3d_mode(Viewport::SCALING_3D_MODE_FSR2);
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
| 0.1.0 | `float` | [get_fsr_sharpness](#get_fsr_sharpness)() const |
| 0.1.0 | `float` | [get_mesh_lod_threshold](#get_mesh_lod_threshold)() const |
| 0.1.0 | `Viewport.MSAA` | [get_msaa_2d](#get_msaa_2d)() const |
| 0.1.0 | `Viewport.MSAA` | [get_msaa_3d](#get_msaa_3d)() const |
| 0.1.0 | `RenderingServer.ViewportOcclusionCullingBuildQuality` | [get_occlusion_culling_build_quality](#get_occlusion_culling_build_quality)() const |
| 0.1.0 | `int` | [get_occlusion_rays_per_thread](#get_occlusion_rays_per_thread)() const |
| 0.1.0 | `Viewport.Scaling3DMode` | [get_scaling_3d_mode](#get_scaling_3d_mode)() const |
| 0.1.0 | `float` | [get_scaling_3d_scale](#get_scaling_3d_scale)() const |
| 0.1.0 | `Viewport.ScreenSpaceAA` | [get_screen_space_aa](#get_screen_space_aa)() const |
| 0.1.0 | `PackedStringArray` | [get_unsupported_setting_names](#get_unsupported_setting_names)() const |
| 0.1.0 | `StringName` | [get_viewport_group](#get_viewport_group)() static |
| 0.1.0 | `Viewport.VRSMode` | [get_vrs_mode](#get_vrs_mode)() const |
| 0.1.0 | `bool` | [has_viewport](#has_viewport)(viewport: `Viewport`) const |
| 0.1.0 | `bool` | [is_renderer_supported](#is_renderer_supported)(name: `StringName`) static |
| 0.1.0 | `bool` | [is_scaling_3d_mode_supported](#is_scaling_3d_mode_supported)(mode: `Viewport.Scaling3DMode`) static |
| 0.1.0 | `bool` | [is_using_debanding](#is_using_debanding)() const |
| 0.1.0 | `bool` | [is_using_occlusion_culling](#is_using_occlusion_culling)() const |
| 0.1.0 | `bool` | [is_using_taa](#is_using_taa)() const |
| 0.1.0 | `void` | [remove_viewport](#remove_viewport)(viewport: `Viewport`) |
| 0.1.0 | `void` | [set_fsr_sharpness](#set_fsr_sharpness)(sharpness: `float`) |
| 0.1.0 | `void` | [set_mesh_lod_threshold](#set_mesh_lod_threshold)(pixels: `float`) |
| 0.1.0 | `void` | [set_msaa_2d](#set_msaa_2d)(msaa: `Viewport.MSAA`) |
| 0.1.0 | `void` | [set_msaa_3d](#set_msaa_3d)(msaa: `Viewport.MSAA`) |
| 0.1.0 | `void` | [set_occlusion_culling_build_quality](#set_occlusion_culling_build_quality)(quality: `RenderingServer.ViewportOcclusionCullingBuildQuality`) |
| 0.1.0 | `void` | [set_occlusion_rays_per_thread](#set_occlusion_rays_per_thread)(rays_per_thread: `int`) |
| 0.1.0 | `void` | [set_scaling_3d_mode](#set_scaling_3d_mode)(mode: `Viewport.Scaling3DMode`) |
| 0.1.0 | `void` | [set_scaling_3d_scale](#set_scaling_3d_scale)(scale: `float`) |
| 0.1.0 | `void` | [set_screen_space_aa](#set_screen_space_aa)(screen_space_aa: `Viewport.ScreenSpaceAA`) |
| 0.1.0 | `void` | [set_use_debanding](#set_use_debanding)(enable: `bool`) |
| 0.1.0 | `void` | [set_use_occlusion_culling](#set_use_occlusion_culling)(enable: `bool`) |
| 0.1.0 | `void` | [set_use_taa](#set_use_taa)(enable: `bool`) |
| 0.1.0 | `void` | [set_vrs_mode](#set_vrs_mode)(mode: `Viewport.VRSMode`) |

## Signals


### fsr_sharpness_changed(sharpness: `float`)

Emitted once when a changed [`RenderQualitySettings.fsr_sharpness`](Class-RenderQualitySettings#fsr_sharpness) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### mesh_lod_threshold_changed(threshold: `float`)

Emitted once when a changed [`RenderQualitySettings.mesh_lod_threshold`](Class-RenderQualitySettings#mesh_lod_threshold) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### msaa_2d_changed(msaa: `Viewport.MSAA`)

Emitted once when a changed [`RenderQualitySettings.msaa_2d`](Class-RenderQualitySettings#msaa_2d) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### msaa_3d_changed(msaa: `Viewport.MSAA`)

Emitted once when a changed [`RenderQualitySettings.msaa_3d`](Class-RenderQualitySettings#msaa_3d) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it for a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) that renders the game.

### scaling_3d_mode_changed(mode: `Viewport.Scaling3DMode`)

Emitted once when a changed [`RenderQualitySettings.scaling_3d_mode`](Class-RenderQualitySettings#scaling_3d_mode) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### scaling_3d_scale_changed(scale: `float`)

Emitted once when a changed [`RenderQualitySettings.scaling_3d_scale`](Class-RenderQualitySettings#scaling_3d_scale) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

The render scale of 3D. Use it for viewports that the domain does not manage, for example a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) that renders the game.

### screen_space_aa_changed(mode: `Viewport.ScreenSpaceAA`)

Emitted once when a changed [`RenderQualitySettings.screen_space_aa`](Class-RenderQualitySettings#screen_space_aa) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### use_debanding_changed(enabled: `bool`)

Emitted once when a changed [`RenderQualitySettings.use_debanding`](Class-RenderQualitySettings#use_debanding) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### use_taa_changed(enabled: `bool`)

Emitted once when a changed [`RenderQualitySettings.use_taa`](Class-RenderQualitySettings#use_taa) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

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

Adds a further viewport (for example a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) that renders the 3D world) that gets the per-viewport values at once and every later change, like the root viewport. The two global occlusion values are not per viewport. A freed viewport is dropped on its own. See also `get_viewport_group()`.

### get_fsr_sharpness
`float` **get_fsr_sharpness**() const

Returns the pending FSR sharpness. See [`RenderQualitySettings.fsr_sharpness`](Class-RenderQualitySettings#fsr_sharpness).

### get_mesh_lod_threshold
`float` **get_mesh_lod_threshold**() const

Returns the pending mesh LOD threshold. See [`RenderQualitySettings.mesh_lod_threshold`](Class-RenderQualitySettings#mesh_lod_threshold).

### get_msaa_2d
`Viewport.MSAA` **get_msaa_2d**() const

Returns the pending 2D MSAA mode. See [`RenderQualitySettings.msaa_2d`](Class-RenderQualitySettings#msaa_2d).

### get_msaa_3d
`Viewport.MSAA` **get_msaa_3d**() const

Returns the pending 3D MSAA mode. See [`RenderQualitySettings.msaa_3d`](Class-RenderQualitySettings#msaa_3d).

### get_occlusion_culling_build_quality
`RenderingServer.ViewportOcclusionCullingBuildQuality` **get_occlusion_culling_build_quality**() const

Returns the pending occlusion culling BVH build quality. See [`RenderQualitySettings.occlusion_culling_build_quality`](Class-RenderQualitySettings#occlusion_culling_build_quality).

### get_occlusion_rays_per_thread
`int` **get_occlusion_rays_per_thread**() const

Returns the pending number of occlusion rays per thread. See [`RenderQualitySettings.occlusion_rays_per_thread`](Class-RenderQualitySettings#occlusion_rays_per_thread).

### get_scaling_3d_mode
`Viewport.Scaling3DMode` **get_scaling_3d_mode**() const

Returns the pending 3D scaling mode. See [`RenderQualitySettings.scaling_3d_mode`](Class-RenderQualitySettings#scaling_3d_mode).

### get_scaling_3d_scale
`float` **get_scaling_3d_scale**() const

Returns the pending 3D render scale. See [`RenderQualitySettings.scaling_3d_scale`](Class-RenderQualitySettings#scaling_3d_scale).

### get_screen_space_aa
`Viewport.ScreenSpaceAA` **get_screen_space_aa**() const

Returns the pending screen-space anti-aliasing mode. See [`RenderQualitySettings.screen_space_aa`](Class-RenderQualitySettings#screen_space_aa).

### get_unsupported_setting_names
`PackedStringArray` **get_unsupported_setting_names**() const

Returns the names of the values the current renderer, hardware or build ignores, for example to gray out their options in a settings menu. See [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported).

### get_viewport_group
`StringName` **get_viewport_group**() static

Returns the group `&"render_quality_settings"`. With `viewport_target` `SettingsServer.VIEWPORT_TARGET_GROUP` (the default), every [Viewport](https://docs.godotengine.org/en/stable/classes/class_viewport.html) in this group gets the per-viewport values when it enters the tree and every later change while it is in the tree, without `add_viewport()`.

### get_vrs_mode
`Viewport.VRSMode` **get_vrs_mode**() const

Returns the pending variable rate shading mode. See [`RenderQualitySettings.vrs_mode`](Class-RenderQualitySettings#vrs_mode).

### has_viewport
`bool` **has_viewport**(viewport: `Viewport`) const

Returns `true` if `viewport` was added with `add_viewport()`.

### is_renderer_supported
`bool` **is_renderer_supported**(name: `StringName`) static

Returns `true` if the current renderer, hardware and build use the value `name`. Unlike [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported), it does not check that the domain has the value.

### is_scaling_3d_mode_supported
`bool` **is_scaling_3d_mode_supported**(mode: `Viewport.Scaling3DMode`) static

Returns `true` if the current renderer and hardware can use the 3D scaling `mode`. Bilinear and Nearest always work; FSR 1.0 and FSR 2.2 need the Forward+ renderer; MetalFX Spatial needs Metal, MetalFX Temporal Metal and the Forward+ renderer. Use it to hide the modes a settings menu can't offer.

### is_using_debanding
`bool` **is_using_debanding**() const

Returns the pending debanding. See [`RenderQualitySettings.use_debanding`](Class-RenderQualitySettings#use_debanding).

### is_using_occlusion_culling
`bool` **is_using_occlusion_culling**() const

Returns the pending occlusion culling. See [`RenderQualitySettings.use_occlusion_culling`](Class-RenderQualitySettings#use_occlusion_culling).

### is_using_taa
`bool` **is_using_taa**() const

Returns the pending temporal anti-aliasing. See [`RenderQualitySettings.use_taa`](Class-RenderQualitySettings#use_taa).

### remove_viewport
`void` **remove_viewport**(viewport: `Viewport`)

Removes a viewport added with `add_viewport()`. It keeps its current values.

### set_fsr_sharpness
`void` **set_fsr_sharpness**(sharpness: `float`)

Sets the FSR sharpness. See [`RenderQualitySettings.fsr_sharpness`](Class-RenderQualitySettings#fsr_sharpness).

### set_mesh_lod_threshold
`void` **set_mesh_lod_threshold**(pixels: `float`)

Sets the mesh LOD threshold. See [`RenderQualitySettings.mesh_lod_threshold`](Class-RenderQualitySettings#mesh_lod_threshold).

### set_msaa_2d
`void` **set_msaa_2d**(msaa: `Viewport.MSAA`)

Sets the 2D MSAA mode. See [`RenderQualitySettings.msaa_2d`](Class-RenderQualitySettings#msaa_2d).

### set_msaa_3d
`void` **set_msaa_3d**(msaa: `Viewport.MSAA`)

Sets the 3D MSAA mode. See [`RenderQualitySettings.msaa_3d`](Class-RenderQualitySettings#msaa_3d).

### set_occlusion_culling_build_quality
`void` **set_occlusion_culling_build_quality**(quality: `RenderingServer.ViewportOcclusionCullingBuildQuality`)

Sets the occlusion culling BVH build quality. See [`RenderQualitySettings.occlusion_culling_build_quality`](Class-RenderQualitySettings#occlusion_culling_build_quality).

### set_occlusion_rays_per_thread
`void` **set_occlusion_rays_per_thread**(rays_per_thread: `int`)

Sets the number of occlusion rays per thread. See [`RenderQualitySettings.occlusion_rays_per_thread`](Class-RenderQualitySettings#occlusion_rays_per_thread).

### set_scaling_3d_mode
`void` **set_scaling_3d_mode**(mode: `Viewport.Scaling3DMode`)

Sets the 3D scaling mode. See [`RenderQualitySettings.scaling_3d_mode`](Class-RenderQualitySettings#scaling_3d_mode).

### set_scaling_3d_scale
`void` **set_scaling_3d_scale**(scale: `float`)

Sets the 3D render scale. See [`RenderQualitySettings.scaling_3d_scale`](Class-RenderQualitySettings#scaling_3d_scale).

### set_screen_space_aa
`void` **set_screen_space_aa**(screen_space_aa: `Viewport.ScreenSpaceAA`)

Sets the screen-space anti-aliasing mode. See [`RenderQualitySettings.screen_space_aa`](Class-RenderQualitySettings#screen_space_aa).

### set_use_debanding
`void` **set_use_debanding**(enable: `bool`)

Sets the debanding. See [`RenderQualitySettings.use_debanding`](Class-RenderQualitySettings#use_debanding).

### set_use_occlusion_culling
`void` **set_use_occlusion_culling**(enable: `bool`)

Sets the occlusion culling. See [`RenderQualitySettings.use_occlusion_culling`](Class-RenderQualitySettings#use_occlusion_culling).

### set_use_taa
`void` **set_use_taa**(enable: `bool`)

Sets the temporal anti-aliasing. See [`RenderQualitySettings.use_taa`](Class-RenderQualitySettings#use_taa).

### set_vrs_mode
`void` **set_vrs_mode**(mode: `Viewport.VRSMode`)

Sets the variable rate shading mode. See [`RenderQualitySettings.vrs_mode`](Class-RenderQualitySettings#vrs_mode).

## Example

**GDScript**
```gdscript
func _ready():
	$RenderScale.value = RenderQualitySettingsServer.get_scaling_3d_scale()
	$Msaa.selected = RenderQualitySettingsServer.get_msaa_3d()
	$Taa.disabled = not RenderQualitySettingsServer.is_value_supported(&"use_taa")

func _on_render_scale_value_changed(value):
	RenderQualitySettingsServer.set_scaling_3d_scale(value)

func _on_msaa_item_selected(index):
	RenderQualitySettingsServer.set_msaa_3d(index as Viewport.MSAA)
```

**C#**
```csharp
public override void _Ready()
{
    GetNode<HSlider>("RenderScale").Value = RenderQualitySettingsServer.GetScaling3DScale();
    GetNode<OptionButton>("Msaa").Selected = (int)RenderQualitySettingsServer.GetMsaa3D();
    // Methods of the base class are called through Singleton.
    GetNode<CheckBox>("Taa").Disabled = !RenderQualitySettingsServer.Singleton.IsValueSupported("use_taa");
}

private void OnMsaaItemSelected(long index)
{
    RenderQualitySettingsServer.SetMsaa3D((Viewport.Msaa)index);
}
```

## Guides

- [Guide: Render-Quality-Settings](Render-Quality-Settings)
- [Guide: Settings-Servers](Settings-Servers)
- [Viewport registry](Viewport-Registry)
