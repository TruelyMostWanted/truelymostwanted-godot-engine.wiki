# Opus audio

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#195](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/195) [#199](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/199) [!203](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/203)

Play `.opus` files: music and sounds with better quality than MP3 or Ogg Vorbis at the same bitrate. Import them in the editor, or load them at runtime from `user://`, a download or a byte buffer. Carried from the upstream Godot pull request [#117921](https://github.com/godotengine/godot/pull/117921).

To follow along, open the folder `opus-audio/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/opus-audio): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`sine_440.opus`).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Import an Opus file](#import-an-opus-file)<br>
3\. [Load at runtime](#load-at-runtime)<br>
4\. [Play a stream](#play-a-stream)<br>
5\. [Further](#further)
<!-- /toc -->

## How it works

The `opus` module adds [AudioStreamOpus](Class-AudioStreamOpus) (the resource), [AudioStreamPlaybackOpus](Class-AudioStreamPlaybackOpus) (the decoder) and the editor importer [ResourceImporterOpus](Class-ResourceImporterOpus). A `.opus` file in the project is imported like an `.ogg` file; the data stays compressed and is decoded while playing. `loop`, `loop_offset`, `bpm`, `beat_count` and `bar_beats` work as on the other streams, so Opus also works in `AudioStreamPlaylist` and `AudioStreamInteractive`.

## Import an Opus file

Drop the `.opus` file into the project. The import dock shows the importer **Opus** with `loop`, `loop_offset`, `bpm`, `beat_count` and `bar_beats`. `load()` returns an `AudioStreamOpus`.

![FileSystem dock with an .opus file next to other audio files](images/Opus-Audio/filesystem-audio.png)

![Import dock of an .opus file: importer Opus with Loop, Loop Offset, BPM, Beat Count and Bar Beats](images/Opus-Audio/import-opus.png)

Select the imported file, here `sine_440.opus`, to see the `AudioStreamOpus` in the Inspector: a waveform with a play button, the format line (codec, sample rate, channels, bitrate) and the read-only values; change them in the import dock.

![Inspector of the imported sine_440.opus: waveform and play button, the line Opus 48000 Hz Mono 31 kbit/s, and read-only BPM, Beat Count, Bar Beats, Loop and Loop Offset](images/Opus-Audio/insp-audio-stream-opus.png)

**GDScript**
```gdscript
var music := load("res://music/theme.opus") as AudioStreamOpus
music.loop = true
$Music.stream = music
$Music.play()
```

**C#**
```csharp
var music = GD.Load<AudioStreamOpus>("res://music/theme.opus");
music.Loop = true;
var player = GetNode<AudioStreamPlayer>("Music");
player.Stream = music;
player.Play();
```

**C++ (GDExtension)**
```cpp
Ref<AudioStreamOpus> music = ResourceLoader::get_singleton()->load("res://music/theme.opus");
music->set_loop(true);
player->set_stream(music);
player->play();
```

## Load at runtime

`load()` reads `.opus` files that were never imported: from `user://`, a mod folder, an absolute path or a [path prefix](Path-Prefixes). The result is an `AudioStreamOpus` with the importer's defaults (no loop, no BPM); set the properties after loading. The cache, `ResourceLoader.exists()` and `load_threaded_request()` work as for any resource. A file that is not valid Ogg Opus does not load (`ERR_FILE_CORRUPT`).

**GDScript**
```gdscript
var voice := load("user://downloads/voice.opus") as AudioStreamOpus
voice.loop = true
$Player.stream = voice
$Player.play()
```

**C#**
```csharp
var voice = GD.Load<AudioStreamOpus>("user://downloads/voice.opus");
voice.Loop = true;
var player = GetNode<AudioStreamPlayer>("Player");
player.Stream = voice;
player.Play();
```

**C++ (GDExtension)**
```cpp
Ref<AudioStreamOpus> voice = ResourceLoader::get_singleton()->load("user://downloads/voice.opus");
if (voice.is_valid()) {
	voice->set_loop(true);
	player->set_stream(voice);
	player->play();
}
```

Files under `res://` with a `.import` file keep loading through [ResourceImporterOpus](Class-ResourceImporterOpus), unless the import mode is "Keep File" or "Skip File" ([which files load raw](Loader-Index#load-runtime-files-next-to-imported-ones)).

For data that is not in a file (a download in memory), use the static `load_from_buffer()`; `load_from_file()` reads a path without the cache.

**GDScript**
```gdscript
var from_buffer := AudioStreamOpus.load_from_buffer(downloaded_bytes)
```

**C#**
```csharp
AudioStreamOpus fromBuffer = AudioStreamOpus.LoadFromBuffer(downloadedBytes);
```

**C++ (GDExtension)**
```cpp
Ref<AudioStreamOpus> from_buffer = AudioStreamOpus::load_from_buffer(downloaded_bytes);
```

## Play a stream

Use an `AudioStreamPlayer` (or the 2D and 3D variants). For direct access, `instantiate_playback()` returns an `AudioStreamPlaybackOpus`.

**GDScript**
```gdscript
var playback := stream.instantiate_playback()
playback.start(0.0)
```

**C#**
```csharp
AudioStreamPlayback playback = stream.InstantiatePlayback();
playback.Start(0.0);
```

**C++ (GDExtension)**
```cpp
Ref<AudioStreamPlayback> playback = stream->instantiate_playback();
playback->start(0.0);
```

## Further

**Platforms.** All platforms, including the Web export. Opus decodes in about the same time as Ogg Vorbis but needs more CPU than WAV; use WAV for many short simultaneous sounds.

**Limits**

- The `tags` of a file are read-only metadata; not every file has every tag.
- Opus files cannot be saved (no encoder): `ResourceSaver.save()` to `.opus` fails. "New Resource" does not offer `AudioStreamOpus`, and **Save As** in the editor offers no `.tres` or `.res`; from code, `ResourceSaver.save()` still writes a stream as `.tres` or `.res`.
- `load_from_buffer()` returns a stream with empty `data` (not `null`) for invalid bytes; `load()` returns `null` instead.
- Only Opus in an Ogg container (`.opus`) is read here. Opus inside WebM is played by [VideoStreamWebm](Class-VideoStreamWebm).

Issues: #195 (upstream PR [godotengine/godot#117921](https://github.com/godotengine/godot/pull/117921)), #199
