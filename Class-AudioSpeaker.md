# AudioSpeaker

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#926](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926)

**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

Plays an audio bus equally loud everywhere.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [bus](#bus)<br>
&emsp;5.2\. [enabled](#enabled)<br>
&emsp;5.3\. [volume_db](#volume_db)<br>
&emsp;5.4\. [volume_linear](#volume_linear)<br>
6\. [Decisions](#decisions)<br>
&emsp;6.1\. [Why is there no play()?](#why-is-there-no-play)<br>
&emsp;6.2\. [Why does it have no warning for `Master`?](#why-does-it-have-no-warning-for-master)
<!-- /toc -->

## Responsibility

- **Does:** switches on that a bus is heard without a place, with its own volume.
- **Does not:** have a place (that is [AudioSpeaker2D](Class-AudioSpeaker2D) and [AudioSpeaker3D](Class-AudioSpeaker3D)), or play a file (that is [AudioStreamPlayer](Class-AudioStreamPlayer))
- **Used by:** your scenes and scripts. It tells [AudioServer](Class-AudioServer#planned-changes) how loud the bus is at its place.
- **Data model:** [#1462](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1462), `AudioSpeaker`

## Description

Use it together with speakers that have a place, for a sound that is sometimes at a place and sometimes everywhere. Examples: a car radio when the player gets in, or a headset. For music that is always everywhere no speaker is needed.

- **The bus:** the speaker plays it behind its effects, volume, mute and solo. As long as a speaker is switched on, the bus is heard only through its speakers. The [output mode](Class-AudioServer#enum-busoutputmode) of the bus can change that.
- **No play and no stop:** the player starts and stops the song. Then all speakers of the bus are exactly together.
- **Where it goes:** to the place where the bus goes. This cannot be changed, so a feedback loop is not possible. Speakers on `Master` go to the device and are not seen by the effects of `Master`.
- **In the editor:** speakers are silent, so that previews sound as always.
- **Web:** sounds with the playback type "Default" are mixed as streams if a speaker plays their bus. Without threads each speaker takes time from the game.
- **Sides:** left, right and all other channels of the bus stay as they are.

**GDScript**
```gdscript
# RadioOutside is an AudioSpeaker3D, RadioInside an AudioSpeaker. Both play the bus "Radio".
func enter_car() -> void:
	$RadioOutside.enabled = false
	$RadioInside.enabled = true
```

**C#**
```csharp
public void EnterCar()
{
    GetNode<AudioSpeaker3D>(path: "RadioOutside").Enabled = false;
    GetNode<AudioSpeaker>(path: "RadioInside").Enabled = true;
}
```

## Tutorials

- [Audio speakers](Audio-Speakers)

## Properties

| Type | Name | Default |
|---|---|---|
| `StringName` | [bus](#bus) | `&"Master"` |
| `bool` | [enabled](#enabled) | `true` |
| `float` | [volume_db](#volume_db) | `0.0` |
| `float` | [volume_linear](#volume_linear) | `1.0` |

## Property Descriptions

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
$RadioInside.enabled = true # Where it is heard.
```

### Why does it have no warning for `Master`?

It changes nothing for the rest of the game: everything is still heard everywhere. Only speakers with a place move the whole game to one spot.
