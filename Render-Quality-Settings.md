# Render Quality Settings

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#21](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/21) [!159](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/159) [!286](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/286) [!287](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/287) and 4 more

Render scale, anti-aliasing, mesh LOD, variable rate shading and occlusion culling: `RenderQualitySettingsServer` stores the player's choice in `user://` and pushes it to the root viewport before the main scene loads. It is one of the [settings servers](Settings-Servers).

To follow along, open the folder `render-quality-settings/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/render-quality-settings): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`performance_quality.tres`).

<!-- toc -->
**Contents**

1\. [The rendering project settings](#the-rendering-project-settings)<br>
2\. [Project settings](#project-settings)<br>
3\. [The settings resource](#the-settings-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [A render scale slider](#a-render-scale-slider)<br>
7\. [Viewport target](#viewport-target)<br>
8\. [Further](#further)
<!-- /toc -->

## The rendering project settings

Your game's defaults come from **Project Settings > Rendering**, as usual: **Scaling 3D** for the render scale and the upscaler,

![Project Settings, Rendering > Scaling 3D](images/Render-Quality-Settings/ps-scaling-3d.png)

and **Anti Aliasing** for MSAA, FXAA or SMAA, TAA and debanding. **Mesh LOD**, **VRS** and **Occlusion Culling** give the rest. The server only stores what the player changes.

![Project Settings, Rendering > Anti Aliasing](images/Render-Quality-Settings/ps-anti-aliasing.png)

## Project settings

**Settings > General** sets the folder and format of all settings files ([details](Settings-Servers#choose-where-and-in-which-format-settings-are-stored)). **Settings > Render Quality** gives this domain its own file name or format.

![Project Settings, Settings > Render Quality](images/Render-Quality-Settings/ps-settings-render-quality.png)

## The settings resource

A `RenderQualitySettings` holds the values, grouped as in the project settings. The server keeps one at runtime and pushes it to the root viewport; a `SubViewport` gets the same values when you add it to the group `render_quality_settings`.

![Inspector of a RenderQualitySettings resource: render scale 0.77 and MSAA 3D 4x](images/Render-Quality-Settings/insp-render-quality-settings.png)

## The file

After the [API example](#using-the-api) below, `user://settings/render_quality.ini` holds only the values that differ from the defaults:

```ini
[root]
$type=RenderQualitySettings
$format_version=1
scaling_3d_scale=0.75
msaa_3d=4x
screen_space_aa=FXAA
metadata/settings_version=1
```

## Using the API

Each change reaches the viewports at once and is saved at the end of the frame; with `apply_mode = APPLY_MODE_MANUAL`, changes wait for `apply()`. A value the renderer can't use, such as TAA on the Compatibility renderer of the Web export, is stored but not applied; `is_value_supported()` tells a menu what to hide.

In C#, `IsValueSupported()`, `Apply()`, `Save()` and `Load()` of the base class go through `Singleton`. The C++ examples use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var quality := RenderQualitySettingsServer

	# Set: pushed to the root viewport at once (APPLY_MODE_IMMEDIATE, the default).
	quality.set_scaling_3d_scale(0.75)
	quality.set_msaa_3d(Viewport.MSAA_4X)
	quality.set_screen_space_aa(Viewport.SCREEN_SPACE_AA_FXAA)

	# Get: the pending values.
	print(quality.get_scaling_3d_scale())  # 0.75
	print(quality.get_msaa_3d())  # 2 (MSAA_4X)

	# Values the renderer can't use are stored but not applied.
	print(quality.is_value_supported(&"use_taa"))  # true on Forward+, false on Compatibility

	# In APPLY_MODE_MANUAL, changes wait for apply().
	quality.apply()
	# Autosave writes the file at the end of the frame; save() writes it now.
	quality.save()
	# load() reads the file into the pending values; apply() pushes them to the viewports.
	quality.load()
	quality.apply()
```
**C#**
```csharp
using Godot;

