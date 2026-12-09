# CallableButton

**Inherits:** Button

A Button that runs its NamedCalls when pressed. No script needed.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
5\. [Examples](#examples)
<!-- /toc -->

## Description

- A press at runtime runs `calls.run(self)`, so `self` (the button) is the source.
- In the editor nothing runs.
- Configuration warnings: no calls, a call without a name, and a name that is not in `application/callable_server/declared_call_names` (only if that list is not empty).

## Properties

| Type | Name | Default |
|---|---|---|
| `NamedCalls` | `calls` | `null` |

## Methods

Inherits all methods of Button, including `press()`, which runs the calls when called at runtime.

## Enumerations

None.

## Examples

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
