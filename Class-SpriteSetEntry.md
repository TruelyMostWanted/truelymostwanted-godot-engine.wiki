# SpriteSetEntry

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#932](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/932)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One thing that a [SpriteLayer](Class-SpriteLayer) can draw, for example a tree.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [changed()](#changed)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [animation](#animation)<br>
&emsp;5.2\. [material](#material)<br>
&emsp;5.3\. [origin_ratio](#origin_ratio)<br>
&emsp;5.4\. [size](#size)<br>
&emsp;5.5\. [sprite_frames](#sprite_frames)<br>
&emsp;5.6\. [texture](#texture)<br>
&emsp;5.7\. [y_sort_origin](#y_sort_origin)<br>
6\. [Decisions](#decisions)<br>
&emsp;6.1\. [Where does a figure stand by default?](#where-does-a-figure-stand-by-default)<br>
&emsp;6.2\. [Where is the name of an entry?](#where-is-the-name-of-an-entry)<br>
&emsp;6.3\. [How do I take a part of a sheet?](#how-do-i-take-a-part-of-a-sheet)<br>
&emsp;6.4\. [Why both `origin_ratio` and `y_sort_origin`?](#why-both-origin_ratio-and-y_sort_origin)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** says how one figure looks, how large it is and where it stands.
- **Does not:** know its number or other entries (that is [SpriteSet](Class-SpriteSet)), or hold flip, color and animation of a placed sprite (that is [PlacedSprites](Class-PlacedSprites)).
- **Used by:** [SpriteSet](Class-SpriteSet), the Inspector.
- **Data model:** [#1508](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1508), `SpriteSetEntry`.

## Description

Give it an image in `texture`, or animations in `sprite_frames`. An image can be a whole file or an `AtlasTexture` that shows a part of a sheet.

Its name in the dock and for [SpriteSet.find_entry](Class-SpriteSet#find_entry) is `resource_name`, which every resource has.

By default the figure stands in the middle of its lower edge. So a large and a small figure stand on the same ground, and the one further down the screen is in front.

It works the same on all platforms and on the web.


## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `StringName` | [animation](#animation) = `&"default"` |
| 0.4.0 | `Material` | [material](#material) = `null` |
| 0.4.0 | `Vector2` | [origin_ratio](#origin_ratio) = `Vector2(0.5, 1)` |
| 0.4.0 | `Vector2` | [size](#size) = `Vector2(0, 0)` |
| 0.4.0 | `SpriteFrames` | [sprite_frames](#sprite_frames) = `null` |
| 0.4.0 | `Texture2D` | [texture](#texture) = `null` |
| 0.4.0 | `int` | [y_sort_origin](#y_sort_origin) = `0` |

## Signals

### changed()

From `Resource`. Emitted when a value changes, also inside the image or the animations.

## Property Descriptions

### animation
`StringName` **animation** = `&"default"`
- `void set_animation(value: StringName)`
- `StringName get_animation()`

The animation of sprites that name none of their own. If `sprite_frames` does not have it, its first animation is taken. On invalid input: every name is accepted.

### material
`Material` **material** = `null`
- `void set_material(value: Material)`
- `Material get_material()`

The material of all sprites of this entry. `null` uses the one of the layer. Sprites with different materials cost extra draw calls. Every value is valid.

### origin_ratio
`Vector2` **origin_ratio** = `Vector2(0.5, 1)`
- `void set_origin_ratio(value: Vector2)`
- `Vector2 get_origin_ratio()`

The point where the figure stands, as a part of its size. `(0, 0)` is the upper left corner, `(0.5, 1)` the middle of the lower edge. The result is rounded to whole pixels. Values outside 0 to 1 are allowed. On invalid input: `NAN` or infinity changes nothing, with an error.

### size
`Vector2` **size** = `Vector2(0, 0)`
- `void set_size(value: Vector2)`
- `Vector2 get_size()`

The size in pixels. If `x` or `y` is 0, the size of the image is used. On invalid input: a negative number, `NAN` or infinity changes nothing, with an error.

### sprite_frames
`SpriteFrames` **sprite_frames** = `null`
- `void set_sprite_frames(value: SpriteFrames)`
- `SpriteFrames get_sprite_frames()`

The animations. If it is set, `texture` is not drawn. The speed of each animation (`get_animation_speed()`, in frames per second), the duration of each frame (`get_frame_duration()`) and the loop mode (`get_animation_loop_mode()`) come from here. So it looks the same as an `AnimatedSprite2D` with `speed_scale` 1. A single sprite plays faster or slower with [SpriteLayer.set_sprite_animation_speed](Class-SpriteLayer#set_sprite_animation_speed). Every value is valid.

### texture
`Texture2D` **texture** = `null`
- `void set_texture(value: Texture2D)`
- `Texture2D get_texture()`

The image. Without an image and without animations, the sprites of this entry are not drawn. Every value is valid.

### y_sort_origin
`int` **y_sort_origin** = `0`
- `void set_y_sort_origin(value: int)`
- `int get_y_sort_origin()`

Moves the line that decides what is in front, in pixels down from the feet. The same as `y_sort_origin` of a tile. Every number is valid.

## Decisions

### Where does a figure stand by default?

In the middle of its lower edge. Most images are drawn that way, so most entries need no setting. (decided by the agent, 2026-12-20)

```gdscript
entry.origin_ratio = Vector2(0.5, 0.5)  # a coin that lies in the middle of its image
```

### Where is the name of an entry?

In `resource_name`. Every resource has it already, and a second name would only confuse. (decided by the agent, 2026-12-20)

```gdscript
tree.resource_name = "tree"
print(sprites.find_entry("tree"))
```

### How do I take a part of a sheet?

With an `AtlasTexture`, as everywhere in Godot. `SpriteSheet` makes them by name. (decided by the agent, 2026-12-20)

```gdscript
entry.texture = sheet.get_region_texture(&"tree")
```

### Why both `origin_ratio` and `y_sort_origin`?

The first says where the image is, the second what is in front. A flat carpet needs only the second. (decided by the agent, 2026-12-20)

```gdscript
carpet.y_sort_origin = -64  # everyone walks on it
```

## Example
**GDScript**
```gdscript
var soldier := SpriteSetEntry.new()
soldier.resource_name = "soldier"
soldier.sprite_frames = preload("res://soldier_frames.tres")
soldier.animation = &"idle"
soldier.origin_ratio = Vector2(0.5, 0.9)  # 10 % shadow below the feet
```

**C#**
```csharp
var soldier = new SpriteSetEntry();
soldier.ResourceName = "soldier";
soldier.SpriteFrames = GD.Load<SpriteFrames>(path: "res://soldier_frames.tres");
soldier.Animation = "idle";
soldier.OriginRatio = new Vector2(x: 0.5f, y: 0.9f);  // 10 % shadow below the feet
```
## Guides

- [Guide: Free Sprites](Free-Sprites)
