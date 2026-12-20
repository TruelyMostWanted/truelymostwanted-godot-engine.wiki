# AudioDeviceSettings

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#99](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/99)

**Inherits:** [Settings](Class-Settings) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [AudioDeviceSettingsServer](Class-AudioDeviceSettingsServer): the audio output and input device.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [input_device](#input_device)<br>
&emsp;3.2\. [output_device](#output_device)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

The data of the settings domain `"audio_device"`. [AudioDeviceSettingsServer](Class-AudioDeviceSettingsServer) keeps three copies of it (defaults, applied and pending values, see [`SettingsServer.get_settings()`](Class-SettingsServer#get_settings)) and stores it in `user://settings/audio_device.ini`. Change the values through [`AudioDeviceSettingsServer.set_output_device()`](Class-AudioDeviceSettingsServer#set_output_device) or [`SettingsServer.set_value()`](Class-SettingsServer#set_value), not on the resource, so that they are validated and applied.

It can also be used as the project defaults of the domain: save an `AudioDeviceSettings` as a `.tres` file and name it in the project setting `settings/audio_device/defaults`.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `String` | [input_device](#input_device) | `"Default"` |
| 0.1.0 | `String` | [output_device](#output_device) | `"Default"` |

## Property Descriptions

### input_device
`String` **input_device** = `"Default"`
- `void set_input_device(value: String)`
- `String get_input_device()`

The name of the input device, as listed by `AudioServer.get_input_device_list()`. `"Default"` is the default device of the system. An empty string is stored as `"Default"`.

### output_device
`String` **output_device** = `"Default"`
- `void set_output_device(value: String)`
- `String get_output_device()`

The name of the output device, as listed by `AudioServer.get_output_device_list()`. `"Default"` is the default device of the system. An empty string is stored as `"Default"`.

## Example

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_settings.hpp>
#include <godot_cpp/classes/audio_settings_server.hpp>

Ref<AudioDeviceSettings> applied = AudioDeviceSettingsServer::get_singleton()->get_applied_settings();
UtilityFunctions::print("Output: ", applied->get_output_device(), ", input: ", applied->get_input_device());
```

## Guides

- [Guide: Audio-Device-Settings](Audio-Device-Settings)
