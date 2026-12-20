# VideoStreamPlayer

> [!IMPORTANT]
> **EXTENDED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#322](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/322)

**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) < [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) < [Node](Class-Node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A control used for video playback.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [finished()](#finished)<br>
&emsp;4.2\. [playing_changed(playing: `bool`)](#playing_changedplaying-bool)<br>
&emsp;4.3\. [stream_changed(stream: `VideoStream`)](#stream_changedstream-videostream)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [subtitle_path](#subtitle_path)<br>
6\. [Planned changes](#planned-changes)<br>
&emsp;6.1\. [Properties](#properties-1)<br>
&emsp;6.2\. [enum OutputMode](#enum-outputmode)<br>
&emsp;6.3\. [target_texture](#target_texture)<br>
&emsp;6.4\. [output_mode](#output_mode)<br>
&emsp;6.5\. [Unchanged](#unchanged)<br>
&emsp;6.6\. [In the editor](#in-the-editor)<br>
&emsp;6.7\. [Platforms](#platforms)<br>
&emsp;6.8\. [Decisions](#decisions)
<!-- /toc -->

## Description

A control used for playback of [VideoStream](Class-VideoStream) resources.

**Supported video formats:**

| File | Class | Picture | Sound |
|---|---|---|---|
| `.webm` | [VideoStreamWebm](Class-VideoStreamWebm) | VP9 or VP8, can be see-through | Opus or Vorbis |
| `.ogv` | [VideoStreamTheora](https://docs.godotengine.org/en/stable/classes/class_videostreamtheora.html) | Theora | Vorbis |

A GDExtension plugin can add more formats.

**Warning:** On Web, video playback *will* perform poorly due to missing architecture-specific assembly optimizations.

## Tutorials

- [Playing videos](https://docs.godotengine.org/en/stable/tutorials/animation/playing_videos.html)

## Properties

| Type | Name | Default |
|---|---|---|
| `String` | [subtitle_path](#subtitle_path) | `""` |

## Signals

### finished()

Emitted when playback is finished.

### playing_changed(playing: `bool`)

Emitted when the player starts playing (`play()`), stops (`stop()`, or setting a new stream), finishes (before `finished`), or is paused or resumed (`paused`). `playing` is the new state.

### stream_changed(stream: `VideoStream`)

Emitted when `stream` is replaced by a different stream.

## Property Descriptions

### subtitle_path
`String` **subtitle_path** = `""`
- `void set_subtitle_path(value: String)`
- `String get_subtitle_path()`

Overrides [`VideoStream.subtitle_path`](Class-VideoStream#subtitle_path) of the `stream` for a [SubtitlePlayer](Class-SubtitlePlayer) that syncs with this player. If empty, the [SubtitlePlayer](Class-SubtitlePlayer) uses the subtitle of the stream. This is only a path: nothing is loaded until a [SubtitlePlayer](Class-SubtitlePlayer) uses it.

## Planned changes

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951)

The player can write its picture into a [DrawableTexture2D](Class-DrawableTexture2D). Controls, sprites and 3D materials that use this texture all show the film. It is decoded once.

- **Does:** writes every new picture into one texture, and decides whether it also draws itself.
- **Does not:** place the texture on surfaces (nodes and materials do that), or send the sound to several places (the bus does that).
- **Used by:** TVs and billboards in a level, animated menus, cutscenes.
- **Data model:** DATAMODEL of [#1400](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1400), model `VideoStreamPlayer`

**GDScript**
```gdscript
var screen := DrawableTexture2D.new()
$VideoStreamPlayer.target_texture = screen
$Billboard.texture = screen
$Menu/NowPlaying.texture = screen
$VideoStreamPlayer.play()
```

**C#**
```csharp
var screen = new DrawableTexture2D();
var player = GetNode<VideoStreamPlayer>(path: "VideoStreamPlayer");
player.TargetTexture = screen;
GetNode<Sprite2D>(path: "Billboard").Texture = screen;
GetNode<TextureRect>(path: "Menu/NowPlaying").Texture = screen;
player.Play();
```

### Properties

Both are in the group "Video Output" of the inspector.

| Type | Name | Default |
|---|---|---|
| `DrawableTexture2D` | [target_texture](#target_texture) | `null` |
| `OutputMode` | [output_mode](#output_mode) | `OUTPUT_MODE_AUTO` (0) |

### enum OutputMode

In C#, the enum is `VideoStreamPlayer.OutputModeEnum`, because the property has the same name.

| Constant | Value | Description |
|---|---|---|
| `OUTPUT_MODE_AUTO` | 0 | The player draws itself until it has a `target_texture`. Then it draws only into the texture. |
| `OUTPUT_MODE_DIRECT_AND_TEXTURE` | 1 | The player draws itself and into the texture. |
| `OUTPUT_MODE_TEXTURE_ONLY` | 2 | The player never draws itself. Without a `target_texture`, the video is heard but not seen. |

### target_texture
`DrawableTexture2D` **target_texture** = `null`
- `void set_target_texture(value: DrawableTexture2D)`
- `DrawableTexture2D get_target_texture()`

The texture that gets the picture of the video.

- **New picture:** the whole texture becomes fully transparent, then the video is drawn on top. Nothing is blended, so half transparent videos keep their colors. If the texture uses mipmaps, they are calculated again.
- **When:** only when the video has a new picture. A paused player does no work.
- **Which picture:** always the one the player itself would show, also after `stop()`, at the end and after a jump. Setting the property in the middle of a film shows the current picture at once.
- **Size without `setup()`:** the texture becomes as large as the video, also when the next film has another size. Until the first picture it is transparent. If no film was chosen yet, it is transparent with 64 x 64 pixels. This also happens in the editor.
- **Size after `setup()` by a script:** the texture keeps its size. The video is as large as possible inside it, in the middle, with its own aspect ratio. The rest stays transparent.
- **Another film:** every surface shows it without any code. With `stream = null`, the last picture stays.
- **Hidden player:** goes on. A player that leaves the tree stops, and the texture stays as it is then.
- **Several players with one texture:** the one that was started last with `play()` writes. The others play on without a picture. When the writing player stops, ends or is removed, the next one with a new picture takes over. A paused player keeps the texture.
- `null` ends the link. The last picture stays in the texture.
- **Saving:** the scene saves the link and the empty texture, never a picture.
- **On invalid input:** one error in the console, the texture is not changed, and the player goes on. This happens for a texture with a [picture](Class-DrawableTexture2D#picture) (painted), a format other than `DRAWABLE_FORMAT_RGBA8`, or a video with more than 16383 pixels per side. In Auto mode, the player then draws itself.

### output_mode
`OutputMode` **output_mode** = `OUTPUT_MODE_AUTO`
- `void set_output_mode(value: OutputMode)`
- `OutputMode get_output_mode()`

Whether the player also draws itself.

- It can be changed while a video plays.
- A player that does not draw itself has a minimum size of 0, so it takes no space in a container.
- The sound does not depend on it. It goes to the `bus` as always.
- On invalid input: a value outside of the enum gives an error in the console and changes nothing.

### Unchanged

| Call | Why it is mentioned |
|---|---|
| `get_video_texture()` | Still gives the own texture of the player, which is a new one for every film. |
| `hide()` | A hidden player still plays, and writes into its texture. |
| Scenes without `target_texture` | Nothing changes, neither the look nor the saved file. |

### In the editor

![Sketch of the inspector of VideoStreamPlayer: without a texture, with a texture, and with both](images/Video-On-Many-Surfaces/inspector-player.png)

The film does not play in the editor, as today. The surfaces have the right size and are transparent.

| Warning in the Scene dock | When |
|---|---|
| `Nobody sees the video: "Output Mode" is "Texture Only", but "Target Texture" is empty.` | `OUTPUT_MODE_TEXTURE_ONLY` without a texture |
| `"Target Texture" is a painted texture. The video is not written into it. Use a new DrawableTexture2D.` | The texture has a `picture` |

### Platforms

Works in Compatibility, Mobile and Forward+, on all platforms and on the web. Decoding is the slow part on phones and on the web, so use small videos there. With `--headless`, sizes are right, but there is no picture.

### Decisions

| Question | Decision | Example |
|---|---|---|
| Why a property and not a list of targets? | One texture fits in any number of places. (decided by the agent, 2026-12-20) | `$TV1.material_override` and `$Billboard.texture` use the same texture. |
| Why is the whole video shown, and not cropped? | Nothing of the film gets lost, and the rest is transparent anyway. (decided by the agent, 2026-12-20) | A 1920 x 1080 film in 1024 x 1024 is 1024 x 576, with 224 empty pixels above and below. |
| Why does the last `play()` win? | Two films in turn would flicker. (decided by the agent, 2026-12-20) | `$News.play()` changes the channel. |
| Why only RGBA8? | RGBA8_SRGB would make the film too bright, float formats would change its colors in 3D. (decided by the agent, 2026-12-20) | `screen.setup(1024, 1024, DrawableTexture2D.DRAWABLE_FORMAT_RGBA8, Color.TRANSPARENT)` |
| Why not draw into a painted texture? | The painting would be hidden, although it is still saved. (decided by the agent, 2026-12-20) | `player.target_texture = DrawableTexture2D.new()` |
