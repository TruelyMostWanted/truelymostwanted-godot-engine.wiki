# Audio player and playlist

> [!IMPORTANT]
> **VERSION:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#362](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/362) [!368](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/368) [!374](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/374)

Fade music in and out, crossfade between two tracks and show what a playlist plays, all on the player node in your scene. `AudioStreamPlayer`, `AudioStreamPlayer2D` and `AudioStreamPlayer3D` get fade methods, track information and signals; `AudioStreamPlaylist` gets a typed list, track names and time helpers.

To follow along, open the folder `audio-player-fades-and-playlists/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/audio-player-fades-and-playlists): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`forest.tres`, `music.tres`, `river.tres`, `title.tres`).

<!-- toc -->
**Contents**

1\. [Build a playlist in the Inspector](#build-a-playlist-in-the-inspector)<br>
2\. [Assign it to a player](#assign-it-to-a-player)<br>
3\. [Fades](#fades)<br>
4\. [Track info and signals](#track-info-and-signals)<br>
5\. [Playlist list and time helpers](#playlist-list-and-time-helpers)<br>
6\. [Player or mixer](#player-or-mixer)<br>
7\. [Build a music menu with a crossfade](#build-a-music-menu-with-a-crossfade)<br>
8\. [Show the playing track and a progress bar](#show-the-playing-track-and-a-progress-bar)<br>
9\. [Further](#further)<br>
10\. [Measurements](#measurements)
<!-- /toc -->

## Build a playlist in the Inspector

1. In the **FileSystem** dock, right-click a folder, choose **Create New > Resource...**, pick `AudioStreamPlaylist` and save it as `music.tres`.
2. Click `music.tres`. The Inspector shows **Shuffle**, **Loop**, **Fade Time** and the **Streams** list. Press **Add Stream**, then pick a stream for the new row (drag an `.ogg` or `.wav` from the FileSystem dock onto the row, or use its drop-down).
3. Repeat for every track. Each row shows the track title or, without one, the file name. The arrows move a row up or down, the trash can removes it. Every change is one undo step.

   ![Inspector of an AudioStreamPlaylist with Shuffle off, Loop on, Fade Time 0.3 s and three rows title.wav, forest.wav and river.wav, each with move up, move down and remove buttons, and an Add Stream button](images/Audio-Player-Fades-And-Playlists/insp-playlist.png)

4. Set **Loop** to repeat the list and **Shuffle** to play it in random order. **Fade Time** is the crossfade between two tracks.

The playlist is a normal resource file:

```ini
[gd_resource type="AudioStreamPlaylist" load_steps=4 format=3]

[ext_resource type="AudioStream" path="res://music/title.wav" id="1"]
[ext_resource type="AudioStream" path="res://music/forest.wav" id="2"]
[ext_resource type="AudioStream" path="res://music/river.wav" id="3"]

