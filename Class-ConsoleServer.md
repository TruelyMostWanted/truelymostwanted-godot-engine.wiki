# ConsoleServer

Inherits: Object

Engine singleton that registers commands and runs typed command lines. See [Console](Console) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
5\. [Enumerations](#enumerations)<br>
6\. [Example](#example)
<!-- /toc -->

## Description

- Runs lines like `give sword 2` by calling registered `Callable`s.
- Parameters come from the function's typed arguments, or from the `parameters` override.
- `execute()` returns a `ConsoleResult` with `error`, `message` and `value`.
- Output reaches the `output_added` signal, including the engine log at runtime.

## Properties

| Type | Name | Default | Description |
|---|---|---|---|
| `bool` | `cheats_enabled` | `false` | Allows `COMMAND_CHEAT` commands and lists them in `complete()`. |
| `int` | `history_size` | `100` | Maximum number of history lines kept. |
| `PackedStringArray` | `history` | - | Read-only. The executed lines, oldest first; repeats in a row are kept once. |

## Methods

| Return | Method |
|---|---|
| `Error` | `add_command(name: String, callable: Callable, description: String = "", flags: int = 0, parameters: Array = [])` |
| `bool` | `remove_command(name: String)` |
| `bool` | `has_command(name: String)` |
| `PackedStringArray` | `get_commands(include_hidden: bool = false)` |
| `Dictionary` | `get_command_info(name: String)` |
| `ConsoleResult` | `execute(line: String)` |
| `PackedStringArray` | `complete(prefix: String)` |
| `bool` | `is_available()` |
| `PackedStringArray` | `get_history()` |
| `void` | `clear_history()` |

- `add_command`: returns `ERR_ALREADY_EXISTS` for a live duplicate, `ERR_INVALID_PARAMETER` for a bad name, a null callable or bad parameters.
- `remove_command`: removes the command and returns `true` if it existed.
- `has_command`: returns `true` if the name is registered and its object was not freed.
- `get_commands`: returns the names in sorted order. Hidden commands only with `include_hidden`.
- `get_command_info`: returns `name`, `description`, `flags`, `parameters` (each with `name`, `type`, `default`, `hint`) and `usage`.
- `execute`: runs the line and emits it, its prints and its result. An empty line is OK and records nothing.
- `complete`: returns matching names. Empty when the prefix has a space.
- `is_available`: `true` when the availability setting allows the console in this build.
- `clear_history`: empties the history.

## Signals

- `output_added(text: String, level: OutputLevel)`: emitted for each output line: the executed line, the result, and the engine log (queued from any thread, emitted once per frame on the main thread while available, at runtime and while connected).

## Enumerations

- `enum CommandFlags`: bitfield.
  - `COMMAND_CHEAT = 1`: needs `cheats_enabled`.
  - `COMMAND_HIDDEN = 2`: left out of listings and completion.
- `enum OutputLevel`:
  - `OUTPUT_INFO = 0`: normal output and results.
  - `OUTPUT_WARNING = 1`: warnings from the engine log.
  - `OUTPUT_ERROR = 2`: errors and failed results.
  - `OUTPUT_COMMAND = 3`: the typed line.
- `enum Availability`: value of `application/console/availability`.
  - `AVAILABILITY_DEBUG_ONLY = 0`: the editor and debug exports (default).
  - `AVAILABILITY_ALWAYS = 1`: also release exports.
  - `AVAILABILITY_NEVER = 2`: never.

## Example

```gdscript
ConsoleServer.output_added.connect(func(text, level): $Log.append_text(text + "
"))
ConsoleServer.add_command("god", set_god_mode, "God mode", ConsoleServer.COMMAND_CHEAT)
ConsoleServer.cheats_enabled = true
ConsoleServer.execute("god on")
```

```csharp
ConsoleServer.OutputAdded += (text, level) => GD.Print(level, ": ", text);
ConsoleServer.AddCommand("god", new Callable(this, MethodName.SetGodMode), "God mode", ConsoleServer.CommandFlags.Cheat);
ConsoleServer.CheatsEnabled = true;
ConsoleServer.Execute("god on");
```

```cpp
ConsoleServer *console = ConsoleServer::get_singleton();
// callable_mp has no method info: describe the parameter to get a bool.
Array parameters;
parameters.push_back(Dictionary({ { "name", "enabled" }, { "type", Variant::BOOL } }));
console->add_command("god", callable_mp(this, &Game::set_god_mode), "God mode", ConsoleServer::COMMAND_CHEAT, parameters);
console->set_cheats_enabled(true);
console->execute("god on");
```

Back to [Console](Console).
