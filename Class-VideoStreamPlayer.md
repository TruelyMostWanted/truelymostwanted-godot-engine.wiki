# VideoStreamPlayer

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
&emsp;5.1\. [subtitle_path](#subtitle_path)
<!-- /toc -->

## Description

A control used for playback of [VideoStream](Class-VideoStream) resources.

Supported video formats are [Ogg Theora](https://www.theora.org/) (`.ogv`, [VideoStreamTheora](https://docs.godotengine.org/en/stable/classes/class_videostreamtheora.html)) and any format exposed via a GDExtension plugin.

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
