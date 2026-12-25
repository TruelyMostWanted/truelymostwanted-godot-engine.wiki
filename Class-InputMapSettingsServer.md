# InputMapSettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#18](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/18)

**Inherits:** [RecordSettingsServer](Class-RecordSettingsServer) < [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for the player's events of the [InputMap](Class-InputMap) actions, mirrored as [InputActions](Class-InputActions).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [action_events_changed(action: `StringName`)](#action_events_changedaction-stringname)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum SaveMode](#enum-savemode)<br>
6\. [What Applies When](#what-applies-when)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [save_mode](#save_mode)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [add_event](#add_event)<br>
&emsp;8.2\. [clear_event](#clear_event)<br>
&emsp;8.3\. [events_to_text](#events_to_text)<br>
&emsp;8.4\. [find_conflicts](#find_conflicts)<br>
&emsp;8.5\. [get_action_deadzone](#get_action_deadzone)<br>
&emsp;8.6\. [get_action_names](#get_action_names)<br>
&emsp;8.7\. [get_event](#get_event)<br>
&emsp;8.8\. [get_event_label](#get_event_label)<br>
&emsp;8.9\. [get_events](#get_events)<br>
&emsp;8.10\. [get_input_action](#get_input_action)<br>
&emsp;8.11\. [get_slot_count](#get_slot_count)<br>
&emsp;8.12\. [has_action](#has_action)<br>
&emsp;8.13\. [rebind](#rebind)<br>
&emsp;8.14\. [remove_event](#remove_event)<br>
&emsp;8.15\. [reset_action](#reset_action)<br>
&emsp;8.16\. [reset_all](#reset_all)<br>
&emsp;8.17\. [set_action_deadzone](#set_action_deadzone)<br>
&emsp;8.18\. [text_to_events](#text_to_events)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Description

`InputMapSettingsServer` is the settings domain `"input_map"`: it stores the keys, mouse buttons and joypad inputs the player bound to the actions of the project, loads them when the game starts and applies them to [InputMap](Class-InputMap).

- **Not here:** sensitivity, inversion, vibration and the global deadzone are a separate domain, see [InputSettingsServer](Class-InputSettingsServer).
- **Slots:** an event slot is addressed by action, device (`InputAction.InputDevice`: keyboard, mouse or gamepad) and slot.
- **Resource:** the settings resource is an [InputActions](Class-InputActions) with one [InputAction](Class-InputAction) per action; the key of a record is [`InputAction.action`](Class-InputAction#action).
- **Defaults:** the [InputMap](Class-InputMap) of the project settings when the game starts.
- **File:** `user://settings/input_map.ini` by default. Loading, applying and the formats: [What Applies When](#what-applies-when).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `SaveMode` | [save_mode](#save_mode) |  |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Error` | [add_event](#add_event)(action: `StringName`, event: `InputEvent`) |
| 0.1.0 | `void` | [clear_event](#clear_event)(action: `StringName`, device: `InputAction.InputDevice`, slot: `int` = `0`) |
| 0.1.0 | `String` | [events_to_text](#events_to_text)(events: `InputEvent[]`) static |
| 0.1.0 | `PackedStringArray` | [find_conflicts](#find_conflicts)(event: `InputEvent`, ignore_action: `StringName` = `&""`) const |
| 0.1.0 | `float` | [get_action_deadzone](#get_action_deadzone)(action: `StringName`) const |
| 0.1.0 | `PackedStringArray` | [get_action_names](#get_action_names)() const |
| 0.1.0 | `InputEvent` | [get_event](#get_event)(action: `StringName`, device: `InputAction.InputDevice`, slot: `int` = `0`) const |
| 0.1.0 | `String` | [get_event_label](#get_event_label)(event: `InputEvent`) const |
| 0.1.0 | `InputEvent[]` | [get_events](#get_events)(action: `StringName`) const |
| 0.1.0 | `InputAction` | [get_input_action](#get_input_action)(action: `StringName`) const |
| 0.1.0 | `int` | [get_slot_count](#get_slot_count)(action: `StringName`, device: `InputAction.InputDevice`) const |
| 0.1.0 | `bool` | [has_action](#has_action)(action: `StringName`) const |
| 0.1.0 | `Error` | [rebind](#rebind)(action: `StringName`, event: `InputEvent`, slot: `int` = `0`) |
| 0.1.0 | `Error` | [remove_event](#remove_event)(action: `StringName`, event: `InputEvent`) |
| 0.1.0 | `void` | [reset_action](#reset_action)(action: `StringName`) |
| 0.1.0 | `void` | [reset_all](#reset_all)() |
| 0.1.0 | `void` | [set_action_deadzone](#set_action_deadzone)(action: `StringName`, deadzone: `float`) |
| 0.1.0 | `InputEvent[]` | [text_to_events](#text_to_events)(text: `String`) static |

## Signals

### action_events_changed(action: `StringName`)

Emitted once for each action whose events in the pending settings changed, whatever changed them: `rebind()`, `add_event()`, `remove_event()`, `clear_event()`, `reset_action()`, `reset_all()`, [`SettingsServer.set_value()`](Class-SettingsServer#set_value), [`SettingsServer.revert()`](Class-SettingsServer#revert), [`SettingsServer.read_from_engine()`](Class-SettingsServer#read_from_engine), [`SettingsServer.load()`](Class-SettingsServer#load) (after the saved actions are merged with the project actions) and [InputActionRebinder](Class-InputActionRebinder) (a swap emits it for both actions). It is not emitted when the events stay the same, and a change of the deadzone alone does not emit it. Connect a rebinding menu to it to refresh the labels of `action`.

It is emitted after the change is applied ([`SettingsServer._value_applied()`](Class-SettingsServer#_value_applied)): [InputMap](Class-InputMap) already has the new events when the signal comes. In `SettingsServer.APPLY_MODE_IMMEDIATE` that is right after [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant), in `SettingsServer.APPLY_MODE_MANUAL` on [`SettingsServer.apply()`](Class-SettingsServer#apply). A rebind of [InputActionRebinder](Class-InputActionRebinder) emits it for every changed action before [`InputActionRebinder.completed`](Class-InputActionRebinder#completedaction-stringname-event_index-int-event-inputevent).

## Enumerations

### enum SaveMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `SAVE_MODE_CUSTOM_ONLY` | 0 | Only the custom actions of the project are managed and stored; the built-in `ui_*` actions are left out. |
| 0.1.0 | `SAVE_MODE_ALL` | 1 | All actions are managed and stored, including the built-in `ui_*` actions, so players can rebind the keys of the GUI. |

## What Applies When

| When | What applies or shows |
|---|---|
| The game starts | The saved bindings are loaded and applied to [InputMap](Class-InputMap) in `SettingsServer.APPLY_PHASE_SERVERS`, before the [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html) exists. |
| The file is loaded | The saved actions replace the bindings of their action. |
| An action was added to the project since the file was saved | It keeps its project bindings. |
| A saved action that the project no longer has | It is skipped with a warning. |
| The settings are applied | The key, mouse button and joypad events of each action are replaced; other event types (touch, MIDI, ...) stay. |
| The player cleared an action | It is saved with its remaining events, so the project binding does not come back. |
| `SettingsServer.APPLY_MODE_IMMEDIATE` | All methods of this class change the pending settings. A change reaches [InputMap](Class-InputMap) at once and is saved at the end of the frame. |
| `SettingsServer.APPLY_MODE_MANUAL` | All methods of this class change the pending settings. A change waits for [`SettingsServer.apply()`](Class-SettingsServer#apply). |
| The file is written, in every format | Every action is stored as a record and every event as a record with named fields, not as [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html) sub-resources: [`InputMapSettingsAction.deadzone`](Class-InputMapSettingsAction#deadzone) and [`InputMapSettingsAction.input_events`](Class-InputMapSettingsAction#input_events) per action; [`InputMapSettingsEvent.device`](Class-InputMapSettingsEvent#device) (`Keyboard`, `Mouse`, `Gamepad`), [`InputMapSettingsEvent.input`](Class-InputMapSettingsEvent#input) (`W`, `Space`, `Left`, `WheelUp`, `A`, `LeftStickLeft`, `RightTrigger`, ...; a gamepad axis has its direction in the name), [`InputMapSettingsEvent.modifiers`](Class-InputMapSettingsEvent#modifiers) (`Ctrl+Shift`), [`InputMapSettingsEvent.key_mode`](Class-InputMapSettingsEvent#key_mode) (`Physical`, `Label` or `Printed`, keyboard only) and [`InputMapSettingsEvent.device_id`](Class-InputMapSettingsEvent#device_id) (`Any` or a joypad number) per event. |
| The format is JSON, YAML, TOML or XML | The events are nested in their action. |
| The format is INI | A section per action and per event. |
| The format is CSV | One row per event with the columns `action`, `index`, `device`, `input`, `modifiers`, `key_mode`, `device_id` and `deadzone` (an action without events is one row with an empty `input`). |
| An action is read back from the file | It equals the action that was saved: the events of the settings are always in a canonical form (one key code, all devices or one joypad). |
| The file has version 2 (one text cell `bindings` per action, such as `Key:Ctrl+S; JoypadButton:A`) | It is still read. |
| The file has version 1 | It is still read. Version 1 files in XML, TOML and YAML give their actions the project bindings until the next save. |

## Property Descriptions

### save_mode
`SaveMode` **save_mode**
- `void set_save_mode(value: SaveMode)`
- `SaveMode get_save_mode()`

Which actions this server manages and stores: only the custom actions of the project by default, or the built-in `ui_*` actions too (see `InputMap.INPUT_ACTION_LAYER_CUSTOM`). The default is the project setting `ProjectSettings.settings/input_map/save_mode`, read when the server is created.

## Method Descriptions

### add_event
`Error` **add_event**(action: `StringName`, event: `InputEvent`)

Adds `event` to `action` as a new binding at the end of its events, without replacing a slot. Does nothing if the action already has the event. The device follows from the event, and the binding reacts to all devices.

Returns `ERR_DOES_NOT_EXIST` if this server does not manage `action`, and `ERR_INVALID_PARAMETER` for event types that can't be bound.

### clear_event
`void` **clear_event**(action: `StringName`, device: `InputAction.InputDevice`, slot: `int` = `0`)

Removes the event in the slot `slot` of `device` of `action`: the action no longer reacts to that input, and the later slots of the device move up. The action stays in the settings with its remaining events, so the project binding does not come back after a restart; use `reset_action()` for that. Does nothing if the slot is empty.

### events_to_text
`String` **events_to_text**(events: `InputEvent[]`) static

Returns the text form of `events`, separated by `"; "`, for example `"Keyboard:Ctrl+S; KeyboardLabel:E; Mouse:Left; Gamepad:A; Device1:GamepadAxis:LeftStickLeft"`. Each item is `[Device<N>:]<Type>:[<Modifiers>+]<Input>`, as written by [`InputAction.event_to_text()`](Class-InputAction#event_to_text). Examples: `Keyboard:W`, `Keyboard:Ctrl+Shift+S`, `Keyboard:CmdOrCtrl+Z`, `Keyboard:Colon`, `Keyboard:Shift+Semicolon`, `Keyboard:Ctrl+Plus`, `Keyboard:Shift`, `KeyboardLabel:W`, `Mouse:Ctrl+Left`, `Gamepad:LeftShoulder`, `GamepadAxis:LeftStickLeft`, `Device3:Gamepad:A`, `Device3:GamepadAxis:RightTrigger`. Events without a text form (touch, MIDI, ...) are skipped.

### find_conflicts
`PackedStringArray` **find_conflicts**(event: `InputEvent`, ignore_action: `StringName` = `&""`) const

Returns the actions (except `ignore_action`) that already have a binding for `event` in the pending settings. A pressed key matches a binding by keycode, physical keycode or key label. Bindings for a fixed device id only conflict with events of that device or of all devices (`-1`). So the game can swap, clear or refuse.

### get_action_deadzone
`float` **get_action_deadzone**(action: `StringName`) const

Returns the deadzone of `action` (see [`InputAction.deadzone`](Class-InputAction#deadzone)).

### get_action_names
`PackedStringArray` **get_action_names**() const

Returns the actions this server manages, in the order of the project settings.

### get_event
`InputEvent` **get_event**(action: `StringName`, device: `InputAction.InputDevice`, slot: `int` = `0`) const

Returns the event in the slot `slot` of `device` of `action`, or `null` if the slot is empty. Slot `n` of a device is the `n`-th event of that device in the action.

### get_event_label
`String` **get_event_label**(event: `InputEvent`) const

Returns a short English text of `event` for the UI, such as the buttons of a rebinding menu, for example `"Ctrl+S"`, `"Left Mouse Button"`, `"Joypad A"` or `"Left Stick Right"`. A physical key shows the key of the current keyboard layout on Windows, Linux and macOS (see `DisplayServer.keyboard_get_label_from_physical()`); on the other platforms it shows the US key. Translate the text with `Object.tr()` if needed.

### get_events
`InputEvent[]` **get_events**(action: `StringName`) const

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

Binds `event` to the slot `slot` of `action`; the device follows from the event (see [`InputAction.get_event_device()`](Class-InputAction#get_event_device)). If the slot is in use, its event is replaced; if `slot` is behind the last one of the device, the event is added at the end. A pressed key is stored by its physical keycode, and the binding reacts to all devices, because the id of a joypad changes when it is reconnected. Other actions that use the same event keep it; check `find_conflicts()` first.

A rebinding menu with the columns "Keyboard 1", "Keyboard 2" and "Gamepad" waits for the next input of the player and calls `rebind()` with the slot of the column.

Returns `ERR_DOES_NOT_EXIST` if this server does not manage `action`, and `ERR_INVALID_PARAMETER` for event types that can't be bound or a negative slot.

### remove_event
`Error` **remove_event**(action: `StringName`, event: `InputEvent`)

Removes the binding of `event` from `action`; the later slots of the device move up. The first binding that matches `event` is removed (a stored `KeyboardLabel:W` matches a pressed W key); if none matches, the binding with the same text form as `event` is removed.

Returns `ERR_DOES_NOT_EXIST` if this server does not manage `action` or the action has no such binding, and `ERR_INVALID_PARAMETER` for event types that can't be bound.

### reset_action
`void` **reset_action**(action: `StringName`)

Gives `action` back the bindings and the deadzone of the project settings.

### reset_all
`void` **reset_all**()

Gives all actions back the bindings of the project settings. Same as [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults).

### set_action_deadzone
`void` **set_action_deadzone**(action: `StringName`, deadzone: `float`)

Sets the deadzone of `action`, from `0.0` to `1.0` (see [`InputMap.action_set_deadzone()`](Class-InputMap#action_set_deadzone)).

### text_to_events
`InputEvent[]` **text_to_events**(text: `String`) static

Returns new events of the text form `text` written by `events_to_text()`: items `[Device<N>:]<Type>:[<Modifiers>+]<Input>` separated by `;`, read like [`InputAction.text_to_event()`](Class-InputAction#text_to_event) (the older names and the `@N` suffix too). Examples: `Keyboard:W`, `Keyboard:Ctrl+Shift+S`, `Keyboard:CmdOrCtrl+Z`, `Keyboard:Colon`, `Keyboard:Shift+Semicolon`, `Keyboard:Ctrl+Plus`, `Keyboard:Shift`, `KeyboardLabel:W`, `Mouse:Ctrl+Left`, `Gamepad:LeftShoulder`, `GamepadAxis:LeftStickLeft`, `Device3:Gamepad:A`, `Device3:GamepadAxis:RightTrigger`. Items that are not valid are skipped. The events react to all devices (`InputEvent.device` `-1`), gamepad events with a `Device<N>:` prefix only to that pad.

## Example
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

## Guides

- [Input Map Settings](Input-Map-Settings)
