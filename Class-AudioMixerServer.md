# AudioMixerServer

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Server for global audio channels with queues, fades and cross-fades.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [channel_finished(channel: `StringName`, index: `int`)](#channel_finishedchannel-stringname-index-int)<br>
&emsp;5.2\. [channel_started(channel: `StringName`, index: `int`, stream_path: `String`)](#channel_startedchannel-stringname-index-int-stream_path-string)<br>
&emsp;5.3\. [fade_finished(channel: `StringName`)](#fade_finishedchannel-stringname)<br>
&emsp;5.4\. [queue_finished(channel: `StringName`)](#queue_finishedchannel-stringname)<br>
6\. [Enumerations](#enumerations)<br>
&emsp;6.1\. [enum FadeCurve](#enum-fadecurve)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [add_channel](#add_channel)<br>
&emsp;7.2\. [change_index](#change_index)<br>
&emsp;7.3\. [clear_queue](#clear_queue)<br>
&emsp;7.4\. [cross_fade](#cross_fade)<br>
&emsp;7.5\. [dequeue](#dequeue)<br>
&emsp;7.6\. [enqueue](#enqueue)<br>
&emsp;7.7\. [fade_in](#fade_in)<br>
&emsp;7.8\. [fade_out](#fade_out)<br>
&emsp;7.9\. [get_channel](#get_channel)<br>
&emsp;7.10\. [get_channel_names](#get_channel_names)<br>
&emsp;7.11\. [get_channel_pitch_scale](#get_channel_pitch_scale)<br>
&emsp;7.12\. [get_channel_playback](#get_channel_playback)<br>
&emsp;7.13\. [get_channel_volume_db](#get_channel_volume_db)<br>
&emsp;7.14\. [get_fade_gain](#get_fade_gain)<br>
&emsp;7.15\. [get_index](#get_index)<br>
&emsp;7.16\. [get_playback_position](#get_playback_position)<br>
&emsp;7.17\. [get_queue](#get_queue)<br>
&emsp;7.18\. [get_voice_count](#get_voice_count)<br>
&emsp;7.19\. [has_channel](#has_channel)<br>
&emsp;7.20\. [is_fading](#is_fading)<br>
&emsp;7.21\. [is_paused](#is_paused)<br>
&emsp;7.22\. [is_playing](#is_playing)<br>
&emsp;7.23\. [load_layout](#load_layout)<br>
&emsp;7.24\. [next](#next)<br>
&emsp;7.25\. [pause](#pause)<br>
&emsp;7.26\. [play](#play)<br>
&emsp;7.27\. [play_one_shot](#play_one_shot)<br>
&emsp;7.28\. [previous](#previous)<br>
&emsp;7.29\. [remove_channel](#remove_channel)<br>
&emsp;7.30\. [resume](#resume)<br>
&emsp;7.31\. [seek](#seek)<br>
&emsp;7.32\. [set_channel_pitch_scale](#set_channel_pitch_scale)<br>
&emsp;7.33\. [set_channel_volume_db](#set_channel_volume_db)<br>
&emsp;7.34\. [stop](#stop)<br>
&emsp;7.35\. [stop_all](#stop_all)<br>
&emsp;7.36\. [switch_clip](#switch_clip)
<!-- /toc -->

## Description

`AudioMixerServer` plays audio on named channels (for example `music`, `ambience`, `voice` and `sfx`) without nodes, so music keeps playing across `SceneTree.change_scene_to_file()` and the pause menu. Each channel is defined by an [AudioMixerChannel](Class-AudioMixerChannel), plays on an existing audio bus, has a queue of streams with a cursor, and supports fades, cross-fades and overlapping one-shots.

Channels come from the [AudioMixerLayout](Class-AudioMixerLayout) set in the project setting `audio/mixer/default_layout` (loaded on first use), from `load_layout()` or from `add_channel()`.

Streams can be given as an [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) or as a path. Queue entries given as a path are loaded when they start and released when they no longer play, so only the current entry (and, with `AudioMixerChannel.preload_next`, the next one) is kept in memory.

The volume of a voice is its fade gain (see `get_fade_gain()`) times the channel volume (see `set_channel_volume_db()`) times the volume of its bus. The mixer never changes buses or bus volumes.

The singleton is `AudioMixerServer` in GDScript, the static class `AudioMixerServer` in C# (instance type `AudioMixerServerInstance`; `AudioMixerServer.Singleton` gives the instance) and `AudioMixerServer::get_singleton()` in GDExtension. Use `StringName` literals (`&"music"`) for channel names in GDScript.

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
	AudioMixerServer.next(&"music") # Cross-fades for 2 seconds.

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

    AudioMixerServer.ChannelStarted += OnChannelStarted;
    AudioMixerServer.Enqueue("music", "res://music/title.ogg");
    AudioMixerServer.Enqueue("music", "res://music/level_1.ogg");
    AudioMixerServer.Play("music");
}

private void OnLevelStarted()
{
    AudioMixerServer.Next("music"); // Cross-fades for 2 seconds.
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
mixer->next("music"); // Cross-fades for 2 seconds.
```

**Note:** All methods must be called on the main thread, like the playback API of `AudioServer` that the mixer uses. Signals are emitted on the main thread.

**Note:** The mixer updates fades, detects the end of streams and advances queues once per frame, when the `AudioServer` updates on the main thread (also while the `SceneTree` is paused). The next queue entry therefore starts up to one frame after the previous one ended. For gapless sequences, put an `AudioStreamPlaylist` into one queue entry.

**Note:** On the Web, streams play as samples by default (project setting `audio/general/default_playback_type.web`). Fades work for samples too; browsers start audio only after the first user input.

## Tutorials

- [Guide: 74-feature-audio-mixer-server](74-feature-audio-mixer-server)

## Properties

None.

## Methods

| Return | Signature |
|---|---|
| `void` | [add_channel](#add_channel)(channel: `AudioMixerChannel`) |
| `void` | [change_index](#change_index)(channel: `StringName`, index: `int`, fade_time: `float` = `-1.0`) |
| `void` | [clear_queue](#clear_queue)(channel: `StringName`) |
| `void` | [cross_fade](#cross_fade)(channel: `StringName`, stream: `Variant`, time: `float`, curve: `FadeCurve` = `3`) |
| `void` | [dequeue](#dequeue)(channel: `StringName`, index: `int` = `-1`) |
| `void` | [enqueue](#enqueue)(channel: `StringName`, stream: `Variant`, at: `int` = `-1`) |
| `void` | [fade_in](#fade_in)(channel: `StringName`, time: `float`, curve: `FadeCurve` = `0`) |
| `void` | [fade_out](#fade_out)(channel: `StringName`, time: `float`, curve: `FadeCurve` = `0`) |
| `AudioMixerChannel` | [get_channel](#get_channel)(channel: `StringName`) const |
| `PackedStringArray` | [get_channel_names](#get_channel_names)() const |
| `float` | [get_channel_pitch_scale](#get_channel_pitch_scale)(channel: `StringName`) const |
| `AudioStreamPlayback` | [get_channel_playback](#get_channel_playback)(channel: `StringName`) const |
| `float` | [get_channel_volume_db](#get_channel_volume_db)(channel: `StringName`) const |
| `float` | [get_fade_gain](#get_fade_gain)(channel: `StringName`) const |
| `int` | [get_index](#get_index)(channel: `StringName`) const |
| `float` | [get_playback_position](#get_playback_position)(channel: `StringName`) const |
| `PackedStringArray` | [get_queue](#get_queue)(channel: `StringName`) const |
| `int` | [get_voice_count](#get_voice_count)(channel: `StringName`) const |
| `bool` | [has_channel](#has_channel)(channel: `StringName`) const |
| `bool` | [is_fading](#is_fading)(channel: `StringName`) const |
| `bool` | [is_paused](#is_paused)(channel: `StringName`) const |
| `bool` | [is_playing](#is_playing)(channel: `StringName`) const |
| `void` | [load_layout](#load_layout)(layout: `AudioMixerLayout`) |
| `void` | [next](#next)(channel: `StringName`, fade_time: `float` = `-1.0`) |
| `void` | [pause](#pause)(channel: `StringName`) |
| `void` | [play](#play)(channel: `StringName`, stream: `Variant` = `null`, from_position: `float` = `0.0`) |
| `void` | [play_one_shot](#play_one_shot)(channel: `StringName`, stream: `Variant`, volume_db: `float` = `0.0`, pitch_scale: `float` = `1.0`) |
| `void` | [previous](#previous)(channel: `StringName`, fade_time: `float` = `-1.0`) |
| `void` | [remove_channel](#remove_channel)(channel: `StringName`) |
| `void` | [resume](#resume)(channel: `StringName`) |
| `void` | [seek](#seek)(channel: `StringName`, position: `float`) |
| `void` | [set_channel_pitch_scale](#set_channel_pitch_scale)(channel: `StringName`, pitch_scale: `float`) |
| `void` | [set_channel_volume_db](#set_channel_volume_db)(channel: `StringName`, volume_db: `float`, fade_time: `float` = `0.0`) |
| `void` | [stop](#stop)(channel: `StringName`, fade_time: `float` = `0.0`) |
| `void` | [stop_all](#stop_all)(fade_time: `float` = `0.0`) |
| `void` | [switch_clip](#switch_clip)(channel: `StringName`, clip: `StringName`) |

## Signals

### channel_finished(channel: `StringName`, index: `int`)

Emitted when the current voice of `channel` reaches the end of its stream. `index` is the queue index of the entry, or `-1` if the stream was played directly. Not emitted for voices that are stopped or faded out.

### channel_started(channel: `StringName`, index: `int`, stream_path: `String`)

Emitted when a new current voice starts on `channel`, by a call or by the queue. `index` is the queue index, or `-1` if the stream was played directly. `stream_path` is empty for streams without a path.

### fade_finished(channel: `StringName`)

Emitted when a fade of `channel` ends: a fade-in, a fade-out, a cross-fade or a volume fade. Emitted at most once per frame and channel.

### queue_finished(channel: `StringName`)

Emitted when the last queue entry of `channel` ends in `AudioMixerChannel.QUEUE_MODE_STOP`.

## Enumerations

### enum FadeCurve

C#: `AudioMixerServer.FadeCurve`, for example `AudioMixerServer.FadeCurve.EqualPower`.

| Constant | Value | Description |
|---|---|---|
| `FADE_CURVE_LINEAR` | 0 | The volume changes at a constant rate. |
| `FADE_CURVE_EASE_IN` | 1 | The volume changes slowly at first and fast at the end (quadratic). |
| `FADE_CURVE_EASE_OUT` | 2 | The volume changes fast at first and slowly at the end (quadratic). |
| `FADE_CURVE_EQUAL_POWER` | 3 | Rising volumes follow a sine and falling volumes a cosine, so the summed power of a cross-fade stays constant. The default of `cross_fade()`. |

## Method Descriptions

### add_channel
`void` **add_channel**(channel: `AudioMixerChannel`)

Adds `channel` under its `AudioMixerChannel.channel_name`. If a channel with that name exists, its definition is replaced; its voices keep playing with the new volume and pitch, and its queue is kept.

### change_index
`void` **change_index**(channel: `StringName`, index: `int`, fade_time: `float` = `-1.0`)

Moves the queue cursor of `channel` to `index`. If the channel is playing, it cross-fades (with `FADE_CURVE_EQUAL_POWER`) to that entry over `fade_time` seconds; a negative `fade_time` uses `AudioMixerChannel.default_fade_time`, `0.0` switches at once. If the channel is not playing, only the cursor moves and `play()` starts there.

### clear_queue
`void` **clear_queue**(channel: `StringName`)

Removes all queue entries of `channel` and resets the cursor to `-1`. A playing entry keeps playing until it ends.

### cross_fade
`void` **cross_fade**(channel: `StringName`, stream: `Variant`, time: `float`, curve: `FadeCurve` = `3`)

Starts `stream` (an `AudioStream` or a path) on `channel` and fades it in over `time` seconds while the current voice fades out and stops. The queue cursor does not change. With `FADE_CURVE_EQUAL_POWER`, the loudness stays about the same during the cross-fade.

### dequeue
`void` **dequeue**(channel: `StringName`, index: `int` = `-1`)

Removes the queue entry at `index` of `channel`, or the last entry if `index` is negative. If the removed entry is the current one, it keeps playing, and the cursor moves to the entry before it, so `next()` plays the entry that followed.

### enqueue
`void` **enqueue**(channel: `StringName`, stream: `Variant`, at: `int` = `-1`)

Adds `stream` (an `AudioStream` or a path) to the queue of `channel`, at position `at` or at the end if `at` is negative or past the end. A path is not loaded until the entry plays.

### fade_in
`void` **fade_in**(channel: `StringName`, time: `float`, curve: `FadeCurve` = `0`)

Fades the current voice of `channel` to full volume over `time` seconds. If the channel is not playing, it starts the queue entry at the cursor (or the first entry) at volume `0` and fades it in. Resumes a paused channel. Emits `fade_finished` when the fade ends.

### fade_out
`void` **fade_out**(channel: `StringName`, time: `float`, curve: `FadeCurve` = `0`)

Fades the voices of `channel` out over `time` seconds and stops them at the end. One-shots stop at once. `is_playing()` returns `false` from this call on. Emits `fade_finished` when the fade ends.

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

### get_fade_gain
`float` **get_fade_gain**(channel: `StringName`) const

Returns the fade gain of the current voice of `channel`, from `0.0` (silent) to `1.0` (full volume), or `0.0` if it is not playing.

### get_index
`int` **get_index**(channel: `StringName`) const

Returns the queue cursor of `channel`: the index of the current or last played entry, or `-1` if no entry has played yet.

### get_playback_position
`float` **get_playback_position**(channel: `StringName`) const

Returns the position in seconds of the current voice of `channel`, or `0.0` if it is not playing.

### get_queue
`PackedStringArray` **get_queue**(channel: `StringName`) const

Returns the paths of the queue entries of `channel`. Entries added as an `AudioStream` without a path are returned as empty strings.

### get_voice_count
`int` **get_voice_count**(channel: `StringName`) const

Returns the number of voices of `channel` that are playing or fading out, one-shots included.

### has_channel
`bool` **has_channel**(channel: `StringName`) const

Returns `true` if a channel named `channel` exists.

### is_fading
`bool` **is_fading**(channel: `StringName`) const

Returns `true` if a voice of `channel` or its channel volume is fading.

### is_paused
`bool` **is_paused**(channel: `StringName`) const

Returns `true` if `channel` is paused by `pause()` or, with `AudioMixerChannel.pause_with_tree`, by `SceneTree.paused`.

### is_playing
`bool` **is_playing**(channel: `StringName`) const

Returns `true` if `channel` has a current voice, also while it is paused. Voices that fade out and one-shots do not count.

### load_layout
`void` **load_layout**(layout: `AudioMixerLayout`)

Stops and removes all channels, then adds the channels of `layout`.

### next
`void` **next**(channel: `StringName`, fade_time: `float` = `-1.0`)

Moves to the next queue entry of `channel` like `change_index()`. At the last entry, it starts again at the first one in `QUEUE_MODE_LOOP_QUEUE`, picks a random other entry in `QUEUE_MODE_SHUFFLE`, and does nothing in `QUEUE_MODE_STOP`.

### pause
`void` **pause**(channel: `StringName`)

Pauses all voices of `channel`. Fades do not progress while the channel is paused.

### play
`void` **play**(channel: `StringName`, stream: `Variant` = `null`, from_position: `float` = `0.0`)

Plays on `channel` from `from_position` seconds and stops the voices playing there. If `stream` is `null`, plays the queue entry at the cursor (or the first entry); otherwise plays `stream` (an `AudioStream` or a path) directly, without changing the queue. Resumes a paused channel. Emits `channel_started`.

### play_one_shot
`void` **play_one_shot**(channel: `StringName`, stream: `Variant`, volume_db: `float` = `0.0`, pitch_scale: `float` = `1.0`)

Plays `stream` (an `AudioStream` or a path) once on `channel`, next to the current voice, with an extra volume and pitch. At most `AudioMixerChannel.polyphony` one-shots play at a time; the oldest one is stopped when another starts. One-shots emit no signals.

### previous
`void` **previous**(channel: `StringName`, fade_time: `float` = `-1.0`)

Moves to the previous queue entry of `channel` like `change_index()`. At the first entry, it moves to the last one, except in `QUEUE_MODE_STOP`, where it does nothing.

### remove_channel
`void` **remove_channel**(channel: `StringName`)

Stops all voices of `channel` and removes it.

### resume
`void` **resume**(channel: `StringName`)

Resumes the voices of `channel` paused by `pause()`. A channel paused by `SceneTree.paused` stays paused until the tree resumes.

### seek
`void` **seek**(channel: `StringName`, position: `float`)

Restarts the current voice of `channel` at `position` seconds, like [AudioStreamPlayer.seek()](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html#class-audiostreamplayer-method-seek).

### set_channel_pitch_scale
`void` **set_channel_pitch_scale**(channel: `StringName`, pitch_scale: `float`)

Sets the pitch scale of `channel` and all its voices. Must be greater than `0.0`.

### set_channel_volume_db
`void` **set_channel_volume_db**(channel: `StringName`, volume_db: `float`, fade_time: `float` = `0.0`)

Sets the volume of `channel` in decibels, at once or, if `fade_time` is greater than `0.0`, linearly in decibels over `fade_time` seconds. Emits `fade_finished` when a fade ends. The volume of the bus is not changed.

### stop
`void` **stop**(channel: `StringName`, fade_time: `float` = `0.0`)

Stops the voices of `channel`, at once or with a linear fade-out of `fade_time` seconds. One-shots stop at once. The queue and its cursor are kept.

### stop_all
`void` **stop_all**(fade_time: `float` = `0.0`)

Calls `stop()` on all channels.

### switch_clip
`void` **switch_clip**(channel: `StringName`, clip: `StringName`)

Switches the current voice of `channel` to the clip named `clip`, if the voice plays an [AudioStreamInteractive](https://docs.godotengine.org/en/stable/classes/class_audiostreaminteractive.html) (module `interactive_music`). Prints an error for other streams.
