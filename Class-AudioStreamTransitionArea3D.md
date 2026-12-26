# AudioStreamTransitionArea3D

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#3010](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3010)

**Inherits:** [Area3D](https://docs.godotengine.org/en/stable/classes/class_area3d.html) < [CollisionObject3D](https://docs.godotengine.org/en/stable/classes/class_collisionobject3d.html) < [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html) < [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

An area that changes the streams of audio players when bodies walk in or out.

**Not to be confused with:**
- [AudioStreamTransitionArea2D](Class-AudioStreamTransitionArea2D): the same node for 2D.
- [Area3D](https://docs.godotengine.org/en/stable/classes/class_area3d.html) with `audio_bus_override` or `reverb_bus_enabled`: sends the sound of the 3D players inside to another bus and adds reverb. It never changes a stream.
- [AudioStreamTransition](Class-AudioStreamTransition): the file that says how a change sounds. This node says where and when it starts.
- `transition_to()` of [AudioStreamPlayer](Class-AudioStreamPlayer#transition_to): the call that runs one change. This node makes that call for you.
- [AudioCommand](Class-AudioCommand) and `execute()` of [AudioStreamPlayer](Class-AudioStreamPlayer#execute): one stored audio order, such as a new volume, and the call that runs it on a player. A change with `ACTION_RUN_COMMAND` makes that call for you.
- [AudioStreamInteractive](https://docs.godotengine.org/en/stable/classes/class_audiostreaminteractive.html): one stream that changes its clips on the beat, started by a script.
- [EnvironmentTransitionArea3D](Class-EnvironmentTransitionArea3D) ([#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)): changes the environment of a place, not its sound. It uses the same trigger.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum Action](#enum-action)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [enter_change_count](#enter_change_count)<br>
&emsp;6.2\. [exit_change_count](#exit_change_count)<br>
&emsp;6.3\. [required_bodies](#required_bodies)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [get_enter_change_stream](#get_enter_change_stream)<br>
&emsp;7.2\. [get_exit_change_stream](#get_exit_change_stream)<br>
&emsp;7.3\. [remove_enter_change](#remove_enter_change)<br>
&emsp;7.4\. [remove_exit_change](#remove_exit_change)<br>
&emsp;7.5\. [set_enter_change](#set_enter_change)<br>
&emsp;7.6\. [set_enter_command](#set_enter_command)<br>
&emsp;7.7\. [set_enter_fade_out](#set_enter_fade_out)<br>
&emsp;7.8\. [set_exit_change](#set_exit_change)<br>
&emsp;7.9\. [set_exit_command](#set_exit_command)<br>
&emsp;7.10\. [set_exit_fade_out](#set_exit_fade_out)<br>
8\. [Decisions](#decisions)<br>
&emsp;8.1\. [Why do scripts name the player and not a row number?](#why-do-scripts-name-the-player-and-not-a-row-number)<br>
&emsp;8.2\. [Does the area remember what played before?](#does-the-area-remember-what-played-before)<br>
&emsp;8.3\. [Is there a signal when a change starts?](#is-there-a-signal-when-a-change-starts)<br>
&emsp;8.4\. [What starts in which case?](#what-starts-in-which-case)<br>
&emsp;8.5\. [Which area wins in one frame?](#which-area-wins-in-one-frame)<br>
&emsp;8.6\. [What if a change is incomplete?](#what-if-a-change-is-incomplete)<br>
&emsp;8.7\. [Which warnings does the editor show?](#which-warnings-does-the-editor-show)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** starts the changes of a place on its audio players when enough bodies are inside, and others when they are no longer inside.
- **Does not:** run the change (that is `transition_to()`, `fade_out()` and `execute()` of [AudioStreamPlayer](Class-AudioStreamPlayer), [AudioStreamPlayer2D](Class-AudioStreamPlayer2D) and [AudioStreamPlayer3D](Class-AudioStreamPlayer3D)), say how it sounds (that is [AudioStreamTransition](Class-AudioStreamTransition)), remember what played before, or change a sound by the position inside.
- **Used by:** level scenes, set in the inspector with no script, and the user's scripts.
- **Data model:** [#3010](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3010#issuecomment-8069071411), comment DATAMODEL.

## Description

Lay one area over a whole place, such as a city, and give it a collision shape. It changes the music and the rain of the place at once, each with its own transition, and needs no script.

- **Two lists:** On Enter ([enter_change_count](#enter_change_count)) starts when bodies walk in, On Exit ([exit_change_count](#exit_change_count)) when they walk out. How many bodies: [required_bodies](#required_bodies).
- **A change:** names one audio player and what happens to it, its [Action](#enum-action). The area calls the player once and holds no fade itself.
- **Nothing is remembered:** every event is a new call, and the last call to a player wins. That holds for two areas that overlap and change the same player too.
- **By script:** name the player, never a row number, see [set_enter_change](#set_enter_change).
- **Edge cases and warnings:** at the end of the page, under [Decisions](#decisions).

It works on all platforms and in the web export. It needs an engine with 3D physics, as `Area3D` does. Use it from the main thread.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `int` | [enter_change_count](#enter_change_count) = `0` |
| 0.4.0 | `int` | [exit_change_count](#exit_change_count) = `0` |
| 0.4.0 | `int` | [required_bodies](#required_bodies) = `1` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `AudioStream` | [get_enter_change_stream](#get_enter_change_stream)(player: `NodePath`) const |
| 0.4.0 | `AudioStream` | [get_exit_change_stream](#get_exit_change_stream)(player: `NodePath`) const |
| 0.4.0 | `void` | [remove_enter_change](#remove_enter_change)(player: `NodePath`) |
| 0.4.0 | `void` | [remove_exit_change](#remove_exit_change)(player: `NodePath`) |
| 0.4.0 | `void` | [set_enter_change](#set_enter_change)(player: `NodePath`, stream: `AudioStream`, transition: `AudioStreamTransition` = null) |
| 0.4.0 | `void` | [set_enter_command](#set_enter_command)(player: `NodePath`, command: `AudioCommand`) |
| 0.4.0 | `void` | [set_enter_fade_out](#set_enter_fade_out)(player: `NodePath`, transition: `AudioStreamTransition` = null) |
| 0.4.0 | `void` | [set_exit_change](#set_exit_change)(player: `NodePath`, stream: `AudioStream`, transition: `AudioStreamTransition` = null) |
| 0.4.0 | `void` | [set_exit_command](#set_exit_command)(player: `NodePath`, command: `AudioCommand`) |
| 0.4.0 | `void` | [set_exit_fade_out](#set_exit_fade_out)(player: `NodePath`, transition: `AudioStreamTransition` = null) |

## Enumerations

### enum Action

What a change does to its player. The numbers are saved in scenes and never change. A later action gets the next number.

In C#: `AudioStreamTransitionArea3D.Action`. A C# script that extends this node writes `System.Action` for the delegate of .NET: the word `Action` alone means this enum there.

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `ACTION_CHANGE_STREAM` | 0 | The player changes to the stream of the change. |
| 0.4.0 | `ACTION_FADE_OUT` | 1 | The player gets silent and stops. |
| 0.4.0 | `ACTION_RUN_COMMAND` | 2 | The player runs the audio command of the change. |

The call each action makes:

| Action | Call on the player | With a transition | With `null` |
|---|---|---|---|
| `ACTION_CHANGE_STREAM` | [transition_to](Class-AudioStreamPlayer#transition_to)(stream, transition) | The transition as it is. | What `transition_to()` does with `null`: the lists of the player and of the project, else a crossfade of 1 second. |
| `ACTION_FADE_OUT` | [fade_out](Class-AudioStreamPlayer#fade_out)(duration, curve, true) | Its `fade_out_duration` and its `curve`. With `MODE_CUT`: 0 seconds. Its `fade_in_duration` is not read. | 1 second, `FADE_CURVE_LINEAR`. |
| `ACTION_RUN_COMMAND` | [execute](Class-AudioStreamPlayer#execute)(command) | Not read. | Not read. |

- **Change Stream:** the rest is the player's. A silent player starts the stream with its fade in. The same stream goes on and does not start again. A stream that fades out gets loud again. See [transition_to](Class-AudioStreamPlayer#transition_to).
- **Fade Out:** on a silent player nothing happens, and there is no error.
- **Run Command:** for what the two other actions cannot do: a volume with a fade, a pause, the next track of a playlist. To change the music of a place, take Change Stream and Fade Out. What each command does on a player: [AudioCommand](Class-AudioCommand#commands-on-players-and-speakers).

## Property Descriptions

### enter_change_count
`int` **enter_change_count** = `0`
- `void set_enter_change_count(value: int)`
- `int get_enter_change_count()`

The number of changes of On Enter. The inspector shows each change as a row. Its button "Add Player" raises the number by one.

- **A larger number:** adds changes at the end: no player, `ACTION_CHANGE_STREAM`, no stream, no transition, no command.
- **A smaller number:** removes changes from the end.

On invalid input: a negative number gives an error and changes nothing.

**The fields of a change.** They are saved with the node in the scene. `<n>` is the number of the row, counted from 0.

| Field | Property | Type | Default |
|---|---|---|---|
| Player | `enter_changes/<n>/player` | `NodePath` from the area to an `AudioStreamPlayer`, `AudioStreamPlayer2D` or `AudioStreamPlayer3D`, or the path of an autoload, such as `/root/GameMusic`, and below it | empty |
| Action | `enter_changes/<n>/action` | [Action](#enum-action) | `ACTION_CHANGE_STREAM` in On Enter, `ACTION_FADE_OUT` in On Exit |
| Stream | `enter_changes/<n>/stream` | `AudioStream`, a file or one built into the scene | `null` |
| Transition | `enter_changes/<n>/transition` | [AudioStreamTransition](Class-AudioStreamTransition) | `null` |
| Command | `enter_changes/<n>/command` | [AudioCommand](Class-AudioCommand) | `null` |

- **Fade Out:** the row hides Stream. A stream that was set stays saved and is not used.
- **Run Command:** the row hides Stream and Transition, and only this action shows Command. What was set stays saved and is not used.
- **By script:** name the player, never a row number, see [set_enter_change](#set_enter_change). The five properties are the saved form.
- **In C#:** the fields of a row are no properties. The methods are the whole API. A field with no method is read with `Get("enter_changes/0/player")`.
- **On invalid input:** an `action` that is no value of [Action](#enum-action) gives an error and changes nothing.
- **A player outside the level:** make it an autoload and type its path, `/root/GameMusic`, with Edit in the menu of the field. The editor accepts the path of an autoload.

### exit_change_count
`int` **exit_change_count** = `0`
- `void set_exit_change_count(value: int)`
- `int get_exit_change_count()`

The number of changes of On Exit. As [enter_change_count](#enter_change_count), with two differences:

- **A new change:** starts as `ACTION_FADE_OUT`.
- **The fields:** the same, as `exit_changes/<n>/...`.

On invalid input: the same as for [enter_change_count](#enter_change_count).

### required_bodies
`int` **required_bodies** = `1`
- `void set_required_bodies(value: int)`
- `int get_required_bodies()`

How many bodies must be inside. On Enter starts when the count reaches it, On Exit when the count falls below it again.

- **With 1:** a second body starts nothing.
- **With 2:** a co-op gate waits for both players, and On Exit starts when one of them leaves.
- **Bodies that count:** only a `CharacterBody3D` and a `RigidBody3D`, and classes that extend them, such as `VehicleBody3D`. Collision layer and mask choose among them.
- **Never count:** a `StaticBody3D`, an `AnimatableBody3D`, a `GridMap`, a `PhysicalBone3D`, a CSG shape with collision, a `SoftBody3D` and other areas.
- **Compared once, at the end of a frame:** reached, and not entered yet: On Enter starts. No longer reached, and entered: On Exit starts. All changes of the event start in that frame, in the order of the rows.
- **Set by script:** it checks at once, not at the end of the frame. From 2 to 1 with one body inside starts On Enter, from 1 to 2 starts On Exit. While the area is outside the scene tree, cannot process or still waits its two physics frames, the new value counts at its next check.
- **Every other case:** [What starts in which case?](#what-starts-in-which-case)

On invalid input: a value below 1 is stored as 1, with no error.

```gdscript
$GateArea.required_bodies = 2 # The music changes when both players are inside.
```

## Method Descriptions

### get_enter_change_stream

`AudioStream` **get_enter_change_stream**(player: `NodePath`) const

Returns the stream of the change that On Enter has for `player`. It is `null` after [set_enter_fade_out](#set_enter_fade_out) and after [set_enter_command](#set_enter_command).

On invalid input: if On Enter has no change of that player, it returns `null`. There is no error.

```gdscript
print(city_area.get_enter_change_stream(^"../Music") == city) # true
```

### get_exit_change_stream

`AudioStream` **get_exit_change_stream**(player: `NodePath`) const

As [get_enter_change_stream](#get_enter_change_stream), for On Exit.

On invalid input: the same as there.

### remove_enter_change

`void` **remove_enter_change**(player: `NodePath`)

Removes the change that On Enter has for `player`. The rows below it move up, and [enter_change_count](#enter_change_count) gets smaller by one.

On invalid input: if On Enter has no change of that player, nothing happens, and there is no error.

### remove_exit_change

`void` **remove_exit_change**(player: `NodePath`)

As [remove_enter_change](#remove_enter_change), for On Exit.

On invalid input: the same as there.

### set_enter_change

`void` **set_enter_change**(player: `NodePath`, stream: `AudioStream`, transition: `AudioStreamTransition` = null)

Says that On Enter changes `player` to `stream`, the way `transition` says. The action of the change is `ACTION_CHANGE_STREAM`, and its command is `null`. With `null` as `transition`, see the table of [Action](#enum-action).

- **The player:** the path from the area to the player, or an absolute path such as `/root/GameMusic`. The node may be missing while you call this, for example because the area is not in the tree yet.
- **Once per event:** if On Enter has a change of that player, it is replaced and keeps its row. Else the change is added as the last row.
- **The same player:** two paths mean the same player only if they are written the same. `^"../Music"` and `^"../../City/Music"` count as two.
- **From the next event:** a change that is set while bodies are inside counts from the next event on.
- **Two rows, one player:** the methods keep one change per player and event. The inspector lets two rows of one event name the same player. Then both start in the order of the rows, so the lower row wins, and the methods mean the upper one.

On invalid input: an empty `player`, or `null` as `stream`, gives an error and changes nothing.

**GDScript**
```gdscript
city_area.set_enter_change(^"../Music", city) # A crossfade of 1 second, or what the lists say.
city_area.set_enter_change(^"../Music", city, in_1s) # Replaces the line above.
```

**C#**
```csharp
cityArea.SetEnterChange(player: "../Music", stream: city);
cityArea.SetEnterChange(player: "../Music", stream: city, transition: in1s);
```

### set_enter_command

`void` **set_enter_command**(player: `NodePath`, command: `AudioCommand`)

Says that On Enter runs `command` on `player`, with [execute](Class-AudioStreamPlayer#execute). The action of the change is `ACTION_RUN_COMMAND`, and its stream and its transition are `null`. Everything else is as in [set_enter_change](#set_enter_change): it replaces a change of that player, also one with another action.

- **The command:** the area keeps the command itself, no copy. A value you change in it later counts at the next event.
- **Not checked here:** a command that a player refuses, such as "Enqueue", is taken. The error comes from `execute()` at the event.

On invalid input: an empty `player`, or `null` as `command`, gives an error and changes nothing.

**GDScript**
```gdscript
var louder := AudioCommand.new()
louder.command = AudioCommand.COMMAND_SET_VOLUME
louder.volume_db = -6.0
louder.fade_time = 2.0
city_area.set_enter_command(^"../Crowd", louder) # The crowd moves to -6 dB in 2 seconds.
```

**C#**
```csharp
var louder = new AudioCommand();
louder.Command = AudioCommand.CommandEnum.SetVolume;
louder.VolumeDb = -6.0f;
louder.FadeTime = 2.0f;
cityArea.SetEnterCommand(player: "../Crowd", command: louder);
```

### set_enter_fade_out

`void` **set_enter_fade_out**(player: `NodePath`, transition: `AudioStreamTransition` = null)

Says that On Enter makes `player` silent and stops it. The action of the change is `ACTION_FADE_OUT`, and its stream and its command are `null`. Everything else is as in [set_enter_change](#set_enter_change): it replaces a change of that player, also one with another action.

On invalid input: an empty `player` gives an error and changes nothing.

### set_exit_change

`void` **set_exit_change**(player: `NodePath`, stream: `AudioStream`, transition: `AudioStreamTransition` = null)

As [set_enter_change](#set_enter_change), for On Exit.

On invalid input: the same as there.

### set_exit_command

`void` **set_exit_command**(player: `NodePath`, command: `AudioCommand`)

As [set_enter_command](#set_enter_command), for On Exit.

On invalid input: the same as there.

### set_exit_fade_out

`void` **set_exit_fade_out**(player: `NodePath`, transition: `AudioStreamTransition` = null)

As [set_enter_fade_out](#set_enter_fade_out), for On Exit.

On invalid input: the same as there.

## Decisions

Who decided what, and when: the table [Decisions](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3010#issuecomment-8052976253) of #3010.

### Why do scripts name the player and not a row number?

A row number changes when a row above it is removed. The player stays the same.

```gdscript
city_area.set_enter_fade_out(^"../Rain", out_2s)
city_area.remove_enter_change(^"../Rain")
```

### Does the area remember what played before?

No. On Exit names what comes then. A tavern inside a city names the city music in its On Exit.

```gdscript
tavern_area.set_enter_change(^"../Music", tavern)
tavern_area.set_exit_change(^"../Music", city)
```

### Is there a signal when a change starts?

No. The player tells it: `stream_changed` when the new stream starts, `fade_finished` when a fade is done.

```gdscript
$Music.stream_changed.connect(_on_music_changed)
```

### What starts in which case?

The area checks only while it is inside the scene tree and can process, see `process_mode`. When it can process again, it waits two physics frames and then checks once. The physics engine needs one step to report the bodies that are still inside.

| Case | What starts |
|---|---|
| The scene starts with a body inside | On Enter, one or two physics frames later, with its transition. |
| A body inside is freed | It counts as walking out. |
| The area or its level is removed with a body inside | Nothing. The players go on as they are. |
| The area enters the tree again, also below another parent | It starts at zero: a body inside starts On Enter again. |
| The game pauses and goes on, the body stays | Nothing. |
| A body is moved out or freed during the pause | On Exit, once, after the game goes on. |
| The area or a node above it is switched off (`process_mode` Disabled) and on again, the body stays | Nothing. |
| A body leaves or is freed while the area is switched off | On Exit, once, after it is on again. |
| `monitoring` is set to `false` with a body inside | On Exit, once. Set to `true` again with the body still inside: On Enter, once. |
| The scene is open in the editor | Nothing, ever. |
| A floor, houses or a grid map inside the area | Nothing. They never count. |
| A character built as an `AnimatableBody3D` walks in | Nothing. Build it as a `CharacterBody3D`. |
| The game is loaded with a body inside two areas, one inside the other | On Enter of both, the outer one first: the inner one wins on a player both change. |
| A teleport out of two areas into a third | On Exit of both, then On Enter of the third: its change wins. |
| A body leaves and comes back within one frame | Nothing. |
| A body goes from one collision shape of the area into the next | Nothing. Several collision shapes in one area are one place. |

### Which area wins in one frame?

Several areas that start in the same frame are decided together:

1. Every On Exit, from the lowest area in the scene tree to the highest.
2. Every On Enter, from the highest to the lowest.

So an area inside another one stands below it in the tree. 2D and 3D areas are decided together.

### What if a change is incomplete?

In the game, the change is skipped with one error that names the area, and the other changes still start, if:

- its `player` is empty, leads to no node, or leads to a node that is none of the three players
- its action is `ACTION_CHANGE_STREAM` and it has no stream
- its action is `ACTION_RUN_COMMAND` and it has no command

A command that the player refuses is not skipped by the area: [execute](Class-AudioStreamPlayer#execute) prints its own error, the area adds none, and the other changes still start.

### Which warnings does the editor show?

The node shows a warning sign with one line per problem:

| Problem | The line names |
|---|---|
| On Enter and On Exit have no rows | that the area changes nothing |
| A row has no player: none is set, the node was deleted, it is no audio player, or the path starts with `/root/` and names no autoload | the event and the row, counted from 1 |
| A row with Change Stream has no stream | the event and the row, counted from 1 |
| A row with Run Command has no command | the event and the row, counted from 1 |
| A row with Run Command has a command that never works on a player: Enqueue, Dequeue, Clear, Play One Shot or Stop All | the event, the row, counted from 1, and the command |
| A shape of the area is a `ConcavePolygonShape3D` | the node of the shape |

- **No warning for an autoload:** a path to an autoload or below it. Whether that node is an audio player shows in the game.
- **Hollow shapes:** a `ConcavePolygonShape3D` finds a body only while it touches the surface: with Jolt from both sides, with Godot Physics only from outside. In the middle it is never found. So the place would count as empty while somebody stands in it.
- **No warning:** boxes, `CollisionPolygon3D` and all other solid shapes. A `HeightMapShape3D` gives none either.
- **The texts:** word for word in [#3014](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3014), block "Every text, as the user reads it".

## Example

The city of the pictures: `City` holds `Music`, `Rain` and `CityArea`. In: the city music comes over 1 second, the rain goes in 2. Out: the music goes in 5 seconds, the rain comes back over 8.

**GDScript**
```gdscript
@onready var city_area: AudioStreamTransitionArea3D = $CityArea

func _ready() -> void:
	var city: AudioStream = preload("res://music/city.ogg")
	var rain: AudioStream = preload("res://ambience/rain.ogg")

	city_area.set_enter_change(^"../Music", city, _fade(1.0))
	city_area.set_enter_fade_out(^"../Rain", _fade(2.0))
	city_area.set_exit_fade_out(^"../Music", _fade(5.0))
	city_area.set_exit_change(^"../Rain", rain, _fade(8.0))

	print(city_area.get_enter_change_stream(^"../Music") == city) # true

func _fade(seconds: float) -> AudioStreamTransition:
	var transition := AudioStreamTransition.new()
	transition.fade_in_duration = seconds
	transition.fade_out_duration = seconds
	return transition
```

**C#**
```csharp
public override void _Ready()
{
    var cityArea = GetNode<AudioStreamTransitionArea3D>(path: "CityArea");
    var city = GD.Load<AudioStream>(path: "res://music/city.ogg");
    var rain = GD.Load<AudioStream>(path: "res://ambience/rain.ogg");

    cityArea.SetEnterChange(player: "../Music", stream: city, transition: Fade(seconds: 1.0f));
    cityArea.SetEnterFadeOut(player: "../Rain", transition: Fade(seconds: 2.0f));
    cityArea.SetExitFadeOut(player: "../Music", transition: Fade(seconds: 5.0f));
    cityArea.SetExitChange(player: "../Rain", stream: rain, transition: Fade(seconds: 8.0f));

    GD.Print(cityArea.GetEnterChangeStream(player: "../Music") == city); // True
}

private static AudioStreamTransition Fade(float seconds)
{
    return new AudioStreamTransition
    {
        FadeInDuration = seconds,
        FadeOutDuration = seconds,
    };
}
```

## Guides

- [Stream transition areas](Stream-Transition-Areas)
