# PaintToolbar

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#940](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940)

**Inherits:** [HFlowContainer](https://docs.godotengine.org/en/stable/classes/class_hflowcontainer.html)

Buttons and sliders for tool, brush and color of a canvas.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Theme Properties](#theme-properties)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [canvas](#canvas)<br>
6\. [Decisions](#decisions)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** shows and changes the settings of one [PaintCanvas](Class-PaintCanvas).
- **Does not:** paint (that is [PaintCanvas](Class-PaintCanvas)), list layers (that is [PaintLayerPanel](Class-PaintLayerPanel)), or have undo buttons (that is [PaintEditor](Class-PaintEditor)).
- **Used by:** [PaintEditor](Class-PaintEditor), the scenes of the user.
- **Data model:** [#1284](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1284), none, it keeps only its canvas

## Description

Put it next to a [PaintCanvas](Class-PaintCanvas) when you want your own layout, for example on a phone. It wraps into the width it gets.

- It shows only what the tool needs: hardness for a round brush, "Filled" for shapes, "Tolerance" for fill.
- The color button opens a `ColorPicker`.
- If a script changes the canvas, the buttons follow.

Use it only on the main thread, like every control in the scene tree. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `PaintCanvas` | [canvas](#canvas) = `null` |

## Theme Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `int` | button_size = 34 | Smallest width and height of a button in pixels. Use 44 for touch. A negative number counts as 0. |
| 0.4.0 | `Texture2D` | brush, eraser, line, rectangle, ellipse, fill, pick_color = icons of the 2D editor | Icons of the tools. |

## Property Descriptions

### canvas
`PaintCanvas` **canvas** = `null`
- `void set_canvas(value: PaintCanvas)`
- `PaintCanvas get_paint_canvas()`

The canvas whose settings are shown. You can choose it in the inspector. `null` turns all buttons grey, also after the canvas was freed. No input is invalid.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Can I hide single tools? | Not in this version. A game with few tools builds its own buttons. (decided by the agent, 2026-12-20) | `canvas.tool = PaintCanvas.TOOL_FILL` in your button. |
| Does the toolbar emit signals? | No. The canvas does, so there is one place to listen to. (decided by the agent, 2026-12-20) | `canvas.settings_changed` |

## Example

**GDScript**
```gdscript
$Toolbar.canvas = $Canvas
```

**C#**
```csharp
GetNode<PaintToolbar>(path: "Toolbar").Canvas = GetNode<PaintCanvas>(path: "Canvas");
```

## Guides

- [Paint-On-Textures](Paint-On-Textures)
