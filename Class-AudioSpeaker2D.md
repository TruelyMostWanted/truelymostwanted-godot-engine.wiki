# AudioSpeaker2D

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#926](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926)

**Inherits:** [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html)

Plays an audio bus at a place in 2D.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [attenuation](#attenuation)<br>
&emsp;5.2\. [bus](#bus)<br>
&emsp;5.3\. [enabled](#enabled)<br>
&emsp;5.4\. [max_distance](#max_distance)<br>
&emsp;5.5\. [panning_strength](#panning_strength)<br>
&emsp;5.6\. [stereo_side](#stereo_side)<br>
&emsp;5.7\. [volume_db](#volume_db)<br>
&emsp;5.8\. [volume_linear](#volume_linear)<br>
6\. [Decisions](#decisions)<br>
&emsp;6.1\. [Why is there no play()?](#why-is-there-no-play)<br>
&emsp;6.2\. [Why does a speaker play both sides as one?](#why-does-a-speaker-play-both-sides-as-one)
<!-- /toc -->

## Responsibility

- **Does:** works out how loud a bus is at its place in 2D, for every listener.
- **Does not:** have a place in 3D (that is [AudioSpeaker3D](Class-AudioSpeaker3D)), or play a file (that is [AudioStreamPlayer2D](Class-AudioStreamPlayer2D))
- **Used by:** your scenes and scripts. It tells [AudioServer](Class-AudioServer#planned-changes) how loud the bus is at its place.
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

## Tutorials

- [Audio speakers](Audio-Speakers)

## Properties

| Type | Name | Default |
|---|---|---|
| `float` | [attenuation](#attenuation) | `1.0` |
| `StringName` | [bus](#bus) | `&"Master"` |
| `bool` | [enabled](#enabled) | `true` |
| `float` | [max_distance](#max_distance) | `2000.0` |
| `float` | [panning_strength](#panning_strength) | `1.0` |
| `AudioServer.StereoSide` | [stereo_side](#stereo_side) | `0` |
| `float` | [volume_db](#volume_db) | `0.0` |
| `float` | [volume_linear](#volume_linear) | `1.0` |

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
