# Audio Device Option Button

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#500](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/500) [!564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/564)

Let the player pick the audio output or the microphone in an options menu.

- `AudioDeviceOptionButton` is an `OptionButton` that lists `Default` and the devices of the system.
- It fits next to `AudioDeviceSettings` ([Audio Device Settings](Audio-Device-Settings)), which stores the choice.
- Class reference: [Class-AudioDeviceOptionButton](Class-AudioDeviceOptionButton).

<!-- toc -->
**Contents**

1\. [Adding the menu](#adding-the-menu)<br>
2\. [The microphone](#the-microphone)<br>
3\. [Saving the choice](#saving-the-choice)<br>
4\. [Behaviour](#behaviour)<br>
5\. [Inspector](#inspector)<br>
6\. [Platforms](#platforms)<br>
7\. [Test project](#test-project)
<!-- /toc -->

## Adding the menu

- Set `device_kind` to output or input.
- Connect `device_selected` to react to a choice.

**GDScript**
```gdscript
var output := AudioDeviceOptionButton.new()
output.device_kind = AudioDeviceOptionButton.KIND_OUTPUT
output.device_selected.connect(func(device: String) -> void: print("Output: ", device))
add_child(output)
```

**C#**
```csharp
var output = new AudioDeviceOptionButton { DeviceKind = AudioDeviceOptionButton.Kind.Output };
output.DeviceSelected += device => GD.Print("Output: ", device);
AddChild(output);
```

**C++ (GDExtension)**
```cpp
AudioDeviceOptionButton *output = memnew(AudioDeviceOptionButton);
output->set_device_kind(AudioDeviceOptionButton::KIND_OUTPUT);
output->connect("device_selected", callable_mp(this, &MyMenu::_on_device));
add_child(output);
```

## The microphone

- `KIND_INPUT` lists `AudioServer.get_input_device_list()`.

```gdscript
var input := AudioDeviceOptionButton.new()
input.device_kind = AudioDeviceOptionButton.KIND_INPUT
add_child(input)
```

```csharp
var input = new AudioDeviceOptionButton { DeviceKind = AudioDeviceOptionButton.Kind.Input };
AddChild(input);
```

```cpp
AudioDeviceOptionButton *input = memnew(AudioDeviceOptionButton);
input->set_device_kind(AudioDeviceOptionButton::KIND_INPUT);
add_child(input);
```

## Saving the choice

- `apply_to_settings = true` sets `AudioDeviceSettings.output_device` or `input_device` through `AudioDeviceSettingsServer` (saved, applied on the next start).
- The button follows the settings when they change.
- If the settings refuse a name, the button shows the device that is active.

```gdscript
var saved := AudioDeviceOptionButton.new()
saved.apply_to_settings = true
add_child(saved)
```

```csharp
var saved = new AudioDeviceOptionButton { ApplyToSettings = true };
AddChild(saved);
```

```cpp
AudioDeviceOptionButton *saved = memnew(AudioDeviceOptionButton);
saved->set_apply_to_settings(true);
add_child(saved);
```

## Behaviour

- The list refreshes when the button enters the tree and each time the popup opens. `AudioServer` has no device-change event, so a device plugged in later shows up on the next popup open.
- From 8 entries the popup has a search field.
- A stored device that is not plugged in stays in the list.
- In the editor the list stays empty (items would be saved into the scene).

## Inspector

![Inspector of AudioDeviceSettings: Output Device and Input Device, each a text field with a search button](images/Audio-Device-Option-Button/insp-audio-device-settings.png)

- `AudioDeviceSettings.output_device` and `input_device` have an editable text field and a search button that opens the device list.

## Platforms

- Windows, Linux, macOS: all devices the driver reports.
- Android, iOS: usually only `Default`.
- Web: only `Default`; the browser chooses the device.

## Test project

- [`audio-device-option-button`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/audio-device-option-button): `Example` and `Test` in GDScript and C#.
