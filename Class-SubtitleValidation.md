# SubtitleValidation

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#227](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/227) [!231](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/231)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The result of [`Subtitle.validate()`](Class-Subtitle#validate): the segments with problems.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [empty_text_segments](#empty_text_segments)<br>
&emsp;5.2\. [fast_reading_segments](#fast_reading_segments)<br>
&emsp;5.3\. [invalid_time_segments](#invalid_time_segments)<br>
&emsp;5.4\. [overlapping_segments](#overlapping_segments)<br>
&emsp;5.5\. [unknown_speaker_segments](#unknown_speaker_segments)<br>
&emsp;5.6\. [valid](#valid)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [get_problem_count](#get_problem_count)
<!-- /toc -->

## Description

Each list holds indices into [`Subtitle.segments`](Class-Subtitle#segments). A segment can be in more than one list.

## Tutorials

- [Guide: Subtitles](Subtitles)

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `PackedInt32Array` | [empty_text_segments](#empty_text_segments) | `PackedInt32Array()` |
| 0.1.0 | `PackedInt32Array` | [fast_reading_segments](#fast_reading_segments) | `PackedInt32Array()` |
| 0.1.0 | `PackedInt32Array` | [invalid_time_segments](#invalid_time_segments) | `PackedInt32Array()` |
| 0.1.0 | `PackedInt32Array` | [overlapping_segments](#overlapping_segments) | `PackedInt32Array()` |
| 0.1.0 | `PackedInt32Array` | [unknown_speaker_segments](#unknown_speaker_segments) | `PackedInt32Array()` |
| 0.1.0 | `bool` | [valid](#valid) | `true` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `int` | [get_problem_count](#get_problem_count)() const |

## Property Descriptions

### empty_text_segments
`PackedInt32Array` **empty_text_segments** = `PackedInt32Array()`
- `PackedInt32Array get_empty_text_segments()`

Segments without text (only spaces count as empty).

### fast_reading_segments
`PackedInt32Array` **fast_reading_segments** = `PackedInt32Array()`
- `PackedInt32Array get_fast_reading_segments()`

Segments with more characters per second than the limit passed to [`Subtitle.validate()`](Class-Subtitle#validate): too much text to read in the time they are shown.

### invalid_time_segments
`PackedInt32Array` **invalid_time_segments** = `PackedInt32Array()`
- `PackedInt32Array get_invalid_time_segments()`

Segments whose [`SubtitleSegment.end_time`](Class-SubtitleSegment#end_time) is not after their [`SubtitleSegment.start_time`](Class-SubtitleSegment#start_time), segments with a negative start time, and empty slots in the array.

### overlapping_segments
`PackedInt32Array` **overlapping_segments** = `PackedInt32Array()`
- `PackedInt32Array get_overlapping_segments()`

Segments that are still shown when the next segment starts. Overlaps are allowed (two people talking at once), but often a timing mistake.

### unknown_speaker_segments
`PackedInt32Array` **unknown_speaker_segments** = `PackedInt32Array()`

Dialog segments (not closed captions) whose [`SubtitleSegment.speaker`](Class-SubtitleSegment#speaker) is not an id of [`SubtitleServer.speakers`](Class-SubtitleServer#speakers), for example after a speaker was renamed. Only checked when the project has speakers; ids ignore case.

### valid
`bool` **valid** = `true`
- `bool is_valid()`

`true` if all lists are empty.

## Method Descriptions

### get_problem_count
`int` **get_problem_count**() const

Returns the number of entries in all lists together.
