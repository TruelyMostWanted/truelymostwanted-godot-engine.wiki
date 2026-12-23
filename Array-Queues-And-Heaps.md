# Queues, stacks and priorities with Array

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

An `Array` can be a waiting line, a stack, a priority queue or a sorted list. This page builds a small battle with three of them: enemies wait at the gate, the unit with the smallest time acts next, and the best scores stay in order. Every name is explained in [[Class-Array]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Let enemies wait at the gate](#1-let-enemies-wait-at-the-gate)<br>
&emsp;3.2\. [2. Who acts next?](#2-who-acts-next)<br>
&emsp;3.3\. [3. Show the whole turn order](#3-show-the-whole-turn-order)<br>
&emsp;3.4\. [4. Two units at the same time](#4-two-units-at-the-same-time)<br>
&emsp;3.5\. [5. Use your own order](#5-use-your-own-order)<br>
&emsp;3.6\. [6. Change a priority](#6-change-a-priority)<br>
&emsp;3.7\. [7. Keep the best scores in order](#7-keep-the-best-scores-in-order)<br>
&emsp;3.8\. [8. Turn an existing array into a priority queue](#8-turn-an-existing-array-into-a-priority-queue)<br>
&emsp;3.9\. [Other names for both ends](#other-names-for-both-ends)<br>
&emsp;3.10\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.11\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

The script editor suggests the methods on every array. Type `prio` for the priority queue, `front` or `back` for one end.

![Script editor with the lists for the priority queue, the waiting line and the front, and the hint for the parameter](images/Array-Queues-And-Heaps/script-editor-completion.png)

The tooltip explains each one:

![Script editor with the tooltip of dequeue_by_priority](images/Array-Queues-And-Heaps/script-editor-tooltip.png)

The finished battle:

![Battle screen with the next turns, the waiting line at the gate and the best scores](images/Array-Queues-And-Heaps/game-battle.png)

## Data model and files

It is a normal `Array`. It is saved, duplicated and shown in the inspector as before. The order in the array tells you what it is:

| Use | Order in the array |
|---|---|
| Waiting line | first in line at index 0 |
| Stack | last one added at the end |
| Priority queue | smallest at index 0, the rest looks mixed up |
| Sorted list | all in order |

Use one array for one purpose. `push_back()` or `push()` on a priority queue breaks its order.

## Use it

### 1. Let enemies wait at the gate

`enqueue()` adds at the end, `dequeue()` takes from the front. Both are fast, however long the line is.

**GDScript**
```gdscript
var gate: Array[String] = []

func _ready() -> void:
	gate.enqueue("Troll")
	gate.enqueue("Goblin")
	gate.enqueue("Orc")

func let_one_in() -> void:
	if gate.is_empty():
		return  # Nobody waits.
	print(gate.dequeue())  # Troll
```

**C#**
```csharp
private Godot.Collections.Array<string> _gate = new();

public override void _Ready()
{
    _gate.Enqueue(value: "Troll");
    _gate.Enqueue(value: "Goblin");
    _gate.Enqueue(value: "Orc");
}

private void LetOneIn()
{
    if (_gate.Count == 0)
    {
        return;  // Nobody waits.
    }
    GD.Print(_gate.Dequeue());  // Troll
}
```

Someone who may go first gets `add_front()`. It is just as fast. `peek_front()` shows who is next, without letting them in:

```gdscript
gate.add_front("King")
print(gate.peek_front())  # King
```

```csharp
_gate.AddFront(value: "King");
GD.Print(_gate.PeekFront());  // King
```

You know other words for this? They work too, see [the names for both ends](#other-names-for-both-ends).

### 2. Who acts next?

Units have no order of their own. Put the time in front: arrays compare their first element first.

```gdscript
var turns: Array[Array] = []

func add_unit(unit: Unit, time: int) -> void:
	turns.enqueue_by_priority([time, unit])

func next_turn() -> void:
	if turns.is_empty():
		return  # The battle is over.
	var turn: Array = turns.dequeue_by_priority()  # the smallest time
	var unit: Unit = turn[1]
	unit.attack()
	turns.enqueue_by_priority([turn[0] + unit.delay, unit])  # back with a later time
```

```csharp
private Godot.Collections.Array<Godot.Collections.Array> _turns = new();

private void AddUnit(Unit unit, int time)
{
    _turns.EnqueueByPriority(value: new Godot.Collections.Array { time, unit });
}

private void NextTurn()
{
    if (_turns.Count == 0)
    {
        return;  // The battle is over.
    }
    Godot.Collections.Array turn = _turns.DequeueByPriority();  // the smallest time
    var unit = turn[1].As<Unit>();
    unit.Attack();
    _turns.EnqueueByPriority(value: new Godot.Collections.Array { turn[0].AsInt32() + unit.Delay, unit });
}
```

The smallest number comes out first, not the largest. `peek_by_priority()` shows the next one without taking it:

```gdscript
if not turns.is_empty():
	print(turns.peek_by_priority()[0])  # 12
```

```csharp
if (_turns.Count > 0)
{
    GD.Print(_turns.PeekByPriority()[0]);  // 12
}
```

### 3. Show the whole turn order

A priority queue is not in order. Sort it before you draw it, it stays a priority queue:

```gdscript
turns.sort()
for turn in turns:
	print("%s at %d" % [turn[1].name, turn[0]])
```

```csharp
_turns.Sort();
foreach (Godot.Collections.Array turn in _turns)
{
    GD.Print($"{turn[1].As<Unit>().Name} at {turn[0]}");
}
```

### 4. Two units at the same time

Equal times come out in no fixed order. A counter in the middle keeps the order in which they came:

```gdscript
var counter := 0

func add_unit_in_order(unit: Unit, time: int) -> void:
	counter += 1
	turns.enqueue_by_priority([time, counter, unit])  # the unit is turn[2] now
```

```csharp
private int _counter;

private void AddUnitInOrder(Unit unit, int time)
{
    _counter++;
    _turns.EnqueueByPriority(value: new Godot.Collections.Array { time, _counter, unit });  // the unit is turn[2] now
}
```

### 5. Use your own order

The calls with `_custom` take a function, like `sort_custom()`. It returns `true` if the first one comes out earlier. The fastest unit first:

```gdscript
var faster := func(a: Unit, b: Unit): return a.speed > b.speed
var units: Array[Unit] = []
units.enqueue_by_priority_custom(goblin, faster)
units.enqueue_by_priority_custom(troll, faster)
var first: Unit = units.dequeue_by_priority_custom(faster)
```

```csharp
var faster = Callable.From(func: (Unit a, Unit b) => a.Speed > b.Speed);
var units = new Godot.Collections.Array<Unit>();
units.EnqueueByPriorityCustom(value: goblin, func: faster);
units.EnqueueByPriorityCustom(value: troll, func: faster);
Unit first = units.DequeueByPriorityCustom(func: faster);
```

Use the same function for every call on that array.

### 6. Change a priority

A unit gets a potion and acts earlier. Add it again and let the unit remember its time. The old entry comes out later and no longer fits, so skip it. A unit that died is skipped the same way. Here `schedule()` takes the place of `add_unit()`, so that every unit knows its time:

```gdscript
func schedule(unit: Unit, time: int) -> void:
	unit.next_time = time
	turns.enqueue_by_priority([time, unit])

func next_unit() -> Unit:
	while not turns.is_empty():
		var turn: Array = turns.dequeue_by_priority()
		if is_instance_valid(turn[1]) and turn[1].next_time == turn[0]:
			return turn[1]
	return null
```

```csharp
private void Schedule(Unit unit, int time)
{
    unit.NextTime = time;
    _turns.EnqueueByPriority(value: new Godot.Collections.Array { time, unit });
}

private Unit NextUnit()
{
    while (_turns.Count > 0)
    {
        Godot.Collections.Array turn = _turns.DequeueByPriority();
        var unit = turn[1].As<Unit>();
        if (GodotObject.IsInstanceValid(instance: unit) && unit.NextTime == turn[0].AsInt32())
        {
            return unit;
        }
    }
    return null;
}
```

### 7. Keep the best scores in order

`insert_sorted()` puts a value at its place and tells you the place. For the best score first, use your own order:

```gdscript
var better := func(a: int, b: int): return a > b
var scores: Array[int] = [400, 250]
var place := scores.insert_sorted_custom(300, better)
print("You are number %d" % (place + 1))  # You are number 2
```

```csharp
var better = Callable.From(func: (int a, int b) => a > b);
var scores = new Godot.Collections.Array<int> { 400, 250 };
int place = scores.InsertSortedCustom(value: 300, func: better);
GD.Print($"You are number {place + 1}");  // You are number 2
```

An equal score goes behind the others: whoever was first stays in front.

### 8. Turn an existing array into a priority queue

Sort it once. Without that, the first element may be wrong:

```gdscript
var numbers := [5, 1, 3]
numbers.sort()
numbers.enqueue_by_priority(2)
print(numbers.dequeue_by_priority())  # 1
```

```csharp
var numbers = new Godot.Collections.Array<int> { 5, 1, 3 };
numbers.Sort();
numbers.EnqueueByPriority(value: 2);
GD.Print(numbers.DequeueByPriority());  // 1
```

### Other names for both ends

Every row does the same. Take the word you know. `push()` and `pop()` make a stack: the last one in is the first one out.

| What you want | Names in GDScript | Names in C# |
|---|---|---|
| Add at the end | `add_back`, `enqueue`, `push`, `push_back`, `append` | `AddBack`, `Enqueue`, `Push`, `Add` |
| Add at the front | `add_front`, `push_front` | `AddFront` |
| Take from the front | `remove_front`, `dequeue`, `pop_front` | `RemoveFront`, `Dequeue` |
| Take from the end | `remove_back`, `pop`, `pop_back` | `RemoveBack`, `Pop` |
| Look at the front | `peek_front` | `PeekFront` |
| Look at the end | `peek_back` | `PeekBack` |

```gdscript
var undo: Array[String] = []
undo.push("walk")
undo.push("attack")
print(undo.pop())        # attack
print(undo.peek_back())  # walk
```

```csharp
var undo = new Godot.Collections.Array<string>();
undo.Push(value: "walk");
undo.Push(value: "attack");
GD.Print(undo.Pop());       // attack
GD.Print(undo.PeekBack());  // walk
```

`front()` and `back()` look at an end too, but they show an error if the array is empty.

### When something goes wrong

The console shows an error and the game goes on.

| Input | Result |
|---|---|
| Taking from an empty array, or looking with a `peek_` method | `null`, no error. In C# `default`, for `int` that is 0 |
| `enqueue_by_priority(unit)` without a number | from the second unit on an error, the array stays as it is |
| `[15, unit]` and `[12.5, unit]` in one priority queue | no error, but whole numbers always come first. Use only `int` or only `float` |
| `dequeue_by_priority()` on an array that is not in priority order | an error in the editor and in debug builds |
| A function that does not return `true` or `false` | an error, nothing is added |
| A read-only array | an error, the array stays as it is. C# throws `InvalidOperationException` |
| A `String` in an `Array[int]` | an error, the array stays as it is |

![Debugger with the errors of a wrong use](images/Array-Queues-And-Heaps/debugger-errors.png)

### C++ (GDExtension)

The same waiting line and turn order in a GDExtension class. godot-cpp knows the new methods when its bindings are generated from the `extension_api.json` of this engine.

```cpp
TypedArray<String> gate; // Waiting line, the first one is at index 0.
TypedArray<Array> turns; // Priority queue of [time, unit].

void BattleQueue::add_to_gate(const String &p_name) {
	gate.enqueue(p_name);
}

String BattleQueue::let_one_in() {
	if (gate.is_empty()) {
		return String(); // Nobody waits.
	}
	return gate.dequeue();
}

void BattleQueue::add_unit(Object *p_unit, int64_t p_time) {
	turns.enqueue_by_priority(Array::make(p_time, p_unit));
}
```

The whole class is in [`unit-test-projects/array-queues-and-heaps/native`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/unit-test-projects/array-queues-and-heaps/native).

## Example

In GDScript and C#: [`minimal-test-projects/array-queues-and-heaps`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/array-queues-and-heaps)

The battle from above, with the waiting line, the next turns and the best scores.

## Further

- Works the same on Windows, Linux, macOS, Android, iOS and the web.
- Packed arrays such as `PackedInt32Array` do not have these methods.
- A pure C# game that never passes the list to Godot can also use `Queue<T>` and `PriorityQueue<TElement, TPriority>` of .NET.
- Memory of a long line: [[Array-Capacity]].
- Issue: [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

## Measurements

Ryzen 9 9900X, Windows 11, editor build, called from GDScript, medians of 20 starts. Phone and web are not measured.

| What | Expected | Measured |
|---|---|---|
| `pop_front()` + `push_back()`, 100,000 against 100 elements | at most 2 times | 1.07 times, 116 against 108 ns |
| `push_front()`, 100,000 against 100 elements | at most 2 times | 1.25 times, 94 against 75 ns |
| Read by index, before 109.7 ns | same within the noise | 109.5 ns |
| `push_back()`, before 75.8 ns | same within the noise | 75.3 ns |
| Memory of an empty array | 64 bytes, as before | 64 bytes |
| Memory of an array in use | at most 8 bytes more | 8 bytes more |
