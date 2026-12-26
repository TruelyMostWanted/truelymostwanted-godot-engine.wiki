# Audio Playlist Navigation

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577)

An audio player can go to the next song of a playlist, to the previous one, or to any other. It can also start the song again or end it. This page builds a radio for a game, with the four buttons of a music player `[<] [<<] [>>] [>]` and a list of songs. Every name is explained in [[Class-AudioStreamPlayer]] and [[Class-AudioStreamPlaylist]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Prepare the playlist and the player](#1-prepare-the-playlist-and-the-player)<br>
&emsp;4.2\. [2. Go forward and back](#2-go-forward-and-back)<br>
&emsp;4.3\. [3. Let the player choose a song](#3-let-the-player-choose-a-song)<br>
&emsp;4.4\. [4. Play in a random order](#4-play-in-a-random-order)<br>
&emsp;4.5\. [5. Choose how a change sounds](#5-choose-how-a-change-sounds)<br>
&emsp;4.6\. [6. Reach all radios at once](#6-reach-all-radios-at-once)<br>
&emsp;4.7\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.8\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| A radio, a jukebox or a music menu with buttons | `restart_track()`, `play_previous_track()`, `play_next_track()`, `finish_track()` and `play_track()`, as on this page |
| All radios of a level at once | The same calls of `AudioStreamPlayerServer`, step 6 |
| Songs one after another, without buttons | Only the playlist, see [[Audio-Player-Fades-And-Playlists]] |
| Another kind of music at any moment, such as a fight | `transition_to()`, see [[Stream-Transitions]] |
| Music over all scenes with a queue | `AudioMixerServer`, see [[Audio-Mixer]] |
| Films one after another | [[Video-Playlists]], with the same calls |

## Where you see it

The player of the game presses **>>**, or clicks on a title. The old song fades out while the new one plays:

![Sketch of a radio in a game: a song plays, the next one after a press on Next, and a random order](images/Audio-Playlist-Navigation/game-radio.png)

<!-- chapter 3: screenshot images/Audio-Playlist-Navigation/radio.png -->

## Data model and files

Only one setting is new: `loop_track`, and its default `false` is not written. The radio uses a normal playlist. This is `res://music/radio.tres`:

```
[gd_resource type="AudioStreamPlaylist" format=3]

[ext_resource type="AudioStream" path="res://music/forest.ogg" id="1"]
[ext_resource type="AudioStream" path="res://music/river.ogg" id="2"]
[ext_resource type="AudioStream" path="res://music/desert.ogg" id="3"]
[ext_resource type="AudioStream" path="res://music/night.ogg" id="4"]

[resource]
streams = Array[AudioStream]([ExtResource("1"), ExtResource("2"), ExtResource("3"), ExtResource("4")])
```

## Use it

### 1. Prepare the playlist and the player

1. Create an `AudioStreamPlaylist`, add four songs and save it as `radio.tres`, as in [[Audio-Player-Fades-And-Playlists]].
2. Leave **Loop** of the playlist on. Then the list has no end: after the last song comes the first one, and before the first one the last. Leave **Loop Track** off, or one song plays again and again.
3. Add an `AudioStreamPlayer` named `Music`. Choose `radio.tres` as **Stream** and turn on **Autoplay**.
4. Add a `Label` named `Title`, an `HBoxContainer` named `Buttons` and an `ItemList` named `Songs`. Into `Buttons` come four `Button` nodes named `Restart` (text `<`), `Previous` (`<<`), `Next` (`>>`) and `Finish` (`>`).

**Loop**, **Loop Track** and **Shuffle** belong to the playlist. **Loop** repeats the list, **Loop Track** the song that plays. A `VideoStreamPlaylist` has the same three.

### 2. Go forward and back

Each button needs one call. **<** starts the song again, **>** ends it, and the list goes on as at the end of the song. `track_changed` says which song starts, so the title is right for the buttons and for the normal end of a song:

**GDScript**
```gdscript
# radio.gd
extends VBoxContainer

@onready var music: AudioStreamPlayer = $Music
@onready var songs := music.stream as AudioStreamPlaylist

func _ready() -> void:
	$Buttons/Next.pressed.connect(func() -> void: music.play_next_track())
	$Buttons/Previous.pressed.connect(func() -> void: music.play_previous_track())
	$Buttons/Restart.pressed.connect(func() -> void: music.restart_track())
	$Buttons/Finish.pressed.connect(func() -> void: music.finish_track())
	music.track_changed.connect(_on_track_changed)

func _on_track_changed(index: int, _stream: AudioStream) -> void:
	$Title.text = songs.get_stream_name(index)
```

**C#**
```csharp
// Radio.cs
using Godot;

public partial class Radio : VBoxContainer
{
    private AudioStreamPlayer _music;
    private AudioStreamPlaylist _songs;

    public override void _Ready()
    {
        _music = GetNode<AudioStreamPlayer>(path: "Music");
        _songs = (AudioStreamPlaylist)_music.Stream;
        GetNode<Button>(path: "Buttons/Next").Pressed += () => _music.PlayNextTrack();
        GetNode<Button>(path: "Buttons/Previous").Pressed += () => _music.PlayPreviousTrack();
        GetNode<Button>(path: "Buttons/Restart").Pressed += () => _music.RestartTrack();
        GetNode<Button>(path: "Buttons/Finish").Pressed += () => _music.FinishTrack();
        _music.TrackChanged += OnTrackChanged;
    }

    private void OnTrackChanged(long index, AudioStream stream)
    {
        GetNode<Label>(path: "Title").Text = _songs.GetStreamName(index: (int)index);
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_stream.hpp>
#include <godot_cpp/classes/audio_stream_player.hpp>
#include <godot_cpp/classes/button.hpp>
#include <godot_cpp/classes/label.hpp>

using namespace godot;

void Radio::_ready() {
	music = get_node<AudioStreamPlayer>("Music");
	get_node<Button>("Buttons/Next")->connect("pressed", callable_mp(this, &Radio::_on_next_pressed));
	get_node<Button>("Buttons/Previous")->connect("pressed", callable_mp(this, &Radio::_on_previous_pressed));
	get_node<Button>("Buttons/Restart")->connect("pressed", callable_mp(this, &Radio::_on_restart_pressed));
	get_node<Button>("Buttons/Finish")->connect("pressed", callable_mp(this, &Radio::_on_finish_pressed));
	music->connect("track_changed", callable_mp(this, &Radio::_on_track_changed));
}

void Radio::_on_next_pressed() {
	music->call("play_next_track");
}

void Radio::_on_previous_pressed() {
	music->call("play_previous_track");
}

void Radio::_on_restart_pressed() {
	music->call("restart_track");
}

void Radio::_on_finish_pressed() {
	music->call("finish_track");
}

void Radio::_on_track_changed(int p_index, const Ref<AudioStream> &p_stream) {
	get_node<Label>("Title")->set_text(music->get_stream()->call("get_stream_name", p_index));
}
```

Next and previous take a number. `play_next_track(2)` goes two songs forward. Two quick presses do the same, because the second one counts from the song that comes in:

![Sketch of nine cases: one forward, two back, around the end, after the last song, before the first song, random order, start again, end the song, end the last song](images/Audio-Playlist-Navigation/next-and-previous.png)

| You call | **Loop** is on | **Loop** is off | **Loop Track** is on |
|---|---|---|---|
| `play_next_track()` at the last song | The first song comes | The song fades out, the list is over, `finished` comes | As **Loop** says, then the new song repeats |
| `play_previous_track()` at the first song | The last song comes | The first song goes on | As **Loop** says |
| `finish_track()` at the last song | The first song comes | The song fades out, the list is over, `finished` comes | The same song from its start |
| `restart_track()` | The same song from its start | The same song from its start | The same song from its start |

### 3. Let the player choose a song

Show all songs in the `ItemList`. A click plays the song with that number. The first song is 0, although the inspector counts from 1. Call this at the end of `_ready()`:

**GDScript**
```gdscript
func fill_songs() -> void:
	for i in songs.streams.size():
		$Songs.add_item(songs.get_stream_name(i))
	$Songs.item_selected.connect(func(index: int) -> void: music.play_track(index))
```

**C#**
```csharp
public void FillSongs()
{
    var list = GetNode<ItemList>(path: "Songs");
    for (int i = 0; i < _songs.Streams.Count; i++)
    {
        list.AddItem(text: _songs.GetStreamName(index: i));
    }
    list.ItemSelected += index => _music.PlayTrack(index: (int)index);
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/item_list.hpp>.
void Radio::fill_songs() {
	ItemList *list = get_node<ItemList>("Songs");
	Ref<AudioStream> songs = music->get_stream();
	TypedArray<AudioStream> streams = songs->get("streams");
	for (int i = 0; i < streams.size(); i++) {
		list->add_item(songs->call("get_stream_name", i));
	}
	list->connect("item_selected", callable_mp(this, &Radio::_on_song_selected));
}

void Radio::_on_song_selected(int p_index) {
	music->call("play_track", p_index);
}
```

To mark the song that plays, add `$Songs.select(index)` to `_on_track_changed()`. [[Audio-Player-Fades-And-Playlists]] shows a progress bar.

If nothing plays, `play_track()` starts the list with this song. If the song plays already, it goes on.

### 4. Play in a random order

Turn on **Shuffle** of the playlist. Nothing changes in the script:

- **Previous** leads to the song that was heard before, also in the last round.
- **Next** after that plays the same songs again, then the rest of the round.
- A click on a title plays that song now. The songs that were not heard yet still come.

### 5. Choose how a change sounds

Without a setting, the old song fades out over **Fade Time** of the playlist, and the new one starts at full volume. With a list of transitions, the buttons use them too, as the normal end of a song does. Step 6 of [[Stream-Transitions]] shows how to make one.

![Sketch of what is heard at a jump: fade time, crossfade, fade out and in, cut, three quick songs, and back again](images/Audio-Playlist-Navigation/change-at-a-jump.png)

- The change starts at the press, not near the end of the song.
- Nothing clicks, also with a cut or with a **Fade Time** of 0.
- If you go back quickly, the old song gets loud again where it is.

### 6. Reach all radios at once

Every house of a level has a radio named `Radio`. One call of `AudioStreamPlayerServer` moves them all, each in its own list. It returns how many it reached, 0 if none:

**GDScript**
```gdscript
func _on_station_switched() -> void:
	AudioStreamPlayerServer.play_next_track("*/Radio")
```

**C#**
```csharp
private void OnStationSwitched()
{
    AudioStreamPlayerServer.PlayNextTrack(pattern: "*/Radio");
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>

void Level::_on_station_switched() {
	Engine::get_singleton()->get_singleton("AudioStreamPlayerServer")->call("play_next_track", "*/Radio");
}
```

A player without a playlist is passed over. [[Class-AudioStreamPlayerServer]] lists all five calls.

### When something goes wrong

![Sketch of the script editor with play_next_track, the inspector of the playlist, and three errors in the debugger](images/Audio-Playlist-Navigation/script-and-messages.png)

| What you see or hear | Why |
|---|---|
| "Track 7 is not in the playlist, it has 4 tracks." | The number in `play_track()` starts at 0 and must be smaller than the number of songs. The inspector counts from 1. |
| "The amount must not be negative." | Use `play_previous_track()` to go back. |
| "Track 2 of the playlist cannot play. The next one comes." | The entry is empty, or the stream has no length. |
| "The stream is no AudioStreamPlaylist." | The player plays a single song. Choose a playlist as **Stream**. |
| Next ends the music | **Loop** of the playlist is off, and the last song played. |
| One song plays again and again | **Loop Track** of the playlist is on. Next still goes on. |
| The title changes only after the pause | In a pause there is no sound, so the song starts after it. |
| After `seek()`, previous goes to another song | With **Shuffle**, `seek()` mixes the order again, as before. |

### C++ (GDExtension)

The C++ examples above use `call()`, `get()` and `connect()`. godot-cpp knows `restart_track()`, `play_next_track()`, `play_previous_track()`, `finish_track()`, `play_track()` and `AudioStreamPlayerServer` by name only if you regenerate `extension_api.json` with this engine. `Radio` and `Level` are classes of your extension. `music` is a member of `Radio`.

<!-- chapter 3: embed of the C++ example -->

## Example

A radio with four songs, four buttons and a list, in GDScript and C#: [`minimal-test-projects/audio-playlist-navigation`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/audio-playlist-navigation)

All checks: [`unit-test-projects/audio-playlist-navigation`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/unit-test-projects/audio-playlist-navigation)

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, also without threads. `AudioStreamPlayer2D` and `AudioStreamPlayer3D` have the same calls.
- Two players can use the same playlist. Each one stands at its own song.
- `AudioMixerServer` has its own queue with `play_next()` and `play_previous()`.
- Related: [[Audio-Player-Fades-And-Playlists]], [[Stream-Transitions]], [[Audio-Mixer]], [[Video-Playlists]]
- Issue: [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577)

## Measurements

Windows, own build of 2026-12-24, median of 5 runs:

| What | Expected | Measured |
|---|---|---|
| One mix block of a list without a jump | 4.62 us, as before the feature | 4.66 us |
| One call with 64 songs in a random order | first measurement | 8 us |
| Gap when one song repeats, at 44100 Hz | 22.68 us, as between two songs before | 22.68 us |
| Cut: from the call to `track_changed` | at most 25 ms | 6.9 ms, at most 13.8 ms |

The time to the first sound itself was not measured.
