# Video effect settings

`VideoEffectSettingsServer` (domain `video_effect`) is a ready-made settings domain on the base of [Settings-Servers](Settings-Servers). It is an engine singleton, started automatically. It loads `user://settings/video_effect.ini` after the renderer has started (`APPLY_PHASE_SERVERS`) and pushes every change to the `RenderingServer` at once. It covers two things a graphics menu usually has on its "Effects" page:

- **Effect quality:** how expensive SSAO, SSIL, SDFGI, VoxelGI, volumetric fog, subsurface scattering and depth of field are. These are global `RenderingServer` values; the defaults are the project settings.
- **Environment overrides:** player switches that turn glow, SSAO, SSIL, SSR, fog or volumetric fog off, and brightness, contrast and saturation. They apply to **every** `Environment` in use, at render time, **without changing the `Environment` resources** of the levels.

| Setting | Engine target | Forward+ | Mobile | Compatibility |
|---|---|---|---|---|
| `ssao_quality`, `ssao_half_size`, `ssao_adaptive_target`, `ssao_blur_passes`, `ssao_fadeout_from`, `ssao_fadeout_to` | `RenderingServer.environment_set_ssao_quality()` | yes | no | no |
| `ssil_*` (same six) | `RenderingServer.environment_set_ssil_quality()` | yes | no | no |
| `sdfgi_ray_count`, `sdfgi_frames_to_converge`, `sdfgi_frames_to_update_light` | `RenderingServer.environment_set_sdfgi_*()` | yes | no | no |
| `voxel_gi_quality` | `RenderingServer.voxel_gi_set_quality()` | yes | yes | no |
| `volumetric_fog_volume_size`, `volumetric_fog_volume_depth`, `volumetric_fog_use_filter` | `RenderingServer.environment_set_volumetric_fog_volume_size()`, `…_filter_active()` | yes | no | no |
| `sss_quality`, `sss_scale`, `sss_depth_scale` | `RenderingServer.sub_surface_scattering_set_quality()`, `…_set_scale()` | yes | no | no |
| `dof_bokeh_shape`, `dof_blur_quality`, `dof_use_jitter` | `RenderingServer.camera_attributes_set_dof_blur_bokeh_shape()`, `…_dof_blur_quality()` | yes | yes | no |
| `allow_glow`, `allow_fog` | `RenderingServer.environment_set_global_effect_disabled()` | yes | yes | yes |
| `allow_ssao`, `allow_ssil`, `allow_ssr`, `allow_volumetric_fog` | `RenderingServer.environment_set_global_effect_disabled()` | yes | no | no |
| `brightness`, `contrast`, `saturation` | `RenderingServer.environment_set_global_adjustment()` | yes | yes | yes |

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Environment overrides](#environment-overrides)<br>
&emsp;2.1\. [Excluding environments](#excluding-environments)<br>
3\. [Renderers and unsupported values](#renderers-and-unsupported-values)<br>
4\. [Behavior](#behavior)<br>
5\. [Platforms](#platforms)<br>
6\. [See also](#see-also)
<!-- /toc -->

## Quick start

**GDScript**
```gdscript
func _ready():
	$SsaoQuality.selected = VideoEffectSettingsServer.get_ssao_quality()
	$Reflections.button_pressed = VideoEffectSettingsServer.is_ssr_allowed()
	$Brightness.value = VideoEffectSettingsServer.get_brightness()
	# Hide what the current renderer does not have.
	for setting in VideoEffectSettingsServer.get_unsupported_setting_names():
		var option := get_node_or_null("Options/" + setting)
		if option:
			option.hide()


func _on_ssao_quality_item_selected(index):
	VideoEffectSettingsServer.set_ssao_quality(index as RenderingServer.EnvironmentSSAOQuality)


func _on_reflections_toggled(pressed):
	VideoEffectSettingsServer.set_allow_ssr(pressed) # Every environment, at once; saved automatically.


func _on_brightness_value_changed(value):
	VideoEffectSettingsServer.set_brightness(value)
```

**C#**
```csharp
public override void _Ready()
{
    GetNode<OptionButton>("SsaoQuality").Selected = (int)VideoEffectSettingsServer.GetSsaoQuality();
    GetNode<CheckBox>("Reflections").ButtonPressed = VideoEffectSettingsServer.IsSsrAllowed();
    GetNode<HSlider>("Brightness").Value = VideoEffectSettingsServer.GetBrightness();
    foreach (string setting in VideoEffectSettingsServer.GetUnsupportedSettingNames())
    {
        GetNodeOrNull<Control>("Options/" + setting)?.Hide();
    }
}

private void OnSsaoQualityItemSelected(long index) => VideoEffectSettingsServer.SetSsaoQuality((RenderingServer.EnvironmentSsaoQuality)index);

private void OnReflectionsToggled(bool pressed) => VideoEffectSettingsServer.SetAllowSsr(pressed);

private void OnBrightnessValueChanged(double value) => VideoEffectSettingsServer.SetBrightness((float)value);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_effect_settings_server.hpp>

VideoEffectSettingsServer *effects = VideoEffectSettingsServer::get_singleton();
effects->set_ssao_quality(RenderingServer::ENV_SSAO_QUALITY_LOW);
effects->set_volumetric_fog_volume_size(48);
effects->set_allow_ssr(false);
effects->set_brightness(1.1);
```

## Environment overrides

An effect such as SSR is switched on **per `Environment`** by the level author. A player switch "Reflections: Off" must win over every environment, also in levels loaded later, and switching it on again must give back exactly what each author set. The domain does this at render time: the renderer asks the environment storage whether an effect is on, and the storage answers "off" while the effect is disabled globally.

- The `Environment` resources are never changed: `environment.ssr_enabled` still returns the author's value, and saving a scene in a tool keeps it.
- Every environment is covered: `WorldEnvironment`, `Camera3D.environment`, environments created by code, scenes loaded later.
- `allow_ssr = true` again restores each environment's own value at once (environments without SSR stay without).
- The cost is one bit test when the renderer reads an effect switch.

**Brightness, contrast and saturation** multiply the environment's own adjustment. If the author did not enable adjustments, the environment counts as `1.0` and the adjustment pass runs only while a value differs from `1.0` (without the author's color correction texture). All three at `1.0` is the same as no override. The player's brightness goes through the same sRGB transfer as the authored one.

The same switches are available to games directly on `RenderingServer` (also without this domain):

```gdscript
RenderingServer.environment_set_global_effect_disabled(RenderingServer.ENV_EFFECT_SSR, true)
RenderingServer.environment_set_global_adjustment(1.2, 1.0, 1.0)
```

```csharp
RenderingServer.EnvironmentSetGlobalEffectDisabled(RenderingServer.EnvironmentEffect.Ssr, true);
RenderingServer.EnvironmentSetGlobalAdjustment(1.2f, 1.0f, 1.0f);
```

```cpp
RenderingServer::get_singleton()->environment_set_global_effect_disabled(RenderingServer::ENV_EFFECT_SSR, true);
```

### Excluding environments

Some environments must always look the same: a menu background, a character preview in a `SubViewport`, a cutscene graded by hand. Put their `WorldEnvironment` or `Camera3D` into the group `ignore_quality_settings` (`VideoEffectSettingsServer.get_ignore_group()`), or exclude the resource from code:

```gdscript
$MenuBackground/WorldEnvironment.add_to_group(VideoEffectSettingsServer.get_ignore_group()) # Before it enters the tree.
VideoEffectSettingsServer.set_environment_ignored(preview_environment, true)
```

```csharp
GetNode("MenuBackground/WorldEnvironment").AddToGroup(VideoEffectSettingsServer.GetIgnoreGroup());
VideoEffectSettingsServer.SetEnvironmentIgnored(previewEnvironment, true);
```

```cpp
VideoEffectSettingsServer::get_singleton()->set_environment_ignored(preview_environment, true);
```

The flag belongs to the `Environment` resource: an environment shared with a node outside the group is excluded too. The group is read when the node enters the tree; if a node gets another environment later, call `set_environment_ignored()` for it.

## Renderers and unsupported values

The renderer is chosen at startup, so the same file can meet Forward+ on a desktop and Compatibility in the browser. Values the current renderer ignores are **stored** (the file stays valid everywhere), but **not pushed**; a warning names each skipped value once.

- `is_value_supported(name)` (on `SettingsServer`) returns `false` for them, `get_unsupported_setting_names()` lists them: hide or grey the options out.
- `is_renderer_supported(name)` is the static check without the domain.

| Renderer | Has |
|---|---|
| Forward+ | everything |
| Mobile | VoxelGI quality, depth of field, glow, fog, brightness/contrast/saturation |
| Compatibility (Web default) | glow, fog, brightness/contrast/saturation |

## Behavior

- **Apply:** every value takes effect at once (`APPLY_MODE_IMMEDIATE`); no restart, no confirmation. Grouped `RenderingServer` calls (all six SSAO values, all six SSIL values, volume size and depth, SSS scale and depth scale, DoF quality and jitter) are sent with the current values of the whole group.
- **Startup:** applied in `APPLY_PHASE_SERVERS`, after the renderer has read the project settings, before the main scene. Values set before `RenderingServer` exists wait until then.
- **Defaults:** the project settings `rendering/environment/ssao/*`, `rendering/environment/ssil/*`, `rendering/global_illumination/sdfgi/*`, `rendering/global_illumination/voxel_gi/quality`, `rendering/environment/volumetric_fog/*`, `rendering/environment/subsurface_scattering/*`, `rendering/camera/depth_of_field/*` (with feature overrides such as `.mobile`). The overrides default to "allowed" and `1.0`. Precedence: player's file > project settings.
- **Validation:** values out of range are clamped with a warning (`*_adaptive_target` 0–1, `*_blur_passes` 0–6, `volumetric_fog_volume_*` 16–512, `sss_*scale` 0.001–1, `brightness`/`contrast`/`saturation` 0.01–8); enum values out of range become the default.
- **Read back:** `RenderingServer` has no getters for these global values; `read_from_engine()` keeps what the domain pushed.
- **Storage:** one record per domain (`user://settings/video_effect.ini`, or the format of `settings/storage/format`).

## Platforms

| Platform | Notes |
|---|---|
| Windows, Linux, macOS | All values with Forward+; see the renderer table for Mobile and Compatibility. |
| Android, iOS | Mobile renderer by default: VoxelGI quality, depth of field, glow, fog and the adjustments. |
| Web | Compatibility renderer: glow, fog and the adjustments work; the rest is stored and listed by `get_unsupported_setting_names()`. Single-threaded export works; the file lives in `user://` (IndexedDB). |

## See also

- [VideoEffectSettingsServer](Class-VideoEffectSettingsServer), [VideoEffectSettings](Class-VideoEffectSettings)
- [Video-Quality-Settings](Video-Quality-Settings), [Video-Texture-Settings](Video-Texture-Settings), [Settings-Servers](Settings-Servers)
