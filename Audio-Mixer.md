# Audio mixer

`AudioMixerServer` is a singleton for global audio channels without nodes. A channel is defined by an `AudioMixerChannel` resource, plays on an existing audio bus, and is not tied to any scene, so music survives scene changes. It uses the node-free playback API of `AudioServer`.

- **Named channels** (`music`, `ambience`, `voice`, `sfx` or your own), defined in the Inspector or in code.
- **Queue with cursor** and modes stop, loop and shuffle; `play_next()`, `play_previous()`, `set_queue_index()`.
- **Fades and cross-fades** with four curves; **one-shots** limited by `max_polyphony`.
- **Pause and scene rules**; **low memory** (path entries load when they start); **signals** on the main thread.
- **Ducking while speaking**: chosen channels fade down while `TTSServer` speaks, or by hand for dialog.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
&emsp;2.1\. [Queue modes](#queue-modes)<br>
&emsp;2.2\. [Fades](#fades)<br>
&emsp;2.3\. [One-shots](#one-shots)<br>
&emsp;2.4\. [Pause and scene changes](#pause-and-scene-changes)<br>
&emsp;2.5\. [Signals](#signals)<br>
&emsp;2.6\. [Ducking while speaking](#ducking-while-speaking)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

The easiest way is an `AudioMixerLayout` resource (one `AudioMixerChannel` per channel, saved as `.tres`) set in the project setting `audio/mixer/default_layout`; it loads on the first call to the mixer (not in the editor). In code, use `add_channel()` or `apply_layout()`. The `bus` of a channel must exist; otherwise the voice plays on `Master` with one warning.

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
sfx.max_polyphony = 8

var layout = AudioMixerLayout.new()
layout.add_channel(music)
layout.add_channel(sfx)
AudioMixerServer.apply_layout(layout)

AudioMixerServer.play(&"music", "res://music/title.ogg")
AudioMixerServer.play_one_shot(&"sfx", "res://sfx/step.wav")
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
var sfx = new AudioMixerChannel { ChannelName = "sfx", Bus = "SFX", MaxPolyphony = 8 };

var layout = new AudioMixerLayout();
layout.AddChannel(music);
layout.AddChannel(sfx);
AudioMixerServer.ApplyLayout(layout);

AudioMixerServer.Play("music", "res://music/title.ogg");
AudioMixerServer.PlayOneShot("sfx", "res://sfx/step.wav");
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
sfx->set_max_polyphony(8);

Ref<AudioMixerLayout> layout;
layout.instantiate();
layout->add_channel(music);
layout->add_channel(sfx);
AudioMixerServer::get_singleton()->apply_layout(layout);

AudioMixerServer::get_singleton()->play("music", "res://music/title.ogg");
```

The channel name is the property `channel_name` (not `name`: `Resource` has `resource_name`). In GDScript use `StringName` literals (`&"music"`). `add_channel()` replaces a channel with the same name (running voices keep playing, the queue is kept); changing a property of an added channel needs another `add_channel()`. `has_channel()`, `get_channel()`, `get_channel_names()`, `remove_channel()` manage the list; `apply_layout()` stops and removes all channels first.

## Reference

| Method | Purpose |
|---|---|
| `play(channel, stream = null, from_position = 0)` | Play the queue entry at the cursor (or the first), or a stream or path directly (queue untouched). Stops the voices already playing there. A path loads when the voice starts. |
| `stop(channel, fade_time)`, `stop_all()` | Stop with an optional linear fade-out; queue and cursor are kept. |
| `pause(channel)`, `resume(channel)`, `is_paused()`, `is_playing()` | `is_paused()` is also `true` when the tree pauses the channel. |
| `seek()`, `get_playback_position()`, `get_channel_playback()` | Position; the playback of the current voice (for example an `AudioStreamGeneratorPlayback`). |
| `enqueue(channel, stream, at)`, `dequeue()`, `clear_queue()`, `get_queue()`, `get_queue_index()` | Queue; `dequeue()` removes the last entry by default; `clear_queue()` sets the cursor to `-1`; `get_queue()` returns paths (empty for streams without one). |
| `play_next()`, `play_previous()`, `set_queue_index()` | Move the cursor; if playing, equal-power cross-fade to the new entry. A negative `fade_time` (default) uses `default_fade_time`, `0.0` switches at once. If not playing, only the cursor moves. |
| `fade_in()`, `fade_out()`, `cross_fade()`, `set_channel_volume_db()`, `is_fading()`, `get_fade_gain()` | Fades. |
| `play_one_shot(channel, stream, volume_db, pitch_scale)`, `get_voice_count()` | Overlapping sounds. |

```gdscript
AudioMixerServer.play(&"music", null, 30.0)   # Queue entry, from second 30.
AudioMixerServer.seek(&"music", 10.0)
AudioMixerServer.stop(&"music", 1.0)          # Fades out for one second.

AudioMixerServer.enqueue(&"music", "res://music/title.ogg")
AudioMixerServer.enqueue(&"music", preload("res://music/boss.ogg"))
AudioMixerServer.play_next(&"music", 0.5)         # Cross-fade, 0.5 seconds.
AudioMixerServer.play_previous(&"music", 0.0)     # At once.
AudioMixerServer.set_queue_index(&"music", 1)
print(AudioMixerServer.get_queue_index(&"music"), AudioMixerServer.get_queue(&"music"))
```
```csharp
AudioMixerServer.Play("music", default, 30.0f);   // Queue entry, from second 30.
AudioMixerServer.Seek("music", 10.0f);
AudioMixerServer.Stop("music", 1.0f);             // Fades out for one second.

AudioMixerServer.Enqueue("music", "res://music/title.ogg");
AudioMixerServer.Enqueue("music", GD.Load<AudioStream>("res://music/boss.ogg"));
AudioMixerServer.PlayNext("music", 0.5f);
AudioMixerServer.PlayPrevious("music", 0.0f);
AudioMixerServer.SetQueueIndex("music", 1);
GD.Print(AudioMixerServer.GetQueueIndex("music"), " ", string.Join(", ", AudioMixerServer.GetQueue("music")));
```
```cpp
AudioMixerServer *mixer = AudioMixerServer::get_singleton();
mixer->play("music", Variant(), 30.0f);
mixer->stop("music", 1.0f);
mixer->enqueue("music", "res://music/title.ogg");
mixer->play_next("music", 0.5f);
mixer->set_queue_index("music", 1);
mixer->clear_queue("music");
```

### Queue modes

| Mode | At the end of an entry | `play_next()` at the last entry | `play_previous()` at the first entry |
|---|---|---|---|
| `QUEUE_MODE_STOP` | next entry; after the last one the channel stops and `queue_finished` is emitted | does nothing | does nothing |
| `QUEUE_MODE_LOOP_QUEUE` | next entry; after the last one the queue restarts | first entry | last entry |
| `QUEUE_MODE_SHUFFLE` | a random other entry; never finishes | random other entry | last entry |

The mixer checks once per frame whether a stream ended and starts the next entry; with `loop_current_entry = true` the same entry starts again. Path entries are loaded when they start and released afterwards; `preload_next = true` loads the next path entry in a worker thread (not in shuffle mode). If you `dequeue()` the current entry it keeps playing, and the cursor moves to the entry before it.

### Fades

The voice volume is the product of the voice's **fade gain** (0.0 to 1.0), the **channel volume** (`set_channel_volume_db()`, starts at `volume_db`) and the **bus volume**, which belongs to `AudioServer` and is never changed by the mixer (so a player's `Music` bus volume and the channel volume do not interfere).

`fade_in(channel, time, curve)` fades the current voice up (if not playing, it starts the cursor entry at volume 0). `fade_out()` fades and stops at the end (`is_playing()` is `false` from the call on). `cross_fade(channel, stream, time, curve)` starts a stream and fades it in while the old voice fades out (cursor unchanged). `set_channel_volume_db(channel, db, fade_time)` fades the channel volume linearly in dB. `fade_finished` is emitted at most once per frame and channel. Fades do not progress while a channel is paused. A cross-fade keeps at most one fading-out voice.

| `AudioMixerServer.FadeCurve` | Meaning |
|---|---|
| `FADE_CURVE_LINEAR` | constant rate; default of `fade_in()` and `fade_out()` |
| `FADE_CURVE_EASE_IN` | slow at first, fast at the end |
| `FADE_CURVE_EASE_OUT` | fast at first, slow at the end |
| `FADE_CURVE_EQUAL_POWER` | sine up, cosine down, so a cross-fade keeps its loudness; default of `cross_fade()` |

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

### One-shots

At most `max_polyphony` one-shots play at once per channel; the oldest is stopped when another starts. One-shots emit no signals, and `stop()` and `fade_out()` stop them at once.

```gdscript
AudioMixerServer.play_one_shot(&"sfx", "res://sfx/hit.wav", -3.0, randf_range(0.9, 1.1))
print(AudioMixerServer.get_voice_count(&"sfx"))
```
```csharp
AudioMixerServer.PlayOneShot("sfx", "res://sfx/hit.wav", -3.0f, (float)GD.RandRange(0.9, 1.1));
```
```cpp
AudioMixerServer::get_singleton()->play_one_shot("sfx", "res://sfx/hit.wav", -3.0f, 1.1f);
```

### Pause and scene changes

A channel with `pause_with_tree = true` pauses while `SceneTree.paused` is `true` and resumes with it (it stays paused until the tree resumes, even after `resume()`); with `false` (default) it keeps playing, which suits music in a pause menu. `stop_on_scene_change = true` stops voices that started in another scene after `change_scene_to_file()` or `change_scene_to_packed()`, fading out with `default_fade_time`; with `false` (default) music survives scene changes. Both do nothing if the main loop is not a `SceneTree`. The mixer updates once per frame, also while the tree is paused, so queues, fades and signals work in a pause menu.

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

### Signals

| Signal | Emitted when |
|---|---|
| `channel_started(channel, index, stream_path)` | a new current voice starts, by a call or the queue; `index` is `-1` for a direct `play()` |
| `channel_finished(channel, index)` | the current voice reaches the end of its stream (not for stopped or faded voices) |
| `queue_finished(channel)` | the last entry ends in `QUEUE_MODE_STOP` |
| `fade_finished(channel)` | a fade ends, at most once per frame and channel |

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

### Ducking while speaking

Channels can lower their volume while [`TTSServer`](Text-to-Speech) speaks and restore it afterwards, so spoken text (accessibility, narration) stays understandable over music. OS speech does not pass through `AudioServer`, so it cannot be put on a bus; the mixer follows the `TTSServer` signals instead.

| Setting / method | Purpose |
|---|---|
| `AudioMixerChannel.duck_on_tts` (default `false`) | The channel ducks while any utterance is active (from the first `utterance_started` until the last `utterance_ended` or `utterance_canceled`). Overlapping utterances keep it ducked until the last one ends. |
| `AudioMixerChannel.duck_volume_db` (default `-12`) | Offset in dB while ducked, `-80` to `0`. |
| `AudioMixerChannel.duck_fade_time` (default `0.25` s) | Fade down and back up. |
| `set_ducking_enabled(enabled)`, `is_ducking_enabled()` | Global switch, for example an accessibility option (default on). Disabling restores the channels; utterances are still counted. |
| `duck(channel, volume_db, fade_time = -1)`, `unduck(channel, fade_time = -1)` | Manual ducking, for dialog played as normal audio. `-1` uses `duck_fade_time`. A manual and a TTS duck do not add up: the lower volume wins. |
| `is_ducked(channel)`, `get_duck_volume_db(channel)`, `get_active_utterance_count()` | State; `get_duck_volume_db()` returns the current offset, also during the fade. |
| signal `ducking_changed(channel, ducked)` | A channel starts or stops ducking. |

The ducking offset is added to the channel volume: a voice plays at `db_to_linear(channel volume + duck offset)` × its fade gain × the bus volume. A `fade_out()` started while ducked still ends at silence and stops the voice; ending the speech afterwards does not bring it back. The ducking settings apply on the next frame, also to channels that are already added. The duck fade also runs while a channel is paused.

**GDScript**
```gdscript
func _ready() -> void:
	var music := AudioMixerChannel.new()
	music.channel_name = &"music"
	music.duck_on_tts = true
	music.duck_volume_db = -15.0
	music.duck_fade_time = 0.3
	AudioMixerServer.add_channel(music)
	AudioMixerServer.play(&"music", "res://music/title.ogg")

	TTSServer.speak("Welcome back!")   # music fades down while the text is spoken.

func _on_screen_reader_option_toggled(enabled: bool) -> void:
	AudioMixerServer.set_ducking_enabled(enabled)

func play_dialog_line(path: String) -> void:
	AudioMixerServer.duck(&"music", -10.0)    # Dialog played as audio, not TTS.
	AudioMixerServer.play(&"voice", path)
	await AudioMixerServer.channel_finished
	AudioMixerServer.unduck(&"music")
```

**C#**
```csharp
public override void _Ready()
{
    var music = new AudioMixerChannel
    {
        ChannelName = "music",
        DuckOnTts = true,
        DuckVolumeDb = -15.0f,
        DuckFadeTime = 0.3f,
    };
    AudioMixerServer.AddChannel(music);
    AudioMixerServer.Play("music", "res://music/title.ogg");

    TtsServer.Speak("Welcome back!");   // music fades down while the text is spoken.
    AudioMixerServer.DuckingChanged += (channel, ducked) => GD.Print(channel, ducked ? " ducked" : " restored");
}

private async void PlayDialogLine(string path)
{
    AudioMixerServer.Duck("music", -10.0f);
    AudioMixerServer.Play("voice", path);
    await ToSignal(AudioMixerServer.Singleton, AudioMixerServerInstance.SignalName.ChannelFinished);
    AudioMixerServer.Unduck("music");
}
```

**C++ (GDExtension)**
```cpp
Ref<AudioMixerChannel> music;
music.instantiate();
music->set_channel_name("music");
music->set_duck_on_tts(true);
music->set_duck_volume_db(-15.0f);
music->set_duck_fade_time(0.3f);
AudioMixerServer::get_singleton()->add_channel(music);
AudioMixerServer::get_singleton()->play("music", "res://music/title.ogg");

TTSServer::get_singleton()->speak("Welcome back!");
AudioMixerServer::get_singleton()->set_ducking_enabled(false); // Accessibility option off.
```

**Lost end events.** All drivers send `utterance_ended` or `utterance_canceled` for every started utterance, including `TTSServer.stop()` and interrupting personas. Some setups lose one (Chromium drops the `end` event of long utterances in some versions; a lost speech-dispatcher connection on Linux). While utterances are active, the mixer asks `TTSServer.is_speaking()` four times per second; after one second without speech it treats all utterances as finished and restores the channels.

**Latency.** `utterance_started` arrives at most one frame after the OS starts speaking (the event is deferred to the main thread), and the OS starts 50-300 ms after `speak()` depending on the voice. The default fade of 0.25 s overlaps the first syllable; to have the music down before the first word, call `duck()` before `speak()` and `unduck()` on `utterance_ended`.

## Platforms

| Platform | Works | Slower / notes | Missing |
|---|---|---|---|
| Windows, Linux, macOS | All features. | Loading a long stream on play blocks briefly; `preload_next` loads it in a worker thread. | none |
| Android, iOS | All features; channel state survives app pause/resume. | Only the current and next entry in memory. | The iOS audio session category is outside the mixer. |
| Web | All features in sample mode (OGG, WAV, MP3) including fades and ducking (Web Speech API events). | One JS volume call per fading voice per frame; non-sampleable streams (playlist, interactive, generator) mix on the main thread in single-threaded exports; `preload_next` gives no parallelism. | Audio starts after the first user gesture (browser rule). |

## Limitations

- Call the mixer only on the main thread (every method checks and prints an error otherwise); to start a sound from a thread use `call_deferred()`.
- Not covered: data-driven audio commands (see [Audio Commands](Audio-Commands)), buses (the mixer never creates buses or changes bus volumes; see [Audio-Settings](Audio-Settings)), positional audio (use `AudioStreamPlayer2D`/`3D`), a node front end or UI.
- **Gap between entries:** the queue advances once per frame, so the next entry starts up to one frame (about 16 ms at 60 fps) plus one mix block later. No click, but not sample-exact; for gapless sequences put an `AudioStreamPlaylist` into one queue entry.
- **`loop_current_entry`** restarts with a one-frame gap; for seamless loops use the stream's own loop flag (for example `AudioStreamWAV.loop_mode`).
- **`switch_to_clip()`** needs the module `interactive_music` and a voice playing an `AudioStreamInteractive`.
- **Web:** fades are a staircase of about 16 ms steps (smooth from 0.1 s); `preload_next` without threads loads on the main thread, only earlier.
- Headless (`--headless`): the dummy audio driver runs, so playbacks start, report positions and end without sound.
- **Ducking** follows every utterance whose events reach `TTSServer`, including direct `DisplayServer.tts_speak()` calls. Where text to speech is unavailable (headless, disabled project setting, Linux without speech-dispatcher), it never triggers; `duck()` and `unduck()` work everywhere. No sidechain compression: for bus-level ducking of game audio use `AudioEffectCompressor` with a sidechain.

Classes: [AudioMixerServer](Class-AudioMixerServer), [AudioMixerChannel](Class-AudioMixerChannel), [AudioMixerLayout](Class-AudioMixerLayout).
Issues: #74, #76
