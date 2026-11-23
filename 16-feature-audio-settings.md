# Audio settings: bus volumes and audio devices

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Two domains](#two-domains)<br>
5\. [Volume sliders](#volume-sliders)<br>
6\. [An options menu with Apply and Cancel](#an-options-menu-with-apply-and-cancel)<br>
7\. [Choosing the output device](#choosing-the-output-device)<br>
8\. [When the values are applied](#when-the-values-are-applied)<br>
9\. [Buses are identified by name](#buses-are-identified-by-name)<br>
10\. [Storage and CSV](#storage-and-csv)<br>
11\. [Project settings](#project-settings)<br>
12\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

Every game has a volume menu: a slider per bus, a mute box, maybe a choice of the output device. The values have to reach `AudioServer`, be saved for the player and be set again before the first sound of the next start.

This feature adds two ready-made settings domains on the base of [SettingsServer](Class-SettingsServer):

- **`AudioBusSettingsServer`** (domain `audio_buses`): volume, mute and solo per bus.
- **`AudioSettingsServer`** (domain `audio`): the output and the input device.

Both are engine singletons. They are started automatically while the game starts, load `user://settings/audio_buses.ini` and `user://settings/audio.ini` and apply them before any `AudioStreamPlayer` can play. A change is applied at once and saved at the end of the frame (autosave), so a volume slider needs a single line of code.

## References

- [Class-AudioBusSettingsServer](Class-AudioBusSettingsServer), [Class-AudioBusListSettings](Class-AudioBusListSettings), [Class-AudioBusSettings](Class-AudioBusSettings)
- [Class-AudioSettingsServer](Class-AudioSettingsServer), [Class-AudioSettings](Class-AudioSettings)
- The base: [15-feature-settings-server](15-feature-settings-server), [Class-SettingsServer](Class-SettingsServer), [Class-ListSettingsServer](Class-ListSettingsServer)
- Issue: [#16](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/16)
- Checks: [`16-feature-audio-settings/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/16-feature-audio-settings) in godot-custom-build-project

## What is not covered

- Bus effects and the bus layout itself (`AudioBusLayout`): the layout of the project is the starting point, the domain only stores values per bus.
- UI controls: the servers have the methods a menu needs, the menu is part of the game.
- Switching the bus layout at runtime: `AudioServer.set_bus_layout()` replaces all bus values, and the domain does not apply its values to the new layout by itself.

## Two domains

The buses are a list (one entry per bus), the devices are one record. They are two domains so that the bus list can be stored as CSV with one row per bus: a CSV file can only hold the list, not other values next to it.

| | `AudioBusSettingsServer` | `AudioSettingsServer` |
|---|---|---|
| Base class | `ListSettingsServer` | `SettingsServer` |
| Domain, file | `audio_buses`, `user://settings/audio_buses.ini` | `audio`, `user://settings/audio.ini` |
| Settings resource | `AudioBusListSettings` with `buses: Array[AudioBusSettings]` | `AudioSettings` |
| Values | per bus: `bus_name`, `volume_db`, `mute`, `solo` | `output_device`, `input_device` |
| Engine target | `AudioServer.set_bus_volume_db()`, `set_bus_mute()`, `set_bus_solo()` | `AudioServer.output_device`, `AudioServer.input_device` |
| Formats | INI, JSON, CSV | INI, JSON |

## Volume sliders

The typed methods take the bus name. `set_bus_volume_linear()` takes `0.0` to `1.0` (0 % to 100 %) and stores decibels; `set_bus_volume_db()` takes decibels and clamps them to -80 dB … 24 dB.

**GDScript**
```gdscript
extends HSlider

@export var bus := &"Music"


func _ready():
	min_value = 0.0
	max_value = 100.0
	value = AudioBusSettingsServer.get_bus_volume_linear(bus) * 100.0
	value_changed.connect(_on_value_changed)


func _on_value_changed(new_value):
	# Applied to AudioServer at once, saved at the end of the frame.
	AudioBusSettingsServer.set_bus_volume_linear(bus, new_value / 100.0)
```

**C#**
```csharp
using Godot;

public partial class BusVolumeSlider : HSlider
{
    [Export] public StringName Bus { get; set; } = "Music";

    public override void _Ready()
    {
        MinValue = 0.0;
        MaxValue = 100.0;
        Value = AudioBusSettingsServer.GetBusVolumeLinear(Bus) * 100.0;
        ValueChanged += newValue => AudioBusSettingsServer.SetBusVolumeLinear(Bus, (float)(newValue / 100.0));
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_bus_settings_server.hpp>

using namespace godot;

void BusVolumeSlider::_ready() {
	set_min(0.0);
	set_max(100.0);
	set_value(AudioBusSettingsServer::get_singleton()->get_bus_volume_linear(bus) * 100.0);
}

void BusVolumeSlider::on_value_changed(double p_value) {
	AudioBusSettingsServer::get_singleton()->set_bus_volume_linear(bus, p_value / 100.0);
}
```

`set_bus_mute()`, `is_bus_mute()`, `set_bus_solo()` and `is_bus_solo()` work the same way.

## An options menu with Apply and Cancel

In `APPLY_MODE_MANUAL`, changes stay pending until `apply()`; `revert()` throws them away. These are methods of the base classes: in C#, call them through `Singleton`, because the generated static class only has the methods of `AudioBusSettingsServer` itself.

**GDScript**
```gdscript
func _on_options_opened():
	AudioBusSettingsServer.apply_mode = SettingsServer.APPLY_MODE_MANUAL


func _on_apply_pressed():
	AudioBusSettingsServer.apply()


func _on_cancel_pressed():
	AudioBusSettingsServer.revert()


func _on_defaults_pressed():
	AudioBusSettingsServer.reset_to_defaults() # Back to the values of the bus layout.
```

**C#**
```csharp
private void OnOptionsOpened()
{
    AudioBusSettingsServer.Singleton.ApplyMode = SettingsServer.ApplyModeEnum.Manual;
}

private void OnApplyPressed() => AudioBusSettingsServer.Singleton.Apply();

private void OnCancelPressed() => AudioBusSettingsServer.Singleton.Revert();

private void OnDefaultsPressed() => AudioBusSettingsServer.Singleton.ResetToDefaults();
```

**C++ (GDExtension)**
```cpp
AudioBusSettingsServer *buses = AudioBusSettingsServer::get_singleton();
buses->set_apply_mode(SettingsServer::APPLY_MODE_MANUAL);
// ...
buses->apply(); // or buses->revert();
```

`SettingsServerManager.apply_all()` and `revert_all()` do the same for every domain, for example in a menu that has audio and video tabs.

## Choosing the output device

Device names come from the active audio driver. Only some drivers can switch devices, so show the option only where `is_value_supported()` says so.

**GDScript**
```gdscript
@onready var devices: OptionButton = $OutputDevices


func _ready():
	devices.visible = AudioSettingsServer.is_value_supported(&"output_device")
	for device in AudioServer.get_output_device_list():
		devices.add_item(device)
		if device == AudioSettingsServer.get_output_device():
			devices.select(devices.item_count - 1)
	devices.item_selected.connect(func(index): AudioSettingsServer.set_output_device(devices.get_item_text(index)))
```

**C#**
```csharp
public override void _Ready()
{
    var devices = GetNode<OptionButton>("OutputDevices");
    devices.Visible = AudioSettingsServer.Singleton.IsValueSupported("output_device");
    foreach (string device in AudioServer.GetOutputDeviceList())
    {
        devices.AddItem(device);
        if (device == AudioSettingsServer.GetOutputDevice())
        {
            devices.Select(devices.ItemCount - 1);
        }
    }
    devices.ItemSelected += index => AudioSettingsServer.SetOutputDevice(devices.GetItemText((int)index));
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_server.hpp>
#include <godot_cpp/classes/audio_settings_server.hpp>

AudioSettingsServer *audio = AudioSettingsServer::get_singleton();
if (audio->is_value_supported("output_device")) {
	PackedStringArray list = AudioServer::get_singleton()->get_output_device_list();
	audio->set_output_device(list[list.size() - 1]);
}
```

A device that the driver does not list is replaced by `"Default"`, both when it is set and when it is loaded: an unplugged headset, or a file copied from another machine, does not cause an error. The file keeps the stored name until the next save, so a headset that is plugged in again is used at the next start.

The input device works the same way (`set_input_device()`), and needs the project setting `audio/driver/enable_input`.

## When the values are applied

Both domains use `APPLY_PHASE_SERVERS`: at the end of `Main::setup2()`, right after `AudioServer` is initialized and the default bus layout is loaded, and before the `SceneTree` exists. No `AudioStreamPlayer` (autoplay or `_ready()`) can play before the stored volumes are set.

The defaults of the bus domain are the values of the bus layout at that moment, so `reset_to_defaults()` goes back to the layout of the project.

## Buses are identified by name

Bus indexes change when a game update inserts or reorders buses; names do not. When the values are applied, each entry is resolved with `AudioServer.get_bus_index()`.

- **A bus of the layout has no stored entry** (added by a game update): it keeps its layout value, and an entry is added after loading, in layout order.
- **A stored bus is missing in the layout**: skipped with one warning per bus and session; the entry stays in the file, so the value comes back if a later version has the bus again. With `create_missing_buses` (or the project setting `settings/audio/create_missing_buses`), the bus is added to the end of the layout instead.

## Storage and CSV

After `set_bus_volume_db(&"Music", -12.0)`, `set_bus_mute(&"Sfx", true)` and `save()`, `user://settings/audio_buses.ini` contains exactly this (plain INI, players can edit it; one section per bus):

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

With the project setting `settings/storage/format` set to `csv` (or a file path ending in `.csv`), the bus list is written with one row per bus, easy to read and edit in a spreadsheet:

```csv
bus_name,volume_db,mute,solo
Master,0.0,false,false
Music,-12.0,false,false
Sfx,0.0,true,false
```

The device domain is a single record and stays INI. Only values that differ from the defaults are written, so with the default devices `user://settings/audio.ini` holds just the header:

```ini
[root]
$type=AudioSettings
$format_version=1
metadata/settings_version=1
```

## Project settings

| Setting | Default | Meaning |
|---|---|---|
| `settings/audio/create_missing_buses` | `false` | Create stored buses that the layout does not have. |
| `settings/storage/format` | `ini` | `ini`, `json` or `csv` (CSV for the bus list only). |
| `settings/storage/autosave` | `true` | Save at the end of the frame after a change. |
| `settings/defaults/audio_buses`, `settings/defaults/audio` | (none) | A `.tres` with project defaults (`AudioBusListSettings`, `AudioSettings`). |

See [15-feature-settings-server](15-feature-settings-server#project-settings) for all settings of the base.

## Limitations

| Platform | Bus values | Output device | Input device |
|---|---|---|---|
| Windows | yes | yes (WASAPI; not with XAudio2) | yes, with `audio/driver/enable_input` |
| Linux | yes | yes (PulseAudio, ALSA) | yes, with `audio/driver/enable_input` |
| macOS | yes | yes (CoreAudio) | yes, with `audio/driver/enable_input` |
| Android | yes | no, `"Default"` only | no |
| iOS | yes | no, `"Default"` only | no |
| Web | yes (single-threaded, applied on the main thread at startup; saved to IndexedDB by autosave) | no, the browser picks the device | no |

- Device names are driver names: they only mean something on the same machine with the same driver.
- WASAPI, PulseAudio and ALSA switch the device on their audio thread, so `AudioServer.output_device` may report the old device for a short time after a change.
- `ListSettingsServer.set_entry_value()` does not validate values; the typed methods (`set_bus_volume_db()`, ...) and the `AudioBusSettings` setters clamp the volume themselves.
- `AudioServer.set_bus_layout()` at runtime replaces the bus values; the domain does not react to it.
- Main thread only, like every settings server.