[resource]
streams = [ExtResource("1"), ExtResource("2"), ExtResource("3")]
```

Playlists saved with the old `stream_count` and `stream_N` properties still load into `streams`; new files store `streams`.

## Assign it to a player

1. Add an `AudioStreamPlayer` node named `Music` to your scene.
2. Drag `music.tres` onto **Stream** in the Inspector (or use **Stream > Quick Load**).

   ![Inspector of the AudioStreamPlayer Music: Stream is music.tres, Volume dB 0, Playing, Autoplay, Bus Master, Position Signal Interval 0 s](images/Audio-Player-Fades-And-Playlists/insp-music-player.png)

3. Check **Autoplay** to start the list with the scene, or call `play()` / `fade_in()` from code. **Position Signal Interval** turns on `position_changed` (0 = off).

The same in code:

**GDScript**
```gdscript
$Music.stream = load("res://music/music.tres")
$Music.fade_in(2.0)
```

**C#**
```csharp
var music = GetNode<AudioStreamPlayer>("Music");
music.Stream = GD.Load<AudioStream>("res://music/music.tres");
music.FadeIn(2.0f);
```

**C++ (GDExtension)**
```cpp
AudioStreamPlayer *music = get_node<AudioStreamPlayer>("Music");
music->set_stream(ResourceLoader::get_singleton()->load("res://music/music.tres"));
music->fade_in(2.0f);
```

What the three players (`AudioStreamPlayer`, `AudioStreamPlayer2D`, `AudioStreamPlayer3D`) add:

- **Fades:** `fade_in()`, `fade_out()`, `crossfade_to()`, with the curves of `AudioMixerServer.FadeCurve`.
- **Track info and signals:** `track_changed`, `stream_changed`, `fade_finished` and `position_changed`, plus `get_current_track_index()`, `get_current_track_stream()` and `get_track_position()`.
- **Playlist API:** a typed `streams` array, `add_stream()`, `insert_stream()`, `remove_stream()`, `move_stream()`, `find_stream()`, `get_stream_name()` and time helpers.

## Fades

`fade_in(duration, curve)` raises a fade gain from 0 to 1, `fade_out(duration, curve, stop_at_end)` lowers it to 0 and by default stops the player at the end. `crossfade_to(stream, duration, curve)` fades the current stream out while the new one fades in; its default curve, equal power, keeps the loudness steady. The other curves are `LINEAR`, `EASE_IN` and `EASE_OUT`.

**GDScript**
```gdscript
$Music.fade_in(2.0)                                  # Starts playing from silence if stopped.
$Music.fade_out(1.0, AudioMixerServer.FADE_CURVE_EASE_OUT)
$Music.crossfade_to(next_track, 3.0)                 # Equal power by default.
```

**C#**
```csharp
var music = GetNode<AudioStreamPlayer>("Music");
music.FadeIn(2.0f);
music.FadeOut(1.0f, AudioMixerServer.FadeCurve.EaseOut);
music.CrossfadeTo(nextTrack, 3.0f); // Equal power by default.
```

**C++ (GDExtension)**
```cpp
AudioStreamPlayer *music = get_node<AudioStreamPlayer>("Music");
music->fade_in(2.0f);
music->fade_out(1.0f, AudioMixerServer::FADE_CURVE_EASE_OUT);
music->crossfade_to(next_track, 3.0f);
```

- **Fade gain and `volume_db`:** the fade is a separate gain from 0 to 1 that multiplies the volume. `volume_db` keeps the value you set; `get_fade_gain()` returns the gain and `is_fading()` tells whether a fade runs.
- **No clicks:** the player sets the gain once per frame and `AudioServer` ramps the volume over each mix block (about 11.6 ms at 44.1 kHz), so even a long frame gives no step in the audio.
- **`play()` resets the gain** to 1, like before. `seek()` keeps a running fade.
- **`stop()`** also stops the fading-out playbacks of a crossfade. These do not count for `max_polyphony` and do not emit `finished`. If the new stream ends before the old one has faded out, the old one stops with it.
- **`fade_finished`** is emitted when the target gain is reached.

## Track info and signals

- `track_changed(index, stream)`: An `AudioStreamPlaylist` starts a track, also when the same track repeats (loop, shuffle).
- `stream_changed(stream)`: `stream` is set to a different stream, also by `crossfade_to()`.
- `fade_finished`: A fade started by `fade_in()`, `fade_out()` or `crossfade_to()` reached its target.
- `position_changed(position)`: Every `position_signal_interval` seconds while playing.

`position_signal_interval` is `0.0` by default, which turns `position_changed` off and costs nothing per frame. All signals are emitted on the main thread, at most once per frame.

`get_current_track_index()` returns the index of the playing track in `streams`, `get_current_track_stream()` its stream and `get_track_position()` the position inside the track. For a single stream, the index is `0`, the stream is the player's stream and the position is the playback position, and there is no `track_changed`. When the player does not play, the index is `-1` and the stream is `null`.

## Playlist list and time helpers

What the Inspector rows do, in code:

**GDScript**
```gdscript
var playlist := AudioStreamPlaylist.new()
playlist.add_stream(load("res://music/forest.ogg"))
playlist.add_stream(load("res://music/river.ogg"))
playlist.insert_stream(0, load("res://music/title.ogg"))
playlist.move_stream(2, 1)
print(playlist.find_stream(load("res://music/river.ogg")))
playlist.remove_stream(0)
```

**C#**
```csharp
var playlist = new AudioStreamPlaylist();
playlist.AddStream(GD.Load<AudioStream>("res://music/forest.ogg"));
playlist.AddStream(GD.Load<AudioStream>("res://music/river.ogg"));
playlist.InsertStream(0, GD.Load<AudioStream>("res://music/title.ogg"));
playlist.MoveStream(2, 1);
GD.Print(playlist.FindStream(GD.Load<AudioStream>("res://music/river.ogg")));
playlist.RemoveStream(0);
```

**C++ (GDExtension)**
```cpp
Ref<AudioStreamPlaylist> playlist;
playlist.instantiate();
ResourceLoader *loader = ResourceLoader::get_singleton();
playlist->add_stream(loader->load("res://music/forest.ogg"));
playlist->add_stream(loader->load("res://music/river.ogg"));
playlist->insert_stream(0, loader->load("res://music/title.ogg"));
playlist->move_stream(2, 1);
playlist->remove_stream(0);
```

`get_stream_name(index)` returns the `resource_name`, else the file name without extension, else an empty string. The list holds at most 64 streams.

**Time helpers.** `get_stream_length(index)`, `get_stream_start_time(index)` and `get_stream_index_at(time)` map between tracks and seconds of the playlist; `player.get_position_in_playlist()` gives the current time since the start of the playlist (in the shuffled order with `shuffle`). Tracks follow each other without overlap; `fade_time` does not shorten the timeline.

For the three 2-second tracks of `music.tres`:

**GDScript**
```gdscript
var playlist := load("res://music/music.tres") as AudioStreamPlaylist
for i in playlist.streams.size():
	print("%d %s  length %.1f s  starts at %.1f s" % [i, playlist.get_stream_name(i), playlist.get_stream_length(i), playlist.get_stream_start_time(i)])
