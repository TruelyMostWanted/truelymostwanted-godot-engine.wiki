# Shadow Settings

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#23](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/23) [!168](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/168) [!286](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/286) [!287](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/287) and 4 more

Shadow resolution and soft shadow quality: `ShadowSettingsServer` stores the player's choice in `user://` and pushes it to the renderer and the root viewport before the main scene loads. It is one of the [settings servers](Settings-Servers).

To follow along, open the folder `shadow-settings/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/shadow-settings): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`high_shadows.tres`).

<!-- toc -->
**Contents**

1\. [The shadow project settings](#the-shadow-project-settings)<br>
2\. [Project settings](#project-settings)<br>
3\. [The settings resource](#the-settings-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [A shadow quality button](#a-shadow-quality-button)<br>
7\. [Further](#further)
<!-- /toc -->

## The shadow project settings

Your game's defaults come from **Project Settings > Rendering > Lights and Shadows**, as usual: the atlas size, depth and soft filter quality of the **Directional Shadow** for the sun, and of the **Positional Shadow** for omni and spot lights. The server only stores what the player changes.

![Project Settings, Rendering > Lights and Shadows](images/Shadow-Settings/ps-lights-and-shadows.png)

## Project settings

**Settings > General** sets the folder and format of all settings files ([details](Settings-Servers#choose-where-and-in-which-format-settings-are-stored)). **Settings > Shadow** gives this domain its own file name or format.

![Project Settings, Settings > Shadow](images/Shadow-Settings/ps-settings-shadow.png)

## The settings resource

A `ShadowSettings` holds the values of both groups. The server keeps one at runtime; the positional atlas goes to the root viewport, and a `SubViewport` gets it too when you add it to the group `shadow_settings`.

![Inspector of a ShadowSettings resource: directional soft shadow quality Soft High](images/Shadow-Settings/insp-shadow-settings.png)

## The file

After the [API example](#using-the-api) below, `user://settings/shadow.ini` holds only the values that differ from the defaults:

```ini
[root]
$type=ShadowSettings
$format_version=1
directional_shadow_atlas_size=8192
directional_soft_shadow_filter_quality=Soft High
positional_shadow_atlas_size=2048
metadata/settings_version=1
```

## Using the API

Each change reaches the renderer at once and is saved at the end of the frame; with `apply_mode = APPLY_MODE_MANUAL`, changes wait for `apply()`. Larger atlases give sharper shadows and use more VRAM; the soft filter qualities cost GPU time.

In C#, `Apply()`, `Save()` and `Load()` of the base class go through `Singleton`. The C++ examples use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var shadows := ShadowSettingsServer

	# Set: pushed to the renderer and the root viewport at once (APPLY_MODE_IMMEDIATE, the default).
	shadows.set_directional_shadow_atlas_size(8192)
	shadows.set_directional_soft_shadow_filter_quality(RenderingServer.SHADOW_QUALITY_SOFT_HIGH)
	shadows.set_positional_shadow_atlas_size(2048)

	# Get: the pending values.
	print(shadows.get_directional_shadow_atlas_size())  # 8192
	print(shadows.get_directional_soft_shadow_filter_quality())  # 4 (SHADOW_QUALITY_SOFT_HIGH)

	# In APPLY_MODE_MANUAL, changes wait for apply().
	shadows.apply()
	# Autosave writes the file at the end of the frame; save() writes it now.
	shadows.save()
	# load() reads the file into the pending values; apply() pushes them to the renderer.
	shadows.load()
	shadows.apply()
```
**C#**
```csharp
using Godot;

