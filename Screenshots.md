# Screenshots

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#237](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/237) [!238](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/238) [!248](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/248) [!250](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/250)

Take a screenshot with one call. `ScreenshotServer` captures the main window, any `Window` or `SubViewport`, or a whole screen, and saves the image to a project-wide folder with a file name pattern. No screenshot is overwritten.

To follow along, open the folder `screenshots/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/screenshots): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order. The scene `scenes/screenshot_demo.tscn` belongs to the examples too.

<!-- toc -->
**Contents**

1\. [Project settings](#project-settings)<br>
2\. [Taking a screenshot](#taking-a-screenshot)<br>
3\. [Capturing without saving](#capturing-without-saving)<br>
4\. [Further](#further)
<!-- /toc -->

## Project settings

Without this, every project writes the same lines: `get_viewport().get_texture().get_image()`, a folder, a unique file name, `save_png()`. `ScreenshotServer` does this with the settings under **Project Settings > Display > Screenshots**:

- `display/screenshots/folder` (default `user://screenshots`): where screenshots are saved (created when needed).
- `display/screenshots/file_name` (default `Screenshot {year}-{month}-{day} {hour}-{minute}-{second}`): file name without extension; also `{millisecond}`, `{unix}`, `{project}`.
- `display/screenshots/format` (default `png`): `png`, `jpg` or `webp`.
- `display/screenshots/quality` (default `0.9`): quality of `jpg` and `webp`.

Characters that are not allowed in file names (such as `:`) become `-`. If a file exists, ` (2)`, ` (3)`, … is added.

The section with its defaults (turn on **Advanced Settings** if it is hidden):

![Project Settings, Display > Screenshots: Folder user://screenshots, File Name, Format png, Quality 0.9](images/Screenshots/ps-display-screenshots.png)

## Taking a screenshot

The image below was saved by the demo scene with `take_screenshot()`.

![A screenshot saved by ScreenshotServer.take_screenshot(): the Godot icon on a blue background and the text "Saved by ScreenshotServer.take_screenshot()"](images/Screenshots/take-screenshot-demo.png)

**GDScript**
```gdscript
func _unhandled_input(event: InputEvent) -> void:
	if event.is_action_pressed("screenshot"):
		var path := ScreenshotServer.take_screenshot()
		print("Saved ", ProjectSettings.globalize_path(path))
```

**C#**
```csharp
public override void _UnhandledInput(InputEvent @event)
{
    if (@event.IsActionPressed("screenshot"))
    {
        string path = ScreenshotServer.TakeScreenshot();
        GD.Print("Saved ", ProjectSettings.GlobalizePath(path));
    }
}
```

**C++ (GDExtension)**
```cpp
void MyGame::_unhandled_input(const Ref<InputEvent> &p_event) {
    if (p_event->is_action_pressed("screenshot")) {
        String path = ScreenshotServer::get_singleton()->take_screenshot();
        UtilityFunctions::print("Saved ", ProjectSettings::get_singleton()->globalize_path(path));
    }
}
```

## Capturing without saving

`capture_viewport()` returns the image of a viewport (the main window if none is given), `capture_screen()` that of a whole screen. Show a preview, crop it, or save it later with `save_screenshot()`. The signal `screenshot_saved` reports every saved screenshot, for example to show a thumbnail.

**GDScript**
```gdscript
var minimap: Image = ScreenshotServer.capture_viewport($MinimapViewport)
$Preview.texture = ImageTexture.create_from_image(minimap)
ScreenshotServer.save_screenshot(minimap, "user://maps/minimap.webp")

ScreenshotServer.screenshot_saved.connect(func(path, image): $Toast.show_saved(path, image))
```

**C#**
```csharp
Image minimap = ScreenshotServer.CaptureViewport(GetNode<SubViewport>("MinimapViewport"));
GetNode<TextureRect>("Preview").Texture = ImageTexture.CreateFromImage(minimap);
ScreenshotServer.SaveScreenshot(minimap, "user://maps/minimap.webp");
```

**C++ (GDExtension)**
```cpp
Ref<Image> minimap = ScreenshotServer::get_singleton()->capture_viewport(get_node<SubViewport>("MinimapViewport"));
ScreenshotServer::get_singleton()->save_screenshot(minimap, "user://maps/minimap.webp");
```

A whole screen: `ScreenshotServer.take_screen_screenshot()` (the screen with the mouse) or `capture_screen(screen_index)`.

## Further

- Class: [ScreenshotServer](Class-ScreenshotServer). Test project: [`screenshots`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/screenshots), demo scene `scenes/screenshot_demo.tscn` (press F12).
- Not covered: video recording (use Godot's movie writer), a built-in hotkey (one line in your input handler, above), cropping, and capturing the UI without the 3D world.

- A viewport screenshot is the last rendered frame. Headless runs render nothing, so there is no viewport screenshot in headless mode.
- Screen screenshots use `DisplayServer.screen_get_image()`: Windows, macOS and Linux with X11. On the Web, Android, iOS and with Wayland, `capture_screen()` returns `null`.
- On the Web, `user://` is stored in the browser (IndexedDB). Offer a download if players should keep the file.

Issue: #237
