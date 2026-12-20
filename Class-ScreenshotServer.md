# ScreenshotServer

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#237](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/237) [!238](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/238)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Takes screenshots of viewports and screens and saves them with the project's folder and file name pattern.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [screenshot_saved(path: `String`, image: `Image`)](#screenshot_savedpath-string-image-image)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [capture_screen](#capture_screen)<br>
&emsp;5.2\. [capture_viewport](#capture_viewport)<br>
&emsp;5.3\. [make_screenshot_path](#make_screenshot_path)<br>
&emsp;5.4\. [save_screenshot](#save_screenshot)<br>
&emsp;5.5\. [take_screen_screenshot](#take_screen_screenshot)<br>
&emsp;5.6\. [take_screenshot](#take_screenshot)<br>
6\. [Planned changes](#planned-changes)<br>
7\. [Planned changes](#planned-changes-1)
<!-- /toc -->

## Description

One call takes a screenshot of the main window and saves it to `ProjectSettings.display/screenshots/folder` with the file name pattern `ProjectSettings.display/screenshots/file_name` in `ProjectSettings.display/screenshots/format`. No screenshot is overwritten. `capture_viewport()` and `capture_screen()` return the [Image](https://docs.godotengine.org/en/stable/classes/class_image.html) without saving it, for example to show a preview first.

**GDScript**
```gdscript
func _unhandled_input(event):
    if event.is_action_pressed("screenshot"):
        var path = ScreenshotServer.take_screenshot()
        print("Saved ", path)
```

**C#**
```csharp
public override void _UnhandledInput(InputEvent @event)
{
    if (@event.IsActionPressed("screenshot"))
    {
        string path = ScreenshotServer.TakeScreenshot();
        GD.Print("Saved ", path);
    }
}
```

**Note:** A viewport screenshot is the last rendered frame. The headless display server renders nothing, so there is no viewport screenshot in headless mode.

## Tutorials

- [Guide: Screenshots](Screenshots)

## Methods

| Return | Signature |
|---|---|
| `Image` | [capture_screen](#capture_screen)(screen: `int` = `-4`) const |
| `Image` | [capture_viewport](#capture_viewport)(viewport: `Viewport` = `null`) const |
| `String` | [make_screenshot_path](#make_screenshot_path)() const |
| `String` | [save_screenshot](#save_screenshot)(image: `Image`, path: `String` = `""`) |
| `String` | [take_screen_screenshot](#take_screen_screenshot)(screen: `int` = `-4`) |
| `String` | [take_screenshot](#take_screenshot)(viewport: `Viewport` = `null`) |

## Signals

### screenshot_saved(path: `String`, image: `Image`)

Emitted after a screenshot was saved to `path`. `image` is the saved image, for example for a thumbnail.

## Method Descriptions

### capture_screen
`Image` **capture_screen**(screen: `int` = `-4`) const

Returns an image of the screen `screen` (see `DisplayServer.screen_get_image()`), or `null` with an error where screens can't be captured: on the Web, Android, iOS and with Wayland.

### capture_viewport
`Image` **capture_viewport**(viewport: `Viewport` = `null`) const

Returns the last rendered frame of `viewport` as an [Image](https://docs.godotengine.org/en/stable/classes/class_image.html), or of the main window if `viewport` is `null`. Works for [Window](https://docs.godotengine.org/en/stable/classes/class_window.html) and [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) (a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) is only rendered while its `SubViewport.render_target_update_mode` allows it). Returns `null` with an error if there is no image.

### make_screenshot_path
`String` **make_screenshot_path**() const

Returns the path the next screenshot would be saved to: the folder, the file name pattern with the current time, and the format of the project settings, with ` (2)`, ` (3)`, … if the file exists.

### save_screenshot
`String` **save_screenshot**(image: `Image`, path: `String` = `""`)

Saves `image` and returns its path. If `path` is empty, the path comes from `make_screenshot_path()`; otherwise its extension picks the format (`png`, `jpg`/`jpeg` or `webp`) and an existing file is overwritten. Missing folders are created. Emits `screenshot_saved`. Returns an empty string with an error if the image is empty or can't be written.

### take_screen_screenshot
`String` **take_screen_screenshot**(screen: `int` = `-4`)

Captures the screen `screen` with `capture_screen()` and saves it with `save_screenshot()`. Returns the path, or an empty string.

### take_screenshot
`String` **take_screenshot**(viewport: `Viewport` = `null`)

Captures `viewport` (the main window if `null`) with `capture_viewport()` and saves it with `save_screenshot()`. Returns the path, or an empty string.

## Planned changes

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#959](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/959)

Two methods can write info lines into the picture, such as version, date and level. [ScreenshotOverlayServer](Class-ScreenshotOverlayServer) draws them. No name and no parameter changes.

| Method | With `ScreenshotOverlayServer.enabled` |
|---|---|
| [take_screenshot](#take_screenshot), [take_screen_screenshot](#take_screen_screenshot) | The saved picture has the lines. The image in [screenshot_saved](#screenshot_savedpath-string-image-image) has them too. |
| [capture_viewport](#capture_viewport), [capture_screen](#capture_screen), [save_screenshot](#save_screenshot) | No lines, as before. |

- The switch is off at first. Then every file is the same as before.
- The lines and the file name show the same second.
- If the lines cannot be drawn, there is an error or a warning, and the picture is saved without them.

**GDScript**
```gdscript
ScreenshotOverlayServer.enabled = true
var path := ScreenshotServer.take_screenshot()
```

**C#**
```csharp
ScreenshotOverlayServer.Enabled = true;
string path = ScreenshotServer.TakeScreenshot();
```

Guide: [Screenshot Overlays](Screenshot-Overlays).

## Planned changes

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#959](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/959)

Two methods can write info lines into the picture, such as version, date and level. [ScreenshotOverlayServer](Class-ScreenshotOverlayServer) draws them, as a box, as one line or with a scene of your own. No name and no parameter changes.

| Method | With `ScreenshotOverlayServer.enabled` |
|---|---|
| [take_screenshot](#take_screenshot), [take_screen_screenshot](#take_screen_screenshot) | The saved picture has the lines. The image in [screenshot_saved](#screenshot_savedpath-string-image-image) has them too. |
| [capture_viewport](#capture_viewport), [capture_screen](#capture_screen), [save_screenshot](#save_screenshot) | No lines, as before. |

- The switch is off at first. Then every file is the same as before.
- The calls return the path as before, also with a scene. The file is complete then.
- The lines and the file name show the same second.
- If a scene cannot be drawn, the picture gets the box. If the lines cannot be drawn, there is an error or a warning, and the picture is saved without them.

**GDScript**
```gdscript
ScreenshotOverlayServer.enabled = true
var path := ScreenshotServer.take_screenshot()
```

**C#**
```csharp
ScreenshotOverlayServer.Enabled = true;
string path = ScreenshotServer.TakeScreenshot();
```

Guide: [Screenshot Overlays](Screenshot-Overlays).
