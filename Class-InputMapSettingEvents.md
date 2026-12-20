# InputMapSettingEvents

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#499](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/499) [!635](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/635)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The content of the CSV settings file of [InputMapSettingsServer](Class-InputMapSettingsServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [actions](#actions)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

The CSV form of [InputActions](Class-InputActions): one [InputMapSettingEvent](Class-InputMapSettingEvent) per event, the rows of an action one after the other. See [InputMapSettingsActions](Class-InputMapSettingsActions) for the other formats. [InputMapSettingsServer](Class-InputMapSettingsServer) converts between [InputActions](Class-InputActions) and this resource when it saves and loads; games do not need this class.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `InputMapSettingEvent[]` | [actions](#actions) | `[]` |

## Property Descriptions

### actions
`InputMapSettingEvent[]` **actions** = `[]`
- `void set_actions(value: InputMapSettingEvent[])`
- `InputMapSettingEvent[] get_actions()`

The rows, one per event. The list is called `actions` like the list of the settings.

## Guides

- No guide yet.
