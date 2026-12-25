# AudioSpeaker3D

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#926](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926)

**Inherits:** [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html)

Plays an audio bus at a place in 3D.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [attenuation_filter_cutoff_hz](#attenuation_filter_cutoff_hz)<br>
&emsp;5.2\. [attenuation_filter_db](#attenuation_filter_db)<br>
&emsp;5.3\. [attenuation_model](#attenuation_model)<br>
&emsp;5.4\. [bus](#bus)<br>
&emsp;5.5\. [emission_angle_degrees](#emission_angle_degrees)<br>
&emsp;5.6\. [emission_angle_enabled](#emission_angle_enabled)<br>
&emsp;5.7\. [emission_angle_filter_attenuation_db](#emission_angle_filter_attenuation_db)<br>
&emsp;5.8\. [enabled](#enabled)<br>
&emsp;5.9\. [max_db](#max_db)<br>
&emsp;5.10\. [max_distance](#max_distance)<br>
&emsp;5.11\. [panning_strength](#panning_strength)<br>
&emsp;5.12\. [stereo_side](#stereo_side)<br>
&emsp;5.13\. [unit_size](#unit_size)<br>
&emsp;5.14\. [volume_db](#volume_db)<br>
&emsp;5.15\. [volume_linear](#volume_linear)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [execute](#execute)<br>
&emsp;6.2\. [execute_commands](#execute_commands)<br>
7\. [Decisions](#decisions)<br>
&emsp;7.1\. [Why is there no play()?](#why-is-there-no-play)<br>
&emsp;7.2\. [Why does a speaker play both sides as one?](#why-does-a-speaker-play-both-sides-as-one)<br>
&emsp;7.3\. [Does leaving the range switch the bus back?](#does-leaving-the-range-switch-the-bus-back)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)<br>
10\. [Planned Changes](#planned-changes)
<!-- /toc -->

## Responsibility

- **Does:** works out how loud and how dull a bus is at its place in 3D, for every listener.
- **Does not:** have a place in 2D (that is [AudioSpeaker2D](Class-AudioSpeaker2D)), or play a file (that is [AudioStreamPlayer3D](Class-AudioStreamPlayer3D))
- **Used by:** your scenes and scripts. It tells [AudioServer](Class-AudioServer) how loud the bus is at its place.
- **Data model:** [#1462](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1462), `AudioSpeaker3D`

## Description

Put one node at every place where the sound of a bus is heard, such as the boxes of a club or a cinema. Names, defaults and sound are those of `AudioStreamPlayer3D`. The volume follows the place once per physics frame, for every camera or [AudioListener3D](https://docs.godotengine.org/en/stable/classes/class_audiolistener3d.html).

- **The bus:** the speaker plays it behind its effects, volume, mute and solo. As long as a speaker is switched on, the bus is heard only through its speakers. The [output mode](Class-AudioServer#enum-busoutputmode) of the bus can change that.
- **No play and no stop:** the player starts and stops the song. Then all speakers of the bus are exactly together.
- **Where it goes:** to the place where the bus goes. This cannot be changed, so a feedback loop is not possible. Speakers on `Master` go to the device and are not seen by the effects of `Master`.
- **In the editor:** speakers are silent, so that previews sound as always.
- **Web:** sounds with the playback type "Default" are mixed as streams if a speaker plays their bus. Without threads each speaker takes time from the game.
- **Warnings at the node:** the bus does not exist, or it is `Master` with the output mode automatic. Then the whole game comes from this place, also menu clicks.
- **In the 3D view:** the range is drawn as for a player. With [emission_angle_enabled](#emission_angle_enabled) the direction is drawn too.
- **Not used:** Doppler, and the bus and echo of an `Area3D`. They work for players only. For an echo, put a reverb effect on the bus.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `float` | [attenuation_filter_cutoff_hz](#attenuation_filter_cutoff_hz) = `5000.0` |
| 0.4.0 | `float` | [attenuation_filter_db](#attenuation_filter_db) = `-24.0` |
| 0.4.0 | `AudioStreamPlayer3D.AttenuationModel` | [attenuation_model](#attenuation_model) = `0` |
| 0.4.0 | `StringName` | [bus](#bus) = `&"Master"` |
| 0.4.0 | `float` | [emission_angle_degrees](#emission_angle_degrees) = `45.0` |
| 0.4.0 | `bool` | [emission_angle_enabled](#emission_angle_enabled) = `false` |
| 0.4.0 | `float` | [emission_angle_filter_attenuation_db](#emission_angle_filter_attenuation_db) = `-12.0` |
| 0.4.0 | `bool` | [enabled](#enabled) = `true` |
| 0.4.0 | `float` | [max_db](#max_db) = `3.0` |
| 0.4.0 | `float` | [max_distance](#max_distance) = `0.0` |
| 0.4.0 | `float` | [panning_strength](#panning_strength) = `1.0` |
| 0.4.0 | `AudioServer.StereoSide` | [stereo_side](#stereo_side) = `0` |
| 0.4.0 | `float` | [unit_size](#unit_size) = `10.0` |
| 0.4.0 | `float` | [volume_db](#volume_db) = `0.0` |
| 0.4.0 | `float` | [volume_linear](#volume_linear) = `1.0` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Error` | [execute](#execute)(command: `AudioCommand`) |
| 0.4.0 | `Error` | [execute_commands](#execute_commands)(commands: `AudioCommands`) |

## Property Descriptions

### attenuation_filter_cutoff_hz
`float` **attenuation_filter_cutoff_hz** = `5000.0`
- `void set_attenuation_filter_cutoff_hz(value: float)`
- `float get_attenuation_filter_cutoff_hz()`

Sounds above this frequency get duller with the distance. `20500` switches it off. On invalid input: a value of 0 or less gives an error and changes nothing.

### attenuation_filter_db
`float` **attenuation_filter_db** = `-24.0`
- `void set_attenuation_filter_db(value: float)`
- `float get_attenuation_filter_db()`

How much the filter of [attenuation_filter_cutoff_hz](#attenuation_filter_cutoff_hz) takes away far from the speaker, in decibels. On invalid input: `NAN` gives an error and changes nothing.

### attenuation_model
`AudioStreamPlayer3D.AttenuationModel` **attenuation_model** = `0`
- `void set_attenuation_model(value: AudioStreamPlayer3D.AttenuationModel)`
- `AudioStreamPlayer3D.AttenuationModel get_attenuation_model()`

How the volume falls with the distance: inverse, inverse square, logarithmic or not at all. On invalid input: an unknown number gives an error and changes nothing.

### bus
`StringName` **bus** = `&"Master"`
- `void set_bus(value: StringName)`
- `StringName get_bus()`

The bus that this speaker plays. A change makes no click: the old bus fades out while the new one fades in. On invalid input: if no bus has this name, the speaker is silent and there is one message. If a bus gets this name later, the speaker plays it.

### emission_angle_degrees
`float` **emission_angle_degrees** = `45.0`
- `void set_emission_angle(value: float)`
- `float get_emission_angle()`

Half the angle of the cone in front of the speaker, in degrees. Inside it, the sound is clear. Only used with [emission_angle_enabled](#emission_angle_enabled). On invalid input: a value outside of 0 to 90 gives an error and changes nothing.

### emission_angle_enabled
`bool` **emission_angle_enabled** = `false`
- `void set_emission_angle_enabled(value: bool)`
- `bool is_emission_angle_enabled()`

If `true`, the speaker points along its local negative Z axis and sounds duller beside and behind it.

### emission_angle_filter_attenuation_db
`float` **emission_angle_filter_attenuation_db** = `-12.0`
- `void set_emission_angle_filter_attenuation_db(value: float)`
- `float get_emission_angle_filter_attenuation_db()`

How much duller it sounds outside of the cone, in decibels. On invalid input: `NAN` gives an error and changes nothing.

### enabled
`bool` **enabled** = `true`
- `void set_enabled(value: bool)`
- `bool is_enabled()`

Switches the speaker on and off without a click. The sound on the bus goes on. While it is `true` and the node is in the scene tree, the bus counts as a bus with a speaker, at any distance.

### max_db
`float` **max_db** = `3.0`
- `void set_max_db(value: float)`
- `float get_max_db()`

The loudest that this speaker can get, in decibels. On invalid input: `NAN` gives an error and changes nothing.

### max_distance
`float` **max_distance** = `0.0`
- `void set_max_distance(value: float)`
- `float get_max_distance()`

Beyond this distance the speaker is silent, in meters. It still counts as a speaker of its bus. 0 means no limit. On invalid input: a negative value gives an error and changes nothing.

### panning_strength
`float` **panning_strength** = `1.0`
- `void set_panning_strength(value: float)`
- `float get_panning_strength()`

How strongly left and right are kept apart. Multiplied with the project setting `audio/general/3d_panning_strength`. On invalid input: a negative value gives an error and changes nothing.

### stereo_side
`AudioServer.StereoSide` **stereo_side** = `0`
- `void set_stereo_side(value: AudioServer.StereoSide)`
- `AudioServer.StereoSide get_stereo_side()`

Which side of the bus this speaker plays. `STEREO_SIDE_BOTH` plays both as one signal, so nothing gets lost. Take left and right for two boxes beside a screen. On invalid input: an unknown number gives an error and changes nothing.

### unit_size
`float` **unit_size** = `10.0`
- `void set_unit_size(value: float)`
- `float get_unit_size()`

The larger this is, the farther the speaker is heard. On invalid input: a value of 0 or less gives an error and changes nothing.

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
$BoxLeft.enabled = true # Where it is heard.
```

### Why does a speaker play both sides as one?

A player keeps left and right apart. With the speaker on the right of the listener, a guitar that is only on the left side of the song would be silent.

```gdscript
$BoxLeft.stereo_side = AudioServer.STEREO_SIDE_LEFT   # Only with two boxes beside a screen.
$BoxRight.stereo_side = AudioServer.STEREO_SIDE_RIGHT
```

### Does leaving the range switch the bus back?

No. It is silent, as in front of the closed door of a club. Only [enabled](#enabled) and the scene tree count.

## Example

**GDScript**
```gdscript
func add_box(place: Vector3) -> void:
	var speaker := AudioSpeaker3D.new()
	speaker.bus = &"DJ"
	speaker.max_distance = 40.0
	speaker.position = place
	add_child(speaker)
```

**C#**
```csharp
public void AddBox(Vector3 place)
{
    var speaker = new AudioSpeaker3D
    {
        Bus = "DJ",
        MaxDistance = 40.0f,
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
$AudioSpeaker3D.execute(down)
```

**C#**
```csharp
var down = new AudioCommand();
down.Command = AudioCommand.CommandEnum.SetVolume;
down.VolumeDb = -80.0f;
down.FadeTime = 0.5f;
GetNode<AudioSpeaker3D>(path: "AudioSpeaker3D").Execute(command: down);
```
