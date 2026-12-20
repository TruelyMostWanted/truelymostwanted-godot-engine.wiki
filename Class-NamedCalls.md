# NamedCalls

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#598](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/598) [!765](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/765)

**Inherits:** Resource

A list of NamedCall resources, run together. Connect `run` to a signal.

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

- `run(source)` runs all calls in order and returns the first error (or `OK`).
- Save it as a `.tres` file and share it between scenes and scripts.
- Connect `run` to a signal without arguments, or drop the arguments with `unbind()`.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `Array[NamedCall]` | `calls` | `[]` |

## Methods

| Version | Return type | Method |
|---|---|---|
| 0.3.0 | `Error` | `run(source: Object = null)` |

## Enumerations

None.

## Example

GDScript:

```gdscript
var calls: NamedCalls = load("res://resources/buy_calls.tres")
$Timer.timeout.connect(calls.run)
```

C#:

```csharp
var calls = ResourceLoader.Load<NamedCalls>("res://resources/buy_calls.tres");
GetNode<Timer>("Timer").Timeout += () => calls.Run(null);
```

## Guides

- No guide yet.
