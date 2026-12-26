# ColorTokens

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The colors of a project by name, each for light, dark and high contrast.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum Appearance](#enum-appearance)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [dark](#dark)<br>
&emsp;6.2\. [high_contrast_dark](#high_contrast_dark)<br>
&emsp;6.3\. [high_contrast_light](#high_contrast_light)<br>
&emsp;6.4\. [light](#light)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [clear_color](#clear_color)<br>
&emsp;7.2\. [create_default](#create_default)<br>
&emsp;7.3\. [get_color](#get_color)<br>
&emsp;7.4\. [get_token_names](#get_token_names)<br>
&emsp;7.5\. [has_color](#has_color)<br>
&emsp;7.6\. [has_token](#has_token)<br>
&emsp;7.7\. [remove_token](#remove_token)<br>
&emsp;7.8\. [rename_token](#rename_token)<br>
&emsp;7.9\. [set_color](#set_color)<br>
8\. [Decisions](#decisions)<br>
&emsp;8.1\. [Why is it called Appearance and not Variant?](#why-is-it-called-appearance-and-not-variant)<br>
&emsp;8.2\. [Why are the dictionaries read-only?](#why-are-the-dictionaries-read-only)<br>
&emsp;8.3\. [Why are the messages called ok, caution and problem?](#why-are-the-messages-called-ok-caution-and-problem)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** keeps the colors of each name, and answers which color a name has in one look.
- **Does not:** know which look counts now (that is [ColorTokenServer](Class-ColorTokenServer)), color a theme (that is [ColorTokenTheme](Class-ColorTokenTheme)), or hold fixed colors such as `Color.RED`.
- **Used by:** `ColorTokenServer`, the tab **Project Settings > Colors**, the user's scripts.
- **Data model:** [#1269](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1269), model `ColorTokens`

## Description

A token is a name for a role, such as `ink` or `problem`. It has up to four colors, one per [Appearance](#enum-appearance). Create the resource in **Project Settings > Colors**, or with [create_default](#create_default).

- **Names:** letters, digits and `_`, not a digit at the start. `Ink` and `ink` are two names.
- **Common names:** the 24 names of the table below always have a color, also if the resource does not contain them. Engine controls use them.
- **Missing colors:** a look may have no color for a name. The editor shows **Automatic** then. The color is the first that exists:

| Look | 1. | 2. | 3. | 4. |
|---|---|---|---|---|
| Light | own color for light | common color for light | own color for dark | |
| Dark | own color for dark | common color for dark | own color for light | |
| High contrast light | own color for it | scheme color, if the name is a common one | as light | as dark |
| High contrast dark | own color for it | scheme color, if the name is a common one | as dark | as light |

- **Scheme color:** the color of the built-in scheme of [AccessibilityColorScheme](Class-AccessibilityColorScheme). The chart colors `series_1` to `series_8` have none.

| Common name | Use | Scheme color |
|---|---|---|
| `text` | text on panels and buttons | `text` |
| `text_muted` | hints, placeholder, disabled text | `text` |
| `field_text` | text in input fields | `field_text` |
| `background` | behind everything, also inside input fields | `surface` |
| `surface` | panels, buttons, menus | `surface` |
| `surface_hover` | a button or row under the mouse | `accent` |
| `border` | border of panels, buttons and fields | `border` |
| `accent` | pressed and selected parts, the filled part of a slider | `accent` |
| `accent_text` | text on `accent` | `text` |
| `accent_border` | border of pressed and selected parts | `accent_border` |
| `selection` | behind selected text, the filled part of a `ProgressBar` | `selection` |
| `focus` | outline of the control with the focus | `focus` |
| `ok`, `caution`, `problem` | success, warning, error | the same name |
| `info` | neutral message | `text` |
| `series_1` to `series_8` | lines of a chart | none |

![Sketch of the 24 common names in light, dark and high contrast dark](images/Color-Tokens/standard-tokens.png)

The default colors give text a contrast of at least 4.5 : 1, borders and chart lines 3 : 1. Eight chart colors are hard to tell apart for some color-blind players, so a chart should not rely on color alone.

Use it on the main thread. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Dictionary[StringName, Color]` | [dark](#dark) = `{}` |
| 0.4.0 | `Dictionary[StringName, Color]` | [high_contrast_dark](#high_contrast_dark) = `{}` |
| 0.4.0 | `Dictionary[StringName, Color]` | [high_contrast_light](#high_contrast_light) = `{}` |
| 0.4.0 | `Dictionary[StringName, Color]` | [light](#light) = `{}` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [clear_color](#clear_color)(token: `StringName`, appearance: `Appearance`) |
| 0.4.0 | `ColorTokens` | [create_default](#create_default)() static |
| 0.4.0 | `Color` | [get_color](#get_color)(token: `StringName`, appearance: `Appearance`) const |
| 0.4.0 | `PackedStringArray` | [get_token_names](#get_token_names)() const |
| 0.4.0 | `bool` | [has_color](#has_color)(token: `StringName`, appearance: `Appearance`) const |
| 0.4.0 | `bool` | [has_token](#has_token)(token: `StringName`) const |
| 0.4.0 | `void` | [remove_token](#remove_token)(token: `StringName`) |
| 0.4.0 | `void` | [rename_token](#rename_token)(old_name: `StringName`, new_name: `StringName`) |
| 0.4.0 | `void` | [set_color](#set_color)(token: `StringName`, appearance: `Appearance`, color: `Color`) |

## Enumerations

### enum Appearance

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `APPEARANCE_LIGHT` | 0 | Light background, dark text |
| 0.4.0 | `APPEARANCE_DARK` | 1 | Dark background, light text |
| 0.4.0 | `APPEARANCE_HIGH_CONTRAST_LIGHT` | 2 | High contrast on a light background |
| 0.4.0 | `APPEARANCE_HIGH_CONTRAST_DARK` | 3 | High contrast on a dark background |
| 0.4.0 | `APPEARANCE_MAX` | 4 | Number of looks |

## Property Descriptions

The four dictionaries hold only own colors. Read from a script they are read-only: `colors.light[&"ink"] = Color.RED` gives an error and changes nothing, use [set_color](#set_color). You can assign a whole dictionary. A name that is not allowed is left out, with an error. Each change emits `changed`.

### dark
`Dictionary[StringName, Color]` **dark** = `{}`
- `void set_dark(value: Dictionary[StringName, Color])`
- `Dictionary[StringName, Color] get_dark()`

Own colors for `APPEARANCE_DARK`.

### high_contrast_dark
`Dictionary[StringName, Color]` **high_contrast_dark** = `{}`
- `void set_high_contrast_dark(value: Dictionary[StringName, Color])`
- `Dictionary[StringName, Color] get_high_contrast_dark()`

Own colors for `APPEARANCE_HIGH_CONTRAST_DARK`. They are also used by the accessibility theme, see [AccessibilitySettingsServer](Class-AccessibilitySettingsServer#planned-changes).

### high_contrast_light
`Dictionary[StringName, Color]` **high_contrast_light** = `{}`
- `void set_high_contrast_light(value: Dictionary[StringName, Color])`
- `Dictionary[StringName, Color] get_high_contrast_light()`

Own colors for `APPEARANCE_HIGH_CONTRAST_LIGHT`.

### light
`Dictionary[StringName, Color]` **light** = `{}`
- `void set_light(value: Dictionary[StringName, Color])`
- `Dictionary[StringName, Color] get_light()`

Own colors for `APPEARANCE_LIGHT`.

## Method Descriptions

### clear_color
`void` **clear_color**(token: `StringName`, appearance: `Appearance`)

Removes the own color of `token` for one look. The look takes the next color of the table above. If it was the last color of an own name, the name is gone. On invalid input: without such a color nothing happens, an `appearance` outside of the enum gives an error.

### create_default
`ColorTokens` **create_default**() static

Returns a new resource with the 24 common names and their colors for light and dark. High contrast is empty, so it follows the scheme. Takes no input, so nothing can be invalid.

### get_color
`Color` **get_color**(token: `StringName`, appearance: `Appearance`) const

Returns the color of `token` in this look, after the table above. It does not ask which look counts now, use [ColorTokenServer.get_color()](Class-ColorTokenServer#get_color) in a game.

On invalid input: a name that is neither in the resource nor common gives an error and `Color(1, 0, 1)`. So does an `appearance` outside of the enum.

### get_token_names
`PackedStringArray` **get_token_names**() const

Returns the names in the resource, in the order in which they were added. After loading a `.tres` file, the order is alphabetical, because Godot sorts the names when it saves. This includes names without a color for light. Assigning dictionaries with sorted names keeps a sorted list sorted too. Common names that are not in the resource are not in the list. Takes no input, so nothing can be invalid.

### has_color
`bool` **has_color**(token: `StringName`, appearance: `Appearance`) const

Returns `true` if the resource has an own color for this name and look. On invalid input: an unknown name gives `false`, an `appearance` outside of the enum gives an error and `false`.

### has_token
`bool` **has_token**(token: `StringName`) const

Returns `true` if the resource has an own color for this name in at least one look. On invalid input: an unknown name gives `false`, without an error.

### remove_token
`void` **remove_token**(token: `StringName`)

Removes the colors of `token` in all looks. A common name gets its default colors back. On invalid input: an unknown name changes nothing, without an error.

### rename_token
`void` **rename_token**(old_name: `StringName`, new_name: `StringName`)

Gives a token a new name, with all its colors and at the same place in the list. Scripts, shaders and themes that use the old name are not changed.

On invalid input: an unknown `old_name`, a `new_name` that exists in the resource, or one that is not allowed gives an error and changes nothing.

### set_color
`void` **set_color**(token: `StringName`, appearance: `Appearance`, color: `Color`)

Sets the color of `token` for one look, and adds the name if it is new. On invalid input: a name that is not allowed or an `appearance` outside of the enum gives an error and changes nothing.

## Decisions

### Why is it called Appearance and not Variant?

`Variant` is the name of Godot's type for any value. `ColorTokens.Variant` would be confusing in every language. (decided by the agent, 2026-12-20)

```gdscript
colors.set_color(&"ink", ColorTokens.APPEARANCE_DARK, Color.WHITE)
```

### Why are the dictionaries read-only?

A change inside a dictionary cannot be noticed, so the screen would keep the old color. An error is better than silence. (decided by the agent, 2026-12-20)

```gdscript
colors.light[&"ink"] = Color.RED  # error
colors.set_color(&"ink", ColorTokens.APPEARANCE_LIGHT, Color.RED)
```

### Why are the messages called ok, caution and problem?

`AccessibilityColorScheme` has these names already. One role has one name. (decided by the agent, 2026-12-20)

```gdscript
AccessibilitySettingsServer.get_scheme_color(&"problem")
ColorTokenServer.get_color(&"problem")
```

## Example

**GDScript**
```gdscript
var colors := ColorTokens.create_default()
colors.set_color(&"ink", ColorTokens.APPEARANCE_LIGHT, Color("3b2f20"))
colors.set_color(&"ink", ColorTokens.APPEARANCE_DARK, Color("d9cfb8"))
ResourceSaver.save(colors, "res://theme/color_tokens.tres")
```

**C#**
```csharp
ColorTokens colors = ColorTokens.CreateDefault();
colors.SetColor(token: "ink", appearance: ColorTokens.Appearance.Light, color: new Color(code: "3b2f20"));
colors.SetColor(token: "ink", appearance: ColorTokens.Appearance.Dark, color: new Color(code: "d9cfb8"));
ResourceSaver.Save(resource: colors, path: "res://theme/color_tokens.tres");
```

## Guides

- [Color-Tokens](Color-Tokens)
