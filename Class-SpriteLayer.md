# SpriteLayer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#932](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/932)

**Inherits:** [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html) < [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) < [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Draws thousands of sprites at free positions, each sorted by Y with tiles and other nodes.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [animation_finished(sprite: `int`)](#animation_finishedsprite-int)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [animation_time](#animation_time)<br>
&emsp;6.2\. [disabled_quadrants](#disabled_quadrants)<br>
&emsp;6.3\. [first_quadrant](#first_quadrant)<br>
&emsp;6.4\. [placed_sprites](#placed_sprites)<br>
&emsp;6.5\. [quadrant_flip_x](#quadrant_flip_x)<br>
&emsp;6.6\. [quadrant_flip_y](#quadrant_flip_y)<br>
&emsp;6.7\. [quadrant_swap_x_and_y_axis](#quadrant_swap_x_and_y_axis)<br>
&emsp;6.8\. [sprite_set](#sprite_set)<br>
&emsp;6.9\. [y_sort_enabled](#y_sort_enabled)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [get_quadrant_at](#get_quadrant_at)<br>
&emsp;7.2\. [get_quadrant_rect](#get_quadrant_rect)<br>
&emsp;7.3\. [get_sprite_at](#get_sprite_at)<br>
&emsp;7.4\. [get_sprite_rect](#get_sprite_rect)<br>
&emsp;7.5\. [get_sprites_in_rect](#get_sprites_in_rect)<br>
&emsp;7.6\. [is_quadrant_enabled](#is_quadrant_enabled)<br>
&emsp;7.7\. [play_sprite](#play_sprite)<br>
&emsp;7.8\. [set_quadrant_enabled](#set_quadrant_enabled)<br>
&emsp;7.9\. [set_quadrants_enabled](#set_quadrants_enabled)<br>
&emsp;7.10\. [set_sprite_animation_speed](#set_sprite_animation_speed)<br>
8\. [Decisions](#decisions)<br>
&emsp;8.1\. [Why does the order have a limit of 1 pixel?](#why-does-the-order-have-a-limit-of-1-pixel)<br>
&emsp;8.2\. [Is Y-sorting on at first?](#is-y-sorting-on-at-first)<br>
&emsp;8.3\. [Who starts an animation in the game?](#who-starts-an-animation-in-the-game)<br>
&emsp;8.4\. [Can one soldier walk slower than the others?](#can-one-soldier-walk-slower-than-the-others)<br>
&emsp;8.5\. [Why can the speed not be negative?](#why-can-the-speed-not-be-negative)<br>
&emsp;8.6\. [What are the calls for quadrants named?](#what-are-the-calls-for-quadrants-named)<br>
&emsp;8.7\. [Two layers show the same sprites. Do they move in step?](#two-layers-show-the-same-sprites-do-they-move-in-step)<br>
&emsp;8.8\. [Does a large elephant get cut at the edge of a quadrant?](#does-a-large-elephant-get-cut-at-the-edge-of-a-quadrant)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** draws the placed sprites in the right order, plays their animations, hides quadrants and finds sprites.
- **Does not:** hold the list of entries (that is [SpriteSet](Class-SpriteSet)) or the sprites (that is [PlacedSprites](Class-PlacedSprites)), and has no collision or navigation.
- **Used by:** scenes, the Sprite Layer dock, scripts.
- **Data model:** [#1508](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1508), `SpriteLayer`.

## Description

It is the counterpart of [TileMapLayer](Class-TileMapLayer) for figures without a grid. Use it for forests, stones, crowds and units. A figure that needs a script, a collision or child nodes stays a node of its own, and both are sorted together.

**Order.** The parent needs `y_sort_enabled` too, as with a `TileMapLayer`. Sprites whose feet are in the same row of pixels are drawn together. So the order towards other nodes is exact to 1 pixel, and exact on whole pixels. In a layer that is turned, the order follows its own Y axis.

**Speed.** Sprites that stand still cost almost nothing. When one moves, its rows are filled again. So put trees into one layer and soldiers into another, under the same parent. Use one image file for as many entries as possible, because each change of the image costs a draw call.

**Quadrants.** The map is divided into rectangles of the size of `first_quadrant`. A quadrant that is off is not drawn. A sprite belongs to the quadrant where it stands and is hidden as a whole. Its animation goes on.

If the project setting `rendering/2d/snap/snap_2d_transforms_to_pixel` is on, every sprite is drawn on whole pixels.

It works on all platforms and on the web, without threads. Use the node on the main thread only.


## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `float` | [animation_time](#animation_time) = `0.0` |
| 0.4.0 | `Array[Vector2i]` | [disabled_quadrants](#disabled_quadrants) = `[]` |
| 0.4.0 | `Rect2` | [first_quadrant](#first_quadrant) = `Rect2(0, 0, 1024, 1024)` |
| 0.4.0 | `PlacedSprites` | [placed_sprites](#placed_sprites) = `PlacedSprites()` |
| 0.4.0 | `bool` | [quadrant_flip_x](#quadrant_flip_x) = `false` |
| 0.4.0 | `bool` | [quadrant_flip_y](#quadrant_flip_y) = `false` |
| 0.4.0 | `bool` | [quadrant_swap_x_and_y_axis](#quadrant_swap_x_and_y_axis) = `false` |
| 0.4.0 | `SpriteSet` | [sprite_set](#sprite_set) = `null` |
| 0.4.0 | `bool` | [y_sort_enabled](#y_sort_enabled) = `true` (overrides `CanvasItem`) |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Vector2i` | [get_quadrant_at](#get_quadrant_at)(position: `Vector2`) const |
| 0.4.0 | `Rect2` | [get_quadrant_rect](#get_quadrant_rect)(quadrant: `Vector2i`) const |
| 0.4.0 | `int` | [get_sprite_at](#get_sprite_at)(position: `Vector2`) const |
| 0.4.0 | `Rect2` | [get_sprite_rect](#get_sprite_rect)(sprite: `int`) const |
| 0.4.0 | `PackedInt32Array` | [get_sprites_in_rect](#get_sprites_in_rect)(rect: `Rect2`) const |
| 0.4.0 | `bool` | [is_quadrant_enabled](#is_quadrant_enabled)(quadrant: `Vector2i`) const |
| 0.4.0 | `void` | [play_sprite](#play_sprite)(sprite: `int`, animation: `StringName`) |
| 0.4.0 | `void` | [set_quadrant_enabled](#set_quadrant_enabled)(quadrant: `Vector2i`, enabled: `bool`) |
| 0.4.0 | `void` | [set_quadrants_enabled](#set_quadrants_enabled)(quadrants: `Rect2i`, enabled: `bool`) |
| 0.4.0 | `void` | [set_sprite_animation_speed](#set_sprite_animation_speed)(sprite: `int`, speed: `float`) |

## Signals

### animation_finished(sprite: `int`)

Emitted when an animation that plays once shows its last frame to the end. The sprite keeps this frame. Looping animations do not emit it. At half speed it comes after twice the time, at speed 0 not at all. If several layers share the sprites, each one emits it.

## Property Descriptions

### animation_time
`float` **animation_time** = `0.0`
- `void set_animation_time(value: float)`
- `float get_animation_time()`

The clock of all animations in this layer, in seconds. It starts at 0 when the layer enters the scene tree and stands still while the node is paused. It is not saved. For a save game with running animations, keep it next to the sprites and set it again. On invalid input: `NAN` or infinity changes nothing, with an error.

### disabled_quadrants
`Array[Vector2i]` **disabled_quadrants** = `[]`
- `void set_disabled_quadrants(value: Array[Vector2i])`
- `Array[Vector2i] get_disabled_quadrants()`

The quadrants that are off. The getter returns a sorted copy, so assign the array again after a change. On invalid input: double entries are kept once.

### first_quadrant
`Rect2` **first_quadrant** = `Rect2(0, 0, 1024, 1024)`
- `void set_first_quadrant(value: Rect2)`
- `Rect2 get_first_quadrant()`

Place and size of the quadrant (0, 0), in pixels of the layer. All others follow from it in every direction. A change clears `disabled_quadrants` with one warning, because the numbers mean other places now. On invalid input: a size of 0 or less, `NAN` or infinity changes nothing, with an error.

### placed_sprites
`PlacedSprites` **placed_sprites** = `PlacedSprites()`
- `void set_placed_sprites(value: PlacedSprites)`
- `PlacedSprites get_placed_sprites()`

What stands where. A new node gets an empty list of its own. Two layers with the same list show the same sprites. `null` draws nothing. Every value is valid.

### quadrant_flip_x
`bool` **quadrant_flip_x** = `false`
- `void set_quadrant_flip_x(value: bool)`
- `bool is_quadrant_flip_x()`

If `true`, the X numbers of the quadrants run the other way. Works like `TileSet.flip_x`. A change clears `disabled_quadrants`, as for `first_quadrant`. Every value is valid.

### quadrant_flip_y
`bool` **quadrant_flip_y** = `false`
- `void set_quadrant_flip_y(value: bool)`
- `bool is_quadrant_flip_y()`

If `true`, the Y numbers of the quadrants run the other way. Works like `TileSet.flip_y`. A change clears `disabled_quadrants`, as for `first_quadrant`. Every value is valid.

### quadrant_swap_x_and_y_axis
`bool` **quadrant_swap_x_and_y_axis** = `false`
- `void set_quadrant_swap_x_and_y_axis(value: bool)`
- `bool is_quadrant_swap_x_and_y_axis()`

If `true`, X counts downwards and Y to the right. Works like `TileSet.swap_x_and_y_axis`. A change clears `disabled_quadrants`, as for `first_quadrant`. Every value is valid.

### sprite_set
`SpriteSet` **sprite_set** = `null`
- `void set_sprite_set(value: SpriteSet)`
- `SpriteSet get_sprite_set()`

What can be drawn. Without it the layer draws nothing, and the Scene dock shows a warning. Every value is valid.

### y_sort_enabled
`bool` **y_sort_enabled** = `true`
- `void set_y_sort_enabled(value: bool)`
- `bool is_y_sort_enabled()`

From `CanvasItem`, where the default is `false`. If `false`, nothing is sorted: the sprites lie in the order they were placed, and the layer is in front of or behind other nodes as a whole. Every value is valid.

## Method Descriptions

### get_quadrant_at
`Vector2i` **get_quadrant_at**(position: `Vector2`) const

Returns the quadrant of a position in the layer. With `Rect2(0, 0, 400, 250)`, the position (450, 100) is in (1, 0). On invalid input: `NAN` or infinity returns (0, 0), with an error.

### get_quadrant_rect
`Rect2` **get_quadrant_rect**(quadrant: `Vector2i`) const

Returns place and size of a quadrant, in pixels of the layer. On invalid input: there is none, every number may be asked.

### get_sprite_at
`int` **get_sprite_at**(position: `Vector2`) const

Returns the sprite under a position in the layer, the front one if there are several, or `-1`. It looks at the rectangle of the image, also where the image is transparent. Sprites that are not drawn are not found. On invalid input: `NAN` or infinity returns `-1`, with an error.

### get_sprite_rect
`Rect2` **get_sprite_rect**(sprite: `int`) const

Returns the rectangle of the image, in pixels of the layer. On invalid input: an unknown sprite or one without an entry returns `Rect2()`, with an error.

### get_sprites_in_rect
`PackedInt32Array` **get_sprites_in_rect**(rect: `Rect2`) const

Returns all sprites whose image touches the rectangle, the ones at the back first. Sprites that are not drawn are not found. A rectangle with a negative size is turned around. On invalid input: `NAN` or infinity returns an empty array, with an error.

### is_quadrant_enabled
`bool` **is_quadrant_enabled**(quadrant: `Vector2i`) const

Returns `true` if the quadrant is on. All are on at first. On invalid input: there is none, every number may be asked.

### play_sprite
`void` **play_sprite**(sprite: `int`, animation: `StringName`)

Starts an animation from its first frame now, on the clock of this layer. The speed of the sprite stays as it is. If several layers share the sprites, all show it. On invalid input: an unknown sprite or an animation that its entry does not have changes nothing, with an error.

### set_quadrant_enabled
`void` **set_quadrant_enabled**(quadrant: `Vector2i`, enabled: `bool`)

Turns one quadrant on or off. On invalid input: there is none, every number may be asked.

### set_quadrants_enabled
`void` **set_quadrants_enabled**(quadrants: `Rect2i`, enabled: `bool`)

Turns a block of quadrants on or off. `Rect2i(0, 0, 4, 4)` are 16 quadrants. On invalid input: a block without a size changes nothing. A negative size changes nothing, with an error.

### set_sprite_animation_speed
`void` **set_sprite_animation_speed**(sprite: `int`, speed: `float`)

Sets how fast one sprite plays its animations, as a factor on the speed in `SpriteFrames`, like `speed_scale` of `AnimatedSprite2D`. `0.5` is half as fast. `0` lets it stand still, and it goes on from there with the next speed. The picture does not jump. If several layers share the sprites, the speed counts in all of them, but the picture can jump in a layer with another [animation_time](#animation_time). Read it with [PlacedSprites.get_sprite_animation_speed](Class-PlacedSprites#get_sprite_animation_speed). On invalid input: an unknown sprite, a negative speed, `NAN` or infinity changes nothing, with an error.

## Decisions

### Why does the order have a limit of 1 pixel?

Sprites of one pixel row are drawn together. That makes a standing crowd of 10,000 about 10 times faster. On whole pixels the picture is the same as with nodes. (decided by me, 2026-12-20)

```gdscript
army.set_sprite_position(soldier, position.round())  # exact order
```

### Is Y-sorting on at first?

Yes. It is the reason to take this node. Only the parent must be switched on by hand, and the Scene dock says so. (decided by the agent, 2026-12-20)

```gdscript
$World.y_sort_enabled = true  # parent of Trees, Ground and Player
```

### Who starts an animation in the game?

The layer, because it has the clock. `PlacedSprites` only stores when it began. (decided by the agent, 2026-12-20)

```gdscript
$Army.play_sprite(soldier, &"attack")
```

### Can one soldier walk slower than the others?

Yes, with a factor per sprite on top of the speed in `SpriteFrames`. The layer sets it, because it needs its clock to keep the picture from jumping. (decided by me, 2026-12-20)

```gdscript
$Army.set_sprite_animation_speed(soldier, 0.5)  # poisoned
```

### Why can the speed not be negative?

A sprite only stores when its animation began. Backwards, an animation that plays once would have to begin at its end, which needs a rule of its own. (decided by the agent, 2026-12-20)

```gdscript
$Army.set_sprite_animation_speed(soldier, -1.0)  # error, nothing changes
```

### What are the calls for quadrants named?

As on `TileMapLayer`, without the word `rendering`. Tiles have quadrants for the picture and for physics, sprites only for the picture. (decided by me, 2026-12-20)

```gdscript
$Ground.set_rendering_quadrant_enabled(Vector2i(1, 0), false)
$Trees.set_quadrant_enabled(Vector2i(1, 0), false)
```

### Two layers show the same sprites. Do they move in step?

Yes, if they enter the scene together, because each layer has its own clock from then on. Otherwise set the clock of one to the other. (decided by the agent, 2026-12-20)

```gdscript
$Shadow.animation_time = $Army.animation_time
```

### Does a large elephant get cut at the edge of a quadrant?

No. It belongs to the quadrant where its feet are and is hidden as a whole. (decided by the agent, 2026-12-20)

```gdscript
$Trees.set_quadrant_enabled($Trees.get_quadrant_at(position), false)
```

## Example
**GDScript**
```gdscript
extends SpriteLayer

func _ready() -> void:
	var oak := sprite_set.find_entry("oak")
	for i in 5000:
		placed_sprites.add_sprite(Vector2(randf() * 4000.0, randf() * 4000.0), oak)

func _unhandled_input(event: InputEvent) -> void:
	if event.is_action_pressed(&"chop"):
		var tree := get_sprite_at(get_local_mouse_position())
		if tree != -1:
			placed_sprites.remove_sprite(tree)
```

**C#**
```csharp
using Godot;

public partial class Trees : SpriteLayer
{
    public override void _Ready()
    {
        int oak = SpriteSet.FindEntry(name: "oak");
        for (int i = 0; i < 5000; i++)
        {
            PlacedSprites.AddSprite(position: new Vector2(x: GD.Randf() * 4000.0f, y: GD.Randf() * 4000.0f), entry: oak);
        }
    }

    public override void _UnhandledInput(InputEvent @event)
    {
        if (@event.IsActionPressed(action: "chop"))
        {
            int tree = GetSpriteAt(position: GetLocalMousePosition());
            if (tree != -1)
            {
                PlacedSprites.RemoveSprite(sprite: tree);
            }
        }
    }
}
```
## Guides

- [Guide: Free Sprites](Free-Sprites)
