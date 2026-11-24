# Audio settings

Volume sliders, mute switches and the choice of speakers and microphone are part of every options menu. Two ready-made [settings servers](Settings-Servers) store them per player and apply them to `AudioServer` before the first sound plays: `AudioBusSettingsServer` for volume, mute and solo per bus, and `AudioDeviceSettingsServer` for the output and input device.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Change the music volume from an options menu](#change-the-music-volume-from-an-options-menu)<br>
3\. [React when the player changes the music volume](#react-when-the-player-changes-the-music-volume)<br>
4\. [Let the player choose the speakers](#let-the-player-choose-the-speakers)<br>
5\. [Add Apply and Cancel buttons](#add-apply-and-cancel-buttons)<br>
6\. [Store the bus volumes as a table](#store-the-bus-volumes-as-a-table)<br>
7\. [Ship other default volumes](#ship-other-default-volumes)<br>
8\. [Platforms](#platforms)<br>
9\. [Limitations](#limitations)
<!-- /toc -->

## How it works

Both servers are engine singletons and start by themselves. `AudioBusSettingsServer` (domain `audio_buses`) keeps one entry per bus of your bus layout, found by the bus name; its defaults are the values of the layout, so **Reset** returns to what you set up in the Audio panel. `AudioDeviceSettingsServer` (domain `audio`) keeps the two device names. Every change is applied at once and saved to `user://settings/audio_buses.ini` and `user://settings/audio.ini` at the end of the frame.

Full API: [AudioBusSettingsServer](Class-AudioBusSettingsServer), [AudioBusListSettings](Class-AudioBusListSettings), [AudioBusSettings](Class-AudioBusSettings), [AudioDeviceSettingsServer](Class-AudioDeviceSettingsServer), [AudioDeviceSettings](Class-AudioDeviceSettings).

## Change the music volume from an options menu

`set_bus_volume_linear()` takes `0.0` (silent) to `1.0` (0 dB) and stores decibels; `set_bus_volume_db()` takes decibels directly (clamped to -80 … 24 dB).

**GDScript**
```gdscript
extends HSlider

@export var bus := &"Music"

func _ready() -> void:
	value = AudioBusSettingsServer.get_bus_volume_linear(bus) * 100.0
	value_changed.connect(func(v): AudioBusSettingsServer.set_bus_volume_linear(bus, v / 100.0))
```

**C#**
```csharp
public partial class VolumeSlider : HSlider
{
    [Export] public StringName Bus { get; set; } = "Music";

    public override void _Ready()
    {
        Value = AudioBusSettingsServer.GetBusVolumeLinear(Bus) * 100.0;
        ValueChanged += v => AudioBusSettingsServer.SetBusVolumeLinear(Bus, (float)(v / 100.0));
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_bus_settings_server.hpp>

void VolumeSlider::_ready() {
	set_value(AudioBusSettingsServer::get_singleton()->get_bus_volume_linear(bus) * 100.0);
	connect("value_changed", callable_mp(this, &VolumeSlider::on_value_changed));
}

void VolumeSlider::on_value_changed(double p_value) {
	AudioBusSettingsServer::get_singleton()->set_bus_volume_linear(bus, p_value / 100.0);
}
```

Mute works the same way with `set_bus_mute(bus, true)`.

## React when the player changes the music volume

`bus_volume_changed(bus_name, volume_db)` is emitted when a new volume reached `AudioServer`, also at startup after the file is loaded. Use it for a label or a short test sound.

**GDScript**
```gdscript
func _ready() -> void:
	AudioBusSettingsServer.bus_volume_changed.connect(_on_bus_volume_changed)

func _on_bus_volume_changed(bus_name: StringName, volume_db: float) -> void:
	if bus_name == &"Music":
		$MusicLabel.text = "%d %%" % roundi(db_to_linear(volume_db) * 100.0)
```

**C#**
```csharp
public override void _Ready()
{
    AudioBusSettingsServer.Singleton.BusVolumeChanged += (busName, volumeDb) =>
    {
        if (busName == "Music")
        {
            GetNode<Label>("MusicLabel").Text = $"{Mathf.RoundToInt(Mathf.DbToLinear(volumeDb) * 100)} %";
        }
    };
}
```

**C++ (GDExtension)**
```cpp
AudioBusSettingsServer::get_singleton()->connect("bus_volume_changed",
		callable_mp(this, &AudioMenu::on_bus_volume_changed));
```

`bus_layout_changed` tells you to rebuild a menu with one slider per bus (`get_bus_names()`).

## Let the player choose the speakers

Fill an `OptionButton` from `AudioServer.get_output_device_list()` and call `set_output_device()`. Hide the option where the driver can't switch devices (Android, iOS, Web, XAudio2).

**GDScript**
```gdscript
func _ready() -> void:
	$Output.visible = AudioDeviceSettingsServer.is_device_selection_supported()
	for device in AudioServer.get_output_device_list():
		$Output.add_item(device)

func _on_output_item_selected(index: int) -> void:
	AudioDeviceSettingsServer.set_output_device($Output.get_item_text(index))
```

**C#**
```csharp
public override void _Ready()
{
    var output = GetNode<OptionButton>("Output");
    output.Visible = AudioDeviceSettingsServer.IsDeviceSelectionSupported();
    foreach (string device in AudioServer.GetOutputDeviceList())
    {
        output.AddItem(device);
    }
    output.ItemSelected += i => AudioDeviceSettingsServer.SetOutputDevice(output.GetItemText((int)i));
}
```

**C++ (GDExtension)**
```cpp
AudioDeviceSettingsServer *devices = AudioDeviceSettingsServer::get_singleton();
output->set_visible(devices->is_device_selection_supported());
devices->set_output_device(output->get_item_text(index));
```

A device name the driver doesn't know becomes `"Default"`. The input device (`set_input_device()`) needs **Audio > Driver > Enable Input**.

## Add Apply and Cancel buttons

Switch to manual mode; then the sliders change only pending values. In C#, the methods of the base class go through `Singleton`.

**GDScript**
```gdscript
AudioBusSettingsServer.apply_mode = SettingsServer.APPLY_MODE_MANUAL
# Apply button:
AudioBusSettingsServer.apply()
# Cancel button:
AudioBusSettingsServer.revert()
```

**C#**
```csharp
AudioBusSettingsServer.Singleton.ApplyMode = SettingsServer.ApplyModeEnum.Manual;
AudioBusSettingsServer.Singleton.Apply();
AudioBusSettingsServer.Singleton.Revert();
```

**C++ (GDExtension)**
```cpp
AudioBusSettingsServer *buses = AudioBusSettingsServer::get_singleton();
buses->set_apply_mode(SettingsServer::APPLY_MODE_MANUAL);
buses->apply();
buses->revert();
```

## Store the bus volumes as a table

The bus list fits a CSV file with one row per bus. Set **Project Settings > Settings > Paths > Audio Buses Settings Path** to `user://settings/audio_buses.csv` (see [Settings Servers](Settings-Servers#choose-where-and-in-which-format-settings-are-stored)). After the player set Music to -12 dB and muted Sfx:

```csv
bus_name,volume_db,mute,solo
Master,0.0,false,false
Music,-12.0,false,false
Sfx,0.0,true,false
```

In the default INI format, the same file has one section per bus.

## Ship other default volumes

Without changes, the defaults are the values of your bus layout. To ship different defaults (for example a quieter music bus), create an `AudioBusListSettings` resource with one `AudioBusSettings` per bus, save it as `.tres` and add the project setting `settings/defaults/audio_buses` with its path.

![Inspector of an AudioBusSettings resource](images/Audio-Settings/insp-audio-bus-settings.png)

A bus stored in the file but missing in the layout is skipped with a warning. With **Settings > Audio > Create Missing Buses** it is added to the layout instead.

![Project Settings, section Settings > Audio](images/Audio-Settings/ps-settings-audio.png)

## Platforms

Bus values work everywhere, including the Web (saved to IndexedDB by autosave). Device selection works with WASAPI (Windows), PulseAudio and ALSA (Linux) and CoreAudio (macOS); on Android, iOS and the Web the system or browser chooses the device.

## Limitations

- No bus effects and no editing of the bus layout; `AudioServer.set_bus_layout()` replaces the bus values, and the stored values are applied to the new layout again.
- A stored device that is missing at startup is replaced by `"Default"`; the file keeps the name until the next save.

Issues: #16, #122, #173
