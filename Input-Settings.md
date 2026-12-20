# Input Settings

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#19](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/19) [!124](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/124)

How input feels for the player: sensitivity and inversion per device, the gamepad deadzone, vibration, and actions that are toggled instead of held. `InputSettingsServer` is the [settings server](Settings-Servers) for them; which key does what is [Input Map Settings](Input-Map-Settings).

A ready-made menu for the first player's device: `InputDeviceOptionButton` in [Device Option Buttons](Device-Option-Buttons).

To follow along, open the folder `input-settings/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/input-settings): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`inverted_mouse_settings.tres`).

<!-- toc -->
**Contents**

1\. [Input and the project settings](#input-and-the-project-settings)<br>
2\. [Project settings](#project-settings)<br>
3\. [The settings resource](#the-settings-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [A mouse sensitivity slider](#a-mouse-sensitivity-slider)<br>
7\. [Further](#further)
<!-- /toc -->

## Input and the project settings

Godot has no global sensitivity or deadzone, so your code reads input from `Input` and the events as usual and passes it through the helpers of the server. Three values go to `Input` directly: touch and mouse emulation start with **Project Settings > Input Devices > Pointing**, accumulated input with the engine default.

![Project Settings, Input Devices > Pointing with Emulate Touch From Mouse and Emulate Mouse From Touch](images/Input-Settings/ps-input-devices-pointing.png)

## Project settings

**Project Settings > Settings > General** sets the folder and the default format of all settings files (see [Settings Servers](Settings-Servers)). Under **Input**, **File Name** and **Override Format** give the input settings their own file name or format.

![Project Settings, Settings > Input](images/Input-Settings/ps-settings-input.png)

## The settings resource

An `InputSettings` holds the player's values, grouped by keyboard, mouse, gamepad, vibration, behavior and the engine values. The server keeps it at runtime and saves it to `user://`; saved as a `.tres` and named in the project setting `settings/input/defaults`, it becomes your defaults.

![Inspector of an InputSettings resource: mouse sensitivity 1.5, mouse Y inverted, vibration strength 0.5](images/Input-Settings/insp-input-settings.png)

## The file

