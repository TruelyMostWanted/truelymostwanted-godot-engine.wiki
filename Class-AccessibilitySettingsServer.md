# AccessibilitySettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#27](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/27)

**Inherits:** [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for accessibility: UI scale, font size, color scheme, focus outline, spoken focus, reduced motion, colorblind mode and subtitles.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [captions_enabled_changed(enabled: `bool`)](#captions_enabled_changedenabled-bool)<br>
&emsp;3.2\. [color_scheme_changed(scheme: `AccessibilityColorScheme`)](#color_scheme_changedscheme-accessibilitycolorscheme)<br>
&emsp;3.3\. [colorblind_mode_changed(mode: `ColorblindMode`)](#colorblind_mode_changedmode-colorblindmode)<br>
&emsp;3.4\. [focus_outline_width_changed(width: `int`)](#focus_outline_width_changedwidth-int)<br>
&emsp;3.5\. [font_size_factor_changed(factor: `float`)](#font_size_factor_changedfactor-float)<br>
&emsp;3.6\. [reduce_motion_changed(enabled: `bool`)](#reduce_motion_changedenabled-bool)<br>
&emsp;3.7\. [reduce_transparency_changed(enabled: `bool`)](#reduce_transparency_changedenabled-bool)<br>
&emsp;3.8\. [speak_focused_controls_changed(enabled: `bool`)](#speak_focused_controls_changedenabled-bool)<br>
&emsp;3.9\. [subtitle_scale_changed(scale: `float`)](#subtitle_scale_changedscale-float)<br>
&emsp;3.10\. [subtitles_enabled_changed(enabled: `bool`)](#subtitles_enabled_changedenabled-bool)<br>
&emsp;3.11\. [ui_scale_changed(scale: `float`)](#ui_scale_changedscale-float)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum ColorScheme](#enum-colorscheme)<br>
&emsp;4.2\. [enum ColorblindMode](#enum-colorblindmode)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [get_active_color_scheme](#get_active_color_scheme)<br>
&emsp;5.2\. [get_animation_duration](#get_animation_duration)<br>
&emsp;5.3\. [get_color_scheme](#get_color_scheme)<br>
&emsp;5.4\. [get_colorblind_mode](#get_colorblind_mode)<br>
&emsp;5.5\. [get_control_speech_text](#get_control_speech_text)<br>
&emsp;5.6\. [get_custom_color_scheme_path](#get_custom_color_scheme_path)<br>
&emsp;5.7\. [get_focus_outline_width](#get_focus_outline_width)<br>
&emsp;5.8\. [get_font_size_factor](#get_font_size_factor)<br>
&emsp;5.9\. [get_motion_scale](#get_motion_scale)<br>
&emsp;5.10\. [get_overlay_theme](#get_overlay_theme)<br>
&emsp;5.11\. [get_scheme_color](#get_scheme_color)<br>
&emsp;5.12\. [get_speech_persona](#get_speech_persona)<br>
&emsp;5.13\. [get_subtitle_scale](#get_subtitle_scale)<br>
&emsp;5.14\. [get_ui_scale](#get_ui_scale)<br>
&emsp;5.15\. [is_captions_enabled](#is_captions_enabled)<br>
&emsp;5.16\. [is_reducing_motion](#is_reducing_motion)<br>
&emsp;5.17\. [is_reducing_transparency](#is_reducing_transparency)<br>
&emsp;5.18\. [is_screen_reader_active](#is_screen_reader_active)<br>
&emsp;5.19\. [is_speaking_focused_controls](#is_speaking_focused_controls)<br>
&emsp;5.20\. [is_subtitles_enabled](#is_subtitles_enabled)<br>
&emsp;5.21\. [scale_font_size](#scale_font_size)<br>
&emsp;5.22\. [scale_subtitle_font_size](#scale_subtitle_font_size)<br>
&emsp;5.23\. [set_captions_enabled](#set_captions_enabled)<br>
&emsp;5.24\. [set_color_scheme](#set_color_scheme)<br>
&emsp;5.25\. [set_colorblind_mode](#set_colorblind_mode)<br>
&emsp;5.26\. [set_custom_color_scheme_path](#set_custom_color_scheme_path)<br>
&emsp;5.27\. [set_focus_outline_width](#set_focus_outline_width)<br>
&emsp;5.28\. [set_font_size_factor](#set_font_size_factor)<br>
&emsp;5.29\. [set_reduce_motion](#set_reduce_motion)<br>
&emsp;5.30\. [set_reduce_transparency](#set_reduce_transparency)<br>
&emsp;5.31\. [set_speak_focused_controls](#set_speak_focused_controls)<br>
&emsp;5.32\. [set_speech_persona](#set_speech_persona)<br>
&emsp;5.33\. [set_subtitle_scale](#set_subtitle_scale)<br>
&emsp;5.34\. [set_subtitles_enabled](#set_subtitles_enabled)<br>
&emsp;5.35\. [set_ui_scale](#set_ui_scale)<br>
&emsp;5.36\. [speak_control](#speak_control)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)<br>
8\. [Planned Changes](#planned-changes)<br>
&emsp;8.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Description

`AccessibilitySettingsServer` is the settings domain `"accessibility"`: it stores the accessibility options chosen by the player, loads them when the game starts and applies them before the main scene is loaded (`SettingsServer.APPLY_PHASE_SCENE`), so the first menu is already shown with them. The settings resource is an [AccessibilitySettings](Class-AccessibilitySettings). The file is `user://settings/accessibility.ini` by default.

**Engine-applied values** take effect at once:

- [`AccessibilitySettings.ui_scale`](Class-AccessibilitySettings#ui_scale) multiplies `Window.content_scale_factor` of the root window. The factor of the window domain ([`WindowSettingsServer.set_content_scale_factor()`](Class-WindowSettingsServer#set_content_scale_factor)) stays separate: the root window gets both multiplied. In `Window.CONTENT_SCALE_MODE_VIEWPORT` a larger factor also lowers the render resolution; games in that mode should rather use the font size factor.
- [`AccessibilitySettings.font_size_factor`](Class-AccessibilitySettings#font_size_factor), [`AccessibilitySettings.color_scheme`](Class-AccessibilitySettings#color_scheme) and [`AccessibilitySettings.focus_outline_width`](Class-AccessibilitySettings#focus_outline_width) go into an *overlay theme* that is set as `Window.theme` of the root window: a copy of the root window's previous theme plus the changed items (default font size and the font sizes of the built-in types, text and selection colors, flat style boxes, the `focus` style box). The project theme is not changed and keeps providing all other items. Themes that the game sets on its own nodes win over the overlay. When all these values are back at their defaults, the root window gets its previous theme again. See `get_overlay_theme()`.
- [`AccessibilitySettings.speak_focused_controls`](Class-AccessibilitySettings#speak_focused_controls) speaks the control that gets the focus in the root window with [TTSServer](Class-TTSServer), using the persona [`AccessibilitySettings.speech_persona`](Class-AccessibilitySettings#speech_persona). The text comes from `get_control_speech_text()`. Nothing is spoken while a screen reader is active (`is_screen_reader_active()`), which would speak the same control.

**Game-side values** have no engine target (`SettingsServer.SETTING_FLAG_NO_ENGINE_TARGET`): [`AccessibilitySettings.reduce_motion`](Class-AccessibilitySettings#reduce_motion), [`AccessibilitySettings.reduce_transparency`](Class-AccessibilitySettings#reduce_transparency), [`AccessibilitySettings.colorblind_mode`](Class-AccessibilitySettings#colorblind_mode), [`AccessibilitySettings.subtitles_enabled`](Class-AccessibilitySettings#subtitles_enabled) and [`AccessibilitySettings.subtitle_scale`](Class-AccessibilitySettings#subtitle_scale). The game reads them, or uses the helpers `get_animation_duration()`, `get_motion_scale()`, `scale_font_size()` and `scale_subtitle_font_size()`. Connect to [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) to react to a change, and to `color_scheme_changed` to recolor UI that the game draws itself.

**Defaults from the OS:** when the domain starts, `DisplayServer.accessibility_should_reduce_animation()`, `DisplayServer.accessibility_should_reduce_transparency()` and `DisplayServer.accessibility_should_increase_contrast()` set the defaults of reduced motion, reduced transparency and the color scheme (`COLOR_SCHEME_HIGH_CONTRAST_DARK`). Platforms that don't answer (builds without AccessKit, headless, Android, iOS, Web) keep the off defaults. A value the player has saved always wins.

**GDScript**

**Platforms:** all values work on Windows, Linux, macOS, Android, iOS and Web. Spoken focus needs a voice ([`TTSServer.is_available()`](Class-TTSServer#is_available)).

**Note:** Call the methods from the main thread only. Only the root window is covered: embedded sub-windows have their own focus and theme.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `AccessibilityColorScheme` | [get_active_color_scheme](#get_active_color_scheme)() const |
| 0.1.0 | `float` | [get_animation_duration](#get_animation_duration)(duration: `float`) const |
| 0.1.0 | `ColorScheme` | [get_color_scheme](#get_color_scheme)() const |
| 0.1.0 | `ColorblindMode` | [get_colorblind_mode](#get_colorblind_mode)() const |
| 0.1.0 | `String` | [get_control_speech_text](#get_control_speech_text)(control: `Control`) static |
| 0.1.0 | `String` | [get_custom_color_scheme_path](#get_custom_color_scheme_path)() const |
| 0.1.0 | `int` | [get_focus_outline_width](#get_focus_outline_width)() const |
| 0.1.0 | `float` | [get_font_size_factor](#get_font_size_factor)() const |
| 0.1.0 | `float` | [get_motion_scale](#get_motion_scale)() const |
| 0.1.0 | `Theme` | [get_overlay_theme](#get_overlay_theme)() const |
| 0.1.0 | `Color` | [get_scheme_color](#get_scheme_color)(role: `StringName`, default: `Color` = `Color(0, 0, 0, 1)`) const |
| 0.1.0 | `String` | [get_speech_persona](#get_speech_persona)() const |
| 0.1.0 | `float` | [get_subtitle_scale](#get_subtitle_scale)() const |
| 0.1.0 | `float` | [get_ui_scale](#get_ui_scale)() const |
| 0.1.0 | `bool` | [is_captions_enabled](#is_captions_enabled)() const |
| 0.1.0 | `bool` | [is_reducing_motion](#is_reducing_motion)() const |
| 0.1.0 | `bool` | [is_reducing_transparency](#is_reducing_transparency)() const |
| 0.1.0 | `bool` | [is_screen_reader_active](#is_screen_reader_active)() const |
| 0.1.0 | `bool` | [is_speaking_focused_controls](#is_speaking_focused_controls)() const |
| 0.1.0 | `bool` | [is_subtitles_enabled](#is_subtitles_enabled)() const |
| 0.1.0 | `int` | [scale_font_size](#scale_font_size)(size: `int`) const |
| 0.1.0 | `int` | [scale_subtitle_font_size](#scale_subtitle_font_size)(size: `int`) const |
| 0.1.0 | `void` | [set_captions_enabled](#set_captions_enabled)(enabled: `bool`) |
| 0.1.0 | `void` | [set_color_scheme](#set_color_scheme)(scheme: `ColorScheme`) |
| 0.1.0 | `void` | [set_colorblind_mode](#set_colorblind_mode)(mode: `ColorblindMode`) |
| 0.1.0 | `void` | [set_custom_color_scheme_path](#set_custom_color_scheme_path)(path: `String`) |
| 0.1.0 | `void` | [set_focus_outline_width](#set_focus_outline_width)(width: `int`) |
| 0.1.0 | `void` | [set_font_size_factor](#set_font_size_factor)(factor: `float`) |
| 0.1.0 | `void` | [set_reduce_motion](#set_reduce_motion)(enabled: `bool`) |
| 0.1.0 | `void` | [set_reduce_transparency](#set_reduce_transparency)(enabled: `bool`) |
| 0.1.0 | `void` | [set_speak_focused_controls](#set_speak_focused_controls)(enabled: `bool`) |
| 0.1.0 | `void` | [set_speech_persona](#set_speech_persona)(persona: `String`) |
| 0.1.0 | `void` | [set_subtitle_scale](#set_subtitle_scale)(scale: `float`) |
| 0.1.0 | `void` | [set_subtitles_enabled](#set_subtitles_enabled)(enabled: `bool`) |
| 0.1.0 | `void` | [set_ui_scale](#set_ui_scale)(scale: `float`) |
| 0.1.0 | `int` | [speak_control](#speak_control)(control: `Control`) |

## Signals

### captions_enabled_changed(enabled: `bool`)

Emitted once when a changed [`AccessibilitySettings.captions_enabled`](Class-AccessibilitySettings#captions_enabled) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; `SettingsServer.value_changed` reports those.

### color_scheme_changed(scheme: `AccessibilityColorScheme`)

Emitted when the applied color scheme changes. `scheme` is the new scheme, or `null` for `COLOR_SCHEME_DEFAULT`. See `get_scheme_color()`.

### colorblind_mode_changed(mode: `ColorblindMode`)

Emitted once when a changed [`AccessibilitySettings.colorblind_mode`](Class-AccessibilitySettings#colorblind_mode) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it to switch the color filter or the palette of the game.

### focus_outline_width_changed(width: `int`)

Emitted once when a changed [`AccessibilitySettings.focus_outline_width`](Class-AccessibilitySettings#focus_outline_width) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it for custom focus indicators.

### font_size_factor_changed(factor: `float`)

Emitted once when a changed [`AccessibilitySettings.font_size_factor`](Class-AccessibilitySettings#font_size_factor) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it for text that does not use the theme, for example [Label3D](https://docs.godotengine.org/en/stable/classes/class_label3d.html) or text drawn in `CanvasItem._draw()`.

### reduce_motion_changed(enabled: `bool`)

Emitted once when a changed [`AccessibilitySettings.reduce_motion`](Class-AccessibilitySettings#reduce_motion) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it to switch off screen shake, parallax or flashing effects.

### reduce_transparency_changed(enabled: `bool`)

Emitted once when a changed [`AccessibilitySettings.reduce_transparency`](Class-AccessibilitySettings#reduce_transparency) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it to make translucent panels opaque.

### speak_focused_controls_changed(enabled: `bool`)

Emitted once when a changed [`AccessibilitySettings.speak_focused_controls`](Class-AccessibilitySettings#speak_focused_controls) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### subtitle_scale_changed(scale: `float`)

Emitted once when a changed [`AccessibilitySettings.subtitle_scale`](Class-AccessibilitySettings#subtitle_scale) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it to resize the subtitles.

### subtitles_enabled_changed(enabled: `bool`)

Emitted once when a changed [`AccessibilitySettings.subtitles_enabled`](Class-AccessibilitySettings#subtitles_enabled) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it to show or hide the subtitles.

### ui_scale_changed(scale: `float`)

Emitted once when a changed [`AccessibilitySettings.ui_scale`](Class-AccessibilitySettings#ui_scale) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it to scale UI that is not under the root window, for example a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) or a separate [Window](https://docs.godotengine.org/en/stable/classes/class_window.html).

## Enumerations

### enum ColorScheme

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `COLOR_SCHEME_DEFAULT` | 0 | The colors of the project's themes; no colors are overlaid. |
| 0.1.0 | `COLOR_SCHEME_HIGH_CONTRAST_DARK` | 1 | White text on black surfaces with white borders and a yellow focus outline ([`AccessibilityColorScheme.create_high_contrast_dark()`](Class-AccessibilityColorScheme#create_high_contrast_dark)). |
| 0.1.0 | `COLOR_SCHEME_HIGH_CONTRAST_LIGHT` | 2 | Black text on white surfaces with black borders and a blue focus outline ([`AccessibilityColorScheme.create_high_contrast_light()`](Class-AccessibilityColorScheme#create_high_contrast_light)). |
| 0.1.0 | `COLOR_SCHEME_CUSTOM` | 3 | The [AccessibilityColorScheme](Class-AccessibilityColorScheme) at [`AccessibilitySettings.custom_color_scheme_path`](Class-AccessibilitySettings#custom_color_scheme_path). |
| 0.1.0 | `COLOR_SCHEME_MAX` | 4 | Represents the size of the `ColorScheme` enum. |

### enum ColorblindMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `COLORBLIND_MODE_NONE` | 0 | No color vision deficiency. |
| 0.1.0 | `COLORBLIND_MODE_PROTANOPIA` | 1 | Red-blind (protanopia). |
| 0.1.0 | `COLORBLIND_MODE_DEUTERANOPIA` | 2 | Green-blind (deuteranopia). |
| 0.1.0 | `COLORBLIND_MODE_TRITANOPIA` | 3 | Blue-blind (tritanopia). |
| 0.1.0 | `COLORBLIND_MODE_ACHROMATOPSIA` | 4 | No color vision (achromatopsia). |
| 0.1.0 | `COLORBLIND_MODE_MAX` | 5 | Represents the size of the `ColorblindMode` enum. |

## Method Descriptions

### get_active_color_scheme
`AccessibilityColorScheme` **get_active_color_scheme**() const

Returns the color scheme the engine has applied now, or `null` with `COLOR_SCHEME_DEFAULT` (and with `COLOR_SCHEME_CUSTOM` if the custom scheme can't be loaded). For `COLOR_SCHEME_HIGH_CONTRAST_DARK` and `COLOR_SCHEME_HIGH_CONTRAST_LIGHT` it is a new resource built in code each time the scheme changes; changing it has no effect on the theme.

### get_animation_duration
`float` **get_animation_duration**(duration: `float`) const

Returns `duration`, or `0.0` if [`AccessibilitySettings.reduce_motion`](Class-AccessibilitySettings#reduce_motion) is on. Use it for tweens and transitions that move or zoom UI or the camera.

### get_color_scheme
`ColorScheme` **get_color_scheme**() const

Returns the pending value of [`AccessibilitySettings.color_scheme`](Class-AccessibilitySettings#color_scheme).

### get_colorblind_mode
`ColorblindMode` **get_colorblind_mode**() const

Returns the pending value of [`AccessibilitySettings.colorblind_mode`](Class-AccessibilitySettings#colorblind_mode).

### get_control_speech_text
`String` **get_control_speech_text**(control: `Control`) static

Returns the text that is spoken for `control`, in this order: `Control.accessibility_name`, the `text` property (for example of [Button](https://docs.godotengine.org/en/stable/classes/class_button.html), [Label](https://docs.godotengine.org/en/stable/classes/class_label.html) and [LineEdit](https://docs.godotengine.org/en/stable/classes/class_lineedit.html)), the `placeholder_text` property, `Control.tooltip_text`. Returns an empty string if none of them has text. Set `Control.accessibility_name` on controls without text, such as icon buttons.

### get_custom_color_scheme_path
`String` **get_custom_color_scheme_path**() const

Returns the pending value of [`AccessibilitySettings.custom_color_scheme_path`](Class-AccessibilitySettings#custom_color_scheme_path).

### get_focus_outline_width
`int` **get_focus_outline_width**() const

Returns the pending value of [`AccessibilitySettings.focus_outline_width`](Class-AccessibilitySettings#focus_outline_width).

### get_font_size_factor
`float` **get_font_size_factor**() const

Returns the pending value of [`AccessibilitySettings.font_size_factor`](Class-AccessibilitySettings#font_size_factor).

### get_motion_scale
`float` **get_motion_scale**() const

Returns `0.0` if [`AccessibilitySettings.reduce_motion`](Class-AccessibilitySettings#reduce_motion) is on, otherwise `1.0`. Multiply camera shake, head bob, parallax or screen effects with it.

### get_overlay_theme
`Theme` **get_overlay_theme**() const

Returns the overlay theme set on the root window, or `null` while no theme value differs from its default. Set it on sub-windows that should look the same. Don't change it: it is rebuilt when a theme value changes.

### get_scheme_color
`Color` **get_scheme_color**(role: `StringName`, default: `Color` = `Color(0, 0, 0, 1)`) const

Returns the color of `role` in the active color scheme (see [`AccessibilityColorScheme.get_role_color()`](Class-AccessibilityColorScheme#get_role_color)), or `default` if no scheme is active. Use it for UI the game draws itself:

**GDScript**
```gdscript
health_bar.modulate = AccessibilitySettingsServer.get_scheme_color("problem", Color.RED)
```

### get_speech_persona
`String` **get_speech_persona**() const

Returns the pending value of [`AccessibilitySettings.speech_persona`](Class-AccessibilitySettings#speech_persona).

### get_subtitle_scale
`float` **get_subtitle_scale**() const

Returns the pending value of [`AccessibilitySettings.subtitle_scale`](Class-AccessibilitySettings#subtitle_scale).

### get_ui_scale
`float` **get_ui_scale**() const

Returns the pending value of [`AccessibilitySettings.ui_scale`](Class-AccessibilitySettings#ui_scale).

### is_captions_enabled
`bool` **is_captions_enabled**() const

Returns the pending value of [`AccessibilitySettings.captions_enabled`](Class-AccessibilitySettings#captions_enabled).

### is_reducing_motion
`bool` **is_reducing_motion**() const

Returns the pending value of [`AccessibilitySettings.reduce_motion`](Class-AccessibilitySettings#reduce_motion).

### is_reducing_transparency
`bool` **is_reducing_transparency**() const

Returns the pending value of [`AccessibilitySettings.reduce_transparency`](Class-AccessibilitySettings#reduce_transparency).

### is_screen_reader_active
`bool` **is_screen_reader_active**() const

Returns `true` if `DisplayServer.accessibility_screen_reader_active()` reports an active screen reader. Returns `false` if the platform does not know it (builds without AccessKit, Android, iOS, Web).

### is_speaking_focused_controls
`bool` **is_speaking_focused_controls**() const

Returns the pending value of [`AccessibilitySettings.speak_focused_controls`](Class-AccessibilitySettings#speak_focused_controls).

### is_subtitles_enabled
`bool` **is_subtitles_enabled**() const

Returns the pending value of [`AccessibilitySettings.subtitles_enabled`](Class-AccessibilitySettings#subtitles_enabled).

### scale_font_size
`int` **scale_font_size**(size: `int`) const

Returns `size` multiplied with [`AccessibilitySettings.font_size_factor`](Class-AccessibilitySettings#font_size_factor), rounded, at least `1`. Use it for font sizes that the game sets in code or in its own themes; the built-in types of the default theme are scaled by the overlay theme.

### scale_subtitle_font_size
`int` **scale_subtitle_font_size**(size: `int`) const

Returns `size` multiplied with [`AccessibilitySettings.font_size_factor`](Class-AccessibilitySettings#font_size_factor) and [`AccessibilitySettings.subtitle_scale`](Class-AccessibilitySettings#subtitle_scale), rounded, at least `1`.

### set_captions_enabled
`void` **set_captions_enabled**(enabled: `bool`)

Sets [`AccessibilitySettings.captions_enabled`](Class-AccessibilitySettings#captions_enabled). A game-side value.

### set_color_scheme
`void` **set_color_scheme**(scheme: `ColorScheme`)

Sets [`AccessibilitySettings.color_scheme`](Class-AccessibilitySettings#color_scheme). With `SettingsServer.APPLY_MODE_IMMEDIATE` the overlay theme of the root window changes at once and `color_scheme_changed` is emitted.

### set_colorblind_mode
`void` **set_colorblind_mode**(mode: `ColorblindMode`)

Sets [`AccessibilitySettings.colorblind_mode`](Class-AccessibilitySettings#colorblind_mode). A game-side value: the engine applies no filter.

### set_custom_color_scheme_path
`void` **set_custom_color_scheme_path**(path: `String`)

Sets [`AccessibilitySettings.custom_color_scheme_path`](Class-AccessibilitySettings#custom_color_scheme_path): the [AccessibilityColorScheme](Class-AccessibilityColorScheme) used with `COLOR_SCHEME_CUSTOM`.

### set_focus_outline_width
`void` **set_focus_outline_width**(width: `int`)

Sets [`AccessibilitySettings.focus_outline_width`](Class-AccessibilitySettings#focus_outline_width).

### set_font_size_factor
`void` **set_font_size_factor**(factor: `float`)

Sets [`AccessibilitySettings.font_size_factor`](Class-AccessibilitySettings#font_size_factor).

### set_reduce_motion
`void` **set_reduce_motion**(enabled: `bool`)

Sets [`AccessibilitySettings.reduce_motion`](Class-AccessibilitySettings#reduce_motion). A game-side value: see `get_animation_duration()` and `get_motion_scale()`.

### set_reduce_transparency
`void` **set_reduce_transparency**(enabled: `bool`)

Sets [`AccessibilitySettings.reduce_transparency`](Class-AccessibilitySettings#reduce_transparency). A game-side value.

### set_speak_focused_controls
`void` **set_speak_focused_controls**(enabled: `bool`)

Sets [`AccessibilitySettings.speak_focused_controls`](Class-AccessibilitySettings#speak_focused_controls). When it is applied, the domain connects to `Viewport.gui_focus_changed` of the root window (or disconnects).

### set_speech_persona
`void` **set_speech_persona**(persona: `String`)

Sets [`AccessibilitySettings.speech_persona`](Class-AccessibilitySettings#speech_persona).

### set_subtitle_scale
`void` **set_subtitle_scale**(scale: `float`)

Sets [`AccessibilitySettings.subtitle_scale`](Class-AccessibilitySettings#subtitle_scale). A game-side value: see `scale_subtitle_font_size()`.

### set_subtitles_enabled
`void` **set_subtitles_enabled**(enabled: `bool`)

Sets [`AccessibilitySettings.subtitles_enabled`](Class-AccessibilitySettings#subtitles_enabled). A game-side value.

### set_ui_scale
`void` **set_ui_scale**(scale: `float`)

Sets [`AccessibilitySettings.ui_scale`](Class-AccessibilitySettings#ui_scale). With `SettingsServer.APPLY_MODE_IMMEDIATE` the root window is scaled at once.

### speak_control
`int` **speak_control**(control: `Control`)

Speaks the text of `control` (see `get_control_speech_text()`) with [TTSServer](Class-TTSServer) and the persona [`AccessibilitySettings.speech_persona`](Class-AccessibilitySettings#speech_persona) (the default persona if it is empty or unknown). Stops what is still spoken first. Works whether [`AccessibilitySettings.speak_focused_controls`](Class-AccessibilitySettings#speak_focused_controls) is on or not, for example for a "read aloud" button. Returns the utterance ID, or `-1` if there is no text or no voice.

## Example

```gdscript
func _ready():
	# Options menu.
	$UIScale.value = AccessibilitySettingsServer.get_ui_scale()
	$UIScale.value_changed.connect(AccessibilitySettingsServer.set_ui_scale)
	$HighContrast.toggled.connect(func(on):
		AccessibilitySettingsServer.set_color_scheme(
				AccessibilitySettingsServer.COLOR_SCHEME_HIGH_CONTRAST_DARK if on
				else AccessibilitySettingsServer.COLOR_SCHEME_DEFAULT))
	$Save.pressed.connect(AccessibilitySettingsServer.save)

func open_panel():
	# Game-side: no animation when the player asked for reduced motion.
	var tween = create_tween()
	tween.tween_property($Panel, "position:y", 0.0, AccessibilitySettingsServer.get_animation_duration(0.3))
```

**C#**
```csharp
public override void _Ready()
{
	// Options menu.
	GetNode<Slider>(path: "UIScale").Value = AccessibilitySettingsServer.GetUiScale();
	GetNode<Slider>(path: "UIScale").ValueChanged += value => AccessibilitySettingsServer.SetUiScale(scale: (float)value);
	GetNode<CheckButton>(path: "HighContrast").Toggled += on => AccessibilitySettingsServer.SetColorScheme(scheme: on
			? AccessibilitySettingsServer.ColorScheme.HighContrastDark
			: AccessibilitySettingsServer.ColorScheme.Default);
	GetNode<Button>(path: "Save").Pressed += () => AccessibilitySettingsServer.Singleton.Save();
}

public void OpenPanel()
{
	// Game-side: no animation when the player asked for reduced motion.
	Tween tween = CreateTween();
	tween.TweenProperty(@object: GetNode(path: "Panel"), property: "position:y", finalVal: 0.0, duration: AccessibilitySettingsServer.GetAnimationDuration(duration: 0.3));
}
```

## Guides

- [Guide: Accessibility-Settings](Accessibility-Settings)
- [Guide: Settings-Servers](Settings-Servers)
- [Color-Tokens](Color-Tokens)
- [Subtitle display](Subtitle-Display)

## Planned Changes

### Version 0.4.0

Features: [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `bool` | [is_speaking_toasts](#is_speaking_toasts)() const |
| 0.4.0 | `void` | [set_speak_toasts](#set_speak_toasts)(enabled: `bool`) |

#### Signal Descriptions

##### speak_toasts_changed(enabled: `bool`)

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939)

Emitted once when a changed value was applied.

#### Method Descriptions

##### is_speaking_toasts

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939)

`bool` **is_speaking_toasts**() const

Returns the pending value.

##### set_speak_toasts

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939)

`void` **set_speak_toasts**(enabled: `bool`)

Sets the value. It counts after `apply()` and is stored by `save()`. No input is invalid.

#### Messages read aloud
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939)

The new value [`AccessibilitySettings.speak_toasts`](Class-AccessibilitySettings#planned-changes) gets its methods and its signal, like the other values.

Members: [is_speaking_toasts](#is_speaking_toasts), [set_speak_toasts](#set_speak_toasts), [speak_toasts_changed](#speak_toasts_changed).

The overlay theme for high contrast also sets the colors and the background of [ToastView](Class-ToastView#theme-properties).

```gdscript
$Options/SpeakToasts.toggled.connect(AccessibilitySettingsServer.set_speak_toasts)
```

```csharp
GetNode<CheckButton>(path: "Options/SpeakToasts").Toggled += on => AccessibilitySettingsServer.SetSpeakToasts(enabled: on);
```

##### Colors of the project in high contrast
> **Status:** 🔵 Frozen · Contract: [#1270](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1270) · Version: 0.4.0

The high contrast colors can come from the project, and the accessibility theme follows light and dark. No new names.

| Member | Change |
|---|---|
| `get_active_color_scheme()` | For `COLOR_SCHEME_HIGH_CONTRAST_DARK` and `COLOR_SCHEME_HIGH_CONTRAST_LIGHT`, a color of the same name in [ColorTokens.high_contrast_dark](Class-ColorTokens#high_contrast_dark) or [high_contrast_light](Class-ColorTokens#high_contrast_light) replaces the built-in one. `border_width` stays. A custom scheme is not changed. |
| `get_scheme_color()` | Gives the same colors. |
| `color_scheme_changed` | Also emitted when one of these colors changes while such a scheme is on. |
| `get_overlay_theme()` | Is built again when the theme below it changes, for example from light to dark. Without a color scheme, a wider focus outline keeps the color of the project theme, not that of Godot's default theme. |

- Without a [ColorTokens](Class-ColorTokens) resource in the project, everything is as before.
- Outside of high contrast, use [ColorTokenServer.get_color()](Class-ColorTokenServer#get_color). It also gives the scheme colors while a scheme is on.

**GDScript**
```gdscript
ColorTokenServer.tokens.set_color(&"surface", ColorTokens.APPEARANCE_HIGH_CONTRAST_DARK, Color("101010"))
AccessibilitySettingsServer.set_color_scheme(AccessibilitySettingsServer.COLOR_SCHEME_HIGH_CONTRAST_DARK)
print(AccessibilitySettingsServer.get_scheme_color(&"surface") == ColorTokenServer.get_color(&"surface"))  # true
```

**C#**
```csharp
ColorTokenServer.Tokens.SetColor(token: "surface", appearance: ColorTokens.Appearance.HighContrastDark, color: new Color(code: "101010"));
AccessibilitySettingsServer.SetColorScheme(scheme: AccessibilitySettingsServer.ColorScheme.HighContrastDark);
GD.Print(AccessibilitySettingsServer.GetSchemeColor(role: "surface") == ColorTokenServer.GetColor(token: "surface"));  // True
```
