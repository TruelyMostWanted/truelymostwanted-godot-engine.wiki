# Command

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#639](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/639)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

One command of [CommandServer]: `/domain [name] [subcommand] parameters...` and the call it makes.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

A `Command` describes one line a player or the game can run, for example `/item add torch 20 {self}`: `domain` `item`, `name` `add` and three `parameters`. `CommandServer` converts the words to the column types of `parameters` and calls `call_name` through `CallableServer` with one `Dictionary` of the values, keyed by column name.

Put the commands of one part of a game into a `Commands` resource and register it with `CommandServer.add_commands()`. A change of a registered `Command` is picked up on the next run.

## Properties

| Version | Type | Name (GDScript / C#) | Default |
|---|---|---|---|
| 0.3.0 | `StringName` | `call_name` / `CallName` | `&""` |
| 0.3.0 | `String` | `description` / `Description` | `""` |
| 0.3.0 | `String` | `domain` / `Domain` | `""` |
| 0.3.0 | `BitField[Command.CommandFlag]` | `flags` / `Flags` | `0` |
| 0.3.0 | `BitField[Command.CommandKind]` | `kind` / `Kind` | `2` |
| 0.3.0 | `String` | `name` / `Name` | `""` |
| 0.3.0 | `DataTableSchema` | `parameters` / `Parameters` | |
| 0.3.0 | `String` | `subcommand` / `Subcommand` | `""` |

- `call_name`: the `CallableServer` name the command calls. The callable receives one `Dictionary` with a value per column of `parameters`; its return value becomes `CommandResult.value`.
- `description`: what the command does, shown by `/help`. Describe the parameters in `DataTableColumn.description`.
- `domain`: the first word of the line, for example `item` in `/item add torch`. Must not be empty or `help`. Several commands share a domain.
- `flags`: a mask of `CommandFlag` values.
- `kind`: who may run the command, one `CommandKind` value. `CommandServer.enabled_kinds` decides which kinds run.
- `name`: the words after `domain`, for example `add` or `slot`. The longest matching name wins. An empty name is the command of the domain alone, for example `/reload`.
- `parameters`: one column per parameter, in order. `DataTableColumn.name` is the key in the `Dictionary`, `type` the type, `required` and `default_value` decide what a missing word means, and the hint (`PROPERTY_HINT_RANGE`, `PROPERTY_HINT_ENUM`) checks the value. An enum column also takes the value names, case-insensitive. A missing optional word without a default gets the empty value of the type.
- `subcommand`: an optional word after `name` that picks a variant, for example `set` in `/item slot set 1 torch`. The command with an empty subcommand is the default variant.

## Methods

| Version | Return | Method (GDScript / C#) |
|---|---|---|
| 0.3.0 | `String` | `get_full_name() const` / `GetFullName()` |
| 0.3.0 | `String` | `get_usage() const` / `GetUsage()` |

- `get_full_name()`: returns `domain`, `name` and `subcommand`, separated by single spaces and without empty parts, for example `item slot set`.
- `get_usage()`: returns the usage text: `<Name: type>` for a required column, `[Name: type = default]` for an optional one, and the values `a|b|c` instead of the type for an enum column. Example: `/item add <ItemName: String> [ItemAmount: int = 1]`.

## Enumerations

`enum CommandKind` (bitfield):

- `KIND_CHAT = 1` (`KindChat`): a chat command such as `/emote dance`. Enabled by default.
- `KIND_GAMEPLAY = 2` (`KindGameplay`): a command of the game rules, for example `/gamemode creative`. Enabled by default.
- `KIND_DEBUG = 4` (`KindDebug`): a developer command. Enabled by default in debug builds; never runs in release builds.
- `KIND_API = 8` (`KindApi`): a command for code and cheat codes, for example `/cheats enable`. Always runs from code; a typed line needs this bit in `CommandServer.enabled_kinds`.
- `KIND_CHEAT = 16` (`KindCheat`): a cheat, for example `/god`. Runs only while this bit is in `CommandServer.enabled_kinds`.

`enum CommandFlag` (bitfield):

- `FLAG_HIDDEN = 1` (`FlagHidden`): not listed by `/help` and not completed by `CommandServer.complete()`. It still runs.
- `FLAG_SHORT_VALUES = 2` (`FlagShortValues`): each value of the first enum column is also a command of its own: `/dance` runs `/emote dance`. A domain of the same name wins, the first registered command wins over a later one (with a warning), and `/help` is never replaced. The long form always works.

## Example

GDScript:

```gdscript
var amount = DataTableColumn.new()
amount.name = &"ItemAmount"
amount.type = TYPE_INT
amount.default_value = 1
var schema = DataTableSchema.new()
schema.add_column(amount)

var command = Command.new()
command.domain = "item"
command.name = "add"
command.call_name = &"add_item_to_player_inventory"
command.parameters = schema
print(command.get_usage()) # Prints "/item add [ItemAmount: int = 1]".
```

C#:

```csharp
var amount = new DataTableColumn { Name = "ItemAmount", Type = Variant.Type.Int, DefaultValue = 1 };
var schema = new DataTableSchema();
schema.AddColumn(amount);

var command = new Command
{
	Domain = "item",
	Name = "add",
	CallName = "add_item_to_player_inventory",
	Parameters = schema,
};
GD.Print(command.GetUsage()); // Prints "/item add [ItemAmount: int = 1]".
```

## Guides

- [Commands](Commands) (guide)
- See also: [Class-Commands](Class-Commands)
- See also: [Class-CommandServer](Class-CommandServer)
- See also: [Class-CommandResult](Class-CommandResult)