public partial class ShadowOptions : Node
{
    public override void _Ready()
    {
        // Set: pushed to the renderer and the root viewport at once (APPLY_MODE_IMMEDIATE, the default).
        ShadowSettingsServer.SetDirectionalShadowAtlasSize(8192);
        ShadowSettingsServer.SetDirectionalSoftShadowFilterQuality(RenderingServer.ShadowQuality.SoftHigh);
        ShadowSettingsServer.SetPositionalShadowAtlasSize(2048);

        // Get: the pending values.
        GD.Print(ShadowSettingsServer.GetDirectionalShadowAtlasSize()); // 8192
        GD.Print(ShadowSettingsServer.GetDirectionalSoftShadowFilterQuality()); // SoftHigh

        // Methods of the base class SettingsServer go through Singleton.
        // In APPLY_MODE_MANUAL, changes wait for Apply().
        ShadowSettingsServer.Singleton.Apply();
        // Autosave writes the file at the end of the frame; Save() writes it now.
        ShadowSettingsServer.Singleton.Save();
        // Load() reads the file into the pending values; Apply() pushes them to the renderer.
        ShadowSettingsServer.Singleton.Load();
        ShadowSettingsServer.Singleton.Apply();
    }
}
```
**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/classes/rendering_server.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class ShadowOptions : public Node {
	GDCLASS(ShadowOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *shadows = Engine::get_singleton()->get_singleton("ShadowSettingsServer");

		// Set: pushed to the renderer and the root viewport at once (APPLY_MODE_IMMEDIATE, the default).
		shadows->call("set_directional_shadow_atlas_size", 8192);
		shadows->call("set_directional_soft_shadow_filter_quality", RenderingServer::SHADOW_QUALITY_SOFT_HIGH);
		shadows->call("set_positional_shadow_atlas_size", 2048);

		// Get: the pending values.
		int64_t size = shadows->call("get_directional_shadow_atlas_size");
		int64_t quality = shadows->call("get_directional_soft_shadow_filter_quality");
		UtilityFunctions::print(size, " ", quality); // 8192 4

		// In APPLY_MODE_MANUAL, changes wait for apply().
		shadows->call("apply");
		// Autosave writes the file at the end of the frame; save() writes it now.
		shadows->call("save");
		// load() reads the file into the pending values; apply() pushes them to the renderer.
		shadows->call("load");
		shadows->call("apply");
	}
};
```
Output:

```text
8192
4
```

## A shadow quality button

The button sets one soft shadow quality for all lights, saves the player's pick and follows `directional_soft_shadow_filter_quality_changed`, so it stays right after a [preset](Graphics-Presets) or a reset.

1. Add an `OptionButton` to your options menu.
2. Attach the script below.

