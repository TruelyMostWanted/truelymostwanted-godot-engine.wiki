# AudioDeviceSettings

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [AudioDeviceSettingsServer](Class-AudioDeviceSettingsServer): the audio output and input device.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [input_device](#input_device)<br>
&emsp;5.2\. [output_device](#output_device)
<!-- /toc -->

## Description

The data of the settings domain `"audio"`. `AudioDeviceSettingsServer` keeps three copies of it (defaults, applied and pending values, see `SettingsServer.get_settings()`) and stores it in `user://settings/audio.ini`. Change the values through `AudioDeviceSettingsServer.set_output_device()` or `SettingsServer.set_value()`, not on the resource, so that they are validated and applied.

It can also be used as the project defaults of the domain: save an `AudioDeviceSettings` as a `.tres` file and name it in the project setting `settings/defaults/audio`.

**GDScript**
```gdscript
var applied: AudioDeviceSettings = AudioDeviceSettingsServer.get_applied_settings()
print("Output: ", applied.output_device, ", input: ", applied.input_device)
```

**C#**
```csharp
var applied = (AudioDeviceSettings)AudioDeviceSettingsServer.Singleton.GetAppliedSettings();
GD.Print("Output: ", applied.OutputDevice, ", input: ", applied.InputDevice);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_settings.hpp>
#include <godot_cpp/classes/audio_settings_server.hpp>

Ref<AudioDeviceSettings> applied = AudioDeviceSettingsServer::get_singleton()->get_applied_settings();
UtilityFunctions::print("Output: ", applied->get_output_device(), ", input: ", applied->get_input_device());
```

## Tutorials

- [Guide: Audio-Settings](Audio-Settings)

## Properties

| Type | Name | Default |
|---|---|---|
| `String` | [input_device](#input_device) | `"Default"` |
| `String` | [output_device](#output_device) | `"Default"` |

## Methods

None besides the property accessors.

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
