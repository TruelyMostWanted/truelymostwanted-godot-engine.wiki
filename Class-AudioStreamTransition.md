# AudioStreamTransition

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

Describes how an audio player changes from one stream to the next.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Mode](#enum-mode)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [curve](#curve)<br>
&emsp;5.2\. [fade_in_duration](#fade_in_duration)<br>
&emsp;5.3\. [fade_out_duration](#fade_out_duration)<br>
&emsp;5.4\. [mode](#mode)<br>
6\. [Decisions](#decisions)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds the kind of the change, its two times and its curve.
- **Does not:** know the streams (that is [AudioStreamTransitionRule](Class-AudioStreamTransitionRule)), run the change (that is `transition_to()` of [AudioStreamPlayer](Class-AudioStreamPlayer#planned-changes), [AudioStreamPlayer2D](Class-AudioStreamPlayer2D#planned-changes) and [AudioStreamPlayer3D](Class-AudioStreamPlayer3D#planned-changes)), or change clips on the beat (that is [AudioStreamInteractive](https://docs.godotengine.org/en/stable/classes/class_audiostreaminteractive.html)).
- **Used by:** the user's scripts, rules and lists, the three players and their playlists.
- **Data model:** [#1341](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1341), `AudioStreamTransition`

## Description

Use it if music or ambience changes with the game, such as calm music that turns into fight music. Save it as a file, set it in the inspector, and give it to `transition_to()` or to a rule of an [AudioStreamTransitions](Class-AudioStreamTransitions).

- **One crossfade with a fixed time:** `crossfade_to()` of the player is enough.
- **In the inspector:** a picture above the values shows the volume of both streams over time.
- **Shared:** it does not know how far a change is. Many players can use the same file at the same time.
- **During a change:** the player reads the values when the change starts. Later edits count from the next change on.
- **Playlists, loudness, the web:** see [fade_out_duration](#fade_out_duration) and [curve](#curve).

Use it on the main thread. It works the same on all platforms.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `AudioMixerServer.FadeCurve` | [curve](#curve) = `3` |
| 0.4.0 | `float` | [fade_in_duration](#fade_in_duration) = `1.0` |
| 0.4.0 | `float` | [fade_out_duration](#fade_out_duration) = `1.0` |
| 0.4.0 | `Mode` | [mode](#mode) = `1` |

## Enumerations

### enum Mode

In C#: `AudioStreamTransition.ModeEnum`, because the property has the same name.

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `MODE_CUT` | 0 | The old stream stops, and the new one starts at full volume. |
| 0.4.0 | `MODE_CROSSFADE` | 1 | The new stream starts at once and gets loud while the old one gets quiet. |
| 0.4.0 | `MODE_FADE_OUT_IN` | 2 | The old stream gets quiet. The new one starts when it is silent. |
| 0.4.0 | `MODE_MAX` | 3 | Number of values. |

## Property Descriptions

### curve
`AudioMixerServer.FadeCurve` **curve** = `3`
- `void set_curve(value: AudioMixerServer.FadeCurve)`
- `AudioMixerServer.FadeCurve get_curve()`

How the volume moves between silent and full, for both fades. Not used by `MODE_CUT`.

- **Two different pieces:** `FADE_CURVE_EQUAL_POWER` fits. With it they stay equally loud in the middle of a crossfade, if both times are the same.
- **Two versions of the same piece:** take `FADE_CURVE_LINEAR`, because they would get louder in the middle.

On invalid input: an unknown number gives an error and changes nothing.

### fade_in_duration
`float` **fade_in_duration** = `1.0`
- `void set_fade_in_duration(value: float)`
- `float get_fade_in_duration()`

Seconds until the new stream is at full volume. With 0 it starts at full volume, so a drum hit at the beginning is not swallowed. Not used by `MODE_CUT`.

- **In a playlist, on the web:** as [fade_out_duration](#fade_out_duration).

On invalid input: a negative time or `NAN` gives an error and changes nothing.

### fade_out_duration
`float` **fade_out_duration** = `1.0`
- `void set_fade_out_duration(value: float)`
- `float get_fade_out_duration()`

Seconds until the old stream is silent. With 0 it stops at once. Not used by `MODE_CUT`.

- **In a playlist:** the fade out ends exactly with the old track. A crossfade therefore starts the next track early. Each fade takes at most half of the shorter track.
- **On the web:** sounds played as samples get one volume step per frame, so times below 0.05 seconds can sound stepped.

On invalid input: a negative time or `NAN` gives an error and changes nothing.

### mode
`Mode` **mode** = `1`
- `void set_mode(value: Mode)`
- `Mode get_mode()`

What happens to the two streams. The inspector hides the values that the mode does not use. They stay saved.

On invalid input: an unknown number gives an error and changes nothing.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why two times and not one duration? | Short out and long in is as common as a hard start. The inspector shows both in seconds. (decided by the agent, 2026-12-20) | `fade_out_duration = 1.5`, `fade_in_duration = 0.0` |
| Why seconds and not `TimeSpan`? | Every fade of the players is a number in seconds. (decided by the agent, 2026-12-20) | `$Music.fade_in(2.0)` |
| Why not beats? | Most ambience has no beats. `AudioStreamInteractive` has them. (decided by the agent, 2026-12-20) | `add_transition()` of `AudioStreamInteractive` |
| Why the curves of `AudioMixerServer`? | The players and the mixer use them already. (decided by the agent, 2026-12-20) | `AudioMixerServer.FADE_CURVE_LINEAR` |
| Why not the name `AudioTransition`? | It changes streams. A change between buses or mixer states would be something else. (decided by the agent, 2026-12-20) | `transition_to(stream, transition)` |

## Example

**GDScript**
```gdscript
func start_fight() -> void:
	var to_fight := AudioStreamTransition.new()
	to_fight.mode = AudioStreamTransition.MODE_FADE_OUT_IN
	to_fight.fade_out_duration = 1.5
	to_fight.fade_in_duration = 0.0
	$Music.transition_to(preload("res://music/fight.ogg"), to_fight)
```

**C#**
```csharp
public void StartFight()
{
    var toFight = new AudioStreamTransition
    {
        Mode = AudioStreamTransition.ModeEnum.FadeOutIn,
        FadeOutDuration = 1.5f,
        FadeInDuration = 0.0f,
    };
    var fight = GD.Load<AudioStream>(path: "res://music/fight.ogg");
    GetNode<AudioStreamPlayer>(path: "Music").TransitionTo(stream: fight, transition: toFight);
}
```

## Guides

- [Stream transitions](Stream-Transitions)
- [Audio commands on players](Audio-Commands-On-Players)
