# EventServer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#921](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Singleton that tells everyone who listens about an event.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
&emsp;2.1\. [Event names](#event-names)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [event_emitted(sender: `Object`, event: `StringName`, payload: `Variant`)](#event_emittedsender-object-event-stringname-payload-variant)<br>
5\. [Constants](#constants)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_listener](#add_listener)<br>
&emsp;6.2\. [add_sender_listener](#add_sender_listener)<br>
&emsp;6.3\. [emit](#emit)<br>
&emsp;6.4\. [has_listener](#has_listener)<br>
&emsp;6.5\. [has_sender_listener](#has_sender_listener)<br>
&emsp;6.6\. [remove_all_listeners](#remove_all_listeners)<br>
&emsp;6.7\. [remove_listener](#remove_listener)<br>
&emsp;6.8\. [remove_sender_listener](#remove_sender_listener)<br>
7\. [Decisions](#decisions)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** takes an event from a sender and passes it to every listener that wants it.
- **Does not:** give orders and collect answers (that is [CallableServer](Class-CallableServer)) or run typed lines (that is [CommandServer](Class-CommandServer)).
- **Used by:** the user's scripts, extensions and the "Events" tab of the debugger.
- **Data model:** [#1024](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1024), `EventListener`.

## Description

An event has a sender, a name and one value, the payload. Use `EventServer` if many objects care about something that many objects can report, such as a defeated enemy. Nobody has to know the others.

If your game has a few events that never change, an autoload with signals is the better choice: the script editor finds a wrong name while you write. Take `EventServer` if names come from files or mods, if one listener wants to hear everything, or if enemies come and go. If one object follows one other object that it knows, connect a signal.

- **Listener:** a function with three parameters: `sender`, `event`, `payload`. It may give each a type, such as `payload: int`.
- **Order:** listeners are called in the order in which they were added, those by name and those by sender together. The signal `event_emitted` comes last.
- **Freed objects:** a freed listener is not called any more, and everything that waited for a freed sender is dropped. A node outside the scene tree still listens until it is freed.
- **Lambdas:** one that uses `self` ends with its object. Remove any other yourself, also a C# lambda that uses local variables.
- **During an event:** a listener may send, add and remove. An event that it sends runs at once, before the next listener. An added listener hears from the next event on, a removed one still hears the current one.
- **Payload:** an `Array`, `Dictionary` or object is not copied. If one listener changes it, the next one sees the change.

Every method can be called from any thread. Listeners always run on the main thread. It works the same on all platforms and on the web.

```gdscript
# score.gd
var points := 0

func _ready() -> void:
	EventServer.add_listener(&"enemy/defeated", _on_enemy_defeated)

func _on_enemy_defeated(sender: Object, event: StringName, payload: int) -> void:
	points += payload
```

```csharp
// Score.cs
private int _points;

public override void _Ready()
{
    var listener = Callable.From<GodotObject, StringName, int>(action: OnEnemyDefeated);
    EventServer.AddListener(@event: "enemy/defeated", listener: listener);
}

private void OnEnemyDefeated(GodotObject sender, StringName eventName, int payload)
{
    _points += payload;
}
```

### Event names

A name is any text. Groups with `/` keep a long list readable, such as `enemy/defeated`.

List your names in the project setting `application/events/declared_names`. It is empty by default.

- The script editor then suggests them.
- A name that is not in the list gives one warning per name, with the closest name from the list. The event still arrives.
- Export templates for release do not check names.
- With an empty list, nothing is checked.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Error` | [add_listener](#add_listener)(event: `StringName`, listener: `Callable`, sender: `Object` = null) |
| 0.4.0 | `Error` | [add_sender_listener](#add_sender_listener)(sender: `Object`, listener: `Callable`) |
| 0.4.0 | `void` | [emit](#emit)(sender: `Object`, event: `StringName`, payload: `Variant` = null) |
| 0.4.0 | `bool` | [has_listener](#has_listener)(event: `StringName`, listener: `Callable`, sender: `Object` = null) const |
| 0.4.0 | `bool` | [has_sender_listener](#has_sender_listener)(sender: `Object`, listener: `Callable`) const |
| 0.4.0 | `int` | [remove_all_listeners](#remove_all_listeners)(object: `Object`) |
| 0.4.0 | `bool` | [remove_listener](#remove_listener)(event: `StringName`, listener: `Callable`, sender: `Object` = null) |
| 0.4.0 | `bool` | [remove_sender_listener](#remove_sender_listener)(sender: `Object`, listener: `Callable`) |

## Signals

### event_emitted(sender: `Object`, event: `StringName`, payload: `Variant`)

Emitted for every event, after its listeners. Use it for a log, statistics or achievements. For one event, `add_listener()` is cheaper: this signal calls you for all of them.

## Constants

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `MAX_EMIT_DEPTH` | 64 | So many events can run inside each other, when listeners send events themselves. The next one is an error. From then on nothing more is sent until the outermost event has returned, so listeners that answer each other without end cannot stop the game. (decided by me, 2026-12-22) |

## Method Descriptions

### add_listener
`Error` **add_listener**(event: `StringName`, listener: `Callable`, sender: `Object` = null)

Calls `listener` each time `event` is sent. With a `sender`, only if this object sends it. Returns `OK`.

On invalid input: an empty name or an invalid `listener` gives an error and `ERR_INVALID_PARAMETER`. The same `listener` for the same `event` and `sender` a second time gives an error and `ERR_ALREADY_EXISTS`. Nothing changes in both cases. A name outside the declared names gives a warning, and the listener is added.

### add_sender_listener
`Error` **add_sender_listener**(sender: `Object`, listener: `Callable`)

Calls `listener` for every event of `sender`, whatever its name. Returns `OK`. If the same function also listens by name, it is called twice.

On invalid input: `null` as `sender` or an invalid `listener` gives an error and `ERR_INVALID_PARAMETER`. The same pair a second time gives an error and `ERR_ALREADY_EXISTS`. Nothing changes in both cases. To hear all senders, use `event_emitted`.

### emit
`void` **emit**(sender: `Object`, event: `StringName`, payload: `Variant` = null)

Sends an event and returns after all listeners ran. Nobody listens: nothing happens, without an error. `sender` can be `null` if no object stands behind the event, for example in a static function.

From another thread it returns at once. The listeners run on the main thread at the end of the frame, in the order in which the thread sent the events. If the sender was freed in between, listeners get `null`.

A `RefCounted` that sends from its own `NOTIFICATION_PREDELETE` counts as freed: listeners get `null`, and those that wait for this sender do not hear it.

On invalid input: an empty name gives an error and nothing is sent. A listener whose parameters do not fit gives an error with the event name, and the others are still called. In C# and C++, a value of another type is converted instead, as with every signal in Godot (a debug build of a GDExtension also prints the error). GDScript converts `float` and `bool` to `int` too, without an error. If a C# listener made with `Callable.From()` has a wrong number of parameters, the error does not name the event. A listener that takes a `Variant` gets the value as it was sent. (decided by me, 2026-12-22) The first event above `MAX_EMIT_DEPTH` gives one error and is not sent. After that, every event is dropped without a further error, until the outermost one has returned. (decided by me, 2026-12-22) A name outside the declared names gives a warning, and the event is sent.

### has_listener
`bool` **has_listener**(event: `StringName`, listener: `Callable`, sender: `Object` = null) const

Returns `true` if `listener` was added with the same `event` and `sender`. On invalid input: `false`, without an error. The same for a freed object.

### has_sender_listener
`bool` **has_sender_listener**(sender: `Object`, listener: `Callable`) const

Returns `true` if `listener` was added for every event of `sender`. On invalid input: `false`, without an error.

### remove_all_listeners
`int` **remove_all_listeners**(object: `Object`)

Removes every listener that is a function of `object`, and returns how many. Use it when an object goes back into a pool instead of being freed. Listeners of others that wait for `object` as a sender stay.

On invalid input: `null` gives an error and 0.

### remove_listener
`bool` **remove_listener**(event: `StringName`, listener: `Callable`, sender: `Object` = null)

Removes a listener of `add_listener()`. Use the same `event`, `listener` and `sender`. Returns `true` if it was there. On invalid input, or if it was not there: `false`, without an error.

### remove_sender_listener
`bool` **remove_sender_listener**(sender: `Object`, listener: `Callable`)

Removes a listener of `add_sender_listener()`. Returns `true` if it was there. On invalid input, or if it was not there: `false`, without an error.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why not `EventBus`? | Many projects have an autoload or a class of that name. An engine class would stop them from opening without errors. (decided by the agent, 2026-12-19) | `class_name EventBus` goes on working. |
| Why do listeners always get three values? | One form for all, the same as the signal. A function can serve several events. (decided by the agent, 2026-12-19) | `func _on_event(sender, event, payload)` |
| What if I need more than one value? | Send a `Dictionary` or an object of your own. The payload stays one value of type `Variant`, `null` if you send none. (decided by me, 2026-12-19) | `emit(self, &"item/sold", {"id": 7, "gold": 30})` |
| Are the names final? | Yes: `EventServer`, `add_listener()`, `remove_listener()`, `add_sender_listener()` and `application/events/declared_names`. Approved with the plan in [#1074](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1074). (decided by me, 2026-12-19) | `EventServer.add_listener(&"enemy/defeated", _on_enemy_defeated)` |
| How do I hear an event only once? | The listener removes itself. (decided by the agent, 2026-12-19) | `EventServer.remove_listener(event, _on_first_win)` |
| Is removing a missing listener an error? | No, `false` is enough, as in `CallableServer`. (decided by the agent, 2026-12-19) | Cleaning up twice does no harm. |
| Does an empty name mean all events? | No, that is an error. An empty variable would then hear everything. (decided by the agent, 2026-12-19) | `event_emitted.connect(_log)` |
| Is there a method to send at the end of the frame? | No, Godot has it already. (decided by the agent, 2026-12-19) | `EventServer.emit.call_deferred(self, &"enemy/defeated", 10)` |

## Example

**GDScript**
```gdscript
# enemy.gd
func die() -> void:
	EventServer.emit(self, &"enemy/defeated", 10)
	queue_free()
```

**C#**
```csharp
// Enemy.cs
public void Die()
{
    EventServer.Emit(sender: this, @event: "enemy/defeated", payload: 10);
    QueueFree();
}
```

**C++ (GDExtension)**
```cpp
// enemy.cpp, with #include <godot_cpp/classes/event_server.hpp>
void Enemy::die() {
	EventServer::get_singleton()->emit(this, "enemy/defeated", 10);
	queue_free();
}
```

## Guides

- [Broadcast-Events](Broadcast-Events)
