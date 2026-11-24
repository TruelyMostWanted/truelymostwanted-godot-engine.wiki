# InputMapSettingsEventRow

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
&emsp;3.8\. [modifiers](#modifiers)
<!-- /toc -->

## Description

The CSV form of one [InputMapSettingsEvent](Class-InputMapSettingsEvent) with the name and deadzone of its action: the columns `action`, `index`, `device`, `input`, `modifiers`, `key_mode`, `device_id` and `deadzone`. [InputMapSettingsServer](Class-InputMapSettingsServer) converts between [InputActions](Class-InputActions) and these rows when it saves and loads; games do not need this class.

## Properties

| Type | Name | Default |
|---|---|---|
| `StringName` | [action](#action) | `&""` |
| `float` | [deadzone](#deadzone) | `0.2` |
| `int` | [device](#device) | `0` |
| `String` | [device_id](#device_id) | `"Any"` |
| `int` | [index](#index) | `0` |
| `String` | [input](#input) | `""` |
| `int` | [key_mode](#key_mode) | `0` |
| `String` | [modifiers](#modifiers) | `""` |

## Property Descriptions

### action

`StringName` action

The name of the action. Column `action`.

### deadzone

`float` deadzone

The deadzone of the action, the same in every row of the action. Column `deadzone`.

### device

`int` device

See `InputMapSettingsEvent.device`. Column `device`.

### device_id

`String` device_id

See `InputMapSettingsEvent.device_id`. Column `device_id`.

### index

`int` index

The position of the event in its action, `-1` for an action without events. Column `index`.

### input

`String` input

See `InputMapSettingsEvent.input`. Empty in the row of an action without events. Column `input`.

### key_mode

`int` key_mode

See `InputMapSettingsEvent.key_mode`. Column `key_mode`.

### modifiers

`String` modifiers

See `InputMapSettingsEvent.modifiers`. Column `modifiers`.
