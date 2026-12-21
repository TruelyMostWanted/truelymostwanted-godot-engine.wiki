# AudioBusSettings

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#16](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/16)

**Inherits:** [Settings](Class-Settings) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [AudioBusSettingsServer](Class-AudioBusSettingsServer): the values of the player buses. In `res://` also a preset.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [buses](#buses)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

The data of the settings domain `"audio_bus"`: one [AudioBusSetting](Class-AudioBusSetting) per player bus (see [`AudioBusSettingsServer.player_buses`](Class-AudioBusSettingsServer#player_buses)). [AudioBusSettingsServer](Class-AudioBusSettingsServer) keeps three copies of it (defaults, applied and pending values, see [`SettingsServer.get_settings()`](Class-SettingsServer#get_settings)); use the methods of [AudioBusSettingsServer](Class-AudioBusSettingsServer) and [RecordSettingsServer](Class-RecordSettingsServer) to change the entries. The defaults always come from the project's bus layout.

Saved as a `.tres` file in `res://`, it is a preset for [`AudioBusSettingsServer.apply_preset()`](Class-AudioBusSettingsServer#apply_preset), for example a "Night mode" with quieter effects. Buses that a preset does not list keep their values. In the Inspector, the resource shows a small mixer instead of the `buses` array: one row per player bus of the project's bus layout (`ProjectSettings.audio/buses/default_bus_layout`, only "Master" if there is none) with a checkbox that lists the bus in the resource, a volume slider in decibels and the Mute and Solo checkboxes. Only the values that the project stores (`settings/audio_bus/store_*`) are shown; bus names can't be typed freely.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `AudioBusSetting[]` | [buses](#buses) | `[]` |

## Property Descriptions

### buses
`AudioBusSetting[]` **buses** = `[]`
- `void set_buses(value: AudioBusSetting[])`
- `AudioBusSetting[] get_buses()`

The entries, one per bus, identified by [`AudioBusSetting.bus_name`](Class-AudioBusSetting#bus_name).

## Example

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_bus_list_settings.hpp>
#include <godot_cpp/classes/audio_bus_settings.hpp>
#include <godot_cpp/classes/audio_bus_settings_server.hpp>

Ref<AudioBusSettings> applied = AudioBusSettingsServer::get_singleton()->get_applied_settings();
TypedArray<AudioBusSetting> buses = applied->get_buses();
for (int i = 0; i < buses.size(); i++) {
	Ref<AudioBusSetting> bus = buses[i];
	UtilityFunctions::print(bus->get_bus_name(), ": ", bus->get_volume_db(), " dB");
}
```

## Guides

- [Guide: Audio-Bus-Settings](Audio-Bus-Settings)
