# AudioBusSettingsServer

**Inherits:** [ListSettingsServer](Class-ListSettingsServer) < [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for the volume, mute and solo values of the audio buses.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [bus_layout_changed()](#bus_layout_changed)<br>
&emsp;5.2\. [bus_mute_changed(bus_name: `StringName`, muted: `bool`)](#bus_mute_changedbus_name-stringname-muted-bool)<br>
&emsp;5.3\. [bus_solo_changed(bus_name: `StringName`, solo: `bool`)](#bus_solo_changedbus_name-stringname-solo-bool)<br>
&emsp;5.4\. [bus_volume_changed(bus_name: `StringName`, volume_db: `float`)](#bus_volume_changedbus_name-stringname-volume_db-float)<br>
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
&emsp;6.10\. [set_bus_volume_linear](#set_bus_volume_linear)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [create_missing_buses](#create_missing_buses)
<!-- /toc -->

## Description

[AudioBusSettingsServer](Class-AudioBusSettingsServer) is the settings domain `"audio_buses"`: it stores the volume, mute and solo values of the buses of [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html) for the player, loads them when the game starts and applies them before the first sound plays (in `SettingsServer.APPLY_PHASE_SERVERS`, right after the default bus layout is loaded and before the [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html) exists, so no [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) can start earlier).

The settings resource is an [AudioBusListSettings](Class-AudioBusListSettings) with one [AudioBusSettings](Class-AudioBusSettings) entry per bus. Buses are identified by their name (`AudioBusSettings.bus_name`), not by their index, so a game update that adds or reorders buses keeps the stored values. The defaults are the values of the bus layout when the game starts. Buses of the layout that have no stored entry yet (added by a game update) keep their layout values and are added to the list after loading. Stored buses that the layout does not have are skipped with a warning, or created if `create_missing_buses` is `true`.

The file is `user://settings/audio_buses.ini` by default. Because the settings resource holds nothing but the list, it can also be stored as CSV with one row per bus (`ProjectSettings.settings/storage/format` set to `ResourceTextSerializer.FORMAT_CSV`). The output and input device are a separate domain, see [AudioDeviceSettingsServer](Class-AudioDeviceSettingsServer).

All typed methods below go through `ListSettingsServer.set_entry_value()` or `ListSettingsServer.add_entry()`: in `SettingsServer.APPLY_MODE_IMMEDIATE` a change is applied to [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html) at once and saved at the end of the frame; in `SettingsServer.APPLY_MODE_MANUAL` it waits for `SettingsServer.apply()`.

A new bus layout at runtime (`AudioServer.set_bus_layout()`, `AudioServer.add_bus()`, `AudioServer.remove_bus()`, `AudioServer.move_bus()`, all of which emit `AudioServer.bus_layout_changed`) resets the values of the buses. Once [SettingsServerManager](Class-SettingsServerManager) has started the domain, the server listens to that signal and applies the applied values (`SettingsServer.get_applied_settings()`) of all stored buses again; with `create_missing_buses`, stored buses that the new layout does not have are added. Pending changes in `SettingsServer.APPLY_MODE_MANUAL` still wait for `SettingsServer.apply()`. A layout set before startup becomes the base of the defaults instead, and buses added by the startup apply itself do not trigger a second pass.

**GDScript**
```gdscript
# A volume slider from 0 to 100 %.
func _on_music_slider_value_changed(value):
	AudioBusSettingsServer.set_bus_volume_linear(&"Music", value / 100.0)

func _ready():
	$MusicSlider.value = AudioBusSettingsServer.get_bus_volume_linear(&"Music") * 100.0
	$MuteCheck.button_pressed = AudioBusSettingsServer.is_bus_mute(&"Master")

# A menu with "Apply" and "Cancel".
func open_menu():
	AudioBusSettingsServer.apply_mode = SettingsServer.APPLY_MODE_MANUAL

func _on_apply_pressed():
	AudioBusSettingsServer.apply()

func _on_cancel_pressed():
	AudioBusSettingsServer.revert()
```

**C#**
```csharp
// A volume slider from 0 to 100 %.
private void OnMusicSliderValueChanged(double value)
{
    AudioBusSettingsServer.SetBusVolumeLinear("Music", (float)(value / 100.0));
}

public override void _Ready()
{
    GetNode<Slider>("MusicSlider").Value = AudioBusSettingsServer.GetBusVolumeLinear("Music") * 100.0;
    GetNode<CheckBox>("MuteCheck").ButtonPressed = AudioBusSettingsServer.IsBusMute("Master");
}

// A menu with "Apply" and "Cancel". Methods of the base classes are called through Singleton.
private void OpenMenu()
{
    AudioBusSettingsServer.Singleton.ApplyMode = SettingsServer.ApplyModeEnum.Manual;
}

private void OnApplyPressed()
{
    AudioBusSettingsServer.Singleton.Apply();
}

private void OnCancelPressed()
{
    AudioBusSettingsServer.Singleton.Revert();
}
```

**Note:** In C#, the static class `AudioBusSettingsServer` only has the methods of this class. The methods of [SettingsServer](Class-SettingsServer) and [ListSettingsServer](Class-ListSettingsServer) are called through `AudioBusSettingsServer.Singleton`.

**Note:** `AudioServer.set_bus_layout()` replaces all bus values. If the game switches the bus layout at runtime, the stored values are not applied to the new layout automatically.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_bus_settings_server.hpp>

AudioBusSettingsServer *buses = AudioBusSettingsServer::get_singleton();
buses->set_bus_volume_linear("Music", 0.5);
buses->set_bus_mute("Master", false);
buses->apply();
```

## Tutorials

- [Guide: Audio-Settings](Audio-Settings)
- [Guide: Settings-Servers](Settings-Servers)

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [create_missing_buses](#create_missing_buses) |  |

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

## Signals

### bus_layout_changed()

Emitted when the list of buses changed: after [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html) got a new bus layout (`AudioServer.set_bus_layout()`, `AudioServer.add_bus()`, `AudioServer.remove_bus()`, ...) and the stored values were pushed to it again, or when applied settings name other buses than before (for example a loaded file from another game version). Use it to rebuild an audio options menu with one slider per bus (`get_bus_names()`).

### bus_mute_changed(bus_name: `StringName`, muted: `bool`)

Emitted when the mute state of the bus `bus_name` reached [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html). It fires once per change that reached [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html): by `SettingsServer.apply()` (also at startup after the settings file is loaded, and after `SettingsServer.reset_to_defaults()` in `SettingsServer.APPLY_MODE_IMMEDIATE`), `SettingsServer.apply_with_confirmation()` and `SettingsServer.cancel_confirmation()` (with the restored value). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`, nor for buses that the bus layout does not have (see `create_missing_buses`).

### bus_solo_changed(bus_name: `StringName`, solo: `bool`)

Emitted when the solo state of the bus `bus_name` reached [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html). It fires once per change that reached [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html): by `SettingsServer.apply()` (also at startup after the settings file is loaded, and after `SettingsServer.reset_to_defaults()` in `SettingsServer.APPLY_MODE_IMMEDIATE`), `SettingsServer.apply_with_confirmation()` and `SettingsServer.cancel_confirmation()` (with the restored value). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`, nor for buses that the bus layout does not have (see `create_missing_buses`).

### bus_volume_changed(bus_name: `StringName`, volume_db: `float`)

Emitted when the volume of the bus `bus_name` reached [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html), in decibels. It fires once per change that reached [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html): by `SettingsServer.apply()` (also at startup after the settings file is loaded, and after `SettingsServer.reset_to_defaults()` in `SettingsServer.APPLY_MODE_IMMEDIATE`), `SettingsServer.apply_with_confirmation()` and `SettingsServer.cancel_confirmation()` (with the restored value). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`, nor for buses that the bus layout does not have (see `create_missing_buses`).

Use it to update a volume label or to play a short sound at the new volume, for example on the `"Master"` bus.

## Method Descriptions

### get_bus_names
`PackedStringArray` **get_bus_names**() const

Returns the names of all buses that have an entry, in the order of the list: the buses of the layout first, then stored buses that the layout does not have.

### get_bus_volume_db
`float` **get_bus_volume_db**(bus: `StringName`) const

Returns the pending volume of the bus `bus` in decibels. For a bus of the layout without an entry, returns its value in [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html). Reports an error and returns `0.0` if there is no such bus.

### get_bus_volume_linear
`float` **get_bus_volume_linear**(bus: `StringName`) const

Returns the pending volume of the bus `bus` as a linear value: `1.0` is 0 dB (100 %), `0.0` is silence (-80 dB or lower). Useful for sliders in percent.

### has_bus
`bool` **has_bus**(bus: `StringName`) const

Returns `true` if the bus `bus` has an entry or exists in the current bus layout of [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html), that is, if its values can be set.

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

## Property Descriptions

### create_missing_buses
`bool` **create_missing_buses**
- `void set_create_missing_buses(value: bool)`
- `bool is_create_missing_buses_enabled()`

If `true`, a stored bus that the bus layout does not have is added to [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html) at the end of the layout when the values are applied. If `false`, it is skipped with one warning per bus and session; its entry stays in the settings and in the file. Initialized from `ProjectSettings.settings/audio/create_missing_buses` when the server is created, so the startup uses the project setting.
