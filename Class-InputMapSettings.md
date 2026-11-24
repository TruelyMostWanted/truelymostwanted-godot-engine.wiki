# InputMapSettings

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [InputMapSettingsServer](Class-InputMapSettingsServer): the events of all [InputMap](https://docs.godotengine.org/en/stable/classes/class_inputmap.html) actions.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [actions](#actions)
<!-- /toc -->

## Description

The data of the settings domain `"input_map"`: one [InputMapAction](Class-InputMapAction) per bound slot of every action, grouped by action. It holds nothing but the list, so [InputMapSettingsServer](Class-InputMapSettingsServer) can store it as CSV with one row per event. [InputMapSettingsServer](Class-InputMapSettingsServer) keeps three copies of it (defaults, applied and pending values, see `SettingsServer.get_settings()`); use the methods of [InputMapSettingsServer](Class-InputMapSettingsServer) to change the events.

## Tutorials

- [Guide: Input-Map-Settings](Input-Map-Settings)
- [Guide: Settings-Servers](Settings-Servers)

## Properties

| Type | Name | Default |
|---|---|---|
| `Array[InputMapAction]` | [actions](#actions) | `[]` |

## Methods

None.

## Property Descriptions

### actions
`Array[InputMapAction]` **actions** = `[]`
- `void set_actions(value: Array[InputMapAction])`
- `Array[InputMapAction] get_actions()`

The rows, one per slot. An action without any event has one empty row that carries its `InputMapAction.deadzone`.
