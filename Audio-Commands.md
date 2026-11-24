# Audio commands

`AudioCommand` and `AudioCommandList` make the [Audio Mixer](Audio-Mixer) data-driven. An `AudioCommand` is a resource that describes one action on a mixer channel (play, toggle, fade, cross-fade, queue, volume, ...). `AudioMixerServer` runs it directly, by name or by group. A sound designer, a modder or a level can change what plays when by editing a `.tres`, JSON, INI or CSV file instead of scripts.

- **One resource per action**, all properties are flat values (the stream is a path), so a list is one CSV row per command.
- **By name or by group:** `execute_named(&"horn")` for a soundboard pad, `execute_group(&"forest")` for all ambience of a level.
- **20 commands:** play, stop, pause, resume, toggle, enqueue, dequeue, clear, set queue index, play next, play previous, fade in, fade out, cross-fade, set volume, set pitch, seek, one-shot, switch to clip, stop all.
- **Predictable errors:** a command that cannot run prints one message, returns an `Error` and changes nothing.
- **Low memory:** streams load on first use through the resource cache; `preload_streams()` loads them early.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
&emsp;2.1\. [A soundboard from a CSV file](#a-soundboard-from-a-csv-file)<br>
&emsp;2.2\. [Groups](#groups)<br>
&emsp;2.3\. [Which properties each command uses](#which-properties-each-command-uses)<br>
&emsp;2.4\. [Fade time and loop mode](#fade-time-and-loop-mode)<br>
&emsp;2.5\. [Errors and return codes](#errors-and-return-codes)<br>
&emsp;2.6\. [Named commands and collisions](#named-commands-and-collisions)<br>
&emsp;2.7\. [Streams: loading, cache and preload](#streams-loading-cache-and-preload)<br>
&emsp;2.8\. [Default commands and the signal](#default-commands-and-the-signal)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

The channels (`music`, `ambience`, `sfx`, ...) come from the [Audio Mixer](Audio-Mixer) as usual. A command names the channel it acts on in `channel`. The easiest way to run one is to create it, fill its properties and call `AudioMixerServer.execute()`.

**GDScript**
```gdscript
var forest = AudioCommand.new()
forest.command_name = &"forest_birds"
forest.group = &"forest"
forest.channel = &"ambience"
forest.command = AudioCommand.COMMAND_FADE_IN
forest.stream_path = "res://ambience/birds.ogg"
forest.fade_time = 3.0
forest.fade_curve = AudioMixerServer.FADE_CURVE_EQUAL_POWER
forest.loop_mode = AudioCommand.LOOP_MODE_ON

var err = AudioMixerServer.execute(forest) # OK, or an error code.
```

**C#**
```csharp
var forest = new AudioCommand
{
    CommandName = "forest_birds",
    Group = "forest",
    Channel = "ambience",
    Command = AudioCommand.CommandEnum.FadeIn,
    StreamPath = "res://ambience/birds.ogg",
    FadeTime = 3.0f,
    FadeCurve = AudioMixerServer.FadeCurve.EqualPower,
    LoopMode = AudioCommand.LoopModeEnum.On,
};

Error err = AudioMixerServer.Execute(forest); // Error.Ok, or an error code.
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_command.hpp>
#include <godot_cpp/classes/audio_mixer_server.hpp>

Ref<AudioCommand> forest;
forest.instantiate();
forest->set_command_name("forest_birds");
forest->set_group("forest");
forest->set_channel("ambience");
forest->set_command(AudioCommand::COMMAND_FADE_IN);
forest->set_stream_path("res://ambience/birds.ogg");
forest->set_fade_time(3.0f);
forest->set_fade_curve(AudioMixerServer::FADE_CURVE_EQUAL_POWER);
forest->set_loop_mode(AudioCommand::LOOP_MODE_ON);

Error err = AudioMixerServer::get_singleton()->execute(forest);
```

To run commands by name, collect them in an `AudioCommandList` and register it. `execute_list()` runs all commands of a list once, without registering them.

**GDScript**
```gdscript
var rain = AudioCommand.new()
rain.command_name = &"rain"
rain.channel = &"ambience"
rain.command = AudioCommand.COMMAND_FADE_IN
rain.stream_path = "res://ambience/rain.ogg"

var list = AudioCommandList.new()
list.add_command(forest)
list.add_command(rain)
AudioMixerServer.register_commands(list)

AudioMixerServer.execute_named(&"rain")
print(AudioMixerServer.get_command_names()) # ["forest_birds", "rain"]
print(AudioMixerServer.has_command(&"rain")) # true
```

**C#**
```csharp
var rain = new AudioCommand
{
    CommandName = "rain",
    Channel = "ambience",
    Command = AudioCommand.CommandEnum.FadeIn,
    StreamPath = "res://ambience/rain.ogg",
};

var list = new AudioCommandList();
list.AddCommand(forest);
list.AddCommand(rain);
AudioMixerServer.RegisterCommands(list);

AudioMixerServer.ExecuteNamed("rain");
GD.Print(string.Join(", ", AudioMixerServer.GetCommandNames())); // forest_birds, rain
GD.Print(AudioMixerServer.HasCommand("rain")); // True
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_command_list.hpp>

Ref<AudioCommand> rain;
rain.instantiate();
rain->set_command_name("rain");
rain->set_channel("ambience");
rain->set_command(AudioCommand::COMMAND_FADE_IN);
rain->set_stream_path("res://ambience/rain.ogg");

Ref<AudioCommandList> list;
list.instantiate();
list->add_command(forest);
list->add_command(rain);

AudioMixerServer *mixer = AudioMixerServer::get_singleton();
mixer->register_commands(list);
mixer->execute_named("rain");
```

The command name is the property `command_name` (not `name`: `Resource` has `resource_name`). In GDScript use `StringName` literals (`&"rain"`). The commands are kept by reference: a later change to a registered command takes effect, but a changed `command_name` needs a new `register_commands()`. `unregister_commands(list)` removes the commands of a list again.

## Reference

| Method | Purpose |
|---|---|
| `execute(command)` | Run one command now. Returns `OK` or an error code. |
| `execute_list(list)` | Run every command of a list in order, without registering it. Every command runs even if one fails; returns the first error. |
| `register_commands(list)`, `unregister_commands(list)` | Make the commands of a list run by name and group, or remove them. |
| `execute_named(command_name)` | Run the registered command with that name. `ERR_DOES_NOT_EXIST` if there is none. |
| `execute_group(group)` | Run all registered commands of a group in the order they were registered. Every command runs even if one fails; returns the first error, or `ERR_DOES_NOT_EXIST` if the group is empty. |
| `has_command(command_name)`, `get_command_names()` | Query the registered commands. Unnamed commands are registered (for groups) but not listed. |

All methods must be called on the main thread, like the rest of the [Audio Mixer](Audio-Mixer).

### A soundboard from a CSV file

A soundboard is a list of `TOGGLE` commands: a press starts the sound, the next press stops it. Each pad is one row of a CSV file. The header names the `AudioCommand` properties; columns that every row leaves at the default can be left out, and missing cells keep the default. In text formats the enums are written as names (`Toggle`, `Fade In`, `Play One Shot`); numbers still load.

`res://audio/soundboard.csv`
```text
command_name,channel,command,stream_path,fade_time
horn,pad_1,Toggle,res://sounds/horn.wav,0.0
drums,pad_2,Toggle,res://sounds/drums.ogg,0.5
applause,pad_3,Toggle,res://sounds/applause.ogg,1.0
```

A CSV has no type of its own, so `ResourceLoader.load()` needs the **type hint** `"AudioCommandList"`. `.tres`, `.res`, JSON and INI files carry their type and load without the hint. The channels `pad_1`, `pad_2` and `pad_3` must exist in the mixer (for example in the `AudioMixerLayout`); a command for an unknown channel returns `ERR_DOES_NOT_EXIST`.

**GDScript**
```gdscript
func _ready() -> void:
	var board = ResourceLoader.load("res://audio/soundboard.csv", "AudioCommandList")
	board.preload_streams() # No loading hitch on the first press.
	AudioMixerServer.register_commands(board)

	for command in board.commands:
		var button = Button.new()
		button.text = command.command_name
		button.pressed.connect(AudioMixerServer.execute_named.bind(command.command_name))
		$Pads.add_child(button)
```

**C#**
```csharp
public override void _Ready()
{
    var board = ResourceLoader.Load<AudioCommandList>("res://audio/soundboard.csv", "AudioCommandList");
    board.PreloadStreams(); // No loading hitch on the first press.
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
#include <godot_cpp/classes/audio_command.hpp>
#include <godot_cpp/classes/audio_command_list.hpp>
#include <godot_cpp/classes/audio_mixer_server.hpp>
#include <godot_cpp/classes/resource_loader.hpp>

void Soundboard::_ready() {
	Ref<AudioCommandList> board = ResourceLoader::get_singleton()->load("res://audio/soundboard.csv", "AudioCommandList");
	board->preload_streams(); // No loading hitch on the first press.
	AudioMixerServer::get_singleton()->register_commands(board);
}

void Soundboard::on_pad_pressed(const StringName &p_pad_name) {
	AudioMixerServer::get_singleton()->execute_named(p_pad_name);
}
```

`TOGGLE` stops the channel (with `fade_time`) if it is playing, also when paused, and otherwise plays `stream_path`, or the queue entry at the cursor if `stream_path` is empty. The same file can be loaded from `user://`, so players can add their own pads.

### Groups

Give commands the same `group` and run them together with `execute_group()`, for example all ambience of a level. A command needs no name to be in a group.

`res://audio/levels/forest.csv`
```text
group,channel,command,stream_path,fade_time,fade_curve,loop_mode
forest,ambience,Fade In,res://ambience/birds.ogg,3.0,Equal Power,On
forest,wind,Fade In,res://ambience/wind.ogg,3.0,Equal Power,On
forest,music,Cross Fade,res://music/forest_theme.ogg,4.0,Equal Power,On
```

**GDScript**
```gdscript
var forest = ResourceLoader.load("res://audio/levels/forest.csv", "AudioCommandList")
AudioMixerServer.register_commands(forest)

AudioMixerServer.execute_group(&"forest")   # The three commands, in this order.
# ...
AudioMixerServer.unregister_commands(forest)
```

**C#**
```csharp
var forest = ResourceLoader.Load<AudioCommandList>("res://audio/levels/forest.csv", "AudioCommandList");
AudioMixerServer.RegisterCommands(forest);

AudioMixerServer.ExecuteGroup("forest");   // The three commands, in this order.
// ...
AudioMixerServer.UnregisterCommands(forest);
```

**C++ (GDExtension)**
```cpp
Ref<AudioCommandList> forest = ResourceLoader::get_singleton()->load("res://audio/levels/forest.csv", "AudioCommandList");
AudioMixerServer *mixer = AudioMixerServer::get_singleton();
mixer->register_commands(forest);

mixer->execute_group("forest");
mixer->unregister_commands(forest);
```

The commands of a group run in the order they were registered. Every command runs even if one fails; the result is the first error.

### Which properties each command uses

Each command uses only the properties it needs; the others are ignored. `channel` is required by every command except `STOP_ALL`.

| Command | Properties used |
|---|---|
| `Play` | `stream_path` (empty: the queue entry at the cursor), `position`, `loop_mode` |
| `Stop` | `fade_time` |
| `Pause`, `Resume`, `Clear` | none besides `channel` |
| `Toggle` | like `Stop` if the channel is playing (also when paused), otherwise like `Play` |
| `Enqueue` | `stream_path` (required), `queue_index` (`-1`: at the end) |
| `Dequeue` | `queue_index` (`-1`: the last entry) |
| `Set Queue Index` | `queue_index`, `fade_time`, `loop_mode` |
| `Play Next`, `Play Previous` | `fade_time`, `loop_mode` |
| `Fade In` | `fade_time`, `fade_curve`, `loop_mode`, optionally `stream_path` (cross-fades to that stream; on a silent channel it fades the new stream in) |
| `Fade Out` | `fade_time`, `fade_curve` |
| `Cross Fade` | `stream_path` (required), `fade_time`, `fade_curve`, `loop_mode` |
| `Set Volume` | `volume_db`, `fade_time` |
| `Set Pitch` | `pitch_scale` (greater than `0`) |
| `Seek` | `position` |
| `Play One Shot` | `stream_path` (required), `volume_db`, `pitch_scale` (greater than `0`) |
| `Switch To Clip` | `clip_name` (required) |
| `Stop All` | `fade_time` (no `channel` needed) |

`Play` never fades; use `Fade In` or `Cross Fade` for that. Each command calls the method of the same name on `AudioMixerServer`, see [AudioCommand](Class-AudioCommand) for the full list of constants.

### Fade time and loop mode

**`fade_time`** defaults to `-1.0`, which means the `default_fade_time` of the channel; for `Stop All` it means no fade. `0.0` acts at once. A command can therefore leave `fade_time` out of the CSV and still fade with the setting of its channel.

| `fade_time` | Effect |
|---|---|
| `-1.0` (default) | `AudioMixerChannel.default_fade_time` of the channel (`Stop All`: no fade) |
| `0.0` | at once |
| greater than `0.0` | that many seconds |

**`loop_mode`** (`AudioCommand.LoopMode`) sets `AudioMixerChannel.loop_current_entry` of the channel before a command that starts playback (`Play`, `Toggle`, `Fade In`, `Cross Fade`, `Set Queue Index`, `Play Next`, `Play Previous`). The channel keeps that setting afterwards. The stream resources are never changed.

| `loop_mode` | Value | Effect |
|---|---|---|
| `LOOP_MODE_CHANNEL` (default) | `-1` | keeps the `loop_current_entry` setting of the channel |
| `LOOP_MODE_OFF` | `0` | turns `loop_current_entry` off |
| `LOOP_MODE_ON` | `1` | turns `loop_current_entry` on, so the current entry repeats |

**GDScript**
```gdscript
var duck = AudioCommand.new()
duck.channel = &"music"
duck.command = AudioCommand.COMMAND_SET_VOLUME
duck.volume_db = -12.0
duck.fade_time = 0.5               # Duck the music in half a second.

var boss = AudioCommand.new()
boss.channel = &"music"
boss.command = AudioCommand.COMMAND_CROSS_FADE
boss.stream_path = "res://music/boss.ogg"
boss.fade_curve = AudioMixerServer.FADE_CURVE_EQUAL_POWER
boss.loop_mode = AudioCommand.LOOP_MODE_ON
# fade_time stays -1.0: the default_fade_time of the "music" channel.

AudioMixerServer.execute(duck)
AudioMixerServer.execute(boss)
```

**C#**
```csharp
var duck = new AudioCommand
{
    Channel = "music",
    Command = AudioCommand.CommandEnum.SetVolume,
    VolumeDb = -12.0f,
    FadeTime = 0.5f,               // Duck the music in half a second.
};

var boss = new AudioCommand
{
    Channel = "music",
    Command = AudioCommand.CommandEnum.CrossFade,
    StreamPath = "res://music/boss.ogg",
    FadeCurve = AudioMixerServer.FadeCurve.EqualPower,
    LoopMode = AudioCommand.LoopModeEnum.On,
    // FadeTime stays -1.0: the DefaultFadeTime of the "music" channel.
};

AudioMixerServer.Execute(duck);
AudioMixerServer.Execute(boss);
```

**C++ (GDExtension)**
```cpp
Ref<AudioCommand> duck;
duck.instantiate();
duck->set_channel("music");
duck->set_command(AudioCommand::COMMAND_SET_VOLUME);
duck->set_volume_db(-12.0f);
duck->set_fade_time(0.5f);

Ref<AudioCommand> boss;
boss.instantiate();
boss->set_channel("music");
boss->set_command(AudioCommand::COMMAND_CROSS_FADE);
boss->set_stream_path("res://music/boss.ogg");
boss->set_fade_curve(AudioMixerServer::FADE_CURVE_EQUAL_POWER);
boss->set_loop_mode(AudioCommand::LOOP_MODE_ON);

AudioMixerServer *mixer = AudioMixerServer::get_singleton();
mixer->execute(duck);
mixer->execute(boss);
```

### Errors and return codes

`execute()` checks what the server would otherwise only print. A command that cannot run **changes nothing**, prints **one** error message that names the command, and returns an `Error`; other channels keep playing. `execute_list()`, `execute_group()` run every command and return the first error. A successful command returns `OK` and emits `command_executed`.

| Code | Cause |
|---|---|
| `ERR_INVALID_PARAMETER` | no `channel`, a required `stream_path` or `clip_name` is empty, pitch scale not above `0`, a null command or list |
| `ERR_DOES_NOT_EXIST` | unknown channel, nothing to play (empty queue), no registered command with that name or group |
| `ERR_FILE_NOT_FOUND` | the stream file does not exist |
| `ERR_FILE_UNRECOGNIZED` | the file is not an `AudioStream` |
| `ERR_PARAMETER_RANGE_ERROR` | no queue entry at `queue_index` |
| `ERR_UNAVAILABLE` | the channel is not playing (`Seek`, `Switch To Clip`), or its stream is not an `AudioStreamInteractive` (`Switch To Clip`) |

**GDScript**
```gdscript
var err = AudioMixerServer.execute(command)
if err != OK:
	print("Audio command failed: ", error_string(err))

if AudioMixerServer.execute_group(&"forest") == ERR_DOES_NOT_EXIST:
	print("No command of the group forest is registered.")
```

**C#**
```csharp
Error err = AudioMixerServer.Execute(command);
if (err != Error.Ok)
{
    GD.Print("Audio command failed: ", err);
}

if (AudioMixerServer.ExecuteGroup("forest") == Error.DoesNotExist)
{
    GD.Print("No command of the group forest is registered.");
}
```

**C++ (GDExtension)**
```cpp
AudioMixerServer *mixer = AudioMixerServer::get_singleton();
Error err = mixer->execute(command);
if (err != OK) {
	UtilityFunctions::print("Audio command failed: ", error_string(err));
}

if (mixer->execute_group("forest") == ERR_DOES_NOT_EXIST) {
	UtilityFunctions::print("No command of the group forest is registered.");
}
```

### Named commands and collisions

If a name is already registered by another command, the **last one wins** and one warning names the command. A later list, for example a mod, can therefore override a command of the base game on purpose. `unregister_commands()` removes only the commands of the given list: a name that another list registered later stays registered, and a name that this list had replaced is **not restored**.

**GDScript**
```gdscript
AudioMixerServer.register_commands(base_game)  # "horn" plays horn.wav
AudioMixerServer.register_commands(mod)        # "horn" plays mod_horn.wav (one warning)
AudioMixerServer.execute_named(&"horn")        # The mod's horn.

AudioMixerServer.unregister_commands(mod)
print(AudioMixerServer.has_command(&"horn"))   # false: the base game's horn is not restored.
```

**C#**
```csharp
AudioMixerServer.RegisterCommands(baseGame);   // "horn" plays horn.wav
AudioMixerServer.RegisterCommands(mod);        // "horn" plays mod_horn.wav (one warning)
AudioMixerServer.ExecuteNamed("horn");         // The mod's horn.

AudioMixerServer.UnregisterCommands(mod);
GD.Print(AudioMixerServer.HasCommand("horn")); // False: the base game's horn is not restored.
```

**C++ (GDExtension)**
```cpp
AudioMixerServer *mixer = AudioMixerServer::get_singleton();
mixer->register_commands(base_game);
mixer->register_commands(mod); // One warning.
mixer->execute_named("horn"); // The mod's horn.

mixer->unregister_commands(mod);
bool still_there = mixer->has_command("horn"); // false.
```

To bring the base command back, register the base list again.

### Streams: loading, cache and preload

A stream is a path in `stream_path`. It loads on the first use with `ResourceLoader.load(path, "AudioStream")`, which goes through the resource cache: there is one instance per path while something uses it, and it is freed when the last voice ends. Nothing extra stays in memory.

The first `execute()` of a command loads its stream on the main thread. For short sounds this is not noticeable; for a soundboard or a big file it can show as a hitch on the first press. `AudioCommandList.preload_streams()` loads every `stream_path` of a list once and keeps the streams while the list exists (or until `clear_preloaded_streams()`). Streams already in the resource cache are shared, not loaded twice. `preload_streams()` loads everything it can, returns the first error and prints one message if a file is missing or not an `AudioStream`.

**GDScript**
```gdscript
var err = board.preload_streams()
print(board.get_preloaded_stream_count(), " streams in memory")

# Later, for example when the level ends:
board.clear_preloaded_streams() # Streams that still play stay until they end.
```

**C#**
```csharp
Error err = board.PreloadStreams();
GD.Print(board.GetPreloadedStreamCount(), " streams in memory");

// Later, for example when the level ends:
board.ClearPreloadedStreams(); // Streams that still play stay until they end.
```

**C++ (GDExtension)**
```cpp
Error err = board->preload_streams();
UtilityFunctions::print(board->get_preloaded_stream_count(), " streams in memory");

board->clear_preloaded_streams();
```

On the **Web** (single-threaded) loading blocks the frame, so call `preload_streams()` behind a loading screen.

### Default commands and the signal

Set the project setting **`audio/mixer/default_commands`** to the path of an `AudioCommandList` (`.tres`, `.res`, `.json`, `.ini` or `.csv`). The mixer registers it on the first use of its command methods, outside the editor, and loads it with the type hint `AudioCommandList`, so a CSV works. If the setting is empty, no commands are registered at startup.

`AudioMixerServer.command_executed(command_name, command)` is emitted after each command that ran successfully (`execute()`, `execute_list()`, `execute_named()`, `execute_group()`). `command_name` is empty for unnamed commands. The signal is emitted on the main thread.

**GDScript**
```gdscript
func _ready() -> void:
	AudioMixerServer.command_executed.connect(_on_command_executed)
	AudioMixerServer.execute_named(&"horn") # Registered from audio/mixer/default_commands.

func _on_command_executed(command_name: StringName, command: AudioCommand) -> void:
	print("Ran ", command_name, " on ", command.channel)
```

**C#**
```csharp
public override void _Ready()
{
    AudioMixerServer.Singleton.CommandExecuted += OnCommandExecuted;
    AudioMixerServer.ExecuteNamed("horn"); // Registered from audio/mixer/default_commands.
}

private void OnCommandExecuted(StringName commandName, AudioCommand command)
{
    GD.Print($"Ran {commandName} on {command.Channel}");
}
```

**C++ (GDExtension)**
```cpp
void Player::_ready() {
	AudioMixerServer *mixer = AudioMixerServer::get_singleton();
	mixer->connect("command_executed", callable_mp(this, &Player::_on_command_executed));
	mixer->execute_named("horn"); // Registered from audio/mixer/default_commands.
}

void Player::_on_command_executed(const StringName &p_command_name, const Ref<AudioCommand> &p_command) {
	UtilityFunctions::print("Ran ", p_command_name, " on ", p_command->get_channel());
}
```

## Platforms

| Platform | Works | Slower / notes | Missing |
|---|---|---|---|
| Windows, Linux, macOS | All features. | The first `execute()` of a stream loads it on the main thread; `preload_streams()` avoids that. | none |
| Android, iOS | All features. | Same; command lists in `res://` (PCK) and `user://`. | none |
| Web | All features. | Lists from the PCK and `user://` (IndexedDB). Single-threaded: loading on first use blocks the frame, so `preload_streams()` is recommended for soundboards. | Audio starts after the first user gesture (browser rule, same as every player). |

## Limitations

- Call the commands API only on the main thread, like the rest of the [Audio Mixer](Audio-Mixer); to start a sound from a thread use `call_deferred()`.
- A command acts on one channel (except `Stop All`); there are no scripts, conditions, delays or sequences inside a command. Run several commands with a list or a group.
- `loop_mode` sets the `loop_current_entry` of the channel and the channel keeps it; there is no per-voice loop and the stream resources are never changed.
- `unregister_commands()` does not restore a name that the list had replaced (see [Named commands and collisions](#named-commands-and-collisions)).
- A CSV needs the type hint `"AudioCommandList"` when loading; it has no type of its own.
- `Seek` and `Switch To Clip` need a playing channel; `Switch To Clip` needs the module `interactive_music` and an `AudioStreamInteractive`.
- Not covered: speech ducking (#76), buses (see [Audio-Settings](Audio-Settings)), positional audio, a node front end or UI.

Classes: [AudioCommand](Class-AudioCommand), [AudioCommandList](Class-AudioCommandList), [AudioMixerServer](Class-AudioMixerServer).
Issue: #75
