# PlacedSprites

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#932](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/932)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The list of what stands where, for one or more [SpriteLayer](Class-SpriteLayer) nodes.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [changed()](#changed)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [resource_local_to_scene](#resource_local_to_scene)<br>
&emsp;6.2\. [sprite_data](#sprite_data)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [add_sprite](#add_sprite)<br>
&emsp;7.2\. [add_sprites](#add_sprites)<br>
&emsp;7.3\. [clear](#clear)<br>
&emsp;7.4\. [get_sprite_animation](#get_sprite_animation)<br>
&emsp;7.5\. [get_sprite_animation_speed](#get_sprite_animation_speed)<br>
&emsp;7.6\. [get_sprite_count](#get_sprite_count)<br>
&emsp;7.7\. [get_sprite_entry](#get_sprite_entry)<br>
&emsp;7.8\. [get_sprite_ids](#get_sprite_ids)<br>
&emsp;7.9\. [get_sprite_modulate](#get_sprite_modulate)<br>
&emsp;7.10\. [get_sprite_position](#get_sprite_position)<br>
&emsp;7.11\. [get_sprite_start_time](#get_sprite_start_time)<br>
&emsp;7.12\. [has_sprite](#has_sprite)<br>
&emsp;7.13\. [is_sprite_flipped_h](#is_sprite_flipped_h)<br>
&emsp;7.14\. [is_sprite_flipped_v](#is_sprite_flipped_v)<br>
&emsp;7.15\. [remove_sprite](#remove_sprite)<br>
&emsp;7.16\. [set_sprite_animation](#set_sprite_animation)<br>
&emsp;7.17\. [set_sprite_entry](#set_sprite_entry)<br>
&emsp;7.18\. [set_sprite_flip_h](#set_sprite_flip_h)<br>
&emsp;7.19\. [set_sprite_flip_v](#set_sprite_flip_v)<br>
&emsp;7.20\. [set_sprite_modulate](#set_sprite_modulate)<br>
&emsp;7.21\. [set_sprite_position](#set_sprite_position)<br>
&emsp;7.22\. [set_sprite_positions](#set_sprite_positions)<br>
8\. [Decisions](#decisions)<br>
&emsp;8.1\. [What is the class called?](#what-is-the-class-called)<br>
&emsp;8.2\. [Is a number used again?](#is-a-number-used-again)<br>
&emsp;8.3\. [How do I move 5,000 soldiers?](#how-do-i-move-5000-soldiers)<br>
&emsp;8.4\. [Can a sprite be turned or scaled?](#can-a-sprite-be-turned-or-scaled)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility


- **Does:** holds each sprite with its position, entry, animation, speed, flip and color, and tells its layers about changes.
- **Does not:** know how an entry looks (that is [SpriteSet](Class-SpriteSet)), and does not draw, keep the time or hide quadrants (that is [SpriteLayer](Class-SpriteLayer)).
- **Used by:** `SpriteLayer.placed_sprites`, the Sprite Layer dock, scripts, save games.
- **Data model:** [#1508](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1508), `PlacedSprites`.

## Description


Every sprite has a number, which `add_sprite()` returns. Keep it to move, change or remove the sprite later. A number is never given to a second sprite of the same list.

All changes of one frame reach the layers together. For many sprites, use the calls with lists: `add_sprites()` and `set_sprite_positions()`.

Each time a scene starts, it gets its own copy, as with [TileMapCells](Class-TileMapCells). So a felled tree stands again when the level starts again. Switch `resource_local_to_scene` off when two running scenes must show the same sprites.

Without a layer, you can fill the list in a background thread. Once a layer in the scene tree shows it, change it only on the main thread. It works the same on all platforms. The web export does it without threads.

## Properties


| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [resource_local_to_scene](#resource_local_to_scene) = `true` (overrides `Resource`) |
| 0.4.0 | `PackedByteArray` | [sprite_data](#sprite_data) = `PackedByteArray()` |

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `int` | [add_sprite](#add_sprite)(position: `Vector2`, entry: `int`, animation: `StringName` = &"", start_time: `float` = 0.0) |
| 0.4.0 | `PackedInt32Array` | [add_sprites](#add_sprites)(positions: `PackedVector2Array`, entry: `int`) |
| 0.4.0 | `void` | [clear](#clear)() |
| 0.4.0 | `StringName` | [get_sprite_animation](#get_sprite_animation)(sprite: `int`) const |
| 0.4.0 | `float` | [get_sprite_animation_speed](#get_sprite_animation_speed)(sprite: `int`) const |
| 0.4.0 | `int` | [get_sprite_count](#get_sprite_count)() const |
| 0.4.0 | `int` | [get_sprite_entry](#get_sprite_entry)(sprite: `int`) const |
| 0.4.0 | `PackedInt32Array` | [get_sprite_ids](#get_sprite_ids)() const |
| 0.4.0 | `Color` | [get_sprite_modulate](#get_sprite_modulate)(sprite: `int`) const |
| 0.4.0 | `Vector2` | [get_sprite_position](#get_sprite_position)(sprite: `int`) const |
| 0.4.0 | `float` | [get_sprite_start_time](#get_sprite_start_time)(sprite: `int`) const |
| 0.4.0 | `bool` | [has_sprite](#has_sprite)(sprite: `int`) const |
| 0.4.0 | `bool` | [is_sprite_flipped_h](#is_sprite_flipped_h)(sprite: `int`) const |
| 0.4.0 | `bool` | [is_sprite_flipped_v](#is_sprite_flipped_v)(sprite: `int`) const |
| 0.4.0 | `void` | [remove_sprite](#remove_sprite)(sprite: `int`) |
| 0.4.0 | `void` | [set_sprite_animation](#set_sprite_animation)(sprite: `int`, animation: `StringName`, start_time: `float` = 0.0) |
| 0.4.0 | `void` | [set_sprite_entry](#set_sprite_entry)(sprite: `int`, entry: `int`) |
| 0.4.0 | `void` | [set_sprite_flip_h](#set_sprite_flip_h)(sprite: `int`, flip_h: `bool`) |
| 0.4.0 | `void` | [set_sprite_flip_v](#set_sprite_flip_v)(sprite: `int`, flip_v: `bool`) |
| 0.4.0 | `void` | [set_sprite_modulate](#set_sprite_modulate)(sprite: `int`, modulate: `Color`) |
| 0.4.0 | `void` | [set_sprite_position](#set_sprite_position)(sprite: `int`, position: `Vector2`) |
| 0.4.0 | `void` | [set_sprite_positions](#set_sprite_positions)(sprites: `PackedInt32Array`, positions: `PackedVector2Array`) |

## Signals


### changed()

From `Resource`. Emitted once at the end of a frame in which sprites changed, however many they were. Layers do not need it, they follow on their own.

## Property Descriptions


### resource_local_to_scene
`bool` **resource_local_to_scene** = `true`
- `void set_local_to_scene(value: bool)`
- `bool is_local_to_scene()`

From `Resource`, where the default is `false`. If `true`, every scene that starts gets its own copy, shared by the layers of that scene. If `false`, all running scenes use the same sprites. Every value is valid.

### sprite_data
`PackedByteArray` **sprite_data** = `PackedByteArray()`
- `void set_sprite_data(value: PackedByteArray)`
- `PackedByteArray get_sprite_data()`

All sprites as bytes, for files and save games. Assigning it replaces all sprites. An empty array removes them all. On invalid input: cut off data or an unknown format changes nothing, with an error.

## Method Descriptions


### add_sprite
`int` **add_sprite**(position: `Vector2`, entry: `int`, animation: `StringName` = &"", start_time: `float` = 0.0)

Adds a sprite and returns its number. `position` is where it stands, in the coordinates of the layer. `entry` is a number of the [SpriteSet](Class-SpriteSet). An empty `animation` is the one of the entry. For `start_time` see [set_sprite_animation](#set_sprite_animation). On invalid input: a negative entry, `NAN` or infinity returns `-1` with an error. An entry that does not exist yet is accepted, and the sprite is drawn once it does.

### add_sprites
`PackedInt32Array` **add_sprites**(positions: `PackedVector2Array`, entry: `int`)

Adds one sprite per position, all with the same entry, and returns their numbers in the same order. On invalid input: a negative entry or one wrong position adds nothing and returns an empty array, with an error.

### clear
`void` **clear**()

Removes all sprites. Takes no input, so nothing can be invalid.

### get_sprite_animation
`StringName` **get_sprite_animation**(sprite: `int`) const

Returns the animation of a sprite, empty if it uses the one of its entry. On invalid input: an unknown sprite returns an empty name, with an error.

### get_sprite_animation_speed
`float` **get_sprite_animation_speed**(sprite: `int`) const

Returns how fast the sprite plays its animation, as a factor on the speed in `SpriteFrames`. It is `1.0` for a new sprite and is set with [SpriteLayer.set_sprite_animation_speed](Class-SpriteLayer#set_sprite_animation_speed). On invalid input: an unknown sprite returns `1.0`, with an error.

### get_sprite_count
`int` **get_sprite_count**() const

Returns how many sprites there are. Takes no input, so nothing can be invalid.

### get_sprite_entry
`int` **get_sprite_entry**(sprite: `int`) const

Returns the number of the entry. On invalid input: an unknown sprite returns `-1`, with an error.

### get_sprite_ids
`PackedInt32Array` **get_sprite_ids**() const

Returns the numbers of all sprites, the one placed first at the start. Takes no input, so nothing can be invalid.

### get_sprite_modulate
`Color` **get_sprite_modulate**(sprite: `int`) const

Returns the color that the image is multiplied with. On invalid input: an unknown sprite returns white, with an error.

### get_sprite_position
`Vector2` **get_sprite_position**(sprite: `int`) const

Returns where the sprite stands. On invalid input: an unknown sprite returns `Vector2(0, 0)`, with an error.

### get_sprite_start_time
`float` **get_sprite_start_time**(sprite: `int`) const

Returns the time at which its animation began, see [set_sprite_animation](#set_sprite_animation). A change of the speed moves it. At speed 0 it is the time that the animation has already played. On invalid input: an unknown sprite returns `0.0`, with an error.

### has_sprite
`bool` **has_sprite**(sprite: `int`) const

Returns `true` if the sprite is in the list. On invalid input: there is none, every number may be asked.

### is_sprite_flipped_h
`bool` **is_sprite_flipped_h**(sprite: `int`) const

Returns `true` if the image is flipped from left to right. On invalid input: an unknown sprite returns `false`, with an error.

### is_sprite_flipped_v
`bool` **is_sprite_flipped_v**(sprite: `int`) const

Returns `true` if the image is flipped from top to bottom. On invalid input: an unknown sprite returns `false`, with an error.

### remove_sprite
`void` **remove_sprite**(sprite: `int`)

Removes a sprite. On invalid input: an unknown sprite changes nothing, with an error.

### set_sprite_animation
`void` **set_sprite_animation**(sprite: `int`, animation: `StringName`, start_time: `float` = 0.0)

Sets the animation and the time at which it began, in seconds of [SpriteLayer.animation_time](Class-SpriteLayer#animation_time). Different times keep a forest from moving in step, negative ones are fine. The speed of the sprite stays as it is. At speed 0, `start_time` is the place in the animation where the sprite stands still. In a running game, [SpriteLayer.play_sprite](Class-SpriteLayer#play_sprite) is easier. An animation that the entry does not have is stored, and the sprite plays the one of its entry. On invalid input: an unknown sprite, `NAN` or infinity changes nothing, with an error.

### set_sprite_entry
`void` **set_sprite_entry**(sprite: `int`, entry: `int`)

Lets the sprite show another entry, for example a burnt tree. On invalid input: an unknown sprite or a negative entry changes nothing, with an error.

### set_sprite_flip_h
`void` **set_sprite_flip_h**(sprite: `int`, flip_h: `bool`)

Flips the image from left to right, around the point where it stands. On invalid input: an unknown sprite changes nothing, with an error.

### set_sprite_flip_v
`void` **set_sprite_flip_v**(sprite: `int`, flip_v: `bool`)

Flips the image from top to bottom, around the point where it stands. On invalid input: an unknown sprite changes nothing, with an error.

### set_sprite_modulate
`void` **set_sprite_modulate**(sprite: `int`, modulate: `Color`)

Multiplies the image with a color, also with its transparency. Each part is kept in 256 steps. On invalid input: parts outside 0 to 1 are cut to this range. An unknown sprite changes nothing, with an error.

### set_sprite_position
`void` **set_sprite_position**(sprite: `int`, position: `Vector2`)

Moves a sprite. On invalid input: an unknown sprite, `NAN` or infinity changes nothing, with an error.

### set_sprite_positions
`void` **set_sprite_positions**(sprites: `PackedInt32Array`, positions: `PackedVector2Array`)

Moves many sprites in one call, the first sprite to the first position and so on. On invalid input: lists of different length, an unknown sprite or a wrong position moves nothing, with an error.

## Decisions


### What is the class called?

`PlacedSprites`, because it holds the sprites that are placed. It is the counterpart of `TileMapCells`. (decided by me, 2026-12-20)

```gdscript
$Trees.placed_sprites = preload("res://forest.tres")
```

### Is a number used again?

No. A script that still remembers a fallen soldier must not move a new one by mistake. (decided by the agent, 2026-12-20)

```gdscript
army.remove_sprite(soldier)
army.has_sprite(soldier)  # false, for ever
```

### How do I move 5,000 soldiers?

With one call. 5,000 single calls from a script take longer than the sorting. (decided by the agent, 2026-12-20)

```gdscript
army.set_sprite_positions(soldiers, positions)
```

### Can a sprite be turned or scaled?

Not yet. My notes name position, entry, animation, start time, flip and color. A second entry with another `size` helps in a few cases. (decided by the agent, 2026-12-20)

```gdscript
small_tree.size = Vector2(32, 48)
```

## Example

**GDScript**
```gdscript
var forest: PlacedSprites = $Trees.placed_sprites
var oak: int = $Trees.sprite_set.find_entry("oak")

var tree := forest.add_sprite(Vector2(320, 200), oak)
forest.set_sprite_modulate(tree, Color.LIGHT_GREEN)
forest.remove_sprite(tree)
```

**C#**
```csharp
var trees = GetNode<SpriteLayer>(path: "Trees");
PlacedSprites forest = trees.PlacedSprites;
int oak = trees.SpriteSet.FindEntry(name: "oak");

int tree = forest.AddSprite(position: new Vector2(x: 320, y: 200), entry: oak);
forest.SetSpriteModulate(sprite: tree, modulate: Colors.LightGreen);
forest.RemoveSprite(sprite: tree);
```

## Guides

- [Guide: Free Sprites](Free-Sprites)
