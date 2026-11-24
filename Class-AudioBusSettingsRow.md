# AudioBusSettingsRow

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One bus in the settings file of [AudioBusSettingsServer](Class-AudioBusSettingsServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [bus_name](#bus_name)<br>
&emsp;5.2\. [mute](#mute)<br>
&emsp;5.3\. [solo](#solo)<br>
&emsp;5.4\. [volume_db](#volume_db)
<!-- /toc -->

## Description

The storage form of an [AudioBusSettings](Class-AudioBusSettings): one row of the file `user://settings/audio_bus.<format>` (one line of a CSV file). [AudioBusSettingsServer](Class-AudioBusSettingsServer) writes only the values that the project stores (`ProjectSettings.settings/audio_bus/store_volume`, `ProjectSettings.settings/audio_bus/store_mute`, `ProjectSettings.settings/audio_bus/store_solo`); when it reads a file, it accepts every value, ignores the values that are not stored and takes stored values that the row does not have from the bus layout.

Games do not need this class: use [AudioBusSettingsServer](Class-AudioBusSettingsServer) and [AudioBusSettings](Class-AudioBusSettings).

## Tutorials

None.

## Properties

| Type | Name | Default |
|---|---|---|
| `String` | [bus_name](#bus_name) | `""` |
| `bool` | [mute](#mute) | `false` |
| `bool` | [solo](#solo) | `false` |
| `float` | [volume_db](#volume_db) | `0.0` |

## Methods

None.

## Property Descriptions

### bus_name
`String` **bus_name** = `""`
- `void set_bus_name(value: String)`
- `String get_bus_name()`

The name of the bus in the bus layout.

### mute
`bool` **mute** = `false`
- `void set_mute(value: bool)`
- `bool is_mute()`

The stored mute state. Written only if the project stores it.

### solo
`bool` **solo** = `false`
- `void set_solo(value: bool)`
- `bool is_solo()`

The stored solo state. Written only if the project stores it.

### volume_db
`float` **volume_db** = `0.0`
- `void set_volume_db(value: float)`
- `float get_volume_db()`

The stored volume in decibels, clamped to -80 dB … 24 dB. Written only if the project stores it.
