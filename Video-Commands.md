# Video Commands

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#1602](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1602)

A video command is one film action as data: play, next film, lower the film sound. This page builds a TV remote and the end of a cutscene with commands on a `VideoStreamPlayer`. Every name is explained in [[Class-VideoCommand]], [[Class-VideoCommands]] and [[Class-VideoStreamPlayer]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Prepare the player](#1-prepare-the-player)<br>
&emsp;4.2\. [2. Run one command per button](#2-run-one-command-per-button)<br>
&emsp;4.3\. [3. Lower the film sound for a voice line](#3-lower-the-film-sound-for-a-voice-line)<br>
&emsp;4.4\. [4. End a cutscene with a list](#4-end-a-cutscene-with-a-list)<br>
&emsp;4.5\. [5. Slow replay](#5-slow-replay)<br>
&emsp;4.6\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.7\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| A TV remote or a gallery whose buttons a modder can edit | `execute()` with a command of a list, step 2 |
| Several film actions at one moment of a cutscene | `execute_commands()`, step 4 |
| Next and back from a script, without data | The playlist calls, see [[Video-Playlists]] |
| A change with a crossfade from a script | `transition_to()`, see [[Video-Transitions]] |
| Commands for sounds | [[Audio-Commands-On-Players]] |

## Where you see it

A designer fills a command list in the inspector. It shows only the fields the chosen command uses:

![Sketch of the inspector of a video command list: Set Volume, Transition To, and the list of 14 commands with a tooltip](images/Video-Commands/inspector-commands.png)

In the game, the four buttons of the remote each run one command:

![Sketch of a TV with a remote: film 2 of 5, after the next button, and a cutscene with lower film sound](images/Video-Commands/tv-remote.png)

<!-- chapter 3: screenshot images/Video-Commands/inspector.png -->

## Data model and files

A command list is a `VideoCommands` resource. Its commands can come from a CSV file, one row per command. This is `res://tv/remote.csv`:

```text
command_name,command
restart,Restart Track
back,Play Previous
skip,Play Next
end,Finish Track
```

The same list as `.tres` writes `command` as a number, from 0 (Play) to 13 (Transition To). Films and transitions are paths, never resources.

## Use it

### 1. Prepare the player

Add a `VideoStreamPlayer` named `TV`. Choose a `VideoStreamPlaylist` with five films as **Stream** and turn **Autoplay** on. **Loop** of the playlist is on at the start, so the TV goes round. For a crossfade from film to film, set **Transitions** of the player to a new `VideoStreamTransitions` with a new `VideoStreamTransition` as **Default Transition**; without one, the films cut. Add an `HBoxContainer` named `Remote` with four buttons: `Restart`, `Back`, `Next`, `End`.

### 2. Run one command per button

[`CSVDeserializer.deserialize_from_file_into()`](Class-CSVDeserializer#deserialize_from_file_into) reads the rows of `remote.csv` into a list of commands, which becomes `commands` of a `VideoCommands`. `find_command()` picks a command by its name. The button runs it on the player.

**GDScript**
```gdscript
extends Node3D

var remote := VideoCommands.new()

func _ready() -> void:
	var commands: Array[VideoCommand] = []
	CSVDeserializer.deserialize_from_file_into("res://tv/remote.csv", commands)
	remote.commands = commands
	for pair in [["Restart", &"restart"], ["Back", &"back"], ["Next", &"skip"], ["End", &"end"]]:
		var button: Button = get_node("Remote/" + pair[0])
		button.pressed.connect($TV.execute.bind(remote.find_command(pair[1])))
```

**C#**
```csharp
public partial class Bar : Node3D
{
    public override void _Ready()
    {
        var commands = new Godot.Collections.Array<VideoCommand>();
        CsvDeserializer.DeserializeFromFileInto(path: "res://tv/remote.csv", target: commands);
        var remote = new VideoCommands();
        remote.Commands = commands;
        var tv = GetNode<VideoStreamPlayer>(path: "TV");
        string[,] pairs = { { "Restart", "restart" }, { "Back", "back" }, { "Next", "skip" }, { "End", "end" } };
        for (int i = 0; i < pairs.GetLength(dimension: 0); i++)
        {
            VideoCommand command = remote.FindCommand(name: pairs[i, 1]);
            GetNode<Button>(path: "Remote/" + pairs[i, 0]).Pressed += () => tv.Execute(command: command);
        }
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/button.hpp>
#include <godot_cpp/classes/class_db_singleton.hpp>

using namespace godot;

void Bar::_ready() {
	ClassDBSingleton *db = ClassDBSingleton::get_singleton();
	Array commands;
	commands.set_typed(Variant::OBJECT, StringName("VideoCommand"), Variant());
	db->class_call_static("CSVDeserializer", "deserialize_from_file_into", String("res://tv/remote.csv"), commands);
	Ref<Resource> remote = db->instantiate("VideoCommands");
	remote->set("commands", commands);
	Node *tv = get_node<Node>("TV");
	const char *buttons[] = { "Restart", "Back", "Next", "End" };
	const char *names[] = { "restart", "back", "skip", "end" };
	for (int i = 0; i < 4; i++) {
		Ref<Resource> command = remote->call("find_command", StringName(names[i]));
		get_node<Button>(NodePath(String("Remote/") + buttons[i]))->connect("pressed", Callable(tv, "execute").bind(command));
	}
}
```

### 3. Lower the film sound for a voice line

"Set Volume" moves the film sound over a time. A new move starts where the volume stands, so a second press never jumps.

**GDScript**
```gdscript
var voice := VideoCommand.new()
voice.command = VideoCommand.COMMAND_SET_VOLUME
voice.volume_db = -12.0
voice.fade_time = 0.5
$TV.execute(voice)
```

**C#**
```csharp
var voice = new VideoCommand();
voice.Command = VideoCommand.CommandEnum.SetVolume;
voice.VolumeDb = -12.0f;
voice.FadeTime = 0.5f;
GetNode<VideoStreamPlayer>(path: "TV").Execute(command: voice);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/class_db_singleton.hpp>

Ref<Resource> voice = ClassDBSingleton::get_singleton()->instantiate("VideoCommand");
voice->set("command", 8); // COMMAND_SET_VOLUME
voice->set("volume_db", -12.0);
voice->set("fade_time", 0.5);
get_node<Node>("TV")->call("execute", voice);
```

### 4. End a cutscene with a list

A list runs at once, in its order: first `voice_down` (Set Volume), then `to_credits` (Transition To with `res://films/credits.webm` and `res://films/fade_black.tres`). Call it from a method track of the `AnimationPlayer` at the last second of the scene.

**GDScript**
```gdscript
extends Node

@export var scene_end: VideoCommands

func _on_end() -> void:
	var error: Error = $Film.execute_commands(scene_end)
	if error != OK:
		push_warning("The cutscene ended with %s." % error_string(error))
```

**C#**
```csharp
public partial class Cutscene : Node
{
    [Export] public VideoCommands SceneEnd { get; set; }

    public void OnEnd()
    {
        Error error = GetNode<VideoStreamPlayer>(path: "Film").ExecuteCommands(commands: SceneEnd);
        if (error != Error.Ok)
        {
            GD.PushWarning(message: $"The cutscene ended with {error}.");
        }
    }
}
```

**C++ (GDExtension)**
```cpp
void Cutscene::_on_end() {
	int error = get_node<Node>("Film")->call("execute_commands", scene_end);
	if (error != OK) {
		UtilityFunctions::push_warning("The cutscene ended with an error.");
	}
}
```

### 5. Slow replay

"Set Speed" with `speed_scale` 0.5 plays the film at half speed; the film sound follows. Set 1.0 to go back.

### When something goes wrong

| What you see | Why |
|---|---|
| "'Play Next' needs a VideoStreamPlaylist as stream of the player 'TV'." | Next, back, restart, end and Play Track need a playlist. |
| "'Transition To' cannot load 'res://films/credit.webm'. The film goes on." | A path is wrong. Nothing changes. |
| "'Set Speed' needs a speed above 0, got 0." | Use "Pause" to stop the picture. |
| The cutscene list never ends with `finished` | **Loop** of the playlist is on at the start. Turn it off for a cutscene. |
| No button of the remote does anything, and the output names `deserialize_from_file_into` | `remote.csv` is missing or a row cannot be read. The list stays empty, so `find_command()` gives `null`. |
| "The player 'TV' was freed by a signal of command 1. 2 more did not run." | A script that listens to a signal of the player, such as `playing_changed`, removed it. Use `queue_free()`: then the list runs to its end. |
| A command does nothing and gives `ERR_UNCONFIGURED` | The player is not in the scene tree, or it has no stream. |

### C++ (GDExtension)

The C++ examples use `call()`, `set()`, `connect()` and `ClassDBSingleton`. godot-cpp knows `VideoCommand`, `VideoCommands`, `execute()` and `execute_commands()` by name only if you regenerate `extension_api.json` with this engine. `Bar` and `Cutscene` are classes of your extension; `scene_end` is their member.

## Example

A TV with a remote and the end of a cutscene, in GDScript and in C#: [`minimal-test-projects/video-commands`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/video-commands)

All checks: [`unit-test-projects/video-commands`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/unit-test-projects/video-commands)

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, also without threads. A command adds no decoding; films play slowly on the web anyway.
- There is no server for film players: a command runs on the player you call. Commands do not switch `loop` or `loop_track`; set them in a script.
- Related: [[Video-Playlists]], [[Video-Transitions]], [[Audio-Commands-On-Players]]
- Issue: [#1602](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1602)

## Measurements

Debug build on Windows, AMD Ryzen 9 9900X, 2026-12-26.

| Case | Expected | Measured |
|---|---|---|
| One `execute()` with Play Next, median of 41 | as `play_next_track()`: 2.18 ms | 2.14 ms |
| 200 players with no command running, length of a frame | as players that never had a command: 0.0037 ms | 0.0026 ms |
| Set Volume from 0 dB to -20 dB in 1 s, at 0.504 s | -10.07 dB, within 0.5 dB | -10.07 dB |
