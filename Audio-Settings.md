# Audio settings

Two ready-made settings domains on the base of [Settings-Servers](Settings-Servers): `AudioBusSettingsServer` (volume, mute and solo per bus) and `AudioDeviceSettingsServer` (output and input device). Both are engine singletons, started automatically; they load `user://settings/audio_buses.ini` and `user://settings/audio.ini` and apply them before any `AudioStreamPlayer` can play. A change is applied at once and saved at the end of the frame (autosave), so a volume slider needs one line of code.

| | `AudioBusSettingsServer` | `AudioDeviceSettingsServer` |
|---|---|---|
| Base class | `ListSettingsServer` | `SettingsServer` |
| Domain, file | `audio_buses`, `user://settings/audio_buses.ini` | `audio`, `user://settings/audio.ini` |
| Settings resource | `AudioBusListSettings` with `buses: Array[AudioBusSettings]` | `AudioDeviceSettings` |
| Values | per bus: `bus_name`, `volume_db`, `mute`, `solo` | `output_device`, `input_device` |
| Engine target | `AudioServer.set_bus_volume_db()`, `set_bus_mute()`, `set_bus_solo()` | `AudioServer.output_device`, `AudioServer.input_device` |
| Formats | INI, JSON, CSV | INI, JSON |

The buses are a list and the devices one record, so the bus list can be stored as CSV with one row per bus.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Options menu with Apply and Cancel](#options-menu-with-apply-and-cancel)<br>
3\. [Output device](#output-device)<br>
4\. [Behavior](#behavior)<br>
&emsp;4.1\. [Storage](#storage)<br>
&emsp;4.2\. [Project settings](#project-settings)<br>
5\. [Platforms](#platforms)<br>
6\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

The typed methods take the bus name. `set_bus_volume_linear()` takes `0.0` to `1.0` and stores decibels; `set_bus_volume_db()` takes decibels, clamped to -80 dB … 24 dB. `set_bus_mute()`, `is_bus_mute()`, `set_bus_solo()` and `is_bus_solo()` work the same way.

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

## Options menu with Apply and Cancel

In `APPLY_MODE_MANUAL`, changes stay pending until `apply()`; `revert()` throws them away. These are base-class methods: in C#, call them through `Singleton` (the generated static class only has the methods of `AudioBusSettingsServer` itself). `SettingsServerManager.apply_all()` and `revert_all()` do the same for every domain.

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

## Output device

Device names come from the active audio driver. Only some drivers can switch devices, so show the option only where `is_value_supported()` says so. The input device works the same way (`set_input_device()`) and needs the project setting `audio/driver/enable_input`.

**GDScript**
```gdscript
@onready var devices: OptionButton = $OutputDevices


func _ready():
	devices.visible = AudioDeviceSettingsServer.is_value_supported(&"output_device")
	for device in AudioServer.get_output_device_list():
		devices.add_item(device)
		if device == AudioDeviceSettingsServer.get_output_device():
			devices.select(devices.item_count - 1)
	devices.item_selected.connect(func(index): AudioDeviceSettingsServer.set_output_device(devices.get_item_text(index)))
```

**C#**
```csharp
public override void _Ready()
{
    var devices = GetNode<OptionButton>("OutputDevices");
    devices.Visible = AudioDeviceSettingsServer.Singleton.IsValueSupported("output_device");
    foreach (string device in AudioServer.GetOutputDeviceList())
    {
        devices.AddItem(device);
        if (device == AudioDeviceSettingsServer.GetOutputDevice())
        {
            devices.Select(devices.ItemCount - 1);
        }
    }
    devices.ItemSelected += index => AudioDeviceSettingsServer.SetOutputDevice(devices.GetItemText((int)index));
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_server.hpp>
#include <godot_cpp/classes/audio_settings_server.hpp>

AudioDeviceSettingsServer *audio = AudioDeviceSettingsServer::get_singleton();
if (audio->is_value_supported("output_device")) {
	PackedStringArray list = AudioServer::get_singleton()->get_output_device_list();
	audio->set_output_device(list[list.size() - 1]);
}
```

A device the driver does not list is replaced by `"Default"`, when set and when loaded (no error for an unplugged headset or a file from another machine). The file keeps the stored name until the next save, so a re-plugged headset is used at the next start.

## Behavior

- **When applied:** both domains use `APPLY_PHASE_SERVERS`, at the end of `Main::setup2()`, right after `AudioServer` is initialized and the default bus layout is loaded, before the `SceneTree` exists. No `AudioStreamPlayer` can play before the stored volumes are set. The defaults of the bus domain are the layout's values at that moment, so `reset_to_defaults()` goes back to the project's layout.
- **Buses are identified by name** (resolved with `AudioServer.get_bus_index()` when applied; indexes change with game updates). A layout bus without a stored entry keeps its layout value and gets an entry after loading. A stored bus missing in the layout is skipped with one warning per bus and session and stays in the file; with `create_missing_buses` it is added to the end of the layout instead.

### Storage

After `set_bus_volume_db(&"Music", -12.0)`, `set_bus_mute(&"Sfx", true)` and `save()`, `user://settings/audio_buses.ini` contains exactly:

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

With `settings/storage/format` set to `ResourceTextSerializer.FORMAT_CSV` (or a file path ending in `.csv`), the bus list is written with one row per bus:

```csv
bus_name,volume_db,mute,solo
Master,0.0,false,false
Music,-12.0,false,false
Sfx,0.0,true,false
```

The device domain is one record and stays INI. Only values that differ from the defaults are written, so with the default devices `user://settings/audio.ini` holds just the header:

```ini
[root]
$type=AudioDeviceSettings
$format_version=1
metadata/settings_version=1
```

### Project settings

| Setting | Default | Meaning |
|---|---|---|
| `settings/audio/create_missing_buses` | `false` | Create stored buses that the layout does not have. |
| `settings/storage/format` | `FORMAT_INI` | `ResourceTextSerializer.Format`: INI, JSON, XML, TOML or CSV (CSV for the bus list only). |
| `settings/storage/autosave` | `true` | Save at the end of the frame after a change. |
| `settings/defaults/audio_buses`, `settings/defaults/audio` | (none) | A `.tres` with project defaults (`AudioBusListSettings`, `AudioDeviceSettings`). |

All settings of the base: [Settings-Servers](Settings-Servers#project-settings).

## Platforms

| Platform | Bus values | Output device | Input device |
|---|---|---|---|
| Windows | yes | yes (WASAPI; not with XAudio2) | yes, with `audio/driver/enable_input` |
| Linux | yes | yes (PulseAudio, ALSA) | yes, with `audio/driver/enable_input` |
| macOS | yes | yes (CoreAudio) | yes, with `audio/driver/enable_input` |
| Android, iOS | yes | no, `"Default"` only | no |
| Web | yes (single-threaded, applied on the main thread at startup; saved to IndexedDB by autosave) | no, the browser picks the device | no |

## Limitations

- No bus effects or bus layout editing (the project layout is the starting point), no UI controls, no layout switching. `AudioServer.set_bus_layout()` replaces all bus values; the stored values are re-applied afterwards (it now emits `bus_layout_changed`, which the domain listens to).
- Device names are driver names and only mean something on the same machine and driver. WASAPI, PulseAudio and ALSA switch on their audio thread, so `AudioServer.output_device` may report the old device briefly.
- `ListSettingsServer.set_entry_value()` does not validate; the typed methods and `AudioBusSettings` setters clamp the volume.
- Main thread only, like every settings server.

Classes: [AudioBusSettingsServer](Class-AudioBusSettingsServer), [AudioBusListSettings](Class-AudioBusListSettings), [AudioBusSettings](Class-AudioBusSettings), [AudioDeviceSettingsServer](Class-AudioDeviceSettingsServer), [AudioDeviceSettings](Class-AudioDeviceSettings), [SettingsServer](Class-SettingsServer), [ListSettingsServer](Class-ListSettingsServer).
Issue: #16, #122
