# Window Settings

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#20](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/20) [!142](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/142) [!286](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/286) [!287](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/287) and 4 more

Fullscreen or windowed, the resolution, the monitor and V-Sync: `WindowSettingsServer` stores the player's choice in `user://` and opens the main window with it, before the first frame, so it never jumps. It is one of the [settings servers](Settings-Servers).

Ready-made menus for the screen, the resolution and the GPU (`gpu_index`, used from the next start): `ScreenOptionButton`, `ResolutionOptionButton` and `GPUOptionButton` in [Device Option Buttons](Device-Option-Buttons).

To follow along, open the folder `window-settings/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/window-settings): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`windowed_720p.tres`).

<!-- toc -->
**Contents**

1\. [The window project settings](#the-window-project-settings)<br>
2\. [Project settings](#project-settings)<br>
3\. [The settings resource](#the-settings-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [A window mode button](#a-window-mode-button)<br>
7\. [Further](#further)
<!-- /toc -->

## The window project settings

Your game's window starts from **Project Settings > Display > Window**, as usual: size, mode, flags, V-Sync, stretch and HDR. These are the defaults a new player gets; the server only stores what the player changes.

![Project Settings, Display > Window: size, mode and window flags](images/Window-Settings/ps-display-window.png)

## Project settings

**Settings > General** sets the folder and format of all settings files and the 15 seconds a player has to keep a new window mode ([details](Settings-Servers#choose-where-and-in-which-format-settings-are-stored)). **Settings > Window** gives this domain its own file name or format.

![Project Settings, Settings > Window](images/Window-Settings/ps-settings-window.png)

## The settings resource

A `WindowSettings` holds the window values: mode, size, screen, position, flags, V-Sync, content scale and HDR, and the size and position of further windows. The server keeps one at runtime; each property's default is the project setting above.

![Inspector of a WindowSettings resource: Fullscreen at 1920 x 1080](images/Window-Settings/insp-window-settings.png)

## The file

After the [API example](#using-the-api) below, `user://settings/window.ini` holds only the values that differ from the defaults:

```ini
[root]
$type=WindowSettings
$format_version=1
window_mode=Fullscreen
window_size=1920, 1080
vsync_mode=Adaptive
content_scale_factor=1.25
metadata/settings_version=1
```

## Using the API

Mode, size and screen are applied at once but reverted after 15 seconds unless the game calls `confirm_changes()`, so a mode the monitor can't show never locks the player out. V-Sync, content scale and HDR apply without confirmation. Command line options such as `--fullscreen` win for one run and are never saved.

On Android, iOS and the Web the window is fixed: size, position, screen and flags are stored but not applied, and `is_value_supported()` tells a menu what to hide.

In C#, `ConfirmChanges()`, `Apply()`, `Save()` and `Load()` of the base class go through `Singleton`. The C++ examples use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var window := WindowSettingsServer

	# Set: mode and size wait for confirm_changes(), V-Sync and the UI scale don't.
	window.set_window_mode(DisplayServer.WINDOW_MODE_FULLSCREEN)
	window.set_window_size(Vector2i(1920, 1080))
	window.set_vsync_mode(DisplayServer.VSYNC_ADAPTIVE)
	window.set_content_scale_factor(1.25)

	# Get: the pending values.
	print(window.get_window_mode())  # 3 (WINDOW_MODE_FULLSCREEN)
	print(window.get_window_size())  # (1920, 1080)

	# Keep mode and size; without this call they are reverted after 15 seconds.
	window.confirm_changes()
	# In APPLY_MODE_MANUAL, changes wait for apply().
	window.apply()
	# Autosave writes the file at the end of the frame; save() writes it now.
	window.save()
	# load() reads the file into the pending values; apply() pushes them to the window.
	window.load()
	window.apply()
```
**C#**
```csharp
using Godot;

