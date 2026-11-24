# Video window settings

Fullscreen or windowed, the resolution, the monitor and V-Sync are the first options most players look for. `VideoWindowSettingsServer` is a ready-made [settings server](Settings-Servers) for the main window and the display, including the content scale of the root window, HDR output and the position of further windows.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Switch to fullscreen with a "Keep these settings?" dialog](#switch-to-fullscreen-with-a-keep-these-settings-dialog)<br>
3\. [React when the window mode changes](#react-when-the-window-mode-changes)<br>
4\. [Offer V-Sync and the UI scale](#offer-v-sync-and-the-ui-scale)<br>
5\. [Remember where further windows were](#remember-where-further-windows-were)<br>
6\. [Ship other defaults](#ship-other-defaults)<br>
7\. [Platforms](#platforms)<br>
8\. [Limitations](#limitations)
<!-- /toc -->

## How it works

`VideoWindowSettingsServer` (domain `video_window`) is an engine singleton that starts before the window exists: the main window is created with the stored mode, size, V-Sync and flags and placed on the stored screen, so it opens without a visible jump. Content scale and HDR follow as soon as the root window exists. Mode, size and screen are **confirmed** changes: they are applied at once and reverted after 15 seconds unless the game calls `confirm_changes()`, so a mode the monitor can't show never locks the player out. Command line options such as `--fullscreen` or `--resolution` win for the session but are never saved.

Full API: [VideoWindowSettingsServer](Class-VideoWindowSettingsServer), [VideoWindowSettings](Class-VideoWindowSettings).

## Switch to fullscreen with a "Keep these settings?" dialog

Set the mode; the server starts the confirmation and emits `confirmation_requested`. Show a dialog and call `confirm_changes()` when the player keeps it. In C#, the methods of the base class go through `Singleton`.

**GDScript**
```gdscript
func _ready() -> void:
	VideoWindowSettingsServer.confirmation_requested.connect(func(_t): $KeepDialog.popup_centered())

func _on_fullscreen_toggled(on: bool) -> void:
	VideoWindowSettingsServer.set_window_mode(
			DisplayServer.WINDOW_MODE_FULLSCREEN if on else DisplayServer.WINDOW_MODE_WINDOWED)

func _on_keep_dialog_confirmed() -> void:
	VideoWindowSettingsServer.confirm_changes() # Saved now.

func _on_keep_dialog_canceled() -> void:
	VideoWindowSettingsServer.cancel_confirmation() # Back to the old mode.
```

**C#**
```csharp
public override void _Ready()
{
    VideoWindowSettingsServer.Singleton.ConfirmationRequested += _ => GetNode<ConfirmationDialog>("KeepDialog").PopupCentered();
}

private void OnFullscreenToggled(bool on) =>
    VideoWindowSettingsServer.SetWindowMode(on ? DisplayServer.WindowMode.Fullscreen : DisplayServer.WindowMode.Windowed);

private void OnKeepDialogConfirmed() => VideoWindowSettingsServer.Singleton.ConfirmChanges();
private void OnKeepDialogCanceled() => VideoWindowSettingsServer.Singleton.CancelConfirmation();
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_window_settings_server.hpp>

VideoWindowSettingsServer *window = VideoWindowSettingsServer::get_singleton();
window->connect("confirmation_requested", callable_mp(this, &VideoMenu::show_keep_dialog));
window->set_window_mode(DisplayServer::WINDOW_MODE_FULLSCREEN);
// From the dialog:
window->confirm_changes(); // or window->cancel_confirmation();
```

`set_window_size(Vector2i(1920, 1080))` and `set_screen(1)` work the same way.

## React when the window mode changes

`window_mode_changed(mode)` is emitted when a mode reached the window: after `set_window_mode()`, and again with the old mode if the player didn't confirm. Keep a checkbox in sync with it.

**GDScript**
```gdscript
func _ready() -> void:
	VideoWindowSettingsServer.window_mode_changed.connect(func(mode):
			$Fullscreen.set_pressed_no_signal(mode >= DisplayServer.WINDOW_MODE_FULLSCREEN))
```

**C#**
```csharp
VideoWindowSettingsServer.Singleton.WindowModeChanged += mode =>
    GetNode<CheckBox>("Fullscreen").SetPressedNoSignal(mode >= DisplayServer.WindowMode.Fullscreen);
```

**C++ (GDExtension)**
```cpp
VideoWindowSettingsServer::get_singleton()->connect("window_mode_changed",
		callable_mp(this, &VideoMenu::on_window_mode_changed));
```

## Offer V-Sync and the UI scale

V-Sync and the content scale are not confirmed; they apply at once.

**GDScript**
```gdscript
VideoWindowSettingsServer.set_vsync_mode(DisplayServer.VSYNC_ADAPTIVE)
VideoWindowSettingsServer.set_content_scale_factor(1.25)
```

**C#**
```csharp
VideoWindowSettingsServer.SetVsyncMode(DisplayServer.VSyncMode.Adaptive);
VideoWindowSettingsServer.SetContentScaleFactor(1.25f);
```

**C++ (GDExtension)**
```cpp
VideoWindowSettingsServer::get_singleton()->set_vsync_mode(DisplayServer::VSYNC_ADAPTIVE);
VideoWindowSettingsServer::get_singleton()->set_content_scale_factor(1.25);
```

## Remember where further windows were

An inventory or map window can get its size and position back the next time it opens: call `save_window_state()` when the player moved or resized it. It is restored when it enters the scene tree again, found by its node path.

**GDScript**
```gdscript
func _on_inventory_window_close_requested() -> void:
	VideoWindowSettingsServer.save_window_state($InventoryWindow, "")
	$InventoryWindow.hide()
```

**C#**
```csharp
private void OnInventoryWindowCloseRequested()
{
    var window = GetNode<Window>("InventoryWindow");
    VideoWindowSettingsServer.SaveWindowState(window, "");
    window.Hide();
}
```

**C++ (GDExtension)**
```cpp
VideoWindowSettingsServer::get_singleton()->save_window_state(inventory_window, String());
inventory_window->hide();
```

## Ship other defaults

The defaults are the **Display > Window** project settings. For different defaults, save a `VideoWindowSettings` resource as `.tres` and add `settings/defaults/video_window` with its path.

![Inspector of a VideoWindowSettings resource](images/Video-Window-Settings/insp-video-window-settings.png)

## Platforms

| Platform | What is applied |
|---|---|
| Windows, macOS | everything |
| Linux | everything; no window position on Wayland |
| Android, iOS | fullscreen; size, position, screen and flags are stored but not applied |
| Web | windowed; size and position are stored only |

HDR output depends on the driver on Windows and Android, needs Wayland on Linux, and is not available on the Web. `is_value_supported(name)` tells a menu what to hide.

## Limitations

- A stored screen that no longer exists falls back to the primary screen; the window is always moved back into the visible area.
- Runs from the editor pass `--position` and `--screen`, so the stored placement is not used there.

Issues: #20, #173
