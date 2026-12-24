# Audio Speakers

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#926](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926)

One song comes out of as many speakers as you like. It is decoded once, and all speakers are exactly together. This page builds a club with a DJ, then a cinema and a car radio. Every name is explained in [[Class-AudioSpeaker3D]], [[Class-AudioSpeaker2D]], [[Class-AudioSpeaker]] and [[Class-AudioServer]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Give the music its own bus](#1-give-the-music-its-own-bus)<br>
&emsp;4.2\. [2. Play the songs on this bus](#2-play-the-songs-on-this-bus)<br>
&emsp;4.3\. [3. Place the speakers](#3-place-the-speakers)<br>
&emsp;4.4\. [4. Let a box point somewhere](#4-let-a-box-point-somewhere)<br>
&emsp;4.5\. [5. Choose how the bus is heard](#5-choose-how-the-bus-is-heard)<br>
&emsp;4.6\. [6. Sound of a film from two boxes](#6-sound-of-a-film-from-two-boxes)<br>
&emsp;4.7\. [7. A car radio](#7-a-car-radio)<br>
&emsp;4.8\. [8. Speakers in 2D](#8-speakers-in-2d)<br>
&emsp;4.9\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.10\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You have | Take |
|---|---|
| One song or film from several places | Speakers |
| Several songs or effects mixed together at one place | One speaker |
| A radio that is at a place, and everywhere when you sit in the car | A speaker with a place and one without |
| One sound at one place, such as steps | `AudioStreamPlayer2D` or `AudioStreamPlayer3D`, no speaker |
| Music that is the same everywhere | `AudioStreamPlayer`, no speaker |
| Different songs at different places | One bus and its speakers for each song |

## Where you see it

![Sketch of a club with six speakers, and of a car radio from outside and from inside](images/Audio-Speakers/game-club-and-car.png)

## Data model and files

- Speakers are nodes, so they are saved in the scene.
- How a bus is heard is saved in the bus layout, `default_bus_layout.tres`. Nothing is written there while it is automatic.
- The example has these nodes:
  - `Club` (Node3D)
    - `SongA`, `SongB` (AudioStreamPlayer)
    - `Speakers` (Node3D) with the script of step 3

## Use it

### 1. Give the music its own bus

1. Open the Audio panel at the bottom of the editor.
2. Click "Add Bus" and call it `DJ`.
3. Add effects if you want. All speakers play them.

Without an own bus a speaker plays `Master`. Then steps, voices and menu clicks come out of it too.

### 2. Play the songs on this bus

Take an `AudioStreamPlayer`, the one without a place. The speakers have the places.

**GDScript**
```gdscript
func start_music() -> void:
	$SongA.bus = &"DJ"
	$SongB.bus = &"DJ"
	$SongA.play()
	$SongB.play()
```

**C#**
```csharp
public void StartMusic()
{
    var songA = GetNode<AudioStreamPlayer>(path: "SongA");
    var songB = GetNode<AudioStreamPlayer>(path: "SongB");
    songA.Bus = "DJ";
    songB.Bus = "DJ";
    songA.Play();
    songB.Play();
}
```

**C++ (GDExtension)**
```cpp
void Club::start_music() {
	AudioStreamPlayer *song_a = get_node<AudioStreamPlayer>("SongA");
	AudioStreamPlayer *song_b = get_node<AudioStreamPlayer>("SongB");
	song_a->set_bus("DJ");
	song_b->set_bus("DJ");
	song_a->play();
	song_b->play();
}
```

### 3. Place the speakers

1. Add an `AudioSpeaker3D` and choose the bus `DJ`.
2. Move it to its box and set "Max Distance".
3. Copy it for every other box.

The music is heard only through the speakers now. The large circle around the selected speaker shows how far it reaches, the small cone with the red dot where it points. A yellow triangle in the scene tree marks a speaker that needs a look, such as one with a bus that does not exist:

![The editor with a selected AudioSpeaker3D: its range in the 3D view, its values in the inspector and a warning triangle in the scene tree](images/Audio-Speakers/editor-3d-range.png)

The same with a script:

**GDScript**
```gdscript
extends Node3D

func _ready() -> void:
	for place in [Vector3(-6, 3, -4), Vector3(6, 3, -4), Vector3(0, 3, 8)]:
		var speaker := AudioSpeaker3D.new()
		speaker.bus = &"DJ"
		speaker.max_distance = 40.0
		speaker.position = place
		add_child(speaker)
```

**C#**
```csharp
using Godot;

public partial class Speakers : Node3D
{
    public override void _Ready()
    {
        Vector3[] places =
        {
            new Vector3(x: -6, y: 3, z: -4),
            new Vector3(x: 6, y: 3, z: -4),
            new Vector3(x: 0, y: 3, z: 8),
        };
        foreach (Vector3 place in places)
            AddChild(node: new AudioSpeaker3D { Bus = "DJ", MaxDistance = 40.0f, Position = place });
    }
}
```

**C++ (GDExtension)**
```cpp
void Speakers::_ready() {
	const Vector3 places[] = { Vector3(-6, 3, -4), Vector3(6, 3, -4), Vector3(0, 3, 8) };
	for (const Vector3 &place : places) {
		Node3D *speaker = Object::cast_to<Node3D>(ClassDBSingleton::get_singleton()->instantiate("AudioSpeaker3D"));
		speaker->set("bus", StringName("DJ"));
		speaker->set("max_distance", 40.0);
		speaker->set_position(place);
		add_child(speaker);
	}
}
```

### 4. Let a box point somewhere

Turn on "Emission Angle" and rotate the node. Beside and behind the box it sounds duller.

![The inspector of AudioSpeaker, AudioSpeaker2D and AudioSpeaker3D](images/Audio-Speakers/editor-inspector.png)

### 5. Choose how the bus is heard

Nothing to do in most games. The menu of the bus has "Output" for the other cases. "Speaker Nodes" are the nodes of this page, not your headphones:

| Output | Use it for |
|---|---|
| Auto | Speakers take over while they are there. Without them the bus is heard directly. |
| Direct And Speaker Nodes | Music that is everywhere, and louder near a box |
| Speaker Nodes Only | A radio that must never be heard everywhere, not even in the next level |

![The Audio panel with the speaker button of a bus and the list of its outputs](images/Audio-Speakers/editor-audio-panel.png)

![Sketch of what is heard with every output](images/Audio-Speakers/output-modes.png)

If you walk out of the range of all speakers, it is silent. The bus does not jump back to direct.

**GDScript**
```gdscript
func only_from_speakers() -> void:
	var dj := AudioServer.get_bus_index(&"DJ")
	AudioServer.set_bus_output_mode(dj, AudioServer.BUS_OUTPUT_MODE_SPEAKERS_ONLY)
```

**C#**
```csharp
public void OnlyFromSpeakers()
{
    int dj = AudioServer.GetBusIndex(busName: "DJ");
    AudioServer.SetBusOutputMode(busIdx: dj, mode: AudioServer.BusOutputMode.SpeakersOnly);
}
```

**C++ (GDExtension)**
```cpp
void Club::only_from_speakers() {
	AudioServer *audio = AudioServer::get_singleton();
	const int dj = audio->get_bus_index("DJ");
	audio->call("set_bus_output_mode", dj, 2); // BUS_OUTPUT_MODE_SPEAKERS_ONLY
}
```

### 6. Sound of a film from two boxes

1. Choose the bus `Cinema` at your `VideoStreamPlayer`.
2. Put one `AudioSpeaker3D` on each side of the screen, both with the bus `Cinema`.
3. Set "Stereo Side" to Left for one and to Right for the other.

**GDScript**
```gdscript
func set_up_cinema() -> void:
	$Film.bus = &"Cinema"
	$BoxLeft.stereo_side = AudioServer.STEREO_SIDE_LEFT
	$BoxRight.stereo_side = AudioServer.STEREO_SIDE_RIGHT
```

**C#**
```csharp
public void SetUpCinema()
{
    GetNode<VideoStreamPlayer>(path: "Film").Bus = "Cinema";
    GetNode<AudioSpeaker3D>(path: "BoxLeft").StereoSide = AudioServer.StereoSide.Left;
    GetNode<AudioSpeaker3D>(path: "BoxRight").StereoSide = AudioServer.StereoSide.Right;
}
```

**C++ (GDExtension)**
```cpp
void Cinema::set_up_cinema() {
	get_node<VideoStreamPlayer>("Film")->set_bus("Cinema");
	get_node<Node>("BoxLeft")->set("stereo_side", 1); // STEREO_SIDE_LEFT
	get_node<Node>("BoxRight")->set("stereo_side", 2); // STEREO_SIDE_RIGHT
}
```

A single box keeps "Both". Then it plays the whole song, wherever you stand. The picture of one film on many screens is in [[Video-On-Many-Surfaces]].

### 7. A car radio

Outside, the song comes from the car. Inside, it is everywhere. Both speakers play the bus `Radio`, and only one is switched on.

**GDScript**
```gdscript
func set_inside(inside: bool) -> void:
	$RadioOutside.enabled = not inside # AudioSpeaker3D
	$RadioInside.enabled = inside      # AudioSpeaker
```

**C#**
```csharp
public void SetInside(bool inside)
{
    GetNode<AudioSpeaker3D>(path: "RadioOutside").Enabled = !inside;
    GetNode<AudioSpeaker>(path: "RadioInside").Enabled = inside;
}
```

**C++ (GDExtension)**
```cpp
void Car::set_inside(bool p_inside) {
	get_node<Node>("RadioOutside")->set("enabled", !p_inside);
	get_node<Node>("RadioInside")->set("enabled", p_inside);
}
```

The song goes on and does not start again.

### 8. Speakers in 2D

`AudioSpeaker2D` works the same way. Its distance is in pixels.

**GDScript**
```gdscript
func add_jukebox(place: Vector2) -> void:
	var speaker := AudioSpeaker2D.new()
	speaker.bus = &"Jukebox"
	speaker.max_distance = 600.0
	speaker.position = place
	add_child(speaker)
```

**C#**
```csharp
public void AddJukebox(Vector2 place)
{
    AddChild(node: new AudioSpeaker2D { Bus = "Jukebox", MaxDistance = 600.0f, Position = place });
}
```

**C++ (GDExtension)**
```cpp
void Bar::add_jukebox(const Vector2 &p_place) {
	Node2D *speaker = Object::cast_to<Node2D>(ClassDBSingleton::get_singleton()->instantiate("AudioSpeaker2D"));
	speaker->set("bus", StringName("Jukebox"));
	speaker->set("max_distance", 600.0);
	speaker->set_position(p_place);
	add_child(speaker);
}
```

### When something goes wrong

| What you hear or see | Why |
|---|---|
| Menu clicks and steps come from the speaker | It plays `Master`. Give the music its own bus. |
| The speaker is silent | The bus name is wrong, the bus is muted, the speaker is off, or you are out of its range. |
| The music is everywhere in the next level | No speaker is left. Set the output to "Speaker Nodes Only", or stop the music. |
| No speaker is heard in the editor | Speakers work only in the running game. Previews in the editor sound as before. |
| It gets quiet at two places | The player has a place too. Take an `AudioStreamPlayer`. |
| It is too loud between many boxes | Their sounds add up. Lower "Volume" of the speakers, or put a limiter on `Master` and give the music its own bus. A limiter on `Master` does not see speakers that play `Master`. |
| On the web it is heard directly | The "Playback Type" of the player is "Sample". Set it to "Default" or "Stream". |

![Sketch of the script editor and of the messages while the game runs](images/Audio-Speakers/script-and-messages.png)

### C++ (GDExtension)

The C++ examples above use `set()`, `call()` and `instantiate()` for the new names. godot-cpp knows the three speakers and `set_bus_output_mode()` by name only if you regenerate `extension_api.json` with this engine. Register `Club`, `Speakers`, `Cinema`, `Car` and `Bar` in your extension like any other class.

## Example

The club from above with two songs, a film with two boxes, and a car radio in front of the door, in GDScript and C#: [`minimal-test-projects/audio-speakers`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/audio-speakers)

All checks: [`unit-test-projects/audio-speakers`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/unit-test-projects/audio-speakers)

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web.
- **Web:** use few speakers there. Without threads each one takes time from the game.
- **A paused game:** a speaker does not pause anything. What still plays on the bus is still heard.
- **Surround:** works with 3.1, 5.1 and 7.1, as for the players.
- **A live picture of the sound:** [[Audio-Spectrum-Texture]] reads the same bus.
- Issue: [#926](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926)

## Measurements

AMD Ryzen 9 9900X, Windows 11, editor build with C#, GDScript, headless (dummy audio driver). Time of the mixer for one second of sound in microseconds, median of 5 runs. "Before" is the engine without the speakers. The web is not measured.

| Check | Expected | Measured |
|---|---|---|
| No sound | as before: 295 | 318 |
| One song, no speakers | as before: 830 | 838 |
| 1 speaker | at most as long as 1 `AudioStreamPlayer3D`: 1037 | 1073 |
| 8 speakers on one bus | at most as long as 8 players: 3776 | 2703 |
| 32 speakers on one bus | at most as long as 32 players: 12950 | 8063 |
