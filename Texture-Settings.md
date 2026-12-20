# Texture Settings

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#22](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/22) [!166](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/166) [!286](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/286) [!287](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/287) and 4 more

Anisotropic filtering, mipmap bias, decal and projector filters and the 2D texture options: `TextureSettingsServer` stores the player's choice in `user://` and pushes it to the root viewport before the main scene loads. It is one of the [settings servers](Settings-Servers); texture streaming has its own: [Texture Streaming Settings](Texture-Streaming-Settings).

To follow along, open the folder `texture-settings/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/texture-settings): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`pixel_art_textures.tres`).

<!-- toc -->
**Contents**

1\. [The texture project settings](#the-texture-project-settings)<br>
2\. [Project settings](#project-settings)<br>
3\. [The settings resource](#the-settings-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [An anisotropic filtering button](#an-anisotropic-filtering-button)<br>
7\. [Further](#further)
<!-- /toc -->

## The texture project settings

Your game's defaults come from **Project Settings > Rendering > Textures**, as usual: **Canvas Textures** for the 2D filter and repeat, **Default Filters** for anisotropy and mipmap bias, and the decal and light projector filters further down. **Rendering > 2D** has the pixel snapping and the SDF options. The server only stores what the player changes.

![Project Settings, Rendering > Textures](images/Texture-Settings/ps-textures.png)

## Project settings

**Settings > General** sets the folder and format of all settings files ([details](Settings-Servers#choose-where-and-in-which-format-settings-are-stored)). **Settings > Texture** gives this domain its own file name or format.

![Project Settings, Settings > Texture](images/Texture-Settings/ps-settings-texture.png)

## The settings resource

A `TextureSettings` holds the values in two groups: texture filtering for 3D and Canvas 2D. The server keeps one at runtime and pushes it to the root viewport; a `SubViewport` gets the same values when you add it to the group `texture_settings`.

![Inspector of a TextureSettings resource: anisotropic filtering 16x](images/Texture-Settings/insp-texture-settings.png)

## The file

After the [API example](#using-the-api) below, `user://settings/texture.ini` holds only the values that differ from the defaults:

```ini
[root]
$type=TextureSettings
$format_version=1
anisotropic_filtering_level=16x
texture_mipmap_bias=-0.5
canvas_item_default_texture_filter=Nearest
metadata/settings_version=1
```

## Using the API

Each change reaches the viewports at once and is saved at the end of the frame; with `apply_mode = APPLY_MODE_MANUAL`, changes wait for `apply()`. Decal and light projector filters need Forward+ or Mobile; on the Compatibility renderer they are stored but not applied, and `is_value_supported()` tells a menu what to hide.

In C#, `Apply()`, `Save()` and `Load()` of the base class go through `Singleton`. The C++ examples use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var textures := TextureSettingsServer

	# Set: pushed to the root viewport at once (APPLY_MODE_IMMEDIATE, the default).
	textures.set_anisotropic_filtering_level(Viewport.ANISOTROPY_16X)
	textures.set_texture_mipmap_bias(-0.5)
	# Pixel art: 2D textures without filtering.
	textures.set_canvas_item_default_texture_filter(Viewport.DEFAULT_CANVAS_ITEM_TEXTURE_FILTER_NEAREST)

	# Get: the pending values.
	print(textures.get_anisotropic_filtering_level())  # 4 (ANISOTROPY_16X)
	print(textures.get_texture_mipmap_bias())  # -0.5

	# In APPLY_MODE_MANUAL, changes wait for apply().
	textures.apply()
	# Autosave writes the file at the end of the frame; save() writes it now.
	textures.save()
	# load() reads the file into the pending values; apply() pushes them to the viewports.
	textures.load()
	textures.apply()
```
**C#**
```csharp
using Godot;

public partial class TextureOptions : Node
{
    public override void _Ready()
    {
        // Set: pushed to the root viewport at once (APPLY_MODE_IMMEDIATE, the default).
        TextureSettingsServer.SetAnisotropicFilteringLevel(Viewport.AnisotropicFiltering.Anisotropy16X);
        TextureSettingsServer.SetTextureMipmapBias(-0.5f);
        // Pixel art: 2D textures without filtering.
        TextureSettingsServer.SetCanvasItemDefaultTextureFilter(Viewport.DefaultCanvasItemTextureFilter.Nearest);

        // Get: the pending values.
        GD.Print(TextureSettingsServer.GetAnisotropicFilteringLevel()); // Anisotropy16X
        GD.Print(TextureSettingsServer.GetTextureMipmapBias()); // -0.5

        // Methods of the base class SettingsServer go through Singleton.
        // In APPLY_MODE_MANUAL, changes wait for Apply().
        TextureSettingsServer.Singleton.Apply();
        // Autosave writes the file at the end of the frame; Save() writes it now.
        TextureSettingsServer.Singleton.Save();
        // Load() reads the file into the pending values; Apply() pushes them to the viewports.
        TextureSettingsServer.Singleton.Load();
        TextureSettingsServer.Singleton.Apply();
    }
}
```
**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/classes/viewport.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class TextureOptions : public Node {
	GDCLASS(TextureOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *textures = Engine::get_singleton()->get_singleton("TextureSettingsServer");

		// Set: pushed to the root viewport at once (APPLY_MODE_IMMEDIATE, the default).
		textures->call("set_anisotropic_filtering_level", Viewport::ANISOTROPY_16X);
		textures->call("set_texture_mipmap_bias", -0.5);
		// Pixel art: 2D textures without filtering.
		textures->call("set_canvas_item_default_texture_filter", Viewport::DEFAULT_CANVAS_ITEM_TEXTURE_FILTER_NEAREST);

		// Get: the pending values.
		int64_t level = textures->call("get_anisotropic_filtering_level");
		double bias = textures->call("get_texture_mipmap_bias");
		UtilityFunctions::print(level, " ", bias); // 4 -0.5

		// In APPLY_MODE_MANUAL, changes wait for apply().
		textures->call("apply");
		// Autosave writes the file at the end of the frame; save() writes it now.
		textures->call("save");
		// load() reads the file into the pending values; apply() pushes them to the viewports.
		textures->call("load");
		textures->call("apply");
	}
};
```
Output:

