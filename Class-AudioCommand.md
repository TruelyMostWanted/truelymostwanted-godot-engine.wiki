# AudioCommand

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#75](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/75)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One action on an [AudioMixerServer](Class-AudioMixerServer) channel, stored as data.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum Command](#enum-command)<br>
&emsp;3.2\. [enum LoopMode](#enum-loopmode)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [channel](#channel)<br>
&emsp;4.2\. [clip_name](#clip_name)<br>
&emsp;4.3\. [command](#command)<br>
&emsp;4.4\. [command_name](#command_name)<br>
&emsp;4.5\. [fade_curve](#fade_curve)<br>
&emsp;4.6\. [fade_time](#fade_time)<br>
&emsp;4.7\. [group](#group)<br>
&emsp;4.8\. [loop_mode](#loop_mode)<br>
&emsp;4.9\. [pitch_scale](#pitch_scale)<br>
&emsp;4.10\. [position](#position)<br>
&emsp;4.11\. [queue_index](#queue_index)<br>
&emsp;4.12\. [stream_path](#stream_path)<br>
&emsp;4.13\. [volume_db](#volume_db)<br>
5\. [Properties per command](#properties-per-command)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)<br>
8\. [Planned Changes](#planned-changes)<br>
&emsp;8.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Description

An `AudioCommand` describes one audio action, such as playing a stream, toggling a soundboard pad, fading in ambience or jumping to a queue entry, as a resource. Run it with [`AudioMixerServer.execute()`](Class-AudioMixerServer#execute), or collect many in an [AudioCommands](Class-AudioCommands) and register them with [`AudioMixerServer.register_commands()`](Class-AudioMixerServer#register_commands), so they run by name ([`AudioMixerServer.execute_named()`](Class-AudioMixerServer#execute_named)) or by group ([`AudioMixerServer.execute_group()`](Class-AudioMixerServer#execute_group)). A sound designer or modder can then change what plays when by editing data instead of scripts.

All stored properties are flat values (the stream is a path in `stream_path`, not an [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html)), so a command list saves as `.tres`, JSON, INI or CSV with one row per command. In text formats, `command`, `fade_curve` and `loop_mode` are written as names (for example `Toggle`, `Fade In`); numbers are accepted when loading.

Each command uses only the properties it needs; the others are ignored:

- `COMMAND_PLAY`: `stream_path` (empty: the queue entry at the cursor), `position`, `loop_mode`.
- `COMMAND_STOP`: `fade_time`.
- `COMMAND_TOGGLE`: stops like `COMMAND_STOP` if the channel is playing (also when paused), otherwise plays like `COMMAND_PLAY`.
- `COMMAND_ENQUEUE`: `stream_path` (required), `queue_index` (`-1`: at the end).
- `COMMAND_DEQUEUE`: `queue_index` (`-1`: the last entry).
- `COMMAND_SET_QUEUE_INDEX`: `queue_index`, `fade_time`, `loop_mode`.
- `COMMAND_PLAY_NEXT`, `COMMAND_PLAY_PREVIOUS`: `fade_time`, `loop_mode`.
- `COMMAND_FADE_IN`: `fade_time`, `fade_curve`, `loop_mode`, and optionally `stream_path` (cross-fades to that stream).
- `COMMAND_FADE_OUT`: `fade_time`, `fade_curve`.
- `COMMAND_CROSS_FADE`: `stream_path` (required), `fade_time`, `fade_curve`, `loop_mode`.
- `COMMAND_SET_VOLUME`: `volume_db`, `fade_time`.
- `COMMAND_SET_PITCH`: `pitch_scale`.
- `COMMAND_SEEK`: `position`.
- `COMMAND_PLAY_ONE_SHOT`: `stream_path` (required), `volume_db`, `pitch_scale`.
- `COMMAND_SWITCH_TO_CLIP`: `clip_name`.
- `COMMAND_STOP_ALL`: `fade_time`; needs no `channel`.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.1.0 | `StringName` | [channel](#channel) = `&""` |
| 0.1.0 | `StringName` | [clip_name](#clip_name) = `&""` |
| 0.1.0 | `Command` | [command](#command) = `0` |
| 0.1.0 | `StringName` | [command_name](#command_name) = `&""` |
| 0.1.0 | `AudioMixerServer.FadeCurve` | [fade_curve](#fade_curve) = `0` |
| 0.1.0 | `float` | [fade_time](#fade_time) = `-1.0` |
| 0.1.0 | `StringName` | [group](#group) = `&""` |
| 0.1.0 | `LoopMode` | [loop_mode](#loop_mode) = `-1` |
| 0.1.0 | `float` | [pitch_scale](#pitch_scale) = `1.0` |
| 0.1.0 | `float` | [position](#position) = `0.0` |
| 0.1.0 | `int` | [queue_index](#queue_index) = `-1` |
| 0.1.0 | `String` | [stream_path](#stream_path) = `""` |
| 0.1.0 | `float` | [volume_db](#volume_db) = `0.0` |

## Enumerations

### enum Command

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `COMMAND_PLAY` | 0 | Plays `stream_path` on the channel, or the queue entry at the cursor if `stream_path` is empty. See [`AudioMixerServer.play()`](Class-AudioMixerServer#play). |
| 0.1.0 | `COMMAND_STOP` | 1 | Stops the channel. See [`AudioMixerServer.stop()`](Class-AudioMixerServer#stop). |
| 0.1.0 | `COMMAND_PAUSE` | 2 | Pauses the channel. See [`AudioMixerServer.pause()`](Class-AudioMixerServer#pause). |
| 0.1.0 | `COMMAND_RESUME` | 3 | Resumes a paused channel. See [`AudioMixerServer.resume()`](Class-AudioMixerServer#resume). |
| 0.1.0 | `COMMAND_TOGGLE` | 4 | Stops the channel if it is playing, otherwise plays like `COMMAND_PLAY`. Made for soundboard buttons. |
| 0.1.0 | `COMMAND_ENQUEUE` | 5 | Adds `stream_path` to the queue of the channel. See [`AudioMixerServer.enqueue()`](Class-AudioMixerServer#enqueue). |
| 0.1.0 | `COMMAND_DEQUEUE` | 6 | Removes a queue entry. See [`AudioMixerServer.dequeue()`](Class-AudioMixerServer#dequeue). |
| 0.1.0 | `COMMAND_CLEAR` | 7 | Removes all queue entries. See [`AudioMixerServer.clear_queue()`](Class-AudioMixerServer#clear_queue). |
| 0.1.0 | `COMMAND_SET_QUEUE_INDEX` | 8 | Moves the queue cursor to `queue_index`. See [`AudioMixerServer.set_queue_index()`](Class-AudioMixerServer#set_queue_index). |
| 0.1.0 | `COMMAND_PLAY_NEXT` | 9 | Moves to the next queue entry. See [`AudioMixerServer.play_next()`](Class-AudioMixerServer#play_next). |
| 0.1.0 | `COMMAND_PLAY_PREVIOUS` | 10 | Moves to the previous queue entry. See [`AudioMixerServer.play_previous()`](Class-AudioMixerServer#play_previous). |
| 0.1.0 | `COMMAND_FADE_IN` | 11 | Fades the channel in. With a `stream_path`, cross-fades to that stream instead (on a silent channel this fades the new stream in). See [`AudioMixerServer.fade_in()`](Class-AudioMixerServer#fade_in). |
| 0.1.0 | `COMMAND_FADE_OUT` | 12 | Fades the channel out and stops it. See [`AudioMixerServer.fade_out()`](Class-AudioMixerServer#fade_out). |
| 0.1.0 | `COMMAND_CROSS_FADE` | 13 | Cross-fades to `stream_path`. See [`AudioMixerServer.cross_fade()`](Class-AudioMixerServer#cross_fade). |
| 0.1.0 | `COMMAND_SET_VOLUME` | 14 | Sets the channel volume to `volume_db`, faded over `fade_time`. See [`AudioMixerServer.set_channel_volume_db()`](Class-AudioMixerServer#set_channel_volume_db). |
| 0.1.0 | `COMMAND_SET_PITCH` | 15 | Sets the channel pitch to `pitch_scale`. See [`AudioMixerServer.set_channel_pitch_scale()`](Class-AudioMixerServer#set_channel_pitch_scale). |
| 0.1.0 | `COMMAND_SEEK` | 16 | Jumps to `position` in the current stream of the channel. See [`AudioMixerServer.seek()`](Class-AudioMixerServer#seek). |
| 0.1.0 | `COMMAND_PLAY_ONE_SHOT` | 17 | Plays `stream_path` once on top of the channel (fire and forget, limited by [`AudioMixerChannel.max_polyphony`](Class-AudioMixerChannel#max_polyphony)). See [`AudioMixerServer.play_one_shot()`](Class-AudioMixerServer#play_one_shot). |
| 0.1.0 | `COMMAND_SWITCH_TO_CLIP` | 18 | Switches the [AudioStreamInteractive](https://docs.godotengine.org/en/stable/classes/class_audiostreaminteractive.html) of the channel to `clip_name`. See [`AudioMixerServer.switch_to_clip()`](Class-AudioMixerServer#switch_to_clip). |
| 0.1.0 | `COMMAND_STOP_ALL` | 19 | Stops all channels. See [`AudioMixerServer.stop_all()`](Class-AudioMixerServer#stop_all). |

### enum LoopMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `LOOP_MODE_CHANNEL` | -1 | Keeps the [`AudioMixerChannel.loop_current_entry`](Class-AudioMixerChannel#loop_current_entry) setting of the channel. |
| 0.1.0 | `LOOP_MODE_OFF` | 0 | Turns [`AudioMixerChannel.loop_current_entry`](Class-AudioMixerChannel#loop_current_entry) of the channel off. |
| 0.1.0 | `LOOP_MODE_ON` | 1 | Turns [`AudioMixerChannel.loop_current_entry`](Class-AudioMixerChannel#loop_current_entry) of the channel on, so the current entry repeats. |

## Property Descriptions

### channel
`StringName` **channel** = `&""`
- `void set_channel(value: StringName)`
- `StringName get_channel()`

The name of the [AudioMixerServer](Class-AudioMixerServer) channel the command acts on (see [`AudioMixerChannel.channel_name`](Class-AudioMixerChannel#channel_name)). Required by every command except `COMMAND_STOP_ALL`.

### clip_name
`StringName` **clip_name** = `&""`
- `void set_clip_name(value: StringName)`
- `StringName get_clip_name()`

The clip that `COMMAND_SWITCH_TO_CLIP` switches to, in the [AudioStreamInteractive](https://docs.godotengine.org/en/stable/classes/class_audiostreaminteractive.html) that the channel plays.

### command
`Command` **command** = `0`
- `void set_command(value: Command)`
- `Command get_command()`

The action to run.

### command_name
`StringName` **command_name** = `&""`
- `void set_command_name(value: StringName)`
- `StringName get_command_name()`

The name under which [`AudioMixerServer.register_commands()`](Class-AudioMixerServer#register_commands) registers the command, for [`AudioMixerServer.execute_named()`](Class-AudioMixerServer#execute_named). A command without a name can still run directly or by its `group`.

### fade_curve
`AudioMixerServer.FadeCurve` **fade_curve** = `0`
- `void set_fade_curve(value: AudioMixerServer.FadeCurve)`
- `AudioMixerServer.FadeCurve get_fade_curve()`

The curve of the fade of `COMMAND_FADE_IN`, `COMMAND_FADE_OUT` and `COMMAND_CROSS_FADE`. Use `AudioMixerServer.FADE_CURVE_EQUAL_POWER` for cross-fades.

### fade_time
`float` **fade_time** = `-1.0`
- `void set_fade_time(value: float)`
- `float get_fade_time()`

The fade time in seconds. A negative value (the default, stored as `-1.0`) uses [`AudioMixerChannel.default_fade_time`](Class-AudioMixerChannel#default_fade_time) of the channel; for `COMMAND_STOP_ALL` it means no fade. `0.0` acts at once.

### group
`StringName` **group** = `&""`
- `void set_group(value: StringName)`
- `StringName get_group()`

A group name, so [`AudioMixerServer.execute_group()`](Class-AudioMixerServer#execute_group) runs all registered commands of the group at once, for example all ambience of a level.

### loop_mode
`LoopMode` **loop_mode** = `-1`
- `void set_loop_mode(value: LoopMode)`
- `LoopMode get_loop_mode()`

Whether the channel loops its current entry. With `LOOP_MODE_ON` or `LOOP_MODE_OFF`, a command that starts playback (`COMMAND_PLAY`, `COMMAND_TOGGLE`, `COMMAND_FADE_IN`, `COMMAND_CROSS_FADE`, `COMMAND_SET_QUEUE_INDEX`, `COMMAND_PLAY_NEXT`, `COMMAND_PLAY_PREVIOUS`) sets [`AudioMixerChannel.loop_current_entry`](Class-AudioMixerChannel#loop_current_entry) of the channel first; the channel keeps that setting.

### pitch_scale
`float` **pitch_scale** = `1.0`
- `void set_pitch_scale(value: float)`
- `float get_pitch_scale()`

The channel pitch for `COMMAND_SET_PITCH`, or the extra pitch of a `COMMAND_PLAY_ONE_SHOT`. Must be greater than `0` for these commands.

### position
`float` **position** = `0.0`
- `void set_position(value: float)`
- `float get_position()`

The position in seconds where `COMMAND_PLAY` and `COMMAND_TOGGLE` start, and where `COMMAND_SEEK` jumps to.

### queue_index
`int` **queue_index** = `-1`
- `void set_queue_index(value: int)`
- `int get_queue_index()`

The queue entry for `COMMAND_SET_QUEUE_INDEX` and `COMMAND_DEQUEUE`, or the insert position of `COMMAND_ENQUEUE`. `-1` means the end of the queue (enqueue) or the last entry (dequeue).

### stream_path
`String` **stream_path** = `""`
- `void set_stream_path(value: String)`
- `String get_stream_path()`

The path of the [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) to play, cross-fade to or enqueue. The stream is loaded on the first [`AudioMixerServer.execute()`](Class-AudioMixerServer#execute) (see [`AudioCommands.preload_streams()`](Class-AudioCommands#preload_streams) to load it earlier) and freed when nothing plays it any more.

### volume_db
`float` **volume_db** = `0.0`
- `void set_volume_db(value: float)`
- `float get_volume_db()`

The channel volume in dB for `COMMAND_SET_VOLUME`, or the extra volume of a `COMMAND_PLAY_ONE_SHOT`.

## Properties per command

Each command uses only these properties; the others are ignored. `channel` is required by every command except `Stop All`. A `fade_time` of `-1.0` uses `AudioMixerChannel.default_fade_time` (`Stop All`: no fade).

| Command | Properties used |
|---|---|
| `Play` | `stream_path` (empty: the queue entry at the cursor), `position`, `loop_mode` |
| `Stop` | `fade_time` |
| `Pause`, `Resume`, `Clear` | none besides `channel` |
| `Toggle` | like `Stop` if the channel is playing (also when paused), otherwise like `Play` |
| `Enqueue` | `stream_path` (required), `queue_index` (`-1`: at the end) |
| `Dequeue` | `queue_index` (`-1`: the last entry) |
| `Set Queue Index` | `queue_index`, `fade_time`, `loop_mode` |
| `Play Next`, `Play Previous` | `fade_time`, `loop_mode` |
| `Fade In` | `fade_time`, `fade_curve`, `loop_mode`, optionally `stream_path` |
| `Fade Out` | `fade_time`, `fade_curve` |
| `Cross Fade` | `stream_path` (required), `fade_time`, `fade_curve`, `loop_mode` |
| `Set Volume` | `volume_db`, `fade_time` |
| `Set Pitch` | `pitch_scale` (greater than `0`) |
| `Seek` | `position` |
| `Play One Shot` | `stream_path` (required), `volume_db`, `pitch_scale` |
| `Switch To Clip` | `clip_name` (required) |
| `Stop All` | `fade_time` |

## Example

**GDScript**
```gdscript
var forest = AudioCommand.new()
forest.command_name = &"forest_birds"
forest.group = &"forest"
forest.channel = &"ambience"
forest.command = AudioCommand.COMMAND_FADE_IN
forest.stream_path = "res://ambience/birds.ogg"
forest.fade_time = 3.0
forest.loop_mode = AudioCommand.LOOP_MODE_ON
AudioMixerServer.execute(forest)
```

**C#**
```csharp
var forest = new AudioCommand();
forest.CommandName = "forest_birds";
forest.Group = "forest";
forest.Channel = "ambience";
forest.Command = AudioCommand.CommandEnum.FadeIn;
forest.StreamPath = "res://ambience/birds.ogg";
forest.FadeTime = 3.0f;
forest.LoopMode = AudioCommand.LoopModeEnum.On;
AudioMixerServer.Execute(command: forest);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_command.hpp>
#include <godot_cpp/classes/audio_mixer_server.hpp>

Ref<AudioCommand> forest;
forest.instantiate();
forest->set_command_name("forest_birds");
forest->set_group("forest");
forest->set_channel("ambience");
forest->set_command(AudioCommand::COMMAND_FADE_IN);
forest->set_stream_path("res://ambience/birds.ogg");
forest->set_fade_time(3.0f);
forest->set_loop_mode(AudioCommand::LOOP_MODE_ON);
AudioMixerServer::get_singleton()->execute(forest);
```

## Guides

- [Guide: Audio-Commands](Audio-Commands)
- [Controlling All Audio Players](Controlling-All-Audio-Players)

## Planned Changes

### Version 0.4.0

Features: [#927](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/927) (Frozen), [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `String` | [transition_path](#transition_path) = `""` |

#### Enumerations

##### enum Command

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `COMMAND_RESTART_TRACK` | 20 | Plays the current track again from its start. On a channel: the current queue entry. |
| 0.4.0 | `COMMAND_FINISH_TRACK` | 21 | Ends the current track; what comes then is as at its end. On a channel: the next queue entry, as at its end. |
| 0.4.0 | `COMMAND_USE_TRANSITION` | 22 | Changes a player to `stream_path` with the [AudioStreamTransition](Class-AudioStreamTransition) at `transition_path`. See [`transition_to()`](Class-AudioStreamPlayer#transition_to). |

#### Property Descriptions

##### transition_path

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589)

`String` **transition_path** = `""`
- `void set_transition_path(value: String)`
- `String get_transition_path()`

The path of an [AudioStreamTransition](Class-AudioStreamTransition) file for "Use Transition". No other command reads it.

- **Empty:** the player finds the transition itself, as [`transition_to()`](Class-AudioStreamPlayer#transition_to) with `null`: its lists, else a crossfade of one second.
- **Loaded:** when the command runs.
- **Text:** a `res://` or a `uid://` path. Text files hold it as it is.
- **Inspector:** a file field, as [stream_path](#stream_path): a button opens the file dialog, a file can be dropped on the field from the FileSystem dock, a text can be typed. A picked or dropped file is saved as its `uid://` text.
- **File dialog:** offers the endings that can hold an `AudioStreamTransition`: `tres` and `res`. A `.tres` can hold any resource, so the dialog cannot offer transition files only. A wrong pick gives the error below.
- **A file that moves:** the `uid://` text still loads after the file moved in the editor. A `res://` text, such as one typed by hand in a CSV, does not follow. Nothing warns in the editor: the error comes when the command runs.

On invalid input: a file that is missing or is no `AudioStreamTransition` gives an error (`ERR_FILE_NOT_FOUND` or `ERR_FILE_UNRECOGNIZED`, as a bad `stream_path`). Nothing changes, and the stream that plays goes on.

#### Feature #927

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#927](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/927)

No new member, and saved files stay as they are. A command can also run on audio players, with [`AudioStreamPlayerServer.execute()`](Class-AudioStreamPlayerServer#execute). `AudioMixerServer.execute()` does the same as before.

- **Changed:** [channel](#channel): for `AudioStreamPlayerServer` the name, path or [pattern](Class-AudioStreamPlayerServer#patterns) of the players, such as `Steps`.

What each command does with a player:

| Command | On a player |
|---|---|
| `Play`, `Toggle` | Sets `stream_path` if it is not empty, then plays from `position`. `Toggle` stops a player that plays or is paused. |
| `Stop` | Stops, after `fade_time`. |
| `Pause`, `Resume` | As `pause()` and `resume()` of the server. |
| `Fade In` | Fades in. With a `stream_path`, cross-fades to it. |
| `Fade Out`, `Cross Fade` | As `fade_out()` and `crossfade_to()` of the player. |
| `Set Volume` | Moves `volume_db` of the player to the value, in `fade_time` seconds. |
| `Set Pitch`, `Seek` | Sets `pitch_scale`, jumps to `position`. |
| `Switch To Clip` | Switches the clip of an `AudioStreamInteractive`. |
| `Stop All` | Stops all players. |
| `Enqueue`, `Dequeue`, `Clear`, `Set Queue Index`, `Play Next`, `Play Previous`, `Play One Shot` | Error and `ERR_UNAVAILABLE`. Only `AudioMixerServer` has a queue and one-shots. |

A negative `fade_time` acts at once. `loop_mode` is not used, because the stream of the player decides. Any other value than `LOOP_MODE_CHANNEL` gives one warning.

#### Commands on players and speakers
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589)

Three new values and one new property, and the three players and three speakers run commands too. Saved files keep their numbers.

Constants: `COMMAND_RESTART_TRACK`, `COMMAND_FINISH_TRACK` and `COMMAND_USE_TRANSITION` in [enum Command](#enum-command). Property: [transition_path](#transition_path).

Where each command works. "Error" names the right place in its message, and nothing changes:

| Command | Channel | Player node | Player server | Speaker |
|---|---|---|---|---|
| Play, Stop, Pause, Resume, Toggle, Fade In, Fade Out, Cross Fade, Set Pitch, Seek, Switch To Clip | yes | yes | yes | error |
| Set Volume | yes | yes | yes | yes |
| Play Next, Play Previous, Set Queue Index, Restart Track, Finish Track | queue | playlist | playlist | error |
| Use Transition | error | yes | yes | error |
| Enqueue, Dequeue, Clear, Play One Shot | yes | error | error | error |
| Stop All | all channels | error | all players | error |

- **Playlist:** on a player with an [AudioStreamPlaylist](Class-AudioStreamPlaylist), the moves of [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577) with one track; `queue_index` is the track number. Without a playlist: error.
- **Use Transition:** calls [`transition_to()`](Class-AudioStreamPlayer#transition_to) of the player with the stream at `stream_path` (required) and the transition at [transition_path](#transition_path). Unlike "Cross Fade", a stream that already plays goes on and does not start again. A channel and a speaker have no `transition_to()`.
- **Inspector:** shows the fields the chosen command uses at any place; a player's playlist ignores `fade_time` and `loop_mode` (its own `loop` and `loop_track` decide), a channel reads them. Hidden values stay in the file.
- **Fields of the new values:** "Restart Track": none on a player; `loop_mode` on a channel. "Finish Track": none on a player; `fade_time`, `loop_mode` on a channel. "Use Transition": `stream_path`, `transition_path`. The tooltip of each command says where it works.
- **Text files:** JSON and INI get the key `transition_path`, CSV one column more. A file without it loads as before. The command is written `use_transition`; `Use Transition` and `22` are read too.
- **Changed:** [stream_path](#stream_path): "Use Transition" reads it too, as the stream to change to. Its text and its file field are as [transition_path](#transition_path) says: `res://` or `uid://`, and a picked file is saved as its `uid://` text. New: the file dialog offers only the endings that can hold an `AudioStream`: `ogg`, `wav`, `mp3`, `opus`, `tres`, `res` and four import endings (`sample`, `mp3str`, `oggopusstr`, `oggvorbisstr`). Before, it offered every file. Saved values do not change.
- **`channel`:** read by the two servers, not by a node.
- **After #927:** its table above gives an error for "Play Next", "Play Previous" and "Set Queue Index" on a player. With this feature, a player with a playlist moves it instead.
- **Old engines:** a `.tres` with 20, 21 or 22 loads there, but `execute()` refuses it.
