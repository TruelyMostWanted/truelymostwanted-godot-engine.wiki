# AccessibilitySettings

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#27](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/27)

**Inherits:** [Settings](Class-Settings) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [AccessibilitySettingsServer](Class-AccessibilitySettingsServer): UI scale, font size, color scheme, focus outline, spoken focus, reduced motion, colorblind mode and subtitles.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [captions_enabled](#captions_enabled)<br>
&emsp;4.2\. [color_scheme](#color_scheme)<br>
&emsp;4.3\. [colorblind_mode](#colorblind_mode)<br>
&emsp;4.4\. [custom_color_scheme_path](#custom_color_scheme_path)<br>
&emsp;4.5\. [focus_outline_width](#focus_outline_width)<br>
&emsp;4.6\. [font_size_factor](#font_size_factor)<br>
&emsp;4.7\. [reduce_motion](#reduce_motion)<br>
&emsp;4.8\. [reduce_transparency](#reduce_transparency)<br>
&emsp;4.9\. [speak_focused_controls](#speak_focused_controls)<br>
&emsp;4.10\. [speech_persona](#speech_persona)<br>
&emsp;4.11\. [subtitle_scale](#subtitle_scale)<br>
&emsp;4.12\. [subtitles_enabled](#subtitles_enabled)<br>
&emsp;4.13\. [ui_scale](#ui_scale)<br>
5\. [Planned Changes](#planned-changes)<br>
&emsp;5.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Description

The data of the settings domain `"accessibility"`. [AccessibilitySettingsServer](Class-AccessibilitySettingsServer) keeps three copies of it (defaults, applied and pending values, see [`SettingsServer.get_settings()`](Class-SettingsServer#get_settings)) and stores it in `user://settings/accessibility.ini`. Change the values through [AccessibilitySettingsServer](Class-AccessibilitySettingsServer) or [`SettingsServer.set_value()`](Class-SettingsServer#set_value), not on the resource, so that they are validated and applied.

`ui_scale`, `font_size_factor`, `color_scheme`, `custom_color_scheme_path`, `focus_outline_width`, `speak_focused_controls` and `speech_persona` reach the engine (root window, its theme, [TTSServer](Class-TTSServer)). `reduce_motion`, `reduce_transparency`, `colorblind_mode`, `subtitles_enabled`, `captions_enabled` and `subtitle_scale` are game-side values: the engine stores them, and the game applies them.

It can also be used as the project defaults of the domain: save an `AccessibilitySettings` as a `.tres` file and name it in the project setting `settings/accessibility/defaults`.

## Tutorials

- [Guide: Accessibility-Settings](Accessibility-Settings)

## Properties

| Version | Type | Name |
|---|---|---|
| 0.1.0 | `bool` | [captions_enabled](#captions_enabled) = `true` |
| 0.1.0 | `int` | [color_scheme](#color_scheme) = `0` |
| 0.1.0 | `int` | [colorblind_mode](#colorblind_mode) = `0` |
| 0.1.0 | `String` | [custom_color_scheme_path](#custom_color_scheme_path) = `""` |
| 0.1.0 | `int` | [focus_outline_width](#focus_outline_width) = `0` |
| 0.1.0 | `float` | [font_size_factor](#font_size_factor) = `1.0` |
| 0.1.0 | `bool` | [reduce_motion](#reduce_motion) = `false` |
| 0.1.0 | `bool` | [reduce_transparency](#reduce_transparency) = `false` |
| 0.1.0 | `bool` | [speak_focused_controls](#speak_focused_controls) = `false` |
| 0.1.0 | `String` | [speech_persona](#speech_persona) = `""` |
| 0.1.0 | `float` | [subtitle_scale](#subtitle_scale) = `1.0` |
| 0.1.0 | `bool` | [subtitles_enabled](#subtitles_enabled) = `false` |
| 0.1.0 | `float` | [ui_scale](#ui_scale) = `1.0` |

## Property Descriptions

### captions_enabled
`bool` **captions_enabled** = `true`
- `void set_captions_enabled(value: bool)`
- `bool is_captions_enabled()`

If `true`, subtitles include closed captions (sounds, reactions, music, lyrics, see [`SubtitleSegment.is_caption()`](Class-SubtitleSegment#is_caption)); if `false`, they show speech only. Only applies while `subtitles_enabled` is on. Game-side: [SubtitleLabel](Class-SubtitleLabel) follows it; [`SubtitleServer.captions_enabled`](Class-SubtitleServer#captions_enabled) is the separate switch of the subtitle tracks.

### color_scheme
`int` **color_scheme** = `0`
- `void set_color_scheme(value: int)`
- `int get_color_scheme()`

The color scheme of the GUI, an `AccessibilitySettingsServer.ColorScheme` value. Any other value than `AccessibilitySettingsServer.COLOR_SCHEME_DEFAULT` overlays text, selection and focus colors and the flat style boxes of the built-in controls. The default is `AccessibilitySettingsServer.COLOR_SCHEME_HIGH_CONTRAST_DARK` if the OS asks for more contrast (`DisplayServer.accessibility_should_increase_contrast()`).

### colorblind_mode
`int` **colorblind_mode** = `0`
- `void set_colorblind_mode(value: int)`
- `int get_colorblind_mode()`

The color vision deficiency of the player, an `AccessibilitySettingsServer.ColorblindMode` value. Game-side: the engine applies no filter; the game picks distinguishable colors or icons for it.

### custom_color_scheme_path
`String` **custom_color_scheme_path** = `""`
- `void set_custom_color_scheme_path(value: String)`
- `String get_custom_color_scheme_path()`

The path of an [AccessibilityColorScheme](Class-AccessibilityColorScheme) resource (`res://` or `user://`) used with `AccessibilitySettingsServer.COLOR_SCHEME_CUSTOM`. A path that is not such a resource prints a warning, and no colors are overlaid.

### focus_outline_width
`int` **focus_outline_width** = `0`
- `void set_focus_outline_width(value: int)`
- `int get_focus_outline_width()`

The width of the focus outline of the built-in controls, in pixels. `0` keeps the theme's own `focus` style box (or the one of the color scheme).

### font_size_factor
`float` **font_size_factor** = `1.0`
- `void set_font_size_factor(value: float)`
- `float get_font_size_factor()`

The factor of the GUI font size. The overlay theme gets the base font size (of the root window's theme, the project theme or `ThemeDB.fallback_font_size`) times this factor as its default font size, and the explicit font sizes of the built-in types times this factor. Use [`AccessibilitySettingsServer.scale_font_size()`](Class-AccessibilitySettingsServer#scale_font_size) for sizes the game sets itself.

### reduce_motion
`bool` **reduce_motion** = `false`
- `void set_reduce_motion(value: bool)`
- `bool is_reducing_motion()`

If `true`, the player wants less motion: no or shorter animations, no camera shake, no parallax. Game-side; see [`AccessibilitySettingsServer.get_animation_duration()`](Class-AccessibilitySettingsServer#get_animation_duration) and [`AccessibilitySettingsServer.get_motion_scale()`](Class-AccessibilitySettingsServer#get_motion_scale). The default follows `DisplayServer.accessibility_should_reduce_animation()`.

### reduce_transparency
`bool` **reduce_transparency** = `false`
- `void set_reduce_transparency(value: bool)`
- `bool is_reducing_transparency()`

If `true`, the player wants opaque panels instead of transparent or blurred ones. Game-side. The default follows `DisplayServer.accessibility_should_reduce_transparency()`.

### speak_focused_controls
`bool` **speak_focused_controls** = `false`
- `void set_speak_focused_controls(value: bool)`
- `bool is_speaking_focused_controls()`

If `true`, the control that gets the focus in the root window is spoken with [TTSServer](Class-TTSServer) (see [`AccessibilitySettingsServer.get_control_speech_text()`](Class-AccessibilitySettingsServer#get_control_speech_text)). Skipped while a screen reader is active.

### speech_persona
`String` **speech_persona** = `""`
- `void set_speech_persona(value: String)`
- `String get_speech_persona()`

The name of the [TTSPersona](Class-TTSPersona) registered in [TTSServer](Class-TTSServer) that speaks the focused controls. Empty or unknown: the default persona of [TTSServer](Class-TTSServer).

### subtitle_scale
`float` **subtitle_scale** = `1.0`
- `void set_subtitle_scale(value: float)`
- `float get_subtitle_scale()`

The size factor of subtitles. Game-side; see [`AccessibilitySettingsServer.scale_subtitle_font_size()`](Class-AccessibilitySettingsServer#scale_subtitle_font_size).

### subtitles_enabled
`bool` **subtitles_enabled** = `false`
- `void set_subtitles_enabled(value: bool)`
- `bool is_subtitles_enabled()`

If `true`, the game shows subtitles. Game-side.

### ui_scale
`float` **ui_scale** = `1.0`
- `void set_ui_scale(value: float)`
- `float get_ui_scale()`

The scale of the whole GUI. Multiplies `Window.content_scale_factor` of the root window, together with the factor of [WindowSettingsServer](Class-WindowSettingsServer).

## Planned Changes

### Version 0.4.0

Features: [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [speak_toasts](#speak_toasts) = `false` |

#### Property Descriptions

##### speak_toasts

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939)

`bool` **speak_toasts** = `false`
- `void set_speak_toasts(value: bool)`
- `bool is_speaking_toasts()`

If `true`, [ToastView](Class-ToastView) reads each new toast with [TTSServer](Class-TTSServer) and the persona `speech_persona`: first the title, then the text. It waits until other speech is over, also if the persona interrupts otherwise. A repeated toast is not read again. Nothing is read while a screen reader is active, because that one reads toasts itself. Without a voice on the device nothing happens. No input is invalid.

#### Feature #939

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939)

The player can have short messages read aloud.

Members: [speak_toasts](#speak_toasts).


| Question | Decision |
|---|---|
| Why not together with `speak_focused_controls`? | Someone may want messages read during play, but not every button of a menu. (decided by the agent, 2026-12-20) |
