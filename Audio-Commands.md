# Audio commands

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#75](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/75) [!130](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/130)

Let a sound designer, a level or a mod decide what plays when, by editing a `.tres` or a CSV file instead of scripts. An `AudioCommand` resource describes one action on an [audio mixer](Audio-Mixer) channel (play, toggle, fade, cross-fade, queue, volume, ...), and `AudioMixerServer` runs it directly, by name or by group.

To follow along, open the folder `audio-commands/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/audio-commands): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`audio_command_list.tres`, `forest.csv`, `mixer_layout.tres`, `mod.csv`, `mod_horn.tres`, `soundboard.csv`, `tone.tres`).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Run a command](#run-a-command)<br>
3\. [Build a soundboard from a CSV file](#build-a-soundboard-from-a-csv-file)<br>
4\. [Start the ambience of a level](#start-the-ambience-of-a-level)<br>
5\. [Let a mod replace a sound](#let-a-mod-replace-a-sound)<br>
6\. [Avoid a hitch on the first press](#avoid-a-hitch-on-the-first-press)<br>
7\. [Register commands at startup](#register-commands-at-startup)<br>
8\. [Further](#further)
<!-- /toc -->

## How it works

Every property of a command is a flat value (the stream is a path), so a list of commands is one CSV row per command. A command uses only the properties it needs: `channel` and, depending on the command, `stream_path`, `fade_time`, `fade_curve`, `volume_db` and so on. `fade_time` of `-1` means the channel's default fade time. `loop_mode` turns looping of the current entry on or off for the channel. A command that can't run changes nothing, prints one error and returns an `Error`; other channels keep playing. Streams load on first use through the resource cache.

## Run a command

**GDScript**
```gdscript
var birds := AudioCommand.new()
birds.channel = &"ambience"
birds.command = AudioCommand.COMMAND_FADE_IN
birds.stream_path = "res://ambience/birds.ogg"
birds.fade_time = 3.0
birds.loop_mode = AudioCommand.LOOP_MODE_ON

var err := AudioMixerServer.execute(birds)
if err != OK:
	print("Audio command failed: ", error_string(err))
```

**C#**
```csharp
var birds = new AudioCommand
{
    Channel = "ambience",
    Command = AudioCommand.CommandEnum.FadeIn,
    StreamPath = "res://ambience/birds.ogg",
    FadeTime = 3.0f,
    LoopMode = AudioCommand.LoopModeEnum.On,
};

Error err = AudioMixerServer.Execute(birds);
if (err != Error.Ok)
{
    GD.Print("Audio command failed: ", err);
}
```

**C++ (GDExtension)**
```cpp
Ref<AudioCommand> birds;
birds.instantiate();
birds->set_channel("ambience");
birds->set_command(AudioCommand::COMMAND_FADE_IN);
birds->set_stream_path("res://ambience/birds.ogg");
birds->set_fade_time(3.0f);
birds->set_loop_mode(AudioCommand::LOOP_MODE_ON);

Error err = AudioMixerServer::get_singleton()->execute(birds);
```

A command can also be created in the Inspector (**New Resource... > AudioCommand**) and saved as `.tres`.

![Inspector of an AudioCommand that fades in bird sounds](images/Audio-Commands/insp-audio-command.png)

## Build a soundboard from a CSV file

Each pad is one `Toggle` command: a press starts the sound, the next press stops it. The header names the `AudioCommand` properties; columns left out keep their defaults, and enums are written by name.

`res://audio/soundboard.csv`
```csv
command_name,channel,command,stream_path,fade_time
horn,pad_1,Toggle,res://sounds/horn.wav,0.0
drums,pad_2,Toggle,res://sounds/drums.ogg,0.5
applause,pad_3,Toggle,res://sounds/applause.ogg,1.0
```

Load it with the type hint `"AudioCommands"` (a CSV file has no type of its own), register it and run the commands by name. The channels `pad_1` to `pad_3` must exist in the mixer.

**GDScript**
```gdscript
func _ready() -> void:
	var board := ResourceLoader.load("res://audio/soundboard.csv", "AudioCommands") as AudioCommands
	AudioMixerServer.register_commands(board)
	for command in board.commands:
		var button := Button.new()
		button.text = command.command_name
		button.pressed.connect(AudioMixerServer.execute_named.bind(command.command_name))
		$Pads.add_child(button)
```

**C#**
```csharp
public override void _Ready()
{
    var board = ResourceLoader.Load<AudioCommands>("res://audio/soundboard.csv", "AudioCommands");
    AudioMixerServer.RegisterCommands(board);
    foreach (AudioCommand command in board.Commands)
    {
        StringName padName = command.CommandName;
        var button = new Button { Text = padName };
        button.Pressed += () => AudioMixerServer.ExecuteNamed(padName);
        GetNode("Pads").AddChild(button);
    }
}
```

**C++ (GDExtension)**
```cpp
void Soundboard::_ready() {
	Ref<AudioCommands> board = ResourceLoader::get_singleton()->load("res://audio/soundboard.csv", "AudioCommands");
	AudioMixerServer::get_singleton()->register_commands(board);
}

void Soundboard::on_pad_pressed(const StringName &p_pad_name) {
	AudioMixerServer::get_singleton()->execute_named(p_pad_name);
}
```