public partial class QualityOptions : Node
{
    public override void _Ready()
    {
        // Set: pushed to the root viewport at once (APPLY_MODE_IMMEDIATE, the default).
        RenderQualitySettingsServer.SetScaling3DScale(0.75f);
        RenderQualitySettingsServer.SetMsaa3D(Viewport.Msaa.Msaa4X);
        RenderQualitySettingsServer.SetScreenSpaceAA(Viewport.ScreenSpaceAAEnum.Fxaa);

        // Get: the pending values.
        GD.Print(RenderQualitySettingsServer.GetScaling3DScale()); // 0.75
        GD.Print(RenderQualitySettingsServer.GetMsaa3D()); // Msaa4X

        // Methods of the base class SettingsServer go through Singleton.
        // Values the renderer can't use are stored but not applied.
        GD.Print(RenderQualitySettingsServer.Singleton.IsValueSupported("use_taa")); // True on Forward+, False on Compatibility

        // In APPLY_MODE_MANUAL, changes wait for Apply().
        RenderQualitySettingsServer.Singleton.Apply();
        // Autosave writes the file at the end of the frame; Save() writes it now.
        RenderQualitySettingsServer.Singleton.Save();
        // Load() reads the file into the pending values; Apply() pushes them to the viewports.
        RenderQualitySettingsServer.Singleton.Load();
        RenderQualitySettingsServer.Singleton.Apply();
    }
}
```
**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/classes/viewport.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class QualityOptions : public Node {
	GDCLASS(QualityOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *quality = Engine::get_singleton()->get_singleton("RenderQualitySettingsServer");

		// Set: pushed to the root viewport at once (APPLY_MODE_IMMEDIATE, the default).
		quality->call("set_scaling_3d_scale", 0.75);
		quality->call("set_msaa_3d", Viewport::MSAA_4X);
		quality->call("set_screen_space_aa", Viewport::SCREEN_SPACE_AA_FXAA);

		// Get: the pending values.
		double scale = quality->call("get_scaling_3d_scale");
		int64_t msaa = quality->call("get_msaa_3d");
		UtilityFunctions::print(scale, " ", msaa); // 0.75 2

		// Values the renderer can't use are stored but not applied.
		bool taa = quality->call("is_value_supported", StringName("use_taa"));
		UtilityFunctions::print(taa); // true on Forward+, false on Compatibility

		// In APPLY_MODE_MANUAL, changes wait for apply().
		quality->call("apply");
		// Autosave writes the file at the end of the frame; save() writes it now.
		quality->call("save");
		// load() reads the file into the pending values; apply() pushes them to the viewports.
		quality->call("load");
		quality->call("apply");
	}
};
```
Output on Forward+:

```text
0.75
2
true
```

## A render scale slider

The slider sets the render scale while the player drags and follows `scaling_3d_scale_changed`, so it stays right after a [preset](Graphics-Presets) or a reset.

1. Add an `HSlider` to your options menu.
2. Attach the script below.

