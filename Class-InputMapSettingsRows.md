# InputMapSettingsRows

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The content of a version 2 settings file of [InputMapSettingsServer](Class-InputMapSettingsServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [actions](#actions)
<!-- /toc -->

## Description

The file form of [InputActions](Class-InputActions) in the settings files of [InputMapSettingsServer](Class-InputMapSettingsServer) before format version 3: one [InputMapSettingsRow](Class-InputMapSettingsRow) per action. The server only reads it, to load old files; it writes [InputMapSettingsActions](Class-InputMapSettingsActions) (CSV: [InputMapSettingsEventRows](Class-InputMapSettingsEventRows)). Games do not need this class.

## Properties

| Type | Name | Default |
|---|---|---|
| `InputMapSettingsRow[]` | [actions](#actions) | `[]` |

## Property Descriptions

### actions
`InputMapSettingsRow[]` **actions** = `[]`
- `void set_actions(value: InputMapSettingsRow[])`
- `InputMapSettingsRow[] get_actions()`

The actions, one row each.
