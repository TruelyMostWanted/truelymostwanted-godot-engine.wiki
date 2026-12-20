# InputMapSettingsActions

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#191](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/191)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The content of the settings file of [InputMapSettingsServer](Class-InputMapSettingsServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [actions](#actions)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

The file form of [InputActions](Class-InputActions) in the settings file of [InputMapSettingsServer](Class-InputMapSettingsServer) (JSON, INI, YAML, TOML, XML): one [InputMapSettingsAction](Class-InputMapSettingsAction) per action, each with its [InputMapSettingsEvent](Class-InputMapSettingsEvent) records. CSV uses [InputMapSettingEvents](Class-InputMapSettingEvents). [InputMapSettingsServer](Class-InputMapSettingsServer) converts between [InputActions](Class-InputActions) and this resource when it saves and loads; games do not need this class.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `InputMapSettingsAction[]` | [actions](#actions) | `[]` |

## Property Descriptions

### actions
`InputMapSettingsAction[]` **actions** = `[]`
- `void set_actions(value: InputMapSettingsAction[])`
- `InputMapSettingsAction[] get_actions()`

The actions, one record each.

## Guides

- No guide yet.

