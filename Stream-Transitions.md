# Stream Transitions

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952)

Calm music turns into fight music when the player walks into the arena. An `AudioStreamTransition` says how: at once, both together, or one after the other. Every name is explained in [[Class-AudioStreamTransition]], [[Class-AudioStreamTransitionRule]], [[Class-AudioStreamTransitions]] and [[Class-AudioStreamPlayer]].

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
| Calm music that turns into fight music | An `AudioStreamTransition` |
| The same changes everywhere in the game | One `AudioStreamTransitions` in the project settings |
| One crossfade with a fixed time | `crossfade_to()`, see [[Audio-Player-Fades-And-Playlists]] |
| A change on the next beat or bar, or with a sound in between | `AudioStreamInteractive` |
| Drums that join the same piece of music | `AudioStreamSynchronized`: its layers stay exactly together |
| A queue, or music that gets quieter while somebody speaks | [[Audio-Mixer]] |

## Where you see it

In the game:

![Sketch of a game: the calm music fades out in the arena while the fight music fades in](images/Stream-Transitions/game-arena.png)

In the inspector of a transition. The dashed line is the old stream, the solid line the new one. The times are examples:

![Sketch of the inspector of AudioStreamTransition with six different changes](images/Stream-Transitions/inspector-transition.png)

In the inspector of a list:

![The inspector of an AudioStreamTransitions with three rules and the button Add Rule](images/Stream-Transitions/inspector.png)

## Data model and files

A transition names no streams, so one file fits all your music. This is `res://music/to_calm.tres`, without the values at their default:

```
[gd_resource type="AudioStreamTransition" format=3]

[resource]
mode = 2
fade_out_duration = 2.0
fade_in_duration = 3.0
```

A list holds rules: from this song to that song with this transition. It keeps only their paths, so it loads no music.

## Use it

Put your own sounds into `res://music`. This page uses `calm.ogg`, `fight.ogg`, `victory.ogg`, `forest.ogg` and `river.ogg`.

### 1. Make the files

1. Right-click the folder `music` in the FileSystem dock and choose **Create New > Resource...**. Pick `AudioStreamTransition` and save it as `to_fight.tres`. Leave **Mode** at **Crossfade** and set both times to 3 seconds.
2. Make `to_calm.tres` the same way: **Mode** **Fade Out In**, **Fade Out Duration** 2 seconds, **Fade In Duration** 3 seconds.

### 2. Start the fight music

The arena is an `Area2D`:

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
	body_entered.connect(func(_body): music.transition_to(fight, to_fight))
	body_exited.connect(func(_body): music.transition_to(calm, to_calm))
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
        BodyEntered += _ => Music.TransitionTo(stream: Fight, transition: ToFight);
        BodyExited += _ => Music.TransitionTo(stream: Calm, transition: ToCalm);
    }
}
```

**C++ (GDExtension)**
```cpp
Ref<Resource> to_fight = ResourceLoader::get_singleton()->load("res://music/to_fight.tres");
music->call("transition_to", fight, to_fight);
```

Choose the player, the streams and the files in the inspector of the arena:

![Sketch of the script, the inspector of the arena and two errors in the debugger](images/Stream-Transitions/script-and-messages.png)

You do not have to check what plays. A second call does not start the fight music twice. If the player runs away at once, the change turns around from the volume you hear:

![Sketch of six moments: crossfade, turned around, asked for twice, paused, a third stream, the old stream ends early](images/Stream-Transitions/change-moments.png)

### 3. Let the first drum hit through

A fade in swallows a hit at the start of the fight music. In `to_fight.tres`, set **Mode** to **Fade Out In** and **Fade In Duration** to 0: the calm music goes away, then the hit comes at full volume.

### 4. Change without a file

Without a transition and without a list (step 5), the call is a crossfade of one second. A transition can also come from the script, here a cut for the moment when the boss falls:

**GDScript**
```gdscript
music.transition_to(fight) # Crossfade of one second.

var cut := AudioStreamTransition.new()
cut.mode = AudioStreamTransition.MODE_CUT
music.transition_to(victory, cut)
```

**C#**
```csharp
Music.TransitionTo(stream: Fight); // Crossfade of one second.

var cut = new AudioStreamTransition { Mode = AudioStreamTransition.ModeEnum.Cut };
Music.TransitionTo(stream: Victory, transition: cut);
```

**C++ (GDExtension)**
```cpp
Ref<Resource> cut = ClassDBSingleton::get_singleton()->instantiate("AudioStreamTransition");
cut->set("mode", 0); // MODE_CUT
music->call("transition_to", victory, cut);
```

### 5. One list for the whole game

The list knows how every two songs change. The scripts only say which music comes next.

1. Create a resource `AudioStreamTransitions` and save it as `res://music/transitions.tres`.
2. Make a slow crossfade `gentle.tres` with both times at 4 seconds and choose it as **Default Transition**. It is for all songs without a rule.
3. Press **Add Rule**. Drop `calm.ogg` on the left side, `fight.ogg` on the right side and `to_fight.tres` below them.
4. Make `cut.tres` with **Mode** at **Cut**. Press **Add Rule** again, leave the left side at **Any stream**, and drop `victory.ogg` on the right side and `cut.tres` below.

![Sketch of three lists in the inspector: with rules, with marked rules, empty](images/Stream-Transitions/inspector-list.png)

5. Open **Project > Project Settings > Audio > Transitions** and choose the file as **Default List**.

![Sketch of the project setting and of an audio player, with and without a list](images/Stream-Transitions/setting-and-player.png)

Now `music.transition_to(fight)` finds the first rule and `music.transition_to(victory)` the second. A radio can have a list of its own, as **Transitions** of its player or in a script:

