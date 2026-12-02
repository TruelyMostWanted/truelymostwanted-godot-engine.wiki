# Console

Developers and testers need to call game functions by typed text: a cheat, a debug command, a test hook.
`ConsoleServer` runs such lines and reports the result in a `ConsoleResult`, so the game does not need its own parser.

<!-- toc -->
**Contents**

1\. [Register a command](#register-a-command)<br>
2\. [Run a line and read the result](#run-a-line-and-read-the-result)<br>
3\. [Parameters](#parameters)<br>
4\. [Cheats and hidden commands](#cheats-and-hidden-commands)<br>
5\. [Availability](#availability)<br>
6\. [Output and history](#output-and-history)<br>
7\. [Completion](#completion)<br>
8\. [Platforms](#platforms)<br>
9\. [Measurements](#measurements)
<!-- /toc -->

## Register a command

- Register a `Callable` under a name with `add_command`. The name is case-sensitive and has no spaces or quotes.
- Parameters come from the function's typed arguments.
- Use `flags` for `COMMAND_CHEAT` or `COMMAND_HIDDEN`.

GDScript:

```gdscript
func _ready():
	ConsoleServer.add_command("give", give_item, "Gives items to the player.")

func give_item(item: String, count: int = 1) -> String:
	return "%d x %s" % [count, item]
```

C#:

```csharp
public override void _Ready()
{
	// A method Callable keeps the parameter types; C# gives no default values.
	ConsoleServer.AddCommand("give", new Callable(this, MethodName.GiveItem), "Gives items to the player.");
}

private string GiveItem(string item, int count) => $"{count} x {item}";
```

C++ (GDExtension):

```cpp
// callable_mp has no method info: every word arrives as a String, or pass `parameters`.
ConsoleServer::get_singleton()->add_command("give", callable_mp(this, &Game::give_item));
```

## Run a line and read the result

- `execute(line)` returns a `ConsoleResult`.
- Check `ok`, then read `value`. On failure, read `error` and `message`.
- An empty line is OK and records nothing.

GDScript:

```gdscript
var result = ConsoleServer.execute("give sword 2")
if result.ok:
	print(result.value)
else:
	print(error_string(result.error), ": ", result.message)
```

C#:

```csharp
ConsoleResult result = ConsoleServer.Execute("give sword 2");
if (result.Ok)
{
	GD.Print(result.Value);
}
else
{
	GD.Print(result.Error, ": ", result.Message);
}
```

C++ (GDExtension):

```cpp
Ref<ConsoleResult> result = ConsoleServer::get_singleton()->execute("give sword 2");
if (result->is_ok()) {
	print_line(result->get_value());
}
```

## Parameters

- Types: `int`, `float`, `bool` (`true`, `false`, `1`, `0`, `on`, `off`), `String`, `StringName`, `NodePath`; untyped parameters get a `String`.
- `Vector2`, `Vector2i`, `Vector3`, `Vector3i` take one token with commas: `1,2,3`.
- A missing parameter without default, an extra token or a wrong type returns `ERR_INVALID_PARAMETER` with the usage in `message`.
- Tokens split on spaces and tabs. Use `"..."` to group words; `\"` and `\\` escape inside quotes.
- Default values come from the GDScript signature. C# gives types but no defaults.
- Lambdas, `Callable.From` and `callable_mp` take every token as a `String`. A C# delegate with an `int` parameter therefore needs `parameters`, or use `new Callable(this, MethodName.Give)`.
- `execute()` runs on the main thread only.
- The `parameters` argument replaces the list from the function: an Array of `{name, type, default, hint}`; `default` is optional.

```gdscript
ConsoleServer.add_command("teleport", func(to): player.position = to, "Teleport", 0, [{"name": "to", "type": TYPE_VECTOR3, "hint": "x,y,z"}])
```

```csharp
var parameters = new Godot.Collections.Array { new Godot.Collections.Dictionary { { "name", "to" }, { "type", (int)Variant.Type.Vector3 } } };
ConsoleServer.AddCommand("teleport", Callable.From((Vector3 to) => Player.Position = to), "Teleport", 0, parameters);
```
- Commands do not chain with `;`.

## Cheats and hidden commands

- A `COMMAND_CHEAT` command returns `ERR_UNAUTHORIZED` while `cheats_enabled` is `false`.
- A `COMMAND_HIDDEN` command is left out of `get_commands()` and `complete()`.
- The game decides when to set `cheats_enabled` (for example after an unlock); it is not saved.
- In C#: `ConsoleServer.CommandFlags.Cheat`, `ConsoleServer.CheatsEnabled`.

## Availability

The project setting `application/console/availability` decides when the console runs:

- `AVAILABILITY_DEBUG_ONLY`: default, the editor and debug exports.
- `AVAILABILITY_ALWAYS`: also release exports.
- `AVAILABILITY_NEVER`: never.

When the console is not available, `execute()` returns `ERR_UNAVAILABLE`.

## Output and history

- `output_added(text, level)` sends every line: the typed command, its prints, and the result or error.
- Levels: `OUTPUT_INFO`, `OUTPUT_WARNING`, `OUTPUT_ERROR`, `OUTPUT_COMMAND` (C#: `ConsoleServer.OutputLevel.Command`).
- Prints of a listener during the signal are not reported again (no feedback loop).
- The engine log (print, errors, warnings) also reaches the signal at runtime, while the console is available and a listener is connected.
- The log queue holds 1000 lines at most. It drains once per frame on the main thread.
- History keeps up to `history_size` lines (default 100). Consecutive repeats are not saved.
- `history` reads it, `clear_history()` empties it; it is not saved.

## Completion

- `complete(prefix)` returns matching command names.
- Hidden commands are never listed. Cheats are listed only while `cheats_enabled` is `true`.
- An empty list is returned when the prefix contains a space.

## Platforms

- All platforms, including the web export (single-threaded, the log queue still drains on the main thread).
- Release exports leave the console off by default (`AVAILABILITY_DEBUG_ONLY`).
- Coming: the Console control (#646) and cheat sequences (#647).

## Measurements

Windows 11, editor build (`target=editor`, dev debug), headless, average of 2000 calls of `bench 1 2.5 true` (int, float, bool), no listener connected.

| Case | Expected | Measured |
|---|---|---|
| `execute()` with 3 parameters, GDScript method | < 0.05 ms | 0.0026 ms |
| `execute()` with 3 parameters, C# method | < 0.05 ms | 0.0043 ms |
