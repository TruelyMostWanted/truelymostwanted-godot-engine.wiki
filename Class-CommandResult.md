# CommandResult

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#639](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/639)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

The outcome of `CommandServer.run()`: the error code, a readable message and the return value.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Error codes](#error-codes)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

`CommandServer.run()` returns a `CommandResult` for every line. On success, `error` is `OK` and `value` holds what the command returned. On failure, `message` explains what went wrong in words a player can read, for example a missing parameter with the usage of the command. The result is read-only.

## Properties

| Version | Type | Name (GDScript / C#) | Default |
|---|---|---|---|
| 0.3.0 | `Error` | `error` / `Error` (get only) | `OK` |
| 0.3.0 | `String` | `message` / `Message` (get only) | `""` |
| 0.3.0 | `bool` | `ok` / `Ok` (get only) | `true` |
| 0.3.0 | `Variant` | `value` / `Value` (get only) | `null` |

- `error`: `OK` when the command ran. Otherwise one of the codes below. `message` names the column.
- `message`: a readable description of the error, empty on success.
- `ok`: `true` when `error` is `OK`.
- `value`: the return value of the command, `null` on failure or for a command that returns nothing.

## Error codes

| Code | When |
|---|---|
| `OK` | The command ran. |
| `ERR_PARSE_ERROR` | A quote is not closed. |
| `ERR_DOES_NOT_EXIST` | Unknown domain, name or subcommand. |
| `ERR_UNAUTHORIZED` | The kind of the command is not enabled. |
| `ERR_CANT_RESOLVE` | Unknown placeholder. |
| `ERR_INVALID_DATA` | A word does not convert to the column type. |
| `ERR_PARAMETER_RANGE_ERROR` | The value fails the range, enum or pattern of the column. |
| `ERR_INVALID_PARAMETER` | A missing required or an extra word. |
| `ERR_UNCONFIGURED` | No callable is registered under `Command.call_name`. |
| `ERR_SCRIPT_FAILED` | The call itself failed. |

## Example

GDScript:

```gdscript
var result = CommandServer.run("/item add torch 20")
if result.ok:
	print(result.value)
else:
	print(error_string(result.error), ": ", result.message)
```

C#:

```csharp
CommandResult result = CommandServer.Run("/item add torch 20");
if (result.Ok)
{
	GD.Print(result.Value);
}
else
{
	GD.Print(result.Error, ": ", result.Message);
}
```

## Guides

- [Commands](Commands)
