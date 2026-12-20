# Engine Settings

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#26](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/26) [!151](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/151) [!153](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/153)

The player's frame rate limit, battery saver and physics interpolation, stored in `user://` and applied to `Engine` and `OS` by the `EngineSettingsServer` ([settings server](Settings-Servers)). If your game allows it, also the game speed and the physics rate.

To follow along, open the folder `engine-settings/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/engine-settings): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`capped_60_fps.tres`).

<!-- toc -->
**Contents**

1\. [The engine settings](#the-engine-settings)<br>
2\. [Project settings](#project-settings)<br>
3\. [The settings resource](#the-settings-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [A frame rate limit option](#a-frame-rate-limit-option)<br>
7\. [Further](#further)
<!-- /toc -->

## The engine settings

Set your project's values as usual. Under **Application > Run** (with **Advanced Settings** on), **Max FPS**, **Low Processor Mode** and **Low Processor Mode Sleep (µsec)** are what a new player gets.

![Project Settings, Application > Run: Max FPS, Low Processor Mode, Load Request Frame Budget Msec, Timer Nodes Use Timer Server](images/Engine-Settings/ps-application-run.png)

Under **Physics > Common**, the physics rate, the steps per frame, the jitter fix and **Physics Interpolation** are the other defaults.

![Project Settings, Physics > Common](images/Engine-Settings/ps-physics-common.png)

## Project settings

Under **Settings > General**, set the folder for all settings files (`user://settings`) and the default format (INI).

![Project Settings, Settings > General](images/Audio-Bus-Settings/ps-settings-general.png)

Under **Settings > Engine**, **Allow Simulation Values** lets players change the values that change how the game plays: time scale, physics rate, steps per frame, jitter fix and audio speed. It is off, so these stay at the project values. **File Name** and **Override Format** give the engine settings their own file name or format.

![Project Settings, Settings > Engine](images/Engine-Settings/ps-settings-engine.png)

## The settings resource

An `EngineSettings` holds the player's values. At runtime the server keeps one for you and saves it to `user://`; every value takes effect at once. Command line options such as `--max-fps` win for the session and are not saved.

![Inspector of an EngineSettings: Max FPS 60](images/Engine-Settings/insp-engine-settings.png)

## The file

