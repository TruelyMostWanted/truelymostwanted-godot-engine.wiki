# InputMapSettings

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#18](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/18)

**Inherits:** [Settings](Class-Settings) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The content of a version 2 settings file of [InputMapSettingsServer](Class-InputMapSettingsServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [actions](#actions)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

The file form of [InputActions](Class-InputActions) in the settings files of [InputMapSettingsServer](Class-InputMapSettingsServer) before format version 3: one [InputMapSetting](Class-InputMapSetting) per action. The server only reads it, to load old files; it writes [InputMapSettingsActions](Class-InputMapSettingsActions) (CSV: [InputMapSettingEvents](Class-InputMapSettingEvents)). Games do not need this class.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `InputMapSetting[]` | [actions](#actions) | `[]` |

## Property Descriptions

### actions
`InputMapSetting[]` **actions** = `[]`
- `void set_actions(value: InputMapSetting[])`
- `InputMapSetting[] get_actions()`

The actions, one row each.

## Guides

- No guide yet.
