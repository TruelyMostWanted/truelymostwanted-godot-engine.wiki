# AudioBusSetting

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#499](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/499) [!635](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/635)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The stored volume, mute and solo values of one audio bus.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [bus_name](#bus_name)<br>
&emsp;4.2\. [mute](#mute)<br>
&emsp;4.3\. [solo](#solo)<br>
&emsp;4.4\. [volume_db](#volume_db)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [get_volume_linear](#get_volume_linear)<br>
&emsp;5.2\. [set_volume_linear](#set_volume_linear)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

One record of [AudioBusSettings](Class-AudioBusSettings), the settings resource of [AudioBusSettingsServer](Class-AudioBusSettingsServer). The bus is identified by `bus_name`. In the settings file, a record has only the values that the project stores (`settings/audio_bus/store_*`); the other values of a record are the values of the bus layout.

Change the values through [AudioBusSettingsServer](Class-AudioBusSettingsServer) (for example [`AudioBusSettingsServer.set_bus_volume_db()`](Class-AudioBusSettingsServer#set_bus_volume_db)) or [`RecordSettingsServer.set_record_value()`](Class-RecordSettingsServer#set_record_value), not on the records of [`SettingsServer.get_settings()`](Class-SettingsServer#get_settings) directly, so that the change is applied and saved.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `String` | [bus_name](#bus_name) | `""` |
| 0.3.0 | `bool` | [mute](#mute) | `false` |
| 0.3.0 | `bool` | [solo](#solo) | `false` |
| 0.3.0 | `float` | [volume_db](#volume_db) | `0.0` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `float` | [get_volume_linear](#get_volume_linear)() const |
| 0.3.0 | `void` | [set_volume_linear](#set_volume_linear)(volume_linear: `float`) |

## Property Descriptions

### bus_name
`String` **bus_name** = `""`
- `void set_bus_name(value: String)`
- `String get_bus_name()`

The name of the bus in the bus layout of [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html), for example `"Master"` or `"Music"`.

### mute
`bool` **mute** = `false`
- `void set_mute(value: bool)`
- `bool is_mute()`

If `true`, the bus is muted (see `AudioServer.set_bus_mute()`).

### solo
`bool` **solo** = `false`
- `void set_solo(value: bool)`
- `bool is_solo()`

If `true`, the bus is in solo mode (see `AudioServer.set_bus_solo()`).

### volume_db
`float` **volume_db** = `0.0`
- `void set_volume_db(value: float)`
- `float get_volume_db()`

The volume of the bus in decibels (see `AudioServer.set_bus_volume_db()`). Clamped to -80 dB … 24 dB, also when a hand-edited file is loaded.

## Method Descriptions

### get_volume_linear
`float` **get_volume_linear**() const

Returns `volume_db` as a linear value: `1.0` is 0 dB, `0.0` is -80 dB (silence).

### set_volume_linear
`void` **set_volume_linear**(volume_linear: `float`)

Sets `volume_db` from a linear value. `0.0` or less is -80 dB. Not a stored property: only `volume_db` is saved.

## Example

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_bus_settings.hpp>
#include <godot_cpp/classes/audio_bus_settings_server.hpp>

Ref<AudioBusSetting> voice;
voice.instantiate();
voice->set_bus_name("Voice");
voice->set_volume_db(-9.0);
AudioBusSettingsServer::get_singleton()->add_record(voice);
```

## Guides

- [Guide: Audio-Bus-Settings](Audio-Bus-Settings)
