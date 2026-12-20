# RenderQualitySettings

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)

**Inherits:** [Settings](Class-Settings) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [RenderQualitySettingsServer](Class-RenderQualitySettingsServer): 3D scaling, mesh LOD, anti-aliasing, variable rate shading and occlusion culling.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [fsr_sharpness](#fsr_sharpness)<br>
&emsp;3.2\. [mesh_lod_threshold](#mesh_lod_threshold)<br>
&emsp;3.3\. [msaa_2d](#msaa_2d)<br>
&emsp;3.4\. [msaa_3d](#msaa_3d)<br>
&emsp;3.5\. [occlusion_culling_build_quality](#occlusion_culling_build_quality)<br>
&emsp;3.6\. [occlusion_rays_per_thread](#occlusion_rays_per_thread)<br>
&emsp;3.7\. [scaling_3d_mode](#scaling_3d_mode)<br>
&emsp;3.8\. [scaling_3d_scale](#scaling_3d_scale)<br>
&emsp;3.9\. [screen_space_aa](#screen_space_aa)<br>
&emsp;3.10\. [use_debanding](#use_debanding)<br>
&emsp;3.11\. [use_occlusion_culling](#use_occlusion_culling)<br>
&emsp;3.12\. [use_taa](#use_taa)<br>
&emsp;3.13\. [vrs_mode](#vrs_mode)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description


The data of the settings domain `"render_quality"`. [RenderQualitySettingsServer](Class-RenderQualitySettingsServer) keeps three copies of it (defaults, applied and pending values, see [`SettingsServer.get_settings()`](Class-SettingsServer#get_settings)) and stores it in `user://settings/render_quality.ini`. Change the values through the methods of [RenderQualitySettingsServer](Class-RenderQualitySettingsServer) or [`SettingsServer.set_value()`](Class-SettingsServer#set_value), not on the resource, so that they are validated and applied.

The setters store values as they are; [RenderQualitySettingsServer](Class-RenderQualitySettingsServer) clamps values out of range and replaces invalid enum values with the default, with a warning, when they are set or loaded. Values the current renderer ignores are stored too, so that the same file works with every renderer.

It can also be used as the project defaults of the domain: save a `RenderQualitySettings` as a `.tres` file and name it in the project setting `settings/render_quality/defaults`.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/render_quality_settings.hpp>
#include <godot_cpp/classes/render_quality_settings_server.hpp>

Ref<RenderQualitySettings> applied = RenderQualitySettingsServer::get_singleton()->get_applied_settings();
UtilityFunctions::print("Render scale: ", applied->get_scaling_3d_scale(), ", MSAA 3D: ", applied->get_msaa_3d());
```

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `float` | [fsr_sharpness](#fsr_sharpness) | `0.2` |
| 0.1.0 | `float` | [mesh_lod_threshold](#mesh_lod_threshold) | `1.0` |
| 0.1.0 | `Viewport.MSAA` | [msaa_2d](#msaa_2d) | `0` |
| 0.1.0 | `Viewport.MSAA` | [msaa_3d](#msaa_3d) | `0` |
| 0.1.0 | `RenderingServer.ViewportOcclusionCullingBuildQuality` | [occlusion_culling_build_quality](#occlusion_culling_build_quality) | `2` |
| 0.1.0 | `int` | [occlusion_rays_per_thread](#occlusion_rays_per_thread) | `512` |
| 0.1.0 | `Viewport.Scaling3DMode` | [scaling_3d_mode](#scaling_3d_mode) | `0` |
| 0.1.0 | `float` | [scaling_3d_scale](#scaling_3d_scale) | `1.0` |
| 0.1.0 | `Viewport.ScreenSpaceAA` | [screen_space_aa](#screen_space_aa) | `0` |
| 0.1.0 | `bool` | [use_debanding](#use_debanding) | `false` |
| 0.1.0 | `bool` | [use_occlusion_culling](#use_occlusion_culling) | `false` |
| 0.1.0 | `bool` | [use_taa](#use_taa) | `false` |
| 0.1.0 | `Viewport.VRSMode` | [vrs_mode](#vrs_mode) | `0` |

## Property Descriptions


### fsr_sharpness
`float` **fsr_sharpness** = `0.2`
- `void set_fsr_sharpness(value: float)`
- `float get_fsr_sharpness()`

The sharpening of FSR 1.0 and FSR 2.2, pushed to `Viewport.fsr_sharpness`. `0.0` is the sharpest, `2.0` the softest. Valid range: `0.0` to `2.0`. Forward+ only: not supported in the Mobile and Compatibility renderers.

### mesh_lod_threshold
`float` **mesh_lod_threshold** = `1.0`
- `void set_mesh_lod_threshold(value: float)`
- `float get_mesh_lod_threshold()`

The automatic mesh LOD threshold in pixels, pushed to `Viewport.mesh_lod_threshold`. Higher values use simpler meshes sooner (faster, more visible pop-in). Valid range: `0.0` to `1024.0`. Works in every renderer.

### msaa_2d
`Viewport.MSAA` **msaa_2d** = `0`
- `void set_msaa_2d(value: Viewport.MSAA)`
- `Viewport.MSAA get_msaa_2d()`

The multisample anti-aliasing of 2D (canvas items), pushed to `Viewport.msaa_2d`. Works in every renderer, including the Compatibility renderer and the Web export.

### msaa_3d
`Viewport.MSAA` **msaa_3d** = `0`
- `void set_msaa_3d(value: Viewport.MSAA)`
- `Viewport.MSAA get_msaa_3d()`

The multisample anti-aliasing of 3D, pushed to `Viewport.msaa_3d`. Works in every renderer, including the Compatibility renderer and the Web export (WebGL 2). MetalFX Temporal scaling turns it off internally.

### occlusion_culling_build_quality
`RenderingServer.ViewportOcclusionCullingBuildQuality` **occlusion_culling_build_quality** = `2`
- `void set_occlusion_culling_build_quality(value: RenderingServer.ViewportOcclusionCullingBuildQuality)`
- `RenderingServer.ViewportOcclusionCullingBuildQuality get_occlusion_culling_build_quality()`

The quality of the occlusion culling BVH, pushed to `RenderingServer.viewport_set_occlusion_culling_build_quality()` (global, for all viewports). Lower quality builds faster when occluders move. Not supported without the `raycast` module.

### occlusion_rays_per_thread
`int` **occlusion_rays_per_thread** = `512`
- `void set_occlusion_rays_per_thread(value: int)`
- `int get_occlusion_rays_per_thread()`

The number of occlusion rays per thread, pushed to `RenderingServer.viewport_set_occlusion_rays_per_thread()` (global, for all viewports). Fewer rays are faster on the CPU, but may cull objects that should be visible. Valid range: `1` to `2048`. Not supported without the `raycast` module.

### scaling_3d_mode
`Viewport.Scaling3DMode` **scaling_3d_mode** = `0`
- `void set_scaling_3d_mode(value: Viewport.Scaling3DMode)`
- `Viewport.Scaling3DMode get_scaling_3d_mode()`

The 3D scaling mode, pushed to `Viewport.scaling_3d_mode`. Bilinear and Nearest work in every renderer; FSR 1.0 and FSR 2.2 need the Forward+ renderer; MetalFX needs Metal (macOS, iOS), MetalFX Temporal also the Forward+ renderer. A mode the current renderer can't use is stored, but bilinear scaling is used (see [`RenderQualitySettingsServer.is_scaling_3d_mode_supported()`](Class-RenderQualitySettingsServer#is_scaling_3d_mode_supported)).

### scaling_3d_scale
`float` **scaling_3d_scale** = `1.0`
- `void set_scaling_3d_scale(value: float)`
- `float get_scaling_3d_scale()`

The 3D render scale, pushed to `Viewport.scaling_3d_scale`. Below `1.0` renders 3D at a lower resolution (faster), above `1.0` supersamples. Valid range: `0.1` to `2.0`. Works in every renderer.

### screen_space_aa
`Viewport.ScreenSpaceAA` **screen_space_aa** = `0`
- `void set_screen_space_aa(value: Viewport.ScreenSpaceAA)`
- `Viewport.ScreenSpaceAA get_screen_space_aa()`

The screen-space anti-aliasing (FXAA or SMAA), pushed to `Viewport.screen_space_aa`. Not supported in the Compatibility renderer.

### use_debanding
`bool` **use_debanding** = `false`
- `void set_use_debanding(value: bool)`
- `bool is_using_debanding()`

If `true`, debanding is used, pushed to `Viewport.use_debanding`. Not supported in the Compatibility renderer.

### use_occlusion_culling
`bool` **use_occlusion_culling** = `false`
- `void set_use_occlusion_culling(value: bool)`
- `bool is_using_occlusion_culling()`

If `true`, occlusion culling is used, pushed to `Viewport.use_occlusion_culling`. It can be switched at any time, but only has an effect if the scene has baked [OccluderInstance3D](https://docs.godotengine.org/en/stable/classes/class_occluderinstance3d.html) nodes; enable `ProjectSettings.rendering/occlusion_culling/use_occlusion_culling` in the project so that the editor bakes them. Runs on the CPU in every renderer; not supported without the `raycast` module.

### use_taa
`bool` **use_taa** = `false`
- `void set_use_taa(value: bool)`
- `bool is_using_taa()`

If `true`, temporal anti-aliasing is used, pushed to `Viewport.use_taa`. Forward+ only: not supported in the Mobile and Compatibility renderers.

### vrs_mode
`Viewport.VRSMode` **vrs_mode** = `0`
- `void set_vrs_mode(value: Viewport.VRSMode)`
- `Viewport.VRSMode get_vrs_mode()`

The variable rate shading mode, pushed to `Viewport.vrs_mode`. `Viewport.VRS_TEXTURE` uses `Viewport.vrs_texture` (the root viewport gets it from `ProjectSettings.rendering/vrs/texture`), `Viewport.VRS_XR` the XR interface. Needs a GPU with variable rate shading in the Forward+ or Mobile renderer; not supported in the Compatibility renderer.

## Example

**GDScript**
```gdscript
var applied: RenderQualitySettings = RenderQualitySettingsServer.get_applied_settings()
print("Render scale: ", applied.scaling_3d_scale, ", MSAA 3D: ", applied.msaa_3d)
```

**C#**
```csharp
var applied = (RenderQualitySettings)RenderQualitySettingsServer.Singleton.GetAppliedSettings();
GD.Print("Render scale: ", applied.Scaling3DScale, ", MSAA 3D: ", applied.Msaa3D);
```

## Guides

- [Guide: Render-Quality-Settings](Render-Quality-Settings)
- [Guide: Settings-Servers](Settings-Servers)
