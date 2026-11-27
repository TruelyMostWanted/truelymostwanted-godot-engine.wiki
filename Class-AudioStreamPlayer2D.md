# AudioStreamPlayer2D

**Inherits:** [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html)

Plays positional sound in 2D space.

> This page lists only what this engine adds to `AudioStreamPlayer2D`. Everything else is described in the official [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [fade_finished()](#fade_finished)<br>
&emsp;5.2\. [finished()](#finished)<br>
&emsp;5.3\. [playing_changed(playing: `bool`)](#playing_changedplaying-bool)<br>
&emsp;5.4\. [position_changed(position: `float`)](#position_changedposition-float)<br>
&emsp;5.5\. [stream_changed(stream: `AudioStream`)](#stream_changedstream-audiostream)<br>
&emsp;5.6\. [track_changed(index: `int`, stream: `AudioStream`)](#track_changedindex-int-stream-audiostream)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [area_mask](#area_mask)<br>
&emsp;6.2\. [attenuation](#attenuation)<br>
&emsp;6.3\. [autoplay](#autoplay)<br>
&emsp;6.4\. [bus](#bus)<br>
&emsp;6.5\. [max_distance](#max_distance)<br>
&emsp;6.6\. [max_polyphony](#max_polyphony)<br>
&emsp;6.7\. [panning_strength](#panning_strength)<br>
&emsp;6.8\. [pitch_scale](#pitch_scale)<br>
&emsp;6.9\. [playback_type](#playback_type)<br>
&emsp;6.10\. [playing](#playing)<br>
&emsp;6.11\. [position_signal_interval](#position_signal_interval)<br>
&emsp;6.12\. [stream](#stream)<br>
&emsp;6.13\. [stream_paused](#stream_paused)<br>
&emsp;6.14\. [subtitle_path](#subtitle_path)<br>
&emsp;6.15\. [volume_db](#volume_db)<br>
&emsp;6.16\. [volume_linear](#volume_linear)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [crossfade_to](#crossfade_to)<br>
&emsp;7.2\. [fade_in](#fade_in)<br>
&emsp;7.3\. [fade_out](#fade_out)<br>
&emsp;7.4\. [get_current_track_index](#get_current_track_index)<br>
&emsp;7.5\. [get_current_track_stream](#get_current_track_stream)<br>
&emsp;7.6\. [get_fade_gain](#get_fade_gain)<br>
&emsp;7.7\. [get_playback_position](#get_playback_position)<br>
&emsp;7.8\. [get_position_in_playlist](#get_position_in_playlist)<br>
&emsp;7.9\. [get_stream_playback](#get_stream_playback)<br>
&emsp;7.10\. [get_track_position](#get_track_position)<br>
&emsp;7.11\. [has_stream_playback](#has_stream_playback)<br>
&emsp;7.12\. [is_fading](#is_fading)<br>
&emsp;7.13\. [play](#play)<br>
&emsp;7.14\. [seek](#seek)<br>
&emsp;7.15\. [stop](#stop)
<!-- /toc -->

## Description

Plays audio that is attenuated with distance to the listener.

By default, audio is heard from the screen center. This can be changed by adding an [AudioListener2D](https://docs.godotengine.org/en/stable/classes/class_audiolistener2d.html) node to the scene and enabling it by calling `AudioListener2D.make_current()` on it.

See also [AudioStreamPlayer](Class-AudioStreamPlayer) to play a sound non-positionally.

**Note:** Hiding an `AudioStreamPlayer2D` node does not disable its audio output. To temporarily disable an `AudioStreamPlayer2D`'s audio output, set `volume_db` to a very low value like `-100` (which isn't audible to human hearing).

**GDScript**
```gdscript
func _ready():
	$Music.track_changed.connect(_on_track_changed)
	$Music.fade_in(2.0)

func _on_track_changed(index, stream):
	print("Track %d: %s" % [index, stream.resource_name])
```

**C#**
```csharp
public override void _Ready()
{
	var music = GetNode<AudioStreamPlayer2D>("Music");
	music.TrackChanged += (index, stream) => GD.Print($"Track {index}: {stream.ResourceName}");
	music.FadeIn(2.0f);
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_stream_player2d.hpp>

using namespace godot;

AudioStreamPlayer2D *music = get_node<AudioStreamPlayer2D>("Music");
music->connect("track_changed", callable_mp(this, &MyNode::_on_track_changed));
music->fade_in(2.0f);
```

## Tutorials

- [Guide: 362-feature-audio-player-fades-playlist](Audio-Player-Fades-And-Playlists)

## Properties

| Type | Name | Default |
|---|---|---|
| `int` | [area_mask](#area_mask) | `0` |
| `float` | [attenuation](#attenuation) | `1.0` |
| `bool` | [autoplay](#autoplay) | `false` |
| `StringName` | [bus](#bus) | `&"Master"` |
| `float` | [max_distance](#max_distance) | `2000.0` |
| `int` | [max_polyphony](#max_polyphony) | `1` |
| `float` | [panning_strength](#panning_strength) | `1.0` |
| `float` | [pitch_scale](#pitch_scale) | `1.0` |
| `AudioServer.PlaybackType` | [playback_type](#playback_type) | `0` |
| `bool` | [playing](#playing) | `false` |
| `float` | [position_signal_interval](#position_signal_interval) | `0.0` |
| `AudioStream` | [stream](#stream) |  |
| `bool` | [stream_paused](#stream_paused) | `false` |
| `String` | [subtitle_path](#subtitle_path) | `""` |
| `float` | [volume_db](#volume_db) | `0.0` |
| `float` | [volume_linear](#volume_linear) |  |

## Methods

| Return | Signature |
|---|---|
| `void` | [crossfade_to](#crossfade_to)(stream: `AudioStream`, duration: `float`, curve: `AudioMixerServer.FadeCurve` = `3`) |
| `void` | [fade_in](#fade_in)(duration: `float`, curve: `AudioMixerServer.FadeCurve` = `0`) |
| `void` | [fade_out](#fade_out)(duration: `float`, curve: `AudioMixerServer.FadeCurve` = `0`, stop_at_end: `bool` = `true`) |
| `int` | [get_current_track_index](#get_current_track_index)() |
| `AudioStream` | [get_current_track_stream](#get_current_track_stream)() |
| `float` | [get_fade_gain](#get_fade_gain)() const |
| `float` | [get_playback_position](#get_playback_position)() |
| `float` | [get_position_in_playlist](#get_position_in_playlist)() |
| `AudioStreamPlayback` | [get_stream_playback](#get_stream_playback)() |
| `float` | [get_track_position](#get_track_position)() |
| `bool` | [has_stream_playback](#has_stream_playback)() |
| `bool` | [is_fading](#is_fading)() const |
| `void` | [play](#play)(from_position: `float` = `0.0`) |
| `void` | [seek](#seek)(to_position: `float`) |
| `void` | [stop](#stop)() |

## Signals

### fade_finished()

Emitted when a fade started by `fade_in()`, `fade_out()` or `crossfade_to()` has reached its target gain.

### finished()

Emitted when the audio stops playing.

### playing_changed(playing: `bool`)

Emitted when the player starts playing (`play()`, also when `crossfade_to()` or `fade_in()` start it), stops (`stop()`, `fade_out()` with stop at the end, or setting a new stream), finishes (before `finished`), or is paused or resumed (`stream_paused`, also when the scene tree pauses it). `playing` is the new state. It is not emitted for the internal restart of `seek()` or of a monophonic stream. It is emitted after playback started, so `playing` is already `true` in a handler.

### position_changed(position: `float`)

Emitted every `position_signal_interval` seconds while playing, with the value of `get_track_position()`. Off by default.

### stream_changed(stream: `AudioStream`)

Emitted when `stream` is set to a different stream, also by `crossfade_to()`.

### track_changed(index: `int`, stream: `AudioStream`)

Emitted when an [AudioStreamPlaylist](Class-AudioStreamPlaylist) starts a track, also when the same track repeats (loop, shuffle). `index` is the index in [`AudioStreamPlaylist.streams`](Class-AudioStreamPlaylist#streams). Not emitted for streams without tracks. The signal is emitted on the main thread, at most once per frame.

**GDScript**
```gdscript
func _ready():
	$Music.track_changed.connect(func(index, stream): $NowPlaying.text = stream.resource_name)
```

**C#**
```csharp
public override void _Ready()
{
	GetNode<AudioStreamPlayer2D>("Music").TrackChanged += (index, stream) => GetNode<Label>("NowPlaying").Text = stream.ResourceName;
}
```

## Property Descriptions

### area_mask
`int` **area_mask** = `0`
- `void set_area_mask(value: int)`
- `int get_area_mask()`

Determines which [Area2D](https://docs.godotengine.org/en/stable/classes/class_area2d.html) layers affect the sound for reverb and audio bus effects. Areas can be used to redirect [AudioStream](Class-AudioStream)s so that they play in a certain audio bus. An example of how you might use this is making a "water" area so that sounds played in the water are redirected through an audio bus to make them sound like they are being played underwater.

### attenuation
`float` **attenuation** = `1.0`
- `void set_attenuation(value: float)`
- `float get_attenuation()`

The volume is attenuated over distance with this as an exponent.

### autoplay
`bool` **autoplay** = `false`
- `void set_autoplay(value: bool)`
- `bool is_autoplay_enabled()`

If `true`, audio plays when added to scene tree.

### bus
`StringName` **bus** = `&"Master"`
- `void set_bus(value: StringName)`
- `StringName get_bus()`

Bus on which this audio is playing.

**Note:** When setting this property, keep in mind that no validation is performed to see if the given name matches an existing bus. This is because audio bus layouts might be loaded after this property is set. If this given name can't be resolved at runtime, it will fall back to `"Master"`.

### max_distance
`float` **max_distance** = `2000.0`
- `void set_max_distance(value: float)`
- `float get_max_distance()`

Maximum distance from which audio is still hearable.

### max_polyphony
`int` **max_polyphony** = `1`
- `void set_max_polyphony(value: int)`
- `int get_max_polyphony()`

The maximum number of sounds this node can play at the same time. Playing additional sounds after this value is reached will cut off the oldest sounds.

### panning_strength
`float` **panning_strength** = `1.0`
- `void set_panning_strength(value: float)`
- `float get_panning_strength()`

Scales the panning strength for this node by multiplying the base `ProjectSettings.audio/general/2d_panning_strength` with this factor. Higher values will pan audio from left to right more dramatically than lower values.

### pitch_scale
`float` **pitch_scale** = `1.0`
- `void set_pitch_scale(value: float)`
- `float get_pitch_scale()`

The pitch and the tempo of the audio, as a multiplier of the audio sample's sample rate.

### playback_type
`AudioServer.PlaybackType` **playback_type** = `0`
- `void set_playback_type(value: AudioServer.PlaybackType)`
- `AudioServer.PlaybackType get_playback_type()`

**Experimental:** May change or be removed..

The playback type of the stream player. If set other than to the default value, it will force that playback type.

### playing
`bool` **playing** = `false`
- `void set_playing(value: bool)`
- `bool is_playing()`

If `true`, audio is playing or is queued to be played (see `play()`).

### position_signal_interval
`float` **position_signal_interval** = `0.0`
- `void set_position_signal_interval(value: float)`
- `float get_position_signal_interval()`

Interval in seconds at which `position_changed` is emitted while playing. `0.0` turns the signal off and costs nothing per frame.

### stream
`AudioStream` **stream**
- `void set_stream(value: AudioStream)`
- `AudioStream get_stream()`

The [AudioStream](Class-AudioStream) object to be played.

### stream_paused
`bool` **stream_paused** = `false`
- `void set_stream_paused(value: bool)`
- `bool get_stream_paused()`

If `true`, the playback is paused. You can resume it by setting `stream_paused` to `false`.

### subtitle_path
`String` **subtitle_path** = `""`
- `void set_subtitle_path(value: String)`
- `String get_subtitle_path()`

Overrides [`AudioStream.subtitle_path`](Class-AudioStream#subtitle_path) of the `stream` for a [SubtitlePlayer](Class-SubtitlePlayer) that syncs with this player. If empty, the [SubtitlePlayer](Class-SubtitlePlayer) uses the subtitle of the stream. This is only a path: nothing is loaded until a [SubtitlePlayer](Class-SubtitlePlayer) uses it.

### volume_db
`float` **volume_db** = `0.0`
- `void set_volume_db(value: float)`
- `float get_volume_db()`

Base volume before attenuation, in decibels.

### volume_linear
`float` **volume_linear**
- `void set_volume_linear(value: float)`
- `float get_volume_linear()`

Base volume before attenuation, as a linear value.

**Note:** This member modifies `volume_db` for convenience. The returned value is equivalent to the result of `db_to_linear()` on `volume_db`. Setting this member is equivalent to setting `volume_db` to the result of `linear_to_db()` on a value.

## Method Descriptions

### crossfade_to
`void` **crossfade_to**(stream: `AudioStream`, duration: `float`, curve: `AudioMixerServer.FadeCurve` = `3`)

Replaces `stream` with `stream` and crossfades to it over `duration` seconds: the playbacks of the current stream fade out from their gain and stop at the end, while `stream` starts at gain `0.0` and fades in. Emits `stream_changed` at once and `fade_finished` when the new stream has faded in. If the player is not playing, this sets the stream and calls `fade_in()`.

The fading-out playbacks do not count for `max_polyphony`, do not emit `finished`, and stop together with `stop()` or when the new stream ends first. `stream` must not be `null`; use `fade_out()` to fade to silence.

**GDScript**
```gdscript
func _on_level_started(level_music):
	$Music.crossfade_to(level_music, 2.0)
```

**C#**
```csharp
private void OnLevelStarted(AudioStream levelMusic)
{
	GetNode<AudioStreamPlayer2D>("Music").CrossfadeTo(levelMusic, 2.0f);
}
```

### fade_in
`void` **fade_in**(duration: `float`, curve: `AudioMixerServer.FadeCurve` = `0`)

Raises the fade gain to `1.0` over `duration` seconds and emits `fade_finished` at the end. If the player is not playing, playback starts from the beginning at gain `0.0`, so the first audio block is silent.

The fade gain multiplies the volume of the playbacks on top of `volume_db`, which keeps its value. The gain is updated once per frame and [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html) ramps it over each mix block, so fades do not click. A `duration` of `0.0` applies the gain in the next frame.

### fade_out
`void` **fade_out**(duration: `float`, curve: `AudioMixerServer.FadeCurve` = `0`, stop_at_end: `bool` = `true`)

Lowers the fade gain to `0.0` over `duration` seconds and emits `fade_finished` at the end. If `stop_at_end` is `true`, playback stops when the fade ends; otherwise it keeps playing muted until `fade_in()` or `play()`. Does nothing if the player has no playback.

### get_current_track_index
`int` **get_current_track_index**()

Returns the index of the track that is playing in the list of an [AudioStreamPlaylist](Class-AudioStreamPlaylist) (as in [`AudioStreamPlaylist.streams`](Class-AudioStreamPlaylist#streams)), `0` for other streams, or `-1` if the player has no playback or the playlist has ended.

### get_current_track_stream
`AudioStream` **get_current_track_stream**()

Returns the stream of the track that is playing: an entry of an [AudioStreamPlaylist](Class-AudioStreamPlaylist), or `stream` itself for other streams. Returns `null` if the player has no playback.

### get_fade_gain
`float` **get_fade_gain**() const

Returns the current fade gain, from `0.0` to `1.0`. It is `1.0` unless `fade_in()`, `fade_out()` or `crossfade_to()` changed it, and `play()` resets it to `1.0`.

### get_playback_position
`float` **get_playback_position**()

Returns the position in the [AudioStream](Class-AudioStream).

### get_position_in_playlist
`float` **get_position_in_playlist**()

Returns the position in seconds since the start of an [AudioStreamPlaylist](Class-AudioStreamPlaylist), in the current play order (with [`AudioStreamPlaylist.shuffle`](Class-AudioStreamPlaylist#shuffle), the shuffled order), or `get_playback_position()` for other streams. Returns `0.0` if the player has no playback.

To jump to a time in the playlist, use `seek()`: the playlist finds the track at that time and starts it at the offset. A seek reshuffles a shuffled playlist. To start a given track (without shuffle), seek to [`AudioStreamPlaylist.get_stream_start_time()`](Class-AudioStreamPlaylist#get_stream_start_time).

### get_stream_playback
`AudioStreamPlayback` **get_stream_playback**()

Returns the [AudioStreamPlayback](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayback.html) object associated with this `AudioStreamPlayer2D`.

### get_track_position
`float` **get_track_position**()

Returns the position in seconds inside the current track of an [AudioStreamPlaylist](Class-AudioStreamPlaylist), or `get_playback_position()` for other streams. Returns `0.0` if the player has no playback.

### has_stream_playback
`bool` **has_stream_playback**()

Returns whether the [AudioStreamPlayer](Class-AudioStreamPlayer) can return the [AudioStreamPlayback](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayback.html) object or not.

### is_fading
`bool` **is_fading**() const

Returns `true` while a fade or the fade-out part of a crossfade is running.

### play
`void` **play**(from_position: `float` = `0.0`)

Queues the audio to play on the next physics frame, from the given position `from_position`, in seconds.

### seek
`void` **seek**(to_position: `float`)

Sets the position from which audio will be played, in seconds.

### stop
`void` **stop**()

Stops the audio.
