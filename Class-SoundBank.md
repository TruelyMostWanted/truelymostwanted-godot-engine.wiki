# SoundBank

> **Status:** 🟡 Planned · Contract: [##1184](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/#1184) · Version: 0.4.0

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

A file that maps names to sounds.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [sounds](#sounds)<br>
6\. [Open Names](#open-names)<br>
7\. [Decisions](#decisions)
<!-- /toc -->

## Responsibility

- **Does:** holds sounds under names, so many pads and scripts share them.
- **Does not:** play (that is [AudioStreamPad](Class-AudioStreamPad) or [AudioMixerServer](Class-AudioMixerServer)), or describe actions such as fades (that is [AudioCommands](Class-AudioCommands)).
- **Used by:** [AudioStreamPad](Class-AudioStreamPad) and the user's scripts.
- **Data model:** [##1185](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/#1185), `SoundBank`.

## Description

Use a `SoundBank` for a set of sounds that belong together, such as a drum kit. Swap the file and the same pads play another kit. All sounds are loaded together with the bank, so the first hit does not wait for the disk. Keep long music out of it, above all on the web.

It works the same on all platforms. Change it from the main thread only.

**GDScript**
```gdscript
var drums: SoundBank = load("res://audio/drums.tres")

func play_without_pad() -> void:
	AudioMixerServer.play_one_shot(&"sfx", drums.sounds[&"drum_1"])
```

**C#**
```csharp
private SoundBank _drums = ResourceLoader.Load<SoundBank>(path: "res://audio/drums.tres");

public void PlayWithoutPad()
{
    AudioMixerServer.PlayOneShot(channel: "sfx", stream: _drums.Sounds["drum_1"]);
}
```

## Tutorials

- [Soundboards](Soundboards)

## Properties

| Type | Name | Default |
|---|---|---|
| `Dictionary[StringName, AudioStream]` | [sounds](#sounds) | `{}` |

## Property Descriptions

### sounds
`Dictionary[StringName, AudioStream]` **sounds**

The sounds by name. Upper and lower case matter. A script can add and remove entries, pads look at the next press. Use `has()` and `get()` of the dictionary to ask for a name that may be missing.

On invalid input: an entry without a sound, or with an empty name, can be saved, because the inspector creates it first. A pad that plays it gives an error. A value that is no `AudioStream` is refused by the dictionary with an error.

## Open Names

- `SoundBank`: known from Wwise. One alternative: `AudioStreamBank`, as the other audio classes, but longer.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why a resource and not a list on every pad? | 16 pads share one file. (decided by the agent, 2026-12-19) | `pad.sound_bank = drums` |
| Why not `AudioCommands`? | It holds paths and actions. A pad needs loaded sounds. (decided by the agent, 2026-12-19) | `drums.sounds[&"drum_1"]` |
| Why only one property? | A dictionary can add, remove and ask already. (decided by the agent, 2026-12-19) | `drums.sounds.has(&"drum_1")` |
