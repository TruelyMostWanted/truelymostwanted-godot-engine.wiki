# ScreenshotOverlayServer

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#959](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/959)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes info lines, such as version, date and level, into a corner of a saved picture.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Methods](#methods)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [corner](#corner)<br>
&emsp;6.2\. [enabled](#enabled)<br>
&emsp;6.3\. [text](#text)<br>
&emsp;6.4\. [text_scale](#text_scale)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [draw_overlay](#draw_overlay)<br>
&emsp;7.2\. [line_remove](#line_remove)<br>
&emsp;7.3\. [line_remove_all](#line_remove_all)<br>
&emsp;7.4\. [line_set](#line_set)<br>
&emsp;7.5\. [make_overlay_text](#make_overlay_text)<br>
8\. [Decisions](#decisions)
<!-- /toc -->

## Responsibility

- **Does:** collects the lines and draws them on an [Image](https://docs.godotengine.org/en/stable/classes/class_image.html).
- **Does not:** take or save pictures (that is [ScreenshotServer](Class-ScreenshotServer)), show anything on the screen, or send a report.
- **Used by:** [ScreenshotServer](Class-ScreenshotServer#planned-changes), the user's scripts.
- **Data model:** [#1427](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1427), `ScreenshotOverlayLine`

## Description

Switch it on with [enabled](#enabled) or in the project settings. From then on, every picture of `ScreenshotServer.take_screenshot()` and `take_screen_screenshot()` has a dark box with white lines. The lines are only in the picture. The player never sees them on the screen.

- **Lines of the engine:** [text](#text), with placeholders.
- **Lines of the game:** [line_set](#line_set), below the others, in the order in which they were added.
- **Size:** the letters are 16 pixels high if the shorter side of the picture has 720 pixels. They grow and shrink with it, but never below 8 pixels.
- **Long text:** a line that is too wide goes on in the next one. The box covers at most half of the height. What does not fit is left out, and the last line ends with dots.
- **Font:** the built-in font. Letters that it does not have come from the font of the project, then from the system. The web has no fonts of the system.
- **Clean picture:** `ScreenshotServer.capture_viewport()` and `save_screenshot()` never add lines.

Call everything on the main thread, because a line can call a method of the game. It works the same on all platforms. [draw_overlay](#draw_overlay) and [make_overlay_text](#make_overlay_text) also work without a window.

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

## Tutorials

- [Screenshot Overlays](Screenshot-Overlays)
- [Screenshots](Screenshots)

## Properties

| Type | Name | Default |
|---|---|---|
| `Corner` | [corner](#corner) | `CORNER_BOTTOM_LEFT` |
| `bool` | [enabled](#enabled) | `false` |
| `String` | [text](#text) | see [text](#text) |
| `float` | [text_scale](#text_scale) | `1.0` |

The project settings `display/screenshots/overlay/corner`, `enabled`, `text` and `text_scale` are the start values. A script changes only the running game.

## Methods

| Return | Signature |
|---|---|
| `Error` | [draw_overlay](#draw_overlay)(image: `Image`) |
| `void` | [line_remove](#line_remove)(name: `String`) |
| `void` | [line_remove_all](#line_remove_all)() |
| `void` | [line_set](#line_set)(name: `String`, value: `Variant`) |
| `String` | [make_overlay_text](#make_overlay_text)() |

## Property Descriptions

### corner
`Corner` **corner** = `CORNER_BOTTOM_LEFT`
- `void set_corner(value: Corner)`
- `Corner get_corner()`

The corner of the picture with the box. On invalid input: an unknown number gives an error and changes nothing.

### enabled
`bool` **enabled** = `false`
- `void set_enabled(value: bool)`
- `bool is_enabled()`

If `true`, `ScreenshotServer.take_screenshot()` and `take_screen_screenshot()` draw the lines. No input is invalid.

### text
`String` **text**
- `void set_text(value: String)`
- `String get_text()`

The lines of the engine. One line here is one line in the picture. The default is:

```
{project} {version}
{year}-{month}-{day} {hour}:{minute}:{second}
{os}, {gpu}
{engine}
```

| Placeholder | Example | Meaning |
|---|---|---|
| `{project}` | `Carrot Farm` | Name of the project |
| `{version}` | `1.4.2` | `application/config/version` |
| `{year}`, `{month}`, `{day}`, `{hour}`, `{minute}`, `{second}`, `{millisecond}` | `2026`, `12`, `20`, `18`, `44`, `07`, `042` | Local time, the same as in the file name |
| `{unix}` | `1797788647` | Unix time |
| `{engine}` | `Truely 0.4.0, Godot 4.8-stable` | Version of the engine |
| `{os}` | `Windows 11 (build 26200)` | System and its version. On the web only `Web` |
| `{gpu}` | `NVIDIA GeForce RTX 4070` | Graphics card. Empty without a window. Some browsers give a wrong one |
| `{cpu}` | `AMD Ryzen 7 9800X3D 8-Core Processor` | Processor. Empty on the web |
| `{renderer}` | `forward_plus, vulkan` | Rendering method and driver |
| `{fps}` | `60` | Frames per second |
| `{physics_frame}` | `41820` | Physics frames since the start |

- No placeholder gives the name of the player or the computer, the model of the device, or a folder.
- An empty value takes the spaces and commas before it with it. If all values of a line are empty, the line is left out.
- The text is plain. Tags such as `[b]` stay as they are.

On invalid input: an unknown placeholder stays in the line as it was typed, so you see the mistake in the picture. An empty text is allowed, then only the lines of the game are there.

### text_scale
`float` **text_scale** = `1.0`
- `void set_text_scale(value: float)`
- `float get_text_scale()`

Makes letters and box larger or smaller, from 0.5 to 4. On invalid input: another number or `NAN` gives an error and changes nothing.

## Method Descriptions

### draw_overlay
`Error` **draw_overlay**(image: `Image`)

Draws the lines on `image` and changes it. It does not look at [enabled](#enabled), because you ask for it yourself. Calling it twice draws two boxes on top of each other. Returns `OK`, also if there is no line to draw. Size and format of the image stay the same. If it has mipmaps, they are made again.

| Invalid input | What happens |
|---|---|
| `null` or an empty image | Error, returns `ERR_INVALID_PARAMETER` |
| A compressed image | Error, returns `ERR_UNAVAILABLE`. Call `Image.decompress()` first |
| A side shorter than 96 pixels | Warning, returns `ERR_UNAVAILABLE`. The image stays as it was |
| The engine was built without a text server | Error, returns `ERR_UNAVAILABLE` |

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
| Why are own lines not placeholders? | Then every line would need two places, the script and the settings. (decided by the agent, 2026-12-20) | `line_set("Seed", 48151623)` is enough |
| Why are the colors fixed? | White on this box has a contrast of at least 10 to 1 on every background. (decided by the agent, 2026-12-20) | `corner` and `text_scale` can be changed |
| Why four corners and no free place? | The box grows to the inside from there and always fits. (decided by the agent, 2026-12-20) | `corner = CORNER_TOP_RIGHT` |
| Why is there no placeholder for the device model? | On a computer it is the mainboard. Add it yourself if you need it on phones. (decided by the agent, 2026-12-20) | `line_set("Device", OS.get_model_name())` |
