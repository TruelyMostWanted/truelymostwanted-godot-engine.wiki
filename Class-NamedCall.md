# NamedCall

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#598](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/598) [!765](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/765)

**Inherits:** Resource

One call to a name of the CallableServer, editable in the Inspector.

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

- `run(source)` calls the callables under `call_name` with `arguments`.
- `mode` `CALL_ALL` calls every callable, `CALL_FIRST` only the first live one.
- `append_source` appends the source object as the last argument.
- Returns `ERR_UNAVAILABLE` for an unknown name (WARNING printed) and `ERR_INVALID_PARAMETER` for an empty name or a call error (ERROR printed).
- The Inspector suggests names from `application/callables/declared_names`.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `StringName` | `call_name` | `&""` |
| 0.3.0 | `Array` | `arguments` | `[]` |
| 0.3.0 | `NamedCall.CallMode` | `mode` | `CALL_ALL` (0) |
| 0.3.0 | `bool` | `append_source` (getter `is_appending_source()`) | `false` |

## Methods

| Version | Return type | Method |
|---|---|---|
| 0.3.0 | `Error` | `run(source: Object = null)` |

## Enumerations

enum **CallMode**:

- **CALL_ALL** = 0: call every callable under the name, in call order.
- **CALL_FIRST** = 1: call only the first live callable.

## Example

GDScript:

```gdscript
var buy: NamedCall = NamedCall.new()
buy.call_name = &"shop/buy"
buy.arguments = [1001, 2]
buy.mode = NamedCall.CALL_FIRST
buy.run(self)
```

C#:

```csharp
var buy = new NamedCall { CallName = "shop/buy", Arguments = new Godot.Collections.Array { 1001, 2 }, Mode = NamedCall.CallMode.CallFirst };
buy.Run(this);
```

## Guides

- No guide yet.
