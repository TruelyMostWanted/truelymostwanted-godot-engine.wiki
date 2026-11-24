# InputAction

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One action of the [InputMap](Class-InputMap) as a resource: its name, deadzone and events.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum InputDevice](#enum-inputdevice)<br>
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
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [action](#action)<br>
&emsp;7.2\. [bindings](#bindings)<br>
&emsp;7.3\. [deadzone](#deadzone)<br>
&emsp;7.4\. [events](#events)
<!-- /toc -->

## Description

An [InputAction](Class-InputAction) describes one action of the [InputMap](Class-InputMap) (`"jump"`, `"ui_accept"`, ...) with its `action` name, its `deadzone` and its `events`. `InputMap.get_input_action()` returns a copy of an action as an [InputAction](Class-InputAction), and `InputMap.set_input_action()` applies one. A set of actions is an [InputActions](Class-InputActions). [InputMapSettingsServer](Class-InputMapSettingsServer) stores the player's bindings as [InputActions](Class-InputActions).

The events are available in two forms. `events` is the list of [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html)s for scripts and the Inspector. `bindings` is the same list as readable text that is stored in files, so the resource survives JSON, INI, CSV and `.tres`. The events are separated by `"; "`, for example `Key:Ctrl+S; JoypadButton:A`. A joypad event that is bound to one pad ends with `@` and the device id, for example `JoypadButton:A@1`. Each event has the text form `Type:Value`:

- `Key:Ctrl+S`, `PhysicalKey:W` and `KeyLabel:Shift+A`: an [InputEventKey](https://docs.godotengine.org/en/stable/classes/class_inputeventkey.html) matched by `InputEventKey.keycode`, `InputEventKey.physical_keycode` or `InputEventKey.key_label`. The modifiers are `Ctrl`, `Alt`, `Shift`, `Meta` and `CmdOrCtrl` (`InputEventWithModifiers.command_or_control_autoremap`: Command on macOS, Ctrl on the other platforms). The key names are those of `OS.get_keycode_string()`; unknown codes are written as `#` and the number.
- `MouseButton:Left`, `MouseButton:Ctrl+WheelUp`: an [InputEventMouseButton](https://docs.godotengine.org/en/stable/classes/class_inputeventmousebutton.html). The buttons are `Left`, `Right`, `Middle`, `WheelUp`, `WheelDown`, `WheelLeft`, `WheelRight`, `Extra1` and `Extra2`.
- `JoypadButton:A`: an [InputEventJoypadButton](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadbutton.html) with the names of `JoyButton` in PascalCase (`LeftShoulder`, `DPadUp`, ...) or the button index.
- `JoypadMotion:LeftX+`: an [InputEventJoypadMotion](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadmotion.html) with the axis (`LeftX`, `LeftY`, `RightX`, `RightY`, `TriggerLeft`, `TriggerRight` or the axis index) and the direction (`+` or `-`).

Event types without a text form (touch, MIDI, ...) are kept in `events` but are not part of `bindings`.

**GDScript**
```gdscript
var action = InputAction.new()
action.action = &"jump"
action.deadzone = 0.3
action.bindings = "Key:Space; JoypadButton:A"
InputMap.set_input_action(action)
```

**C#**
```csharp
var action = new InputAction();
action.Action = "jump";
action.Deadzone = 0.3f;
action.Bindings = "Key:Space; JoypadButton:A";
InputMap.Singleton.SetInputAction(action);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/input_action.hpp>

using namespace godot;

String text = InputAction::event_to_text(p_event); // "PhysicalKey:W"
Ref<InputEvent> same = InputAction::text_to_event(text);
```

## Tutorials

- [Guide: Input-Map-Settings](Input-Map-Settings)
- [Guide: Settings-Servers](Settings-Servers)

## Properties

| Type | Name | Default |
|---|---|---|
| `StringName` | [action](#action) | `&""` |
| `String` | [bindings](#bindings) | `""` |
| `float` | [deadzone](#deadzone) | `0.2` |
| `Array[InputEvent]` | [events](#events) | `[]` |

## Methods

| Return | Signature |
|---|---|
| `void` | [add_event](#add_event)(event: `InputEvent`) |
| `void` | [clear_events](#clear_events)() |
| `String` | [event_to_text](#event_to_text)(event: `InputEvent`) static |
| `Array[InputEvent]` | [get_device_events](#get_device_events)(device: `InputDevice`) const |
| `int` | [get_event_count](#get_event_count)() const |
| `InputDevice` | [get_event_device](#get_event_device)(event: `InputEvent`) static |
| `bool` | [has_event](#has_event)(event: `InputEvent`) const |
| `bool` | [remove_event](#remove_event)(event: `InputEvent`) |
| `InputEvent` | [text_to_event](#text_to_event)(text: `String`) static |

## Enumerations

### enum InputDevice

| Constant | Value | Description |
|---|---|---|
| `INPUT_DEVICE_KEYBOARD` | 0 | A key ([InputEventKey](https://docs.godotengine.org/en/stable/classes/class_inputeventkey.html)). |
| `INPUT_DEVICE_MOUSE` | 1 | A mouse button or the mouse wheel ([InputEventMouseButton](https://docs.godotengine.org/en/stable/classes/class_inputeventmousebutton.html)). |
| `INPUT_DEVICE_GAMEPAD` | 2 | A joypad button or axis ([InputEventJoypadButton](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadbutton.html), [InputEventJoypadMotion](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadmotion.html)). |
| `INPUT_DEVICE_MAX` | 3 | The number of devices; also returned by `get_event_device()` for events that can't be bound. |

## Method Descriptions

### add_event
`void` **add_event**(event: `InputEvent`)

Adds `event` to `events`. Does nothing if the action already has the event (see `has_event()`).

### clear_events
`void` **clear_events**()

Removes all events from the action.

### event_to_text
`String` **event_to_text**(event: `InputEvent`) static

Returns the text form of `event` (see the class description), or an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) for event types that have none (touch, MIDI, ...). A key the player presses has all three codes; it is written as `PhysicalKey`, so the binding stays on the same key position on every keyboard layout. A modifier key on its own (such as `PhysicalKey:Shift`) is written without modifiers. The device of the event is not part of the text.

### get_device_events
`Array[InputEvent]` **get_device_events**(device: `InputDevice`) const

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

Returns a new event of the text form `text` (see the class description), or `null` if the text is not valid. Its `InputEvent.device` is `-1` (all devices). `CmdOrCtrl` is resolved here: the event uses `InputEventWithModifiers.command_or_control_autoremap`.

## Property Descriptions

### action
`StringName` **action** = `&""`
- `void set_action(value: StringName)`
- `StringName get_action()`

The name of the action in the [InputMap](Class-InputMap), for example `&"jump"`. The property is not called `name`, because `Resource.resource_name` already uses that name.

### bindings
`String` **bindings** = `""`
- `void set_bindings(value: String)`
- `String get_bindings()`

The events in text form, separated by `"; "`, for example `"Key:Ctrl+S; JoypadButton:A"` (see the class description). This is the stored form of `events`: setting it replaces all events, and the getter returns the events that have a text form. Texts that are not valid are skipped with a warning.

### deadzone
`float` **deadzone** = `0.2`
- `void set_deadzone(value: float)`
- `float get_deadzone()`

The deadzone of the action, from `0.0` to `1.0` (see `InputMap.action_set_deadzone()`).

### events
`Array[InputEvent]` **events** = `[]`
- `void set_events(value: Array[InputEvent])`
- `Array[InputEvent] get_events()`

The events that trigger the action. This list is shown in the Inspector; it is not stored in files, `bindings` is. Event types without a text form (touch, MIDI, ...) are only kept here.
