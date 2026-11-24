# Audio Settings

The audio settings of the player consist of two parts: the **buses** (volume, mute and solo of each bus of your bus layout) and the **devices** (the output and input device). Each part is a [settings server](Settings-Servers) that loads its values from `user://` when the game starts, applies them to `AudioServer` before the first sound plays, and saves them when they change.

<!-- toc -->
**Contents**

1\. [Audio Bus](#audio-bus)<br>
&emsp;1.1\. [Overview](#overview)<br>
&emsp;1.2\. [In the editor](#in-the-editor)<br>
&emsp;1.3\. [Project settings](#project-settings)<br>
&emsp;1.4\. [API](#api)<br>
&emsp;1.5\. [UI / Control](#ui--control)<br>
2\. [Audio Devices](#audio-devices)<br>
&emsp;2.1\. [Overview](#overview-1)<br>
&emsp;2.2\. [In the editor](#in-the-editor-1)<br>
&emsp;2.3\. [Project settings](#project-settings-1)<br>
&emsp;2.4\. [API](#api-1)<br>
&emsp;2.5\. [UI / Control](#ui--control-1)<br>
3\. [Further](#further)
<!-- /toc -->

## Audio Bus

### Overview

`AudioBusSettingsServer` stores volume, mute and solo **per bus of your bus layout**, found by the bus name, so a game update that adds or reorders buses keeps the player's values. Its defaults are the values of the layout. Volumes are set in dB or linear (`0.0` silent, `1.0` = 0 dB). Bus settings work on every platform, the Web included (the file lives in IndexedDB and is written by autosave).

### In the editor

The settings are resources. You edit them in the Inspector only to ship other defaults (see [Project settings](#project-settings)); at runtime the server holds them for you.

`AudioBusSettings` is one bus: its name in the bus layout, the volume in dB (-80 … 24), mute and solo.

![Inspector of an AudioBusSettings resource](images/Audio-Settings/insp-audio-bus-settings.png)

`AudioBusListSettings` is the whole settings resource of `AudioBusSettingsServer`: one `AudioBusSettings` per bus. Click an entry to edit it.

![Inspector of an AudioBusListSettings resource with three buses](images/Audio-Settings/insp-audio-bus-list-settings.png)

### Project settings

All entries are under **Project Settings > Settings** (turn on **Advanced Settings**).

**Paths > Audio Buses Settings Path** sets the file; the extension picks the format, for example `user://settings/audio_buses.csv` stores the buses as a table with one row per bus. Empty means `<folder>/audio_buses.<format>`.

![Project Settings, Settings > Paths filtered by "audio"](images/Audio-Settings/ps-settings-paths-audio.png)

**Storage** sets the folder and the default format (INI) of all settings files, whether only changed values are written, and autosave at the end of the frame.

![Project Settings, Settings > Storage](images/Audio-Settings/ps-settings-storage.png)

**Audio > Create Missing Buses** adds a stored bus that your layout doesn't have (for example from an older game version) instead of skipping it with a warning.

![Project Settings, Settings > Audio](images/Audio-Settings/ps-settings-audio.png)

**Defaults > Audio Buses** ships other default volumes than the bus layout, for example a quieter music bus: save an `AudioBusListSettings` as `.tres` and add the setting `settings/defaults/audio_buses` with its path (it is not listed until you add it). **Reset** in the options menu returns to these values.

![Project Settings, Settings > Defaults with an Audio Buses entry](images/Audio-Settings/ps-settings-defaults.png)

### API

`AudioBusSettingsServer` is an engine singleton that starts by itself. The example sets and reads the volume and mute of two buses, then applies, saves and loads. Changes are applied at once by default; with `apply_mode = APPLY_MODE_MANUAL` they wait for `apply()`. In C#, the static class has the methods of the server; the methods of `SettingsServer` (`Apply()`, `Save()`, `Load()`) and the signals go through `Singleton`. Full API: [AudioBusSettingsServer](Class-AudioBusSettingsServer).

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var buses := AudioBusSettingsServer

	# Set: applied to the AudioServer at once (APPLY_MODE_IMMEDIATE, the default).
	buses.set_bus_volume_db(&"Music", -12.0)
	buses.set_bus_volume_linear(&"Sfx", 0.5)
	buses.set_bus_mute(&"Sfx", true)

	# Get: the pending values.
	print(buses.get_bus_volume_db(&"Music"))  # -12.0
	print(buses.is_bus_mute(&"Sfx"))  # true

	# In APPLY_MODE_MANUAL, changes wait for apply().
	buses.apply()
	# Autosave writes the file at the end of the frame; save() writes it now.
	buses.save()
	# load() reads the file into the pending values; apply() pushes them to the AudioServer.
	buses.load()
	buses.apply()
```

**C#**
```csharp
using Godot;

public partial class AudioOptions : Node
{
    public override void _Ready()
    {
        // Set: applied to the AudioServer at once (APPLY_MODE_IMMEDIATE, the default).
        AudioBusSettingsServer.SetBusVolumeDb("Music", -12.0f);
        AudioBusSettingsServer.SetBusVolumeLinear("Sfx", 0.5f);
        AudioBusSettingsServer.SetBusMute("Sfx", true);

        // Get: the pending values.
        GD.Print(AudioBusSettingsServer.GetBusVolumeDb("Music")); // -12
        GD.Print(AudioBusSettingsServer.IsBusMute("Sfx")); // True

        // Methods of the base class SettingsServer go through Singleton.
        // In APPLY_MODE_MANUAL, changes wait for Apply().
        AudioBusSettingsServer.Singleton.Apply();
        // Autosave writes the file at the end of the frame; Save() writes it now.
        AudioBusSettingsServer.Singleton.Save();
        // Load() reads the file into the pending values; Apply() pushes them to the AudioServer.
        AudioBusSettingsServer.Singleton.Load();
        AudioBusSettingsServer.Singleton.Apply();
    }
}
```

**C++ (GDExtension)**

godot-cpp has no generated classes for this engine's own classes unless you regenerate `extension_api.json` with this engine (`--dump-extension-api`); the C++ examples use `Engine::get_singleton()->get_singleton()` and `call()`, which work with any godot-cpp.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class AudioOptions : public Node {
	GDCLASS(AudioOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *buses = Engine::get_singleton()->get_singleton("AudioBusSettingsServer");

		// Set: applied to the AudioServer at once (APPLY_MODE_IMMEDIATE, the default).
		buses->call("set_bus_volume_db", StringName("Music"), -12.0);
		buses->call("set_bus_volume_linear", StringName("Sfx"), 0.5);
		buses->call("set_bus_mute", StringName("Sfx"), true);

		// Get: the pending values.
		double music_db = buses->call("get_bus_volume_db", StringName("Music"));
		bool sfx_muted = buses->call("is_bus_mute", StringName("Sfx"));
		UtilityFunctions::print(music_db, " ", sfx_muted); // -12.0 true

		// In APPLY_MODE_MANUAL, changes wait for apply().
		buses->call("apply");
		// Autosave writes the file at the end of the frame; save() writes it now.
		buses->call("save");
		// load() reads the file into the pending values; apply() pushes them to the AudioServer.
		buses->call("load");
		buses->call("apply");
	}
};
```

Output of the GDScript version:

```text
-12.0
true
```

### UI / Control

A script for an `HSlider` that controls one bus. It reads the current value in `_ready()`, sets the bus volume while the player drags, and follows `bus_volume_changed` so that it stays right when the volume changes elsewhere (a second slider, **Reset**, a loaded profile). It updates itself with `set_value_no_signal()`, which doesn't fire `value_changed` again, so there is no loop. Autosave writes the file anyway; `save()` on release writes it at once (call it when the menu closes if you turned autosave off). Add one `HSlider` per bus to your options menu, attach the script and set **Bus**.

**GDScript**
```gdscript
class_name VolumeSlider
extends HSlider

## Name of the bus in the bus layout.
@export var bus: StringName = &"Master"

func _ready() -> void:
	min_value = 0.0
	max_value = 1.0
	step = 0.01
	value = AudioBusSettingsServer.get_bus_volume_linear(bus)  # before connecting: no signal
	value_changed.connect(_on_value_changed)
	drag_ended.connect(_on_drag_ended)
	AudioBusSettingsServer.bus_volume_changed.connect(_on_bus_volume_changed)

func _on_value_changed(new_value: float) -> void:
	AudioBusSettingsServer.set_bus_volume_linear(bus, new_value)

func _on_drag_ended(_value_changed: bool) -> void:
	AudioBusSettingsServer.save()

func _on_bus_volume_changed(bus_name: StringName, volume_db: float) -> void:
	# Another slider, a reset or a loaded file changed the volume.
	if bus_name == bus:
		set_value_no_signal(db_to_linear(volume_db))  # no value_changed, no loop
```

**C#**
```csharp
using Godot;

[GlobalClass]
public partial class VolumeSlider : HSlider
{
    /// <summary>Name of the bus in the bus layout.</summary>
    [Export] public StringName Bus { get; set; } = "Master";

    public override void _Ready()
    {
        MinValue = 0.0;
        MaxValue = 1.0;
        Step = 0.01;
        Value = AudioBusSettingsServer.GetBusVolumeLinear(Bus); // before connecting: no signal
        ValueChanged += OnValueChanged;
        DragEnded += OnDragEnded;
        AudioBusSettingsServer.Singleton.BusVolumeChanged += OnBusVolumeChanged;
    }

    private void OnValueChanged(double value)
    {
        AudioBusSettingsServer.SetBusVolumeLinear(Bus, (float)value);
    }

    private void OnDragEnded(bool valueChanged)
    {
        AudioBusSettingsServer.Singleton.Save();
    }

    private void OnBusVolumeChanged(StringName busName, double volumeDb)
    {
        // Another slider, a reset or a loaded file changed the volume.
        if (busName == Bus)
        {
            SetValueNoSignal(Mathf.DbToLinear(volumeDb)); // no ValueChanged, no loop
        }
    }
}
```

**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(VolumeSlider);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/h_slider.hpp>
#include <godot_cpp/core/class_db.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class VolumeSlider : public HSlider {
	GDCLASS(VolumeSlider, HSlider)

	StringName bus = "Master"; // Name of the bus in the bus layout.
	Object *buses = nullptr;

protected:
	static void _bind_methods() {
		ClassDB::bind_method(D_METHOD("set_bus", "bus"), &VolumeSlider::set_bus);
		ClassDB::bind_method(D_METHOD("get_bus"), &VolumeSlider::get_bus);
		ADD_PROPERTY(PropertyInfo(Variant::STRING_NAME, "bus"), "set_bus", "get_bus");
	}

public:
	void set_bus(const StringName &p_bus) { bus = p_bus; }
	StringName get_bus() const { return bus; }

	void _ready() override {
		buses = Engine::get_singleton()->get_singleton("AudioBusSettingsServer");
		set_min(0.0);
		set_max(1.0);
		set_step(0.01);
		set_value(buses->call("get_bus_volume_linear", bus)); // before connecting: no signal
		connect("value_changed", callable_mp(this, &VolumeSlider::on_value_changed));
		connect("drag_ended", callable_mp(this, &VolumeSlider::on_drag_ended));
		buses->connect("bus_volume_changed", callable_mp(this, &VolumeSlider::on_bus_volume_changed));
	}

	void on_value_changed(double p_value) {
		buses->call("set_bus_volume_linear", bus, p_value);
	}

	void on_drag_ended(bool p_value_changed) {
		buses->call("save");
	}

	void on_bus_volume_changed(const StringName &p_bus_name, double p_volume_db) {
		// Another slider, a reset or a loaded file changed the volume.
		if (p_bus_name == bus) {
			set_value_no_signal(UtilityFunctions::db_to_linear(p_volume_db)); // no value_changed, no loop
		}
	}
};
```

## Audio Devices

### Overview

`AudioDeviceSettingsServer` stores the output and the input device by name; `Default` follows the system's default device. Device names come from the active audio driver (`AudioServer.get_output_device_list()`), so they only mean something on the same machine. A device that the driver doesn't list (unplugged, another machine) is replaced by `Default`; the file keeps the old name until it is saved again. Device selection works with WASAPI (Windows), PulseAudio and ALSA (Linux) and CoreAudio (macOS); on Android, iOS and the Web the system or browser picks the device and `is_device_selection_supported()` returns `false`. The input device also needs **Audio > Driver > Enable Input**.

### In the editor

`AudioDeviceSettings` is the settings resource of `AudioDeviceSettingsServer`: the output and the input device name.

![Inspector of an AudioDeviceSettings resource](images/Audio-Settings/insp-audio-device-settings.png)

### Project settings

**Project Settings > Settings > Paths > Audio Settings Path** sets the file of the devices; the extension picks the format, for example `user://settings/audio.json`. Empty means `<folder>/audio.<format>` (`user://settings/audio.ini` by default). The **Storage** entries described for the [buses](#project-settings) apply here as well.

![Project Settings, Settings > Paths filtered by "audio"](images/Audio-Settings/ps-settings-paths-audio.png)

### API

`AudioDeviceSettingsServer` is an engine singleton that starts by itself and works like the bus server. The example sets the devices where the driver supports it, reads them, then applies, saves and loads. In C#, the static class has the methods of the server; the methods of `SettingsServer` (`Apply()`, `Save()`, `Load()`) and the signals go through `Singleton`. Full API: [AudioDeviceSettingsServer](Class-AudioDeviceSettingsServer).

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

godot-cpp has no generated classes for this engine's own classes unless you regenerate `extension_api.json` with this engine (`--dump-extension-api`); the C++ examples use `Engine::get_singleton()->get_singleton()` and `call()`, which work with any godot-cpp.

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

Output of the GDScript version on a driver without device selection:

```text
Default
Default
```

### UI / Control

A script for an `OptionButton` that picks the output device. It fills itself with the devices of the driver in `_ready()`, selects the current device, sets the device and saves when the player picks an item, and follows `output_device_changed` when the device changes elsewhere (**Reset**, a loaded file, a cancelled confirmation). `select()` doesn't emit `item_selected`, so there is no loop. Where the driver can't switch the device, the button is disabled and shows only `Default`.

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

- [Settings Servers](Settings-Servers): what all settings servers share: [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [confirming a change](Settings-Servers#ask-the-player-to-keep-a-risky-change), [file paths and formats](Settings-Servers#choose-where-and-in-which-format-settings-are-stored), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- Class reference: [AudioBusSettingsServer](Class-AudioBusSettingsServer), [AudioBusListSettings](Class-AudioBusListSettings), [AudioBusSettings](Class-AudioBusSettings), [AudioDeviceSettingsServer](Class-AudioDeviceSettingsServer), [AudioDeviceSettings](Class-AudioDeviceSettings), [SettingsServer](Class-SettingsServer), [ListSettingsServer](Class-ListSettingsServer).
- [Audio Mixer](Audio-Mixer): channels with queues, fades and ducking on top of the buses.

Issues: #16, #122, #173