**GDScript**
```gdscript
class_name ShadowQualityButton
extends OptionButton

func _ready() -> void:
	add_item("Hard", RenderingServer.SHADOW_QUALITY_HARD)
	add_item("Very Low", RenderingServer.SHADOW_QUALITY_SOFT_VERY_LOW)
	add_item("Low", RenderingServer.SHADOW_QUALITY_SOFT_LOW)
	add_item("Medium", RenderingServer.SHADOW_QUALITY_SOFT_MEDIUM)
	add_item("High", RenderingServer.SHADOW_QUALITY_SOFT_HIGH)
	add_item("Ultra", RenderingServer.SHADOW_QUALITY_SOFT_ULTRA)
	_on_quality_changed(ShadowSettingsServer.get_directional_soft_shadow_filter_quality())
	item_selected.connect(_on_item_selected)
	ShadowSettingsServer.directional_soft_shadow_filter_quality_changed.connect(_on_quality_changed)

func _on_item_selected(index: int) -> void:
	# One choice for the sun and for omni and spot lights.
	var quality := get_item_id(index)
	ShadowSettingsServer.set_directional_soft_shadow_filter_quality(quality)
	ShadowSettingsServer.set_positional_soft_shadow_filter_quality(quality)
	ShadowSettingsServer.save()

func _on_quality_changed(quality: int) -> void:
	# Also called when a preset, a reset or a loaded file changed the quality.
	select(get_item_index(quality))  # select() doesn't emit item_selected: no loop
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class ShadowQualityButton : OptionButton
{
    public override void _Ready()
    {
        AddItem("Hard", (int)RenderingServer.ShadowQuality.Hard);
        AddItem("Very Low", (int)RenderingServer.ShadowQuality.SoftVeryLow);
        AddItem("Low", (int)RenderingServer.ShadowQuality.SoftLow);
        AddItem("Medium", (int)RenderingServer.ShadowQuality.SoftMedium);
        AddItem("High", (int)RenderingServer.ShadowQuality.SoftHigh);
        AddItem("Ultra", (int)RenderingServer.ShadowQuality.SoftUltra);
        OnQualityChanged(ShadowSettingsServer.GetDirectionalSoftShadowFilterQuality());
        ItemSelected += OnItemSelected;
        ShadowSettingsServer.Singleton.DirectionalSoftShadowFilterQualityChanged += OnQualityChanged;
    }

    private void OnItemSelected(long index)
    {
        // One choice for the sun and for omni and spot lights.
        var quality = (RenderingServer.ShadowQuality)GetItemId((int)index);
        ShadowSettingsServer.SetDirectionalSoftShadowFilterQuality(quality);
        ShadowSettingsServer.SetPositionalSoftShadowFilterQuality(quality);
        ShadowSettingsServer.Singleton.Save();
    }

    private void OnQualityChanged(RenderingServer.ShadowQuality quality)
    {
        // Also called when a preset, a reset or a loaded file changed the quality.
        Select(GetItemIndex((int)quality)); // Select() doesn't emit ItemSelected: no loop
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(ShadowQualityButton);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/option_button.hpp>
#include <godot_cpp/classes/rendering_server.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class ShadowQualityButton : public OptionButton {
	GDCLASS(ShadowQualityButton, OptionButton)

	Object *shadows = nullptr;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		shadows = Engine::get_singleton()->get_singleton("ShadowSettingsServer");
		add_item("Hard", RenderingServer::SHADOW_QUALITY_HARD);
		add_item("Very Low", RenderingServer::SHADOW_QUALITY_SOFT_VERY_LOW);
		add_item("Low", RenderingServer::SHADOW_QUALITY_SOFT_LOW);
		add_item("Medium", RenderingServer::SHADOW_QUALITY_SOFT_MEDIUM);
		add_item("High", RenderingServer::SHADOW_QUALITY_SOFT_HIGH);
		add_item("Ultra", RenderingServer::SHADOW_QUALITY_SOFT_ULTRA);
		on_quality_changed(shadows->call("get_directional_soft_shadow_filter_quality"));
		connect("item_selected", callable_mp(this, &ShadowQualityButton::on_item_selected));
		shadows->connect("directional_soft_shadow_filter_quality_changed", callable_mp(this, &ShadowQualityButton::on_quality_changed));
	}

	void on_item_selected(int64_t p_index) {
		// One choice for the sun and for omni and spot lights.
		int quality = get_item_id(p_index);
		shadows->call("set_directional_soft_shadow_filter_quality", quality);
		shadows->call("set_positional_soft_shadow_filter_quality", quality);
		shadows->call("save");
	}

	void on_quality_changed(int64_t p_quality) {
		// Also called when a preset, a reset or a loaded file changed the quality.
		select(get_item_index(p_quality)); // select() doesn't emit item_selected: no loop
	}
};
```

## Further

- [Graphics Presets](Graphics-Presets): Low, Medium, High and Ultra set these values together with quality, textures and effects.
- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- [Further viewports](Settings-Servers#viewport-target): `viewport_target` also sends the per-viewport values to a `SubViewport` or to every viewport in the [Viewport Registry](Viewport-Registry).
- Class reference: [ShadowSettingsServer](Class-ShadowSettingsServer), [ShadowSettings](Class-ShadowSettings), [SettingsServer](Class-SettingsServer).
- Renamed in [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243): the domain was called `video_shadow`. If `user://settings/shadow.ini` does not exist yet, the game reads `user://settings/video_shadow.ini` once at startup and writes it under the new name; the old file stays.

Issues: #23, #173
