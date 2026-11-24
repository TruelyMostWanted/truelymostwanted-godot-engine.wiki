# Input map settings

Players expect to rebind keys, mouse buttons and gamepad buttons, see conflicts and get the project's bindings back with one button. `InputMapSettingsServer` is a ready-made [settings server](Settings-Servers) that stores the player's events of the `InputMap` actions and applies them before the first scene runs. Sensitivity, inversion and vibration are a separate domain: [Input Settings](Input-Settings).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Rebind an action](#rebind-an-action)<br>
3\. [Show the current bindings](#show-the-current-bindings)<br>
4\. [Reset bindings](#reset-bindings)<br>
5\. [Let players rebind the GUI keys](#let-players-rebind-the-gui-keys)<br>
6\. [Store the bindings as a table](#store-the-bindings-as-a-table)<br>
7\. [Platforms](#platforms)<br>
8\. [Limitations](#limitations)
<!-- /toc -->

## How it works

`InputMapSettingsServer` (domain `input_map`) is an engine singleton. Its defaults are the actions of the project's **Input Map** when the game starts, so **Reset** gives the player your bindings back. Each action is an `InputAction` with its events. A binding is addressed by action, device (keyboard, mouse or gamepad) and **slot**: slot `n` is the `n`-th event of that device, so a menu with the columns "Keyboard 1", "Keyboard 2" and "Gamepad" maps every cell to one slot. Events are stored as readable text such as `PhysicalKey:W; JoypadButton:A`, in `user://settings/input_map.ini`. By default only your project's own (custom) actions are managed, not Godot's built-in `ui_*` actions.

Full API: [InputMapSettingsServer](Class-InputMapSettingsServer), [InputActions](Class-InputActions), [InputAction](Class-InputAction), [InputMap](Class-InputMap).

## Rebind an action

A button of the rebinding menu waits for the next input of the player. Ignore events that can't be bound (mouse motion, touch), remove the event from other actions that use it, then call `rebind()`. The device follows from the event.

**GDScript**
```gdscript
var waiting_action := &""

func _on_jump_button_pressed() -> void:
	waiting_action = &"jump"
	$JumpButton.text = "..."

func _input(event: InputEvent) -> void:
	if waiting_action.is_empty() or not event.is_pressed():
		return
	var device := InputAction.get_event_device(event)
	if device == InputAction.INPUT_DEVICE_MAX:
		return # Mouse motion, touch, ...
	get_viewport().set_input_as_handled()
	for other in InputMapSettingsServer.find_conflicts(event, waiting_action):
		InputMapSettingsServer.remove_event(other, event)
	InputMapSettingsServer.rebind(waiting_action, event, 0)
	$JumpButton.text = InputMapSettingsServer.get_event_label(event)
	waiting_action = &""
```

**C#**
```csharp
private StringName _waitingAction = "";

private void OnJumpButtonPressed()
{
    _waitingAction = "jump";
    GetNode<Button>("JumpButton").Text = "...";
}

public override void _Input(InputEvent @event)
{
    if (_waitingAction.IsEmpty || !@event.IsPressed())
    {
        return;
    }
    var device = InputAction.GetEventDevice(@event);
    if (device == InputAction.InputDevice.Max)
    {
        return; // Mouse motion, touch, ...
    }
    GetViewport().SetInputAsHandled();
    foreach (string other in InputMapSettingsServer.FindConflicts(@event, _waitingAction))
    {
        InputMapSettingsServer.RemoveEvent(other, @event);
    }
    InputMapSettingsServer.Rebind(_waitingAction, @event, 0);
    GetNode<Button>("JumpButton").Text = InputMapSettingsServer.GetEventLabel(@event);
    _waitingAction = "";
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/input_action.hpp>
#include <godot_cpp/classes/input_map_settings_server.hpp>

void RebindMenu::_input(const Ref<InputEvent> &p_event) {
	InputAction::InputDevice device = InputAction::get_event_device(p_event);
	if (waiting_action.is_empty() || !p_event->is_pressed() || device == InputAction::INPUT_DEVICE_MAX) {
		return;
	}
	InputMapSettingsServer *input_map = InputMapSettingsServer::get_singleton();
	for (const String &other : input_map->find_conflicts(p_event, waiting_action)) {
		input_map->remove_event(other, p_event);
	}
	input_map->rebind(waiting_action, p_event, 0);
	jump_button->set_text(input_map->get_event_label(p_event));
	waiting_action = StringName();
}
```

A pressed key is stored by its physical position, so `W` stays on the same key on an AZERTY keyboard; `get_event_label()` shows the key of the player's layout. Instead of clearing the conflict you can swap the two bindings or refuse the event.

## Show the current bindings

`get_event(action, device, slot)` returns the event of one cell, or `null` for an empty slot.

**GDScript**
```gdscript
var event := InputMapSettingsServer.get_event(&"jump", InputAction.INPUT_DEVICE_GAMEPAD, 0)
$JumpGamepad.text = InputMapSettingsServer.get_event_label(event) if event else "-"
```

**C#**
```csharp
InputEvent ev = InputMapSettingsServer.GetEvent("jump", InputAction.InputDevice.Gamepad, 0);
GetNode<Button>("JumpGamepad").Text = ev != null ? InputMapSettingsServer.GetEventLabel(ev) : "-";
```

**C++ (GDExtension)**
```cpp
Ref<InputEvent> event = InputMapSettingsServer::get_singleton()->get_event("jump", InputAction::INPUT_DEVICE_GAMEPAD, 0);
jump_gamepad->set_text(event.is_valid() ? InputMapSettingsServer::get_singleton()->get_event_label(event) : String("-"));
```

## Reset bindings

`reset_action(action)` gives one action the project bindings back, `reset_all()` all actions. `clear_event(action, device, slot)` removes one binding (the later slots of that device move up); the action is stored with its remaining events, so the project binding does not come back after a restart.

**GDScript**
```gdscript
InputMapSettingsServer.reset_action(&"jump")
InputMapSettingsServer.reset_all()
```

**C#**
```csharp
InputMapSettingsServer.ResetAction("jump");
InputMapSettingsServer.ResetAll();
```

**C++ (GDExtension)**
```cpp
InputMapSettingsServer::get_singleton()->reset_action("jump");
InputMapSettingsServer::get_singleton()->reset_all();
```

## Let players rebind the GUI keys

Godot's built-in `ui_*` actions (menu navigation) are left out by default. Set **Project Settings > Settings > Input Map > Save Mode** to **All** to manage and store them too; at runtime the same choice is `save_mode`.

![Project Settings, section Settings > Input Map](images/Input-Map-Settings/ps-settings-input-map.png)

To list only your own actions in a menu, ask `InputMap` which layer an action belongs to.

**GDScript**
```gdscript
for action in InputMapSettingsServer.get_action_names():
	if InputMap.is_custom_input_action(action):
		_add_row(action)
```

**C#**
```csharp
foreach (string action in InputMapSettingsServer.GetActionNames())
{
    if (InputMap.IsCustomInputAction(action))
    {
        AddRow(action);
    }
}
```

**C++ (GDExtension)**
```cpp
for (const String &action : InputMapSettingsServer::get_singleton()->get_action_names()) {
	if (InputMap::get_singleton()->is_custom_input_action(action)) {
		add_row(action);
	}
}
```

## Store the bindings as a table

With **Settings > Paths > Input Map Settings Path** set to `user://settings/input_map.csv`, the file has one row per action with the columns `action`, `deadzone` and `bindings`, and can be edited in a spreadsheet. The `bindings` cell holds the events in text form, separated by `; `, for example `PhysicalKey:Space; JoypadButton:A` (all forms: [InputAction](Class-InputAction)).

For a project with the actions `jump` (Space and gamepad button A) and `fire` (left mouse button), `save()` writes:

```csv
action,deadzone,bindings
jump,0.20000000298023224,PhysicalKey:Space; JoypadButton:A
fire,0.20000000298023224,MouseButton:Left
```

Actions added to the project later keep their project bindings; stored actions the project no longer has are skipped with a warning.

## Platforms

All platforms. Key labels follow the keyboard layout on Windows, Linux and macOS; on the other platforms they show the US key. Touch, MIDI and other event types stay as the project defines them.

## Limitations

- One set of bindings for all players; every binding reacts to all devices.
- No rebinding menu scene; the code above is the whole menu logic.
- No typed per-value signals; use `settings_changed` of the base class.

Issues: #18, #172
