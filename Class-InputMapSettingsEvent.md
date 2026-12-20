# InputMapSettingsEvent

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#191](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/191)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One event as stored in the file of [InputMapSettingsServer](Class-InputMapSettingsServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Device](#enum-device)<br>
&emsp;4.2\. [enum KeyMode](#enum-keymode)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [device](#device)<br>
&emsp;5.2\. [device_id](#device_id)<br>
&emsp;5.3\. [input](#input)<br>
&emsp;5.4\. [key_mode](#key_mode)<br>
&emsp;5.5\. [modifiers](#modifiers)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [from_event](#from_event)<br>
&emsp;6.2\. [from_text](#from_text)<br>
&emsp;6.3\. [to_event](#to_event)<br>
&emsp;6.4\. [to_text](#to_text)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

The file form of one bindable [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html) (key, mouse button, gamepad button or gamepad axis) in the settings file of [InputMapSettingsServer](Class-InputMapSettingsServer): named fields instead of a sub-resource, the same in JSON, INI, YAML, TOML and XML. [InputMapSettingsServer](Class-InputMapSettingsServer) converts between [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html) and this record when it saves and loads; games do not need this class, but `to_text()` and `from_text()` give the text form `[Device<N>:]<Type>:[<Modifiers>+]<Input>` of an event (see [`InputAction.event_to_text()`](Class-InputAction#event_to_text)). Examples: `Keyboard:W`, `Keyboard:Ctrl+Shift+S`, `Keyboard:CmdOrCtrl+Z`, `Keyboard:Colon`, `Keyboard:Shift+Semicolon`, `Keyboard:Ctrl+Plus`, `Keyboard:Shift`, `KeyboardLabel:W`, `Mouse:Ctrl+Left`, `Gamepad:LeftShoulder`, `GamepadAxis:LeftStickLeft`, `Device3:Gamepad:A`, `Device3:GamepadAxis:RightTrigger`. The fields hold the same values: `Keyboard:Ctrl+Shift+S` is `device` `Keyboard`, `modifiers` `Ctrl+Shift`, `input` `S`; `Device3:GamepadAxis:LeftStickLeft` is `device` `Gamepad`, `input` `LeftStickLeft`, `device_id` `3`.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `Device` | [device](#device) | `0` |
| 0.1.0 | `String` | [device_id](#device_id) | `"Any"` |
| 0.1.0 | `String` | [input](#input) | `""` |
| 0.1.0 | `KeyMode` | [key_mode](#key_mode) | `0` |
| 0.1.0 | `String` | [modifiers](#modifiers) | `""` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `InputMapSettingsEvent` | [from_event](#from_event)(event: `InputEvent`) static |
| 0.1.0 | `InputMapSettingsEvent` | [from_text](#from_text)(text: `String`) static |
| 0.1.0 | `InputEvent` | [to_event](#to_event)() const |
| 0.1.0 | `String` | [to_text](#to_text)() const |

## Enumerations

### enum Device

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `DEVICE_KEYBOARD` | 0 | A key. |
| 0.1.0 | `DEVICE_MOUSE` | 1 | A mouse button. |
| 0.1.0 | `DEVICE_GAMEPAD` | 2 | A gamepad button or axis. |

### enum KeyMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `KEY_MODE_PHYSICAL` | 0 | The key at a position of the keyboard, whatever the layout. |
| 0.1.0 | `KEY_MODE_LABEL` | 1 | The key with a label on the current layout. |
| 0.1.0 | `KEY_MODE_PRINTED` | 2 | The key that prints this character (`InputEventKey.key_label`). |

## Property Descriptions

### device
`Device` **device** = `0`
- `void set_device(value: Device)`
- `Device get_device()`

The kind of event: `DEVICE_KEYBOARD`, `DEVICE_MOUSE` or `DEVICE_GAMEPAD`. Written as `Keyboard`, `Mouse` or `Gamepad`.

### device_id
`String` **device_id** = `"Any"`
- `void set_device_id(value: String)`
- `String get_device_id()`

The pad of a gamepad event: `Any` (all pads) or the number of one pad.

### input
`String` **input** = `""`
- `void set_input(value: String)`
- `String get_input()`

The key, button or axis: a key name of [`OS.get_keycode_string()`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-method-get-keycode-string) such as `W`, `Space`, `Colon` or `Plus` (never a character), a mouse button (`Left`, `WheelUp`, ...), a gamepad button (`A`, `LeftShoulder`, `LeftStickPress`, ...) or a gamepad axis with its direction (`LeftStickLeft`, `LeftStickUp`, `RightTrigger`, ...). The names are those of [`InputAction.text_to_event()`](Class-InputAction#text_to_event).

### key_mode
`KeyMode` **key_mode** = `0`
- `void set_key_mode(value: KeyMode)`
- `KeyMode get_key_mode()`

How a key is matched: `KEY_MODE_PHYSICAL` (the key position, `InputEventKey.physical_keycode`, text type `Keyboard`), `KEY_MODE_LABEL` (the key with this label on the current layout, `InputEventKey.keycode`, `KeyboardLabel`) or `KEY_MODE_PRINTED` (`InputEventKey.key_label`, `KeyboardPrinted`). Only for `DEVICE_KEYBOARD`.

### modifiers
`String` **modifiers** = `""`
- `void set_modifiers(value: String)`
- `String get_modifiers()`

The modifiers, joined by `+`, for example `Ctrl+Shift`. The names are `CmdOrCtrl`, `Ctrl`, `Alt`, `Shift` and `Meta`. Only for keyboard and mouse events.

## Method Descriptions

### from_event
`InputMapSettingsEvent` **from_event**(event: `InputEvent`) static

Returns the record of `event`, or `null` for event types that have none (touch, MIDI, ...). A key with a physical keycode is written with `KEY_MODE_PHYSICAL`, a key with a keycode with `KEY_MODE_LABEL`, a key with only a key label with `KEY_MODE_PRINTED`. The `device_id` is the number of the pad for a gamepad event of one pad, otherwise `Any`.

### from_text
`InputMapSettingsEvent` **from_text**(text: `String`) static

Returns the record of a text form `[Device<N>:]<Type>:[<Modifiers>+]<Input>` such as `Keyboard:Ctrl+S`, `KeyboardLabel:E`, `Mouse:Left`, `Gamepad:A` or `Device1:GamepadAxis:LeftStickLeft`, or `null` if the text is not valid. Everything [`InputAction.text_to_event()`](Class-InputAction#text_to_event) reads is read: `Any:`, the `@N` suffix and the older names (`Key:`, `PhysicalKey:`, `KeyLabel:`, `MouseButton:`, `JoypadButton:`, `JoypadMotion:`, `LeftX-`, `TriggerRight+`, `LeftStick`).

### to_event
`InputEvent` **to_event**() const

Returns a new event of this record, or `null` if it is not valid (no `input`, an unknown name, `modifiers` on a gamepad). The event reacts to all devices (`InputEvent.device` `-1`), a gamepad event with a number in `device_id` only to that pad. A gamepad `input` is a button name or an axis name (`LeftStickLeft`); the older axis form with a sign (`LeftX-`) is read, too.

### to_text
`String` **to_text**() const

Returns the text form `[Device<N>:]<Type>:[<Modifiers>+]<Input>` of this record, as [`InputAction.event_to_text()`](Class-InputAction#event_to_text) writes it: `Keyboard:Ctrl+S`, `KeyboardLabel:E`, `Mouse:Left`, `Gamepad:A`, `GamepadAxis:LeftStickLeft`, `Device1:Gamepad:A` (the prefix only for one pad).

## Guides

- No guide yet.

