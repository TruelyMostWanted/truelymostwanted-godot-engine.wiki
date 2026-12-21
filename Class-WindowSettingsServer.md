# WindowSettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)

**Inherits:** [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for windows and display: mode, size, screen, V-Sync, content scale and HDR.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [borderless_changed(enabled: `bool`)](#borderless_changedenabled-bool)<br>
&emsp;3.2\. [content_scale_aspect_changed(aspect: `Window.ContentScaleAspect`)](#content_scale_aspect_changedaspect-windowcontentscaleaspect)<br>
&emsp;3.3\. [content_scale_factor_changed(factor: `float`)](#content_scale_factor_changedfactor-float)<br>
&emsp;3.4\. [content_scale_mode_changed(mode: `Window.ContentScaleMode`)](#content_scale_mode_changedmode-windowcontentscalemode)<br>
&emsp;3.5\. [gpu_index_changed(index: `int`)](#gpu_index_changedindex-int)<br>
&emsp;3.6\. [hdr_output_requested_changed(requested: `bool`)](#hdr_output_requested_changedrequested-bool)<br>
&emsp;3.7\. [screen_changed(screen: `int`)](#screen_changedscreen-int)<br>
&emsp;3.8\. [vsync_mode_changed(mode: `DisplayServer.VSyncMode`)](#vsync_mode_changedmode-displayservervsyncmode)<br>
&emsp;3.9\. [window_mode_changed(mode: `DisplayServer.WindowMode`)](#window_mode_changedmode-displayserverwindowmode)<br>
&emsp;3.10\. [window_size_changed(size: `Vector2i`)](#window_size_changedsize-vector2i)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [clear_window_state](#clear_window_state)<br>
&emsp;4.2\. [get_command_line_options](#get_command_line_options)<br>
&emsp;4.3\. [get_content_scale_aspect](#get_content_scale_aspect)<br>
&emsp;4.4\. [get_content_scale_factor](#get_content_scale_factor)<br>
&emsp;4.5\. [get_content_scale_mode](#get_content_scale_mode)<br>
&emsp;4.6\. [get_content_scale_stretch](#get_content_scale_stretch)<br>
&emsp;4.7\. [get_gpu_index](#get_gpu_index)<br>
&emsp;4.8\. [get_gpu_name](#get_gpu_name)<br>
&emsp;4.9\. [get_hdr_max_luminance](#get_hdr_max_luminance)<br>
&emsp;4.10\. [get_hdr_reference_luminance](#get_hdr_reference_luminance)<br>
&emsp;4.11\. [get_screen](#get_screen)<br>
&emsp;4.12\. [get_vsync_mode](#get_vsync_mode)<br>
&emsp;4.13\. [get_window_mode](#get_window_mode)<br>
&emsp;4.14\. [get_window_position](#get_window_position)<br>
&emsp;4.15\. [get_window_size](#get_window_size)<br>
&emsp;4.16\. [has_window_state](#has_window_state)<br>
&emsp;4.17\. [is_always_on_top](#is_always_on_top)<br>
&emsp;4.18\. [is_borderless](#is_borderless)<br>
&emsp;4.19\. [is_hdr_output_requested](#is_hdr_output_requested)<br>
&emsp;4.20\. [is_transparent](#is_transparent)<br>
&emsp;4.21\. [is_unresizable](#is_unresizable)<br>
&emsp;4.22\. [is_window_centered](#is_window_centered)<br>
&emsp;4.23\. [place_main_window](#place_main_window)<br>
&emsp;4.24\. [restore_window_state](#restore_window_state)<br>
&emsp;4.25\. [save_window_state](#save_window_state)<br>
&emsp;4.26\. [set_always_on_top](#set_always_on_top)<br>
&emsp;4.27\. [set_borderless](#set_borderless)<br>
&emsp;4.28\. [set_content_scale_aspect](#set_content_scale_aspect)<br>
&emsp;4.29\. [set_content_scale_factor](#set_content_scale_factor)<br>
&emsp;4.30\. [set_content_scale_mode](#set_content_scale_mode)<br>
&emsp;4.31\. [set_content_scale_stretch](#set_content_scale_stretch)<br>
&emsp;4.32\. [set_gpu_index](#set_gpu_index)<br>
&emsp;4.33\. [set_hdr_max_luminance](#set_hdr_max_luminance)<br>
&emsp;4.34\. [set_hdr_output_requested](#set_hdr_output_requested)<br>
&emsp;4.35\. [set_hdr_reference_luminance](#set_hdr_reference_luminance)<br>
&emsp;4.36\. [set_screen](#set_screen)<br>
&emsp;4.37\. [set_transparent](#set_transparent)<br>
&emsp;4.38\. [set_unresizable](#set_unresizable)<br>
&emsp;4.39\. [set_vsync_mode](#set_vsync_mode)<br>
&emsp;4.40\. [set_window_centered](#set_window_centered)<br>
&emsp;4.41\. [set_window_mode](#set_window_mode)<br>
&emsp;4.42\. [set_window_position](#set_window_position)<br>
&emsp;4.43\. [set_window_size](#set_window_size)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`WindowSettingsServer` is the settings domain `"window"`: it stores the window and display options chosen by the player, loads them when the game starts and applies them to [DisplayServer](https://docs.godotengine.org/en/stable/classes/class_displayserver.html) and the root window. The settings resource is a [WindowSettings](Class-WindowSettings). The file is `user://settings/window.ini` by default. If it does not exist yet, the file of the former domain name (`user://settings/video_window.ini`) is read once at startup and written under the new name; the old file is kept.

The domain is applied in `SettingsServer.APPLY_PHASE_PRE_DISPLAY`, before the display server exists: the main window is created with the stored mode, size, V-Sync mode and window flags, and it is placed on the stored screen before it is shown, so it opens without a visible jump. The content scale and the HDR values are applied as soon as the root window exists (`SettingsServer.APPLY_PHASE_SCENE`).

Changes of [`WindowSettings.window_mode`](Class-WindowSettings#window_mode), [`WindowSettings.window_size`](Class-WindowSettings#window_size) and [`WindowSettings.screen`](Class-WindowSettings#screen) go through the confirmation of [SettingsServer](Class-SettingsServer): in `SettingsServer.APPLY_MODE_IMMEDIATE` they are applied at once, and they are reverted after `settings/general/confirmation_timeout` seconds unless the game calls [`SettingsServer.confirm_changes()`](Class-SettingsServer#confirm_changes) (for example from a "Keep these settings?" dialog). Connect to [`SettingsServer.confirmation_requested`](Class-SettingsServer#confirmation_requestedtimeout_sec-float) to show the dialog.

The command line wins over the stored values: `--fullscreen`, `--maximized`, `--windowed`, `--resolution`, `--screen`, `--position`, `--always-on-top` and `--disable-vsync` are set as session overrides (see [`SettingsServer.set_session_override()`](Class-SettingsServer#set_session_override)): applied but never saved. A game embedded in the editor keeps the placement of the editor.

Further windows (an inventory window, a second screen) are stored by node path in [`WindowSettings.window_states`](Class-WindowSettings#window_states): call `save_window_state()` when the player moved or resized one, and the window gets its mode, size, position and screen back when it enters the scene tree again. `restore_window_state()` restores a window on demand, also before it is added to the tree (pass a key then).

Without free windows (Android, iOS, Web, headless) the size, position, screen and window flags are stored but not applied; see [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported). On the headless display server all values are kept by the domain and returned by [`SettingsServer.read_from_engine()`](Class-SettingsServer#read_from_engine).

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/window_settings_server.hpp>

WindowSettingsServer *window = WindowSettingsServer::get_singleton();
window->set_window_mode(DisplayServer::WINDOW_MODE_FULLSCREEN);
window->set_window_size(Vector2i(1920, 1080));
window->confirm_changes(); // Keep the new mode and size; saved now.
```

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [clear_window_state](#clear_window_state)(key: `String`) |
| 0.1.0 | `Dictionary` | [get_command_line_options](#get_command_line_options)() static |
| 0.1.0 | `Window.ContentScaleAspect` | [get_content_scale_aspect](#get_content_scale_aspect)() const |
| 0.1.0 | `float` | [get_content_scale_factor](#get_content_scale_factor)() const |
| 0.1.0 | `Window.ContentScaleMode` | [get_content_scale_mode](#get_content_scale_mode)() const |
| 0.1.0 | `Window.ContentScaleStretch` | [get_content_scale_stretch](#get_content_scale_stretch)() const |
| 0.3.1 | `int` | [get_gpu_index](#get_gpu_index)() const |
| 0.3.1 | `String` | [get_gpu_name](#get_gpu_name)() const |
| 0.1.0 | `float` | [get_hdr_max_luminance](#get_hdr_max_luminance)() const |
| 0.1.0 | `float` | [get_hdr_reference_luminance](#get_hdr_reference_luminance)() const |
| 0.1.0 | `int` | [get_screen](#get_screen)() const |
| 0.1.0 | `DisplayServer.VSyncMode` | [get_vsync_mode](#get_vsync_mode)() const |
| 0.1.0 | `DisplayServer.WindowMode` | [get_window_mode](#get_window_mode)() const |
| 0.1.0 | `Vector2i` | [get_window_position](#get_window_position)() const |
| 0.1.0 | `Vector2i` | [get_window_size](#get_window_size)() const |
| 0.1.0 | `bool` | [has_window_state](#has_window_state)(key: `String`) const |
| 0.1.0 | `bool` | [is_always_on_top](#is_always_on_top)() const |
| 0.1.0 | `bool` | [is_borderless](#is_borderless)() const |
| 0.1.0 | `bool` | [is_hdr_output_requested](#is_hdr_output_requested)() const |
| 0.1.0 | `bool` | [is_transparent](#is_transparent)() const |
| 0.1.0 | `bool` | [is_unresizable](#is_unresizable)() const |
| 0.1.0 | `bool` | [is_window_centered](#is_window_centered)() const |
| 0.1.0 | `void` | [place_main_window](#place_main_window)() |
| 0.1.0 | `bool` | [restore_window_state](#restore_window_state)(window: `Window`, key: `String` = `""`) |
| 0.1.0 | `void` | [save_window_state](#save_window_state)(window: `Window`, key: `String` = `""`) |
| 0.1.0 | `void` | [set_always_on_top](#set_always_on_top)(always_on_top: `bool`) |
| 0.1.0 | `void` | [set_borderless](#set_borderless)(borderless: `bool`) |
| 0.1.0 | `void` | [set_content_scale_aspect](#set_content_scale_aspect)(aspect: `Window.ContentScaleAspect`) |
| 0.1.0 | `void` | [set_content_scale_factor](#set_content_scale_factor)(factor: `float`) |
| 0.1.0 | `void` | [set_content_scale_mode](#set_content_scale_mode)(mode: `Window.ContentScaleMode`) |
| 0.1.0 | `void` | [set_content_scale_stretch](#set_content_scale_stretch)(stretch: `Window.ContentScaleStretch`) |
| 0.3.1 | `void` | [set_gpu_index](#set_gpu_index)(index: `int`) |
| 0.1.0 | `void` | [set_hdr_max_luminance](#set_hdr_max_luminance)(luminance: `float`) |
| 0.1.0 | `void` | [set_hdr_output_requested](#set_hdr_output_requested)(requested: `bool`) |
| 0.1.0 | `void` | [set_hdr_reference_luminance](#set_hdr_reference_luminance)(luminance: `float`) |
| 0.1.0 | `void` | [set_screen](#set_screen)(screen: `int`) |
| 0.1.0 | `void` | [set_transparent](#set_transparent)(transparent: `bool`) |
| 0.1.0 | `void` | [set_unresizable](#set_unresizable)(unresizable: `bool`) |
| 0.1.0 | `void` | [set_vsync_mode](#set_vsync_mode)(mode: `DisplayServer.VSyncMode`) |
| 0.1.0 | `void` | [set_window_centered](#set_window_centered)(centered: `bool`) |
| 0.1.0 | `void` | [set_window_mode](#set_window_mode)(mode: `DisplayServer.WindowMode`) |
| 0.1.0 | `void` | [set_window_position](#set_window_position)(position: `Vector2i`) |
| 0.1.0 | `void` | [set_window_size](#set_window_size)(size: `Vector2i`) |

## Signals

### borderless_changed(enabled: `bool`)

Emitted once when a changed [`WindowSettings.borderless`](Class-WindowSettings#borderless) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### content_scale_aspect_changed(aspect: `Window.ContentScaleAspect`)

Emitted once when a changed [`WindowSettings.content_scale_aspect`](Class-WindowSettings#content_scale_aspect) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### content_scale_factor_changed(factor: `float`)

Emitted once when a changed [`WindowSettings.content_scale_factor`](Class-WindowSettings#content_scale_factor) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it for UI that is not under the root window.

### content_scale_mode_changed(mode: `Window.ContentScaleMode`)

Emitted once when a changed [`WindowSettings.content_scale_mode`](Class-WindowSettings#content_scale_mode) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### gpu_index_changed(index: `int`)
Emitted when [`WindowSettings.gpu_index`](Class-WindowSettings#gpu_index) was applied. It takes effect on the next start.

### hdr_output_requested_changed(requested: `bool`)

Emitted once when a changed [`WindowSettings.hdr_output_requested`](Class-WindowSettings#hdr_output_requested) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### screen_changed(screen: `int`)

Emitted once when a changed [`WindowSettings.screen`](Class-WindowSettings#screen) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### vsync_mode_changed(mode: `DisplayServer.VSyncMode`)

Emitted once when a changed [`WindowSettings.vsync_mode`](Class-WindowSettings#vsync_mode) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### window_mode_changed(mode: `DisplayServer.WindowMode`)

Emitted once when a changed [`WindowSettings.window_mode`](Class-WindowSettings#window_mode) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it to update the options menu or the mouse mode. A mode that needs a confirmation fires when it is applied and again with the old mode if the confirmation is canceled.

### window_size_changed(size: `Vector2i`)

Emitted once when a changed [`WindowSettings.window_size`](Class-WindowSettings#window_size) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

## Method Descriptions

### clear_window_state
`void` **clear_window_state**(key: `String`)

Removes the stored state of the window with this key (its node path or the key passed to `save_window_state()`).

### get_command_line_options
`Dictionary` **get_command_line_options**() static

Returns the window options passed on the command line, which the engine consumes before scripts run. Possible keys: `window_mode`, `window_size`, `screen`, `window_position`, `always_on_top`, `vsync_mode` and `embedded` (the game runs embedded in the editor). Only the options that were given are present.

### get_content_scale_aspect
`Window.ContentScaleAspect` **get_content_scale_aspect**() const

Returns the pending value of [`WindowSettings.content_scale_aspect`](Class-WindowSettings#content_scale_aspect). See `set_content_scale_aspect()`.

### get_content_scale_factor
`float` **get_content_scale_factor**() const

Returns the pending value of [`WindowSettings.content_scale_factor`](Class-WindowSettings#content_scale_factor). See `set_content_scale_factor()`.

### get_content_scale_mode
`Window.ContentScaleMode` **get_content_scale_mode**() const

Returns the pending value of [`WindowSettings.content_scale_mode`](Class-WindowSettings#content_scale_mode). See `set_content_scale_mode()`.

### get_content_scale_stretch
`Window.ContentScaleStretch` **get_content_scale_stretch**() const

Returns the pending value of [`WindowSettings.content_scale_stretch`](Class-WindowSettings#content_scale_stretch). See `set_content_scale_stretch()`.

### get_gpu_index
`int` **get_gpu_index**() const

Returns the pending value of [`WindowSettings.gpu_index`](Class-WindowSettings#gpu_index). See `set_gpu_index()`.

### get_gpu_name
`String` **get_gpu_name**() const

Returns the pending value of [`WindowSettings.gpu_name`](Class-WindowSettings#gpu_name), the adapter name stored by `set_gpu_index()`.

### get_hdr_max_luminance
`float` **get_hdr_max_luminance**() const

Returns the pending value of [`WindowSettings.hdr_max_luminance`](Class-WindowSettings#hdr_max_luminance). See `set_hdr_max_luminance()`.

### get_hdr_reference_luminance
`float` **get_hdr_reference_luminance**() const

Returns the pending value of [`WindowSettings.hdr_reference_luminance`](Class-WindowSettings#hdr_reference_luminance). See `set_hdr_reference_luminance()`.

### get_screen
`int` **get_screen**() const

Returns the pending value of [`WindowSettings.screen`](Class-WindowSettings#screen). See `set_screen()`.

### get_vsync_mode
`DisplayServer.VSyncMode` **get_vsync_mode**() const

Returns the pending value of [`WindowSettings.vsync_mode`](Class-WindowSettings#vsync_mode). See `set_vsync_mode()`.

### get_window_mode
`DisplayServer.WindowMode` **get_window_mode**() const

Returns the pending value of [`WindowSettings.window_mode`](Class-WindowSettings#window_mode). See `set_window_mode()`.

### get_window_position
`Vector2i` **get_window_position**() const

Returns the pending value of [`WindowSettings.window_position`](Class-WindowSettings#window_position). See `set_window_position()`.

### get_window_size
`Vector2i` **get_window_size**() const

Returns the pending value of [`WindowSettings.window_size`](Class-WindowSettings#window_size). See `set_window_size()`.

### has_window_state
`bool` **has_window_state**(key: `String`) const

Returns `true` if a state is stored for this key (a node path or the key passed to `save_window_state()`).

### is_always_on_top
`bool` **is_always_on_top**() const

Returns the pending value of [`WindowSettings.always_on_top`](Class-WindowSettings#always_on_top). See `set_always_on_top()`.

### is_borderless
`bool` **is_borderless**() const

Returns the pending value of [`WindowSettings.borderless`](Class-WindowSettings#borderless). See `set_borderless()`.

### is_hdr_output_requested
`bool` **is_hdr_output_requested**() const

Returns the pending value of [`WindowSettings.hdr_output_requested`](Class-WindowSettings#hdr_output_requested). See `set_hdr_output_requested()`.

### is_transparent
`bool` **is_transparent**() const

Returns the pending value of [`WindowSettings.transparent`](Class-WindowSettings#transparent). See `set_transparent()`.

### is_unresizable
`bool` **is_unresizable**() const

Returns the pending value of [`WindowSettings.unresizable`](Class-WindowSettings#unresizable). See `set_unresizable()`.

### is_window_centered
`bool` **is_window_centered**() const

Returns the pending value of [`WindowSettings.window_centered`](Class-WindowSettings#window_centered). See `set_window_centered()`.

### place_main_window
`void` **place_main_window**()

Places the main window on [`WindowSettings.screen`](Class-WindowSettings#screen) (or on the primary screen if it does not exist) and, in windowed mode, at [`WindowSettings.window_position`](Class-WindowSettings#window_position) or centered, always inside the usable area of the screen. Called when the game starts and when one of these values changes; call it after a change of the monitors to bring the window back. Does nothing without free windows.

### restore_window_state
`bool` **restore_window_state**(window: `Window`, key: `String` = `""`)

Gives `window` the stored mode, size and position. The key is the node path of the window, or `key` if it is not empty (needed for a window that is not in the scene tree yet). A stored screen that does not exist is replaced by the primary screen, and the window is kept inside the usable area of the screen. Returns `false` if no state is stored for the key.

### save_window_state
`void` **save_window_state**(window: `Window`, key: `String` = `""`)

Stores the mode, size, position and screen of `window` in [`WindowSettings.window_states`](Class-WindowSettings#window_states) under its node path, or under `key` if it is not empty. Windows with a stored state get it back when they enter the scene tree. The state is saved like any other value (autosave or [`SettingsServer.save()`](Class-SettingsServer#save)).

### set_always_on_top
`void` **set_always_on_top**(always_on_top: `bool`)

Sets [`WindowSettings.always_on_top`](Class-WindowSettings#always_on_top). If `true`, the main window stays above other windows (`DisplayServer.WINDOW_FLAG_ALWAYS_ON_TOP`). The default is `ProjectSettings.display/window/size/always_on_top`.

### set_borderless
`void` **set_borderless**(borderless: `bool`)

Sets [`WindowSettings.borderless`](Class-WindowSettings#borderless). If `true`, the main window has no title bar and no border (`DisplayServer.WINDOW_FLAG_BORDERLESS`). The default is `ProjectSettings.display/window/size/borderless`.

### set_content_scale_aspect
`void` **set_content_scale_aspect**(aspect: `Window.ContentScaleAspect`)

Sets [`WindowSettings.content_scale_aspect`](Class-WindowSettings#content_scale_aspect). How the root window keeps the aspect ratio of the game when it is scaled (`Window.content_scale_aspect`). The default is `ProjectSettings.display/window/stretch/aspect`. Applied when the root window exists.

### set_content_scale_factor
`void` **set_content_scale_factor**(factor: `float`)

Sets [`WindowSettings.content_scale_factor`](Class-WindowSettings#content_scale_factor). Scale factor of the root window (`Window.content_scale_factor`). The default is `ProjectSettings.display/window/stretch/scale`. Values below `0.1` are clamped. The root window gets this factor times [`AccessibilitySettings.ui_scale`](Class-AccessibilitySettings#ui_scale) of [AccessibilitySettingsServer](Class-AccessibilitySettingsServer), the player's UI scale option.

### set_content_scale_mode
`void` **set_content_scale_mode**(mode: `Window.ContentScaleMode`)

Sets [`WindowSettings.content_scale_mode`](Class-WindowSettings#content_scale_mode). How the root window scales the game to the window size (`Window.content_scale_mode`). The default is `ProjectSettings.display/window/stretch/mode`.

### set_content_scale_stretch
`void` **set_content_scale_stretch**(stretch: `Window.ContentScaleStretch`)

Sets [`WindowSettings.content_scale_stretch`](Class-WindowSettings#content_scale_stretch). Whether the root window scales by fractional or by integer factors (`Window.content_scale_stretch`). The default is `ProjectSettings.display/window/stretch/scale_mode`.

### set_gpu_index
`void` **set_gpu_index**(index: `int`)

Sets [`WindowSettings.gpu_index`](Class-WindowSettings#gpu_index) and stores the name of that adapter in [`WindowSettings.gpu_name`](Class-WindowSettings#gpu_name) (empty without a `RenderingDevice`). Read once while the game starts, so it needs a restart (`restart_required`). At the start the adapter at that index is used. After the DisplayServer is created, the server compares the adapter in use (`RenderingDevice.get_device_name()`) with the stored name; on a mismatch it prints a warning, sets `gpu_index` back to `-1` and saves the settings, so the next start chooses automatically. An empty stored name skips the check; the Compatibility renderer and the Web have no `RenderingDevice` and no check.

### set_hdr_max_luminance
`void` **set_hdr_max_luminance**(luminance: `float`)

Sets [`WindowSettings.hdr_max_luminance`](Class-WindowSettings#hdr_max_luminance). Maximum luminance in nits for HDR output of the main window (`DisplayServer.window_set_hdr_output_max_luminance()`). `-1.0` (the default) uses the value of the screen; negative values become `-1.0`.

### set_hdr_output_requested
`void` **set_hdr_output_requested**(requested: `bool`)

Sets [`WindowSettings.hdr_output_requested`](Class-WindowSettings#hdr_output_requested). If `true`, the main window requests HDR output (`Window.hdr_output_requested`). The default is `ProjectSettings.display/window/hdr/request_hdr_output`. Applied in `SettingsServer.APPLY_PHASE_SCENE`, after the project value. Whether HDR is used depends on the platform, the driver and the screen; see [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported).

### set_hdr_reference_luminance
`void` **set_hdr_reference_luminance**(luminance: `float`)

Sets [`WindowSettings.hdr_reference_luminance`](Class-WindowSettings#hdr_reference_luminance). Reference (paper white) luminance in nits for HDR output of the main window (`DisplayServer.window_set_hdr_output_reference_luminance()`). `-1.0` (the default) uses the value of the screen; negative values become `-1.0`.

### set_screen
`void` **set_screen**(screen: `int`)

Sets [`WindowSettings.screen`](Class-WindowSettings#screen). The screen of the main window, an index from `0` to `DisplayServer.get_screen_count()` minus one, or `DisplayServer.SCREEN_PRIMARY` (the default). If the screen does not exist when the window is placed (for example a monitor that was unplugged), the primary screen is used and the stored value stays. Values below `-2` are clamped. Changes go through the confirmation (see [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation)).

### set_transparent
`void` **set_transparent**(transparent: `bool`)

Sets [`WindowSettings.transparent`](Class-WindowSettings#transparent). If `true`, the main window has a transparent background (`DisplayServer.WINDOW_FLAG_TRANSPARENT`). Only applied if `ProjectSettings.display/window/per_pixel_transparency/allowed` is enabled; the default is `ProjectSettings.display/window/size/transparent`.

### set_unresizable
`void` **set_unresizable**(unresizable: `bool`)

Sets [`WindowSettings.unresizable`](Class-WindowSettings#unresizable). If `true`, the player can't resize the main window (`DisplayServer.WINDOW_FLAG_RESIZE_DISABLED`). The default is the opposite of `ProjectSettings.display/window/size/resizable`.

### set_vsync_mode
`void` **set_vsync_mode**(mode: `DisplayServer.VSyncMode`)

Sets [`WindowSettings.vsync_mode`](Class-WindowSettings#vsync_mode). The V-Sync mode of the main window (`DisplayServer.window_set_vsync_mode()`). The default is `ProjectSettings.display/window/vsync/vsync_mode`. The command line argument `--disable-vsync` overrides it for the session.

### set_window_centered
`void` **set_window_centered**(centered: `bool`)

Sets [`WindowSettings.window_centered`](Class-WindowSettings#window_centered). If `true` (the default), the main window is centered in the usable area of its [`WindowSettings.screen`](Class-WindowSettings#screen) in windowed mode, and [`WindowSettings.window_position`](Class-WindowSettings#window_position) is ignored.

### set_window_mode
`void` **set_window_mode**(mode: `DisplayServer.WindowMode`)

Sets [`WindowSettings.window_mode`](Class-WindowSettings#window_mode). The mode of the main window: windowed, maximized, fullscreen or exclusive fullscreen. The default is `ProjectSettings.display/window/size/mode`. The main window is created in this mode, so there is no visible change when the game starts. Changes go through the confirmation (see [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation)). The command line arguments `--fullscreen`, `--maximized` and `--windowed` override it for the session.

### set_window_position
`void` **set_window_position**(position: `Vector2i`)

Sets [`WindowSettings.window_position`](Class-WindowSettings#window_position). Position of the main window in windowed mode, relative to the top-left corner of its [`WindowSettings.screen`](Class-WindowSettings#screen). Only used if [`WindowSettings.window_centered`](Class-WindowSettings#window_centered) is `false`. The window is always moved back into the usable area of the screen, so it stays visible after a change of the monitors.

### set_window_size
`void` **set_window_size**(size: `Vector2i`)

Sets [`WindowSettings.window_size`](Class-WindowSettings#window_size). Size of the main window in windowed mode, in pixels. The default is `ProjectSettings.display/window/size/viewport_width` and `ProjectSettings.display/window/size/viewport_height` (or the window size overrides). The size is kept while the window is maximized or fullscreen and used again when it is windowed. It is limited to the usable area of the screen. Changes go through the confirmation (see [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation)). The command line argument `--resolution` overrides it for the session.

## Example

**GDScript**
```gdscript
func _on_fullscreen_toggled(toggled_on):
	if toggled_on:
		WindowSettingsServer.set_window_mode(DisplayServer.WINDOW_MODE_FULLSCREEN)
	else:
		WindowSettingsServer.set_window_mode(DisplayServer.WINDOW_MODE_WINDOWED)

func _on_resolution_selected(size: Vector2i):
	WindowSettingsServer.set_window_size(size)

func _on_keep_pressed():
	WindowSettingsServer.confirm_changes() # Saved now.
```

**C#**
```csharp
private void OnFullscreenToggled(bool toggledOn)
{
    WindowSettingsServer.SetWindowMode(toggledOn ? DisplayServer.WindowMode.Fullscreen : DisplayServer.WindowMode.Windowed);
}

private void OnResolutionSelected(Vector2I size)
{
    WindowSettingsServer.SetWindowSize(size);
}

private void OnKeepPressed()
{
    WindowSettingsServer.Singleton.ConfirmChanges(); // Saved now.
}
```

## Guides

- [Guide: Window-Settings](Window-Settings)
- [Guide: Settings-Servers](Settings-Servers)
