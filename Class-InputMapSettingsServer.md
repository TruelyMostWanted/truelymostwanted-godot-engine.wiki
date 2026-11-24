# InputMapSettingsServer

**Inherits:** [ListSettingsServer](Class-ListSettingsServer) < [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for the player's events of the [InputMap](Class-InputMap) actions, mirrored as [InputActions](Class-InputActions).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum SaveMode](#enum-savemode)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_event](#add_event)<br>
&emsp;6.2\. [clear_event](#clear_event)<br>
&emsp;6.3\. [events_to_text](#events_to_text)<br>
&emsp;6.4\. [find_conflicts](#find_conflicts)<br>
&emsp;6.5\. [get_action_deadzone](#get_action_deadzone)<br>
&emsp;6.6\. [get_action_names](#get_action_names)<br>
&emsp;6.7\. [get_event](#get_event)<br>
&emsp;6.8\. [get_event_label](#get_event_label)<br>
&emsp;6.9\. [get_events](#get_events)<br>
&emsp;6.10\. [get_input_action](#get_input_action)<br>
&emsp;6.11\. [get_slot_count](#get_slot_count)<br>
&emsp;6.12\. [has_action](#has_action)<br>
&emsp;6.13\. [rebind](#rebind)<br>
&emsp;6.14\. [remove_event](#remove_event)<br>
&emsp;6.15\. [reset_action](#reset_action)<br>
&emsp;6.16\. [reset_all](#reset_all)<br>
&emsp;6.17\. [set_action_deadzone](#set_action_deadzone)<br>
&emsp;6.18\. [text_to_events](#text_to_events)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [save_mode](#save_mode)
<!-- /toc -->

## Description

[InputMapSettingsServer](Class-InputMapSettingsServer) is the settings domain `"input_map"`: it stores the keys, mouse buttons and joypad inputs the player bound to the actions of the project, loads them when the game starts and applies them to [InputMap](Class-InputMap) (in `SettingsServer.APPLY_PHASE_SERVERS`, before the [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html) exists). Sensitivity, inversion, vibration and the global deadzone are a separate domain, see [InputSettingsServer](Class-InputSettingsServer).

An event slot is addressed by action, device (`InputAction.InputDevice`: keyboard, mouse or gamepad) and slot. Slot `n` of a device is the `n`-th event of that device in the action. A rebinding menu with the columns "Keyboard 1", "Keyboard 2" and "Gamepad" waits for the next input of the player and calls `rebind()` with the slot of the column; the device follows from the event. `clear_event()` removes the event of a slot, and the later slots of that device move up. `find_conflicts()` tells which other actions use the event already, so the game can swap, clear or refuse. `get_event_label()` gives the text for the buttons of the menu.

The settings resource is an [InputActions](Class-InputActions) with one [InputAction](Class-InputAction) per action; the key of an entry is `InputAction.action`. The defaults are the [InputMap](Class-InputMap) of the project settings when the game starts, so `reset_action()` and `reset_all()` give back the bindings of the project. `save_mode` decides which actions are managed: only the custom actions of the project by default, or the built-in `ui_*` actions too (see `InputMap.INPUT_ACTION_LAYER_CUSTOM`).

When the file is loaded, the saved actions replace the bindings of their action. Actions added to the project since the file was saved keep their project bindings; saved actions that the project no longer has are skipped with a warning. Applying replaces the key, mouse button and joypad events of each action; other event types (touch, MIDI, ...) stay. An action that the player cleared is saved with its remaining events, so the project binding does not come back.

The file is `user://settings/input_map.ini` by default and stores the events of every action as one readable text such as `Key:Ctrl+S; JoypadMotion:LeftX+` (see `events_to_text()`), not as [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html) sub-resources. Every format of `ProjectSettings.settings/general/default_format` keeps this layout; CSV has one row per action with the columns `action`, `deadzone` and `bindings`. The events of the settings are always in this text form (one key code, all devices or one joypad), so an action read back from the file equals the action that was saved. Files of the first layout of this server (version 1, [InputActions](Class-InputActions) with a `bindings` property) are still read in JSON, INI and CSV; in XML, TOML and YAML their actions get the project bindings until the next save.

All methods below change the pending settings: in `SettingsServer.APPLY_MODE_IMMEDIATE` a change reaches [InputMap](Class-InputMap) at once and is saved at the end of the frame; in `SettingsServer.APPLY_MODE_MANUAL` it waits for `SettingsServer.apply()`.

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
	if InputAction.get_event_device(event) == InputAction.INPUT_DEVICE_MAX:
		return # Mouse motion, touch, ...
	get_viewport().set_input_as_handled()
	for other in InputMapSettingsServer.find_conflicts(event, waiting_action):
		InputMapSettingsServer.remove_event(other, event)
	InputMapSettingsServer.rebind(waiting_action, event, waiting_slot)
	$JumpKeyButton.text = InputMapSettingsServer.get_event_label(event)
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
    if (InputAction.GetEventDevice(@event) == InputAction.InputDevice.Max)
    {
        return; // Mouse motion, touch, ...
    }
    GetViewport().SetInputAsHandled();
    foreach (string other in InputMapSettingsServer.FindConflicts(@event, _waitingAction))
    {
        InputMapSettingsServer.RemoveEvent(other, @event);
    }
    InputMapSettingsServer.Rebind(_waitingAction, @event, _waitingSlot);
    GetNode<Button>("JumpKeyButton").Text = InputMapSettingsServer.GetEventLabel(@event);
    _waitingAction = "";
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/input_event.hpp>
#include <godot_cpp/classes/input_action.hpp>
#include <godot_cpp/classes/input_map_settings_server.hpp>

using namespace godot;

void RebindMenu::_input(const Ref<InputEvent> &p_event) {
	if (waiting_action.is_empty() || !p_event->is_pressed() || InputAction::get_event_device(p_event) == InputAction::INPUT_DEVICE_MAX) {
		return;
	}
	InputMapSettingsServer *bindings = InputMapSettingsServer::get_singleton();
	PackedStringArray conflicts = bindings->find_conflicts(p_event, waiting_action);
	for (const String &other : conflicts) {
		bindings->remove_event(other, p_event);
	}
	bindings->rebind(waiting_action, p_event, waiting_slot);
	jump_button->set_text(bindings->get_event_label(p_event));
	waiting_action = StringName();
}
```

## Tutorials

- [Guide: Input-Map-Settings](Input-Map-Settings)
- [Guide: Settings-Servers](Settings-Servers)

## Properties

| Type | Name | Default |
|---|---|---|
| `SaveMode` | [save_mode](#save_mode) |  |

## Methods

| Return | Signature |
|---|---|
| `Error` | [add_event](#add_event)(action: `StringName`, event: `InputEvent`) |
| `void` | [clear_event](#clear_event)(action: `StringName`, device: `InputAction.InputDevice`, slot: `int` = `0`) |
| `String` | [events_to_text](#events_to_text)(events: `Array[InputEvent]`) static |
| `PackedStringArray` | [find_conflicts](#find_conflicts)(event: `InputEvent`, ignore_action: `StringName` = `&""`) const |
| `float` | [get_action_deadzone](#get_action_deadzone)(action: `StringName`) const |
| `PackedStringArray` | [get_action_names](#get_action_names)() const |
| `InputEvent` | [get_event](#get_event)(action: `StringName`, device: `InputAction.InputDevice`, slot: `int` = `0`) const |
| `String` | [get_event_label](#get_event_label)(event: `InputEvent`) const |
| `Array[InputEvent]` | [get_events](#get_events)(action: `StringName`) const |
| `InputAction` | [get_input_action](#get_input_action)(action: `StringName`) const |
| `int` | [get_slot_count](#get_slot_count)(action: `StringName`, device: `InputAction.InputDevice`) const |
| `bool` | [has_action](#has_action)(action: `StringName`) const |
| `Error` | [rebind](#rebind)(action: `StringName`, event: `InputEvent`, slot: `int` = `0`) |
| `Error` | [remove_event](#remove_event)(action: `StringName`, event: `InputEvent`) |
| `void` | [reset_action](#reset_action)(action: `StringName`) |
| `void` | [reset_all](#reset_all)() |
| `void` | [set_action_deadzone](#set_action_deadzone)(action: `StringName`, deadzone: `float`) |
| `Array[InputEvent]` | [text_to_events](#text_to_events)(text: `String`) static |

## Enumerations

### enum SaveMode

| Constant | Value | Description |
|---|---|---|
| `SAVE_MODE_CUSTOM_ONLY` | 0 | Only the custom actions of the project are managed and stored; the built-in `ui_*` actions are left out. |
| `SAVE_MODE_ALL` | 1 | All actions are managed and stored, including the built-in `ui_*` actions, so players can rebind the keys of the GUI. |

## Method Descriptions

### add_event
`Error` **add_event**(action: `StringName`, event: `InputEvent`)

Adds `event` to `action` as a new binding at the end of its events, without replacing a slot. Does nothing if the action already has the event. The device follows from the event, and the binding reacts to all devices.

Returns `ERR_DOES_NOT_EXIST` if this server does not manage `action`, and `ERR_INVALID_PARAMETER` for event types that can't be bound.

### clear_event
`void` **clear_event**(action: `StringName`, device: `InputAction.InputDevice`, slot: `int` = `0`)

Removes the event in the slot `slot` of `device` of `action`: the action no longer reacts to that input, and the later slots of the device move up. The action stays in the settings with its remaining events, so the project binding does not come back after a restart; use `reset_action()` for that. Does nothing if the slot is empty.

### events_to_text
`String` **events_to_text**(events: `Array[InputEvent]`) static

Returns the stored text form of `events`: the text of each event (see `InputAction.event_to_text()`), separated by `"; "`, for example `"Key:Ctrl+S; JoypadButton:A"`. A joypad event that is bound to one pad ends with `@` and the device id, for example `JoypadButton:A@1`. Events without a text form (touch, MIDI, ...) are left out. This is the `bindings` value of an action in the settings file.

### find_conflicts
`PackedStringArray` **find_conflicts**(event: `InputEvent`, ignore_action: `StringName` = `&""`) const

Returns the actions (except `ignore_action`) that already have a binding for `event` in the pending settings. A pressed key matches a binding by keycode, physical keycode or key label. Bindings for a fixed device id only conflict with events of that device or of all devices (`-1`).

### get_action_deadzone
`float` **get_action_deadzone**(action: `StringName`) const

Returns the deadzone of `action` (see `InputAction.deadzone`).

### get_action_names
`PackedStringArray` **get_action_names**() const

Returns the actions this server manages, in the order of the project settings.

### get_event
`InputEvent` **get_event**(action: `StringName`, device: `InputAction.InputDevice`, slot: `int` = `0`) const

Returns the event in the slot `slot` of `device` of `action`, or `null` if the slot is empty.

### get_event_label
`String` **get_event_label**(event: `InputEvent`) const

Returns a short English text of `event` for the UI, for example `"Ctrl+S"`, `"Left Mouse Button"`, `"Joypad A"` or `"Left Stick Right"`. A physical key shows the key of the current keyboard layout on Windows, Linux and macOS (see `DisplayServer.keyboard_get_label_from_physical()`); on the other platforms it shows the US key. Translate the text with `Object.tr()` if needed.

### get_events
`Array[InputEvent]` **get_events**(action: `StringName`) const

Returns all bound events of `action` in the pending settings: keyboard, mouse and gamepad.

### get_input_action
`InputAction` **get_input_action**(action: `StringName`) const

Returns a copy of `action` in the pending settings as an [InputAction](Class-InputAction), or `null` if this server does not manage it. Changing the copy does not change the settings; use the methods of this class for that.

### get_slot_count
`int` **get_slot_count**(action: `StringName`, device: `InputAction.InputDevice`) const

Returns the number of events of `device` that `action` has, which is the number of slots in use. It is `0` if no event of the device is bound.

### has_action
`bool` **has_action**(action: `StringName`) const

Returns `true` if this server manages `action`.

### rebind
`Error` **rebind**(action: `StringName`, event: `InputEvent`, slot: `int` = `0`)

Binds `event` to the slot `slot` of `action`; the device follows from the event (see `InputAction.get_event_device()`). If the slot is in use, its event is replaced; if `slot` is behind the last one of the device, the event is added at the end. A pressed key is stored by its physical keycode, and the binding reacts to all devices, because the id of a joypad changes when it is reconnected. Other actions that use the same event keep it; check `find_conflicts()` first.

Returns `ERR_DOES_NOT_EXIST` if this server does not manage `action`, and `ERR_INVALID_PARAMETER` for event types that can't be bound or a negative slot.

### remove_event
`Error` **remove_event**(action: `StringName`, event: `InputEvent`)

Removes the binding of `event` from `action`; the later slots of the device move up. The first binding that matches `event` is removed (a stored `Key:W` matches a pressed W key); if none matches, the binding with the same text form as `event` is removed.

Returns `ERR_DOES_NOT_EXIST` if this server does not manage `action` or the action has no such binding, and `ERR_INVALID_PARAMETER` for event types that can't be bound.

### reset_action
`void` **reset_action**(action: `StringName`)

Gives `action` back the bindings and the deadzone of the project settings.

### reset_all
`void` **reset_all**()

Gives all actions back the bindings of the project settings. Same as `SettingsServer.reset_to_defaults()`.

### set_action_deadzone
`void` **set_action_deadzone**(action: `StringName`, deadzone: `float`)

Sets the deadzone of `action`, from `0.0` to `1.0` (see `InputMap.action_set_deadzone()`).

### text_to_events
`Array[InputEvent]` **text_to_events**(text: `String`) static

Returns new events of the text form `text` written by `events_to_text()`. Items that are not valid are skipped. The events react to all devices (`InputEvent.device` `-1`), joypad events with `@` and a device id only to that pad.

## Property Descriptions

### save_mode
`SaveMode` **save_mode**
- `void set_save_mode(value: SaveMode)`
- `SaveMode get_save_mode()`

Which actions this server manages and stores. The default is the project setting `ProjectSettings.settings/input_map/save_mode`, read when the server is created.
