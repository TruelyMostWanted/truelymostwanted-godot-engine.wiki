# PaintLayerPanel

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#940](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940)

**Inherits:** [VBoxContainer](https://docs.godotengine.org/en/stable/classes/class_vboxcontainer.html)

The list of layers of a picture, with buttons to change it.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [step_finished(step: `PaintStep`)](#step_finishedstep-paintstep)<br>
5\. [Theme Properties](#theme-properties)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [canvas](#canvas)<br>
7\. [Decisions](#decisions)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** shows the layers of the picture of one [PaintCanvas](Class-PaintCanvas), and changes them for the player.
- **Does not:** paint (that is [PaintCanvas](Class-PaintCanvas)), or keep the layers (that is [PaintPicture](Class-PaintPicture)).
- **Used by:** [PaintEditor](Class-PaintEditor), the scenes of the user.
- **Data model:** [#1284](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1284), none, it keeps only its canvas

## Description

Put it next to a [PaintCanvas](Class-PaintCanvas) when you want your own layout. The highest layer is at the top of the list.

- **Buttons:** add, duplicate, remove, move up, move down. They are grey when they cannot work, for example with 16 layers.
- **Per layer:** an eye to hide it, a small preview, the name and the opacity. A double click or F2 renames it.
- **Right click or long press:** Merge Down, Merge All.
- **Below the list:** size and memory of the picture.

Use it only on the main thread, like every control in the scene tree. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `PaintCanvas` | [canvas](#canvas) = `null` |

## Signals

### step_finished(step: `PaintStep`)

Emitted when the player has changed the layers: add, remove, duplicate, move, rename, hide, opacity, merge. Dragging the opacity slider gives one step when it is let go. Choosing another layer is no step.

## Theme Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `int` | button_size = 34 | Smallest width and height of a button in pixels. Use 44 for touch. A negative number counts as 0. |
| 0.4.0 | `int` | row_height = 40 | Height of a layer in pixels. Use 48 for touch. A negative number counts as 0. |
| 0.4.0 | `Texture2D` | add, duplicate, remove, move_up, move_down, visible, hidden = icons of the editor | Icons of the buttons and of the eye. |

## Property Descriptions

### canvas
`PaintCanvas` **canvas** = `null`
- `void set_canvas(value: PaintCanvas)`
- `PaintCanvas get_paint_canvas()`

The canvas whose picture is shown, and whose active layer is chosen here. You can choose it in the inspector. `null` shows an empty list, also after the canvas was freed. No input is invalid.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why a signal of its own? | A game without layers leaves the panel out, and the canvas knows nothing of it. (decided by the agent, 2026-12-20) | Both signals go to the same function. |

## Example

**GDScript**
```gdscript
$Layers.canvas = $Canvas
$Layers.step_finished.connect(_on_step_finished)
```

**C#**
```csharp
var layers = GetNode<PaintLayerPanel>(path: "Layers");
layers.Canvas = GetNode<PaintCanvas>(path: "Canvas");
layers.StepFinished += OnStepFinished;
```

## Guides

- [Paint-On-Textures](Paint-On-Textures)
