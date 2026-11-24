# Audio Settings

Players expect to turn the music down, mute the effects or switch to their headset, and to find everything the way they left it the next time they start the game. The engine handles this in two parts: the **buses** (volume, mute and, if you want, solo of the buses in your bus layout) and the **devices** (the output and the input device). Each part is a [settings server](Settings-Servers) that loads the player's values from `user://` when the game starts, pushes them to `AudioServer` before the first sound plays, and saves them when they change.

One rule makes the bus part easy to reason about: your project's `AudioBusLayout` builds the buses, and the settings only adjust them. The settings never add a bus, never remove one and never touch an effect.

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

`AudioBusSettingsServer` is the settings domain `audio_bus`. You build the buses as usual in the **Audio** dock: the buses themselves, their effects, where they send to, and their default volumes. That layout (**Audio > Buses > Default Bus Layout**) is the only source of all of this. When the game starts, the server takes the values of the layout as its defaults and puts the player's stored values on top. So the layout is what a new player hears. Keep in mind that the file holds the stored values of all player buses once the player has saved anything, so a default you change in a later update only reaches players who haven't saved bus settings yet.

![Audio dock with the buses Master, Music and Sfx; Sfx has a Reverb effect](images/Audio-Settings/audio-dock-layout.png)

Not every bus is meant for the player. A reverb send or a submix for footsteps is part of your mix and doesn't belong in an options menu. **Player buses** are the buses the player controls: you list them in `settings/audio_bus/player_buses`, and an empty list means all buses of the layout. The server keeps one entry per player bus, in the order of the layout, and leaves every other bus alone. This also holds when your game swaps the layout at runtime with `AudioServer.set_bus_layout()`: the player buses get the player's values again right away, the other buses keep the mix of the new layout.

Which values the player may change is up to you, with three checkboxes: **Store Volume** and **Store Mute** are on, **Store Solo** is off, because solo is a mixing tool that few games offer in their options menu. A value that isn't stored stays the value of the layout. It isn't written to the file, a value for it in an old file is ignored, and its setter prints a warning and does nothing. If you turn one on in a later update, players whose file doesn't have it yet simply start with the layout value.

Buses are found by name, not by index. A game update that adds or reorders buses keeps everything the player set, and a new bus starts with its layout value. Renaming a bus is the one thing to avoid: `AudioServer` has no stable bus ids, so the player's value for the old name is lost. A player bus that the file has but the layout doesn't is skipped with one warning per session and stays in the file.

