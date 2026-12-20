# AudioWaveform

> [!IMPORTANT]
> **CREATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#749](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/749) [!773](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/773)

Inherits: `Control`

A control that draws the waveform of an `AudioStream` or of an audio player. Guide: [Audio Waveform](Audio-Waveform).

<!-- toc -->
**Contents**

1\. [Properties](#properties)<br>
2\. [Signals](#signals)<br>
3\. [Theme items](#theme-items)<br>
4\. [Descriptions](#descriptions)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.1 | float | `end_time` | `0.0` |
| 0.3.1 | int | `frames_per_peak` | `20` |
| 0.3.1 | bool | `mirror` | `false` |
| 0.3.1 | NodePath | `player` | `NodePath("")` |
| 0.3.1 | bool | `seek_on_click` | `true` |
| 0.3.1 | bool | `show_playhead` | `true` |
| 0.3.1 | float | `start_time` | `0.0` |
| 0.3.1 | AudioStream | `stream` | `null` |

## Signals

- `position_clicked(time: float)`: the waveform was clicked with the left mouse button; `time` in seconds.

## Theme items

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.1 | Color | `played_color` | `Color(0.44, 0.73, 0.98, 1)` |
| 0.3.1 | Color | `playhead_color` | `Color(1, 1, 1, 1)` |
| 0.3.1 | Color | `waveform_color` | `Color(0.875, 0.875, 0.875, 1)` |
| 0.3.1 | StyleBox | `background` | flat, dark |

## Descriptions

- `end_time`: where the drawn part ends, in seconds; `0.0` is the end of the stream.
- `frames_per_peak`: frames per peak; smaller is more detail and more memory; a change generates again.
- `mirror`: symmetric around the center line.
- `player`: `AudioStreamPlayer`, `AudioStreamPlayer2D` or `AudioStreamPlayer3D`; wins over `stream`, follows its position.
- `seek_on_click`: a left click seeks a playing player; `position_clicked` is emitted either way.
- `show_playhead` (getter `is_playhead_shown()`): a line at the player's position.
- `start_time`: where the drawn part starts, in seconds.
- `stream`: drawn when no player is set.

C++ header: `scene/gui/audio_waveform.h`.

## Guides

- [Audio Waveform](Audio-Waveform)
