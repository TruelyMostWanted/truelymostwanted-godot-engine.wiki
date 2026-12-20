# AudioStreamPlayer3D

> [!IMPORTANT]
> **EXTENDED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#362](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/362) [#322](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/322)

**Inherits:** [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html)

Plays positional sound in 3D space.

> This page lists only what this engine adds to `AudioStreamPlayer3D`. Everything else is described in the official [AudioStreamPlayer3D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer3d.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Planned changes](#planned-changes)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Methods](#methods)<br>
6\. [Signals](#signals)<br>
&emsp;6.1\. [fade_finished()](#fade_finished)<br>
&emsp;6.2\. [finished()](#finished)<br>
&emsp;6.3\. [playing_changed(playing: `bool`)](#playing_changedplaying-bool)<br>
&emsp;6.4\. [position_changed(position: `float`)](#position_changedposition-float)<br>
&emsp;6.5\. [stream_changed(stream: `AudioStream`)](#stream_changedstream-audiostream)<br>
&emsp;6.6\. [track_changed(index: `int`, stream: `AudioStream`)](#track_changedindex-int-stream-audiostream)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [area_mask](#area_mask)<br>
&emsp;7.2\. [attenuation_filter_cutoff_hz](#attenuation_filter_cutoff_hz)<br>
&emsp;7.3\. [attenuation_filter_db](#attenuation_filter_db)<br>
&emsp;7.4\. [attenuation_model](#attenuation_model)<br>
&emsp;7.5\. [autoplay](#autoplay)<br>
&emsp;7.6\. [bus](#bus)<br>
&emsp;7.7\. [doppler_tracking](#doppler_tracking)<br>
&emsp;7.8\. [emission_angle_degrees](#emission_angle_degrees)<br>
&emsp;7.9\. [emission_angle_enabled](#emission_angle_enabled)<br>
&emsp;7.10\. [emission_angle_filter_attenuation_db](#emission_angle_filter_attenuation_db)<br>
&emsp;7.11\. [max_db](#max_db)<br>
&emsp;7.12\. [max_distance](#max_distance)<br>
&emsp;7.13\. [max_polyphony](#max_polyphony)<br>
&emsp;7.14\. [panning_strength](#panning_strength)<br>
&emsp;7.15\. [pitch_scale](#pitch_scale)<br>
&emsp;7.16\. [playback_type](#playback_type)<br>
&emsp;7.17\. [playing](#playing)<br>
&emsp;7.18\. [position_signal_interval](#position_signal_interval)<br>
&emsp;7.19\. [stream](#stream)<br>
&emsp;7.20\. [stream_paused](#stream_paused)<br>
&emsp;7.21\. [subtitle_path](#subtitle_path)<br>
&emsp;7.22\. [unit_size](#unit_size)<br>
&emsp;7.23\. [volume_db](#volume_db)<br>
&emsp;7.24\. [volume_linear](#volume_linear)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [crossfade_to](#crossfade_to)<br>
&emsp;8.2\. [fade_in](#fade_in)<br>
&emsp;8.3\. [fade_out](#fade_out)<br>
&emsp;8.4\. [get_current_track_index](#get_current_track_index)<br>
&emsp;8.5\. [get_current_track_stream](#get_current_track_stream)<br>
&emsp;8.6\. [get_fade_gain](#get_fade_gain)<br>
&emsp;8.7\. [get_playback_position](#get_playback_position)<br>
&emsp;8.8\. [get_position_in_playlist](#get_position_in_playlist)<br>
&emsp;8.9\. [get_stream_playback](#get_stream_playback)<br>
&emsp;8.10\. [get_track_position](#get_track_position)<br>
&emsp;8.11\. [has_stream_playback](#has_stream_playback)<br>
&emsp;8.12\. [is_fading](#is_fading)<br>
&emsp;8.13\. [play](#play)<br>
&emsp;8.14\. [seek](#seek)<br>
&emsp;8.15\. [stop](#stop)
<!-- /toc -->

## Description

Plays audio with positional sound effects, based on the relative position of the audio listener. Positional effects include distance attenuation, directionality, and the Doppler effect. For greater realism, a low-pass filter is applied to distant sounds. This can be disabled by setting `attenuation_filter_cutoff_hz` to `20500`.

By default, audio is heard from the camera position. This can be changed by adding an [AudioListener3D](https://docs.godotengine.org/en/stable/classes/class_audiolistener3d.html) node to the scene and enabling it by calling `AudioListener3D.make_current()` on it.

See also [AudioStreamPlayer](Class-AudioStreamPlayer) to play a sound non-positionally.

**Note:** Hiding an `AudioStreamPlayer3D` node does not disable its audio output. To temporarily disable an `AudioStreamPlayer3D`'s audio output, set `volume_db` to a very low value like `-100` (which isn't audible to human hearing).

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

## Planned changes

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952)

The player can change to another stream as an [AudioStreamTransition](Class-AudioStreamTransition) describes it. It finds the transition in its own list or in the list of the project. The tracks of an [AudioStreamPlaylist](Class-AudioStreamPlaylist#planned-changes) use the same lists. `play()`, `crossfade_to()` and all other members stay as they are. Guide: [Stream transitions](Stream-Transitions).

| Type | Name | Default |
|---|---|---|
| `AudioStreamTransitionList` | transitions | `null` |

| Return | Signature |
|---|---|
| `void` | transition_to(stream: `AudioStream`, transition: `AudioStreamTransition` = null) |

`AudioStreamTransitionList` **transitions** = `null`
- `void set_transitions(value: AudioStreamTransitionList)`
- `AudioStreamTransitionList get_transitions()`

The own list of this player. It is asked before the list of the project setting [`audio/transitions/default_list`](Class-AudioStreamTransitionList#description). A new list counts for the next change. A playlist that already plays uses it from its next start on. On invalid input: `null` means that only the list of the project is asked.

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
| Why `transitions` and not `transition_list`? | The type says already that it is a list. (decided by the agent, 2026-12-20) |

## Tutorials

- [Guide: 362-feature-audio-player-fades-playlist](Audio-Player-Fades-And-Playlists)

## Properties

| Type | Name | Default |
|---|---|---|
| `int` | [area_mask](#area_mask) | `0` |
| `float` | [attenuation_filter_cutoff_hz](#attenuation_filter_cutoff_hz) | `5000.0` |
| `float` | [attenuation_filter_db](#attenuation_filter_db) | `-24.0` |
| `AttenuationModel` | [attenuation_model](#attenuation_model) | `0` |
| `bool` | [autoplay](#autoplay) | `false` |
| `StringName` | [bus](#bus) | `&"Master"` |
| `DopplerTracking` | [doppler_tracking](#doppler_tracking) | `0` |
| `float` | [emission_angle_degrees](#emission_angle_degrees) | `45.0` |
| `bool` | [emission_angle_enabled](#emission_angle_enabled) | `false` |
| `float` | [emission_angle_filter_attenuation_db](#emission_angle_filter_attenuation_db) | `-12.0` |
| `float` | [max_db](#max_db) | `3.0` |
| `float` | [max_distance](#max_distance) | `0.0` |
| `int` | [max_polyphony](#max_polyphony) | `1` |
| `float` | [panning_strength](#panning_strength) | `1.0` |
| `float` | [pitch_scale](#pitch_scale) | `1.0` |
| `AudioServer.PlaybackType` | [playback_type](#playback_type) | `0` |
| `bool` | [playing](#playing) | `false` |
| `float` | [position_signal_interval](#position_signal_interval) | `0.0` |
| `AudioStream` | [stream](#stream) |  |
| `bool` | [stream_paused](#stream_paused) | `false` |
| `String` | [subtitle_path](#subtitle_path) | `""` |
| `float` | [unit_size](#unit_size) | `10.0` |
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
