# AudioBusListSettings

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [AudioBusSettingsServer](Class-AudioBusSettingsServer): the stored values of all audio buses.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [buses](#buses)
<!-- /toc -->

## Description

The data of the settings domain `"audio_buses"`: one [AudioBusSettings](Class-AudioBusSettings) per bus. It holds nothing but the list, so `AudioBusSettingsServer` can store it as CSV with one row per bus. `AudioBusSettingsServer` keeps three copies of it (defaults, applied and pending values, see `SettingsServer.get_settings()`); use the methods of `AudioBusSettingsServer` and `ListSettingsServer` to change the entries.

A saved `AudioBusListSettings` (`.tres`) named in the project setting `settings/defaults/audio_buses` replaces the defaults that come from the bus layout.

**GDScript**
```gdscript
var applied: AudioBusListSettings = AudioBusSettingsServer.get_applied_settings()
for bus in applied.buses:
	print(bus.bus_name, ": ", bus.volume_db, " dB")
```

**C#**
```csharp
var applied = (AudioBusListSettings)AudioBusSettingsServer.Singleton.GetAppliedSettings();
foreach (AudioBusSettings bus in applied.Buses)
{
    GD.Print(bus.BusName, ": ", bus.VolumeDb, " dB");
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_bus_list_settings.hpp>
#include <godot_cpp/classes/audio_bus_settings.hpp>
#include <godot_cpp/classes/audio_bus_settings_server.hpp>

Ref<AudioBusListSettings> applied = AudioBusSettingsServer::get_singleton()->get_applied_settings();
TypedArray<AudioBusSettings> buses = applied->get_buses();
for (int i = 0; i < buses.size(); i++) {
	Ref<AudioBusSettings> bus = buses[i];
	UtilityFunctions::print(bus->get_bus_name(), ": ", bus->get_volume_db(), " dB");
}
```

## Tutorials

- [Guide: 16-feature-audio-settings](16-feature-audio-settings)

## Properties

| Type | Name | Default |
|---|---|---|
| `Array[AudioBusSettings]` | [buses](#buses) | `[]` |

## Methods

None besides the property accessors.

## Property Descriptions

### buses
`Array[AudioBusSettings]` **buses** = `[]`
- `void set_buses(value: Array[AudioBusSettings])`
- `Array[AudioBusSettings] get_buses()`

The entries, one per bus, identified by `AudioBusSettings.bus_name`.
