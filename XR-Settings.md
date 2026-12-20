# XR Settings

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#30](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/30) [!182](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/182)

The player's foveation, render scale, refresh rate, performance levels and hand options for a headset, stored in `user://` and pushed to the OpenXR interface by the `XRSettingsServer` ([settings server](Settings-Servers)).

To follow along, open the folder `xr-settings/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/xr-settings): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`comfort_90hz.tres`).

<!-- toc -->
**Contents**

1\. [OpenXR](#openxr)<br>
2\. [Project settings](#project-settings)<br>
3\. [The settings resource](#the-settings-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [A foveation option](#a-foveation-option)<br>
7\. [Further](#further)
<!-- /toc -->

## OpenXR

Set up OpenXR as usual under **Project Settings > XR > OpenXR** (with **Advanced Settings** on). **Foveation Level**, **Foveation Dynamic** and **Foveation with Subsampled Images** are what a new player gets; the other defaults are those of the runtime.

![Project Settings, XR > OpenXR: Enabled, Foveation Level Off](images/XR-Settings/ps-xr-openxr.png)

The server talks to the OpenXR interface of `XRServer`. Without a headset, values are stored and saved as usual and pushed when the interface is added and each time its session begins. The server exists in builds with the OpenXR module (Windows, Linux, macOS, Android), not on iOS and the Web.

## Project settings

Under **Settings > General**, set the folder for all settings files (`user://settings`) and the default format (INI).

![Project Settings, Settings > General](images/Audio-Bus-Settings/ps-settings-general.png)

Under **Settings > XR**, **File Name** and **Override Format** give the XR settings their own file name or format.

![Project Settings, Settings > XR](images/XR-Settings/ps-settings-xr.png)

## The settings resource

An `XRSettings` holds the player's values. At runtime the server keeps one for you and saves it to `user://`. Values the runtime can't do, such as foveation on many desktop runtimes, stay stored and are listed by `get_unsupported_setting_names()` once the session runs. **Hand Tracking Enabled** is only stored: show or hide your hand models with it.

![Inspector of an XRSettings: Foveation Level Medium, Render Target Size Multiplier 1.2](images/XR-Settings/insp-xr-settings.png)

## The file

