# RenderEffectSettings

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)

**Inherits:** [Settings](Class-Settings) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [RenderEffectSettingsServer](Class-RenderEffectSettingsServer): effect quality and environment overrides.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [allow_fog](#allow_fog)<br>
&emsp;3.2\. [allow_glow](#allow_glow)<br>
&emsp;3.3\. [allow_ssao](#allow_ssao)<br>
&emsp;3.4\. [allow_ssil](#allow_ssil)<br>
&emsp;3.5\. [allow_ssr](#allow_ssr)<br>
&emsp;3.6\. [allow_volumetric_fog](#allow_volumetric_fog)<br>
&emsp;3.7\. [brightness](#brightness)<br>
&emsp;3.8\. [contrast](#contrast)<br>
&emsp;3.9\. [dof_blur_quality](#dof_blur_quality)<br>
&emsp;3.10\. [dof_bokeh_shape](#dof_bokeh_shape)<br>
&emsp;3.11\. [dof_use_jitter](#dof_use_jitter)<br>
&emsp;3.12\. [saturation](#saturation)<br>
&emsp;3.13\. [sdfgi_frames_to_converge](#sdfgi_frames_to_converge)<br>
&emsp;3.14\. [sdfgi_frames_to_update_light](#sdfgi_frames_to_update_light)<br>
&emsp;3.15\. [sdfgi_ray_count](#sdfgi_ray_count)<br>
&emsp;3.16\. [ssao_adaptive_target](#ssao_adaptive_target)<br>
&emsp;3.17\. [ssao_blur_passes](#ssao_blur_passes)<br>
&emsp;3.18\. [ssao_fadeout_from](#ssao_fadeout_from)<br>
&emsp;3.19\. [ssao_fadeout_to](#ssao_fadeout_to)<br>
&emsp;3.20\. [ssao_half_size](#ssao_half_size)<br>
&emsp;3.21\. [ssao_quality](#ssao_quality)<br>
&emsp;3.22\. [ssil_adaptive_target](#ssil_adaptive_target)<br>
&emsp;3.23\. [ssil_blur_passes](#ssil_blur_passes)<br>
&emsp;3.24\. [ssil_fadeout_from](#ssil_fadeout_from)<br>
&emsp;3.25\. [ssil_fadeout_to](#ssil_fadeout_to)<br>
&emsp;3.26\. [ssil_half_size](#ssil_half_size)<br>
&emsp;3.27\. [ssil_quality](#ssil_quality)<br>
&emsp;3.28\. [sss_depth_scale](#sss_depth_scale)<br>
&emsp;3.29\. [sss_quality](#sss_quality)<br>
&emsp;3.30\. [sss_scale](#sss_scale)<br>
&emsp;3.31\. [volumetric_fog_use_filter](#volumetric_fog_use_filter)<br>
&emsp;3.32\. [volumetric_fog_volume_depth](#volumetric_fog_volume_depth)<br>
&emsp;3.33\. [volumetric_fog_volume_size](#volumetric_fog_volume_size)<br>
&emsp;3.34\. [voxel_gi_quality](#voxel_gi_quality)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description


The data of the settings domain `"render_effect"`. [RenderEffectSettingsServer](Class-RenderEffectSettingsServer) keeps three copies of it (defaults, applied and pending values, see [`SettingsServer.get_settings()`](Class-SettingsServer#get_settings)) and stores it in `user://settings/render_effect.ini`. Change the values through the methods of [RenderEffectSettingsServer](Class-RenderEffectSettingsServer) or [`SettingsServer.set_value()`](Class-SettingsServer#set_value), not on the resource, so that they are validated and applied.

The setters store values as they are; [RenderEffectSettingsServer](Class-RenderEffectSettingsServer) clamps values out of range and replaces invalid enum values with the default, with a warning, when they are set or loaded. Values the current renderer ignores are stored too, so that the same file works with every renderer.

It can also be used as the project defaults of the domain: save a `RenderEffectSettings` as a `.tres` file and name it in the project setting `settings/render_effect/defaults`.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/render_effect_settings.hpp>
#include <godot_cpp/classes/render_effect_settings_server.hpp>

Ref<RenderEffectSettings> applied = RenderEffectSettingsServer::get_singleton()->get_applied_settings();
UtilityFunctions::print("SSAO quality: ", applied->get_ssao_quality(), ", SSR allowed: ", applied->is_ssr_allowed());
```

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [allow_fog](#allow_fog) | `true` |
| 0.1.0 | `bool` | [allow_glow](#allow_glow) | `true` |
| 0.1.0 | `bool` | [allow_ssao](#allow_ssao) | `true` |
| 0.1.0 | `bool` | [allow_ssil](#allow_ssil) | `true` |
| 0.1.0 | `bool` | [allow_ssr](#allow_ssr) | `true` |
| 0.1.0 | `bool` | [allow_volumetric_fog](#allow_volumetric_fog) | `true` |
| 0.1.0 | `float` | [brightness](#brightness) | `1.0` |
| 0.1.0 | `float` | [contrast](#contrast) | `1.0` |
| 0.1.0 | `RenderingServer.DOFBlurQuality` | [dof_blur_quality](#dof_blur_quality) | `1` |
| 0.1.0 | `RenderingServer.DOFBokehShape` | [dof_bokeh_shape](#dof_bokeh_shape) | `1` |
| 0.1.0 | `bool` | [dof_use_jitter](#dof_use_jitter) | `false` |
| 0.1.0 | `float` | [saturation](#saturation) | `1.0` |
| 0.1.0 | `RenderingServer.EnvironmentSDFGIFramesToConverge` | [sdfgi_frames_to_converge](#sdfgi_frames_to_converge) | `5` |
| 0.1.0 | `RenderingServer.EnvironmentSDFGIFramesToUpdateLight` | [sdfgi_frames_to_update_light](#sdfgi_frames_to_update_light) | `2` |
| 0.1.0 | `RenderingServer.EnvironmentSDFGIRayCount` | [sdfgi_ray_count](#sdfgi_ray_count) | `1` |
| 0.1.0 | `float` | [ssao_adaptive_target](#ssao_adaptive_target) | `0.5` |
| 0.1.0 | `int` | [ssao_blur_passes](#ssao_blur_passes) | `2` |
| 0.1.0 | `float` | [ssao_fadeout_from](#ssao_fadeout_from) | `50.0` |
| 0.1.0 | `float` | [ssao_fadeout_to](#ssao_fadeout_to) | `300.0` |
| 0.1.0 | `bool` | [ssao_half_size](#ssao_half_size) | `true` |
| 0.1.0 | `RenderingServer.EnvironmentSSAOQuality` | [ssao_quality](#ssao_quality) | `2` |
| 0.1.0 | `float` | [ssil_adaptive_target](#ssil_adaptive_target) | `0.5` |
| 0.1.0 | `int` | [ssil_blur_passes](#ssil_blur_passes) | `4` |
| 0.1.0 | `float` | [ssil_fadeout_from](#ssil_fadeout_from) | `50.0` |
| 0.1.0 | `float` | [ssil_fadeout_to](#ssil_fadeout_to) | `300.0` |
| 0.1.0 | `bool` | [ssil_half_size](#ssil_half_size) | `true` |
| 0.1.0 | `RenderingServer.EnvironmentSSILQuality` | [ssil_quality](#ssil_quality) | `2` |
| 0.1.0 | `float` | [sss_depth_scale](#sss_depth_scale) | `0.01` |
| 0.1.0 | `RenderingServer.SubSurfaceScatteringQuality` | [sss_quality](#sss_quality) | `1` |
| 0.1.0 | `float` | [sss_scale](#sss_scale) | `0.05` |
| 0.1.0 | `bool` | [volumetric_fog_use_filter](#volumetric_fog_use_filter) | `true` |
| 0.1.0 | `int` | [volumetric_fog_volume_depth](#volumetric_fog_volume_depth) | `64` |
| 0.1.0 | `int` | [volumetric_fog_volume_size](#volumetric_fog_volume_size) | `64` |
| 0.1.0 | `RenderingServer.VoxelGIQuality` | [voxel_gi_quality](#voxel_gi_quality) | `0` |

## Property Descriptions


### allow_fog
`bool` **allow_fog** = `true`
- `void set_allow_fog(value: bool)`
- `bool is_fog_allowed()`

If `false`, fog is turned off in every environment (`RenderingServer.ENV_EFFECT_FOG`); `true` restores `Environment.fog_enabled`. Turning fog off can reveal geometry the level hides in the fog. Every renderer.

### allow_glow
`bool` **allow_glow** = `true`
- `void set_allow_glow(value: bool)`
- `bool is_glow_allowed()`

If `false`, glow is turned off in every environment (`RenderingServer.environment_set_global_effect_disabled()` with `RenderingServer.ENV_EFFECT_GLOW`). The environments keep their `Environment.glow_enabled`; `true` restores it. Every renderer.

### allow_ssao
`bool` **allow_ssao** = `true`
- `void set_allow_ssao(value: bool)`
- `bool is_ssao_allowed()`

If `false`, screen-space ambient occlusion is turned off in every environment (`RenderingServer.ENV_EFFECT_SSAO`); `true` restores `Environment.ssao_enabled`. Forward+ only.

### allow_ssil
`bool` **allow_ssil** = `true`
- `void set_allow_ssil(value: bool)`
- `bool is_ssil_allowed()`

If `false`, screen-space indirect lighting is turned off in every environment (`RenderingServer.ENV_EFFECT_SSIL`); `true` restores `Environment.ssil_enabled`. Forward+ only.

### allow_ssr
`bool` **allow_ssr** = `true`
- `void set_allow_ssr(value: bool)`
- `bool is_ssr_allowed()`

If `false`, screen-space reflections are turned off in every environment (`RenderingServer.ENV_EFFECT_SSR`); `true` restores `Environment.ssr_enabled`. Forward+ only.

### allow_volumetric_fog
`bool` **allow_volumetric_fog** = `true`
- `void set_allow_volumetric_fog(value: bool)`
- `bool is_volumetric_fog_allowed()`

If `false`, volumetric fog is turned off in every environment (`RenderingServer.ENV_EFFECT_VOLUMETRIC_FOG`); `true` restores `Environment.volumetric_fog_enabled`. Forward+ only.

### brightness
`float` **brightness** = `1.0`
- `void set_brightness(value: float)`
- `float get_brightness()`

Multiplies `Environment.adjustment_brightness` of every environment (`RenderingServer.environment_set_global_adjustment()`). An environment without adjustments counts as `1.0`. Range `0.01` to `8.0`. Every renderer.

### contrast
`float` **contrast** = `1.0`
- `void set_contrast(value: float)`
- `float get_contrast()`

Multiplies `Environment.adjustment_contrast` of every environment. Range `0.01` to `8.0`. Every renderer.

### dof_blur_quality
`RenderingServer.DOFBlurQuality` **dof_blur_quality** = `1`
- `void set_dof_blur_quality(value: RenderingServer.DOFBlurQuality)`
- `RenderingServer.DOFBlurQuality get_dof_blur_quality()`

The quality of the depth of field blur, pushed with `RenderingServer.camera_attributes_set_dof_blur_quality()`. Default: `ProjectSettings.rendering/camera/depth_of_field/depth_of_field_bokeh_quality`. Forward+ and Mobile.

### dof_bokeh_shape
`RenderingServer.DOFBokehShape` **dof_bokeh_shape** = `1`
- `void set_dof_bokeh_shape(value: RenderingServer.DOFBokehShape)`
- `RenderingServer.DOFBokehShape get_dof_bokeh_shape()`

The bokeh shape of the depth of field blur, pushed with `RenderingServer.camera_attributes_set_dof_blur_bokeh_shape()`. Default: `ProjectSettings.rendering/camera/depth_of_field/depth_of_field_bokeh_shape`. Forward+ and Mobile.

### dof_use_jitter
`bool` **dof_use_jitter** = `false`
- `void set_dof_use_jitter(value: bool)`
- `bool is_dof_using_jitter()`

If `true`, the depth of field samples are jittered: smoother with fewer samples, needs TAA to hide the noise. Default: `ProjectSettings.rendering/camera/depth_of_field/depth_of_field_use_jitter`. Forward+ and Mobile.

### saturation
`float` **saturation** = `1.0`
- `void set_saturation(value: float)`
- `float get_saturation()`

Multiplies `Environment.adjustment_saturation` of every environment. Range `0.01` to `8.0`. Every renderer.

### sdfgi_frames_to_converge
`RenderingServer.EnvironmentSDFGIFramesToConverge` **sdfgi_frames_to_converge** = `5`
- `void set_sdfgi_frames_to_converge(value: RenderingServer.EnvironmentSDFGIFramesToConverge)`
- `RenderingServer.EnvironmentSDFGIFramesToConverge get_sdfgi_frames_to_converge()`

The number of frames SDFGI takes to converge, pushed with `RenderingServer.environment_set_sdfgi_frames_to_converge()`. Fewer frames react faster and look noisier. Default: `ProjectSettings.rendering/global_illumination/sdfgi/frames_to_converge`. Forward+ only.

### sdfgi_frames_to_update_light
`RenderingServer.EnvironmentSDFGIFramesToUpdateLight` **sdfgi_frames_to_update_light** = `2`
- `void set_sdfgi_frames_to_update_light(value: RenderingServer.EnvironmentSDFGIFramesToUpdateLight)`
- `RenderingServer.EnvironmentSDFGIFramesToUpdateLight get_sdfgi_frames_to_update_light()`

The number of frames over which SDFGI spreads the update of dynamic lights, pushed with `RenderingServer.environment_set_sdfgi_frames_to_update_light()`. More frames are faster and react later. Default: `ProjectSettings.rendering/global_illumination/sdfgi/frames_to_update_lights`. Forward+ only.

### sdfgi_ray_count
`RenderingServer.EnvironmentSDFGIRayCount` **sdfgi_ray_count** = `1`
- `void set_sdfgi_ray_count(value: RenderingServer.EnvironmentSDFGIRayCount)`
- `RenderingServer.EnvironmentSDFGIRayCount get_sdfgi_ray_count()`

The number of rays per SDFGI probe and frame, pushed with `RenderingServer.environment_set_sdfgi_ray_count()`. More rays are smoother and slower. Default: `ProjectSettings.rendering/global_illumination/sdfgi/probe_ray_count`. Forward+ only.

### ssao_adaptive_target
`float` **ssao_adaptive_target** = `0.5`
- `void set_ssao_adaptive_target(value: float)`
- `float get_ssao_adaptive_target()`

The quality target of `RenderingServer.ENV_SSAO_QUALITY_ULTRA`, from `0.0` to `1.0`. Default: `ProjectSettings.rendering/environment/ssao/adaptive_target`. Forward+ only.

### ssao_blur_passes
`int` **ssao_blur_passes** = `2`
- `void set_ssao_blur_passes(value: int)`
- `int get_ssao_blur_passes()`

The number of SSAO blur passes (`0` to `6`). More passes are smoother and slower. Default: `ProjectSettings.rendering/environment/ssao/blur_passes`. Forward+ only.

### ssao_fadeout_from
`float` **ssao_fadeout_from** = `50.0`
- `void set_ssao_fadeout_from(value: float)`
- `float get_ssao_fadeout_from()`

The distance in meters where SSAO starts to fade out. Default: `ProjectSettings.rendering/environment/ssao/fadeout_from`. Forward+ only.

### ssao_fadeout_to
`float` **ssao_fadeout_to** = `300.0`
- `void set_ssao_fadeout_to(value: float)`
- `float get_ssao_fadeout_to()`

The distance in meters where SSAO has faded out completely. Default: `ProjectSettings.rendering/environment/ssao/fadeout_to`. Forward+ only.

### ssao_half_size
`bool` **ssao_half_size** = `true`
- `void set_ssao_half_size(value: bool)`
- `bool is_ssao_half_size_enabled()`

If `true`, SSAO is rendered at half resolution: much faster, a bit blurrier. Default: `ProjectSettings.rendering/environment/ssao/half_size`. Forward+ only.

### ssao_quality
`RenderingServer.EnvironmentSSAOQuality` **ssao_quality** = `2`
- `void set_ssao_quality(value: RenderingServer.EnvironmentSSAOQuality)`
- `RenderingServer.EnvironmentSSAOQuality get_ssao_quality()`

The quality of screen-space ambient occlusion, pushed with `RenderingServer.environment_set_ssao_quality()`. Higher is slower. `RenderingServer.ENV_SSAO_QUALITY_ULTRA` uses `ssao_adaptive_target`. Default: `ProjectSettings.rendering/environment/ssao/quality`. Forward+ only.

### ssil_adaptive_target
`float` **ssil_adaptive_target** = `0.5`
- `void set_ssil_adaptive_target(value: float)`
- `float get_ssil_adaptive_target()`

The quality target of `RenderingServer.ENV_SSIL_QUALITY_ULTRA`, from `0.0` to `1.0`. Default: `ProjectSettings.rendering/environment/ssil/adaptive_target`. Forward+ only.

### ssil_blur_passes
`int` **ssil_blur_passes** = `4`
- `void set_ssil_blur_passes(value: int)`
- `int get_ssil_blur_passes()`

The number of SSIL blur passes (`0` to `6`). Default: `ProjectSettings.rendering/environment/ssil/blur_passes`. Forward+ only.

### ssil_fadeout_from
`float` **ssil_fadeout_from** = `50.0`
- `void set_ssil_fadeout_from(value: float)`
- `float get_ssil_fadeout_from()`

The distance in meters where SSIL starts to fade out. Default: `ProjectSettings.rendering/environment/ssil/fadeout_from`. Forward+ only.

### ssil_fadeout_to
`float` **ssil_fadeout_to** = `300.0`
- `void set_ssil_fadeout_to(value: float)`
- `float get_ssil_fadeout_to()`

The distance in meters where SSIL has faded out completely. Default: `ProjectSettings.rendering/environment/ssil/fadeout_to`. Forward+ only.

### ssil_half_size
`bool` **ssil_half_size** = `true`
- `void set_ssil_half_size(value: bool)`
- `bool is_ssil_half_size_enabled()`

If `true`, SSIL is rendered at half resolution. Default: `ProjectSettings.rendering/environment/ssil/half_size`. Forward+ only.

### ssil_quality
`RenderingServer.EnvironmentSSILQuality` **ssil_quality** = `2`
- `void set_ssil_quality(value: RenderingServer.EnvironmentSSILQuality)`
- `RenderingServer.EnvironmentSSILQuality get_ssil_quality()`

The quality of screen-space indirect lighting, pushed with `RenderingServer.environment_set_ssil_quality()`. Higher is slower. Default: `ProjectSettings.rendering/environment/ssil/quality`. Forward+ only.

### sss_depth_scale
`float` **sss_depth_scale** = `0.01`
- `void set_sss_depth_scale(value: float)`
- `float get_sss_depth_scale()`

The depth scale of subsurface scattering. Default: `ProjectSettings.rendering/environment/subsurface_scattering/subsurface_scattering_depth_scale`. Forward+ only.

### sss_quality
`RenderingServer.SubSurfaceScatteringQuality` **sss_quality** = `1`
- `void set_sss_quality(value: RenderingServer.SubSurfaceScatteringQuality)`
- `RenderingServer.SubSurfaceScatteringQuality get_sss_quality()`

The quality of subsurface scattering, pushed with `RenderingServer.sub_surface_scattering_set_quality()`. `RenderingServer.SUB_SURFACE_SCATTERING_QUALITY_DISABLED` turns it off. Default: `ProjectSettings.rendering/environment/subsurface_scattering/subsurface_scattering_quality`. Forward+ only.

### sss_scale
`float` **sss_scale** = `0.05`
- `void set_sss_scale(value: float)`
- `float get_sss_scale()`

The screen-space scale of subsurface scattering, pushed with `RenderingServer.sub_surface_scattering_set_scale()`. Default: `ProjectSettings.rendering/environment/subsurface_scattering/subsurface_scattering_scale`. Forward+ only.

### volumetric_fog_use_filter
`bool` **volumetric_fog_use_filter** = `true`
- `void set_volumetric_fog_use_filter(value: bool)`
- `bool is_volumetric_fog_using_filter()`

If `true`, the volumetric fog is blurred to hide the froxel structure, pushed with `RenderingServer.environment_set_volumetric_fog_filter_active()`. Default: `ProjectSettings.rendering/environment/volumetric_fog/use_filter`. Forward+ only.

### volumetric_fog_volume_depth
`int` **volumetric_fog_volume_depth** = `64`
- `void set_volumetric_fog_volume_depth(value: int)`
- `int get_volumetric_fog_volume_depth()`

The depth of the volumetric fog froxel buffer (`16` to `512`). Default: `ProjectSettings.rendering/environment/volumetric_fog/volume_depth`. Forward+ only.

### volumetric_fog_volume_size
`int` **volumetric_fog_volume_size** = `64`
- `void set_volumetric_fog_volume_size(value: int)`
- `int get_volumetric_fog_volume_size()`

The width and height of the volumetric fog froxel buffer (`16` to `512`), pushed with `RenderingServer.environment_set_volumetric_fog_volume_size()`. Higher is sharper and much slower. Default: `ProjectSettings.rendering/environment/volumetric_fog/volume_size`. Forward+ only.

### voxel_gi_quality
`RenderingServer.VoxelGIQuality` **voxel_gi_quality** = `0`
- `void set_voxel_gi_quality(value: RenderingServer.VoxelGIQuality)`
- `RenderingServer.VoxelGIQuality get_voxel_gi_quality()`

The quality of [VoxelGI](https://docs.godotengine.org/en/stable/classes/class_voxelgi.html) (number of cones), pushed with `RenderingServer.voxel_gi_set_quality()`. Default: `ProjectSettings.rendering/global_illumination/voxel_gi/quality`. Forward+ and Mobile.

## Example

**GDScript**
```gdscript
var applied: RenderEffectSettings = RenderEffectSettingsServer.get_applied_settings()
print("SSAO quality: ", applied.ssao_quality, ", SSR allowed: ", applied.allow_ssr)
```

**C#**
```csharp
var applied = (RenderEffectSettings)RenderEffectSettingsServer.Singleton.GetAppliedSettings();
GD.Print("SSAO quality: ", applied.SsaoQuality, ", SSR allowed: ", applied.AllowSsr);
```

## Guides

- [Guide: Render-Effect-Settings](Render-Effect-Settings)
- [Guide: Settings-Servers](Settings-Servers)
