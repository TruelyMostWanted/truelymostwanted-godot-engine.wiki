# VideoStreamPlaylist

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURES:** [#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564)

**Inherits:** [VideoStream](Class-VideoStream) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

Several films that a video player shows one after the other.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [loop](#loop)<br>
&emsp;5.2\. [loop_track](#loop_track)<br>
&emsp;5.3\. [shuffle](#shuffle)<br>
&emsp;5.4\. [streams](#streams)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_stream](#add_stream)<br>
&emsp;6.2\. [find_stream](#find_stream)<br>
&emsp;6.3\. [get_stream_name](#get_stream_name)<br>
&emsp;6.4\. [insert_stream](#insert_stream)<br>
&emsp;6.5\. [move_stream](#move_stream)<br>
&emsp;6.6\. [remove_stream](#remove_stream)<br>
7\. [Decisions](#decisions)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds the films, and says if their order is random, if the list repeats and if one film repeats.
- **Does not:** play them (that is [VideoStreamPlayer](Class-VideoStreamPlayer#playlists)), or say how one turns into the next (that is [VideoStreamTransition](Class-VideoStreamTransition)).
- **Used by:** the property `stream` of the player, cutscenes, the user's scripts.
- **Data model:** [#1570](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1570), `VideoStreamPlaylist`

## Description

Use it for the intro of a game, or for a film made of several files. Choose it as `stream` of a [VideoStreamPlayer](Class-VideoStreamPlayer#playlists) and call `play()`, or turn on `autoplay`.

- **No empty frame:** the player opens the next film before it is needed. Every frame has a picture, also from WebM to Ogg Theora.
- **Between two films:** the player looks for a [VideoStreamTransition](Class-VideoStreamTransition) in the lists, in the order of [`transition_to()`](Class-VideoStreamPlayer#transitions). If there is none, it cuts.
- **Repeat:** `loop` repeats the whole list, `loop_track` the film that plays; `loop_track` wins. A film repeats with a cut, without an empty frame. `loop` of the player is only for a single film: with a list it does nothing, and the node shows a configuration warning.
- **Forward and back:** `restart_track()`, `play_previous_track()`, `play_next_track()`, `finish_track()` and `play_track()` of the [player](Class-VideoStreamPlayer#playlists). With `loop` of the list, they go around its ends.
- **Subtitles:** each film has its own. A [SubtitlePlayer](Class-SubtitlePlayer) follows the film that is shown.
- **Cutscenes:** a saved playlist works as `video_path` of a [Cutscene](Class-Cutscene). Skipping ends the whole list.
- **Films that do not open:** an empty entry, a missing or broken file, and a playlist in the playlist give one error of the player each; the format of the film can add a line that says why. The next film comes. If the file of a film is already missing when a saved list is loaded, the `.tres` itself does not load, and the editor shows the list empty: this is how Godot loads every resource. If no film is left, the player stops and emits `finished`.
- **Unknown length:** such a film plays to its end. Then it cuts, also if a transition was found.
- **No total length:** a film tells its length only after it is opened. So the playlist has no length and no start times, unlike [AudioStreamPlaylist](Class-AudioStreamPlaylist).
- **Edited while it plays:** the film that plays goes on. The next one comes from the new list.
- **Hidden in the inspector:** `file` and `subtitle_path` of `VideoStream`. They are not used here.

Use it on the main thread. It works the same on all platforms.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [loop](#loop) = `true` |
| 0.4.0 | `bool` | [loop_track](#loop_track) = `false` |
| 0.4.0 | `bool` | [shuffle](#shuffle) = `false` |
| 0.4.0 | `VideoStream[]` | [streams](#streams) = `[]` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [add_stream](#add_stream)(stream: `VideoStream`) |
| 0.4.0 | `int` | [find_stream](#find_stream)(stream: `VideoStream`) const |
| 0.4.0 | `String` | [get_stream_name](#get_stream_name)(index: `int`) const |
| 0.4.0 | `void` | [insert_stream](#insert_stream)(index: `int`, stream: `VideoStream`) |
| 0.4.0 | `void` | [move_stream](#move_stream)(from: `int`, to: `int`) |
| 0.4.0 | `void` | [remove_stream](#remove_stream)(index: `int`) |

## Property Descriptions

### loop
`bool` **loop** = `true`
- `void set_loop(value: bool)`
- `bool has_loop()`

If `true`, the list has no end: after the last film comes the first one, also for `play_next_track()` and `finish_track()`, and before the first one the last, for `play_previous_track()`. With `shuffle`, each round has a new order. If `false`, the list ends after its last film, and the player emits `finished`. `loop_track` wins over it. Changing it while the list plays counts from the next change on. On invalid input: both values are valid.

### loop_track
`bool` **loop_track** = `false`
- `void set_loop_track(value: bool)`
- `bool has_loop_track()`

If `true`, the film that plays starts again at its end, with a cut and without an empty frame, and `track_changed` of the player comes again. `finish_track()` starts it again at once. `play_next_track()`, `play_previous_track()` and `play_track()` still go to another film, which then repeats. It wins over `loop`, so the list never ends; the round of `shuffle` stays. Changing it while a film plays counts at the end of this film. On invalid input: both values are valid.

### shuffle
`bool` **shuffle** = `false`
- `void set_shuffle(value: bool)`
- `bool get_shuffle()`

If `true`, the order is random, and each round has a new one. Each film comes once per round. `play_next_track()` and `play_previous_track()` of the player follow this order. The next film is never the same one by chance, also from one round to the next, if there is another film. On invalid input: both values are valid.

### streams
`VideoStream[]` **streams** = `[]`
- `void set_streams(value: VideoStream[])`
- `VideoStream[] get_streams()`

The films, from first to last. In a script you get a copy, so use `add_stream()` and the other methods to change the list. On invalid input: a `null` entry is kept and passed over while playing.

## Method Descriptions

### add_stream
`void` **add_stream**(stream: `VideoStream`)

Adds `stream` at the end. On invalid input: `null` or another playlist gives an error and changes nothing.

### find_stream
`int` **find_stream**(stream: `VideoStream`) const

Returns the index of `stream`, or `-1` if it is not in the list. On invalid input: `null` finds the first empty entry.

### get_stream_name
`String` **get_stream_name**(index: `int`) const

Returns a name for a label: the `resource_name` of the film, else its file name without the ending, else an empty text. On invalid input: an index outside the list gives an error and returns an empty text.

### insert_stream
`void` **insert_stream**(index: `int`, stream: `VideoStream`)

Puts `stream` at `index`. The later ones move one place down. `index` can be the number of films to add it at the end. On invalid input: another index, `null` or another playlist gives an error and changes nothing.

### move_stream
`void` **move_stream**(from: `int`, to: `int`)

Moves the film at `from` to `to`. The ones between move by one place. On invalid input: an index outside the list gives an error and changes nothing.

### remove_stream
`void` **remove_stream**(index: `int`)

Removes the film at `index`. If it plays at the moment, it plays to its end. On invalid input: an index outside the list gives an error and changes nothing.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why a `loop` here, next to the one of the player? | Random order and repeat belong to the list, as in `AudioStreamPlaylist`. `loop` of the player is for a single film. (decided by me, 2026-12-20) | `gallery.loop = true` |
| Repeat one film? | `loop_track` of the list, as the repeat-one button of a music player. Both on: `loop_track` wins. (decided by me, 2026-12-20) | `gallery.loop_track = true` |
| Why is `loop` on at first? | As in `AudioStreamPlaylist`, so both lists start alike. An intro plays once and turns it off. (decided by the agent, 2026-12-20) | `intro.loop = false` |
| Can the next film be the same one by chance? | No, if there is another one. Otherwise "next" seems to do nothing. (decided by me, 2026-12-20) | `films.shuffle = true` |
| Why are there no start times? | All films would have to be opened first. That took 3 to 20 ms for each one on my computer. (decided by the agent, 2026-12-20) | `track_changed` tells which film starts |
| Can a playlist be in a playlist? | No. The index of a film would no longer be clear. (decided by the agent, 2026-12-20) | `intro.add_stream(more_films)` gives an error |
| Why the names of `AudioStreamPlaylist`? | Who knows one class knows the other one. (decided by the agent, 2026-12-20) | `add_stream()`, `streams`, `shuffle`, `loop`, `loop_track` |

## Example
**GDScript**
```gdscript
func _ready() -> void:
	var intro := VideoStreamPlaylist.new()
	intro.add_stream(preload("res://films/studio.webm"))
	intro.add_stream(preload("res://films/engine.webm"))
	intro.add_stream(preload("res://films/story.ogv"))
	intro.loop = false # An intro plays once.
	$Player.stream = intro
	$Player.play()
```

**C#**
```csharp
public override void _Ready()
{
    var intro = new VideoStreamPlaylist();
    intro.AddStream(stream: GD.Load<VideoStream>(path: "res://films/studio.webm"));
    intro.AddStream(stream: GD.Load<VideoStream>(path: "res://films/engine.webm"));
    intro.AddStream(stream: GD.Load<VideoStream>(path: "res://films/story.ogv"));
    intro.Loop = false; // An intro plays once.
    var player = GetNode<VideoStreamPlayer>(path: "Player");
    player.Stream = intro;
    player.Play();
}
```

## Guides
- [Video playlists](Video-Playlists)
