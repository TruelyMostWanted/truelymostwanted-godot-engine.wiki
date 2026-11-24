# Video window settings

`VideoWindowSettingsServer` (domain `video_window`) covers the main window and the display: mode, size, position, screen, V-Sync, window flags, content scale of the root window and HDR output, plus the stored state of further windows. It applies to `DisplayServer` and the root `Window`: mode, size, V-Sync and flags go into `DisplayServer::create()`, screen and position are set before the window is shown, content scale and HDR when the root window exists (`APPLY_PHASE_SCENE`).

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Values](#values)<br>
3\. [Methods worth knowing](#methods-worth-knowing)<br>
4\. [Signals](#signals)<br>
5\. [Storage](#storage)<br>
6\. [Notes](#notes)<br>
7\. [UI binding](#ui-binding)
<!-- /toc -->

## Quick start

Mode, size and screen use the confirmation of the base: they are applied at once and reverted after `settings/apply/confirmation_timeout` seconds unless the game calls `confirm_changes()`. In C#, the methods of `SettingsServer` go through `Singleton`.

**GDScript**
```gdscript
print(VideoWindowSettingsServer.get_window_mode())                              # read
VideoWindowSettingsServer.set_window_mode(DisplayServer.WINDOW_MODE_FULLSCREEN)  # change, applied at once
VideoWindowSettingsServer.set_window_size(Vector2i(1920, 1080))
VideoWindowSettingsServer.set_vsync_mode(DisplayServer.VSYNC_ADAPTIVE)           # no confirmation needed
VideoWindowSettingsServer.confirm_changes()                                      # keep (or cancel_confirmation())
VideoWindowSettingsServer.save()                                                 # write now (autosave does it too)
```

**C#**
```csharp
GD.Print(VideoWindowSettingsServer.GetWindowMode());
VideoWindowSettingsServer.SetWindowMode(DisplayServer.WindowMode.Fullscreen);
VideoWindowSettingsServer.SetWindowSize(new Vector2I(1920, 1080));
VideoWindowSettingsServer.SetVsyncMode(DisplayServer.VSyncMode.Adaptive);
VideoWindowSettingsServer.Singleton.ConfirmChanges();
VideoWindowSettingsServer.Singleton.Save();
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_window_settings_server.hpp>
using namespace godot;

VideoWindowSettingsServer *window = VideoWindowSettingsServer::get_singleton();
window->set_window_mode(DisplayServer::WINDOW_MODE_FULLSCREEN);
window->set_window_size(Vector2i(1920, 1080));
window->set_vsync_mode(DisplayServer::VSYNC_ADAPTIVE);
window->confirm_changes();
window->save();
```

## Values

One record, `VideoWindowSettings`. Defaults come from the `display/window/*` project settings; `is_value_supported()` reports what the running platform can apply.

| Name | Type | Default | Applied to | Restart | Unsupported on |
|---|---|---|---|---|---|
| `window_mode` | `DisplayServer.WindowMode` | `0` (project setting) | `DisplayServer.window_set_mode()` | no | Android, iOS: always fullscreen; Web: fullscreen needs a user gesture |
| `window_size` | `Vector2i` | `1152x648` (project setting) | `DisplayServer.window_set_size()` | no | Android, iOS, Web: stored only |
| `window_centered` | `bool` | `true` | centers in the usable area of `screen`; `window_position` is then ignored | no | Android, iOS, Web: stored only |
| `window_position` | `Vector2i` | `(0, 0)` | `DisplayServer.window_set_position()` | no | Wayland; Android, iOS, Web: stored only |
| `screen` | `int` | `-2` (primary) | placement on a screen; a missing screen falls back to the primary | no | Android, iOS, Web: stored only |
| `vsync_mode` | `DisplayServer.VSyncMode` | `1` (enabled) | `DisplayServer.window_set_vsync_mode()` | no | Web (the browser decides) |
| `always_on_top`, `borderless`, `unresizable`, `transparent` | `bool` | `false` (project setting) | `DisplayServer` window flags; `transparent` needs `display/window/per_pixel_transparency/allowed` | no | Android, iOS, Web: stored only |
| `content_scale_mode`, `content_scale_aspect`, `content_scale_stretch` | `Window` enums | project setting | root `Window.content_scale_*` | no | - |
| `content_scale_factor` | `float`, at least 0.1 | `1.0` | `Window.content_scale_factor` (times the UI scale of [Accessibility-Settings](Accessibility-Settings)) | no | - |
| `hdr_output_requested` | `bool` | project setting | `Window.hdr_output_requested` | no | Web; Linux needs Wayland |
| `hdr_max_luminance`, `hdr_reference_luminance` | `float` nits | `-1.0` (screen value) | `DisplayServer.window_set_hdr_output_*` | no | Web |
| `window_states` | `Dictionary` | `{}` | stored mode, size, position of further windows | no | - |


## Methods worth knowing

| Method | Use |
|---|---|
| `get/set_window_mode()`, `get/set_window_size()`, `get/set_screen()`, `get/set_vsync_mode()` | main window values |
| `is/set_borderless()`, `is/set_always_on_top()`, `is/set_unresizable()`, `is/set_transparent()` | window flags |
| `get/set_content_scale_*()` | root window scaling |
| `place_main_window()` | place the main window on its stored screen and position |
| `save_window_state(window, key)`, `restore_window_state(window, key)`, `has_window_state()`, `clear_window_state()` | remember further windows |
| `get_command_line_options()` | window options passed on the command line (session overrides) |
| `apply_with_confirmation()`, `confirm_changes()`, `cancel_confirmation()` | from `SettingsServer`: keep or revert after a countdown |
| `is_value_supported(name)`, `apply()`, `revert()`, `reset_to_defaults()`, `reset_value()`, `save()` | from `SettingsServer`; in C# through `Singleton` |


## Signals

The signals of `SettingsServer`; the domain adds none.

| Signal | When it fires | Typical use |
|---|---|---|
| `value_changed(name, value)` | a pending value changed (in manual mode before it is applied) | update the control of that value |
| `applied(names)` | values were pushed to the engine, also when a canceled confirmation restores the old ones | refresh dependent UI |
| `reset()` | after `reset_to_defaults()` | reload all controls |
| `loaded()` | `load()` finished, also without a file | fill the menu at startup |
| `saved()` | `save()` wrote the file | show a "saved" hint |
| `read_from_engine_finished()` | `read_from_engine()` finished | resync the menu with the engine |
| `restart_required(names)` | a restart-flagged value differs from the one the engine started with | show a restart hint |
| `confirmation_requested(timeout_sec)`, `confirmation_finished(kept)` | `apply_with_confirmation()` started or ended | countdown dialog with keep and revert |


## Storage

| | |
|---|---|
| File | `user://settings/video_window.ini` |
| Format | one record: INI (default), JSON, XML or TOML, never CSV |
| Project defaults | `display/window/*` project settings; a resource in `settings/defaults/video_window` replaces them |

Order of precedence: command line > player's file > project settings. `--fullscreen`, `--maximized`, `--windowed`, `--resolution`, `--screen`, `--position`, `--always-on-top` and `--disable-vsync` are session overrides: applied, never saved.

<!-- storage: per-domain path pending #15 -->

Other project settings: `settings/storage/format` (INI by default), `settings/storage/autosave` (default `true`, saves at the end of the frame after a change). All settings of the base: [Settings-Servers](Settings-Servers#project-settings).

## Notes

- A stored screen that no longer exists falls back to the primary screen; the window is always moved back into the usable area. The stored value stays.
- With `CONTENT_SCALE_STRETCH_INTEGER` the content scale factor is rounded down to a whole number.
- Runs from the editor pass `--position` and `--screen`, so the stored placement is overridden there. Headless: values are kept by the domain and returned by `read_from_engine()`.
- Platforms: Windows and macOS apply everything; Linux the same (Wayland: no position); Android and iOS start fullscreen and store the rest; the Web starts windowed and stores size and position only. HDR: driver-dependent on Windows and Android, Wayland on Linux, yes on macOS and iOS, no on the Web.

## UI binding

Resolution and display menus use the setters above, with the confirmation dialog of the base class. Menus with Apply and Cancel, confirmation dialogs and option lists: [Settings-Servers](Settings-Servers#apply-modes-and-the-options-menu).

Classes: [VideoWindowSettingsServer](Class-VideoWindowSettingsServer), [VideoWindowSettings](Class-VideoWindowSettings), [SettingsServer](Class-SettingsServer).
Issue: #20
