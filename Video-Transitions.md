# Video Transitions

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417)

A `VideoStreamPlaylist` shows several films one after the other in one player, without an empty frame between them. A `VideoStreamTransition` says how one film turns into the next: at once, as a crossfade, through a color, or with your own shader. This page builds the intro of a game, then a TV with channels. Every name is explained in [[Class-VideoStreamPlaylist]], [[Class-VideoStreamTransition]], [[Class-VideoStreamTransitionRule]], [[Class-VideoStreamTransitions]] and [[Class-VideoStreamPlayer]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Put the films in a list](#1-put-the-films-in-a-list)<br>
&emsp;4.2\. [2. Skip a film, and open the menu at the end](#2-skip-a-film-and-open-the-menu-at-the-end)<br>
&emsp;4.3\. [3. Make a transition](#3-make-a-transition)<br>
&emsp;4.4\. [4. One list for the whole game](#4-one-list-for-the-whole-game)<br>
&emsp;4.5\. [5. Another list for the web and for phones](#5-another-list-for-the-web-and-for-phones)<br>
&emsp;4.6\. [6. Change the channel](#6-change-the-channel)<br>
&emsp;4.7\. [7. Write your own shader](#7-write-your-own-shader)<br>
&emsp;4.8\. [8. Know when it is done](#8-know-when-it-is-done)<br>
&emsp;4.9\. [9. Pause and stop](#9-pause-and-stop)<br>
&emsp;4.10\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.11\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| The films of an intro, one after the other | A `VideoStreamPlaylist`, as on this page |
| Another film at any moment, such as a TV channel | `transition_to()`, step 6 |
| The same changes everywhere in the game | One `VideoStreamTransitions` in the project settings, step 4 |
| One film on many surfaces | `target_texture`, see [[Video-On-Many-Surfaces]] |
| A change between two scenes | [[Scene-Transitions]] |
| A change between two pieces of music | [[Stream-Transitions]] |

## Where you see it

The intro turns from one film into the next. Later, all TVs in a level change the channel together:

![Sketch of a game: the studio film, a crossfade to the next film, the menu after the last film, and two TVs that change the channel with a wipe](images/Video-Transitions/game-films.png)

The inspector shows each change as five small pictures:

![Sketch of the inspector of VideoStreamTransition: crossfade, through black, cut, own shader, a white flash, and a shader that does not fit](images/Video-Transitions/inspector-transition.png)

<!-- chapter 3: screenshot images/Video-Transitions/inspector.png -->

## Data model and files

A playlist is a small file. It names the films, it does not contain them. This is `res://films/intro.tres`:

```
[gd_resource type="VideoStreamPlaylist" format=3]

[ext_resource type="VideoStream" path="res://films/studio.webm" id="1"]
[ext_resource type="VideoStream" path="res://films/engine.webm" id="2"]
[ext_resource type="VideoStream" path="res://films/story.ogv" id="3"]

[resource]
streams = Array[VideoStream]([ExtResource("1"), ExtResource("2"), ExtResource("3")])
```

A transition names no films, so one file fits all of them. This is `res://films/black.tres`:

```
[gd_resource type="VideoStreamTransition" format=3]

[resource]
mode = 2
fade_out_duration = 0.5
fade_in_duration = 0.5
```

`mode = 2` means fade out, then in. The color is not in the file, because it has its default, black.

## Use it

### 1. Put the films in a list

1. Right-click the folder `films` in the FileSystem dock and choose **Create New > Resource...**. Pick `VideoStreamPlaylist` and save it as `intro.tres`.
2. Drop `studio.webm`, `engine.webm` and `story.ogv` on **Streams**. The arrows change the order.
3. Add a `VideoStreamPlayer` to the scene of your intro. Choose `intro.tres` as **Stream** and turn on **Autoplay**.

![Sketch of the inspector of VideoStreamPlaylist: three films, marked films, an empty list](images/Video-Transitions/inspector-playlist.png)

Start the scene. The films follow each other, and the first picture of a film comes directly after the last one before it. With **Loop** of the player, the list repeats. With **Shuffle** of the list, each round has a new order.

A list in a script:

**GDScript**
```gdscript
func play_extras() -> void:
	var extras := VideoStreamPlaylist.new()
	extras.add_stream(load("user://extras/making_of.webm"))
	extras.add_stream(load("user://extras/outtakes.webm"))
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

### 2. Skip a film, and open the menu at the end

Any key goes to the next film. `finished` comes once, after the last one:

**GDScript**
```gdscript
# intro.gd
extends Control

@export var intro: VideoStreamPlaylist

@onready var player: VideoStreamPlayer = $Player

func _ready() -> void:
	player.finished.connect(_open_menu)
	player.track_changed.connect(_on_track_changed)

func _unhandled_key_input(event: InputEvent) -> void:
	if not event.is_pressed() or event.is_echo():
		return
	var next := player.get_current_track_index() + 1
	if next < intro.streams.size():
		player.play_track(next)
	else:
		_open_menu()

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
    [Export] public VideoStreamPlaylist IntroFilms { get; set; }

    private VideoStreamPlayer _player;

    public override void _Ready()
    {
        _player = GetNode<VideoStreamPlayer>(path: "Player");
        _player.Finished += OpenMenu;
        _player.TrackChanged += OnTrackChanged;
    }

    public override void _UnhandledKeyInput(InputEvent @event)
    {
        if (!@event.IsPressed() || @event.IsEcho())
        {
            return;
        }
        int next = _player.GetCurrentTrackIndex() + 1;
        if (next < IntroFilms.Streams.Count)
        {
            _player.PlayTrack(index: next);
        }
        else
        {
            OpenMenu();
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
	if (!p_event->is_pressed() || p_event->is_echo()) {
		return;
	}
	const int next = int(player->call("get_current_track_index")) + 1;
	const Array streams = player->get_stream()->get("streams");
	if (next < streams.size()) {
		player->call("play_track", next);
	} else {
		_open_menu();
	}
}

void Intro::_on_track_changed(int p_index, const Ref<VideoStream> &p_stream) {
	get_node<Label>("SkipHint")->set_visible(p_index > 0);
}

void Intro::_open_menu() {
	get_tree()->change_scene_to_file("res://ui/menu.tscn");
}
```

A saved playlist also works as a cutscene: choose `intro.tres` as **Video Path** of a [[Class-Cutscene]]. A [[Class-SubtitlePlayer]] shows the subtitles of the film that is visible.

### 3. Make a transition

1. Create a resource `VideoStreamTransition` and save it as `black.tres`. Set **Mode** to **Fade Out In** and both times to 0.5 seconds. Each film now turns into black, and the next one comes out of it.
2. Make a second file `crossfade.tres`. Leave **Mode** at **Crossfade** and **Duration** at 1 second.

The sound goes along: it gets quiet and loud together with the picture. For a flash, take white as **Color** and a short **Fade Out Duration**.

### 4. One list for the whole game

1. Create a resource `VideoStreamTransitions` and save it as `res://films/transitions.tres`.
2. Choose `black.tres` as **Default Transition**. It is used for all films without a rule.
3. Press **Add Rule**. Drop `studio.webm` on the left side, `engine.webm` on the right side and `crossfade.tres` below them.

![Sketch of the inspector of VideoStreamTransitions: a list with three rules, a list with marked rules, an empty list](images/Video-Transitions/inspector-list.png)

4. Open **Project > Project Settings > Video > Transitions** and choose the file as **Default List**.

![Sketch of the project setting and of a video player, each with and without a list](images/Video-Transitions/setting-and-player.png)

Now the studio film crossfades into the engine film, and the engine film goes through black into the story. No script is needed. The change ends exactly with the old film:

![Sketch of six cases at the end of a film: crossfade, fade out and in, cut, a very short film, unknown length, a missing file](images/Video-Transitions/playlist-films.png)

The first one found is used:

| Step | Where |
|---|---|
| 1 | The transition in the call, step 6 |
| 2 | A rule in the list of the player |
| 3 | A rule in the list of the project |
| 4 | **Default Transition** of the player's list |
| 5 | **Default Transition** of the project's list |
| 6 | A cut between the films of a playlist, or a crossfade of one second for `transition_to()` |

### 5. Another list for the web and for phones

A crossfade decodes two films at once. That can be too much for a phone or a browser. A cut and a fade through a color play one film at a time.

1. Make a second list `res://films/web.tres` with `black.tres` as **Default Transition** and no rules.
2. Select **Default List** in the project settings, press **Add Override** and choose **web**. Do the same for **mobile**.
3. Choose `web.tres` in both new rows.

### 6. Change the channel

A TV in the level shows films in a texture, as in [[Video-On-Many-Surfaces]]. `transition_to()` changes to another film at any moment, and every surface with the texture shows the change:

**GDScript**
```gdscript
# tv.gd
extends Node3D

@export var player: VideoStreamPlayer
@export var channels: Array[VideoStream]

var current := 0

func next_channel() -> void:
	current = (current + 1) % channels.size()
	player.transition_to(channels[current])
```

**C#**
```csharp
// Tv.cs
using Godot;
using Godot.Collections;

public partial class Tv : Node3D
{
    [Export] public VideoStreamPlayer Player { get; set; }
    [Export] public Array<VideoStream> Channels { get; set; } = [];

    private int _current;

    public void NextChannel()
    {
        _current = (_current + 1) % Channels.Count;
        Player.TransitionTo(stream: Channels[_current]);
    }
}
```

**C++ (GDExtension)**
```cpp
void Tv::next_channel() {
	current = (current + 1) % channels.size();
	player->call("transition_to", channels[current]);
}
```

![Sketch of the script editor with transition_to, the inspector of the TV and three errors in the debugger](images/Video-Transitions/script-and-messages.png)

You do not have to check what plays at the moment. The same channel again simply goes on. Back to the old channel, the change runs backwards. With a third channel, the picture you see stands still and goes away:

![Sketch of six moments: turned around, a third film, paused game, the old film ends early, asked for twice, nothing plays yet](images/Video-Transitions/change-moments.png)

The TV can have its own list. Choose it at the player as **Transitions**, or name a transition in the call:

**GDScript**
```gdscript
player.transitions = preload("res://films/tv_channels.tres")
player.transition_to(news, preload("res://films/wipe.tres"))
```

**C#**
```csharp
Player.Transitions = GD.Load<VideoStreamTransitions>(path: "res://films/tv_channels.tres");
Player.TransitionTo(stream: News, transition: GD.Load<VideoStreamTransition>(path: "res://films/wipe.tres"));
```

**C++ (GDExtension)**
```cpp
ResourceLoader *loader = ResourceLoader::get_singleton();
player->set("transitions", loader->load("res://films/tv_channels.tres"));
player->call("transition_to", news, loader->load("res://films/wipe.tres"));
```

### 7. Write your own shader

A wipe moves the new film over the old one. Create a shader `res://films/wipe.gdshader`:

```glsl
shader_type texture_blit;
render_mode blend_disabled;

uniform sampler2D old_picture : hint_blit_source0;
uniform sampler2D new_picture : hint_blit_source1;
uniform float progress;

void blit() {
	COLOR0 = UV.x < progress ? texture(new_picture, UV) : texture(old_picture, UV);
}
```

1. Create a resource `VideoStreamTransition` and save it as `wipe.tres`. Set **Mode** to **Shader**.
2. Create a new `ShaderMaterial` at **Material** and choose `wipe.gdshader` as its shader. The small pictures show the wipe at once.

The player gives the shader both pictures and `progress` from 0.0 to 1.0. Do not use `TIME`: it goes on in a paused game.

### 8. Know when it is done

`track_changed` comes when the next film of a list starts, `stream_changed` when `transition_to()` starts a film. `transition_finished` comes when the new film is fully visible:

**GDScript**
```gdscript
func _ready() -> void:
	player.transition_finished.connect(_on_transition_finished)

func _on_transition_finished() -> void:
	$ChannelName.text = channels[current].resource_path.get_file()
```

**C#**
```csharp
public override void _Ready()
{
    Player.TransitionFinished += OnTransitionFinished;
}

private void OnTransitionFinished()
{
    GetNode<Label3D>(path: "ChannelName").Text = Channels[_current].ResourcePath.GetFile();
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/label3d.hpp>.
void Tv::_ready() {
	player->connect("transition_finished", callable_mp(this, &Tv::_on_transition_finished));
}

void Tv::_on_transition_finished() {
	Ref<VideoStream> channel = channels[current];
	get_node<Label3D>("ChannelName")->set_text(channel->get_path().get_file());
}
```

If the film plays already, nothing changes and no signal comes. So use the signal, and do not wait for it with `await`.

### 9. Pause and stop

With `get_tree().paused = true`, both films, both sounds and the change stand still. Afterwards they go on from the same point. The same counts for **Paused** of the player. A player with `process_mode` **Always** is not paused.

`stop()` ends everything at once. A jump with `stream_position` ends the change and stays in the new film.

### When something goes wrong

| What you see or hear | Why |
|---|---|
| "Cannot change to a null stream; use stop() to end the video." | No film is chosen. The old one plays on. |
| "The film res://films/old_logo.webm cannot be opened. The playlist goes on with the next one." | The file is missing or broken. |
| "The material of the transition is missing or has no texture_blit shader. A crossfade is used." | The first line of the shader must be `shader_type texture_blit;`. |
| A yellow line in the inspector | The film or the rule is never used. The line says why. |
| The wrong transition is used | A closer rule fits, or the list of the player comes first. |
| It cuts, although there is a rule | The length of the old film is not known, as with some films recorded by a browser. Convert the film once with a tool such as ffmpeg. |
| The change is shorter than its **Duration** | One of the films is very short. A change takes at most half of it. |
| The old picture is stretched during the change | The films have different shapes. Use one size for all films of an intro. |
| The films stutter during a crossfade | Two films are too much for the device. Use smaller films, or another list, step 5. |
| A surface keeps showing an old film | It uses `get_video_texture()`. Take `target_texture`. |

### C++ (GDExtension)

The C++ examples above use `call()`, `set()` and `connect()`. godot-cpp knows `VideoStreamPlaylist`, `VideoStreamTransition`, `play_track()` and `transition_to()` by name only if you regenerate `extension_api.json` with this engine. `Intro` and `Tv` are classes of your extension. `player`, `channels` and `current` are their members.

<!-- chapter 3: embed of the C++ example -->

## Example

The intro with three films and the TV with channels, in GDScript and in C#.

<!-- chapter 3: link to the folder video-transitions in the test project -->

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, also without threads, in all three renderers. It works with `.webm`, `.ogv` and formats of extensions, also mixed in one list.
- The next film of a list is opened half a second early. Opening a film took 3 to 20 ms on a fast computer.
- The change follows the speed of the film. With **Speed Scale** 2 it takes half the time.
- A list has no total length, because a film tells its length only after it is opened.
- Films do not play in the editor, as before.
- Related: [[Video-On-Many-Surfaces]], [[Stream-Transitions]], [[WebM-Video]], [[Video-Files]]
- Issue: [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417)

## Measurements

<!-- chapter 3: frames without a picture, one film against two films, phone and web, Expected | Measured -->
