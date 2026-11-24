# Opus audio

Play `.opus` files: music and sounds with better quality than MP3 or Ogg Vorbis at the same bitrate. Import them in the editor, or load them at runtime from `user://`, a download or a byte buffer. Carried from the upstream Godot pull request [#117921](https://github.com/godotengine/godot/pull/117921).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Import an Opus file](#import-an-opus-file)<br>
3\. [Load at runtime](#load-at-runtime)<br>
4\. [Play a stream](#play-a-stream)<br>
5\. [Platforms](#platforms)<br>
6\. [Limitations](#limitations)
<!-- /toc -->

## How it works

The `opus` module adds [AudioStreamOpus](Class-AudioStreamOpus) (the resource), [AudioStreamPlaybackOpus](Class-AudioStreamPlaybackOpus) (the decoder) and the editor importer [ResourceImporterOpus](Class-ResourceImporterOpus). A `.opus` file in the project is imported like an `.ogg` file; the data stays compressed and is decoded while playing. `loop`, `loop_offset`, `bpm`, `beat_count` and `bar_beats` work as on the other streams, so Opus also works in `AudioStreamPlaylist` and `AudioStreamInteractive`.

## Import an Opus file

Drop the `.opus` file into the project. The import dock shows the importer **Opus** with `loop`, `loop_offset`, `bpm`, `beat_count` and `bar_beats`. `load()` returns an `AudioStreamOpus`.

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

`AudioStreamOpus.load_from_file()` and `load_from_buffer()` are static and return `null` when the data is not valid Opus.

**GDScript**
```gdscript
var from_file := AudioStreamOpus.load_from_file("user://downloads/voice.opus")
var from_buffer := AudioStreamOpus.load_from_buffer(FileAccess.get_file_as_bytes("user://downloads/voice.opus"))
```

**C#**
```csharp
AudioStreamOpus fromFile = AudioStreamOpus.LoadFromFile("user://downloads/voice.opus");
AudioStreamOpus fromBuffer = AudioStreamOpus.LoadFromBuffer(FileAccess.GetFileAsBytes("user://downloads/voice.opus"));
```

**C++ (GDExtension)**
```cpp
Ref<AudioStreamOpus> from_file = AudioStreamOpus::load_from_file("user://downloads/voice.opus");
Ref<AudioStreamOpus> from_buffer = AudioStreamOpus::load_from_buffer(FileAccess::get_file_as_bytes("user://downloads/voice.opus"));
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

## Platforms

All platforms, including the Web export. Opus decodes in about the same time as Ogg Vorbis but needs more CPU than WAV; use WAV for many short simultaneous sounds.

## Limitations

- The `tags` of a file are read-only metadata; not every file has every tag.
- Opus files cannot be saved (no encoder).
- Only Opus in an Ogg container (`.opus`) is read here. Opus inside WebM is played by [VideoStreamWebm](Class-VideoStreamWebm).

Issue: #195 (upstream PR #117921)
