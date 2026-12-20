# Camera 3D Settings

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#28](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/28) [!167](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/167) [!180](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/180)

The player's field of view, clip planes and the strength of camera shake, head bob and motion blur, stored in `user://` and applied to your player cameras by the `Camera3DSettingsServer` ([settings server](Settings-Servers)).

To follow along, open the folder `camera-3d-settings/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/camera-3d-settings): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`wide_fov_no_bob.tres`).

<!-- toc -->
**Contents**

1\. [The camera](#the-camera)<br>
2\. [Project settings](#project-settings)<br>
3\. [The settings resource](#the-settings-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [A field of view slider](#a-field-of-view-slider)<br>
7\. [Further](#further)
<!-- /toc -->

## The camera

Set up your player camera as usual: **FOV**, **Keep Aspect**, **Near** and **Far** in the Inspector are what the settings change. A camera keeps these values until it gets the player's.

![Inspector of a Camera3D: Keep Aspect, FOV 75, Near 0.05, Far 4000](images/Camera-3D-Settings/cam-node-inspector.png)

Add the camera to the group `camera_3d_settings` (**Node** dock > **Groups**). Every camera in the group gets the values when it enters the tree, also after a scene change; cutscene cameras outside the group are never touched.

![Groups of the Camera3D: camera_3d_settings](images/Camera-3D-Settings/cam-node-groups.png)

## Project settings

Open **Project Settings > Settings** with **Advanced Settings** on. Under **General**, set the folder for all settings files (`user://settings`) and the default format (INI).

![Project Settings, Settings > General](images/Audio-Bus-Settings/ps-settings-general.png)

Under **Camera 3D**, set what a new player gets: **Field of View**, **Keep Aspect**, **Near** and **Far**. **File Name** and **Override Format** give the camera its own file name or format.

![Project Settings, Settings > Camera 3D](images/Camera-3D-Settings/ps-settings-camera-3d.png)

## The settings resource

A `Camera3DSettings` holds the player's values. At runtime the server keeps one for you and saves it to `user://`. **Shake Intensity**, **Head Bob Intensity** and **Motion Blur Intensity** (0 to 1) are only stored: your camera code multiplies its effect with them. **Enabled** off gives the cameras their own values back.

![Inspector of a Camera3DSettings: Field of View 90, Shake Intensity 0.5](images/Camera-3D-Settings/insp-camera-3d-settings.png)

## The file

