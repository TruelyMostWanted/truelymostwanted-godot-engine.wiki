# RenderingServer

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#24](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/24)

**Inherits:** Object

Draws everything that is visible, with or without nodes. This page lists only what this fork adds. For the other members, see the [Godot class reference](https://docs.godotengine.org/en/stable/classes/class_renderingserver.html).

<!-- toc -->
**Contents**

1\. [Open Names](#open-names)<br>
2\. [Decisions](#decisions)<br>
&emsp;2.1\. [Why does a forgotten end not draw here?](#why-does-a-forgotten-end-not-draw-here)<br>
3\. [Guides](#guides)<br>
4\. [Planned Changes](#planned-changes)<br>
&emsp;4.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Open Names

- `sky_set_blend(sky, material, weight)`: the proposal of [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011), short and beside `sky_set_material()`. Alternative: `sky_set_blend_material(sky, material, weight)`, which says what is set, as `sky_set_material()` does.

## Decisions


### Why does a forgotten end not draw here?

The server does not know when I am done. A node knows it, because `_draw()` ends.

## Guides

- [Environment transition areas](Environment-Transition-Areas)

## Planned Changes


### Version 0.4.0

Features: [#935](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/935) (Frozen), [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011) (Planned). When a feature is released, its rows and texts move into the sections above.

#### Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [canvas_item_batch_end](#canvas_item_batch_end)(item: `RID`) |
| 0.4.0 | `void` | [canvas_item_batch_start](#canvas_item_batch_start)(item: `RID`) |
| 0.4.0 | `void` | [sky_set_blend](#sky_set_blend)(sky: `RID`, material: `RID`, weight: `float`) |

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

##### sky_set_blend

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

`void` **sky_set_blend**(sky: `RID`, material: `RID`, weight: `float`)

Shows the sky `sky` as a mix of two sky materials: its own, set with `sky_set_material()`, and `material` drawn over it. With a `weight` of `0.0` only its own material is seen, with `1.0` only `material`.

- **Where:** in the background and in the light that comes from the sky. So what the sky lights follows the mix.
- **No mix:** an empty `RID()` as `material` ends the mix. The sky shows its own material, as before the call.
- **A new `material` at weight 0.0:** nothing of it is seen yet, so the light of the sky is not rebuilt and no longer frame comes.
- **Skies that move:** both materials get the same `TIME`, the position and the sun lights. Clouds keep moving in both.
- **Half and quarter resolution:** sky shaders with such passes mix too, in Forward+ and Mobile. Compatibility has no such passes.
- **Renderers:** Forward+, Mobile and Compatibility, also on the web.
- **The name:** it is a proposal, see [Open Names](#open-names).

On invalid input: a `weight` outside of `0.0` to `1.0` is held at the nearer end. If `sky` is not a sky: prints an error, nothing happens.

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

#### Feature #3011

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

**Not to be confused with:**
- `sky_set_material()`: sets the one material of a sky. [sky_set_blend](#sky_set_blend) adds a second one over it, with a weight.
- `environment_set_sky()`: gives an environment its sky. It mixes nothing.
- `BaseMaterial3D.blend_mode`: how a surface is drawn over what lies behind it.
- [canvas_item_batch_start](#canvas_item_batch_start): collects 2D shapes. It has nothing to do with a sky.

##### Responsibility
- **Does:** draws one sky as a mix of two sky materials, in the background and in its light.
- **Does not:** move the weight over time, or mix the other values of a look (that is `transition_to()` of [WorldEnvironment](Class-WorldEnvironment#transition_to)).
- **Used by:** `WorldEnvironment`, on the working sky it owns. My script, when I hold a sky `RID` myself.
- **Data model:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011#issuecomment-8052976906), CONCEPT, section Data.

##### Description
In a game, use [`WorldEnvironment.transition_to()`](Class-WorldEnvironment#transition_to): it mixes the skies of two looks and never touches the `Sky` of the user. The call here is for a sky that I create myself.

**GDScript**
```gdscript
var sky: RID

func _ready() -> void:
	sky = RenderingServer.sky_create()
	RenderingServer.sky_set_material(sky, preload("res://skies/grey.tres").get_rid())
	RenderingServer.sky_set_blend(sky, preload("res://skies/blue.tres").get_rid(), 0.5) # Half grey, half blue.

func _exit_tree() -> void:
	RenderingServer.free_rid(sky)
```

**C#**
```csharp
private Rid _sky;

public override void _Ready()
{
    var grey = GD.Load<Material>(path: "res://skies/grey.tres");
    var blue = GD.Load<Material>(path: "res://skies/blue.tres");
    _sky = RenderingServer.SkyCreate();
    RenderingServer.SkySetMaterial(sky: _sky, material: grey.GetRid());
    RenderingServer.SkySetBlend(sky: _sky, material: blue.GetRid(), weight: 0.5f); // Half grey, half blue.
}

public override void _ExitTree()
{
    RenderingServer.FreeRid(rid: _sky);
}
```

##### Decisions

###### Why does the mix sit on a sky, and not on an environment?

A sky of the user is never mixed: its light would flicker on the way back, and other viewports that show it would see the mix. So the mix needs a sky of its own, and the call belongs to the sky.
