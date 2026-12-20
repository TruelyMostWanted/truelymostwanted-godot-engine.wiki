# CallableServer

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#598](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/598) [!765](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/765)

**Inherits:** Object

Engine singleton that maps names to callables. Names are `StringName` with `/` groups (`shop/buy`). Lower priority runs first, equal priorities keep the registration order.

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

- `register_callable()` adds a callable under a name and returns its id (above 0; 0 on error: empty name, null or duplicate callable).
- `call_named()` calls only the first live callable; `call_all_named()` calls all, in call order.
- Entries of freed objects are dropped on the next lookup. A lambda using `self` drops with its object; other lambdas never expire: unregister them by id. Registering the same callable twice under one name is an error (returns 0). `call_all_named()` runs on a snapshot.
- Callables run outside the lock. A callable may register or unregister. Calls from worker threads are allowed.
- Unknown name: a WARNING once per name; `call_named()` returns `null`, `call_all_named()` returns `[]`.
- Wrong argument count: an ERROR is printed and that result is `null`.

## Properties

None.

## Methods

| Version | Return type | Method |
|---|---|---|
| 0.3.0 | `int` | `register_callable(name: StringName, callable: Callable, priority: int = 0)` |
| 0.3.0 | `bool` | `unregister_callable(name: StringName, id_or_callable: Variant)` |
| 0.3.0 | `int` | `unregister_all(object: Object)` |
| 0.3.0 | `bool` | `has(name: StringName)` |
| 0.3.0 | `Array[Callable]` | `get_callables(name: StringName)` |
| 0.3.0 | `PackedStringArray` | `get_names()` |
| 0.3.0 | `Variant` | `call_named(name: StringName, arguments: Array = [])` |
| 0.3.0 | `Array` | `call_all_named(name: StringName, arguments: Array = [])` |

## Enumerations

None.

## Example

GDScript:

```gdscript
var id: int = CallableServer.register_callable(&"shop/buy", _buy, 10)
var first: Variant = CallableServer.call_named(&"shop/buy", [1001, 2])
CallableServer.unregister_callable(&"shop/buy", id)
```

C#:

```csharp
var id = CallableServer.RegisterCallable("shop/buy", Callable.From<int, int, int>(Buy), 10);
var first = CallableServer.CallNamed("shop/buy", new Godot.Collections.Array { 1001, 2 });
CallableServer.UnregisterCallable("shop/buy", id);
```

C++ (godot-cpp, GDExtension):

```cpp
int64_t id = CallableServer::get_singleton()->register_callable(SNAME("shop/buy"), callable_mp(this, &Shop::buy), 10);
Variant first = CallableServer::get_singleton()->call_named(SNAME("shop/buy"), Array::make(1001, 2));
CallableServer::get_singleton()->unregister_callable(SNAME("shop/buy"), id);
```

## Guides

- No guide yet.
