# AudioStreamOpus

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#199](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/199)

**Inherits:** [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A class representing an Opus audio stream.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [bar_beats](#bar_beats)<br>
&emsp;4.2\. [beat_count](#beat_count)<br>
&emsp;4.3\. [bpm](#bpm)<br>
&emsp;4.4\. [data](#data)<br>
&emsp;4.5\. [loop](#loop)<br>
&emsp;4.6\. [loop_offset](#loop_offset)<br>
&emsp;4.7\. [tags](#tags)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [load_from_buffer](#load_from_buffer)<br>
&emsp;5.2\. [load_from_file](#load_from_file)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

The AudioStreamOpus class is a specialized [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) for handling Opus file formats. It offers functionality for loading and playing back Opus files, as well as managing looping and other playback properties. More info can be found in [ResourceImporterOpus](Class-ResourceImporterOpus).

**Runtime loading:** Opus files without an import (for example in `user://`, in a mod folder, at an absolute path or in a PCK as raw files) are loaded with [`ResourceLoader.load()`](Class-ResourceLoader#load) as `AudioStreamOpus`, with the resource cache, [`ResourceLoader.load_threaded_request()`](Class-ResourceLoader#load_threaded_request) and [`ResourceLoader.exists()`](https://docs.godotengine.org/en/latest/classes/class_resourceloader.html#class-resourceloader-method-exists). They use the default import options (`loop` off, no `bpm`); set the properties after loading if needed. The data stays compressed and is decoded while playing. Files that are not valid Ogg Opus data fail to load with `ERR_FILE_CORRUPT`. Opus files under `res://` that have a `.import` file are still loaded through their importer, unless the import mode is "Keep File" or "Skip File".

**Note:** [`ResourceSaver.save()`](Class-ResourceSaver#save) cannot write `.opus` files, because the engine has no Opus encoder. Save the stream as `.tres` or `.res` instead.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `int` | [bar_beats](#bar_beats) | `4` |
| 0.1.0 | `int` | [beat_count](#beat_count) | `0` |
| 0.1.0 | `float` | [bpm](#bpm) | `0.0` |
| 0.1.0 | `PackedByteArray` | [data](#data) | `PackedByteArray()` |
| 0.1.0 | `bool` | [loop](#loop) | `false` |
| 0.1.0 | `float` | [loop_offset](#loop_offset) | `0.0` |
| 0.1.0 | `Dictionary` | [tags](#tags) | `{}` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `AudioStreamOpus` | [load_from_buffer](#load_from_buffer)(stream_data: `PackedByteArray`) static |
| 0.1.0 | `AudioStreamOpus` | [load_from_file](#load_from_file)(path: `String`) static |

## Property Descriptions

### bar_beats
`int` **bar_beats** = `4`
- `void set_bar_beats(value: int)`
- `int get_bar_beats()`

The number of beats within a single bar in the audio track.

### beat_count
`int` **beat_count** = `0`
- `void set_beat_count(value: int)`
- `int get_beat_count()`

The length of the audio track, in beats. The actual duration of the audio file might be longer than what is indicated by this property. It defines the end of the audio for looping, [AudioStreamPlaylist](https://docs.godotengine.org/en/stable/classes/class_audiostreamplaylist.html), and [AudioStreamInteractive](https://docs.godotengine.org/en/stable/classes/class_audiostreaminteractive.html).

### bpm
`float` **bpm** = `0.0`
- `void set_bpm(value: float)`
- `float get_bpm()`

The tempo of the audio track, measured in beats per minute.

### data
`PackedByteArray` **data** = `PackedByteArray()`
- `void set_data(value: PackedByteArray)`
- `PackedByteArray get_data()`

Contains the raw Opus data for this stream.

### loop
`bool` **loop** = `false`
- `void set_loop(value: bool)`
- `bool has_loop()`

If `true`, the stream will play again from the specified `loop_offset` once it reaches the end of the audio track, or once it reaches the end of the last beat according to the amount specified in `beat_count`. Useful for ambient sounds and background music.

### loop_offset
`float` **loop_offset** = `0.0`
- `void set_loop_offset(value: float)`
- `float get_loop_offset()`

Time in seconds at which the stream starts after being looped.

### tags
`Dictionary` **tags** = `{}`
- `void set_tags(value: Dictionary)`
- `Dictionary get_tags()`

Contains user-defined tags if found in the Opus data.

Commonly used tags include `title`, `artist`, `album`, `tracknumber`, and `date` (`date` does not have a standard date format).

**Note:** No tag is *guaranteed* to be present in every file, so make sure to account for the keys not always existing.

## Method Descriptions

### load_from_buffer
`AudioStreamOpus` **load_from_buffer**(stream_data: `PackedByteArray`) static

Creates a new `AudioStreamOpus` instance from the given buffer. The buffer must contain Opus data.

### load_from_file
`AudioStreamOpus` **load_from_file**(path: `String`) static

Creates a new `AudioStreamOpus` instance from the given file path. The file must be in Opus format.

## Example

**GDScript**
```gdscript
var voice = ResourceLoader.load("user://voices/greeting.opus") as AudioStreamOpus
voice.loop = false
$AudioStreamPlayer.stream = voice
$AudioStreamPlayer.play()
```

**C#**
```csharp
var voice = ResourceLoader.Load<AudioStreamOpus>("user://voices/greeting.opus");
voice.Loop = false;
GetNode<AudioStreamPlayer>("AudioStreamPlayer").Stream = voice;
GetNode<AudioStreamPlayer>("AudioStreamPlayer").Play();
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

## Guides

- [Audio files](Audio-Files)
- [Audio Stream Track Info](Audio-Track-Information)
- [Guide: 195-feature-opus-audio](Opus-Audio)
- [Guide: Opus Audio](Opus-Audio#load-at-runtime)
