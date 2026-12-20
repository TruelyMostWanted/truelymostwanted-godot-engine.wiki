# AudioStreamPlaybackPlaylist

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#362](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/362) [!730](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/730)

**Inherits:** [AudioStreamPlayback](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayback.html)

Playback class used for [AudioStreamPlaylist](Class-AudioStreamPlaylist).

> This page lists only what this engine adds to `AudioStreamPlaybackPlaylist`. Everything else is described in the official [AudioStreamPlaybackPlaylist](https://docs.godotengine.org/en/stable/classes/class_audiostreamplaybackplaylist.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [get_current_index](#get_current_index)<br>
&emsp;3.2\. [get_current_stream](#get_current_stream)<br>
&emsp;3.3\. [get_position_in_playlist](#get_position_in_playlist)<br>
&emsp;3.4\. [get_position_in_stream](#get_position_in_stream)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

Playback component of [AudioStreamPlaylist](Class-AudioStreamPlaylist). Handles the playback of multiple [AudioStream](Class-AudioStream)s in sequence.

## Methods

| Version | Return | Signature |
|---|---|---|
| Godot | `int` | [get_current_index](#get_current_index)() const |
| Godot | `AudioStream` | [get_current_stream](#get_current_stream)() const |
| Godot | `float` | [get_position_in_playlist](#get_position_in_playlist)() const |
| Godot | `float` | [get_position_in_stream](#get_position_in_stream)() const |

## Method Descriptions

### get_current_index
`int` **get_current_index**() const

Returns the index in [`AudioStreamPlaylist.streams`](Class-AudioStreamPlaylist#streams) of the track that is playing, or `-1` when the playback is stopped or has ended. The value is updated once per mix block and can be read from any thread without a lock.

### get_current_stream
`AudioStream` **get_current_stream**() const

Returns the stream of the track that is playing, or `null` when the playback is stopped.

### get_position_in_playlist
`float` **get_position_in_playlist**() const

Returns the position in seconds since the start of the playlist, in the current play order (the shuffled order if [`AudioStreamPlaylist.shuffle`](Class-AudioStreamPlaylist#shuffle) is on): the start of the current track plus `get_position_in_stream()`. Updated once per mix block.

### get_position_in_stream
`float` **get_position_in_stream**() const

Returns the position in seconds inside the current track (not inside the whole playlist, see `AudioStreamPlayback.get_playback_position()`). Updated once per mix block.

## Example

**GDScript**
```gdscript
var playback := $Music.get_stream_playback() as AudioStreamPlaybackPlaylist
print(playback.get_current_index())       # Index in AudioStreamPlaylist.streams, -1 when stopped.
print(playback.get_position_in_stream())  # Seconds inside the current track.
```

**C#**
```csharp
var playback = GetNode<AudioStreamPlayer>("Music").GetStreamPlayback() as AudioStreamPlaybackPlaylist;
GD.Print(playback.GetCurrentIndex());      // Index in AudioStreamPlaylist.Streams, -1 when stopped.
GD.Print(playback.GetPositionInStream());  // Seconds inside the current track.
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_stream_playback_playlist.hpp>

using namespace godot;

Ref<AudioStreamPlaybackPlaylist> playback = player->get_stream_playback();
UtilityFunctions::print(playback->get_current_index());
UtilityFunctions::print(playback->get_position_in_stream());
```

## Guides

- [Guide: 362-feature-audio-player-fades-playlist](Audio-Player-Fades-And-Playlists)
