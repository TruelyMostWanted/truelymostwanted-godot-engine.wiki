# Broadcast Events

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#921](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921)

`EventServer` tells everyone who listens that something happened, without sender and listener knowing each other. This page builds an arena: enemies give points, a bar shows the health of the boss, and a quest from a file counts. Every name is explained in [[Class-EventServer]]. To call a function by name and get an answer, see [[Callable-Server]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Send an event](#1-send-an-event)<br>
&emsp;4.2\. [2. Listen to it](#2-listen-to-it)<br>
&emsp;4.3\. [3. Listen to one sender](#3-listen-to-one-sender)<br>
&emsp;4.4\. [4. Hear everything](#4-hear-everything)<br>
&emsp;4.5\. [5. Wait for an event from a file](#5-wait-for-an-event-from-a-file)<br>
&emsp;4.6\. [6. Protect yourself from typos](#6-protect-yourself-from-typos)<br>
&emsp;4.7\. [7. See what ran](#7-see-what-ran)<br>
&emsp;4.8\. [8. Send from a thread](#8-send-from-a-thread)<br>
&emsp;4.9\. [9. Put an enemy back into a pool](#9-put-an-enemy-back-into-a-pool)<br>
&emsp;4.10\. [Fixed type or Variant](#fixed-type-or-variant)<br>
&emsp;4.11\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.12\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| Your game | Take |
|---|---|
| One object follows another one that it knows | A signal |
| A few events that never change | An autoload with signals. The script editor finds a wrong name while you write. |
| Names from files or mods, one listener for everything, or senders that come and go | `EventServer` |
| You want an answer | `CallableServer` |

## Where you see it

In the arena, score, quest, boss bar and message each react on their own. The goblin knows none of them:

![Sketch of the arena before and after two events: score, quest, boss bar and message have changed](images/Broadcast-Events/game-arena.png)

The tab "Events" of the debugger shows what ran:

![Sketch of the Events tab: recording, filtered, filter without a hit, too many events and empty](images/Broadcast-Events/debugger-events.png)

In a running game:

![The tab Events while recording: six events with time, name, sender, payload and number of listeners](images/Broadcast-Events/events-tab.png)

## Data model and files

An event has a sender, a name and one value, the payload. Events and listeners are never saved. Only the list of names from step 6 is in `project.godot`:

```ini
[application]

events/declared_names=PackedStringArray("boss/health_changed", "enemy/defeated", "player/healed", "quest/advanced", "wave/started")
```

## Use it

### 1. Send an event

The enemy sends its points. If nobody listens, nothing happens.

**GDScript**
```gdscript
# enemy.gd
extends CharacterBody2D

func die() -> void:
	EventServer.emit(self, &"enemy/defeated", 10)
	queue_free()
```

**C#**
```csharp
// Enemy.cs
using Godot;

public partial class Enemy : CharacterBody2D
{
    public void Die()
    {
        EventServer.Emit(sender: this, @event: "enemy/defeated", payload: 10);
        QueueFree();
    }
}
```

### 2. Listen to it

A listener has three parameters: who, what, and the value. Give the value the type you expect.

```gdscript
# score.gd
extends Label

var points := 0

func _ready() -> void:
	EventServer.add_listener(&"enemy/defeated", _on_enemy_defeated)

func _on_enemy_defeated(sender: Object, event: StringName, payload: int) -> void:
	points += payload
	text = str(points)
```

```csharp
// Score.cs
using Godot;

public partial class Score : Label
{
    private int _points;

    public override void _Ready()
    {
        var listener = Callable.From<GodotObject, StringName, int>(action: OnEnemyDefeated);
        EventServer.AddListener(@event: "enemy/defeated", listener: listener);
    }

    private void OnEnemyDefeated(GodotObject sender, StringName eventName, int payload)
    {
        _points += payload;
        Text = _points.ToString();
    }
}
```

When the label is freed, it stops listening by itself.

### 3. Listen to one sender

Two trolls send `boss/health_changed`. The bar follows only its own:

```gdscript
# boss_bar.gd
extends ProgressBar

@export var boss: Node

func _ready() -> void:
	EventServer.add_listener(&"boss/health_changed", _on_health_changed, boss)

func _on_health_changed(sender: Object, event: StringName, payload: int) -> void:
	value = payload
```

```csharp
// BossBar.cs
using Godot;

public partial class BossBar : ProgressBar
{
    [Export] public Node Boss { get; set; }

    public override void _Ready()
    {
        var listener = Callable.From<GodotObject, StringName, int>(action: OnHealthChanged);
        EventServer.AddListener(@event: "boss/health_changed", listener: listener, sender: Boss);
    }

    private void OnHealthChanged(GodotObject sender, StringName eventName, int payload)
    {
        Value = payload;
    }
}
```

If `boss` is empty in the inspector, the bar hears every troll. To hear everything one object reports, whatever the name:

```gdscript
EventServer.add_sender_listener(boss, _on_boss_event)
```

```csharp
var listener = Callable.From<GodotObject, StringName, Variant>(action: OnBossEvent);
EventServer.AddSenderListener(sender: Boss, listener: listener);
```

### 4. Hear everything

A message line or a log takes the signal. It comes after the listeners of an event.

```gdscript
func _ready() -> void:
	EventServer.event_emitted.connect(_on_event_emitted)

func _on_event_emitted(sender: Object, event: StringName, payload: Variant) -> void:
	print(event, " ", payload)  # enemy/defeated 10
```

```csharp
public override void _Ready()
{
    EventServer.EventEmitted += OnEventEmitted;
}

public override void _ExitTree()
{
    EventServer.EventEmitted -= OnEventEmitted;
}

private void OnEventEmitted(GodotObject sender, StringName eventName, Variant payload)
{
    GD.Print(eventName, " ", payload);  // enemy/defeated 10
}
```

### 5. Wait for an event from a file

A quest file says what to count: `{"event": "enemy/defeated", "count": 3}`. The script does not have to know the name. When the quest is done, it removes its listener and sends an event itself.

```gdscript
# quest.gd
extends Node

var event_name: StringName
var left := 0

func start(data: Dictionary) -> void:
	event_name = data["event"]
	left = data["count"]
	EventServer.add_listener(event_name, _on_event)

func _on_event(sender: Object, event: StringName, payload: Variant) -> void:
	left -= 1
	if left == 0:
		EventServer.remove_listener(event_name, _on_event)
		EventServer.emit(self, &"quest/advanced")
```

```csharp
// Quest.cs
using Godot;

public partial class Quest : Node
{
    private StringName _eventName;
    private int _left;

    public void Start(Godot.Collections.Dictionary data)
    {
        _eventName = data["event"].AsStringName();
        _left = data["count"].AsInt32();
        var listener = Callable.From<GodotObject, StringName, Variant>(action: OnEvent);
        EventServer.AddListener(@event: _eventName, listener: listener);
    }

    private void OnEvent(GodotObject sender, StringName eventName, Variant payload)
    {
        _left--;
        if (_left == 0)
        {
            var listener = Callable.From<GodotObject, StringName, Variant>(action: OnEvent);
            EventServer.RemoveListener(@event: _eventName, listener: listener);
            EventServer.Emit(sender: this, @event: "quest/advanced");
        }
    }
}
```

`quest/advanced` runs at once, before the next listener of `enemy/defeated`.

### 6. Protect yourself from typos

Open Project Settings, Application, Events and write down your names:

![Sketch of the project settings with five declared names, and empty](images/Broadcast-Events/project-settings-events.png)

The script editor now suggests them in GDScript:

![Sketch of the completion in emit and add_listener, the parameter hint, and no list without declared names](images/Broadcast-Events/script-editor-completion.png)

A name that is not in the list gives one warning with the closest name. The event still arrives. An exported release game does not check.

### 7. See what ran

1. Run the game and open the tab "Events" of the debugger.
2. Press Record.
3. Type a part of an event or a sender into the filter.
4. Press Record again to stop. Clear empties the list.

| You see | It means |
|---|---|
| No row | The event was never sent. |
| A grey row with 0 listeners | Nobody listened in time. |
| A yellow name | The name is not in your list. |

Listeners of the signal from step 4 are not counted. With very many events, a line tells how many were left out.

### 8. Send from a thread

Call `emit()` in the thread. Listeners run on the main thread at the end of the frame, so they may change the scene.

```gdscript
WorkerThreadPool.add_task(func() -> void:
	var level := load("res://level_2.tscn")
	EventServer.emit(null, &"level/loaded", level))
```

```csharp
WorkerThreadPool.AddTask(action: Callable.From(action: () =>
{
    var level = GD.Load(path: "res://level_2.tscn");
    EventServer.Emit(sender: null, @event: "level/loaded", payload: level);
}));
```

### 9. Put an enemy back into a pool

An object in a pool is never freed, so it goes on listening. Remove its listeners:

```gdscript
EventServer.remove_all_listeners(enemy)
```

```csharp
EventServer.RemoveAllListeners(@object: enemy);
```

### Fixed type or Variant

An event always sends a `Variant`. Your listener chooses how to take it. Both work in GDScript and C#, also for the same event. (decided by me, 2026-12-22)

| | Fixed type, such as `int` | `Variant` |
|---|---|---|
| Use it when | the event always sends the same type | different types can come, or one function hears many events |
| Who checks the type | GDScript: Godot, with an error, but `float` and `bool` become an `int` without one. C# and C++: nobody, a wrong value is converted | you, in the listener |
| You are responsible for | sending the right type everywhere | checking the type before you use the value |

**Fixed type:** short, and the value is ready to use.

```gdscript
func _on_enemy_defeated(sender: Object, event: StringName, payload: int) -> void:
	points += payload
```

```csharp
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

**Variant:** the value arrives as it was sent, and you decide what to do with a wrong one.

```gdscript
func _on_enemy_defeated(sender: Object, event: StringName, payload: Variant) -> void:
	if payload is not int:
		push_error("%s: expected a number, got %s" % [event, type_string(typeof(payload))])
		return
	points += payload
```

```csharp
public override void _Ready()
{
    var listener = Callable.From<GodotObject, StringName, Variant>(action: OnEnemyDefeated);
    EventServer.AddListener(@event: "enemy/defeated", listener: listener);
}

private void OnEnemyDefeated(GodotObject sender, StringName eventName, Variant payload)
{
    if (payload.VariantType != Variant.Type.Int)
    {
        GD.PushError($"{eventName}: expected a number, got {payload.VariantType}");
        return;
    }
    _points += payload.AsInt32();
}
```

### When something goes wrong

The game goes on in each case.

| What you do | What happens |
|---|---|
| Add the same listener twice | An error. It is still called once. `has_listener()` tells whether it is there. |
| Send a text, the listener wants an `int` | An error with the event and the function. The others still hear it. C# and C++ convert the value instead, as with every signal in Godot. If different types can come, take a `Variant`, see [Fixed type or Variant](#fixed-type-or-variant). (decided by me, 2026-12-22) |
| Use an empty name | An error, nothing is sent or added. |
| Two listeners send each other's event | One error after 64 events inside each other. Nothing more is sent until the outermost event has returned. (decided by me, 2026-12-22) |
| Use a C# lambda with local variables | It stays after its node is freed. Remove it yourself, or use a method. |

![Sketch of the errors in the debugger: typo, wrong type, endless loop and added twice](images/Broadcast-Events/debugger-errors.png)

### C++ (GDExtension)

An enemy written in C++ sends and listens with the same calls:

```cpp
// enemy.h
#include <godot_cpp/classes/event_server.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class Enemy : public Node {
	GDCLASS(Enemy, Node)

	String heard;

	void _on_enemy_defeated(Object *p_sender, const StringName &p_event, int p_payload);

protected:
	static void _bind_methods();

public:
	void die();
	void listen();
};
```

```cpp
// enemy.cpp
void Enemy::die() {
	EventServer::get_singleton()->emit(this, "enemy/defeated", 10);
	queue_free();
}

void Enemy::listen() {
	EventServer::get_singleton()->add_listener("enemy/defeated", callable_mp(this, &Enemy::_on_enemy_defeated));
}

void Enemy::_on_enemy_defeated(Object *p_sender, const StringName &p_event, int p_payload) {
	heard = String("{0} {1}").format(Array::make(p_event, p_payload));
}
```

## Example

- [minimal-test-projects/broadcast-events](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/broadcast-events): the guide in GDScript and C#.
- [unit-test-projects/broadcast-events](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/unit-test-projects/broadcast-events): the checks and the C++ enemy.

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, also without threads.
- An `Array`, `Dictionary` or object as payload is not copied: what one listener changes, the next one sees.
- Several values: send a `Dictionary`, such as `{"id": 7, "gold": 30}`.
- Related: [[Callable-Server]], [[Commands]]
- Issue: [#921](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921)

## Measurements

Windows 11, AMD Ryzen 9 9900X, editor build with C#. Medians of 9 runs, three times in a row.

| What | Expected | Measured |
|---|---|---|
| One event with 10 listeners against a signal with 10 connections | at most 2 times as long | 1.02 / 1.02 / 1.05 times (event 2.17 / 2.13 / 2.29 us, signal 2.12 / 2.09 / 2.18 us) |
| `emit()` without listeners: debugger with Record off against no debugger | the same within the noise | off 0.19 / 0.21 / 0.20 us, none 0.19 / 0.19 / 0.20 us |
| `emit()` without listeners, Record on | no limit | 0.87 / 1.00 / 0.90 us |
