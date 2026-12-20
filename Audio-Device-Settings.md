# Audio Device Settings

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#16](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/16) [!94](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/94)

The player's output and input audio device, stored in `user://` and applied to `AudioServer` before the first sound plays by the `AudioDeviceSettingsServer` ([settings server](Settings-Servers)). For volume and mute, see [Audio Bus Settings](Audio-Bus-Settings).

To follow along, open the folder `audio-device-settings/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/audio-device-settings): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`devices.tres`).

<!-- toc -->
**Contents**

1\. [Project settings](#project-settings)<br>
2\. [The settings resource](#the-settings-resource)<br>
3\. [The file](#the-file)<br>
4\. [Using the API](#using-the-api)<br>
5\. [An output device button](#an-output-device-button)<br>
6\. [Further](#further)
<!-- /toc -->

## Project settings

**Project Settings > Settings > Audio Device** has the file name (`audio_device`) and the format override; **General** applies as for the buses. For the input device, also turn on **Audio > Driver > Enable Input**.

![Project Settings, Settings > Audio Device](images/Audio-Device-Settings/ps-settings-audio-device.png)

## The settings resource

An `AudioDeviceSettings` holds the output and the input device by name; `Default` follows the system's default device. The server keeps it at runtime, so you rarely open it in the Inspector.

![Inspector of an AudioDeviceSettings resource](images/Audio-Device-Settings/insp-audio-device-settings.png)

## The file

Once the player picks a device, `user://settings/audio_device.ini` stores its name; a device left at `Default` isn't written. The name depends on the machine:

```ini
[root]
$type=AudioDeviceSettings
$format_version=1
output_device=Speakers (USB Audio)
metadata/settings_version=1
```

If the device is missing at the next start, for example an unplugged headset, the server uses `Default` and keeps the name in the file.

## Using the API

Device selection works with WASAPI (Windows), PulseAudio and ALSA (Linux) and CoreAudio (macOS). On Android, iOS and the Web the system picks the device, and `is_device_selection_supported()` returns `false`.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var devices := AudioDeviceSettingsServer

	# Only some drivers can switch the device; elsewhere it stays "Default".
	if AudioDeviceSettingsServer.is_device_selection_supported():
		# Set: a name from AudioServer.get_output_device_list(); "Default" follows the system.
		devices.set_output_device(AudioServer.get_output_device_list()[0])
		devices.set_input_device("Default")

	# Get: the pending values.
	print(devices.get_output_device())  # Default
	print(devices.get_input_device())  # Default

	# In APPLY_MODE_MANUAL, changes wait for apply().
	devices.apply()
	# Autosave writes the file at the end of the frame; save() writes it now.
	devices.save()
	# load() reads the file into the pending values; apply() pushes them to the AudioServer.
	devices.load()
	devices.apply()
```
**C#**
```csharp
using Godot;

public partial class DeviceOptions : Node
{
    public override void _Ready()
    {
        // Only some drivers can switch the device; elsewhere it stays "Default".
        if (AudioDeviceSettingsServer.IsDeviceSelectionSupported())
        {
            // Set: a name from AudioServer.GetOutputDeviceList(); "Default" follows the system.
            AudioDeviceSettingsServer.SetOutputDevice(AudioServer.GetOutputDeviceList()[0]);
            AudioDeviceSettingsServer.SetInputDevice("Default");
        }

        // Get: the pending values.
        GD.Print(AudioDeviceSettingsServer.GetOutputDevice()); // Default
        GD.Print(AudioDeviceSettingsServer.GetInputDevice()); // Default

        // Methods of the base class SettingsServer go through Singleton.
        // In APPLY_MODE_MANUAL, changes wait for Apply().
        AudioDeviceSettingsServer.Singleton.Apply();
        // Autosave writes the file at the end of the frame; Save() writes it now.
        AudioDeviceSettingsServer.Singleton.Save();
        // Load() reads the file into the pending values; Apply() pushes them to the AudioServer.
        AudioDeviceSettingsServer.Singleton.Load();
        AudioDeviceSettingsServer.Singleton.Apply();
    }
}
```
**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_server.hpp>
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class DeviceOptions : public Node {
	GDCLASS(DeviceOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *devices = Engine::get_singleton()->get_singleton("AudioDeviceSettingsServer");

		// Only some drivers can switch the device; elsewhere it stays "Default".
		if (bool(devices->call("is_device_selection_supported"))) {
			// Set: a name from AudioServer::get_output_device_list(); "Default" follows the system.
			devices->call("set_output_device", AudioServer::get_singleton()->get_output_device_list()[0]);
			devices->call("set_input_device", "Default");
		}

		// Get: the pending values.
		String output = devices->call("get_output_device");
		String input = devices->call("get_input_device");
		UtilityFunctions::print(output, " ", input); // Default Default

		// In APPLY_MODE_MANUAL, changes wait for apply().
		devices->call("apply");
		// Autosave writes the file at the end of the frame; save() writes it now.
		devices->call("save");
		// load() reads the file into the pending values; apply() pushes them to the AudioServer.
		devices->call("load");
		devices->call("apply");
	}
};
```
Output on a driver without device selection:

```text
Default
Default
```
## An output device button

The button lists the driver's devices, selects the current one, saves the player's pick and follows `output_device_changed`. Where selection isn't supported, it is disabled.

1. Add an `OptionButton` to your options menu.
2. Attach the script below.

**GDScript**
```gdscript
class_name OutputDeviceButton
extends OptionButton

func _ready() -> void:
	# Android, iOS and the Web only have "Default": the system or browser picks the device.
	disabled = not AudioDeviceSettingsServer.is_device_selection_supported()
	for device in AudioServer.get_output_device_list():
		add_item(device)
	_select_device(AudioDeviceSettingsServer.get_output_device())
	item_selected.connect(_on_item_selected)
	AudioDeviceSettingsServer.output_device_changed.connect(_select_device)

func _on_item_selected(index: int) -> void:
	AudioDeviceSettingsServer.set_output_device(get_item_text(index))
	AudioDeviceSettingsServer.save()

func _select_device(device: String) -> void:
	# Also called when a reset or a loaded file changed the device.
	for i in item_count:
		if get_item_text(i) == device:
			select(i)  # select() doesn't emit item_selected: no loop
			return
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class OutputDeviceButton : OptionButton
{
    public override void _Ready()
    {
        // Android, iOS and the Web only have "Default": the system or browser picks the device.
        Disabled = !AudioDeviceSettingsServer.IsDeviceSelectionSupported();
        foreach (string device in AudioServer.GetOutputDeviceList())
        {
            AddItem(device);
        }
        SelectDevice(AudioDeviceSettingsServer.GetOutputDevice());
        ItemSelected += OnItemSelected;
        AudioDeviceSettingsServer.Singleton.OutputDeviceChanged += SelectDevice;
    }

    private void OnItemSelected(long index)
    {
        AudioDeviceSettingsServer.SetOutputDevice(GetItemText((int)index));
        AudioDeviceSettingsServer.Singleton.Save();
    }

    private void SelectDevice(string device)
    {
        // Also called when a reset or a loaded file changed the device.
        for (int i = 0; i < ItemCount; i++)
        {
            if (GetItemText(i) == device)
            {
                Select(i); // Select() doesn't emit ItemSelected: no loop
                return;
            }
        }
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(OutputDeviceButton);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/audio_server.hpp>
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/option_button.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class OutputDeviceButton : public OptionButton {
	GDCLASS(OutputDeviceButton, OptionButton)

	Object *devices = nullptr;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		devices = Engine::get_singleton()->get_singleton("AudioDeviceSettingsServer");
		// Android, iOS and the Web only have "Default": the system or browser picks the device.
		set_disabled(!bool(devices->call("is_device_selection_supported")));
		PackedStringArray list = AudioServer::get_singleton()->get_output_device_list();
		for (const String &device : list) {
			add_item(device);
		}
		select_device(devices->call("get_output_device"));
		connect("item_selected", callable_mp(this, &OutputDeviceButton::on_item_selected));
		devices->connect("output_device_changed", callable_mp(this, &OutputDeviceButton::select_device));
	}

	void on_item_selected(int64_t p_index) {
		devices->call("set_output_device", get_item_text(p_index));
		devices->call("save");
	}

	void select_device(const String &p_device) {
		// Also called when a reset or a loaded file changed the device.
		for (int i = 0; i < get_item_count(); i++) {
			if (get_item_text(i) == p_device) {
				select(i); // select() doesn't emit item_selected: no loop
				return;
			}
		}
	}
};
```

## Further

- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [confirming a change](Settings-Servers#ask-the-player-to-keep-a-risky-change), [other file formats](Settings-Servers#choose-where-and-in-which-format-settings-are-stored), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- Class reference: [AudioDeviceSettingsServer](Class-AudioDeviceSettingsServer), [AudioDeviceSettings](Class-AudioDeviceSettings), [SettingsServer](Class-SettingsServer).

Issues: #16, #122, #173, #184, #185
