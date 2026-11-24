# InputMapSettingsAction

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One action as stored in the file of [InputMapSettingsServer](Class-InputMapSettingsServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [action](#action)<br>
&emsp;3.2\. [deadzone](#deadzone)<br>
&emsp;3.3\. [input_events](#input_events)<br>
&emsp;3.4\. [layer](#layer)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Layer](#enum-layer)
<!-- /toc -->

## Description

The file form of an [InputAction](Class-InputAction) in the settings file of [InputMapSettingsServer](Class-InputMapSettingsServer): the name, the deadzone, the layer and one [InputMapSettingsEvent](Class-InputMapSettingsEvent) per event. [InputMapSettingsServer](Class-InputMapSettingsServer) converts between [InputActions](Class-InputActions) and these records when it saves and loads; games do not need this class.

## Properties

| Type | Name | Default |
|---|---|---|
| `StringName` | [action](#action) | `&""` |
| `float` | [deadzone](#deadzone) | `0.2` |
| `InputMapSettingsEvent[]` | [input_events](#input_events) | `[]` |
| `int` | [layer](#layer) | `1` |

## Property Descriptions

### action

`StringName` action

The name of the action.

### deadzone

`float` deadzone

The deadzone of the action.

### input_events

`InputMapSettingsEvent[]` input_events

The events of the action, in the order of the action.

### layer

`int` layer

The layer of the action in [InputMap](Class-InputMap): `LAYER_BUILT_IN` for the `ui_*` actions, `LAYER_CUSTOM` for the actions of the project. It is written for information; the project decides the layer when the file is loaded.

## Enumerations

### enum Layer

| Constant | Value | Description |
|---|---|---|
| `LAYER_BUILT_IN` | 0 | A built-in action of the engine. |
| `LAYER_CUSTOM` | 1 | An action of the project. |
