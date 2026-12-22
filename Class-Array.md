# Array

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

**Inherits:** none, `Array` is a Variant type, see [Godot's page](https://docs.godotengine.org/en/stable/classes/class_array.html)

The one linear type: list, stack, waiting line, heap and sorted list.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Example](#example)<br>
4\. [Guides](#guides)<br>
5\. [Planned Changes](#planned-changes)<br>
&emsp;5.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Responsibility

- **Does:** holds elements in an order and gives them out from the end, from the front or smallest first.
- **Does not:** connect elements with each other (that is `Graph`, [#960](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/960)) or look up a value by a key (that is `Dictionary`).
- **Used by:** scripts in GDScript and C#, extensions.
- **Data model:** [#987](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/987), one number more per array in use.

## Description

This page lists only what this engine adds to `Array` or makes faster. All other methods are on [Godot's page](https://docs.godotengine.org/en/stable/classes/class_array.html), the memory calls on [[Array-Capacity]].

- **Waiting line:** `enqueue()` adds at the end, `dequeue()` takes from the front.
- **Heap:** `heap_push()` adds, `heap_pop()` takes the smallest. The array is then in heap order: only the first element is sure to be the smallest, the rest looks mixed up.
- **Sorted list:** `insert_sorted()` keeps a sorted array sorted.

Change a heap only with the heap methods. `push_back()`, `dequeue()` or `array[3] = 5` break its order.

**Capacity:** `get_capacity()` also counts the free places at the front. A full waiting line can grow once by half, although places at the front are free. `reserve()` with 1.5 times the longest line avoids that.

It works the same on all platforms and on the web. As with every `Array`, two threads must not change it at the same time.

**GDScript**

In C#, every call that changes a read-only array throws `InvalidOperationException`, as `Add()` does. `MakeReadOnly()` inside a compare function prints an error and does not throw. All other cases are the same as in GDScript.

## Example

```gdscript
var line: Array[String] = []
line.enqueue("Goblin")
line.enqueue("Orc")
print(line.dequeue())        # Goblin

var turns: Array[Array] = []
turns.heap_push([15, "Orc"])
turns.heap_push([12, "Goblin"])
print(turns.heap_pop())      # [12, "Goblin"]

var scores: Array[int] = [100, 250, 400]
print(scores.insert_sorted(300))  # 2
```

**C#**
```csharp
var line = new Godot.Collections.Array<string>();
line.Enqueue(value: "Goblin");
line.Enqueue(value: "Orc");
GD.Print(line.Dequeue());    // Goblin

var turns = new Godot.Collections.Array<Godot.Collections.Array>();
turns.HeapPush(value: new Godot.Collections.Array { 15, "Orc" });
turns.HeapPush(value: new Godot.Collections.Array { 12, "Goblin" });
GD.Print(turns.HeapPop());   // [12, "Goblin"]

var scores = new Godot.Collections.Array<int> { 100, 250, 400 };
GD.Print(scores.InsertSorted(value: 300));  // 2
```

## Guides

- [Queues and heaps with Array](Array-Queues-And-Heaps)

## Planned Changes

### Version 0.4.0

Features: [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Variant` | [dequeue](#dequeue)() |
| 0.4.0 | `void` | [enqueue](#enqueue)(value: `Variant`) |
| 0.4.0 | `Variant` | [heap_peek](#heap_peek)() const |
| 0.4.0 | `Variant` | [heap_pop](#heap_pop)() |
| 0.4.0 | `Variant` | [heap_pop_custom](#heap_pop_custom)(func: `Callable`) |
| 0.4.0 | `void` | [heap_push](#heap_push)(value: `Variant`) |
| 0.4.0 | `void` | [heap_push_custom](#heap_push_custom)(value: `Variant`, func: `Callable`) |
| 0.4.0 | `int` | [insert_sorted](#insert_sorted)(value: `Variant`) |
| 0.4.0 | `int` | [insert_sorted_custom](#insert_sorted_custom)(value: `Variant`, func: `Callable`) |
| 0.4.0 | `Variant` | [pop_front](#pop_front)() |
| 0.4.0 | `void` | [push_front](#push_front)(value: `Variant`) |

#### Method Descriptions

##### dequeue

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`Variant` **dequeue**()

Removes the first element and returns it. The others are not moved, so a long line is as fast as a short one. The same as `pop_front()`, with the name that fits [enqueue](#enqueue). Returns `null` without an error if the array is empty. On invalid input: a read-only array shows an error, stays as it is and returns `null`.

In C#: `Dequeue()`. `Array<T>` gives `default` if it is empty, for `int` that is 0, so check `Count` first.

##### enqueue

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`void` **enqueue**(value: `Variant`)

Adds `value` at the end of the line. The same as `push_back()`, with the name that fits [dequeue](#dequeue). On invalid input: an error and no change if the array is read-only or `value` has the wrong type for a typed array.

In C#: `Enqueue(value)`.

##### heap_peek

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`Variant` **heap_peek**() const

Returns the first element of the heap, which is the smallest, and leaves it there. Returns `null` without an error if the array is empty. It also works on a read-only array. On invalid input: an array that is no heap gives its first element, whatever that is.

In C#: `HeapPeek()`. An empty `Array<T>` gives `default`.

##### heap_pop

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`Variant` **heap_pop**()

Removes the smallest element and returns it. Returns `null` without an error if the array is empty. Needs at most about 2 x log2(size) comparisons: 34 with 100,000 elements. Equal elements come out in no fixed order.

On invalid input:

- Elements that cannot be compared, such as two objects: an error, they count as equal. The first element is still removed and returned, so a loop over the heap ends.
- The array is no heap: in the editor and in debug builds an error, as soon as an element comes out in the wrong order. Call `sort()` once before the first `heap_pop()`.
- A read-only array: an error, it stays as it is and returns `null`.

In C#: `HeapPop()`.

##### heap_pop_custom

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`Variant` **heap_pop_custom**(func: `Callable`)

As [heap_pop](#heap_pop), but `func` decides the order. It gets two elements and returns `true` if the first one comes out earlier, the same as with `sort_custom()`. Use the same function as in [heap_push_custom](#heap_push_custom).

On invalid input:

- `func` cannot be called or does not return a `bool`: an error. The first element is still removed and returned.
- `func` is checked at the start, so a function that cannot be called is an error even if there is nothing to compare. A wrong return type is found at the first comparison. A wrong name on a script object, such as `Callable(MyScript, "typo")`, also shows only at the first comparison.
- The array is no heap in the order of `func`: as with `heap_pop()`.
- A read-only array: an error, it stays as it is and returns `null`.
- `func` tries to change the array or to lock it with `make_read_only()`: an error from that call, the array is read-only until `heap_pop_custom()` ends.

In C#: `HeapPopCustom(func)`.

##### heap_push

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`void` **heap_push**(value: `Variant`)

Adds `value` to the heap, so that the smallest element stays in front. Only the first element is sure to be the smallest, the rest looks mixed up. To show all in order, call `sort()`: the array stays a heap. Needs at most log2(size) comparisons: 17 with 100,000 elements. It compares with `<`, like `sort()`. For things without an order, put a number in front: `[time, unit]`.

An empty array is a heap, and so is a sorted one. Call `sort()` once before you use any other array as a heap.

On invalid input:

- `value` cannot be compared, for example an object without a number in front: an error that names `heap_push_custom()`, no change. The first value of an empty array is compared with nothing and is always added.
- Whole and decimal numbers mixed in front, such as `[15, unit]` and `[12.5, unit]`: no error, but every whole number comes first, as with `sort()`. Use one kind of number.
- The array is read-only or `value` has the wrong type for a typed array: an error, no change.

In C#: `HeapPush(value)`.

##### heap_push_custom

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`void` **heap_push_custom**(value: `Variant`, func: `Callable`)

As [heap_push](#heap_push), but `func` decides the order: it returns `true` if the first of its two elements comes out earlier. For the largest first: `func(a, b): return a > b`. Use `>` or `<`, not `>=`: equal elements must give `false`.

On invalid input:

- `func` cannot be called or does not return a `bool`: an error, no change.
- `func` is checked at the start, so a function that cannot be called is an error even in an empty array. A wrong return type is found at the first comparison. A wrong name on a script object, such as `Callable(MyScript, "typo")`, also shows only at the first comparison.
- The array is read-only or `value` has the wrong type for a typed array: an error, no change.
- `func` tries to change the array or to lock it with `make_read_only()`: an error from that call, the array is read-only until `heap_push_custom()` ends.

In C#: `HeapPushCustom(value, func)`.

##### insert_sorted

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`int` **insert_sorted**(value: `Variant`)

Puts `value` at its place in a sorted array and returns that place. It goes behind equal values. Finds the place like `bsearch()`, so the array has to be sorted: on any other array the place is of no use, without an error.

On invalid input: an error, no change and `-1` if the array is read-only, if `value` has the wrong type for a typed array or if it cannot be compared.

In C#: `InsertSorted(value)`.

##### insert_sorted_custom

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`int` **insert_sorted_custom**(value: `Variant`, func: `Callable`)

As [insert_sorted](#insert_sorted), but `func` decides the order, the same one as in `sort_custom()`. For the best score first: `func(a, b): return a > b`.

On invalid input: an error, no change and `-1` in the cases of `insert_sorted()` and if `func` cannot be called or does not return a `bool`. `func` is checked at the start, so a function that cannot be called is an error even in an empty array. A wrong return type is found at the first comparison. A wrong name on a script object, such as `Callable(MyScript, "typo")`, also shows only at the first comparison.

In C#: `InsertSortedCustom(value, func)`.

##### pop_front

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`Variant` **pop_front**()

Godot's method, now fast: it no longer moves the other elements. `pop_at(0)`, `remove_at(0)` and in C# `RemoveAt(0)` are fast as well. Everything else stays: `null` without an error if the array is empty. On invalid input: a read-only array shows an error and returns `null`.

##### push_front

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`void` **push_front**(value: `Variant`)

Godot's method, now fast: it uses the free places at the front, and makes room for many calls at once if there are none. `insert(0, value)` is fast as well. On invalid input: an error and no change if the array is read-only or `value` has the wrong type for a typed array.

#### Feature #797

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

The members above, as the feature plans them.

##### Decisions


###### Why both `dequeue()` and `pop_front()`?

They do the same. `enqueue()` and `dequeue()` say that the array is a waiting line, and C# programmers look for them.

```gdscript
line.enqueue("Orc")    # the same as push_back
line.dequeue()         # the same as pop_front
```

###### How do I get the largest first?

With a function, as in `sort_custom()`. There is no second set of methods.

```gdscript
var larger := func(a, b): return a > b
numbers.heap_push_custom(7, larger)
numbers.heap_pop_custom(larger)
```

```csharp
var larger = Callable.From(func: (int a, int b) => a > b);
numbers.HeapPushCustom(value: 7, func: larger);
numbers.HeapPopCustom(func: larger);
```

###### How does an existing array become a heap?

Sort it once. A sorted array is a heap, so there is no `heapify()`.

```gdscript
var numbers := [5, 1, 3]
numbers.sort()
numbers.heap_push(2)
print(numbers.heap_pop())  # 1
```

###### What happens with units that have no order?

Adding fails with an error and changes nothing. Put a number in front or use your own function.

```gdscript
heap.heap_push(goblin)        # error from the second unit on
heap.heap_push([12, goblin])  # works
```

###### Why does an empty array give `null` without an error?

`pop_front()` and `pop_back()` do that today. All taking methods follow one rule.

```gdscript
print([].dequeue())    # <null>
print([].heap_peek())  # <null>
```

###### Where does an equal value go?

Behind the others. Whoever reached the score first stays in front.

```gdscript
print([100, 250, 250].insert_sorted(250))  # 3
```

###### What do the errors say?

| Case | Text |
|---|---|
| Cannot compare, `heap_push()` | `Cannot compare 'Object' with 'Object'. Put a number in front, such as [priority, value], or use heap_push_custom(). Leaving the array untouched.` |
| Cannot compare, `insert_sorted()` | The same, with `insert_sorted_custom()`. |
| Cannot compare, `heap_pop()` | `Cannot compare 'Object' with 'Object'. Put a number in front, such as [priority, value], or use heap_pop_custom(). Treating them as equal.` |
| No heap | `The array is not a heap in this order. Call sort() once before the first heap_pop(), or sort_custom() with the same function.` |
| Own function gives no `bool`, with the name of the called method | `Error calling method from 'heap_push_custom': Return type of callable must be boolean.` |
| Read-only | `Array is in read-only state.` |
