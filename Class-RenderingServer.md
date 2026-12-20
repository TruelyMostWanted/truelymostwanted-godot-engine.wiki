# RenderingServer

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#24](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/24)

**Inherits:** Object

Draws everything that is visible, with or without nodes. This page lists only what this fork adds for batches. For the other members, see the [Godot class reference](https://docs.godotengine.org/en/stable/classes/class_renderingserver.html).

<!-- toc -->
**Contents**

1\. [Decisions](#decisions)<br>
&emsp;1.1\. [Why does a forgotten end not draw here?](#why-does-a-forgotten-end-not-draw-here)<br>
2\. [Guides](#guides)<br>
3\. [Planned Changes](#planned-changes)<br>
&emsp;3.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Decisions


### Why does a forgotten end not draw here?

The server does not know when I am done. A node knows it, because `_draw()` ends.

## Guides

- No guide yet.

## Planned Changes


### Version 0.4.0

Features: [#935](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/935) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [canvas_item_batch_end](#canvas_item_batch_end)(item: `RID`) |
| 0.4.0 | `void` | [canvas_item_batch_start](#canvas_item_batch_start)(item: `RID`) |

#### Method Descriptions

##### canvas_item_batch_start
`void` **canvas_item_batch_start**(item: `RID`)

Opens a batch for `item`. Shapes that are added to it are collected until [canvas_item_batch_end](#canvas_item_batch_end), and are not visible before that.

- Inside an open batch: allowed, each start needs its own end.
- Each canvas item has its own batch. Several can be open at the same time.
- `item` is not a canvas item: prints an error, nothing happens.

##### canvas_item_batch_end
`void` **canvas_item_batch_end**(item: `RID`)

Closes the batch of `item` and sends the collected shapes.

- Forgotten: the collected shapes stay invisible. Only nodes close their batch by themselves.
- No open batch, or `item` is not a canvas item: prints an error, the picture stays.
- `canvas_item_clear()` and `free_rid()` throw an open batch away, without an error.

#### Feature #935

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#935](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/935)

##### Responsibility
- **Does:** collects the shapes of one canvas item and sends them as one draw call.
- **Does not:** decide when a node draws (that is [CanvasItem](Class-CanvasItem)).
- **Used by:** `CanvasItem`, and my script when I draw without nodes.
- **Data model:** [#1258](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1258), `CanvasItemBatch`.

##### Description
In a node, use [draw_batch_start](Class-CanvasItem#draw_batch_start) instead. The calls here are for canvas items that I create myself. Which shapes join is listed in [CanvasItem](Class-CanvasItem#description). Works on the web.

**GDScript**
```gdscript
extends Node2D

var item: RID

func _ready() -> void:
	item = RenderingServer.canvas_item_create()
	RenderingServer.canvas_item_set_parent(item, get_canvas_item())
	RenderingServer.canvas_item_batch_start(item)
	for i in 500:
		RenderingServer.canvas_item_add_circle(item, Vector2(i % 25, i / 25) * 24.0, 6.0, Color.GOLD)
	RenderingServer.canvas_item_batch_end(item)

func _exit_tree() -> void:
	RenderingServer.free_rid(item)
```

**C#**
```csharp
using Godot;

public partial class Stars : Node2D
{
    private Rid _item;

    public override void _Ready()
    {
        _item = RenderingServer.CanvasItemCreate();
        RenderingServer.CanvasItemSetParent(item: _item, parent: GetCanvasItem());
        RenderingServer.CanvasItemBatchStart(item: _item);
        for (int i = 0; i < 500; i++)
        {
            var center = new Vector2(x: i % 25, y: i / 25) * 24.0f;
            RenderingServer.CanvasItemAddCircle(item: _item, pos: center, radius: 6.0f, color: Colors.Gold);
        }
        RenderingServer.CanvasItemBatchEnd(item: _item);
    }

    public override void _ExitTree()
    {
        RenderingServer.FreeRid(rid: _item);
    }
}
```

##### Tutorials
- [Draw Batches](Draw-Batches)
