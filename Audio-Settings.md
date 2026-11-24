# Audio settings

Two ready-made settings domains on the base of [Settings-Servers](Settings-Servers): `AudioBusSettingsServer` (volume, mute and solo per bus; domain `audio_buses`, a `ListSettingsServer`) and `AudioDeviceSettingsServer` (output and input device; domain `audio`). Both are engine singletons, started automatically. They apply to `AudioServer` (bus volume, mute, solo, `output_device`, `input_device`) in `APPLY_PHASE_SERVERS`, right after the default bus layout is loaded and before any `AudioStreamPlayer` can play.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Values](#values)<br>
3\. [Methods worth knowing](#methods-worth-knowing)<br>
4\. [Signals](#signals)<br>
5\. [Storage](#storage)<br>
6\. [Notes](#notes)<br>
7\. [UI binding](#ui-binding)
<!-- /toc -->

## Quick start

Read, change, apply and save through the server. Buses are addressed by name. `set_bus_volume_linear()` takes `0.0` to `1.0` and stores decibels. In C#, the methods of `SettingsServer` (`apply()`, `save()`, `apply_mode`) go through `Singleton`.

**GDScript**
```gdscript
AudioBusSettingsServer.apply_mode = SettingsServer.APPLY_MODE_MANUAL  # optional, default applies at once
print(AudioBusSettingsServer.get_bus_volume_linear(&"Music"))         # read
AudioBusSettingsServer.set_bus_volume_linear(&"Music", 0.5)           # change (pending)
AudioBusSettingsServer.set_bus_mute(&"Sfx", true)
AudioBusSettingsServer.apply()                                        # push to AudioServer
AudioBusSettingsServer.save()                                         # write now (autosave does it at the end of the frame)
```

**C#**
```csharp
AudioBusSettingsServer.Singleton.ApplyMode = SettingsServer.ApplyModeEnum.Manual;
GD.Print(AudioBusSettingsServer.GetBusVolumeLinear("Music"));
AudioBusSettingsServer.SetBusVolumeLinear("Music", 0.5f);
AudioBusSettingsServer.SetBusMute("Sfx", true);
AudioBusSettingsServer.Singleton.Apply();
AudioBusSettingsServer.Singleton.Save();
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_bus_settings_server.hpp>
#include <godot_cpp/variant/utility_functions.hpp>
using namespace godot;

AudioBusSettingsServer *buses = AudioBusSettingsServer::get_singleton();
buses->set_apply_mode(SettingsServer::APPLY_MODE_MANUAL);
UtilityFunctions::print(buses->get_bus_volume_linear("Music"));
buses->set_bus_volume_linear("Music", 0.5);
buses->set_bus_mute("Sfx", true);
buses->apply();
buses->save();
```

## Values

`AudioBusSettingsServer` stores a list (`AudioBusListSettings.buses`, one `AudioBusSettings` per bus, key `bus_name`). `AudioDeviceSettingsServer` stores one record (`AudioDeviceSettings`).

| Name | Type | Default | Applied to | Restart | Unsupported on |
|---|---|---|---|---|---|
| `bus_name` | `String` | `""` | key of the entry, resolved with `AudioServer.get_bus_index()` | no | - |
| `volume_db` | `float`, -80 to 24 | `0.0` | `AudioServer.set_bus_volume_db()` | no | - |
| `mute` | `bool` | `false` | `AudioServer.set_bus_mute()` | no | - |
| `solo` | `bool` | `false` | `AudioServer.set_bus_solo()` | no | - |
| `output_device` | `String` | `"Default"` | `AudioServer.output_device` | no | Android, iOS, Web; Windows with XAudio2 |
| `input_device` | `String` | `"Default"` | `AudioServer.input_device` | no | Android, iOS, Web; needs `audio/driver/enable_input` |

Bus defaults are the values of the project's bus layout at startup, so `reset_to_defaults()` goes back to the layout.

## Methods worth knowing

| Method | Use |
|---|---|
| `get/set_bus_volume_db(bus)`, `get/set_bus_volume_linear(bus)` | volume by bus name (dB clamped to -80 … 24) |
| `is_bus_mute()`, `set_bus_mute()`, `is_bus_solo()`, `set_bus_solo()` | mute and solo by bus name |
| `get_bus_names()`, `has_bus()` | buses with an entry or in the layout |
| `create_missing_buses` (property) | add stored buses the layout does not have |
| `get/set_output_device()`, `get/set_input_device()` | device names; unknown names become `"Default"` |
| `is_device_selection_supported()` | whether the active driver can switch devices (WASAPI, PulseAudio, ALSA, CoreAudio) |
| `is_value_supported(&"output_device")`, `apply()`, `revert()`, `reset_to_defaults()` | from `SettingsServer` |
| `find_entry()`, `get_entry()`, `set_entry_value()` | from `ListSettingsServer`; `set_entry_value()` does not validate |

## Signals

Both servers only have the signals of `SettingsServer`.

| Signal | When it fires | Typical use |
|---|---|---|
| `value_changed(name, value)` | a pending value changed (before apply in manual mode) | update a slider |
| `applied(names)` | values were pushed to the engine (also after a canceled confirmation) | refresh dependent UI |
| `reset()` | after `reset_to_defaults()` | reload all controls |
| `loaded()` | `load()` finished, also without a file | initial UI fill |
| `saved()` | the file was written | "saved" hint |
| `read_from_engine_finished()` | `read_from_engine()` finished | resync the UI |
| `restart_required(names)` | a restart-flagged value differs from the running engine | show a restart hint (none in this domain) |
| `confirmation_requested(timeout_sec)`, `confirmation_finished(kept)` | `apply_with_confirmation()` started or ended | countdown dialog (not used here) |

## Storage

| | `audio_buses` | `audio` |
|---|---|---|
| File | `user://settings/audio_buses.ini` | `user://settings/audio.ini` |
| Format | `settings/storage/format`: INI (default), JSON, XML, TOML, CSV | INI, JSON, XML, TOML (never CSV) |
| Project defaults | `settings/defaults/audio_buses` (`AudioBusListSettings` `.tres`) | `settings/defaults/audio` (`AudioDeviceSettings` `.tres`) |

<!-- storage: per-domain path pending #15 -->

Other project settings: `settings/audio/create_missing_buses` (default `false`), `settings/storage/autosave` (default `true`). All settings of the base: [Settings-Servers](Settings-Servers#project-settings).

After `set_bus_volume_db(&"Music", -12.0)`, `set_bus_mute(&"Sfx", true)` and `save()`, `audio_buses.ini` contains exactly:

```ini
[root]
$type=AudioBusListSettings
$format_version=1
metadata/settings_version=1

[root/buses/0]
bus_name=Master
volume_db=0.0
mute=false
solo=false

[root/buses/1]
bus_name=Music
volume_db=-12.0
mute=false
solo=false

[root/buses/2]
bus_name=Sfx
volume_db=0.0
mute=true
solo=false
```

With `settings/storage/format` set to `ResourceTextSerializer.FORMAT_CSV`, the bus list is written with one row per bus:

```csv
bus_name,volume_db,mute,solo
Master,0.0,false,false
Music,-12.0,false,false
Sfx,0.0,true,false
```

The device domain is one record. Only values that differ from the defaults are written, so with the default devices `audio.ini` holds just the header:

```ini
[root]
$type=AudioDeviceSettings
$format_version=1
metadata/settings_version=1
```

## Notes

- A stored bus missing in the layout is skipped with one warning per bus and session and stays in the file (or is created with `create_missing_buses`).
- A device the driver does not list is replaced by `"Default"` when set and when loaded; the file keeps the stored name until the next save.
- Web: bus values work (single-threaded, saved to IndexedDB by autosave); devices are chosen by the browser.
- Not covered: bus effects, bus layout editing, layout switching. `AudioServer.set_bus_layout()` replaces all bus values; the stored values are re-applied afterwards.

## UI binding

A volume slider needs one line; menus with Apply and Cancel: [Settings-Servers](Settings-Servers#apply-modes-and-the-options-menu).

```gdscript
extends HSlider

@export var bus := &"Music"

func _ready():
	value = AudioBusSettingsServer.get_bus_volume_linear(bus) * 100.0
	value_changed.connect(func(v): AudioBusSettingsServer.set_bus_volume_linear(bus, v / 100.0))
```

Classes: [AudioBusSettingsServer](Class-AudioBusSettingsServer), [AudioBusListSettings](Class-AudioBusListSettings), [AudioBusSettings](Class-AudioBusSettings), [AudioDeviceSettingsServer](Class-AudioDeviceSettingsServer), [AudioDeviceSettings](Class-AudioDeviceSettings), [SettingsServer](Class-SettingsServer), [ListSettingsServer](Class-ListSettingsServer).
Issue: #16, #122
