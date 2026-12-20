# AudioDeviceSettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#99](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/99)

**Inherits:** [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for the audio output and input device.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [input_device_changed(device: `String`)](#input_device_changeddevice-string)<br>
&emsp;3.2\. [output_device_changed(device: `String`)](#output_device_changeddevice-string)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [get_input_device](#get_input_device)<br>
&emsp;4.2\. [get_output_device](#get_output_device)<br>
&emsp;4.3\. [is_device_selection_supported](#is_device_selection_supported)<br>
&emsp;4.4\. [set_input_device](#set_input_device)<br>
&emsp;4.5\. [set_output_device](#set_output_device)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`AudioDeviceSettingsServer` is the settings domain `"audio_device"`: it stores the output and the input device of [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html) (`AudioServer.output_device`, `AudioServer.input_device`) for the player, loads them when the game starts and applies them in `SettingsServer.APPLY_PHASE_SERVERS`, before the first sound plays. The settings resource is an [AudioDeviceSettings](Class-AudioDeviceSettings). The file is `user://settings/audio_device.ini` by default; as a single record it is never stored as CSV. The bus volumes are a separate domain, see [AudioBusSettingsServer](Class-AudioBusSettingsServer).

Device names are the names of the active audio driver (see `AudioServer.get_output_device_list()`), so they only mean something on the same machine and with the same driver. A device that the driver does not list (unplugged, another machine or driver) is replaced by `"Default"` when the value is set or loaded, with a verbose message only and no error. The file keeps the old name until it is saved again, so a headset that is plugged in again is used at the next start.

Device selection is supported by the WASAPI driver (Windows), PulseAudio and ALSA (Linux and *BSD) and CoreAudio on macOS. The XAudio2 driver, Android, iOS and the Web only have `"Default"`; use [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported) or `is_device_selection_supported()` to hide the option there. The input device also needs `ProjectSettings.audio/driver/enable_input`.



**Note:** In C#, the static class `AudioDeviceSettingsServer` only has the methods of this class. The methods of [SettingsServer](Class-SettingsServer) are called through `AudioDeviceSettingsServer.Singleton`.

**Note:** Most drivers switch the device on their audio thread, so `AudioServer.output_device` may report the old device for a short time after a change.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `String` | [get_input_device](#get_input_device)() const |
| 0.1.0 | `String` | [get_output_device](#get_output_device)() const |
| 0.1.0 | `bool` | [is_device_selection_supported](#is_device_selection_supported)() static |
| 0.1.0 | `void` | [set_input_device](#set_input_device)(device: `String`) |
| 0.1.0 | `void` | [set_output_device](#set_output_device)(device: `String`) |

## Signals

### input_device_changed(device: `String`)

Emitted once when a changed [`AudioDeviceSettings.input_device`](Class-AudioDeviceSettings#input_device) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it to restart voice chat or recording with the new device.

### output_device_changed(device: `String`)

Emitted once when a changed [`AudioDeviceSettings.output_device`](Class-AudioDeviceSettings#output_device) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it to show the device in use, for example after the player picked another one in the options menu.

## Method Descriptions

### get_input_device
`String` **get_input_device**() const

Returns the pending input device, `"Default"` for the default device of the system.

### get_output_device
`String` **get_output_device**() const

Returns the pending output device, `"Default"` for the default device of the system.

### is_device_selection_supported
`bool` **is_device_selection_supported**() static

Returns `true` if the active audio driver can switch the device: WASAPI, PulseAudio, ALSA, and CoreAudio on macOS. Returns `false` for all other drivers (XAudio2, Android, iOS, Web, Dummy) and when no audio driver is running.

### set_input_device
`void` **set_input_device**(device: `String`)

Sets the input device used for audio capture. A name that `AudioServer.get_input_device_list()` does not contain, or an empty string, becomes `"Default"`. Only takes effect if `ProjectSettings.audio/driver/enable_input` is `true`.

### set_output_device
`void` **set_output_device**(device: `String`)

Sets the output device. A name that `AudioServer.get_output_device_list()` does not contain, or an empty string, becomes `"Default"`.

## Example

**GDScript**
```gdscript
func _ready():
	var output_list = $OutputList
	output_list.visible = AudioDeviceSettingsServer.is_value_supported(&"output_device")
	for device in AudioServer.get_output_device_list():
		output_list.add_item(device)
		if device == AudioDeviceSettingsServer.get_output_device():
			output_list.select(output_list.item_count - 1)

func _on_output_list_item_selected(index):
	AudioDeviceSettingsServer.set_output_device($OutputList.get_item_text(index))
```

**C#**
```csharp
public override void _Ready()
{
    var outputList = GetNode<OptionButton>("OutputList");
    // Methods of the base class are called through Singleton.
    outputList.Visible = AudioDeviceSettingsServer.Singleton.IsValueSupported("output_device");
    foreach (string device in AudioServer.GetOutputDeviceList())
    {
        outputList.AddItem(device);
        if (device == AudioDeviceSettingsServer.GetOutputDevice())
        {
            outputList.Select(outputList.ItemCount - 1);
        }
    }
}

private void OnOutputListItemSelected(long index)
{
    AudioDeviceSettingsServer.SetOutputDevice(GetNode<OptionButton>("OutputList").GetItemText((int)index));
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_settings_server.hpp>

AudioDeviceSettingsServer *audio = AudioDeviceSettingsServer::get_singleton();
if (AudioDeviceSettingsServer::is_device_selection_supported()) {
	audio->set_output_device("Speakers (Realtek(R) Audio)");
}
UtilityFunctions::print(audio->get_output_device()); // "Default" if the device does not exist.
```

## Guides

- [Guide: Audio-Device-Settings](Audio-Device-Settings)
- [Guide: Settings-Servers](Settings-Servers)
