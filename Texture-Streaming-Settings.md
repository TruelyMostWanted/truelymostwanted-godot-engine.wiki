# Texture Streaming Settings

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#22](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/22) [!166](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/166) [!286](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/286) [!287](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/287) and 4 more

Texture streaming keeps only the mip levels the camera needs in VRAM. `TextureStreamingSettingsServer` stores whether the player wants it and how much VRAM it may use, in `user://`. It is one of the [settings servers](Settings-Servers); the texture filters have their own: [Texture Settings](Texture-Settings).

To follow along, open the folder `texture-streaming-settings/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/texture-streaming-settings): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`streaming_1gb.tres`).

<!-- toc -->
**Contents**

1\. [The streaming project settings](#the-streaming-project-settings)<br>
2\. [Project settings](#project-settings)<br>
3\. [The settings resource](#the-settings-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [A texture streaming check box](#a-texture-streaming-check-box)<br>
7\. [Further](#further)
<!-- /toc -->

## The streaming project settings

Your game's defaults come from **Project Settings > Rendering > Textures > Streaming**, as usual: on or off, the memory budget and the best and worst mip level. The server only stores what the player changes.

![Project Settings filtered for "streaming": Rendering > Textures > Streaming](images/Texture-Streaming-Settings/ps-textures-streaming.png)

## Project settings

**Settings > General** sets the folder and format of all settings files ([details](Settings-Servers#choose-where-and-in-which-format-settings-are-stored)). **Settings > Texture Streaming** gives this domain its own file name or format.

![Project Settings, Settings > Texture Streaming](images/Texture-Streaming-Settings/ps-settings-texture-streaming.png)

## The settings resource

A `TextureStreamingSettings` holds five values: on or off, the budget switch, the budget in MiB and the best and worst mip level. The server keeps one at runtime.

![Inspector of a TextureStreamingSettings resource: enabled, best mip level 1](images/Texture-Streaming-Settings/insp-texture-streaming-settings.png)

## The file

After the [API example](#using-the-api) below, `user://settings/texture_streaming.ini` holds only the values that differ from the defaults:

```ini
[root]
$type=TextureStreamingSettings
$format_version=1
enabled=true
memory_budget_enabled=true
memory_budget_mb=1024
min_lod=1
metadata/settings_version=1
```

## Using the API

The budget and the mip levels apply at once. Turning streaming on or off takes effect at the next start, because the renderer sets it up only then; `get_restart_required_names()` lists it until the restart.

Streaming needs Forward+ or Mobile. On the Compatibility renderer the values are stored but not applied, and builds without the `texture_streaming` module, such as the Web export, have no server at all: get it with `Engine.get_singleton()` after `Engine.has_singleton()`. The C++ examples use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	# Builds without texture streaming (the Web export) don't have this server.
	if not Engine.has_singleton(&"TextureStreamingSettingsServer"):
		return
	var streaming := Engine.get_singleton(&"TextureStreamingSettingsServer")

	# Set: budget and mip levels apply at once, "enabled" at the next start.
	streaming.set_enabled(true)
	streaming.set_memory_budget_enabled(true)
	streaming.set_memory_budget_mb(1024)
	streaming.set_min_lod(1)

	# Get: the pending values.
	print(streaming.get_memory_budget_mb())  # 1024
	print(streaming.get_restart_required_names())  # ["enabled"]

	# In APPLY_MODE_MANUAL, changes wait for apply().
	streaming.apply()
	# Autosave writes the file at the end of the frame; save() writes it now.
	streaming.save()
	# load() reads the file into the pending values; apply() pushes them to the engine.
	streaming.load()
	streaming.apply()
```
**C#**
```csharp
using Godot;

public partial class StreamingOptions : Node
{
    public override void _Ready()
    {
        // Builds without texture streaming (the Web export) don't have this server.
        if (!Engine.HasSingleton("TextureStreamingSettingsServer"))
        {
            return;
        }
        GodotObject streaming = Engine.GetSingleton("TextureStreamingSettingsServer");

        // Set: budget and mip levels apply at once, "enabled" at the next start.
        streaming.Call("set_enabled", true);
        streaming.Call("set_memory_budget_enabled", true);
        streaming.Call("set_memory_budget_mb", 1024);
        streaming.Call("set_min_lod", 1);

        // Get: the pending values.
        GD.Print(streaming.Call("get_memory_budget_mb")); // 1024
        GD.Print(streaming.Call("get_restart_required_names")); // ["enabled"]

        // In APPLY_MODE_MANUAL, changes wait for apply().
        streaming.Call("apply");
        // Autosave writes the file at the end of the frame; save() writes it now.
        streaming.Call("save");
        // load() reads the file into the pending values; apply() pushes them to the engine.
        streaming.Call("load");
        streaming.Call("apply");
    }
}
```
**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class StreamingOptions : public Node {
	GDCLASS(StreamingOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		// Builds without texture streaming (the Web export) don't have this server.
		if (!Engine::get_singleton()->has_singleton("TextureStreamingSettingsServer")) {
			return;
		}
		Object *streaming = Engine::get_singleton()->get_singleton("TextureStreamingSettingsServer");

		// Set: budget and mip levels apply at once, "enabled" at the next start.
		streaming->call("set_enabled", true);
		streaming->call("set_memory_budget_enabled", true);
		streaming->call("set_memory_budget_mb", 1024);
		streaming->call("set_min_lod", 1);

		// Get: the pending values.
		int64_t budget = streaming->call("get_memory_budget_mb");
		PackedStringArray restart = streaming->call("get_restart_required_names");
		UtilityFunctions::print(budget, " ", restart); // 1024 ["enabled"]

		// In APPLY_MODE_MANUAL, changes wait for apply().
		streaming->call("apply");
		// Autosave writes the file at the end of the frame; save() writes it now.
		streaming->call("save");
		// load() reads the file into the pending values; apply() pushes them to the engine.
		streaming->call("load");
		streaming->call("apply");
	}
};
```
Output on Forward+:

