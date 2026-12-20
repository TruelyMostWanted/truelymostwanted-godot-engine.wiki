# SubtitlePlayback

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#260](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/260)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Plays a [Subtitle](Class-Subtitle) against a time you provide and signals when segments start and end.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [segment_changed(segment: `SubtitleSegment`)](#segment_changedsegment-subtitlesegment)<br>
&emsp;4.2\. [segment_ended(segment: `SubtitleSegment`)](#segment_endedsegment-subtitlesegment)<br>
&emsp;4.3\. [segment_started(segment: `SubtitleSegment`)](#segment_startedsegment-subtitlesegment)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [subtitle](#subtitle)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [get_active_segments](#get_active_segments)<br>
&emsp;6.2\. [get_current_segment](#get_current_segment)<br>
&emsp;6.3\. [get_time](#get_time)<br>
&emsp;6.4\. [reset](#reset)<br>
&emsp;6.5\. [seek](#seek)<br>
&emsp;6.6\. [update](#update)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description


A playback keeps track of the [SubtitleSegment](Class-SubtitleSegment)s that are active at a time. Pass it a time with `update()` (every frame) or `seek()` (a jump). It emits `segment_ended`, `segment_started` and `segment_changed`, in this order, whenever the active segments change. While nothing changes, it emits nothing and does not allocate memory.

[SubtitlePlayer](Class-SubtitlePlayer) drives a playback from a scene. A playback also works on its own, without a scene and without threads, for example in tools, in tests or with a clock of your own:



Times are playback times: the times of the segments plus [`Subtitle.time_offset`](Class-Subtitle#time_offset), as in [`Subtitle.get_segments_at()`](Class-Subtitle#get_segments_at). Finding the active segments costs a binary search over the segments sorted by start time. The segments need not be sorted in the [Subtitle](Class-Subtitle).

**Note:** The playback reports all segments. It does not check [`SubtitleServer.enabled`](Class-SubtitleServer#enabled) or [`SubtitleServer.captions_enabled`](Class-SubtitleServer#captions_enabled). To get the text to show for a segment, use [`SubtitleServer.get_display_text()`](Class-SubtitleServer#get_display_text).

**Note:** The playback reads the segment times again whenever the [Subtitle](Class-Subtitle) emits `Resource.changed`. Changing the times of a single [SubtitleSegment](Class-SubtitleSegment) does not emit this signal on the [Subtitle](Class-Subtitle). Call [`Subtitle.sort_segments()`](Class-Subtitle#sort_segments) or assign `subtitle` again after such a change.

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `Subtitle` | [subtitle](#subtitle) |  |

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `SubtitleSegment[]` | [get_active_segments](#get_active_segments)() const |
| 0.1.0 | `SubtitleSegment` | [get_current_segment](#get_current_segment)() const |
| 0.1.0 | `float` | [get_time](#get_time)() const |
| 0.1.0 | `void` | [reset](#reset)() |
| 0.1.0 | `void` | [seek](#seek)(time: `float`) |
| 0.1.0 | `void` | [update](#update)(time: `float`) |

## Signals


### segment_changed(segment: `SubtitleSegment`)

Emitted after `segment_ended` and `segment_started` when the current segment changes (see `get_current_segment()`). `segment` is `null` when no segment is active. Connect this signal to show one line of text.

### segment_ended(segment: `SubtitleSegment`)

Emitted when `segment` stops being active: its end time has passed, the time jumped away from it, or `reset()` was called.

### segment_started(segment: `SubtitleSegment`)

Emitted when `segment` becomes active. Connect this signal and `segment_ended` to show overlapping segments at the same time.

## Property Descriptions


### subtitle
`Subtitle` **subtitle**
- `void set_subtitle(value: Subtitle)`
- `Subtitle get_subtitle()`

The subtitle to play. Assigning another subtitle first calls `reset()`.

## Method Descriptions


### get_active_segments
`SubtitleSegment[]` **get_active_segments**() const

Returns the segments that are active at `get_time()`, sorted by start time. Overlapping segments are all included.

### get_current_segment
`SubtitleSegment` **get_current_segment**() const

Returns the active segment that started last, or `null` if no segment is active. This is the segment of the last `segment_changed`.

### get_time
`float` **get_time**() const

Returns the time of the last `update()` or `seek()`, in seconds. Returns `0.0` after `reset()`.

### reset
`void` **reset**()

Ends all active segments: emits `segment_ended` for each of them, then `segment_changed` with `null`. The playback forgets its time, so the next `update()` does not report skipped segments.

### seek
`void` **seek**(time: `float`)

Jumps to `time`, forward or backward. Only the segments that are active before or after the jump are reported: segments in between are skipped silently.

### update
`void` **update**(time: `float`)

Moves to `time`, usually once per frame. If `time` is later than the previous time, segments that started and ended in between (after a long frame, or while a browser tab was hidden) still emit `segment_started` and `segment_ended`, but no `segment_changed`. If `time` is earlier, this works like `seek()`.

## Example

**GDScript**

```gdscript
var playback = SubtitlePlayback.new()
var time = 0.0

func _ready():
    playback.subtitle = load("res://intro.srt")
    playback.segment_changed.connect(_on_segment_changed)

func _process(delta):
    time += delta
    playback.update(time)

func _on_segment_changed(segment):
    $SubtitleLabel.text = segment.text if segment else ""
```

**C#**

```csharp
private readonly SubtitlePlayback _playback = new SubtitlePlayback();
private double _time;

public override void _Ready()
{
    _playback.Subtitle = GD.Load<Subtitle>("res://intro.srt");
    _playback.SegmentChanged += segment => GetNode<Label>("SubtitleLabel").Text = segment?.Text ?? "";
}

public override void _Process(double delta)
{
    _time += delta;
    _playback.Update(_time);
}
```

## Guides


- [Guide: Subtitle player](Subtitle-Player)
- [Guide: Subtitles](Subtitles)
