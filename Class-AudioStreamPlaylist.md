# AudioStreamPlaylist

**Inherits:** [AudioStream](Class-AudioStream)

[AudioStream](Class-AudioStream) that includes sub-streams and plays them back like a playlist.

> This page lists only what this engine adds to `AudioStreamPlaylist`. Everything else is described in the official [AudioStreamPlaylist](https://docs.godotengine.org/en/stable/classes/class_audiostreamplaylist.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [fade_time](#fade_time)<br>
&emsp;5.2\. [loop](#loop)<br>
&emsp;5.3\. [shuffle](#shuffle)<br>
&emsp;5.4\. [stream_count](#stream_count)<br>
&emsp;5.5\. [streams](#streams)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_stream](#add_stream)<br>
&emsp;6.2\. [find_stream](#find_stream)<br>
&emsp;6.3\. [get_bpm](#get_bpm)<br>
&emsp;6.4\. [get_list_stream](#get_list_stream)<br>
&emsp;6.5\. [get_stream_index_at](#get_stream_index_at)<br>
&emsp;6.6\. [get_stream_length](#get_stream_length)<br>
&emsp;6.7\. [get_stream_name](#get_stream_name)<br>
&emsp;6.8\. [get_stream_start_time](#get_stream_start_time)<br>
&emsp;6.9\. [insert_stream](#insert_stream)<br>
&emsp;6.10\. [move_stream](#move_stream)<br>
&emsp;6.11\. [remove_stream](#remove_stream)<br>
&emsp;6.12\. [set_list_stream](#set_list_stream)
<!-- /toc -->

## Description

An audio stream that can play back sub-streams in sequence. Streams can be added to the Playlist with `set_list_stream()`, and shuffled with `shuffle`.

**GDScript**
```gdscript
var playlist := AudioStreamPlaylist.new()
playlist.add_stream(load("res://music/forest.ogg"))
playlist.add_stream(load("res://music/river.ogg"))
playlist.insert_stream(0, load("res://music/title.ogg"))
print(playlist.get_stream_name(0)) # Prints "title"
print(playlist.get_stream_start_time(1))
$Music.stream = playlist
$Music.play()
```

**C#**
```csharp
var playlist = new AudioStreamPlaylist();
playlist.AddStream(GD.Load<AudioStream>("res://music/forest.ogg"));
playlist.AddStream(GD.Load<AudioStream>("res://music/river.ogg"));
playlist.InsertStream(0, GD.Load<AudioStream>("res://music/title.ogg"));
GD.Print(playlist.GetStreamName(0)); // Prints "title"
GD.Print(playlist.GetStreamStartTime(1));
var music = GetNode<AudioStreamPlayer>("Music");
music.Stream = playlist;
music.Play();
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_stream_playlist.hpp>
#include <godot_cpp/classes/resource_loader.hpp>

using namespace godot;

Ref<AudioStreamPlaylist> playlist;
playlist.instantiate();
ResourceLoader *loader = ResourceLoader::get_singleton();
playlist->add_stream(loader->load("res://music/forest.ogg"));
playlist->add_stream(loader->load("res://music/river.ogg"));
playlist->insert_stream(0, loader->load("res://music/title.ogg"));
UtilityFunctions::print(playlist->get_stream_name(0)); // Prints "title"
player->set_stream(playlist);
player->play();
```

## Tutorials

- [Guide: 362-feature-audio-player-fades-playlist](Audio-Player-Fades-And-Playlists)

## Properties

| Type | Name | Default |
|---|---|---|
| `float` | [fade_time](#fade_time) | `0.3` |
| `bool` | [loop](#loop) | `true` |
| `bool` | [shuffle](#shuffle) | `false` |
| `int` | [stream_count](#stream_count) |  |
| `AudioStream[]` | [streams](#streams) | `[]` |

## Methods

| Return | Signature |
|---|---|
| `void` | [add_stream](#add_stream)(stream: `AudioStream`) |
| `int` | [find_stream](#find_stream)(stream: `AudioStream`) const |
| `float` | [get_bpm](#get_bpm)() const |
| `AudioStream` | [get_list_stream](#get_list_stream)(stream_index: `int`) const |
| `int` | [get_stream_index_at](#get_stream_index_at)(time: `float`) const |
| `float` | [get_stream_length](#get_stream_length)(index: `int`) const |
| `String` | [get_stream_name](#get_stream_name)(index: `int`) const |
| `float` | [get_stream_start_time](#get_stream_start_time)(index: `int`) const |
| `void` | [insert_stream](#insert_stream)(index: `int`, stream: `AudioStream`) |
| `void` | [move_stream](#move_stream)(from: `int`, to: `int`) |
| `void` | [remove_stream](#remove_stream)(index: `int`) |
| `void` | [set_list_stream](#set_list_stream)(stream_index: `int`, audio_stream: `AudioStream`) |

## Property Descriptions

### fade_time
`float` **fade_time** = `0.3`
- `void set_fade_time(value: float)`
- `float get_fade_time()`

Fade time used when a stream ends, when going to the next one. Streams are expected to have an extra bit of audio after the end to help with fading.

The fade does not change the timeline: [`AudioStream.get_length()`](Class-AudioStream#get_length) of the playlist is the sum of `get_stream_length()`, and each track starts at `get_stream_start_time()`.

### loop
`bool` **loop** = `true`
- `void set_loop(value: bool)`
- `bool has_loop()`

If `true`, the playlist will loop, otherwise the playlist will end when the last stream is finished.

### shuffle
`bool` **shuffle** = `false`
- `void set_shuffle(value: bool)`
- `bool get_shuffle()`

If `true`, the playlist will shuffle each time playback starts and each time it loops.

### stream_count
`int` **stream_count**
- `void set_stream_count(value: int)`
- `int get_stream_count()`

Amount of streams in the playlist. Kept for files saved before `streams` existed; it is no longer stored.

### streams
`AudioStream[]` **streams** = `[]`
- `void set_streams(value: AudioStream[])`
- `AudioStream[] get_streams()`

The streams of the playlist in play order (when `shuffle` is off), at most `MAX_STREAMS`. Entries may be `null`; they are skipped. Changing the list stops running playbacks of this playlist, like `set_list_stream()`.

Files saved with `stream_count` and `stream_0`, `stream_1`, ... still load into this list.

## Method Descriptions

### add_stream
`void` **add_stream**(stream: `AudioStream`)

Appends `stream` to the end of the list. Fails if the list already holds `MAX_STREAMS` streams.

### find_stream
`int` **find_stream**(stream: `AudioStream`) const

Returns the index of `stream` in the list, or `-1` if it is not in the list.

### get_bpm
`float` **get_bpm**() const

Returns the BPM of the playlist, which can vary depending on the clip being played.

### get_list_stream
`AudioStream` **get_list_stream**(stream_index: `int`) const

Returns the stream at playback position index.

### get_stream_index_at
`int` **get_stream_index_at**(time: `float`) const

Returns the index of the stream that plays at `time` seconds from the start of the playlist, in list order (the inverse of `get_stream_start_time()`). With `loop`, times past the end wrap around like a seek; without it they return `-1`, as do negative times and an empty playlist.

### get_stream_length
`float` **get_stream_length**(index: `int`) const

Returns the length in seconds the playlist gives the stream at `index`: `beat_count * 60 / bpm` if the stream has a BPM and a beat count, else its [`AudioStream.get_length()`](Class-AudioStream#get_length). `null` entries have length `0.0`.

### get_stream_name
`String` **get_stream_name**(index: `int`) const

Returns a display name for the stream at `index`: its `Resource.resource_name`, else its file name without extension, else an empty string (built-in streams without a name). Useful for a "now playing" label together with [`AudioStreamPlayer.track_changed`](Class-AudioStreamPlayer#track_changedindex-int-stream-audiostream).

### get_stream_start_time
`float` **get_stream_start_time**(index: `int`) const

Returns the time in seconds at which the stream at `index` starts, in list order: the sum of `get_stream_length()` of the streams before it. Tracks follow each other without overlap; `fade_time` does not shorten this timeline, the previous track fades out over the start of the next one.

### insert_stream
`void` **insert_stream**(index: `int`, stream: `AudioStream`)

Inserts `stream` at `index`; the later streams move one place down. `index` may be the list size to append.

### move_stream
`void` **move_stream**(from: `int`, to: `int`)

Moves the stream at `from` to `to`; the streams in between shift by one place.

### remove_stream
`void` **remove_stream**(index: `int`)

Removes the stream at `index`.

### set_list_stream
`void` **set_list_stream**(stream_index: `int`, audio_stream: `AudioStream`)

Sets the stream at playback position index.
