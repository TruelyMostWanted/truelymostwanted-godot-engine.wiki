# Audio mixer

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#74](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/74) [#76](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/76) [!97](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/97) [!171](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/171)

Play music, ambience and sound effects on named channels that don't depend on any scene: the music keeps playing through a scene change, a playlist moves on by itself, and tracks cross-fade. `AudioMixerServer` is a singleton with channels such as `music`, `ambience`, `voice` and `sfx`, each playing on an audio bus you choose.

To follow along, open the folder `audio-mixer/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/audio-mixer): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`mixer_layout.tres`, `tone.tres`). The scene `scenes/next_level.tscn` belongs to the examples too.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Set up the channels in the Inspector](#set-up-the-channels-in-the-inspector)<br>
3\. [Set up the channels in code](#set-up-the-channels-in-code)<br>
4\. [Play a playlist](#play-a-playlist)<br>
5\. [Cross-fade to the boss music](#cross-fade-to-the-boss-music)<br>
6\. [Play a sound effect](#play-a-sound-effect)<br>
7\. [Keep the music in the pause menu](#keep-the-music-in-the-pause-menu)<br>
8\. [Show the title of the current track](#show-the-title-of-the-current-track)<br>
9\. [Lower the music while a voice speaks](#lower-the-music-while-a-voice-speaks)<br>
10\. [Further](#further)
<!-- /toc -->

## How it works

A channel is an `AudioMixerChannel` resource: its name, the bus, a volume, a default fade time, and rules for its queue, pausing and scene changes. An `AudioMixerLayout` holds all channels and can be set in the project settings, so the channels exist before the first scene. Each channel has a queue with a cursor; it plays the queue in order, in a loop or shuffled, and loads path entries only when they start. Fades multiply the voice by a gain from 0 to 1; the bus volume of the player's [audio bus settings](Audio-Bus-Settings) is never touched. The mixer uses `AudioServer` directly, without nodes, and must be called from the main thread.

## Set up the channels in the Inspector

1. Create an `AudioMixerLayout` resource (**New Resource... > AudioMixerLayout**) and add one `AudioMixerChannel` per channel to **Channels**.
2. For each channel, set **Channel Name** (for example `music`) and **Bus** (an existing bus such as `Music`).
3. Save the layout, for example as `res://audio/mixer_layout.tres`, and set **Audio > Mixer > Default Layout** in the Project Settings (with **Advanced Settings** on) to its path.

![Inspector of an AudioMixerChannel for music](images/Audio-Mixer/insp-audio-mixer-channel.png)

