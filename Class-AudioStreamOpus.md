# AudioStreamOpus

**Inherits:** [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A class representing an Opus audio stream.

> Added by this engine (carried from upstream PR [godotengine/godot#117921](https://github.com/godotengine/godot/pull/117921)). Importer: [ResourceImporterOpus](Class-ResourceImporterOpus). Playback: [AudioStreamPlaybackOpus](Class-AudioStreamPlaybackOpus).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
6\. [Method Descriptions](#method-descriptions)
<!-- /toc -->

## Description

A specialized [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) for the Opus format. It loads and plays Opus files and manages looping and other playback properties.

**Runtime loading:** Opus files without an import (in `user://`, a mod folder, at an absolute path or as raw files in a PCK) load with `ResourceLoader.load()` as `AudioStreamOpus`, with the resource cache, `load_threaded_request()` and `exists()`. They use the importer's defaults (`loop` off, no `bpm`). The data stays compressed and is decoded while playing. Invalid files fail with `ERR_FILE_CORRUPT`. Opus files under `res://` with a `.import` file still load through their importer, unless the import mode is "Keep File" or "Skip File".

**Note:** `ResourceSaver.save()` cannot write `.opus` files (no Opus encoder). Save the stream as `.tres` or `.res` instead.

**GDScript**
```gdscript
var stream := load("user://voice.opus") as AudioStreamOpus
stream.loop = true
$Player.stream = stream
$Player.play()
```

**C#**
```csharp
var stream = GD.Load<AudioStreamOpus>("user://voice.opus");
stream.Loop = true;
var player = GetNode<AudioStreamPlayer>("Player");
player.Stream = stream;
player.Play();
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_stream_opus.hpp>
#include <godot_cpp/classes/resource_loader.hpp>

using namespace godot;

Ref<AudioStreamOpus> stream = ResourceLoader::get_singleton()->load("user://voice.opus");
stream->set_loop(true);
player->set_stream(stream);
player->play();
```

## Tutorials

- [Guide: 195-feature-opus-audio](Opus-Audio)
- [Guide: Opus Audio](Opus-Audio#load-at-runtime)

## Properties

| Type | Name | Default |
|---|---|---|
| int | bar_beats | 4 |
| int | beat_count | 0 |
| float | bpm | 0.0 |
| PackedByteArray | data | PackedByteArray() |
| bool | loop | false |
| float | loop_offset | 0.0 |
| Dictionary | tags | {} |

## Methods

| Return | Method |
|---|---|
| AudioStreamOpus | load_from_buffer(stream_data: PackedByteArray) static |
| AudioStreamOpus | load_from_file(path: String) static |

## Property Descriptions

- **bar_beats**: beats in one bar.
- **beat_count**: length of the track in beats; defines the loop end and the length in `AudioStreamPlaylist` and `AudioStreamInteractive`. The file can be longer.
- **bpm**: tempo in beats per minute.
- **data**: the raw Opus data.
- **loop**: play again from `loop_offset` at the end of the track (or of the last beat).
- **loop_offset**: time in seconds where the stream restarts after looping.
- **tags**: user tags from the file, such as `title`, `artist`, `album`, `tracknumber`, `date`. No tag is guaranteed.

## Method Descriptions

- **load_from_buffer(stream_data)**: creates a stream from a buffer that holds Opus data.
- **load_from_file(path)**: creates a stream from an Opus file.
