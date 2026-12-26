# Paint-On-Textures

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#940](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940)

Paint a texture in the editor, let a player paint one in your game, or paint by script. This page builds a shield: you paint it, the player decorates it, and enemies scratch it. Every name is explained on its class page: [[Class-PaintPicture]], [[Class-PaintLayer]], [[Class-PaintBrush]], [[Class-PaintStep]], [[Class-PaintCanvas]], [[Class-PaintToolbar]], [[Class-PaintLayerPanel]], [[Class-PaintEditor]], [[Class-DrawableTexture2D]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Paint a texture in the editor](#1-paint-a-texture-in-the-editor)<br>
&emsp;3.2\. [2. Show it anywhere](#2-show-it-anywhere)<br>
&emsp;3.3\. [3. Let the player paint](#3-let-the-player-paint)<br>
&emsp;3.4\. [4. Build your own layout](#4-build-your-own-layout)<br>
&emsp;3.5\. [5. Add undo to your own layout](#5-add-undo-to-your-own-layout)<br>
&emsp;3.6\. [6. Paint by script](#6-paint-by-script)<br>
&emsp;3.7\. [7. Use your own brush shape](#7-use-your-own-brush-shape)<br>
&emsp;3.8\. [8. Work with layers](#8-work-with-layers)<br>
&emsp;3.9\. [9. Save and load the drawing](#9-save-and-load-the-drawing)<br>
&emsp;3.10\. [10. Make it fit for touch](#10-make-it-fit-for-touch)<br>
&emsp;3.11\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.12\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

In the inspector, a `DrawableTexture2D` has an "Edit" button:

![Sketch of the inspector: a painted texture, an empty one and a read-only one, each with the Edit button](images/Paint-On-Textures/inspector-edit.png)

It opens the paint window. The sprite in your scene changes while you paint:

![Sketch of the paint window with toolbar, canvas and layers, the dialog for a new picture and the message for float colors](images/Paint-On-Textures/paint-window.png)

In a game, the player sees the same parts in the theme of the game:

![Sketch of a game menu where the player paints a shield](images/Paint-On-Textures/game-paint-shield.png)

<!-- chapter 3: screenshots of the editor window and of the game menu -->

## Data model and files

A picture has layers, and every layer has its own pixels. The lowest layer has number 0.

| Layer | Name | Content |
|---|---|---|
| 2 | Scratches | Red lines, 75 % opacity |
| 1 | Star | A yellow star |
| 0 | Shield | The blue shield |

The picture is saved inside the texture, and the texture in your scene or in an own file. A drawing of the player goes to `user://`:

```
res://shield.tres        DrawableTexture2D with its PaintPicture
user://shield.res        PaintPicture of the player
user://shield.png        flat image without layers
```

## Use it

### 1. Paint a texture in the editor

1. Add a `Sprite2D` named `Shield` and choose **New DrawableTexture2D** for its **Texture**.
2. Click the texture, then **Edit**.
3. Enter 512 x 512 pixels, choose a background and click **Create**.
4. Paint. The tools are brush, eraser, line, rectangle, ellipse, fill and pick color.
5. Add a layer for the star, so you can change it without touching the shield.
6. Close the window and save the scene.

Undo is the undo of the editor: Ctrl+Z takes back a stroke just like a moved node.

### 2. Show it anywhere

A `DrawableTexture2D` is a normal texture. Use it for a sprite, a button, a material or a decal. To share it between scenes, save it as `res://shield.tres` in the menu of the **Texture** property.

### 3. Let the player paint

Build a menu: a `PanelContainer` with a `PaintEditor` named `Editor` and the buttons `Cancel` and `Save`. The player paints on a copy, so **Cancel** has nothing to repair.

**GDScript**
```gdscript
# paint_shield.gd
extends PanelContainer

@onready var editor: PaintEditor = %Editor
var shield: Sprite2D

func open(selected: Sprite2D) -> void:
	shield = selected
	var texture: DrawableTexture2D = shield.texture
	editor.picture = texture.picture.duplicate(true)
	show()
	editor.get_paint_canvas().grab_focus()

func _on_cancel_pressed() -> void:
	hide()

func _on_save_pressed() -> void:
	var texture := DrawableTexture2D.new()
	texture.picture = editor.picture
	shield.texture = texture
	ResourceSaver.save(editor.picture, "user://shield.res")
	hide()
```

**C#**
```csharp
// PaintShield.cs
using Godot;

public partial class PaintShield : PanelContainer
{
    private PaintEditor _editor;
    private Sprite2D _shield;

    public override void _Ready()
    {
        _editor = GetNode<PaintEditor>(path: "%Editor");
    }

    public void Open(Sprite2D selected)
    {
        _shield = selected;
        var texture = (DrawableTexture2D)_shield.Texture;
        _editor.Picture = (PaintPicture)texture.Picture.Duplicate(deep: true);
        Show();
        _editor.GetPaintCanvas().GrabFocus();
    }

    private void OnCancelPressed()
    {
        Hide();
    }

    private void OnSavePressed()
    {
        var texture = new DrawableTexture2D();
        texture.Picture = _editor.Picture;
        _shield.Texture = texture;
        ResourceSaver.Save(resource: _editor.Picture, path: "user://shield.res");
        Hide();
    }
}
```

Connect the `pressed` signals of both buttons in the editor. Does your game need no layers? Set `editor.layers_visible = false`.

### 4. Build your own layout

A coloring book for children needs no sliders. Use only the `PaintCanvas`, and write your own color buttons:

```gdscript
# coloring_book.gd
extends Control

@onready var canvas: PaintCanvas = %Canvas

func _ready() -> void:
	var dragon: Texture2D = load("res://coloring/dragon.png")
	canvas.picture = PaintPicture.create_from_image(dragon.get_image())
	canvas.tool = PaintCanvas.TOOL_FILL
	canvas.fill_tolerance = 0.2

func _on_red_pressed() -> void:
	canvas.color = Color.RED
```

```csharp
// ColoringBook.cs
using Godot;

public partial class ColoringBook : Control
{
    private PaintCanvas _canvas;

    public override void _Ready()
    {
        _canvas = GetNode<PaintCanvas>(path: "%Canvas");
        var dragon = GD.Load<Texture2D>(path: "res://coloring/dragon.png");
        _canvas.Picture = PaintPicture.CreateFromImage(image: dragon.GetImage());
        _canvas.Tool = PaintCanvas.ToolEnum.Fill;
        _canvas.FillTolerance = 0.2f;
    }

    private void OnRedPressed()
    {
        _canvas.Color = Colors.Red;
    }
}
```

If you want tools or layers in another place, add a `PaintToolbar` or a `PaintLayerPanel` and choose the canvas in their **Canvas** property. `canvas.editable = false` only shows the picture.

### 5. Add undo to your own layout

`PaintEditor` has undo already. With a canvas alone, put each finished step into an `UndoRedo`. The change is done when the step arrives, so commit with `false`:

```gdscript
var undo_redo := UndoRedo.new()

func _on_canvas_step_finished(step: PaintStep) -> void:
	undo_redo.create_action(step.get_action_name())
	undo_redo.add_do_method(step.apply)
	undo_redo.add_undo_method(step.revert)
	undo_redo.commit_action(false)

func _on_undo_pressed() -> void:
	undo_redo.undo()

func _exit_tree() -> void:
	undo_redo.free()
```

```csharp
private readonly UndoRedo _undoRedo = new();

private void OnCanvasStepFinished(PaintStep step)
{
    _undoRedo.CreateAction(name: step.GetActionName());
    _undoRedo.AddDoMethod(callable: new Callable(target: step, method: PaintStep.MethodName.Apply));
    _undoRedo.AddUndoMethod(callable: new Callable(target: step, method: PaintStep.MethodName.Revert));
    _undoRedo.CommitAction(execute: false);
}

private void OnUndoPressed()
{
    _undoRedo.Undo();
}

public override void _ExitTree()
{
    _undoRedo.Free();
}
```

Connect `step_finished` of the canvas to it. A `PaintLayerPanel` has the same signal for changes of the layers.

### 6. Paint by script

When an enemy hits the shield, the game draws a scratch on the top layer:

```gdscript
var brush := PaintBrush.new()

func _ready() -> void:
	brush.size = 6
	brush.hardness = 0.5

func scratch(from: Vector2, to: Vector2) -> void:
	var picture: PaintPicture = ($Shield.texture as DrawableTexture2D).picture
	var layer := picture.get_layer(picture.get_layer_count() - 1)
	layer.draw_stroke([from, to], Color(0.1, 0.1, 0.1, 0.8), brush)
```

```csharp
private readonly PaintBrush _brush = new();

public override void _Ready()
{
    _brush.Size = 6;
    _brush.Hardness = 0.5f;
}

public void Scratch(Vector2 from, Vector2 to)
{
    var texture = (DrawableTexture2D)GetNode<Sprite2D>(path: "Shield").Texture;
    PaintLayer layer = texture.Picture.GetLayer(index: texture.Picture.GetLayerCount() - 1);
    layer.DrawStroke(points: new[] { from, to }, color: new Color(r: 0.1f, g: 0.1f, b: 0.1f, a: 0.8f), brush: _brush);
}
```

- The sprite shows the scratch in the next frame.
- The positions are pixels of the picture, not of the screen.
- A script change is no step of the player. Do not scratch a picture while the player paints on it, because undo would bring back pixels from before the scratch.
- Other ways to paint: `erase_stroke()`, `draw_rectangle()`, `fill_rectangle()`, `draw_ellipse()`, `fill_ellipse()`, `fill_area()`.

### 7. Use your own brush shape

Give the brush a picture with transparency. Only its shape counts, the color comes from the player:

```gdscript
var grass := PaintBrush.new()
grass.tip = load("res://brushes/grass.png")
grass.size = 48
grass.spacing = 0.8
editor.get_paint_canvas().brush = grass
```

```csharp
var grass = new PaintBrush();
grass.Tip = GD.Load<Texture2D>(path: "res://brushes/grass.png");
grass.Size = 48;
grass.Spacing = 0.8f;
_editor.GetPaintCanvas().Brush = grass;
```

### 8. Work with layers

```gdscript
var picture := PaintPicture.create(Vector2i(512, 512), Color.STEEL_BLUE)
picture.get_layer(0).resource_name = "Shield"
var scratches := picture.add_layer()
scratches.resource_name = "Scratches"
scratches.opacity = 0.75
```

```csharp
var picture = PaintPicture.Create(size: new Vector2I(x: 512, y: 512), backgroundColor: Colors.SteelBlue);
picture.GetLayer(index: 0).ResourceName = "Shield";
PaintLayer scratches = picture.AddLayer();
scratches.ResourceName = "Scratches";
scratches.Opacity = 0.75f;
```

Every layer needs memory. When a picture is finished, `merge_all_layers()` makes one layer out of all.

### 9. Save and load the drawing

The picture with its layers is a resource. A PNG is for sharing, it has no layers:

```gdscript
ResourceSaver.save(editor.picture, "user://shield.res")
editor.picture.get_image().save_png("user://shield.png")

if ResourceLoader.exists("user://shield.res"):
	var texture := DrawableTexture2D.new()
	texture.picture = load("user://shield.res")
	$Shield.texture = texture
```

```csharp
ResourceSaver.Save(resource: _editor.Picture, path: "user://shield.res");
_editor.Picture.GetImage().SavePng(path: "user://shield.png");

if (ResourceLoader.Exists(path: "user://shield.res"))
{
    var texture = new DrawableTexture2D();
    texture.Picture = GD.Load<PaintPicture>(path: "user://shield.res");
    GetNode<Sprite2D>(path: "Shield").Texture = texture;
}
```

Load only `.res` files that your own game has written. A resource file from another player can contain scripts. To exchange drawings, use PNG and `create_from_image()`.

### 10. Make it fit for touch

![Sketch of the paint tool on a phone with large buttons](images/Paint-On-Textures/paint-touch.png)

One finger paints, two fingers zoom and move. Place toolbar, canvas and layers next to each other and make the buttons larger:

```gdscript
%Toolbar.add_theme_constant_override("button_size", 44)
%Layers.add_theme_constant_override("button_size", 44)
%Layers.add_theme_constant_override("row_height", 48)
```

```csharp
GetNode<PaintToolbar>(path: "%Toolbar").AddThemeConstantOverride(name: "button_size", constant: 44);
GetNode<PaintLayerPanel>(path: "%Layers").AddThemeConstantOverride(name: "button_size", constant: 44);
GetNode<PaintLayerPanel>(path: "%Layers").AddThemeConstantOverride(name: "row_height", constant: 48);
```

### When something goes wrong

| What you see | Why | What to do |
|---|---|---|
| "This layer is hidden." on the canvas | The active layer is not visible | Show it, or choose another layer |
| The player cannot paint, nothing happens | `picture` is `null`, or `editable` is `false` | Set a picture, set `editable` to `true` |
| A message about float colors | The texture has the format RGBAH or RGBAF | Use RGBA8 for painted textures |
| A message that the texture is too large | A side of the drawn texture is above 4096 px | Use a smaller texture |
| A drawing made with `blit_rect()` is gone after loading | Only a `picture` is saved | `texture.picture = PaintPicture.create_from_image(texture.get_image())` |
| A stroke comes back after undo | The step was committed with `true`, or steps were taken back in another order | `commit_action(false)`, and leave the order to `UndoRedo` |
| `create()` gives `null` and an error | A side is below 1 or above 4096 | Use a smaller picture |
| The scene file is very large | The picture is saved as text in it | Save the texture as an own `.res` file |

### C++ (GDExtension)

<!-- chapter 3: C++ example -->

## Example

<!-- chapter 3: link to the shield menu and the coloring book in the test project -->

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, in Compatibility, Mobile and Forward+.
- A picture has up to 4096 x 4096 pixels and 16 layers. On the web and on phones, stay at 1024 x 1024 with 4 layers (16 MiB) or less.
- On the web, files in `user://` are written a moment later. Do not close the page right after saving.
- On a server without graphics, scripts can paint and read the picture with `get_image()`.
- Keyboard and gamepad reach every button and can paint with a crosshair. A screen reader reads tools and layers.
- Video in a texture is planned in [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951).
- Issue: [#940](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940)

## Measurements

Windows 11, editor build, AMD Ryzen 9 9900X, NVIDIA RTX 3080, 2026-12-26. Median of 50 runs, a picture of 2048 x 2048 pixels.

| Case | Expected | Measured: Forward+ | Mobile | Compatibility |
|---|---|---|---|---|
| Send 256 x 256 changed pixels to the texture | at most 0.05 ms | 0.027 ms | 0.026 ms | 0.029 ms |
| Send all 2048 x 2048 pixels, after a large fill | at most 2.4 ms | 1.779 ms | 1.789 ms | 1.910 ms |
| One frame of a stroke, brush of 64 px, 4 layers, only the calculation | no value yet | 0.104 ms | 0.105 ms | 0.104 ms |
