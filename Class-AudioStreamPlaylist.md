# AudioStreamPlaylist

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#362](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/362) [!730](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/730)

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
&emsp;6.12\. [set_list_stream](#set_list_stream)<br>
7\. [Planned Changes](#planned-changes)<br>
&emsp;7.1\. [Planned Properties](#planned-properties)<br>
&emsp;7.2\. [Planned Property Descriptions](#planned-property-descriptions)<br>
&emsp;7.3\. [Stream transitions](#stream-transitions)<br>
&emsp;7.4\. [Next and previous track](#next-and-previous-track)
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

| Version | Type | Name |
|---|---|---|
| Godot | `float` | [fade_time](#fade_time) = `0.3` |
| Godot | `bool` | [loop](#loop) = `true` |
| Godot | `bool` | [shuffle](#shuffle) = `false` |
| Godot | `int` | [stream_count](#stream_count) |
| 0.2.0 | `AudioStream[]` | [streams](#streams) = `[]` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.2.0 | `void` | [add_stream](#add_stream)(stream: `AudioStream`) |
| 0.2.0 | `int` | [find_stream](#find_stream)(stream: `AudioStream`) const |
| Godot | `float` | [get_bpm](#get_bpm)() const |
| Godot | `AudioStream` | [get_list_stream](#get_list_stream)(stream_index: `int`) const |
| 0.2.0 | `int` | [get_stream_index_at](#get_stream_index_at)(time: `float`) const |
| 0.2.0 | `float` | [get_stream_length](#get_stream_length)(index: `int`) const |
| 0.2.0 | `String` | [get_stream_name](#get_stream_name)(index: `int`) const |
| 0.2.0 | `float` | [get_stream_start_time](#get_stream_start_time)(index: `int`) const |
| 0.2.0 | `void` | [insert_stream](#insert_stream)(index: `int`, stream: `AudioStream`) |
| 0.2.0 | `void` | [move_stream](#move_stream)(from: `int`, to: `int`) |
| 0.2.0 | `void` | [remove_stream](#remove_stream)(index: `int`) |
| Godot | `void` | [set_list_stream](#set_list_stream)(stream_index: `int`, audio_stream: `AudioStream`) |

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

## Planned Changes

Planned for [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952) (Frozen), [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577) (Planned). When a feature is released, its rows and texts move into the sections above.

### Planned Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [loop_track](#loop_track) = `false` |

### Planned Property Descriptions

#### loop_track

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577)

`bool` **loop_track** = `false`
- `void set_loop_track(value: bool)`
- `bool has_loop_track()`

If `true`, the track that plays starts again at its end, and `finish_track()` starts it again at once. Next, previous and `play_track()` still go to another track, which then repeats. It wins over `loop`, and the round of `shuffle` stays. Changed while a track plays: counts at the end of this track.

### Stream transitions
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952)

The tracks of a playlist can flow into each other. The player looks for an [AudioStreamTransition](Class-AudioStreamTransition) between two tracks, in its own list and in the list of the project, in the order of [`transition_to()`](Class-AudioStreamPlayer#planned-changes). No name is new. Guide: [Stream transitions](Stream-Transitions).

| Transition found | Old track | Next track |
|---|---|---|
| `MODE_CROSSFADE` | fades out in its last `fade_out_duration` seconds | starts at the beginning of that fade |
| `MODE_FADE_OUT_IN` | fades out in its last `fade_out_duration` seconds | starts when the old one ends, and fades in |
| `MODE_CUT` | plays to its end, without `fade_time` | starts then, at full volume |
| none | as before, with `fade_time` | as before |

- **Short tracks:** each fade takes at most half of the shorter of the two tracks. So at most two tracks sound together.
- **Length:** the end of a track is `get_stream_length()`. A track with a loop of its own is played once, as before. A track without a known length, such as an `AudioStreamInteractive`, has no transition.
- **Shuffle and loop:** the change from the last to the first track works like every other. Without `loop`, the last track just ends.
- **Repeat one track:** with `loop_track`, a track starts again at its end, from its start and without a fade, as a stream with a loop of its own. No transition runs.
- **The same track again:** it goes on as before, without a transition.
- **`track_changed`:** comes when the next track starts to sound. The track information of the player then belongs to the next track.
- **Other signals:** `stream_changed` and `fade_finished` do not come between tracks, and `is_fading()` stays `false`.
- **Times:** `get_length()`, `get_stream_start_time()` and `get_stream_index_at()` stay as they are, without overlap. At a crossfade, the position in the playlist jumps forward by the overlap.
- **Seek:** it ends a running change. In the last seconds of a track, the fade takes the time that is left.
- **Edited while it plays:** transitions and lists are read when the playlist starts. Later edits count from its next start on.
- **Other players of a playlist:** `AudioMixerServer` and playlists inside another stream use `fade_time`, as before.

| Question | Decision |
|---|---|
| May the next song start before the old one ends? | Yes, but only if a transition was found. (decided by me, 2026-12-20) |
| Why do the start times not get shorter? | The playlist does not know the list of its player. And `seek()` would mean another place for each player. (decided by the agent, 2026-12-20) |
| Why is a fade cut to half of the shorter track? | Otherwise a third song could start while two still sound. (decided by the agent, 2026-12-20) |

### Next and previous track
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577)

A script can start the track again, go to the previous or next one, end the track, or go to any other. The calls are at the players, because one playlist can play in several of them: [`restart_track()`, `play_previous_track()`, `play_next_track()`, `finish_track()` and `play_track()`](Class-AudioStreamPlayer#next-and-previous-track). [`AudioStreamPlayerServer`](Class-AudioStreamPlayerServer#planned-changes) has them for many players. No name is new here. Guide: [Audio Playlist Navigation](Audio-Playlist-Navigation).

- **Does:** holds the tracks, and says if their order is random, if the list repeats and if one track repeats.
- **Does not:** know which track plays. Each player has its own place in the list.

| Property | Meaning for these calls |
|---|---|
| `loop` | On: next goes from the last track to the first one, and previous from the first to the last. Off: next and `finish_track()` end the list after its last track, and previous stops at the first one. |
| `loop_track` (new) | On: the track that plays starts again at its end, and `finish_track()` starts it again at once. Next, previous and `play_track()` still go to another track, which then repeats. It wins over `loop`, and the round of `shuffle` stays. Changed while a track plays: counts at the end of this track. |
| `shuffle` | Next and previous follow the order that is heard. The round before is remembered, so previous leads back into it. A restart keeps the order. |
| `fade_time` | The old track fades out over it, if no transition is found. With 0, the old track is silent within 0.01 seconds, so nothing clicks. |
| `streams` | Changing the list still stops the players that play it. The next call starts it again. |

Members: [loop_track](#loop_track).

- **Empty entries and streams without a length:** passed over in both directions. They do not count.
- **A playlist in a playlist:** counts as one track. The calls go through the outer list.
- **`AudioMixerServer`:** its `play_next()` and `play_previous()` go through the queue of a channel, not through a playlist in it.

**GDScript**
```gdscript
var songs := preload("res://music/radio.tres") as AudioStreamPlaylist
songs.loop = true
$Radio.stream = songs
$Radio.play_previous_track() # Nothing plays yet: starts with the first track.
$Radio.play_previous_track() # Goes to the last track.
```

**C#**
```csharp
var songs = GD.Load<AudioStreamPlaylist>(path: "res://music/radio.tres");
songs.Loop = true;
var radio = GetNode<AudioStreamPlayer>(path: "Radio");
radio.Stream = songs;
radio.PlayPreviousTrack(); // Nothing plays yet: starts with the first track.
radio.PlayPreviousTrack(); // Goes to the last track.
```

| Question | Decision |
|---|---|
| Is there a new setting for going around? | No. `loop` says already that the list has no end, and `shuffle` the random order. Films use the same names, with `loop_track` too. (decided by me, 2026-12-20) |
| Is there a setting to repeat one track? | Yes, `loop_track`, default `false`, as for films. Both on: `loop_track` wins. (decided by me, 2026-12-20) |
| How does one track repeat? | From its start without a fade. A fade of a track into itself sounds like an echo. (decided by the agent, 2026-12-20) |
| Why `has_loop_track()`? | The getter of `loop` is `has_loop()`, so both read alike. (decided by the agent, 2026-12-20) |
| Can a new random round begin with the track that plays? | Not after a call. Otherwise "next" would seem to do nothing. At the normal end of a track it stays as before. (decided by the agent, 2026-12-20) |
