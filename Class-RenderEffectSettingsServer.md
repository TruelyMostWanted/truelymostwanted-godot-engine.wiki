# RenderEffectSettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)

**Inherits:** [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for the quality of SSAO, SSIL, SDFGI, VoxelGI, volumetric fog, subsurface scattering and depth of field, and for player switches that turn environment effects off.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [allow_fog_changed(allowed: `bool`)](#allow_fog_changedallowed-bool)<br>
&emsp;3.2\. [allow_glow_changed(allowed: `bool`)](#allow_glow_changedallowed-bool)<br>
&emsp;3.3\. [allow_ssao_changed(allowed: `bool`)](#allow_ssao_changedallowed-bool)<br>
&emsp;3.4\. [allow_ssil_changed(allowed: `bool`)](#allow_ssil_changedallowed-bool)<br>
&emsp;3.5\. [allow_ssr_changed(allowed: `bool`)](#allow_ssr_changedallowed-bool)<br>
&emsp;3.6\. [allow_volumetric_fog_changed(allowed: `bool`)](#allow_volumetric_fog_changedallowed-bool)<br>
&emsp;3.7\. [brightness_changed(brightness: `float`)](#brightness_changedbrightness-float)<br>
&emsp;3.8\. [contrast_changed(contrast: `float`)](#contrast_changedcontrast-float)<br>
&emsp;3.9\. [saturation_changed(saturation: `float`)](#saturation_changedsaturation-float)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [get_brightness](#get_brightness)<br>
&emsp;4.2\. [get_contrast](#get_contrast)<br>
&emsp;4.3\. [get_dof_blur_quality](#get_dof_blur_quality)<br>
&emsp;4.4\. [get_dof_bokeh_shape](#get_dof_bokeh_shape)<br>
&emsp;4.5\. [get_ignore_group](#get_ignore_group)<br>
&emsp;4.6\. [get_saturation](#get_saturation)<br>
&emsp;4.7\. [get_sdfgi_frames_to_converge](#get_sdfgi_frames_to_converge)<br>
&emsp;4.8\. [get_sdfgi_frames_to_update_light](#get_sdfgi_frames_to_update_light)<br>
&emsp;4.9\. [get_sdfgi_ray_count](#get_sdfgi_ray_count)<br>
&emsp;4.10\. [get_ssao_adaptive_target](#get_ssao_adaptive_target)<br>
&emsp;4.11\. [get_ssao_blur_passes](#get_ssao_blur_passes)<br>
&emsp;4.12\. [get_ssao_fadeout_from](#get_ssao_fadeout_from)<br>
&emsp;4.13\. [get_ssao_fadeout_to](#get_ssao_fadeout_to)<br>
&emsp;4.14\. [get_ssao_quality](#get_ssao_quality)<br>
&emsp;4.15\. [get_ssil_adaptive_target](#get_ssil_adaptive_target)<br>
&emsp;4.16\. [get_ssil_blur_passes](#get_ssil_blur_passes)<br>
&emsp;4.17\. [get_ssil_fadeout_from](#get_ssil_fadeout_from)<br>
&emsp;4.18\. [get_ssil_fadeout_to](#get_ssil_fadeout_to)<br>
&emsp;4.19\. [get_ssil_quality](#get_ssil_quality)<br>
&emsp;4.20\. [get_sss_depth_scale](#get_sss_depth_scale)<br>
&emsp;4.21\. [get_sss_quality](#get_sss_quality)<br>
&emsp;4.22\. [get_sss_scale](#get_sss_scale)<br>
&emsp;4.23\. [get_unsupported_setting_names](#get_unsupported_setting_names)<br>
&emsp;4.24\. [get_volumetric_fog_volume_depth](#get_volumetric_fog_volume_depth)<br>
&emsp;4.25\. [get_volumetric_fog_volume_size](#get_volumetric_fog_volume_size)<br>
&emsp;4.26\. [get_voxel_gi_quality](#get_voxel_gi_quality)<br>
&emsp;4.27\. [is_dof_using_jitter](#is_dof_using_jitter)<br>
&emsp;4.28\. [is_environment_ignored](#is_environment_ignored)<br>
&emsp;4.29\. [is_fog_allowed](#is_fog_allowed)<br>
&emsp;4.30\. [is_glow_allowed](#is_glow_allowed)<br>
&emsp;4.31\. [is_renderer_supported](#is_renderer_supported)<br>
&emsp;4.32\. [is_ssao_allowed](#is_ssao_allowed)<br>
&emsp;4.33\. [is_ssao_half_size_enabled](#is_ssao_half_size_enabled)<br>
&emsp;4.34\. [is_ssil_allowed](#is_ssil_allowed)<br>
&emsp;4.35\. [is_ssil_half_size_enabled](#is_ssil_half_size_enabled)<br>
&emsp;4.36\. [is_ssr_allowed](#is_ssr_allowed)<br>
&emsp;4.37\. [is_volumetric_fog_allowed](#is_volumetric_fog_allowed)<br>
&emsp;4.38\. [is_volumetric_fog_using_filter](#is_volumetric_fog_using_filter)<br>
&emsp;4.39\. [set_allow_fog](#set_allow_fog)<br>
&emsp;4.40\. [set_allow_glow](#set_allow_glow)<br>
&emsp;4.41\. [set_allow_ssao](#set_allow_ssao)<br>
&emsp;4.42\. [set_allow_ssil](#set_allow_ssil)<br>
&emsp;4.43\. [set_allow_ssr](#set_allow_ssr)<br>
&emsp;4.44\. [set_allow_volumetric_fog](#set_allow_volumetric_fog)<br>
&emsp;4.45\. [set_brightness](#set_brightness)<br>
&emsp;4.46\. [set_contrast](#set_contrast)<br>
&emsp;4.47\. [set_dof_blur_quality](#set_dof_blur_quality)<br>
&emsp;4.48\. [set_dof_bokeh_shape](#set_dof_bokeh_shape)<br>
&emsp;4.49\. [set_dof_use_jitter](#set_dof_use_jitter)<br>
&emsp;4.50\. [set_environment_ignored](#set_environment_ignored)<br>
&emsp;4.51\. [set_saturation](#set_saturation)<br>
&emsp;4.52\. [set_sdfgi_frames_to_converge](#set_sdfgi_frames_to_converge)<br>
&emsp;4.53\. [set_sdfgi_frames_to_update_light](#set_sdfgi_frames_to_update_light)<br>
&emsp;4.54\. [set_sdfgi_ray_count](#set_sdfgi_ray_count)<br>
&emsp;4.55\. [set_ssao_adaptive_target](#set_ssao_adaptive_target)<br>
&emsp;4.56\. [set_ssao_blur_passes](#set_ssao_blur_passes)<br>
&emsp;4.57\. [set_ssao_fadeout_from](#set_ssao_fadeout_from)<br>
&emsp;4.58\. [set_ssao_fadeout_to](#set_ssao_fadeout_to)<br>
&emsp;4.59\. [set_ssao_half_size](#set_ssao_half_size)<br>
&emsp;4.60\. [set_ssao_quality](#set_ssao_quality)<br>
&emsp;4.61\. [set_ssil_adaptive_target](#set_ssil_adaptive_target)<br>
&emsp;4.62\. [set_ssil_blur_passes](#set_ssil_blur_passes)<br>
&emsp;4.63\. [set_ssil_fadeout_from](#set_ssil_fadeout_from)<br>
&emsp;4.64\. [set_ssil_fadeout_to](#set_ssil_fadeout_to)<br>
&emsp;4.65\. [set_ssil_half_size](#set_ssil_half_size)<br>
&emsp;4.66\. [set_ssil_quality](#set_ssil_quality)<br>
&emsp;4.67\. [set_sss_depth_scale](#set_sss_depth_scale)<br>
&emsp;4.68\. [set_sss_quality](#set_sss_quality)<br>
&emsp;4.69\. [set_sss_scale](#set_sss_scale)<br>
&emsp;4.70\. [set_volumetric_fog_use_filter](#set_volumetric_fog_use_filter)<br>
&emsp;4.71\. [set_volumetric_fog_volume_depth](#set_volumetric_fog_volume_depth)<br>
&emsp;4.72\. [set_volumetric_fog_volume_size](#set_volumetric_fog_volume_size)<br>
&emsp;4.73\. [set_voxel_gi_quality](#set_voxel_gi_quality)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description


`RenderEffectSettingsServer` is the settings domain `"render_effect"`. It stores two kinds of values for the player, and every value takes effect at once:

- **Effect quality:** the global quality of SSAO, SSIL, SDFGI, [VoxelGI](https://docs.godotengine.org/en/stable/classes/class_voxelgi.html), volumetric fog, subsurface scattering and depth of field, pushed to [RenderingServer](https://docs.godotengine.org/en/stable/classes/class_renderingserver.html) (`RenderingServer.environment_set_ssao_quality()`, `RenderingServer.environment_set_ssil_quality()`, `RenderingServer.environment_set_sdfgi_ray_count()`, `RenderingServer.voxel_gi_set_quality()`, `RenderingServer.environment_set_volumetric_fog_volume_size()`, `RenderingServer.sub_surface_scattering_set_quality()`, `RenderingServer.camera_attributes_set_dof_blur_quality()` and the others). The defaults are the matching project settings.
- **Environment overrides:** switches that turn glow, SSAO, SSIL, screen-space reflections, fog or volumetric fog off in every [Environment](https://docs.godotengine.org/en/stable/classes/class_environment.html) (`allow_*`), and brightness, contrast and saturation that multiply the adjustment of every environment. They are applied at render time (`RenderingServer.environment_set_global_effect_disabled()`, `RenderingServer.environment_set_global_adjustment()`): the [Environment](https://docs.godotengine.org/en/stable/classes/class_environment.html) resources keep the values the level author set, environments of scenes loaded later are covered too, and turning a switch on again restores the authored value. An environment whose author did not enable adjustments counts as `1.0`; the adjustment pass runs for it only while a value differs from `1.0`.

The settings resource is a [RenderEffectSettings](Class-RenderEffectSettings); the file is `user://settings/render_effect.ini` by default, in the format of `ProjectSettings.settings/general/default_format` (or of its domain group `settings/<domain>/`). If it does not exist yet, the file of the former domain name (`user://settings/video_effect.ini`) is read once at startup and written under the new name; the old file is kept. When the game starts, the stored values are applied in `SettingsServer.APPLY_PHASE_SERVERS`, after the renderer has read the project settings.

**Exclusions:** the environment of a [WorldEnvironment](https://docs.godotengine.org/en/stable/classes/class_worldenvironment.html) or [Camera3D](https://docs.godotengine.org/en/stable/classes/class_camera3d.html) in the group `get_ignore_group()` (`ignore_quality_settings`) is not affected by the overrides; `set_environment_ignored()` does the same from code.

**Renderers:** SSAO, SSIL, SDFGI, screen-space reflections, volumetric fog and subsurface scattering exist in the Forward+ renderer only; [VoxelGI](https://docs.godotengine.org/en/stable/classes/class_voxelgi.html) and depth of field in Forward+ and Mobile. Glow, fog and the adjustments work in every renderer, also in the Compatibility renderer (default in the Web export). [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported) returns `false` for values the current renderer ignores and `get_unsupported_setting_names()` lists them, so that a settings menu can hide them. Such values are still stored, but not pushed; a warning names them once.

Values out of range are clamped with a warning (for example `ssao_adaptive_target` `0` to `1`, `volumetric_fog_volume_size` `16` to `512`, `brightness` `0.01` to `8`). An enum value out of range is replaced by the default.

**Note:** In C#, the static class `RenderEffectSettingsServer` only has the methods of this class. The methods of [SettingsServer](Class-SettingsServer) are called through `RenderEffectSettingsServer.Singleton`.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/render_effect_settings_server.hpp>

RenderEffectSettingsServer *effects = RenderEffectSettingsServer::get_singleton();
effects->set_ssao_quality(RenderingServer::ENV_SSAO_QUALITY_LOW);
effects->set_allow_ssr(false);
effects->set_brightness(1.1);
```

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `float` | [get_brightness](#get_brightness)() const |
| 0.1.0 | `float` | [get_contrast](#get_contrast)() const |
| 0.1.0 | `RenderingServer.DOFBlurQuality` | [get_dof_blur_quality](#get_dof_blur_quality)() const |
| 0.1.0 | `RenderingServer.DOFBokehShape` | [get_dof_bokeh_shape](#get_dof_bokeh_shape)() const |
| 0.1.0 | `StringName` | [get_ignore_group](#get_ignore_group)() static |
| 0.1.0 | `float` | [get_saturation](#get_saturation)() const |
| 0.1.0 | `RenderingServer.EnvironmentSDFGIFramesToConverge` | [get_sdfgi_frames_to_converge](#get_sdfgi_frames_to_converge)() const |
| 0.1.0 | `RenderingServer.EnvironmentSDFGIFramesToUpdateLight` | [get_sdfgi_frames_to_update_light](#get_sdfgi_frames_to_update_light)() const |
| 0.1.0 | `RenderingServer.EnvironmentSDFGIRayCount` | [get_sdfgi_ray_count](#get_sdfgi_ray_count)() const |
| 0.1.0 | `float` | [get_ssao_adaptive_target](#get_ssao_adaptive_target)() const |
| 0.1.0 | `int` | [get_ssao_blur_passes](#get_ssao_blur_passes)() const |
| 0.1.0 | `float` | [get_ssao_fadeout_from](#get_ssao_fadeout_from)() const |
| 0.1.0 | `float` | [get_ssao_fadeout_to](#get_ssao_fadeout_to)() const |
| 0.1.0 | `RenderingServer.EnvironmentSSAOQuality` | [get_ssao_quality](#get_ssao_quality)() const |
| 0.1.0 | `float` | [get_ssil_adaptive_target](#get_ssil_adaptive_target)() const |
| 0.1.0 | `int` | [get_ssil_blur_passes](#get_ssil_blur_passes)() const |
| 0.1.0 | `float` | [get_ssil_fadeout_from](#get_ssil_fadeout_from)() const |
| 0.1.0 | `float` | [get_ssil_fadeout_to](#get_ssil_fadeout_to)() const |
| 0.1.0 | `RenderingServer.EnvironmentSSILQuality` | [get_ssil_quality](#get_ssil_quality)() const |
| 0.1.0 | `float` | [get_sss_depth_scale](#get_sss_depth_scale)() const |
| 0.1.0 | `RenderingServer.SubSurfaceScatteringQuality` | [get_sss_quality](#get_sss_quality)() const |
| 0.1.0 | `float` | [get_sss_scale](#get_sss_scale)() const |
| 0.1.0 | `PackedStringArray` | [get_unsupported_setting_names](#get_unsupported_setting_names)() const |
| 0.1.0 | `int` | [get_volumetric_fog_volume_depth](#get_volumetric_fog_volume_depth)() const |
| 0.1.0 | `int` | [get_volumetric_fog_volume_size](#get_volumetric_fog_volume_size)() const |
| 0.1.0 | `RenderingServer.VoxelGIQuality` | [get_voxel_gi_quality](#get_voxel_gi_quality)() const |
| 0.1.0 | `bool` | [is_dof_using_jitter](#is_dof_using_jitter)() const |
| 0.1.0 | `bool` | [is_environment_ignored](#is_environment_ignored)(environment: `Environment`) const |
| 0.1.0 | `bool` | [is_fog_allowed](#is_fog_allowed)() const |
| 0.1.0 | `bool` | [is_glow_allowed](#is_glow_allowed)() const |
| 0.1.0 | `bool` | [is_renderer_supported](#is_renderer_supported)(name: `StringName`) static |
| 0.1.0 | `bool` | [is_ssao_allowed](#is_ssao_allowed)() const |
| 0.1.0 | `bool` | [is_ssao_half_size_enabled](#is_ssao_half_size_enabled)() const |
| 0.1.0 | `bool` | [is_ssil_allowed](#is_ssil_allowed)() const |
| 0.1.0 | `bool` | [is_ssil_half_size_enabled](#is_ssil_half_size_enabled)() const |
| 0.1.0 | `bool` | [is_ssr_allowed](#is_ssr_allowed)() const |
| 0.1.0 | `bool` | [is_volumetric_fog_allowed](#is_volumetric_fog_allowed)() const |
| 0.1.0 | `bool` | [is_volumetric_fog_using_filter](#is_volumetric_fog_using_filter)() const |
| 0.1.0 | `void` | [set_allow_fog](#set_allow_fog)(allowed: `bool`) |
| 0.1.0 | `void` | [set_allow_glow](#set_allow_glow)(allowed: `bool`) |
| 0.1.0 | `void` | [set_allow_ssao](#set_allow_ssao)(allowed: `bool`) |
| 0.1.0 | `void` | [set_allow_ssil](#set_allow_ssil)(allowed: `bool`) |
| 0.1.0 | `void` | [set_allow_ssr](#set_allow_ssr)(allowed: `bool`) |
| 0.1.0 | `void` | [set_allow_volumetric_fog](#set_allow_volumetric_fog)(allowed: `bool`) |
| 0.1.0 | `void` | [set_brightness](#set_brightness)(brightness: `float`) |
| 0.1.0 | `void` | [set_contrast](#set_contrast)(contrast: `float`) |
| 0.1.0 | `void` | [set_dof_blur_quality](#set_dof_blur_quality)(quality: `RenderingServer.DOFBlurQuality`) |
| 0.1.0 | `void` | [set_dof_bokeh_shape](#set_dof_bokeh_shape)(shape: `RenderingServer.DOFBokehShape`) |
| 0.1.0 | `void` | [set_dof_use_jitter](#set_dof_use_jitter)(enabled: `bool`) |
| 0.1.0 | `void` | [set_environment_ignored](#set_environment_ignored)(environment: `Environment`, ignored: `bool`) |
| 0.1.0 | `void` | [set_saturation](#set_saturation)(saturation: `float`) |
| 0.1.0 | `void` | [set_sdfgi_frames_to_converge](#set_sdfgi_frames_to_converge)(frames: `RenderingServer.EnvironmentSDFGIFramesToConverge`) |
| 0.1.0 | `void` | [set_sdfgi_frames_to_update_light](#set_sdfgi_frames_to_update_light)(frames: `RenderingServer.EnvironmentSDFGIFramesToUpdateLight`) |
| 0.1.0 | `void` | [set_sdfgi_ray_count](#set_sdfgi_ray_count)(ray_count: `RenderingServer.EnvironmentSDFGIRayCount`) |
| 0.1.0 | `void` | [set_ssao_adaptive_target](#set_ssao_adaptive_target)(target: `float`) |
| 0.1.0 | `void` | [set_ssao_blur_passes](#set_ssao_blur_passes)(passes: `int`) |
| 0.1.0 | `void` | [set_ssao_fadeout_from](#set_ssao_fadeout_from)(distance: `float`) |
| 0.1.0 | `void` | [set_ssao_fadeout_to](#set_ssao_fadeout_to)(distance: `float`) |
| 0.1.0 | `void` | [set_ssao_half_size](#set_ssao_half_size)(enabled: `bool`) |
| 0.1.0 | `void` | [set_ssao_quality](#set_ssao_quality)(quality: `RenderingServer.EnvironmentSSAOQuality`) |
| 0.1.0 | `void` | [set_ssil_adaptive_target](#set_ssil_adaptive_target)(target: `float`) |
| 0.1.0 | `void` | [set_ssil_blur_passes](#set_ssil_blur_passes)(passes: `int`) |
| 0.1.0 | `void` | [set_ssil_fadeout_from](#set_ssil_fadeout_from)(distance: `float`) |
| 0.1.0 | `void` | [set_ssil_fadeout_to](#set_ssil_fadeout_to)(distance: `float`) |
| 0.1.0 | `void` | [set_ssil_half_size](#set_ssil_half_size)(enabled: `bool`) |
| 0.1.0 | `void` | [set_ssil_quality](#set_ssil_quality)(quality: `RenderingServer.EnvironmentSSILQuality`) |
| 0.1.0 | `void` | [set_sss_depth_scale](#set_sss_depth_scale)(scale: `float`) |
| 0.1.0 | `void` | [set_sss_quality](#set_sss_quality)(quality: `RenderingServer.SubSurfaceScatteringQuality`) |
| 0.1.0 | `void` | [set_sss_scale](#set_sss_scale)(scale: `float`) |
| 0.1.0 | `void` | [set_volumetric_fog_use_filter](#set_volumetric_fog_use_filter)(enabled: `bool`) |
| 0.1.0 | `void` | [set_volumetric_fog_volume_depth](#set_volumetric_fog_volume_depth)(depth: `int`) |
| 0.1.0 | `void` | [set_volumetric_fog_volume_size](#set_volumetric_fog_volume_size)(size: `int`) |
| 0.1.0 | `void` | [set_voxel_gi_quality](#set_voxel_gi_quality)(quality: `RenderingServer.VoxelGIQuality`) |

## Signals


### allow_fog_changed(allowed: `bool`)

Emitted once when a changed [`RenderEffectSettings.allow_fog`](Class-RenderEffectSettings#allow_fog) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### allow_glow_changed(allowed: `bool`)

Emitted once when a changed [`RenderEffectSettings.allow_glow`](Class-RenderEffectSettings#allow_glow) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it for effects the game draws itself instead of the [Environment](https://docs.godotengine.org/en/stable/classes/class_environment.html) glow.

### allow_ssao_changed(allowed: `bool`)

Emitted once when a changed [`RenderEffectSettings.allow_ssao`](Class-RenderEffectSettings#allow_ssao) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### allow_ssil_changed(allowed: `bool`)

Emitted once when a changed [`RenderEffectSettings.allow_ssil`](Class-RenderEffectSettings#allow_ssil) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### allow_ssr_changed(allowed: `bool`)

Emitted once when a changed [`RenderEffectSettings.allow_ssr`](Class-RenderEffectSettings#allow_ssr) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### allow_volumetric_fog_changed(allowed: `bool`)

Emitted once when a changed [`RenderEffectSettings.allow_volumetric_fog`](Class-RenderEffectSettings#allow_volumetric_fog) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### brightness_changed(brightness: `float`)

Emitted once when a changed [`RenderEffectSettings.brightness`](Class-RenderEffectSettings#brightness) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it for a post-processing shader of the game.

### contrast_changed(contrast: `float`)

Emitted once when a changed [`RenderEffectSettings.contrast`](Class-RenderEffectSettings#contrast) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### saturation_changed(saturation: `float`)

Emitted once when a changed [`RenderEffectSettings.saturation`](Class-RenderEffectSettings#saturation) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

## Method Descriptions


### get_brightness
`float` **get_brightness**() const

Returns [`RenderEffectSettings.brightness`](Class-RenderEffectSettings#brightness).

### get_contrast
`float` **get_contrast**() const

Returns [`RenderEffectSettings.contrast`](Class-RenderEffectSettings#contrast).

### get_dof_blur_quality
`RenderingServer.DOFBlurQuality` **get_dof_blur_quality**() const

Returns [`RenderEffectSettings.dof_blur_quality`](Class-RenderEffectSettings#dof_blur_quality).

### get_dof_bokeh_shape
`RenderingServer.DOFBokehShape` **get_dof_bokeh_shape**() const

Returns [`RenderEffectSettings.dof_bokeh_shape`](Class-RenderEffectSettings#dof_bokeh_shape).

### get_ignore_group
`StringName` **get_ignore_group**() static

Returns the group `&"ignore_quality_settings"`. The environment of a [WorldEnvironment](https://docs.godotengine.org/en/stable/classes/class_worldenvironment.html) or [Camera3D](https://docs.godotengine.org/en/stable/classes/class_camera3d.html) in this group is excluded from the environment overrides when the node enters the tree (see `set_environment_ignored()`).

### get_saturation
`float` **get_saturation**() const

Returns [`RenderEffectSettings.saturation`](Class-RenderEffectSettings#saturation).

### get_sdfgi_frames_to_converge
`RenderingServer.EnvironmentSDFGIFramesToConverge` **get_sdfgi_frames_to_converge**() const

Returns [`RenderEffectSettings.sdfgi_frames_to_converge`](Class-RenderEffectSettings#sdfgi_frames_to_converge).

### get_sdfgi_frames_to_update_light
`RenderingServer.EnvironmentSDFGIFramesToUpdateLight` **get_sdfgi_frames_to_update_light**() const

Returns [`RenderEffectSettings.sdfgi_frames_to_update_light`](Class-RenderEffectSettings#sdfgi_frames_to_update_light).

### get_sdfgi_ray_count
`RenderingServer.EnvironmentSDFGIRayCount` **get_sdfgi_ray_count**() const

Returns [`RenderEffectSettings.sdfgi_ray_count`](Class-RenderEffectSettings#sdfgi_ray_count).

### get_ssao_adaptive_target
`float` **get_ssao_adaptive_target**() const

Returns [`RenderEffectSettings.ssao_adaptive_target`](Class-RenderEffectSettings#ssao_adaptive_target).

### get_ssao_blur_passes
`int` **get_ssao_blur_passes**() const

Returns [`RenderEffectSettings.ssao_blur_passes`](Class-RenderEffectSettings#ssao_blur_passes).

### get_ssao_fadeout_from
`float` **get_ssao_fadeout_from**() const

Returns [`RenderEffectSettings.ssao_fadeout_from`](Class-RenderEffectSettings#ssao_fadeout_from).

### get_ssao_fadeout_to
`float` **get_ssao_fadeout_to**() const

Returns [`RenderEffectSettings.ssao_fadeout_to`](Class-RenderEffectSettings#ssao_fadeout_to).

### get_ssao_quality
`RenderingServer.EnvironmentSSAOQuality` **get_ssao_quality**() const

Returns [`RenderEffectSettings.ssao_quality`](Class-RenderEffectSettings#ssao_quality).

### get_ssil_adaptive_target
`float` **get_ssil_adaptive_target**() const

Returns [`RenderEffectSettings.ssil_adaptive_target`](Class-RenderEffectSettings#ssil_adaptive_target).

### get_ssil_blur_passes
`int` **get_ssil_blur_passes**() const

Returns [`RenderEffectSettings.ssil_blur_passes`](Class-RenderEffectSettings#ssil_blur_passes).

### get_ssil_fadeout_from
`float` **get_ssil_fadeout_from**() const

Returns [`RenderEffectSettings.ssil_fadeout_from`](Class-RenderEffectSettings#ssil_fadeout_from).

### get_ssil_fadeout_to
`float` **get_ssil_fadeout_to**() const

Returns [`RenderEffectSettings.ssil_fadeout_to`](Class-RenderEffectSettings#ssil_fadeout_to).

### get_ssil_quality
`RenderingServer.EnvironmentSSILQuality` **get_ssil_quality**() const

Returns [`RenderEffectSettings.ssil_quality`](Class-RenderEffectSettings#ssil_quality).

### get_sss_depth_scale
`float` **get_sss_depth_scale**() const

Returns [`RenderEffectSettings.sss_depth_scale`](Class-RenderEffectSettings#sss_depth_scale).

### get_sss_quality
`RenderingServer.SubSurfaceScatteringQuality` **get_sss_quality**() const

Returns [`RenderEffectSettings.sss_quality`](Class-RenderEffectSettings#sss_quality).

### get_sss_scale
`float` **get_sss_scale**() const

Returns [`RenderEffectSettings.sss_scale`](Class-RenderEffectSettings#sss_scale).

### get_unsupported_setting_names
`PackedStringArray` **get_unsupported_setting_names**() const

Returns the names of the values the current renderer ignores (see [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported)), for example to gray them out in a settings menu.

### get_volumetric_fog_volume_depth
`int` **get_volumetric_fog_volume_depth**() const

Returns [`RenderEffectSettings.volumetric_fog_volume_depth`](Class-RenderEffectSettings#volumetric_fog_volume_depth).

### get_volumetric_fog_volume_size
`int` **get_volumetric_fog_volume_size**() const

Returns [`RenderEffectSettings.volumetric_fog_volume_size`](Class-RenderEffectSettings#volumetric_fog_volume_size).

### get_voxel_gi_quality
`RenderingServer.VoxelGIQuality` **get_voxel_gi_quality**() const

Returns [`RenderEffectSettings.voxel_gi_quality`](Class-RenderEffectSettings#voxel_gi_quality).

### is_dof_using_jitter
`bool` **is_dof_using_jitter**() const

Returns [`RenderEffectSettings.dof_use_jitter`](Class-RenderEffectSettings#dof_use_jitter).

### is_environment_ignored
`bool` **is_environment_ignored**(environment: `Environment`) const

Returns `true` if `environment` is excluded from the environment overrides.

### is_fog_allowed
`bool` **is_fog_allowed**() const

Returns [`RenderEffectSettings.allow_fog`](Class-RenderEffectSettings#allow_fog).

### is_glow_allowed
`bool` **is_glow_allowed**() const

Returns [`RenderEffectSettings.allow_glow`](Class-RenderEffectSettings#allow_glow).

### is_renderer_supported
`bool` **is_renderer_supported**(name: `StringName`) static

Returns `true` if the current renderer uses the value `name`. Does not check that the domain has such a value.

### is_ssao_allowed
`bool` **is_ssao_allowed**() const

Returns [`RenderEffectSettings.allow_ssao`](Class-RenderEffectSettings#allow_ssao).

### is_ssao_half_size_enabled
`bool` **is_ssao_half_size_enabled**() const

Returns [`RenderEffectSettings.ssao_half_size`](Class-RenderEffectSettings#ssao_half_size).

### is_ssil_allowed
`bool` **is_ssil_allowed**() const

Returns [`RenderEffectSettings.allow_ssil`](Class-RenderEffectSettings#allow_ssil).

### is_ssil_half_size_enabled
`bool` **is_ssil_half_size_enabled**() const

Returns [`RenderEffectSettings.ssil_half_size`](Class-RenderEffectSettings#ssil_half_size).

### is_ssr_allowed
`bool` **is_ssr_allowed**() const

Returns [`RenderEffectSettings.allow_ssr`](Class-RenderEffectSettings#allow_ssr).

### is_volumetric_fog_allowed
`bool` **is_volumetric_fog_allowed**() const

Returns [`RenderEffectSettings.allow_volumetric_fog`](Class-RenderEffectSettings#allow_volumetric_fog).

### is_volumetric_fog_using_filter
`bool` **is_volumetric_fog_using_filter**() const

Returns [`RenderEffectSettings.volumetric_fog_use_filter`](Class-RenderEffectSettings#volumetric_fog_use_filter).

### set_allow_fog
`void` **set_allow_fog**(allowed: `bool`)

Sets [`RenderEffectSettings.allow_fog`](Class-RenderEffectSettings#allow_fog). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_allow_glow
`void` **set_allow_glow**(allowed: `bool`)

Sets [`RenderEffectSettings.allow_glow`](Class-RenderEffectSettings#allow_glow). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_allow_ssao
`void` **set_allow_ssao**(allowed: `bool`)

Sets [`RenderEffectSettings.allow_ssao`](Class-RenderEffectSettings#allow_ssao). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_allow_ssil
`void` **set_allow_ssil**(allowed: `bool`)

Sets [`RenderEffectSettings.allow_ssil`](Class-RenderEffectSettings#allow_ssil). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_allow_ssr
`void` **set_allow_ssr**(allowed: `bool`)

Sets [`RenderEffectSettings.allow_ssr`](Class-RenderEffectSettings#allow_ssr). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_allow_volumetric_fog
`void` **set_allow_volumetric_fog**(allowed: `bool`)

Sets [`RenderEffectSettings.allow_volumetric_fog`](Class-RenderEffectSettings#allow_volumetric_fog). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_brightness
`void` **set_brightness**(brightness: `float`)

Sets [`RenderEffectSettings.brightness`](Class-RenderEffectSettings#brightness). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_contrast
`void` **set_contrast**(contrast: `float`)

Sets [`RenderEffectSettings.contrast`](Class-RenderEffectSettings#contrast). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_dof_blur_quality
`void` **set_dof_blur_quality**(quality: `RenderingServer.DOFBlurQuality`)

Sets [`RenderEffectSettings.dof_blur_quality`](Class-RenderEffectSettings#dof_blur_quality). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_dof_bokeh_shape
`void` **set_dof_bokeh_shape**(shape: `RenderingServer.DOFBokehShape`)

Sets [`RenderEffectSettings.dof_bokeh_shape`](Class-RenderEffectSettings#dof_bokeh_shape). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_dof_use_jitter
`void` **set_dof_use_jitter**(enabled: `bool`)

Sets [`RenderEffectSettings.dof_use_jitter`](Class-RenderEffectSettings#dof_use_jitter). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_environment_ignored
`void` **set_environment_ignored**(environment: `Environment`, ignored: `bool`)

If `ignored` is `true`, `environment` is not affected by the `allow_*` switches and the brightness, contrast and saturation of this domain (see `RenderingServer.environment_set_ignore_global_overrides()`), for example the environment of a menu background or a character preview. The flag belongs to the resource: every node that uses it is excluded.

### set_saturation
`void` **set_saturation**(saturation: `float`)

Sets [`RenderEffectSettings.saturation`](Class-RenderEffectSettings#saturation). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_sdfgi_frames_to_converge
`void` **set_sdfgi_frames_to_converge**(frames: `RenderingServer.EnvironmentSDFGIFramesToConverge`)

Sets [`RenderEffectSettings.sdfgi_frames_to_converge`](Class-RenderEffectSettings#sdfgi_frames_to_converge). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_sdfgi_frames_to_update_light
`void` **set_sdfgi_frames_to_update_light**(frames: `RenderingServer.EnvironmentSDFGIFramesToUpdateLight`)

Sets [`RenderEffectSettings.sdfgi_frames_to_update_light`](Class-RenderEffectSettings#sdfgi_frames_to_update_light). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_sdfgi_ray_count
`void` **set_sdfgi_ray_count**(ray_count: `RenderingServer.EnvironmentSDFGIRayCount`)

Sets [`RenderEffectSettings.sdfgi_ray_count`](Class-RenderEffectSettings#sdfgi_ray_count). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_ssao_adaptive_target
`void` **set_ssao_adaptive_target**(target: `float`)

Sets [`RenderEffectSettings.ssao_adaptive_target`](Class-RenderEffectSettings#ssao_adaptive_target). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_ssao_blur_passes
`void` **set_ssao_blur_passes**(passes: `int`)

Sets [`RenderEffectSettings.ssao_blur_passes`](Class-RenderEffectSettings#ssao_blur_passes). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_ssao_fadeout_from
`void` **set_ssao_fadeout_from**(distance: `float`)

Sets [`RenderEffectSettings.ssao_fadeout_from`](Class-RenderEffectSettings#ssao_fadeout_from). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_ssao_fadeout_to
`void` **set_ssao_fadeout_to**(distance: `float`)

Sets [`RenderEffectSettings.ssao_fadeout_to`](Class-RenderEffectSettings#ssao_fadeout_to). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_ssao_half_size
`void` **set_ssao_half_size**(enabled: `bool`)

Sets [`RenderEffectSettings.ssao_half_size`](Class-RenderEffectSettings#ssao_half_size). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_ssao_quality
`void` **set_ssao_quality**(quality: `RenderingServer.EnvironmentSSAOQuality`)

Sets [`RenderEffectSettings.ssao_quality`](Class-RenderEffectSettings#ssao_quality). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_ssil_adaptive_target
`void` **set_ssil_adaptive_target**(target: `float`)

Sets [`RenderEffectSettings.ssil_adaptive_target`](Class-RenderEffectSettings#ssil_adaptive_target). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_ssil_blur_passes
`void` **set_ssil_blur_passes**(passes: `int`)

Sets [`RenderEffectSettings.ssil_blur_passes`](Class-RenderEffectSettings#ssil_blur_passes). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_ssil_fadeout_from
`void` **set_ssil_fadeout_from**(distance: `float`)

Sets [`RenderEffectSettings.ssil_fadeout_from`](Class-RenderEffectSettings#ssil_fadeout_from). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_ssil_fadeout_to
`void` **set_ssil_fadeout_to**(distance: `float`)

Sets [`RenderEffectSettings.ssil_fadeout_to`](Class-RenderEffectSettings#ssil_fadeout_to). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_ssil_half_size
`void` **set_ssil_half_size**(enabled: `bool`)

Sets [`RenderEffectSettings.ssil_half_size`](Class-RenderEffectSettings#ssil_half_size). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_ssil_quality
`void` **set_ssil_quality**(quality: `RenderingServer.EnvironmentSSILQuality`)

Sets [`RenderEffectSettings.ssil_quality`](Class-RenderEffectSettings#ssil_quality). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_sss_depth_scale
`void` **set_sss_depth_scale**(scale: `float`)

Sets [`RenderEffectSettings.sss_depth_scale`](Class-RenderEffectSettings#sss_depth_scale). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_sss_quality
`void` **set_sss_quality**(quality: `RenderingServer.SubSurfaceScatteringQuality`)

Sets [`RenderEffectSettings.sss_quality`](Class-RenderEffectSettings#sss_quality). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_sss_scale
`void` **set_sss_scale**(scale: `float`)

Sets [`RenderEffectSettings.sss_scale`](Class-RenderEffectSettings#sss_scale). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_volumetric_fog_use_filter
`void` **set_volumetric_fog_use_filter**(enabled: `bool`)

Sets [`RenderEffectSettings.volumetric_fog_use_filter`](Class-RenderEffectSettings#volumetric_fog_use_filter). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_volumetric_fog_volume_depth
`void` **set_volumetric_fog_volume_depth**(depth: `int`)

Sets [`RenderEffectSettings.volumetric_fog_volume_depth`](Class-RenderEffectSettings#volumetric_fog_volume_depth). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_volumetric_fog_volume_size
`void` **set_volumetric_fog_volume_size**(size: `int`)

Sets [`RenderEffectSettings.volumetric_fog_volume_size`](Class-RenderEffectSettings#volumetric_fog_volume_size). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

### set_voxel_gi_quality
`void` **set_voxel_gi_quality**(quality: `RenderingServer.VoxelGIQuality`)

Sets [`RenderEffectSettings.voxel_gi_quality`](Class-RenderEffectSettings#voxel_gi_quality). Takes effect at once in `SettingsServer.APPLY_MODE_IMMEDIATE`.

## Example

**GDScript**
```gdscript
func _ready():
	$SsaoQuality.selected = RenderEffectSettingsServer.get_ssao_quality()
	$Reflections.button_pressed = RenderEffectSettingsServer.is_ssr_allowed()
	$Reflections.visible = RenderEffectSettingsServer.is_value_supported(&"allow_ssr")

func _on_reflections_toggled(pressed):
	RenderEffectSettingsServer.set_allow_ssr(pressed)

func _on_brightness_value_changed(value):
	RenderEffectSettingsServer.set_brightness(value)
```

**C#**
```csharp
public override void _Ready()
{
    GetNode<OptionButton>("SsaoQuality").Selected = (int)RenderEffectSettingsServer.GetSsaoQuality();
    GetNode<CheckBox>("Reflections").ButtonPressed = RenderEffectSettingsServer.IsSsrAllowed();
    // Methods of the base class are called through Singleton.
    GetNode<CheckBox>("Reflections").Visible = RenderEffectSettingsServer.Singleton.IsValueSupported("allow_ssr");
}

private void OnReflectionsToggled(bool pressed)
{
    RenderEffectSettingsServer.SetAllowSsr(pressed);
}
```

## Guides

- [Guide: Render-Effect-Settings](Render-Effect-Settings)
- [Guide: Settings-Servers](Settings-Servers)
