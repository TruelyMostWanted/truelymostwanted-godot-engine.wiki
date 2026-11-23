# Global audio channels with AudioMixerServer

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Defining channels](#defining-channels)<br>
5\. [Playing and stopping](#playing-and-stopping)<br>
6\. [The queue](#the-queue)<br>
7\. [Fades and cross-fades](#fades-and-cross-fades)<br>
8\. [One-shots and polyphony](#one-shots-and-polyphony)<br>
9\. [Pause and scene changes](#pause-and-scene-changes)<br>
10\. [Reacting to signals](#reacting-to-signals)<br>
11\. [Threading](#threading)<br>
12\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

In Godot, sound plays from `AudioStreamPlayer` nodes. A node dies with its scene, so music stops (or restarts) at every scene change. Most projects solve this with an autoload music manager, and every project writes its own: a player node, a queue, fades, a pause rule.

`AudioMixerServer` is a singleton that does this without nodes. It uses the node-free playback API of `AudioServer`, so a channel is not tied to any scene. A channel is defined by an `AudioMixerChannel` resource and plays on an existing audio bus.

- **Named channels**: `music`, `ambience`, `voice`, `sfx` or your own, defined in the Inspector or in code.
- **Queue with cursor**: enqueue paths or streams, move with `next()`, `previous()` and `change_index()`, with queue modes stop, loop and shuffle.
- **Fades and cross-fades**: fade in, fade out, cross-fade, channel volume fades, four curves.
- **One-shots**: overlapping sounds on a channel, limited by polyphony.
- **Pause and scene rules**: pause with the tree or keep playing, stop on scene change or survive it.
- **Low memory**: queue entries given as paths are loaded when they start and released afterwards.
- **Signals**: `channel_started`, `channel_finished`, `queue_finished`, `fade_finished`, always on the main thread.

## References

- [Class-AudioMixerServer](Class-AudioMixerServer)
- [Class-AudioMixerChannel](Class-AudioMixerChannel)
- [Class-AudioMixerLayout](Class-AudioMixerLayout)
- Issue: [#74](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/74), concept [#13](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/13)
- Checks: [`74-feature-audio-mixer-server/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/74-feature-audio-mixer-server) in godot-custom-build-project

## What is not covered

- **Data-driven commands**: `AudioCommand` and `AudioCommandList` come in [#75](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/75).
- **Ducking for speech**: lowering channels while `TtsServer` speaks is [#76](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/76).
- **Buses**: the mixer never creates buses and never changes bus volumes. Bus volumes and player audio settings are [#16](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/16).
- **Positional audio**: no 2D or 3D positioning. Use `AudioStreamPlayer2D` or `AudioStreamPlayer3D` for that.
- **No node front end and no UI**: the mixer is a server only.

## Defining channels

The easiest way is an `AudioMixerLayout` resource. Create it in the Inspector, add one `AudioMixerChannel` per channel, save it as `.tres` and set its path in the project setting `audio/mixer/default_layout`. The mixer loads it on the first call to it. It is not loaded in the editor.

The `bus` of a channel must exist in your bus layout. If not, the voice plays on `Master` and a warning is printed once.

In code, build the same thing with `add_channel()` or `load_layout()`. `add_channel()` replaces a channel with the same name; running voices keep playing and the queue is kept. Changing a property of an added channel needs another `add_channel()` call.

**GDScript**
```gdscript
var music = AudioMixerChannel.new()
music.channel_name = &"music"
music.bus = &"Music"
music.volume_db = -3.0
music.default_fade_time = 2.0
music.queue_mode = AudioMixerChannel.QUEUE_MODE_LOOP_QUEUE
music.preload_next = true

var sfx = AudioMixerChannel.new()
sfx.channel_name = &"sfx"
sfx.bus = &"SFX"
sfx.polyphony = 8

var layout = AudioMixerLayout.new()
layout.add_channel(music)
layout.add_channel(sfx)
AudioMixerServer.load_layout(layout)

print(AudioMixerServer.get_channel_names()) # ["music", "sfx"]
```

**C#**
```csharp
var music = new AudioMixerChannel
{
    ChannelName = "music",
    Bus = "Music",
    VolumeDb = -3.0f,
    DefaultFadeTime = 2.0f,
    QueueMode = AudioMixerChannel.QueueModeEnum.LoopQueue,
    PreloadNext = true,
};
var sfx = new AudioMixerChannel { ChannelName = "sfx", Bus = "SFX", Polyphony = 8 };

var layout = new AudioMixerLayout();
layout.AddChannel(music);
layout.AddChannel(sfx);
AudioMixerServer.LoadLayout(layout);

GD.Print(string.Join(", ", AudioMixerServer.GetChannelNames()));
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_mixer_channel.hpp>
#include <godot_cpp/classes/audio_mixer_layout.hpp>
#include <godot_cpp/classes/audio_mixer_server.hpp>

Ref<AudioMixerChannel> music;
music.instantiate();
music->set_channel_name("music");
music->set_bus("Music");
music->set_volume_db(-3.0f);
music->set_default_fade_time(2.0f);
music->set_queue_mode(AudioMixerChannel::QUEUE_MODE_LOOP_QUEUE);
music->set_preload_next(true);

Ref<AudioMixerChannel> sfx;
sfx.instantiate();
sfx->set_channel_name("sfx");
sfx->set_bus("SFX");
sfx->set_polyphony(8);

Ref<AudioMixerLayout> layout;
layout.instantiate();
layout->add_channel(music);
layout->add_channel(sfx);
AudioMixerServer::get_singleton()->load_layout(layout);
```

The channel name is the property `channel_name`, not `name`, because `Resource` already has `resource_name`. In GDScript, use `StringName` literals (`&"music"`) for channel names. `has_channel()`, `get_channel()`, `get_channel_names()` and `remove_channel()` manage the list at runtime. `load_layout()` stops and removes all channels first.

## Playing and stopping

`play(channel)` plays the queue entry at the cursor (or the first entry). `play(channel, stream)` plays a stream or a path directly and leaves the queue alone. `from_position` starts later in the stream. Playing on a channel stops the voices that played there. `stop(channel, fade_time)` stops with an optional linear fade-out; the queue and its cursor are kept. `stop_all()` stops every channel.

**GDScript**
```gdscript
AudioMixerServer.play(&"music", "res://music/title.ogg")
AudioMixerServer.play(&"music", null, 30.0)   # Queue entry, from second 30.
print(AudioMixerServer.is_playing(&"music"))
print(AudioMixerServer.get_playback_position(&"music"))
AudioMixerServer.seek(&"music", 10.0)
AudioMixerServer.stop(&"music", 1.0)          # Fades out for one second.
AudioMixerServer.stop_all()
```

**C#**
```csharp
AudioMixerServer.Play("music", "res://music/title.ogg");
AudioMixerServer.Play("music", default, 30.0f);   // Queue entry, from second 30.
GD.Print(AudioMixerServer.IsPlaying("music"));
GD.Print(AudioMixerServer.GetPlaybackPosition("music"));
AudioMixerServer.Seek("music", 10.0f);
AudioMixerServer.Stop("music", 1.0f);             // Fades out for one second.
AudioMixerServer.StopAll();
```

**C++ (GDExtension)**
```cpp
AudioMixerServer *mixer = AudioMixerServer::get_singleton();
mixer->play("music", "res://music/title.ogg");
mixer->play("music", Variant(), 30.0f); // Queue entry, from second 30.
mixer->seek("music", 10.0f);
mixer->stop("music", 1.0f); // Fades out for one second.
mixer->stop_all();
```

A stream is an `AudioStream` or a path. A path is loaded when the voice starts. `get_channel_playback()` returns the playback of the current voice, for example to call methods of an `AudioStreamGeneratorPlayback`.

## The queue

Every channel has a queue of entries and a cursor. `enqueue(channel, stream, at)` adds a path or a stream at the end, or at position `at`. A path is not loaded until the entry plays. `dequeue()` removes an entry (the last one by default), `clear_queue()` removes all of them and sets the cursor to `-1`. `get_queue()` returns the paths (empty strings for streams without a path) and `get_index()` the cursor.

`next()`, `previous()` and `change_index()` move the cursor. If the channel is playing, they cross-fade to the new entry with an equal-power fade. A negative `fade_time` (the default) uses the `default_fade_time` of the channel; `0.0` switches at once. If the channel is not playing, only the cursor moves, and `play()` starts there.

**GDScript**
```gdscript
AudioMixerServer.enqueue(&"music", "res://music/title.ogg")
AudioMixerServer.enqueue(&"music", "res://music/level_1.ogg")
AudioMixerServer.enqueue(&"music", preload("res://music/boss.ogg"))
AudioMixerServer.play(&"music")

AudioMixerServer.next(&"music")              # Cross-fade, default_fade_time.
AudioMixerServer.next(&"music", 0.5)         # Cross-fade, 0.5 seconds.
AudioMixerServer.previous(&"music", 0.0)     # At once.
AudioMixerServer.change_index(&"music", 2)   # Jump to the boss entry.
print(AudioMixerServer.get_index(&"music"), AudioMixerServer.get_queue(&"music"))
AudioMixerServer.dequeue(&"music", 0)
AudioMixerServer.clear_queue(&"music")
```

**C#**
```csharp
AudioMixerServer.Enqueue("music", "res://music/title.ogg");
AudioMixerServer.Enqueue("music", "res://music/level_1.ogg");
AudioMixerServer.Enqueue("music", GD.Load<AudioStream>("res://music/boss.ogg"));
AudioMixerServer.Play("music");

AudioMixerServer.Next("music");              // Cross-fade, default_fade_time.
AudioMixerServer.Next("music", 0.5f);        // Cross-fade, 0.5 seconds.
AudioMixerServer.Previous("music", 0.0f);    // At once.
AudioMixerServer.ChangeIndex("music", 2);    // Jump to the boss entry.
GD.Print(AudioMixerServer.GetIndex("music"), " ", string.Join(", ", AudioMixerServer.GetQueue("music")));
AudioMixerServer.Dequeue("music", 0);
AudioMixerServer.ClearQueue("music");
```

**C++ (GDExtension)**
```cpp
AudioMixerServer *mixer = AudioMixerServer::get_singleton();
mixer->enqueue("music", "res://music/title.ogg");
mixer->enqueue("music", "res://music/level_1.ogg");
mixer->play("music");

mixer->next("music");           // Cross-fade, default_fade_time.
mixer->next("music", 0.5f);     // Cross-fade, 0.5 seconds.
mixer->previous("music", 0.0f); // At once.
mixer->change_index("music", 1);
mixer->dequeue("music", 0);
mixer->clear_queue("music");
```

**Queue modes.** The `queue_mode` of the channel decides what happens when an entry ends and at the ends of the queue:

| Mode | At the end of an entry | `next()` at the last entry | `previous()` at the first entry |
|---|---|---|---|
| `QUEUE_MODE_STOP` | next entry; after the last one the channel stops and `queue_finished` is emitted | does nothing | does nothing |
| `QUEUE_MODE_LOOP_QUEUE` | next entry; after the last one the queue starts again at the first | first entry | last entry |
| `QUEUE_MODE_SHUFFLE` | a random other entry; never finishes | random other entry | last entry |

**Ending an entry.** The mixer checks once per frame whether a stream ended and then starts the next entry. With `loop_entry = true`, the same entry starts again instead.

**Memory.** Entries given as paths are loaded when they start and released when they are no longer current. With `preload_next = true`, the next path entry is loaded in a worker thread while the current one plays, so the switch does not block. It is not used in shuffle mode.

If you remove the current entry with `dequeue()`, it keeps playing. The cursor moves to the entry before it, so `next()` plays the entry that followed.

## Fades and cross-fades

The volume of a voice is the product of three parts:

1. the **fade gain** of the voice (`fade_in()`, `fade_out()`, `cross_fade()`, `get_fade_gain()`), from `0.0` to `1.0`;
2. the **channel volume** (`set_channel_volume_db()`, starts at `volume_db` of the channel);
3. the **bus volume**, which belongs to `AudioServer` and is never changed by the mixer.

Because of part 3, a player's music volume on the `Music` bus and the mixer's channel volume do not get in each other's way.

`fade_in(channel, time, curve)` fades the current voice up to full volume. If the channel is not playing, it starts the entry at the cursor at volume `0` and fades it in. `fade_out()` fades out and stops at the end; `is_playing()` is `false` from the call on. `cross_fade(channel, stream, time, curve)` starts a stream and fades it in while the old voice fades out. The queue cursor does not change. `set_channel_volume_db(channel, db, fade_time)` fades the channel volume linearly in decibels.

The curves are `AudioMixerServer.FadeCurve`:

| Curve | Meaning |
|---|---|
| `FADE_CURVE_LINEAR` | constant rate; the default of `fade_in()` and `fade_out()` |
| `FADE_CURVE_EASE_IN` | slow at first, fast at the end |
| `FADE_CURVE_EASE_OUT` | fast at first, slow at the end |
| `FADE_CURVE_EQUAL_POWER` | sine for rising, cosine for falling volumes, so the loudness of a cross-fade stays about the same; the default of `cross_fade()` |

**GDScript**
```gdscript
AudioMixerServer.fade_in(&"ambience", 2.0)
AudioMixerServer.fade_out(&"ambience", 1.5, AudioMixerServer.FADE_CURVE_EASE_OUT)
AudioMixerServer.cross_fade(&"music", "res://music/boss.ogg", 3.0)

AudioMixerServer.set_channel_volume_db(&"music", -12.0, 0.5) # Duck the music.
await AudioMixerServer.fade_finished
AudioMixerServer.set_channel_volume_db(&"music", 0.0, 1.0)   # Back to normal.

print(AudioMixerServer.is_fading(&"music"), " ", AudioMixerServer.get_fade_gain(&"music"))
```

**C#**
```csharp
AudioMixerServer.FadeIn("ambience", 2.0f);
AudioMixerServer.FadeOut("ambience", 1.5f, AudioMixerServer.FadeCurve.EaseOut);
AudioMixerServer.CrossFade("music", "res://music/boss.ogg", 3.0f);

AudioMixerServer.SetChannelVolumeDb("music", -12.0f, 0.5f); // Duck the music.
await ToSignal(AudioMixerServer.Singleton, AudioMixerServerInstance.SignalName.FadeFinished);
AudioMixerServer.SetChannelVolumeDb("music", 0.0f, 1.0f);   // Back to normal.

GD.Print(AudioMixerServer.IsFading("music"), " ", AudioMixerServer.GetFadeGain("music"));
```

**C++ (GDExtension)**
```cpp
AudioMixerServer *mixer = AudioMixerServer::get_singleton();
mixer->fade_in("ambience", 2.0f);
mixer->fade_out("ambience", 1.5f, AudioMixerServer::FADE_CURVE_EASE_OUT);
mixer->cross_fade("music", "res://music/boss.ogg", 3.0f);
mixer->set_channel_volume_db("music", -12.0f, 0.5f);
```

`fade_finished` is emitted when a fade ends: fade-in, fade-out, cross-fade or volume fade. It comes at most once per frame and channel. Fades do not progress while a channel is paused. A cross-fade keeps at most one fading-out voice; a further switch stops the oldest one at once.

## One-shots and polyphony

`play_one_shot(channel, stream, volume_db, pitch_scale)` plays a sound once on a channel, next to the current voice, with an extra volume and pitch. At most `polyphony` one-shots play at the same time per channel; the oldest is stopped when another starts. One-shots emit no signals, `stop()` and `fade_out()` stop them at once, and `get_voice_count()` counts them.

**GDScript**
```gdscript
AudioMixerServer.play_one_shot(&"sfx", "res://sfx/step.wav")
AudioMixerServer.play_one_shot(&"sfx", "res://sfx/hit.wav", -3.0, randf_range(0.9, 1.1))
print(AudioMixerServer.get_voice_count(&"sfx"))
```

**C#**
```csharp
AudioMixerServer.PlayOneShot("sfx", "res://sfx/step.wav");
AudioMixerServer.PlayOneShot("sfx", "res://sfx/hit.wav", -3.0f, (float)GD.RandRange(0.9, 1.1));
GD.Print(AudioMixerServer.GetVoiceCount("sfx"));
```

**C++ (GDExtension)**
```cpp
AudioMixerServer *mixer = AudioMixerServer::get_singleton();
mixer->play_one_shot("sfx", "res://sfx/step.wav");
mixer->play_one_shot("sfx", "res://sfx/hit.wav", -3.0f, 1.1f);
```

## Pause and scene changes

`pause(channel)` and `resume(channel)` pause one channel. `is_paused()` is `true` for a channel paused this way and also for one paused by the tree. A channel with `pause_with_tree = true` pauses while `SceneTree.paused` is `true` and resumes with it; with `false` (the default) it keeps playing, which is what you want for music in a pause menu. A channel paused by the tree stays paused until the tree resumes, even after `resume()`.

`stop_on_scene_change = true` stops voices that started in another scene than the current one after `change_scene_to_file()` or `change_scene_to_packed()`. They fade out with `default_fade_time`. With `false` (the default) the channel keeps playing across scene changes, so music survives `get_tree().change_scene_to_file(...)`. Both options do nothing when the main loop is not a `SceneTree`.

The mixer updates once per frame from the audio server, also while the tree is paused. So queues, fades and signals keep working in a pause menu.

**GDScript**
```gdscript
var voice = AudioMixerChannel.new()
voice.channel_name = &"voice"
voice.pause_with_tree = true       # Silent in the pause menu.
voice.stop_on_scene_change = true  # Does not carry over into the next level.
voice.default_fade_time = 0.3
AudioMixerServer.add_channel(voice)

get_tree().paused = true           # voice pauses, music keeps playing.
get_tree().change_scene_to_file("res://levels/level_2.tscn") # music survives.
```

**C#**
```csharp
var voice = new AudioMixerChannel
{
    ChannelName = "voice",
    PauseWithTree = true,        // Silent in the pause menu.
    StopOnSceneChange = true,    // Does not carry over into the next level.
    DefaultFadeTime = 0.3f,
};
AudioMixerServer.AddChannel(voice);

GetTree().Paused = true;         // voice pauses, music keeps playing.
GetTree().ChangeSceneToFile("res://levels/level_2.tscn"); // music survives.
```

**C++ (GDExtension)**
```cpp
Ref<AudioMixerChannel> voice;
voice.instantiate();
voice->set_channel_name("voice");
voice->set_pause_with_tree(true);
voice->set_stop_on_scene_change(true);
voice->set_default_fade_time(0.3f);
AudioMixerServer::get_singleton()->add_channel(voice);

AudioMixerServer::get_singleton()->pause("music");
AudioMixerServer::get_singleton()->resume("music");
```

## Reacting to signals

| Signal | Emitted when |
|---|---|
| `channel_started(channel, index, stream_path)` | a new current voice starts, by a call or by the queue; `index` is `-1` for a direct `play()` |
| `channel_finished(channel, index)` | the current voice reaches the end of its stream; not for stopped or faded voices |
| `queue_finished(channel)` | the last entry ends in `QUEUE_MODE_STOP` |
| `fade_finished(channel)` | a fade ends, at most once per frame and channel |

Signals are always emitted on the main thread.

**GDScript**
```gdscript
func _ready() -> void:
	AudioMixerServer.channel_started.connect(_on_started)
	AudioMixerServer.queue_finished.connect(func(channel): print("Queue done: ", channel))

func _on_started(channel: StringName, index: int, stream_path: String) -> void:
	$NowPlaying.text = stream_path.get_file()
```

**C#**
```csharp
public override void _Ready()
{
    AudioMixerServer.ChannelStarted += (StringName channel, long index, string streamPath) =>
        GetNode<Label>("NowPlaying").Text = streamPath.GetFile();
    AudioMixerServer.QueueFinished += channel => GD.Print("Queue done: ", channel);
}
```

**C++ (GDExtension)**
```cpp
void Player::_ready() {
	AudioMixerServer::get_singleton()->connect("channel_started", callable_mp(this, &Player::_on_started));
}

void Player::_on_started(const StringName &p_channel, int64_t p_index, const String &p_stream_path) {
	UtilityFunctions::print(p_channel, " plays ", p_stream_path);
}
```

## Threading

Call the mixer only on the main thread. The playback API of `AudioServer` is main-thread only, and so is `AudioStreamPlayer`. Every method checks this and prints an error from other threads. In return, signals are always emitted on the main thread. To start a sound from a thread, use `call_deferred()`.

## Limitations

| Platform | Works | Slower / notes | Missing |
|---|---|---|---|
| Windows, Linux, macOS | All features. | Loading a long stream on play blocks briefly; `preload_next` loads it in a worker thread. | none |
| Android, iOS | All features; channel state survives app pause/resume. | Only current and next entry in memory. | The iOS audio session category is outside the mixer. |
| Web | All features in sample mode (OGG, WAV, MP3) including fades. | One JS volume call per fading voice per frame; non-sampleable streams (playlist, interactive, generator) mix on the main thread in single-threaded exports; `preload_next` gives no parallelism. | Audio starts after the first user gesture (browser rule). |

- **Gap between entries.** The queue advances once per frame, so the next entry starts up to one frame (about 16 ms at 60 fps) plus one mix block after the previous one ended. There is no click, but it is not sample-exact. For gapless sequences, put an `AudioStreamPlaylist` into one queue entry.
- **`loop_entry`.** The entry restarts at its end with a one-frame gap. For seamless loops, use the loop flag of the stream itself (for example `AudioStreamWAV.loop_mode`).
- **`switch_clip()`** needs the module `interactive_music` and a voice that plays an `AudioStreamInteractive`. For other streams it prints an error.
- **Fades on the Web** are a staircase of about 16 ms steps. Fades of 0.1 seconds and longer sound smooth.
- **`preload_next` without threads** (the default Web export) loads on the main thread, only earlier. It does not hide the load.
- **Missing bus.** If the bus of a channel does not exist, the voice plays on `Master` and a warning is printed once per channel.
- **Headless.** With `--headless`, the dummy audio driver runs, so playbacks start, report positions and end like on real hardware, without sound.
- **Buses.** The mixer never changes buses or bus volumes. Use `AudioServer` (or [#16](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/16)) for that.
