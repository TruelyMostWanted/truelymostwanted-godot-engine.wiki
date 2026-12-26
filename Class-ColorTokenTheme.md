# ColorTokenTheme

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938)

**Inherits:** [Theme](https://docs.godotengine.org/en/stable/classes/class_theme.html) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A theme whose colors come from color tokens and change with light, dark and high contrast.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [built_in_links](#built_in_links)<br>
&emsp;5.2\. [color_links](#color_links)<br>
&emsp;5.3\. [source](#source)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [clear_color_link](#clear_color_link)<br>
&emsp;6.2\. [get_color_link](#get_color_link)<br>
&emsp;6.3\. [set_color_link](#set_color_link)<br>
7\. [Decisions](#decisions)<br>
&emsp;7.1\. [Why is it a theme of its own?](#why-is-it-a-theme-of-its-own)<br>
&emsp;7.2\. [Why does a color in my theme win over the link of the engine?](#why-does-a-color-in-my-theme-win-over-the-link-of-the-engine)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** takes a theme and puts the colors of tokens into its color items and style boxes.
- **Does not:** store colors (that is [ColorTokens](Class-ColorTokens)), decide about light or dark (that is [ColorTokenServer](Class-ColorTokenServer)), or change fonts, sizes and shapes (that is the theme in [source](#source)).
- **Used by:** the project setting `gui/theme/custom`, and `theme` of a `Control` or `Window`.
- **Data model:** [#1269](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1269), model `ColorTokenTheme`

## Description

Create one, put your theme into [source](#source), and set the file as **Project Settings > GUI > Theme > Custom**. Without a `source` it colors Godot's default theme. It works wherever Godot takes a [Theme](https://docs.godotengine.org/en/stable/classes/class_theme.html).

A **link** is the path of a theme item and the name of a token:

| Path | Colors |
|---|---|
| `Label/colors/font_color` | a color item |
| `Button/styles/normal:bg_color` | a color property of a style box: `bg_color`, `border_color`, `shadow_color` of `StyleBoxFlat`, `color` of `StyleBoxLine`, `modulate_color` of `StyleBoxTexture` |
| `DangerButton/styles/normal:bg_color` | the same for a type variation |

**Which color wins for an item:**

1. your link in [color_links](#color_links)
2. a color or style box that is set in `source`
3. the link of the engine, if [built_in_links](#built_in_links) is on
4. Godot's default theme

- **Your files stay as they are.** `ColorTokenTheme` builds its items in memory, with copies of the style boxes. Only its three properties are saved. Switching the look changes no file.
- **Edit the theme in `source`.** It is taken over at once. Items that a script sets on the `ColorTokenTheme` itself are lost with the next change.
- **Icons:** built-in icons with one color follow `text`. Icons with several colors and your own icons stay. A button colors its icon with `icon_normal_color` and similar items, which can have links.
- **Own controls:** give them theme items as usual and add links for them. They need no other code, `NOTIFICATION_THEME_CHANGED` comes with each change.
- **Other themes** on single nodes keep their fixed colors, unless they are a `ColorTokenTheme` too.

Use it on the main thread. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [built_in_links](#built_in_links) = `true` |
| 0.4.0 | `Dictionary[String, StringName]` | [color_links](#color_links) = `{}` |
| 0.4.0 | `Theme` | [source](#source) = `null` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [clear_color_link](#clear_color_link)(path: `String`) |
| 0.4.0 | `StringName` | [get_color_link](#get_color_link)(path: `String`) const |
| 0.4.0 | `void` | [set_color_link](#set_color_link)(path: `String`, token: `StringName`) |

## Property Descriptions

### built_in_links
`bool` **built_in_links** = `true`
- `void set_built_in_links(value: bool)`
- `bool is_built_in_links()`

If `true`, the controls of the engine use the [common names](Class-ColorTokens#description): panels `surface`, text `text`, pressed buttons `accent` and so on. A box without a border gets one, an input field keeps its line below. The tokens of [ToastView](Class-ToastView#theme-properties) are in its table. Items that `source` sets are left alone. If `false`, only [color_links](#color_links) are used.

### color_links
`Dictionary[String, StringName]` **color_links** = `{}`
- `void set_color_links(value: Dictionary[String, StringName])`
- `Dictionary[String, StringName] get_color_links()`

Your links, path to token. The inspector has lists to choose both. Read from a script the dictionary is read-only, use [set_color_link](#set_color_link). You can assign a whole dictionary. A path in the wrong form is left out, with an error.

### source
`Theme` **source** = `null`
- `void set_source(value: Theme)`
- `Theme get_source()`

The theme with fonts, sizes, style boxes and your fixed colors. `null` means only Godot's default theme. It may be a `ColorTokenTheme` itself. If that leads back to this theme, an error is printed and the old source stays.

## Method Descriptions

### clear_color_link
`void` **clear_color_link**(path: `String`)

Removes your link. The item then takes the next color of the list above. On invalid input: without such a link nothing happens, and there is no error.

### get_color_link
`StringName` **get_color_link**(path: `String`) const

Returns the token that colors this item now: your link or the one of the engine. Returns an empty name if none does, for example because `source` sets the item. On invalid input: an unknown path gives an empty name, without an error.

### set_color_link
`void` **set_color_link**(path: `String`, token: `StringName`)

Links a theme item to a token, or changes the link. On invalid input:

- A path that has not the form of the table above gives an error and changes nothing.
- A style box that exists neither in `source` nor in the default theme, for the type or its base type, gives an error when the theme is built. The link is kept, the rest of the theme works.
- A color item that nobody knows gives a warning, because it may be a typo. It is created anyway.
- A style box without this color property gives an error, for example `bg_color` of a `StyleBoxEmpty`.
- An unknown token gives magenta and one warning, see [ColorTokenServer.get_color()](Class-ColorTokenServer#get_color).

## Decisions

### Why is it a theme of its own?

Names inside `Theme` and `StyleBoxFlat` would change Godot's files for everyone. Here the theme you know stays, and you can take the colors away again. (decided by the agent, 2026-12-20)

```gdscript
get_tree().root.theme = theme         # colors from tokens
get_tree().root.theme = theme.source  # as before
```

### Why does a color in my theme win over the link of the engine?

You set it on purpose. To let it follow a token, add your own link. (decided by the agent, 2026-12-20)

```gdscript
theme.set_color_link("Label/colors/font_color", &"text")
```

## Example

**GDScript**
```gdscript
var theme := ColorTokenTheme.new()
theme.source = preload("res://theme/my_theme.tres")
theme.set_color_link("DangerButton/styles/normal:bg_color", &"problem")
get_tree().root.theme = theme
```

**C#**
```csharp
var theme = new ColorTokenTheme();
theme.Source = GD.Load<Theme>(path: "res://theme/my_theme.tres");
theme.SetColorLink(path: "DangerButton/styles/normal:bg_color", token: "problem");
GetTree().Root.Theme = theme;
```

## Guides

- [Color-Tokens](Color-Tokens)
