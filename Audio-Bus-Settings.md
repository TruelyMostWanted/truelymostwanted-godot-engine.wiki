# Audio Bus Settings

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#16](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/16) [!94](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/94) [!157](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/157) [!187](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/187) and 1 more

The player's volume, mute and solo per audio bus, stored in `user://` and applied to `AudioServer` before the first sound plays by the `AudioBusSettingsServer` ([settings server](Settings-Servers)). For the output and input device, see [Audio Device Settings](Audio-Device-Settings).

To follow along, open the folder `audio-bus-settings/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/audio-bus-settings): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`bus_layout.tres`, `bus_rows.tres`, `night_mode_preset.tres`, `sfx_bus.tres`, `sfx_row.tres`).

<!-- toc -->
**Contents**

1\. [The bus layout](#the-bus-layout)<br>
2\. [Project settings](#project-settings)<br>
3\. [The settings resource](#the-settings-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [A volume slider](#a-volume-slider)<br>
7\. [Further](#further)
<!-- /toc -->

## The bus layout

Build your buses in the **Audio** dock as usual: buses, effects, sends and default volumes. This layout is the project's single source for the buses, and its values are what a new player hears; the settings only change volume, mute and solo of the buses it has.

![Audio dock with the buses Master, Music and Sfx; Sfx has a Reverb effect](images/Audio-Bus-Settings/audio-dock-layout.png)

Buses are matched by name, so an update that adds or reorders buses keeps the player's values. Renaming a bus loses them.

## Project settings

Open **Project Settings > Settings** with **Advanced Settings** on. Under **General**, set the folder for all settings files (`user://settings`) and the default format (INI).

![Project Settings, Settings > General](images/Audio-Bus-Settings/ps-settings-general.png)

Under **Audio Bus**, list the buses the player controls in **Player Buses**, for example `["Music", "Sfx"]`; empty means all buses, and a reverb send left out stays part of your mix. **Store Volume**, **Store Mute** and **Store Solo** pick what the player may change (solo is off by default). **File Name** and **Override Format** give the buses their own file name or format.

![Project Settings, Settings > Audio Bus](images/Audio-Bus-Settings/ps-settings-audio-bus.png)

## The settings resource

An `AudioBusSettings` holds one `AudioBusSetting` per player bus: the player's values on top of the layout. At runtime the server keeps one for you and saves it to `user://`. Saved as a `.tres` in `res://`, it becomes a **preset** that lists only the buses it changes.

Select a preset and the Inspector shows a mixer of the player buses: check a bus to list it, then set its volume and mute. This "night mode" lists only Music, at -18 dB and muted. A listed bus that is not a player bus (for example after you changed **Player Buses**) appears under "Also listed, but not a player bus" with a **Remove** button. If **Player Buses** matches no bus of the layout, the mixer says so instead of staying empty. The mixer follows changes of the project settings and the bus layout while it is open.

![Inspector of an AudioBusSettings preset with a mixer: Master, Music and Sfx, Music checked at -18 dB and muted](images/Audio-Bus-Settings/insp-audio-bus-list-mixer.png)

With **Store Solo** on, a **Solo** column appears.

![The same preset with Store Solo turned on: a Solo column next to Mute](images/Audio-Bus-Settings/insp-audio-bus-list-mixer-solo.png)

## The file

After the [API example](#using-the-api) below, `user://settings/audio_bus.ini` holds one block per player bus with the stored values. Once it exists, a default you change in a later update only reaches players who haven't saved yet.

```ini
[root]
$type=AudioBusSettings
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
volume_db=-6.0
mute=true
```
## Using the API

Set and read values in dB or linear (`1.0` is 0 dB). Each change reaches `AudioServer` at once and is saved at the end of the frame; with `apply_mode = APPLY_MODE_MANUAL`, changes wait for `apply()`, as an options menu with **Apply** and **Cancel** needs.

In C#, `Apply()`, `Save()` and `Load()` of the base class go through `Singleton`. The C++ examples use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it.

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
Output:

```text
-12.0
true
```
Apply a preset with one call. The server remembers it until a value changes, so the menu can show the preset's name, or "Custom".

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	# A preset is an AudioBusSettings saved in res://. This one lists only Music (-18 dB, muted).
	var night_mode := load("res://audio/night_mode.tres") as AudioBusSettings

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
        // A preset is an AudioBusSettings saved in res://. This one lists only Music (-18 dB, muted).
        var nightMode = GD.Load<AudioBusSettings>("res://audio/night_mode.tres");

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
		// A preset is an AudioBusSettings saved in res://. This one lists only Music (-18 dB, muted).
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
Output:

```text
-18.0
true
true
false
```
## A volume slider

The slider sets the volume while the player drags and follows `bus_volume_changed`, so it stays right after a reset, a preset or a second slider.

1. Add an `HSlider` to your options menu, one per player bus.
2. Attach the script below.
3. Set **Bus** in the Inspector, for example to `Music`.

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

Files written with the old type names `AudioBusSettingsRows` and `AudioBusSettingsRow` still load.

## Further

- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [confirming a change](Settings-Servers#ask-the-player-to-keep-a-risky-change), [other file formats](Settings-Servers#choose-where-and-in-which-format-settings-are-stored), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- Class reference: [AudioBusSettingsServer](Class-AudioBusSettingsServer), [AudioBusSettings](Class-AudioBusSettings), [AudioBusSetting](Class-AudioBusSetting), [SettingsServer](Class-SettingsServer), [RecordSettingsServer](Class-RecordSettingsServer).
- [Audio Bus Slider](Audio-Bus-Slider): `AudioBusHSlider` and `AudioBusVSlider` set the volume of one bus without script.
- [Audio Mixer](Audio-Mixer): channels with queues, fades and ducking on top of the buses.

Issues: #16, #122, #173, #184, #185