Load the file from `user://` instead, and players can add their own pads.

## Start the ambience of a level

Give commands the same `group` and run them together. They run in the order they were registered; every command runs even if one fails, and the result is the first error.

`res://audio/levels/forest.csv`
```csv
group,channel,command,stream_path,fade_time,fade_curve,loop_mode
forest,ambience,Fade In,res://ambience/birds.ogg,3.0,Equal Power,On
forest,wind,Fade In,res://ambience/wind.ogg,3.0,Equal Power,On
forest,music,Cross Fade,res://music/forest_theme.ogg,4.0,Equal Power,On
```

**GDScript**
```gdscript
var forest := ResourceLoader.load("res://audio/levels/forest.csv", "AudioCommands") as AudioCommands
AudioMixerServer.register_commands(forest)
AudioMixerServer.execute_group(&"forest")
# When the level ends:
AudioMixerServer.unregister_commands(forest)
```

**C#**
```csharp
var forest = ResourceLoader.Load<AudioCommands>("res://audio/levels/forest.csv", "AudioCommands");
AudioMixerServer.RegisterCommands(forest);
AudioMixerServer.ExecuteGroup("forest");
// When the level ends:
AudioMixerServer.UnregisterCommands(forest);
```

**C++ (GDExtension)**
```cpp
Ref<AudioCommands> forest = ResourceLoader::get_singleton()->load("res://audio/levels/forest.csv", "AudioCommands");
AudioMixerServer *mixer = AudioMixerServer::get_singleton();
mixer->register_commands(forest);
mixer->execute_group("forest");
// When the level ends:
mixer->unregister_commands(forest);
```

`execute_commands(forest)` runs all commands of a list once without registering them.

## Let a mod replace a sound

When two registered commands have the same name, the last one wins, with one warning. A mod's list registered after the base game's list therefore overrides its commands.

**GDScript**
```gdscript
AudioMixerServer.register_commands(base_game) # "horn" plays horn.wav
AudioMixerServer.register_commands(mod)       # "horn" plays mod_horn.wav
AudioMixerServer.execute_named(&"horn")       # the mod's horn
```

**C#**
```csharp
AudioMixerServer.RegisterCommands(baseGame);
AudioMixerServer.RegisterCommands(mod);
AudioMixerServer.ExecuteNamed("horn");
```

**C++ (GDExtension)**
```cpp
AudioMixerServer *mixer = AudioMixerServer::get_singleton();
mixer->register_commands(base_game);
mixer->register_commands(mod);
mixer->execute_named("horn");
```

`unregister_commands(mod)` removes the mod's `horn`, but doesn't bring the base game's back; register `base_game` again for that.

## Avoid a hitch on the first press

The first run of a command loads its stream on the main thread. `preload_streams()` loads every stream of a list in advance and keeps it while the list exists.

**GDScript**
```gdscript
board.preload_streams()
print(board.get_preloaded_stream_count(), " streams in memory")
# When the soundboard closes:
board.clear_preloaded_streams()
```

**C#**
```csharp
board.PreloadStreams();
GD.Print(board.GetPreloadedStreamCount(), " streams in memory");
board.ClearPreloadedStreams();
```

**C++ (GDExtension)**
```cpp
board->preload_streams();
UtilityFunctions::print(board->get_preloaded_stream_count(), " streams in memory");
board->clear_preloaded_streams();
```

## Register commands at startup

Set the project setting **Audio > Mixer > Default Commands** to an `AudioCommands` file (`.tres`, `.json`, `.ini` or `.csv`). It is registered on the first use of the mixer in the running game, so `execute_named()` works without setup code. `command_executed` is emitted after each command that ran.

The setting sits next to the mixer layout:

![Project Settings, Audio > Mixer: Default Layout and Default Commands set to .tres files](images/Audio-Commands/ps-audio-mixer.png)

**GDScript**
```gdscript
func _ready() -> void:
	AudioMixerServer.command_executed.connect(func(command_name: StringName, command: AudioCommand) -> void:
		print("Ran ", command_name, " on ", command.channel))
	AudioMixerServer.execute_named(&"horn")
```

**C#**
```csharp
public override void _Ready()
{
    AudioMixerServer.Singleton.CommandExecuted += (commandName, command) => GD.Print($"Ran {commandName} on {command.Channel}");
    AudioMixerServer.ExecuteNamed("horn");
}
```

**C++ (GDExtension)**
```cpp
void Player::_ready() {
	AudioMixerServer *mixer = AudioMixerServer::get_singleton();
	mixer->connect("command_executed", callable_mp(this, &Player::on_command_executed));
	mixer->execute_named("horn");
}
```

## Further

**Platforms.** All platforms. On the Web, loading a stream on first use blocks the frame; call `preload_streams()` behind a loading screen. Audio starts after the first user gesture there.

**Limits**

- Main thread only, like the rest of the mixer.
- A command acts on one channel (except `Stop All`); no conditions, delays or sequences inside a command. Combine commands with a list or a group.
- `loop_mode` changes the channel's `loop_current_entry`, and the channel keeps it.
- `Seek` and `Switch To Clip` need a playing channel.

Class reference: [AudioCommand](Class-AudioCommand) (with the properties each command uses), [AudioCommands](Class-AudioCommands), [AudioMixerServer](Class-AudioMixerServer).

Issue: #75
