# AnimatedImage

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#931](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/931)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

A GIF or an animated PNG with all its frames.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [data](#data)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [create_sprite_frames](#create_sprite_frames)<br>
&emsp;6.2\. [get_frame_count](#get_frame_count)<br>
&emsp;6.3\. [get_frame_duration](#get_frame_duration)<br>
&emsp;6.4\. [get_frame_image](#get_frame_image)<br>
&emsp;6.5\. [get_length](#get_length)<br>
&emsp;6.6\. [get_loop_count](#get_loop_count)<br>
&emsp;6.7\. [get_size](#get_size)<br>
&emsp;6.8\. [load_from_buffer](#load_from_buffer)<br>
&emsp;6.9\. [load_from_file](#load_from_file)<br>
7\. [Decisions](#decisions)<br>
&emsp;7.1\. [Why two classes?](#why-two-classes)<br>
&emsp;7.2\. [Why no method per format?](#why-no-method-per-format)<br>
&emsp;7.3\. [Why null and not an error code?](#why-null-and-not-an-error-code)<br>
&emsp;7.4\. [Why seconds and not a TimeSpan?](#why-seconds-and-not-a-timespan)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** reads a GIF or an animated PNG and gives its frames and their times.
- **Does not:** play or show anything (that is [AnimatedImageTexture](Class-AnimatedImageTexture)), hold a single picture (that is [Image](https://docs.godotengine.org/en/stable/classes/class_image.html)), or write files.
- **Used by:** `AnimatedImageTexture`, the importers, scripts.
- **Data model:** [#1217](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1217), the packed file and a list of frames.

## Description

`AnimatedImage` is to [AnimatedImageTexture](Class-AnimatedImageTexture) what `Image` is to `ImageTexture`: the data, without a place on the screen. Use it to load a file while the game runs, or to look into one.

Files in your project are imported for you. There you get an `AnimatedImageTexture`, and this class is in its property `animated_image`.

The file stays packed in memory, and a frame is read when you ask for it. The format is found by the first bytes, not by the ending of the name. A file with a single picture works too and has one frame.

A frame time of 10 ms or less becomes 100 ms, as in web browsers. The picture may have at most 4096 x 4096 px.

A GIF with a width or height of 0 is not loaded. What a frame of a GIF has outside of the picture is cut off, also when the first frame is larger than the picture.

If the file is broken after the first frame, the good frames stay and a warning is printed. If not even the first frame can be read, loading fails.

You can load and read frames on a thread. Do not use one object from two threads at the same time. On the web, files can be loaded from `user://` and from the exported game.

**GDScript**

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `PackedByteArray` | [data](#data) = `PackedByteArray()` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `SpriteFrames` | [create_sprite_frames](#create_sprite_frames)() const |
| 0.4.0 | `int` | [get_frame_count](#get_frame_count)() const |
| 0.4.0 | `float` | [get_frame_duration](#get_frame_duration)(frame: `int`) const |
| 0.4.0 | `Image` | [get_frame_image](#get_frame_image)(frame: `int`) const |
| 0.4.0 | `float` | [get_length](#get_length)() const |
| 0.4.0 | `int` | [get_loop_count](#get_loop_count)() const |
| 0.4.0 | `Vector2i` | [get_size](#get_size)() const |
| 0.4.0 | `AnimatedImage` | [load_from_buffer](#load_from_buffer)(buffer: `PackedByteArray`) static |
| 0.4.0 | `AnimatedImage` | [load_from_file](#load_from_file)(path: `String`) static |

## Property Descriptions

### data
`PackedByteArray` **data** = `PackedByteArray()`
- `void set_data(value: PackedByteArray)`
- `PackedByteArray get_data()`

The whole GIF or PNG file, byte for byte. You get a copy. Write it into a file to save the animation again.

Setting it reads the list of frames and emits `changed`. Invalid input: bytes that are no GIF or PNG print an error, and the old content stays. An empty array makes the object empty, without an error.

## Method Descriptions

### create_sprite_frames
`SpriteFrames` **create_sprite_frames**() const

Returns a `SpriteFrames` with one animation named `default`, for `AnimatedSprite2D` and `AnimatedSprite3D`. Every frame keeps its time. All frames are unpacked into sheets of at most 4096 x 4096 px, so this needs much more memory than the texture.

An animation that plays once does not loop. Any other number of plays loops forever, because `SpriteFrames` does not know a number.

Invalid input: an empty object, or frames that need more than 512 MiB, print an error and give `null`.

### get_frame_count
`int` **get_frame_count**() const

Returns the number of frames. A still picture has 1. Takes no input, so nothing can be invalid. An empty object returns 0.

### get_frame_duration
`float` **get_frame_duration**(frame: `int`) const

Returns how long a frame stays, in seconds. The first frame is 0. Invalid input: a frame that does not exist prints an error and returns `0.0`.

### get_frame_image
`Image` **get_frame_image**(frame: `int`) const

Returns the whole picture as it looks at this frame, in the format `Image.FORMAT_RGBA8`. The first frame is 0.

Frames build on the ones before. One after the other is fast, going back reads from the start again. Invalid input: a frame that does not exist prints an error and returns `null`.

### get_length
`float` **get_length**() const

Returns the time of one play in seconds: all frame times together. Takes no input, so nothing can be invalid. An empty object returns `0.0`.

### get_loop_count
`int` **get_loop_count**() const

Returns how often the file wants to be played. `0` means forever, `1` means once. Takes no input, so nothing can be invalid. An empty object returns `0`.

### get_size
`Vector2i` **get_size**() const

Returns width and height in pixels. All frames have this size. Takes no input, so nothing can be invalid. An empty object returns `Vector2i(0, 0)`.

### load_from_buffer
`AnimatedImage` **load_from_buffer**(buffer: `PackedByteArray`) static

Reads a whole GIF or PNG file from memory, for example the body of an `HTTPRequest`. Invalid input: empty or broken bytes, another format, or a picture above 4096 x 4096 px print an error and give `null`.

### load_from_file
`AnimatedImage` **load_from_file**(path: `String`) static

Reads a GIF or PNG file from disk. Use it for files outside the project, such as `user://emotes/wave.gif`. A file of the project is imported: use `load()`, which gives you the texture.

Invalid input: a file that does not exist, and everything that `load_from_buffer()` refuses, print an error and give `null`.

## Decisions

### Why two classes?

Godot does it the same way with `Image` and `ImageTexture`. One object knows the file, many textures can play it at their own time. (decided by the agent, 2026-12-19)

```gdscript
var left := AnimatedImageTexture.create_from_animated_image(fire)
var right := AnimatedImageTexture.create_from_animated_image(fire)
right.current_frame = 5  # the file is in memory once
```

### Why no method per format?

The first bytes say what it is. A player can rename a file, and more formats can follow without a new name. (decided by the agent, 2026-12-19)

```gdscript
AnimatedImage.load_from_buffer(body)  # GIF or PNG
```

### Why null and not an error code?

`Image.load_from_file()` does it too, and one check is enough. The console has the reason. (decided by the agent, 2026-12-19)

```gdscript
if AnimatedImage.load_from_buffer(body) == null:
	$Status.text = "This picture cannot be shown."
```

### Why seconds and not a TimeSpan?

`SpriteFrames`, `AnimatedTexture` and `AudioStream` use seconds as `float`. The numbers fit together without converting. (decided by the agent, 2026-12-19)

```gdscript
await get_tree().create_timer(emote.get_length()).timeout
```

## Example

```gdscript
var emote := AnimatedImage.load_from_file("user://emotes/wave.gif")
if emote == null:
	return  # the reason is in the console
print(emote.get_frame_count(), " frames, ", emote.get_length(), " s")  # 24 frames, 2.4 s
$Emote.texture = AnimatedImageTexture.create_from_animated_image(emote)
```

**C#**
```csharp
AnimatedImage emote = AnimatedImage.LoadFromFile(path: "user://emotes/wave.gif");
if (emote == null)
{
    return;  // the reason is in the console
}
GD.Print(emote.GetFrameCount(), " frames, ", emote.GetLength(), " s");  // 24 frames, 2.4 s
GetNode<TextureRect>(path: "Emote").Texture = AnimatedImageTexture.CreateFromAnimatedImage(animatedImage: emote);
```

## Guides

- [Animated images](Animated-Images)
