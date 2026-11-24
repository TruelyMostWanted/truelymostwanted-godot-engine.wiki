# KeyBindingSettingsServer

**Inherits:** [ListSettingsServer](Class-ListSettingsServer) < [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for the player's key bindings of the [InputMap](https://docs.godotengine.org/en/stable/classes/class_inputmap.html) actions.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [clear_binding](#clear_binding)<br>
&emsp;5.2\. [find_conflicts](#find_conflicts)<br>
&emsp;5.3\. [get_action_deadzone](#get_action_deadzone)<br>
&emsp;5.4\. [get_action_names](#get_action_names)<br>
&emsp;5.5\. [get_binding](#get_binding)<br>
&emsp;5.6\. [get_event_label](#get_event_label)<br>
&emsp;5.7\. [get_events](#get_events)<br>
&emsp;5.8\. [get_slot_count](#get_slot_count)<br>
&emsp;5.9\. [has_action](#has_action)<br>
&emsp;5.10\. [rebind](#rebind)<br>
&emsp;5.11\. [reset_action](#reset_action)<br>
&emsp;5.12\. [reset_all](#reset_all)<br>
&emsp;5.13\. [set_action_deadzone](#set_action_deadzone)
<!-- /toc -->

## Description

[KeyBindingSettingsServer](Class-KeyBindingSettingsServer) is the settings domain `"key_bindings"`: it stores the keys, mouse buttons and joypad inputs the player bound to the actions of the project, loads them when the game starts and applies them to [InputMap](https://docs.godotengine.org/en/stable/classes/class_inputmap.html) (in `SettingsServer.APPLY_PHASE_SERVERS`, before the [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html) exists).

A binding is addressed by action, device (`KeyBinding.InputDevice`: keyboard, mouse or gamepad) and slot. A rebinding menu with the columns "Keyboard 1", "Keyboard 2" and "Gamepad" waits for the next input of the player and calls `rebind()` with the slot of the column; the device follows from the event. `find_conflicts()` tells which other actions use the event already, so the game can swap, clear or refuse. `get_event_label()` gives the text for the buttons of the menu.

The settings resource is a [KeyBindingList](Class-KeyBindingList) with one [KeyBinding](Class-KeyBinding) row per slot. The defaults are the [InputMap](https://docs.godotengine.org/en/stable/classes/class_inputmap.html) of the project settings when the game starts, so `reset_action()` and `reset_all()` give back the bindings of the project. Built-in `ui_*` actions are left out unless `ProjectSettings.settings/key_bindings/include_builtin_actions` is `true`.

When the file is loaded, the saved rows replace the bindings of their action. Actions added to the project since the file was saved keep their project bindings; saved actions that the project no longer has are skipped with a warning. Applying replaces the key, mouse button and joypad events of each action; other event types (touch, MIDI, ...) stay.

The file is `user://settings/key_bindings.ini` by default and stores every event as readable text such as `Key:Ctrl+S` or `JoypadMotion:LeftX+` (see [KeyBinding](Class-KeyBinding)). It can also be stored as JSON, XML, TOML or as CSV with one row per event (`ProjectSettings.settings/storage/format`).

All methods below change the pending settings: in `SettingsServer.APPLY_MODE_IMMEDIATE` a change reaches [InputMap](https://docs.godotengine.org/en/stable/classes/class_inputmap.html) at once and is saved at the end of the frame; in `SettingsServer.APPLY_MODE_MANUAL` it waits for `SettingsServer.apply()`.

**GDScript**
```gdscript
var waiting_action = &""
var waiting_slot = 0

func _on_jump_key_button_pressed():
	waiting_action = &"jump"
	waiting_slot = 0

func _input(event):
	if waiting_action.is_empty() or not event.is_pressed():
		return
	if KeyBinding.get_event_device(event) == KeyBinding.INPUT_DEVICE_MAX:
		return # Mouse motion, touch, ...
	get_viewport().set_input_as_handled()
	for other in KeyBindingSettingsServer.find_conflicts(event, waiting_action):
		KeyBindingSettingsServer.clear_binding(other, KeyBinding.get_event_device(event), 0)
	KeyBindingSettingsServer.rebind(waiting_action, event, waiting_slot)
	$JumpKeyButton.text = KeyBindingSettingsServer.get_event_label(event)
	waiting_action = &""
```

**C#**
```csharp
private StringName _waitingAction = "";
private int _waitingSlot = 0;

private void OnJumpKeyButtonPressed()
{
    _waitingAction = "jump";
    _waitingSlot = 0;
}

public override void _Input(InputEvent @event)
{
    if (_waitingAction.IsEmpty || !@event.IsPressed())
    {
        return;
    }
    if (KeyBinding.GetEventDevice(@event) == KeyBinding.InputDevice.Max)
    {
        return; // Mouse motion, touch, ...
    }
    GetViewport().SetInputAsHandled();
    foreach (string other in KeyBindingSettingsServer.FindConflicts(@event, _waitingAction))
    {
        KeyBindingSettingsServer.ClearBinding(other, KeyBinding.GetEventDevice(@event), 0);
    }
    KeyBindingSettingsServer.Rebind(_waitingAction, @event, _waitingSlot);
    GetNode<Button>("JumpKeyButton").Text = KeyBindingSettingsServer.GetEventLabel(@event);
    _waitingAction = "";
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/input_event.hpp>
#include <godot_cpp/classes/key_binding.hpp>
#include <godot_cpp/classes/key_binding_settings_server.hpp>

using namespace godot;

void RebindMenu::_input(const Ref<InputEvent> &p_event) {
	if (waiting_action.is_empty() || !p_event->is_pressed() || KeyBinding::get_event_device(p_event) == KeyBinding::INPUT_DEVICE_MAX) {
		return;
	}
	KeyBindingSettingsServer *bindings = KeyBindingSettingsServer::get_singleton();
	PackedStringArray conflicts = bindings->find_conflicts(p_event, waiting_action);
	for (const String &other : conflicts) {
		bindings->clear_binding(other, KeyBinding::get_event_device(p_event), 0);
	}
	bindings->rebind(waiting_action, p_event, waiting_slot);
	jump_button->set_text(bindings->get_event_label(p_event));
	waiting_action = StringName();
}
```

## Tutorials

- [Guide: Key-Bindings](Key-Bindings)
- [Guide: Settings-Servers](Settings-Servers)

## Properties

None.

## Methods

| Return | Signature |
|---|---|
| `void` | [clear_binding](#clear_binding)(action: `StringName`, device: `int` (`KeyBinding.InputDevice`), slot: `int` = `0`) |
| `PackedStringArray` | [find_conflicts](#find_conflicts)(event: `InputEvent`, ignore_action: `StringName` = `&""`) const |
| `float` | [get_action_deadzone](#get_action_deadzone)(action: `StringName`) const |
| `PackedStringArray` | [get_action_names](#get_action_names)() const |
| `InputEvent` | [get_binding](#get_binding)(action: `StringName`, device: `int` (`KeyBinding.InputDevice`), slot: `int` = `0`) const |
| `String` | [get_event_label](#get_event_label)(event: `InputEvent`) const |
| `InputEvent[]` | [get_events](#get_events)(action: `StringName`) const |
| `int` | [get_slot_count](#get_slot_count)(action: `StringName`, device: `int` (`KeyBinding.InputDevice`)) const |
| `bool` | [has_action](#has_action)(action: `StringName`) const |
| `int` (`Error`) | [rebind](#rebind)(action: `StringName`, event: `InputEvent`, slot: `int` = `0`) |
| `void` | [reset_action](#reset_action)(action: `StringName`) |
| `void` | [reset_all](#reset_all)() |
| `void` | [set_action_deadzone](#set_action_deadzone)(action: `StringName`, deadzone: `float`) |

## Method Descriptions

### clear_binding
`void` **clear_binding**(action: `StringName`, device: `int` (`KeyBinding.InputDevice`), slot: `int` = `0`)

Clears the slot `slot` of `device` of `action`: the action no longer reacts to that input. The empty slot is stored, so the project binding does not come back after a restart; use `reset_action()` for that.

### find_conflicts
`PackedStringArray` **find_conflicts**(event: `InputEvent`, ignore_action: `StringName` = `&""`) const

Returns the actions (except `ignore_action`) that already have a binding for `event` in the pending settings. A pressed key matches a binding by keycode, physical keycode or key label. Bindings for a fixed `KeyBinding.device_id` only conflict with events of that device or of all devices (`-1`).

### get_action_deadzone
`float` **get_action_deadzone**(action: `StringName`) const

Returns the deadzone of `action` (see `KeyBinding.deadzone`).

### get_action_names
`PackedStringArray` **get_action_names**() const

Returns the actions this server manages, in the order of the project settings.

### get_binding
`InputEvent` **get_binding**(action: `StringName`, device: `int` (`KeyBinding.InputDevice`), slot: `int` = `0`) const

Returns the event in the slot `slot` of `device` of `action`, or `null` if the slot is empty.

### get_event_label
`String` **get_event_label**(event: `InputEvent`) const

Returns a short text of `event` for the UI, such as `"Ctrl+S"` or `"Joypad A"`. Same as `KeyBinding.event_to_label()`.

### get_events
`InputEvent[]` **get_events**(action: `StringName`) const

Returns all bound events of `action` in the pending settings: keyboard, mouse and gamepad, each by slot.

### get_slot_count
`int` **get_slot_count**(action: `StringName`, device: `int` (`KeyBinding.InputDevice`)) const

Returns the number of slots of `device` that `action` uses: the highest bound slot plus one, or `0` if no slot of the device is bound.

### has_action
`bool` **has_action**(action: `StringName`) const

Returns `true` if this server manages `action`.

### rebind
`int` (`Error`) **rebind**(action: `StringName`, event: `InputEvent`, slot: `int` = `0`)

Binds `event` to the slot `slot` of `action`; the device follows from the event (see `KeyBinding.get_event_device()`). A pressed key is stored by its physical keycode, and the binding reacts to all devices (see `KeyBinding.device_id`). Other actions that use the same event keep it; check `find_conflicts()` first.

Returns `ERR_DOES_NOT_EXIST` if this server does not manage `action`, and `ERR_INVALID_PARAMETER` for event types that can't be bound or a negative slot.

### reset_action
`void` **reset_action**(action: `StringName`)

Gives `action` back the bindings and the deadzone of the project settings.

### reset_all
`void` **reset_all**()

Gives all actions back the bindings of the project settings. Same as `SettingsServer.reset_to_defaults()`.

### set_action_deadzone
`void` **set_action_deadzone**(action: `StringName`, deadzone: `float`)

Sets the deadzone of `action`, from `0.0` to `1.0` (see `InputMap.action_set_deadzone()`).
