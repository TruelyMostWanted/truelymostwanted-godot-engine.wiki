# InputMapAction

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One event slot of an [InputMap](https://docs.godotengine.org/en/stable/classes/class_inputmap.html) action in [InputMapSettings](Class-InputMapSettings).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum InputDevice](#enum-inputdevice)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [event_to_label](#event_to_label)<br>
&emsp;6.2\. [event_to_text](#event_to_text)<br>
&emsp;6.3\. [get_event_device](#get_event_device)<br>
&emsp;6.4\. [get_input_event](#get_input_event)<br>
&emsp;6.5\. [is_empty](#is_empty)<br>
&emsp;6.6\. [set_input_event](#set_input_event)<br>
&emsp;6.7\. [text_to_event](#text_to_event)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [action](#action)<br>
&emsp;7.2\. [deadzone](#deadzone)<br>
&emsp;7.3\. [device](#device)<br>
&emsp;7.4\. [device_id](#device_id)<br>
&emsp;7.5\. [event](#event)<br>
&emsp;7.6\. [slot](#slot)
<!-- /toc -->

## Description

An [InputMapAction](Class-InputMapAction) is one row of the settings domain `"input_map"`: the key, mouse button, joypad button or joypad axis bound to a slot of an [InputMap](https://docs.godotengine.org/en/stable/classes/class_inputmap.html) action. A slot is addressed by `action`, `device` and `slot`, so a rebinding menu with the columns "Keyboard 1", "Keyboard 2" and "Gamepad" maps every cell to one [InputMapAction](Class-InputMapAction).

The event is stored as readable text (`event`), so the saved file can be read and edited by hand and survives JSON, INI and CSV:

- `Key:Ctrl+S`, `PhysicalKey:W` and `KeyLabel:Shift+A`: an [InputEventKey](https://docs.godotengine.org/en/stable/classes/class_inputeventkey.html) matched by `InputEventKey.keycode`, `InputEventKey.physical_keycode` or `InputEventKey.key_label`. The modifiers are `Ctrl`, `Alt`, `Shift`, `Meta` and `CmdOrCtrl` (`InputEventWithModifiers.command_or_control_autoremap`: Command on macOS, Ctrl on the other platforms). The key names are those of `OS.get_keycode_string()`; unknown codes are written as `#` and the number.
- `MouseButton:Left`, `MouseButton:Ctrl+WheelUp`: an [InputEventMouseButton](https://docs.godotengine.org/en/stable/classes/class_inputeventmousebutton.html). The buttons are `Left`, `Right`, `Middle`, `WheelUp`, `WheelDown`, `WheelLeft`, `WheelRight`, `Extra1` and `Extra2`.
- `JoypadButton:A`: an [InputEventJoypadButton](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadbutton.html) with the names of `JoyButton` in PascalCase (`LeftShoulder`, `DPadUp`, ...) or the button index.
- `JoypadMotion:LeftX+`: an [InputEventJoypadMotion](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadmotion.html) with the axis (`LeftX`, `LeftY`, `RightX`, `RightY`, `TriggerLeft`, `TriggerRight` or the axis index) and the direction (`+` or `-`).

An empty `event` is a cleared slot: the project binding of that slot does not come back after a restart.

**GDScript**
```gdscript
var text = InputMapAction.event_to_text(event) # "PhysicalKey:W"
var same = InputMapAction.text_to_event(text)
$Label.text = InputMapAction.event_to_label(same) # "W", or "Z" on an AZERTY keyboard.
```

**C#**
```csharp
string text = InputMapAction.EventToText(@event); // "PhysicalKey:W"
InputEvent same = InputMapAction.TextToEvent(text);
GetNode<Label>("Label").Text = InputMapAction.EventToLabel(same); // "W", or "Z" on an AZERTY keyboard.
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/input_map_action.hpp>

using namespace godot;

String text = InputMapAction::event_to_text(p_event); // "PhysicalKey:W"
Ref<InputEvent> same = InputMapAction::text_to_event(text);
label->set_text(InputMapAction::event_to_label(same)); // "W", or "Z" on an AZERTY keyboard.
```

## Tutorials

- [Guide: Input-Map-Settings](Input-Map-Settings)
- [Guide: Settings-Servers](Settings-Servers)

## Properties

| Type | Name | Default |
|---|---|---|
| `String` | [action](#action) | `""` |
| `float` | [deadzone](#deadzone) | `0.2` |
| `InputDevice` | [device](#device) | `0` |
| `int` | [device_id](#device_id) | `-1` |
| `String` | [event](#event) | `""` |
| `int` | [slot](#slot) | `0` |

## Methods

| Return | Signature |
|---|---|
| `String` | [event_to_label](#event_to_label)(event: `InputEvent`) static |
| `String` | [event_to_text](#event_to_text)(event: `InputEvent`) static |
| `InputDevice` | [get_event_device](#get_event_device)(event: `InputEvent`) static |
| `InputEvent` | [get_input_event](#get_input_event)() const |
| `bool` | [is_empty](#is_empty)() const |
| `void` | [set_input_event](#set_input_event)(event: `InputEvent`) |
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

### event_to_label
`String` **event_to_label**(event: `InputEvent`) static

Returns a short English text of `event` for the UI, for example `"Ctrl+S"`, `"Left Mouse Button"`, `"Joypad A"` or `"Left Stick Right"`. A physical key shows the key of the current keyboard layout on Windows, Linux and macOS (see `DisplayServer.keyboard_get_label_from_physical()`); on the other platforms it shows the US key. Translate the text with `Object.tr()` if needed.

### event_to_text
`String` **event_to_text**(event: `InputEvent`) static

Returns the text form of `event` (see the class description), or an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) for event types that can't be bound (touch, MIDI, ...). A key the player presses has all three codes; it is written as `PhysicalKey`, so the binding stays on the same key position on every keyboard layout. A modifier key on its own (such as `PhysicalKey:Shift`) is written without modifiers. The device of the event is not part of the text, see `device_id`.

### get_event_device
`InputDevice` **get_event_device**(event: `InputEvent`) static

Returns the device that `event` belongs to: `INPUT_DEVICE_KEYBOARD` for an [InputEventKey](https://docs.godotengine.org/en/stable/classes/class_inputeventkey.html), `INPUT_DEVICE_MOUSE` for an [InputEventMouseButton](https://docs.godotengine.org/en/stable/classes/class_inputeventmousebutton.html), `INPUT_DEVICE_GAMEPAD` for an [InputEventJoypadButton](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadbutton.html) or [InputEventJoypadMotion](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadmotion.html), and `INPUT_DEVICE_MAX` for event types that can't be bound.

### get_input_event
`InputEvent` **get_input_event**() const

Returns the event of `event` with `InputEvent.device` set to `device_id`, or `null` if the slot is empty or the text is not valid.

### is_empty
`bool` **is_empty**() const

Returns `true` if `event` is empty (a cleared slot).

### set_input_event
`void` **set_input_event**(event: `InputEvent`)

Sets `event`, `device` and `device_id` from `event`. `null` clears the slot. Fails with an error for event types that can't be bound.

### text_to_event
`InputEvent` **text_to_event**(text: `String`) static

Returns a new event of the text form `text` (see the class description), or `null` if the text is not valid. Its `InputEvent.device` is `-1` (all devices). `CmdOrCtrl` is resolved here: the event uses `InputEventWithModifiers.command_or_control_autoremap`.

## Property Descriptions

### action
`String` **action** = `""`
- `void set_action(value: String)`
- `String get_action()`

The name of the [InputMap](https://docs.godotengine.org/en/stable/classes/class_inputmap.html) action.

### deadzone
`float` **deadzone** = `0.2`
- `void set_deadzone(value: float)`
- `float get_deadzone()`

The deadzone of the action (see `InputMap.action_set_deadzone()`), from `0.0` to `1.0`. All rows of one action carry the same value; [InputMapSettingsServer](Class-InputMapSettingsServer) applies the value of the first row.

### device
`InputDevice` **device** = `0`
- `void set_device(value: InputDevice)`
- `InputDevice get_device()`

The device of the slot. [InputMapSettingsServer](Class-InputMapSettingsServer) numbers the slots per device, so keyboard slot 0 and gamepad slot 0 are different slots.

### device_id
`int` **device_id** = `-1`
- `void set_device_id(value: int)`
- `int get_device_id()`

The device id the binding reacts to; `-1` for all devices. `InputMapSettingsServer.rebind()` stores `-1`, because the id of a joypad changes when it is reconnected. Set a fixed id for local multiplayer.

### event
`String` **event** = `""`
- `void set_event(value: String)`
- `String get_event()`

The bound event in text form, for example `"Key:Ctrl+S"` (see the class description). Empty for a cleared slot.

### slot
`int` **slot** = `0`
- `void set_slot(value: int)`
- `int get_slot()`

The index of the slot within `device`, starting at `0`.
