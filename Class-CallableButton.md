# CallableButton

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#598](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/598) [!765](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/765)

**Inherits:** Button

A Button that runs its NamedCalls when pressed. No script needed.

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

- A press at runtime runs `calls.run(self)`, so `self` (the button) is the source.
- In the editor nothing runs.
- Configuration warnings: no calls, a call without a name, and a name that is not in `application/callables/declared_names` (only if that list is not empty).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `NamedCalls` | `calls` | `null` |

## Methods

Inherits all methods of Button, including `press()`, which runs the calls when called at runtime.

## Enumerations

None.

## Example

GDScript:

```gdscript
var button: CallableButton = CallableButton.new()
button.calls = load("res://resources/buy_calls.tres")
add_child(button)
```

C#:

```csharp
var button = new CallableButton { Calls = ResourceLoader.Load<NamedCalls>("res://resources/buy_calls.tres") };
AddChild(button);
```

## Guides

- No guide yet.
