# AudioSpectrumTexture

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#928](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/928)

**Inherits:** [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html)

A live texture with the spectrum or the waveform of an audio bus or of one player, for shaders.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum DataMode](#enum-datamode)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [bus](#bus)<br>
&emsp;6.2\. [fall_time](#fall_time)<br>
&emsp;6.3\. [fft_size](#fft_size)<br>
&emsp;6.4\. [max_db](#max_db)<br>
&emsp;6.5\. [max_frequency](#max_frequency)<br>
&emsp;6.6\. [min_db](#min_db)<br>
&emsp;6.7\. [min_frequency](#min_frequency)<br>
&emsp;6.8\. [mode](#mode)<br>
&emsp;6.9\. [player_path](#player_path)<br>
&emsp;6.10\. [rise_time](#rise_time)<br>
&emsp;6.11\. [waveform_length](#waveform_length)<br>
&emsp;6.12\. [width](#width)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [get_player](#get_player)<br>
&emsp;7.2\. [set_player](#set_player)<br>
8\. [Decisions](#decisions)<br>
&emsp;8.1\. [Why does set_player() take a Node?](#why-does-set_player-take-a-node)<br>
&emsp;8.2\. [Why is there a path and a method?](#why-is-there-a-path-and-a-method)<br>
&emsp;8.3\. [Why are both ends of the wave 0 and 1 and not -1 and 1?](#why-are-both-ends-of-the-wave-0-and-1-and-not--1-and-1)<br>
&emsp;8.4\. [Why width and not band_count?](#why-width-and-not-band_count)<br>
&emsp;8.5\. [Why is there no get_level()?](#why-is-there-no-get_level)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** turns the sound that plays right now into a row of pixels.
- **Does not:**
  - draw a whole sound file (that is [AudioWaveformTexture](Class-AudioWaveformTexture))
  - draw bars or lines (that is your shader, two templates are ready)
  - change the sound or the buses (that is `AudioServer`)
- **Used by:** your shaders, materials and scripts, and the inspector preview.
- **Data model:** `AudioSpectrumTexture` in [#1172](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1172).

## Description

The texture is 1 pixel high and [width](#width) pixels wide. Every value is between 0 and 1.

| Channel | `MODE_SPECTRUM` | `MODE_WAVEFORM` |
|---|---|---|
| Red | the louder of both sides | the average of both sides |
| Green | left | left |
| Blue | right | right |
| Alpha | 1 | 1 |

- In a shader, read it with `texture(audio_texture, vec2(UV.x, 0.5)).r`. Do not add the hint `source_color`, it would change the values.
- The source is a bus, or one player if [player_path](#player_path) or [set_player()](#set_player) names one.
- The sound is read before the volume of the source. A player is read before its own volume and distance. A bus is read after its effects, so a player that is turned down is also small on its bus.
- With surround sound, the front left and right are used.
- The values change in every drawn frame while sound plays. `changed` is emitted for a new setting, not for each frame.
- `get_image()` gives a copy of the last drawn frame, also before the first one: then it is silence, never `null`.
- If no new sound arrives, the picture goes to silence: 0 in the spectrum, 0.5 in the waveform.
- In the editor, a still example picture is shown while nothing plays.
- The inspector lists only the settings of the chosen mode. Both modes keep theirs.
- Only the settings are saved.
- One texture can be used in many materials. It is calculated once per frame.
- **Threads:** use it on the main thread. The calculation runs there too, never on the audio thread.
- **Web:** a sound that plays as a sample is played by the browser and gives no data. The texture warns once. Set `playback_type` of the player to Stream.
- **Dedicated server:** no frame is drawn, so the picture stays silent.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `StringName` | [bus](#bus) = `&"Master"` |
| 0.4.0 | `float` | [fall_time](#fall_time) = `0.3` |
| 0.4.0 | `AudioEffectSpectrumAnalyzer.FFTSize` | [fft_size](#fft_size) = `FFT_SIZE_1024` |
| 0.4.0 | `float` | [max_db](#max_db) = `-6.0` |
| 0.4.0 | `float` | [max_frequency](#max_frequency) = `16000.0` |
| 0.4.0 | `float` | [min_db](#min_db) = `-60.0` |
| 0.4.0 | `float` | [min_frequency](#min_frequency) = `20.0` |
| 0.4.0 | `DataMode` | [mode](#mode) = `MODE_SPECTRUM` |
| 0.4.0 | `NodePath` | [player_path](#player_path) = `NodePath("")` |
| 0.4.0 | `float` | [rise_time](#rise_time) = `0.05` |
| 0.4.0 | `float` | [waveform_length](#waveform_length) = `0.02` |
| 0.4.0 | `int` | [width](#width) = `64` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Node` | [get_player](#get_player)() const |
| 0.4.0 | `void` | [set_player](#set_player)(player: `Node`) |

## Enumerations

### enum DataMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `MODE_SPECTRUM` | 0 | Each pixel is the loudness of one frequency band, low sounds left. |
| 0.4.0 | `MODE_WAVEFORM` | 1 | Each pixel is a sample of the current wave. 0.5 is silence. |

In C#: `AudioSpectrumTexture.DataMode.Spectrum` and `AudioSpectrumTexture.DataMode.Waveform`.

## Property Descriptions

### bus
`StringName` **bus** = `&"Master"`
- `void set_bus(value: StringName)`
- `StringName get_bus()`

The audio bus to show. The inspector lists the buses of the project.

- A player in [player_path](#player_path) or [set_player()](#set_player) wins over the bus.
- A name without a bus gives silence and one warning that names it. When a bus with this name appears, the picture starts.

### fall_time
`float` **fall_time** = `0.3`
- `void set_fall_time(value: float)`
- `float get_fall_time()`

Seconds a band needs to fall from 1 to 0. `0.0` follows the sound at once. Only for `MODE_SPECTRUM`.

- Below 0 or not a number: error, the old value stays.

### fft_size
`AudioEffectSpectrumAnalyzer.FFTSize` **fft_size** = `FFT_SIZE_1024`
- `void set_fft_size(value: AudioEffectSpectrumAnalyzer.FFTSize)`
- `AudioEffectSpectrumAnalyzer.FFTSize get_fft_size()`

How finely the sound is split, the same choice as in `AudioEffectSpectrumAnalyzer`. A larger size separates deep tones better but reacts later. Only for `MODE_SPECTRUM`.

- A number outside the enum: error, the old value stays.

### max_db
`float` **max_db** = `-6.0`
- `void set_max_db(value: float)`
- `float get_max_db()`

The loudness in decibels that becomes 1. A pure tone at full volume has about -6 dB. Lower it if your bars stay small. Only for `MODE_SPECTRUM`.

- Lower than [min_db](#min_db): the smaller value of the two counts as the start, no error.
- Equal to [min_db](#min_db): everything from that loudness on is 1, the rest 0.
- Not a number: error, the old value stays.

### max_frequency
`float` **max_frequency** = `16000.0`
- `void set_max_frequency(value: float)`
- `float get_max_frequency()`

The right end of the spectrum in hertz. Only for `MODE_SPECTRUM`.

- Lower than [min_frequency](#min_frequency): the smaller value of the two counts as the left end, no error.
- Above half the mix rate: these bands stay 0.
- Below 1 or not a number: error, the old value stays.

### min_db
`float` **min_db** = `-60.0`
- `void set_min_db(value: float)`
- `float get_min_db()`

The loudness in decibels that becomes 0. Everything quieter is 0 too. Only for `MODE_SPECTRUM`.

- Wrong values: as for [max_db](#max_db).

### min_frequency
`float` **min_frequency** = `20.0`
- `void set_min_frequency(value: float)`
- `float get_min_frequency()`

The left end of the spectrum in hertz. Between both ends, equal steps in pitch have equal width. Only for `MODE_SPECTRUM`.

- Wrong values: as for [max_frequency](#max_frequency).

### mode
`DataMode` **mode** = `MODE_SPECTRUM`
- `void set_mode(value: DataMode)`
- `DataMode get_mode()`

Spectrum or waveform. For both at once, use two textures.

- A number outside the enum: error, the old value stays.

### player_path
`NodePath` **player_path** = `NodePath("")`
- `void set_player_path(value: NodePath)`
- `NodePath get_player_path()`

The `AudioStreamPlayer`, `AudioStreamPlayer2D` or `AudioStreamPlayer3D` to show, as a path from the root of the scene, like `ViewportTexture.viewport_path`. Empty: the [bus](#bus) is shown.

- Setting a path turns on `resource_local_to_scene`, so that every copy of the scene shows its own player. Turn it on for the material too.
- In a texture made by code there is no scene to start from. Use [set_player()](#set_player) there.
- No node at the path, or a node of another type: silence and one error that names the path.

### rise_time
`float` **rise_time** = `0.05`
- `void set_rise_time(value: float)`
- `float get_rise_time()`

Seconds a band needs to rise from 0 to 1. `0.0` follows the sound at once. Only for `MODE_SPECTRUM`.

- Wrong values: as for [fall_time](#fall_time).

### waveform_length
`float` **waveform_length** = `0.02`
- `void set_waveform_length(value: float)`
- `float get_waveform_length()`

How many seconds of the wave are visible, from `0.001` to `0.2`. Only for `MODE_WAVEFORM`.

- The wave is read at [width](#width) evenly spread points, the newest on the right.
- Outside the range or not a number: error, the old value stays.

### width
`int` **width** = `64`
- `void set_width(value: int)`
- `int get_width()`

The number of pixels, from 1 to 4096: the number of bands in the spectrum, the number of points in the waveform. For a smooth line take 256 or more.

- Outside the range: error, the old value stays.

## Method Descriptions

### get_player
`Node` **get_player**() const

Returns the player that is shown, or `null` if the bus is shown.

- On invalid input, such as a path that leads nowhere or a deleted player: `null`, no error.

### set_player
`void` **set_player**(player: `Node`)

Shows this player, for code. It replaces a player found by [player_path](#player_path), the path itself stays as it is.

- All sounds the player plays at that moment are shown together.
- The player stops, pauses or is deleted: silence, no error. The bus is not used instead.
- `null`: back to the player of [player_path](#player_path), or to the [bus](#bus) if the path is empty.
- On invalid input (a node that is none of the three players): error, nothing changes.

## Decisions

### Why does set_player() take a Node?

The three audio players have no common class of their own. (decided by the agent, 2026-12-19)

```gdscript
audio_texture.set_player($Radio)       # AudioStreamPlayer3D
audio_texture.set_player($MenuMusic)   # AudioStreamPlayer
```

### Why is there a path and a method?

The inspector saves a path. A texture made by code has no scene, so it takes the node. (decided by the agent, 2026-12-19)

### Why are both ends of the wave 0 and 1 and not -1 and 1?

Both modes stay in one range, and a `TextureRect` can show them. Shadertoy does the same. (decided by the agent, 2026-12-19)

```gdscript
var wave := audio_texture.get_image().get_pixel(0, 0).r * 2.0 - 1.0
```

### Why width and not band_count?

`AudioWaveformTexture` and Godot's textures call it `width`, and in the waveform a pixel is no band. (decided by the agent, 2026-12-19)

### Why is there no get_level()?

`get_image()` gives every value already. (decided by the agent, 2026-12-19)

```gdscript
var bass := audio_texture.get_image().get_pixel(8, 0).r
```

## Example

**GDScript**
```gdscript
var audio_texture := AudioSpectrumTexture.new()
audio_texture.bus = &"Music"
audio_texture.width = 32
$Bars.material.set_shader_parameter("audio_texture", audio_texture)
```

**C#**
```csharp
var audioTexture = new AudioSpectrumTexture();
audioTexture.Bus = "Music";
audioTexture.Width = 32;
var material = (ShaderMaterial)GetNode<ColorRect>(path: "Bars").Material;
material.SetShaderParameter(param: "audio_texture", value: audioTexture);
```

## Guides

- [Audio Spectrum Texture](Audio-Spectrum-Texture)
