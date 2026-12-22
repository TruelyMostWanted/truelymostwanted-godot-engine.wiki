# ClipRecordingOptions

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURES:** [#958](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/958)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

The choices for one clip: format, size, pictures per second, longest time, quality and sound.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Format](#enum-format)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [format](#format)<br>
&emsp;5.2\. [frames_per_second](#frames_per_second)<br>
&emsp;5.3\. [max_height](#max_height)<br>
&emsp;5.4\. [max_length](#max_length)<br>
&emsp;5.5\. [quality](#quality)<br>
&emsp;5.6\. [record_audio](#record_audio)<br>
6\. [Decisions](#decisions)<br>
&emsp;6.1\. [Why is 0 automatic?](#why-is-0-automatic)<br>
&emsp;6.2\. [Why seconds and not a TimeSpan?](#why-seconds-and-not-a-timespan)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds the choices for a clip, in the Inspector, in a file or in a script.
- **Does not:** record anything, or choose the file name (that is [ClipRecorderServer](Class-ClipRecorderServer)).
- **Used by:** [ClipRecorderServer.start_recording](Class-ClipRecorderServer#start_recording).
- **Data model:** #1718 `ClipRecordingOptions`

## Description

Without options, the project settings `display/clips/*` count. They have the same names and start values as the properties below. A new `ClipRecordingOptions` has the start values, not those of your project.

Changing a value while a clip runs changes the next clip. A GIF ignores [quality](#quality) and [record_audio](#record_audio), so the Inspector hides them.

It is a plain resource: no threads of its own, the same on all platforms.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Format` | [format](#format) = `FORMAT_WEBM` |
| 0.4.0 | `int` | [frames_per_second](#frames_per_second) = `0` |
| 0.4.0 | `int` | [max_height](#max_height) = `0` |
| 0.4.0 | `float` | [max_length](#max_length) = `60.0` |
| 0.4.0 | `float` | [quality](#quality) = `0.75` |
| 0.4.0 | `bool` | [record_audio](#record_audio) = `true` |

## Enumerations

### enum Format

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `FORMAT_WEBM` | 0 | A video with sound (VP8 and Opus). For everything longer than a few seconds. |
| 0.4.0 | `FORMAT_GIF` | 1 | A moving picture without sound, at most 256 colors per picture. It repeats forever. For chats and wikis. |
| 0.4.0 | `FORMAT_MAX` | 2 | Number of values. |

## Property Descriptions

### format
`Format` **format** = `FORMAT_WEBM`
- `void set_format(value: Format)`
- `Format get_format()`

The kind of file. If `start_recording()` gets a path, the ending of the path counts instead. An unknown number gives an error and changes nothing.

### frames_per_second
`int` **frames_per_second** = `0`
- `void set_frames_per_second(value: int)`
- `int get_frames_per_second()`

Pictures per second, at most 60. `0` fits the format: WebM 30, GIF 15, GIF on the web 10. A GIF gets at most 50, also with a higher number here: its times are in steps of 0.01 s, and browsers slow pictures below 0.02 s down. A game that runs slower gives fewer pictures. A wrong number gives an error and changes nothing.

### max_height
`int` **max_height** = `0`
- `void set_max_height(value: int)`
- `int get_max_height()`

The clip is at most this high, in pixels, from 16 to 4320. The width follows. `0` fits the format: WebM 720, GIF 480, GIF on the web 270. A smaller view is never made larger. A WebM on the web has the size of the game. A wrong number gives an error and changes nothing.

### max_length
`float` **max_length** = `60.0`
- `void set_max_length(value: float)`
- `float get_max_length()`

Longest time in seconds, from 1 to 3600. Then the clip stops by itself and is saved. A wrong number gives an error and changes nothing.

### quality
`float` **quality** = `0.75`
- `void set_quality(value: float)`
- `float get_quality()`

Quality of a WebM, from 0.01 to 1. At 0.75, one second of 1280 x 720 needs about 0.5 MiB. A wrong number gives an error and changes nothing.

### record_audio
`bool` **record_audio** = `true`
- `void set_record_audio(value: bool)`
- `bool is_record_audio()`

If `true`, a WebM has the sound that the player hears.

## Decisions

### Why is 0 automatic?

(decided by the agent, 2026-12-22) A GIF of 720 pixels and 30 pictures per second is far too large for a chat, a WebM of 480 looks poor. One start value cannot fit both.

```gdscript
var options := ClipRecordingOptions.new()
options.format = ClipRecordingOptions.FORMAT_GIF  # now 480 px and 15 pictures per second
```

### Why seconds and not a TimeSpan?

(decided by the agent, 2026-12-22) The same as for `AnimatedImage` and `AudioStream`.

## Example

**GDScript**
```gdscript
var options := ClipRecordingOptions.new()
options.format = ClipRecordingOptions.FORMAT_GIF
options.max_height = 270
options.max_length = 8.0
ClipRecorderServer.start_recording(null, options)
```

**C#**
```csharp
var options = new ClipRecordingOptions
{
    Format = ClipRecordingOptions.FormatEnum.Gif,
    MaxHeight = 270,
    MaxLength = 8.0f,
};
ClipRecorderServer.StartRecording(options: options);
```

## Guides

- [Record Clips](Record-Clips)
