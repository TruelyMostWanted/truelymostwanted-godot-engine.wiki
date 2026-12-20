# ScreenshotOverlayServer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#959](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/959)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes info lines, such as version, graphics card and level, into a saved picture, as a box, as one line or with a scene of your own.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum Layout](#enum-layout)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [corner](#corner)<br>
&emsp;6.2\. [enabled](#enabled)<br>
&emsp;6.3\. [layout](#layout)<br>
&emsp;6.4\. [scene](#scene)<br>
&emsp;6.5\. [text](#text)<br>
&emsp;6.6\. [text_scale](#text_scale)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [draw_overlay](#draw_overlay)<br>
&emsp;7.2\. [get_value](#get_value)<br>
&emsp;7.3\. [line_remove](#line_remove)<br>
&emsp;7.4\. [line_remove_all](#line_remove_all)<br>
&emsp;7.5\. [line_set](#line_set)<br>
&emsp;7.6\. [make_overlay_text](#make_overlay_text)<br>
8\. [Decisions](#decisions)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** collects the values and draws them on an [Image](https://docs.godotengine.org/en/stable/classes/class_image.html).
- **Does not:** take or save pictures (that is [ScreenshotServer](Class-ScreenshotServer)), show anything on the screen, or send a report.
- **Used by:** [ScreenshotServer](Class-ScreenshotServer#planned-changes), the user's scripts.
- **Data model:** [#1427](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1427), `ScreenshotOverlayLine`

## Description

Switch it on with [enabled](#enabled) or in the project settings. From then on, every picture of `ScreenshotServer.take_screenshot()` and `take_screen_screenshot()` has a dark box with white lines. The box is only in the picture. The player never sees them on the screen.

- **Lines of the engine:** [text](#text), with placeholders.
- **Lines of the game:** [line_set](#line_set), below the others, in the order in which they were added.
- **Look:** [layout](#layout) is a box or one line from left to right, in one of four corners ([corner](#corner)). Or a [scene](#scene) of your own with logo, font and colors.
- **Size:** the letters are 16 pixels high if the shorter side of the picture has 720 pixels. They grow and shrink with it, but never below 8 pixels.
- **Long text:** a line that is too wide goes on in the next one. With one line from left to right, a new row starts between two values. The box covers at most two thirds of the height. What does not fit is left out, and the last line ends with dots.
- **Font of box and line:** the built-in font. Letters that it does not have come from the font of the project, then from the system. The web has no fonts of the system.
- **Clean picture:** `ScreenshotServer.capture_viewport()` and `save_screenshot()` never add lines.

Call everything on the main thread, because a line can call a method of the game. It works the same on all platforms. [draw_overlay](#draw_overlay) and [make_overlay_text](#make_overlay_text) also work without a window. Only a scene needs one, without it you get the box.


## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Corner` | [corner](#corner) = `CORNER_BOTTOM_LEFT` |
| 0.4.0 | `bool` | [enabled](#enabled) = `false` |
| 0.4.0 | `Layout` | [layout](#layout) = `LAYOUT_BOX` |
| 0.4.0 | `PackedScene` | [scene](#scene) = `null` |
| 0.4.0 | `String` | [text](#text) = see [text](#text) |
| 0.4.0 | `float` | [text_scale](#text_scale) = `1.0` |

The project settings `display/screenshots/overlay/corner`, `enabled`, `layout`, `scene`, `text` and `text_scale` are the start values. A script changes only the running game. In the settings, `scene` is the path of a `.tscn` or `.scn` file. It is loaded for the first picture.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Error` | [draw_overlay](#draw_overlay)(image: `Image`) |
| 0.4.0 | `String` | [get_value](#get_value)(name: `String`) const |
| 0.4.0 | `void` | [line_remove](#line_remove)(name: `String`) |
| 0.4.0 | `void` | [line_remove_all](#line_remove_all)() |
| 0.4.0 | `void` | [line_set](#line_set)(name: `String`, value: `Variant`) |
| 0.4.0 | `String` | [make_overlay_text](#make_overlay_text)() |

## Enumerations

### enum Layout

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `LAYOUT_BOX` | 0 | One value per row. |
| 0.4.0 | `LAYOUT_LINE` | 1 | All values from left to right, with ` \| ` between them. |
| 0.4.0 | `LAYOUT_MAX` | 2 | Number of values. |

## Property Descriptions

### corner
`Corner` **corner** = `CORNER_BOTTOM_LEFT`
- `void set_corner(value: Corner)`
- `Corner get_corner()`

The corner of the picture with the box or the line. It does not count for a [scene](#scene). On invalid input: an unknown number gives an error and changes nothing.

### enabled
`bool` **enabled** = `false`
- `void set_enabled(value: bool)`
- `bool is_enabled()`

If `true`, `ScreenshotServer.take_screenshot()` and `take_screen_screenshot()` draw the lines. No input is invalid.

### layout
`Layout` **layout** = `LAYOUT_BOX`
- `void set_layout(value: Layout)`
- `Layout get_layout()`

A box with one value per row, or one line from left to right. A line that is too long for the picture goes on in the next row. The six values of the engine need two rows in a picture of 1280 x 720. If you want only one, take values out of [text](#text). On invalid input: an unknown number gives an error and changes nothing.

### scene
`PackedScene` **scene** = `null`
- `void set_scene(value: PackedScene)`
- `PackedScene get_scene()`

A scene of your own that is drawn over the picture instead of box and line. [text](#text), [layout](#layout), [corner](#corner) and [text_scale](#text_scale) do not count then. `null` brings the box back.

- **Root:** a `Control` or a `Node2D`. A `Control` gets the size of the picture, so it can put something in every place.
- **Size:** the shorter side of the picture has 720 units. So a scene made for 1280 x 720 looks the same in 4K. An upright phone gives 720 x 1280.
- **Values:** in the `text` of every `Label` and `RichTextLabel`, the placeholders of [text](#text) are filled in before `_ready()`. Two more work here: `{lines}` stands for all lines of the game, and the name of a line stands for its value, such as `{Level}`. A name of the engine, such as `{gpu}`, goes first. A script can ask [get_value](#get_value).
- **Life:** the engine makes the scene for one picture and frees it afterwards. `_ready()` runs, `_process()` does not. An animation shows its first moment. It works in a paused game.
- **Unseen:** it is never on the screen of the player, and the call returns as without a scene. `RenderingServer.frame_post_draw` is emitted one more time.

| Invalid input | What happens |
|---|---|
| The file of the project setting is missing or broken | Error, once. The box is drawn |
| The root is something else, such as a `Node3D` | Error, once. The box is drawn |
| There is no window (headless), or the picture is too large for the graphics card | Warning, once. The box is drawn |
| The scene itself takes a screenshot | Warning, once. That picture gets the box |

**GDScript**
```gdscript
ScreenshotOverlayServer.scene = preload("res://overlay_farm.tscn")
```

**C#**
```csharp
ScreenshotOverlayServer.Scene = GD.Load<PackedScene>(path: "res://overlay_farm.tscn");
```

### text
`String` **text**
- `void set_text(value: String)`
- `String get_text()`

The lines of the engine. One line here is one line in the picture. The default is:

```
{project} {version}
{engine}
{cpu}
{gpu}
{ram}
{year}-{month}-{day} {hour}:{minute}:{second}
```

| Placeholder | Example | Meaning |
|---|---|---|
| `{project}` | `Carrot Farm` | Name of the project |
| `{version}` | `1.4.2` | `application/config/version` |
| `{year}`, `{month}`, `{day}`, `{hour}`, `{minute}`, `{second}`, `{millisecond}` | `2026`, `12`, `20`, `18`, `44`, `07`, `042` | Local time, the same as in the file name |
| `{unix}` | `1797788647` | Unix time |
| `{engine}` | `Truely 0.4.0, Godot 4.8-stable` | Version of the engine |
| `{os}` | `Windows 11 (build 26200)` | System and its version. On Linux also `on Wayland` or `on X11`. On Android without the build number. On the web only `Web` |
| `{gpu}` | `NVIDIA GeForce RTX 4070` | Graphics card. Empty without a window. Some browsers give a wrong one |
| `{cpu}` | `AMD Ryzen 7 7800X3D 8-Core Processor (16 threads)` | Processor, on phones the chip. Empty if the name is unknown: always on the web, before Android 12, on some ARM computers with Linux, on an iPhone newer than the engine |
| `{ram}` | `31.15 GiB memory` | Memory of the computer or phone, usually a little less than what was bought. Empty on the web |
| `{renderer}` | `Vulkan (Forward+)` | Graphics interface and rendering method |
| `{fps}` | `60` | Frames per second |
| `{physics_frame}` | `41820` | Physics frames since the start |

- The words are the same as in **Help > Copy System Info** of the editor. System, processor, graphics card and memory are read once and then kept.
- No placeholder gives the name of the player or the computer, the model of the device, or a folder. If the version of a system contains `@` or `/`, only its name is shown, because the version can then name who built it.
- An empty value takes the spaces and commas before it with it. If all values of a line are empty, the line is left out.
- The text is plain. Tags such as `[b]` stay as they are.

On invalid input: an unknown placeholder stays in the line as it was typed, so you see the mistake in the picture. An empty text is allowed, then only the lines of the game are there.

### text_scale
`float` **text_scale** = `1.0`
- `void set_text_scale(value: float)`
- `float get_text_scale()`

Makes the letters of box and line larger or smaller, from 0.5 to 4. It does not count for a [scene](#scene). On invalid input: another number or `NAN` gives an error and changes nothing.

## Method Descriptions

### draw_overlay
`Error` **draw_overlay**(image: `Image`)

Draws the lines on `image` and changes it. It does not look at [enabled](#enabled), because you ask for it yourself. Calling it twice draws two boxes on top of each other. Returns `OK`, also if there is no line to draw. Size and format of the image stay the same. If it has mipmaps, they are made again. With a [scene](#scene), an image with HDR colors loses what is brighter than white.

| Invalid input | What happens |
|---|---|
| `null` or an empty image | Error, returns `ERR_INVALID_PARAMETER` |
| A compressed image | Error, returns `ERR_UNAVAILABLE`. Call `Image.decompress()` first |
| A side shorter than 96 pixels | Warning, returns `ERR_UNAVAILABLE`. The image stays as it was |
| The engine was built without a text server | Error, returns `ERR_UNAVAILABLE` |

### get_value
`String` **get_value**(name: `String`) const

Returns one value as text, for a script in your [scene](#scene). `name` is a placeholder without braces, such as `"gpu"`, or the name of a line of the game, such as `"Level"`. While a picture is made, all calls give the same values as the picture.

On invalid input: an unknown name gives an empty text, without an error. A line of the game may be missing, for example in the main menu.

**GDScript**
```gdscript
func _ready() -> void:
	$WebIcon.visible = ScreenshotOverlayServer.get_value("os") == "Web"
```

**C#**
```csharp
public override void _Ready()
{
    GetNode<TextureRect>(path: "WebIcon").Visible = ScreenshotOverlayServer.GetValue(name: "os") == "Web";
}
```

### line_remove
`void` **line_remove**(name: `String`)

Removes one line of the game. On invalid input: nothing happens, without an error, if there is no line with this name.

### line_remove_all
`void` **line_remove_all**()

Removes all lines of the game. The lines of [text](#text) stay. No input is invalid.

### line_set
`void` **line_set**(name: `String`, value: `Variant`)

Adds the line "name: value". If the name exists, only its value changes and it keeps its place. Names are compared exactly, so "Seed" and "seed" are two lines.

- **A value**, such as a text, a number or a `Vector2`, is turned into text at once.
- **A `Callable`** without parameters is called each time a picture or a text is made. Its result is the value. If it returns `null` or an empty text, the line is left out of this picture. If its object is gone, the line is removed without an error.

On invalid input: an empty `name` gives an error and changes nothing. With `null` or an empty text as `value`, the line is left out until you set another value.

**GDScript**
```gdscript
ScreenshotOverlayServer.line_set("Seed", world_seed)
ScreenshotOverlayServer.line_set("Position", func(): return $Player.global_position.round())
```

**C#**
```csharp
ScreenshotOverlayServer.LineSet(name: "Seed", value: _worldSeed);
ScreenshotOverlayServer.LineSet(name: "Position", value: Callable.From(func: () => _player.GlobalPosition.Round()));
```

### make_overlay_text
`String` **make_overlay_text**()

Returns all lines as they would be in a picture now, also if [enabled](#enabled) is off. Lines that are too long or too many are not cut. Use it for a bug form. No input is invalid.

**GDScript**
```gdscript
$Info.text = ScreenshotOverlayServer.make_overlay_text()
```

**C#**
```csharp
_info.Text = ScreenshotOverlayServer.MakeOverlayText();
```

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why not in `ScreenshotServer`? | Taking a picture and writing on it are two jobs. You can also draw on a picture from elsewhere. (decided by the agent, 2026-12-20) | `ScreenshotOverlayServer.draw_overlay(minimap)` |
| Why `line_set` and not `set_line`? | All calls for a line start the same, so the completion lists them together. (decided by the agent, 2026-12-20) | `line_set`, `line_remove`, `line_remove_all` |
| Why one method for adding and changing? | A level that starts again does not have to ask whether the line is there. (decided by the agent, 2026-12-20) | `line_set("Level", "Cave")` |
| Why are own lines placeholders only in a scene? | In box and line they come by themselves. A scene has to know where. (decided by the agent, 2026-12-20) | `{Level}` in a `Label` |
| Why are the colors of the box fixed? | White on this box has a contrast of at least 10 to 1 on every background. A scene has its own colors. (decided by the agent, 2026-12-20) | `scene` |
| Why four corners and no free place? | Box and line have four corners. A scene can be anywhere. (decided by me, 2026-12-20) | `corner = CORNER_TOP_RIGHT` |
| Why box, line and scene? | The box works at once, the line covers less, a scene looks like the game. (decided by me, 2026-12-20) | `layout = LAYOUT_LINE` |
| Why does the scene get its values as placeholders? | So it needs no script. (decided by the agent, 2026-12-20) | `{cpu}, {ram}` |
| Why is a new scene made for each picture? | It cannot show old values, and it costs nothing between two pictures. (decided by the agent, 2026-12-20) | `_ready()` runs each time |
| What is in the default text? | Title, engine, processor, graphics card, memory, date and time, in this order. The system is only a placeholder. (decided by me, 2026-12-20) | `{os}` |
| Why is the version of the graphics driver missing? | The first question for it can take seconds, and the game would stand still. (decided by the agent, 2026-12-20) | `line_set("Driver", driver_version)`, asked in a thread |
| Why is there no placeholder for the device model? | On a computer it is the mainboard. Add it yourself if you need it on phones. (decided by the agent, 2026-12-20) | `line_set("Device", OS.get_model_name())` |

## Example
**GDScript**
```gdscript
func _ready() -> void:
	ScreenshotOverlayServer.enabled = true
	ScreenshotOverlayServer.line_set("Level", "Forest")
```

**C#**
```csharp
public override void _Ready()
{
    ScreenshotOverlayServer.Enabled = true;
    ScreenshotOverlayServer.LineSet(name: "Level", value: "Forest");
}
```
## Guides

- [Screenshot Overlays](Screenshot-Overlays)
- [Screenshots](Screenshots)
