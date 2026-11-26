# SubtitlePlayer

**Inherits:** [Node](Class-Node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Plays a [Subtitle](Class-Subtitle) in sync with an audio, video or animation player and signals when segments change.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [segment_changed(segment: `SubtitleSegment`)](#segment_changedsegment-subtitlesegment)<br>
&emsp;5.2\. [segment_ended(segment: `SubtitleSegment`)](#segment_endedsegment-subtitlesegment)<br>
&emsp;5.3\. [segment_started(segment: `SubtitleSegment`)](#segment_startedsegment-subtitlesegment)<br>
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
&emsp;7.6\. [stop](#stop)
<!-- /toc -->

## Description

Assign a `subtitle` and a `sync_node` in the Inspector, then connect `segment_changed` to a [Label](https://docs.godotengine.org/en/stable/classes/class_label.html) or any other node that shows text. The player then follows the time of the sync node every frame. The sync node can be an [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html), [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html), [AudioStreamPlayer3D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer3d.html), [VideoStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_videostreamplayer.html) or [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html). Playing, pausing, seeking and stopping the sync node is all the control you need.

Without a sync node, the player has a clock of its own: control it with `play()`, `seek()` and `stop()`, or start it with `autoplay`.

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

The player updates in the process step, so it follows [`Node.process_mode`](Class-Node#process_mode) and stops while the tree is paused. It does not run in the editor. All of its logic is in a [SubtitlePlayback](Class-SubtitlePlayback), which `get_playback()` returns.

**Note:** When the sync node stops playing, the active segments end. An [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) with `AudioStreamPlayer.stream_paused` also counts as stopped. A paused [VideoStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_videostreamplayer.html) keeps its segments.

## Tutorials

- [Guide: Subtitle player](Subtitle-Player)
- [Guide: Subtitles](Subtitles)

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [autoplay](#autoplay) | `false` |
| `Subtitle` | [subtitle](#subtitle) |  |
| `NodePath` | [sync_node](#sync_node) | `NodePath("")` |
| `float` | [time_offset](#time_offset) | `0.0` |

## Methods

| Return | Signature |
|---|---|
| `SubtitlePlayback` | [get_playback](#get_playback)() const |
| `float` | [get_playback_position](#get_playback_position)() const |
| `bool` | [is_playing](#is_playing)() const |
| `void` | [play](#play)(from_position: `float` = `0.0`) |
| `void` | [seek](#seek)(position: `float`) |
| `void` | [stop](#stop)() |

## Signals

### segment_changed(segment: `SubtitleSegment`)

Emitted when the current segment changes: the active segment that started last, or `null` if none is active. See [`SubtitlePlayback.segment_changed`](Class-SubtitlePlayback#segment_changed).

### segment_ended(segment: `SubtitleSegment`)

Emitted when `segment` stops being active. See [`SubtitlePlayback.segment_ended`](Class-SubtitlePlayback#segment_ended).

### segment_started(segment: `SubtitleSegment`)

Emitted when `segment` becomes active. See [`SubtitlePlayback.segment_started`](Class-SubtitlePlayback#segment_started).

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

The subtitle to play. Assigning another subtitle ends the active segments of the previous one.

### sync_node
`NodePath` **sync_node** = `NodePath("")`
- `void set_sync_node(value: NodePath)`
- `NodePath get_sync_node()`

The node whose time the player follows: an [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html), [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) or [AudioStreamPlayer3D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer3d.html) (`AudioStreamPlayer.get_playback_position()`), a [VideoStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_videostreamplayer.html) (`VideoStreamPlayer.stream_position`) or an [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) (`AnimationPlayer.current_animation_position`). The player follows it only while it is playing. If empty, the player uses its own clock.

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
