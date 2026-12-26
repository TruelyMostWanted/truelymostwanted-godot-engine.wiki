# TexturePath2D

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#954](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/954)

**Inherits:** [Line2D](https://docs.godotengine.org/en/stable/classes/class_line2d.html) < [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html) < [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) < [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

A texture that lies as a band along the [Path2D](https://docs.godotengine.org/en/stable/classes/class_path2d.html) above it.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [What Applies When](#what-applies-when)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [autoscroll](#autoscroll)<br>
&emsp;5.2\. [scroll_offset](#scroll_offset)<br>
6\. [Decisions](#decisions)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** draws a texture along its parent path, and moves the texture on request.
- **Does not:** hold the curve (that is [Path2D](https://docs.godotengine.org/en/stable/classes/class_path2d.html)), move objects along it (that is [PathFollow2D](https://docs.godotengine.org/en/stable/classes/class_pathfollow2d.html)), draw free points (that is [Line2D](https://docs.godotengine.org/en/stable/classes/class_line2d.html)) or leave a trail (that is [Trail2D](Class-Trail2D)).
- **Used by:** the 2D view of the editor and the user's scripts.
- **Data model:** [#1485](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1485), `TexturePath2D`.


## Description

Add it as a child of a `Path2D` and choose a `texture`. The band has the shape of the path and follows every change, in the editor and in the game.

- **Place:** its transform counts from the path. Several bands can lie on one path.
- **Shader:** `UV.x` runs from 0 to 1 along the path with Stretch, `UV.y` from 0 to 1 across it, also without a texture.
- **Cost:** built once per frame at most, not while hidden.

Width, colors (white by default), texture, joints and caps come from `Line2D`. A `width` that is not finite gives an error, and the old value stays.

Call it from the main thread. It works the same everywhere, also on the web.

**GDScript**
```gdscript
var band := TexturePath2D.new()
band.texture = preload("res://belt.png")
band.texture_mode = Line2D.LINE_TEXTURE_TILE
band.width = 64.0
band.autoscroll = 64.0
$Belt.add_child(band) # Belt is a Path2D.
```

**C#**
```csharp
var band = new TexturePath2D();
band.Texture = GD.Load<Texture2D>(path: "res://belt.png");
band.TextureMode = Line2D.LineTextureMode.Tile;
band.Width = 64.0f;
band.Autoscroll = 64.0f;
GetNode<Path2D>(path: "Belt").AddChild(node: band);
```


## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `float` | [autoscroll](#autoscroll) = `0.0` |
| 0.4.0 | `float` | [scroll_offset](#scroll_offset) = `0.0` |

These properties of a parent class work differently here:

| Property | Here |
|---|---|
| `points`, `closed` | Come from the path. Not shown and not saved. What a script writes there is lost with the next change. |
| `texture_mode` | Default `LINE_TEXTURE_STRETCH` |
| `texture_repeat` | Default `TEXTURE_REPEAT_ENABLED`, Tile needs it |


## What Applies When

| When | What happens |
|---|---|
| `texture_mode` is Stretch | The texture lies once from start to end. |
| `texture_mode` is Tile | It repeats and keeps its proportions. `UV.x` counts the repeats. |
| The path ends at its first point | The band is closed too. A repeated texture is stretched a little, so that it fits a whole number of times. |
| A bend is tighter than half the width | The inside of the band covers itself. That shows only with a transparent texture. |
| The parent is not a `Path2D` | Nothing is drawn. Warning. |
| The path has no curve, fewer than two points or no length | Nothing is drawn. Warning. |
| `texture` is an `AtlasTexture` | The band shows the whole atlas. Warning. |

"Warning" means: the Scene dock shows one at the node. None of these cases prints an error.


## Property Descriptions

### autoscroll
`float` **autoscroll** = `0.0`
- `void set_autoscroll(value: float)`
- `float get_autoscroll()`

Speed of the texture along the path, in pixels per second. A negative value runs backwards. It adds to [scroll_offset](#scroll_offset) every frame. It stands still in the editor and while the node is paused, and goes on while the band is hidden.

On invalid input: a number that is not finite gives an error, and the old value stays.

### scroll_offset
`float` **scroll_offset** = `0.0`
- `void set_scroll_offset(value: float)`
- `float get_scroll_offset()`

How far the texture is moved along the path, in pixels. This is the unit of `PathFollow2D.progress`, so a box with the same value stays at the same place of the belt. It never jumps back to 0, and the picture stays exact after many hours.

Moving does not change the shape of the band. With Stretch, what leaves at the end comes back in at the start.

On invalid input: a number that is not finite gives an error, and the old value stays.


## Decisions

| Question | Decision | Example |
|---|---|---|
| Why this name? | It is the picture along a path. `SpriteSheet.texture_path` is something else, the file of a texture. (decided by me, 2026-12-20) | `TexturePath2D.new()` |
| Why a child of the path? | Band and boxes use the same curve. They cannot drift apart. (decided by the agent, 2026-12-20) | `$Belt.add_child(band)` |
| Why is it a `Line2D`? | Width, joints, caps and colors are there already, as in `Trail2D`. (decided by the agent, 2026-12-20) | `band.width = 64.0` |
| Why two values for moving? | One for a belt that just runs, one for a script or an animation. `Parallax2D` has the same two names. (decided by the agent, 2026-12-20) | `band.scroll_offset = 100.0` |
| Why does the offset not start again at 0? | A box could not use it as its place. (decided by the agent, 2026-12-20) | `box.progress = band.scroll_offset` |


## Guides

- [Texture paths](Texture-Paths)