**GDScript**
```gdscript
class_name RenderScaleSlider
extends HSlider

func _ready() -> void:
	min_value = 0.5
	max_value = 1.0
	step = 0.05
	value = RenderQualitySettingsServer.get_scaling_3d_scale()  # before connecting: no signal
	value_changed.connect(_on_value_changed)
	drag_ended.connect(_on_drag_ended)
	RenderQualitySettingsServer.scaling_3d_scale_changed.connect(_on_scaling_3d_scale_changed)

func _on_value_changed(new_value: float) -> void:
	RenderQualitySettingsServer.set_scaling_3d_scale(new_value)

func _on_drag_ended(_value_changed: bool) -> void:
	RenderQualitySettingsServer.save()

func _on_scaling_3d_scale_changed(scale: float) -> void:
	# A preset, a reset or a loaded file changed the render scale.
	set_value_no_signal(scale)  # no value_changed, no loop
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class RenderScaleSlider : HSlider
{
    public override void _Ready()
    {
        MinValue = 0.5;
        MaxValue = 1.0;
        Step = 0.05;
        Value = RenderQualitySettingsServer.GetScaling3DScale(); // before connecting: no signal
        ValueChanged += OnValueChanged;
        DragEnded += OnDragEnded;
        RenderQualitySettingsServer.Singleton.Scaling3DScaleChanged += OnScaling3DScaleChanged;
    }

    private void OnValueChanged(double value)
    {
        RenderQualitySettingsServer.SetScaling3DScale((float)value);
    }

    private void OnDragEnded(bool valueChanged)
    {
        RenderQualitySettingsServer.Singleton.Save();
    }

    private void OnScaling3DScaleChanged(double scale)
    {
        // A preset, a reset or a loaded file changed the render scale.
        SetValueNoSignal(scale); // no ValueChanged, no loop
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(RenderScaleSlider);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/h_slider.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class RenderScaleSlider : public HSlider {
	GDCLASS(RenderScaleSlider, HSlider)

	Object *quality = nullptr;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		quality = Engine::get_singleton()->get_singleton("RenderQualitySettingsServer");
		set_min(0.5);
		set_max(1.0);
		set_step(0.05);
		set_value(quality->call("get_scaling_3d_scale")); // before connecting: no signal
		connect("value_changed", callable_mp(this, &RenderScaleSlider::on_value_changed));
		connect("drag_ended", callable_mp(this, &RenderScaleSlider::on_drag_ended));
		quality->connect("scaling_3d_scale_changed", callable_mp(this, &RenderScaleSlider::on_scaling_3d_scale_changed));
	}

	void on_value_changed(double p_value) {
		quality->call("set_scaling_3d_scale", p_value);
	}

	void on_drag_ended(bool p_value_changed) {
		quality->call("save");
	}

	void on_scaling_3d_scale_changed(double p_scale) {
		// A preset, a reset or a loaded file changed the render scale.
		set_value_no_signal(p_scale); // no value_changed, no loop
	}
};
```

## Viewport target

By default the values reach the root viewport and the viewports in the server's group. Set `viewport_target` to choose other viewports (see [Viewport Registry](Viewport-Registry#graphics-settings-for-every-viewport)):

- `VIEWPORT_TARGET_ROOT_ONLY`: nothing else.
- `VIEWPORT_TARGET_GROUP` (default): every viewport in the server's group.
- `VIEWPORT_TARGET_ALL_VIEWPORTS`: every viewport in `ViewportServer`.

**GDScript**
```gdscript
RenderQualitySettingsServer.viewport_target = SettingsServer.VIEWPORT_TARGET_ALL_VIEWPORTS
```

**C#**
```csharp
RenderQualitySettingsServer.ViewportTarget = SettingsServer.ViewportTargetMode.AllViewports;
```

**C++ (GDExtension)**
```cpp
RenderQualitySettingsServer::get_singleton()->set_viewport_target(SettingsServer::VIEWPORT_TARGET_ALL_VIEWPORTS);
```

The target is a choice of the game, not a player setting, and is not saved: set it in an autoload. Only [RenderQualitySettingsServer](Class-RenderQualitySettingsServer), [ShadowSettingsServer](Class-ShadowSettingsServer) and [TextureSettingsServer](Class-TextureSettingsServer) have it.

## Further

- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- [Graphics Presets](Graphics-Presets): Low, Medium, High and Ultra set these values together with textures, shadows and effects.
- Class reference: [RenderQualitySettingsServer](Class-RenderQualitySettingsServer), [RenderQualitySettings](Class-RenderQualitySettings), [SettingsServer](Class-SettingsServer).
- Renamed in [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243): the domain was called `video_quality`. If `user://settings/render_quality.ini` does not exist yet, the game reads `user://settings/video_quality.ini` once at startup and writes it under the new name; the old file stays.

Issues: #21, #173, #251
