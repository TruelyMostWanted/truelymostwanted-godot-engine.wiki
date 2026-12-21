# WindowSettings

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)

**Inherits:** [Settings](Class-Settings) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource for windows and display: mode, size, screen, V-Sync, content scale and HDR.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [always_on_top](#always_on_top)<br>
&emsp;3.2\. [borderless](#borderless)<br>
&emsp;3.3\. [content_scale_aspect](#content_scale_aspect)<br>
&emsp;3.4\. [content_scale_factor](#content_scale_factor)<br>
&emsp;3.5\. [content_scale_mode](#content_scale_mode)<br>
&emsp;3.6\. [content_scale_stretch](#content_scale_stretch)<br>
&emsp;3.7\. [gpu_index](#gpu_index)<br>
&emsp;3.8\. [gpu_name](#gpu_name)<br>
&emsp;3.9\. [hdr_max_luminance](#hdr_max_luminance)<br>
&emsp;3.10\. [hdr_output_requested](#hdr_output_requested)<br>
&emsp;3.11\. [hdr_reference_luminance](#hdr_reference_luminance)<br>
&emsp;3.12\. [screen](#screen)<br>
&emsp;3.13\. [transparent](#transparent)<br>
&emsp;3.14\. [unresizable](#unresizable)<br>
&emsp;3.15\. [vsync_mode](#vsync_mode)<br>
&emsp;3.16\. [window_centered](#window_centered)<br>
&emsp;3.17\. [window_mode](#window_mode)<br>
&emsp;3.18\. [window_position](#window_position)<br>
&emsp;3.19\. [window_size](#window_size)<br>
&emsp;3.20\. [window_states](#window_states)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

The data of the settings domain `"window"`, which [WindowSettingsServer](Class-WindowSettingsServer) stores, loads and applies: mode, size, screen, position, window flags and V-Sync mode of the main window, the content scale of the root window, HDR output and the stored states of further windows.

Each property is one stored value; its default is the project setting it replaces. The enums are those of the engine (`DisplayServer.WindowMode`, `DisplayServer.VSyncMode`, `Window.ContentScaleMode`, `Window.ContentScaleAspect`, `Window.ContentScaleStretch`).

A `WindowSettings` resource saved in `res://` and named in the project setting `settings/window/defaults` replaces the defaults, so a game can ship its own (for example fullscreen on the first start). Edit it in the Inspector like any resource.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/window_settings.hpp>
#include <godot_cpp/classes/window_settings_server.hpp>

Ref<WindowSettings> applied = WindowSettingsServer::get_singleton()->get_applied_settings();
UtilityFunctions::print("Mode: ", applied->get_window_mode(), ", size: ", applied->get_window_size());
```

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [always_on_top](#always_on_top) | `false` |
| 0.1.0 | `bool` | [borderless](#borderless) | `false` |
| 0.1.0 | `Window.ContentScaleAspect` | [content_scale_aspect](#content_scale_aspect) | `0` |
| 0.1.0 | `float` | [content_scale_factor](#content_scale_factor) | `1.0` |
| 0.1.0 | `Window.ContentScaleMode` | [content_scale_mode](#content_scale_mode) | `0` |
| 0.1.0 | `Window.ContentScaleStretch` | [content_scale_stretch](#content_scale_stretch) | `0` |
| 0.3.1 | `int` | [gpu_index](#gpu_index) | `-1` |
| 0.3.1 | `String` | [gpu_name](#gpu_name) | `""` |
| 0.1.0 | `float` | [hdr_max_luminance](#hdr_max_luminance) | `-1.0` |
| 0.1.0 | `bool` | [hdr_output_requested](#hdr_output_requested) | `false` |
| 0.1.0 | `float` | [hdr_reference_luminance](#hdr_reference_luminance) | `-1.0` |
| 0.1.0 | `int` | [screen](#screen) | `-2` |
| 0.1.0 | `bool` | [transparent](#transparent) | `false` |
| 0.1.0 | `bool` | [unresizable](#unresizable) | `false` |
| 0.1.0 | `DisplayServer.VSyncMode` | [vsync_mode](#vsync_mode) | `1` |
| 0.1.0 | `bool` | [window_centered](#window_centered) | `true` |
| 0.1.0 | `DisplayServer.WindowMode` | [window_mode](#window_mode) | `0` |
| 0.1.0 | `Vector2i` | [window_position](#window_position) | `Vector2i(0, 0)` |
| 0.1.0 | `Vector2i` | [window_size](#window_size) | `Vector2i(1152, 648)` |
| 0.1.0 | `Dictionary` | [window_states](#window_states) | `{}` |

## Property Descriptions

### always_on_top
`bool` **always_on_top** = `false`
- `void set_always_on_top(value: bool)`
- `bool is_always_on_top()`

If `true`, the main window stays above other windows (`DisplayServer.WINDOW_FLAG_ALWAYS_ON_TOP`). The default is `ProjectSettings.display/window/size/always_on_top`.

### borderless
`bool` **borderless** = `false`
- `void set_borderless(value: bool)`
- `bool is_borderless()`

If `true`, the main window has no title bar and no border (`DisplayServer.WINDOW_FLAG_BORDERLESS`). The default is `ProjectSettings.display/window/size/borderless`.

### content_scale_aspect
`Window.ContentScaleAspect` **content_scale_aspect** = `0`
- `void set_content_scale_aspect(value: Window.ContentScaleAspect)`
- `Window.ContentScaleAspect get_content_scale_aspect()`

How the root window keeps the aspect ratio of the game when it is scaled (`Window.content_scale_aspect`). The default is `ProjectSettings.display/window/stretch/aspect`. Applied when the root window exists.

### content_scale_factor
`float` **content_scale_factor** = `1.0`
- `void set_content_scale_factor(value: float)`
- `float get_content_scale_factor()`

Scale factor of the root window (`Window.content_scale_factor`). The default is `ProjectSettings.display/window/stretch/scale`. Values below `0.1` are clamped. The root window gets this factor times [`AccessibilitySettings.ui_scale`](Class-AccessibilitySettings#ui_scale) of [AccessibilitySettingsServer](Class-AccessibilitySettingsServer), the player's UI scale option.

### content_scale_mode
`Window.ContentScaleMode` **content_scale_mode** = `0`
- `void set_content_scale_mode(value: Window.ContentScaleMode)`
- `Window.ContentScaleMode get_content_scale_mode()`

How the root window scales the game to the window size (`Window.content_scale_mode`). The default is `ProjectSettings.display/window/stretch/mode`.

### content_scale_stretch
`Window.ContentScaleStretch` **content_scale_stretch** = `0`
- `void set_content_scale_stretch(value: Window.ContentScaleStretch)`
- `Window.ContentScaleStretch get_content_scale_stretch()`

Whether the root window scales by fractional or by integer factors (`Window.content_scale_stretch`). The default is `ProjectSettings.display/window/stretch/scale_mode`.

### gpu_index
`int` **gpu_index** = `-1`
- `void set_gpu_index(value: int)`
- `int get_gpu_index()`

The GPU used from the next start: an index of the adapter list of the Forward+ and Mobile renderers ([`GPUOptionButton`](Class-GPUOptionButton) lists it). `-1` (the default) chooses automatically. `Main` reads the value once, after `SettingsServer.APPLY_PHASE_PRE_DISPLAY` and before the `RenderingDevice` exists, so a change needs a restart (`SETTING_FLAG_RESTART_REQUIRED`). The `--gpu-index` command line argument wins. No effect on the Compatibility renderer and on the Web. The adapter at that index is used for this start. `WindowSettingsServer` then compares the adapter in use with [`gpu_name`](#gpu_name); on a mismatch (the adapter order can change after a driver or hardware change) it prints a warning, sets the index back to `-1` and saves the settings, so the next start chooses automatically.

### gpu_name
`String` **gpu_name** = `""`
- `void set_gpu_name(value: String)`
- `String get_gpu_name()`

The name of the adapter at [`gpu_index`](#gpu_index) when it was chosen. `WindowSettingsServer.set_gpu_index()` stores it. An empty name skips the name check.

### hdr_max_luminance
`float` **hdr_max_luminance** = `-1.0`
- `void set_hdr_max_luminance(value: float)`
- `float get_hdr_max_luminance()`

Maximum luminance in nits for HDR output of the main window (`DisplayServer.window_set_hdr_output_max_luminance()`). `-1.0` (the default) uses the value of the screen; negative values become `-1.0`.

### hdr_output_requested
`bool` **hdr_output_requested** = `false`
- `void set_hdr_output_requested(value: bool)`
- `bool is_hdr_output_requested()`

If `true`, the main window requests HDR output (`Window.hdr_output_requested`). The default is `ProjectSettings.display/window/hdr/request_hdr_output`. Applied in `SettingsServer.APPLY_PHASE_SCENE`, after the project value. Whether HDR is used depends on the platform, the driver and the screen; see [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported).

### hdr_reference_luminance
`float` **hdr_reference_luminance** = `-1.0`
- `void set_hdr_reference_luminance(value: float)`
- `float get_hdr_reference_luminance()`

Reference (paper white) luminance in nits for HDR output of the main window (`DisplayServer.window_set_hdr_output_reference_luminance()`). `-1.0` (the default) uses the value of the screen; negative values become `-1.0`.

### screen
`int` **screen** = `-2`
- `void set_screen(value: int)`
- `int get_screen()`

The screen of the main window, an index from `0` to `DisplayServer.get_screen_count()` minus one, or `DisplayServer.SCREEN_PRIMARY` (the default). If the screen does not exist when the window is placed (for example a monitor that was unplugged), the primary screen is used and the stored value stays. Values below `-2` are clamped. Changes go through the confirmation (see [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation)).

### transparent
`bool` **transparent** = `false`
- `void set_transparent(value: bool)`
- `bool is_transparent()`

If `true`, the main window has a transparent background (`DisplayServer.WINDOW_FLAG_TRANSPARENT`). Only applied if `ProjectSettings.display/window/per_pixel_transparency/allowed` is enabled; the default is `ProjectSettings.display/window/size/transparent`.

### unresizable
`bool` **unresizable** = `false`
- `void set_unresizable(value: bool)`
- `bool is_unresizable()`

If `true`, the player can't resize the main window (`DisplayServer.WINDOW_FLAG_RESIZE_DISABLED`). The default is the opposite of `ProjectSettings.display/window/size/resizable`.

### vsync_mode
`DisplayServer.VSyncMode` **vsync_mode** = `1`
- `void set_vsync_mode(value: DisplayServer.VSyncMode)`
- `DisplayServer.VSyncMode get_vsync_mode()`

The V-Sync mode of the main window (`DisplayServer.window_set_vsync_mode()`). The default is `ProjectSettings.display/window/vsync/vsync_mode`. The command line argument `--disable-vsync` overrides it for the session.

### window_centered
`bool` **window_centered** = `true`
- `void set_window_centered(value: bool)`
- `bool is_window_centered()`

If `true` (the default), the main window is centered in the usable area of its `screen` in windowed mode, and `window_position` is ignored.

### window_mode
`DisplayServer.WindowMode` **window_mode** = `0`
- `void set_window_mode(value: DisplayServer.WindowMode)`
- `DisplayServer.WindowMode get_window_mode()`

The mode of the main window: windowed, maximized, fullscreen or exclusive fullscreen. The default is `ProjectSettings.display/window/size/mode`. The main window is created in this mode, so there is no visible change when the game starts. Changes go through the confirmation (see [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation)). The command line arguments `--fullscreen`, `--maximized` and `--windowed` override it for the session.

### window_position
`Vector2i` **window_position** = `Vector2i(0, 0)`
- `void set_window_position(value: Vector2i)`
- `Vector2i get_window_position()`

Position of the main window in windowed mode, relative to the top-left corner of its `screen`. Only used if `window_centered` is `false`. The window is always moved back into the usable area of the screen, so it stays visible after a change of the monitors.

### window_size
`Vector2i` **window_size** = `Vector2i(1152, 648)`
- `void set_window_size(value: Vector2i)`
- `Vector2i get_window_size()`

Size of the main window in windowed mode, in pixels. The default is `ProjectSettings.display/window/size/viewport_width` and `ProjectSettings.display/window/size/viewport_height` (or the window size overrides). The size is kept while the window is maximized or fullscreen and used again when it is windowed. It is limited to the usable area of the screen. Changes go through the confirmation (see [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation)). The command line argument `--resolution` overrides it for the session.

### window_states
`Dictionary` **window_states** = `{}`
- `void set_window_states(value: Dictionary)`
- `Dictionary get_window_states()`

The stored states of further windows, keyed by node path (or by a key of the game). Each value is a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with `mode` (`Window.Mode`), `size` and `position` ([Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html)) and, for windows that are not embedded, `screen` (the position is then relative to that screen). Use [`WindowSettingsServer.save_window_state()`](Class-WindowSettingsServer#save_window_state) and [`WindowSettingsServer.restore_window_state()`](Class-WindowSettingsServer#restore_window_state) instead of changing it directly.

## Example

**GDScript**
```gdscript
var applied: WindowSettings = WindowSettingsServer.get_applied_settings()
print("Mode: ", applied.window_mode, ", size: ", applied.window_size)
```

**C#**
```csharp
var applied = (WindowSettings)WindowSettingsServer.Singleton.GetAppliedSettings();
GD.Print("Mode: ", applied.WindowMode, ", size: ", applied.WindowSize);
```

## Guides

- [Guide: Window-Settings](Window-Settings)
- [Guide: Settings-Servers](Settings-Servers)