**GDScript**
```gdscript
$Radio.transitions = preload("res://music/radio_transitions.tres")
```

**C#**
```csharp
GetNode<AudioStreamPlayer2D>(path: "Radio").Transitions =
        GD.Load<AudioStreamTransitions>(path: "res://music/radio_transitions.tres");
```

The first one found is used:

1. The transition in the call
2. A rule in the list of the player, then in the list of the project
3. **Default Transition** of the player's list, then of the project's list
4. A crossfade of one second, or the `fade_time` of a playlist

Which rule of one list wins: [`find_rule()`](Class-AudioStreamTransitions#find_rule).

### 6. Let the songs of a playlist flow into each other

The songs of a playlist use the same lists, without a call:

**GDScript**
```gdscript
var playlist := AudioStreamPlaylist.new()
playlist.add_stream(preload("res://music/forest.ogg"))
playlist.add_stream(preload("res://music/river.ogg"))
music.stream = playlist
music.play()
```

**C#**
```csharp
var playlist = new AudioStreamPlaylist();
playlist.AddStream(stream: GD.Load<AudioStream>(path: "res://music/forest.ogg"));
playlist.AddStream(stream: GD.Load<AudioStream>(path: "res://music/river.ogg"));
Music.Stream = playlist;
Music.Play();
```

With a crossfade, the next song starts early, and the old one is silent exactly at its end:

![Sketch of six cases at the end of a song: crossfade, fade out and in, cut, no transition, a very short song, a paused game](images/Stream-Transitions/playlist-tracks.png)

- A fade takes at most half of the shorter song.
- A changed list counts from the next start of the playlist on.

### 7. Know when it is done

`stream_changed` comes when the new stream starts, `fade_finished` when it is at full volume. In a playlist, `track_changed` comes when the next song starts to sound:

**GDScript**
```gdscript
music.stream_changed.connect(func(stream): $NowPlaying.text = stream.resource_path.get_file())
music.fade_finished.connect(func(): $Gate.open())
music.track_changed.connect(func(_index, stream): $NowPlaying.text = stream.resource_path.get_file())
```

**C#**
```csharp
Music.StreamChanged += stream => GetNode<Label>(path: "NowPlaying").Text = stream.ResourcePath.GetFile();
Music.FadeFinished += () => GetNode<Gate>(path: "Gate").Open();
Music.TrackChanged += (index, stream) => GetNode<Label>(path: "NowPlaying").Text = stream.ResourcePath.GetFile();
```

**C++ (GDExtension)**
```cpp
music->connect("fade_finished", callable_mp(this, &Arena::_on_fade_finished));
```

> [!WARNING]
> Do not wait for these signals with `await`. If the stream plays already at full volume, nothing changes and no signal comes.

### 8. Keep the music when the scene changes

This step works once [#927](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/927) is merged. A player in the scene goes away with the scene, a global player of its `AudioStreamPlayerServer` stays. Write this in every level; the same music simply goes on:

**GDScript**
```gdscript
AudioStreamPlayerServer.get_or_add_global_player(&"Music").transition_to(calm, to_calm)
```

**C#**
```csharp
AudioStreamPlayerServer.GetOrAddGlobalPlayer(name: "Music").TransitionTo(stream: Calm, transition: ToCalm);
```

More, also for C++: [[Controlling-All-Audio-Players]].

### 9. Change a sound at a place

`AudioStreamPlayer2D` and `AudioStreamPlayer3D` have the same call, in C# `TransitionTo()`. With `$Radio.transition_to(news, to_calm)`, a radio turns from music to news, and both come from the radio.

### 10. Pause and stop

- **`get_tree().paused` or `stream_paused`:** both streams, the change and a stream that waits stand still, then go on from the same point, also in a playlist. When the game is paused, a player with `process_mode` **Always** plays on. A global player is set like that.
- **`stop()`:** ends everything at once.
- **`fade_out()`:** goes to silence. A stream that was waiting does not start any more.

### When something goes wrong

| What you see or hear | Why |
|---|---|
| "Cannot change to a null stream; use fade_out() to fade to silence." | No stream is chosen in the inspector. The old one plays on. |
| "The fade out cannot take a negative time: -1 s. Nothing changed." | The old value stays. |
| One error about the list of the project | Its file is missing or is no list. Everything sounds as without a list. |
| A yellow line at a rule | The rule is never used. The line says why. |
| The wrong transition is used | A closer rule fits, or the list of the player comes first. |
| No rule fits a stream made in a script | It has no file. Only **Any stream** and **Default Transition** fit it. |
| The next song of a playlist starts too early | A crossfade overlaps. Take **Fade Out In**. |
| The new music never comes | Something called `play()` or `stop()` during the fade out. |
| The music gets louder in the middle | Two versions of the same piece. Set **Curve** to **Linear**. |
| It sounds hollow in the middle | The same instruments play twice. Take `AudioStreamSynchronized` or **Fade Out In**. |

### C++ (GDExtension)

The C++ lines above use `call()` and `set()`. godot-cpp knows the new names only if you regenerate `extension_api.json` with this engine.

<!-- chapter 3: embed of the C++ example -->

## Example

The arena of this page in GDScript and C#. It has no `victory.ogg`: when the boss falls, it cuts to `forest.ogg`. The second rule of its list goes from any stream to `calm.ogg`.

<!-- chapter 3: link to the folder stream-transitions in the test project -->

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, also without threads. On the web, sound starts after the first click, and with sounds played as samples, times below 0.05 seconds can sound stepped.
- The fades follow the speed of the game, like `fade_in()`. In slow motion they take longer.
- `AudioMixerServer` does not use these files, also not for its playlists.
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