After the [API example](#using-the-api) below, `user://settings/engine.ini` holds the values that differ from the defaults.

```ini
[root]
$type=EngineSettings
$format_version=1
max_fps=60
physics_interpolation=true
metadata/settings_version=1
```

## Using the API

Each change reaches the engine at once and is saved at the end of the frame; with `apply_mode = APPLY_MODE_MANUAL`, changes wait for `apply()`.

In C#, `Apply()`, `Save()` and `Load()` of the base class go through `Singleton`. The C++ examples are not compiled here; they use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var engine_settings := EngineSettingsServer

	# Set: Engine.max_fps changes at once (APPLY_MODE_IMMEDIATE, the default).
	engine_settings.set_max_fps(60)
	engine_settings.set_physics_interpolation_enabled(true)

	# Get: the pending values.
	print(engine_settings.get_max_fps())  # 60
	print(Engine.max_fps)  # 60

	# Simulation values (time scale, physics rate, ...) are locked unless
	# Settings > Engine > Allow Simulation Values is on: this setter is ignored with a warning.
	print(engine_settings.is_simulation_locked())  # true
	engine_settings.set_time_scale(0.75)
	print(engine_settings.get_time_scale())  # 1.0

	# In APPLY_MODE_MANUAL, changes wait for apply().
	engine_settings.apply()
	# Autosave writes the file at the end of the frame; save() writes it now.
	engine_settings.save()
	# load() reads the file into the pending values; apply() pushes them to the engine.
	engine_settings.load()
	engine_settings.apply()
```
**C#**
```csharp
using Godot;

public partial class EngineOptions : Node
{
    public override void _Ready()
    {
        // Set: Engine.MaxFps changes at once (APPLY_MODE_IMMEDIATE, the default).
        EngineSettingsServer.SetMaxFps(60);
        EngineSettingsServer.SetPhysicsInterpolationEnabled(true);

        // Get: the pending values.
        GD.Print(EngineSettingsServer.GetMaxFps()); // 60
        GD.Print(Engine.MaxFps); // 60

        // Simulation values (time scale, physics rate, ...) are locked unless
        // Settings > Engine > Allow Simulation Values is on: this setter is ignored with a warning.
        GD.Print(EngineSettingsServer.IsSimulationLocked()); // True
        EngineSettingsServer.SetTimeScale(0.75);
        GD.Print(EngineSettingsServer.GetTimeScale()); // 1

        // Methods of the base class SettingsServer go through Singleton.
        // In APPLY_MODE_MANUAL, changes wait for Apply().
        EngineSettingsServer.Singleton.Apply();
        // Autosave writes the file at the end of the frame; Save() writes it now.
        EngineSettingsServer.Singleton.Save();
        // Load() reads the file into the pending values; Apply() pushes them to the engine.
        EngineSettingsServer.Singleton.Load();
        EngineSettingsServer.Singleton.Apply();
    }
}
```
**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class EngineOptions : public Node {
	GDCLASS(EngineOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *engine_settings = Engine::get_singleton()->get_singleton("EngineSettingsServer");

		// Set: Engine.max_fps changes at once (APPLY_MODE_IMMEDIATE, the default).
		engine_settings->call("set_max_fps", 60);
		engine_settings->call("set_physics_interpolation_enabled", true);

		// Get: the pending values.
		int max_fps = engine_settings->call("get_max_fps");
		UtilityFunctions::print(max_fps, " ", Engine::get_singleton()->get_max_fps()); // 60 60

		// Simulation values (time scale, physics rate, ...) are locked unless
		// Settings > Engine > Allow Simulation Values is on: this setter is ignored with a warning.
		bool locked = engine_settings->call("is_simulation_locked");
		engine_settings->call("set_time_scale", 0.75);
		double time_scale = engine_settings->call("get_time_scale");
		UtilityFunctions::print(locked, " ", time_scale); // true 1.0

		// In APPLY_MODE_MANUAL, changes wait for apply().
		engine_settings->call("apply");
		// Autosave writes the file at the end of the frame; save() writes it now.
		engine_settings->call("save");
		// load() reads the file into the pending values; apply() pushes them to the engine.
		engine_settings->call("load");
		engine_settings->call("apply");
	}
};
```
Output:

```text
60
60
true
WARNING: Engine settings: "time_scale" is a simulation value and stays 1.0; enable the project setting "settings/engine/allow_simulation_values" to let players change it.
1.0
```

While the simulation values are locked, `set_time_scale(0.75)` is ignored and prints this warning; `get_time_scale()` stays `1.0`.

## A frame rate limit option

The button sets the limit when the player picks one and follows `max_fps_changed`, so it stays right after a reset or a loaded file. Autosave writes the file at the end of the frame.

1. Add an `OptionButton` to your options menu.
2. Attach the script below.

**GDScript**
```gdscript
class_name MaxFpsOption
extends OptionButton

const LIMITS: Array[int] = [0, 30, 60, 120, 144]  # 0 = unlimited

func _ready() -> void:
	for fps in LIMITS:
		add_item("Unlimited" if fps == 0 else "%d FPS" % fps, fps)  # the id is the limit
	select(get_item_index(EngineSettingsServer.get_max_fps()))
	item_selected.connect(_on_item_selected)
	EngineSettingsServer.max_fps_changed.connect(_on_max_fps_changed)

func _on_item_selected(index: int) -> void:
	EngineSettingsServer.set_max_fps(get_item_id(index))

func _on_max_fps_changed(fps: int) -> void:
	# A reset, a loaded file or another menu changed the limit.
	select(get_item_index(fps))  # select() emits no item_selected
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class MaxFpsOption : OptionButton
{
    private static readonly int[] Limits = { 0, 30, 60, 120, 144 }; // 0 = unlimited

    public override void _Ready()
    {
        foreach (int fps in Limits)
        {
            AddItem(fps == 0 ? "Unlimited" : $"{fps} FPS", fps); // the id is the limit
        }
        Select(GetItemIndex(EngineSettingsServer.GetMaxFps()));
        ItemSelected += OnItemSelected;
        EngineSettingsServer.Singleton.MaxFpsChanged += OnMaxFpsChanged;
    }

    private void OnItemSelected(long index)
    {
        EngineSettingsServer.SetMaxFps(GetItemId((int)index));
    }

    private void OnMaxFpsChanged(long fps)
    {
        // A reset, a loaded file or another menu changed the limit.
        Select(GetItemIndex((int)fps)); // Select() emits no ItemSelected
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(MaxFpsOption);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/option_button.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class MaxFpsOption : public OptionButton {
	GDCLASS(MaxFpsOption, OptionButton)

	Object *engine_settings = nullptr;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		engine_settings = Engine::get_singleton()->get_singleton("EngineSettingsServer");
		const int limits[] = { 0, 30, 60, 120, 144 }; // 0 = unlimited
		for (int fps : limits) {
			add_item(fps == 0 ? String("Unlimited") : vformat("%d FPS", fps), fps); // the id is the limit
		}
		select(get_item_index(engine_settings->call("get_max_fps")));
		connect("item_selected", callable_mp(this, &MaxFpsOption::on_item_selected));
		engine_settings->connect("max_fps_changed", callable_mp(this, &MaxFpsOption::on_max_fps_changed));
	}

	void on_item_selected(int p_index) {
		engine_settings->call("set_max_fps", get_item_id(p_index));
	}

	void on_max_fps_changed(int p_fps) {
		// A reset, a loaded file or another menu changed the limit.
		select(get_item_index(p_fps)); // select() emits no item_selected
	}
};
```

## Further

- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [confirming a change](Settings-Servers#ask-the-player-to-keep-a-risky-change), [other file formats](Settings-Servers#choose-where-and-in-which-format-settings-are-stored), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- Class reference: [EngineSettingsServer](Class-EngineSettingsServer), [EngineSettings](Class-EngineSettings), [SettingsServer](Class-SettingsServer).

Issues: #26, #173
