# AudioCommands

> [!IMPORTANT]
> **CREATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **LAST UPDATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#75](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/75)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A collection of [AudioCommand](Class-AudioCommand)s, savable as one CSV row per command.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [commands](#commands)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [add_command](#add_command)<br>
&emsp;5.2\. [clear_preloaded_streams](#clear_preloaded_streams)<br>
&emsp;5.3\. [find_command](#find_command)<br>
&emsp;5.4\. [get_preloaded_stream_count](#get_preloaded_stream_count)<br>
&emsp;5.5\. [preload_streams](#preload_streams)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

An `AudioCommands` holds the audio commands of a soundboard, a level's ambience or a whole game. Edit it in the Inspector, save it as `.tres`, JSON, INI or CSV, and register it with [`AudioMixerServer.register_commands()`](Class-AudioMixerServer#register_commands) or in the project setting `audio/mixer/default_commands`. [`AudioMixerServer.execute_commands()`](Class-AudioMixerServer#execute_commands) runs all of its commands once.

**Note:** This class was called `AudioCommandList` before 0.2.2. The old name is deprecated: saved resources with the old type still load as `AudioCommands`, but scripts must use the new name.

As CSV, the header row names the [AudioCommand](Class-AudioCommand) properties and each further row is one command; columns that all commands leave at the default are omitted, and missing cells keep the default. A CSV has no type of its own, so load it with a type hint:




A soundboard file can look like this:

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.2.2 | `AudioCommand[]` | [commands](#commands) | `[]` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.2.2 | `void` | [add_command](#add_command)(command: `AudioCommand`) |
| 0.2.2 | `void` | [clear_preloaded_streams](#clear_preloaded_streams)() |
| 0.2.2 | `AudioCommand` | [find_command](#find_command)(name: `StringName`) const |
| 0.2.2 | `int` | [get_preloaded_stream_count](#get_preloaded_stream_count)() const |
| 0.2.2 | `Error` | [preload_streams](#preload_streams)() |

## Property Descriptions

### commands
`AudioCommand[]` **commands** = `[]`
- `void set_commands(value: AudioCommand[])`
- `AudioCommand[] get_commands()`

The commands, in the order [`AudioMixerServer.execute_commands()`](Class-AudioMixerServer#execute_commands) runs them and [`AudioMixerServer.register_commands()`](Class-AudioMixerServer#register_commands) registers them.

## Method Descriptions

### add_command
`void` **add_command**(command: `AudioCommand`)

Appends `command` to `commands`.

### clear_preloaded_streams
`void` **clear_preloaded_streams**()

Releases the streams kept by `preload_streams()`. Streams that still play stay in memory until they end.

### find_command
`AudioCommand` **find_command**(name: `StringName`) const

Returns the first command whose [`AudioCommand.command_name`](Class-AudioCommand#command_name) is `name`, or `null` if there is none.

### get_preloaded_stream_count
`int` **get_preloaded_stream_count**() const

Returns the number of different streams kept by `preload_streams()`.

### preload_streams
`Error` **preload_streams**()

Loads the [`AudioCommand.stream_path`](Class-AudioCommand#stream_path) of every command now and keeps the streams in memory while this resource exists (or until `clear_preloaded_streams()`), so the first [`AudioMixerServer.execute()`](Class-AudioMixerServer#execute) of a command does not load from disk. Streams already in the resource cache are shared, not loaded twice. Loads all streams it can; returns the first error and prints one message if a file is missing or not an [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html).

**Note:** On the Web (single-threaded), loading blocks the frame; call this method behind a loading screen.

## Example

**GDScript**
```gdscript
var board = ResourceLoader.load("res://audio/soundboard.csv", "AudioCommands")
board.preload_streams() # No loading hitch on the first button press.
AudioMixerServer.register_commands(board)
```

**C#**
```csharp
var board = ResourceLoader.Load<AudioCommands>("res://audio/soundboard.csv", "AudioCommands");
board.PreloadStreams(); // No loading hitch on the first button press.
AudioMixerServer.RegisterCommands(board);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_command_list.hpp>
#include <godot_cpp/classes/audio_mixer_server.hpp>
#include <godot_cpp/classes/resource_loader.hpp>

Ref<AudioCommands> board = ResourceLoader::get_singleton()->load("res://audio/soundboard.csv", "AudioCommands");
board->preload_streams(); // No loading hitch on the first button press.
AudioMixerServer::get_singleton()->register_commands(board);
```

```text
command_name,channel,command,stream_path
horn,pad_1,Toggle,res://sounds/horn.wav
drums,pad_2,Toggle,res://sounds/drums.ogg
```

## Guides

- [Guide: Audio-Commands](Audio-Commands)
- [Audio commands on players](Audio-Commands-On-Players)
