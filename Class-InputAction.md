# InputAction

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#172](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/172)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One action of the [InputMap](Class-InputMap) as a resource: its name, deadzone and events.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum InputDevice](#enum-inputdevice)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [action](#action)<br>
&emsp;5.2\. [deadzone](#deadzone)<br>
&emsp;5.3\. [events](#events)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_event](#add_event)<br>
&emsp;6.2\. [clear_events](#clear_events)<br>
&emsp;6.3\. [event_to_text](#event_to_text)<br>
&emsp;6.4\. [get_device_events](#get_device_events)<br>
&emsp;6.5\. [get_event_count](#get_event_count)<br>
&emsp;6.6\. [get_event_device](#get_event_device)<br>
&emsp;6.7\. [has_event](#has_event)<br>
&emsp;6.8\. [remove_event](#remove_event)<br>
&emsp;6.9\. [text_to_event](#text_to_event)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

An `InputAction` describes one action of the [InputMap](Class-InputMap) (`"jump"`, `"ui_accept"`, ...) with its `action` name, its `deadzone` and its `events`. The layers of the [InputMap](Class-InputMap) are [InputActions](Class-InputActions) of `InputAction`s: [`InputMap.get_input_action()`](Class-InputMap#get_input_action) returns the action of the [InputMap](Class-InputMap) itself (changing it changes the [InputMap](Class-InputMap)), and [`InputMap.set_input_action()`](Class-InputMap#set_input_action) puts one into the [InputMap](Class-InputMap). A set of actions is an [InputActions](Class-InputActions). [InputMapSettingsServer](Class-InputMapSettingsServer) stores the player's bindings as [InputActions](Class-InputActions).

`events` is a list of [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html)s. It is stored like any other resource property: a `.tres` file holds the events as sub-resources, the same layout the editor writes, so an `InputAction` or an [InputActions](Class-InputActions) can be edited in the Inspector and saved again. [InputMapSettingsServer](Class-InputMapSettingsServer) stores the player's bindings in readable text instead (see [`InputMapSettingsServer.events_to_text()`](Class-InputMapSettingsServer#events_to_text)).

`event_to_text()` and `text_to_event()` convert one event to and from its text form The grammar is `[Device<N>:]<Type>:[<Modifiers>+]<Input>`. Only keys, mouse buttons, gamepad buttons and gamepad axes have one. Examples: `Keyboard:W`, `Keyboard:Ctrl+Shift+S`, `Keyboard:CmdOrCtrl+Z`, `Keyboard:Colon`, `Keyboard:Shift+Semicolon`, `Keyboard:Ctrl+Plus`, `Keyboard:Shift`, `KeyboardLabel:W`, `Mouse:Ctrl+Left`, `Gamepad:LeftShoulder`, `GamepadAxis:LeftStickLeft`, `Device3:Gamepad:A`, `Device3:GamepadAxis:RightTrigger`.

- `Device<N>:` (optional): only the gamepad with this device number (`InputEvent.device`). Without it the event reacts to all devices; `Any:` is read as well, and so is the `@N` suffix of older texts. It is written only for gamepad events of one pad; keys and mouse buttons are always bound for all devices (the prefix is read, not kept).
- Type: `Keyboard` (an [InputEventKey](https://docs.godotengine.org/en/stable/classes/class_inputeventkey.html) matched by `InputEventKey.physical_keycode`, the key at the same place on every layout, the usual choice for games), `KeyboardLabel` (`InputEventKey.keycode`), `KeyboardPrinted` (`InputEventKey.key_label`), `Mouse` ([InputEventMouseButton](https://docs.godotengine.org/en/stable/classes/class_inputeventmousebutton.html)), `Gamepad` ([InputEventJoypadButton](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadbutton.html)) and `GamepadAxis` ([InputEventJoypadMotion](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadmotion.html)). The older names `PhysicalKey`, `Key`, `KeyLabel`, `MouseButton`, `JoypadButton` and `JoypadMotion` are still read.
- Modifiers (only `Keyboard*` and `Mouse`): `CmdOrCtrl` (`InputEventWithModifiers.command_or_control_autoremap`: Command on macOS, Ctrl on the other platforms), `Ctrl`, `Alt`, `Shift` and `Meta`. They are written in this order and read in any order. A modifier key alone is the input itself (`Keyboard:Shift`).
- Input of a key: a name of [`OS.get_keycode_string()`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-method-get-keycode-string), never a character (`Colon`, `Semicolon`, `Plus`, `Minus`, `At`, `Space`), so `:` and `+` stay separators; unknown codes are written as `#` and the number.
- Input of a mouse button: `Left`, `Right`, `Middle`, `WheelUp`, `WheelDown`, `WheelLeft`, `WheelRight`, `Extra1` or `Extra2`.
- Input of a gamepad button: `A`, `B`, `X`, `Y` (positions, `A` is the bottom one), `LeftShoulder`, `RightShoulder`, `DPadUp`, `DPadDown`, `DPadLeft`, `DPadRight`, `Back`, `Start`, `Guide`, `LeftStickPress`, `RightStickPress`, `Misc1`, `Paddle1` to `Paddle4`, `Touchpad`, or the button index. `LeftStick` and `RightStick` are read as the stick clicks.
- Input of a gamepad axis, with the direction in the name: `LeftStickLeft`, `LeftStickRight`, `LeftStickUp`, `LeftStickDown`, the same for `RightStick`, `LeftTrigger` and `RightTrigger`. Other axes are written as the index with `+` or `-`. The older names with a sign (`LeftX-`, `LeftY+`, `TriggerRight+`) are still read; `GamepadAxis:LeftStickX-` is not valid.

Not valid are, for example, `Gamepad:Ctrl+A` (a gamepad has no modifiers), `Device:Gamepad:A`, `DeviceX:Gamepad:A`, `Keyboard:`, `Keyboard:Ctrl+`, an unknown type and an unknown key.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `StringName` | [action](#action) | `&""` |
| 0.1.0 | `float` | [deadzone](#deadzone) | `0.2` |
| 0.1.0 | `InputEvent[]` | [events](#events) | `[]` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [add_event](#add_event)(event: `InputEvent`) |
| 0.1.0 | `void` | [clear_events](#clear_events)() |
| 0.1.0 | `String` | [event_to_text](#event_to_text)(event: `InputEvent`) static |
| 0.1.0 | `InputEvent[]` | [get_device_events](#get_device_events)(device: `InputDevice`) const |
| 0.1.0 | `int` | [get_event_count](#get_event_count)() const |
| 0.1.0 | `InputDevice` | [get_event_device](#get_event_device)(event: `InputEvent`) static |
| 0.1.0 | `bool` | [has_event](#has_event)(event: `InputEvent`) const |
| 0.1.0 | `bool` | [remove_event](#remove_event)(event: `InputEvent`) |
| 0.1.0 | `InputEvent` | [text_to_event](#text_to_event)(text: `String`) static |

## Enumerations

### enum InputDevice

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `INPUT_DEVICE_KEYBOARD` | 0 | A key ([InputEventKey](https://docs.godotengine.org/en/stable/classes/class_inputeventkey.html)). |
| 0.1.0 | `INPUT_DEVICE_MOUSE` | 1 | A mouse button or the mouse wheel ([InputEventMouseButton](https://docs.godotengine.org/en/stable/classes/class_inputeventmousebutton.html)). |
| 0.1.0 | `INPUT_DEVICE_GAMEPAD` | 2 | A joypad button or axis ([InputEventJoypadButton](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadbutton.html), [InputEventJoypadMotion](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadmotion.html)). |
| 0.1.0 | `INPUT_DEVICE_MAX` | 3 | The number of devices; also returned by `get_event_device()` for events that can't be bound. |

## Property Descriptions

### action
`StringName` **action** = `&""`
- `void set_action(value: StringName)`
- `StringName get_action()`

The name of the action in the [InputMap](Class-InputMap), for example `&"jump"`. The property is not called `name`, because `Resource.resource_name` already uses that name.

### deadzone
`float` **deadzone** = `0.2`
- `void set_deadzone(value: float)`
- `float get_deadzone()`

The deadzone of the action, from `0.0` to `1.0` (see [`InputMap.action_set_deadzone()`](Class-InputMap#action_set_deadzone)).

### events
`InputEvent[]` **events** = `[]`
- `void set_events(value: InputEvent[])`
- `InputEvent[] get_events()`

The events that trigger the action, shown in the Inspector and stored as sub-resources. Setting it replaces all events; `null` entries are skipped. The getter returns a new array: change the events with `add_event()`, `remove_event()` and `clear_events()`, or set the whole list.

## Method Descriptions

### add_event
`void` **add_event**(event: `InputEvent`)

Adds `event` to `events`. Does nothing if the action already has the event (see `has_event()`).

### clear_events
`void` **clear_events**()

Removes all events from the action.

### event_to_text
`String` **event_to_text**(event: `InputEvent`) static

Returns the text form `[Device<N>:]<Type>:[<Modifiers>+]<Input>` of `event` (see the class description), or an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) for event types that have none (touch, MIDI, ...). Examples: `Keyboard:W`, `Keyboard:Ctrl+Shift+S`, `Keyboard:CmdOrCtrl+Z`, `Keyboard:Colon`, `Keyboard:Shift+Semicolon`, `Keyboard:Ctrl+Plus`, `Keyboard:Shift`, `KeyboardLabel:W`, `Mouse:Ctrl+Left`, `Gamepad:LeftShoulder`, `GamepadAxis:LeftStickLeft`, `Device3:Gamepad:A`, `Device3:GamepadAxis:RightTrigger`. A key the player presses has all three codes; it is written as `Keyboard`, so the binding stays on the same key position on every keyboard layout. A modifier key on its own (`Keyboard:Shift`) is written without modifiers. A gamepad event of one pad (`InputEvent.device` `0` or more) starts with `Device<N>:`.

### get_device_events
`InputEvent[]` **get_device_events**(device: `InputDevice`) const

Returns the events of `device` in the order of `events`. For example `INPUT_DEVICE_KEYBOARD` returns all keys of the action.

### get_event_count
`int` **get_event_count**() const

Returns the number of events of the action.

### get_event_device
`InputDevice` **get_event_device**(event: `InputEvent`) static

Returns the device that `event` belongs to: `INPUT_DEVICE_KEYBOARD` for an [InputEventKey](https://docs.godotengine.org/en/stable/classes/class_inputeventkey.html), `INPUT_DEVICE_MOUSE` for an [InputEventMouseButton](https://docs.godotengine.org/en/stable/classes/class_inputeventmousebutton.html), `INPUT_DEVICE_GAMEPAD` for an [InputEventJoypadButton](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadbutton.html) or [InputEventJoypadMotion](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadmotion.html), and `INPUT_DEVICE_MAX` for event types that can't be bound.

### has_event
`bool` **has_event**(event: `InputEvent`) const

Returns `true` if the action has `event` itself or an event that matches it exactly (see `InputEvent.is_match()` with `exact_match` set to `true`).

### remove_event
`bool` **remove_event**(event: `InputEvent`)

Removes `event` or the first event that matches it exactly (see `has_event()`) from the action. Returns `true` if an event was removed, `false` if the action has no such event.

### text_to_event
`InputEvent` **text_to_event**(text: `String`) static

Returns a new event of the text form `text` (`[Device<N>:]<Type>:[<Modifiers>+]<Input>`, see the class description), or `null` if the text is not valid. Examples: `Keyboard:W`, `Keyboard:Ctrl+Shift+S`, `Keyboard:CmdOrCtrl+Z`, `Keyboard:Colon`, `Keyboard:Shift+Semicolon`, `Keyboard:Ctrl+Plus`, `Keyboard:Shift`, `KeyboardLabel:W`, `Mouse:Ctrl+Left`, `Gamepad:LeftShoulder`, `GamepadAxis:LeftStickLeft`, `Device3:Gamepad:A`, `Device3:GamepadAxis:RightTrigger`. Its `InputEvent.device` is the number of the `Device<N>:` prefix for a gamepad event, otherwise `-1` (all devices). `CmdOrCtrl` is resolved here: the event uses `InputEventWithModifiers.command_or_control_autoremap`.

## Example

**GDScript**
```gdscript
var action = InputAction.new()
action.action = &"jump"
action.deadzone = 0.3
action.add_event(InputAction.text_to_event("Keyboard:Space"))
action.add_event(InputAction.text_to_event("Gamepad:A"))
InputMap.set_input_action(action)
ResourceSaver.save(action, "user://jump.tres") # The events are sub-resources of the file.
```

**C#**
```csharp
var action = new InputAction();
action.Action = "jump";
action.Deadzone = 0.3f;
action.AddEvent(InputAction.TextToEvent("Keyboard:Space"));
action.AddEvent(InputAction.TextToEvent("Gamepad:A"));
InputMap.Singleton.SetInputAction(action);
ResourceSaver.Save(action, "user://jump.tres"); // The events are sub-resources of the file.
```

**C#**
```csharp
var action = new InputAction();
action.Action = "jump";
action.Deadzone = 0.3f;
action.AddEvent(InputAction.TextToEvent("Keyboard:Space"));
action.AddEvent(InputAction.TextToEvent("Gamepad:A"));
InputMap.Singleton.SetInputAction(action);
ResourceSaver.Save(action, "user://jump.tres"); // The events are sub-resources of the file.

```

## Guides

- [Input Icons](Input-Icons)
- [Input Map Settings](Input-Map-Settings)
