# Commands

- Players and testers call game functions by typed text: chat commands, cheats, debug commands.
- `CommandServer` parses a line, converts the words to typed values and calls your callable.
- You define commands as `Command` resources in a `Commands` resource, not in code.
- `run()` returns a `CommandResult` with `error`, `message` and `value`.
- Every line is a `/domain [name] [subcommand] parameters...` line.
- Examples: `/reload` (domain only), `/emote dance`, `/dance` (short value), `/item add torch 20 {self}` (name and placeholder), `/item slot set 1 torch 20 {self}` (name `slot` and subcommand `set`).

<!-- toc -->
**Contents**

1\. [Syntax](#syntax)<br>
2\. [Define commands](#define-commands)<br>
3\. [Callable and placeholders](#callable-and-placeholders)<br>
4\. [Kinds and flags](#kinds-and-flags)<br>
5\. [Run a line](#run-a-line)<br>
6\. [Help, completion and history](#help-completion-and-history)<br>
7\. [Output](#output)<br>
8\. [Chat line and console](#chat-line-and-console)<br>
9\. [Error codes](#error-codes)<br>
10\. [Platforms](#platforms)<br>
11\. [See also](#see-also)<br>
12\. [Measurements](#measurements)
<!-- /toc -->

## Syntax

- Form: `/domain [name] [subcommand] parameters...`. The leading `/` is optional.
- Spaces separate words. Double quotes keep spaces in one word: `"red potion"`.
- Inside quotes, `\"` is a quote and `\\` a backslash.
- Resolution order:
  1. The domain (`Command.domain`), for example `item`.
  2. Among the commands of that domain, the longest `Command.name` that matches the next words. An empty name gives the domain-only command, for example `/reload`.
  3. A `Command.subcommand` only if the next word is one of them. Otherwise the default variant (empty subcommand) runs.
- Quoted words never match a name or subcommand. With `/item` and `/item add`, `/item "add"` passes `add` as a value.
- A word that is no domain can be a value of a short-value command: `/dance` runs `/emote dance`.

## Define commands

- One `Command` per line. Set `domain`, `name`, `subcommand`, `call_name`, `parameters`, `kind`, `flags` and `description`.
- `parameters` is a `DataTableSchema`. Each column is one parameter, in order:
  - `DataTableColumn.name` is the key in the callable's `Dictionary`.
  - `DataTableColumn.type` is the type of the word.
  - `required` and `default_value` decide what a missing word means.
  - A range or enum hint checks the value. An enum column also takes value names, case-insensitive.
  - `DataTableColumn.description` describes the parameter; `Command.description` describes the command.
- `Command.get_usage()` builds the usage text, for example `/item add <ItemName: String> [ItemAmount: int = 1]`.
- Put the commands in a `Commands` resource, saved as a `.tres` file or built in code.
- Register it with `CommandServer.add_commands()`. `remove_commands()` removes it again.
- Adding the same resource twice does nothing. A changed `Command` is picked up on the next run.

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

var commands = Commands.new()
commands.entries = [command]
CommandServer.add_commands(commands)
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

var commands = new Commands { Entries = new[] { command } };
CommandServer.AddCommands(commands);
```

C++ (GDExtension):

```cpp
Ref<DataTableColumn> amount;
amount.instantiate();
amount->set_name("ItemAmount");
amount->set_type(Variant::INT);
amount->set_default_value(1);
Ref<DataTableSchema> schema;
schema.instantiate();
schema->add_column(amount);

Ref<Command> command;
command.instantiate();
command->set_domain("item");
command->set_command_name("add");
command->set_call_name("add_item_to_player_inventory");
command->set_parameters(schema);

Ref<Commands> commands;
commands.instantiate();
commands->set_entries({ command });
CommandServer::get_singleton()->add_commands(commands);
```

- Load a saved resource instead: `var commands = load("res://commands/items.tres")` (GDScript), `GD.Load<Commands>("res://commands/items.tres")` (C#).

## Callable and placeholders

- Register the callable with `CallableServer.register_callable()` under the `Command.call_name`.
- It receives one `Dictionary` with a typed value per column, keyed by `DataTableColumn.name`. Its return value becomes `CommandResult.value`.
- A word that is exactly `{name}` is a placeholder. `TextInsertionServer.register_provider()` and `set_value()` supply the value.
- The placeholder keeps its type: `{self}` stays an `int`.
- A word with a placeholder inside (`"slot {self}"`) is first inserted as text, then converted.

GDScript:

```gdscript
func _ready() -> void:
	CallableServer.register_callable(&"add_item_to_player_inventory", add_item)
	TextInsertionServer.register_provider(&"self", func(): return player_id)

func add_item(args: Dictionary) -> String:
	return "%d x %s" % [args.ItemAmount, args.ItemName]
```

C#:

```csharp
public override void _Ready()
{
	CallableServer.RegisterCallable("add_item_to_player_inventory", Callable.From<Godot.Collections.Dictionary, string>(AddItem));
	TextInsertionServer.RegisterProvider("self", Callable.From(() => PlayerId));
}

private string AddItem(Godot.Collections.Dictionary args) => $"{(int)args["ItemAmount"]} x {(string)args["ItemName"]}";
```

C++ (GDExtension):

```cpp
CallableServer::get_singleton()->register_callable("add_item_to_player_inventory", callable_mp(this, &Game::add_item));
TextInsertionServer::get_singleton()->register_provider("self", callable_mp(this, &Game::get_player_id));
```

## Kinds and flags

- `Command.kind` is one `CommandKind` value:
  - `KIND_CHAT`: chat commands, for example `/emote dance`. Enabled by default.
  - `KIND_GAMEPLAY`: game rules, for example `/gamemode creative`. Enabled by default.
  - `KIND_DEBUG`: developer commands. Enabled by default in debug builds, never run in release builds.
  - `KIND_API`: commands for code and cheat codes, for example `/cheats enable`. Always run from code.
  - `KIND_CHEAT`: cheats, for example `/god`. Run only while the bit is in `enabled_kinds`.
- `CommandServer.enabled_kinds` is a mask of the kinds that may run. Default: `CHAT | GAMEPLAY`, plus `DEBUG` in debug builds. In release builds the setter clears `DEBUG`.
- A typed line (see below) for a `KIND_API` command needs the `API` bit in `enabled_kinds`.
- `Command.flags` is a mask of `CommandFlag`:
  - `FLAG_HIDDEN`: not listed by `/help`, not completed. It still runs.
  - `FLAG_SHORT_VALUES`: each value of the first enum parameter is also a command. A domain of the same name wins; the first registered command wins over a later one (with a warning); `/help` is never replaced. The long form always works.

## Run a line

- `CommandServer.run(line, typed)` runs one line and returns a `CommandResult`.
- Pass `typed = true` when a player typed the line: then `API` commands need their bit, and the line is added to `history`. Code and cheat codes leave it `false`.
- An empty line returns `OK` and does nothing.
- `run()` runs on the main thread only.

GDScript:

```gdscript
var result = CommandServer.run("/item add torch 20 {self}")
if result.ok:
	print(result.value) # Prints "20 x torch".
else:
	print(error_string(result.error), ": ", result.message)
```

C#:

```csharp
CommandResult result = CommandServer.Run("/item add torch 20 {self}");
if (result.Ok)
{
	GD.Print(result.Value); // Prints "20 x torch".
}
else
{
	GD.Print(result.Error, ": ", result.Message);
}
```

C++ (GDExtension):

```cpp
Ref<CommandResult> result = CommandServer::get_singleton()->run("/item add torch 20 {self}");
if (result->is_ok()) {
	UtilityFunctions::print(result->get_value()); // Prints "20 x torch".
} else {
	UtilityFunctions::print(UtilityFunctions::error_string(result->get_error()), ": ", result->get_message());
}
```

- Run `/reload` from code: `CommandServer::get_singleton()->run("/reload");` (GDScript: `CommandServer.run("/reload")`).

## Help, completion and history

- `/help` lists the visible commands with their usage. `/help item` lists the commands of one domain with the parameter descriptions.
- `CommandServer.complete(line)` returns the sorted candidates for the last word: domains, short values and `help` first; then names, subcommands and enum values; placeholder names after `{`. Hidden commands and commands a typed line may not run are left out.
- `CommandServer.resolve(line)` returns the `Command` that would run, or `null`. It does not check kind or parameters.
- `history` holds the typed lines, oldest first. A line equal to the previous one is not added again.
- `history_path` is the file the history is saved to after each typed line. Default: `user://command_history.txt`. Empty keeps the history in memory only.
- `history_size` limits the lines (default `100`). `clear_history()` removes them from memory and file.

## Output

- `CommandServer.output_added(text, level)` reports every line a console shows: the line that runs, the result and the engine log.
- `level` is `OUTPUT_INFO`, `OUTPUT_WARNING`, `OUTPUT_ERROR` or `OUTPUT_COMMAND`.
- The engine log (`print`, errors, warnings) is queued from any thread and emitted on the main thread once per frame. It is only emitted while the project runs, not in the editor.
- A console only needs to connect this signal.

## Chat line and console

- `CommandLine` (a `LineEdit`) is the input: `/` lines run through `CommandServer.run(line, true)`, other lines are chat (`text_submitted_plain`). Up/Down walk the history, Tab completes names, subcommands, enum values, `{` placeholders and `/help <domain>`.
- `CommandConsole` is a ready developer console: a `CommandLine` plus a log of `output_added` (commands, results, errors and the engine log).
- It opens by an input action (`open_action`) or a three-finger tap (`touch_open_enabled`), and closes with Escape.
- Debug builds always have it; a release build needs `application/commands/console` (`CommandServer.is_console_available()`).
- Colors, font and background come from the theme type `CommandConsole`.

```gdscript
func _ready() -> void:
	var console := CommandConsole.new()
	console.open_action = &"toggle_console"
	console.set_anchors_and_offsets_preset(Control.PRESET_TOP_WIDE)
	console.custom_minimum_size.y = 240
	$CanvasLayer.add_child(console)

	var chat := CommandLine.new()
	chat.text_submitted_plain.connect(func(text: String): print("chat: ", text))
	add_child(chat)
```

```csharp
public override void _Ready()
{
    var console = new CommandConsole { OpenAction = "toggle_console" };
    console.SetAnchorsAndOffsetsPreset(Control.LayoutPreset.TopWide);
    console.CustomMinimumSize = new Vector2(0, 240);
    GetNode("CanvasLayer").AddChild(console);

    var chat = new CommandLine();
    chat.TextSubmittedPlain += text => GD.Print("chat: ", text);
    AddChild(chat);
}
```

```cpp
// GDExtension
CommandConsole *console = memnew(CommandConsole);
console->set_open_action("toggle_console");
canvas_layer->add_child(console);

CommandLine *chat = memnew(CommandLine);
chat->connect("text_submitted_plain", callable_mp(this, &Game::_on_chat));
add_child(chat);
```

See [Class-CommandLine](Class-CommandLine) and [Class-CommandConsole](Class-CommandConsole). Platforms: the console works everywhere; on mobile the three-finger tap opens it, on the web the log drains on the main thread.

## Error codes

`CommandServer.run()` sets `CommandResult.error`. `CommandResult.message` names the column.

| Code | When |
|---|---|
| `OK` | The command ran. |
| `ERR_PARSE_ERROR` | A quote is not closed. |
| `ERR_DOES_NOT_EXIST` | Unknown domain, name or subcommand. |
| `ERR_UNAUTHORIZED` | The kind of the command is not enabled. |
| `ERR_CANT_RESOLVE` | Unknown placeholder. |
| `ERR_INVALID_DATA` | A word does not convert to the column type. |
| `ERR_PARAMETER_RANGE_ERROR` | The value fails the range, enum or pattern of the column. |
| `ERR_INVALID_PARAMETER` | A required word is missing, or a word is extra. |
| `ERR_UNCONFIGURED` | No callable is registered under `Command.call_name`. |
| `ERR_SCRIPT_FAILED` | The call itself failed. |

## Platforms

- All platforms: GDScript, C# and GDExtension; same syntax and results.
- Web: single-threaded. `run()` and the callable run on the main thread; the log queue drains on the main thread. History is stored in `user://` only, bounded by `history_size`.
- Desktop and mobile: same behavior; the file history is in `user://`.

## See also

- Coming later: cheat codes (#647).
- Class pages: [Class-Command](Class-Command), [Class-Commands](Class-Commands), [Class-CommandServer](Class-CommandServer), [Class-CommandResult](Class-CommandResult), [Class-CommandLine](Class-CommandLine), [Class-CommandConsole](Class-CommandConsole).

## Measurements

Windows 11, AMD Ryzen 9 9900X, editor build (`target=editor`, debug, optimized), 1000-2000 runs averaged.

| Case | Expected | Measured |
|---|---|---|
| Run `/item add torch 20 {self}` | < 20 us | 2.2 us (C++), 2.7 us (GDScript loop), 5.4 us (C# loop) |
| 1000 registered commands, resolve | < 5 us | 0.5 us |
| Tab completion with 1004 registered commands, word `/generated99` | < 2000 us | 408 us |
