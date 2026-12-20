# AudioServer

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Mixes all sounds through the audio buses and sends them to the device. This page lists only what this fork adds. For the other members, see the [Godot class reference](https://docs.godotengine.org/en/stable/classes/class_audioserver.html).

<!-- toc -->
**Contents**

1\. [Planned changes](#planned-changes)<br>
&emsp;1.1\. [Responsibility](#responsibility)<br>
&emsp;1.2\. [Description](#description)<br>
&emsp;1.3\. [Tutorials](#tutorials)<br>
2\. [Methods](#methods)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum BusOutputMode](#enum-busoutputmode)<br>
&emsp;3.2\. [enum StereoSide](#enum-stereoside)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [get_bus_output_mode](#get_bus_output_mode)<br>
&emsp;4.2\. [set_bus_output_mode](#set_bus_output_mode)<br>
5\. [Decisions](#decisions)<br>
&emsp;5.1\. [Why a mode of the bus and not a property of the speaker?](#why-a-mode-of-the-bus-and-not-a-property-of-the-speaker)<br>
&emsp;5.2\. [Why does the Audio panel say "Speaker Nodes Only"?](#why-does-the-audio-panel-say-speaker-nodes-only)<br>
&emsp;5.3\. [Why does automatic go back to direct?](#why-does-automatic-go-back-to-direct)
<!-- /toc -->

## Planned changes

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#926](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926)

### Responsibility

- **Does:** plays a bus through its speakers, and knows for each bus how it is heard.
- **Does not:** know where a speaker is (that is [AudioSpeaker2D](Class-AudioSpeaker2D) and [AudioSpeaker3D](Class-AudioSpeaker3D)).
- **Used by:** the three speakers, the Audio panel of the editor, and your scripts.
- **Data model:** [#1462](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1462), `BusOutput` and `BusSpeaker`

### Description

A bus can be heard directly, through speakers, or both. `BUS_OUTPUT_MODE_AUTO` fits most games: speakers take over while they are there. The mode is saved in the bus layout, and only if it is not automatic. Call the methods on the main thread.

- **Order:** a speaker takes the bus behind its effects and its volume, in the same step of the mixer. So it is not late.
- **In the editor:** the mode is shown and saved, but every bus is heard directly.
- **Web:** `PLAYBACK_TYPE_DEFAULT` means stream instead of sample for a sound whose way to `Master` meets a speaker, or a bus that is not automatic.
  - It also works if the sound started before the speaker. It goes on at its position.
  - `PLAYBACK_TYPE_SAMPLE` stays a sample. It never reaches a speaker, is heard directly, and gives one message.

**GDScript**
```gdscript
func _ready() -> void:
	var radio := AudioServer.get_bus_index(&"Radio")
	AudioServer.set_bus_output_mode(radio, AudioServer.BUS_OUTPUT_MODE_SPEAKERS_ONLY)
```

**C#**
```csharp
public override void _Ready()
{
    int radio = AudioServer.GetBusIndex(busName: "Radio");
    AudioServer.SetBusOutputMode(busIdx: radio, mode: AudioServer.BusOutputMode.SpeakersOnly);
}
```

### Tutorials

- [Audio speakers](Audio-Speakers)

Members: [get_bus_output_mode](#get_bus_output_mode), [set_bus_output_mode](#set_bus_output_mode).

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `BusOutputMode` | [get_bus_output_mode](#get_bus_output_mode)(bus_idx: `int`) const |
| 0.4.0 | `void` | [set_bus_output_mode](#set_bus_output_mode)(bus_idx: `int`, mode: `BusOutputMode`) |

## Enumerations

### enum BusOutputMode

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#926](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926)


| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `BUS_OUTPUT_MODE_AUTO` | 0 | Directly, until a speaker of this bus is switched on. Then only through the speakers. |
| 0.4.0 | `BUS_OUTPUT_MODE_DIRECT_AND_SPEAKERS` | 1 | Directly and through the speakers. |
| 0.4.0 | `BUS_OUTPUT_MODE_SPEAKERS_ONLY` | 2 | Only through speakers. Without one the bus is silent. |

### enum StereoSide

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#926](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926)


Used by `stereo_side` of [AudioSpeaker2D](Class-AudioSpeaker2D#stereo_side) and [AudioSpeaker3D](Class-AudioSpeaker3D#stereo_side).

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `STEREO_SIDE_BOTH` | 0 | Both sides as one signal: half of left plus half of right. |
| 0.4.0 | `STEREO_SIDE_LEFT` | 1 | Only the left side. |
| 0.4.0 | `STEREO_SIDE_RIGHT` | 2 | Only the right side. |

With surround, center, rear and side are added to left and right with a factor of 0.707 before that. The bass channel is left out, because a speaker feeds it by itself.

## Method Descriptions

### get_bus_output_mode

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#926](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926)

`BusOutputMode` **get_bus_output_mode**(bus_idx: `int`) const

Returns how the bus is heard. On invalid input: if there is no bus with this number, an error and `BUS_OUTPUT_MODE_AUTO`.

### set_bus_output_mode

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#926](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926)

`void` **set_bus_output_mode**(bus_idx: `int`, mode: `BusOutputMode`)

Sets how the bus is heard, without a click. `Master` is allowed too. On invalid input: if there is no bus with this number, or the mode is unknown, an error and nothing changes.

## Decisions

### Why a mode of the bus and not a property of the speaker?

Six speakers of one bus could say six different things. The bus has one answer for all.

```gdscript
AudioServer.set_bus_output_mode(dj, AudioServer.BUS_OUTPUT_MODE_DIRECT_AND_SPEAKERS)
```

### Why does the Audio panel say "Speaker Nodes Only"?

Under `Master` the panel already says "Speakers" and means your headphones or boxes. The menu therefore names the nodes. The constants stay short.

```gdscript
AudioServer.set_bus_output_mode(dj, AudioServer.BUS_OUTPUT_MODE_SPEAKERS_ONLY) # "Speaker Nodes Only"
```

### Why does automatic go back to direct?

Music that goes on in the next level would be silent for no visible reason. If it must never be heard directly, take `BUS_OUTPUT_MODE_SPEAKERS_ONLY`.
