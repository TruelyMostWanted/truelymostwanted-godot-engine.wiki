# Screenshot Overlays

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#959](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/959)

A player sends you a picture of a bug. With an overlay, the picture itself says which version, level and graphics card it was. The lines are only in the saved file, never on the screen. This page adds them to a farm game, first as a box, then with a scene in the look of the game. Every name is explained in [ScreenshotOverlayServer](Class-ScreenshotOverlayServer).

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Switch it on](#1-switch-it-on)<br>
&emsp;4.2\. [2. Choose lines, layout and corner](#2-choose-lines-layout-and-corner)<br>
&emsp;4.3\. [3. Add level and seed](#3-add-level-and-seed)<br>
&emsp;4.4\. [4. Ask for a value that always changes](#4-ask-for-a-value-that-always-changes)<br>
&emsp;4.5\. [5. Use a scene of your own](#5-use-a-scene-of-your-own)<br>
&emsp;4.6\. [6. Save a clean picture](#6-save-a-clean-picture)<br>
&emsp;4.7\. [7. Show the lines in a bug form](#7-show-the-lines-in-a-bug-form)<br>
&emsp;4.8\. [8. Let the player decide](#8-let-the-player-decide)<br>
&emsp;4.9\. [Every picture](#every-picture)<br>
&emsp;4.10\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.11\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| Version, date and level in the pictures of players and testers | This page |
| Only save a picture | `ScreenshotServer.take_screenshot()`, see [Screenshots](Screenshots) |
| Show the version while the game runs, for example in the menu | A `Label` |
| A clean picture for a store page or a photo mode | Step 6 |

## Where you see it

Left is what the player sees, right is the file.

![Sketch of the farm on the screen without lines, the saved file with a dark box in the corner, the eight lines enlarged, and the same values as one line](images/Screenshot-Overlays/screen-and-file.png)

The switch is under **Project Settings > Display > Screenshots**:

![Sketch of the project settings with the section Overlay: Enabled, Text, Layout, Corner, Text Scale, Scene](images/Screenshot-Overlays/project-settings.png)

<!-- chapter 3: screenshot images/Screenshot-Overlays/ps-overlay.png -->

## Data model and files

- Nothing new is saved. Your values are in `project.godot`, the lines of the game live until it ends.
- The example needs:
  - `village.tscn`, a level with the script `village.gd` and a `Player` (Node2D)
  - `overlay_farm.tscn`, the scene that is drawn into the picture (step 5)
  - `report_form.tscn` with the script `report_form.gd`, a `Picture` (TextureRect) and an `Info` (Label)
  - `options.tscn` with the script `options.gd` on a `CheckBox`
  - the action `screenshot` in the input map

## Use it

### 1. Switch it on

1. Open **Project Settings > Display > Screenshots > Overlay** and switch on **Enabled**.
2. Enter the version of your game under **Application > Config > Version**, if it is empty.
3. Take a picture as always:

**GDScript**
```gdscript
extends Node

func _unhandled_input(event: InputEvent) -> void:
	if event.is_action_pressed("screenshot"):
		ScreenshotServer.take_screenshot()
```

**C#**
```csharp
using Godot;

public partial class ScreenshotKey : Node
{
    public override void _UnhandledInput(InputEvent @event)
    {
        if (@event.IsActionPressed(action: "screenshot"))
        {
            ScreenshotServer.TakeScreenshot();
        }
    }
}
```

**C++ (GDExtension)**
```cpp
void ScreenshotKey::_unhandled_input(const Ref<InputEvent> &p_event) {
	if (p_event->is_action_pressed("screenshot")) {
		Object *screenshots = Engine::get_singleton()->get_singleton("ScreenshotServer");
		screenshots->call("take_screenshot");
	}
}
```

Open the file in `user://screenshots`. It has a box with six lines:

```
Carrot Farm 1.4.2
Truely 0.4.0, Godot 4.8-stable
AMD Ryzen 7 7800X3D 8-Core Processor (16 threads)
NVIDIA GeForce RTX 4070
31.15 GiB memory
2026-12-20 18:44:07
```

What a platform does not know is left out. In a web export, processor and memory are missing.

**Only in test versions:** leave **Enabled** off and add an override for the feature `debug` to this setting. Then the lines are in debug exports and in the editor, but not in the game that you sell.

### 2. Choose lines, layout and corner

Change **Text** to what you need. One line there is one line in the picture.

```
{project} {version}
{os}, {gpu}, {renderer}
{fps} FPS, physics frame {physics_frame}
```

- All placeholders are in the [table of the class page](Class-ScreenshotOverlayServer#text). The ones of the file name work too.
- A wrong placeholder stays in the picture as you typed it, so you find it at once.
- **Layout** is a box or one line from left to right. All six values need two rows in a picture of 1280 x 720. Take some out if you want one row.
- **Corner** moves it away from your map or chat. **Text Scale** makes it larger.

![Sketch of box and line in all four corners, a line with four values, and a line in three rows on a phone](images/Screenshot-Overlays/layouts-and-corners.png)

### 3. Add level and seed

Set the lines when a level starts. The same name again changes the value.

**GDScript**
```gdscript
extends Node2D

var world_seed := 48151623

func _ready() -> void:
	ScreenshotOverlayServer.line_set("Level", "Forest")
	ScreenshotOverlayServer.line_set("Seed", world_seed)

func _exit_tree() -> void:
	ScreenshotOverlayServer.line_remove("Level")
	ScreenshotOverlayServer.line_remove("Seed")
```

**C#**
```csharp
using Godot;

public partial class Village : Node2D
{
    private int _worldSeed = 48151623;

    public override void _Ready()
    {
        ScreenshotOverlayServer.LineSet(name: "Level", value: "Forest");
        ScreenshotOverlayServer.LineSet(name: "Seed", value: _worldSeed);
    }

    public override void _ExitTree()
    {
        ScreenshotOverlayServer.LineRemove(name: "Level");
        ScreenshotOverlayServer.LineRemove(name: "Seed");
    }
}
```

**C++ (GDExtension)**
```cpp
void Village::_ready() {
	Object *overlay = Engine::get_singleton()->get_singleton("ScreenshotOverlayServer");
	overlay->call("line_set", "Level", "Forest");
	overlay->call("line_set", "Seed", world_seed);
}

void Village::_exit_tree() {
	Object *overlay = Engine::get_singleton()->get_singleton("ScreenshotOverlayServer");
	overlay->call("line_remove", "Level");
	overlay->call("line_remove", "Seed");
}
```

### 4. Ask for a value that always changes

The position of the player changes in every frame. Give a method instead of a value. It is only called when a picture is taken.

**GDScript**
```gdscript
func _ready() -> void:
	ScreenshotOverlayServer.line_set("Position", get_player_position)

func get_player_position() -> Vector2:
	return $Player.global_position.round()
```

**C#**
```csharp
public override void _Ready()
{
    ScreenshotOverlayServer.LineSet(name: "Position", value: Callable.From(func: GetPlayerPosition));
}

private Vector2 GetPlayerPosition()
{
    return GetNode<Node2D>(path: "Player").GlobalPosition.Round();
}
```

**C++ (GDExtension)**
```cpp
void Village::_ready() {
	Object *overlay = Engine::get_singleton()->get_singleton("ScreenshotOverlayServer");
	overlay->call("line_set", "Position", callable_mp(this, &Village::get_player_position));
}

Vector2 Village::get_player_position() {
	return get_node<Node2D>("Player")->get_global_position().round();
}
```

When the village is gone, this line is gone too. You do not have to remove it. Memory and draw calls work the same way, with a method that returns `Performance.get_monitor()`.

### 5. Use a scene of your own

The scene lies over the whole picture. It can have a logo, your font and your colors.

![Sketch of a saved picture with a bar in the look of the game, the same on a phone, the nodes of the scene and the box as a scene](images/Screenshot-Overlays/own-scene.png)

1. Create a file `overlay_box.tscn` with this text. It looks like the box of the engine, so you have a start:

```
[gd_scene format=3]

[sub_resource type="StyleBoxFlat" id="box"]
content_margin_left = 8.0
content_margin_top = 8.0
content_margin_right = 8.0
content_margin_bottom = 8.0
bg_color = Color(0, 0, 0, 0.75)

[node name="Overlay" type="MarginContainer"]
theme_override_constants/margin_left = 8
theme_override_constants/margin_top = 8
theme_override_constants/margin_right = 8
theme_override_constants/margin_bottom = 8

[node name="Box" type="PanelContainer" parent="."]
layout_mode = 2
size_flags_horizontal = 0
size_flags_vertical = 8
theme_override_styles/panel = SubResource("box")

[node name="Lines" type="Label" parent="Box"]
layout_mode = 2
theme_override_constants/line_spacing = 0
text = "{project} {version}
{engine}
{cpu}
{gpu}
{ram}
{year}-{month}-{day} {hour}:{minute}:{second}
{lines}"
```

2. Save it as `overlay_farm.tscn` and change it like every other scene. Move the box, add a `TextureRect` with your logo, set a theme.
3. Write placeholders into your labels. `{Level}` is the line from step 3, `{lines}` are all lines of the game.
4. Choose the file under **Scene** in the project settings. Or set it in a script:

**GDScript**
```gdscript
ScreenshotOverlayServer.scene = preload("res://overlay_farm.tscn")
```

**C#**
```csharp
ScreenshotOverlayServer.Scene = GD.Load<PackedScene>(path: "res://overlay_farm.tscn");
```

**C++ (GDExtension)**
```cpp
Object *overlay = Engine::get_singleton()->get_singleton("ScreenshotOverlayServer");
Ref<PackedScene> scene = ResourceLoader::get_singleton()->load("res://overlay_farm.tscn");
overlay->set("scene", scene);
```

- Make the scene for 1280 x 720. In a larger picture it grows with it.
- Test an upright phone too. A `HFlowContainer` starts a new row if there is no room.
- In a picture of 320 x 180, small letters cannot be read. Take the box there.
- The scene is made new for each picture and never shown to the player. `_ready()` runs, `_process()` does not.

A script of the scene can ask for single values, for example to show a picture for the web version:

**GDScript**
```gdscript
extends VBoxContainer

func _ready() -> void:
	$WebIcon.visible = ScreenshotOverlayServer.get_value("os") == "Web"
```

**C#**
```csharp
using Godot;

public partial class FarmOverlay : VBoxContainer
{
    public override void _Ready()
    {
        GetNode<TextureRect>(path: "WebIcon").Visible = ScreenshotOverlayServer.GetValue(name: "os") == "Web";
    }
}
```

**C++ (GDExtension)**
```cpp
void FarmOverlay::_ready() {
	Object *overlay = Engine::get_singleton()->get_singleton("ScreenshotOverlayServer");
	String os = overlay->call("get_value", "os");
	get_node<TextureRect>("WebIcon")->set_visible(os == "Web");
}
```

### 6. Save a clean picture

Capture and save in two calls. This never adds lines.

**GDScript**
```gdscript
func take_photo() -> void:
	var image := ScreenshotServer.capture_viewport()
	ScreenshotServer.save_screenshot(image)
```

**C#**
```csharp
public void TakePhoto()
{
    Image image = ScreenshotServer.CaptureViewport();
    ScreenshotServer.SaveScreenshot(image: image);
}
```

**C++ (GDExtension)**
```cpp
void PhotoMode::take_photo() {
	Object *screenshots = Engine::get_singleton()->get_singleton("ScreenshotServer");
	Ref<Image> image = screenshots->call("capture_viewport");
	screenshots->call("save_screenshot", image);
}
```

### 7. Show the lines in a bug form

![Sketch of a bug form with the picture, an option of the player and a photo mode](images/Screenshot-Overlays/game-form-and-option.png)

Take the picture before the form opens, and draw the lines yourself. This also works if the switch is off. The player sees what will be sent.

**GDScript**
```gdscript
extends PanelContainer

func open() -> void:
	var image := ScreenshotServer.capture_viewport()
	if image == null:
		return
	ScreenshotOverlayServer.draw_overlay(image)
	$Picture.texture = ImageTexture.create_from_image(image)
	$Info.text = ScreenshotOverlayServer.make_overlay_text()
	show()
```

**C#**
```csharp
using Godot;

public partial class ReportForm : PanelContainer
{
    public void Open()
    {
        Image image = ScreenshotServer.CaptureViewport();
        if (image == null)
        {
            return;
        }
        ScreenshotOverlayServer.DrawOverlay(image: image);
        GetNode<TextureRect>(path: "Picture").Texture = ImageTexture.CreateFromImage(image: image);
        GetNode<Label>(path: "Info").Text = ScreenshotOverlayServer.MakeOverlayText();
        Show();
    }
}
```

**C++ (GDExtension)**
```cpp
void ReportForm::open() {
	Object *screenshots = Engine::get_singleton()->get_singleton("ScreenshotServer");
	Object *overlay = Engine::get_singleton()->get_singleton("ScreenshotOverlayServer");
	Ref<Image> image = screenshots->call("capture_viewport");
	if (image.is_null()) {
		return;
	}
	overlay->call("draw_overlay", image);
	get_node<TextureRect>("Picture")->set_texture(ImageTexture::create_from_image(image));
	get_node<Label>("Info")->set_text(overlay->call("make_overlay_text"));
	show();
}
```

### 8. Let the player decide

The lines do not tell who the player is. Some players still do not want them in a picture that they share.

**GDScript**
```gdscript
extends CheckBox

func _ready() -> void:
	button_pressed = ScreenshotOverlayServer.enabled
	toggled.connect(func(on: bool): ScreenshotOverlayServer.enabled = on)
```

**C#**
```csharp
using Godot;

public partial class OverlayOption : CheckBox
{
    public override void _Ready()
    {
        ButtonPressed = ScreenshotOverlayServer.Enabled;
        Toggled += on => ScreenshotOverlayServer.Enabled = on;
    }
}
```

**C++ (GDExtension)**
```cpp
void OverlayOption::_ready() {
	Object *overlay = Engine::get_singleton()->get_singleton("ScreenshotOverlayServer");
	set_pressed(overlay->get("enabled"));
	connect("toggled", Callable(overlay, "set_enabled"));
}
```

The game has to save this choice itself, like every other option.

### Every picture

The box is readable on every background. Its size follows the picture.

- Windows, sub viewports and whole screens get the lines, in PNG, JPG and WebP.
- The time in the picture is the same second as in the file name.
- `take_screenshot()` returns the path as before, also with a scene. The file is complete then.
- Box, line and scene also work while the game is paused.

![Sketch of the box on snow, on many colors, in space, in a web export, in pixel art and on a phone](images/Screenshot-Overlays/readable-everywhere.png)

![Sketch of lines without a version, with other letters, with a very long line and with too many lines](images/Screenshot-Overlays/special-lines.png)

### When something goes wrong

![Sketch of the script editor and of the Errors tab with four errors and two warnings](images/Screenshot-Overlays/script-and-errors.png)

| What you see | Why |
|---|---|
| There are no lines in the file | **Enabled** is off, or you capture and save in two calls. |
| `{levl}` is in the picture | This placeholder does not exist. Own lines need no placeholder, use `line_set()`. |
| Processor and memory are missing | A browser does not give them. Some phones and ARM computers do not give the processor. |
| The version is missing | **Application > Config > Version** is empty. |
| The level of the old map is still there | Remove the line when the level ends, or give a method of the level. |
| "The screenshot overlay needs at least 96 x 96" | The picture is too small for text. It is saved without lines. |
| Japanese letters are missing on the web | A browser gives no fonts. Set a font with these letters as **GUI > Theme > Custom Font**. |
| The box is very large in a pixel art game | The picture is as small as your viewport. Use fewer lines, or put it in another corner. |
| The box is there instead of my scene | The console has one message: the file is missing, the root is a 3D node, or there is no window. |
| `{Levl}` is in my scene | There is no line with this name at the moment. Set it when the game starts, with an empty text. |
| The scene is cut off on a phone | Use containers that can break a row, or anchors. |
| The box is there twice | You drew it yourself and then took the picture with the switch on. |

### C++ (GDExtension)

The C++ examples use `call()`, `get()` and the names of the methods. godot-cpp knows `ScreenshotServer` and `ScreenshotOverlayServer` only if you regenerate `extension_api.json` with this engine.

<!-- chapter 3: embed of the C++ example -->

## Example

<!-- chapter 3: embed of the village and the bug form from the test project, GDScript and C# -->

The farm from above: a key takes a picture, the village adds level, seed and position, the saved picture has a bar in the look of the farm, a bug form shows picture and lines, and an option switches them off.

## Further

- Folder, file name and format of the pictures: [Screenshots](Screenshots).
- Works on Windows, Linux, macOS, Android, iOS and the web. On the web the system is only "Web", processor and memory are missing, and some browsers give a wrong graphics card.
- Without a window there is nothing to capture. `draw_overlay()` still works on a picture that you have, with the box.
- Issue: [#959](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/959)

## Measurements

<!-- chapter 3: time of the lines against the time of saving -->
