# AudioMixerChannel

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#74](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/74)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The definition of one [AudioMixerServer](Class-AudioMixerServer) channel.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum QueueMode](#enum-queuemode)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [bus](#bus)<br>
&emsp;4.2\. [channel_name](#channel_name)<br>
&emsp;4.3\. [default_fade_time](#default_fade_time)<br>
&emsp;4.4\. [duck_fade_time](#duck_fade_time)<br>
&emsp;4.5\. [duck_on_tts](#duck_on_tts)<br>
&emsp;4.6\. [duck_volume_db](#duck_volume_db)<br>
&emsp;4.7\. [loop_current_entry](#loop_current_entry)<br>
&emsp;4.8\. [max_polyphony](#max_polyphony)<br>
&emsp;4.9\. [pause_with_tree](#pause_with_tree)<br>
&emsp;4.10\. [pitch_scale](#pitch_scale)<br>
&emsp;4.11\. [preload_next](#preload_next)<br>
&emsp;4.12\. [queue_mode](#queue_mode)<br>
&emsp;4.13\. [stop_on_scene_change](#stop_on_scene_change)<br>
&emsp;4.14\. [volume_db](#volume_db)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

An `AudioMixerChannel` defines one named channel of the [AudioMixerServer](Class-AudioMixerServer), for example `music`, `ambience` or `voice`: the audio bus it plays on, its volume and pitch, how many one-shots may overlap, and what happens at the end of its queue.

Channels are usually collected in an [AudioMixerLayout](Class-AudioMixerLayout) that is loaded at startup (project setting `audio/mixer/default_layout`), but they can also be added from code with [`AudioMixerServer.add_channel()`](Class-AudioMixerServer#add_channel).

The channel plays on an existing bus of the [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html). The mixer never creates, removes or changes buses; the bus volume (for example a player's music volume) multiplies with the channel volume.

**Note:** Changing a property of a channel that is already added to the [AudioMixerServer](Class-AudioMixerServer) does not change running voices. Call [`AudioMixerServer.add_channel()`](Class-AudioMixerServer#add_channel) again with the changed channel to apply it.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `StringName` | [bus](#bus) | `&"Master"` |
| 0.1.0 | `StringName` | [channel_name](#channel_name) | `&""` |
| 0.1.0 | `float` | [default_fade_time](#default_fade_time) | `0.0` |
| 0.1.0 | `float` | [duck_fade_time](#duck_fade_time) | `0.25` |
| 0.1.0 | `bool` | [duck_on_tts](#duck_on_tts) | `false` |
| 0.1.0 | `float` | [duck_volume_db](#duck_volume_db) | `-12.0` |
| 0.1.0 | `bool` | [loop_current_entry](#loop_current_entry) | `false` |
| 0.1.0 | `int` | [max_polyphony](#max_polyphony) | `1` |
| 0.1.0 | `bool` | [pause_with_tree](#pause_with_tree) | `false` |
| 0.1.0 | `float` | [pitch_scale](#pitch_scale) | `1.0` |
| 0.1.0 | `bool` | [preload_next](#preload_next) | `false` |
| 0.1.0 | `QueueMode` | [queue_mode](#queue_mode) | `0` |
| 0.1.0 | `bool` | [stop_on_scene_change](#stop_on_scene_change) | `false` |
| 0.1.0 | `float` | [volume_db](#volume_db) | `0.0` |

## Enumerations

### enum QueueMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `QUEUE_MODE_STOP` | 0 | After an entry ends, the next entry plays. After the last entry, the channel stops and [`AudioMixerServer.queue_finished`](Class-AudioMixerServer#queue_finishedchannel-stringname) is emitted. |
| 0.1.0 | `QUEUE_MODE_LOOP_QUEUE` | 1 | After an entry ends, the next entry plays. After the last entry, the queue starts again at the first entry. |
| 0.1.0 | `QUEUE_MODE_SHUFFLE` | 2 | After an entry ends, a random other entry plays. The queue never finishes. |

## Property Descriptions

### bus
`StringName` **bus** = `&"Master"`
- `void set_bus(value: StringName)`
- `StringName get_bus()`

The audio bus the channel plays on. If the bus does not exist when a voice starts, the voice plays on `Master` and a warning is printed once.

### channel_name
`StringName` **channel_name** = `&""`
- `void set_channel_name(value: StringName)`
- `StringName get_channel_name()`

The name of the channel, used as key in all [AudioMixerServer](Class-AudioMixerServer) methods. It must not be empty.

### default_fade_time
`float` **default_fade_time** = `0.0`
- `void set_default_fade_time(value: float)`
- `float get_default_fade_time()`

The cross-fade time in seconds used by [`AudioMixerServer.play_next()`](Class-AudioMixerServer#play_next), [`AudioMixerServer.play_previous()`](Class-AudioMixerServer#play_previous) and [`AudioMixerServer.set_queue_index()`](Class-AudioMixerServer#set_queue_index) when their `fade_time` is negative, and by `stop_on_scene_change`. `0.0` switches at once.

### duck_fade_time
`float` **duck_fade_time** = `0.25`
- `void set_duck_fade_time(value: float)`
- `float get_duck_fade_time()`

The time in seconds the channel takes to fade down when ducking starts and back up when it ends. Used for ducking while [TTSServer](Class-TTSServer) speaks, and by [`AudioMixerServer.duck()`](Class-AudioMixerServer#duck) and [`AudioMixerServer.unduck()`](Class-AudioMixerServer#unduck) when their `fade_time` is negative. `0.0` changes the volume at once.

### duck_on_tts
`bool` **duck_on_tts** = `false`
- `void set_duck_on_tts(value: bool)`
- `bool is_duck_on_tts()`

If `true`, the channel is lowered by `duck_volume_db` while [TTSServer](Class-TTSServer) speaks (from the first [`TTSServer.utterance_started`](Class-TTSServer#utterance_startedid-int) until the last active utterance has ended or was canceled), so spoken text stays understandable over music. See [`AudioMixerServer.set_ducking_enabled()`](Class-AudioMixerServer#set_ducking_enabled).

Changes take effect on the next frame, also for a channel that is already added to the [AudioMixerServer](Class-AudioMixerServer).

### duck_volume_db
`float` **duck_volume_db** = `-12.0`
- `void set_duck_volume_db(value: float)`
- `float get_duck_volume_db()`

The volume offset in decibels applied while the channel is ducked for speech, between `-80.0` and `0.0`. It is added to the channel volume, so it multiplies with volume fades and voice fades.

### loop_current_entry
`bool` **loop_current_entry** = `false`
- `void set_loop_current_entry(value: bool)`
- `bool is_loop_current_entry()`

If `true`, the current entry starts again when it ends instead of advancing the queue. The restart happens in the next frame; for a seamless loop, use the loop setting of the stream itself (for example [`AudioStreamWAV.loop_mode`](https://docs.godotengine.org/en/latest/classes/class_audiostreamwav.html#class-audiostreamwav-property-loop-mode)).

### max_polyphony
`int` **max_polyphony** = `1`
- `void set_max_polyphony(value: int)`
- `int get_max_polyphony()`

The maximum number of one-shots started with [`AudioMixerServer.play_one_shot()`](Class-AudioMixerServer#play_one_shot) that play at the same time on this channel. When another one starts, the oldest one is stopped. Ranges from `1` to `128`.

### pause_with_tree
`bool` **pause_with_tree** = `false`
- `void set_pause_with_tree(value: bool)`
- `bool is_pause_with_tree()`

If `true`, the channel pauses while `SceneTree.paused` is `true` and resumes with the tree. If `false`, the channel keeps playing, for example music in a pause menu. Has no effect when the main loop is not a [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html).

### pitch_scale
`float` **pitch_scale** = `1.0`
- `void set_pitch_scale(value: float)`
- `float get_pitch_scale()`

The pitch and tempo of the channel, as in `AudioStreamPlayer.pitch_scale`. Must be greater than `0.0`.

### preload_next
`bool` **preload_next** = `false`
- `void set_preload_next(value: bool)`
- `bool is_preload_next()`

If `true`, the next queue entry given as a path is loaded in the background (with [`ResourceLoader.load_threaded_request()`](Class-ResourceLoader#load_threaded_request)) while the current entry plays, so switching does not block. Not used in `QUEUE_MODE_SHUFFLE`. In exports without threads (the default Web export), the load still runs on the main thread, only earlier.

### queue_mode
`QueueMode` **queue_mode** = `0`
- `void set_queue_mode(value: QueueMode)`
- `QueueMode get_queue_mode()`

What happens when an entry of the queue ends. See `QueueMode`.

### stop_on_scene_change
`bool` **stop_on_scene_change** = `false`
- `void set_stop_on_scene_change(value: bool)`
- `bool is_stop_on_scene_change()`

If `true`, voices that were started in another scene than the current one are stopped (with a fade of `default_fade_time`) after `SceneTree.change_scene_to_file()` or `SceneTree.change_scene_to_packed()`. If `false`, the channel keeps playing across scene changes. Has no effect when the main loop is not a [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html).

### volume_db
`float` **volume_db** = `0.0`
- `void set_volume_db(value: float)`
- `float get_volume_db()`

The initial volume of the channel in decibels. Change the volume at runtime with [`AudioMixerServer.set_channel_volume_db()`](Class-AudioMixerServer#set_channel_volume_db).

## Example

**GDScript**
```gdscript
var ambience = AudioMixerChannel.new()
ambience.channel_name = &"ambience"
ambience.bus = &"Ambience"
ambience.volume_db = -6.0
ambience.queue_mode = AudioMixerChannel.QUEUE_MODE_SHUFFLE
ambience.default_fade_time = 3.0
ResourceSaver.save(ambience, "user://ambience.tres")

AudioMixerServer.add_channel(ambience)
```

**C#**
```csharp
var ambience = new AudioMixerChannel
{
    ChannelName = "ambience",
    Bus = "Ambience",
    VolumeDb = -6.0f,
    QueueMode = AudioMixerChannel.QueueModeEnum.Shuffle,
    DefaultFadeTime = 3.0f,
};
ResourceSaver.Save(ambience, "user://ambience.tres");

AudioMixerServer.AddChannel(ambience);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_mixer_channel.hpp>
#include <godot_cpp/classes/audio_mixer_server.hpp>
#include <godot_cpp/classes/resource_saver.hpp>

Ref<AudioMixerChannel> ambience;
ambience.instantiate();
ambience->set_channel_name("ambience");
ambience->set_bus("Ambience");
ambience->set_volume_db(-6.0f);
ambience->set_queue_mode(AudioMixerChannel::QUEUE_MODE_SHUFFLE);
ambience->set_default_fade_time(3.0f);
ResourceSaver::get_singleton()->save(ambience, "user://ambience.tres");

AudioMixerServer::get_singleton()->add_channel(ambience);
```

## Guides

- [Guide: Audio-Mixer](Audio-Mixer)