The file is `user://settings/audio_bus.ini` by default. It holds one block per bus with only the stored values, here after the [API example](#api) below set Music to -12 dB and Sfx to half volume and muted:

```ini
[root]
$type=AudioBusSettingsRows
$format_version=1
metadata/settings_version=1

[root/buses/0]
bus_name=Master
volume_db=0.0
mute=false

[root/buses/1]
bus_name=Music
volume_db=-12.0
mute=false

[root/buses/2]
bus_name=Sfx
volume_db=-6.020599842071533
mute=true
```

Because it's a plain list of buses, the domain can also be stored as CSV, one line per bus and one column per stored value:

```csv
bus_name,volume_db,mute
Master,0.0,false
Music,-12.0,false
Sfx,-6.020599842071533,true
```

Bus settings work on every platform, the Web included: the file lives in IndexedDB there and is written by autosave at the end of the frame.

### In the editor

The settings resource of the server is an `AudioBusListSettings`. At runtime the server holds it for you, so you never edit that one. Save one as a `.tres` file in `res://`, though, and it becomes a **preset**: a set of values the game applies in one go, such as a "Night mode" with quiet music. A preset only lists the buses it cares about; every other bus keeps its value when the preset is applied.

When you select such a file, the Inspector shows a small mixer of your player buses instead of a plain array. Each row is one player bus of the project's layout. Its checkbox says whether the preset lists the bus: checking it adds the bus with its layout values, unchecking removes it again, and unlisted rows show the layout values greyed out. The slider sets the volume in dB, and the **Mute** checkbox sits next to it. Since bus names come from the layout, you can't type a name that doesn't exist. This night mode preset lists only Music, at -18 dB and muted:

![Inspector of an AudioBusListSettings preset with a mixer: Master, Music and Sfx, Music checked at -18 dB and muted](images/Audio-Settings/insp-audio-bus-list-mixer.png)

The mixer only shows what the project stores. With **Store Solo** turned on, a **Solo** column appears; with **Store Volume** off, the sliders disappear:

![The same preset with Store Solo turned on: a Solo column next to Mute](images/Audio-Settings/insp-audio-bus-list-mixer-solo.png)

### Project settings

All entries are under **Project Settings > Settings** (turn on **Advanced Settings**). **General** is shared by all settings servers: the folder of the files (`user://settings`), the default format (INI), whether only changed values are written, autosave, and how long a change waits for confirmation. See [Settings Servers](Settings-Servers#choose-where-and-in-which-format-settings-are-stored) for the details.

![Project Settings, Settings > General](images/Audio-Settings/ps-settings-general.png)

**Audio Bus** holds everything specific to the buses. **Player Buses** lists the buses the player controls, for example `["Music", "Sfx", "Voice"]`; leave it empty for all buses of the layout. **Store Volume**, **Store Mute** and **Store Solo** pick the values the player may change. **File Name** is the name of the file without extension (`audio_bus`); it may contain a subfolder such as `profiles/audio_bus`. **Override Format** with **Format** stores this domain in another format than the general default, for example CSV.

![Project Settings, Settings > Audio Bus](images/Audio-Settings/ps-settings-audio-bus.png)

The server reads these settings once, when it is created. It also has properties of the same names (`player_buses`, `store_volume`, `store_mute`, `store_solo`) that you can change at runtime; a change takes effect on the next load or apply.

### API

`AudioBusSettingsServer` is an engine singleton that starts by itself, so there is nothing to set up. The first example sets and reads the volume and mute of two buses, then applies, saves and loads. Volumes go in dB or linear (`0.0` is silent, `1.0` is 0 dB). By default, every change is applied to `AudioServer` at once and saved at the end of the frame; with `apply_mode = APPLY_MODE_MANUAL` changes wait for `apply()`, which suits a menu with **Apply** and **Cancel** buttons. In C#, the static class has the methods of the server itself; the methods of the base class `SettingsServer` (`Apply()`, `Save()`, `Load()`) go through `Singleton`. Full API: [AudioBusSettingsServer](Class-AudioBusSettingsServer).

The C++ examples on this page aren't compiled; godot-cpp has no generated classes for this engine's own classes unless you regenerate `extension_api.json` with this engine (`--dump-extension-api`), so they use `Engine::get_singleton()->get_singleton()` and `call()`, which work with any godot-cpp.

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

Applying a preset is one call. The server remembers the preset as long as the values still match it, so an options menu can show its name, and switch to "Custom" as soon as the player moves a slider. `matches_preset()` tells you whether the current values match any preset, which helps if you offer several. The current preset isn't saved; after a restart, use `matches_preset()` to find it again.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	# A preset is an AudioBusListSettings saved in res://. This one lists only Music (-18 dB, muted).
	var night_mode := load("res://audio/night_mode.tres") as AudioBusListSettings

	# Sets the values of the listed buses in one change; Master and Sfx keep theirs.
	AudioBusSettingsServer.apply_preset(night_mode)
	print(AudioBusSettingsServer.get_bus_volume_db(&"Music"))  # -18.0
	print(AudioBusSettingsServer.get_current_preset() == night_mode)  # true

	# One change by hand and the values no longer match: the menu shows "Custom".
	AudioBusSettingsServer.set_bus_volume_db(&"Music", -10.0)
	print(AudioBusSettingsServer.is_custom())  # true
	print(AudioBusSettingsServer.matches_preset(night_mode))  # false
```

**C#**
```csharp
using Godot;

public partial class AudioPresets : Node
{
    public override void _Ready()
    {
        // A preset is an AudioBusListSettings saved in res://. This one lists only Music (-18 dB, muted).
        var nightMode = GD.Load<AudioBusListSettings>("res://audio/night_mode.tres");

        // Sets the values of the listed buses in one change; Master and Sfx keep theirs.
        AudioBusSettingsServer.ApplyPreset(nightMode);
        GD.Print(AudioBusSettingsServer.GetBusVolumeDb("Music")); // -18
        GD.Print(AudioBusSettingsServer.GetCurrentPreset() == nightMode); // True

        // One change by hand and the values no longer match: the menu shows "Custom".
        AudioBusSettingsServer.SetBusVolumeDb("Music", -10.0f);
        GD.Print(AudioBusSettingsServer.IsCustom()); // True
        GD.Print(AudioBusSettingsServer.MatchesPreset(nightMode)); // False
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/classes/resource.hpp>
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class AudioPresets : public Node {
	GDCLASS(AudioPresets, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *buses = Engine::get_singleton()->get_singleton("AudioBusSettingsServer");
		// A preset is an AudioBusListSettings saved in res://. This one lists only Music (-18 dB, muted).
		Ref<Resource> night_mode = ResourceLoader::get_singleton()->load("res://audio/night_mode.tres");

		// Sets the values of the listed buses in one change; Master and Sfx keep theirs.
		buses->call("apply_preset", night_mode);
		double music_db = buses->call("get_bus_volume_db", StringName("Music"));
		Object *current = buses->call("get_current_preset");
		UtilityFunctions::print(music_db, " ", current == night_mode.ptr()); // -18.0 true

		// One change by hand and the values no longer match: the menu shows "Custom".
		buses->call("set_bus_volume_db", StringName("Music"), -10.0);
		bool custom = buses->call("is_custom");
		bool matches = buses->call("matches_preset", night_mode);
		UtilityFunctions::print(custom, " ", matches); // true false
	}
};
```

Output of the GDScript version:

```text
-18.0
true
true
false
```

### UI / Control

A volume slider is the one place where you need a signal. The script below is for an `HSlider` that controls one bus. It reads the current value in `_ready()`, sets the bus volume while the player drags, and follows `bus_volume_changed`, so it stays right when the volume changes somewhere else: a second slider, **Reset**, a preset or a loaded profile. It updates itself with `set_value_no_signal()`, which doesn't fire `value_changed` again, so there is no loop. Autosave writes the file anyway; the `save()` on release just writes it at once. Add one `HSlider` per player bus to your options menu, attach the script and set **Bus**. The volume must be stored (**Store Volume**, on by default), otherwise the setter only prints a warning.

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

`AudioDeviceSettingsServer` is the settings domain `audio_device`. It stores the output and the input device by name, and `Default` follows the system's default device. Device names come from the active audio driver (`AudioServer.get_output_device_list()`), so they only mean something on the same machine. When the stored device isn't there (the headset is unplugged, or the file came from another machine), the server falls back to `Default` without an error, and the file keeps the old name until it's saved again. Plug the headset back in and the next start uses it.

Not every platform lets a game pick the device. Device selection works with WASAPI (Windows), PulseAudio and ALSA (Linux) and CoreAudio (macOS). On Android, iOS and the Web the system or the browser picks the device, and `is_device_selection_supported()` returns `false`, so you can hide the option there. The input device also needs **Audio > Driver > Enable Input**.

### In the editor

The settings resource is an `AudioDeviceSettings` with the output and the input device name. The server holds it at runtime; you rarely need it in the Inspector.

![Inspector of an AudioDeviceSettings resource](images/Audio-Settings/insp-audio-device-settings.png)

### Project settings

**Project Settings > Settings > Audio Device** has the file name (`audio_device`, so `user://settings/audio_device.ini` by default) and the format override. The **General** entries described for the [buses](#project-settings) apply here as well. Device settings are a single record, so they are never stored as CSV.

![Project Settings, Settings > Audio Device](images/Audio-Settings/ps-settings-audio-device.png)

### API

`AudioDeviceSettingsServer` starts by itself and works like the bus server. The example sets the devices where the driver supports it, reads them, then applies, saves and loads. In C#, the methods of `SettingsServer` (`Apply()`, `Save()`, `Load()`) go through `Singleton` here as well. Full API: [AudioDeviceSettingsServer](Class-AudioDeviceSettingsServer).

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

Output of the GDScript version on a driver without device selection:

```text
Default
Default
```

### UI / Control

An `OptionButton` that picks the output device. It fills itself with the devices of the driver in `_ready()`, selects the current one, and sets the device and saves when the player picks an item. It also follows `output_device_changed`, for when the device changes somewhere else (**Reset**, a loaded file, a cancelled confirmation). `select()` doesn't emit `item_selected`, so there is no loop. Where the driver can't switch the device, the button is disabled and shows only `Default`.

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

Issues: #16, #122, #173, #184, #185
