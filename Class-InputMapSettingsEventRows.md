# InputMapSettingsEventRows

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The content of the CSV settings file of [InputMapSettingsServer](Class-InputMapSettingsServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [actions](#actions)
<!-- /toc -->

## Description

The CSV form of [InputActions](Class-InputActions): one [InputMapSettingsEventRow](Class-InputMapSettingsEventRow) per event, the rows of an action one after the other. See [InputMapSettingsActions](Class-InputMapSettingsActions) for the other formats. [InputMapSettingsServer](Class-InputMapSettingsServer) converts between [InputActions](Class-InputActions) and this resource when it saves and loads; games do not need this class.

## Properties

| Type | Name | Default |
|---|---|---|
| `InputMapSettingsEventRow[]` | [actions](#actions) | `[]` |

## Property Descriptions

### actions
`InputMapSettingsEventRow[]` **actions** = `[]`
- `void set_actions(value: InputMapSettingsEventRow[])`
- `InputMapSettingsEventRow[] get_actions()`

The rows, one per event. The list is called `actions` like the list of the settings.
