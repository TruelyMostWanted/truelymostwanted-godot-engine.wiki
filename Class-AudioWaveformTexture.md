# AudioWaveformTexture

> [!IMPORTANT]
> **CREATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#749](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/749) [!773](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/773)

Inherits: `Texture2D`

A texture that shows the waveform of an `AudioStream`, like `NoiseTexture2D`. Guide: [Audio Waveform](Audio-Waveform#showing-the-waveform-as-a-texture).

<!-- toc -->
**Contents**

1\. [Properties](#properties)<br>
2\. [Enumerations](#enumerations)<br>
3\. [Descriptions](#descriptions)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Properties

| Version | Type | Property | Default |
|---|---|---|---|
| 0.3.1 | AudioStream | `stream` | `null` |
| 0.3.1 | int | `width` | `512` |
| 0.3.1 | int | `height` | `128` |
| 0.3.1 | DrawMode | `mode` | `MODE_WAVEFORM` |
| 0.3.1 | ChannelLayout | `channels` | `CHANNELS_MIXED` |
| 0.3.1 | Color | `color` | `Color(1, 1, 1, 1)` |
| 0.3.1 | Color | `background_color` | `Color(0, 0, 0, 0)` |
| 0.3.1 | float | `start_time` | `0.0` |
| 0.3.1 | float | `end_time` | `0.0` |

## Enumerations

- `DrawMode`: `MODE_WAVEFORM` (min and max sample around a centre line), `MODE_VOLUME` (RMS volume as bars from the bottom).
- `ChannelLayout`: `CHANNELS_MIXED` (one waveform), `CHANNELS_SEPARATE` (one band per channel, left on top).

## Descriptions

- `stream`: decoded once in the background by `AudioWaveformData`; a new stream decodes again.
- `width`, `height`: the size in pixels, 1 or more. Each column covers an equal part of the time range.
- `color`: drawn over `background_color`.
- `start_time`, `end_time`: the drawn part in seconds; `end_time` `0.0` = up to the end.
- `changed`: emitted when the image is ready. Until then the texture is an empty placeholder and `get_image()` returns `null`.
- Saving: only the settings; the image is generated again on load.
- No stream or a stream without a length (`AudioStreamGenerator`): an image of `background_color` only, no error.
- Threads: decoded in a `WorkerThreadPool` task; without threads (Web) in slices per frame. The image is drawn on the main thread.

C++ header: `scene/resources/audio/audio_waveform_texture.h`.

## Guides

- [Audio Waveform](Audio-Waveform)
