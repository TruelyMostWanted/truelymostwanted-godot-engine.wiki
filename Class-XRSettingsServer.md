# XRSettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#30](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/30)

**Inherits:** [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for OpenXR: foveation, render scale, refresh rate, performance levels and hand tracking.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [cpu_level_changed(level: `XRSettings.PerformanceLevel`)](#cpu_level_changedlevel-xrsettingsperformancelevel)<br>
&emsp;3.2\. [display_refresh_rate_changed(rate: `float`)](#display_refresh_rate_changedrate-float)<br>
&emsp;3.3\. [foveation_dynamic_changed(enabled: `bool`)](#foveation_dynamic_changedenabled-bool)<br>
&emsp;3.4\. [foveation_level_changed(level: `XRSettings.FoveationLevel`)](#foveation_level_changedlevel-xrsettingsfoveationlevel)<br>
&emsp;3.5\. [foveation_with_subsampled_images_changed(enabled: `bool`)](#foveation_with_subsampled_images_changedenabled-bool)<br>
&emsp;3.6\. [gpu_level_changed(level: `XRSettings.PerformanceLevel`)](#gpu_level_changedlevel-xrsettingsperformancelevel)<br>
&emsp;3.7\. [hand_tracking_enabled_changed(enabled: `bool`)](#hand_tracking_enabled_changedenabled-bool)<br>
&emsp;3.8\. [left_hand_motion_range_changed(range: `XRSettings.HandMotionRange`)](#left_hand_motion_range_changedrange-xrsettingshandmotionrange)<br>
&emsp;3.9\. [render_target_size_multiplier_changed(multiplier: `float`)](#render_target_size_multiplier_changedmultiplier-float)<br>
&emsp;3.10\. [right_hand_motion_range_changed(range: `XRSettings.HandMotionRange`)](#right_hand_motion_range_changedrange-xrsettingshandmotionrange)<br>
&emsp;3.11\. [vrs_min_radius_changed(radius: `float`)](#vrs_min_radius_changedradius-float)<br>
&emsp;3.12\. [vrs_strength_changed(strength: `float`)](#vrs_strength_changedstrength-float)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [clear_interface_override](#clear_interface_override)<br>
&emsp;4.2\. [get_available_display_refresh_rates](#get_available_display_refresh_rates)<br>
&emsp;4.3\. [get_cpu_level](#get_cpu_level)<br>
&emsp;4.4\. [get_deferred_setting_names](#get_deferred_setting_names)<br>
&emsp;4.5\. [get_display_refresh_rate](#get_display_refresh_rate)<br>
&emsp;4.6\. [get_foveation_level](#get_foveation_level)<br>
&emsp;4.7\. [get_gpu_level](#get_gpu_level)<br>
&emsp;4.8\. [get_interface](#get_interface)<br>
&emsp;4.9\. [get_interface_name](#get_interface_name)<br>
&emsp;4.10\. [get_left_hand_motion_range](#get_left_hand_motion_range)<br>
&emsp;4.11\. [get_render_target_size_multiplier](#get_render_target_size_multiplier)<br>
&emsp;4.12\. [get_right_hand_motion_range](#get_right_hand_motion_range)<br>
&emsp;4.13\. [get_unsupported_setting_names](#get_unsupported_setting_names)<br>
&emsp;4.14\. [get_vrs_min_radius](#get_vrs_min_radius)<br>
&emsp;4.15\. [get_vrs_strength](#get_vrs_strength)<br>
&emsp;4.16\. [is_foveation_dynamic](#is_foveation_dynamic)<br>
&emsp;4.17\. [is_foveation_with_subsampled_images](#is_foveation_with_subsampled_images)<br>
&emsp;4.18\. [is_hand_tracking_enabled](#is_hand_tracking_enabled)<br>
&emsp;4.19\. [is_interface_ready](#is_interface_ready)<br>
&emsp;4.20\. [is_session_running](#is_session_running)<br>
&emsp;4.21\. [set_cpu_level](#set_cpu_level)<br>
&emsp;4.22\. [set_display_refresh_rate](#set_display_refresh_rate)<br>
&emsp;4.23\. [set_foveation_dynamic](#set_foveation_dynamic)<br>
&emsp;4.24\. [set_foveation_level](#set_foveation_level)<br>
&emsp;4.25\. [set_foveation_with_subsampled_images](#set_foveation_with_subsampled_images)<br>
&emsp;4.26\. [set_gpu_level](#set_gpu_level)<br>
&emsp;4.27\. [set_hand_tracking_enabled](#set_hand_tracking_enabled)<br>
&emsp;4.28\. [set_interface_override](#set_interface_override)<br>
&emsp;4.29\. [set_left_hand_motion_range](#set_left_hand_motion_range)<br>
&emsp;4.30\. [set_render_target_size_multiplier](#set_render_target_size_multiplier)<br>
&emsp;4.31\. [set_right_hand_motion_range](#set_right_hand_motion_range)<br>
&emsp;4.32\. [set_vrs_min_radius](#set_vrs_min_radius)<br>
&emsp;4.33\. [set_vrs_strength](#set_vrs_strength)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`XRSettingsServer` is the settings domain `"xr"`: it stores the OpenXR options a player or tester changes on a headset (foveation, render scale, refresh rate, variable rate shading, CPU and GPU performance levels, hand motion ranges, hand tracking) and pushes them to the [OpenXRInterface](https://docs.godotengine.org/en/stable/classes/class_openxrinterface.html) of [XRServer](https://docs.godotengine.org/en/stable/classes/class_xrserver.html). The settings resource is an [XRSettings](Class-XRSettings); the file is `user://settings/xr.ini` by default, in the format of `ProjectSettings.settings/general/default_format` (or of its domain group `settings/<domain>/`).

**Without a headset:** values are stored, loaded and saved as usual. Values the interface can't take yet are listed by `get_deferred_setting_names()` and pushed when [XRServer](https://docs.godotengine.org/en/stable/classes/class_xrserver.html) adds the OpenXR interface and again each time its session begins (foveation and the refresh rate need a running session). [`XRSettings.render_target_size_multiplier`](Class-XRSettings#render_target_size_multiplier) goes to the interface as soon as it exists, before it is initialized, so it is used for the first session.

**Runtime support:** values the runtime does not support (for example foveation on SteamVR) are stored but not pushed; `get_unsupported_setting_names()` lists them once the interface is initialized. Changing such a value prints a warning once.

**Changes during a session:** foveation level and dynamic foveation, render scale, refresh rate, variable rate shading, performance levels and motion ranges take effect at once. [`XRSettings.foveation_with_subsampled_images`](Class-XRSettings#foveation_with_subsampled_images) takes effect with the next session. [`XRSettings.hand_tracking_enabled`](Class-XRSettings#hand_tracking_enabled) is a game-side value: the hand tracking extension itself is switched by the project setting `xr/openxr/extensions/hand_tracking` at startup.

The defaults are the project settings `xr/openxr/foveation_level`, `xr/openxr/foveation_dynamic` and `xr/openxr/foveation_with_subsampled_images` and the runtime defaults for the other values. The domain is applied in `SettingsServer.APPLY_PHASE_SCENE`. Values out of range are clamped with a warning.

**Note:** This class only exists when the engine is built with the `openxr` module (Windows, Linux, macOS, Android). It is missing in the Web export (WebXR is a different interface), on iOS and with `disable_xr=yes`: check `Engine.has_singleton("XRSettingsServer")`.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/xr_settings.hpp>
#include <godot_cpp/classes/xr_settings_server.hpp>

if (Engine::get_singleton()->has_singleton("XRSettingsServer")) {
	XRSettingsServer *xr_settings = XRSettingsServer::get_singleton();
	xr_settings->set_render_target_size_multiplier(1.2);
	xr_settings->set_foveation_level(XRSettings::FOVEATION_LEVEL_MEDIUM);
	PackedStringArray unsupported = xr_settings->get_unsupported_setting_names();
}
```

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [clear_interface_override](#clear_interface_override)() |
| 0.1.0 | `PackedFloat64Array` | [get_available_display_refresh_rates](#get_available_display_refresh_rates)() const |
| 0.1.0 | `XRSettings.PerformanceLevel` | [get_cpu_level](#get_cpu_level)() const |
| 0.1.0 | `PackedStringArray` | [get_deferred_setting_names](#get_deferred_setting_names)() const |
| 0.1.0 | `float` | [get_display_refresh_rate](#get_display_refresh_rate)() const |
| 0.1.0 | `XRSettings.FoveationLevel` | [get_foveation_level](#get_foveation_level)() const |
| 0.1.0 | `XRSettings.PerformanceLevel` | [get_gpu_level](#get_gpu_level)() const |
| 0.1.0 | `Object` | [get_interface](#get_interface)() const |
| 0.1.0 | `StringName` | [get_interface_name](#get_interface_name)() static |
| 0.1.0 | `XRSettings.HandMotionRange` | [get_left_hand_motion_range](#get_left_hand_motion_range)() const |
| 0.1.0 | `float` | [get_render_target_size_multiplier](#get_render_target_size_multiplier)() const |
| 0.1.0 | `XRSettings.HandMotionRange` | [get_right_hand_motion_range](#get_right_hand_motion_range)() const |
| 0.1.0 | `PackedStringArray` | [get_unsupported_setting_names](#get_unsupported_setting_names)() const |
| 0.1.0 | `float` | [get_vrs_min_radius](#get_vrs_min_radius)() const |
| 0.1.0 | `float` | [get_vrs_strength](#get_vrs_strength)() const |
| 0.1.0 | `bool` | [is_foveation_dynamic](#is_foveation_dynamic)() const |
| 0.1.0 | `bool` | [is_foveation_with_subsampled_images](#is_foveation_with_subsampled_images)() const |
| 0.1.0 | `bool` | [is_hand_tracking_enabled](#is_hand_tracking_enabled)() const |
| 0.1.0 | `bool` | [is_interface_ready](#is_interface_ready)() const |
| 0.1.0 | `bool` | [is_session_running](#is_session_running)() const |
| 0.1.0 | `void` | [set_cpu_level](#set_cpu_level)(level: `XRSettings.PerformanceLevel`) |
| 0.1.0 | `void` | [set_display_refresh_rate](#set_display_refresh_rate)(rate: `float`) |
| 0.1.0 | `void` | [set_foveation_dynamic](#set_foveation_dynamic)(enabled: `bool`) |
| 0.1.0 | `void` | [set_foveation_level](#set_foveation_level)(level: `XRSettings.FoveationLevel`) |
| 0.1.0 | `void` | [set_foveation_with_subsampled_images](#set_foveation_with_subsampled_images)(enabled: `bool`) |
| 0.1.0 | `void` | [set_gpu_level](#set_gpu_level)(level: `XRSettings.PerformanceLevel`) |
| 0.1.0 | `void` | [set_hand_tracking_enabled](#set_hand_tracking_enabled)(enabled: `bool`) |
| 0.1.0 | `void` | [set_interface_override](#set_interface_override)(interface: `Object`) |
| 0.1.0 | `void` | [set_left_hand_motion_range](#set_left_hand_motion_range)(range: `XRSettings.HandMotionRange`) |
| 0.1.0 | `void` | [set_render_target_size_multiplier](#set_render_target_size_multiplier)(multiplier: `float`) |
| 0.1.0 | `void` | [set_right_hand_motion_range](#set_right_hand_motion_range)(range: `XRSettings.HandMotionRange`) |
| 0.1.0 | `void` | [set_vrs_min_radius](#set_vrs_min_radius)(radius: `float`) |
| 0.1.0 | `void` | [set_vrs_strength](#set_vrs_strength)(strength: `float`) |

## Signals

### cpu_level_changed(level: `XRSettings.PerformanceLevel`)

Emitted once when a changed [`XRSettings.cpu_level`](Class-XRSettings#cpu_level) was applied: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Also emitted while the value waits for the OpenXR interface (`get_deferred_setting_names()`) or the runtime does not support it (`get_unsupported_setting_names()`). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### display_refresh_rate_changed(rate: `float`)

Emitted once when a changed [`XRSettings.display_refresh_rate`](Class-XRSettings#display_refresh_rate) was applied: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Also emitted while the value waits for the OpenXR interface (`get_deferred_setting_names()`) or the runtime does not support it (`get_unsupported_setting_names()`). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it to adapt the physics tick rate to the refresh rate.

### foveation_dynamic_changed(enabled: `bool`)

Emitted once when a changed [`XRSettings.foveation_dynamic`](Class-XRSettings#foveation_dynamic) was applied: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Also emitted while the value waits for the OpenXR interface (`get_deferred_setting_names()`) or the runtime does not support it (`get_unsupported_setting_names()`). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### foveation_level_changed(level: `XRSettings.FoveationLevel`)

Emitted once when a changed [`XRSettings.foveation_level`](Class-XRSettings#foveation_level) was applied: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Also emitted while the value waits for the OpenXR interface (`get_deferred_setting_names()`) or the runtime does not support it (`get_unsupported_setting_names()`). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### foveation_with_subsampled_images_changed(enabled: `bool`)

Emitted once when a changed [`XRSettings.foveation_with_subsampled_images`](Class-XRSettings#foveation_with_subsampled_images) was applied: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Also emitted while the value waits for the OpenXR interface (`get_deferred_setting_names()`) or the runtime does not support it (`get_unsupported_setting_names()`). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### gpu_level_changed(level: `XRSettings.PerformanceLevel`)

Emitted once when a changed [`XRSettings.gpu_level`](Class-XRSettings#gpu_level) was applied: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Also emitted while the value waits for the OpenXR interface (`get_deferred_setting_names()`) or the runtime does not support it (`get_unsupported_setting_names()`). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### hand_tracking_enabled_changed(enabled: `bool`)

Emitted once when a changed [`XRSettings.hand_tracking_enabled`](Class-XRSettings#hand_tracking_enabled) was applied: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Also emitted while the value waits for the OpenXR interface (`get_deferred_setting_names()`) or the runtime does not support it (`get_unsupported_setting_names()`). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Show or hide the tracked hands of the game.

### left_hand_motion_range_changed(range: `XRSettings.HandMotionRange`)

Emitted once when a changed [`XRSettings.left_hand_motion_range`](Class-XRSettings#left_hand_motion_range) was applied: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Also emitted while the value waits for the OpenXR interface (`get_deferred_setting_names()`) or the runtime does not support it (`get_unsupported_setting_names()`). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### render_target_size_multiplier_changed(multiplier: `float`)

Emitted once when a changed [`XRSettings.render_target_size_multiplier`](Class-XRSettings#render_target_size_multiplier) was applied: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Also emitted while the value waits for the OpenXR interface (`get_deferred_setting_names()`) or the runtime does not support it (`get_unsupported_setting_names()`). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### right_hand_motion_range_changed(range: `XRSettings.HandMotionRange`)

Emitted once when a changed [`XRSettings.right_hand_motion_range`](Class-XRSettings#right_hand_motion_range) was applied: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Also emitted while the value waits for the OpenXR interface (`get_deferred_setting_names()`) or the runtime does not support it (`get_unsupported_setting_names()`). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### vrs_min_radius_changed(radius: `float`)

Emitted once when a changed [`XRSettings.vrs_min_radius`](Class-XRSettings#vrs_min_radius) was applied: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Also emitted while the value waits for the OpenXR interface (`get_deferred_setting_names()`) or the runtime does not support it (`get_unsupported_setting_names()`). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### vrs_strength_changed(strength: `float`)

Emitted once when a changed [`XRSettings.vrs_strength`](Class-XRSettings#vrs_strength) was applied: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Also emitted while the value waits for the OpenXR interface (`get_deferred_setting_names()`) or the runtime does not support it (`get_unsupported_setting_names()`). Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

## Method Descriptions

### clear_interface_override
`void` **clear_interface_override**()

Drives the [OpenXRInterface](https://docs.godotengine.org/en/stable/classes/class_openxrinterface.html) of [XRServer](https://docs.godotengine.org/en/stable/classes/class_xrserver.html) again after `set_interface_override()`. Pushes the stored values to it.

### get_available_display_refresh_rates
`PackedFloat64Array` **get_available_display_refresh_rates**() const

Returns the refresh rates the runtime offers, sorted from low to high. Empty before the interface is initialized or if the runtime does not report its rates (`XR_FB_display_refresh_rate` missing). Fill a menu with it.

### get_cpu_level
`XRSettings.PerformanceLevel` **get_cpu_level**() const

Returns the pending CPU performance level. See [`XRSettings.cpu_level`](Class-XRSettings#cpu_level).

### get_deferred_setting_names
`PackedStringArray` **get_deferred_setting_names**() const

Returns the names of the values that were applied but could not reach the OpenXR interface yet, because there is no interface or it is not initialized. They are pushed when [XRServer](https://docs.godotengine.org/en/stable/classes/class_xrserver.html) adds the interface and again when its session begins. Without a headset or OpenXR runtime every value except [`XRSettings.hand_tracking_enabled`](Class-XRSettings#hand_tracking_enabled) stays here.

### get_display_refresh_rate
`float` **get_display_refresh_rate**() const

Returns the pending display refresh rate in Hz (`0`: runtime default). See [`XRSettings.display_refresh_rate`](Class-XRSettings#display_refresh_rate).

### get_foveation_level
`XRSettings.FoveationLevel` **get_foveation_level**() const

Returns the pending foveation level. See [`XRSettings.foveation_level`](Class-XRSettings#foveation_level).

### get_gpu_level
`XRSettings.PerformanceLevel` **get_gpu_level**() const

Returns the pending GPU performance level. See [`XRSettings.gpu_level`](Class-XRSettings#gpu_level).

### get_interface
`Object` **get_interface**() const

Returns the object the domain drives: the interface set with `set_interface_override()`, else the [OpenXRInterface](https://docs.godotengine.org/en/stable/classes/class_openxrinterface.html) of [XRServer](https://docs.godotengine.org/en/stable/classes/class_xrserver.html) (the interface named `get_interface_name()`), or `null` if there is none.

### get_interface_name
`StringName` **get_interface_name**() static

Returns the name of the [XRServer](https://docs.godotengine.org/en/stable/classes/class_xrserver.html) interface the domain drives: `"OpenXR"`.

### get_left_hand_motion_range
`XRSettings.HandMotionRange` **get_left_hand_motion_range**() const

Returns the pending motion range of the left hand. See [`XRSettings.left_hand_motion_range`](Class-XRSettings#left_hand_motion_range).

### get_render_target_size_multiplier
`float` **get_render_target_size_multiplier**() const

Returns the pending render scale. See [`XRSettings.render_target_size_multiplier`](Class-XRSettings#render_target_size_multiplier).

### get_right_hand_motion_range
`XRSettings.HandMotionRange` **get_right_hand_motion_range**() const

Returns the pending motion range of the right hand. See [`XRSettings.right_hand_motion_range`](Class-XRSettings#right_hand_motion_range).

### get_unsupported_setting_names
`PackedStringArray` **get_unsupported_setting_names**() const

Returns the names of the values the current OpenXR runtime does not support, for example `foveation_level` on SteamVR. They are stored and saved, but not pushed; hide or disable them in the options menu. Empty before the interface is initialized: support is not known yet (see `is_interface_ready()`). See [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported).

### get_vrs_min_radius
`float` **get_vrs_min_radius**() const

Returns the pending full-rate radius of variable rate shading. See [`XRSettings.vrs_min_radius`](Class-XRSettings#vrs_min_radius).

### get_vrs_strength
`float` **get_vrs_strength**() const

Returns the pending falloff strength of variable rate shading. See [`XRSettings.vrs_strength`](Class-XRSettings#vrs_strength).

### is_foveation_dynamic
`bool` **is_foveation_dynamic**() const

Returns `true` if dynamic foveation is pending. See [`XRSettings.foveation_dynamic`](Class-XRSettings#foveation_dynamic).

### is_foveation_with_subsampled_images
`bool` **is_foveation_with_subsampled_images**() const

Returns `true` if foveation with subsampled images is pending. See [`XRSettings.foveation_with_subsampled_images`](Class-XRSettings#foveation_with_subsampled_images).

### is_hand_tracking_enabled
`bool` **is_hand_tracking_enabled**() const

Returns `true` if the player wants hand tracking (game-side value). See [`XRSettings.hand_tracking_enabled`](Class-XRSettings#hand_tracking_enabled).

### is_interface_ready
`bool` **is_interface_ready**() const

Returns `true` if the OpenXR interface exists and is initialized. Only then `get_unsupported_setting_names()` and `get_available_display_refresh_rates()` know the runtime.

### is_session_running
`bool` **is_session_running**() const

Returns `true` between the `OpenXRInterface.session_begun` and `OpenXRInterface.session_stopping` signals of the interface.

### set_cpu_level
`void` **set_cpu_level**(level: `XRSettings.PerformanceLevel`)

Sets [`XRSettings.cpu_level`](Class-XRSettings#cpu_level) (validated; applied at once in `SettingsServer.APPLY_MODE_IMMEDIATE`, or by [`SettingsServer.apply()`](Class-SettingsServer#apply)).

### set_display_refresh_rate
`void` **set_display_refresh_rate**(rate: `float`)

Sets [`XRSettings.display_refresh_rate`](Class-XRSettings#display_refresh_rate) (validated; applied at once in `SettingsServer.APPLY_MODE_IMMEDIATE`, or by [`SettingsServer.apply()`](Class-SettingsServer#apply)).

### set_foveation_dynamic
`void` **set_foveation_dynamic**(enabled: `bool`)

Sets [`XRSettings.foveation_dynamic`](Class-XRSettings#foveation_dynamic) (validated; applied at once in `SettingsServer.APPLY_MODE_IMMEDIATE`, or by [`SettingsServer.apply()`](Class-SettingsServer#apply)).

### set_foveation_level
`void` **set_foveation_level**(level: `XRSettings.FoveationLevel`)

Sets [`XRSettings.foveation_level`](Class-XRSettings#foveation_level) (validated; applied at once in `SettingsServer.APPLY_MODE_IMMEDIATE`, or by [`SettingsServer.apply()`](Class-SettingsServer#apply)).

### set_foveation_with_subsampled_images
`void` **set_foveation_with_subsampled_images**(enabled: `bool`)

Sets [`XRSettings.foveation_with_subsampled_images`](Class-XRSettings#foveation_with_subsampled_images) (validated; applied at once in `SettingsServer.APPLY_MODE_IMMEDIATE`, or by [`SettingsServer.apply()`](Class-SettingsServer#apply)).

### set_gpu_level
`void` **set_gpu_level**(level: `XRSettings.PerformanceLevel`)

Sets [`XRSettings.gpu_level`](Class-XRSettings#gpu_level) (validated; applied at once in `SettingsServer.APPLY_MODE_IMMEDIATE`, or by [`SettingsServer.apply()`](Class-SettingsServer#apply)).

### set_hand_tracking_enabled
`void` **set_hand_tracking_enabled**(enabled: `bool`)

Sets [`XRSettings.hand_tracking_enabled`](Class-XRSettings#hand_tracking_enabled) (validated; applied at once in `SettingsServer.APPLY_MODE_IMMEDIATE`, or by [`SettingsServer.apply()`](Class-SettingsServer#apply)).

### set_interface_override
`void` **set_interface_override**(interface: `Object`)

Drives `interface` instead of the [OpenXRInterface](https://docs.godotengine.org/en/stable/classes/class_openxrinterface.html) of [XRServer](https://docs.godotengine.org/en/stable/classes/class_xrserver.html), for example a test double or an interface of an extension with the same properties, methods and signals (`is_initialized`, `session_begun`, ...). Pushes the stored values to it. `null` is the same as `clear_interface_override()`.

### set_left_hand_motion_range
`void` **set_left_hand_motion_range**(range: `XRSettings.HandMotionRange`)

Sets [`XRSettings.left_hand_motion_range`](Class-XRSettings#left_hand_motion_range) (validated; applied at once in `SettingsServer.APPLY_MODE_IMMEDIATE`, or by [`SettingsServer.apply()`](Class-SettingsServer#apply)).

### set_render_target_size_multiplier
`void` **set_render_target_size_multiplier**(multiplier: `float`)

Sets [`XRSettings.render_target_size_multiplier`](Class-XRSettings#render_target_size_multiplier) (validated; applied at once in `SettingsServer.APPLY_MODE_IMMEDIATE`, or by [`SettingsServer.apply()`](Class-SettingsServer#apply)).

### set_right_hand_motion_range
`void` **set_right_hand_motion_range**(range: `XRSettings.HandMotionRange`)

Sets [`XRSettings.right_hand_motion_range`](Class-XRSettings#right_hand_motion_range) (validated; applied at once in `SettingsServer.APPLY_MODE_IMMEDIATE`, or by [`SettingsServer.apply()`](Class-SettingsServer#apply)).

### set_vrs_min_radius
`void` **set_vrs_min_radius**(radius: `float`)

Sets [`XRSettings.vrs_min_radius`](Class-XRSettings#vrs_min_radius) (validated; applied at once in `SettingsServer.APPLY_MODE_IMMEDIATE`, or by [`SettingsServer.apply()`](Class-SettingsServer#apply)).

### set_vrs_strength
`void` **set_vrs_strength**(strength: `float`)

Sets [`XRSettings.vrs_strength`](Class-XRSettings#vrs_strength) (validated; applied at once in `SettingsServer.APPLY_MODE_IMMEDIATE`, or by [`SettingsServer.apply()`](Class-SettingsServer#apply)).

## Example

**GDScript**
```gdscript
func _ready():
	var xr_settings = Engine.get_singleton("XRSettingsServer")
	$Menu/RenderScale.value = xr_settings.get_render_target_size_multiplier()
	# Hide what the runtime can't do.
	for setting_name in xr_settings.get_unsupported_setting_names():
		$Menu.get_node(setting_name.to_pascal_case()).hide()

func _on_foveation_item_selected(index):
	Engine.get_singleton("XRSettingsServer").set_foveation_level(index)
```

**C#**
```csharp
public override void _Ready()
{
    GetNode<HSlider>("Menu/RenderScale").Value = XRSettingsServer.GetRenderTargetSizeMultiplier();
    // Hide what the runtime can't do.
    foreach (string settingName in XRSettingsServer.GetUnsupportedSettingNames())
    {
        GetNode<Control>("Menu").GetNode<Control>(settingName.ToPascalCase()).Hide();
    }
}

private void OnFoveationItemSelected(long index)
{
    XRSettingsServer.SetFoveationLevel((XRSettings.FoveationLevel)index);
}
```

## Guides

- [Guide: XR-Settings](XR-Settings)
- [Guide: Settings-Servers](Settings-Servers)
