# Video window settings

`VideoWindowSettingsServer` (domain `video_window`) is a ready-made settings domain on the base of [Settings-Servers](Settings-Servers). It is an engine singleton, started automatically. It loads `user://settings/video_window.ini` **before the display server exists**, so the main window opens with the stored mode, size, screen and V-Sync mode, without a visible jump.

| Setting | Engine target | Notes |
|---|---|---|
| `window_mode` | `DisplayServer.window_set_mode()` | confirmation |
| `window_size`, `screen`, `window_centered`, `window_position` | main window size and placement | size and screen: confirmation |
| `borderless`, `always_on_top`, `unresizable`, `transparent` | window flags | `transparent` needs `display/window/per_pixel_transparency/allowed` |
| `vsync_mode` | `DisplayServer.window_set_vsync_mode()` | |
| `content_scale_mode`, `_aspect`, `_stretch`, `_factor` | root `Window.content_scale_*` | |
| `hdr_output_requested`, `hdr_reference_luminance`, `hdr_max_luminance` | root `Window.hdr_output_requested`, HDR luminance | `-1` = automatic |
| `window_states` | further windows, by node path | restored when they enter the tree |

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Further windows](#further-windows)<br>
3\. [Behavior](#behavior)<br>
4\. [Platforms](#platforms)
<!-- /toc -->

## Quick start

Mode, size and screen go through the confirmation of the base: they are applied at once and reverted after `settings/apply/confirmation_timeout` seconds unless the game confirms them.

**GDScript**
```gdscript
func _on_apply_pressed():
	VideoWindowSettingsServer.set_window_mode(DisplayServer.WINDOW_MODE_FULLSCREEN)
	VideoWindowSettingsServer.set_window_size(Vector2i(1920, 1080))
	$KeepDialog.popup_centered() # "Keep these settings?"


func _on_keep_dialog_confirmed():
	VideoWindowSettingsServer.confirm_changes() # Saved now.


func _on_keep_dialog_canceled():
	VideoWindowSettingsServer.cancel_confirmation() # Back to the old mode and size.
```

**C#**
```csharp
private void OnApplyPressed()
{
    VideoWindowSettingsServer.SetWindowMode(DisplayServer.WindowMode.Fullscreen);
    VideoWindowSettingsServer.SetWindowSize(new Vector2I(1920, 1080));
    GetNode<ConfirmationDialog>("KeepDialog").PopupCentered();
}

private void OnKeepDialogConfirmed() => VideoWindowSettingsServer.Singleton.ConfirmChanges();

private void OnKeepDialogCanceled() => VideoWindowSettingsServer.Singleton.CancelConfirmation();
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_window_settings_server.hpp>

VideoWindowSettingsServer *video_window = VideoWindowSettingsServer::get_singleton();
video_window->set_window_mode(DisplayServer::WINDOW_MODE_FULLSCREEN);
video_window->set_window_size(Vector2i(1920, 1080));
video_window->confirm_changes();
```

V-Sync, flags, content scale and HDR are applied without a confirmation:

```gdscript
VideoWindowSettingsServer.set_vsync_mode(DisplayServer.VSYNC_ADAPTIVE)
VideoWindowSettingsServer.set_content_scale_factor(1.25) # UI scale
VideoWindowSettingsServer.set_hdr_output_requested(true)
```

## Further windows

```gdscript
func _on_inventory_window_close_requested():
	VideoWindowSettingsServer.save_window_state($InventoryWindow) # Stored under its node path.
	$InventoryWindow.hide()
```

When a window with a stored state enters the scene tree, it gets its mode, size, position and screen back. `restore_window_state(window, key)` does it on demand, call it before `add_child()` for further windows.

## Behavior

- **Order:** command line > player's file > project settings. `--fullscreen`, `--maximized`, `--windowed`, `--resolution`, `--screen`, `--position`, `--always-on-top` and `--disable-vsync` are session overrides: applied, never saved. `get_command_line_options()` lists them.
- **Missing screen:** a stored screen that no longer exists falls back to the primary screen; the window is always moved back into the usable area of its screen. The stored value stays.
- **Startup:** mode, size, V-Sync and flags go into `DisplayServer::create()`; screen and position are set before the window is shown; content scale and HDR when the root window exists (`APPLY_PHASE_SCENE`).
- **Integer scale:** with `CONTENT_SCALE_STRETCH_INTEGER` the content scale factor is rounded down to a whole number.
- **Editor:** runs from the editor pass `--position` and `--screen`, so the stored placement is overridden there. A game embedded in the editor keeps the editor's placement. Headless: values are kept by the domain and returned by `read_from_engine()`.

## Platforms

| | Windows | Linux | macOS | Android | iOS | Web |
|---|---|---|---|---|---|---|
| Mode at startup | yes | yes | yes | fullscreen | fullscreen | windowed; fullscreen needs a user gesture |
| Size, position, screen, flags | yes | yes (Wayland: no position) | yes | stored only | stored only | stored only |
| V-Sync | yes | yes | yes | yes | yes | no (browser) |
| Content scale | yes | yes | yes | yes | yes | yes |
| HDR | driver | Wayland, driver | yes | driver | yes | no |

`is_value_supported()` reports what the running platform can apply.

Classes: [VideoWindowSettingsServer](Class-VideoWindowSettingsServer), [VideoWindowSettings](Class-VideoWindowSettings), [SettingsServer](Class-SettingsServer).
Issue: #20
