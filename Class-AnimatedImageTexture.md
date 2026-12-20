# AnimatedImageTexture

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#931](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/931)

**Inherits:** [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html)

A texture that plays a GIF or an animated PNG.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
6\. [Enumerations](#enumerations)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [animated_image](#animated_image)<br>
&emsp;7.2\. [clock](#clock)<br>
&emsp;7.3\. [current_frame](#current_frame)<br>
&emsp;7.4\. [loop_mode](#loop_mode)<br>
&emsp;7.5\. [mipmaps](#mipmaps)<br>
&emsp;7.6\. [paused](#paused)<br>
&emsp;7.7\. [speed_scale](#speed_scale)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [create_from_animated_image](#create_from_animated_image)<br>
&emsp;8.2\. [is_playing](#is_playing)<br>
&emsp;8.3\. [restart](#restart)<br>
9\. [Signal Descriptions](#signal-descriptions)<br>
&emsp;9.1\. [finished](#finished)<br>
10\. [Enumeration Descriptions](#enumeration-descriptions)<br>
&emsp;10.1\. [LoopMode](#loopmode)<br>
11\. [Decisions](#decisions)<br>
&emsp;11.1\. [Why not AnimatedTexture?](#why-not-animatedtexture)<br>
&emsp;11.2\. [Why a clock and not a process mode?](#why-a-clock-and-not-a-process-mode)<br>
&emsp;11.3\. [Why is the property not called image?](#why-is-the-property-not-called-image)<br>
&emsp;11.4\. [When does it start?](#when-does-it-start)<br>
12\. [Example](#example)<br>
13\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** plays an [AnimatedImage](Class-AnimatedImage) on one texture.
- **Does not:** read files (that is [AnimatedImage](Class-AnimatedImage)), play several named animations (that is `SpriteFrames` with `AnimatedSprite2D`), or play sound and long clips (that is [VideoStreamPlayer](Class-VideoStreamPlayer)).
- **Used by:** every node, theme and material with a `Texture2D`, the Inspector.
- **Data model:** [#1217](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1217), the state of one player.

## Description

This is what you get when you put a `.gif`, an `.apng` or an animated `.png` into your project. Use it like any other texture: on a `TextureRect`, a `Sprite2D`, a `Sprite3D`, a button, in a theme or in a material.

It starts by itself when it is used for the first time. All nodes with the same texture show the same frame. For an own time, make a copy with `duplicate()`. The copy starts at frame 0, and the file is in memory only once.

It stops while the game is paused and follows `Engine.time_scale`. Choose another [clock](#clock) to change that.

Only the current and the next frame are unpacked, so a long animation needs as much memory as a short one. Reading a frame costs time instead. If a device is too slow, the animation gets slower and the game does not wait. It also plays while nobody sees it, so set [paused](#paused) for many hidden ones. Above about 480 x 270 px on the web, use a WebM video.

`get_image()` gives the current frame. Lights, decals and the mouse cursor keep the frame of the moment you set them.

Use it on the main thread. Without threads, as on the web, frames are read on the main thread too.

**GDScript**

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `AnimatedImage` | [animated_image](#animated_image) = `null` |
| 0.4.0 | `StringName` | [clock](#clock) = `&"game"` |
| 0.4.0 | `int` | [current_frame](#current_frame) = `0` |
| 0.4.0 | `LoopMode` | [loop_mode](#loop_mode) = `LOOP_FROM_FILE` |
| 0.4.0 | `bool` | [mipmaps](#mipmaps) = `false` |
| 0.4.0 | `bool` | [paused](#paused) = `false` |
| 0.4.0 | `float` | [speed_scale](#speed_scale) = `1.0` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `AnimatedImageTexture` | [create_from_animated_image](#create_from_animated_image)(animated_image: `AnimatedImage`) static |
| 0.4.0 | `bool` | [is_playing](#is_playing)() const |
| 0.4.0 | `void` | [restart](#restart)() |

## Signals

| Signature | Description |
|---|---|
| [finished](#finished)() | The last play has ended. |

## Enumerations

| Version | Enum | Values |
|---|---|---|
| 0.4.0 | [LoopMode](#loopmode) | `LOOP_FROM_FILE`, `LOOP_FOREVER`, `LOOP_ONCE` |

## Property Descriptions

### animated_image
`AnimatedImage` **animated_image** = `null`
- `void set_animated_image(value: AnimatedImage)`
- `AnimatedImage get_animated_image()`

The animation to play. Setting it begins at frame 0. Invalid input: `null` or an empty `AnimatedImage` shows nothing, has the size 0 and gives no error.

### clock
`StringName` **clock** = `&"game"`
- `void set_clock(value: StringName)`
- `StringName get_clock()`

The name of the [TimeServer](Class-TimeServer) clock that gives the time.

- `game`: stops with the game and follows slow motion.
- `always`: runs on while the game is paused, for example in a menu.
- `always_unscaled`: runs on and ignores slow motion.
- Any other clock of `TimeServer` works too, also your own.

Invalid input: an unknown name prints a warning when it starts to play, and the clock `game` is used.

### current_frame
`int` **current_frame** = `0`
- `void set_current_frame(value: int)`
- `int get_current_frame()`

The frame that is shown. Set it to jump. Going back, or far ahead, reads all frames before it and takes longer. It is not saved.

Invalid input: a number outside the animation prints an error, and nothing changes. Without an image it is always 0.

### loop_mode
`LoopMode` **loop_mode** = `LOOP_FROM_FILE`
- `void set_loop_mode(value: LoopMode)`
- `LoopMode get_loop_mode()`

How often it plays. Change it at any time, it counts from the next end. Invalid input: any other number prints an error, and nothing changes.

### mipmaps
`bool` **mipmaps** = `false`
- `void set_mipmaps(value: bool)`
- `bool has_mipmaps()`

Makes smaller versions of every frame, so the picture does not flicker when it is far away in 3D or shown much smaller. Costs a third more memory and some time per frame. Takes `true` or `false`, so nothing can be invalid.

### paused
`bool` **paused** = `false`
- `void set_paused(value: bool)`
- `bool is_paused()`

Holds the current frame. `false` goes on from there. Takes `true` or `false`, so nothing can be invalid.

### speed_scale
`float` **speed_scale** = `1.0`
- `void set_speed_scale(value: float)`
- `float get_speed_scale()`

How fast it plays: `2.0` is twice as fast, `0.0` stands still. The screen shows at most one new frame per game frame. Invalid input: a negative number or `NAN` prints an error, and nothing changes.

## Method Descriptions

### create_from_animated_image
`AnimatedImageTexture` **create_from_animated_image**(animated_image: `AnimatedImage`) static

Creates a texture that plays this animation, with all other properties at their default. Invalid input: `null` or an empty object prints an error and gives `null`.

### is_playing
`bool` **is_playing**() const

Returns `true` while the frames go on. `false` before the first use, while `paused`, after the end, and for a single picture. A paused game does not change it. Takes no input, so nothing can be invalid.

### restart
`void` **restart**()

Goes back to frame 0 and counts the plays anew. If `paused` is set, it shows frame 0 and waits. Takes no input, so nothing can be invalid. Without an image nothing happens.

## Signal Descriptions

### finished
**finished**()

Emitted once when the last frame of the last play was shown for its full time. That frame stays visible. It never comes when the animation plays forever, or for a single picture.

## Enumeration Descriptions

### LoopMode

- `LOOP_FROM_FILE` = 0: as often as the file says, see [AnimatedImage.get_loop_count](Class-AnimatedImage#get_loop_count).
- `LOOP_FOREVER` = 1: again and again.
- `LOOP_ONCE` = 2: one time, then the last frame stays.

## Decisions

### Why not AnimatedTexture?

That class of Godot is deprecated. You fill it by hand with single textures, at most 256, and it does not pause with the game. This one belongs to a file. (decided by the agent, 2026-12-19)

```gdscript
$Sprite2D.texture = load("res://fire.gif")
```

### Why a clock and not a process mode?

A texture is not a node, so it has no process mode. `TimeServer` has the clocks already, and [TimerInfo](Class-TimerInfo) uses the same names. (decided by the agent, 2026-12-19)

```gdscript
loading_spinner.clock = &"always"  # moves in the pause menu
```

### Why is the property not called image?

Every texture has `get_image()`, which gives the picture as `Image`. Two meanings for one name would confuse. (decided by the agent, 2026-12-19)

```gdscript
fire.animated_image  # the animation
fire.get_image()     # the picture of this moment
```

### When does it start?

When it is used for the first time. An explosion that I load early would be over before anybody sees it. (decided by the agent, 2026-12-19)

```gdscript
var explosion: AnimatedImageTexture = preload("res://explosion.gif")  # waits
$Sprite2D.texture = explosion                                         # starts when it is drawn
```

## Example

```gdscript
var fire: AnimatedImageTexture = load("res://fire.gif")
$Sprite2D.texture = fire
fire.speed_scale = 0.5  # half as fast
```

**C#**
```csharp
AnimatedImageTexture fire = GD.Load<AnimatedImageTexture>(path: "res://fire.gif");
GetNode<Sprite2D>(path: "Sprite2D").Texture = fire;
fire.SpeedScale = 0.5f;  // half as fast
```

## Guides

- [Animated images](Animated-Images)
