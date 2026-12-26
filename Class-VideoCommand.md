# VideoCommand

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#1602](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1602)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One action of a film player as data, such as "next film" or "lower the film sound".

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Command](#enum-command)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [command](#command)<br>
&emsp;5.2\. [command_name](#command_name)<br>
&emsp;5.3\. [fade_time](#fade_time)<br>
&emsp;5.4\. [position](#position)<br>
&emsp;5.5\. [speed_scale](#speed_scale)<br>
&emsp;5.6\. [stream_path](#stream_path)<br>
&emsp;5.7\. [track_index](#track_index)<br>
&emsp;5.8\. [transition_path](#transition_path)<br>
&emsp;5.9\. [volume_db](#volume_db)<br>
6\. [Decisions](#decisions)<br>
&emsp;6.1\. [Why not `AudioCommand` for films too?](#why-not-audiocommand-for-films-too)<br>
&emsp;6.2\. [Why "Play Track" and not "Set Queue Index" as on audio?](#why-play-track-and-not-set-queue-index-as-on-audio)<br>
&emsp;6.3\. [Why are the numbers not those of `AudioCommand`?](#why-are-the-numbers-not-those-of-audiocommand)<br>
&emsp;6.4\. [Why no command for `loop` or `loop_track`?](#why-no-command-for-loop-or-loop_track)<br>
&emsp;6.5\. [Why no `channel` or `group`?](#why-no-channel-or-group)<br>
&emsp;6.6\. [Why do saved files say `play_next` and not `Play Next`?](#why-do-saved-files-say-play_next-and-not-play-next)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** describes one film action with flat values, so it can be saved and edited.
- **Does not:** run itself (that is [`VideoStreamPlayer.execute()`](Class-VideoStreamPlayer#video-commands)), or hold many actions (that is [VideoCommands](Class-VideoCommands)).
- **Used by:** a TV remote, a cutscene `AnimationPlayer`, a gallery menu, a modder's list file.
- **Data model:** DATAMODEL of [#1608](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1608), model `VideoCommand`

## Description

A `VideoCommand` is to a film what [AudioCommand](Class-AudioCommand) is to a sound. Run it with [`VideoStreamPlayer.execute()`](Class-VideoStreamPlayer#video-commands), or collect many in a [VideoCommands](Class-VideoCommands) list. The names and the order of the commands are those of `AudioCommand` where they mean the same. There is no queue, no one-shot and no "stop all": a film player has none of them.

All stored values are flat. Films and transitions are paths, not resources, so a list saves as `.tres`, JSON, INI or CSV with one row per command. Text files write `command` by its name in lower case, such as `play_next`; `Play Next` and numbers are read too.

Each command uses only some fields; the inspector shows only those, and the others are kept but ignored:

| Command | Fields it uses |
|---|---|
| Play | `stream_path` (empty: the stream that is set), `position` |
| Stop, Pause, Resume, Toggle | none |
| Play Track | `track_index` |
| Play Next, Play Previous, Restart Track, Finish Track | none |
| Set Volume | `volume_db`, `fade_time` |
| Set Speed | `speed_scale` |
| Seek | `position` |
| Transition To | `stream_path` (required), `transition_path` (empty: the lists choose) |

A path is loaded when the command runs, not when the list loads. A film opens only when it plays.

Threads and Web: a command is plain data and costs nothing until it runs. It runs on the main thread, as the calls of the player.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Command` | [command](#command) = `0` |
| 0.4.0 | `StringName` | [command_name](#command_name) = `&""` |
| 0.4.0 | `float` | [fade_time](#fade_time) = `-1.0` |
| 0.4.0 | `float` | [position](#position) = `0.0` |
| 0.4.0 | `float` | [speed_scale](#speed_scale) = `1.0` |
| 0.4.0 | `String` | [stream_path](#stream_path) = `""` |
| 0.4.0 | `int` | [track_index](#track_index) = `0` |
| 0.4.0 | `String` | [transition_path](#transition_path) = `""` |
| 0.4.0 | `float` | [volume_db](#volume_db) = `0.0` |

## Enumerations

### enum Command

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `COMMAND_PLAY` | 0 | Sets `stream` to `stream_path` if it is not empty, then plays from `position`. See `VideoStreamPlayer.play()`. |
| 0.4.0 | `COMMAND_STOP` | 1 | Stops the player. See `VideoStreamPlayer.stop()`. |
| 0.4.0 | `COMMAND_PAUSE` | 2 | Pauses the player, as `paused = true`. |
| 0.4.0 | `COMMAND_RESUME` | 3 | Resumes a paused player, as `paused = false`. |
| 0.4.0 | `COMMAND_TOGGLE` | 4 | Stops a player that plays or is paused; plays a stopped one: the film that is set, from its start. Uses no field. Made for one button. |
| 0.4.0 | `COMMAND_PLAY_TRACK` | 5 | Goes to the film at `track_index` of the playlist. See [`play_track()`](Class-VideoStreamPlayer#playlists). |
| 0.4.0 | `COMMAND_PLAY_NEXT` | 6 | Goes one film forward. See [`play_next_track()`](Class-VideoStreamPlayer#playlists). |
| 0.4.0 | `COMMAND_PLAY_PREVIOUS` | 7 | Goes one film back. See [`play_previous_track()`](Class-VideoStreamPlayer#playlists). |
| 0.4.0 | `COMMAND_SET_VOLUME` | 8 | Moves `volume_db` of the player to `volume_db`, in `fade_time` seconds. |
| 0.4.0 | `COMMAND_SET_SPEED` | 9 | Sets `speed_scale` of the player. |
| 0.4.0 | `COMMAND_SEEK` | 10 | Jumps to `position` in the film that plays, as `stream_position`. |
| 0.4.0 | `COMMAND_RESTART_TRACK` | 11 | Plays the film that plays again from its start. See [`restart_track()`](Class-VideoStreamPlayer#playlists). |
| 0.4.0 | `COMMAND_FINISH_TRACK` | 12 | Ends the film that plays; what comes then is as at its end. See [`finish_track()`](Class-VideoStreamPlayer#playlists). |
| 0.4.0 | `COMMAND_TRANSITION_TO` | 13 | Changes to `stream_path` with the transition at `transition_path`. See [`transition_to()`](Class-VideoStreamPlayer#transitions). |

## Property Descriptions

### command
`Command` **command** = `0`
- `void set_command(value: Command)`
- `Command get_command()`

What the command does. A value outside the enum, for example from a hand-edited file, is kept; [`VideoStreamPlayer.execute()`](Class-VideoStreamPlayer#video-commands) refuses it with `ERR_INVALID_PARAMETER`.

### command_name
`StringName` **command_name** = `&""`
- `void set_command_name(value: StringName)`
- `StringName get_command_name()`

The name that [`VideoCommands.find_command()`](Class-VideoCommands#find_command) looks for, such as `&"skip"`. Empty: the command is only found by its place in the list. Two commands with the same name are allowed; the first one is found.

### fade_time
`float` **fade_time** = `-1.0`
- `void set_fade_time(value: float)`
- `float get_fade_time()`

Seconds for "Set Volume" to reach `volume_db`. 0 or less sets it at once. A value that is not finite gives `ERR_INVALID_PARAMETER`.

### position
`float` **position** = `0.0`
- `void set_position(value: float)`
- `float get_position()`

Seconds from the start of the film, for "Play" and "Seek". A negative value counts as 0. A value past the end ends the film, as at its end: the player emits `finished` or repeats the film, and a playlist goes on. A value that is not finite gives `ERR_INVALID_PARAMETER`.

### speed_scale
`float` **speed_scale** = `1.0`
- `void set_speed_scale(value: float)`
- `float get_speed_scale()`

The speed for "Set Speed": 1.0 is normal, 0.5 is half. 0 or less is refused with `ERR_INVALID_PARAMETER`, since a pause is "Pause".

### stream_path
`String` **stream_path** = `""`
- `void set_stream_path(value: String)`
- `String get_stream_path()`

The path of a [VideoStream](Class-VideoStream), for example a `.webm`, an `.ogv` or a [VideoStreamPlaylist](Class-VideoStreamPlaylist) `.tres`. Used by "Play" and "Transition To". A path that cannot be loaded as a `VideoStream`, or a film that cannot be opened, gives `ERR_FILE_NOT_FOUND` and changes nothing.

### track_index
`int` **track_index** = `0`
- `void set_track_index(value: int)`
- `int get_track_index()`

The place of a film in [`VideoStreamPlaylist.streams`](Class-VideoStreamPlaylist#streams), from 0, for "Play Track". Outside the list: `ERR_INVALID_PARAMETER`, nothing changes.

### transition_path
`String` **transition_path** = `""`
- `void set_transition_path(value: String)`
- `String get_transition_path()`

The path of a [VideoStreamTransition](Class-VideoStreamTransition) for "Transition To". Empty: the player finds the transition in its lists, as `transition_to()` with `null`. A path that cannot be loaded gives `ERR_FILE_NOT_FOUND` and changes nothing.

### volume_db
`float` **volume_db** = `0.0`
- `void set_volume_db(value: float)`
- `float get_volume_db()`

The target volume of the film sound in dB for "Set Volume". Values below -80 dB, also minus infinity, count as -80 dB, as on the player. A value that is no number (NaN) or plus infinity is refused with `ERR_INVALID_PARAMETER`.

## Decisions

### Why not `AudioCommand` for films too?

One class would carry queue fields for films and transition fields for sounds. Two small classes, each with its own job, as with the transitions. (decided by the agent, 2026-12-20)

### Why "Play Track" and not "Set Queue Index" as on audio?

A film player has no queue, and the call behind it is `play_track()`. (decided by the agent, 2026-12-20)

```gdscript
var third := VideoCommand.new()
third.command = VideoCommand.COMMAND_PLAY_TRACK
third.track_index = 2
```

### Why are the numbers not those of `AudioCommand`?

The order is the same, the numbers have no gaps. No saved lists of films exist yet. (decided by the agent, 2026-12-20)

### Why no command for `loop` or `loop_track`?

As in #1589: `loop_track` is in the shared playlist file, so one command would change every player of that list. A script sets `loop` and `loop_track`. (decided by the agent, 2026-12-20)

### Why no `channel` or `group`?

There is no server for film players, so nothing to name. The command runs where `execute()` is called. (decided by the agent, 2026-12-20)

### Why do saved files say `play_next` and not `Play Next`?

The engine writes every enum this way since 0.3.3, so a film list reads like every other data file. A file written by hand can use any of the three forms; these rows are the same command. (decided by the agent as stand-in, 2026-12-24, see the [decision table](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1602#issuecomment-8019308062))

```text
command_name,command
skip,play_next
skip,Play Next
skip,6
```

## Example
**GDScript**
```gdscript
var skip := VideoCommand.new()
skip.command_name = &"skip"
skip.command = VideoCommand.COMMAND_PLAY_NEXT
$TV.execute(skip)

var voice := VideoCommand.new()
voice.command = VideoCommand.COMMAND_SET_VOLUME
voice.volume_db = -12.0
voice.fade_time = 0.5
$TV.execute(voice)
```

**C#**
```csharp
var tv = GetNode<VideoStreamPlayer>(path: "TV");
var skip = new VideoCommand();
skip.CommandName = "skip";
skip.Command = VideoCommand.CommandEnum.PlayNext;
tv.Execute(command: skip);

var voice = new VideoCommand();
voice.Command = VideoCommand.CommandEnum.SetVolume;
voice.VolumeDb = -12.0f;
voice.FadeTime = 0.5f;
tv.Execute(command: voice);
```

## Guides
- [Video commands](Video-Commands)
