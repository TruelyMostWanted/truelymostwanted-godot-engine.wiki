# AccessibilityColorScheme

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#27](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/27)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The colors of an accessibility color scheme for the GUI.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [accent_border_color](#accent_border_color)<br>
&emsp;5.2\. [accent_color](#accent_color)<br>
&emsp;5.3\. [border_color](#border_color)<br>
&emsp;5.4\. [border_width](#border_width)<br>
&emsp;5.5\. [caution_color](#caution_color)<br>
&emsp;5.6\. [field_text_color](#field_text_color)<br>
&emsp;5.7\. [focus_color](#focus_color)<br>
&emsp;5.8\. [ok_color](#ok_color)<br>
&emsp;5.9\. [problem_color](#problem_color)<br>
&emsp;5.10\. [selection_color](#selection_color)<br>
&emsp;5.11\. [surface_color](#surface_color)<br>
&emsp;5.12\. [text_color](#text_color)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [create_high_contrast_dark](#create_high_contrast_dark)<br>
&emsp;6.2\. [create_high_contrast_light](#create_high_contrast_light)<br>
&emsp;6.3\. [get_role_color](#get_role_color)
<!-- /toc -->

## Description

A color scheme that [AccessibilitySettingsServer](Class-AccessibilitySettingsServer) turns into an overlay theme for the root window: `text_color` and `field_text_color` for the font colors, `selection_color` for selections, `surface_color` and `border_color` for panels and normal buttons, `accent_color` and `accent_border_color` for hovered, pressed and selected states, `focus_color` for the focus outline, `border_width` for all borders. `ok_color`, `problem_color` and `caution_color` are for the game: read them with [`AccessibilitySettingsServer.get_scheme_color()`](Class-AccessibilitySettingsServer#get_scheme_color).

Two schemes are built in (`create_high_contrast_dark()`, `create_high_contrast_light()`). For an own scheme, save an `AccessibilityColorScheme` as a `.tres` file and set its path with [`AccessibilitySettingsServer.set_custom_color_scheme_path()`](Class-AccessibilitySettingsServer#set_custom_color_scheme_path) and `AccessibilitySettingsServer.COLOR_SCHEME_CUSTOM`.

The default values are the dark high-contrast scheme.

## Tutorials

- [Guide: Accessibility-Settings](Accessibility-Settings)

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `Color` | [accent_border_color](#accent_border_color) | `Color(1, 0.85, 0, 1)` |
| 0.1.0 | `Color` | [accent_color](#accent_color) | `Color(0, 0.25, 0.6, 1)` |
| 0.1.0 | `Color` | [border_color](#border_color) | `Color(1, 1, 1, 1)` |
| 0.1.0 | `int` | [border_width](#border_width) | `2` |
| 0.1.0 | `Color` | [caution_color](#caution_color) | `Color(1, 0.85, 0.2, 1)` |
| 0.1.0 | `Color` | [field_text_color](#field_text_color) | `Color(1, 1, 1, 1)` |
| 0.1.0 | `Color` | [focus_color](#focus_color) | `Color(1, 0.85, 0, 1)` |
| 0.1.0 | `Color` | [ok_color](#ok_color) | `Color(0.3, 1, 0.3, 1)` |
| 0.1.0 | `Color` | [problem_color](#problem_color) | `Color(1, 0.35, 0.35, 1)` |
| 0.1.0 | `Color` | [selection_color](#selection_color) | `Color(0, 0.35, 0.9, 1)` |
| 0.1.0 | `Color` | [surface_color](#surface_color) | `Color(0, 0, 0, 1)` |
| 0.1.0 | `Color` | [text_color](#text_color) | `Color(1, 1, 1, 1)` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `AccessibilityColorScheme` | [create_high_contrast_dark](#create_high_contrast_dark)() static |
| 0.1.0 | `AccessibilityColorScheme` | [create_high_contrast_light](#create_high_contrast_light)() static |
| 0.1.0 | `Color` | [get_role_color](#get_role_color)(role: `StringName`, default: `Color` = `Color(0, 0, 0, 1)`) const |

## Property Descriptions

### accent_border_color
`Color` **accent_border_color** = `Color(1, 0.85, 0, 1)`
- `void set_accent_border_color(value: Color)`
- `Color get_accent_border_color()`

The border color of hovered, pressed and selected controls.

### accent_color
`Color` **accent_color** = `Color(0, 0.25, 0.6, 1)`
- `void set_accent_color(value: Color)`
- `Color get_accent_color()`

The background of hovered, pressed and selected controls, and of progress bar fills and slider grabber areas.

### border_color
`Color` **border_color** = `Color(1, 1, 1, 1)`
- `void set_border_color(value: Color)`
- `Color get_border_color()`

The border color of panels, fields and normal buttons. Disabled controls use it with half the alpha.

### border_width
`int` **border_width** = `2`
- `void set_border_width(value: int)`
- `int get_border_width()`

The border width of all flat style boxes, in pixels (0 to 16). The focus outline is at least 2 pixels wide.

### caution_color
`Color` **caution_color** = `Color(1, 0.85, 0.2, 1)`
- `void set_caution_color(value: Color)`
- `Color get_caution_color()`

The color for warnings, for the game.

### field_text_color
`Color` **field_text_color** = `Color(1, 1, 1, 1)`
- `void set_field_text_color(value: Color)`
- `Color get_field_text_color()`

The font color of text fields ([LineEdit](https://docs.godotengine.org/en/stable/classes/class_lineedit.html), [TextEdit](https://docs.godotengine.org/en/stable/classes/class_textedit.html), [CodeEdit](https://docs.godotengine.org/en/stable/classes/class_codeedit.html)).

### focus_color
`Color` **focus_color** = `Color(1, 0.85, 0, 1)`
- `void set_focus_color(value: Color)`
- `Color get_focus_color()`

The color of the focus outline.

### ok_color
`Color` **ok_color** = `Color(0.3, 1, 0.3, 1)`
- `void set_ok_color(value: Color)`
- `Color get_ok_color()`

The color for success, for the game.

### problem_color
`Color` **problem_color** = `Color(1, 0.35, 0.35, 1)`
- `void set_problem_color(value: Color)`
- `Color get_problem_color()`

The color for errors and danger, for the game.

### selection_color
`Color` **selection_color** = `Color(0, 0.35, 0.9, 1)`
- `void set_selection_color(value: Color)`
- `Color get_selection_color()`

The background of selected text.

### surface_color
`Color` **surface_color** = `Color(0, 0, 0, 1)`
- `void set_surface_color(value: Color)`
- `Color get_surface_color()`

The background of panels, fields and normal buttons.

### text_color
`Color` **text_color** = `Color(1, 1, 1, 1)`
- `void set_text_color(value: Color)`
- `Color get_text_color()`

The font color of all built-in controls except text fields. Disabled and placeholder text use it with 60% of its alpha.

## Method Descriptions

### create_high_contrast_dark
`AccessibilityColorScheme` **create_high_contrast_dark**() static

Returns a new scheme with white text on black surfaces, white borders, a yellow focus outline and 2 pixel borders.

### create_high_contrast_light
`AccessibilityColorScheme` **create_high_contrast_light**() static

Returns a new scheme with black text on white surfaces, black borders, a blue focus outline and 2 pixel borders.

### get_role_color
`Color` **get_role_color**(role: `StringName`, default: `Color` = `Color(0, 0, 0, 1)`) const

Returns the color of `role`: `text`, `field_text`, `ok`, `problem`, `caution`, `selection`, `focus`, `surface`, `accent`, `border` or `accent_border` (the property name without `_color`). Returns `default` for any other role.
