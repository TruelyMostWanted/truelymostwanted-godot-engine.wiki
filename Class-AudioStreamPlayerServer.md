# AudioStreamPlayerServer

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#927](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/927)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Singleton that finds and controls all audio players of the running game.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
&emsp;2.1\. [Patterns](#patterns)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [playing_changed(player: `Node`, playing: `bool`)](#playing_changedplayer-node-playing-bool)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [execute](#execute)<br>
&emsp;6.2\. [execute_commands](#execute_commands)<br>
&emsp;6.3\. [find_player](#find_player)<br>
&emsp;6.4\. [find_players](#find_players)<br>
&emsp;6.5\. [get_or_add_global_player](#get_or_add_global_player)<br>
&emsp;6.6\. [get_players](#get_players)<br>
&emsp;6.7\. [get_playing_players](#get_playing_players)<br>
&emsp;6.8\. [pause](#pause)<br>
&emsp;6.9\. [play](#play)<br>
&emsp;6.10\. [resume](#resume)<br>
&emsp;6.11\. [stop](#stop)<br>
7\. [Decisions](#decisions)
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

## Tutorials

- [Controlling all audio players](Controlling-All-Audio-Players)

## Methods

| Return | Signature |
|---|---|
| `Error` | [execute](#execute)(command: `AudioCommand`) |
| `Error` | [execute_commands](#execute_commands)(commands: `AudioCommands`) |
| `Node` | [find_player](#find_player)(pattern: `String`) const |
| `Node[]` | [find_players](#find_players)(pattern: `String`) const |
| `AudioStreamPlayer` | [get_or_add_global_player](#get_or_add_global_player)(name: `StringName`) |
| `Node[]` | [get_players](#get_players)() const |
| `Node[]` | [get_playing_players](#get_playing_players)() const |
| `int` | [pause](#pause)(pattern: `String`) |
| `int` | [play](#play)(pattern: `String`, from_position: `float` = 0.0) |
| `int` | [resume](#resume)(pattern: `String`) |
| `int` | [stop](#stop)(pattern: `String`, fade_time: `float` = 0.0) |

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

### find_player
`Node` **find_player**(pattern: `String`) const

Returns the first player that fits, or `null` without an error if there is none. On invalid input: an empty pattern or one that can never fit gives an error and `null`.

### find_players
`Node[]` **find_players**(pattern: `String`) const

Returns every player that fits, or an empty array without an error. The array is a copy. On invalid input: an empty pattern or one that can never fit gives an error and an empty array.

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
| Why only four methods to control players? | These are the ones for many players at once. Anything else goes through the player or a command. (decided by the agent, 2026-12-19) | `for p in find_players("Radio*"): p.pitch_scale = 0.8` |
| Where is `stop_all()`? | The pattern `*` does it. (decided by the agent, 2026-12-19) | `AudioStreamPlayerServer.stop("*", 1.0)` |
| Why does "nothing found" give 0 and no error? | All enemies may be dead. (decided by the agent, 2026-12-19) | `if AudioStreamPlayerServer.stop("Steps") == 0:` |
| Why get or add, not only add? | Back in the first level, the music would exist twice. (decided by the agent, 2026-12-19) | `get_or_add_global_player(&"Music")` |
| Where are commands by name and by group? | `AudioMixerServer` registers them for its channels. Here, take the command from the list. (decided by the agent, 2026-12-19) | `execute(sounds.find_command(&"radio_off"))` |
| Why `get_or_add_global_player()`? | As `Dictionary.get_or_add()`: it creates the player at first use and returns the same one later. (decided by the agent, 2026-12-19) | `AudioStreamPlayerServer.get_or_add_global_player("Music")` |
| What is the node above the global players called? | `GlobalPlayers`. (decided by the agent, 2026-12-19) | `/root/GlobalPlayers/Music` |
