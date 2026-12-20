# Commands

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#639](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/639)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

A list of `Command`s that `CommandServer` registers together.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Example](#example)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

Keep the commands of one part of a game in one `Commands` resource (a `.tres` file edited in the Inspector, or built in code) and pass it to `CommandServer.add_commands()`. `CommandServer.remove_commands()` removes all of them again. Changes to `commands` of a registered resource are picked up on the next run.

GDScript:


C#:

## Properties

| Version | Type | Name (GDScript / C#) | Default |
|---|---|---|---|
| 0.3.0 | `Command[]` | `entries` / `Entries` | `[]` |

- `entries`: the commands. When two have the same `Command.get_full_name()`, the first one is used and a warning is printed.

## Example

```gdscript
var commands = load("res://commands/items.tres")
CommandServer.add_commands(commands)
```

```csharp
var commands = GD.Load<Commands>("res://commands/items.tres");
CommandServer.AddCommands(commands);
```

## Guides

- [Commands](Commands)
