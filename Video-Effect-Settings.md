# Video effect settings

`VideoEffectSettingsServer` (domain `video_effect`) covers environment effects: the quality of SSAO, SSIL, SDFGI, VoxelGI, volumetric fog, subsurface scattering and depth of field, plus player switches that turn effects off in every `Environment` (fog, glow, SSAO, SSIL, SSR, volumetric fog) and global brightness, contrast and saturation. It applies to `RenderingServer` in `APPLY_PHASE_SERVERS`, after the renderer has read the project settings, before the main scene.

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

Read, change, apply and save through the server. Every value takes effect at once in the default apply mode. In C#, the methods of `SettingsServer` go through `Singleton`.

**GDScript**
```gdscript
VideoEffectSettingsServer.apply_mode = SettingsServer.APPLY_MODE_MANUAL  # optional, default applies at once
print(VideoEffectSettingsServer.get_ssao_quality())                       # read
VideoEffectSettingsServer.set_ssao_quality(RenderingServer.ENV_SSAO_QUALITY_LOW)  # change (pending)
VideoEffectSettingsServer.set_allow_ssr(false)
VideoEffectSettingsServer.set_brightness(1.1)
VideoEffectSettingsServer.apply()
VideoEffectSettingsServer.save()
```

**C#**
```csharp
VideoEffectSettingsServer.Singleton.ApplyMode = SettingsServer.ApplyModeEnum.Manual;
GD.Print(VideoEffectSettingsServer.GetSsaoQuality());
VideoEffectSettingsServer.SetSsaoQuality(RenderingServer.EnvironmentSsaoQuality.Low);
VideoEffectSettingsServer.SetAllowSsr(false);
VideoEffectSettingsServer.SetBrightness(1.1f);
VideoEffectSettingsServer.Singleton.Apply();
VideoEffectSettingsServer.Singleton.Save();
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_effect_settings_server.hpp>
using namespace godot;

VideoEffectSettingsServer *effects = VideoEffectSettingsServer::get_singleton();
effects->set_apply_mode(SettingsServer::APPLY_MODE_MANUAL);
effects->set_ssao_quality(RenderingServer::ENV_SSAO_QUALITY_LOW);
effects->set_allow_ssr(false);
effects->set_brightness(1.1);
effects->apply();
effects->save();
```

## Values

One record, `VideoEffectSettings`. Defaults are the matching project settings (`rendering/environment/*`, `rendering/global_illumination/*`, `rendering/camera/depth_of_field/*`, with feature overrides); the switches default to allowed and the adjustments to `1.0`. Values out of range are clamped with a warning. `get_unsupported_setting_names()` lists what the running renderer ignores.

| Name | Type | Default | Applied to | Restart | Unsupported on |
|---|---|---|---|---|---|
| `allow_fog`, `allow_glow` | `bool` | `true` | `RenderingServer.environment_set_global_effect_disabled()` for every environment | no | - (Compatibility and Web support fog and glow) |
| `allow_ssao`, `allow_ssil`, `allow_ssr`, `allow_volumetric_fog` | `bool` | `true` | same | no | Mobile, Compatibility, Web (Forward+ only) |
| `brightness`, `contrast`, `saturation` | `float`, 0.01 to 8 | `1.0` | `RenderingServer.environment_set_global_adjustment()`, multiplies every environment | no | - |
| `ssao_quality`, `ssil_quality` | `RenderingServer.EnvironmentSSAOQuality` / `...SSILQuality` | `2` | `environment_set_ssao_quality()`, `..._ssil_quality()` | no | Forward+ only |
| `ssao_*`, `ssil_*` (`adaptive_target` 0 to 1, `blur_passes` 0 to 6, `fadeout_from`, `fadeout_to`, `half_size`) | `float`, `int`, `bool` | `0.5`, `2`/`4`, `50`, `300`, `true` | same calls | no | Forward+ only |
| `sdfgi_ray_count`, `sdfgi_frames_to_converge`, `sdfgi_frames_to_update_light` | enums | `1`, `5`, `2` | `environment_set_sdfgi_*()` | no | Forward+ only |
| `voxel_gi_quality` | `RenderingServer.VoxelGIQuality` | `0` | `voxel_gi_set_quality()` | no | Compatibility, Web |
| `volumetric_fog_volume_size`, `volumetric_fog_volume_depth` | `int`, 16 to 512 | `64`, `64` | `environment_set_volumetric_fog_volume_size()` | no | Forward+ only |
| `volumetric_fog_use_filter` | `bool` | `true` | `environment_set_volumetric_fog_filter_active()` | no | Forward+ only |
| `sss_quality`, `sss_scale`, `sss_depth_scale` | enum, `float` | `1`, `0.05`, `0.01` | `sub_surface_scattering_set_*()` | no | Forward+ only |
| `dof_blur_quality`, `dof_bokeh_shape`, `dof_use_jitter` | enum, enum, `bool` | `1`, `1`, `false` | `camera_attributes_set_dof_blur_*()` | no | Compatibility, Web |


## Methods worth knowing

| Method | Use |
|---|---|
| `is_ssao_allowed()` / `set_allow_ssao()` (same for fog, glow, ssil, ssr, volumetric fog) | effect switches |
| `get/set_brightness()`, `get/set_contrast()`, `get/set_saturation()` | global adjustments |
| `get/set_ssao_quality()`, `get/set_voxel_gi_quality()`, `get/set_sss_quality()`, `get/set_dof_blur_quality()` ... | quality values, one getter and setter per value |
| `set_environment_ignored(environment, ignored)`, `is_environment_ignored()` | exclude an `Environment` (for example a menu preview) from the switches and adjustments; `get_ignore_group()` names the group |
| `get_unsupported_setting_names()`, `is_renderer_supported(name)` | gray out what the renderer ignores |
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

| | |
|---|---|
| File | `user://settings/video_effect.ini` |
| Format | one record: INI (default), JSON, XML or TOML, never CSV |
| Project defaults | the project settings listed above; a resource in `settings/defaults/video_effect` replaces them |

Order of precedence: player's file > project settings; there are no command-line options.

<!-- storage: per-domain path pending #15 -->

Other project settings: `settings/storage/format` (INI by default), `settings/storage/autosave` (default `true`, saves at the end of the frame after a change). All settings of the base: [Settings-Servers](Settings-Servers#project-settings).

## Notes

- Grouped `RenderingServer` calls (all SSAO values, all SSIL values, volume size and depth, SSS scale and depth scale, DoF quality and jitter) are sent with the current values of the whole group.
- `RenderingServer` has no getters for these global values: `read_from_engine()` keeps what the domain pushed.
- Turning fog off can reveal geometry the level hides in fog.
- Platforms: Windows, Linux and macOS support everything with Forward+; Android and iOS (Mobile renderer) support VoxelGI quality, depth of field, glow, fog and the adjustments; the Web (Compatibility) supports glow, fog and the adjustments, the rest is stored and listed by `get_unsupported_setting_names()`.

## UI binding

Quality option buttons and effect check boxes call the typed setters; hide options listed by `get_unsupported_setting_names()`. Menus with Apply and Cancel, confirmation dialogs and option lists: [Settings-Servers](Settings-Servers#apply-modes-and-the-options-menu).

Classes: [VideoEffectSettingsServer](Class-VideoEffectSettingsServer), [VideoEffectSettings](Class-VideoEffectSettings), [SettingsServer](Class-SettingsServer). See also [Video-Quality-Settings](Video-Quality-Settings), [Video-Texture-Settings](Video-Texture-Settings).
Issue: #24
