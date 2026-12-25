# AudioSpeaker2D

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#926](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926)

**Inherits:** [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html)

Plays an audio bus at a place in 2D.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [attenuation](#attenuation)<br>
&emsp;5.2\. [bus](#bus)<br>
&emsp;5.3\. [enabled](#enabled)<br>
&emsp;5.4\. [max_distance](#max_distance)<br>
&emsp;5.5\. [panning_strength](#panning_strength)<br>
&emsp;5.6\. [stereo_side](#stereo_side)<br>
&emsp;5.7\. [volume_db](#volume_db)<br>
&emsp;5.8\. [volume_linear](#volume_linear)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [execute](#execute)<br>
&emsp;6.2\. [execute_commands](#execute_commands)<br>
7\. [Decisions](#decisions)<br>
&emsp;7.1\. [Why is there no play()?](#why-is-there-no-play)<br>
&emsp;7.2\. [Why does a speaker play both sides as one?](#why-does-a-speaker-play-both-sides-as-one)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)<br>
10\. [Planned Changes](#planned-changes)
<!-- /toc -->

## Responsibility

- **Does:** works out how loud a bus is at its place in 2D, for every listener.
- **Does not:** have a place in 3D (that is [AudioSpeaker3D](Class-AudioSpeaker3D)), or play a file (that is [AudioStreamPlayer2D](Class-AudioStreamPlayer2D))
- **Used by:** your scenes and scripts. It tells [AudioServer](Class-AudioServer) how loud the bus is at its place.
- **Data model:** [#1462](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1462), `AudioSpeaker2D`

## Description

Put one node at every place where the sound of a bus is heard, such as a jukebox or the loudspeakers of a station. Distance, panning and [AudioListener2D](https://docs.godotengine.org/en/stable/classes/class_audiolistener2d.html) work as for `AudioStreamPlayer2D`. The volume follows the place once per physics frame.

- **The bus:** the speaker plays it behind its effects, volume, mute and solo. As long as a speaker is switched on, the bus is heard only through its speakers. The [output mode](Class-AudioServer#enum-busoutputmode) of the bus can change that.
- **No play and no stop:** the player starts and stops the song. Then all speakers of the bus are exactly together.
- **Where it goes:** to the place where the bus goes. This cannot be changed, so a feedback loop is not possible. Speakers on `Master` go to the device and are not seen by the effects of `Master`.
- **In the editor:** speakers are silent, so that previews sound as always.
- **Web:** sounds with the playback type "Default" are mixed as streams if a speaker plays their bus. Without threads each speaker takes time from the game.
- **Warnings at the node:** the bus does not exist, or it is `Master` with the output mode automatic. Then the whole game comes from this place, also menu clicks.
- **Not used:** the audio bus of an `Area2D`. It works for players only.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `float` | [attenuation](#attenuation) = `1.0` |
| 0.4.0 | `StringName` | [bus](#bus) = `&"Master"` |
| 0.4.0 | `bool` | [enabled](#enabled) = `true` |
| 0.4.0 | `float` | [max_distance](#max_distance) = `2000.0` |
| 0.4.0 | `float` | [panning_strength](#panning_strength) = `1.0` |
| 0.4.0 | `AudioServer.StereoSide` | [stereo_side](#stereo_side) = `0` |
| 0.4.0 | `float` | [volume_db](#volume_db) = `0.0` |
| 0.4.0 | `float` | [volume_linear](#volume_linear) = `1.0` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Error` | [execute](#execute)(command: `AudioCommand`) |
| 0.4.0 | `Error` | [execute_commands](#execute_commands)(commands: `AudioCommands`) |

## Property Descriptions

### attenuation
`float` **attenuation** = `1.0`
- `void set_attenuation(value: float)`
- `float get_attenuation()`

The volume falls with the distance as an exponent of this value: 1 is a straight line, more falls faster near the speaker. On invalid input: `NAN` gives an error and changes nothing.

### bus
`StringName` **bus** = `&"Master"`
- `void set_bus(value: StringName)`
- `StringName get_bus()`

The bus that this speaker plays. A change makes no click: the old bus fades out while the new one fades in. On invalid input: if no bus has this name, the speaker is silent and there is one message. If a bus gets this name later, the speaker plays it.

### enabled
`bool` **enabled** = `true`
- `void set_enabled(value: bool)`
- `bool is_enabled()`

Switches the speaker on and off without a click. The sound on the bus goes on. While it is `true` and the node is in the scene tree, the bus counts as a bus with a speaker, at any distance.

### max_distance
`float` **max_distance** = `2000.0`
- `void set_max_distance(value: float)`
- `float get_max_distance()`

Beyond this distance the speaker is silent, in pixels. It still counts as a speaker of its bus. On invalid input: a value of 0 or less gives an error and changes nothing.

### panning_strength
`float` **panning_strength** = `1.0`
- `void set_panning_strength(value: float)`
- `float get_panning_strength()`

How strongly left and right are kept apart. Multiplied with the project setting `audio/general/2d_panning_strength`. On invalid input: a negative value gives an error and changes nothing.

### stereo_side
`AudioServer.StereoSide` **stereo_side** = `0`
- `void set_stereo_side(value: AudioServer.StereoSide)`
- `AudioServer.StereoSide get_stereo_side()`

Which side of the bus this speaker plays. `STEREO_SIDE_BOTH` plays both as one signal, so nothing gets lost. Take left and right for two boxes beside a screen. On invalid input: an unknown number gives an error and changes nothing.

### volume_db
`float` **volume_db** = `0.0`
- `void set_volume_db(value: float)`
- `float get_volume_db()`

The volume of this speaker, in decibels. It comes on top of the volume of the bus. On invalid input: `NAN` gives an error and changes nothing.

### volume_linear
`float` **volume_linear** = `1.0`
- `void set_volume_linear(value: float)`
- `float get_volume_linear()`

The same volume as a factor: 1 is unchanged, 0.5 is about half of the level. It is not saved, [volume_db](#volume_db) is. On invalid input: a negative value gives an error and changes nothing.

## Method Descriptions

### execute
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589)

`Error` **execute**(command: `AudioCommand`)

Runs "Set Volume" on this speaker. `AudioCommand.channel` is not read. A negative `fade_time` sets the value at once. A new move starts where the old one stands. The move runs in the process step of the speaker, so it waits in a pause unless `process_mode` says otherwise. The mix ramps the gain from the start to the end of each block, so nothing clicks; this ramp is new for every `volume_db` change of a speaker.

The value moves evenly in dB, as on a channel and a player: from 0 to -12 dB in 1 s it stands at -3 dB after 0.25 s. Silence counts as -80 dB while it moves. `AudioCommand.fade_curve` is not read.

Two speakers that swap dip half way. One goes from 0 to -80 dB, the other from -80 to 0 dB: both stand at -40 dB half way, so the song is nearly gone for a moment. Ends that lie closer together make the dip small: between 0 and -12 dB both stand at -6 dB. The numbers: [#1593](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1593), "Speakers", Limits.

The heard volume adds up in dB: the player, then the bus, then the speaker. A player at +6 dB, a bus at -3 dB and a speaker at +2 dB give +5 dB, before distance.

On invalid input, nothing changes:

| Input | Result |
|---|---|
| `null` | error, `ERR_INVALID_PARAMETER` |
| The speaker is not in the scene tree | error, `ERR_UNCONFIGURED` |
| Any other command than "Set Volume" | error that names the player of the bus, `ERR_UNAVAILABLE` |

Leaving the tree ends a move; the value stays where it stands. Threads: main thread only. Web: no extra mixing, the move only sets a number.

### execute_commands
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589)

`Error` **execute_commands**(commands: `AudioCommands`)

Runs all commands in order. If one fails, the others still run. Returns `OK` or the first error. `null` gives an error and `ERR_INVALID_PARAMETER`.

Nothing waits: every command runs inside this call, one right after the other, also when the one before started a move. So a list holds what happens at one moment: of two moves only the last one runs.

## Decisions

### Why is there no play()?

The player has it already. With two places to start a song, speakers could be at different positions of it.

```gdscript
$Song.play()               # The song.
$Jukebox.enabled = true # Where it is heard.
```

### Why does a speaker play both sides as one?

A player keeps left and right apart. With the speaker on the right of the listener, a guitar that is only on the left side of the song would be silent.

```gdscript
$Jukebox.stereo_side = AudioServer.STEREO_SIDE_BOTH # Default: the whole song from this box.
```

## Example

**GDScript**
```gdscript
func add_loudspeaker(place: Vector2) -> void:
	var speaker := AudioSpeaker2D.new()
	speaker.bus = &"Station"
	speaker.max_distance = 600.0
	speaker.position = place
	add_child(speaker)
```

**C#**
```csharp
public void AddLoudspeaker(Vector2 place)
{
    var speaker = new AudioSpeaker2D
    {
        Bus = "Station",
        MaxDistance = 600.0f,
        Position = place,
    };
    AddChild(node: speaker);
}
```

## Guides

- [Audio speakers](Audio-Speakers)
- [Audio commands on players](Audio-Commands-On-Players)

## Planned Changes

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589)

The speaker runs "Set Volume" of an [AudioCommand](Class-AudioCommand#commands-on-players-and-speakers): `volume_db` moves to the value of the command over `fade_time`. The knob of a box, as data. Guide: [Audio Commands On Players](Audio-Commands-On-Players).

- **Does:** moves its own `volume_db`, from where it stands.
- **Does not:** play or stop (that is the player of its bus), or change the bus volume (that is the settings menu, [AudioBusSettings](Class-AudioBusSettings)).
- **Data model:** [#1595](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1595), `SpeakerVolumeMove`

Members: [execute](#execute), [execute_commands](#execute_commands).

**GDScript**
```gdscript
var down := AudioCommand.new()
down.command = AudioCommand.COMMAND_SET_VOLUME
down.volume_db = -80.0
down.fade_time = 0.5
$AudioSpeaker2D.execute(down)
```

**C#**
```csharp
var down = new AudioCommand();
down.Command = AudioCommand.CommandEnum.SetVolume;
down.VolumeDb = -80.0f;
down.FadeTime = 0.5f;
GetNode<AudioSpeaker2D>(path: "AudioSpeaker2D").Execute(command: down);
```
