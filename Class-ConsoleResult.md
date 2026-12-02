# ConsoleResult

Inherits: RefCounted

Read-only outcome of `ConsoleServer.execute()`. See [Console](Console) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Error codes](#error-codes)<br>
5\. [Example](#example)
<!-- /toc -->

## Description

- Returned by `ConsoleServer.execute()`.
- Check `ok` first. On failure, read `message`.
- `value` holds the return value of the command.

## Properties

| Type | Name | Description |
|---|---|---|
| `bool` | `ok` | `true` when `error` is `OK`. |
| `Error` | `error` | `OK` or the error code. |
| `String` | `message` | Readable message when the line failed, else empty. |
| `Variant` | `value` | Return value of the command. |

## Methods

| Return | Method |
|---|---|
| `bool` | `is_ok()` |

- `is_ok`: returns `true` when `error` is `OK`.

## Error codes

- `ERR_UNAVAILABLE`: the console is not available in this build.
- `ERR_PARSE_ERROR`: a quote is not closed.
- `ERR_DOES_NOT_EXIST`: unknown command.
- `ERR_UNAUTHORIZED`: a cheat while `cheats_enabled` is `false`.
- `ERR_INVALID_PARAMETER`: a parameter is missing, extra or has the wrong type.
- `ERR_SCRIPT_FAILED`: the called function failed.

## Example

```gdscript
var result: ConsoleResult = ConsoleServer.execute("give potion 5")
if not result.ok:
	print(error_string(result.error), ": ", result.message)
```

```csharp
ConsoleResult result = ConsoleServer.Execute("give potion 5");
if (!result.Ok)
{
	GD.Print(result.Error, ": ", result.Message);
}
```

```cpp
Ref<ConsoleResult> result = ConsoleServer::get_singleton()->execute("give potion 5");
if (!result->is_ok()) {
	UtilityFunctions::print(result->get_message());
}
```

Back to [Console](Console).
