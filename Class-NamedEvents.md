# NamedEvents

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#1239](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1239)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

Several events in one file, sent together.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [events](#events)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [emit](#emit)<br>
7\. [Decisions](#decisions)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds a list of [NamedEvent](Class-NamedEvent) and sends them one after the other.
- **Does not:** hold a name or a value itself (that is [NamedEvent](Class-NamedEvent)), bring events to the listeners (that is [EventServer](Class-EventServer)), or call functions (that is [NamedCalls](Class-NamedCalls)).
- **Used by:** [EventPad](Class-EventPad), signals and the user's scripts.
- **Data model:** [#1380](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1380), `NamedEvents`.

## Description

Use `NamedEvents` for events that belong together, such as a dragon and the text on the screen. Save it as a file to share it between pads, timers and scripts. Connect `emit` to a signal without values to send the events without a script function. For a signal with values, drop them with `unbind()`.

It works the same on all platforms and on the web. Sending from another thread follows [EventServer.emit](Class-EventServer#emit): the listeners run on the main thread at the end of the frame.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Array[NamedEvent]` | [events](#events) = `[]` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [emit](#emit)(sender: `Object` = null) const |

## Property Descriptions

### events
`Array[NamedEvent]` **events**

Setter: `set_events(events: Array[NamedEvent]) -> void`. Getter: `get_events() -> Array[NamedEvent]`.

The events in the order in which they are sent. The same event can be there twice, with different values. A change in one of them also emits `changed` of this file.

On invalid input: an empty entry is left out when the events are sent, because the inspector creates it first. A value that is no `NamedEvent` is refused by the array with an error.

## Method Descriptions

### emit
`void` **emit**(sender: `Object` = null) const

Sends every event with [NamedEvent.emit](Class-NamedEvent#emit) and returns after all listeners ran. `sender` is what the listeners get as the sender.

On invalid input: an empty list sends nothing and gives no error. An event without a name gives an error, the others still go out. If a listener changes the list, the events that were in it at the start still go out.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why a list and not a dictionary from name to value? | "Spawn a goblin" and "spawn a troll" are one event with two values. (decided by the agent, 2026-12-20) | `[goblin, troll]` |
| Why `emit()` and not `run()` as in `NamedCalls`? | `EventServer` calls it `emit()`. A call is run, an event is sent. (decided by the agent, 2026-12-20) | `dragon.emit(self)` |

## Example

**GDScript**
```gdscript
var dragon: NamedEvents = load("res://events/dragon.tres")

func _ready() -> void:
	$Timer.timeout.connect(dragon.emit)
```

**C#**
```csharp
private NamedEvents _dragon = ResourceLoader.Load<NamedEvents>(path: "res://events/dragon.tres");

public override void _Ready()
{
    GetNode<Timer>(path: "Timer").Timeout += () => _dragon.Emit();
}
```

## Guides

- [Event-Boards](Event-Boards)
