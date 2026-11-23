# AudioBusSettingsServer

**Inherits:** [ListSettingsServer](Class-ListSettingsServer) < [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for the volume, mute and solo values of the audio buses.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [create_missing_buses](#create_missing_buses)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [get_bus_names](#get_bus_names)<br>
&emsp;6.2\. [get_bus_volume_db](#get_bus_volume_db)<br>
&emsp;6.3\. [get_bus_volume_linear](#get_bus_volume_linear)<br>
&emsp;6.4\. [has_bus](#has_bus)<br>
&emsp;6.5\. [is_bus_mute](#is_bus_mute)<br>
&emsp;6.6\. [is_bus_solo](#is_bus_solo)<br>
&emsp;6.7\. [set_bus_mute](#set_bus_mute)<br>
&emsp;6.8\. [set_bus_solo](#set_bus_solo)<br>
&emsp;6.9\. [set_bus_volume_db](#set_bus_volume_db)<br>
&emsp;6.10\. [set_bus_volume_linear](#set_bus_volume_linear)
<!-- /toc -->

## Description

`AudioBusSettingsServer` is the settings domain `"audio_buses"`, an engine singleton. It stores the volume, mute and solo values of the buses of `AudioServer` for the player, loads them when the game starts and applies them before the first sound plays (in `APPLY_PHASE_SERVERS`, right after the default bus layout is loaded and before the `SceneTree` exists, so no `AudioStreamPlayer` can start earlier).

The settings resource is an [AudioBusListSettings](Class-AudioBusListSettings) with one [AudioBusSettings](Class-AudioBusSettings) entry per bus. Buses are identified by their name, not their index, so a game update that adds or reorders buses keeps the stored values. The defaults are the values of the bus layout when the game starts. Buses of the layout without a stored entry keep their layout values and get an entry after loading. Stored buses that the layout does not have are skipped with a warning, or created if `create_missing_buses` is `true`.

The file is `user://settings/audio_buses.ini` by default. Because the settings resource holds nothing but the list, it can also be stored as CSV with one row per bus (`settings/storage/format = "csv"`). The devices are a separate domain: [AudioSettingsServer](Class-AudioSettingsServer).

All typed methods go through `set_entry_value()` or `add_entry()`: in `APPLY_MODE_IMMEDIATE` a change is applied to `AudioServer` at once and saved at the end of the frame; in `APPLY_MODE_MANUAL` it waits for `apply()`.

**GDScript**
```gdscript
func _ready():
	$MusicSlider.value = AudioBusSettingsServer.get_bus_volume_linear(&"Music") * 100.0
	$MuteCheck.button_pressed = AudioBusSettingsServer.is_bus_mute(&"Master")

func _on_music_slider_value_changed(value):
	AudioBusSettingsServer.set_bus_volume_linear(&"Music", value / 100.0)

func _on_apply_pressed():
	AudioBusSettingsServer.apply() # In APPLY_MODE_MANUAL.
```

**C#**
```csharp
public override void _Ready()
{
    GetNode<Slider>("MusicSlider").Value = AudioBusSettingsServer.GetBusVolumeLinear("Music") * 100.0;
    GetNode<CheckBox>("MuteCheck").ButtonPressed = AudioBusSettingsServer.IsBusMute("Master");
}

private void OnMusicSliderValueChanged(double value)
{
    AudioBusSettingsServer.SetBusVolumeLinear("Music", (float)(value / 100.0));
}

// Methods of SettingsServer and ListSettingsServer are called through Singleton.
private void OnApplyPressed() => AudioBusSettingsServer.Singleton.Apply();
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_bus_settings_server.hpp>

AudioBusSettingsServer *buses = AudioBusSettingsServer::get_singleton();
buses->set_bus_volume_linear("Music", 0.5);
buses->set_bus_mute("Master", false);
buses->apply();
```

> **Note:** In C#, the static class `AudioBusSettingsServer` only has the methods of this class. The methods of `SettingsServer` and `ListSettingsServer` are called through `AudioBusSettingsServer.Singleton` (type `AudioBusSettingsServerInstance`).

> **Note:** `AudioServer.set_bus_layout()` replaces all bus values. If the game switches the bus layout at runtime, the stored values are not applied to the new layout automatically.

## Tutorials

- [Guide: 16-feature-audio-settings](16-feature-audio-settings)
- [Guide: 15-feature-settings-server](15-feature-settings-server)

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [create_missing_buses](#create_missing_buses) | `settings/audio/create_missing_buses` |

## Methods

| Return | Signature |
|---|---|
| `PackedStringArray` | [get_bus_names](#get_bus_names)() const |
| `float` | [get_bus_volume_db](#get_bus_volume_db)(bus: `StringName`) const |
| `float` | [get_bus_volume_linear](#get_bus_volume_linear)(bus: `StringName`) const |
| `bool` | [has_bus](#has_bus)(bus: `StringName`) const |
| `bool` | [is_bus_mute](#is_bus_mute)(bus: `StringName`) const |
| `bool` | [is_bus_solo](#is_bus_solo)(bus: `StringName`) const |
| `void` | [set_bus_mute](#set_bus_mute)(bus: `StringName`, mute: `bool`) |
| `void` | [set_bus_solo](#set_bus_solo)(bus: `StringName`, solo: `bool`) |
| `void` | [set_bus_volume_db](#set_bus_volume_db)(bus: `StringName`, volume_db: `float`) |
| `void` | [set_bus_volume_linear](#set_bus_volume_linear)(bus: `StringName`, volume_linear: `float`) |

## Property Descriptions

### create_missing_buses
`bool` **create_missing_buses**
- `void set_create_missing_buses(value: bool)`
- `bool is_create_missing_buses_enabled()`

If `true`, a stored bus that the bus layout does not have is added to `AudioServer` at the end of the layout when the values are applied. If `false`, it is skipped with one warning per bus and session; its entry stays in the settings and in the file. Initialized from the project setting `settings/audio/create_missing_buses` when the server is created, so the startup uses the project setting.

## Method Descriptions

### get_bus_names
`PackedStringArray` **get_bus_names**() const

Returns the names of all buses that have an entry, in the order of the list: the buses of the layout first, then stored buses that the layout does not have.

### get_bus_volume_db
`float` **get_bus_volume_db**(bus: `StringName`) const

Returns the pending volume of the bus `bus` in decibels. For a bus of the layout without an entry, returns its value in `AudioServer`. Reports an error and returns `0.0` if there is no such bus.

### get_bus_volume_linear
`float` **get_bus_volume_linear**(bus: `StringName`) const

Returns the pending volume of the bus `bus` as a linear value: `1.0` is 0 dB (100 %), `0.0` is silence (-80 dB or lower). Useful for sliders in percent.

### has_bus
`bool` **has_bus**(bus: `StringName`) const

Returns `true` if the bus `bus` has an entry or exists in the current bus layout of `AudioServer`, that is, if its values can be set.

### is_bus_mute
`bool` **is_bus_mute**(bus: `StringName`) const

Returns `true` if the bus `bus` is muted in the pending settings.

### is_bus_solo
`bool` **is_bus_solo**(bus: `StringName`) const

Returns `true` if the bus `bus` is in solo mode in the pending settings.

### set_bus_mute
`void` **set_bus_mute**(bus: `StringName`, mute: `bool`)

Mutes or unmutes the bus `bus`. Reports an error if the bus has no entry and does not exist in the bus layout.

### set_bus_solo
`void` **set_bus_solo**(bus: `StringName`, solo: `bool`)

Sets the solo mode of the bus `bus`. Reports an error if the bus has no entry and does not exist in the bus layout.

### set_bus_volume_db
`void` **set_bus_volume_db**(bus: `StringName`, volume_db: `float`)

Sets the volume of the bus `bus` in decibels, clamped to -80 dB … 24 dB (the range of the bus slider in the editor). If the bus exists in the layout but has no entry yet, an entry with its current values is added first. Reports an error if the bus has no entry and does not exist in the bus layout.

### set_bus_volume_linear
`void` **set_bus_volume_linear**(bus: `StringName`, volume_linear: `float`)

Sets the volume of the bus `bus` as a linear value (`1.0` is 0 dB, `0.5` is about -6 dB, `0.0` or less is -80 dB). The value is stored in decibels, see `set_bus_volume_db()`.