public partial class WindowOptions : Node
{
    public override void _Ready()
    {
        // Set: mode and size wait for ConfirmChanges(), V-Sync and the UI scale don't.
        WindowSettingsServer.SetWindowMode(DisplayServer.WindowMode.Fullscreen);
        WindowSettingsServer.SetWindowSize(new Vector2I(1920, 1080));
        WindowSettingsServer.SetVsyncMode(DisplayServer.VSyncMode.Adaptive);
        WindowSettingsServer.SetContentScaleFactor(1.25f);

        // Get: the pending values.
        GD.Print(WindowSettingsServer.GetWindowMode()); // Fullscreen
        GD.Print(WindowSettingsServer.GetWindowSize()); // (1920, 1080)

        // Methods of the base class SettingsServer go through Singleton.
        // Keep mode and size; without this call they are reverted after 15 seconds.
        WindowSettingsServer.Singleton.ConfirmChanges();
        // In APPLY_MODE_MANUAL, changes wait for Apply().
        WindowSettingsServer.Singleton.Apply();
        // Autosave writes the file at the end of the frame; Save() writes it now.
        WindowSettingsServer.Singleton.Save();
        // Load() reads the file into the pending values; Apply() pushes them to the window.
        WindowSettingsServer.Singleton.Load();
        WindowSettingsServer.Singleton.Apply();
    }
}
```
**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/display_server.hpp>
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class WindowOptions : public Node {
	GDCLASS(WindowOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *window = Engine::get_singleton()->get_singleton("WindowSettingsServer");

		// Set: mode and size wait for confirm_changes(), V-Sync and the UI scale don't.
		window->call("set_window_mode", DisplayServer::WINDOW_MODE_FULLSCREEN);
		window->call("set_window_size", Vector2i(1920, 1080));
		window->call("set_vsync_mode", DisplayServer::VSYNC_ADAPTIVE);
		window->call("set_content_scale_factor", 1.25);

		// Get: the pending values.
		int64_t mode = window->call("get_window_mode");
		Vector2i size = window->call("get_window_size");
		UtilityFunctions::print(mode, " ", size); // 3 (1920, 1080)

		// Keep mode and size; without this call they are reverted after 15 seconds.
		window->call("confirm_changes");
		// In APPLY_MODE_MANUAL, changes wait for apply().
		window->call("apply");
		// Autosave writes the file at the end of the frame; save() writes it now.
		window->call("save");
		// load() reads the file into the pending values; apply() pushes them to the window.
		window->call("load");
		window->call("apply");
	}
};
```
Output:

```text
3
(1920, 1080)
```

## A window mode button

The button sets the mode, asks the player to keep it and follows `window_mode_changed`, so it shows the old mode again when the time runs out.

1. Add an `OptionButton` to your options menu.
2. Attach the script below.

