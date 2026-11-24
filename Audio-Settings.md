# Audio settings

Volume sliders, mute switches and the choice of speakers in an options menu, stored per player and applied to `AudioServer` before the first sound plays.

<!-- toc -->
**Contents**

1\. [Overview](#overview)<br>
2\. [In the editor](#in-the-editor)<br>
3\. [Project settings](#project-settings)<br>
4\. [API](#api)<br>
&emsp;4.1\. [Code example](#code-example)<br>
5\. [UI: volume slider](#ui-volume-slider)<br>
6\. [Further](#further)
<!-- /toc -->

## Overview

Every game lets the player set the volume of music, effects and voices, mute them and pick the output device. The engine keeps these values for you: two [settings servers](Settings-Servers) load them from `user://` when the game starts, push them to `AudioServer` before any `AudioStreamPlayer` can play, and save them when they change.

- `AudioBusSettingsServer` stores volume, mute and solo **per bus of your bus layout**, found by the bus name, so a game update that adds or reorders buses keeps the player's values. Its defaults are the values of the layout.
- `AudioDeviceSettingsServer` stores the output and input device. Device selection works on Windows (WASAPI), Linux and macOS; on Android, iOS and the Web the system or browser picks the device.

Bus volumes work on every platform, the Web included (the file lives in IndexedDB and is written by autosave).

## In the editor

The settings are resources. You edit them in the Inspector only to ship other defaults (see [Project settings](#project-settings)); at runtime the servers hold them for you.

![Inspector of an AudioBusSettings resource](images/Audio-Settings/insp-audio-bus-settings.png)

`AudioBusSettings` is one bus: its name in the bus layout, the volume in dB (-80 … 24), mute and solo.

![Inspector of an AudioBusListSettings resource with three buses](images/Audio-Settings/insp-audio-bus-list-settings.png)

`AudioBusListSettings` is the whole settings resource of `AudioBusSettingsServer`: one `AudioBusSettings` per bus. Click an entry to edit it.

![Inspector of an AudioDeviceSettings resource](images/Audio-Settings/insp-audio-device-settings.png)

`AudioDeviceSettings` holds the two device names; `Default` follows the system's default device.

## Project settings

All entries are under **Project Settings > Settings** (turn on **Advanced Settings**).

![Project Settings, Settings > Paths filtered by "audio"](images/Audio-Settings/ps-settings-paths-audio.png)

**Paths** sets the file of each domain; the extension picks the format. `user://settings/audio.json` stores the devices as JSON, `user://settings/audio_buses.csv` the buses as a table with one row per bus. Empty means `<folder>/audio.<format>` and `<folder>/audio_buses.<format>`.

![Project Settings, Settings > Storage](images/Audio-Settings/ps-settings-storage.png)

**Storage** sets the folder and the default format (INI) of all settings files, whether only changed values are written, and autosave at the end of the frame.

![Project Settings, Settings > Audio](images/Audio-Settings/ps-settings-audio.png)

**Audio > Create Missing Buses** adds a stored bus that your layout doesn't have (for example from an older game version) instead of skipping it with a warning.

![Project Settings, Settings > Defaults with an Audio Buses entry](images/Audio-Settings/ps-settings-defaults.png)

**Defaults > Audio Buses** ships other default volumes than the bus layout, for example a quieter music bus: save an `AudioBusListSettings` as `.tres` and add the setting `settings/defaults/audio_buses` with its path (it is not listed until you add it). **Reset** in the options menu returns to these values.

## API

`AudioBusSettingsServer` is an engine singleton that starts by itself. It holds the values (defaults, applied and pending), applies changes to `AudioServer`, loads and saves the file, and emits signals: typed ones per bus (`bus_volume_changed`, `bus_mute_changed`, `bus_solo_changed`, `bus_layout_changed`) and the generic ones of every settings server (`settings_changed`, `applied`, `loaded`, `saved`, …). Volumes are set in dB or linear (`0.0` silent, `1.0` = 0 dB). Changes are applied at once by default; with `apply_mode = APPLY_MODE_MANUAL` they wait for `apply()`. The devices work the same way through `AudioDeviceSettingsServer` (`set_output_device()`, `output_device_changed`, `is_device_selection_supported()`).

Full API: [AudioBusSettingsServer](Class-AudioBusSettingsServer), [AudioDeviceSettingsServer](Class-AudioDeviceSettingsServer), [SettingsServer](Class-SettingsServer).

### Code example

Set and read the volume and mute of two buses, apply, save, and listen to the changes.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var buses := AudioBusSettingsServer

	# Typed signals: a value reached the AudioServer.
	buses.bus_volume_changed.connect(_on_bus_volume_changed)
	buses.bus_mute_changed.connect(_on_bus_mute_changed)
	# Generic signals of every settings server.
	buses.settings_changed.connect(_on_settings_changed)
	buses.loaded.connect(_on_loaded)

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

func _on_bus_volume_changed(bus_name: StringName, volume_db: float) -> void:
	print("%s: %.1f dB" % [bus_name, volume_db])

func _on_bus_mute_changed(bus_name: StringName, muted: bool) -> void:
	print("%s muted: %s" % [bus_name, muted])

func _on_settings_changed(names: PackedStringArray) -> void:
	print("Changed: ", names)

func _on_loaded() -> void:
	print("Audio settings loaded")  # after load(), e.g. when the player switches profiles
```

**C#**

The static class has the methods of `AudioBusSettingsServer`; signals and the methods of `SettingsServer` go through `Singleton`.

```csharp
using Godot;

public partial class AudioOptions : Node
{
    public override void _Ready()
    {
        // Typed signals: a value reached the AudioServer.
        AudioBusSettingsServer.Singleton.BusVolumeChanged += OnBusVolumeChanged;
        AudioBusSettingsServer.Singleton.BusMuteChanged += OnBusMuteChanged;
        // Generic signals of every settings server.
        AudioBusSettingsServer.Singleton.SettingsChanged += OnSettingsChanged;
        AudioBusSettingsServer.Singleton.Loaded += OnLoaded;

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
    }

    private void OnBusVolumeChanged(StringName busName, double volumeDb)
    {
        GD.Print($"{busName}: {volumeDb:0.0} dB");
    }

    private void OnBusMuteChanged(StringName busName, bool muted)
    {
        GD.Print($"{busName} muted: {muted}");
    }

    private void OnSettingsChanged(string[] names)
    {
        GD.Print("Changed: ", string.Join(", ", names));
    }

    private void OnLoaded()
    {
        GD.Print("Audio settings loaded"); // after Load(), e.g. when the player switches profiles
    }
}
```

**C++ (GDExtension)**

godot-cpp has no generated classes for this engine's own classes unless you regenerate `extension_api.json` with this engine (`--dump-extension-api`); the C++ examples use `Engine::get_singleton()->get_singleton()` and `call()`, which work with any godot-cpp.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class AudioOptions : public Node {
	GDCLASS(AudioOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *buses = Engine::get_singleton()->get_singleton("AudioBusSettingsServer");

		// Typed signals: a value reached the AudioServer.
		buses->connect("bus_volume_changed", callable_mp(this, &AudioOptions::on_bus_volume_changed));
		buses->connect("bus_mute_changed", callable_mp(this, &AudioOptions::on_bus_mute_changed));
		// Generic signals of every settings server.
		buses->connect("settings_changed", callable_mp(this, &AudioOptions::on_settings_changed));
		buses->connect("loaded", callable_mp(this, &AudioOptions::on_loaded));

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
	}

	void on_bus_volume_changed(const StringName &p_bus_name, double p_volume_db) {
		UtilityFunctions::print(p_bus_name, ": ", p_volume_db, " dB");
	}

	void on_bus_mute_changed(const StringName &p_bus_name, bool p_muted) {
		UtilityFunctions::print(p_bus_name, " muted: ", p_muted);
	}

	void on_settings_changed(const PackedStringArray &p_names) {
		UtilityFunctions::print("Changed: ", p_names);
	}

	void on_loaded() {
		UtilityFunctions::print("Audio settings loaded"); // after load(), e.g. when the player switches profiles
	}
};
```

Output of the GDScript version (the signals come before the getters because each change is applied at once):

```text
Changed: ["buses"]
Music: -12.0 dB
Changed: ["buses"]
Sfx: -6.0 dB
Changed: ["buses"]
Sfx muted: true
-12.0
true
```

## UI: volume slider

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

## Further

- [Settings Servers](Settings-Servers): what all settings servers share: [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [confirming a change](Settings-Servers#ask-the-player-to-keep-a-risky-change), [file paths and formats](Settings-Servers#choose-where-and-in-which-format-settings-are-stored), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- Class reference: [AudioBusSettingsServer](Class-AudioBusSettingsServer), [AudioBusListSettings](Class-AudioBusListSettings), [AudioBusSettings](Class-AudioBusSettings), [AudioDeviceSettingsServer](Class-AudioDeviceSettingsServer), [AudioDeviceSettings](Class-AudioDeviceSettings), [SettingsServer](Class-SettingsServer), [ListSettingsServer](Class-ListSettingsServer).
- [Audio Mixer](Audio-Mixer): channels with queues, fades and ducking on top of the buses.

Issues: #16, #122, #173
