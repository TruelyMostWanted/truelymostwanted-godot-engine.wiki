# Video Transitions

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417)

With one line of script, a video player changes from one film to another, without an empty frame. A `VideoStreamTransition` says how it looks: at once, as a crossfade, through a color, or with your own shader. This page builds a TV with channels, then one list of changes for the whole game. Every name is explained in [[Class-VideoStreamTransition]], [[Class-VideoStreamTransitionRule]], [[Class-VideoStreamTransitions]] and [[Class-VideoStreamPlayer]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Make a transition](#1-make-a-transition)<br>
&emsp;4.2\. [2. Change the channel](#2-change-the-channel)<br>
&emsp;4.3\. [3. One list for the whole game](#3-one-list-for-the-whole-game)<br>
&emsp;4.4\. [4. Another list for the web and for phones](#4-another-list-for-the-web-and-for-phones)<br>
&emsp;4.5\. [5. Write your own shader](#5-write-your-own-shader)<br>
&emsp;4.6\. [6. Know when it is done](#6-know-when-it-is-done)<br>
&emsp;4.7\. [7. Pause and stop](#7-pause-and-stop)<br>
&emsp;4.8\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.9\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| Another film at any moment, such as a TV channel | `transition_to()`, step 2 |
| The same changes everywhere in the game | One `VideoStreamTransitions` in the project settings, step 3 |
| Several films one after the other, without a script | [[Video-Playlists]] |
| One film on many surfaces | `target_texture`, see [[Video-On-Many-Surfaces]] |
| A change between two scenes | [[Scene-Transitions]] |
| A change between two pieces of music | [[Stream-Transitions]] |

## Where you see it

All TVs in a level change the channel together:

![Sketch of a game: two TVs in a room show the same film, then both change the channel with a wipe](images/Video-Transitions/game-films.png)

The inspector shows each change as five small pictures:

![Sketch of the inspector of VideoStreamTransition: crossfade, through black, cut, own shader, a white flash, and a shader that does not fit](images/Video-Transitions/inspector-transition.png)

<!-- chapter 3: screenshot images/Video-Transitions/inspector.png -->

## Data model and files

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

### 1. Make a transition

1. Create a resource `VideoStreamTransition` and save it as `black.tres`. Set **Mode** to **Fade Out In** and both times to 0.5 seconds. With it, the old film turns into black, and the new one comes out of it.
2. Make a second file `crossfade.tres`. Leave **Mode** at **Crossfade** and **Duration** at 1 second.

The sound goes along: it gets quiet and loud together with the picture. For a flash, take white as **Color** and a short **Fade Out Duration**.

### 2. Change the channel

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
// Needs <godot_cpp/classes/resource_loader.hpp>, <godot_cpp/classes/video_stream.hpp> and <godot_cpp/classes/video_stream_player.hpp>.
void Tv::next_channel() {
	current = (current + 1) % channels.size();
	player->call("transition_to", channels[current]);
}
```

![Sketch of the script editor with transition_to, the inspector of the TV and three errors in the debugger](images/Video-Transitions/script-and-messages.png)

You do not have to check what plays at the moment. The same channel again simply goes on. Back to the old channel, the change runs backwards. With a third channel, the picture you see stands still and goes away:

![Sketch of six moments: turned around, a third film, paused game, the old film ends early, asked for twice, nothing plays yet](images/Video-Transitions/change-moments.png)

Without a transition in the call, it is a crossfade of one second. Name another one like this:

**GDScript**
```gdscript
player.transition_to(news, preload("res://films/black.tres"))
```

**C#**
```csharp
Player.TransitionTo(stream: News, transition: GD.Load<VideoStreamTransition>(path: "res://films/black.tres"));
```

**C++ (GDExtension)**
```cpp
ResourceLoader *loader = ResourceLoader::get_singleton();
player->call("transition_to", news, loader->load("res://films/black.tres"));
```

### 3. One list for the whole game

1. Create a resource `VideoStreamTransitions` and save it as `res://films/transitions.tres`.
2. Choose `black.tres` as **Default Transition**. It is used for all films without a rule.
3. Press **Add Rule**. Leave the left side at **Any stream**, drop `menu_loop.webm` on the right side and `crossfade.tres` below them.

![Sketch of the inspector of VideoStreamTransitions: a list with three rules, a list with marked rules, an empty list](images/Video-Transitions/inspector-list.png)

4. Open **Project > Project Settings > Video > Transitions** and choose the file as **Default List**.

![Sketch of the project setting and of a video player, each with and without a list](images/Video-Transitions/setting-and-player.png)

Now every `transition_to()` in the game goes through black, and the way back to the film of the menu is a crossfade. No script has to name a transition.

One player can have a list of its own. Save it as `tv_channels.tres` and choose it at the TV as **Transitions**, or set it in a script:

**GDScript**
```gdscript
player.transitions = preload("res://films/tv_channels.tres")
```

**C#**
```csharp
Player.Transitions = GD.Load<VideoStreamTransitions>(path: "res://films/tv_channels.tres");
```

**C++ (GDExtension)**
```cpp
player->set("transitions", ResourceLoader::get_singleton()->load("res://films/tv_channels.tres"));
```

The first one found is used:

| Step | Where |
|---|---|
| 1 | The transition in the call, step 2 |
| 2 | A rule in the list of the player |
| 3 | A rule in the list of the project |
| 4 | **Default Transition** of the player's list |
| 5 | **Default Transition** of the project's list |
| 6 | A crossfade of one second |

### 4. Another list for the web and for phones

A crossfade decodes two films at once. That can be too much for a phone or a browser. A cut and a fade through a color play one film at a time.

1. Make a second list `res://films/web.tres` with `black.tres` as **Default Transition** and no rules.
2. Select **Default List** in the project settings, press **Add Override** and choose **web**. Do the same for **mobile**.
3. Choose `web.tres` in both new rows.

### 5. Write your own shader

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

### 6. Know when it is done

`stream_changed` comes when the new film starts. From then on, a [[Class-SubtitlePlayer]] shows its subtitles. `transition_finished` comes when the new film is fully visible:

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

### 7. Pause and stop

With `get_tree().paused = true`, both films, both sounds and the change stand still. Afterwards they go on from the same point. The same counts for **Paused** of the player. A player with `process_mode` **Always** is not paused.

`stop()` ends everything at once. A jump with `stream_position` ends the change and stays in the new film.

### When something goes wrong

| What you see or hear | Why |
|---|---|
| "Cannot change to a null stream; use stop() to end the video." | No film is chosen. The old one plays on. |
| "The film res://films/old_logo.webm cannot be opened. The old film goes on." | The file is missing or broken. |
| "The material of the transition is missing or has no texture_blit shader. A crossfade is used." | The first line of the shader must be `shader_type texture_blit;`. |
| A yellow line in the inspector | The rule is never used, or the shader does not fit. The line says why. |
| The wrong transition is used | A closer rule fits, or the list of the player comes first. |
| The old picture is stretched during the change | The films have different shapes. Use one size for all channels. |
| The films stutter during a crossfade | Two films are too much for the device. Use smaller films, or another list, step 4. |
| A surface keeps showing an old film | It uses `get_video_texture()`. Take `target_texture`. |

### C++ (GDExtension)

The C++ examples above use `call()`, `set()` and `connect()`. godot-cpp knows `VideoStreamTransition`, `VideoStreamTransitions` and `transition_to()` by name only if you regenerate `extension_api.json` with this engine. `Tv` is a class of your extension. `player`, `channels` and `current` are their members.

<!-- chapter 3: embed of the C++ example -->

## Example

The TV with channels and the list of the game, in GDScript and in C#.

<!-- chapter 3: link to the folder video-transitions in the test project -->

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, also without threads, in all three renderers. It works with `.webm`, `.ogv` and formats of extensions, also from one format to another.
- The new film is opened while the old one plays. Opening a film took 3 to 20 ms on a fast computer.
- The change follows the speed of the film. With **Speed Scale** 2 it takes half the time.
- Films do not play in the editor, as before.
- Related: [[Video-Playlists]], [[Video-On-Many-Surfaces]], [[Stream-Transitions]], [[WebM-Video]], [[Video-Files]]
- Issue: [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417)

## Measurements

<!-- chapter 3: frames without a picture, one film against two films, phone and web, Expected | Measured -->
