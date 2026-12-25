# AudioStreamPlayer3D

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#362](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/362) [#322](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/322) [!730](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/730)

**Inherits:** [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html)

Plays positional sound in 3D space.

> This page lists only what this engine adds to `AudioStreamPlayer3D`. Everything else is described in the official [AudioStreamPlayer3D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer3d.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [fade_finished()](#fade_finished)<br>
&emsp;4.2\. [finished()](#finished)<br>
&emsp;4.3\. [playing_changed(playing: `bool`)](#playing_changedplaying-bool)<br>
&emsp;4.4\. [position_changed(position: `float`)](#position_changedposition-float)<br>
&emsp;4.5\. [stream_changed(stream: `AudioStream`)](#stream_changedstream-audiostream)<br>
&emsp;4.6\. [track_changed(index: `int`, stream: `AudioStream`)](#track_changedindex-int-stream-audiostream)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [area_mask](#area_mask)<br>
&emsp;5.2\. [attenuation_filter_cutoff_hz](#attenuation_filter_cutoff_hz)<br>
&emsp;5.3\. [attenuation_filter_db](#attenuation_filter_db)<br>
&emsp;5.4\. [attenuation_model](#attenuation_model)<br>
&emsp;5.5\. [autoplay](#autoplay)<br>
&emsp;5.6\. [bus](#bus)<br>
&emsp;5.7\. [doppler_tracking](#doppler_tracking)<br>
&emsp;5.8\. [emission_angle_degrees](#emission_angle_degrees)<br>
&emsp;5.9\. [emission_angle_enabled](#emission_angle_enabled)<br>
&emsp;5.10\. [emission_angle_filter_attenuation_db](#emission_angle_filter_attenuation_db)<br>
&emsp;5.11\. [max_db](#max_db)<br>
&emsp;5.12\. [max_distance](#max_distance)<br>
&emsp;5.13\. [max_polyphony](#max_polyphony)<br>
&emsp;5.14\. [panning_strength](#panning_strength)<br>
&emsp;5.15\. [pitch_scale](#pitch_scale)<br>
&emsp;5.16\. [playback_type](#playback_type)<br>
&emsp;5.17\. [playing](#playing)<br>
&emsp;5.18\. [position_signal_interval](#position_signal_interval)<br>
&emsp;5.19\. [stream](#stream)<br>
&emsp;5.20\. [stream_paused](#stream_paused)<br>
&emsp;5.21\. [subtitle_path](#subtitle_path)<br>
&emsp;5.22\. [unit_size](#unit_size)<br>
&emsp;5.23\. [volume_db](#volume_db)<br>
&emsp;5.24\. [volume_linear](#volume_linear)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [crossfade_to](#crossfade_to)<br>
&emsp;6.2\. [fade_in](#fade_in)<br>
&emsp;6.3\. [fade_out](#fade_out)<br>
&emsp;6.4\. [get_current_track_index](#get_current_track_index)<br>
&emsp;6.5\. [get_current_track_stream](#get_current_track_stream)<br>
&emsp;6.6\. [get_fade_gain](#get_fade_gain)<br>
&emsp;6.7\. [get_playback_position](#get_playback_position)<br>
&emsp;6.8\. [get_position_in_playlist](#get_position_in_playlist)<br>
&emsp;6.9\. [get_stream_playback](#get_stream_playback)<br>
&emsp;6.10\. [get_track_position](#get_track_position)<br>
&emsp;6.11\. [has_stream_playback](#has_stream_playback)<br>
&emsp;6.12\. [is_fading](#is_fading)<br>
&emsp;6.13\. [play](#play)<br>
&emsp;6.14\. [seek](#seek)<br>
&emsp;6.15\. [stop](#stop)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)<br>
9\. [Planned Changes](#planned-changes)<br>
&emsp;9.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Description

Plays audio with positional sound effects, based on the relative position of the audio listener. Positional effects include distance attenuation, directionality, and the Doppler effect. For greater realism, a low-pass filter is applied to distant sounds. This can be disabled by setting `attenuation_filter_cutoff_hz` to `20500`.

By default, audio is heard from the camera position. This can be changed by adding an [AudioListener3D](https://docs.godotengine.org/en/stable/classes/class_audiolistener3d.html) node to the scene and enabling it by calling `AudioListener3D.make_current()` on it.

See also [AudioStreamPlayer](Class-AudioStreamPlayer) to play a sound non-positionally.

**Note:** Hiding an `AudioStreamPlayer3D` node does not disable its audio output. To temporarily disable an `AudioStreamPlayer3D`'s audio output, set `volume_db` to a very low value like `-100` (which isn't audible to human hearing).

## Properties

| Version | Type | Name |
|---|---|---|
| Godot | `int` | [area_mask](#area_mask) = `0` |
| Godot | `float` | [attenuation_filter_cutoff_hz](#attenuation_filter_cutoff_hz) = `5000.0` |
| Godot | `float` | [attenuation_filter_db](#attenuation_filter_db) = `-24.0` |
| Godot | `AttenuationModel` | [attenuation_model](#attenuation_model) = `0` |
| Godot | `bool` | [autoplay](#autoplay) = `false` |
| Godot | `StringName` | [bus](#bus) = `&"Master"` |
| Godot | `DopplerTracking` | [doppler_tracking](#doppler_tracking) = `0` |
| Godot | `float` | [emission_angle_degrees](#emission_angle_degrees) = `45.0` |
| Godot | `bool` | [emission_angle_enabled](#emission_angle_enabled) = `false` |
| Godot | `float` | [emission_angle_filter_attenuation_db](#emission_angle_filter_attenuation_db) = `-12.0` |
| Godot | `float` | [max_db](#max_db) = `3.0` |
| Godot | `float` | [max_distance](#max_distance) = `0.0` |
| Godot | `int` | [max_polyphony](#max_polyphony) = `1` |
| Godot | `float` | [panning_strength](#panning_strength) = `1.0` |
| Godot | `float` | [pitch_scale](#pitch_scale) = `1.0` |
| Godot | `AudioServer.PlaybackType` | [playback_type](#playback_type) = `0` |
| Godot | `bool` | [playing](#playing) = `false` |
| 0.2.0 | `float` | [position_signal_interval](#position_signal_interval) = `0.0` |
| Godot | `AudioStream` | [stream](#stream) |
| Godot | `bool` | [stream_paused](#stream_paused) = `false` |
| 0.2.0 | `String` | [subtitle_path](#subtitle_path) = `""` |
| Godot | `float` | [unit_size](#unit_size) = `10.0` |
| Godot | `float` | [volume_db](#volume_db) = `0.0` |
| Godot | `float` | [volume_linear](#volume_linear) |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.2.0 | `void` | [crossfade_to](#crossfade_to)(stream: `AudioStream`, duration: `float`, curve: `AudioMixerServer.FadeCurve` = `3`) |
| 0.2.0 | `void` | [fade_in](#fade_in)(duration: `float`, curve: `AudioMixerServer.FadeCurve` = `0`) |
| 0.2.0 | `void` | [fade_out](#fade_out)(duration: `float`, curve: `AudioMixerServer.FadeCurve` = `0`, stop_at_end: `bool` = `true`) |
| 0.2.0 | `int` | [get_current_track_index](#get_current_track_index)() |
| 0.2.0 | `AudioStream` | [get_current_track_stream](#get_current_track_stream)() |
| 0.2.0 | `float` | [get_fade_gain](#get_fade_gain)() const |
| Godot | `float` | [get_playback_position](#get_playback_position)() |
| 0.2.0 | `float` | [get_position_in_playlist](#get_position_in_playlist)() |
| Godot | `AudioStreamPlayback` | [get_stream_playback](#get_stream_playback)() |
| 0.2.0 | `float` | [get_track_position](#get_track_position)() |
| Godot | `bool` | [has_stream_playback](#has_stream_playback)() |
| 0.2.0 | `bool` | [is_fading](#is_fading)() const |
| Godot | `void` | [play](#play)(from_position: `float` = `0.0`) |
| Godot | `void` | [seek](#seek)(to_position: `float`) |
| Godot | `void` | [stop](#stop)() |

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

Emitted when an [AudioStreamPlaylist](Class-AudioStreamPlaylist) starts a track, also when the same track repeats (`loop`, `loop_track`, `shuffle`). `index` is the index in [`AudioStreamPlaylist.streams`](Class-AudioStreamPlaylist#streams). Not emitted for streams without tracks. The signal is emitted on the main thread, at most once per frame.

**GDScript**
```gdscript
func _ready():
	$Music.track_changed.connect(func(index, stream): $NowPlaying.text = stream.resource_name)
```

**C#**
```csharp
public override void _Ready()
{
	GetNode<AudioStreamPlayer3D>("Music").TrackChanged += (index, stream) => GetNode<Label>("NowPlaying").Text = stream.ResourceName;
}
```

## Property Descriptions

### area_mask
`int` **area_mask** = `0`
- `void set_area_mask(value: int)`
- `int get_area_mask()`

Determines which [Area3D](https://docs.godotengine.org/en/stable/classes/class_area3d.html) layers affect the sound for reverb and audio bus effects. Areas can be used to redirect [AudioStream](Class-AudioStream)s so that they play in a certain audio bus. An example of how you might use this is making a "water" area so that sounds played in the water are redirected through an audio bus to make them sound like they are being played underwater.

### attenuation_filter_cutoff_hz
`float` **attenuation_filter_cutoff_hz** = `5000.0`
- `void set_attenuation_filter_cutoff_hz(value: float)`
- `float get_attenuation_filter_cutoff_hz()`

The cutoff frequency of the attenuation low-pass filter, in Hz. A sound above this frequency is attenuated more than a sound below this frequency. To disable this effect, set this to `20500` as this frequency is above the human hearing limit.

### attenuation_filter_db
`float` **attenuation_filter_db** = `-24.0`
- `void set_attenuation_filter_db(value: float)`
- `float get_attenuation_filter_db()`

Amount how much the filter affects the loudness, in decibels.

### attenuation_model
`AttenuationModel` **attenuation_model** = `0`
- `void set_attenuation_model(value: AttenuationModel)`
- `AttenuationModel get_attenuation_model()`

Decides if audio should get quieter with distance linearly, quadratically, logarithmically, or not be affected by distance, effectively disabling attenuation.

### autoplay
`bool` **autoplay** = `false`
- `void set_autoplay(value: bool)`
- `bool is_autoplay_enabled()`

If `true`, audio plays when the AudioStreamPlayer3D node is added to scene tree.

### bus
`StringName` **bus** = `&"Master"`
- `void set_bus(value: StringName)`
- `StringName get_bus()`

The bus on which this audio is playing.

**Note:** When setting this property, keep in mind that no validation is performed to see if the given name matches an existing bus. This is because audio bus layouts might be loaded after this property is set. If this given name can't be resolved at runtime, it will fall back to `"Master"`.

### doppler_tracking
`DopplerTracking` **doppler_tracking** = `0`
- `void set_doppler_tracking(value: DopplerTracking)`
- `DopplerTracking get_doppler_tracking()`

Decides in which step the Doppler effect should be calculated.

**Note:** If `doppler_tracking` is not `DOPPLER_TRACKING_DISABLED` but the current [Camera3D](https://docs.godotengine.org/en/stable/classes/class_camera3d.html)/[AudioListener3D](https://docs.godotengine.org/en/stable/classes/class_audiolistener3d.html) has doppler tracking disabled, the Doppler effect will be heard but will not take the movement of the current listener into account. If accurate Doppler effect is desired, doppler tracking should be enabled on both the `AudioStreamPlayer3D` and the current [Camera3D](https://docs.godotengine.org/en/stable/classes/class_camera3d.html)/[AudioListener3D](https://docs.godotengine.org/en/stable/classes/class_audiolistener3d.html).

### emission_angle_degrees
`float` **emission_angle_degrees** = `45.0`
- `void set_emission_angle(value: float)`
- `float get_emission_angle()`

The angle in which the audio reaches a listener unattenuated.

### emission_angle_enabled
`bool` **emission_angle_enabled** = `false`
- `void set_emission_angle_enabled(value: bool)`
- `bool is_emission_angle_enabled()`

If `true`, the audio should be attenuated according to the direction of the sound.

### emission_angle_filter_attenuation_db
`float` **emission_angle_filter_attenuation_db** = `-12.0`
- `void set_emission_angle_filter_attenuation_db(value: float)`
- `float get_emission_angle_filter_attenuation_db()`

Attenuation factor used if listener is outside of `emission_angle_degrees` and `emission_angle_enabled` is set, in decibels.

### max_db
`float` **max_db** = `3.0`
- `void set_max_db(value: float)`
- `float get_max_db()`

Sets the absolute maximum of the sound level, in decibels.

### max_distance
`float` **max_distance** = `0.0`
- `void set_max_distance(value: float)`
- `float get_max_distance()`

The distance past which the sound can no longer be heard at all. Only has an effect if set to a value greater than `0.0`. `max_distance` works in tandem with `unit_size`. However, unlike `unit_size` whose behavior depends on the `attenuation_model`, `max_distance` always works in a linear fashion. This can be used to prevent the `AudioStreamPlayer3D` from requiring audio mixing when the listener is far away, which saves CPU resources.

### max_polyphony
`int` **max_polyphony** = `1`
- `void set_max_polyphony(value: int)`
- `int get_max_polyphony()`

The maximum number of sounds this node can play at the same time. Playing additional sounds after this value is reached will cut off the oldest sounds.

### panning_strength
`float` **panning_strength** = `1.0`
- `void set_panning_strength(value: float)`
- `float get_panning_strength()`

Scales the panning strength for this node by multiplying the base `ProjectSettings.audio/general/3d_panning_strength` by this factor. If the product is `0.0` then stereo panning is disabled and the volume is the same for all channels. If the product is `1.0` then one of the channels will be muted when the sound is located exactly to the left (or right) of the listener.

Two speaker stereo arrangements implement the [WebAudio standard for StereoPannerNode Panning](https://webaudio.github.io/web-audio-api/#stereopanner-algorithm) where the volume is cosine of half the azimuth angle to the ear.

For other speaker arrangements such as the 5.1 and 7.1 the SPCAP (Speaker-Placement Correction Amplitude) algorithm is implemented.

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

The [AudioStream](Class-AudioStream) resource to be played.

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

### unit_size
`float` **unit_size** = `10.0`
- `void set_unit_size(value: float)`
- `float get_unit_size()`

The factor for the attenuation effect. Higher values make the sound audible over a larger distance.

### volume_db
`float` **volume_db** = `0.0`
- `void set_volume_db(value: float)`
- `float get_volume_db()`

The base sound level before attenuation, in decibels.

### volume_linear
`float` **volume_linear**
- `void set_volume_linear(value: float)`
- `float get_volume_linear()`

The base sound level before attenuation, as a linear value.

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
	GetNode<AudioStreamPlayer3D>("Music").CrossfadeTo(levelMusic, 2.0f);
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

Returns the [AudioStreamPlayback](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayback.html) object associated with this `AudioStreamPlayer3D`.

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

## Example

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
	var music = GetNode<AudioStreamPlayer3D>("Music");
	music.TrackChanged += (index, stream) => GD.Print($"Track {index}: {stream.ResourceName}");
	music.FadeIn(2.0f);
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_stream_player3d.hpp>

using namespace godot;

AudioStreamPlayer3D *music = get_node<AudioStreamPlayer3D>("Music");
music->connect("track_changed", callable_mp(this, &MyNode::_on_track_changed));
music->fade_in(2.0f);
```

## Guides

- [Audio commands on players](Audio-Commands-On-Players)
- [Guide: 362-feature-audio-player-fades-playlist](Audio-Player-Fades-And-Playlists)
- [Subtitle Player](Subtitle-Player)

## Planned Changes

### Version 0.4.0

Features: [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952) (Frozen), [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577) (Frozen), [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `AudioStreamTransitions` | [transitions](#transitions) = `null` |

#### Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Error` | [execute](#execute)(command: `AudioCommand`) |
| 0.4.0 | `Error` | [execute_commands](#execute_commands)(commands: `AudioCommands`) |
| 0.4.0 | `void` | [finish_track](#finish_track)() |
| 0.4.0 | `void` | [play_next_track](#play_next_track)(amount: `int` = 1) |
| 0.4.0 | `void` | [play_previous_track](#play_previous_track)(amount: `int` = 1) |
| 0.4.0 | `void` | [play_track](#play_track)(index: `int`) |
| 0.4.0 | `void` | [restart_track](#restart_track)() |
| 0.4.0 | `void` | [transition_to](#transition_to)(stream: `AudioStream`, transition: `AudioStreamTransition` = null) |

#### Property Descriptions

##### transitions
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952)

`AudioStreamTransitions` **transitions** = `null`
- `void set_transitions(value: AudioStreamTransitions)`
- `AudioStreamTransitions get_transitions()`

The own list of this player. It is asked before the list of the project setting [`audio/transitions/default_list`](Class-AudioStreamTransitions#description). A new list counts for the next change. A playlist that already plays uses it from its next start on. On invalid input: `null` means that only the list of the project is asked.

#### Method Descriptions

##### execute
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589)

`Error` **execute**(command: `AudioCommand`)

Runs `command` on this player. `AudioCommand.channel` is not read, so the same list works here and on the server. Returns `OK` if the player could do it.

- **Playlist moves:** with an [AudioStreamPlaylist](Class-AudioStreamPlaylist) as `stream`, "Play Next", "Play Previous", "Set Queue Index", "Restart Track" and "Finish Track" call `play_next_track()`, `play_previous_track()`, `play_track(queue_index)`, `restart_track()` and `finish_track()`. `fade_time` and `loop_mode` are not read: the playlist decides.
- **Everything else:** as the table of [AudioCommand](Class-AudioCommand#planned-changes) for a player.
- **Threads:** call it from the main thread, as `play()`. Web: nothing differs.

On invalid input, nothing changes:

| Input | Result |
|---|---|
| `null`, a missing `stream_path` or `clip_name`, `pitch_scale` not above 0 | error, `ERR_INVALID_PARAMETER` |
| The player is not in the scene tree | error, `ERR_UNCONFIGURED` |
| A playlist move, but `stream` is no playlist | error that says "needs a playlist", `ERR_UNAVAILABLE` |
| "Enqueue", "Dequeue", "Clear", "Play One Shot" | error that names `AudioMixerServer`, `ERR_UNAVAILABLE` |
| "Stop All" | error that names `AudioStreamPlayerServer`, `ERR_UNAVAILABLE` |
| The stream file is missing or is no audio | error, `ERR_FILE_NOT_FOUND` or `ERR_FILE_UNRECOGNIZED` |

##### execute_commands
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589)

`Error` **execute_commands**(commands: `AudioCommands`)

Runs all commands in order on this player. If one fails, the others still run. Returns `OK` or the first error. `null` gives an error and `ERR_INVALID_PARAMETER`.

Nothing waits: every command runs inside this call, one right after the other, also when the one before started a fade or a transition. So a list holds what happens at one moment. Example: [step 3 of the guide](Audio-Commands-On-Players#3-move-the-playlist).

##### finish_track
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577)

`void` **finish_track**()

Ends the track that plays now. The playlist then does what it does at the end of a track: the change of the list to the next track, a new round with `shuffle`, the first track again with `loop`, or the end of the list.

- **`loop_track` of the playlist is on:** the same track starts again from its start. The old sound is silent within 0.01 seconds first, and `track_changed` comes again.
- **`loop` is off, at the last track:** it fades out over `fade_time`, then the player stops and emits `finished`, as in `play_next_track()`.
- **During a change:** the track that comes in counts as ended. So two calls in a row go two tracks forward.
- **Nothing plays:** the playlist starts with its first track. A paused playlist counts as playing.
- **Paused:** the call counts, and the change comes when the sound goes on.

On invalid input: a `stream` that is no playlist, a playlist without a track that can play, or a player outside the scene tree gives an error and changes nothing.

##### play_next_track
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577)

`void` **play_next_track**(amount: `int` = 1)

Goes `amount` tracks forward in the order in which they really play.

- **`loop` of the playlist is on:** after the last track comes the first one, also if `amount` is larger than the list. With `shuffle`, a new round starts there.
- **`loop` is off:** after the last track the list is over. The track fades out over `fade_time`, then the player stops and emits `finished`.
- **`loop_track` is on:** it still goes to the next track, and that one repeats then.
- **Leads back to the same place in the list:** the track goes on, for example in a list with one track. If this happens only by chance with `shuffle`, the call goes one track further.
- **During a change:** it counts from the track that comes in. So two calls in a row go two tracks forward.
- **Nothing plays:** the playlist starts with its first track, whatever `amount` is. A paused playlist counts as playing.
- **Tracks that cannot play:** empty entries and streams without a length are passed over, as before. They do not count.

On invalid input: with 0, nothing changes. A negative `amount`, a playlist without a track that can play, a `stream` that is no playlist, or a player outside the scene tree gives an error and changes nothing.

##### play_previous_track
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577)

`void` **play_previous_track**(amount: `int` = 1)

Goes `amount` tracks back. With `shuffle`, these are the tracks that were heard before, also in the last round. A call to `play_next_track()` then goes forward through the same tracks again.

- **`loop` is on:** before the first track comes the last one, also if `amount` is larger than the list.
- **`loop` is off:** it stops at the first track. If that one plays already, it goes on.
- **While the last track fades out at the end of the list:** it gets loud again.
- All the rest is as in `play_next_track()`, also on invalid input.

##### play_track
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577)

`void` **play_track**(index: `int`)

Goes to the track at `index` of the playlist, as in [`AudioStreamPlaylist.streams`](Class-AudioStreamPlaylist#streams). If nothing plays, the playlist starts with this track. If the track at this place plays already, it goes on. With `shuffle`, the tracks of the round that were not heard yet still come. On invalid input: an index outside the list, a `stream` that is no playlist, or a player outside the scene tree gives an error and changes nothing. If the track at `index` cannot play, there is one error, and the next track comes.

##### restart_track
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577)

`void` **restart_track**()

Plays the track that plays now again from its start. The old sound is silent within 0.01 seconds, then the track starts. The order stays, also with `shuffle`, and `track_changed` comes again with the same index.

- **During a change:** the track that comes in starts again. The old one still fades out.
- **Nothing plays:** the playlist starts with its first track.
- **Paused:** the call counts, and the track starts again when the sound goes on.

On invalid input: the same as in `finish_track()`.

**The change at a call:**

- **Which one:** the transition that the playlist would use for these two tracks at the end of a track. If none is found, the new track starts at full volume, and the old one fades out over `fade_time`.
- **Start:** at once, not near the end of the old track. A fade out takes at most the time that is left of the old track.
- **No click:** with a cut, or with a `fade_time` of 0, the old track is silent within 0.01 seconds. Then the new one starts.
- **At most two tracks:** if two sound already, the older one is silent within 0.01 seconds first.
- **Back to a track that still fades out:** it gets loud again where it is. It does not start again.
- **Paused:** with `stream_paused` or a paused game, the calls count, and the chosen track comes when the sound goes on.
- **Other fades:** `fade_in()`, `fade_out()`, `crossfade_to()` and `transition_to()` of the player go on and count for the new track too.
- **`max_polyphony` above 1:** the calls count for the playlist that was started last, as `get_current_track_index()` does.
- **Signals:** `track_changed` when the new track starts to sound, also at `restart_track()`. The track information of the player then belongs to it. `stream_changed` and `fade_finished` do not come, and `is_fading()` does not change.
- **`seek()` with `shuffle`:** it mixes the order again, as before. After it, there is no round before.
- **Place:** both tracks keep the place, the distance and the bus of the area.

Use them on the main thread. They work the same on all platforms, also on the web, where playlists are never played as samples.

##### transition_to
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952)

`void` **transition_to**(stream: `AudioStream`, transition: `AudioStreamTransition` = null)

Changes from the stream that plays to `stream`. With `null` as `transition`, the first of these is used:

1. the rule for both streams in `transitions`
2. the rule for both streams in the list of the project
3. `default_transition` of `transitions`
4. `default_transition` of the list of the project
5. a crossfade of one second

Both streams keep the place, the distance and the bus of the area.

- **The old stream in a rule:** the stream that plays. If a fade out still waits for the next stream, it is the one that fades out. A playlist counts with its own file and with the track that plays.
- **Nothing plays:** only rules without an old stream fit. The new stream starts at once. It fades in, or starts at full volume with `MODE_CUT`.
- **The same stream again:** if `stream` plays or waits already, it goes on and does not start again. If it was fading out, it gets loud again.
- **During another change:** everything that sounds starts from the volume it has and follows the new `transition`. With `MODE_CROSSFADE` and `MODE_CUT`, a stream that still fades out comes back where it is. With `MODE_FADE_OUT_IN`, all others get silent first.
- **The property `stream`:** it changes when the new stream starts. With `MODE_FADE_OUT_IN`, that is after the fade out.
- **Playing:** `playing` stays `true` during the whole change, and `playing_changed` is not emitted. It is emitted as usual if nothing played before.
- **Paused:** with `stream_paused` or a paused game, both streams and the change stand still. Afterwards position, volume and a waiting stream go on from the same point. A change that starts in the pause waits until the player goes on. A player with `process_mode` Always is not paused.
- **Other calls:** `play()`, `stop()`, `fade_in()`, `fade_out()`, `crossfade_to()` and setting `stream` drop a stream that waits. `seek()` keeps the change.
- **The old stream ends early:** the new one starts at once. `finished` is not emitted for the old one.
- **Signals:** `stream_changed` when the new stream starts, `fade_finished` when it is at full volume, also after a cut. If nothing has to change, there is no signal. `is_fading()` is `true` until the old stream is silent too.

On invalid input: `null` as `stream`, or a player outside the scene tree, gives an error. Nothing changes, and the old stream goes on.

#### Stream transitions

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952)

The player can change to another stream as an [AudioStreamTransition](Class-AudioStreamTransition) describes it. It finds the transition in its own list or in the list of the project. The tracks of an [AudioStreamPlaylist](Class-AudioStreamPlaylist#planned-changes) use the same lists. `play()`, `crossfade_to()` and all other members stay as they are. Guide: [Stream transitions](Stream-Transitions).

Members: [transitions](#transitions), [transition_to](#transition_to).
**GDScript**
```gdscript
$Waterfall.transition_to(frozen) # Asks the lists.
$Waterfall.transition_to(frozen, to_frozen) # Uses to_frozen.
```

**C#**
```csharp
var player = GetNode<AudioStreamPlayer3D>(path: "Waterfall");
player.TransitionTo(stream: frozen); // Asks the lists.
player.TransitionTo(stream: frozen, transition: toFrozen); // Uses toFrozen.
```

| Question | Decision |
|---|---|
| Why does the same stream not start again, as with `crossfade_to()`? | Two enemies enter the arena, and both call it. To start again, call `play()`. (decided by the agent, 2026-12-20) |
| Why does the rule of the project win over `default_transition` of the player? | A rule was written for these two songs, the other one for all. (decided by me, 2026-12-20) |
| Does `play()` use a list? | No. It starts at once, as before. (decided by me, 2026-12-20) |
| Why `transitions` and not `transition_list`? | Short, and the same word as in the type. (decided by the agent, 2026-12-20) |

#### Next and previous track
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577)

With an [AudioStreamPlaylist](Class-AudioStreamPlaylist) as `stream`, the player can start the track again, go to the previous or the next one, end the track, or go to any other. The buttons of a music player: `[<] [<<] [>>] [>]`. The change sounds as at the end of a track. Guide: [Audio Playlist Navigation](Audio-Playlist-Navigation).

- **Does:** takes the call, checks it, and starts the playlist if nothing plays.
- **Does not:** hold the tracks, or say if the list or one track repeats (that is [AudioStreamPlaylist](Class-AudioStreamPlaylist#next-and-previous-track)), or say how a change sounds (that is [AudioStreamTransition](Class-AudioStreamTransition)).
- **Data model:** [#1583](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1583), `PlaylistOrder` and `PlaylistChange`

Members: [finish_track](#finish_track), [play_next_track](#play_next_track), [play_previous_track](#play_previous_track), [play_track](#play_track), [restart_track](#restart_track).
**GDScript**
```gdscript
$Jukebox.play_next_track() # The next track.
$Jukebox.play_previous_track(2) # Two tracks back.
$Jukebox.play_track(0) # The first track of the list.
$Jukebox.restart_track() # The same track from its start.
$Jukebox.finish_track() # As at the end of the track.
```

**C#**
```csharp
var jukebox = GetNode<AudioStreamPlayer3D>(path: "Jukebox");
jukebox.PlayNextTrack(); // The next track.
jukebox.PlayPreviousTrack(amount: 2); // Two tracks back.
jukebox.PlayTrack(index: 0); // The first track of the list.
jukebox.RestartTrack(); // The same track from its start.
jukebox.FinishTrack(); // As at the end of the track.
```

| Question | Decision |
|---|---|
| Forward and back by an amount, and to any track? | Yes. (decided by me, 2026-12-20) |
| What happens at the ends of the list? | With `loop`, it goes around in both directions. (decided by me, 2026-12-20) |
| Repeat one track? | `loop_track` of the playlist, as the repeat-one button of a music player. It wins over `loop`. Next, previous and `play_track()` still go to another track. (decided by me, 2026-12-20) |
| Why these names? | [VideoStreamPlayer](Class-VideoStreamPlayer#playlists) has the same ones. They begin the same, so the completion lists them together. (decided by the agent, 2026-12-20) |
| Why at the player and not at the playlist? | The playlist is a file, and several players can play it at different places. (decided by the agent, 2026-12-20) |
| Why no cut without a transition, as for films? | A cut in the middle of a song is heard. `fade_time` is there already. (decided by the agent, 2026-12-20) |
| Does back start the same track again? | No, it goes to the track before. `restart_track()` [<] starts the same one again, `finish_track()` [>] ends it. (decided by me, 2026-12-20) |
| Why does a restart not fade? | A fade of a track into itself sounds like an echo. 0.01 seconds is enough against a click. (decided by the agent, 2026-12-20) |
| What does `finish_track()` do during a change? | The track that comes in counts as ended, as two quick calls of `play_next_track()`. (decided by the agent, 2026-12-20) |

#### Audio commands
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589)

The player runs an [AudioCommand](Class-AudioCommand#commands-on-players-and-speakers) on itself, the same way as [`AudioStreamPlayerServer.execute()`](Class-AudioStreamPlayerServer#execute) does for each player that fits. A radio or a jukebox can then keep its actions as data. Guide: [Audio Commands On Players](Audio-Commands-On-Players).

- **Does:** runs one command, or a list in its order, on this player.
- **Does not:** find players by a pattern (that is [AudioStreamPlayerServer](Class-AudioStreamPlayerServer)), or run queues and one-shots (that is [AudioMixerServer](Class-AudioMixerServer)).
- **Data model:** [#1595](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1595), `AudioCommand`

Members: [execute](#execute), [execute_commands](#execute_commands).
**GDScript**
```gdscript
extends AudioStreamPlayer3D

@export var commands: AudioCommands

func _on_next_pressed() -> void:
	execute(commands.find_command(&"next"))
```

**C#**
```csharp
public partial class Jukebox : AudioStreamPlayer3D
{
    [Export] public AudioCommands Commands { get; set; }

    public void OnNextPressed()
    {
        Execute(command: Commands.FindCommand(name: "next"));
    }
}
```