After the [API example](#using-the-api) below, `user://settings/input.ini` holds the values the player changed:

```ini
[root]
$type=InputSettings
$format_version=1
mouse_sensitivity=1.5
mouse_y_inverted=true
vibration_strength=0.5
toggle_actions=aim
metadata/settings_version=1
```

## Using the API

Set and read the values, and use the helpers in your input code: `apply_to_mouse_motion()`, `apply_to_stick()`, `get_look_direction()`, `is_action_active()` for toggled actions and `vibrate()`. Changes are saved at the end of the frame; with `apply_mode = APPLY_MODE_MANUAL`, they wait for `apply()`. In C#, `Apply()`, `Save()` and `Load()` of the base class go through `Singleton`. The C++ examples use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it; they are not compiled for this page.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var input := InputSettingsServer

	# Set: sensitivity and inversion per device, and actions the player toggles instead of holding.
	input.set_sensitivity(InputSettingsServer.DEVICE_MOUSE, 1.5)
	input.set_y_inverted(InputSettingsServer.DEVICE_MOUSE, true)
	input.set_toggle_actions(["aim"])
	input.set_vibration_strength(0.5)

	# Get: the pending values.
	print(input.get_sensitivity(InputSettingsServer.DEVICE_MOUSE))  # 1.5
	print(input.is_y_inverted(InputSettingsServer.DEVICE_MOUSE))  # true

	# Use: your input code passes its input through the helpers.
	print(input.apply_to_mouse_motion(Vector2(10, 4)))  # (15.0, -6.0)

	# In APPLY_MODE_MANUAL, changes wait for apply().
	input.apply()
	# Autosave writes the file at the end of the frame; save() writes it now.
	input.save()
	# load() reads the file into the pending values; apply() makes them the values in use.
	input.load()
	input.apply()
```
**C#**
```csharp
using Godot;

public partial class InputOptions : Node
{
    public override void _Ready()
    {
        // Set: sensitivity and inversion per device, and actions the player toggles instead of holding.
        InputSettingsServer.SetSensitivity(InputSettingsServer.Device.Mouse, 1.5f);
        InputSettingsServer.SetYInverted(InputSettingsServer.Device.Mouse, true);
        InputSettingsServer.SetToggleActions(["aim"]);
        InputSettingsServer.SetVibrationStrength(0.5f);

        // Get: the pending values.
        GD.Print(InputSettingsServer.GetSensitivity(InputSettingsServer.Device.Mouse)); // 1.5
        GD.Print(InputSettingsServer.IsYInverted(InputSettingsServer.Device.Mouse)); // True

        // Use: your input code passes its input through the helpers.
        GD.Print(InputSettingsServer.ApplyToMouseMotion(new Vector2(10, 4))); // (15, -6)

        // Methods of the base class SettingsServer go through Singleton.
        // In APPLY_MODE_MANUAL, changes wait for Apply().
        InputSettingsServer.Singleton.Apply();
        // Autosave writes the file at the end of the frame; Save() writes it now.
        InputSettingsServer.Singleton.Save();
        // Load() reads the file into the pending values; Apply() makes them the values in use.
        InputSettingsServer.Singleton.Load();
        InputSettingsServer.Singleton.Apply();
    }
}
```
**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class InputOptions : public Node {
	GDCLASS(InputOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *input = Engine::get_singleton()->get_singleton("InputSettingsServer");
		const int MOUSE = 1; // InputSettingsServer::DEVICE_MOUSE

		// Set: sensitivity and inversion per device, and actions the player toggles instead of holding.
		input->call("set_sensitivity", MOUSE, 1.5);
		input->call("set_y_inverted", MOUSE, true);
		input->call("set_toggle_actions", PackedStringArray({ "aim" }));
		input->call("set_vibration_strength", 0.5);

		// Get: the pending values.
		double sensitivity = input->call("get_sensitivity", MOUSE);
		bool y_inverted = input->call("is_y_inverted", MOUSE);
		UtilityFunctions::print(sensitivity, " ", y_inverted); // 1.5 true

		// Use: your input code passes its input through the helpers.
		Vector2 look = input->call("apply_to_mouse_motion", Vector2(10, 4));
		UtilityFunctions::print(look); // (15.0, -6.0)

		// In APPLY_MODE_MANUAL, changes wait for apply().
		input->call("apply");
		// Autosave writes the file at the end of the frame; save() writes it now.
		input->call("save");
		// load() reads the file into the pending values; apply() makes them the values in use.
		input->call("load");
		input->call("apply");
	}
};
```
Output (C# prints `True` and `(15, -6)`):

```text
1.5
true
(15.0, -6.0)
```

## A mouse sensitivity slider

The slider sets the sensitivity while the player drags, saves when the drag ends and follows `mouse_sensitivity_changed`, so it stays right after a reset.

1. Add an `HSlider` to your options menu.
2. Attach the script below.

**GDScript**
```gdscript
class_name SensitivitySlider
extends HSlider

func _ready() -> void:
	min_value = 0.1
	max_value = 5.0
	step = 0.1
	value = InputSettingsServer.get_sensitivity(InputSettingsServer.DEVICE_MOUSE)  # before connecting: no signal
	value_changed.connect(_on_value_changed)
	drag_ended.connect(_on_drag_ended)
	InputSettingsServer.mouse_sensitivity_changed.connect(_on_mouse_sensitivity_changed)

func _on_value_changed(new_value: float) -> void:
	InputSettingsServer.set_sensitivity(InputSettingsServer.DEVICE_MOUSE, new_value)

func _on_drag_ended(_value_changed: bool) -> void:
	InputSettingsServer.save()

func _on_mouse_sensitivity_changed(sensitivity: float) -> void:
	# A reset or a loaded file changed the sensitivity.
	set_value_no_signal(sensitivity)  # no value_changed, no loop
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class SensitivitySlider : HSlider
{
    public override void _Ready()
    {
        MinValue = 0.1;
        MaxValue = 5.0;
        Step = 0.1;
        Value = InputSettingsServer.GetSensitivity(InputSettingsServer.Device.Mouse); // before connecting: no signal
        ValueChanged += OnValueChanged;
        DragEnded += OnDragEnded;
        InputSettingsServer.Singleton.MouseSensitivityChanged += OnMouseSensitivityChanged;
    }

    private void OnValueChanged(double value)
    {
        InputSettingsServer.SetSensitivity(InputSettingsServer.Device.Mouse, (float)value);
    }

    private void OnDragEnded(bool valueChanged)
    {
        InputSettingsServer.Singleton.Save();
    }

    private void OnMouseSensitivityChanged(double sensitivity)
    {
        // A reset or a loaded file changed the sensitivity.
        SetValueNoSignal(sensitivity); // no ValueChanged, no loop
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(SensitivitySlider);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/h_slider.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class SensitivitySlider : public HSlider {
	GDCLASS(SensitivitySlider, HSlider)

	static const int MOUSE = 1; // InputSettingsServer::DEVICE_MOUSE
	Object *input = nullptr;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		input = Engine::get_singleton()->get_singleton("InputSettingsServer");
		set_min(0.1);
		set_max(5.0);
		set_step(0.1);
		set_value(input->call("get_sensitivity", MOUSE)); // before connecting: no signal
		connect("value_changed", callable_mp(this, &SensitivitySlider::on_value_changed));
		connect("drag_ended", callable_mp(this, &SensitivitySlider::on_drag_ended));
		input->connect("mouse_sensitivity_changed", callable_mp(this, &SensitivitySlider::on_mouse_sensitivity_changed));
	}

	void on_value_changed(double p_value) {
		input->call("set_sensitivity", MOUSE, p_value);
	}

	void on_drag_ended(bool p_value_changed) {
		input->call("save");
	}

	void on_mouse_sensitivity_changed(double p_sensitivity) {
		// A reset or a loaded file changed the sensitivity.
		set_value_no_signal(p_sensitivity); // no value_changed, no loop
	}
};
```

## Further

- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [other file formats](Settings-Servers#choose-where-and-in-which-format-settings-are-stored), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- Class reference: [InputSettingsServer](Class-InputSettingsServer), [InputSettings](Class-InputSettings), [SettingsServer](Class-SettingsServer).
- [Input Map Settings](Input-Map-Settings): rebinding keys, mouse and gamepad buttons.
- Platforms: all. Vibration depends on the OS and the browser; browsers don't confine the mouse, and capturing it on the Web needs a click first.

Issues: #19, #173
