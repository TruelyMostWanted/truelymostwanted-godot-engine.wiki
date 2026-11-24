# Video quality settings

`VideoQualitySettingsServer` (domain `video_quality`) covers the render quality of a viewport: 3D scaling (render scale, FSR, MetalFX), mesh LOD threshold, MSAA, screen-space anti-aliasing, TAA, debanding, variable rate shading and occlusion culling. It applies to the root viewport (and viewports in its group) as `Viewport` properties, plus two global `RenderingServer` occlusion values, in `APPLY_PHASE_SCENE`: after the root viewport has its project values, before the main scene loads.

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

Read, change, apply and save through the server. In C#, the methods of `SettingsServer` (`apply()`, `save()`, `apply_mode`) go through `Singleton`.

**GDScript**
```gdscript
VideoQualitySettingsServer.apply_mode = SettingsServer.APPLY_MODE_MANUAL  # optional, default applies at once
print(VideoQualitySettingsServer.get_scaling_3d_scale())                  # read
VideoQualitySettingsServer.set_scaling_3d_scale(0.75)                     # change (pending)
VideoQualitySettingsServer.set_msaa_3d(Viewport.MSAA_4X)
if VideoQualitySettingsServer.is_scaling_3d_mode_supported(Viewport.SCALING_3D_MODE_FSR2):
	VideoQualitySettingsServer.set_scaling_3d_mode(Viewport.SCALING_3D_MODE_FSR2)
VideoQualitySettingsServer.apply()                                        # push to the viewports
VideoQualitySettingsServer.save()                                         # write now (autosave does it too)
```

**C#**
```csharp
VideoQualitySettingsServer.Singleton.ApplyMode = SettingsServer.ApplyModeEnum.Manual;
GD.Print(VideoQualitySettingsServer.GetScaling3DScale());
VideoQualitySettingsServer.SetScaling3DScale(0.75f);
VideoQualitySettingsServer.SetMsaa3D(Viewport.Msaa.Msaa4X);
if (VideoQualitySettingsServer.IsScaling3DModeSupported(Viewport.Scaling3DModeEnum.Fsr2))
{
    VideoQualitySettingsServer.SetScaling3DMode(Viewport.Scaling3DModeEnum.Fsr2);
}
VideoQualitySettingsServer.Singleton.Apply();
VideoQualitySettingsServer.Singleton.Save();
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_quality_settings_server.hpp>
using namespace godot;

VideoQualitySettingsServer *quality = VideoQualitySettingsServer::get_singleton();
quality->set_apply_mode(SettingsServer::APPLY_MODE_MANUAL);
quality->set_scaling_3d_scale(0.75);
quality->set_msaa_3d(Viewport::MSAA_4X);
if (VideoQualitySettingsServer::is_scaling_3d_mode_supported(Viewport::SCALING_3D_MODE_FSR2)) {
	quality->set_scaling_3d_mode(Viewport::SCALING_3D_MODE_FSR2);
}
quality->apply();
quality->save();
```

## Values

One record, `VideoQualitySettings`. `get_unsupported_setting_names()` lists the values the running renderer, GPU or build ignores (stored, not applied); `is_renderer_supported(name)` and `is_value_supported(name)` check one value.