print("track at 3.5 s: ", playlist.get_stream_index_at(3.5))
```

**C#**
```csharp
var playlist = GD.Load<AudioStreamPlaylist>("res://music/music.tres");
for (int i = 0; i < playlist.StreamCount; i++)
{
    GD.Print($"{i} {playlist.GetStreamName(i)}  length {playlist.GetStreamLength(i):0.0} s  starts at {playlist.GetStreamStartTime(i):0.0} s");
}
GD.Print("track at 3.5 s: ", playlist.GetStreamIndexAt(3.5));
```

**C++ (GDExtension)**
```cpp
Ref<AudioStreamPlaylist> playlist = ResourceLoader::get_singleton()->load("res://music/music.tres");
for (int i = 0; i < playlist->get_stream_count(); i++) {
	UtilityFunctions::print(i, " ", playlist->get_stream_name(i), "  length ", playlist->get_stream_length(i), " s  starts at ", playlist->get_stream_start_time(i), " s");
}
UtilityFunctions::print("track at 3.5 s: ", playlist->get_stream_index_at(3.5));
```

Output (GDScript):

```text
0 title  length 2.0 s  starts at 0.0 s
1 forest  length 2.0 s  starts at 2.0 s
2 river  length 2.0 s  starts at 4.0 s
track at 3.5 s: 1
```

**Seeking** is `player.seek(time)` across the whole playlist: the playlist finds the track at that time and starts it at the offset. With `shuffle`, a seek reshuffles. To jump to a track, seek to its start time:

**GDScript**
```gdscript
$Music.seek(playlist.get_stream_start_time(2)) # Jump to the third track.
```

**C#**
```csharp
GetNode<AudioStreamPlayer>("Music").Seek((float)playlist.GetStreamStartTime(2));
```

**C++ (GDExtension)**
```cpp
music->seek(playlist->get_stream_start_time(2));
```

## Player or mixer

| Use | When |
|---|---|
| Player methods | One node in a scene: menu music, a radio in the level, a positional loop with `AudioStreamPlayer2D` or `AudioStreamPlayer3D` |
| [AudioMixerServer](Audio-Mixer) | Global music and ambience that survive scene changes, queues, ducking and commands |

Both use the same curves. The player's fade is gone when the node is freed, the mixer's channels are not.

## Build a music menu with a crossfade

A menu with two tracks; a button crossfades to the other one in two seconds.

**GDScript**
```gdscript
extends Control

@export var menu_calm: AudioStream
@export var menu_action: AudioStream
var _calm := true

func _ready() -> void:
	$Music.stream = menu_calm
	$Music.fade_in(1.5)
	$SwitchButton.pressed.connect(_on_switch_pressed)

func _on_switch_pressed() -> void:
	_calm = not _calm
	$Music.crossfade_to(menu_calm if _calm else menu_action, 2.0)
```

**C#**
```csharp
using Godot;

public partial class Menu : Control
{
	[Export] public AudioStream MenuCalm;
	[Export] public AudioStream MenuAction;
	private bool _calm = true;

	public override void _Ready()
	{
		var music = GetNode<AudioStreamPlayer>("Music");
		music.Stream = MenuCalm;
		music.FadeIn(1.5f);
		GetNode<Button>("SwitchButton").Pressed += OnSwitchPressed;
	}

	private void OnSwitchPressed()
	{
		_calm = !_calm;
		GetNode<AudioStreamPlayer>("Music").CrossfadeTo(_calm ? MenuCalm : MenuAction, 2.0f);
	}
}
```

**C++ (GDExtension)**
```cpp
void Menu::_ready() {
	AudioStreamPlayer *music = get_node<AudioStreamPlayer>("Music");
	music->set_stream(menu_calm);
	music->fade_in(1.5f);
	get_node<Button>("SwitchButton")->connect("pressed", callable_mp(this, &Menu::_on_switch_pressed));
}

void Menu::_on_switch_pressed() {
	calm = !calm;
	get_node<AudioStreamPlayer>("Music")->crossfade_to(calm ? menu_calm : menu_action, 2.0f);
}
```

## Show the playing track and a progress bar

The now-playing display: add a `Label` named `NowPlaying` and a `ProgressBar` named `Progress` next to the `Music` player from the steps above. The label shows the name of the current track and a progress bar its position. `position_signal_interval = 0.1` emits `position_changed` ten times per second.

**GDScript**
```gdscript
extends Control

