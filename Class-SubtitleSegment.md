# SubtitleSegment

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#227](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/227) [!231](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/231)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One timed text of a [Subtitle](Class-Subtitle): a time range, the text and what kind of text it is.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Kind](#enum-kind)<br>
&emsp;4.2\. [enum Placement](#enum-placement)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [end_time](#end_time)<br>
&emsp;5.2\. [kind](#kind)<br>
&emsp;5.3\. [off_screen](#off_screen)<br>
&emsp;5.4\. [placement](#placement)<br>
&emsp;5.5\. [speaker](#speaker)<br>
&emsp;5.6\. [start_time](#start_time)<br>
&emsp;5.7\. [text](#text)<br>
&emsp;5.8\. [translation_context](#translation_context)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [contains_time](#contains_time)<br>
&emsp;6.2\. [get_duration](#get_duration)<br>
&emsp;6.3\. [is_caption](#is_caption)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

A `SubtitleSegment` is shown from `start_time` until `end_time`. `text` holds the text without decoration: a sound is stored as `Applause`, and [SubtitleServer](Class-SubtitleServer) shows it as `[Applause]` (see [`SubtitleServer.get_display_text()`](Class-SubtitleServer#get_display_text)). This keeps translations clean and lets players turn closed captions off separately from speech ([`SubtitleServer.captions_enabled`](Class-SubtitleServer#captions_enabled)).

Times are segment times in seconds (`1.5` is 1500 ms). When a [Subtitle](Class-Subtitle) is played, its [`Subtitle.time_offset`](Class-Subtitle#time_offset) is added.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `float` | [end_time](#end_time) | `0.0` |
| 0.1.0 | `Kind` | [kind](#kind) | `0` |
| 0.1.0 | `bool` | [off_screen](#off_screen) | `false` |
| 0.1.0 | `Placement` | [placement](#placement) | `0` |
| 0.1.0 | `StringName` | [speaker](#speaker) | `&""` |
| 0.1.0 | `float` | [start_time](#start_time) | `0.0` |
| 0.1.0 | `String` | [text](#text) | `""` |
| 0.1.0 | `StringName` | [translation_context](#translation_context) | `&""` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `bool` | [contains_time](#contains_time)(time: `float`) const |
| 0.1.0 | `float` | [get_duration](#get_duration)() const |
| 0.1.0 | `bool` | [is_caption](#is_caption)() const |

## Enumerations

### enum Kind

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `KIND_DIALOG` | 0 | Spoken text of a character. |
| 0.1.0 | `KIND_NARRATION` | 1 | A narrator. Shown in italics with BBCode. |
| 0.1.0 | `KIND_SOUND` | 2 | A sound, for example `Applause` or `Door creaks`. Shown in brackets: `[Applause]`. |
| 0.1.0 | `KIND_REACTION` | 3 | A sound a character makes, for example `laughs` or `sighs`. Shown in brackets. |
| 0.1.0 | `KIND_MUSIC` | 4 | A description of music, for example `calm music`. Shown between music notes: `♪ calm music ♪`. |
| 0.1.0 | `KIND_LYRICS` | 5 | Words of a song. Shown between music notes, line by line. |
| 0.1.0 | `KIND_ON_SCREEN_TEXT` | 6 | Text that appears in the picture, for example a sign or a letter. |
| 0.1.0 | `KIND_MAX` | 7 | Represents the size of the `Kind` enum. |

C#: `SubtitleSegment.KindEnum` (the enum has the suffix `Enum` because the property `Kind` has the same name).

### enum Placement

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `PLACEMENT_AUTO` | 0 | The game decides, usually at the bottom. |
| 0.1.0 | `PLACEMENT_BOTTOM` | 1 | At the bottom of the screen. |
| 0.1.0 | `PLACEMENT_TOP` | 2 | At the top of the screen. |
| 0.1.0 | `PLACEMENT_MAX` | 3 | Represents the size of the `Placement` enum. |

C#: `SubtitleSegment.PlacementEnum` (the enum has the suffix `Enum` because the property `Placement` has the same name).

## Property Descriptions

### end_time
`float` **end_time** = `0.0`
- `void set_end_time(value: float)`
- `float get_end_time()`

The time in seconds at which the segment disappears.

### kind
`Kind` **kind** = `0`
- `void set_kind(value: Kind)`
- `Kind get_kind()`

What kind of text the segment holds. It decides the decoration in [`SubtitleServer.get_display_text()`](Class-SubtitleServer#get_display_text) and whether the segment is a closed caption (`is_caption()`).

### off_screen
`bool` **off_screen** = `false`
- `void set_off_screen(value: bool)`
- `bool is_off_screen()`

If `true`, the speaker is not visible, for example a voice on the phone. Usually shown in italics. SubRip files mark it with `<i>` around the whole text.

### placement
`Placement` **placement** = `0`
- `void set_placement(value: Placement)`
- `Placement get_placement()`

Where the game should show the segment. `PLACEMENT_TOP` keeps text away from something important at the bottom of the screen. The engine stores the value; the game applies it.

### speaker
`StringName` **speaker** = `&""`
- `void set_speaker(value: StringName)`
- `StringName get_speaker()`

Who speaks, for example to color the text or to show the name. SubRip files mark it with a leading name in capitals (`JOHN: Hello`).

### start_time
`float` **start_time** = `0.0`
- `void set_start_time(value: float)`
- `float get_start_time()`

The time in seconds at which the segment appears.

### text
`String` **text** = `""`
- `void set_text(value: String)`
- `String get_text()`

The text, without decoration. It can have several lines. If [`Subtitle.auto_translate`](Class-Subtitle#auto_translate) is enabled, it is a translation key or a source text for [TranslationServer](https://docs.godotengine.org/en/stable/classes/class_translationserver.html).

### translation_context
`StringName` **translation_context** = `&""`
- `void set_translation_context(value: StringName)`
- `StringName get_translation_context()`

The context passed to `TranslationServer.translate()` when [`Subtitle.auto_translate`](Class-Subtitle#auto_translate) is enabled. Use it when the same text needs different translations.

## Method Descriptions

### contains_time
`bool` **contains_time**(time: `float`) const

Returns `true` if `time` is in the range `start_time` (included) to `end_time` (excluded). `time` is a segment time, without [`Subtitle.time_offset`](Class-Subtitle#time_offset).

### get_duration
`float` **get_duration**() const

Returns `end_time` minus `start_time`, at least `0.0`.

### is_caption
`bool` **is_caption**() const

Returns `true` for closed captions rather than speech: `KIND_SOUND`, `KIND_REACTION`, `KIND_MUSIC` and `KIND_LYRICS`.

## Guides

- [Guide: Subtitles](Subtitles)
- [Subtitle Player](Subtitle-Player)
