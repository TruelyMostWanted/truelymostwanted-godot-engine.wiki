# Commands

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#639](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/639) [!649](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/649)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

A list of `Command`s that `CommandServer` registers together.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)
<!-- /toc -->

## Description

Keep the commands of one part of a game in one `Commands` resource (a `.tres` file edited in the Inspector, or built in code) and pass it to `CommandServer.add_commands()`. `CommandServer.remove_commands()` removes all of them again. Changes to `commands` of a registered resource are picked up on the next run.

GDScript:

```gdscript
var commands = load("res://commands/items.tres")
CommandServer.add_commands(commands)
```

C#:

```csharp
var commands = GD.Load<Commands>("res://commands/items.tres");
CommandServer.AddCommands(commands);
```

## Properties

| Type | Name (GDScript / C#) | Default |
|---|---|---|
| `Command[]` | `entries` / `Entries` | `[]` |

- `entries`: the commands. When two have the same `Command.get_full_name()`, the first one is used and a warning is printed.
