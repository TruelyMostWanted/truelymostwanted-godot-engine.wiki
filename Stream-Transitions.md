# Stream Transitions

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952)

An `AudioStreamTransition` says how one stream turns into the next: at once, both together, or one after the other. This page uses it for an arena, where calm music turns into fight music. Then it puts all transitions of the game into one list, which also works for playlists. Every name is explained in [[Class-AudioStreamTransition]], [[Class-AudioStreamTransitionRule]], [[Class-AudioStreamTransitions]] and [[Class-AudioStreamPlayer]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Make the files](#1-make-the-files)<br>
&emsp;4.2\. [2. Start the fight music](#2-start-the-fight-music)<br>
&emsp;4.3\. [3. Let the first drum hit through](#3-let-the-first-drum-hit-through)<br>
&emsp;4.4\. [4. Change without a file](#4-change-without-a-file)<br>
&emsp;4.5\. [5. One list for the whole game](#5-one-list-for-the-whole-game)<br>
&emsp;4.6\. [6. Let the songs of a playlist flow into each other](#6-let-the-songs-of-a-playlist-flow-into-each-other)<br>
&emsp;4.7\. [7. Know when it is done](#7-know-when-it-is-done)<br>
&emsp;4.8\. [8. Keep the music when the scene changes](#8-keep-the-music-when-the-scene-changes)<br>
&emsp;4.9\. [9. Change a sound at a place](#9-change-a-sound-at-a-place)<br>
&emsp;4.10\. [10. Pause and stop](#10-pause-and-stop)<br>
&emsp;4.11\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.12\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| Calm music that turns into fight music | An `AudioStreamTransition`, as on this page |
| One crossfade with a fixed time | `crossfade_to()`, see [[Audio-Player-Fades-And-Playlists]] |
| A change on the next beat or bar, or with a sound in between | `AudioStreamInteractive` |
| Drums that join the same piece of music | `AudioStreamSynchronized`, because its layers stay exactly together |
| The same changes everywhere in the game | One `AudioStreamTransitions` in the project settings |
| Songs one after another | `AudioStreamPlaylist`. It uses the same list, or its `fade_time` |
| A queue, or music that gets quieter while somebody speaks | [[Audio-Mixer]] |

## Where you see it

The player walks into the arena, and the fight music takes over:

![Sketch of a game: before the arena the calm music plays, in the arena it fades out while the fight music fades in](images/Stream-Transitions/game-arena.png)

The inspector draws each change. The dashed line is the old stream, the solid line is the new one:

![Sketch of the inspector of AudioStreamTransition: crossfade, fade out and in, cut, fade in of 0 seconds, linear curve, two different times](images/Stream-Transitions/inspector-transition.png)

The times in the sketches of this page only show the idea. The files you make below take 2 to 4 seconds per fade.

This is how a list with three rules looks in the editor:

![The inspector of an AudioStreamTransitions with a default transition, three rules and the button Add Rule](images/Stream-Transitions/inspector.png)

## Data model and files

A transition is a small file. It names no streams, so one file fits all your music. This is `res://music/to_calm.tres`:

```
[gd_resource type="AudioStreamTransition" format=3]

[resource]
mode = 2
fade_out_duration = 2.0
fade_in_duration = 3.0
```

`mode = 2` means fade out, then in. `curve` is not in the file, because it has its default, **Equal Power**.

A list names the songs and their transitions. It keeps only the files of the songs, so it loads no music:

```
[gd_resource type="AudioStreamTransitions" format=3]

[ext_resource type="AudioStreamTransition" path="res://music/to_fight.tres" id="1"]
[ext_resource type="AudioStreamTransition" path="res://music/gentle.tres" id="2"]

[sub_resource type="AudioStreamTransitionRule" id="rule_1"]
from_path = "uid://bq2c4calm0x1"
to_path = "uid://dk7w3fight0y"
transition = ExtResource("1")

[resource]
rules = Array[AudioStreamTransitionRule]([SubResource("rule_1")])
default_transition = ExtResource("2")
```

## Use it

The music is not part of the engine: put your own sounds into `res://music`. The [example](#example) has some of them:

| File | Used in step | In the example |
|---|---|---|
| `calm.ogg`, `fight.ogg` | 2 to 8 | The same names |
| `forest.ogg`, `river.ogg` | 6 | The same names |
| `victory.ogg`, for a won boss fight | 4 and 5 | Not there. It plays `forest.ogg` |
| `to_fight.tres`, `to_calm.tres` | 1 | The same files |
| `gentle.tres` | 5 | The same file |
| `cut.tres` | 5 | Not there. The script makes the cut, as in step 4 |

### 1. Make the files

1. Right-click the folder `music` in the FileSystem dock and choose **Create New > Resource...**. Pick `AudioStreamTransition` and save it as `to_fight.tres`.
2. Leave **Mode** at **Crossfade**. Set both times to 3 seconds.
3. Make a second file `to_calm.tres`. Set **Mode** to **Fade Out In**, **Fade Out Duration** to 2 seconds and **Fade In Duration** to 3 seconds. The picture in the inspector shows 2 seconds to silence, then 3 seconds to full volume.

### 2. Start the fight music

The arena is an `Area2D`. It knows the player for the music, both streams and both files:

**GDScript**
```gdscript
# arena.gd
extends Area2D

@export var music: AudioStreamPlayer
@export var calm: AudioStream
@export var fight: AudioStream
@export var to_fight: AudioStreamTransition
@export var to_calm: AudioStreamTransition

func _ready() -> void:
	body_entered.connect(_on_body_entered)
	body_exited.connect(_on_body_exited)

func _on_body_entered(_body: Node2D) -> void:
	music.transition_to(fight, to_fight)

func _on_body_exited(_body: Node2D) -> void:
	music.transition_to(calm, to_calm)
```

**C#**
```csharp
// Arena.cs
using Godot;

public partial class Arena : Area2D
{
    [Export] public AudioStreamPlayer Music { get; set; }
    [Export] public AudioStream Calm { get; set; }
    [Export] public AudioStream Fight { get; set; }
    [Export] public AudioStreamTransition ToFight { get; set; }
    [Export] public AudioStreamTransition ToCalm { get; set; }

    public override void _Ready()
    {
        BodyEntered += OnBodyEntered;
        BodyExited += OnBodyExited;
    }

    private void OnBodyEntered(Node2D body)
    {
        Music.TransitionTo(stream: Fight, transition: ToFight);
    }

    private void OnBodyExited(Node2D body)
    {
        Music.TransitionTo(stream: Calm, transition: ToCalm);
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/area2d.hpp>
#include <godot_cpp/classes/audio_stream.hpp>
#include <godot_cpp/classes/audio_stream_player.hpp>
#include <godot_cpp/classes/resource_loader.hpp>

using namespace godot;

class Arena : public Area2D {
	GDCLASS(Arena, Area2D)

	AudioStreamPlayer *music = nullptr;
	Ref<AudioStream> calm;
	Ref<AudioStream> fight;
	Ref<Resource> to_fight;
	Ref<Resource> to_calm;

	void _on_body_entered(Node2D *p_body) { music->call("transition_to", fight, to_fight); }
	void _on_body_exited(Node2D *p_body) { music->call("transition_to", calm, to_calm); }

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		ResourceLoader *loader = ResourceLoader::get_singleton();
		music = get_node<AudioStreamPlayer>("../Music");
		calm = loader->load("res://music/calm.ogg");
		fight = loader->load("res://music/fight.ogg");
		to_fight = loader->load("res://music/to_fight.tres");
		to_calm = loader->load("res://music/to_calm.tres");
		connect("body_entered", callable_mp(this, &Arena::_on_body_entered));
		connect("body_exited", callable_mp(this, &Arena::_on_body_exited));
	}
};
```

Choose the player, the streams and the files in the inspector of the arena:

![Sketch of the script editor with transition_to, the inspector of the arena and two errors in the debugger](images/Stream-Transitions/script-and-messages.png)

You do not have to check what plays at the moment. If two enemies call it, the fight music does not start twice. If the player runs away at once, the change turns around from the volume you hear:

![Sketch of six moments: normal crossfade, turned around, asked for twice, paused, a third stream, the old stream ends early](images/Stream-Transitions/change-moments.png)

### 3. Let the first drum hit through

If the fight music starts with a hit, a fade in swallows it. In `to_fight.tres`, set **Mode** to **Fade Out In** and **Fade In Duration** to 0. The calm music goes away, and the hit comes at full volume.

Two versions of the same piece get louder in the middle of a crossfade. Set **Curve** to **Linear** for them.

### 4. Change without a file

If your game has no list yet (step 5), a call without a transition is a crossfade of one second:

**GDScript**
```gdscript
music.transition_to(fight)
```

**C#**
```csharp
Music.TransitionTo(stream: Fight);
```

**C++ (GDExtension)**
```cpp
music->call("transition_to", fight);
```

A cut for the moment when the boss falls. `victory` is a sound of your own, exported like `fight` in step 2:

**GDScript**
```gdscript
func _on_boss_defeated() -> void:
	var cut := AudioStreamTransition.new()
	cut.mode = AudioStreamTransition.MODE_CUT
	music.transition_to(victory, cut)
```

**C#**
```csharp
private void OnBossDefeated()
{
    var cut = new AudioStreamTransition { Mode = AudioStreamTransition.ModeEnum.Cut };
    Music.TransitionTo(stream: Victory, transition: cut);
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/class_db_singleton.hpp>.
void Arena::_on_boss_defeated() {
	Ref<Resource> cut = ClassDBSingleton::get_singleton()->instantiate("AudioStreamTransition");
	cut->set("mode", 0); // MODE_CUT
	music->call("transition_to", victory, cut);
}
```

### 5. One list for the whole game

Until now, the arena chose the transition itself. With one list, the game knows how every two songs change, and the scripts only say which music comes next.

1. Create a resource `AudioStreamTransitions` and save it as `res://music/transitions.tres`.
2. Choose a **Default Transition**, for example a slow crossfade `gentle.tres`: make it as in step 1, with both times at 4 seconds. It is used for all songs without a rule.
3. Press **Add Rule**. Drop `calm.ogg` on the left side, `fight.ogg` on the right side and `to_fight.tres` below them.
4. Make a file `cut.tres` with **Mode** at **Cut**. Press **Add Rule** again for the end of a fight. Leave the left side at **Any stream**, and drop `victory.ogg` on the right side and `cut.tres` below.

![Sketch of the inspector of AudioStreamTransitions: a list with three rules, a list with marked rules, an empty list](images/Stream-Transitions/inspector-list.png)

5. Open **Project > Project Settings > Audio > Transitions** and choose the file as **Default List**.

![Sketch of the project setting and of an audio player, each with and without a list](images/Stream-Transitions/setting-and-player.png)

Now every player uses the list, and the arena needs no transition of its own:

**GDScript**
```gdscript
music.transition_to(fight) # Finds the rule from calm to fight.
music.transition_to(victory) # Finds the rule from any stream to victory.
```

**C#**
```csharp
Music.TransitionTo(stream: Fight); // Finds the rule from calm to fight.
Music.TransitionTo(stream: Victory); // Finds the rule from any stream to victory.
```

**C++ (GDExtension)**
```cpp
music->call("transition_to", fight); // Finds the rule from calm to fight.
music->call("transition_to", victory); // Finds the rule from any stream to victory.
```

The first one found is used:

| Step | Where |
|---|---|
| 1 | The transition in the call |
| 2 | A rule in the list of the player |
| 3 | A rule in the list of the project |
| 4 | **Default Transition** of the player's list |
| 5 | **Default Transition** of the project's list |
| 6 | A crossfade of one second, or the `fade_time` of a playlist |

A radio in the game can have a list of its own. Choose it at the player as **Transitions**, or set it in a script:

**GDScript**
```gdscript
$Radio.transitions = preload("res://music/radio_transitions.tres")
```

**C#**
```csharp
var radioTransitions = GD.Load<AudioStreamTransitions>(path: "res://music/radio_transitions.tres");
GetNode<AudioStreamPlayer2D>(path: "Radio").Transitions = radioTransitions;
```

**C++ (GDExtension)**
```cpp
Ref<Resource> radio_transitions = ResourceLoader::get_singleton()->load("res://music/radio_transitions.tres");
get_node<AudioStreamPlayer2D>("Radio")->set("transitions", radio_transitions);
```

### 6. Let the songs of a playlist flow into each other

A playlist needs nothing new. Its player looks into the same lists for every two songs that follow each other:

**GDScript**
```gdscript
func _ready() -> void:
	var playlist := AudioStreamPlaylist.new()
	playlist.add_stream(preload("res://music/forest.ogg"))
	playlist.add_stream(preload("res://music/river.ogg"))
	music.track_changed.connect(_on_track_changed)
	music.stream = playlist
	music.play()

func _on_track_changed(_index: int, stream: AudioStream) -> void:
	$NowPlaying.text = stream.resource_path.get_file()
```

**C#**
```csharp
public override void _Ready()
{
    var playlist = new AudioStreamPlaylist();
    playlist.AddStream(stream: GD.Load<AudioStream>(path: "res://music/forest.ogg"));
    playlist.AddStream(stream: GD.Load<AudioStream>(path: "res://music/river.ogg"));
    Music.TrackChanged += OnTrackChanged;
    Music.Stream = playlist;
    Music.Play();
}

private void OnTrackChanged(long index, AudioStream stream)
{
    GetNode<Label>(path: "NowPlaying").Text = stream.ResourcePath.GetFile();
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/audio_stream_playlist.hpp> and <godot_cpp/classes/label.hpp>.
void Level::_ready() {
	ResourceLoader *loader = ResourceLoader::get_singleton();
	Ref<AudioStreamPlaylist> playlist;
	playlist.instantiate();
	playlist->call("add_stream", loader->load("res://music/forest.ogg"));
	playlist->call("add_stream", loader->load("res://music/river.ogg"));
	music->connect("track_changed", callable_mp(this, &Level::_on_track_changed));
	music->set_stream(playlist);
	music->play();
}

void Level::_on_track_changed(int p_index, const Ref<AudioStream> &p_stream) {
	get_node<Label>("NowPlaying")->set_text(p_stream->get_path().get_file());
}
```

With a crossfade, the next song starts before the old one ends. The old one is silent exactly at its end:

![Sketch of six cases at the end of a song: crossfade, fade out and in, cut, no transition found, a very short song, a paused game](images/Stream-Transitions/playlist-tracks.png)

- `track_changed` comes when the next song starts to sound, not when the old one ends.
- A fade takes at most half of the shorter song.
- If you change the list while the playlist plays, the change counts from its next start on.

### 7. Know when it is done

`stream_changed` comes when the new stream starts, `fade_finished` when it is at full volume:

**GDScript**
```gdscript
func _ready() -> void:
	music.stream_changed.connect(_on_stream_changed)
	music.fade_finished.connect(_on_fade_finished)

func _on_stream_changed(stream: AudioStream) -> void:
	$NowPlaying.text = stream.resource_path.get_file()

func _on_fade_finished() -> void:
	$Gate.open()
```

**C#**
```csharp
public override void _Ready()
{
    Music.StreamChanged += OnStreamChanged;
    Music.FadeFinished += OnFadeFinished;
}

private void OnStreamChanged(AudioStream stream)
{
    GetNode<Label>(path: "NowPlaying").Text = stream.ResourcePath.GetFile();
}

private void OnFadeFinished()
{
    GetNode<Gate>(path: "Gate").Open();
}
```

**C++ (GDExtension)**
```cpp
void Arena::_ready() {
	music->connect("stream_changed", callable_mp(this, &Arena::_on_stream_changed));
	music->connect("fade_finished", callable_mp(this, &Arena::_on_fade_finished));
}

void Arena::_on_stream_changed(const Ref<AudioStream> &p_stream) {
	get_node<Label>("NowPlaying")->set_text(p_stream->get_path().get_file());
}

void Arena::_on_fade_finished() {
	get_node<Node>("Gate")->call("open");
}
```

If the stream plays already at full volume, nothing changes and no signal comes. So open the gate in the signal, and do not wait for it with `await`.

### 8. Keep the music when the scene changes

This step needs the `AudioStreamPlayerServer` of [#927](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/927) and works once #927 is merged.

A player in the scene goes away with the scene. A global player stays:

**GDScript**
```gdscript
func _ready() -> void:
	var global_music := AudioStreamPlayerServer.get_or_add_global_player(&"Music")
	global_music.transition_to(calm, to_calm)
```

**C#**
```csharp
public override void _Ready()
{
    AudioStreamPlayer globalMusic = AudioStreamPlayerServer.GetOrAddGlobalPlayer(name: "Music");
    globalMusic.TransitionTo(stream: Calm, transition: ToCalm);
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/engine.hpp>.
void Level::_ready() {
	Object *server = Engine::get_singleton()->get_singleton("AudioStreamPlayerServer");
	Object *global_music = server->call("get_or_add_global_player", StringName("Music"));
	global_music->call("transition_to", calm, to_calm);
}
```

Write this in every level. If the next level wants the same music, it simply goes on. See [[Controlling-All-Audio-Players]].

### 9. Change a sound at a place

`AudioStreamPlayer2D` and `AudioStreamPlayer3D` have the same call. A radio in the level turns from music to news, and both come from the radio:

**GDScript**
```gdscript
$Radio.transition_to(news, preload("res://music/to_calm.tres"))
```

**C#**
```csharp
var radio = GetNode<AudioStreamPlayer2D>(path: "Radio");
radio.TransitionTo(stream: News, transition: GD.Load<AudioStreamTransition>(path: "res://music/to_calm.tres"));
```

**C++ (GDExtension)**
```cpp
get_node<AudioStreamPlayer2D>("Radio")->call("transition_to", news, to_calm);
```

### 10. Pause and stop

With `get_tree().paused = true`, both streams and the change stand still. Afterwards they go on from the same point: position, volume and a stream that waits. The same counts for `stream_paused` and for the songs of a playlist. A player with `process_mode` **Always** is not paused, and neither is a global player, unless you change its `process_mode`.

`stop()` ends everything at once. `fade_out()` goes to silence, and a stream that was waiting does not start any more.

### When something goes wrong

| What you see or hear | Why |
|---|---|
| "Cannot change to a null stream; use fade_out() to fade to silence." | No stream is chosen in the inspector. The old one plays on. |
| "The fade out cannot take a negative time: -1 s. Nothing changed." | A time below 0. The old value stays. |
| The wrong transition is used | A closer rule fits, or the list of the player comes first. A rule for both songs always wins over **Any stream**. |
| A yellow line at a rule | The rule is never used. The line says why, for example a missing file. |
| One error about the list of the project | The file in the project settings is missing or is no list. Everything sounds as without a list. |
| The next song of a playlist starts too early | A crossfade overlaps. Take **Fade Out In** for these songs. |
| The new music never comes | Something called `play()` or `stop()` during the fade out. `transition_to()` starts the stream itself. |
| The music gets louder in the middle | Two versions of the same piece. Take the linear curve. |
| The music sounds hollow in the middle | The same instruments play twice. Take `AudioStreamSynchronized` or a fade out and in. |

### C++ (GDExtension)

The C++ examples above use `call()` and `set()`. godot-cpp knows `AudioStreamTransition`, `AudioStreamTransitions`, `add_stream()` and `transition_to()` by name only if you regenerate `extension_api.json` with this engine. Register `Arena` in your extension like any other class.

<!-- chapter 3: embed of the C++ example -->

## Example

The arena of this page with calm and fight music, in GDScript and in C#. It has no boss music: when the boss falls, it plays `forest.ogg`. Its list has a rule from any stream to `calm.ogg` with `to_calm.tres`, instead of the rule for `victory.ogg`.

<!-- chapter 3: link to the folder stream-transitions in the test project -->

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, also without threads. On the web, sounds played as samples get one volume step per frame, so times below 0.05 seconds can sound stepped. Sound starts there after the first click.
- The fades follow the speed of the game, like `fade_in()`. In slow motion they take longer.
- Equal loudness counts for a change that starts at full volume, with the same time for both fades.
- `AudioMixerServer` has its own fades and does not use these files, also for a playlist that it plays.
- A stream that a script makes has no file. Only **Any stream** and **Default Transition** fit it.
- Related: [[Audio-Player-Fades-And-Playlists]], [[Controlling-All-Audio-Players]], [[Audio-Mixer]]
- Issue: [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952)

## Measurements

Windows, debug build, headless, 200 players. Median of 3 runs, in microseconds per frame.

| What | Expected | Measured |
|---|---|---|
| No change running | 41, as before this feature | 36 |
| `transition_to()` running | at most 432, as `crossfade_to()` before this feature | 415 |
| `crossfade_to()` running | 432, as before this feature | 413 |

One block of the audio mix took 4.62 with a list of 200 rules and 4.61 without a list.
