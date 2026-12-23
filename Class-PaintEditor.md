# PaintEditor

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#940](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940)

**Inherits:** [PanelContainer](https://docs.godotengine.org/en/stable/classes/class_panelcontainer.html)

The ready paint tool: toolbar, canvas, layers and undo.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [step_finished(step: `PaintStep`)](#step_finishedstep-paintstep)<br>
6\. [Theme Properties](#theme-properties)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [history_enabled](#history_enabled)<br>
&emsp;7.2\. [layers_visible](#layers_visible)<br>
&emsp;7.3\. [picture](#picture)<br>
&emsp;7.4\. [undo_memory_limit](#undo_memory_limit)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [get_paint_canvas](#get_paint_canvas)<br>
&emsp;8.2\. [get_undo_redo](#get_undo_redo)<br>
9\. [Decisions](#decisions)<br>
10\. [Example](#example)<br>
11\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** puts the three paint controls together and keeps the undo of a game.
- **Does not:** paint (that is [PaintCanvas](Class-PaintCanvas)), save files, or close itself (that is your scene).
- **Used by:** game menus, the paint window of the editor.
- **Data model:** [#1284](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1284), model `PaintEditor`

## Description

Add it to a menu, set [picture](#picture), and the player can paint. Buttons such as Save and Cancel are yours.

- **Parts:** [PaintToolbar](Class-PaintToolbar), [PaintCanvas](Class-PaintCanvas) and [PaintLayerPanel](Class-PaintLayerPanel) are built inside. Reach the canvas with [get_paint_canvas](#get_paint_canvas).
- **Undo:** buttons, Ctrl+Z and Ctrl+Shift+Z. It is a normal `UndoRedo`, see [get_undo_redo](#get_undo_redo).
- **Memory:** the oldest steps go when all steps together need more than [undo_memory_limit](#undo_memory_limit).
- **Another layout:** use the three controls one by one, as the guide shows.

Use it only on the main thread, like every control in the scene tree. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [history_enabled](#history_enabled) = `true` |
| 0.4.0 | `bool` | [layers_visible](#layers_visible) = `true` |
| 0.4.0 | `PaintPicture` | [picture](#picture) = `null` |
| 0.4.0 | `int` | [undo_memory_limit](#undo_memory_limit) = `67108864` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `PaintCanvas` | [get_paint_canvas](#get_paint_canvas)() const |
| 0.4.0 | `UndoRedo` | [get_undo_redo](#get_undo_redo)() const |

## Signals

### step_finished(step: `PaintStep`)

Emitted after every finished change of the player, in the picture or in the layers. With `history_enabled`, the step is already in the history. Not emitted by undo and redo.

## Theme Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `StyleBox` | panel = as in `PanelContainer` | Background. |
| 0.4.0 | `Texture2D` | undo, redo = icons of the editor | Icons of the two buttons. |
| 0.4.0 | `int` | separation = 8 | Space between the parts. A negative number counts as 0. |

## Property Descriptions

### history_enabled
`bool` **history_enabled** = `true`
- `void set_history_enabled(value: bool)`
- `bool is_history_enabled()`

If `false`, there are no undo buttons and no history. `step_finished` still arrives, so you can keep your own. The paint window of the editor uses it that way. No input is invalid.

### layers_visible
`bool` **layers_visible** = `true`
- `void set_layers_visible(value: bool)`
- `bool are_layers_visible()`

If `false`, the list of layers is hidden. No input is invalid.

### picture
`PaintPicture` **picture** = `null`
- `void set_picture(value: PaintPicture)`
- `PaintPicture get_picture()`

The picture to paint on. Setting it clears the undo. On invalid input: a picture without a layer counts as `null`, with an error in the console.

### undo_memory_limit
`int` **undo_memory_limit** = `67108864`
- `void set_undo_memory_limit(value: int)`
- `int get_undo_memory_limit()`

Bytes that all undo steps together may need, 64 MiB at first. The last step is always kept. On invalid input: a negative number gives an error in the console and changes nothing.

## Method Descriptions

### get_paint_canvas
`PaintCanvas` **get_paint_canvas**() const

Returns the canvas inside, to set tool, brush or color. Do not free it. On invalid input: it takes none.

### get_undo_redo
`UndoRedo` **get_undo_redo**() const

Returns the history, for own buttons or to ask `has_undo()`. It belongs to this control, do not free it. It is empty if `history_enabled` is `false`. On invalid input: it takes none.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Are Save and Cancel part of it? | No. Only the game knows where the drawing goes. (decided by the agent, 2026-12-20) | `ResourceSaver.save(editor.picture, "user://shield.res")` |
| Why does the editor window not use this history? | The editor has its own undo for everything. (decided by the agent, 2026-12-20) | `history_enabled = false` |
| Is there a limit for the number of steps? | No, only for the memory. Many short strokes need less than one large fill. (decided by the agent, 2026-12-20) | `editor.undo_memory_limit = 16 * 1024 * 1024` |

## Example

**GDScript**
```gdscript
@onready var editor: PaintEditor = $Editor

func open(picture: PaintPicture) -> void:
	editor.picture = picture.duplicate(true)
	show()
	editor.get_paint_canvas().grab_focus()
```

**C#**
```csharp
public void Open(PaintPicture picture)
{
    var editor = GetNode<PaintEditor>(path: "Editor");
    editor.Picture = (PaintPicture)picture.Duplicate(deep: true);
    Show();
    editor.GetPaintCanvas().GrabFocus();
}
```

## Guides

- [Paint-On-Textures](Paint-On-Textures)
