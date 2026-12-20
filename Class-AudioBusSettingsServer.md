# AudioBusSettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#16](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/16)

**Inherits:** [RecordSettingsServer](Class-RecordSettingsServer) < [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for the volume, mute and solo values that the player may change on the audio buses.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [bus_layout_changed()](#bus_layout_changed)<br>
&emsp;4.2\. [bus_mute_changed(bus_name: `StringName`, muted: `bool`)](#bus_mute_changedbus_name-stringname-muted-bool)<br>
&emsp;4.3\. [bus_solo_changed(bus_name: `StringName`, solo: `bool`)](#bus_solo_changedbus_name-stringname-solo-bool)<br>
&emsp;4.4\. [bus_volume_changed(bus_name: `StringName`, volume_db: `float`)](#bus_volume_changedbus_name-stringname-volume_db-float)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [player_buses](#player_buses)<br>
&emsp;5.2\. [store_mute](#store_mute)<br>
&emsp;5.3\. [store_solo](#store_solo)<br>
&emsp;5.4\. [store_volume](#store_volume)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [apply_preset](#apply_preset)<br>
&emsp;6.2\. [get_bus_names](#get_bus_names)<br>
&emsp;6.3\. [get_bus_volume_db](#get_bus_volume_db)<br>
&emsp;6.4\. [get_bus_volume_linear](#get_bus_volume_linear)<br>
&emsp;6.5\. [get_current_preset](#get_current_preset)<br>
&emsp;6.6\. [has_bus](#has_bus)<br>
&emsp;6.7\. [is_bus_mute](#is_bus_mute)<br>
&emsp;6.8\. [is_bus_solo](#is_bus_solo)<br>
&emsp;6.9\. [is_custom](#is_custom)<br>
&emsp;6.10\. [is_player_bus](#is_player_bus)<br>
&emsp;6.11\. [matches_preset](#matches_preset)<br>
&emsp;6.12\. [set_bus_mute](#set_bus_mute)<br>
&emsp;6.13\. [set_bus_solo](#set_bus_solo)<br>
&emsp;6.14\. [set_bus_volume_db](#set_bus_volume_db)<br>
&emsp;6.15\. [set_bus_volume_linear](#set_bus_volume_linear)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

`AudioBusSettingsServer` is the settings domain `"audio_bus"`: it stores the values that the player may change on the buses of [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html), loads them when the game starts and applies them before the first sound plays (in `SettingsServer.APPLY_PHASE_SERVERS`, right after the default bus layout is loaded and before the [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html) exists, so no [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) can start earlier).

The project's [AudioBusLayout](https://docs.godotengine.org/en/stable/classes/class_audiobuslayout.html) (`ProjectSettings.audio/buses/default_bus_layout`) is the only source of the buses, their effects, their routing and their default values. The settings only change values on top of it:

- **Player buses:** `player_buses` (project setting `ProjectSettings.settings/audio_bus/player_buses`) names the buses the player controls; if it is empty, all buses of the layout are player buses. Other buses (mix buses, sends) are never touched.
- **Stored values:** `store_volume`, `store_mute` and `store_solo` (project settings `settings/audio_bus/store_*`; volume and mute on, solo off) decide which values are saved, loaded, applied, emitted as signals and settable. A value that is not stored is not written to the file, a value of the file that is not stored (any more) is ignored, and the setter prints a warning. A stored value that a file does not have (for example after the project turned on `store_solo`) comes from the layout.

The settings resource is an [AudioBusSettings](Class-AudioBusSettings) with one [AudioBusSetting](Class-AudioBusSetting) record per player bus, in the order of the layout. The defaults are the values of the layout when the game starts; the project setting `settings/audio_bus/defaults` is not used for this domain. Buses are identified by their name ([`AudioBusSetting.bus_name`](Class-AudioBusSetting#bus_name)), not by their index, so a game update that adds or reorders buses keeps the stored values; buses added by an update start with their layout values. A stored player bus that the layout does not have is skipped with one warning per bus and session, and its value stays in the settings file. [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html) has no stable ids for buses: a bus that a game update renames loses the player's value.

The file is `user://settings/audio_bus.ini` by default. It holds the [AudioBusSettings](Class-AudioBusSettings) directly, one [AudioBusSetting](Class-AudioBusSetting) per bus, so it can also be stored as CSV with one line per bus and one column per stored value (`ProjectSettings.settings/general/default_format`, or `ProjectSettings.settings/audio_bus/format` with `ProjectSettings.settings/audio_bus/override_format`, set to `ResourceTextSerializer.FORMAT_CSV`). The output and input device are a separate domain, see [AudioDeviceSettingsServer](Class-AudioDeviceSettingsServer).

All typed setters go through [`RecordSettingsServer.set_record_value()`](Class-RecordSettingsServer#set_record_value) or [`RecordSettingsServer.add_record()`](Class-RecordSettingsServer#add_record): in `SettingsServer.APPLY_MODE_IMMEDIATE` a change is applied to [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html) at once and saved at the end of the frame; in `SettingsServer.APPLY_MODE_MANUAL` it waits for [`SettingsServer.apply()`](Class-SettingsServer#apply).

A new bus layout at runtime (`AudioServer.set_bus_layout()`, `AudioServer.add_bus()`, `AudioServer.remove_bus()`, `AudioServer.move_bus()`, all of which emit `AudioServer.bus_layout_changed`) resets the values of the buses. Once [SettingsServerManager](Class-SettingsServerManager) has started the domain, the server listens to that signal and applies the applied values ([`SettingsServer.get_applied_settings()`](Class-SettingsServer#get_applied_settings)) of the player buses again; the other buses keep the mix of the new layout. Pending changes in `SettingsServer.APPLY_MODE_MANUAL` still wait for [`SettingsServer.apply()`](Class-SettingsServer#apply). A layout set before startup becomes the base of the defaults instead.

**Presets:** an [AudioBusSettings](Class-AudioBusSettings) saved in `res://` is a preset, edited in the Inspector with a small mixer of the player buses. `apply_preset()` sets the stored values of the buses it lists; buses it does not list keep their values. `get_current_preset()` returns the preset while the values still match it; after a single change it returns `null` and `is_custom()` returns `true` ("Custom").



**Note:** In C#, the static class `AudioBusSettingsServer` only has the methods of this class. The methods of [SettingsServer](Class-SettingsServer) and [RecordSettingsServer](Class-RecordSettingsServer) are called through `AudioBusSettingsServer.Singleton`.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `PackedStringArray` | [player_buses](#player_buses) |  |
| 0.1.0 | `bool` | [store_mute](#store_mute) |  |
| 0.1.0 | `bool` | [store_solo](#store_solo) |  |
| 0.1.0 | `bool` | [store_volume](#store_volume) |  |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Error` | [apply_preset](#apply_preset)(preset: `AudioBusSettings`) |
| 0.1.0 | `PackedStringArray` | [get_bus_names](#get_bus_names)() const |
| 0.1.0 | `float` | [get_bus_volume_db](#get_bus_volume_db)(bus: `StringName`) const |
| 0.1.0 | `float` | [get_bus_volume_linear](#get_bus_volume_linear)(bus: `StringName`) const |
| 0.1.0 | `AudioBusSettings` | [get_current_preset](#get_current_preset)() const |
| 0.1.0 | `bool` | [has_bus](#has_bus)(bus: `StringName`) const |
| 0.1.0 | `bool` | [is_bus_mute](#is_bus_mute)(bus: `StringName`) const |
| 0.1.0 | `bool` | [is_bus_solo](#is_bus_solo)(bus: `StringName`) const |
| 0.1.0 | `bool` | [is_custom](#is_custom)() const |
| 0.1.0 | `bool` | [is_player_bus](#is_player_bus)(bus: `StringName`) const |
| 0.1.0 | `bool` | [matches_preset](#matches_preset)(preset: `AudioBusSettings`) const |
| 0.1.0 | `void` | [set_bus_mute](#set_bus_mute)(bus: `StringName`, mute: `bool`) |
| 0.1.0 | `void` | [set_bus_solo](#set_bus_solo)(bus: `StringName`, solo: `bool`) |
| 0.1.0 | `void` | [set_bus_volume_db](#set_bus_volume_db)(bus: `StringName`, volume_db: `float`) |
| 0.1.0 | `void` | [set_bus_volume_linear](#set_bus_volume_linear)(bus: `StringName`, volume_linear: `float`) |

## Signals

### bus_layout_changed()

Emitted when the list of buses changed: after [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html) got a new bus layout (`AudioServer.set_bus_layout()`, `AudioServer.add_bus()`, `AudioServer.remove_bus()`, ...) and the stored values of the player buses were pushed to it again, or when applied settings name other buses than before (for example a loaded file from another game version). Use it to rebuild an audio options menu with one slider per bus (`get_bus_names()`).

### bus_mute_changed(bus_name: `StringName`, muted: `bool`)

Emitted when the mute state of the player bus `bus_name` reached [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html). It fires once per change that reached [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html): by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation) and [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`, for buses that the bus layout does not have, or if `store_mute` is `false`.

### bus_solo_changed(bus_name: `StringName`, solo: `bool`)

Emitted when the solo state of the player bus `bus_name` reached [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html). It fires once per change that reached [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html): by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation) and [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`, for buses that the bus layout does not have, or if `store_solo` is `false` (the default).

### bus_volume_changed(bus_name: `StringName`, volume_db: `float`)

Emitted when the volume of the player bus `bus_name` reached [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html), in decibels. It fires once per change that reached [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html): by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation) and [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`, for buses that the bus layout does not have, or if `store_volume` is `false`.

Use it to update a volume label or to play a short sound at the new volume, for example on the `"Master"` bus.

## Property Descriptions

### player_buses
`PackedStringArray` **player_buses**
- `void set_player_buses(value: PackedStringArray)`
- `PackedStringArray get_player_buses()`

The buses the player controls. If empty, all buses of the layout. Only these buses have records and get the stored values; other buses keep the values of the layout. Initialized from `ProjectSettings.settings/audio_bus/player_buses` when the server is created, so the startup uses the project setting. A change takes effect on the next load or apply.

### store_mute
`bool` **store_mute**
- `void set_store_mute(value: bool)`
- `bool is_storing_mute()`

If `true`, the mute state of the player buses is saved, loaded, applied, emitted with `bus_mute_changed` and settable with `set_bus_mute()`. Initialized from `ProjectSettings.settings/audio_bus/store_mute` when the server is created. A change takes effect on the next load, save or apply.

### store_solo
`bool` **store_solo**
- `void set_store_solo(value: bool)`
- `bool is_storing_solo()`

If `true`, the solo state of the player buses is saved, loaded, applied, emitted with `bus_solo_changed` and settable with `set_bus_solo()`. Initialized from `ProjectSettings.settings/audio_bus/store_solo` (off by default) when the server is created. A change takes effect on the next load, save or apply.

### store_volume
`bool` **store_volume**
- `void set_store_volume(value: bool)`
- `bool is_storing_volume()`

If `true`, the volume of the player buses is saved, loaded, applied, emitted with `bus_volume_changed` and settable with `set_bus_volume_db()`. Initialized from `ProjectSettings.settings/audio_bus/store_volume` when the server is created. A change takes effect on the next load, save or apply.

## Method Descriptions

### apply_preset
`Error` **apply_preset**(preset: `AudioBusSettings`)

Sets the stored values (`store_volume`, `store_mute`, `store_solo`) of the player buses that `preset` lists, in one change of the list: applied at once in `SettingsServer.APPLY_MODE_IMMEDIATE`. Buses that the preset does not list, values that are not stored and buses that are not player buses keep their values. The preset becomes the current preset, see `get_current_preset()`. Returns `ERR_INVALID_PARAMETER` if `preset` is `null`.

### get_bus_names
`PackedStringArray` **get_bus_names**() const

Returns the names of all buses that have a record, in the order of the list: the player buses of the layout first, then stored player buses that the layout does not have.

### get_bus_volume_db
`float` **get_bus_volume_db**(bus: `StringName`) const

Returns the pending volume of the bus `bus` in decibels. If the volume is not stored (`store_volume`), this is the value of the layout. For a bus of the layout without a record, returns its value in [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html). Reports an error and returns `0.0` if there is no such bus.

### get_bus_volume_linear
`float` **get_bus_volume_linear**(bus: `StringName`) const

Returns the pending volume of the bus `bus` as a linear value: `1.0` is 0 dB (100 %), `0.0` is silence (-80 dB or lower). Useful for sliders in percent.

### get_current_preset
`AudioBusSettings` **get_current_preset**() const

Returns the preset of the last `apply_preset()` call while the pending values still match it (see `matches_preset()`); otherwise `null`. The current preset is not saved: after a restart it is `null` until a preset is applied again.

### has_bus
`bool` **has_bus**(bus: `StringName`) const

Returns `true` if the bus `bus` has a record or exists in the current bus layout of [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html).

### is_bus_mute
`bool` **is_bus_mute**(bus: `StringName`) const

Returns `true` if the bus `bus` is muted in the pending settings. If the mute state is not stored (`store_mute`), this is the value of the layout.

### is_bus_solo
`bool` **is_bus_solo**(bus: `StringName`) const

Returns `true` if the bus `bus` is in solo mode in the pending settings. If the solo state is not stored (`store_solo`), this is the value of the layout.

### is_custom
`bool` **is_custom**() const

Returns `true` if no preset is current: no preset was applied, or a value was changed after `apply_preset()` and the values no longer match the preset. A menu shows "Custom" then.

### is_player_bus
`bool` **is_player_bus**(bus: `StringName`) const

Returns `true` if the player controls the bus `bus`: `player_buses` is empty or contains it. Returns `false` for an empty name.

### matches_preset
`bool` **matches_preset**(preset: `AudioBusSettings`) const

Returns `true` if the pending values of the player buses that `preset` lists are equal to the preset's values. Only stored values are compared; buses without a record are skipped. Use it to find out which of several presets the current values match.

### set_bus_mute
`void` **set_bus_mute**(bus: `StringName`, mute: `bool`)

Mutes or unmutes the bus `bus`. Prints a warning and does nothing if the mute state is not stored (`store_mute`) or `bus` is not a player bus. Reports an error if the bus has no record and does not exist in the bus layout.

### set_bus_solo
`void` **set_bus_solo**(bus: `StringName`, solo: `bool`)

Sets the solo mode of the bus `bus`. Prints a warning and does nothing if the solo state is not stored (`store_solo`, off by default) or `bus` is not a player bus. Reports an error if the bus has no record and does not exist in the bus layout.

### set_bus_volume_db
`void` **set_bus_volume_db**(bus: `StringName`, volume_db: `float`)

Sets the volume of the bus `bus` in decibels, clamped to -80 dB … 24 dB (the range of the bus slider in the editor). If the bus exists in the layout but has no record yet (a layout set by the game), a record with its layout values is added first. Prints a warning and does nothing if the volume is not stored (`store_volume`) or `bus` is not a player bus. Reports an error if the bus has no entry and does not exist in the bus layout.

### set_bus_volume_linear
`void` **set_bus_volume_linear**(bus: `StringName`, volume_linear: `float`)

Sets the volume of the bus `bus` as a linear value (`1.0` is 0 dB, `0.5` is about -6 dB, `0.0` or less is -80 dB). The value is stored in decibels, see `set_bus_volume_db()`.

## Example

**GDScript**
```gdscript
# A volume slider from 0 to 100 %.
func _on_music_slider_value_changed(value):
	AudioBusSettingsServer.set_bus_volume_linear(&"Music", value / 100.0)

func _ready():
	$MusicSlider.value = AudioBusSettingsServer.get_bus_volume_linear(&"Music") * 100.0
	$MuteCheck.button_pressed = AudioBusSettingsServer.is_bus_mute(&"Master")

# A preset button and a "Custom" label.
func _on_night_mode_pressed():
	AudioBusSettingsServer.apply_preset(load("res://audio/night_mode.tres"))
	$PresetLabel.text = "Custom" if AudioBusSettingsServer.is_custom() else "Night mode"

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

// A preset button and a "Custom" label.
private void OnNightModePressed()
{
    AudioBusSettingsServer.ApplyPreset(GD.Load<AudioBusSettings>("res://audio/night_mode.tres"));
    GetNode<Label>("PresetLabel").Text = AudioBusSettingsServer.IsCustom() ? "Custom" : "Night mode";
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

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_bus_settings_server.hpp>

AudioBusSettingsServer *buses = AudioBusSettingsServer::get_singleton();
buses->set_bus_volume_linear("Music", 0.5);
buses->set_bus_mute("Master", false);
buses->apply();
```

## Guides

- [Guide: Audio-Bus-Settings](Audio-Bus-Settings)
- [Guide: Settings-Servers](Settings-Servers)
