# Video presets

Most players don't want to tune twenty graphics values: they pick "Low", "Medium", "High" or "Ultra" and maybe change one value afterwards, which shows "Custom". `VideoPresetSettingsServer` is a ready-made [settings server](Settings-Servers) for this. A preset sets the values of the four video domains ([quality](Video-Quality-Settings), [texture](Video-Texture-Settings), [shadow](Video-Shadow-Settings), [effect](Video-Effect-Settings)) in one call; window settings are not part of a preset.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Add a preset menu](#add-a-preset-menu)<br>
3\. [Choose a preset on the first start](#choose-a-preset-on-the-first-start)<br>
4\. [Ship your own presets](#ship-your-own-presets)<br>
5\. [Add a preset at runtime](#add-a-preset-at-runtime)<br>
6\. [Values of the built-in presets](#values-of-the-built-in-presets)<br>
7\. [Platforms](#platforms)<br>
8\. [Limitations](#limitations)
<!-- /toc -->

## How it works

A `VideoPreset` is a resource with a name and one settings resource per video domain (`video_quality`, `video_texture`, `video_shadow`, `video_effect`). `apply_preset(name)` gives each domain all values of its resource and applies them in one step per domain; a domain without a resource stays as it is. The server (domain `video_preset`) stores only the name of the chosen preset; the values stay in the files of the video domains. When the player later changes a single value, the server compares the values with the presets and reports the matching one, or `"Custom"`. Four presets are built in; your own presets are `.tres` files.

Full API: [VideoPresetSettingsServer](Class-VideoPresetSettingsServer), [VideoPreset](Class-VideoPreset), [VideoPresetSettings](Class-VideoPresetSettings).

## Add a preset menu

Fill an `OptionButton` with the preset names plus "Custom", apply the selected preset, and follow `preset_changed` so the menu shows "Custom" after a single change.

**GDScript**
```gdscript
func _ready() -> void:
	for preset_name in VideoPresetSettingsServer.get_preset_names():
		$Preset.add_item(tr(preset_name))
	$Preset.add_item(tr("Custom"))
	VideoPresetSettingsServer.preset_changed.connect(_show_preset)
	_show_preset(VideoPresetSettingsServer.get_current_preset())

func _on_preset_item_selected(index: int) -> void:
	var names := VideoPresetSettingsServer.get_preset_names()
	if index < names.size():
		VideoPresetSettingsServer.apply_preset(names[index])

func _show_preset(preset_name: String) -> void:
	var index := VideoPresetSettingsServer.get_preset_names().find(preset_name)
	$Preset.selected = index if index >= 0 else $Preset.item_count - 1 # "Custom"
```

**C#**
```csharp
public override void _Ready()
{
    var preset = GetNode<OptionButton>("Preset");
    foreach (string presetName in VideoPresetSettingsServer.GetPresetNames())
    {
        preset.AddItem(Tr(presetName));
    }
    preset.AddItem(Tr("Custom"));
    VideoPresetSettingsServer.Singleton.PresetChanged += ShowPreset;
    ShowPreset(VideoPresetSettingsServer.GetCurrentPreset());
}

private void OnPresetItemSelected(long index)
{
    string[] names = VideoPresetSettingsServer.GetPresetNames();
    if (index < names.Length)
    {
        VideoPresetSettingsServer.ApplyPreset(names[index]);
    }
}

private void ShowPreset(string presetName)
{
    var preset = GetNode<OptionButton>("Preset");
    int index = System.Array.IndexOf(VideoPresetSettingsServer.GetPresetNames(), presetName);
    preset.Selected = index >= 0 ? index : preset.ItemCount - 1; // "Custom"
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_preset_settings_server.hpp>

void VideoMenu::_ready() {
	VideoPresetSettingsServer *presets = VideoPresetSettingsServer::get_singleton();
	for (const String &name : presets->get_preset_names()) {
		preset_button->add_item(tr(name));
	}
	preset_button->add_item(tr("Custom"));
	presets->connect("preset_changed", callable_mp(this, &VideoMenu::show_preset));
	show_preset(presets->get_current_preset());
}
```

## Choose a preset on the first start

`suggest_preset()` picks a preset from the renderer and the GPU: "Low" for the Compatibility renderer or a CPU adapter, "Medium" for the Mobile renderer or an integrated GPU, "High" for a discrete GPU. Apply it only when there is no stored choice yet.

**GDScript**
```gdscript
if not FileAccess.file_exists(VideoPresetSettingsServer.get_file_path()):
	VideoPresetSettingsServer.apply_preset(VideoPresetSettingsServer.suggest_preset())
```

**C#**
```csharp
if (!FileAccess.FileExists(VideoPresetSettingsServer.Singleton.FilePath))
{
    VideoPresetSettingsServer.ApplyPreset(VideoPresetSettingsServer.SuggestPreset());
}
```

**C++ (GDExtension)**
```cpp
VideoPresetSettingsServer *presets = VideoPresetSettingsServer::get_singleton();
if (!FileAccess::file_exists(presets->get_file_path())) {
	presets->apply_preset(presets->suggest_preset());
}
```

## Ship your own presets

Create a preset in the FileSystem dock (**New Resource > VideoPreset**), set **Preset Name** and create the domain resources you want to change in the Inspector. A domain with a resource gets all values of that resource; leave the others empty.

![Inspector of a VideoPreset resource](images/Video-Presets/insp-video-preset.png)

List the file in **Project Settings > Settings > Video Preset > Presets**. A preset named like a built-in one ("High") replaces it; other names are added after the built-in presets. Switch off **Use Builtin Presets** to offer only your own.

![Project Settings, section Settings > Video Preset](images/Video-Presets/ps-settings-video-preset.png)

The saved file:

```ini
[gd_resource type="VideoPreset" load_steps=3 format=3]

[sub_resource type="VideoQualitySettings" id="VideoQualitySettings_potato"]
scaling_3d_scale = 0.5

[sub_resource type="VideoTextureSettings" id="VideoTextureSettings_potato"]
anisotropic_filtering_level = 0

[resource]
preset_name = "Potato"
video_quality = SubResource("VideoQualitySettings_potato")
video_texture = SubResource("VideoTextureSettings_potato")
```

Use values the domains accept unchanged (powers of two for atlas sizes); a value a domain clamps never matches the preset again.

## Add a preset at runtime

Start from a built-in preset, change it and add it:

**GDScript**
```gdscript
var cinematic := VideoPresetSettingsServer.create_builtin_preset("Ultra")
cinematic.preset_name = "Cinematic"
cinematic.video_effect.dof_blur_quality = RenderingServer.DOF_BLUR_QUALITY_HIGH
VideoPresetSettingsServer.add_preset(cinematic)
```

**C#**
```csharp
VideoPreset cinematic = VideoPresetSettingsServer.CreateBuiltinPreset("Ultra");
cinematic.PresetName = "Cinematic";
cinematic.VideoEffect.DofBlurQuality = RenderingServer.DofBlurQuality.High;
VideoPresetSettingsServer.AddPreset(cinematic);
```

**C++ (GDExtension)**
```cpp
Ref<VideoPreset> cinematic = VideoPresetSettingsServer::create_builtin_preset("Ultra");
cinematic->set_preset_name("Cinematic");
cinematic->get_video_effect()->set_dof_blur_quality(RenderingServer::DOF_BLUR_QUALITY_HIGH);
VideoPresetSettingsServer::get_singleton()->add_preset(cinematic);
```

## Values of the built-in presets

"High" is close to the engine defaults. Values not listed come from the project settings.

<details>
<summary>Show the table</summary>

| Domain | Setting | Low | Medium | High | Ultra |
|---|---|---|---|---|---|
| video_quality | `scaling_3d_scale` | 0.75 | 1.0 | 1.0 | 1.0 |
| video_quality | `mesh_lod_threshold` | 4.0 | 2.0 | 1.0 | 0.5 |
| video_quality | `msaa_3d` | Disabled | Disabled | 2x | 4x |
| video_quality | `screen_space_aa` | FXAA | FXAA | Disabled | Disabled |
| video_quality | `use_taa` | off | off | off | on |
| video_quality | `use_debanding` | off | off | on | on |
| video_texture | `anisotropic_filtering_level` | 2x | 4x | 8x | 16x |
| video_texture | `sdf_scale` | 25% | 50% | 50% | 100% |
| video_texture | `canvas_shadow_atlas_size` | 1024 | 2048 | 2048 | 4096 |
| video_shadow | `directional_shadow_atlas_size` | 2048 | 4096 | 4096 | 8192 |
| video_shadow | `positional_shadow_atlas_size` | 2048 | 4096 | 4096 | 8192 |
| video_shadow | `*_soft_shadow_filter_quality` | Soft Very Low | Soft Low | Soft Medium | Soft High |
| video_effect | `ssao_quality`, `ssil_quality` | Very Low | Low | Medium | High |
| video_effect | `ssao_half_size`, `ssil_half_size` | on | on | off | off |
| video_effect | `sdfgi_ray_count` | 4 | 8 | 16 | 32 |
| video_effect | `voxel_gi_quality` | Low | Low | High | High |
| video_effect | `volumetric_fog_volume_size`, `_depth` | 48 | 64 | 64 | 128 |
| video_effect | `volumetric_fog_use_filter` | off | on | on | on |
| video_effect | `sss_quality` | Low | Low | Medium | High |
| video_effect | `dof_blur_quality` | Very Low | Low | Medium | High |
| video_effect | `allow_ssao`, `allow_ssr`, `allow_volumetric_fog` | off | on | on | on |
| video_effect | `allow_ssil` | off | off | on | on |

</details>

## Platforms

All platforms. On the Mobile renderer, the Forward+-only values of a preset (TAA, SSAO, SSIL, SDFGI, …) are skipped; on the Compatibility renderer (Web), all values that need RenderingDevice are skipped. Skipped values don't count when presets are compared, so "High" still shows "High" on the Web.

## Limitations

- Covers the four video domains only, not the window settings and not texture streaming.
- `suggest_preset()` is a heuristic without a benchmark and never suggests "Ultra".
- `"Custom"` is a reserved name.

Issue: #25
