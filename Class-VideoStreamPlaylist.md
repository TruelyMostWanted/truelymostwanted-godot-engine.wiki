# VideoStreamPlaylist

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564)

**Inherits:** [VideoStream](Class-VideoStream) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

Several films that a video player shows one after the other.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Methods](#methods)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [shuffle](#shuffle)<br>
&emsp;6.2\. [streams](#streams)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [add_stream](#add_stream)<br>
&emsp;7.2\. [find_stream](#find_stream)<br>
&emsp;7.3\. [get_stream_name](#get_stream_name)<br>
&emsp;7.4\. [insert_stream](#insert_stream)<br>
&emsp;7.5\. [move_stream](#move_stream)<br>
&emsp;7.6\. [remove_stream](#remove_stream)<br>
8\. [Decisions](#decisions)
<!-- /toc -->

## Responsibility

- **Does:** holds the films and says if their order is random.
- **Does not:** play or repeat them (that is [VideoStreamPlayer](Class-VideoStreamPlayer#playlists)), or say how one turns into the next (that is [VideoStreamTransition](Class-VideoStreamTransition)).
- **Used by:** the property `stream` of the player, cutscenes, the user's scripts.
- **Data model:** [#1570](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1570), `VideoStreamPlaylist`

## Description

Use it for the intro of a game, or for a film made of several files. Choose it as `stream` of a [VideoStreamPlayer](Class-VideoStreamPlayer#playlists) and call `play()`, or turn on `autoplay`.

- **No empty frame:** the player opens the next film before it is needed. Every frame has a picture, also from WebM to Ogg Theora.
- **Between two films:** the player looks for a [VideoStreamTransition](Class-VideoStreamTransition) in the lists, in the order of [`transition_to()`](Class-VideoStreamPlayer#transitions). If there is none, it cuts.
- **Repeat:** use `loop` of the player. It repeats the whole list. With one film in the list, this film repeats with a cut, without an empty frame.
- **Forward and back:** `play_next_track()`, `play_previous_track()` and `play_track()` of the player. With `loop`, they go around the ends of the list.
- **Subtitles:** each film has its own. A [SubtitlePlayer](Class-SubtitlePlayer) follows the film that is shown.
- **Cutscenes:** a saved playlist works as `video_path` of a [Cutscene](Class-Cutscene). Skipping ends the whole list.
- **Films that do not open:** an empty entry, a missing or broken file, and a playlist in the playlist give one error each. The next film comes. If no film is left, the player stops and emits `finished`.
- **Unknown length:** such a film plays to its end. Then it cuts, also if a transition was found.
- **No total length:** a film tells its length only after it is opened. So the playlist has no length and no start times, unlike [AudioStreamPlaylist](Class-AudioStreamPlaylist).
- **Edited while it plays:** the film that plays goes on. The next one comes from the new list.
- **Hidden in the inspector:** `file` and `subtitle_path` of `VideoStream`. They are not used here.

Use it on the main thread. It works the same on all platforms.

**GDScript**
```gdscript
func _ready() -> void:
	var intro := VideoStreamPlaylist.new()
	intro.add_stream(preload("res://films/studio.webm"))
	intro.add_stream(preload("res://films/engine.webm"))
	intro.add_stream(preload("res://films/story.ogv"))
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
    var player = GetNode<VideoStreamPlayer>(path: "Player");
    player.Stream = intro;
    player.Play();
}
```

## Tutorials

- [Video playlists](Video-Playlists)

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [shuffle](#shuffle) | `false` |
| `VideoStream[]` | [streams](#streams) | `[]` |

## Methods

| Return | Signature |
|---|---|
| `void` | [add_stream](#add_stream)(stream: `VideoStream`) |
| `int` | [find_stream](#find_stream)(stream: `VideoStream`) const |
| `String` | [get_stream_name](#get_stream_name)(index: `int`) const |
| `void` | [insert_stream](#insert_stream)(index: `int`, stream: `VideoStream`) |
| `void` | [move_stream](#move_stream)(from: `int`, to: `int`) |
| `void` | [remove_stream](#remove_stream)(index: `int`) |

## Property Descriptions

### shuffle
`bool` **shuffle** = `false`
- `void set_shuffle(value: bool)`
- `bool get_shuffle()`

If `true`, the order is random, and each round has a new one. Each film comes once per round. `play_next_track()` and `play_previous_track()` of the player follow this order. On invalid input: both values are valid.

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
| Why is there no `loop`, as in `AudioStreamPlaylist`? | The player has one already. Two settings for the same thing would be confusing. (decided by the agent, 2026-12-20) | `$Player.loop = true` |
| Why are there no start times? | All films would have to be opened first. That took 3 to 20 ms for each one on my computer. (decided by the agent, 2026-12-20) | `track_changed` tells which film starts |
| Can a playlist be in a playlist? | No. The index of a film would no longer be clear. (decided by the agent, 2026-12-20) | `intro.add_stream(more_films)` gives an error |
| Why the names of `AudioStreamPlaylist`? | Who knows one class knows the other one. (decided by the agent, 2026-12-20) | `add_stream()`, `streams`, `shuffle` |
