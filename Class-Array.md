# Array

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

**Inherits:** none, `Array` is a Variant type, see [Godot's page](https://docs.godotengine.org/en/stable/classes/class_array.html)

The one linear type: list, stack, waiting line, priority queue and sorted list.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [add_back](#add_back)<br>
&emsp;4.2\. [add_front](#add_front)<br>
&emsp;4.3\. [dequeue](#dequeue)<br>
&emsp;4.4\. [dequeue_by_priority](#dequeue_by_priority)<br>
&emsp;4.5\. [dequeue_by_priority_custom](#dequeue_by_priority_custom)<br>
&emsp;4.6\. [enqueue](#enqueue)<br>
&emsp;4.7\. [enqueue_by_priority](#enqueue_by_priority)<br>
&emsp;4.8\. [enqueue_by_priority_custom](#enqueue_by_priority_custom)<br>
&emsp;4.9\. [insert_sorted](#insert_sorted)<br>
&emsp;4.10\. [insert_sorted_custom](#insert_sorted_custom)<br>
&emsp;4.11\. [peek_back](#peek_back)<br>
&emsp;4.12\. [peek_by_priority](#peek_by_priority)<br>
&emsp;4.13\. [peek_front](#peek_front)<br>
&emsp;4.14\. [pop](#pop)<br>
&emsp;4.15\. [pop_front](#pop_front)<br>
&emsp;4.16\. [push](#push)<br>
&emsp;4.17\. [push_front](#push_front)<br>
&emsp;4.18\. [remove_back](#remove_back)<br>
&emsp;4.19\. [remove_front](#remove_front)<br>
5\. [Decisions](#decisions)<br>
&emsp;5.1\. [Why so many names for one end?](#why-so-many-names-for-one-end)<br>
&emsp;5.2\. [What do other languages call it?](#what-do-other-languages-call-it)<br>
&emsp;5.3\. [Why is there no `peek()`?](#why-is-there-no-peek)<br>
&emsp;5.4\. [Why "by priority" and not "heap"?](#why-by-priority-and-not-heap)<br>
&emsp;5.5\. [How do I get the largest first?](#how-do-i-get-the-largest-first)<br>
&emsp;5.6\. [How does an existing array become a priority queue?](#how-does-an-existing-array-become-a-priority-queue)<br>
&emsp;5.7\. [What happens with units that have no order?](#what-happens-with-units-that-have-no-order)<br>
&emsp;5.8\. [Why does an empty array give `null` without an error?](#why-does-an-empty-array-give-null-without-an-error)<br>
&emsp;5.9\. [Where does an equal value go?](#where-does-an-equal-value-go)<br>
&emsp;5.10\. [What do the errors say?](#what-do-the-errors-say)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds elements in an order and gives them out from the end, from the front or smallest first.
- **Does not:** connect elements with each other (that is `Graph`, [#960](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/960)) or look up a value by a key (that is `Dictionary`).
- **Used by:** scripts in GDScript and C#, extensions.
- **Data model:** [#987](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/987), one number more per array in use.

## Description

This page lists only what this engine adds to `Array` or makes faster. All other methods are on [Godot's page](https://docs.godotengine.org/en/stable/classes/class_array.html), the memory calls on [[Array-Capacity]].

- **Waiting line:** `enqueue()` adds at the end, `dequeue()` takes from the front.
- **Stack:** `push()` adds at the end, `pop()` takes from the end.
- **Priority queue:** `enqueue_by_priority()` adds, `dequeue_by_priority()` takes the smallest. The array is then in priority order: only the first element is sure to be the smallest, the rest looks mixed up. Inside, this is a binary heap.
- **Sorted list:** `insert_sorted()` keeps a sorted array sorted.

Change a priority queue only with the methods that have `priority` in their name. `push()`, `dequeue()` or `array[3] = 5` break its order.

**Names for both ends:** every row does the same, so take the word you know.

| What you want | New names | Godot's names | C# |
|---|---|---|---|
| Add at the end | [add_back](#add_back), [enqueue](#enqueue), [push](#push) | `push_back`, `append` | `AddBack`, `Enqueue`, `Push`, `Add` |
| Add at the front | [add_front](#add_front) | [push_front](#push_front) | `AddFront` |
| Take from the front | [remove_front](#remove_front), [dequeue](#dequeue) | [pop_front](#pop_front) | `RemoveFront`, `Dequeue` |
| Take from the end | [remove_back](#remove_back), [pop](#pop) | `pop_back` | `RemoveBack`, `Pop` |
| Look at the front | [peek_front](#peek_front) | `front`, an error if the array is empty | `PeekFront` |
| Look at the end | [peek_back](#peek_back) | `back`, an error if the array is empty | `PeekBack` |

**Capacity:** `get_capacity()` also counts the free places at the front. A full waiting line can grow once by half, although places at the front are free. `reserve()` with 1.5 times the longest line avoids that.

It works the same on all platforms and on the web. As with every `Array`, two threads must not change it at the same time.

In C#, every call that changes a read-only array throws `InvalidOperationException`, as `Add()` does. `MakeReadOnly()` inside a compare function prints an error and does not throw. All other cases are the same as in GDScript.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [add_back](#add_back)(value: `Variant`) |
| 0.4.0 | `void` | [add_front](#add_front)(value: `Variant`) |
| 0.4.0 | `Variant` | [dequeue](#dequeue)() |
| 0.4.0 | `Variant` | [dequeue_by_priority](#dequeue_by_priority)() |
| 0.4.0 | `Variant` | [dequeue_by_priority_custom](#dequeue_by_priority_custom)(func: `Callable`) |
| 0.4.0 | `void` | [enqueue](#enqueue)(value: `Variant`) |
| 0.4.0 | `void` | [enqueue_by_priority](#enqueue_by_priority)(value: `Variant`) |
| 0.4.0 | `void` | [enqueue_by_priority_custom](#enqueue_by_priority_custom)(value: `Variant`, func: `Callable`) |
| 0.4.0 | `int` | [insert_sorted](#insert_sorted)(value: `Variant`) |
| 0.4.0 | `int` | [insert_sorted_custom](#insert_sorted_custom)(value: `Variant`, func: `Callable`) |
| 0.4.0 | `Variant` | [peek_back](#peek_back)() const |
| 0.4.0 | `Variant` | [peek_by_priority](#peek_by_priority)() const |
| 0.4.0 | `Variant` | [peek_front](#peek_front)() const |
| 0.4.0 | `Variant` | [pop](#pop)() |
| 0.4.0 | `Variant` | [pop_front](#pop_front)() |
| 0.4.0 | `void` | [push](#push)(value: `Variant`) |
| 0.4.0 | `void` | [push_front](#push_front)(value: `Variant`) |
| 0.4.0 | `Variant` | [remove_back](#remove_back)() |
| 0.4.0 | `Variant` | [remove_front](#remove_front)() |

## Method Descriptions

### add_back

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`void` **add_back**(value: `Variant`)

Adds `value` at the end. The same as `push_back()`, [enqueue](#enqueue) and [push](#push), with the name that fits [remove_back](#remove_back). On invalid input: an error and no change if the array is read-only or `value` has the wrong type for a typed array.

In C#: `AddBack(value)`, the same as `Add()`.

### add_front

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`void` **add_front**(value: `Variant`)

Adds `value` at the front. The same as [push_front](#push_front) and as fast, with the name that fits [remove_front](#remove_front). On invalid input: an error and no change if the array is read-only or `value` has the wrong type for a typed array.

In C#: `AddFront(value)`.

### dequeue

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`Variant` **dequeue**()

Removes the first element and returns it. The others are not moved, so a long line is as fast as a short one. The same as [pop_front](#pop_front) and [remove_front](#remove_front), with the name that fits [enqueue](#enqueue). Returns `null` without an error if the array is empty. On invalid input: a read-only array shows an error, stays as it is and returns `null`.

In C#: `Dequeue()`. `Array<T>` gives `default` if it is empty, for `int` that is 0, so check `Count` first.

### dequeue_by_priority

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`Variant` **dequeue_by_priority**()

Removes the smallest element and returns it. Returns `null` without an error if the array is empty. Needs at most about 2 x log2(size) comparisons: 34 with 100,000 elements. Equal elements come out in no fixed order.

On invalid input:

- Elements that cannot be compared, such as two objects: an error, they count as equal. The first element is still removed and returned, so a loop until the array is empty ends.
- The array is not in priority order: in the editor and in debug builds an error, as soon as an element comes out in the wrong order. Call `sort()` once before the first `dequeue_by_priority()`.
- A read-only array: an error, it stays as it is and returns `null`.

In C#: `DequeueByPriority()`.

### dequeue_by_priority_custom

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`Variant` **dequeue_by_priority_custom**(func: `Callable`)

As [dequeue_by_priority](#dequeue_by_priority), but `func` decides the order. It gets two elements and returns `true` if the first one comes out earlier, the same as with `sort_custom()`. Use the same function as in [enqueue_by_priority_custom](#enqueue_by_priority_custom).

On invalid input:

- `func` cannot be called or does not return a `bool`: an error. The first element is still removed and returned.
- `func` is checked at the start, so a function that cannot be called is an error even if there is nothing to compare. A wrong return type is found at the first comparison. A wrong name on a script object, such as `Callable(MyScript, "typo")`, also shows only at the first comparison.
- The array is not in the order of `func`: as with `dequeue_by_priority()`.
- A read-only array: an error, it stays as it is and returns `null`.
- `func` tries to change the array or to lock it with `make_read_only()`: an error from that call, the array is read-only until `dequeue_by_priority_custom()` ends.

In C#: `DequeueByPriorityCustom(func)`.

### enqueue

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`void` **enqueue**(value: `Variant`)

Adds `value` at the end of the line. The same as `push_back()`, [add_back](#add_back) and [push](#push), with the name that fits [dequeue](#dequeue). On invalid input: an error and no change if the array is read-only or `value` has the wrong type for a typed array.

In C#: `Enqueue(value)`.

### enqueue_by_priority

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`void` **enqueue_by_priority**(value: `Variant`)

Adds `value` to the priority queue, so that the smallest element stays in front and comes out first. Only the first element is sure to be the smallest, the rest looks mixed up. To show all in order, call `sort()`: the array stays a priority queue. Needs at most log2(size) comparisons: 17 with 100,000 elements. It compares with `<`, like `sort()`. For things without an order, put a number in front: `[time, unit]`.

An empty array is a priority queue, and so is a sorted one. Call `sort()` once before you use any other array as one.

On invalid input:

- `value` cannot be compared, for example an object without a number in front: an error that names `enqueue_by_priority_custom()`, no change. The first value of an empty array is compared with nothing and is always added.
- Whole and decimal numbers mixed in front, such as `[15, unit]` and `[12.5, unit]`: no error, but every whole number comes first, as with `sort()`. Use one kind of number.
- The array is read-only or `value` has the wrong type for a typed array: an error, no change.

In C#: `EnqueueByPriority(value)`.

### enqueue_by_priority_custom

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`void` **enqueue_by_priority_custom**(value: `Variant`, func: `Callable`)

As [enqueue_by_priority](#enqueue_by_priority), but `func` decides the order: it returns `true` if the first of its two elements comes out earlier. For the largest first: `func(a, b): return a > b`. Use `>` or `<`, not `>=`: equal elements must give `false`.

On invalid input:

- `func` cannot be called or does not return a `bool`: an error, no change.
- `func` is checked at the start, so a function that cannot be called is an error even in an empty array. A wrong return type is found at the first comparison. A wrong name on a script object, such as `Callable(MyScript, "typo")`, also shows only at the first comparison.
- The array is read-only or `value` has the wrong type for a typed array: an error, no change.
- `func` tries to change the array or to lock it with `make_read_only()`: an error from that call, the array is read-only until `enqueue_by_priority_custom()` ends.

In C#: `EnqueueByPriorityCustom(value, func)`.

### insert_sorted

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`int` **insert_sorted**(value: `Variant`)

Puts `value` at its place in a sorted array and returns that place. It goes behind equal values. Finds the place like `bsearch()`, so the array has to be sorted: on any other array the place is of no use, without an error.

On invalid input: an error, no change and `-1` if the array is read-only, if `value` has the wrong type for a typed array or if it cannot be compared.

In C#: `InsertSorted(value)`.

### insert_sorted_custom

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`int` **insert_sorted_custom**(value: `Variant`, func: `Callable`)

As [insert_sorted](#insert_sorted), but `func` decides the order, the same one as in `sort_custom()`. For the best score first: `func(a, b): return a > b`.

On invalid input: an error, no change and `-1` in the cases of `insert_sorted()` and if `func` cannot be called or does not return a `bool`. `func` is checked at the start, so a function that cannot be called is an error even in an empty array. A wrong return type is found at the first comparison. A wrong name on a script object, such as `Callable(MyScript, "typo")`, also shows only at the first comparison.

In C#: `InsertSortedCustom(value, func)`.

### peek_back

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`Variant` **peek_back**() const

Returns the last element and leaves it there: the one that [pop](#pop) takes next. Returns `null` without an error if the array is empty, `back()` shows an error then. It also works on a read-only array.

In C#: `PeekBack()`. `Array<T>` gives `default` if it is empty, for `int` that is 0, so check `Count` first.

### peek_by_priority

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`Variant` **peek_by_priority**() const

Returns the first element of the priority queue, which is the smallest, and leaves it there. Returns `null` without an error if the array is empty. It also works on a read-only array. On invalid input: an array that is not in priority order gives its first element, whatever that is.

In C#: `PeekByPriority()`. An empty `Array<T>` gives `default`.

### peek_front

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`Variant` **peek_front**() const

Returns the first element and leaves it there: the one that [dequeue](#dequeue) takes next. Returns `null` without an error if the array is empty, `front()` shows an error then. It also works on a read-only array.

In C#: `PeekFront()`. `Array<T>` gives `default` if it is empty, for `int` that is 0, so check `Count` first.

### pop

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`Variant` **pop**()

Removes the last element and returns it. The same as `pop_back()` and [remove_back](#remove_back), with the name that fits [push](#push). Returns `null` without an error if the array is empty. On invalid input: a read-only array shows an error, stays as it is and returns `null`.

In C#: `Pop()`. `Array<T>` gives `default` if it is empty, for `int` that is 0, so check `Count` first.

### pop_front

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`Variant` **pop_front**()

Godot's method, now fast: it no longer moves the other elements. `pop_at(0)`, `remove_at(0)` and in C# `RemoveAt(0)` are fast as well. Everything else stays: `null` without an error if the array is empty. On invalid input: a read-only array shows an error and returns `null`.

### push

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`void` **push**(value: `Variant`)

Adds `value` at the end, on top of the stack. The same as `push_back()`, [add_back](#add_back) and [enqueue](#enqueue), with the name that fits [pop](#pop). On invalid input: an error and no change if the array is read-only or `value` has the wrong type for a typed array.

In C#: `Push(value)`.

### push_front

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`void` **push_front**(value: `Variant`)

Godot's method, now fast: it uses the free places at the front, and makes room for many calls at once if there are none. `insert(0, value)` is fast as well. On invalid input: an error and no change if the array is read-only or `value` has the wrong type for a typed array.

### remove_back

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`Variant` **remove_back**()

Removes the last element and returns it, unlike `remove_at()`, which returns nothing. The same as `pop_back()` and [pop](#pop), with the name that fits [add_back](#add_back). Returns `null` without an error if the array is empty. On invalid input: a read-only array shows an error, stays as it is and returns `null`.

In C#: `RemoveBack()`. `Array<T>` gives `default` if it is empty, for `int` that is 0, so check `Count` first.

### remove_front

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

`Variant` **remove_front**()

Removes the first element and returns it, unlike `remove_at()`, which returns nothing. The same as [pop_front](#pop_front) and [dequeue](#dequeue) and as fast, with the name that fits [add_front](#add_front). Returns `null` without an error if the array is empty. On invalid input: a read-only array shows an error, stays as it is and returns `null`.

In C#: `RemoveFront()`. `Array<T>` gives `default` if it is empty, for `int` that is 0, so check `Count` first.

## Decisions

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)

### Why so many names for one end?

They do the same. Programmers look for the word of their language: `enqueue()` and `dequeue()` in C#, `push()` and `pop()` in JavaScript, "add" and "remove" in Java. The name also says what the array is: a waiting line or a stack.

```gdscript
line.enqueue("Orc")    # the same as push_back
line.dequeue()         # the same as pop_front
undo.push("walk")      # the same as push_back
undo.pop()             # the same as pop_back
```

### What do other languages call it?

| What you want | C# | Java | C++ | Python | JavaScript | Godot today |
|---|---|---|---|---|---|---|
| Add at the end | `Add`, `Enqueue`, `Push` (`Stack`), `AddLast` | `add`, `offer`, `addLast` | `push_back`, `push` | `append` | `push` | `push_back`, `append` |
| Add at the front | `AddFirst` | `addFirst`, `offerFirst`, `push` | `push_front` | `appendleft` | `unshift` | `push_front` |
| Take from the front | `Dequeue`, `RemoveFirst` | `poll`, `remove`, `removeFirst`, `pop` | `pop_front`, `pop` (`queue`) | `popleft` | `shift` | `pop_front` |
| Take from the end | `Pop` (`Stack`), `RemoveLast` | `pollLast`, `removeLast` | `pop_back`, `pop` (`stack`) | `pop` | `pop` | `pop_back` |
| Look at the front | `Peek` (`Queue`), `First` | `peek`, `peekFirst` | `front` | `[0]` | `[0]` | `front`, an error if empty |
| Look at the end | `Peek` (`Stack`), `Last` | `peekLast` | `back`, `top` | `[-1]` | `at(-1)` | `back`, an error if empty |
| Add by priority | `Enqueue` (`PriorityQueue`) | `add`, `offer` (`PriorityQueue`) | `push` (`priority_queue`), `push_heap` | `heappush` | none | none |
| Take the smallest | `Dequeue` (`PriorityQueue`) | `poll` (`PriorityQueue`) | `pop` (`priority_queue`), `pop_heap`: the largest | `heappop` | none | none |
| Look at the smallest | `Peek` (`PriorityQueue`) | `peek` (`PriorityQueue`) | `top`: the largest | `heap[0]` | none | none |

- **Both ends:** "add", "remove", "push", "pop", "enqueue" and "dequeue" are known everywhere. "Front" and "back" are the words of Godot and C++.
- **By priority:** C#, Java and C++ call it a priority queue. Only Python, Unreal and the algorithms of C++ say heap, the name of the technique inside.
- **`peek()` alone** is the first element in a queue and the last one in a stack. `Array` is both.
- **`push()` and `pop()` in Java's `Deque`** work at the front. In all the others, and in Java's `Stack`, they work at the end.

### Why is there no `peek()`?

In a waiting line it would be the first element, in a stack the last one. `peek_front()` and `peek_back()` say which one.

### Why "by priority" and not "heap"?

C#, Java and C++ call it a priority queue. A heap is only the technique inside, and the word also means a kind of memory. The smallest element comes first, as in C# and Java: the time 12 acts before the time 15.

### How do I get the largest first?

With a function, as in `sort_custom()`. There is no second set of methods.

```gdscript
var larger := func(a, b): return a > b
numbers.enqueue_by_priority_custom(7, larger)
numbers.dequeue_by_priority_custom(larger)
```

```csharp
var larger = Callable.From(func: (int a, int b) => a > b);
numbers.EnqueueByPriorityCustom(value: 7, func: larger);
numbers.DequeueByPriorityCustom(func: larger);
```

### How does an existing array become a priority queue?

Sort it once. A sorted array is in priority order, so there is no extra method for it.

```gdscript
var numbers := [5, 1, 3]
numbers.sort()
numbers.enqueue_by_priority(2)
print(numbers.dequeue_by_priority())  # 1
```

### What happens with units that have no order?

Adding fails with an error and changes nothing. Put a number in front or use your own function.

```gdscript
turns.enqueue_by_priority(goblin)        # error from the second unit on
turns.enqueue_by_priority([12, goblin])  # works
```

### Why does an empty array give `null` without an error?

`pop_front()` and `pop_back()` do that today. All taking methods follow one rule.

```gdscript
print([].dequeue())    # <null>
print([].peek_by_priority())  # <null>
```

### Where does an equal value go?

Behind the others. Whoever reached the score first stays in front.

```gdscript
print([100, 250, 250].insert_sorted(250))  # 3
```

### What do the errors say?

| Case | Text |
|---|---|
| Cannot compare, `enqueue_by_priority()` | `Cannot compare 'Object' with 'Object'. Put a number in front, such as [priority, value], or use enqueue_by_priority_custom(). Leaving the array untouched.` |
| Cannot compare, `insert_sorted()` | The same, with `insert_sorted_custom()`. |
| Cannot compare, `dequeue_by_priority()` | `Cannot compare 'Object' with 'Object'. Put a number in front, such as [priority, value], or use dequeue_by_priority_custom(). Treating them as equal.` |
| Wrong order | `The array is not in priority order. Call sort() once before the first dequeue_by_priority(), or sort_custom() with the same function.` |
| Own function gives no `bool`, with the name of the called method | `Error calling method from 'enqueue_by_priority_custom': Return type of callable must be boolean.` |
| Read-only | `Array is in read-only state.` |

## Example

**GDScript**
```gdscript
var line: Array[String] = []
line.enqueue("Goblin")
line.enqueue("Orc")
print(line.dequeue())        # Goblin

var turns: Array[Array] = []
turns.enqueue_by_priority([15, "Orc"])
turns.enqueue_by_priority([12, "Goblin"])
print(turns.dequeue_by_priority())      # [12, "Goblin"]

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
turns.EnqueueByPriority(value: new Godot.Collections.Array { 15, "Orc" });
turns.EnqueueByPriority(value: new Godot.Collections.Array { 12, "Goblin" });
GD.Print(turns.DequeueByPriority());   // [12, "Goblin"]

var scores = new Godot.Collections.Array<int> { 100, 250, 400 };
GD.Print(scores.InsertSorted(value: 300));  // 2
```

## Guides

- [Queues and heaps with Array](Array-Queues-And-Heaps)