| Name | Type | Default | Applied to | Restart | Unsupported on |
|---|---|---|---|---|---|
| `scaling_3d_mode` | `Viewport.Scaling3DMode` | `0` (bilinear) | `Viewport.scaling_3d_mode` | no | FSR 1.0/2.2: not Mobile/Compatibility; MetalFX: Metal only (macOS, iOS), Temporal also Forward+; Web: bilinear, nearest |
| `scaling_3d_scale` | `float`, 0.1 to 2.0 | `1.0` | `Viewport.scaling_3d_scale` | no | - |
| `fsr_sharpness` | `float`, 0 (sharpest) to 2 | `0.2` | `Viewport.fsr_sharpness` | no | Mobile, Compatibility, Web |
| `mesh_lod_threshold` | `float`, 0 to 1024 px | `1.0` | `Viewport.mesh_lod_threshold` | no | - |
| `msaa_2d`, `msaa_3d` | `Viewport.MSAA` | `0` (disabled) | `Viewport.msaa_2d/3d` | no | - (MetalFX Temporal turns 3D MSAA off) |
| `screen_space_aa` | `Viewport.ScreenSpaceAA` | `0` (disabled) | `Viewport.screen_space_aa` | no | Compatibility, Web |
| `use_taa` | `bool` | `false` | `Viewport.use_taa` | no | Mobile, Compatibility, Web |
| `use_debanding` | `bool` | `false` | `Viewport.use_debanding` | no | Compatibility, Web |
| `vrs_mode` | `Viewport.VRSMode` | `0` (disabled) | `Viewport.vrs_mode` | no | needs GPU support; Web |
| `use_occlusion_culling` | `bool` | `false` | `Viewport.use_occlusion_culling`; only effective with baked `OccluderInstance3D` | no | builds without `occlusion_culling` |
| `occlusion_culling_build_quality` | `RenderingServer.ViewportOcclusionCullingBuildQuality` | `2` | `RenderingServer` (global) | no | builds without `occlusion_culling` |
| `occlusion_rays_per_thread` | `int`, 1 to 2048 | `512` | `RenderingServer` (global) | no | builds without `occlusion_culling` |


## Methods worth knowing

| Method | Use |
|---|---|
| `get/set_scaling_3d_scale()`, `get/set_scaling_3d_mode()`, `get/set_fsr_sharpness()` | 3D resolution scaling |
| `is_scaling_3d_mode_supported(mode)` | whether the renderer and GPU can use a scaling mode |
| `get/set_msaa_2d()`, `get/set_msaa_3d()`, `get/set_screen_space_aa()`, `is/set_use_taa()`, `is/set_use_debanding()` | anti-aliasing |
| `get/set_mesh_lod_threshold()`, `get/set_vrs_mode()`, `is/set_use_occlusion_culling()` | LOD, VRS, culling |
| `get_unsupported_setting_names()`, `is_renderer_supported(name)` | gray out what the renderer ignores |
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

| | |
|---|---|
| File | `user://settings/video_quality.ini` |
| Format | one record: INI (default), JSON, XML or TOML, never CSV |
| Project defaults | `rendering/scaling_3d/*`, `rendering/anti_aliasing/quality/*`, `rendering/mesh_lod/lod_change/threshold_pixels`, `rendering/vrs/mode`, `rendering/occlusion_culling/*` with their feature overrides; a resource in `settings/defaults/video_quality` replaces them |

Order of precedence: player's file > project settings; there are no command-line options.

<!-- storage: per-domain path pending #15 -->

Other project settings: `settings/storage/format` (INI by default), `settings/storage/autosave` (default `true`, saves at the end of the frame after a change). All settings of the base: [Settings-Servers](Settings-Servers#project-settings).

## Notes

- Applied in the next frame, no confirmation, no restart. Out-of-range values are clamped with a warning; invalid enum values fall back to the default.
- `read_from_engine()` reads the root viewport back; skipped values and the global occlusion values stay as stored.
- A game that sets these properties on the root viewport itself overwrites the player's values until they are applied again.
- Default renderer: Forward+ on desktop, Mobile on Android and iOS, Compatibility on the Web. FSR and TAA: Forward+ only (also on Android with Vulkan); MetalFX only on macOS and iOS; FXAA/SMAA and debanding are not available on the Web; occlusion culling works on the Web but is slower (single-threaded).

## UI binding

A render-scale slider and an MSAA option button call the typed setters; gray out options with `is_value_supported()`. Menus with Apply and Cancel, confirmation dialogs and option lists: [Settings-Servers](Settings-Servers#apply-modes-and-the-options-menu).

Classes: [VideoQualitySettingsServer](Class-VideoQualitySettingsServer), [VideoQualitySettings](Class-VideoQualitySettings), [SettingsServer](Class-SettingsServer).
Issue: #21
