# Controlling All Audio Players

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#927](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/927)

`AudioStreamPlayerServer` finds every audio player of the running game by name or path and controls it. This page builds a forest and a cave: a cutscene silences all steps, and the music goes on from scene to scene. Every name is explained in [[Class-AudioStreamPlayerServer]]. For music with a queue and ducking, see [[Audio-Mixer]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Stop all steps](#1-stop-all-steps)<br>
&emsp;4.2\. [2. Pause one radio](#2-pause-one-radio)<br>
&emsp;4.3\. [3. Change anything else](#3-change-anything-else)<br>
&emsp;4.4\. [4. Keep the music between scenes](#4-keep-the-music-between-scenes)<br>
&emsp;4.5\. [5. Show captions](#5-show-captions)<br>
&emsp;4.6\. [6. Let a file decide](#6-let-a-file-decide)<br>
&emsp;4.7\. [7. Find the sound that hums](#7-find-the-sound-that-hums)<br>
&emsp;4.8\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.9\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| To control one player that you know | The player itself |
| To reach many players, or one in another scene | `AudioStreamPlayerServer` |
| Music that outlives the scene, as a node with signals and playlists | A global player of `AudioStreamPlayerServer` |
| Music with a queue, or music that gets quieter while somebody speaks | [[Audio-Mixer]] |
| To make all effects quieter | An audio bus |

## Where you see it

The music goes on in all four pictures. In the cutscene, one call stops all steps:

![Sketch of the game: forest, cutscene without steps, cave and back in the forest, with the same music](images/Controlling-All-Audio-Players/game-two-levels.png)

The tab "Audio Players" of the debugger shows what plays:

![Sketch of the Audio Players tab: playing only, all players, filtered, no hit, nothing plays, too many players and no game](images/Controlling-All-Audio-Players/debugger-audio-players.png)

![The Audio Players tab of the running game: five players with path, state, stream, bus, position and volume](images/Controlling-All-Audio-Players/audio-players-tab.png)

## Data model and files

The list of players is never saved. A player is in it as long as it is in the scene tree. The level of this page:

- `Level`
  - `House`: `Radio` and `Fridge` (AudioStreamPlayer3D)
  - `Goblin`: `Steps` (AudioStreamPlayer3D)
  - `Orc`: `Steps` (AudioStreamPlayer3D)

Step 6 uses a file with audio commands.

## Use it

### 1. Stop all steps

Goblin and orc each have a player "Steps". One call reaches both, with half a second to fade out:

**GDScript**
```gdscript
# cutscene.gd
extends Node

func start() -> void:
	AudioStreamPlayerServer.stop("Steps", 0.5)
```

**C#**
```csharp
// SilentCutscene.cs
using Godot;

public partial class SilentCutscene : Node
{
    public void Start()
    {
        AudioStreamPlayerServer.Stop(pattern: "Steps", fadeTime: 0.5f);
    }
}
```

The call returns how many players it stopped. If no enemy is left, that is 0, without an error.

### 2. Pause one radio

Use the path to mean exactly one player. `*` leaves a part open.

```gdscript
AudioStreamPlayerServer.pause("/root/Level/House/Radio")
AudioStreamPlayerServer.resume("/root/Level/House/Radio")
AudioStreamPlayerServer.pause("/root/Level/House/*")  # radio and fridge
AudioStreamPlayerServer.stop("*")                     # every player, also the music
```

```csharp
AudioStreamPlayerServer.Pause(pattern: "/root/Level/House/Radio");
AudioStreamPlayerServer.Resume(pattern: "/root/Level/House/Radio");
AudioStreamPlayerServer.Pause(pattern: "/root/Level/House/*");  // radio and fridge
AudioStreamPlayerServer.Stop(pattern: "*");                     // every player, also the music
```

When the game comes back from its pause menu, Godot resumes every player, also the radio. Pause it again if it has to stay silent.

### 3. Change anything else

Find the players and use their own properties:

```gdscript
for player in AudioStreamPlayerServer.find_players("Radio*"):
	player.pitch_scale = 0.8
```

```csharp
foreach (Node player in AudioStreamPlayerServer.FindPlayers(pattern: "Radio*"))
{
    if (player is AudioStreamPlayer3D radio)
    {
        radio.PitchScale = 0.8f;
    }
}
```

`find_player()` returns only the first one, or `null`. `get_players()` returns all, `get_playing_players()` only those that sound right now.

### 4. Keep the music between scenes

Ask for a global player. It does not belong to the level, so it goes on when the level is gone. Every level has this script:

```gdscript
# level.gd
extends Node

@export var music: AudioStream

func _ready() -> void:
	var player := AudioStreamPlayerServer.get_or_add_global_player(&"Music")
	if player.stream != music:
		player.bus = &"Music"
		player.crossfade_to(music, 2.0)
```

```csharp
// Level.cs
using Godot;

public partial class Level : Node
{
    [Export] public AudioStream Music { get; set; }

    public override void _Ready()
    {
        AudioStreamPlayer player = AudioStreamPlayerServer.GetOrAddGlobalPlayer(name: "Music");
        if (player.Stream != Music)
        {
            player.Bus = "Music";
            player.CrossfadeTo(stream: Music, duration: 2.0f);
        }
    }
}
```

- Forest and cave have the same song: it goes on without a gap.
- A level with another song: the two cross-fade.
- Back in the forest: the same player comes back, there is no second one.

The music also goes on in the pause menu. If it should stop there, set `process_mode` of the player to `PROCESS_MODE_PAUSABLE`. Turn on looping in the import settings of the song.

### 5. Show captions

One signal reports every player of the game. Here a label shows "[steps]" for people who hear badly. With several enemies, give each its own label and compare `player.get_parent()` too:

```gdscript
# captions.gd
extends Label

func _ready() -> void:
	AudioStreamPlayerServer.playing_changed.connect(_on_playing_changed)

func _on_playing_changed(player: Node, playing: bool) -> void:
	if player.name == &"Steps":
		text = "[steps]" if playing else ""
```

```csharp
// Captions.cs
using Godot;

public partial class Captions : Label
{
    public override void _Ready()
    {
        AudioStreamPlayerServer.Singleton.PlayingChanged += OnPlayingChanged;
    }

    public override void _ExitTree()
    {
        AudioStreamPlayerServer.Singleton.PlayingChanged -= OnPlayingChanged;
    }

    private void OnPlayingChanged(Node player, bool playing)
    {
        if (player.Name == "Steps")
        {
            Text = playing ? "[steps]" : "";
        }
    }
}
```

### 6. Let a file decide

An `AudioCommand` describes one action as data, so a sound designer can change it without a script. Write the name or path of the players into `channel`:

![Sketch of two audio commands in the inspector: one by name, one by path](images/Controlling-All-Audio-Players/inspector-audio-command.png)

Many commands fit into one CSV file:

```csv
command_name,channel,command,stream_path,volume_db,fade_time
quiet_steps,Steps,Set Volume,,-18.0,0.5
radio_off,/root/Level/House/Radio,Fade Out,,0.0,1.5
boss_music,Music,Cross Fade,res://music/boss.ogg,0.0,3.0
```

[`CSVDeserializer.deserialize_from_file_into()`](Class-CSVDeserializer#deserialize_from_file_into) reads the rows into a list. Set the list as `commands` of an `AudioCommands`:

```gdscript
var sounds := AudioCommands.new()

func _ready() -> void:
	var commands: Array[AudioCommand] = []
	CSVDeserializer.deserialize_from_file_into("res://audio/cutscene.csv", commands)
	sounds.commands = commands

func start() -> void:
	AudioStreamPlayerServer.execute_commands(sounds)

func only_radio() -> void:
	AudioStreamPlayerServer.execute(sounds.find_command(&"radio_off"))
```

```csharp
private AudioCommands _sounds = new AudioCommands();

public override void _Ready()
{
    var commands = new Godot.Collections.Array<AudioCommand>();
    CsvDeserializer.DeserializeFromFileInto(path: "res://audio/cutscene.csv", target: commands);
    _sounds.Commands = commands;
}

public void Start()
{
    AudioStreamPlayerServer.ExecuteCommands(commands: _sounds);
}

public void OnlyRadio()
{
    AudioStreamPlayerServer.Execute(command: _sounds.FindCommand(name: "radio_off"));
}
```

"Play Next" and the other moves need a playlist on the player. "Enqueue" and "Play One Shot" work only with `AudioMixerServer`. The [table of commands](Class-AudioCommand#commands-on-players-and-speakers) shows what fits a player.

### 7. Find the sound that hums

1. Run the game and open the tab "Audio Players" of the debugger.
2. Look at the players that sound. Type a part of a path or a file into the filter.
3. The path leads to the node, here `/root/Level/House/Fridge`.

| You hear it, but it is not in the list | Where it comes from |
|---|---|
| Music or a one-shot | A channel of `AudioMixerServer` |
| The sound of a film | A `VideoStreamPlayer` |
| A click | The GUI theme |

### When something goes wrong

The game goes on in each case.

| What you do | What happens |
|---|---|
| Write `House/Radio` | An error: a path starts at `/root`. Write `*/House/Radio`. |
| Use an empty text | An error, nothing changes. |
| Name a global player `Music/Forest` | An error and `null`: a node name has no `/`. |
| Run a command for players that are not there | One warning per name. |
| Call the server from a thread | An error, nothing changes. Use `call_deferred()`. |

![Sketch of the errors in the debugger: a path that never fits, nobody found, a queue command and a wrong name](images/Controlling-All-Audio-Players/debugger-errors.png)

### C++ (GDExtension)

Step 1 as a class of a GDExtension. godot-cpp knows `AudioStreamPlayerServer` only if you regenerate `extension_api.json` with this engine:

```cpp
#include <godot_cpp/classes/audio_stream_player_server.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/core/class_db.hpp>

using namespace godot;

class SilentCutscene : public Node {
	GDCLASS(SilentCutscene, Node)

protected:
	static void _bind_methods() {
		ClassDB::bind_method(D_METHOD("start"), &SilentCutscene::start);
	}

public:
	void start() {
		AudioStreamPlayerServer::get_singleton()->stop("Steps", 0.5);
	}
};
```

The engine already has a class `Cutscene`, so the C# and the C++ class have another name.

## Example

<!-- chapter 3: link to the folder controlling-all-audio-players in the test project -->

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, also without threads. On the web, sound starts after the first click of the player.
- Upper and lower case matter in names.
- Siblings with the same name get a number from Godot, such as "Radio2". `Radio*` finds them all.
- In the editor the list is empty, also for `@tool` scripts.
- Related: [[Audio-Mixer]], [[Audio-Commands]], [[Audio-Player-Fades-And-Playlists]]
- Issue: #927

## Measurements

Windows, editor build, headless, 1,000 players among 10,000 nodes. Median of 5 runs.

| What | Expected | Measured |
|---|---|---|
| Find by name, against `find_children()` | at most 0.2 times | 0.046 times (26 us, 560 us) |
| 1,000 players enter the tree, against before | at most 1.1 times | 0.99 times |
| Frame time with the debugger, tab hidden, against before | same within the noise | 1.01 times |
| Messages of the game while the tab is hidden | 0 | 0 |
