# AudioStreamPlayerServer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#927](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/927)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Singleton that finds and controls all audio players of the running game.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
&emsp;2.1\. [Patterns](#patterns)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [playing_changed(player: `Node`, playing: `bool`)](#playing_changedplayer-node-playing-bool)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [execute](#execute)<br>
&emsp;5.2\. [execute_commands](#execute_commands)<br>
&emsp;5.3\. [find_player](#find_player)<br>
&emsp;5.4\. [find_players](#find_players)<br>
&emsp;5.5\. [finish_track](#finish_track)<br>
&emsp;5.6\. [get_or_add_global_player](#get_or_add_global_player)<br>
&emsp;5.7\. [get_players](#get_players)<br>
&emsp;5.8\. [get_playing_players](#get_playing_players)<br>
&emsp;5.9\. [pause](#pause)<br>
&emsp;5.10\. [play](#play)<br>
&emsp;5.11\. [play_next_track](#play_next_track)<br>
&emsp;5.12\. [play_previous_track](#play_previous_track)<br>
&emsp;5.13\. [play_track](#play_track)<br>
&emsp;5.14\. [restart_track](#restart_track)<br>
&emsp;5.15\. [resume](#resume)<br>
&emsp;5.16\. [stop](#stop)<br>
6\. [Decisions](#decisions)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)<br>
9\. [Planned Changes](#planned-changes)<br>
&emsp;9.1\. [Next and previous track](#next-and-previous-track)<br>
&emsp;9.2\. [Audio commands for playlists](#audio-commands-for-playlists)
<!-- /toc -->

## Responsibility

- **Does:** knows every [AudioStreamPlayer](Class-AudioStreamPlayer), [AudioStreamPlayer2D](Class-AudioStreamPlayer2D) and [AudioStreamPlayer3D](Class-AudioStreamPlayer3D) in the scene tree, finds them by name or path and controls them.
- **Does not:** play sounds on channels with a queue and ducking (that is [AudioMixerServer](Class-AudioMixerServer)), or change buses (that is [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html)).
- **Used by:** the user's scripts, extensions and the "Audio Players" tab of the debugger.
- **Data model:** [#1146](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1146), `PlayerEntry`.

## Description

Use `AudioStreamPlayerServer` if one place has to reach many players, such as a cutscene that silences all steps. A player is in the list as long as it is in the scene tree. You do not have to add it. If you know the one player you want, call it directly.

- **Order:** players are returned and called in the order in which they entered the tree.
- **Not in the list:** sounds of `AudioMixerServer`, the sound of videos and the click sounds of a GUI theme.
- **Type:** the three players share only the class `Node`. In GDScript you can call `stop()` on it directly. In C#, use `Stop()` of the server or a cast.
- **Pause menu:** when the scene tree goes on after a pause, Godot resumes every player, also one that you paused yourself.

Call it from the main thread only. From another thread, every method gives an error and returns 0, an empty list, `null` or `ERR_UNAVAILABLE`. It works the same on all platforms and on the web. In the editor the list is empty, also for `@tool` scripts.

### Patterns

A pattern says which players you mean. Upper and lower case matter, and the whole name or path has to fit.

| Pattern | Finds |
|---|---|
| `Steps` | Every player with the node name "Steps" |
| `Radio*` | "Radio", "Radio2", "RadioOld" |
| `/root/Level/House/Radio` | The one player at this path |
| `/root/Level/House/*` | Every player below "House", also deeper |
| `*` | Every player |

- `*` stands for any text, also for none. `?` stands for one character.
- `*` also fits players that are internal children of another node, as `Node.find_children()` does, so `stop("*")` also stops the sound of a pad.
- With a `/`, the pattern is compared with the whole path. Such a pattern starts with `/`, `*` or `?`. `House/Radio` can never fit and gives an error. Write `*/House/Radio`.
- A `NodePath` works too, if it is absolute: `find_player(radio.get_path())`.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Error` | [execute](#execute)(command: `AudioCommand`) |
| 0.4.0 | `Error` | [execute_commands](#execute_commands)(commands: `AudioCommands`) |
| 0.4.0 | `Node` | [find_player](#find_player)(pattern: `String`) const |
| 0.4.0 | `Node[]` | [find_players](#find_players)(pattern: `String`) const |
| 0.4.0 | `int` | [finish_track](#finish_track)(pattern: `String`) |
| 0.4.0 | `AudioStreamPlayer` | [get_or_add_global_player](#get_or_add_global_player)(name: `StringName`) |
| 0.4.0 | `Node[]` | [get_players](#get_players)() const |
| 0.4.0 | `Node[]` | [get_playing_players](#get_playing_players)() const |
| 0.4.0 | `int` | [pause](#pause)(pattern: `String`) |
| 0.4.0 | `int` | [play](#play)(pattern: `String`, from_position: `float` = 0.0) |
| 0.4.0 | `int` | [play_next_track](#play_next_track)(pattern: `String`, amount: `int` = 1) |
| 0.4.0 | `int` | [play_previous_track](#play_previous_track)(pattern: `String`, amount: `int` = 1) |
| 0.4.0 | `int` | [play_track](#play_track)(pattern: `String`, index: `int`) |
| 0.4.0 | `int` | [restart_track](#restart_track)(pattern: `String`) |
| 0.4.0 | `int` | [resume](#resume)(pattern: `String`) |
| 0.4.0 | `int` | [stop](#stop)(pattern: `String`, fade_time: `float` = 0.0) |

## Signals

### playing_changed(player: `Node`, playing: `bool`)

Emitted when any player of the list starts or stops to sound, also by a pause, at its end and when it leaves the tree. It comes right after the signal `playing_changed` of the player itself. A player that starts again while it plays does not emit it.

## Method Descriptions

### execute
`Error` **execute**(command: `AudioCommand`)

Runs `command` on every player that fits the pattern in `AudioCommand.channel`. Returns `OK` if at least one player could do it. [`AudioCommand`](Class-AudioCommand#planned-changes) lists what each command does with a player.

A negative `fade_time` acts at once. "Toggle" looks at each player on its own. "Stop All" needs no `channel` and stops the players, not the channels of `AudioMixerServer`.

On invalid input, nothing changes:

| Input | Result |
|---|---|
| `null`, no `channel`, a pattern that can never fit, a missing `stream_path` or `clip_name`, `pitch_scale` not above 0 | error, `ERR_INVALID_PARAMETER` |
| No player fits | one warning per pattern, `ERR_DOES_NOT_EXIST` |
| The stream file is missing or is no audio | error, `ERR_FILE_NOT_FOUND` or `ERR_FILE_UNRECOGNIZED` |
| Players fit, but none can do it, such as "Seek" while nothing plays | error, `ERR_UNAVAILABLE` |
| A queue command or "Play One Shot" | error that names `AudioMixerServer`, `ERR_UNAVAILABLE` |

### execute_commands
`Error` **execute_commands**(commands: `AudioCommands`)

Runs all commands in order. If one fails, the others still run. Returns `OK` or the first error. On invalid input: `null` gives an error and `ERR_INVALID_PARAMETER`.

Nothing waits: every command runs inside this call, one right after the other, also when the one before started a fade or a transition. So a list holds what happens at one moment.

The commands can come from a CSV file. [`CSVDeserializer.deserialize_from_file_into()`](Class-CSVDeserializer#deserialize_from_file_into) reads the rows into a list:

**GDScript**
```gdscript
var sounds := AudioCommands.new()

func _ready() -> void:
	var commands: Array[AudioCommand] = []
	CSVDeserializer.deserialize_from_file_into("res://audio/cutscene.csv", commands)
	sounds.commands = commands

func start() -> void:
	AudioStreamPlayerServer.execute_commands(sounds)
```

**C#**
```csharp
private AudioCommands _sounds = new AudioCommands();

public override void _Ready()
{
    var commands = new Godot.Collections.Array<AudioCommand>();
    CsvDeserializer.DeserializeFromFileInto(path: "res://audio/cutscene.csv", target: commands);
    _sounds.Commands = commands;
}

public void Start()
{
    AudioStreamPlayerServer.ExecuteCommands(commands: _sounds);
}
```

### find_player
`Node` **find_player**(pattern: `String`) const

Returns the first player that fits, or `null` without an error if there is none. On invalid input: an empty pattern or one that can never fit gives an error and `null`.

### find_players
`Node[]` **find_players**(pattern: `String`) const

Returns every player that fits, or an empty array without an error. The array is a copy. On invalid input: an empty pattern or one that can never fit gives an error and an empty array.

### finish_track
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577)

`int` **finish_track**(pattern: `String`)

Calls the method of the same name on every player that fits [pattern](#patterns), in the order of [get_players()](#get_players), and returns how many it worked. Rules and invalid input: see [Next and previous track](#next-and-previous-track).

### get_or_add_global_player
`AudioStreamPlayer` **get_or_add_global_player**(name: `StringName`)

Returns the global player with this name. If there is none yet, it is created, without a stream. A global player does not belong to a scene, so it goes on when the scene changes. It also goes on while the game is paused. Set its `process_mode` to change that.

It is a normal player with the path `/root/GlobalPlayers/<name>`. You can call this method in the first `_ready()` of the game. To remove the player, call `queue_free()` on it.

A player of a scene with the same name is not touched, but the pattern `Music` then finds both.

On invalid input: an empty name or one with `.`, `:`, `@`, `/`, `"` or `%` gives an error and `null`. The same in the editor and before the scene tree exists.

### get_players
`Node[]` **get_players**() const

Returns all players in the scene tree, playing or not. The array is a copy. There is no invalid input.

### get_playing_players
`Node[]` **get_playing_players**() const

Returns the players that sound right now. Paused ones are left out, one that fades out is still in. There is no invalid input.

### pause
`int` **pause**(pattern: `String`)

Pauses every playing player that fits, and returns how many. On invalid input: an empty pattern or one that can never fit gives an error and 0.

### play
`int` **play**(pattern: `String`, from_position: `float` = 0.0)

Plays every player that fits from `from_position` in seconds, and returns how many started. A player without a stream is skipped. One that plays already does the same as with its own `play()`.

On invalid input: an empty pattern, one that can never fit or a negative `from_position` gives an error and 0.

### play_next_track
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577)

`int` **play_next_track**(pattern: `String`, amount: `int` = 1)

Calls the method of the same name on every player that fits [pattern](#patterns), in the order of [get_players()](#get_players), and returns how many it worked. Rules and invalid input: see [Next and previous track](#next-and-previous-track).

### play_previous_track
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577)

`int` **play_previous_track**(pattern: `String`, amount: `int` = 1)

Calls the method of the same name on every player that fits [pattern](#patterns), in the order of [get_players()](#get_players), and returns how many it worked. Rules and invalid input: see [Next and previous track](#next-and-previous-track).

### play_track
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577)

`int` **play_track**(pattern: `String`, index: `int`)

Calls the method of the same name on every player that fits [pattern](#patterns), in the order of [get_players()](#get_players), and returns how many it worked. Rules and invalid input: see [Next and previous track](#next-and-previous-track).

### restart_track
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577)

`int` **restart_track**(pattern: `String`)

Calls the method of the same name on every player that fits [pattern](#patterns), in the order of [get_players()](#get_players), and returns how many it worked. Rules and invalid input: see [Next and previous track](#next-and-previous-track).

### resume
`int` **resume**(pattern: `String`)

Goes on with every paused player that fits, and returns how many. On invalid input: an empty pattern or one that can never fit gives an error and 0.

### stop
`int` **stop**(pattern: `String`, fade_time: `float` = 0.0)

Stops every playing or paused player that fits, and returns how many. With a `fade_time` in seconds, it fades out first. A paused player stops at once. `0` or less stops at once.

On invalid input: an empty pattern or one that can never fit gives an error and 0.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why does a name find many players? | Every enemy has its own "Steps". `find_player()` gives only the first. (from the wiki notes of #927) | `AudioStreamPlayerServer.stop("Steps")` |
| Why one pattern for name and path? | One method instead of two. The `/` tells them apart. (decided by the agent, 2026-12-19) | `find_players("*/House/*")` |
| Why only four methods to control players? | These are the ones for many players at once. Anything else goes through the player or a command. #1577 plans five more for playlists, see [Planned changes](#planned-changes). (decided by the agent, 2026-12-19) | `for p in find_players("Radio*"): p.pitch_scale = 0.8` |
| Where is `stop_all()`? | The pattern `*` does it. (decided by the agent, 2026-12-19) | `AudioStreamPlayerServer.stop("*", 1.0)` |
| Why does "nothing found" give 0 and no error? | All enemies may be dead. (decided by the agent, 2026-12-19) | `if AudioStreamPlayerServer.stop("Steps") == 0:` |
| Why get or add, not only add? | Back in the first level, the music would exist twice. (decided by the agent, 2026-12-19) | `get_or_add_global_player(&"Music")` |
| Where are commands by name and by group? | `AudioMixerServer` registers them for its channels. Here, take the command from the list. (decided by the agent, 2026-12-19) | `execute(sounds.find_command(&"radio_off"))` |
| Why `get_or_add_global_player()`? | As `Dictionary.get_or_add()`: it creates the player at first use and returns the same one later. (decided by the agent, 2026-12-19) | `AudioStreamPlayerServer.get_or_add_global_player("Music")` |
| What is the node above the global players called? | `GlobalPlayers`. (decided by the agent, 2026-12-19) | `/root/GlobalPlayers/Music` |

## Example

**GDScript**
```gdscript
func start_cutscene() -> void:
	AudioStreamPlayerServer.stop("Steps", 0.5)
	AudioStreamPlayerServer.pause("/root/Level/House/Radio")

func end_cutscene() -> void:
	AudioStreamPlayerServer.resume("/root/Level/House/Radio")
```

**C#**
```csharp
public void StartCutscene()
{
    AudioStreamPlayerServer.Stop(pattern: "Steps", fadeTime: 0.5f);
    AudioStreamPlayerServer.Pause(pattern: "/root/Level/House/Radio");
}

public void EndCutscene()
{
    AudioStreamPlayerServer.Resume(pattern: "/root/Level/House/Radio");
}
```

## Guides

- [Controlling all audio players](Controlling-All-Audio-Players)
- [Audio commands on players](Audio-Commands-On-Players)

## Planned Changes

### Next and previous track

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577)

The five playlist calls of the players, for every player that fits a [pattern](#patterns). A radio in every room goes to the next song with one call. Guide: [Audio Playlist Navigation](Audio-Playlist-Navigation).

- **Does:** finds the players and passes the call on, as `play()` and `stop()` do.
- **Does not:** go through a list itself. That is the [player](Class-AudioStreamPlayer#next-and-previous-track), each one at its own place in its own list.

Members: [finish_track](#finish_track), [play_next_track](#play_next_track), [play_previous_track](#play_previous_track), [play_track](#play_track), [restart_track](#restart_track).

Each one calls the method of the same name on every player that fits, in the order of [`get_players()`](#get_players), and returns on how many it worked. A player that plays nothing starts its playlist, as with its own call. A paused one counts, and its change comes when it goes on.

On invalid input, nothing changes:

| Input | Result |
|---|---|
| An empty pattern or one that can never fit | error, 0 |
| A negative `amount` | error, 0 |
| `amount` is 0 | 0, no error |
| No player fits | 0, no error |
| A player without a playlist as `stream` | passed over without an error, not counted, as a player without a stream at `play()` |
| `index` outside the list of one player | the error of that player, it is not counted, the others change |

Call them from the main thread only, as all methods of the server. They work the same on all platforms and on the web.

**GDScript**
```gdscript
# Every radio in the house goes to the next song.
AudioStreamPlayerServer.play_next_track("*/House/Radio*")
# The music starts its song again.
AudioStreamPlayerServer.restart_track("Music")
```

**C#**
```csharp
// Every radio in the house goes to the next song.
AudioStreamPlayerServer.PlayNextTrack(pattern: "*/House/Radio*");
// The music starts its song again.
AudioStreamPlayerServer.RestartTrack(pattern: "Music");
```

| Question | Decision | Example |
|---|---|---|
| The calls of the players at the server too? | Yes, all five, by name, path or pattern. (decided by me, 2026-12-20) | `play_next_track("Radio*")` |
| A server for speakers, or one for all? | No. Players stay here, speakers have none. (decided by me, 2026-12-20) | `find_players("*")` |
| Why does "nothing found" give 0 and no error? | As for `play()`: all radios may be gone. (decided by the agent, 2026-12-20) | `if AudioStreamPlayerServer.finish_track("Radio*") == 0:` |
| Why is a player without a list passed over? | `*` finds every player, also steps without a list. One error each would flood the log. (decided by the agent, 2026-12-20) | `AudioStreamPlayerServer.play_next_track("*")` |

### Audio commands for playlists

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589)

`execute()` runs the playlist moves on every player that fits: "Play Next", "Play Previous", "Set Queue Index", and the new "Restart Track" and "Finish Track" of [AudioCommand](Class-AudioCommand#commands-on-players-and-speakers). They call the five methods above with one track. Players without a playlist are passed over; if none fits, an error that says "needs a playlist" and `ERR_UNAVAILABLE`. "Enqueue", "Dequeue", "Clear" and "Play One Shot" still give an error that names `AudioMixerServer`. This replaces the error of these three moves in the table above. A single player node runs the same with its own [`execute()`](Class-AudioStreamPlayer#audio-commands).

`execute()` also runs the new "Use Transition" on every player that fits. Each one changes to the stream at `stream_path` with its own [`transition_to()`](Class-AudioStreamPlayer#transition_to) and the transition file at [`transition_path`](Class-AudioCommand#transition_path).

- **Same song:** a player that already plays that stream goes on and does not start again. It counts as done, without an error.
- **Empty `transition_path`:** each player chooses its transition itself, as `transition_to()` without one.
- **Wrong input:** an empty `stream_path`, or a stream or transition file that is missing or of the wrong kind, is found before any player changes. The result is the one of the table of [execute](#execute); a bad transition file counts as a bad stream file there.