```text
4
-0.5
```

## An anisotropic filtering button

The button sets the level, saves the player's pick and follows `anisotropic_filtering_level_changed`, so it stays right after a [preset](Graphics-Presets) or a reset.

1. Add an `OptionButton` to your options menu.
2. Attach the script below.

**GDScript**
```gdscript
class_name AnisotropyButton
extends OptionButton

func _ready() -> void:
	add_item("Off", Viewport.ANISOTROPY_DISABLED)
	add_item("2x", Viewport.ANISOTROPY_2X)
	add_item("4x", Viewport.ANISOTROPY_4X)
	add_item("8x", Viewport.ANISOTROPY_8X)
	add_item("16x", Viewport.ANISOTROPY_16X)
	_on_level_changed(TextureSettingsServer.get_anisotropic_filtering_level())
	item_selected.connect(_on_item_selected)
	TextureSettingsServer.anisotropic_filtering_level_changed.connect(_on_level_changed)

func _on_item_selected(index: int) -> void:
	TextureSettingsServer.set_anisotropic_filtering_level(get_item_id(index))
	TextureSettingsServer.save()

func _on_level_changed(level: int) -> void:
	# Also called when a preset, a reset or a loaded file changed the level.
	select(get_item_index(level))  # select() doesn't emit item_selected: no loop
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class AnisotropyButton : OptionButton
{
    public override void _Ready()
    {
        AddItem("Off", (int)Viewport.AnisotropicFiltering.Disabled);
        AddItem("2x", (int)Viewport.AnisotropicFiltering.Anisotropy2X);
        AddItem("4x", (int)Viewport.AnisotropicFiltering.Anisotropy4X);
        AddItem("8x", (int)Viewport.AnisotropicFiltering.Anisotropy8X);
        AddItem("16x", (int)Viewport.AnisotropicFiltering.Anisotropy16X);
        OnLevelChanged(TextureSettingsServer.GetAnisotropicFilteringLevel());
        ItemSelected += OnItemSelected;
        TextureSettingsServer.Singleton.AnisotropicFilteringLevelChanged += OnLevelChanged;
    }

    private void OnItemSelected(long index)
    {
        TextureSettingsServer.SetAnisotropicFilteringLevel((Viewport.AnisotropicFiltering)GetItemId((int)index));
        TextureSettingsServer.Singleton.Save();
    }

    private void OnLevelChanged(Viewport.AnisotropicFiltering level)
    {
        // Also called when a preset, a reset or a loaded file changed the level.
        Select(GetItemIndex((int)level)); // Select() doesn't emit ItemSelected: no loop
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(AnisotropyButton);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/option_button.hpp>
#include <godot_cpp/classes/viewport.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class AnisotropyButton : public OptionButton {
	GDCLASS(AnisotropyButton, OptionButton)

	Object *textures = nullptr;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		textures = Engine::get_singleton()->get_singleton("TextureSettingsServer");
		add_item("Off", Viewport::ANISOTROPY_DISABLED);
		add_item("2x", Viewport::ANISOTROPY_2X);
		add_item("4x", Viewport::ANISOTROPY_4X);
		add_item("8x", Viewport::ANISOTROPY_8X);
		add_item("16x", Viewport::ANISOTROPY_16X);
		on_level_changed(textures->call("get_anisotropic_filtering_level"));
		connect("item_selected", callable_mp(this, &AnisotropyButton::on_item_selected));
		textures->connect("anisotropic_filtering_level_changed", callable_mp(this, &AnisotropyButton::on_level_changed));
	}

	void on_item_selected(int64_t p_index) {
		textures->call("set_anisotropic_filtering_level", get_item_id(p_index));
		textures->call("save");
	}

	void on_level_changed(int64_t p_level) {
		// Also called when a preset, a reset or a loaded file changed the level.
		select(get_item_index(p_level)); // select() doesn't emit item_selected: no loop
	}
};
```

## Further

- [Texture Streaming Settings](Texture-Streaming-Settings): texture streaming and its VRAM budget.
- [Graphics Presets](Graphics-Presets): Low, Medium, High and Ultra set these values together with quality, shadows and effects.
- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- [Further viewports](Settings-Servers#viewport-target): `viewport_target` also sends the per-viewport values to a `SubViewport` or to every viewport in the [Viewport Registry](Viewport-Registry).
- Class reference: [TextureSettingsServer](Class-TextureSettingsServer), [TextureSettings](Class-TextureSettings), [SettingsServer](Class-SettingsServer).
- Renamed in [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243): the domain was called `video_texture`. If `user://settings/texture.ini` does not exist yet, the game reads `user://settings/video_texture.ini` once at startup and writes it under the new name; the old file stays.

Issues: #22, #173
