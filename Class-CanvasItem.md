# CanvasItem

**Inherits:** Node

Base class of everything that is drawn in 2D, so of `Node2D` and `Control`. This page lists only what this fork adds. For the other members, see the [Godot class reference](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html).

<!-- toc -->
**Contents**

1\. [Planned changes](#planned-changes)<br>
&emsp;1.1\. [Responsibility](#responsibility)<br>
&emsp;1.2\. [Description](#description)<br>
&emsp;1.3\. [Tutorials](#tutorials)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [draw_batch_start](#draw_batch_start)<br>
&emsp;3.2\. [draw_batch_end](#draw_batch_end)<br>
4\. [Decisions](#decisions)<br>
&emsp;4.1\. [Why does a batch not start by itself?](#why-does-a-batch-not-start-by-itself)<br>
&emsp;4.2\. [Why are the calls named like this?](#why-are-the-calls-named-like-this)<br>
&emsp;4.3\. [May a helper function use its own batch?](#may-a-helper-function-use-its-own-batch)
<!-- /toc -->

## Planned changes

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#935](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/935)

### Responsibility

- **Does:** opens and closes a batch while the node draws.
- **Does not:** join the shapes (that is [RenderingServer](Class-RenderingServer)).
- **Used by:** my own `_draw()`.
- **Data model:** [#1258](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1258), `CanvasItemBatch`.

### Description

Shapes between [draw_batch_start](#draw_batch_start) and [draw_batch_end](#draw_batch_end) go to the GPU together. Circles, outlines and lines of different colors then share one draw call. The picture stays the same, and what is drawn later lies on top.

**What joins:**

| Drawn in a batch | What happens |
|---|---|
| `draw_rect()`, `draw_circle()`, `draw_ellipse()`, `draw_polygon()`, `draw_colored_polygon()`, and `draw_primitive()` with 3 or 4 points | Join |
| `draw_line()`, `draw_dashed_line()`, `draw_multiline()`, `draw_polyline()`, `draw_arc()`, `draw_ellipse_arc()` and unfilled shapes, with a width | Join |
| The same without a width (thin lines) | Join each other, but not the shapes above |
| `draw_style_box()` with `StyleBoxFlat` or `StyleBoxLine` | Join |
| Everything with a texture, text, `draw_mesh()`, `draw_multimesh()`, `draw_animation_slice()` | Drawn on their own, in order. The shapes after them start a new draw call |
| `draw_set_transform()`, `draw_set_transform_matrix()` | Work for each shape, without a new draw call |

- Filled rectangles alone and lines alone need only one draw call without a batch too.
- One batch holds the shapes of one node.
- All shapes of a batch are drawn, also those outside the screen.
- A shader on the node sees the same colors and UVs. Two values differ: `VERTEX_ID` counts through the whole batch, and `VERTEX` already contains `draw_set_transform()`.
- Like all drawing, only on the main thread. Works on the web.

**GDScript**
```gdscript
extends Control

func _draw() -> void:
	draw_batch_start()
	for i in 500:
		var center := Vector2(i % 25, i / 25) * 24.0
		draw_circle(center, 6.0, Color.GOLD)
		draw_circle(center, 9.0, Color.WHITE, false, 2.0)
	draw_batch_end()
```

**C#**
```csharp
using Godot;

public partial class StarMap : Control
{
    public override void _Draw()
    {
        DrawBatchStart();
        for (int i = 0; i < 500; i++)
        {
            var center = new Vector2(x: i % 25, y: i / 25) * 24.0f;
            DrawCircle(position: center, radius: 6.0f, color: Colors.Gold);
            DrawCircle(position: center, radius: 9.0f, color: Colors.White, filled: false, width: 2.0f);
        }
        DrawBatchEnd();
    }
}
```

### Tutorials

- [Draw Batches](Draw-Batches)

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [draw_batch_end](#draw_batch_end)() |
| 0.4.0 | `void` | [draw_batch_start](#draw_batch_start)() |

## Method Descriptions

### draw_batch_start
`void` **draw_batch_start**()

Opens a batch. Shapes that follow are collected until [draw_batch_end](#draw_batch_end).

- Inside an open batch: allowed. The shapes join the outer batch, and each start needs its own end.
- Outside of `_draw()`: prints the same error as every draw call, and nothing happens.

### draw_batch_end
`void` **draw_batch_end**()

Closes the batch and sends the collected shapes.

- Forgotten: the batch is closed when the node has finished drawing. The picture is right.
- No open batch: prints the error "There is no open batch. Call draw_batch_start() first." The picture stays.
- Nothing was drawn: nothing happens.
- A shape with wrong values: the same error as without a batch. Only this shape is missing.

## Decisions

### Why does a batch not start by itself?

Every game would change, also one with its own shaders. With two calls I decide where it helps.

### Why are the calls named like this?

Both begin with `draw_batch_`, so the script editor lists them next to each other. "Batch" is the word Godot uses in its project settings ("rendering/2d/batching").

### May a helper function use its own batch?

Yes. It works alone and inside another batch.

```gdscript
var stars: PackedVector2Array = [Vector2(40, 40), Vector2(90, 60)]

func draw_star(center: Vector2) -> void:
	draw_batch_start()
	draw_circle(center, 6.0, Color.GOLD)
	draw_circle(center, 9.0, Color.WHITE, false, 2.0)
	draw_batch_end()

func _draw() -> void:
	draw_batch_start()
	for center in stars:
		draw_star(center) # All stars are still one draw call.
	draw_batch_end()
```
