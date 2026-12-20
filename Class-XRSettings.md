# XRSettings

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#30](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/30)

**Inherits:** [Settings](Class-Settings) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [XRSettingsServer](Class-XRSettingsServer): OpenXR foveation, render scale, refresh rate, performance levels and hand tracking.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum FoveationLevel](#enum-foveationlevel)<br>
&emsp;4.2\. [enum PerformanceLevel](#enum-performancelevel)<br>
&emsp;4.3\. [enum HandMotionRange](#enum-handmotionrange)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [cpu_level](#cpu_level)<br>
&emsp;5.2\. [display_refresh_rate](#display_refresh_rate)<br>
&emsp;5.3\. [foveation_dynamic](#foveation_dynamic)<br>
&emsp;5.4\. [foveation_level](#foveation_level)<br>
&emsp;5.5\. [foveation_with_subsampled_images](#foveation_with_subsampled_images)<br>
&emsp;5.6\. [gpu_level](#gpu_level)<br>
&emsp;5.7\. [hand_tracking_enabled](#hand_tracking_enabled)<br>
&emsp;5.8\. [left_hand_motion_range](#left_hand_motion_range)<br>
&emsp;5.9\. [render_target_size_multiplier](#render_target_size_multiplier)<br>
&emsp;5.10\. [right_hand_motion_range](#right_hand_motion_range)<br>
&emsp;5.11\. [vrs_min_radius](#vrs_min_radius)<br>
&emsp;5.12\. [vrs_strength](#vrs_strength)
<!-- /toc -->

## Description

The data of the settings domain `"xr"`. [XRSettingsServer](Class-XRSettingsServer) keeps three copies of it (defaults, applied and pending values, see [`SettingsServer.get_settings()`](Class-SettingsServer#get_settings)) and stores it in `user://settings/xr.ini`. Change the values through the methods of [XRSettingsServer](Class-XRSettingsServer) or [`SettingsServer.set_value()`](Class-SettingsServer#set_value), not on the resource, so that they are validated and applied.

Every value except `hand_tracking_enabled` goes to the [OpenXRInterface](https://docs.godotengine.org/en/stable/classes/class_openxrinterface.html). Values the OpenXR runtime does not support are stored but not pushed (see [`XRSettingsServer.get_unsupported_setting_names()`](Class-XRSettingsServer#get_unsupported_setting_names)); values pushed before the interface is initialized wait for it (see [`XRSettingsServer.get_deferred_setting_names()`](Class-XRSettingsServer#get_deferred_setting_names)).

The setters store values as they are; [XRSettingsServer](Class-XRSettingsServer) clamps values out of range with a warning when they are set or loaded.

**Note:** This class only exists when the engine is built with the `openxr` module (Windows, Linux, macOS, Android); it is missing in the Web export, on iOS and with `disable_xr=yes`.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/xr_settings.hpp>
#include <godot_cpp/classes/xr_settings_server.hpp>

// Read the applied values, for example to show them in a debug overlay.
Ref<XRSettings> applied = XRSettingsServer::get_singleton()->get_applied_settings();
float render_scale = applied->get_render_target_size_multiplier();
XRSettings::FoveationLevel foveation = applied->get_foveation_level();
```

## Tutorials

- [Guide: XR-Settings](XR-Settings)
- [Guide: Settings-Servers](Settings-Servers)

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `PerformanceLevel` | [cpu_level](#cpu_level) | `0` |
| 0.1.0 | `float` | [display_refresh_rate](#display_refresh_rate) | `0.0` |
| 0.1.0 | `bool` | [foveation_dynamic](#foveation_dynamic) | `false` |
| 0.1.0 | `FoveationLevel` | [foveation_level](#foveation_level) | `0` |
| 0.1.0 | `bool` | [foveation_with_subsampled_images](#foveation_with_subsampled_images) | `true` |
| 0.1.0 | `PerformanceLevel` | [gpu_level](#gpu_level) | `0` |
| 0.1.0 | `bool` | [hand_tracking_enabled](#hand_tracking_enabled) | `true` |
| 0.1.0 | `HandMotionRange` | [left_hand_motion_range](#left_hand_motion_range) | `0` |
| 0.1.0 | `float` | [render_target_size_multiplier](#render_target_size_multiplier) | `1.0` |
| 0.1.0 | `HandMotionRange` | [right_hand_motion_range](#right_hand_motion_range) | `0` |
| 0.1.0 | `float` | [vrs_min_radius](#vrs_min_radius) | `20.0` |
| 0.1.0 | `float` | [vrs_strength](#vrs_strength) | `1.0` |

## Enumerations

### enum FoveationLevel

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `FOVEATION_LEVEL_OFF` | 0 | No foveation. |
| 0.1.0 | `FOVEATION_LEVEL_LOW` | 1 | Low foveation: the edges are slightly reduced. |
| 0.1.0 | `FOVEATION_LEVEL_MEDIUM` | 2 | Medium foveation. |
| 0.1.0 | `FOVEATION_LEVEL_HIGH` | 3 | High foveation: the fastest, the edges are clearly blurrier. |

### enum PerformanceLevel

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `PERFORMANCE_LEVEL_RUNTIME_DEFAULT` | 0 | The runtime chooses; nothing is pushed. |
| 0.1.0 | `PERFORMANCE_LEVEL_POWER_SAVINGS` | 1 | Saves power; `OpenXRInterface.PERF_SETTINGS_LEVEL_POWER_SAVINGS`. |
| 0.1.0 | `PERFORMANCE_LEVEL_SUSTAINED_LOW` | 2 | Low sustained performance; `OpenXRInterface.PERF_SETTINGS_LEVEL_SUSTAINED_LOW`. |
| 0.1.0 | `PERFORMANCE_LEVEL_SUSTAINED_HIGH` | 3 | High sustained performance; `OpenXRInterface.PERF_SETTINGS_LEVEL_SUSTAINED_HIGH`. |
| 0.1.0 | `PERFORMANCE_LEVEL_BOOST` | 4 | The highest performance for a short time; `OpenXRInterface.PERF_SETTINGS_LEVEL_BOOST`. |

### enum HandMotionRange

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `HAND_MOTION_RANGE_UNOBSTRUCTED` | 0 | The hand moves freely; `OpenXRInterface.HAND_MOTION_RANGE_UNOBSTRUCTED`. |
| 0.1.0 | `HAND_MOTION_RANGE_CONFORM_TO_CONTROLLER` | 1 | The hand is shaped around a held controller; `OpenXRInterface.HAND_MOTION_RANGE_CONFORM_TO_CONTROLLER`. |

## Property Descriptions

### cpu_level
`PerformanceLevel` **cpu_level** = `0`
- `void set_cpu_level(value: PerformanceLevel)`
- `PerformanceLevel get_cpu_level()`

The CPU performance level the runtime is asked for, pushed with `OpenXRInterface.set_cpu_level()`. `PERFORMANCE_LEVEL_RUNTIME_DEFAULT` (default) leaves the runtime alone. Needs the OpenXR extension `XR_EXT_performance_settings`; runtimes without it ignore the value. Takes effect at once.

### display_refresh_rate
`float` **display_refresh_rate** = `0.0`
- `void set_display_refresh_rate(value: float)`
- `float get_display_refresh_rate()`

The display refresh rate of the headset in Hz, pushed to `OpenXRInterface.display_refresh_rate`. `0` (default) keeps the rate of the runtime. Another value is matched to the nearest rate of [`XRSettingsServer.get_available_display_refresh_rates()`](Class-XRSettingsServer#get_available_display_refresh_rates); the stored value stays the player's choice. Needs `XR_FB_display_refresh_rate` (Meta Quest, Pico). Valid range: `0` to `500`. Takes effect at once during a session.

### foveation_dynamic
`bool` **foveation_dynamic** = `false`
- `void set_foveation_dynamic(value: bool)`
- `bool is_foveation_dynamic()`

If `true`, the runtime lowers the foveation level when the GPU has time to spare, pushed to `OpenXRInterface.foveation_dynamic`. Needs `XR_FB_foveation`. Takes effect at once during a session.

### foveation_level
`FoveationLevel` **foveation_level** = `0`
- `void set_foveation_level(value: FoveationLevel)`
- `FoveationLevel get_foveation_level()`

How much the image is reduced at the edges of the view (fixed foveated rendering), pushed to `OpenXRInterface.foveation_level`. Higher levels are faster but blurrier at the edges. Needs `XR_FB_foveation` (Meta Quest, Pico; not SteamVR or Windows Mixed Reality). Takes effect at once during a session.

### foveation_with_subsampled_images
`bool` **foveation_with_subsampled_images** = `true`
- `void set_foveation_with_subsampled_images(value: bool)`
- `bool is_foveation_with_subsampled_images()`

If `true`, foveation uses subsampled images (Vulkan), pushed to `OpenXRInterface.foveation_with_subsampled_images`. Needs `XR_FB_foveation`. Takes effect with the next XR session (the swapchains are created then).

### gpu_level
`PerformanceLevel` **gpu_level** = `0`
- `void set_gpu_level(value: PerformanceLevel)`
- `PerformanceLevel get_gpu_level()`

The GPU performance level the runtime is asked for, pushed with `OpenXRInterface.set_gpu_level()`. See `cpu_level`. Takes effect at once.

### hand_tracking_enabled
`bool` **hand_tracking_enabled** = `true`
- `void set_hand_tracking_enabled(value: bool)`
- `bool is_hand_tracking_enabled()`

Game-side value: if `false`, the player does not want to use hand tracking; the game hides tracked hands and ignores hand trackers. Never pushed to the engine (`SettingsServer.SETTING_FLAG_NO_ENGINE_TARGET`): the OpenXR hand tracking extension is switched by the project setting `xr/openxr/extensions/hand_tracking`, which is read before any settings domain is applied.

### left_hand_motion_range
`HandMotionRange` **left_hand_motion_range** = `0`
- `void set_left_hand_motion_range(value: HandMotionRange)`
- `HandMotionRange get_left_hand_motion_range()`

The motion range of the tracked left hand, pushed with `OpenXRInterface.set_motion_range()`. Needs hand tracking (`OpenXRInterface.is_hand_tracking_supported()`). Takes effect at once.

### render_target_size_multiplier
`float` **render_target_size_multiplier** = `1.0`
- `void set_render_target_size_multiplier(value: float)`
- `float get_render_target_size_multiplier()`

The render scale of the headset: multiplies the render target size the runtime recommends, pushed to `OpenXRInterface.render_target_size_multiplier`. Lower values are faster but blurrier. Works with every runtime and is pushed as soon as the interface exists, also before it is initialized. Valid range: `0.1` to `3`.

### right_hand_motion_range
`HandMotionRange` **right_hand_motion_range** = `0`
- `void set_right_hand_motion_range(value: HandMotionRange)`
- `HandMotionRange get_right_hand_motion_range()`

The motion range of the tracked right hand. See `left_hand_motion_range`.

### vrs_min_radius
`float` **vrs_min_radius** = `20.0`
- `void set_vrs_min_radius(value: float)`
- `float get_vrs_min_radius()`

The radius in percent of the view in which variable rate shading keeps the full rate, pushed to `OpenXRInterface.vrs_min_radius`. Used by the Forward+ and Mobile renderers when `Viewport.vrs_mode` is `Viewport.VRS_XR`. Valid range: `1` to `100`. Takes effect at once.

### vrs_strength
`float` **vrs_strength** = `1.0`
- `void set_vrs_strength(value: float)`
- `float get_vrs_strength()`

How fast the shading rate falls off outside `vrs_min_radius`, pushed to `OpenXRInterface.vrs_strength`. Valid range: `0.1` to `10`. Takes effect at once.
