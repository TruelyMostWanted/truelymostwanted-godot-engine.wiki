# Input Map Settings

The player's key, mouse and gamepad bindings, stored in `user://` and applied to the `InputMap` before the first scene runs. `InputMapSettingsServer` is the [settings server](Settings-Servers) for them; sensitivity, inversion and vibration are [Input Settings](Input-Settings).

<!-- toc -->
**Contents**

1\. [The input map](#the-input-map)<br>
2\. [Project settings](#project-settings)<br>
3\. [The settings resource](#the-settings-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [A rebind button](#a-rebind-button)<br>
7\. [Further](#further)
<!-- /toc -->

## The input map

Define your actions in **Project Settings > Input Map** as usual. These bindings are the defaults: a reset gives them back to the player.

![Project Settings, Input Map with the actions jump, fire and interact](images/Input-Map-Settings/ps-input-map.png)

The `InputMap` keeps its actions in two layers: **BuiltIn** for Godot's `ui_*` actions ("Show Built-in Actions") and **Custom** for yours. `InputMap.get_input_actions(layer)` returns a layer as an `InputActions` resource.

## Project settings

**Project Settings > Settings > General** sets the folder and the default format of all settings files (see [Settings Servers](Settings-Servers)). Under **Input Map**, **Save Mode** picks the actions the player may rebind: **Custom Only** (the default) or **All**, which adds the `ui_*` actions for menu navigation. **File Name** and **Override Format** give the bindings their own file name or format, for example CSV with one row per action.

![Project Settings, Settings > Input Map](images/Input-Map-Settings/ps-settings-input-map.png)

## The settings resource

The server keeps the player's bindings as an `InputActions` with one `InputAction` per action: its name, deadzone and events. A binding is addressed by action, device (keyboard, mouse or gamepad) and slot, the n-th event of that device, so a menu column "Keyboard 2" is slot 1.

![Inspector of an InputAction jump with two events: a key and a joypad button](images/Input-Map-Settings/insp-input-action-jump.png)

A pressed key is stored by its physical position, so W stays on the same key with an AZERTY layout.

## The file

After the [API example](#using-the-api) below, `user://settings/input_map.ini` holds one block per action, with the events as readable text:

```ini
[root]
$type=InputMapSettingsRows
$format_version=1
metadata/settings_version=2
[root/actions/0]
action=jump
deadzone=0.20000000298023224
bindings=PhysicalKey:W; JoypadButton:B
[root/actions/1]
action=fire
deadzone=0.20000000298023224
bindings=MouseButton:Left; JoypadMotion:TriggerRight+
[root/actions/2]
action=interact
deadzone=0.20000000298023224
bindings=PhysicalKey:E
```

Actions you add in a later update keep their project bindings; stored actions the project no longer has are skipped with a warning.

## Using the API

Each change reaches the `InputMap` at once and is saved at the end of the frame; with `apply_mode = APPLY_MODE_MANUAL`, changes wait for `apply()`. In C#, `Apply()`, `Save()` and `Load()` of the base class go through `Singleton`. The C++ examples use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it; they are not compiled for this page.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var input_map := InputMapSettingsServer

	# Set: binds an event to a slot of its device, applied to the InputMap at once.
	var w_key := InputEventKey.new()
	w_key.physical_keycode = KEY_W
	input_map.rebind(&"jump", w_key, 0)  # Keyboard slot 0: W instead of Space.
	input_map.rebind(&"jump", InputAction.text_to_event("JoypadButton:B"), 0)  # The text form of the file.
	input_map.clear_event(&"interact", InputAction.INPUT_DEVICE_GAMEPAD, 0)

	# Get: the event of one slot, and a label for the UI.
	var event := input_map.get_event(&"jump", InputAction.INPUT_DEVICE_KEYBOARD, 0)
	print(input_map.get_event_label(event))  # W
	print(InputMap.action_has_event(&"jump", event))  # true

	# reset_action() gives one action the bindings of the project back.
	input_map.reset_action(&"fire")

	# In APPLY_MODE_MANUAL, changes wait for apply().
	input_map.apply()
	# Autosave writes the file at the end of the frame; save() writes it now.
	input_map.save()
	# load() reads the file into the pending values; apply() pushes them to the InputMap.
	input_map.load()
	input_map.apply()
```
**C#**
```csharp
using Godot;

public partial class InputMapOptions : Node
{
    public override void _Ready()
    {
        // Set: binds an event to a slot of its device, applied to the InputMap at once.
        var wKey = new InputEventKey { PhysicalKeycode = Key.W };
        InputMapSettingsServer.Rebind("jump", wKey, 0); // Keyboard slot 0: W instead of Space.
        InputMapSettingsServer.Rebind("jump", InputAction.TextToEvent("JoypadButton:B"), 0); // The text form of the file.
        InputMapSettingsServer.ClearEvent("interact", InputAction.InputDevice.Gamepad, 0);

        // Get: the event of one slot, and a label for the UI.
        InputEvent ev = InputMapSettingsServer.GetEvent("jump", InputAction.InputDevice.Keyboard, 0);
        GD.Print(InputMapSettingsServer.GetEventLabel(ev)); // W
        GD.Print(InputMap.ActionHasEvent("jump", ev)); // True

        // ResetAction() gives one action the bindings of the project back.
        InputMapSettingsServer.ResetAction("fire");

        // Methods of the base class SettingsServer go through Singleton.
        // In APPLY_MODE_MANUAL, changes wait for Apply().
        InputMapSettingsServer.Singleton.Apply();
        // Autosave writes the file at the end of the frame; Save() writes it now.
        InputMapSettingsServer.Singleton.Save();
        // Load() reads the file into the pending values; Apply() pushes them to the InputMap.
        InputMapSettingsServer.Singleton.Load();
        InputMapSettingsServer.Singleton.Apply();
    }
}
```
**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/input_event_key.hpp>
#include <godot_cpp/classes/input_map.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class InputMapOptions : public Node {
	GDCLASS(InputMapOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *input_map = Engine::get_singleton()->get_singleton("InputMapSettingsServer");
		const int KEYBOARD = 0, GAMEPAD = 2; // InputAction::INPUT_DEVICE_KEYBOARD, INPUT_DEVICE_GAMEPAD

		// Set: binds an event to a slot of its device, applied to the InputMap at once.
		Ref<InputEventKey> w_key;
		w_key.instantiate();
		w_key->set_physical_keycode(KEY_W);
		input_map->call("rebind", StringName("jump"), w_key, 0); // Keyboard slot 0: W instead of Space.
		Array pad_b = input_map->call("text_to_events", "JoypadButton:B"); // The text form of the file.
		input_map->call("rebind", StringName("jump"), pad_b[0], 0);
		input_map->call("clear_event", StringName("interact"), GAMEPAD, 0);

		// Get: the event of one slot, and a label for the UI.
		Ref<InputEvent> event = input_map->call("get_event", StringName("jump"), KEYBOARD, 0);
		String label = input_map->call("get_event_label", event);
		UtilityFunctions::print(label, " ", InputMap::get_singleton()->action_has_event("jump", event)); // W true

		// reset_action() gives one action the bindings of the project back.
		input_map->call("reset_action", StringName("fire"));

		// In APPLY_MODE_MANUAL, changes wait for apply().
		input_map->call("apply");
		// Autosave writes the file at the end of the frame; save() writes it now.
		input_map->call("save");
		// load() reads the file into the pending values; apply() pushes them to the InputMap.
		input_map->call("load");
		input_map->call("apply");
	}
};
```
Output:

```text
W
true
```

## A rebind button

The button shows one slot of an action. Pressed, it waits for the next key, takes that key away from other actions, binds it and saves; it follows `settings_changed`, so a reset updates it.

1. Add a `Button` per action and slot to your options menu.
2. Attach the script below.
3. Set **Action**, **Device** and **Slot** in the Inspector.

**GDScript**
```gdscript
class_name RebindButton
extends Button

## The action this button rebinds, and the slot of the device it shows.
@export var action: StringName = &"jump"
@export var device := InputAction.INPUT_DEVICE_KEYBOARD
@export var slot := 0

func _ready() -> void:
	toggle_mode = true  # Pressed: waiting for the next input.
	_update_text()
	toggled.connect(_on_toggled)
	InputMapSettingsServer.settings_changed.connect(_on_settings_changed)

func _input(event: InputEvent) -> void:
	if not button_pressed or not event.is_pressed():
		return
	if InputAction.get_event_device(event) != device:
		return  # Mouse motion, touch or another device.
	get_viewport().set_input_as_handled()
	# Take the event away from other actions, so that it only does one thing.
	for other in InputMapSettingsServer.find_conflicts(event, action):
		InputMapSettingsServer.remove_event(other, event)
	InputMapSettingsServer.rebind(action, event, slot)
	InputMapSettingsServer.save()
	button_pressed = false

func _on_toggled(on: bool) -> void:
	if on:
		text = "Press a key..."
	else:
		_update_text()

func _on_settings_changed(_names: PackedStringArray) -> void:
	# Also called when a reset or a loaded file changed the bindings.
	_update_text()

func _update_text() -> void:
	var event := InputMapSettingsServer.get_event(action, device, slot)
	text = InputMapSettingsServer.get_event_label(event) if event else "-"
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class RebindButton : Button
{
    /// <summary>The action this button rebinds, and the slot of the device it shows.</summary>
    [Export] public StringName Action { get; set; } = "jump";
    [Export] public InputAction.InputDevice Device { get; set; } = InputAction.InputDevice.Keyboard;
    [Export] public int Slot { get; set; }

    public override void _Ready()
    {
        ToggleMode = true; // Pressed: waiting for the next input.
        UpdateText();
        Toggled += OnToggled;
        InputMapSettingsServer.Singleton.SettingsChanged += OnSettingsChanged;
    }

    public override void _Input(InputEvent @event)
    {
        if (!ButtonPressed || !@event.IsPressed())
        {
            return;
        }
        if (InputAction.GetEventDevice(@event) != Device)
        {
            return; // Mouse motion, touch or another device.
        }
        GetViewport().SetInputAsHandled();
        // Take the event away from other actions, so that it only does one thing.
        foreach (string other in InputMapSettingsServer.FindConflicts(@event, Action))
        {
            InputMapSettingsServer.RemoveEvent(other, @event);
        }
        InputMapSettingsServer.Rebind(Action, @event, Slot);
        InputMapSettingsServer.Singleton.Save();
        ButtonPressed = false;
    }

    private void OnToggled(bool on)
    {
        if (on)
        {
            Text = "Press a key...";
        }
        else
        {
            UpdateText();
        }
    }

    private void OnSettingsChanged(string[] names)
    {
        // Also called when a reset or a loaded file changed the bindings.
        UpdateText();
    }

    private void UpdateText()
    {
        InputEvent ev = InputMapSettingsServer.GetEvent(Action, Device, Slot);
        Text = ev != null ? InputMapSettingsServer.GetEventLabel(ev) : "-";
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(RebindButton);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/button.hpp>
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/input_event.hpp>
#include <godot_cpp/classes/viewport.hpp>
#include <godot_cpp/core/class_db.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class RebindButton : public Button {
	GDCLASS(RebindButton, Button)

	// The action this button rebinds, and the slot of the device it shows.
	StringName action = "jump";
	int device = 0; // InputAction::INPUT_DEVICE_KEYBOARD
	int slot = 0;
	Object *input_map = nullptr;

protected:
	static void _bind_methods() {
		ClassDB::bind_method(D_METHOD("set_action", "action"), &RebindButton::set_action);
		ClassDB::bind_method(D_METHOD("get_action"), &RebindButton::get_action);
		ADD_PROPERTY(PropertyInfo(Variant::STRING_NAME, "action"), "set_action", "get_action");
	}

public:
	void set_action(const StringName &p_action) { action = p_action; }
	StringName get_action() const { return action; }

	void _ready() override {
		input_map = Engine::get_singleton()->get_singleton("InputMapSettingsServer");
		set_toggle_mode(true); // Pressed: waiting for the next input.
		update_text();
		connect("toggled", callable_mp(this, &RebindButton::on_toggled));
		input_map->connect("settings_changed", callable_mp(this, &RebindButton::on_settings_changed));
	}

	void _input(const Ref<InputEvent> &p_event) override {
		if (!is_pressed() || !p_event->is_pressed()) {
			return;
		}
		int event_device = ClassDB::class_call_static("InputAction", "get_event_device", p_event);
		if (event_device != device) {
			return; // Mouse motion, touch or another device.
		}
		get_viewport()->set_input_as_handled();
		// Take the event away from other actions, so that it only does one thing.
		PackedStringArray conflicts = input_map->call("find_conflicts", p_event, action);
		for (const String &other : conflicts) {
			input_map->call("remove_event", StringName(other), p_event);
		}
		input_map->call("rebind", action, p_event, slot);
		input_map->call("save");
		set_pressed(false);
	}

	void on_toggled(bool p_on) {
		if (p_on) {
			set_text("Press a key...");
		} else {
			update_text();
		}
	}

	void on_settings_changed(const PackedStringArray &p_names) {
		// Also called when a reset or a loaded file changed the bindings.
		update_text();
	}

	void update_text() {
		Ref<InputEvent> event = input_map->call("get_event", action, device, slot);
		set_text(event.is_valid() ? String(input_map->call("get_event_label", event)) : String("-"));
	}
};
```

A **Reset** button calls `reset_all()` (or `reset_action()` for one row).

## Further

- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [other file formats](Settings-Servers#choose-where-and-in-which-format-settings-are-stored), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- Class reference: [InputMapSettingsServer](Class-InputMapSettingsServer), [InputActions](Class-InputActions), [InputAction](Class-InputAction) (all text forms of events), [InputMap](Class-InputMap), [ListSettingsServer](Class-ListSettingsServer).
- [Input Settings](Input-Settings): sensitivity, inversion, deadzone, vibration, hold or toggle.
- Platforms: all. Key labels follow the keyboard layout on Windows, Linux and macOS; elsewhere they show the US key. Touch and MIDI events stay as the project defines them.

Issues: #18, #172
