# AudioMixerServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#74](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/74)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Server for global audio channels with queues, fades and cross-fades.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [channel_finished(channel: `StringName`, index: `int`)](#channel_finishedchannel-stringname-index-int)<br>
&emsp;3.2\. [channel_started(channel: `StringName`, index: `int`, stream_path: `String`)](#channel_startedchannel-stringname-index-int-stream_path-string)<br>
&emsp;3.3\. [command_executed(command_name: `StringName`, command: `AudioCommand`)](#command_executedcommand_name-stringname-command-audiocommand)<br>
&emsp;3.4\. [ducking_changed(channel: `StringName`, ducked: `bool`)](#ducking_changedchannel-stringname-ducked-bool)<br>
&emsp;3.5\. [fade_finished(channel: `StringName`)](#fade_finishedchannel-stringname)<br>
&emsp;3.6\. [queue_finished(channel: `StringName`)](#queue_finishedchannel-stringname)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum FadeCurve](#enum-fadecurve)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [add_channel](#add_channel)<br>
&emsp;5.2\. [apply_layout](#apply_layout)<br>
&emsp;5.3\. [clear_queue](#clear_queue)<br>
&emsp;5.4\. [cross_fade](#cross_fade)<br>
&emsp;5.5\. [dequeue](#dequeue)<br>
&emsp;5.6\. [duck](#duck)<br>
&emsp;5.7\. [enqueue](#enqueue)<br>
&emsp;5.8\. [execute](#execute)<br>
&emsp;5.9\. [execute_commands](#execute_commands)<br>
&emsp;5.10\. [execute_group](#execute_group)<br>
&emsp;5.11\. [execute_named](#execute_named)<br>
&emsp;5.12\. [fade_in](#fade_in)<br>
&emsp;5.13\. [fade_out](#fade_out)<br>
&emsp;5.14\. [get_active_utterance_count](#get_active_utterance_count)<br>
&emsp;5.15\. [get_channel](#get_channel)<br>
&emsp;5.16\. [get_channel_names](#get_channel_names)<br>
&emsp;5.17\. [get_channel_pitch_scale](#get_channel_pitch_scale)<br>
&emsp;5.18\. [get_channel_playback](#get_channel_playback)<br>
&emsp;5.19\. [get_channel_volume_db](#get_channel_volume_db)<br>
&emsp;5.20\. [get_command_names](#get_command_names)<br>
&emsp;5.21\. [get_duck_volume_db](#get_duck_volume_db)<br>
&emsp;5.22\. [get_fade_gain](#get_fade_gain)<br>
&emsp;5.23\. [get_playback_position](#get_playback_position)<br>
&emsp;5.24\. [get_queue](#get_queue)<br>
&emsp;5.25\. [get_queue_index](#get_queue_index)<br>
&emsp;5.26\. [get_voice_count](#get_voice_count)<br>
&emsp;5.27\. [has_channel](#has_channel)<br>
&emsp;5.28\. [has_command](#has_command)<br>
&emsp;5.29\. [is_ducked](#is_ducked)<br>
&emsp;5.30\. [is_ducking_enabled](#is_ducking_enabled)<br>
&emsp;5.31\. [is_fading](#is_fading)<br>
&emsp;5.32\. [is_paused](#is_paused)<br>
&emsp;5.33\. [is_playing](#is_playing)<br>
&emsp;5.34\. [pause](#pause)<br>
&emsp;5.35\. [play](#play)<br>
&emsp;5.36\. [play_next](#play_next)<br>
&emsp;5.37\. [play_one_shot](#play_one_shot)<br>
&emsp;5.38\. [play_previous](#play_previous)<br>
&emsp;5.39\. [register_commands](#register_commands)<br>
&emsp;5.40\. [remove_channel](#remove_channel)<br>
&emsp;5.41\. [resume](#resume)<br>
&emsp;5.42\. [seek](#seek)<br>
&emsp;5.43\. [set_channel_pitch_scale](#set_channel_pitch_scale)<br>
&emsp;5.44\. [set_channel_volume_db](#set_channel_volume_db)<br>
&emsp;5.45\. [set_ducking_enabled](#set_ducking_enabled)<br>
&emsp;5.46\. [set_queue_index](#set_queue_index)<br>
&emsp;5.47\. [stop](#stop)<br>
&emsp;5.48\. [stop_all](#stop_all)<br>
&emsp;5.49\. [switch_to_clip](#switch_to_clip)<br>
&emsp;5.50\. [unduck](#unduck)<br>
&emsp;5.51\. [unregister_commands](#unregister_commands)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)<br>
8\. [Planned Changes](#planned-changes)<br>
&emsp;8.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Description

`AudioMixerServer` plays audio on named channels (for example `music`, `ambience`, `voice` and `sfx`) without nodes, so music keeps playing across [`SceneTree.change_scene_to_file()`](https://docs.godotengine.org/en/latest/classes/class_scenetree.html#class-scenetree-method-change-scene-to-file) and the pause menu. Each channel is defined by an [AudioMixerChannel](Class-AudioMixerChannel), plays on an existing audio bus, has a queue of streams with a cursor, and supports fades, cross-fades and overlapping one-shots.

Channels come from the [AudioMixerLayout](Class-AudioMixerLayout) set in the project setting `audio/mixer/default_layout` (loaded on first use), from `apply_layout()` or from `add_channel()`.

Streams can be given as an [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) or as a path. Queue entries given as a path are loaded when they start and released when they no longer play, so only the current entry (and, with [`AudioMixerChannel.preload_next`](Class-AudioMixerChannel#preload_next), the next one) is kept in memory.

The volume of a voice is its fade gain (see `get_fade_gain()`) times the channel volume (see `set_channel_volume_db()`) times the volume of its bus. The mixer never changes buses or bus volumes.

Channels can duck (lower their volume) while [TTSServer](Class-TTSServer) speaks, so spoken text stays understandable over music: enable [`AudioMixerChannel.duck_on_tts`](Class-AudioMixerChannel#duck_on_tts) and set [`AudioMixerChannel.duck_volume_db`](Class-AudioMixerChannel#duck_volume_db) and [`AudioMixerChannel.duck_fade_time`](Class-AudioMixerChannel#duck_fade_time). The channels stay ducked until the last utterance ends or is canceled. `duck()` and `unduck()` do the same by hand, for dialog that plays as normal audio. The ducking offset is added to the channel volume, so a `fade_out()` during ducking still ends at silence.




Channels can also be controlled by data: an [AudioCommand](Class-AudioCommand) describes one action (play, stop, toggle, fade, enqueue, ...), an [AudioCommands](Class-AudioCommands) holds many and saves as `.tres`, JSON, INI or CSV. `execute()` runs a command; `register_commands()` makes the commands of a list callable by name (`execute_named()`) and by group (`execute_group()`). The project setting `audio/mixer/default_commands` registers a list at startup.

**Note:** All methods must be called on the main thread, like the playback API of [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html) that the mixer uses. Signals are emitted on the main thread.

**Note:** The mixer updates fades, detects the end of streams and advances queues once per frame, when the [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html) updates on the main thread (also while the [SceneTree](Class-SceneTree) is paused). The next queue entry therefore starts up to one frame after the previous one ended. For gapless sequences, put an [AudioStreamPlaylist](https://docs.godotengine.org/en/stable/classes/class_audiostreamplaylist.html) into one queue entry.

**Note:** On the Web, streams play as samples by default (project setting `audio/general/default_playback_type.web`). Fades work for samples too; browsers start audio only after the first user input.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [add_channel](#add_channel)(channel: `AudioMixerChannel`) |
| 0.1.0 | `void` | [apply_layout](#apply_layout)(layout: `AudioMixerLayout`) |
| 0.1.0 | `void` | [clear_queue](#clear_queue)(channel: `StringName`) |
| 0.1.0 | `void` | [cross_fade](#cross_fade)(channel: `StringName`, stream: `Variant`, time: `float`, curve: `FadeCurve` = `3`) |
| 0.1.0 | `void` | [dequeue](#dequeue)(channel: `StringName`, index: `int` = `-1`) |
| 0.1.0 | `void` | [duck](#duck)(channel: `StringName`, volume_db: `float`, fade_time: `float` = `-1.0`) |
| 0.1.0 | `void` | [enqueue](#enqueue)(channel: `StringName`, stream: `Variant`, at: `int` = `-1`) |
| 0.1.0 | `Error` | [execute](#execute)(command: `AudioCommand`) |
| 0.2.2 | `Error` | [execute_commands](#execute_commands)(commands: `AudioCommands`) |
| 0.1.0 | `Error` | [execute_group](#execute_group)(group: `StringName`) |
| 0.1.0 | `Error` | [execute_named](#execute_named)(command_name: `StringName`) |
| 0.1.0 | `void` | [fade_in](#fade_in)(channel: `StringName`, time: `float`, curve: `FadeCurve` = `0`) |
| 0.1.0 | `void` | [fade_out](#fade_out)(channel: `StringName`, time: `float`, curve: `FadeCurve` = `0`) |
| 0.1.0 | `int` | [get_active_utterance_count](#get_active_utterance_count)() const |
| 0.1.0 | `AudioMixerChannel` | [get_channel](#get_channel)(channel: `StringName`) const |
| 0.1.0 | `PackedStringArray` | [get_channel_names](#get_channel_names)() const |
| 0.1.0 | `float` | [get_channel_pitch_scale](#get_channel_pitch_scale)(channel: `StringName`) const |
| 0.1.0 | `AudioStreamPlayback` | [get_channel_playback](#get_channel_playback)(channel: `StringName`) const |
| 0.1.0 | `float` | [get_channel_volume_db](#get_channel_volume_db)(channel: `StringName`) const |
| 0.1.0 | `PackedStringArray` | [get_command_names](#get_command_names)() const |
| 0.1.0 | `float` | [get_duck_volume_db](#get_duck_volume_db)(channel: `StringName`) const |
| 0.1.0 | `float` | [get_fade_gain](#get_fade_gain)(channel: `StringName`) const |
| 0.1.0 | `float` | [get_playback_position](#get_playback_position)(channel: `StringName`) const |
| 0.1.0 | `PackedStringArray` | [get_queue](#get_queue)(channel: `StringName`) const |
| 0.1.0 | `int` | [get_queue_index](#get_queue_index)(channel: `StringName`) const |
| 0.1.0 | `int` | [get_voice_count](#get_voice_count)(channel: `StringName`) const |
| 0.1.0 | `bool` | [has_channel](#has_channel)(channel: `StringName`) const |
| 0.1.0 | `bool` | [has_command](#has_command)(command_name: `StringName`) const |
| 0.1.0 | `bool` | [is_ducked](#is_ducked)(channel: `StringName`) const |
| 0.1.0 | `bool` | [is_ducking_enabled](#is_ducking_enabled)() const |
| 0.1.0 | `bool` | [is_fading](#is_fading)(channel: `StringName`) const |
| 0.1.0 | `bool` | [is_paused](#is_paused)(channel: `StringName`) const |
| 0.1.0 | `bool` | [is_playing](#is_playing)(channel: `StringName`) const |
| 0.1.0 | `void` | [pause](#pause)(channel: `StringName`) |
| 0.1.0 | `void` | [play](#play)(channel: `StringName`, stream: `Variant` = `null`, from_position: `float` = `0.0`) |
| 0.1.0 | `void` | [play_next](#play_next)(channel: `StringName`, fade_time: `float` = `-1.0`) |
| 0.1.0 | `void` | [play_one_shot](#play_one_shot)(channel: `StringName`, stream: `Variant`, volume_db: `float` = `0.0`, pitch_scale: `float` = `1.0`) |
| 0.1.0 | `void` | [play_previous](#play_previous)(channel: `StringName`, fade_time: `float` = `-1.0`) |
| 0.1.0 | `Error` | [register_commands](#register_commands)(commands: `AudioCommands`) |
| 0.1.0 | `void` | [remove_channel](#remove_channel)(channel: `StringName`) |
| 0.1.0 | `void` | [resume](#resume)(channel: `StringName`) |
| 0.1.0 | `void` | [seek](#seek)(channel: `StringName`, position: `float`) |
| 0.1.0 | `void` | [set_channel_pitch_scale](#set_channel_pitch_scale)(channel: `StringName`, pitch_scale: `float`) |
| 0.1.0 | `void` | [set_channel_volume_db](#set_channel_volume_db)(channel: `StringName`, volume_db: `float`, fade_time: `float` = `0.0`) |
| 0.1.0 | `void` | [set_ducking_enabled](#set_ducking_enabled)(enabled: `bool`) |
| 0.1.0 | `void` | [set_queue_index](#set_queue_index)(channel: `StringName`, index: `int`, fade_time: `float` = `-1.0`) |
| 0.1.0 | `void` | [stop](#stop)(channel: `StringName`, fade_time: `float` = `0.0`) |
| 0.1.0 | `void` | [stop_all](#stop_all)(fade_time: `float` = `0.0`) |
| 0.1.0 | `void` | [switch_to_clip](#switch_to_clip)(channel: `StringName`, clip: `StringName`) |
| 0.1.0 | `void` | [unduck](#unduck)(channel: `StringName`, fade_time: `float` = `-1.0`) |
| 0.1.0 | `void` | [unregister_commands](#unregister_commands)(commands: `AudioCommands`) |

## Signals

### channel_finished(channel: `StringName`, index: `int`)

Emitted when the current voice of `channel` reaches the end of its stream. `index` is the queue index of the entry, or `-1` if the stream was played directly. Not emitted for voices that are stopped or faded out.

### channel_started(channel: `StringName`, index: `int`, stream_path: `String`)

Emitted when a new current voice starts on `channel`, by a call or by the queue. `index` is the queue index, or `-1` if the stream was played directly. `stream_path` is empty for streams without a path.

### command_executed(command_name: `StringName`, command: `AudioCommand`)

Emitted after `command` ran successfully through `execute()`, `execute_commands()`, `execute_named()` or `execute_group()`. `command_name` is its [`AudioCommand.command_name`](Class-AudioCommand#command_name) (empty for unnamed commands).

### ducking_changed(channel: `StringName`, ducked: `bool`)

Emitted when `channel` becomes ducked (`ducked` is `true`) or is restored (`ducked` is `false`), at the start of the duck fade.

### fade_finished(channel: `StringName`)

Emitted when a fade of `channel` ends: a fade-in, a fade-out, a cross-fade or a volume fade. Emitted at most once per frame and channel.

### queue_finished(channel: `StringName`)

Emitted when the last queue entry of `channel` ends in `AudioMixerChannel.QUEUE_MODE_STOP`.

## Enumerations

### enum FadeCurve

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `FADE_CURVE_LINEAR` | 0 | The volume changes at a constant rate. |
| 0.1.0 | `FADE_CURVE_EASE_IN` | 1 | The volume changes slowly at first and fast at the end (quadratic). |
| 0.1.0 | `FADE_CURVE_EASE_OUT` | 2 | The volume changes fast at first and slowly at the end (quadratic). |
| 0.1.0 | `FADE_CURVE_EQUAL_POWER` | 3 | Rising volumes follow a sine and falling volumes a cosine, so the summed power of a cross-fade stays constant. The default of `cross_fade()`. |

C#: `AudioMixerServer.FadeCurve`, for example `AudioMixerServer.FadeCurve.EqualPower`.

## Method Descriptions

### add_channel
`void` **add_channel**(channel: `AudioMixerChannel`)

Adds `channel` under its [`AudioMixerChannel.channel_name`](Class-AudioMixerChannel#channel_name). If a channel with that name exists, its definition is replaced; its voices keep playing with the new volume and pitch, and its queue is kept.

### apply_layout
`void` **apply_layout**(layout: `AudioMixerLayout`)

Stops and removes all channels, then adds the channels of `layout`.

### clear_queue
`void` **clear_queue**(channel: `StringName`)

Removes all queue entries of `channel` and resets the cursor to `-1`. A playing entry keeps playing until it ends.

### cross_fade
`void` **cross_fade**(channel: `StringName`, stream: `Variant`, time: `float`, curve: `FadeCurve` = `3`)

Starts `stream` (an [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) or a path) on `channel` and fades it in over `time` seconds while the current voice fades out and stops. The queue cursor does not change. With `FADE_CURVE_EQUAL_POWER`, the loudness stays about the same during the cross-fade.

### dequeue
`void` **dequeue**(channel: `StringName`, index: `int` = `-1`)

Removes the queue entry at `index` of `channel`, or the last entry if `index` is negative. If the removed entry is the current one, it keeps playing, and the cursor moves to the entry before it, so `play_next()` plays the entry that followed.

### duck
`void` **duck**(channel: `StringName`, volume_db: `float`, fade_time: `float` = `-1.0`)

Lowers `channel` by `volume_db` decibels (clamped to `-80.0` to `0.0`) over `fade_time` seconds until `unduck()` is called, for example while dialog plays as normal audio on another channel. A negative `fade_time` uses [`AudioMixerChannel.duck_fade_time`](Class-AudioMixerChannel#duck_fade_time).

A manual duck and the duck while [TTSServer](Class-TTSServer) speaks do not add up: the lower volume wins. Manual ducks do not depend on `set_ducking_enabled()`.

**GDScript**
```gdscript
AudioMixerServer.duck(&"music", -10.0)
AudioMixerServer.play(&"voice", "res://dialog/intro.ogg")
await AudioMixerServer.channel_finished
AudioMixerServer.unduck(&"music")
```

**C#**
```csharp
AudioMixerServer.Duck("music", -10.0f);
AudioMixerServer.Play("voice", "res://dialog/intro.ogg");
await ToSignal(AudioMixerServer.Singleton, AudioMixerServerInstance.SignalName.ChannelFinished);
AudioMixerServer.Unduck("music");
```

### enqueue
`void` **enqueue**(channel: `StringName`, stream: `Variant`, at: `int` = `-1`)

Adds `stream` (an [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) or a path) to the queue of `channel`, at position `at` or at the end if `at` is negative or past the end. A path is not loaded until the entry plays.

### execute
`Error` **execute**(command: `AudioCommand`)

Runs `command` on its channel and returns `OK`, then emits `command_executed`. `execute()` calls the same methods as code does (`play()`, `stop()`, `enqueue()`, `cross_fade()`, ...); see `AudioCommand.Command` for which properties each command uses.

A command that cannot run changes nothing, prints one error that names the command, and returns an error code: `ERR_INVALID_PARAMETER` (no channel, missing [`AudioCommand.stream_path`](Class-AudioCommand#stream_path) or [`AudioCommand.clip_name`](Class-AudioCommand#clip_name), pitch scale not above `0`), `ERR_DOES_NOT_EXIST` (unknown channel, nothing to play), `ERR_FILE_NOT_FOUND` (the stream file does not exist), `ERR_FILE_UNRECOGNIZED` (the file is not an [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html)), `ERR_PARAMETER_RANGE_ERROR` (no queue entry at [`AudioCommand.queue_index`](Class-AudioCommand#queue_index)) or `ERR_UNAVAILABLE` (the channel is not playing, or its stream is not an [AudioStreamInteractive](https://docs.godotengine.org/en/stable/classes/class_audiostreaminteractive.html)). Other channels are not affected.

A stream is loaded on first use through the resource cache: it stays in memory while it plays (or while an [AudioCommands](Class-AudioCommands) keeps it with [`AudioCommands.preload_streams()`](Class-AudioCommands#preload_streams)) and is freed afterwards.

### execute_commands
`Error` **execute_commands**(commands: `AudioCommands`)

Runs all commands of `commands` in order, without registering them. Every command runs even if one fails; returns the first error.

### execute_group
`Error` **execute_group**(group: `StringName`)

Runs all registered commands whose [`AudioCommand.group`](Class-AudioCommand#group) is `group`, in the order they were registered, for example all ambience commands of a forest. Every command runs even if one fails; returns the first error, or `ERR_DOES_NOT_EXIST` if no registered command has that group.


### execute_named
`Error` **execute_named**(command_name: `StringName`)

Runs the registered command named `command_name` (see `register_commands()`). Returns `ERR_DOES_NOT_EXIST` and prints an error if no command has that name.

**GDScript**
```gdscript
# A soundboard button: one TOGGLE command per button.
func _on_pad_pressed(pad_name):
	AudioMixerServer.execute_named(pad_name)
```

**C#**
```csharp
// A soundboard button: one Toggle command per button.
private void OnPadPressed(StringName padName)
{
	AudioMixerServer.ExecuteNamed(padName);
}
```

### fade_in
`void` **fade_in**(channel: `StringName`, time: `float`, curve: `FadeCurve` = `0`)

Fades the current voice of `channel` to full volume over `time` seconds. If the channel is not playing, it starts the queue entry at the cursor (or the first entry) at volume `0` and fades it in. Resumes a paused channel. Emits `fade_finished` when the fade ends.

### fade_out
`void` **fade_out**(channel: `StringName`, time: `float`, curve: `FadeCurve` = `0`)

Fades the voices of `channel` out over `time` seconds and stops them at the end. One-shots stop at once. `is_playing()` returns `false` from this call on. Emits `fade_finished` when the fade ends.

### get_active_utterance_count
`int` **get_active_utterance_count**() const

Returns the number of [TTSServer](Class-TTSServer) utterances that have started and not yet ended or been canceled. While it is greater than `0`, channels with [`AudioMixerChannel.duck_on_tts`](Class-AudioMixerChannel#duck_on_tts) are ducked.

If the operating system loses the end event of an utterance, the mixer treats all utterances as finished after [TTSServer](Class-TTSServer) has reported no speech for one second.

### get_channel
`AudioMixerChannel` **get_channel**(channel: `StringName`) const

Returns the definition of `channel`, or `null` if it does not exist.

### get_channel_names
`PackedStringArray` **get_channel_names**() const

Returns the names of all channels in the order they were added.

### get_channel_pitch_scale
`float` **get_channel_pitch_scale**(channel: `StringName`) const

Returns the current pitch scale of `channel`.

### get_channel_playback
`AudioStreamPlayback` **get_channel_playback**(channel: `StringName`) const

Returns the playback of the current voice of `channel`, or `null` if it is not playing. Use it to call methods of special playbacks, for example [AudioStreamGeneratorPlayback](https://docs.godotengine.org/en/stable/classes/class_audiostreamgeneratorplayback.html).

### get_channel_volume_db
`float` **get_channel_volume_db**(channel: `StringName`) const

Returns the current volume of `channel` in decibels, including the progress of a volume fade started with `set_channel_volume_db()`.

### get_command_names
`PackedStringArray` **get_command_names**() const

Returns the names of all registered commands, in the order they were registered. Commands without a name are registered too (for `execute_group()`) but are not listed.

### get_duck_volume_db
`float` **get_duck_volume_db**(channel: `StringName`) const

Returns the current ducking offset of `channel` in decibels: `0.0` when not ducked, the target offset when ducked, and the value in between while the duck fades.

### get_fade_gain
`float` **get_fade_gain**(channel: `StringName`) const

Returns the fade gain of the current voice of `channel`, from `0.0` (silent) to `1.0` (full volume), or `0.0` if it is not playing.

### get_playback_position
`float` **get_playback_position**(channel: `StringName`) const

Returns the position in seconds of the current voice of `channel`, or `0.0` if it is not playing.

### get_queue
`PackedStringArray` **get_queue**(channel: `StringName`) const

Returns the paths of the queue entries of `channel`. Entries added as an [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) without a path are returned as empty strings.

### get_queue_index
`int` **get_queue_index**(channel: `StringName`) const

Returns the queue cursor of `channel`: the index of the current or last played entry, or `-1` if no entry has played yet.

### get_voice_count
`int` **get_voice_count**(channel: `StringName`) const

Returns the number of voices of `channel` that are playing or fading out, one-shots included.

### has_channel
`bool` **has_channel**(channel: `StringName`) const

Returns `true` if a channel named `channel` exists.

### has_command
`bool` **has_command**(command_name: `StringName`) const

Returns `true` if a command named `command_name` is registered.

### is_ducked
`bool` **is_ducked**(channel: `StringName`) const

Returns `true` if `channel` is ducked, either by `duck()` or because [TTSServer](Class-TTSServer) speaks and [`AudioMixerChannel.duck_on_tts`](Class-AudioMixerChannel#duck_on_tts) is enabled. The volume may still be fading, see `get_duck_volume_db()`.

### is_ducking_enabled
`bool` **is_ducking_enabled**() const

Returns `true` if channels are ducked while [TTSServer](Class-TTSServer) speaks. See `set_ducking_enabled()`.

### is_fading
`bool` **is_fading**(channel: `StringName`) const

Returns `true` if a voice of `channel` or its channel volume is fading.

### is_paused
`bool` **is_paused**(channel: `StringName`) const

Returns `true` if `channel` is paused by `pause()` or, with [`AudioMixerChannel.pause_with_tree`](Class-AudioMixerChannel#pause_with_tree), by [`SceneTree.paused`](https://docs.godotengine.org/en/latest/classes/class_scenetree.html#class-scenetree-property-paused).

### is_playing
`bool` **is_playing**(channel: `StringName`) const

Returns `true` if `channel` has a current voice, also while it is paused. Voices that fade out and one-shots do not count.

### pause
`void` **pause**(channel: `StringName`)

Pauses all voices of `channel`. Fades do not progress while the channel is paused.

### play
`void` **play**(channel: `StringName`, stream: `Variant` = `null`, from_position: `float` = `0.0`)

Plays on `channel` from `from_position` seconds and stops the voices playing there. If `stream` is `null`, plays the queue entry at the cursor (or the first entry); otherwise plays `stream` (an [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) or a path) directly, without changing the queue. Resumes a paused channel. Emits `channel_started`.

### play_next
`void` **play_next**(channel: `StringName`, fade_time: `float` = `-1.0`)

Moves to the next queue entry of `channel` like `set_queue_index()`. At the last entry, it starts again at the first one in `AudioMixerChannel.QUEUE_MODE_LOOP_QUEUE`, picks a random other entry in `AudioMixerChannel.QUEUE_MODE_SHUFFLE`, and does nothing in `AudioMixerChannel.QUEUE_MODE_STOP`.

### play_one_shot
`void` **play_one_shot**(channel: `StringName`, stream: `Variant`, volume_db: `float` = `0.0`, pitch_scale: `float` = `1.0`)

Plays `stream` (an [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) or a path) once on `channel`, next to the current voice, with an extra volume and pitch. At most [`AudioMixerChannel.max_polyphony`](Class-AudioMixerChannel#max_polyphony) one-shots play at a time; the oldest one is stopped when another starts. One-shots emit no signals.

### play_previous
`void` **play_previous**(channel: `StringName`, fade_time: `float` = `-1.0`)

Moves to the previous queue entry of `channel` like `set_queue_index()`. At the first entry, it moves to the last one, except in `AudioMixerChannel.QUEUE_MODE_STOP`, where it does nothing.

### register_commands
`Error` **register_commands**(commands: `AudioCommands`)

Registers the commands of `commands`, so they can run by name with `execute_named()` and by group with `execute_group()`. The commands are kept by reference: later changes to a command take effect, but a changed [`AudioCommand.command_name`](Class-AudioCommand#command_name) needs a new registration. If a name is already registered by another command, the new command replaces it and a warning is printed (so a later set, for example a mod, can override a command on purpose).

A CSV file has no type of its own, so load it with the type hint `"AudioCommands"`:

**GDScript**
```gdscript
var board = ResourceLoader.load("user://soundboard.csv", "AudioCommands")
AudioMixerServer.register_commands(board)
```

**C#**
```csharp
var board = ResourceLoader.Load<AudioCommands>("user://soundboard.csv", "AudioCommands");
AudioMixerServer.RegisterCommands(board);
```

### remove_channel
`void` **remove_channel**(channel: `StringName`)

Stops all voices of `channel` and removes it.

### resume
`void` **resume**(channel: `StringName`)

Resumes the voices of `channel` paused by `pause()`. A channel paused by [`SceneTree.paused`](https://docs.godotengine.org/en/latest/classes/class_scenetree.html#class-scenetree-property-paused) stays paused until the tree resumes.

### seek
`void` **seek**(channel: `StringName`, position: `float`)

Restarts the current voice of `channel` at `position` seconds, like `AudioStreamPlayer.seek()`.

### set_channel_pitch_scale
`void` **set_channel_pitch_scale**(channel: `StringName`, pitch_scale: `float`)

Sets the pitch scale of `channel` and all its voices. Must be greater than `0.0`.

### set_channel_volume_db
`void` **set_channel_volume_db**(channel: `StringName`, volume_db: `float`, fade_time: `float` = `0.0`)

Sets the volume of `channel` in decibels, at once or, if `fade_time` is greater than `0.0`, linearly in decibels over `fade_time` seconds. Emits `fade_finished` when a fade ends. The volume of the bus is not changed.

### set_ducking_enabled
`void` **set_ducking_enabled**(enabled: `bool`)

Enables or disables ducking while [TTSServer](Class-TTSServer) speaks for all channels (enabled by default), for example from an accessibility option. Disabling it restores the ducked channels with their [`AudioMixerChannel.duck_fade_time`](Class-AudioMixerChannel#duck_fade_time). Utterances are still counted, so enabling it again during speech ducks at once. Manual ducks from `duck()` are not affected.

### set_queue_index
`void` **set_queue_index**(channel: `StringName`, index: `int`, fade_time: `float` = `-1.0`)

Moves the queue cursor of `channel` to `index`. If the channel is playing, it cross-fades (with `FADE_CURVE_EQUAL_POWER`) to that entry over `fade_time` seconds; a negative `fade_time` uses [`AudioMixerChannel.default_fade_time`](Class-AudioMixerChannel#default_fade_time), `0.0` switches at once. If the channel is not playing, only the cursor moves and `play()` starts there.

### stop
`void` **stop**(channel: `StringName`, fade_time: `float` = `0.0`)

Stops the voices of `channel`, at once or with a linear fade-out of `fade_time` seconds. One-shots stop at once. The queue and its cursor are kept.

### stop_all
`void` **stop_all**(fade_time: `float` = `0.0`)

Calls `stop()` on all channels.

### switch_to_clip
`void` **switch_to_clip**(channel: `StringName`, clip: `StringName`)

Switches the current voice of `channel` to the clip named `clip`, if the voice plays an [AudioStreamInteractive](https://docs.godotengine.org/en/stable/classes/class_audiostreaminteractive.html) (module `interactive_music`). Prints an error for other streams.

### unduck
`void` **unduck**(channel: `StringName`, fade_time: `float` = `-1.0`)

Ends a manual duck of `channel` started with `duck()` and restores its volume over `fade_time` seconds. A negative `fade_time` uses [`AudioMixerChannel.duck_fade_time`](Class-AudioMixerChannel#duck_fade_time). If [TTSServer](Class-TTSServer) still speaks and the channel ducks for speech, it stays ducked by [`AudioMixerChannel.duck_volume_db`](Class-AudioMixerChannel#duck_volume_db).

A voice that was faded out with `fade_out()` while ducked stays silent: ducking only offsets the volume and never restarts or raises a fade.

### unregister_commands
`void` **unregister_commands**(commands: `AudioCommands`)

Removes the commands of `commands` from the registered commands. A name that another set of commands registered later stays registered; a name that this set had replaced is not restored.

## Example

**GDScript**
```gdscript
func _ready():
	var music = AudioMixerChannel.new()
	music.channel_name = &"music"
	music.bus = &"Music"
	music.default_fade_time = 2.0
	music.queue_mode = AudioMixerChannel.QUEUE_MODE_LOOP_QUEUE
	AudioMixerServer.add_channel(music)

	AudioMixerServer.channel_started.connect(_on_channel_started)
	AudioMixerServer.enqueue(&"music", "res://music/title.ogg")
	AudioMixerServer.enqueue(&"music", "res://music/level_1.ogg")
	AudioMixerServer.play(&"music")

func _on_level_started():
	AudioMixerServer.play_next(&"music") # Cross-fades for 2 seconds.

func _on_channel_started(channel, index, stream_path):
	print("%s plays entry %d: %s" % [channel, index, stream_path])
```

**C#**
```csharp
public override void _Ready()
{
	var music = new AudioMixerChannel();
	music.ChannelName = "music";
	music.Bus = "Music";
	music.DefaultFadeTime = 2.0f;
	music.QueueMode = AudioMixerChannel.QueueModeEnum.LoopQueue;
	AudioMixerServer.AddChannel(music);

	AudioMixerServer.Singleton.ChannelStarted += OnChannelStarted;
	AudioMixerServer.Enqueue("music", "res://music/title.ogg");
	AudioMixerServer.Enqueue("music", "res://music/level_1.ogg");
	AudioMixerServer.Play("music");
}

private void OnLevelStarted()
{
	AudioMixerServer.PlayNext("music"); // Cross-fades for 2 seconds.
}

private void OnChannelStarted(StringName channel, long index, string streamPath)
{
	GD.Print($"{channel} plays entry {index}: {streamPath}");
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_mixer_channel.hpp>
#include <godot_cpp/classes/audio_mixer_server.hpp>

Ref<AudioMixerChannel> music;
music.instantiate();
music->set_channel_name("music");
music->set_bus("Music");
music->set_default_fade_time(2.0f);
music->set_queue_mode(AudioMixerChannel::QUEUE_MODE_LOOP_QUEUE);

AudioMixerServer *mixer = AudioMixerServer::get_singleton();
mixer->add_channel(music);
mixer->enqueue("music", "res://music/title.ogg");
mixer->enqueue("music", "res://music/level_1.ogg");
mixer->play("music");
mixer->play_next("music"); // Cross-fades for 2 seconds.
```

## Guides

- [Guide: Audio-Mixer](Audio-Mixer)
- [Guide: Audio-Commands](Audio-Commands)
- [Audio player and playlist](Audio-Player-Fades-And-Playlists)

## Planned Changes

### Version 0.4.0

Features: [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Feature #1589

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589)

`execute()` runs the two new values of [AudioCommand](Class-AudioCommand#commands-on-players-and-speakers) on a channel: "Restart Track" plays the current queue entry from its start, "Finish Track" goes to the next entry as at the end of the current one, with `loop_mode` and `fade_time` as for "Play Next". No new member.

- **Use Transition:** the third new value is an error on a channel. `execute()` changes nothing, returns `ERR_UNAVAILABLE` and prints `'Use Transition' works on a player and on AudioStreamPlayerServer, not on a channel.` It runs with [`execute()`](Class-AudioStreamPlayer#execute) of a player and with [`AudioStreamPlayerServer.execute()`](Class-AudioStreamPlayerServer#execute).