```text
1024
["enabled"]
```

## A texture streaming check box

The check box turns streaming on or off, saves the choice and tells the player when it waits for a restart, through `restart_required`. Where streaming isn't available, it hides.

1. Add a `CheckBox` to your options menu.
2. Attach the script below.

**GDScript**
```gdscript
class_name TextureStreamingCheckBox
extends CheckBox

var _streaming: Object

func _ready() -> void:
	if Engine.has_singleton(&"TextureStreamingSettingsServer"):
		_streaming = Engine.get_singleton(&"TextureStreamingSettingsServer")
	# The Web export and the Compatibility renderer have no texture streaming.
	if _streaming == null or not _streaming.is_renderer_supported():
		hide()
		return
	text = "Texture streaming"
	set_pressed_no_signal(_streaming.is_enabled())
	toggled.connect(_on_toggled)
	_streaming.restart_required.connect(_on_restart_required)

func _on_toggled(toggled_on: bool) -> void:
	_streaming.set_enabled(toggled_on)
	_streaming.save()

func _on_restart_required(names: PackedStringArray) -> void:
	# The list of values that wait for a restart changed.
	text = "Texture streaming (after a restart)" if names.has("enabled") else "Texture streaming"
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class TextureStreamingCheckBox : CheckBox
{
    private GodotObject _streaming;

    public override void _Ready()
    {
        if (Engine.HasSingleton("TextureStreamingSettingsServer"))
        {
            _streaming = Engine.GetSingleton("TextureStreamingSettingsServer");
        }
        // The Web export and the Compatibility renderer have no texture streaming.
        if (_streaming == null || !_streaming.Call("is_renderer_supported").AsBool())
        {
            Hide();
            return;
        }
        Text = "Texture streaming";
        SetPressedNoSignal(_streaming.Call("is_enabled").AsBool());
        Toggled += OnToggled;
        _streaming.Connect(SettingsServer.SignalName.RestartRequired, Callable.From<string[]>(OnRestartRequired));
    }

    private void OnToggled(bool toggledOn)
    {
        _streaming.Call("set_enabled", toggledOn);
        _streaming.Call("save");
    }

    private void OnRestartRequired(string[] names)
    {
        // The list of values that wait for a restart changed.
        Text = System.Array.IndexOf(names, "enabled") >= 0 ? "Texture streaming (after a restart)" : "Texture streaming";
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(TextureStreamingCheckBox);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/check_box.hpp>
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class TextureStreamingCheckBox : public CheckBox {
	GDCLASS(TextureStreamingCheckBox, CheckBox)

	Object *streaming = nullptr;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		if (Engine::get_singleton()->has_singleton("TextureStreamingSettingsServer")) {
			streaming = Engine::get_singleton()->get_singleton("TextureStreamingSettingsServer");
		}
		// The Web export and the Compatibility renderer have no texture streaming.
		if (streaming == nullptr || !bool(streaming->call("is_renderer_supported"))) {
			hide();
			return;
		}
		set_text("Texture streaming");
		set_pressed_no_signal(streaming->call("is_enabled"));
		connect("toggled", callable_mp(this, &TextureStreamingCheckBox::on_toggled));
		streaming->connect("restart_required", callable_mp(this, &TextureStreamingCheckBox::on_restart_required));
	}

	void on_toggled(bool p_toggled_on) {
		streaming->call("set_enabled", p_toggled_on);
		streaming->call("save");
	}

	void on_restart_required(const PackedStringArray &p_names) {
		// The list of values that wait for a restart changed.
		set_text(p_names.has("enabled") ? "Texture streaming (after a restart)" : "Texture streaming");
	}
};
```

## Further

- [Texture Settings](Texture-Settings): anisotropic filtering, mipmap bias and the 2D texture options.
- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- Class reference: [TextureStreamingSettingsServer](Class-TextureStreamingSettingsServer), [TextureStreamingSettings](Class-TextureStreamingSettings), [SettingsServer](Class-SettingsServer).
- Renamed in [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243): the domain was called `video_texture_streaming`. If `user://settings/texture_streaming.ini` does not exist yet, the game reads `user://settings/video_texture_streaming.ini` once at startup and writes it under the new name; the old file stays.

Issues: #22, #173