@onready var _music: AudioStreamPlayer = $Music
@onready var _playlist := _music.stream as AudioStreamPlaylist

func _ready() -> void:
	_music.position_signal_interval = 0.1
	_music.track_changed.connect(_on_track_changed)
	_music.position_changed.connect(_on_position_changed)
	_music.play()

func _on_track_changed(index: int, _stream: AudioStream) -> void:
	$NowPlaying.text = _playlist.get_stream_name(index)
	$Progress.max_value = _playlist.get_stream_length(index)

func _on_position_changed(position: float) -> void:
	$Progress.value = position
```

**C#**
```csharp
using Godot;

public partial class NowPlaying : Control
{
	private AudioStreamPlayer _music;
	private AudioStreamPlaylist _playlist;

	public override void _Ready()
	{
		_music = GetNode<AudioStreamPlayer>("Music");
		_playlist = (AudioStreamPlaylist)_music.Stream;
		_music.PositionSignalInterval = 0.1f;
		_music.TrackChanged += OnTrackChanged;
		_music.PositionChanged += OnPositionChanged;
		_music.Play();
	}

	private void OnTrackChanged(long index, AudioStream stream)
	{
		GetNode<Label>("NowPlaying").Text = _playlist.GetStreamName((int)index);
		GetNode<ProgressBar>("Progress").MaxValue = _playlist.GetStreamLength((int)index);
	}

	private void OnPositionChanged(double position)
	{
		GetNode<ProgressBar>("Progress").Value = position;
	}
}
```

**C++ (GDExtension)**
```cpp
void NowPlaying::_ready() {
	music = get_node<AudioStreamPlayer>("Music");
	playlist = music->get_stream();
	music->set_position_signal_interval(0.1f);
	music->connect("track_changed", callable_mp(this, &NowPlaying::_on_track_changed));
	music->connect("position_changed", callable_mp(this, &NowPlaying::_on_position_changed));
	music->play();
}

void NowPlaying::_on_track_changed(int index, const Ref<AudioStream> &stream) {
	get_node<Label>("NowPlaying")->set_text(playlist->get_stream_name(index));
	get_node<ProgressBar>("Progress")->set_max(playlist->get_stream_length(index));
}

void NowPlaying::_on_position_changed(double position) {
	get_node<ProgressBar>("Progress")->set_value(position);
}
```

## Further

**Platforms.** All features work on Windows, Linux, macOS, Android, iOS and the Web. On the Web, the player runs single-threaded and everything works. With sample playback (the Web default), the browser gets one gain step per frame without the per-block ramp of `AudioServer`, so very short fades (below 50 ms) may sound stepped. Browsers start audio only after the first user input.

**Limits**

- A playlist holds at most 64 streams.
- `crossfade_to()` needs a stream; use `fade_out()` to fade to silence.
- `position_changed` is a per-frame signal; leave `position_signal_interval` at `0.0` when you don't need it.
- Fades and signals run on the main thread; call the methods from there.

Class reference: [AudioStreamPlayer](Class-AudioStreamPlayer), [AudioStreamPlayer2D](Class-AudioStreamPlayer2D), [AudioStreamPlayer3D](Class-AudioStreamPlayer3D), [AudioStreamPlaylist](Class-AudioStreamPlaylist), [AudioStreamPlaybackPlaylist](Class-AudioStreamPlaybackPlaylist), [AudioMixerServer](Class-AudioMixerServer). Global channels: [Audio Mixer](Audio-Mixer).

Issue: #362

## Measurements

Cost of the player logic per player and frame: 200 `AudioStreamPlayer` nodes, a 30 s silent WAV, headless with the dummy audio driver, average process time over 300 frames minus an empty scene, 3 runs each. Benchmark: `truelymostwanted-godot-engine-testing/unit-test-projects/audio-player-fades-and-playlists/scripts/gd/bench_player_cost.gd`.

Windows 11, editor build (`target=editor`), 2026-11-27.

| Case | Before #362 (µs per player) | With #362 (µs per player) |
|---|---|---|
| Playing, no fade, no position signal | 31.3 · 33.0 · 32.1 | 22.5 · 11.8 · 36.7 |
| `position_signal_interval = 0.1` | – | 26.6 · 9.6 · 24.8 |
| `fade_in(10.0)` running | – | 24.2 · 20.4 · 16.4 |

- **No measurable extra cost:** the spread between runs is larger than any difference. Most of the time goes to Godot's existing per-frame check whether the playback is still active, which waits for the audio thread.
- **Fades cost one gain update per frame**, no extra work in the audio thread: the mixer ramps the gain over each block, so there are no clicks.
