# AudioWaveformData

> [!IMPORTANT]
> **CREATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#749](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/749) [!773](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/773)

Inherits: `RefCounted`

Min/max and RMS peaks of an `AudioStream` per channel, generated in the background. `AudioWaveform` and `AudioWaveformTexture` draw them. Guide: [Audio Waveform](Audio-Waveform).

<!-- toc -->
**Contents**

1\. [Methods](#methods)<br>
2\. [Signals](#signals)<br>
3\. [Descriptions](#descriptions)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.1 | AudioWaveformData | `create(stream: AudioStream, frames_per_peak: int = 20)` static |
| 0.3.1 | float | `get_length()` const |
| 0.3.1 | float | `get_max(from: float, to: float)` const |
| 0.3.1 | float | `get_min(from: float, to: float)` const |
| 0.3.1 | bool | `is_ready()` const |

## Signals

- `generated()`: the generation is done (main thread).

## Descriptions

- `create(stream, frames_per_peak)`: starts the generation; `null` for a `null` stream or `frames_per_peak` below 1.
- `get_length()`: length in seconds; `0.0` for streams without a length (ready at once, no error).
- `get_max(from, to)`, `get_min(from, to)`: highest and lowest sample of both channels in the range, -1 to 1; `0.0` where nothing is generated yet.
- `is_ready()`: the generation is done.
- Threads: a `WorkerThreadPool` task; without threads (Web) about 4 ms per frame on the main thread.

C++ header: `scene/audio/audio_waveform_data.h`.

## Guides

- [Audio Waveform](Audio-Waveform)