**GDScript**
```gdscript
class_name WindowModeButton
extends OptionButton

var _dialog := ConfirmationDialog.new()

func _ready() -> void:
	add_item("Windowed", DisplayServer.WINDOW_MODE_WINDOWED)
	add_item("Maximized", DisplayServer.WINDOW_MODE_MAXIMIZED)
	add_item("Fullscreen", DisplayServer.WINDOW_MODE_FULLSCREEN)
	add_item("Exclusive Fullscreen", DisplayServer.WINDOW_MODE_EXCLUSIVE_FULLSCREEN)
	select(get_item_index(WindowSettingsServer.get_window_mode()))
	add_child(_dialog)

	item_selected.connect(_on_item_selected)
	_dialog.confirmed.connect(WindowSettingsServer.confirm_changes)
	_dialog.canceled.connect(WindowSettingsServer.cancel_confirmation)
	WindowSettingsServer.confirmation_requested.connect(_on_confirmation_requested)
	WindowSettingsServer.confirmation_finished.connect(_on_confirmation_finished)
	WindowSettingsServer.window_mode_changed.connect(_on_window_mode_changed)

func _on_item_selected(index: int) -> void:
	# Applied at once; the server waits for confirm_changes().
	WindowSettingsServer.set_window_mode(get_item_id(index))

func _on_confirmation_requested(timeout_sec: float) -> void:
	_dialog.dialog_text = "Keep this window mode? It is reverted in %d seconds." % timeout_sec
	_dialog.popup_centered()

func _on_confirmation_finished(_kept: bool) -> void:
	_dialog.hide()  # also when the time ran out

func _on_window_mode_changed(mode: int) -> void:
	# Also called with the old mode when the change is reverted.
	select(get_item_index(mode))  # select() doesn't emit item_selected: no loop
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class WindowModeButton : OptionButton
{
    private readonly ConfirmationDialog _dialog = new();

    public override void _Ready()
    {
        AddItem("Windowed", (int)DisplayServer.WindowMode.Windowed);
        AddItem("Maximized", (int)DisplayServer.WindowMode.Maximized);
        AddItem("Fullscreen", (int)DisplayServer.WindowMode.Fullscreen);
        AddItem("Exclusive Fullscreen", (int)DisplayServer.WindowMode.ExclusiveFullscreen);
        Select(GetItemIndex((int)WindowSettingsServer.GetWindowMode()));
        AddChild(_dialog);

        ItemSelected += OnItemSelected;
        _dialog.Confirmed += () => WindowSettingsServer.Singleton.ConfirmChanges();
        _dialog.Canceled += () => WindowSettingsServer.Singleton.CancelConfirmation();
        WindowSettingsServer.Singleton.ConfirmationRequested += OnConfirmationRequested;
        WindowSettingsServer.Singleton.ConfirmationFinished += OnConfirmationFinished;
        WindowSettingsServer.Singleton.WindowModeChanged += OnWindowModeChanged;
    }

    private void OnItemSelected(long index)
    {
        // Applied at once; the server waits for ConfirmChanges().
        WindowSettingsServer.SetWindowMode((DisplayServer.WindowMode)GetItemId((int)index));
    }

    private void OnConfirmationRequested(double timeoutSec)
    {
        _dialog.DialogText = $"Keep this window mode? It is reverted in {timeoutSec:0} seconds.";
        _dialog.PopupCentered();
    }

    private void OnConfirmationFinished(bool kept)
    {
        _dialog.Hide(); // also when the time ran out
    }

    private void OnWindowModeChanged(DisplayServer.WindowMode mode)
    {
        // Also called with the old mode when the change is reverted.
        Select(GetItemIndex((int)mode)); // Select() doesn't emit ItemSelected: no loop
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(WindowModeButton);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/confirmation_dialog.hpp>
#include <godot_cpp/classes/display_server.hpp>
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/option_button.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class WindowModeButton : public OptionButton {
	GDCLASS(WindowModeButton, OptionButton)

	Object *window = nullptr;
	ConfirmationDialog *dialog = nullptr;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		window = Engine::get_singleton()->get_singleton("WindowSettingsServer");
		add_item("Windowed", DisplayServer::WINDOW_MODE_WINDOWED);
		add_item("Maximized", DisplayServer::WINDOW_MODE_MAXIMIZED);
		add_item("Fullscreen", DisplayServer::WINDOW_MODE_FULLSCREEN);
		add_item("Exclusive Fullscreen", DisplayServer::WINDOW_MODE_EXCLUSIVE_FULLSCREEN);
		select(get_item_index(window->call("get_window_mode")));
		dialog = memnew(ConfirmationDialog);
		add_child(dialog);

		connect("item_selected", callable_mp(this, &WindowModeButton::on_item_selected));
		dialog->connect("confirmed", Callable(window, "confirm_changes"));
		dialog->connect("canceled", Callable(window, "cancel_confirmation"));
		window->connect("confirmation_requested", callable_mp(this, &WindowModeButton::on_confirmation_requested));
		window->connect("confirmation_finished", callable_mp(this, &WindowModeButton::on_confirmation_finished));
		window->connect("window_mode_changed", callable_mp(this, &WindowModeButton::on_window_mode_changed));
	}

	void on_item_selected(int64_t p_index) {
		// Applied at once; the server waits for confirm_changes().
		window->call("set_window_mode", get_item_id(p_index));
	}

	void on_confirmation_requested(double p_timeout_sec) {
		dialog->set_text(vformat("Keep this window mode? It is reverted in %d seconds.", int(p_timeout_sec)));
		dialog->popup_centered();
	}

	void on_confirmation_finished(bool p_kept) {
		dialog->hide(); // also when the time ran out
	}

	void on_window_mode_changed(int64_t p_mode) {
		// Also called with the old mode when the change is reverted.
		select(get_item_index(p_mode)); // select() doesn't emit item_selected: no loop
	}
};
```

## Further

- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [confirming a change](Settings-Servers#ask-the-player-to-keep-a-risky-change), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- `save_window_state()` and `restore_window_state()` keep the size and position of further windows, such as an inventory window.
- [Graphics Presets](Graphics-Presets): Low to Ultra for the other graphics domains; the window is not part of a preset.
- Class reference: [WindowSettingsServer](Class-WindowSettingsServer), [WindowSettings](Class-WindowSettings), [SettingsServer](Class-SettingsServer).
- Renamed in [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243): the domain was called `video_window`. If `user://settings/window.ini` does not exist yet, the game reads `user://settings/video_window.ini` once at startup and writes it under the new name; the old file stays.

Issues: #20, #173