After the [API example](#using-the-api) below, `user://settings/xr.ini` holds the values that differ from the defaults.

```ini
[root]
$type=XRSettings
$format_version=1
foveation_level=Medium
render_target_size_multiplier=1.5
metadata/settings_version=1
```

## Using the API

Each change reaches the interface at once (or waits for it) and is saved at the end of the frame; with `apply_mode = APPLY_MODE_MANUAL`, changes wait for `apply()`. In C#, the enum is `XRSettings.FoveationLevelEnum`.

In C#, `Apply()`, `Save()` and `Load()` of the base class go through `Singleton`. The C++ examples are not compiled here; they use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var xr := XRSettingsServer

	# Set: pushed to the OpenXR interface at once (APPLY_MODE_IMMEDIATE, the default),
	# or stored until the interface starts if there is no headset yet.
	xr.set_foveation_level(XRSettings.FOVEATION_LEVEL_MEDIUM)
	xr.set_render_target_size_multiplier(1.5)

	# Get: the pending values.
	print(xr.get_foveation_level())  # 2 (FOVEATION_LEVEL_MEDIUM)
	print(xr.get_render_target_size_multiplier())  # 1.5
	# Without a headset, these values wait for the OpenXR interface.
	print(xr.get_deferred_setting_names())

	# In APPLY_MODE_MANUAL, changes wait for apply().
	xr.apply()
	# Autosave writes the file at the end of the frame; save() writes it now.
	xr.save()
	# load() reads the file into the pending values; apply() pushes them to the interface.
	xr.load()
	xr.apply()
```
**C#**
```csharp
using Godot;

public partial class XROptions : Node
{
    public override void _Ready()
    {
        // Set: pushed to the OpenXR interface at once (APPLY_MODE_IMMEDIATE, the default),
        // or stored until the interface starts if there is no headset yet.
        XRSettingsServer.SetFoveationLevel(XRSettings.FoveationLevelEnum.Medium);
        XRSettingsServer.SetRenderTargetSizeMultiplier(1.5f);

        // Get: the pending values.
        GD.Print(XRSettingsServer.GetFoveationLevel()); // Medium
        GD.Print(XRSettingsServer.GetRenderTargetSizeMultiplier()); // 1.5
        // Without a headset, these values wait for the OpenXR interface.
        GD.Print(XRSettingsServer.GetDeferredSettingNames());

        // Methods of the base class SettingsServer go through Singleton.
        // In APPLY_MODE_MANUAL, changes wait for Apply().
        XRSettingsServer.Singleton.Apply();
        // Autosave writes the file at the end of the frame; Save() writes it now.
        XRSettingsServer.Singleton.Save();
        // Load() reads the file into the pending values; Apply() pushes them to the interface.
        XRSettingsServer.Singleton.Load();
        XRSettingsServer.Singleton.Apply();
    }
}
```
**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class XROptions : public Node {
	GDCLASS(XROptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *xr = Engine::get_singleton()->get_singleton("XRSettingsServer");

		// Set: pushed to the OpenXR interface at once (APPLY_MODE_IMMEDIATE, the default),
		// or stored until the interface starts if there is no headset yet.
		xr->call("set_foveation_level", 2); // XRSettings::FOVEATION_LEVEL_MEDIUM
		xr->call("set_render_target_size_multiplier", 1.5);

		// Get: the pending values.
		int level = xr->call("get_foveation_level");
		double scale = xr->call("get_render_target_size_multiplier");
		UtilityFunctions::print(level, " ", scale); // 2 1.5
		// Without a headset, these values wait for the OpenXR interface.
		UtilityFunctions::print(xr->call("get_deferred_setting_names"));

		// In APPLY_MODE_MANUAL, changes wait for apply().
		xr->call("apply");
		// Autosave writes the file at the end of the frame; save() writes it now.
		xr->call("save");
		// load() reads the file into the pending values; apply() pushes them to the interface.
		xr->call("load");
		xr->call("apply");
	}
};
```
Output without a headset:

```text
2
1.5
["foveation_level"]
```

## A foveation option

The button sets the level when the player picks one and follows `foveation_level_changed`, so it stays right after a reset or a loaded file. It works without a headset: the level is stored and applied when the OpenXR interface starts.

1. Add an `OptionButton` to your options menu.
2. Attach the script below.

**GDScript**
```gdscript
class_name FoveationOption
extends OptionButton

func _ready() -> void:
	add_item("Off", XRSettings.FOVEATION_LEVEL_OFF)  # the id is the level
	add_item("Low", XRSettings.FOVEATION_LEVEL_LOW)
	add_item("Medium", XRSettings.FOVEATION_LEVEL_MEDIUM)
	add_item("High", XRSettings.FOVEATION_LEVEL_HIGH)
	select(get_item_index(XRSettingsServer.get_foveation_level()))
	item_selected.connect(_on_item_selected)
	XRSettingsServer.foveation_level_changed.connect(_on_foveation_level_changed)

func _on_item_selected(index: int) -> void:
	XRSettingsServer.set_foveation_level(get_item_id(index) as XRSettings.FoveationLevel)

func _on_foveation_level_changed(level: XRSettings.FoveationLevel) -> void:
	# A reset, a loaded file or another menu changed the level.
	select(get_item_index(level))  # select() emits no item_selected
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class FoveationOption : OptionButton
{
    public override void _Ready()
    {
        AddItem("Off", (int)XRSettings.FoveationLevelEnum.Off); // the id is the level
        AddItem("Low", (int)XRSettings.FoveationLevelEnum.Low);
        AddItem("Medium", (int)XRSettings.FoveationLevelEnum.Medium);
        AddItem("High", (int)XRSettings.FoveationLevelEnum.High);
        Select(GetItemIndex((int)XRSettingsServer.GetFoveationLevel()));
        ItemSelected += OnItemSelected;
        XRSettingsServer.Singleton.FoveationLevelChanged += OnFoveationLevelChanged;
    }

    private void OnItemSelected(long index)
    {
        XRSettingsServer.SetFoveationLevel((XRSettings.FoveationLevelEnum)GetItemId((int)index));
    }

    private void OnFoveationLevelChanged(XRSettings.FoveationLevelEnum level)
    {
        // A reset, a loaded file or another menu changed the level.
        Select(GetItemIndex((int)level)); // Select() emits no ItemSelected
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(FoveationOption);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/option_button.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class FoveationOption : public OptionButton {
	GDCLASS(FoveationOption, OptionButton)

	Object *xr = nullptr;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		xr = Engine::get_singleton()->get_singleton("XRSettingsServer");
		add_item("Off", 0); // the id is the level (XRSettings::FoveationLevel)
		add_item("Low", 1);
		add_item("Medium", 2);
		add_item("High", 3);
		select(get_item_index(xr->call("get_foveation_level")));
		connect("item_selected", callable_mp(this, &FoveationOption::on_item_selected));
		xr->connect("foveation_level_changed", callable_mp(this, &FoveationOption::on_foveation_level_changed));
	}

	void on_item_selected(int p_index) {
		xr->call("set_foveation_level", get_item_id(p_index));
	}

	void on_foveation_level_changed(int p_level) {
		// A reset, a loaded file or another menu changed the level.
		select(get_item_index(p_level)); // select() emits no item_selected
	}
};
```

## Further

- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [confirming a change](Settings-Servers#ask-the-player-to-keep-a-risky-change), [other file formats](Settings-Servers#choose-where-and-in-which-format-settings-are-stored), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- Class reference: [XRSettingsServer](Class-XRSettingsServer), [XRSettings](Class-XRSettings), [SettingsServer](Class-SettingsServer).

Issue: #30
