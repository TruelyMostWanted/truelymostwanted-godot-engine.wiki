# Subtitle

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#227](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/227) [!231](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/231)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A timed list of texts: subtitles and closed captions.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Format](#enum-format)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [auto_translate](#auto_translate)<br>
&emsp;5.2\. [language](#language)<br>
&emsp;5.3\. [segments](#segments)<br>
&emsp;5.4\. [time_offset](#time_offset)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_segment](#add_segment)<br>
&emsp;6.2\. [clear_segments](#clear_segments)<br>
&emsp;6.3\. [find_segment_at](#find_segment_at)<br>
&emsp;6.4\. [get_end_time](#get_end_time)<br>
&emsp;6.5\. [get_segment](#get_segment)<br>
&emsp;6.6\. [get_segment_count](#get_segment_count)<br>
&emsp;6.7\. [get_segments_at](#get_segments_at)<br>
&emsp;6.8\. [get_start_time](#get_start_time)<br>
&emsp;6.9\. [get_translatable_strings](#get_translatable_strings)<br>
&emsp;6.10\. [load_from_file](#load_from_file)<br>
&emsp;6.11\. [load_from_text](#load_from_text)<br>
&emsp;6.12\. [merge_segments](#merge_segments)<br>
&emsp;6.13\. [remove_segment](#remove_segment)<br>
&emsp;6.14\. [save_to_file](#save_to_file)<br>
&emsp;6.15\. [set_from_data_table](#set_from_data_table)<br>
&emsp;6.16\. [shift_times](#shift_times)<br>
&emsp;6.17\. [sort_segments](#sort_segments)<br>
&emsp;6.18\. [split_segment](#split_segment)<br>
&emsp;6.19\. [sync_times](#sync_times)<br>
&emsp;6.20\. [to_data_table](#to_data_table)<br>
&emsp;6.21\. [to_text](#to_text)<br>
&emsp;6.22\. [validate](#validate)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description


A `Subtitle` holds [SubtitleSegment](Class-SubtitleSegment)s, each with a time range and a text. It knows nothing about audio or video: [SubtitleServer](Class-SubtitleServer) plays it on a track, driven by any clock, for example the position of an [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html), a [VideoStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_videostreamplayer.html) or an [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html), or its own clock.

The subtitle emits `Resource.changed` when one of its segments emits it, so an edit of a segment's times or text reaches everything that listens to the subtitle, such as [SubtitlePlayback](Class-SubtitlePlayback).

Subtitle files load as `Subtitle` through [ResourceLoader](Class-ResourceLoader), also from `user://` and packs, and [ResourceSaver](Class-ResourceSaver) writes them, in every format of `Format`: SubRip (`.srt`), WebVTT (`.vtt`), TTML/DFXP (`.ttml`, `.dfxp`), SubStation Alpha (`.ass`, `.ssa`) and YouTube SBV (`.sbv`). The extension picks the format. The rules below are those of SubRip; the other formats map their own speaker, italics and top placement (see `Format`). Styling is not read. Formatting is removed on loading: `<i>`, `<b>`, `<u>`, `<font>` and `{\an8}`-style tags. Kinds and speakers are recognized: a text fully in brackets (`[Applause]` or `(Applause)`) becomes `SubtitleSegment.KIND_SOUND`, a text between music notes becomes `SubtitleSegment.KIND_MUSIC`, a leading name in capitals (`JOHN: Hello`) becomes [`SubtitleSegment.speaker`](Class-SubtitleSegment#speaker), and a text fully in `<i>` sets [`SubtitleSegment.off_screen`](Class-SubtitleSegment#off_screen). Saving writes these decorations back, so the file works in any video player. Saved as `.tres`, every property is kept.



## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [auto_translate](#auto_translate) | `false` |
| 0.1.0 | `String` | [language](#language) | `""` |
| 0.1.0 | `SubtitleSegment[]` | [segments](#segments) | `[]` |
| 0.1.0 | `float` | [time_offset](#time_offset) | `0.0` |

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [add_segment](#add_segment)(segment: `SubtitleSegment`) |
| 0.1.0 | `void` | [clear_segments](#clear_segments)() |
| 0.1.0 | `SubtitleSegment` | [find_segment_at](#find_segment_at)(time: `float`) const |
| 0.1.0 | `float` | [get_end_time](#get_end_time)() const |
| 0.1.0 | `SubtitleSegment` | [get_segment](#get_segment)(index: `int`) const |
| 0.1.0 | `int` | [get_segment_count](#get_segment_count)() const |
| 0.1.0 | `SubtitleSegment[]` | [get_segments_at](#get_segments_at)(time: `float`) const |
| 0.1.0 | `float` | [get_start_time](#get_start_time)() const |
| 0.1.0 | `PackedStringArray[]` | [get_translatable_strings](#get_translatable_strings)() const |
| 0.1.0 | `Error` | [load_from_file](#load_from_file)(path: `String`) |
| 0.1.0 | `Error` | [load_from_text](#load_from_text)(text: `String`, format: `Format`) |
| 0.1.0 | `Error` | [merge_segments](#merge_segments)(index: `int`, count: `int` = `2`) |
| 0.1.0 | `void` | [remove_segment](#remove_segment)(index: `int`) |
| 0.1.0 | `Error` | [save_to_file](#save_to_file)(path: `String`) const |
| 0.1.0 | `Error` | [set_from_data_table](#set_from_data_table)(table: `DataTable`) |
| 0.1.0 | `void` | [shift_times](#shift_times)(seconds: `float`) |
| 0.1.0 | `void` | [sort_segments](#sort_segments)() |
| 0.1.0 | `int` | [split_segment](#split_segment)(index: `int`, time: `float`) |
| 0.1.0 | `void` | [sync_times](#sync_times)(first_time: `float`, first_target: `float`, second_time: `float`, second_target: `float`) |
| 0.1.0 | `DataTable` | [to_data_table](#to_data_table)() const |
| 0.1.0 | `String` | [to_text](#to_text)(format: `Format`) const |
| 0.1.0 | `SubtitleValidation` | [validate](#validate)(max_characters_per_second: `float` = `20.0`) const |

## Enumerations


### enum Format

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `FORMAT_SRT` | 0 | SubRip (`.srt`) without formatting. |
| 0.1.0 | `FORMAT_VTT` | 1 | WebVTT (`.vtt`): the web format (HTML5 video, YouTube, Vimeo). Speakers as `<v Name>`, top placement as the cue setting `line:0`. |
| 0.1.0 | `FORMAT_TTML` | 2 | TTML / DFXP (`.ttml`, `.dfxp`): the XML format of broadcasters and streaming services. Reads clock times, frames (`ttp:frameRate`), offsets (`1.5s`, `1500ms`, `90f`, ticks) and `dur`; `xml:lang` becomes `language`. Off-screen as `tts:fontStyle="italic"`. |
| 0.1.0 | `FORMAT_ASS` | 3 | Advanced SubStation Alpha (`.ass`; `.ssa` is read too, and written in the `.ass` dialect): the format of subtitle editors such as Aegisub. Speakers in the `Name` field, `{\i1}` for italics, `{\an8}` for the top; styles and other override tags are dropped. |
| 0.1.0 | `FORMAT_SBV` | 4 | YouTube SBV (`.sbv`): times and text only. |
| 0.1.0 | `FORMAT_MAX` | 5 | Represents the size of the `Format` enum. |

## Property Descriptions


### auto_translate
`bool` **auto_translate** = `false`
- `void set_auto_translate(value: bool)`
- `bool is_auto_translate()`

If `true`, [SubtitleServer](Class-SubtitleServer) passes each [`SubtitleSegment.text`](Class-SubtitleSegment#text) through `TranslationServer.translate()`, with [`SubtitleSegment.translation_context`](Class-SubtitleSegment#translation_context) as the context. The texts are then translation keys or source texts.

### language
`String` **language** = `""`
- `void set_language(value: String)`
- `String get_language()`

The locale of the texts, such as `"de"` or `"en_US"`. Informational.

### segments
`SubtitleSegment[]` **segments** = `[]`
- `void set_segments(value: SubtitleSegment[])`
- `SubtitleSegment[] get_segments()`

The segments. Keep them sorted by start time (`sort_segments()`); `validate()` and the Inspector expect it.

### time_offset
`float` **time_offset** = `0.0`
- `void set_time_offset(value: float)`
- `float get_time_offset()`

Added to every segment time when the subtitle is played or queried. Video editors often start their timeline at `01:00:00`; a SubRip file exported from them needs `-3600.0`. The Inspector suggests the value.

## Method Descriptions


### add_segment
`void` **add_segment**(segment: `SubtitleSegment`)

Inserts `segment` after the last segment that starts at the same time or earlier, so the list stays sorted by start time.

### clear_segments
`void` **clear_segments**()

Removes all segments.

### find_segment_at
`SubtitleSegment` **find_segment_at**(time: `float`) const

Returns the first segment shown at the playback time `time` (`time_offset` included), or `null`.

### get_end_time
`float` **get_end_time**() const

Returns the latest [`SubtitleSegment.end_time`](Class-SubtitleSegment#end_time) plus `time_offset`, or `0.0` without segments.

### get_segment
`SubtitleSegment` **get_segment**(index: `int`) const

Returns the segment at `index`.

### get_segment_count
`int` **get_segment_count**() const

Returns the number of segments.

### get_segments_at
`SubtitleSegment[]` **get_segments_at**(time: `float`) const

Returns all segments shown at the playback time `time` (`time_offset` included), in list order. Overlapping segments are all returned.

### get_start_time
`float` **get_start_time**() const

Returns the earliest [`SubtitleSegment.start_time`](Class-SubtitleSegment#start_time) plus `time_offset`, or `0.0` without segments.

### get_translatable_strings
`PackedStringArray[]` **get_translatable_strings**() const

Returns one entry per segment with text, then one per speaker, for POT generation: `[text, context, "", comment]` with [`SubtitleSegment.translation_context`](Class-SubtitleSegment#translation_context) as the context and `"Speaker: name"` as the translator comment when [`SubtitleSegment.speaker`](Class-SubtitleSegment#speaker) is set. The editor uses it for subtitle files (`.srt`, `.vtt`, ...) and `Subtitle` resources added to the POT generation list (**Project Settings > Localization > POT Generation**). After the segment entries come the speakers: one entry per speaker of the dialog lines, `[name, "speaker", "", "Speaker name"]`, translated by `SubtitleLabel` and `SubtitleServer.get_display_speaker()`. Captions have no speaker name, so none is listed for them. The entries do not depend on `auto_translate`.

### load_from_file
`Error` **load_from_file**(path: `String`)

Replaces the segments with those of the subtitle file at `path` and resets `time_offset` to `0.0`. The extension picks the format (see `Format`); an unknown extension returns `ERR_FILE_UNRECOGNIZED`. Unlike [`ResourceLoader.load()`](Class-ResourceLoader#load), this fills an existing resource and skips the resource cache.

### load_from_text
`Error` **load_from_text**(text: `String`, format: `Format`)

Replaces the segments with those read from `text` and resets `time_offset` to `0.0`. Cues that can't be read are skipped. Returns `ERR_PARSE_ERROR` if `text` has content but not a single cue could be read; the subtitle is then unchanged.

### merge_segments
`Error` **merge_segments**(index: `int`, count: `int` = `2`)

Merges `count` consecutive segments, starting at `index`, into the segment at `index`: it spans from the earliest start to the latest end, and its text is the texts of all merged segments, one per line. Speaker, kind and the other properties of the first segment are kept; the other segments are removed. Returns `ERR_INVALID_PARAMETER` if `count` is less than 2 or the range is outside the list.

**GDScript**
```gdscript
subtitle.merge_segments(0) # The first two segments become one.
```

**C#**
```csharp
subtitle.MergeSegments(0); // The first two segments become one.
```

### remove_segment
`void` **remove_segment**(index: `int`)

Removes the segment at `index`.

### save_to_file
`Error` **save_to_file**(path: `String`) const

Writes the subtitle to `path` in the format of its extension (see `Format`), like `to_text()`. An unknown extension returns `ERR_FILE_UNRECOGNIZED`.

### set_from_data_table
`Error` **set_from_data_table**(table: `DataTable`)

Replaces `segments` with new [SubtitleSegment](Class-SubtitleSegment)s read from the rows of `table`, the inverse of `to_data_table()`. Columns are found by name; a missing column, or a cell a row does not have, leaves the default of the property. A `kind` or `placement` out of range is clamped. Emits `Resource.changed`. `time_offset`, `language` and `auto_translate` are not changed. Returns `ERR_INVALID_PARAMETER` if `table` is `null`.

### shift_times
`void` **shift_times**(seconds: `float`)

Adds `seconds` to the start and end time of every segment. Unlike `time_offset`, this changes the segments themselves. See also `sync_times()`.

### sort_segments
`void` **sort_segments**()

Sorts the segments by start time, then by end time. Segments with the same times keep their order.

### split_segment
`int` **split_segment**(index: `int`, time: `float`)

Splits the segment at `index` at `time`, which must lie between its start and end time. The segment ends at `time`; a copy of it (same speaker, kind, placement and translation context) starts there and is inserted after it. The text is divided at the line break nearest to where `time` falls within the segment, else at the nearest space; a text without either stays in the first segment. Returns the index of the new segment, or `-1` if the segment or the time is invalid.

### sync_times
`void` **sync_times**(first_time: `float`, first_target: `float`, second_time: `float`, second_target: `float`)

Two-point sync: moves and stretches all segment times so that `first_time` becomes `first_target` and `second_time` becomes `second_target`, with every other time mapped linearly between them. Use it for a subtitle that drifts against its audio or video, for example one made for a different frame rate: pick an early and a late segment and the times at which they should start. `second_time` must differ from `first_time`, and the targets must keep the order of the times.

**GDScript**
```gdscript
# The first line should start at 2.0 s, the line that now starts at 60.0 s at 62.5 s.
subtitle.sync_times(1.5, 2.0, 60.0, 62.5)
```

**C#**
```csharp
// The first line should start at 2.0 s, the line that now starts at 60.0 s at 62.5 s.
subtitle.SyncTimes(1.5, 2.0, 60.0, 62.5);
```

### to_data_table
`DataTable` **to_data_table**() const

Returns a new [DataTable](Class-DataTable) with one row per segment and one column per segment property: `start_time` and `end_time` (float, seconds), `text`, `kind` (int, `SubtitleSegment.Kind`), `speaker`, `off_screen` (bool), `placement` (int, `SubtitleSegment.Placement`) and `translation_context`. `kind` and `placement` have an enum hint, so a [DataTableGrid](Class-DataTableGrid) edits them with a drop-down. Times are segment times, without `time_offset`. An empty slot of `segments` becomes a row without cells. The table is a copy: changing it does not change the subtitle until `set_from_data_table()` is called.

**GDScript**
```gdscript
var table = subtitle.to_data_table()
table.set_cell(0, table.find_column("text"), "Edited")
subtitle.set_from_data_table(table)
```

**C#**
```csharp
DataTable table = subtitle.ToDataTable();
table.SetCell(0, table.FindColumn("text"), "Edited");
subtitle.SetFromDataTable(table);
```

### to_text
`String` **to_text**(format: `Format`) const

Returns the subtitle as text in `format`. Every format adds `time_offset` to the written times and writes the cues sorted by start time. For SubRip, the cues are sorted by start time and numbered from 1, and segments without text are left out, because an empty cue cannot be read back; `time_offset` is added to the written times, because SubRip has no offset field; decorations are written back (`[Applause]`, music notes, `JOHN: ` in capitals, `<i>` for [`SubtitleSegment.off_screen`](Class-SubtitleSegment#off_screen)); lines end with `\n`.

### validate
`SubtitleValidation` **validate**(max_characters_per_second: `float` = `20.0`) const

Checks the segments for invalid times, empty texts, overlaps and text that is too long to read in time. A reading speed above `max_characters_per_second` counts as too fast; `0.0` skips this check. The Inspector shows the result.

## Example

**GDScript**

```gdscript
var subtitle: Subtitle = load("res://dialog/intro.srt")
subtitle.time_offset = -3600.0 # The file was exported from a timeline starting at 01:00:00.

SubtitleServer.text_changed.connect(func(_track_id, text): $SubtitleLabel.text = text)
SubtitleServer.play(subtitle, $Voice.get_playback_position)
$Voice.play()
```

**C#**

```csharp
var subtitle = GD.Load<Subtitle>("res://dialog/intro.srt");
subtitle.TimeOffset = -3600.0; // The file was exported from a timeline starting at 01:00:00.

SubtitleServer.Singleton.TextChanged += (trackId, text) => GetNode<Label>("SubtitleLabel").Text = text;
var voice = GetNode<AudioStreamPlayer>("Voice");
SubtitleServer.Play(subtitle, new Callable(voice, AudioStreamPlayer.MethodName.GetPlaybackPosition));
voice.Play();
```

## Guides


- [Guide: Subtitles](Subtitles)
- [Dialogue graphs](Dialogue-Graphs)
- [Subtitle Player](Subtitle-Player)
- [Subtitles dock](Subtitles-Dock)
