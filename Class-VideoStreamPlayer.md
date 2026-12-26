# VideoStreamPlayer

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#322](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/322) [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951)

**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) < [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) < [Node](Class-Node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A control used for video playback.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
&emsp;2.1\. [Video into a texture](#video-into-a-texture)<br>
&emsp;2.2\. [Unchanged](#unchanged)<br>
&emsp;2.3\. [In the editor](#in-the-editor)<br>
&emsp;2.4\. [Platforms](#platforms)<br>
3\. [Properties](#properties)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [finished()](#finished)<br>
&emsp;4.2\. [playing_changed(playing: `bool`)](#playing_changedplaying-bool)<br>
&emsp;4.3\. [stream_changed(stream: `VideoStream`)](#stream_changedstream-videostream)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum OutputMode](#enum-outputmode)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [subtitle_path](#subtitle_path)<br>
&emsp;6.2\. [output_mode](#output_mode)<br>
&emsp;6.3\. [target_texture](#target_texture)<br>
7\. [Decisions](#decisions)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)<br>
10\. [Planned Changes](#planned-changes)<br>
&emsp;10.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Responsibility

- **Does:** writes every new picture into one texture, and decides whether it also draws itself.
- **Does not:** place the texture on surfaces (nodes and materials do that), or send the sound to several places (the bus does that).
- **Used by:** TVs and billboards in a level, animated menus, cutscenes.
- **Data model:** DATAMODEL of [#1400](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1400), model `VideoStreamPlayer`

## Description

A control used for playback of [VideoStream](Class-VideoStream) resources.

**Supported video formats:**

| File | Class | Picture | Sound |
|---|---|---|---|
| `.webm` | [VideoStreamWebm](Class-VideoStreamWebm) | VP9 or VP8, can be see-through | Opus or Vorbis |
| `.ogv` | [VideoStreamTheora](https://docs.godotengine.org/en/stable/classes/class_videostreamtheora.html) | Theora | Vorbis |

A GDExtension plugin can add more formats.

**Warning:** On Web, video playback *will* perform poorly due to missing architecture-specific assembly optimizations.

### Video into a texture

The player can write its picture into a [DrawableTexture2D](Class-DrawableTexture2D). Controls, sprites and 3D materials that use this texture all show the film. It is decoded once.

Both properties are in the group "Video Output" of the inspector: [target_texture](#target_texture), [output_mode](#output_mode).

### Unchanged
| Call | Why it is mentioned |
|---|---|
| `get_video_texture()` | Still gives the own texture of the player, which is a new one for every film. |
| `hide()` | A hidden player still plays, and writes into its texture. |
| Scenes without `target_texture` | Nothing changes, neither the look nor the saved file. The only exception: a `.webm` film keeps its last picture at the end, as `.ogv` does already. |

### In the editor
![Sketch of the inspector of VideoStreamPlayer: without a texture, with a texture, and with both](images/Video-On-Many-Surfaces/inspector-player.png)

The film does not play in the editor, as today. The surfaces have the right size and are transparent.

| Warning in the Scene dock | When |
|---|---|
| `Nobody sees the video: "Output Mode" is "Texture Only", but "Target Texture" is empty.` | `OUTPUT_MODE_TEXTURE_ONLY` without a texture |
| `"Target Texture" is a painted texture. The video is not written into it. Use a new DrawableTexture2D.` | The texture has a `picture` |

### Platforms
Works in Compatibility, Mobile and Forward+, on all platforms and on the web. Decoding is the slow part on phones and on the web, so use small videos there. With `--headless`, sizes are right, but there is no picture.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.2.0 | `String` | [subtitle_path](#subtitle_path) = `""` |
| 0.4.0 | `OutputMode` | [output_mode](#output_mode) = `OUTPUT_MODE_AUTO` (0) |
| 0.4.0 | `DrawableTexture2D` | [target_texture](#target_texture) = `null` |

## Signals

### finished()

Emitted when playback is finished.

### playing_changed(playing: `bool`)

Emitted when the player starts playing (`play()`), stops (`stop()`, or setting a new stream), finishes (before `finished`), or is paused or resumed (`paused`). `playing` is the new state. A player that is being freed does not emit it: use `tree_exiting` for that. To remove the player in a handler of this or another of its signals, use `queue_free()`, not `free()`.

### stream_changed(stream: `VideoStream`)

Emitted when `stream` is replaced by a different stream.

## Enumerations

### enum OutputMode

In C#, the enum is `VideoStreamPlayer.OutputModeEnum`, because the property has the same name.

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `OUTPUT_MODE_AUTO` | 0 | The player draws itself until it has a `target_texture`. Then it draws only into the texture. |
| 0.4.0 | `OUTPUT_MODE_DIRECT_AND_TEXTURE` | 1 | The player draws itself and into the texture. |
| 0.4.0 | `OUTPUT_MODE_TEXTURE_ONLY` | 2 | The player never draws itself. Without a `target_texture`, the video is heard but not seen. |

## Property Descriptions

### subtitle_path
`String` **subtitle_path** = `""`
- `void set_subtitle_path(value: String)`
- `String get_subtitle_path()`

Overrides [`VideoStream.subtitle_path`](Class-VideoStream#subtitle_path) of the `stream` for a [SubtitlePlayer](Class-SubtitlePlayer) that syncs with this player. If empty, the [SubtitlePlayer](Class-SubtitlePlayer) uses the subtitle of the stream. This is only a path: nothing is loaded until a [SubtitlePlayer](Class-SubtitlePlayer) uses it.

### output_mode
`OutputMode` **output_mode** = `OUTPUT_MODE_AUTO`
- `void set_output_mode(value: OutputMode)`
- `OutputMode get_output_mode()`

Whether the player also draws itself.

- It can be changed while a video plays.
- A player that does not draw itself has a minimum size of 0, so it takes no space in a container.
- The sound does not depend on it. It goes to the `bus` as always.
- On invalid input: a value outside of the enum gives an error in the console and changes nothing.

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

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why a property and not a list of targets? | One texture fits in any number of places. (decided by the agent, 2026-12-20) | `$TV1.material_override` and `$Billboard.texture` use the same texture. |
| Why is the whole video shown, and not cropped? | Nothing of the film gets lost, and the rest is transparent anyway. (decided by the agent, 2026-12-20) | A 1920 x 1080 film in 1024 x 1024 is 1024 x 576, with 224 empty pixels above and below. |
| Why does the last `play()` win? | Two films in turn would flicker. (decided by the agent, 2026-12-20) | `$News.play()` changes the channel. |
| Why only RGBA8? | RGBA8_SRGB would make the film too bright, float formats would change its colors in 3D. (decided by the agent, 2026-12-20) | `screen.setup(1024, 1024, DrawableTexture2D.DRAWABLE_FORMAT_RGBA8, Color.TRANSPARENT)` |
| Why not draw into a painted texture? | The painting would be hidden, although it is still saved. (decided by the agent, 2026-12-20) | `player.target_texture = DrawableTexture2D.new()` |

## Example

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

## Guides
- [Playing videos](https://docs.godotengine.org/en/stable/tutorials/animation/playing_videos.html)
- [Subtitle Player](Subtitle-Player)
- [Video On Many Surfaces](Video-On-Many-Surfaces)

## Planned Changes

### Version 0.4.0

Features: [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417) (Released), [#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564) (Planned), [#1602](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1602) (Released), [#3123](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3123) (Released). When a feature is released, its rows and texts move into the sections above.

#### Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `VideoStreamTransitions` | [transitions](#transitions) = `null` |

#### Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Error` | [execute](#execute)(command: `VideoCommand`) |
| 0.4.0 | `Error` | [execute_commands](#execute_commands)(commands: `VideoCommands`) |
| 0.4.0 | `void` | [finish_track](#finish_track)() |
| 0.4.0 | `int` | [get_current_track_index](#get_current_track_index)() const |
| 0.4.0 | `VideoStream` | [get_current_track_stream](#get_current_track_stream)() const |
| 0.4.0 | `bool` | [is_transitioning](#is_transitioning)() const |
| 0.4.0 | `void` | [play_next_track](#play_next_track)(amount: `int` = 1) |
| 0.4.0 | `void` | [play_previous_track](#play_previous_track)(amount: `int` = 1) |
| 0.4.0 | `void` | [play_track](#play_track)(index: `int`) |
| 0.4.0 | `void` | [restart_track](#restart_track)() |
| 0.4.0 | `bool` | [set_cached_video_stream](#set_cached_video_stream)(path: `String`) |
| 0.4.0 | `void` | [transition_to](#transition_to)(stream: `VideoStream`, transition: `VideoStreamTransition` = null) |

#### Property Descriptions

##### transitions
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417)

`VideoStreamTransitions` **transitions** = `null`
- `void set_transitions(value: VideoStreamTransitions)`
- `VideoStreamTransitions get_transitions()`

The own list of this player. It is asked before the list of the project setting [`video/transitions/default_list`](Class-VideoStreamTransitions#what-applies-when). It counts from the next change on. With `null`, only the list of the project is asked.

#### Method Descriptions

##### execute
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#1602](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1602)

`Error` **execute**(command: `VideoCommand`)

Runs `command` on this player at once and returns `OK`, or an error; on an error nothing changes, and one message names the reason. Each command is the call of the table:

| Command | Runs | Error when |
|---|---|---|
| Play | `stream = load(stream_path)` if not empty, `play()`, then `stream_position = position` | the path is no film, the film cannot be opened, or the playlist is empty or has no film that can be opened: `ERR_FILE_NOT_FOUND`; no stream at all: `ERR_UNCONFIGURED`; a handler frees the player or takes it out of the tree before the new film starts, or a script of the film format frees it: `ERR_UNAVAILABLE`, and the old film is over; `position` is not finite: `ERR_INVALID_PARAMETER` |
| Stop, Pause, Resume | `stop()`, `paused = true`, `paused = false` | never |
| Toggle | `stop()` if it plays or is paused, else `play()`: the film that is set, from its start. It uses no field of the command | no stream at all: `ERR_UNCONFIGURED`; no film that can be opened: `ERR_FILE_NOT_FOUND` |
| Play Track | `play_track(track_index)` | no playlist: `ERR_UNAVAILABLE`; index outside, or an empty playlist: `ERR_INVALID_PARAMETER` |
| Play Next, Play Previous | `play_next_track()`, `play_previous_track()` | no playlist, or an empty one: `ERR_UNAVAILABLE` |
| Restart Track, Finish Track | `restart_track()`, `finish_track()` | no playlist, or an empty one: `ERR_UNAVAILABLE` |
| Set Volume | moves `volume_db` to the value in `fade_time` seconds | `volume_db` of the command is no number (NaN) or plus infinity, or `fade_time` is not finite: `ERR_INVALID_PARAMETER` |
| Set Speed | `speed_scale = speed_scale` of the command | 0 or less: `ERR_INVALID_PARAMETER` |
| Seek | `stream_position = position`; past the end, the film ends as at its end | nothing plays: `ERR_UNCONFIGURED`; `position` is not finite: `ERR_INVALID_PARAMETER` |
| Transition To | `transition_to(load(stream_path), load(transition_path) or null)` | empty or bad `stream_path`, a film that cannot be opened, an empty playlist, bad `transition_path`: `ERR_FILE_NOT_FOUND` |

- **Set Volume:** the move starts where the volume stands now, also during another move, and ends exactly at the value. It steps every frame, without a click. It follows `process_mode`, as a `Tween`: in a pause it waits, unless the player runs in a pause. While no move runs, the player does no work for it. Setting `volume_db` by hand ends the move.
- **Not in the tree:** every command gives `ERR_UNCONFIGURED` and changes nothing, as `play()`. A player that leaves the tree during a move ends the move.
- **Paused player:** the playlist commands work as their calls: the new film shows its first picture and stays paused.
- **Messages,** for example: "'Play Next' needs a VideoStreamPlaylist as stream of the player 'TV'.", "'Transition To' cannot load 'res://films/credit.webm'. The film goes on.", "'Set Speed' needs a speed above 0, got 0."

On invalid input: `null` or a `command` value outside the enum gives `ERR_INVALID_PARAMETER` and changes nothing.

##### execute_commands
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#1602](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1602)

`Error` **execute_commands**(commands: `VideoCommands`)

Runs every command of the list in its order, at once, with `execute()`. If one fails, the others still run; it returns the first error, or `OK`. Two playlist commands in a row go two films, as two calls. On invalid input: `null` gives `ERR_INVALID_PARAMETER`; a `null` entry gives an error and is passed over.

If a handler of a signal frees the player, the rest of the list does not run: one error names it, and the call returns the first error before it, or `ERR_UNCONFIGURED`. Use `queue_free()` in a handler, not `free()`: then the list runs to its end. A handler that changes the list does not change this run.

##### finish_track
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564)

`void` **finish_track**()

Ends the film that plays now. The list then does what it does at the end of a film: the change to the next film, the same film again with `loop_track` of the playlist, a new round with `shuffle`, the first film with `loop` of the playlist, or the end of the list.

- **`loop` of the playlist off, at the last film:** the list is over. The player stops and emits `finished`.
- **During a change:** the film that comes in counts as over. So two calls in a row go two films forward.
- **Nothing plays:** the list starts with its first film.
- **Paused:** the next film shows its first picture at once and stays paused.

On invalid input: an empty list or a `stream` that is no playlist gives an error and changes nothing.

##### get_current_track_index
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564)

`int` **get_current_track_index**() const

Returns the index of the current film in the playlist, `0` for other streams, or `-1` if nothing plays. During a change, the new film is the current one. It takes no input.

##### get_current_track_stream
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564)

`VideoStream` **get_current_track_stream**() const

Returns the current film: an entry of the playlist, or `stream` itself for other streams. Returns `null` if nothing plays. It takes no input.

##### is_transitioning
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417)

`bool` **is_transitioning**() const

Returns `true` from the start of a change until `transition_finished`.

##### play_next_track
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564)

`void` **play_next_track**(amount: `int` = 1)

Goes `amount` films forward in the order in which they really play. The change is the same as at the end of a film. It always goes to the next film, also if `loop_track` of the playlist repeats the one that plays. That film then repeats.

- **`loop` of the playlist on:** after the last film comes the first one, also if `amount` is larger than the list. With `shuffle`, a new round starts there.
- **`loop` of the playlist off:** after the last film the list is over. The player stops and emits `finished`, as at the normal end.
- **Leads back to the same place in the list:** the film goes on, for example in a list with one film. With `shuffle`, this never happens by chance if there is another film: the call goes one film further.
- **During a change:** it counts from the film that comes in. So two calls in a row go two films forward.
- **Nothing plays:** the list starts with its first film, whatever `amount` is.
- **Film that cannot be opened:** it is passed over in the same direction, with one error.

On invalid input: with 0, the film goes on. A negative `amount`, an empty list, or a `stream` that is no playlist gives an error and changes nothing.

##### play_previous_track
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564)

`void` **play_previous_track**(amount: `int` = 1)

Goes `amount` films back. With `shuffle`, these are the films that were shown before, also from the last round. A call to `play_next_track()` then goes forward through the same films again.

- **`loop` of the playlist on:** before the first film comes the last one, also if `amount` is larger than the list.
- **`loop` of the playlist off:** it stops at the first film. If that one plays already, it goes on.
- All the rest is as in `play_next_track()`, also on invalid input.

##### play_track
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564)

`void` **play_track**(index: `int`)

Goes to the film at `index` of the playlist, as in [`VideoStreamPlaylist.streams`](Class-VideoStreamPlaylist#streams). The change is the same as at the end of a film. If nothing plays, the playlist starts with this film. If the film at this place plays already, it goes on. With `shuffle`, the films of the round that were not shown yet still come. On invalid input: an index outside the list, or a `stream` that is no playlist, gives an error and changes nothing.

##### restart_track
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564)

`void` **restart_track**()

Plays the film that plays now again from its start. It cuts, without an empty frame. The order stays, also with `shuffle`, and `track_changed` comes again with the same index.

- **During a change:** the film that comes in starts again. The old one still fades out.
- **Nothing plays:** the list starts with its first film.
- **Paused:** the first picture is shown at once, and the film stays paused.

On invalid input: the same as in `finish_track()`.

**Between two films:**

- **Which change:** the transition that [`transition_to()`](#transitions) would find in the lists. If there is none, it cuts without an empty frame.
- **Rules with a playlist:** the playlist counts with its own file and with its current film. The closer rule is taken.
- **Start:** a crossfade or a shader starts early and ends exactly with the old film. With `MODE_FADE_OUT_IN`, the fade out ends with the old film.
- **Short films:** each time of a change is at most half of the shorter film.
- **Unknown length:** such a film plays to its end. Then it cuts, also if a transition was found.
- **The same film twice in a row:** it cuts and starts again, also in a list with one film, with `loop_track` of the playlist, and at `restart_track()`.
- **Early opening:** the next film is opened half a second before it is needed. A pause stops it too.
- **To another stream:** `transition_to()` changes from the current film to any stream and ends the list. If the new stream is a playlist, it starts with its first film.

**With a playlist as `stream`:**

| Member | Meaning |
|---|---|
| `stream_position`, `get_stream_length()` | The current film, not the whole list |
| `loop` | Does nothing. The node shows a configuration warning while it is on: "Loop does nothing with a playlist. Use Loop or Loop Track of the playlist." Use [`VideoStreamPlaylist.loop`](Class-VideoStreamPlaylist#loop) for the list and [`loop_track`](Class-VideoStreamPlaylist#loop_track) for one film. |
| `finished` | After the last film, not between the films |
| `stream_changed` | Does not come between the films. `track_changed` does. |
| `audio_track` | Counts for each film |
| `get_video_texture()` | A new texture for every film, so use `target_texture` for surfaces |

##### set_cached_video_stream

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#3123](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3123)

`bool` **set_cached_video_stream**(path: `String`)

Sets `stream` to the film at `path`, but only when its resource is in memory already. Returns `true` when it was set. Else it returns `false` and changes nothing.

On invalid input: every other path gives `false`, without an error. That is a file that is not loaded, a missing one, an empty path, an unknown `uid://`, or a resource that is no `VideoStream`. On `true` it is the same as setting `stream`: what plays stops, also when it is the same film. Call `play()` after it. On `false` the old film plays on.

- **The film file:** the resource holds only the path of the film. The file itself is opened when the film is set, as with `stream`. If it is missing by then, the engine prints an error.
- **Loaded:** the file counts while something still holds it: a node, a variable, a preloaded list. While its load runs in the background it does not count. Once the load is complete it does, also before `load_threaded_get()`.
- **Path:** as for `load()`: `res://`, a `uid://`, `films/menu.ogv`, or an own prefix. Upper and lower case count, on Windows too.
- **Not to be confused with:** `load()`, which reads the resource when it is not in memory, and [`ResourceLoader.get_cached_ref()`](https://docs.godotengine.org/en/stable/classes/class_resourceloader.html#class-resourceloader-method-get-cached-ref), which gives the resource without setting it.

**GDScript**
```gdscript
# The film behind the menu. Without it, the still picture stays.
if $Backdrop.set_cached_video_stream("res://films/menu.ogv"):
	$Backdrop.play()
```

**C#**
```csharp
var backdrop = GetNode<VideoStreamPlayer>(path: "Backdrop");
if (backdrop.SetCachedVideoStream(path: "res://films/menu.ogv"))
{
    backdrop.Play();
}
```

##### transition_to
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417)

`void` **transition_to**(stream: `VideoStream`, transition: `VideoStreamTransition` = null)

Changes from the film that plays to `stream`. With `null` as `transition`, the first of these is used:

1. the rule from the film that plays to `stream`, in `transitions`
2. the same in the list of the project
3. `default_transition` of `transitions`
4. `default_transition` of the list of the project
5. a crossfade of one second

**Which film plays**

- **Nothing plays:** only rules without an old film fit. The new film comes in at once, without a fade out. If the last picture of an earlier film is still visible, a crossfade or an own shader starts from it.
- **The same film again:** it goes on and does not start again.
- **A third film during a change:** the picture of that moment stands still and becomes the old picture. Both films end, and their sound is silent within 0.1 seconds. So never more than two films are decoded. If nothing of the change is visible yet, because the second film still waits for its first picture, the old film plays on and only the second one is dropped.
- **Back to the old film during a change:** the change runs backwards with the transition it started with, or cuts if the call says `MODE_CUT`. With `MODE_FADE_OUT_IN`, the old film is closed once only the color is visible. After that it counts as a third film and starts from the beginning.
- **Other calls:** `play()`, `stop()`, setting `stream` or `stream_position`, and leaving the scene tree end the change. Only the new film counts then.

**During the change**

- **Start of the new film:** the old picture stays until the new film has its first one. Then `stream` changes and `stream_changed` is emitted. With `MODE_FADE_OUT_IN`, that is after the fade out. From then on, a [SubtitlePlayer](Class-SubtitlePlayer) shows the new subtitles, and the new size counts for the player and the texture. The old picture is stretched to it.
- **A film ends early:** its last picture stays until the change is over. `finished` is not emitted for the old film. For the new one it comes after `transition_finished`.
- **Surfaces:** `target_texture` gets the mixed picture, once per game frame. `get_video_texture()` gives the picture of the new film, never the mixed one.
- **Playing:** `is_playing()` stays `true`, and `playing_changed` is not emitted.
- **Paused:** with `paused` or a paused game, both films, both sounds and the change stand still and go on from the same point. A change that starts in the pause waits until the player goes on. A player with `process_mode` Always is not paused.
- **Speed:** the change follows `speed_scale`. With 2 it takes half the time, with 0 it stands still.

On invalid input: `null` as `stream`, a film that cannot be opened, or a player outside the scene tree gives an error. Nothing changes, and the old film goes on.

#### Transitions
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417)

The player opens the new film while the old one plays, and mixes both pictures and both sounds as a [VideoStreamTransition](Class-VideoStreamTransition) describes it. `play()` asks no list and starts at once, as before. All other members stay as they are. Guide: [Video transitions](Video-Transitions).

- **Does not:** say how a change looks (that is [VideoStreamTransition](Class-VideoStreamTransition)), or which films it is for (that is [VideoStreamTransitions](Class-VideoStreamTransitions)).
- **Data model:** [#1520](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1520), `VideoTrack` and `VideoChange`

Members: [transitions](#transitions), [is_transitioning](#is_transitioning), [transition_to](#transition_to).

| Signal | When |
|---|---|
| transition_finished() | The new film is fully visible and at full volume, also after a cut. It also comes after `play()` and `stream_position` end a change early, not after `stop()`, another `stream` or leaving the scene tree. |

**GDScript**
```gdscript
$Player.transition_to(news) # Asks the lists.
$Player.transition_to(news, wipe) # Uses wipe.
```

**C#**
```csharp
var tvPlayer = GetNode<VideoStreamPlayer>(path: "Player");
tvPlayer.TransitionTo(stream: news); // Asks the lists.
tvPlayer.TransitionTo(stream: news, transition: wipe); // Uses wipe.
```

#### Playlists
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564)

With a [VideoStreamPlaylist](Class-VideoStreamPlaylist) as `stream`, the player shows several films one after the other. Every frame has a picture, also between two films. `play()` and `autoplay` start the list as they do for one film. `loop` of the playlist repeats the list, its `loop_track` the film that plays. `loop` of the player does nothing with a list, and the node shows a configuration warning. Four calls work as the buttons of a music player: `[<]` `restart_track()`, `[<<]` `play_previous_track()`, `[>>]` `play_next_track()`, `[>]` `finish_track()`. Guide: [Video playlists](Video-Playlists).

- **Does:** goes through the list, opens the next film early, starts each change in time.
- **Does not:** hold the films and their order (that is [VideoStreamPlaylist](Class-VideoStreamPlaylist)), or say how a change looks (that is [VideoStreamTransition](Class-VideoStreamTransition)).
- **Data model:** [#1570](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1570), `VideoListRun`

Members: [get_current_track_index](#get_current_track_index), [get_current_track_stream](#get_current_track_stream), [finish_track](#finish_track), [play_next_track](#play_next_track), [play_previous_track](#play_previous_track), [play_track](#play_track), [restart_track](#restart_track).
| Signal | When |
|---|---|
| track_changed(index: `int`, stream: `VideoStream`) | A film of the playlist starts. At a crossfade, that is when it starts to appear. |

**GDScript**
```gdscript
$Player.stream = preload("res://films/intro.tres")
$Player.play()
$Player.play_next_track() # Skips the film that plays.
$Player.play_previous_track(2) # Goes two films back.
$Player.play_track(2) # Goes to the third film.
$Player.restart_track() # The same film from its start.
$Player.finish_track() # As at the end of the film.
```

**C#**
```csharp
var introPlayer = GetNode<VideoStreamPlayer>(path: "Player");
introPlayer.Stream = GD.Load<VideoStreamPlaylist>(path: "res://films/intro.tres");
introPlayer.Play();
introPlayer.PlayNextTrack(); // Skips the film that plays.
introPlayer.PlayPreviousTrack(amount: 2); // Goes two films back.
introPlayer.PlayTrack(index: 2); // Goes to the third film.
introPlayer.RestartTrack(); // The same film from its start.
introPlayer.FinishTrack(); // As at the end of the film.
```

| Question | Decision |
|---|---|
| Why does the position belong to the film and not to the whole list? | Subtitles need it, and the length of the list is not known. (decided by the agent, 2026-12-20) |
| Can a script go forward, back and to any film? | Yes, with an amount for forward and back. (decided by me, 2026-12-20) |
| What happens at the ends of the list? | With `loop` of the playlist, it goes around in both directions. (decided by me, 2026-12-20) |
| Where are random order and repeat? | In the playlist: `shuffle`, `loop` and `loop_track`, as in `AudioStreamPlaylist`. `loop_track` wins. (decided by me, 2026-12-20) |
| Start again and end, next to previous and next? | Yes: `restart_track()` [<], `play_previous_track()` [<<], `play_next_track()` [>>], `finish_track()` [>]. (decided by me, 2026-12-20) |
| What does `loop` of the player do with a playlist? | Nothing; it is for a single film. The node shows a configuration warning, so nobody wonders why it does not repeat. (decided by me, 2026-12-20) |
| What does a call do on a paused player? | The chosen film shows its first picture at once and stays paused. A gallery must not show the old film. (decided by the agent, 2026-12-20) |
| Why are these calls at the player and not at the list? | The list is a file, and several players can play it at different places. (decided by the agent, 2026-12-20) |
| Why is a negative `amount` an error? | There is a call for each direction. A negative number is mostly a mistake in a script. (decided by the agent, 2026-12-20) |
| Why does the same film twice in a row always cut? | A rule from a film to itself does nothing, so there is no change to show. (decided by the agent, 2026-12-20) |
| Why these names? | The three that go to another film begin with `play_`, so completion shows them together. The same names as at the audio players. (decided by the agent, 2026-12-20) |
| Why does `play_next_track()` end the list after the last film, when `loop` is off? | The list is over then, as at its normal end. So one key skips the whole intro and opens the menu. (decided by the agent, 2026-12-20) |
| Why does `play_previous_track()` stop at the first film, when `loop` is off? | There is nothing before it, and nobody should lose the intro by pressing back too often. (decided by the agent, 2026-12-20) |

#### Video commands
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#1602](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1602)

The player runs a [VideoCommand](Class-VideoCommand), or a whole [VideoCommands](Class-VideoCommands) list, as data. A TV remote, a cutscene track of an `AnimationPlayer` or a modder's file can so play, skip and fade films without a script of their own. The calls are named as on the audio players. Guide: [Video commands](Video-Commands).

- **Does:** runs a command with the calls it stands for, and moves `volume_db` over a time for "Set Volume".
- **Does not:** describe or store commands (that is [VideoCommand](Class-VideoCommand) and [VideoCommands](Class-VideoCommands)), or go through a playlist (that are the calls of [Playlists](#playlists)).
- **Data model:** [#1608](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1608), `VideoVolumeMove`

Members: [execute](#execute), [execute_commands](#execute_commands).
**GDScript**
```gdscript
@export var scene_end: VideoCommands # voice_down, then to_credits

func _on_end() -> void:
	var error: Error = $Film.execute_commands(scene_end)
	if error != OK:
		push_warning("The cutscene ended with %s." % error_string(error))
```

**C#**
```csharp
[Export] public VideoCommands SceneEnd { get; set; }

private void OnEnd()
{
    var film = GetNode<VideoStreamPlayer>(path: "Film");
    Error error = film.ExecuteCommands(commands: SceneEnd);
    if (error != Error.Ok)
        GD.PushWarning(message: $"The cutscene ended with {error}.");
}
```

| Question | Decision |
|---|---|
| Why `execute()` and not `run_command()`? | The audio players and both audio servers say `execute()`; `run()` of `CommandServer` takes text lines. (decided by the agent, 2026-12-20) |
| Why no `VideoStreamPlayerServer`? | A game has one to three film players, each with a decoder, and reaches them by node. A server can come later; the calls stay. (decided by the agent, 2026-12-20) |
| Why does a list run at once and not one after the other in time? | As on the audio players. Timing belongs to the `AnimationPlayer` or a `Timer`. (decided by the agent, 2026-12-20) |
| Why does Set Volume not fade the picture? | The picture is the job of `modulate` or a [transition](#transitions). (decided by the agent, 2026-12-20) |
| Why does Toggle not use `stream_path` and `position`? | On a stopped player it plays the film that is set, from its start. The inspector hides the fields of Toggle, so a hidden value never surprises. (decided by the agent as stand-in, 2026-12-24, see the [decision table](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1602#issuecomment-8019308062)) |
| What does `execute()` return for an empty playlist, a film that cannot be opened and a volume that is no number? | Empty playlist: `ERR_UNAVAILABLE` for Play Next, Play Previous, Restart Track and Finish Track, `ERR_INVALID_PARAMETER` for Play Track. Transition To a film that cannot be opened, or to an empty playlist: `ERR_FILE_NOT_FOUND`. A volume that is NaN: `ERR_INVALID_PARAMETER`. Nothing changes in all of them. (decided by the agent as stand-in, 2026-12-24, see the [decision table](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1602#issuecomment-8019308062)) |
