# InputMapSetting

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#499](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/499) [!635](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/635)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One action as stored in a version 2 file of [InputMapSettingsServer](Class-InputMapSettingsServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [action](#action)<br>
&emsp;3.2\. [bindings](#bindings)<br>
&emsp;3.3\. [deadzone](#deadzone)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

The file form of an [InputAction](Class-InputAction) in the settings files of [InputMapSettingsServer](Class-InputMapSettingsServer) before format version 3: the events are one text cell (`bindings`). The server only reads it, to load old files; it writes [InputMapSettingsAction](Class-InputMapSettingsAction) and [InputMapSettingEvent](Class-InputMapSettingEvent). Games do not need this class.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `StringName` | [action](#action) | `&""` |
| 0.3.0 | `String` | [bindings](#bindings) | `""` |
| 0.3.0 | `float` | [deadzone](#deadzone) | `0.2` |

## Property Descriptions

### action
`StringName` **action** = `&""`
- `void set_action(value: StringName)`
- `StringName get_action()`

The name of the action.

### bindings
`String` **bindings** = `""`
- `void set_bindings(value: String)`
- `String get_bindings()`

The events of the action as text, as written by [`InputMapSettingsServer.events_to_text()`](Class-InputMapSettingsServer#events_to_text), for example `Key:Ctrl+J; JoypadButton:A`. The names of version 2 are read by [`InputMapSettingsServer.text_to_events()`](Class-InputMapSettingsServer#text_to_events).

### deadzone
`float` **deadzone** = `0.2`
- `void set_deadzone(value: float)`
- `float get_deadzone()`

The deadzone of the action.

## Guides

- No guide yet.
