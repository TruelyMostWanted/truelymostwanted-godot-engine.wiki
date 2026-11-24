# Video quality settings

Render scale, FSR, anti-aliasing and level of detail decide how a 3D game looks and how fast it runs on the player's hardware. `VideoQualitySettingsServer` is a ready-made [settings server](Settings-Servers) for these values: 3D scaling (render scale, FSR, MetalFX), mesh LOD, MSAA, FXAA/SMAA, TAA, debanding, variable rate shading and occlusion culling. For one-click quality levels, see [Video Presets](Video-Presets).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Add a render scale slider with FSR](#add-a-render-scale-slider-with-fsr)<br>
3\. [Hide options the renderer can't use](#hide-options-the-renderer-cant-use)<br>
4\. [React when the render scale changes](#react-when-the-render-scale-changes)<br>
5\. [Apply the settings to a SubViewport](#apply-the-settings-to-a-subviewport)<br>
6\. [Ship other defaults](#ship-other-defaults)<br>
7\. [Platforms](#platforms)<br>
8\. [Limitations](#limitations)
<!-- /toc -->

## How it works

`VideoQualitySettingsServer` (domain `video_quality`) is an engine singleton. Most values are properties of a `Viewport`: the server sets them on the root viewport before the main scene loads, and on further viewports you add (a `SubViewport` that renders the 3D world). The defaults are the **Rendering** project settings. Values the current renderer can't use are stored but not applied, so the same settings file works with Forward+, Mobile and Compatibility.

Full API: [VideoQualitySettingsServer](Class-VideoQualitySettingsServer), [VideoQualitySettings](Class-VideoQualitySettings).

## Add a render scale slider with FSR

**GDScript**
```gdscript
func _ready() -> void:
	VideoQualitySettingsServer.set_scaling_3d_mode(Viewport.SCALING_3D_MODE_FSR2)
	$RenderScale.value = VideoQualitySettingsServer.get_scaling_3d_scale()

func _on_render_scale_value_changed(value: float) -> void:
	VideoQualitySettingsServer.set_scaling_3d_scale(value) # 0.25 … 2.0
```

**C#**
```csharp
public override void _Ready()
{
    VideoQualitySettingsServer.SetScaling3DMode(Viewport.Scaling3DModeEnum.Fsr2);
    GetNode<Slider>("RenderScale").Value = VideoQualitySettingsServer.GetScaling3DScale();
}

private void OnRenderScaleValueChanged(double value) =>
    VideoQualitySettingsServer.SetScaling3DScale((float)value);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_quality_settings_server.hpp>

VideoQualitySettingsServer *quality = VideoQualitySettingsServer::get_singleton();
quality->set_scaling_3d_mode(Viewport::SCALING_3D_MODE_FSR2);
quality->set_scaling_3d_scale(0.77);
```

## Hide options the renderer can't use

The Compatibility renderer (the default for the Web) scales only with bilinear or nearest filtering and has no FSR, FXAA/SMAA, TAA, debanding or variable rate shading; the Mobile renderer has no FSR and no TAA. Ask before you show an option.

**GDScript**
```gdscript
$TAA.visible = VideoQualitySettingsServer.is_value_supported(&"use_taa")
$FSR.visible = VideoQualitySettingsServer.is_scaling_3d_mode_supported(Viewport.SCALING_3D_MODE_FSR2)
```

**C#**
```csharp
GetNode<Control>("TAA").Visible = VideoQualitySettingsServer.Singleton.IsValueSupported("use_taa");
GetNode<Control>("FSR").Visible = VideoQualitySettingsServer.IsScaling3DModeSupported(Viewport.Scaling3DModeEnum.Fsr2);
```

**C++ (GDExtension)**
```cpp
taa->set_visible(VideoQualitySettingsServer::get_singleton()->is_value_supported("use_taa"));
```

## React when the render scale changes

`scaling_3d_scale_changed(scale)` is emitted when a new scale is in use, for example to show the internal resolution.

**GDScript**
```gdscript
func _ready() -> void:
	VideoQualitySettingsServer.scaling_3d_scale_changed.connect(func(scale):
			var size := Vector2(get_viewport().size) * scale
			$Resolution.text = "%d × %d" % [size.x, size.y])
```

**C#**
```csharp
VideoQualitySettingsServer.Singleton.Scaling3DScaleChanged += scale =>
{
    Vector2 size = (Vector2)GetViewport().GetVisibleRect().Size * scale;
    GetNode<Label>("Resolution").Text = $"{size.X:0} × {size.Y:0}";
};
```

**C++ (GDExtension)**
```cpp
VideoQualitySettingsServer::get_singleton()->connect("scaling_3d_scale_changed",
		callable_mp(this, &VideoMenu::on_scaling_3d_scale_changed));
```

## Apply the settings to a SubViewport

A game that renders its 3D world into a `SubViewport` (for example for a pixel-art look) adds that viewport, or puts it into the group `video_quality_settings`.

**GDScript**
```gdscript
func _ready() -> void:
	VideoQualitySettingsServer.add_viewport($SubViewportContainer/SubViewport)
```

**C#**
```csharp
public override void _Ready() =>
    VideoQualitySettingsServer.AddViewport(GetNode<SubViewport>("SubViewportContainer/SubViewport"));
```

**C++ (GDExtension)**
```cpp
VideoQualitySettingsServer::get_singleton()->add_viewport(sub_viewport);
```

## Ship other defaults

Save a `VideoQualitySettings` resource as `.tres` and add the project setting `settings/defaults/video_quality` with its path. The same resource type is used in a [video preset](Video-Presets).

![Inspector of a VideoQualitySettings resource](images/Video-Quality-Settings/insp-video-quality-settings.png)

## Platforms

All platforms; what is applied depends on the renderer (see above). Variable rate shading needs GPU support, MetalFX needs Metal (macOS, iOS), occlusion culling needs the `raycast` module.

## Limitations

- Only the root viewport and viewports you add; other viewports keep their own values.
- A 3D scaling mode the renderer can't use is stored, and bilinear scaling is used instead.

Issues: #21, #173