In the Project Settings, **Audio > Mixer** then points to the layout (and to the [command list](Audio-Commands#register-commands-at-startup)):

![Project Settings, Audio > Mixer: Default Layout and Default Commands set to .tres files](images/Audio-Mixer/ps-audio-mixer.png)

The layout is loaded on the first call to the mixer in the running game. Then play anywhere:

**GDScript**
```gdscript
AudioMixerServer.play(&"music", "res://music/title.ogg")
```

**C#**
```csharp
AudioMixerServer.Play("music", "res://music/title.ogg");
```

**C++ (GDExtension)**
```cpp
AudioMixerServer::get_singleton()->play("music", "res://music/title.ogg");
```

## Set up the channels in code

**GDScript**
```gdscript
var music := AudioMixerChannel.new()
music.channel_name = &"music"
music.bus = &"Music"
music.default_fade_time = 2.0
music.queue_mode = AudioMixerChannel.QUEUE_MODE_LOOP_QUEUE

var sfx := AudioMixerChannel.new()
sfx.channel_name = &"sfx"
sfx.bus = &"SFX"
sfx.max_polyphony = 8

var layout := AudioMixerLayout.new()
layout.add_channel(music)
layout.add_channel(sfx)
AudioMixerServer.apply_layout(layout)
print(AudioMixerServer.get_channel_names()) # Prints ["music", "sfx"]
```

**C#**
```csharp
var music = new AudioMixerChannel
{
    ChannelName = "music",
    Bus = "Music",
    DefaultFadeTime = 2.0f,
    QueueMode = AudioMixerChannel.QueueModeEnum.LoopQueue,
};
var sfx = new AudioMixerChannel { ChannelName = "sfx", Bus = "SFX", MaxPolyphony = 8 };

var layout = new AudioMixerLayout();
layout.AddChannel(music);
layout.AddChannel(sfx);
AudioMixerServer.ApplyLayout(layout);
```

**C++ (GDExtension)**
```cpp
Ref<AudioMixerChannel> music;
music.instantiate();
music->set_channel_name("music");
music->set_bus("Music");
music->set_default_fade_time(2.0f);
music->set_queue_mode(AudioMixerChannel::QUEUE_MODE_LOOP_QUEUE);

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
```

`add_channel()` adds or replaces one channel; after changing a property of an added channel, call it again. A bus that doesn't exist falls back to `Master` with one warning.

## Play a playlist

Put the tracks into the channel's queue. In `QUEUE_MODE_LOOP_QUEUE` the queue starts over after the last track, in `QUEUE_MODE_SHUFFLE` a random other track follows, and in `QUEUE_MODE_STOP` the channel stops and emits `queue_finished`.

**GDScript**
```gdscript
AudioMixerServer.enqueue(&"music", "res://music/forest.ogg")
AudioMixerServer.enqueue(&"music", "res://music/river.ogg")
AudioMixerServer.enqueue(&"music", "res://music/village.ogg")
AudioMixerServer.play(&"music")

func _on_skip_pressed() -> void:
	AudioMixerServer.play_next(&"music", 0.5) # cross-fade in half a second
```

**C#**
```csharp
AudioMixerServer.Enqueue("music", "res://music/forest.ogg");
AudioMixerServer.Enqueue("music", "res://music/river.ogg");
AudioMixerServer.Enqueue("music", "res://music/village.ogg");
AudioMixerServer.Play("music");

private void OnSkipPressed() => AudioMixerServer.PlayNext("music", 0.5f);
```

**C++ (GDExtension)**
```cpp
AudioMixerServer *mixer = AudioMixerServer::get_singleton();
mixer->enqueue("music", "res://music/forest.ogg");
mixer->enqueue("music", "res://music/river.ogg");
mixer->enqueue("music", "res://music/village.ogg");
mixer->play("music");
// Skip button:
mixer->play_next("music", 0.5f);
```

`play_previous()`, `set_queue_index()` and `dequeue()` move around in the queue. With `preload_next`, the next track loads in the background while the current one plays.

## Cross-fade to the boss music

`cross_fade()` starts a new stream and fades it in while the current one fades out. The default curve, equal power, keeps the loudness steady.

**GDScript**
```gdscript
AudioMixerServer.cross_fade(&"music", "res://music/boss.ogg", 3.0)
```

**C#**
```csharp
AudioMixerServer.CrossFade("music", "res://music/boss.ogg", 3.0f);
```

**C++ (GDExtension)**
```cpp
AudioMixerServer::get_singleton()->cross_fade("music", "res://music/boss.ogg", 3.0f);
```

`fade_in()` and `fade_out()` fade one channel; `fade_out()` stops it at the end. `set_channel_volume_db(&"music", -12.0, 0.5)` lowers the channel in half a second, for example under a dialog. `fade_finished` tells when a fade is done.

## Play a sound effect

One-shots play on top of a channel and are fire and forget. At most `max_polyphony` play at once; the oldest stops when another starts.

**GDScript**
```gdscript
AudioMixerServer.play_one_shot(&"sfx", "res://sfx/hit.wav", -3.0, randf_range(0.9, 1.1))
```

**C#**
```csharp
AudioMixerServer.PlayOneShot("sfx", "res://sfx/hit.wav", -3.0f, (float)GD.RandRange(0.9, 1.1));
```

**C++ (GDExtension)**
```cpp
AudioMixerServer::get_singleton()->play_one_shot("sfx", "res://sfx/hit.wav", -3.0f, UtilityFunctions::randf_range(0.9, 1.1));
```

## Keep the music in the pause menu

By default, channels keep playing when the tree pauses and when the scene changes, which suits music. For a channel that belongs to the level, turn both rules on.

**GDScript**
```gdscript
var voice := AudioMixerChannel.new()
voice.channel_name = &"voice"
voice.pause_with_tree = true      # silent in the pause menu
voice.stop_on_scene_change = true # doesn't carry over into the next level
AudioMixerServer.add_channel(voice)
```

**C#**
```csharp
AudioMixerServer.AddChannel(new AudioMixerChannel
{
    ChannelName = "voice",
    PauseWithTree = true,
    StopOnSceneChange = true,
});
```

**C++ (GDExtension)**
```cpp
Ref<AudioMixerChannel> voice;
voice.instantiate();
voice->set_channel_name("voice");
voice->set_pause_with_tree(true);
voice->set_stop_on_scene_change(true);
AudioMixerServer::get_singleton()->add_channel(voice);
```

`stop_on_scene_change` fades out with the channel's `default_fade_time`. The mixer keeps working while the tree is paused, so the music of a pause menu can still change tracks.

## Show the title of the current track

**GDScript**
```gdscript
func _ready() -> void:
	AudioMixerServer.channel_started.connect(_on_channel_started)

func _on_channel_started(channel: StringName, index: int, stream_path: String) -> void:
	if channel == &"music":
		$NowPlaying.text = stream_path.get_file().get_basename()
```

**C#**
```csharp
public override void _Ready()
{
    AudioMixerServer.Singleton.ChannelStarted += (channel, index, streamPath) =>
    {
        if (channel == "music")
        {
            GetNode<Label>("NowPlaying").Text = streamPath.GetFile().GetBaseName();
        }
    };
}
```

**C++ (GDExtension)**
```cpp
void NowPlaying::_ready() {
	AudioMixerServer::get_singleton()->connect("channel_started", callable_mp(this, &NowPlaying::on_channel_started));
}

void NowPlaying::on_channel_started(const StringName &p_channel, int64_t p_index, const String &p_stream_path) {
	if (p_channel == StringName("music")) {
		set_text(p_stream_path.get_file().get_basename());
	}
}
```

## Lower the music while a voice speaks

Spoken text from [`TTSServer`](Text-to-Speech) doesn't pass through a bus, so the mixer follows its signals instead: a channel with `duck_on_tts` fades down while any text is spoken and back up afterwards. For dialog played as normal audio, call `duck()` and `unduck()`.

**GDScript**
```gdscript
var music := AudioMixerChannel.new()
music.channel_name = &"music"
music.duck_on_tts = true
music.duck_volume_db = -15.0
AudioMixerServer.add_channel(music)
TTSServer.speak("Welcome back!") # the music fades down while the text is spoken

func play_dialog_line(path: String) -> void:
	AudioMixerServer.duck(&"music", -10.0)
	AudioMixerServer.play(&"voice", path)
	await AudioMixerServer.channel_finished
	AudioMixerServer.unduck(&"music")
```

**C#**
```csharp
AudioMixerServer.AddChannel(new AudioMixerChannel { ChannelName = "music", DuckOnTts = true, DuckVolumeDb = -15.0f });
TtsServer.Speak("Welcome back!");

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
AudioMixerServer::get_singleton()->add_channel(music);
TTSServer::get_singleton()->speak("Welcome back!");
```

`set_ducking_enabled(false)` turns ducking off for everyone, for example as an accessibility option. Speech starts 50 to 300 ms after `speak()`; to have the music down before the first word, call `duck()` before `speak()`.

## Further

**Platforms.** All features work on all platforms. On Android and iOS, the channels survive pausing the app. On the Web, audio starts after the first user gesture (a browser rule), fades move in steps of one frame, and `preload_next` loads on the main thread. With `--headless`, streams play silently and still report positions and endings.

**Limits**

- Main thread only; from a thread, use `call_deferred()`.
- The next queue entry starts up to one frame after the last one ended. For gapless sequences, put an `AudioStreamPlaylist` into one entry; for seamless loops, use the stream's own loop flag instead of `loop_current_entry`.
- No positional audio and no bus effects; the mixer never creates buses.
- `switch_to_clip()` needs the `interactive_music` module and an `AudioStreamInteractive`.
- Ducking needs text to speech to be available; `duck()` and `unduck()` work everywhere.

Class reference: [AudioMixerServer](Class-AudioMixerServer), [AudioMixerChannel](Class-AudioMixerChannel), [AudioMixerLayout](Class-AudioMixerLayout). Data-driven control: [Audio Commands](Audio-Commands).

Issues: #74, #76
