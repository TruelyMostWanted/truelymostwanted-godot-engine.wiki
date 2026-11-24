# Video quality settings

`VideoQualitySettingsServer` (domain `video_quality`) is a ready-made settings domain on the base of [Settings-Servers](Settings-Servers). It is an engine singleton, started automatically. It loads `user://settings/video_quality.ini` when the root viewport exists, before the main scene is loaded, and pushes every change to the root `Viewport` at once.

| Setting | Engine target | Forward+ | Mobile | Compatibility |
|---|---|---|---|---|
| `scaling_3d_mode` | `Viewport.scaling_3d_mode` | all modes | Bilinear, Nearest, MetalFX Spatial | Bilinear, Nearest |
| `scaling_3d_scale` | `Viewport.scaling_3d_scale` | yes | yes | yes |
| `fsr_sharpness` | `Viewport.fsr_sharpness` | yes | no | no |
| `mesh_lod_threshold` | `Viewport.mesh_lod_threshold` | yes | yes | yes |
| `msaa_2d`, `msaa_3d` | `Viewport.msaa_2d`, `Viewport.msaa_3d` | yes | yes | yes |
| `screen_space_aa` | `Viewport.screen_space_aa` (FXAA, SMAA) | yes | yes | no |
| `use_taa` | `Viewport.use_taa` | yes | no | no |
| `use_debanding` | `Viewport.use_debanding` | yes | yes | no |
| `vrs_mode` | `Viewport.vrs_mode` | GPU support | GPU support | no |
| `use_occlusion_culling` | `Viewport.use_occlusion_culling` | yes | yes | yes |
| `occlusion_rays_per_thread`, `occlusion_culling_build_quality` | `RenderingServer.viewport_set_occlusion_*()` (global) | yes | yes | yes |

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Renderers and unsupported values](#renderers-and-unsupported-values)<br>
3\. [Further viewports](#further-viewports)<br>
4\. [Behavior](#behavior)<br>
5\. [Platforms](#platforms)
<!-- /toc -->

## Quick start

**GDScript**
```gdscript
func _ready():
	$RenderScale.value = VideoQualitySettingsServer.get_scaling_3d_scale()
	$Msaa.selected = VideoQualitySettingsServer.get_msaa_3d()
	# Grey out what the current renderer ignores.
	$Taa.disabled = not VideoQualitySettingsServer.is_value_supported(&"use_taa")
	$Fsr2.disabled = not VideoQualitySettingsServer.is_scaling_3d_mode_supported(Viewport.SCALING_3D_MODE_FSR2)


func _on_render_scale_value_changed(value):
	VideoQualitySettingsServer.set_scaling_3d_scale(value) # Applied and saved at once.


func _on_msaa_item_selected(index):
	VideoQualitySettingsServer.set_msaa_3d(index as Viewport.MSAA)


func _on_taa_toggled(enabled):
	VideoQualitySettingsServer.set_use_taa(enabled)
```

**C#**
```csharp
public override void _Ready()
{
    GetNode<HSlider>("RenderScale").Value = VideoQualitySettingsServer.GetScaling3DScale();
    GetNode<OptionButton>("Msaa").Selected = (int)VideoQualitySettingsServer.GetMsaa3D();
    // Grey out what the current renderer ignores. Methods of SettingsServer go through Singleton.
    GetNode<CheckBox>("Taa").Disabled = !VideoQualitySettingsServer.Singleton.IsValueSupported("use_taa");
    GetNode<Button>("Fsr2").Disabled = !VideoQualitySettingsServer.IsScaling3DModeSupported(Viewport.Scaling3DModeEnum.Fsr2);
}

private void OnRenderScaleValueChanged(double value) => VideoQualitySettingsServer.SetScaling3DScale((float)value);

private void OnMsaaItemSelected(long index) => VideoQualitySettingsServer.SetMsaa3D((Viewport.Msaa)index);

private void OnTaaToggled(bool enabled) => VideoQualitySettingsServer.SetUseTaa(enabled);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_quality_settings_server.hpp>

VideoQualitySettingsServer *quality = VideoQualitySettingsServer::get_singleton();
quality->set_scaling_3d_scale(0.75);
quality->set_msaa_3d(Viewport::MSAA_4X);
if (VideoQualitySettingsServer::is_scaling_3d_mode_supported(Viewport::SCALING_3D_MODE_FSR2)) {
	quality->set_scaling_3d_mode(Viewport::SCALING_3D_MODE_FSR2);
}
```

## Renderers and unsupported values

The renderer is chosen at startup, so the same settings file can meet Forward+ on a desktop and Compatibility in the browser. Values the current renderer, GPU or build ignores are **stored** (the file stays valid everywhere), but **not pushed**; a warning names each skipped value once.

- `is_value_supported(name)` (on `SettingsServer`) returns `false` for them, `get_unsupported_setting_names()` lists them: grey the options out in the menu.
- `is_scaling_3d_mode_supported(mode)` tells which entries of a scaling-mode list work. A stored mode the renderer can't use is replaced by **bilinear** scaling on the viewport; the stored value is kept.
- `is_renderer_supported(name)` is the static check without the domain.

```gdscript
for setting in VideoQualitySettingsServer.get_unsupported_setting_names():
	get_node("Options/" + setting).disabled = true
```

```csharp
foreach (string setting in VideoQualitySettingsServer.GetUnsupportedSettingNames())
{
    GetNode<BaseButton>("Options/" + setting).Disabled = true;
}
```

**Occlusion culling:** `use_occlusion_culling` can be switched at any time, but only has an effect if the scene contains baked `OccluderInstance3D` nodes. Enable `rendering/occlusion_culling/use_occlusion_culling` in the project so that the editor bakes them (and shows no warning); the player can still turn it off. The two global values (`occlusion_rays_per_thread`, `occlusion_culling_build_quality`) have no getter in `RenderingServer`; the domain keeps what it pushed.

**Variable rate shading:** `VRS_TEXTURE` uses `Viewport.vrs_texture`; the root viewport gets it from `rendering/vrs/texture`. `VRS_XR` needs an XR interface.

## Further viewports

The per-viewport values also go to other viewports, for example a `SubViewport` that renders the 3D world at a low resolution:

```gdscript
# By hand: gets the current values at once and every later change.
VideoQualitySettingsServer.add_viewport($GameViewport)

# Or by group: every Viewport in the group gets the values when it enters the tree.
$GameViewport.add_to_group(VideoQualitySettingsServer.get_viewport_group()) # &"video_quality_settings"
```

```csharp
VideoQualitySettingsServer.AddViewport(GetNode<SubViewport>("GameViewport"));
GetNode<SubViewport>("GameViewport").AddToGroup(VideoQualitySettingsServer.GetViewportGroup());
```

`remove_viewport()` stops the updates; a freed viewport is dropped on its own. The global occlusion values are not per viewport.

## Behavior

- **Order:** player's file > project settings. No command-line options.
- **Defaults** are the project settings (`rendering/scaling_3d/*`, `rendering/anti_aliasing/quality/*`, `rendering/mesh_lod/lod_change/threshold_pixels`, `rendering/vrs/mode`, `rendering/occlusion_culling/*`) with their feature overrides (`.mobile`, `.ios`, `.macos`). A `VideoQualitySettings` resource named in `settings/defaults/video_quality` replaces them.
- **Startup:** applied in `APPLY_PHASE_SCENE`, after the root viewport has its project values and before the main scene is loaded. Values set earlier wait until the root exists.
- **Ranges:** clamped with a warning: scale 0.1-2.0, FSR sharpness 0-2, LOD threshold 0-1024 px, occlusion rays 1-2048. Invalid enum values fall back to the default.
- **No confirmation, no restart:** every value takes effect in the next frame.
- **Storage:** one record in the format of `settings/storage/format` (INI by default). `read_from_engine()` reads the root viewport back; skipped values and the global occlusion values stay as stored.
- A game that sets these properties on the root viewport itself overwrites the player's values until they are applied again.

## Platforms

| | Windows | Linux | macOS | Android | iOS | Web |
|---|---|---|---|---|---|---|
| Default renderer | Forward+ | Forward+ | Forward+ | Mobile | Mobile | Compatibility |
| Scale (Bilinear, Nearest), LOD, MSAA 2D/3D | yes | yes | yes | yes | yes | yes |
| FSR 1.0 / FSR 2.2, TAA | Forward+ | Forward+ | Forward+ | Forward+ (Vulkan) | Forward+ | no |
| MetalFX Spatial / Temporal | no | no | yes / Forward+ | no | yes / Forward+ | no |
| FXAA/SMAA, debanding | yes | yes | yes | yes | yes | no |
| Variable rate shading | GPU | GPU | GPU | GPU | GPU | no |
| Occlusion culling | yes | yes | yes | yes | yes | yes (single-threaded, slower) |

`is_value_supported()` reports what the running renderer, GPU and build can apply.

Classes: [VideoQualitySettingsServer](Class-VideoQualitySettingsServer), [VideoQualitySettings](Class-VideoQualitySettings), [SettingsServer](Class-SettingsServer).
Issue: #21
