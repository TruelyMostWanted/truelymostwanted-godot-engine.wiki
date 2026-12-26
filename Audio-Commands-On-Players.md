# Audio Commands On Players

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589)

An audio command is one action as data: play, next song, fade a speaker down. This page runs commands right where the sound is: on a jukebox player, on its playlist, and on the speakers of a car radio. Every name is explained in [[Class-AudioCommand]], [[Class-AudioStreamPlayer]] and [[Class-AudioSpeaker]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Prepare the player](#1-prepare-the-player)<br>
&emsp;4.2\. [2. Run a command on the player](#2-run-a-command-on-the-player)<br>
&emsp;4.3\. [3. Move the playlist](#3-move-the-playlist)<br>
&emsp;4.4\. [4. Fade a speaker](#4-fade-a-speaker)<br>
&emsp;4.5\. [5. Reach all radios at once](#5-reach-all-radios-at-once)<br>
&emsp;4.6\. [6. Change the station with a transition](#6-change-the-station-with-a-transition)<br>
&emsp;4.7\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.8\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| A jukebox or radio whose actions a modder can edit | `execute()` on the player, as on this page |
| The same action on all radios of a level | `AudioStreamPlayerServer.execute()`, step 5 |
| A speaker that gets quieter or louder over time | `execute()` on the speaker, step 4 |
| A radio that changes its station as a transition file says | "Use Transition", step 6 |
| A queue, one-shots or soundboard pads over all scenes | `AudioMixerServer`, see [[Audio-Commands]] |
| A song changes on a button, without data | The playlist calls, see [[Audio-Playlist-Navigation]] |

## Where you see it

A sound designer fills a command list in the inspector. It shows only the fields the chosen command uses:

![Sketch of the inspector of a command list: a playlist move, Set Volume, and the list of commands with Restart Track, Finish Track and Use Transition at the end](images/Audio-Commands-On-Players/inspector-commands-v2.png)

<!-- chapter 3: screenshot images/Audio-Commands-On-Players/inspector.png -->

## Data model and files

A command list is an `AudioCommands` resource, as before. This is `res://audio/jukebox_commands.tres`:

```
[gd_resource type="AudioCommands" format=3]

[sub_resource type="AudioCommand" id="AudioCommand_n"]
command_name = &"next"
command = 9

[sub_resource type="AudioCommand" id="AudioCommand_r"]
command_name = &"restart"
command = 20

[sub_resource type="AudioCommand" id="AudioCommand_l"]
command_name = &"loud"
command = 14
volume_db = 0.0
fade_time = 0.5

[sub_resource type="AudioCommand" id="AudioCommand_d"]
command_name = &"speaker_down"
command = 14
volume_db = -80.0
fade_time = 0.5

[sub_resource type="AudioCommand" id="AudioCommand_u"]
command_name = &"speaker_up"
command = 14
volume_db = 0.0
fade_time = 0.5

[sub_resource type="AudioCommand" id="AudioCommand_s"]
command_name = &"station_rock"
command = 22
stream_path = "res://audio/station_rock.tres"
transition_path = "res://audio/station_change.tres"

[resource]
commands = Array[AudioCommand]([SubResource("AudioCommand_n"), SubResource("AudioCommand_r"), SubResource("AudioCommand_l"), SubResource("AudioCommand_d"), SubResource("AudioCommand_u"), SubResource("AudioCommand_s")])
```

In CSV the command is written by its name, such as `restart_track` or `use_transition`. `transition_path` is one more column in CSV and one more key in JSON and INI. Lists of 0.3 load as before, also without it.

## Use it

### 1. Prepare the player

Add an `AudioStreamPlayer3D` named `Jukebox`. Choose an `AudioStreamPlaylist` as **Stream** and the bus "Radio" as **Bus**. Give it the command list above.

### 2. Run a command on the player

The player runs the command on itself. The **Channel** of the command is not read, so the same list also works with the server.

**GDScript**
```gdscript
extends AudioStreamPlayer3D

@export var commands: AudioCommands

func _on_next_pressed() -> void:
	var error := execute(commands.find_command(&"next"))
	if error != OK:
		push_warning("next failed: %s" % error_string(error))
```

**C#**
```csharp
public partial class Jukebox : AudioStreamPlayer3D
{
    [Export] public AudioCommands Commands { get; set; }

    public void OnNextPressed()
    {
        Error error = Execute(command: Commands.FindCommand(name: "next"));
        if (error != Error.Ok)
        {
            GD.PushWarning($"next failed: {error}");
        }
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/resource.hpp>

using namespace godot;

void Jukebox::_on_next_pressed() {
	Ref<Resource> next = commands->call("find_command", StringName("next"));
	int error = call("execute", next);
	if (error != OK) {
		UtilityFunctions::push_warning("next failed");
	}
}
```

### 3. Move the playlist

"Play Next", "Play Previous", "Set Queue Index", "Restart Track" and "Finish Track" move the playlist by one track, like the buttons `[<] [<<] [>>] [>]`. "Set Queue Index" takes the track number from **Queue Index**. How the change sounds is set by the playlist, not by the command. On a mixer channel, "Restart Track" plays the current entry again and "Finish Track" goes to the next entry, as at its end; there the command reads **Channel**, **Fade Time** and **Loop Mode** (`AudioMixerServer.execute()`).

`execute_commands()` runs a list in its order, all in the same moment: no command waits for the one before. So a list holds commands that do different things. This jukebox plays quietly (**Volume dB** -12) until someone pays. A coin makes it loud and starts the next song:

**GDScript**
```gdscript
func _on_coin_inserted() -> void:
	var start := AudioCommands.new()
	start.add_command(commands.find_command(&"loud"))
	start.add_command(commands.find_command(&"next"))
	execute_commands(start)
```

**C#**
```csharp
public void OnCoinInserted()
{
    var start = new AudioCommands();
    start.AddCommand(command: Commands.FindCommand(name: "loud"));
    start.AddCommand(command: Commands.FindCommand(name: "next"));
    ExecuteCommands(commands: start);
}
```

**C++ (GDExtension)**
```cpp
void Jukebox::_on_coin_inserted() {
	Ref<Resource> start = ClassDBSingleton::get_singleton()->instantiate("AudioCommands");
	start->call("add_command", commands->call("find_command", StringName("loud")));
	start->call("add_command", commands->call("find_command", StringName("next")));
	call("execute_commands", start);
}
```

- **Song 3 stands at 1:10:** song 4 comes in as the playlist says, and the jukebox gets loud in 0.5 seconds.
- **Nothing plays:** the playlist starts with its first track.
- **Two playlist moves in one list:** the second counts from the first. "Play Next" twice goes two tracks forward. "Restart Track" and then "Play Next" starts the track again and leaves it at once: take "Play Next" alone.

### 4. Fade a speaker

A car radio: the player `Radio` plays on the bus "Radio". `Outside` (`AudioSpeaker3D`) and `Inside` (`AudioSpeaker`) play that bus. When the door closes, one fades down and the other up. The song goes on.

![Sketch of a car radio: outside, the door closes, the settings menu with buses, and the chain of volumes](images/Audio-Commands-On-Players/car-radio-chain-v2.png)

The volumes chain as on a PC: the player is the slider of the music app, the bus is the cable, the speaker is the knob of the box. In dB they add up: +6 dB, -3 dB and +2 dB give +5 dB. A settings menu shows the buses, never a speaker.

**GDScript**
```gdscript
func enter_car() -> void:
	$Outside.execute(commands.find_command(&"speaker_down"))
	$Inside.execute(commands.find_command(&"speaker_up"))
```

**C#**
```csharp
public void EnterCar()
{
    GetNode<AudioSpeaker3D>(path: "Outside").Execute(command: Commands.FindCommand(name: "speaker_down"));
    GetNode<AudioSpeaker>(path: "Inside").Execute(command: Commands.FindCommand(name: "speaker_up"));
}
```

**C++ (GDExtension)**
```cpp
void Car::enter_car() {
	get_node<Node>("Outside")->call("execute", commands->call("find_command", StringName("speaker_down")));
	get_node<Node>("Inside")->call("execute", commands->call("find_command", StringName("speaker_up")));
}
```

A speaker runs only "Set Volume". A new move starts where the volume stands, and it waits in a pause like a `Tween`.

> [!WARNING]
> The volume moves evenly in dB, so two speakers that swap dip half way. Here `Outside` and `Inside` both stand at -40 dB after 0.25 s: the song is nearly gone for a moment. Ends that lie closer together make the dip small: between 0 and -12 dB both stand at -6 dB. See [execute](Class-AudioSpeaker#execute).

### 5. Reach all radios at once

`AudioStreamPlayerServer.execute()` runs the same command on every player whose name fits **Channel**, such as `Radio*`. Players without a playlist are passed over.

**GDScript**
```gdscript
var next := commands.find_command(&"next")
next.channel = &"Radio*"
AudioStreamPlayerServer.execute(next)
```

**C#**
```csharp
AudioCommand next = Commands.FindCommand(name: "next");
next.Channel = "Radio*";
AudioStreamPlayerServer.Execute(command: next);
```

**C++ (GDExtension)**
```cpp
Ref<Resource> next = commands->call("find_command", StringName("next"));
next->set("channel", StringName("Radio*"));
Engine::get_singleton()->get_singleton("AudioStreamPlayerServer")->call("execute", next);
```

### 6. Change the station with a transition

"Use Transition" changes a player to the stream at **Stream Path**, as the [AudioStreamTransition](Class-AudioStreamTransition) file at **Transition Path** says. Both are files: save the playlist of each station and the transition, see [[Stream-Transitions]].

![Sketch of the inspector of Use Transition: Stream Path and Transition Path, empty and filled, and the file dialog of each field](images/Audio-Commands-On-Players/inspector-use-transition.png)

**GDScript**
```gdscript
func _on_rock_pressed() -> void:
	$Radio.execute(commands.find_command(&"station_rock"))
```

**C#**
```csharp
public void OnRockPressed()
{
    GetNode<AudioStreamPlayer3D>(path: "Radio").Execute(command: Commands.FindCommand(name: "station_rock"));
}
```

**C++ (GDExtension)**
```cpp
void Car::_on_rock_pressed() {
	get_node<Node>("Radio")->call("execute", commands->call("find_command", StringName("station_rock")));
}
```

- **The station plays already:** nothing changes, no error. The song goes on where it is; "Cross Fade" would start it again. A station that still fades out gets loud again.
- **The radio is silent:** the station starts at once, with the fade in of the transition file.
- **Transition Path is empty:** the player finds the transition itself, in its lists, else a crossfade of one second.
- **Many radios:** `AudioStreamPlayerServer.execute()` runs it too, as in step 5. A mixer channel and a speaker have no transition.

### When something goes wrong

![Sketch of the script editor with execute, two speakers, and three errors in the debugger](images/Audio-Commands-On-Players/script-and-errors.png)

| What you see or hear | Why |
|---|---|
| "'Enqueue' works on AudioMixerServer channels, not on a player." | Queues and one-shots belong to `AudioMixerServer`. |
| "'Play Next' needs a playlist on the player 'Jukebox'." | **Stream** is a single song. Choose an `AudioStreamPlaylist`. |
| "'Play' does not work on a speaker. Play the player of the bus 'Radio'." | A speaker is the box, the player starts the song. |
| "'Stop All' works on AudioStreamPlayerServer." | A single player has no "all". |
| Nothing changes, `ERR_UNCONFIGURED` | The node is not in the scene tree yet. |
| "Use Transition" changes nothing, `ERR_INVALID_PARAMETER` | **Stream Path** is empty. The command needs it. |
| "Use Transition" changes nothing, `ERR_FILE_NOT_FOUND` or `ERR_FILE_UNRECOGNIZED` | The file at **Stream Path** or **Transition Path** is missing or of the wrong kind. The old song goes on. |
| "Use Transition" gives an error on a mixer channel or a speaker | Neither has a transition. Run it on a player or with `AudioStreamPlayerServer`. |
| A field is missing in the inspector | The chosen command uses it nowhere. The value stays in the file. |
| **Fade Time** has no effect on a player | A playlist move uses the change of the playlist; a channel reads it. |

### C++ (GDExtension)

The C++ examples use `call()`, `set()` and `ClassDBSingleton`. godot-cpp knows `execute()`, `execute_commands()`, the speakers and `AudioStreamPlayerServer` by name only if you regenerate `extension_api.json` with this engine. `Jukebox` and `Car` are classes of your extension; `commands` is their member.

## Example

A jukebox with a playlist and a car radio with two speakers and two stations, in GDScript and C#: [`minimal-test-projects/audio-commands-on-players`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/audio-commands-on-players)

All checks: [`unit-test-projects/audio-commands-on-players`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/unit-test-projects/audio-commands-on-players)

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, also without threads. A speaker move only sets a number, so it costs no mixing.
- There is no way from a player straight to a speaker: the bus is the cable. Two players on one bus are heard in all its speakers.
- Films have their own commands: see [[Video-Commands]].
- Related: [[Audio-Commands]], [[Audio-Playlist-Navigation]], [[Audio-Speakers]], [[Controlling-All-Audio-Players]], [[Stream-Transitions]]
- Issue: [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589)

## Measurements

AMD Ryzen 9 9900X, Windows 11, editor build with C#, GDScript, headless (dummy audio driver), median of 5 runs. The web is not measured.

| Check | Expected | Measured |
|---|---|---|
| Peak of a 0 dB sine: player at +6 dB, bus at -3 dB, speaker at +2 dB | +5 dB, within 0.1 dB | +5.000 dB |
| One `execute()` on a player | at most as `AudioStreamPlayerServer.execute()`: 0.90 us | 0.18 us |
| One frame with 64 speakers whose move is over | as 64 speakers that never got a command, within 10 %: 2.07 us | 2.22 us |