After the [API example](#using-the-api) below, `user://settings/camera_3d.ini` holds the values that differ from the defaults.

```ini
[root]
$type=Camera3DSettings
$format_version=1
field_of_view=90.0
shake_intensity=0.5
metadata/settings_version=1
```

## Using the API

Each change reaches the cameras at once and is saved at the end of the frame; with `apply_mode = APPLY_MODE_MANUAL`, changes wait for `apply()`. `add_camera()` manages a camera without the group.

In C#, `Apply()`, `Save()` and `Load()` of the base class go through `Singleton`. The C++ examples are not compiled here; they use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var camera := Camera3DSettingsServer

	# Set: every Camera3D in the group camera_3d_settings gets the value at once (APPLY_MODE_IMMEDIATE, the default).
	camera.set_field_of_view(90.0)
	# Game-side: only stored; your shake code multiplies its strength with it.
	camera.set_shake_intensity(0.5)

	# Get: the pending values.
	print(camera.get_field_of_view())  # 90.0
	print(camera.get_shake_intensity())  # 0.5

	# In APPLY_MODE_MANUAL, changes wait for apply().
	camera.apply()
	# Autosave writes the file at the end of the frame; save() writes it now.
	camera.save()
	# load() reads the file into the pending values; apply() pushes them to the cameras.
	camera.load()
	camera.apply()
```
**C#**
```csharp
using Godot;

public partial class CameraOptions : Node
{
    public override void _Ready()
    {
        // Set: every Camera3D in the group camera_3d_settings gets the value at once (APPLY_MODE_IMMEDIATE, the default).
        Camera3DSettingsServer.SetFieldOfView(90.0f);
        // Game-side: only stored; your shake code multiplies its strength with it.
        Camera3DSettingsServer.SetShakeIntensity(0.5f);

        // Get: the pending values.
        GD.Print(Camera3DSettingsServer.GetFieldOfView()); // 90
        GD.Print(Camera3DSettingsServer.GetShakeIntensity()); // 0.5

        // Methods of the base class SettingsServer go through Singleton.
        // In APPLY_MODE_MANUAL, changes wait for Apply().
        Camera3DSettingsServer.Singleton.Apply();
        // Autosave writes the file at the end of the frame; Save() writes it now.
        Camera3DSettingsServer.Singleton.Save();
        // Load() reads the file into the pending values; Apply() pushes them to the cameras.
        Camera3DSettingsServer.Singleton.Load();
        Camera3DSettingsServer.Singleton.Apply();
    }
}
```
**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class CameraOptions : public Node {
	GDCLASS(CameraOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *camera = Engine::get_singleton()->get_singleton("Camera3DSettingsServer");

		// Set: every Camera3D in the group camera_3d_settings gets the value at once (APPLY_MODE_IMMEDIATE, the default).
		camera->call("set_field_of_view", 90.0);
		// Game-side: only stored; your shake code multiplies its strength with it.
		camera->call("set_shake_intensity", 0.5);

		// Get: the pending values.
		double fov = camera->call("get_field_of_view");
		double shake = camera->call("get_shake_intensity");
		UtilityFunctions::print(fov, " ", shake); // 90.0 0.5

		// In APPLY_MODE_MANUAL, changes wait for apply().
		camera->call("apply");
		// Autosave writes the file at the end of the frame; save() writes it now.
		camera->call("save");
		// load() reads the file into the pending values; apply() pushes them to the cameras.
		camera->call("load");
		camera->call("apply");
	}
};
```
Output:

```text
90.0
0.5
```

## A field of view slider

The slider sets the field of view while the player drags and follows `field_of_view_changed`, so it stays right after a reset or a loaded file.

1. Add an `HSlider` to your options menu.
2. Attach the script below.

**GDScript**
```gdscript
class_name FovSlider
extends HSlider

func _ready() -> void:
	min_value = 60.0
	max_value = 120.0
	step = 1.0
	value = Camera3DSettingsServer.get_field_of_view()  # before connecting: no signal
	value_changed.connect(_on_value_changed)
	drag_ended.connect(_on_drag_ended)
	Camera3DSettingsServer.field_of_view_changed.connect(_on_field_of_view_changed)

func _on_value_changed(new_value: float) -> void:
	Camera3DSettingsServer.set_field_of_view(new_value)

func _on_drag_ended(_value_changed: bool) -> void:
	Camera3DSettingsServer.save()

func _on_field_of_view_changed(fov: float) -> void:
	# A reset, a loaded file or another menu changed the field of view.
	set_value_no_signal(fov)  # no value_changed, no loop
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class FovSlider : HSlider
{
    public override void _Ready()
    {
        MinValue = 60.0;
        MaxValue = 120.0;
        Step = 1.0;
        Value = Camera3DSettingsServer.GetFieldOfView(); // before connecting: no signal
        ValueChanged += OnValueChanged;
        DragEnded += OnDragEnded;
        Camera3DSettingsServer.Singleton.FieldOfViewChanged += OnFieldOfViewChanged;
    }

    private void OnValueChanged(double value)
    {
        Camera3DSettingsServer.SetFieldOfView((float)value);
    }

    private void OnDragEnded(bool valueChanged)
    {
        Camera3DSettingsServer.Singleton.Save();
    }

    private void OnFieldOfViewChanged(double fov)
    {
        // A reset, a loaded file or another menu changed the field of view.
        SetValueNoSignal(fov); // no ValueChanged, no loop
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(FovSlider);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/h_slider.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class FovSlider : public HSlider {
	GDCLASS(FovSlider, HSlider)

	Object *camera = nullptr;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		camera = Engine::get_singleton()->get_singleton("Camera3DSettingsServer");
		set_min(60.0);
		set_max(120.0);
		set_step(1.0);
		set_value(camera->call("get_field_of_view")); // before connecting: no signal
		connect("value_changed", callable_mp(this, &FovSlider::on_value_changed));
		connect("drag_ended", callable_mp(this, &FovSlider::on_drag_ended));
		camera->connect("field_of_view_changed", callable_mp(this, &FovSlider::on_field_of_view_changed));
	}

	void on_value_changed(double p_value) {
		camera->call("set_field_of_view", p_value);
	}

	void on_drag_ended(bool p_value_changed) {
		camera->call("save");
	}

	void on_field_of_view_changed(double p_fov) {
		// A reset, a loaded file or another menu changed the field of view.
		set_value_no_signal(p_fov); // no value_changed, no loop
	}
};
```

## Further

- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [confirming a change](Settings-Servers#ask-the-player-to-keep-a-risky-change), [other file formats](Settings-Servers#choose-where-and-in-which-format-settings-are-stored), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- Class reference: [Camera3DSettingsServer](Class-Camera3DSettingsServer), [Camera3DSettings](Class-Camera3DSettings), [SettingsServer](Class-SettingsServer).

Issues: #28, #173
