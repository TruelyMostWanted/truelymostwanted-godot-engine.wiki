# Graphics Presets

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#25](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/25) [!177](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/177) [!286](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/286) [!287](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/287) and 4 more

Low, Medium, High, Ultra, your own presets and "Custom": `GraphicsPresetSettingsServer` sets the values of the four graphics domains in one call and remembers which preset the player picked. It is one of the [settings servers](Settings-Servers).

<!-- toc -->
**Contents**

1\. [The graphics domains](#the-graphics-domains)<br>
2\. [Project settings](#project-settings)<br>
3\. [The preset resource](#the-preset-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [A preset button](#a-preset-button)<br>
7\. [Further](#further)
<!-- /toc -->

## The graphics domains

A preset sets values of [Render Quality](Render-Quality-Settings), [Texture](Texture-Settings), [Shadow](Shadow-Settings) and [Render Effect Settings](Render-Effect-Settings). Each domain keeps its own file and stays usable on its own; the window and texture streaming are not part of a preset.

## Project settings

**Settings > General** sets the folder and format of all settings files ([details](Settings-Servers#choose-where-and-in-which-format-settings-are-stored)). Under **Settings > Graphics Preset**, **Presets** lists your own preset files, after the four built-in ones; turn off **Use Builtin Presets** to offer only yours. **File Name** and **Override Format** work as for every domain.

![Project Settings, Settings > Graphics Preset with one preset file listed](images/Graphics-Presets/ps-settings-graphics-preset.png)

## The preset resource

A `GraphicsPreset` has a name and one settings resource per domain; an empty domain stays as it is. Save it as a `.tres` in `res://` and list it in **Presets**. The built-in presets are Low, Medium, High and Ultra; "Cinematic" below is an example you add yourself. It changes only quality and shadows; a preset named like a built-in one replaces it.

![Inspector of a GraphicsPreset "Cinematic" with RenderQualitySettings and ShadowSettings, texture and effect empty](images/Graphics-Presets/insp-graphics-preset.png)

## The file

The domain stores only the name of the preset. After the player picks **High** in the [button](#a-preset-button) below, `user://settings/graphics_preset.ini` holds:

```ini
[root]
$type=GraphicsPresetSettings
$format_version=1
preset=High
metadata/settings_version=1
```

The values themselves are in the files of the four domains, so a player who changed one value after a preset keeps it.

## Using the API

`apply_preset()` sets the values in each domain with one apply and one save. A single change afterwards makes the current preset "Custom"; changing it back gives the preset back. Values a renderer can't use, such as TAA and SSAO on the Compatibility renderer of the Web export, are skipped and not compared. `suggest_preset()` picks one for the hardware for the first start.

In C#, `Save()`, `Load()` and `Apply()` of the base class go through `Singleton`. The C++ examples use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var presets := GraphicsPresetSettingsServer

	# The built-in presets, then the ones from settings/graphics_preset/presets.
	print(presets.get_preset_names())  # ["Low", "Medium", "High", "Ultra", "Cinematic"]

	# Sets the values of the quality, texture, shadow and effect domains in one call.
	presets.apply_preset("Cinematic")
	print(presets.get_current_preset())  # Cinematic

	# One change by hand and the values no longer match: the menu shows "Custom".
	ShadowSettingsServer.set_directional_shadow_atlas_size(4096)
	print(presets.get_current_preset())  # Custom

	# The domain stores only the name of the preset; save(), load() and apply() as usual.
	presets.save()
	presets.load()
	presets.apply()
```
**C#**
```csharp
using Godot;

public partial class PresetOptions : Node
{
    public override void _Ready()
    {
        // The built-in presets, then the ones from settings/graphics_preset/presets.
        GD.Print(string.Join(", ", GraphicsPresetSettingsServer.GetPresetNames())); // Low, Medium, High, Ultra, Cinematic

        // Sets the values of the quality, texture, shadow and effect domains in one call.
        GraphicsPresetSettingsServer.ApplyPreset("Cinematic");
        GD.Print(GraphicsPresetSettingsServer.GetCurrentPreset()); // Cinematic

        // One change by hand and the values no longer match: the menu shows "Custom".
        ShadowSettingsServer.SetDirectionalShadowAtlasSize(4096);
        GD.Print(GraphicsPresetSettingsServer.GetCurrentPreset()); // Custom

        // The domain stores only the name of the preset; Save(), Load() and Apply() as usual,
        // through Singleton like all methods of the base class SettingsServer.
        GraphicsPresetSettingsServer.Singleton.Save();
        GraphicsPresetSettingsServer.Singleton.Load();
        GraphicsPresetSettingsServer.Singleton.Apply();
    }
}
```
**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class PresetOptions : public Node {
	GDCLASS(PresetOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *presets = Engine::get_singleton()->get_singleton("GraphicsPresetSettingsServer");
		Object *shadows = Engine::get_singleton()->get_singleton("ShadowSettingsServer");

		// The built-in presets, then the ones from settings/graphics_preset/presets.
		PackedStringArray names = presets->call("get_preset_names");
		UtilityFunctions::print(names); // ["Low", "Medium", "High", "Ultra", "Cinematic"]

		// Sets the values of the quality, texture, shadow and effect domains in one call.
		presets->call("apply_preset", "Cinematic");
		UtilityFunctions::print(presets->call("get_current_preset")); // Cinematic

		// One change by hand and the values no longer match: the menu shows "Custom".
		shadows->call("set_directional_shadow_atlas_size", 4096);
		UtilityFunctions::print(presets->call("get_current_preset")); // Custom

		// The domain stores only the name of the preset; save(), load() and apply() as usual.
		presets->call("save");
		presets->call("load");
		presets->call("apply");
	}
};
```
Output:

```text
["Low", "Medium", "High", "Ultra", "Cinematic"]
Cinematic
Custom
```

## A preset button

The button lists the presets and a disabled "Custom" entry, applies the player's pick and follows `preset_changed`, so it shows "Custom" as soon as a single value changes.

1. Add an `OptionButton` to your options menu.
2. Attach the script below.

**GDScript**
```gdscript
class_name PresetButton
extends OptionButton

func _ready() -> void:
	for preset_name in GraphicsPresetSettingsServer.get_preset_names():
		add_item(preset_name)
	# "Custom" is shown, never picked.
	add_item(GraphicsPresetSettingsServer.get_custom_preset_name())
	set_item_disabled(item_count - 1, true)
	_on_preset_changed(GraphicsPresetSettingsServer.get_current_preset())
	item_selected.connect(_on_item_selected)
	GraphicsPresetSettingsServer.preset_changed.connect(_on_preset_changed)

func _on_item_selected(index: int) -> void:
	GraphicsPresetSettingsServer.apply_preset(get_item_text(index))
	GraphicsPresetSettingsServer.save()

func _on_preset_changed(preset_name: String) -> void:
	# Also called with "Custom" when the player changed a single value.
	for i in item_count:
		if get_item_text(i) == preset_name:
			select(i)  # select() doesn't emit item_selected: no loop
			return
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class PresetButton : OptionButton
{
    public override void _Ready()
    {
        foreach (string presetName in GraphicsPresetSettingsServer.GetPresetNames())
        {
            AddItem(presetName);
        }
        // "Custom" is shown, never picked.
        AddItem(GraphicsPresetSettingsServer.GetCustomPresetName());
        SetItemDisabled(ItemCount - 1, true);
        OnPresetChanged(GraphicsPresetSettingsServer.GetCurrentPreset());
        ItemSelected += OnItemSelected;
        GraphicsPresetSettingsServer.Singleton.PresetChanged += OnPresetChanged;
    }

    private void OnItemSelected(long index)
    {
        GraphicsPresetSettingsServer.ApplyPreset(GetItemText((int)index));
        GraphicsPresetSettingsServer.Singleton.Save();
    }

    private void OnPresetChanged(string presetName)
    {
        // Also called with "Custom" when the player changed a single value.
        for (int i = 0; i < ItemCount; i++)
        {
            if (GetItemText(i) == presetName)
            {
                Select(i); // Select() doesn't emit ItemSelected: no loop
                return;
            }
        }
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(PresetButton);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/option_button.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class PresetButton : public OptionButton {
	GDCLASS(PresetButton, OptionButton)

	Object *presets = nullptr;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		presets = Engine::get_singleton()->get_singleton("GraphicsPresetSettingsServer");
		PackedStringArray names = presets->call("get_preset_names");
		for (const String &preset_name : names) {
			add_item(preset_name);
		}
		// "Custom" is shown, never picked.
		add_item(presets->call("get_custom_preset_name"));
		set_item_disabled(get_item_count() - 1, true);
		on_preset_changed(presets->call("get_current_preset"));
		connect("item_selected", callable_mp(this, &PresetButton::on_item_selected));
		presets->connect("preset_changed", callable_mp(this, &PresetButton::on_preset_changed));
	}

	void on_item_selected(int64_t p_index) {
		presets->call("apply_preset", get_item_text(p_index));
		presets->call("save");
	}

	void on_preset_changed(const String &p_preset_name) {
		// Also called with "Custom" when the player changed a single value.
		for (int i = 0; i < get_item_count(); i++) {
			if (get_item_text(i) == p_preset_name) {
				select(i); // select() doesn't emit item_selected: no loop
				return;
			}
		}
	}
};
```

## Further

- The domains: [Render Quality Settings](Render-Quality-Settings), [Texture Settings](Texture-Settings), [Shadow Settings](Shadow-Settings), [Render Effect Settings](Render-Effect-Settings).
- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- Class reference: [GraphicsPresetSettingsServer](Class-GraphicsPresetSettingsServer), [GraphicsPreset](Class-GraphicsPreset), [GraphicsPresetSettings](Class-GraphicsPresetSettings), [SettingsServer](Class-SettingsServer).
- Renamed in [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243): the domain was called `video_preset`. If `user://settings/graphics_preset.ini` does not exist yet, the game reads `user://settings/video_preset.ini` once at startup and writes it under the new name; the old file stays.

Issue: #25
