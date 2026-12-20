# CommandServer

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#639](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/639)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Singleton. Runs command lines like `/item add torch 20 {self}`: finds the `Command`, converts the words and calls it through `CallableServer`.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
5\. [Enumerations](#enumerations)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

The game registers `Commands` resources with `add_commands()` and its functions with `CallableServer.register_callable()`. `run()` then turns a line into one call: the callable receives a `Dictionary` with one typed value per parameter column.

**Syntax:** `/domain [name] [subcommand] parameters...`. The leading `/` is optional. Spaces separate the words; double quotes keep spaces in one word (`"red potion"`); inside quotes, `\"` and `\\` escape a quote and a backslash.

**Resolution:** first the domain (`Command.domain`); among its commands the longest `Command.name` that matches the next words (an empty name matches none); then a `Command.subcommand` only if the next word is one, else the default variant with an empty subcommand. Quoted words never match a name or subcommand: `/item "add"` passes `add` as a value. A word that is no domain can be a value of a command with `FLAG_SHORT_VALUES` (`/dance` = `/emote dance`).

**Values:** a word that is exactly `{name}` is the value of that `TextInsertionServer` placeholder and keeps its type (`{self}` stays an `int`). A word with a placeholder inside (`"slot {self}"`) is inserted as text first. Then each word is converted to the type of its column, checked against the hint (range, enum) and, if missing, replaced by the default; a missing required word fails.

**Kinds:** a command runs only if its `Command.kind` is in `enabled_kinds`. `KIND_API` commands always run from code; a typed line needs the bit. `KIND_DEBUG` commands never run in release builds.

**Cheat codes:** a `CheatCode` runs its `command_line` when its steps are pressed in order. Codes come from the Project Settings tab "Cheat Codes" (`cheat_codes/<name>`) and from `add_cheat_code()`. Every input event of a window is checked once; events no code uses cost one hash lookup. Events are skipped in the editor, while a `LineEdit` or `TextEdit` has the focus and while a `CommandConsole` is open (a skipped key press still starts all codes over). An event of a window is checked in that window; an event without a window (gamepad, `Input.parse_input_event()`) only in the main window, so it counts once with several windows. Without cheat codes an input event costs two atomic reads. The matcher runs on the main thread and holds its state under the server lock; all holds and progress are dropped when a window or the application loses focus.

**Built-in:** `/help` lists the visible commands with their usage, `/help domain` the commands of one domain with the parameter descriptions.

**Output:** `output_added` reports the line, the result and the engine log, so a console only needs this signal.

**Threads:** `run()` runs on the main thread only. Commands may be added and removed from any thread, and the engine log is collected from any thread.

## Properties

| Version | Type | Name (GDScript / C#) | Default |
|---|---|---|---|
| 0.3.0 | `BitField[Command.CommandKind]` | `enabled_kinds` / `EnabledKinds` | `CHAT \| GAMEPLAY` (+ `DEBUG` in debug builds) |
| 0.3.0 | `PackedStringArray` | `history` / `History` (get only) | `[]` |
| 0.3.0 | `String` | `history_path` / `HistoryPath` | `"user://command_history.txt"` |
| 0.3.0 | `int` | `history_size` / `HistorySize` | `100` |

- `enabled_kinds`: the `Command.CommandKind` values that may run. In release builds the setter clears `KIND_DEBUG`. A cheat code command such as `/cheats enable` adds `KIND_CHEAT`.
- `history`: the typed lines (see `run()`), oldest first. A line equal to the previous one is not added again.
- `history_path`: the file the history is loaded from and saved to after each typed line. Empty keeps the history in memory only. Not used in the editor. Setting it reloads the history from the new file.
- `history_size`: the maximum number of lines in `history`; older lines are dropped. `0` keeps no history.

## Methods

| Version | Return | Method (GDScript / C#) |
|---|---|---|
| 0.3.0 | `void` | `add_cheat_code(code: CheatCode)` / `AddCheatCode(CheatCode)` |
| 0.3.0 | `void` | `add_commands(commands: Commands)` / `AddCommands(Commands)` |
| 0.3.0 | `void` | `clear_history()` / `ClearHistory()` |
| 0.3.0 | `PackedStringArray` | `complete(line: String)` / `Complete(string)` |
| 0.3.0 | `CheatCode[]` | `get_cheat_codes()` / `GetCheatCodes()` |
| 0.3.0 | `Command[]` | `get_commands()` / `GetCommands()` |
| 0.3.0 | `bool` | `is_console_available() const` / `IsConsoleAvailable()` |
| 0.3.0 | `void` | `remove_cheat_code(code: CheatCode)` / `RemoveCheatCode(CheatCode)` |
| 0.3.0 | `void` | `remove_commands(commands: Commands)` / `RemoveCommands(Commands)` |
| 0.3.0 | `Command` | `resolve(line: String)` / `Resolve(string)` |
| 0.3.0 | `CommandResult` | `run(line: String, typed: bool = false)` / `Run(string, bool)` |

- `add_cheat_code(code)`: registers a cheat code. A registered code with the same `CheatCode.name` (also one of the `cheat_codes/<name>` project settings) is replaced. Adding a `once` code again lets it match again. Changes to a registered code and its steps apply to the next input event.
- `add_commands()`: registers the commands of `commands`. Adding the same resource twice does nothing. Prints a warning for a command with an empty domain or the domain `help`, for a second command with the same `Command.get_full_name()`, and for a short value that another command already uses.
- `clear_history()`: removes every line from `history` and from the file at `history_path`.
- `complete(line)`: returns the sorted candidates for the last word of `line`, for Tab completion: domains, short values and `help` for the first word, then names, subcommands and the values of an enum column. After `{` it returns the placeholder names of `TextInsertionServer` in braces. A line ending with a space completes a new word. Only commands a typed line may run are offered, without `FLAG_HIDDEN`.
- `get_cheat_codes()`: returns the registered cheat codes: the ones of the `cheat_codes/<name>` project settings (added on first use) and the ones of `add_cheat_code()`.
- `get_commands()`: returns the registered commands that `run()` can resolve, grouped by domain.
- `is_console_available()`: returns `true` if a developer console may open: always in debug builds, in release builds only with `application/commands/console`. Running commands does not depend on it.
- `remove_cheat_code(code)`: removes a registered cheat code; its progress is lost.
- `remove_commands()`: removes the commands of `commands` that `add_commands()` registered.
- `resolve(line)`: returns the `Command` `run()` would use for `line`, or `null`. Does not check the kind or the parameters. A console can use it to show `Command.get_usage()` while the player types.
- `run(line, typed)`: runs `line` and returns the result. Pass `true` for `typed` when a player typed the line: then `KIND_API` commands need their bit in `enabled_kinds` and the line is added to `history`. Code and cheat codes leave it `false`. An empty line returns `OK` and does nothing. See `CommandResult.error` for the error codes.

## Signals

**cheat_code_matched**(code: CheatCode, result: CommandResult)

Emitted when the last step of `code` is pressed, after its `command_line` ran with `run()` (not typed: `KIND_API` commands always run, other kinds need their bit in `enabled_kinds`). `result` is the result of that line; an empty command line gives an `OK` result, so the signal alone can react to a code.

**output_added**(text: String, level: int `OutputLevel`)

Emitted for every line a console shows: the line that runs, the result and the engine log. The log is queued from any thread and emitted on the main thread once per frame, only while the project runs (not in the editor) and something is connected; the engine log starts with the frame after the first connection. Errors and warnings report their message only, without the file, line and function. Prints of a connected callable during this signal are not reported again. At most 1000 lines are queued per frame; more are dropped and reported as one `OUTPUT_WARNING` line.

## Enumerations

`enum OutputLevel`:

- `OUTPUT_INFO = 0` (`OutputInfo`): a printed line or the return value of a command.
- `OUTPUT_WARNING = 1` (`OutputWarning`): a warning of the engine or a script.
- `OUTPUT_ERROR = 2` (`OutputError`): an error of the engine or a script, or the message of a failed command.
- `OUTPUT_COMMAND = 3` (`OutputCommand`): the line passed to `run()`.

## Example

GDScript:

```gdscript
func _ready():
	CallableServer.register_callable(&"add_item_to_player_inventory", add_item)
	TextInsertionServer.register_provider(&"self", func(): return player_id)
	CommandServer.add_commands(load("res://commands/items.tres"))
	var result = CommandServer.run("/item add torch 20 {self}")
	print(result.value) # Prints "20 x torch".

func add_item(args: Dictionary) -> String:
	return "%d x %s" % [args.ItemAmount, args.ItemName]
```

C#:

```csharp
public override void _Ready()
{
	CallableServer.RegisterCallable("add_item_to_player_inventory", Callable.From<Godot.Collections.Dictionary, string>(AddItem));
	TextInsertionServer.RegisterProvider("self", Callable.From(() => PlayerId));
	CommandServer.AddCommands(GD.Load<Commands>("res://commands/items.tres"));
	CommandResult result = CommandServer.Run("/item add torch 20 {self}");
	GD.Print(result.Value); // Prints "20 x torch".
}

private string AddItem(Godot.Collections.Dictionary args) => $"{(int)args["ItemAmount"]} x {(string)args["ItemName"]}";
```

C++ (GDExtension):

```cpp
CommandServer::get_singleton()->add_commands(ResourceLoader::get_singleton()->load("res://commands/items.tres"));
Ref<CommandResult> result = CommandServer::get_singleton()->run("/reload");
```

## Guides

- [Commands](Commands) (guide)
- See also: [Class-Command](Class-Command)
- See also: [Class-Commands](Class-Commands)
- See also: [Class-CommandResult](Class-CommandResult)
- See also: [Class-CheatCode](Class-CheatCode)
- See also: [Class-CheatStep](Class-CheatStep)
- See also: [Class-CommandLine](Class-CommandLine)
- See also: [Class-CommandConsole](Class-CommandConsole)
