# SubtitlePlayer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#260](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/260)

**Inherits:** [Node](Class-Node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Plays a [Subtitle](Class-Subtitle) in sync with an audio, video or animation player and signals when segments change.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [segment_changed(segment: `SubtitleSegment`)](#segment_changedsegment-subtitlesegment)<br>
&emsp;4.2\. [segment_ended(segment: `SubtitleSegment`)](#segment_endedsegment-subtitlesegment)<br>
&emsp;4.3\. [segment_started(segment: `SubtitleSegment`)](#segment_startedsegment-subtitlesegment)<br>
5\. [What Applies When](#what-applies-when)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [autoplay](#autoplay)<br>
&emsp;6.2\. [subtitle](#subtitle)<br>
&emsp;6.3\. [sync_node](#sync_node)<br>
&emsp;6.4\. [time_offset](#time_offset)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [get_playback](#get_playback)<br>
&emsp;7.2\. [get_playback_position](#get_playback_position)<br>
&emsp;7.3\. [is_playing](#is_playing)<br>
&emsp;7.4\. [play](#play)<br>
&emsp;7.5\. [seek](#seek)<br>
&emsp;7.6\. [stop](#stop)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Description

Assign a [subtitle](#subtitle) and a [sync_node](#sync_node) in the Inspector, then connect `segment_changed` to a [Label](https://docs.godotengine.org/en/stable/classes/class_label.html) or any other node that shows text. Playing, pausing, seeking and stopping the sync node is all the control you need.

- **Follows the sync node:** an audio, video or animation player, while it plays. Which nodes, and how: [sync_node](#sync_node).
- **Empty `subtitle`:** the player finds the subtitle itself, see [subtitle](#subtitle).
- **No sync node:** a clock of its own: [play](#play), [seek](#seek), [stop](#stop), or [autoplay](#autoplay).
- **Updates in the process step:** it follows [`Node.process_mode`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-property-process-mode) and stops while the tree is paused. It does not run in the editor.
- **Logic:** all of it is in a [SubtitlePlayback](Class-SubtitlePlayback), which [get_playback](#get_playback) returns.

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [autoplay](#autoplay) | `false` |
| 0.1.0 | `Subtitle` | [subtitle](#subtitle) |  |
| 0.1.0 | `NodePath` | [sync_node](#sync_node) | `NodePath("")` |
| 0.1.0 | `float` | [time_offset](#time_offset) | `0.0` |

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `SubtitlePlayback` | [get_playback](#get_playback)() const |
| 0.1.0 | `float` | [get_playback_position](#get_playback_position)() const |
| 0.1.0 | `bool` | [is_playing](#is_playing)() const |
| 0.1.0 | `void` | [play](#play)(from_position: `float` = `0.0`) |
| 0.1.0 | `void` | [seek](#seek)(position: `float`) |
| 0.1.0 | `void` | [stop](#stop)() |

## Signals


### segment_changed(segment: `SubtitleSegment`)

Emitted when the current segment changes: the active segment that started last, or `null` if none is active. See [`SubtitlePlayback.segment_changed`](Class-SubtitlePlayback#segment_changedsegment-subtitlesegment).

### segment_ended(segment: `SubtitleSegment`)

Emitted when `segment` stops being active. See [`SubtitlePlayback.segment_ended`](Class-SubtitlePlayback#segment_endedsegment-subtitlesegment).

### segment_started(segment: `SubtitleSegment`)

Emitted when `segment` becomes active. See [`SubtitlePlayback.segment_started`](Class-SubtitlePlayback#segment_startedsegment-subtitlesegment).

## What Applies When

| When | What applies or shows |
|---|---|
| [subtitle](#subtitle) is set | That subtitle, always. |
| `subtitle` is empty, the sync node is an audio or video player | The subtitle of the player, of its stream or of a sidecar file, see [subtitle](#subtitle). |
| `subtitle` is empty, the sync node is an `AnimationPlayer` | The subtitles of the audio keys of the current animation, see [sync_node](#sync_node). |
| No [sync_node](#sync_node) | The clock of its own: `play()`, `seek()` and `stop()`, or `autoplay`. |
| The sync node stops or finishes | The shown text is hidden. |
| The sync node is paused ([`AudioStreamPlayer.stream_paused`](Class-AudioStreamPlayer#stream_paused), [`VideoStreamPlayer.paused`](https://docs.godotengine.org/en/latest/classes/class_videostreamplayer.html#class-videostreamplayer-property-paused), or a paused scene tree) | The text stays visible and the player stops advancing until it resumes. A stop while paused hides the text in the next frame. |

## Property Descriptions


### autoplay
`bool` **autoplay** = `false`
- `void set_autoplay(value: bool)`
- `bool is_autoplay_enabled()`

If `true`, the own clock starts when the node is ready. Has no effect with a `sync_node`.

### subtitle
`Subtitle` **subtitle**
- `void set_subtitle(value: Subtitle)`
- `Subtitle get_subtitle()`

The subtitle to play. An explicitly set subtitle always wins, and `get_subtitle()` returns only this one. If empty, the player takes the subtitle from the `sync_node`, see below. Assigning another subtitle ends the active segments of the previous one.

**Empty, and the sync node is an audio or video player:** the player picks the subtitle itself, in this order:

1. The `subtitle_path` of the player (for example [`AudioStreamPlayer.subtitle_path`](Class-AudioStreamPlayer#subtitle_path)).
2. The `subtitle_path` of the current stream. For an [AudioStreamPlaylist](Class-AudioStreamPlaylist) it is the stream of the current track: it switches on [`AudioStreamPlayer.track_changed`](Class-AudioStreamPlayer#track_changedindex-int-stream-audiostream), and a crossfade switches with [`AudioStreamPlayer.stream_changed`](Class-AudioStreamPlayer#stream_changedstream-audiostream).
3. A sidecar file next to the stream file with the same base name and the extension `.srt` or `.vtt` (for example `res://voice/intro.ogg` uses `res://voice/intro.srt`).

- **Loading:** the file is loaded with [ResourceLoader](Class-ResourceLoader), so translation remaps apply, and it is loaded again only when the path changes.
- **The subtitle in use:** [`SubtitlePlayback.subtitle`](Class-SubtitlePlayback#subtitle) of `get_playback()` returns it.

**Empty, and the sync node is an `AnimationPlayer`:** the subtitles of the audio keys of the current animation, see [sync_node](#sync_node).

### sync_node
`NodePath` **sync_node** = `NodePath("")`
- `void set_sync_node(value: NodePath)`
- `NodePath get_sync_node()`

The node whose time the player follows: an [AudioStreamPlayer](Class-AudioStreamPlayer), [AudioStreamPlayer2D](Class-AudioStreamPlayer2D) or [AudioStreamPlayer3D](Class-AudioStreamPlayer3D) ([`AudioStreamPlayer.get_playback_position()`](Class-AudioStreamPlayer#get_playback_position)), a [VideoStreamPlayer](Class-VideoStreamPlayer) ([`VideoStreamPlayer.stream_position`](https://docs.godotengine.org/en/latest/classes/class_videostreamplayer.html#class-videostreamplayer-property-stream-position)) or an [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) (`AnimationPlayer.current_animation_position`; without `subtitle`, the subtitles of its audio keys). The player follows it only while it is playing. If empty, the player uses its own clock.

- **Editor:** the Inspector of the audio and video players has an **Add SubtitlePlayer** button that adds a child `SubtitlePlayer` with `sync_node` set to `..`.
- **Audio and video players:** the player connects to [`AudioStreamPlayer.playing_changed`](Class-AudioStreamPlayer#playing_changedplaying-bool), [`AudioStreamPlayer.stream_changed`](Class-AudioStreamPlayer#stream_changedstream-audiostream) and [`AudioStreamPlayer.track_changed`](Class-AudioStreamPlayer#track_changedindex-int-stream-audiostream) of the sync node and reads its position every frame only while it plays (audio players: [`AudioStreamPlayer.get_track_position()`](Class-AudioStreamPlayer#get_track_position), so the time of the current playlist track).
- **`AnimationPlayer`:** it is polled every frame for its position. For its audio keys the player connects to `AnimationPlayer.current_animation_changed` and `AnimationMixer.animation_libraries_updated`.
- **`AnimationTree`:** not a sync source: its blended animations have no single time.
- **Stop and pause of the sync node:** [What Applies When](#what-applies-when).

**Audio keys of an `AnimationPlayer`.** If `subtitle` is empty and the sync node is an [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html), the player shows the subtitles of the audio keys of the current animation (`AnimationPlayer.assigned_animation`), so a cutscene with several voice keys needs no extra setup.

- **Per key:** for each key on an enabled audio track, it takes the subtitle of the key's stream (its `subtitle_path` or the sidecar file, see [subtitle](#subtitle)) and moves it to the key: a segment at stream time `t` shows at `key_time + t - start_offset`.
- **Cut:** segments are cut to the part of the stream that plays (from `Animation.audio_track_get_key_start_offset()` to the stream length minus `Animation.audio_track_get_key_end_offset()`).
- **Overlap:** keys may overlap, for example two speakers or a voice and a caption for a sound.
- **One subtitle:** all keys are built into one subtitle, sorted by time, which [`SubtitlePlayback.subtitle`](Class-SubtitlePlayback#subtitle) returns.
- **Built again:** when an animation starts (`AnimationPlayer.current_animation_changed`; not when it stops), when the animation libraries change, and in the next frame after the animation, a key stream or one of the subtitles emits `Resource.changed` (key edits, a locale switch).
- **A rebuild:** it changes the built subtitle in place and keeps the segments that did not change, so a shown text stays shown without `segment_ended` or `segment_changed`.
- **Translation:** it translates its texts if any of its subtitles has [`Subtitle.auto_translate`](Class-Subtitle#auto_translate) on.
- **Seeking, speed and direction:** seeking, `AnimationPlayer.speed_scale` and playing backwards work, since the position is read every frame.
- **Editor:** the Animation dock draws the segments of each audio key behind its waveform.

### time_offset
`float` **time_offset** = `0.0`
- `void set_time_offset(value: float)`
- `float get_time_offset()`

Seconds added to the position before looking up segments. Positive values show segments earlier, negative values later. Use it to fix a delay between the audio and the subtitle without editing the [Subtitle](Class-Subtitle).

## Method Descriptions


### get_playback
`SubtitlePlayback` **get_playback**() const

Returns the [SubtitlePlayback](Class-SubtitlePlayback) that this player drives, for example to call [`SubtitlePlayback.get_active_segments()`](Class-SubtitlePlayback#get_active_segments).

### get_playback_position
`float` **get_playback_position**() const

Returns the position of the own clock, or the last position read from the sync node, in seconds, without `time_offset`.

### is_playing
`bool` **is_playing**() const

Returns `true` if the own clock runs, or, with a sync node, if the sync node was playing at the last update.

### play
`void` **play**(from_position: `float` = `0.0`)

Starts the own clock at `from_position` seconds and emits the segments active at that time. Not allowed with a `sync_node`: play the sync node instead.

### seek
`void` **seek**(position: `float`)

Moves the own clock to `position` seconds. While playing, the segments change at once (see [`SubtitlePlayback.seek()`](Class-SubtitlePlayback#seek)). Not allowed with a `sync_node`.

### stop
`void` **stop**()

Stops the own clock, sets the position to `0.0` and ends all active segments. Not allowed with a `sync_node`.

## Example

**GDScript**

```gdscript
func _ready():
    $SubtitlePlayer.segment_changed.connect(_on_segment_changed)
    $Voice.play()

func _on_segment_changed(segment):
    $SubtitleLabel.text = SubtitleServer.get_display_text($SubtitlePlayer.subtitle, segment) if segment else ""
```

**C#**

```csharp
public override void _Ready()
{
    var player = GetNode<SubtitlePlayer>("SubtitlePlayer");
    var label = GetNode<Label>("SubtitleLabel");
    player.SegmentChanged += segment => label.Text = segment != null ? SubtitleServer.GetDisplayText(player.Subtitle, segment) : "";
    GetNode<AudioStreamPlayer>("Voice").Play();
}
```

## Guides


- [Guide: Subtitle player](Subtitle-Player)
- [Guide: Subtitles](Subtitles)
- [Dialogue and cutscenes](Dialogue-And-Cutscenes)
- [Subtitle display](Subtitle-Display)
