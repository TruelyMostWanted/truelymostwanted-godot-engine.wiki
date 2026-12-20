# InputMapSettingEvent

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#499](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/499) [!635](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/635)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One event as a row of the CSV file of [InputMapSettingsServer](Class-InputMapSettingsServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [action](#action)<br>
&emsp;3.2\. [deadzone](#deadzone)<br>
&emsp;3.3\. [device](#device)<br>
&emsp;3.4\. [device_id](#device_id)<br>
&emsp;3.5\. [index](#index)<br>
&emsp;3.6\. [input](#input)<br>
&emsp;3.7\. [key_mode](#key_mode)<br>
&emsp;3.8\. [modifiers](#modifiers)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

The CSV form of one [InputMapSettingsEvent](Class-InputMapSettingsEvent) with the name and deadzone of its action: the columns `action`, `index`, `device`, `input`, `modifiers`, `key_mode`, `device_id` and `deadzone`. [InputMapSettingsServer](Class-InputMapSettingsServer) converts between [InputActions](Class-InputActions) and these rows when it saves and loads; games do not need this class.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `StringName` | [action](#action) | `&""` |
| 0.3.0 | `float` | [deadzone](#deadzone) | `0.2` |
| 0.3.0 | `InputMapSettingsEvent.Device` | [device](#device) | `0` |
| 0.3.0 | `String` | [device_id](#device_id) | `"Any"` |
| 0.3.0 | `int` | [index](#index) | `0` |
| 0.3.0 | `String` | [input](#input) | `""` |
| 0.3.0 | `InputMapSettingsEvent.KeyMode` | [key_mode](#key_mode) | `0` |
| 0.3.0 | `String` | [modifiers](#modifiers) | `""` |

## Property Descriptions

### action
`StringName` **action** = `&""`
- `void set_action(value: StringName)`
- `StringName get_action()`

The name of the action. Column `action`.

### deadzone
`float` **deadzone** = `0.2`
- `void set_deadzone(value: float)`
- `float get_deadzone()`

The deadzone of the action, the same in every row of the action. Column `deadzone`.

### device
`InputMapSettingsEvent.Device` **device** = `0`
- `void set_device(value: InputMapSettingsEvent.Device)`
- `InputMapSettingsEvent.Device get_device()`

See [`InputMapSettingsEvent.device`](Class-InputMapSettingsEvent#device). Column `device`.

### device_id
`String` **device_id** = `"Any"`
- `void set_device_id(value: String)`
- `String get_device_id()`

See [`InputMapSettingsEvent.device_id`](Class-InputMapSettingsEvent#device_id). Column `device_id`.

### index
`int` **index** = `0`
- `void set_index(value: int)`
- `int get_index()`

The position of the event in its action, `-1` for an action without events. Column `index`.

### input
`String` **input** = `""`
- `void set_input(value: String)`
- `String get_input()`

See [`InputMapSettingsEvent.input`](Class-InputMapSettingsEvent#input). Empty in the row of an action without events. Column `input`.

### key_mode
`InputMapSettingsEvent.KeyMode` **key_mode** = `0`
- `void set_key_mode(value: InputMapSettingsEvent.KeyMode)`
- `InputMapSettingsEvent.KeyMode get_key_mode()`

See [`InputMapSettingsEvent.key_mode`](Class-InputMapSettingsEvent#key_mode). Column `key_mode`.

### modifiers
`String` **modifiers** = `""`
- `void set_modifiers(value: String)`
- `String get_modifiers()`

See [`InputMapSettingsEvent.modifiers`](Class-InputMapSettingsEvent#modifiers). Column `modifiers`.

## Guides

- No guide yet.
