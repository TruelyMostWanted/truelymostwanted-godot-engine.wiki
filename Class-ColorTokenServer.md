# ColorTokenServer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Knows whether the game is light, dark or in high contrast, and gives the color of a name.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [tokens_changed()](#tokens_changed)<br>
6\. [Enumerations](#enumerations)<br>
&emsp;6.1\. [enum Mode](#enum-mode)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [mode](#mode)<br>
&emsp;7.2\. [tokens](#tokens)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [get_appearance](#get_appearance)<br>
&emsp;8.2\. [get_color](#get_color)<br>
&emsp;8.3\. [get_token_names](#get_token_names)<br>
&emsp;8.4\. [is_dark](#is_dark)<br>
9\. [Decisions](#decisions)<br>
&emsp;9.1\. [Why does high contrast win over light and dark?](#why-does-high-contrast-win-over-light-and-dark)<br>
&emsp;9.2\. [Why one warning and not an error per call?](#why-one-warning-and-not-an-error-per-call)<br>
&emsp;9.3\. [Why do shader parameters have a prefix?](#why-do-shader-parameters-have-a-prefix)<br>
10\. [Project Settings](#project-settings)<br>
11\. [Example](#example)<br>
12\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** decides which look counts now, gives colors by name to scripts and shaders, and tells the game about a change.
- **Does not:** store the colors (that is [ColorTokens](Class-ColorTokens)), change theme items (that is [ColorTokenTheme](Class-ColorTokenTheme)), decide about high contrast (that is [AccessibilitySettingsServer](Class-AccessibilitySettingsServer)), or save the choice of the player (that is a [SettingsServer](Class-SettingsServer) of the game).
- **Used by:** the user's scripts and shaders, `ColorTokenTheme`, the tab **Project Settings > Colors**.
- **Data model:** [#1269](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1269), model `ColorTokenServer`

## Description

Call [get_color](#get_color) wherever a game draws something itself, and draw again on [tokens_changed](#tokens_changed). Controls do not need this, see [ColorTokenTheme](Class-ColorTokenTheme).

**Which look counts:**

| Situation | Look |
|---|---|
| The player has a high contrast scheme on | high contrast, light or dark like the scheme. `mode` does not count. |
| `mode` is `MODE_LIGHT` or `MODE_DARK` | light or dark |
| `mode` is `MODE_SYSTEM` | as the system or browser |
| The system does not tell | project setting `gui/colors/default_mode`, if it is **Light** or **Dark**, otherwise dark |

- **Custom scheme of the player:** it counts as dark if its surface is darker than its text. Its colors win over those of the project for all common names that have a scheme color.
- **Changes:** [get_color](#get_color) has the new color at once. Shaders, themes and the signal follow at the end of the frame, once for all changes.
- **Shaders:** each name is a [global shader parameter](https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/shading_language.html#global-uniforms) with the prefix `token_`, such as `token_ink`. They exist only if the project has a resource, in the game and in the editor. If the project already has a parameter with that name, its own stays and an error names it.
- **Do not keep a color** in a `const` or in a variable that is set once. It does not change with the look.
- **Editor:** scripts with `@tool` get the look of the preview in **Project Settings > Colors**.

**Platforms:** all. The system tells its choice on Windows, macOS, Linux (if the desktop does), Android and iOS, the browser on the web. The server asks at the start, when the system reports a change, and when the window gets the focus. [DisplayServer.set_system_theme_change_callback()](https://docs.godotengine.org/en/stable/classes/class_displayserver.html) has room for one callback: if the game sets its own, a change arrives with the next focus.

Use it on the main thread. A server without a screen has colors too, but no shaders.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Mode` | [mode](#mode) = `MODE_SYSTEM` |
| 0.4.0 | `ColorTokens` | [tokens](#tokens) = `null` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Appearance` | [get_appearance](#get_appearance)() const |
| 0.4.0 | `Color` | [get_color](#get_color)(token: `StringName`, default: `Color` = `Color(1, 0, 1, 1)`) const |
| 0.4.0 | `PackedStringArray` | [get_token_names](#get_token_names)() const |
| 0.4.0 | `bool` | [is_dark](#is_dark)() const |

## Signals

### tokens_changed()

Emitted at the end of a frame in which at least one color changed: by [mode](#mode), by [tokens](#tokens) or a change inside of it, by the system or browser, or by the accessibility settings. At most once per frame, and not if all colors are the same as before. Shaders and themes are already new.

## Enumerations

### enum Mode

In C#: `ColorTokenServer.ModeEnum`, because the property has the same name.

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `MODE_SYSTEM` | 0 | As the system or browser |
| 0.4.0 | `MODE_LIGHT` | 1 | Always light |
| 0.4.0 | `MODE_DARK` | 2 | Always dark |
| 0.4.0 | `MODE_MAX` | 3 | Number of modes |

## Property Descriptions

### mode
`Mode` **mode** = `MODE_SYSTEM`
- `void set_mode(value: Mode)`
- `Mode get_mode()`

What the player wants. At the start it has the value of the project setting `gui/colors/default_mode`. It is not saved, see [the guide](Color-Tokens#7-save-the-choice). While a high contrast scheme is on, the value is kept but does not count. A value outside of the enum gives an error and changes nothing.

### tokens
`ColorTokens` **tokens** = `null`
- `void set_tokens(value: ColorTokens)`
- `ColorTokens get_tokens()`

The colors of the project, at the start the resource of `gui/colors/tokens`. Set another one to change the palette while the game runs. With `null` only the common names have a color, and shaders have no tokens: a shader that uses `token_ink` then draws black. If the project also has its own global shader parameters, it can draw another color than black. (decided by me, 2026-12-22)

## Method Descriptions

### get_appearance
`Appearance` **get_appearance**() const

Returns the look that counts now, a value of [ColorTokens.Appearance](Class-ColorTokens#enum-appearance). Takes no input, so nothing can be invalid.

### get_color
`Color` **get_color**(token: `StringName`, default: `Color` = `Color(1, 0, 1, 1)`) const

Returns the color of `token` in the look of now. If the look has no color for it, the [table of ColorTokens](Class-ColorTokens#description) decides.

On invalid input: for an unknown name it returns `default` and prints one warning per name, not one per call. Magenta is easy to notice. An addon passes its own `default`, so it also works in projects without that name. There is no warning then.

### get_token_names
`PackedStringArray` **get_token_names**() const

Returns all names that have a color now: those of [tokens](#tokens), then the common names that are missing there. Takes no input, so nothing can be invalid.

### is_dark
`bool` **is_dark**() const

Returns `true` for `APPEARANCE_DARK` and `APPEARANCE_HIGH_CONTRAST_DARK`. Use it to swap a picture. Takes no input, so nothing can be invalid.

## Decisions

### Why does high contrast win over light and dark?

A player who turns it on needs it to read. The scheme is already light or dark. (decided by the agent, 2026-12-20)

```gdscript
AccessibilitySettingsServer.set_color_scheme(AccessibilitySettingsServer.COLOR_SCHEME_HIGH_CONTRAST_LIGHT)
ColorTokenServer.mode = ColorTokenServer.MODE_DARK
print(ColorTokenServer.get_appearance())  # 2, high contrast light
```

### Why one warning and not an error per call?

`_draw()` can ask for the same wrong name thousands of times. (decided by the agent, 2026-12-20)

```gdscript
draw_circle(Vector2.ZERO, 8.0, ColorTokenServer.get_color(&"inc"))  # magenta, one warning
```

### Why do shader parameters have a prefix?

A project may have its own parameter called `water` or `text`. (decided by the agent, 2026-12-20)

```glsl
global uniform vec4 token_water : source_color;
```

## Project Settings

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `String` | `gui/colors/tokens` = `""` | Path of the `ColorTokens` resource. If the file is missing or is something else, an error names it and the common names keep their default colors. |
| 0.4.0 | `int` | `gui/colors/default_mode` = `0` | **System**, **Light** or **Dark**: the [mode](#mode) at the start. |

## Example

**GDScript**
```gdscript
extends Node2D

func _ready() -> void:
	ColorTokenServer.tokens_changed.connect(queue_redraw)

func _draw() -> void:
	draw_rect(Rect2(0, 0, 640, 360), ColorTokenServer.get_color(&"paper"))
	draw_line(Vector2(40, 300), Vector2(600, 60), ColorTokenServer.get_color(&"ink"), 3.0)
```

**C#**
```csharp
using Godot;

public partial class Map : Node2D
{
    public override void _EnterTree() => ColorTokenServer.Singleton.TokensChanged += QueueRedraw;

    public override void _ExitTree() => ColorTokenServer.Singleton.TokensChanged -= QueueRedraw;

    public override void _Draw()
    {
        DrawRect(rect: new Rect2(x: 0, y: 0, width: 640, height: 360), color: ColorTokenServer.GetColor(token: "paper"));
        DrawLine(from: new Vector2(x: 40, y: 300), to: new Vector2(x: 600, y: 60), color: ColorTokenServer.GetColor(token: "ink"), width: 3.0f);
    }
}
```

**Shader**
```glsl
shader_type canvas_item;

global uniform vec4 token_water : source_color;

void fragment() {
	COLOR = token_water;
}
```

## Guides

- [Color-Tokens](Color-Tokens)
