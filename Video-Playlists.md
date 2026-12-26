# Video Playlists

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564)

A `VideoStreamPlaylist` shows several films one after the other in one player, without an empty frame between them. This page builds the intro of a game that a key skips film by film, then a gallery with the four buttons of a music player `[<] [<<] [>>] [>]`. Every name is explained in [[Class-VideoStreamPlaylist]] and [[Class-VideoStreamPlayer]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Put the films in a list](#1-put-the-films-in-a-list)<br>
&emsp;4.2\. [2. Skip a film with a key](#2-skip-a-film-with-a-key)<br>
&emsp;4.3\. [3. Go forward, back, or to any film](#3-go-forward-back-or-to-any-film)<br>
&emsp;4.4\. [4. Let the films flow into each other](#4-let-the-films-flow-into-each-other)<br>
&emsp;4.5\. [5. Use a list as a cutscene](#5-use-a-list-as-a-cutscene)<br>
&emsp;4.6\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.7\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| The films of an intro, one after the other | A `VideoStreamPlaylist`, as on this page |
| Films behind a menu that repeat | The same; **Loop** of the list is on at first |
| One film of a list that repeats until a key | **Loop Track** of the list |
| A single film that repeats, without a list | **Loop** of the player |
| A gallery with forward and back | `restart_track()`, `play_previous_track()`, `play_next_track()`, `finish_track()`, step 3 |
| Another film at any moment, such as a TV channel | [[Video-Transitions]] |
| Several sounds one after the other | [[Audio-Player-Fades-And-Playlists]] |

## Where you see it

Three films play as one intro. Any key goes to the next film, and the menu opens after the last one:

![Sketch of a game: the studio film, the change to the next film, and the menu after the last film](images/Video-Playlists/game-intro.png)

<!-- chapter 3: screenshot images/Video-Playlists/intro.png -->

## Data model and files

A playlist is a small file. It names the films, it does not contain them. This is `res://films/intro.tres`:

```
[gd_resource type="VideoStreamPlaylist" format=3]

[ext_resource type="VideoStream" path="res://films/studio.webm" id="1"]
[ext_resource type="VideoStream" path="res://films/engine.webm" id="2"]
[ext_resource type="VideoStream" path="res://films/story.ogv" id="3"]

[resource]
streams = Array[VideoStream]([ExtResource("1"), ExtResource("2"), ExtResource("3")])
loop = false
```

## Use it

### 1. Put the films in a list

1. Right-click the folder `films` in the FileSystem dock and choose **Create New > Resource...**. Pick `VideoStreamPlaylist` and save it as `intro.tres`.
2. Drop `studio.webm`, `engine.webm` and `story.ogv` on **Streams**. The arrows change the order.
3. Turn **Loop** of the list off: the intro plays once.
4. Add a `VideoStreamPlayer` to the scene of your intro. Choose `intro.tres` as **Stream** and turn on **Autoplay**.

![Sketch of the inspector of VideoStreamPlaylist: three films, marked films, an empty list](images/Video-Playlists/inspector-playlist.png)

Start the scene. The films follow each other, and the first picture of a film comes directly after the last one before it. With **Loop** of the list, the list repeats; with **Loop Track**, the film that plays. With **Shuffle** of the list, each round has a new order. **Loop** of the player is only for a single film: with a list it does nothing, and the node shows a warning.

![Sketch of the inspector of two video players with a playlist: an intro that plays once, and Loop of the player with a warning](images/Video-Playlists/player-with-playlist.png)

A list in a script:

**GDScript**
```gdscript
func play_extras() -> void:
	var extras := VideoStreamPlaylist.new()
	extras.add_stream(load("user://extras/making_of.webm"))
	extras.add_stream(load("user://extras/outtakes.webm"))
	extras.loop = false # Play them once.
	$Player.stream = extras
	$Player.play()
```

**C#**
```csharp
public void PlayExtras()
{
    var extras = new VideoStreamPlaylist();
    extras.AddStream(stream: GD.Load<VideoStream>(path: "user://extras/making_of.webm"));
    extras.AddStream(stream: GD.Load<VideoStream>(path: "user://extras/outtakes.webm"));
    extras.Loop = false; // Play them once.
    var player = GetNode<VideoStreamPlayer>(path: "Player");
    player.Stream = extras;
    player.Play();
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/class_db_singleton.hpp>
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/classes/video_stream.hpp>
#include <godot_cpp/classes/video_stream_player.hpp>

using namespace godot;

void Intro::play_extras() {
	ResourceLoader *loader = ResourceLoader::get_singleton();
	Ref<VideoStream> extras = ClassDBSingleton::get_singleton()->instantiate("VideoStreamPlaylist");
	extras->call("add_stream", loader->load("user://extras/making_of.webm"));
	extras->call("add_stream", loader->load("user://extras/outtakes.webm"));
	VideoStreamPlayer *player = get_node<VideoStreamPlayer>("Player");
	player->set_stream(extras);
	player->play();
}
```

### 2. Skip a film with a key

`play_next_track()` goes to the next film. After the last one, the list is over and `finished` comes, as at the normal end. So the script needs no check:

**GDScript**
```gdscript
# intro.gd
extends Control

@onready var player: VideoStreamPlayer = $Player

func _ready() -> void:
	player.finished.connect(_open_menu)
	player.track_changed.connect(_on_track_changed)

func _unhandled_key_input(event: InputEvent) -> void:
	if event.is_pressed() and not event.is_echo():
		player.play_next_track()

func _on_track_changed(index: int, _stream: VideoStream) -> void:
	$SkipHint.visible = index > 0

func _open_menu() -> void:
	get_tree().change_scene_to_file("res://ui/menu.tscn")
```

**C#**
```csharp
// Intro.cs
using Godot;

public partial class Intro : Control
{
    private VideoStreamPlayer _player;

    public override void _Ready()
    {
        _player = GetNode<VideoStreamPlayer>(path: "Player");
        _player.Finished += OpenMenu;
        _player.TrackChanged += OnTrackChanged;
    }

    public override void _UnhandledKeyInput(InputEvent @event)
    {
        if (@event.IsPressed() && !@event.IsEcho())
        {
            _player.PlayNextTrack();
        }
    }

    private void OnTrackChanged(long index, VideoStream stream)
    {
        GetNode<Label>(path: "SkipHint").Visible = index > 0;
    }

    private void OpenMenu()
    {
        GetTree().ChangeSceneToFile(path: "res://ui/menu.tscn");
    }
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/input_event.hpp>, <godot_cpp/classes/label.hpp> and <godot_cpp/classes/scene_tree.hpp>.
void Intro::_ready() {
	player = get_node<VideoStreamPlayer>("Player");
	player->connect("finished", callable_mp(this, &Intro::_open_menu));
	player->connect("track_changed", callable_mp(this, &Intro::_on_track_changed));
}

void Intro::_unhandled_key_input(const Ref<InputEvent> &p_event) {
	if (p_event->is_pressed() && !p_event->is_echo()) {
		player->call("play_next_track");
	}
}

void Intro::_on_track_changed(int p_index, const Ref<VideoStream> &p_stream) {
	get_node<Label>("SkipHint")->set_visible(p_index > 0);
}

void Intro::_open_menu() {
	get_tree()->change_scene_to_file("res://ui/menu.tscn");
}
```

`track_changed` comes when a film starts, with its number in the list. The first film is 0.

![Sketch of the script editor with play_next_track, and three errors in the debugger](images/Video-Playlists/script-and-messages.png)

### 3. Go forward, back, or to any film

A gallery shows all story films. Four buttons `Restart` (`<`), `Previous` (`<<`), `Next` (`>>`) and `Finish` (`>`) work as on a music player, and a click on a title opens its film. Leave **Loop** of the list on: then the last film leads to the first one, and the first one back to the last:

**GDScript**
```gdscript
func _on_next_pressed() -> void:
	player.play_next_track()

func _on_previous_pressed() -> void:
	player.play_previous_track()

func _on_restart_pressed() -> void:
	player.restart_track()

func _on_finish_pressed() -> void:
	player.finish_track()

func _on_title_selected(index: int) -> void:
	player.play_track(index)
```

**C#**
```csharp
private void OnNextPressed() => _player.PlayNextTrack();

private void OnPreviousPressed() => _player.PlayPreviousTrack();

private void OnRestartPressed() => _player.RestartTrack();

private void OnFinishPressed() => _player.FinishTrack();

private void OnTitleSelected(long index) => _player.PlayTrack(index: (int)index);
```

**C++ (GDExtension)**
```cpp
void Gallery::_on_next_pressed() {
	player->call("play_next_track");
}

void Gallery::_on_previous_pressed() {
	player->call("play_previous_track");
}

void Gallery::_on_restart_pressed() {
	player->call("restart_track");
}

void Gallery::_on_finish_pressed() {
	player->call("finish_track");
}

void Gallery::_on_title_selected(int p_index) {
	player->call("play_track", p_index);
}
```

Both calls take a number. `play_next_track(2)` goes two films forward:

![Sketch of nine cases: one forward, two back, around the end, after the last film, before the first film, random order, start again, end the film, end while the film repeats](images/Video-Playlists/next-and-previous.png)

| You call | **Loop** of the list is on | **Loop** of the list is off |
|---|---|---|
| `play_next_track()` at the last film | The first film comes | The list is over, `finished` comes |
| `play_previous_track()` at the first film | The last film comes | The first film goes on |
| `finish_track()` at the last film | The first film comes | The list is over, `finished` comes |
| `restart_track()` | The same film from its start | The same film from its start |

With **Loop Track** of the list, `finish_track()` and the end of a film start the same film again. `play_next_track()`, `play_previous_track()` and `play_track()` still go to another film, which then repeats.

With **Shuffle**, both follow the order that is shown. So back leads to the film you saw before, and next never shows the same film again by chance.

### 4. Let the films flow into each other

Without a setting, each film cuts to the next one. The list uses the same transitions as `transition_to()`, so nothing is set in the list itself:

1. Make a `VideoStreamTransitions` with a crossfade, as in step 3 of [[Video-Transitions]].
2. Choose it in the project settings, or at this player as **Transitions**.

The change ends exactly with the old film. If one film is very short, the change is shorter too:

![Sketch of six cases at the end of a film: crossfade, fade out and in, cut, a very short film, unknown length, a missing file](images/Video-Playlists/playlist-films.png)

A rule can also name the list: `intro.tres` on the left side fits every film of the intro. A rule with the film itself is closer and wins.

### 5. Use a list as a cutscene

Choose `intro.tres` as **Video Path** of a [[Class-Cutscene]]. Turn **Loop** of the list off, as in step 1, or the cutscene never ends. Skipping the cutscene ends the whole list. A [[Class-SubtitlePlayer]] shows the subtitles of the film that is visible.

### When something goes wrong

| What you see or hear | Why |
|---|---|
| "The film res://films/old_logo.webm cannot be opened. The playlist goes on with the next one." | The file is missing or broken. The format of the film can add a line that says why. If the file of a film is already missing when a saved list is loaded, the `.tres` itself does not load, and the editor shows the list empty: this is how Godot loads every resource. |
| "Track 7 is not in the playlist, it has 3 films." | The number in `play_track()` starts at 0 and must be smaller than the number of films. |
| "The amount must not be negative." | Use `play_previous_track()` to go back. |
| A yellow line in the inspector | The film cannot play. The line says why. |
| It cuts, although there is a rule | The length of the old film is not known, as with some films recorded by a browser. Convert the film once with a tool such as ffmpeg. |
| The change is shorter than its **Duration** | One of the films is very short. A change takes at most half of it. |
| A surface keeps showing an old film | It uses `get_video_texture()`. Take `target_texture`. |
| The intro starts again after its last film | **Loop** of the list is on at first. Turn it off. |
| "Loop does nothing with a playlist." at the player | **Loop** of the player is for a single film. Use **Loop** or **Loop Track** of the playlist. |
| One film plays again and again | **Loop Track** of the list is on. Next still goes on. |

### C++ (GDExtension)

The C++ examples above use `call()` and `connect()`. godot-cpp knows `VideoStreamPlaylist`, `restart_track()`, `play_next_track()`, `play_previous_track()`, `finish_track()` and `play_track()` by name only if you regenerate `extension_api.json` with this engine. `Intro` and `Gallery` are classes of your extension. `player` is their member.

<!-- chapter 3: embed of the C++ example -->

## Example

The intro with three films and the gallery with four buttons, in GDScript and in C#.

Both are in the test project, in the folder [`video-playlists`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/video-playlists): `example_gd.tscn` and `example_cs.tscn` are the intro, `gallery_gd.tscn` and `gallery_cs.tscn` the gallery. In the gallery, the keys 1, 2 and 3 stand for a click on a title.

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, also without threads, in all three renderers. It works with `.webm`, `.ogv` and formats of extensions, also mixed in one list.
- The next film is opened half a second early. Opening a film took 3 to 20 ms on a fast computer.
- A list has no total length, because a film tells its length only after it is opened.
- Films do not play in the editor, as before.
- Related: [[Video-Transitions]], [[Video-On-Many-Surfaces]], [[Audio-Player-Fades-And-Playlists]], [[WebM-Video]], [[Video-Files]]
- Issue: [#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564)

## Measurements

Windows, AMD Ryzen 9 9900X, debug build, 60 frames per second, WebM films of 1280 x 720 pixels with 24 pictures per second:

| Case | Expected | Measured |
|---|---|---|
| Frames without a picture between two films | 0 | TODO |
| Frames without a picture when a WebM list repeats | 0 | TODO |
| Frames without a picture when one film of a list repeats | 0 | TODO |
| Frames without a picture when `loop` of the player repeats a film | no goal, for comparison | TODO |
| Player without a list, a simple film, per picture | 2.1 ms | 2.09 ms |
| Player without a list, a film with much detail, per picture | 3.0 ms | 2.88 ms |
| List that cuts, both films, per picture | at most 3.0 ms | 2.58 ms |

Not measured yet: phones and the web.
