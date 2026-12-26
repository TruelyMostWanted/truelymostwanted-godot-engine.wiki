# VideoCommands

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#1602](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1602)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A list of [VideoCommand](Class-VideoCommand)s, savable as one CSV row per command.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [commands](#commands)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_command](#add_command)<br>
&emsp;6.2\. [find_command](#find_command)<br>
7\. [Decisions](#decisions)<br>
&emsp;7.1\. [Why the same file formats as `AudioCommands`?](#why-the-same-file-formats-as-audiocommands)<br>
&emsp;7.2\. [Why no project setting with a default list, as `audio/mixer/default_commands`?](#why-no-project-setting-with-a-default-list-as-audiomixerdefault_commands)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds film commands in an order and finds one by its name.
- **Does not:** run them (that is [`VideoStreamPlayer.execute_commands()`](Class-VideoStreamPlayer#video-commands)), or describe one action (that is [VideoCommand](Class-VideoCommand)).
- **Used by:** a TV remote, a cutscene, a modder's list file.
- **Data model:** DATAMODEL of [#1608](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1608), model `VideoCommands`

## Description

A `VideoCommands` holds the film commands of a TV, a cutscene or a menu. Edit it in the inspector and save it as `.tres`, JSON, INI or CSV, as [AudioCommands](Class-AudioCommands). [`VideoStreamPlayer.execute_commands()`](Class-VideoStreamPlayer#video-commands) runs all of them in order; `find_command()` picks one for a button.

As CSV, the header row names the [VideoCommand](Class-VideoCommand) fields, and each further row is one command. A saved file has a column for every field and writes `command` in lower case, such as `play_next`. A file written by hand can leave columns out and say `Play Next`; an empty cell keeps the default. A CSV file holds no type, so `ResourceLoader` loads it as a [CSV](Class-CSV), never as a `VideoCommands`: read the rows with [`CSVDeserializer.deserialize_from_file_into()`](Class-CSVDeserializer#deserialize_from_file_into) into an `Array[VideoCommand]` and set it as [commands](#commands).

There is no `preload_streams()` as on `AudioCommands`: a film opens only when it plays, and opening it early would hold a decoder.

Threads and Web: a list is plain data. Loading it is one file read; nothing runs until a player runs it.


A remote file written by hand can look like this:

```text
command_name,command
restart,Restart Track
back,Play Previous
skip,Play Next
end,Finish Track
```

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `VideoCommand[]` | [commands](#commands) = `[]` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [add_command](#add_command)(command: `VideoCommand`) |
| 0.4.0 | `VideoCommand` | [find_command](#find_command)(name: `StringName`) const |

## Property Descriptions

### commands
`VideoCommand[]` **commands** = `[]`
- `void set_commands(value: VideoCommand[])`
- `VideoCommand[] get_commands()`

The commands in the order in which `execute_commands()` runs them. A `null` entry is kept in the file and passed over with an error when the list runs.

## Method Descriptions

### add_command
`void` **add_command**(command: `VideoCommand`)

Adds `command` at the end of the list. On invalid input: `null` gives an error and adds nothing.

### find_command
`VideoCommand` **find_command**(name: `StringName`) const

Returns the first command whose [`command_name`](Class-VideoCommand#command_name) is `name`. On invalid input: an empty `name`, or a name that no command has, returns `null` without an error, so a script can test it.

## Decisions

### Why the same file formats as `AudioCommands`?

A modder who knows a sound list can write a film list. The same serializers and deserializers of the format modules serve both. (decided by the agent, 2026-12-20; how a CSV file is read, and what a saved file holds, changed on 2026-12-24, see the [decision table](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1602#issuecomment-8019308062))

### Why no project setting with a default list, as `audio/mixer/default_commands`?

That list is for a server. Film lists belong to one player, in its scene. (decided by the agent, 2026-12-20)

## Example
**GDScript**
```gdscript
var commands: Array[VideoCommand] = []
CSVDeserializer.deserialize_from_file_into("res://tv/remote.csv", commands)
var remote := VideoCommands.new()
remote.commands = commands
$Remote/Next.pressed.connect($TV.execute.bind(remote.find_command(&"skip")))
```

**C#**
```csharp
var commands = new Godot.Collections.Array<VideoCommand>();
CsvDeserializer.DeserializeFromFileInto(path: "res://tv/remote.csv", target: commands);
var remote = new VideoCommands();
remote.Commands = commands;
var tv = GetNode<VideoStreamPlayer>(path: "TV");
GetNode<Button>(path: "Remote/Next").Pressed += () => tv.Execute(command: remote.FindCommand(name: "skip"));
```

## Guides
- [Video commands](Video-Commands)
