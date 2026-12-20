# PaintCanvas

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#940](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940)

**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A control that shows a picture and lets the player paint on it.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [settings_changed()](#settings_changed)<br>
&emsp;5.2\. [step_finished(step: `PaintStep`)](#step_finishedstep-paintstep)<br>
6\. [Enumerations](#enumerations)<br>
&emsp;6.1\. [enum Tool](#enum-tool)<br>
7\. [Theme Properties](#theme-properties)<br>
8\. [Property Descriptions](#property-descriptions)<br>
&emsp;8.1\. [active_layer](#active_layer)<br>
&emsp;8.2\. [brush](#brush)<br>
&emsp;8.3\. [color](#color)<br>
&emsp;8.4\. [editable](#editable)<br>
&emsp;8.5\. [fill_tolerance](#fill_tolerance)<br>
&emsp;8.6\. [picture](#picture)<br>
&emsp;8.7\. [shapes_filled](#shapes_filled)<br>
&emsp;8.8\. [tool](#tool)<br>
&emsp;8.9\. [zoom](#zoom)<br>
9\. [Method Descriptions](#method-descriptions)<br>
&emsp;9.1\. [cancel_stroke](#cancel_stroke)<br>
&emsp;9.2\. [get_picture_position](#get_picture_position)<br>
&emsp;9.3\. [show_whole_picture](#show_whole_picture)<br>
10\. [Decisions](#decisions)<br>
11\. [Example](#example)<br>
12\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** shows a picture and turns mouse, pen, touch, keys and gamepad into painting.
- **Does not:** offer buttons for tools (that is [PaintToolbar](Class-PaintToolbar)) or layers (that is [PaintLayerPanel](Class-PaintLayerPanel)), or keep an undo (that is [PaintEditor](Class-PaintEditor) or your `UndoRedo`).
- **Used by:** [PaintToolbar](Class-PaintToolbar), [PaintLayerPanel](Class-PaintLayerPanel), [PaintEditor](Class-PaintEditor), the user's scripts.
- **Data model:** [#1284](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1284), model `PaintCanvas`

## Description

Use the canvas alone when your game has its own buttons, such as a coloring book. [PaintEditor](Class-PaintEditor) is the ready tool with everything around it.

- **Mouse and pen:** drag to paint. Shift makes a straight line or an even shape. Escape cancels the stroke. A pen paints like a mouse, its pressure is not used.
- **View:** the wheel zooms, the middle button or Space and drag moves. A new picture is first shown as a whole.
- **Touch:** one finger paints, two fingers zoom and move. A stroke that has begun is taken back when the second finger comes down.
- **Keyboard and gamepad:** arrows or the left stick move a crosshair, hold Enter or A to paint. Ctrl and arrows or the right stick move the view, `+`, `-` or the shoulder buttons zoom. Tab leaves the canvas, and so does B without a stroke.
- **Hidden layer:** the canvas shows "This layer is hidden." and paints nothing.
- **Screen reader:** reads the tool, the position of the crosshair and the color under it.

Use it only on the main thread, like every control in the scene tree. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `int` | [active_layer](#active_layer) = `0` |
| 0.4.0 | `PaintBrush` | [brush](#brush) = `PaintBrush` |
| 0.4.0 | `Color` | [color](#color) = `Color(0, 0, 0, 1)` |
| 0.4.0 | `bool` | [editable](#editable) = `true` |
| 0.4.0 | `float` | [fill_tolerance](#fill_tolerance) = `0.0` |
| 0.4.0 | `PaintPicture` | [picture](#picture) = `null` |
| 0.4.0 | `bool` | [shapes_filled](#shapes_filled) = `false` |
| 0.4.0 | `Tool` | [tool](#tool) = `TOOL_BRUSH` |
| 0.4.0 | `float` | [zoom](#zoom) = `1.0` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [cancel_stroke](#cancel_stroke)() |
| 0.4.0 | `Vector2i` | [get_picture_position](#get_picture_position)(canvas_position: `Vector2`) const |
| 0.4.0 | `void` | [show_whole_picture](#show_whole_picture)() |

## Signals

### settings_changed()

Emitted when picture, tool, brush, color, active layer or another property changed, by the player or by a script. Buttons use it to show the right state.

### step_finished(step: `PaintStep`)

Emitted when the player has finished a stroke, a shape or a fill. Not emitted for a cancelled stroke, for a fill that changes no pixel, or when a script paints.

## Enumerations

### enum Tool

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `TOOL_BRUSH` | 0 | Paints with the brush. |
| 0.4.0 | `TOOL_ERASER` | 1 | Makes pixels transparent with the brush. |
| 0.4.0 | `TOOL_LINE` | 2 | Draws a straight line. |
| 0.4.0 | `TOOL_RECTANGLE` | 3 | Draws a rectangle, see `shapes_filled`. |
| 0.4.0 | `TOOL_ELLIPSE` | 4 | Draws an ellipse, see `shapes_filled`. |
| 0.4.0 | `TOOL_FILL` | 5 | Fills a connected area, see `fill_tolerance`. |
| 0.4.0 | `TOOL_PICK_COLOR` | 6 | Takes the visible color of a pixel as `color`. A transparent pixel changes nothing. |
| 0.4.0 | `TOOL_MAX` | 7 | Number of tools. |

## Theme Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `StyleBox` | panel = dark area | Background around the picture. |
| 0.4.0 | `StyleBox` | focus = as in `Button` | Frame when the canvas has the focus. |
| 0.4.0 | `Color` | checker_light_color, checker_dark_color = two grays | Pattern behind transparent pixels. |
| 0.4.0 | `Color` | outline_color, outline_shadow_color = white, black | Ring of the brush and crosshair. |
| 0.4.0 | `Font` | font = project font | Text of the messages. |
| 0.4.0 | `int` | font_size = project size | Size of the messages. |

## Property Descriptions

### active_layer
`int` **active_layer** = `0`
- `void set_active_layer(value: int)`
- `int get_active_layer()`

The layer that is painted on, 0 is the lowest. If layers disappear, it goes to the nearest one left. On invalid input: a layer that does not exist gives an error in the console and changes nothing.

### brush
`PaintBrush` **brush** = `PaintBrush`
- `void set_brush(value: PaintBrush)`
- `PaintBrush get_brush()`

The brush for strokes, outlines and the eraser. Each canvas starts with its own. On invalid input: `null` gives a new standard brush.

### color
`Color` **color** = `Color(0, 0, 0, 1)`
- `void set_color(value: Color)`
- `Color get_color()`

The color that is painted with. No input is invalid, values above 1 are cut when painting.

### editable
`bool` **editable** = `true`
- `void set_editable(value: bool)`
- `bool is_editable()`

If `false`, the player can zoom and move but not paint. A script can still paint. No input is invalid.

### fill_tolerance
`float` **fill_tolerance** = `0.0`
- `void set_fill_tolerance(value: float)`
- `float get_fill_tolerance()`

How different a color may be and still be filled, from 0 to 1. On invalid input: a number outside, or `NAN`, gives an error in the console and changes nothing.

### picture
`PaintPicture` **picture** = `null`
- `void set_picture(value: PaintPicture)`
- `PaintPicture get_picture()`

The picture that is shown and painted on. `null` shows an empty area and ignores input. A change of the picture cancels a stroke that has begun. On invalid input: a picture without a layer counts as `null`, with an error in the console.

### shapes_filled
`bool` **shapes_filled** = `false`
- `void set_shapes_filled(value: bool)`
- `bool are_shapes_filled()`

If `true`, rectangle and ellipse are filled, otherwise the brush draws their outline. No input is invalid.

### tool
`Tool` **tool** = `TOOL_BRUSH`
- `void set_tool(value: Tool)`
- `Tool get_tool()`

What the player does with a click or a drag. On invalid input: a number that is no tool gives an error in the console and changes nothing.

### zoom
`float` **zoom** = `1.0`
- `void set_zoom(value: float)`
- `float get_zoom()`

With 1, a pixel of the picture is a pixel of the control. From 0.05 to 64. On invalid input: a number outside takes the nearest allowed one, `NAN` gives an error in the console and changes nothing.

## Method Descriptions

### cancel_stroke
`void` **cancel_stroke**()

Takes back the stroke that the player is drawing. No step is emitted. Call it when your menu closes. Without a stroke, nothing happens. On invalid input: it takes none.

### get_picture_position
`Vector2i` **get_picture_position**(canvas_position: `Vector2`) const

Returns the pixel of the picture under a position of this control, for example under the mouse. On invalid input: without a picture it returns `(-1, -1)`. A position next to the picture gives a pixel outside it.

### show_whole_picture
`void` **show_whole_picture**()

Zooms and moves so that the whole picture is visible in the middle. Without a picture, nothing happens. On invalid input: it takes none.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why one property `tool`? | Only one tool is active at a time. (decided by the agent, 2026-12-20) | `canvas.tool = PaintCanvas.TOOL_ERASER` |
| Does the canvas undo by itself? | No. The editor and a game have different kinds of undo. (decided by the agent, 2026-12-20) | `canvas.step_finished.connect(...)` |
| Does a change by a script emit `step_finished`? | No, as in `ColorPicker`. (decided by the agent, 2026-12-20) | A scratch by an enemy is not undone by the player. |
| What is the name of the enum in C#? | `ToolEnum`, because the property already has the name `Tool`. (decided by the agent, 2026-12-20) | `PaintCanvas.ToolEnum.Fill` |

## Example

**GDScript**
```gdscript
@onready var canvas: PaintCanvas = $Canvas

func _ready() -> void:
	var dragon: Texture2D = load("res://coloring/dragon.png")
	canvas.picture = PaintPicture.create_from_image(dragon.get_image())
	canvas.tool = PaintCanvas.TOOL_FILL
	canvas.color = Color.RED
	canvas.step_finished.connect(_on_step_finished)
```

**C#**
```csharp
public override void _Ready()
{
    var canvas = GetNode<PaintCanvas>(path: "Canvas");
    var dragon = GD.Load<Texture2D>(path: "res://coloring/dragon.png");
    canvas.Picture = PaintPicture.CreateFromImage(image: dragon.GetImage());
    canvas.Tool = PaintCanvas.ToolEnum.Fill;
    canvas.Color = Colors.Red;
    canvas.StepFinished += OnStepFinished;
}
```

## Guides

- [Paint-On-Textures](Paint-On-Textures)
