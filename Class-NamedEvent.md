# NamedEvent

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#1239](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1239)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

One event with its name and value, saved in a scene or a file.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [event_name](#event_name)<br>
&emsp;5.2\. [payload](#payload)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [emit](#emit)<br>
7\. [Decisions](#decisions)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds the name and the value of one event, and sends it.
- **Does not:** group events (that is [NamedEvents](Class-NamedEvents)), bring an event to the listeners (that is [EventServer](Class-EventServer)), or call a function (that is [NamedCall](Class-NamedCall)).
- **Used by:** [NamedEvents](Class-NamedEvents) and the user's scripts.
- **Data model:** [#1380](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1380), `NamedEvent`.

## Description

Use a `NamedEvent` if a designer should pick an event in the inspector, such as what a quest sends at its end. In a script that knows its event, call [EventServer.emit](Class-EventServer#emit) directly.

It works the same on all platforms and on the web. Sending from another thread follows [EventServer.emit](Class-EventServer#emit).

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `StringName` | [event_name](#event_name) = `&""` |
| 0.4.0 | `Variant` | [payload](#payload) = `null` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [emit](#emit)(sender: `Object` = null) const |

## Property Descriptions

### event_name
`StringName` **event_name**

Setter: `set_event_name(event_name: StringName) -> void`. Getter: `get_event_name() -> StringName`.

Name of the event, such as `dragon/appears`. The inspector offers the names of the project setting `application/events/declared_names`. Any other text can be typed.

On invalid input: an empty name can be saved, because the inspector creates it first. Sending it gives an error.

### payload
`Variant` **payload**

Setter: `set_payload(payload: Variant) -> void`. Getter: `get_payload() -> Variant`.

The value that every listener gets. In the inspector, the pen beside it picks the type. `null` means that the event has no value. For several values, take a `Dictionary`. A file cannot hold a node, so send its name or path.

There is no invalid input here. A listener that wants another type gives an error when the event is sent.

## Method Descriptions

### emit
`void` **emit**(sender: `Object` = null) const

Sends the event through [EventServer.emit](Class-EventServer#emit) and returns after all listeners ran. `sender` is what the listeners get as the sender, `null` if there is none.

An `Array` or a `Dictionary` is sent as a copy, with everything inside. So a listener that changes it does not change the file, and the next time the same value goes out. A resource is not copied.

On invalid input: an empty `event_name` gives an error and nothing is sent. Everything else is as in `EventServer.emit`, also the warning for a name that is not in the project's list.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why a copy of the value, when `EventServer` sends none? | A value in a script is made new each time. One in a file would stay changed until the game ends. (decided by the agent, 2026-12-20) | `payload.erase("gold")` in a listener |
| Why `payload` and not `value`? | `EventServer` and its listeners call it that. (decided by the agent, 2026-12-20) | `func _on_event(sender, event, payload)` |
| Why does `emit()` return nothing? | `EventServer.emit()` does not either. Nobody listening is no failure. (decided by the agent, 2026-12-20) | `when_opened.emit(self)` |

## Example

**GDScript**
```gdscript
# chest.gd
extends Node2D

@export var when_opened: NamedEvent

func open() -> void:
	if when_opened:
		when_opened.emit(self)
```

**C#**
```csharp
// Chest.cs
using Godot;

public partial class Chest : Node2D
{
    [Export] public NamedEvent WhenOpened { get; set; }

    public void Open()
    {
        WhenOpened?.Emit(sender: this);
    }
}
```

## Guides

- [Event-Boards](Event-Boards)
