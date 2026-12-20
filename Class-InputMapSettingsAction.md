# InputMapSettingsAction

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#191](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/191)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One action as stored in the file of [InputMapSettingsServer](Class-InputMapSettingsServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum Layer](#enum-layer)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [action](#action)<br>
&emsp;4.2\. [deadzone](#deadzone)<br>
&emsp;4.3\. [input_events](#input_events)<br>
&emsp;4.4\. [layer](#layer)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

The file form of an [InputAction](Class-InputAction) in the settings file of [InputMapSettingsServer](Class-InputMapSettingsServer): the name, the deadzone, the layer and one [InputMapSettingsEvent](Class-InputMapSettingsEvent) per event. [InputMapSettingsServer](Class-InputMapSettingsServer) converts between [InputActions](Class-InputActions) and these records when it saves and loads; games do not need this class.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `StringName` | [action](#action) | `&""` |
| 0.1.0 | `float` | [deadzone](#deadzone) | `0.2` |
| 0.1.0 | `InputMapSettingsEvent[]` | [input_events](#input_events) | `[]` |
| 0.1.0 | `Layer` | [layer](#layer) | `1` |

## Enumerations

### enum Layer

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `LAYER_BUILT_IN` | 0 | A built-in action of the engine. |
| 0.1.0 | `LAYER_CUSTOM` | 1 | An action of the project. |

## Property Descriptions

### action
`StringName` **action** = `&""`
- `void set_action(value: StringName)`
- `StringName get_action()`

The name of the action.

### deadzone
`float` **deadzone** = `0.2`
- `void set_deadzone(value: float)`
- `float get_deadzone()`

The deadzone of the action.

### input_events
`InputMapSettingsEvent[]` **input_events** = `[]`
- `void set_input_events(value: InputMapSettingsEvent[])`
- `InputMapSettingsEvent[] get_input_events()`

The events of the action, in the order of the action.

### layer
`Layer` **layer** = `1`
- `void set_layer(value: Layer)`
- `Layer get_layer()`

The layer of the action in [InputMap](Class-InputMap): `LAYER_BUILT_IN` for the `ui_*` actions, `LAYER_CUSTOM` for the actions of the project. It is written for information; the project decides the layer when the file is loaded.

## Guides

- No guide yet.
