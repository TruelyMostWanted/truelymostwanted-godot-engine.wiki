# VideoStream

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#322](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/322)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Base resource for video streams.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [file](#file)<br>
&emsp;3.2\. [subtitle_path](#subtitle_path)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

Base resource type for all video streams. Classes that derive from `VideoStream` can all be used as resource types to play back videos in [VideoStreamPlayer](Class-VideoStreamPlayer).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| Godot | `String` | [file](#file) | `""` |
| 0.2.0 | `String` | [subtitle_path](#subtitle_path) | `""` |

## Property Descriptions

### file
`String` **file** = `""`
- `void set_file(value: String)`
- `String get_file()`

The video file path or URI that this `VideoStream` resource handles.

For [VideoStreamTheora](https://docs.godotengine.org/en/stable/classes/class_videostreamtheora.html), this filename should be an Ogg Theora video file with the `.ogv` extension.

For [VideoStreamWebm](Class-VideoStreamWebm), this filename should be a WebM video file with the `.webm` extension.

### subtitle_path
`String` **subtitle_path** = `""`
- `void set_subtitle_path(value: String)`
- `String get_subtitle_path()`

Path of the subtitle file for this video: a `.srt`, `.vtt`, `.ttml`, `.dfxp`, `.ass`, `.ssa` or `.sbv` file, or a saved [Subtitle](Class-Subtitle) resource. The Inspector stores it as a `uid://` path if the file has a UID. This is only a path: a [SubtitlePlayer](Class-SubtitlePlayer) loads it when the video plays.

Changing it does not emit `Resource.changed`.

## Guides
- [Playing videos](https://docs.godotengine.org/en/stable/tutorials/animation/playing_videos.html)
- [Runtime file loading and saving](https://docs.godotengine.org/en/stable/tutorials/io/runtime_file_loading_and_saving.html)
- [Dialogue and cutscenes](Dialogue-And-Cutscenes)
- [Subtitle Player](Subtitle-Player)
