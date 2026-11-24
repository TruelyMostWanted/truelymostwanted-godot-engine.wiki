# Video shadow settings

Shadows are one of the most expensive parts of a 3D frame, so most games offer a shadow quality option. `VideoShadowSettingsServer` is a ready-made [settings server](Settings-Servers) for the shadow maps: the size and bit depth of the directional shadow map and of the positional (omni and spot) shadow atlas, the subdivision of its four quadrants, and the soft shadow filter quality.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Add a shadow quality option](#add-a-shadow-quality-option)<br>
3\. [React when the shadow size changes](#react-when-the-shadow-size-changes)<br>
4\. [Ship other defaults](#ship-other-defaults)<br>
5\. [Platforms](#platforms)<br>
6\. [Limitations](#limitations)
<!-- /toc -->

## How it works

`VideoShadowSettingsServer` (domain `video_shadow`) is an engine singleton. The positional atlas values are viewport properties of the root viewport; the directional map and the filter quality are global `RenderingServer` values. The defaults are the **Rendering > Lights and Shadows** project settings (on Android and iOS their `.mobile` variants). A new size frees the atlas; the renderer builds the new one on the next frame, which is fine in a menu.

Full API: [VideoShadowSettingsServer](Class-VideoShadowSettingsServer), [VideoShadowSettings](Class-VideoShadowSettings).

## Add a shadow quality option

One option button sets the atlas sizes and the soft shadow filter together.

**GDScript**
```gdscript
const SIZES := [1024, 2048, 4096, 8192]

func _on_shadow_quality_item_selected(index: int) -> void:
	VideoShadowSettingsServer.set_directional_shadow_atlas_size(SIZES[index])
	VideoShadowSettingsServer.set_positional_shadow_atlas_size(SIZES[index])
	VideoShadowSettingsServer.set_directional_soft_shadow_filter_quality(index + 1)
	VideoShadowSettingsServer.set_positional_soft_shadow_filter_quality(index + 1)
```

**C#**
```csharp
private static readonly int[] Sizes = { 1024, 2048, 4096, 8192 };

private void OnShadowQualityItemSelected(long index)
{
    VideoShadowSettingsServer.SetDirectionalShadowAtlasSize(Sizes[index]);
    VideoShadowSettingsServer.SetPositionalShadowAtlasSize(Sizes[index]);
    VideoShadowSettingsServer.SetDirectionalSoftShadowFilterQuality((RenderingServer.ShadowQuality)(index + 1));
    VideoShadowSettingsServer.SetPositionalSoftShadowFilterQuality((RenderingServer.ShadowQuality)(index + 1));
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_shadow_settings_server.hpp>

VideoShadowSettingsServer *shadow = VideoShadowSettingsServer::get_singleton();
shadow->set_directional_shadow_atlas_size(4096);
shadow->set_positional_shadow_atlas_size(4096);
shadow->set_directional_soft_shadow_filter_quality(RenderingServer::SHADOW_QUALITY_SOFT_MEDIUM);
```

VRAM: a 4096 × 4096 map at 16 bits is 32 MiB, 16384 × 16384 is 512 MiB. On mobile and in the browser, offer at most 4096. For complete quality levels across all video domains, use [Video Presets](Video-Presets).

## React when the shadow size changes

`directional_shadow_atlas_size_changed(size)` is emitted when the new map is in use.

**GDScript**
```gdscript
func _ready() -> void:
	VideoShadowSettingsServer.directional_shadow_atlas_size_changed.connect(
			func(size): $ShadowLabel.text = "%d px" % size)
```

**C#**
```csharp
VideoShadowSettingsServer.Singleton.DirectionalShadowAtlasSizeChanged +=
    size => GetNode<Label>("ShadowLabel").Text = $"{size} px";
```

**C++ (GDExtension)**
```cpp
VideoShadowSettingsServer::get_singleton()->connect("directional_shadow_atlas_size_changed",
		callable_mp(this, &VideoMenu::on_shadow_size_changed));
```

## Ship other defaults

Save a `VideoShadowSettings` resource as `.tres` and add the project setting `settings/defaults/video_shadow` with its path. The same resource type is used in a [video preset](Video-Presets).

![Inspector of a VideoShadowSettings resource](images/Video-Shadow-Settings/insp-video-shadow-settings.png)

## Platforms

All values on all platforms. The Web export uses the filter levels of the Compatibility renderer.

## Limitations

- No per-light settings (distance, splits, bias).
- The global values can't be read back from `RenderingServer`; `read_from_engine()` keeps what the server pushed.

Issues: #23, #173
