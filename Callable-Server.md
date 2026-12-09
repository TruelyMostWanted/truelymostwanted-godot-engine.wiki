# Callable Server

The Callable Server is a singleton (`CallableServer`) that maps names to callables. Code registers a callable under a name, and any other code calls the name without knowing who listens.

<!-- toc -->
**Contents**

1\. [Problem](#problem)<br>
2\. [Register, call, unregister](#register-call-unregister)<br>
3\. [Priorities](#priorities)<br>
4\. [Lifetime](#lifetime)<br>
5\. [NamedCall and NamedCalls in the Inspector](#namedcall-and-namedcalls-in-the-inspector)<br>
6\. [CallableButton without a script](#callablebutton-without-a-script)<br>
7\. [Connect NamedCalls.run to a signal](#connect-namedcallsrun-to-a-signal)<br>
8\. [Declared names setting](#declared-names-setting)<br>
9\. [Threads](#threads)<br>
10\. [Platforms](#platforms)<br>
11\. [Measurements](#measurements)
<!-- /toc -->

## Problem

- Systems talk through direct references: a shop must know the inventory, the sound and the UI.
- Signals need a node and a connection per listener.
- Designers want to wire actions in the Inspector without a script.

## Register, call, unregister

- Names are `StringName` with `/` groups, e.g. `shop/buy`.
- `register_callable()` returns an id above 0 (0 on error: empty name, null or duplicate callable).
- `call_named()` calls only the first live callable and returns its result.
- `call_all_named()` calls all callables and returns the results in call order.
- `unregister_callable()` takes the id or the same callable.

GDScript:

```gdscript
var id: int = CallableServer.register_callable(&"shop/buy", _buy, 10)
var first: Variant = CallableServer.call_named(&"shop/buy", [1001, 2])
var results: Array = CallableServer.call_all_named(&"shop/buy", [1001, 2])
CallableServer.unregister_callable(&"shop/buy", id)
```

C#:

```csharp
var id = CallableServer.RegisterCallable("shop/buy", Callable.From<int, int, int>(Buy), 10);
var first = CallableServer.CallNamed("shop/buy", new Godot.Collections.Array { 1001, 2 });
var results = CallableServer.CallAllNamed("shop/buy", new Godot.Collections.Array { 1001, 2 });
CallableServer.UnregisterCallable("shop/buy", id);
```

C++ (engine module):

```cpp
Callable cb = callable_mp(this, &Shop::buy);
int64_t id = CallableServer::get_singleton()->register_callable(SNAME("shop/buy"), cb, 10);
Variant first = CallableServer::get_singleton()->call_named(SNAME("shop/buy"), Array::make(1001, 2));
CallableServer::get_singleton()->unregister_callable(SNAME("shop/buy"), id);
```

C++ (GDExtension, godot-cpp): the same calls on `CallableServer::get_singleton()`.

## Priorities

- Lower priority runs first. The default is 0.
- Equal priorities keep the registration order.
- `call_named()` takes the first one, so the lowest priority wins.

## Lifetime

- Entries of a freed object are dropped on the next lookup. `has()` is false after the object was freed.
- `unregister_all(object)` removes every entry of one object and returns the count.
- A lambda that uses `self` reports its object and drops when the object is freed. A lambda without `self` or a static function never expires and `unregister_all(object)` does not remove it: keep the id and unregister it.
- The same callable twice under one name is an error (like `Object.connect`): `register_callable()` returns 0. Callables that differ only in their bound values (`bind()`) compare equal in Godot: register them as lambdas or under different names.
- `call_all_named()` runs on a snapshot: a callable unregistered during the call still runs once.
- Use `call_named()` for one listener and `call_all_named()` for all of them.

## NamedCall and NamedCalls in the Inspector

![NamedCall in the Inspector](images/Callable-Server/inspector-named-call.png)

- `NamedCall` holds `call_name`, `arguments`, `mode` (`CALL_ALL` or `CALL_FIRST`) and `append_source` (getter `is_appending_source()`).
- `NamedCalls` holds `calls`, an array of `NamedCall`.
- The Inspector suggests names from the project setting `application/callable_server/declared_call_names`.
- `run(source)` returns `OK`, `ERR_UNAVAILABLE` (unknown name) or `ERR_INVALID_PARAMETER` (empty name or call error).
- `NamedCalls.run()` runs all calls and returns the first error.

GDScript:

```gdscript
var calls: NamedCalls = load("res://resources/buy_calls.tres")
calls.run()
```

C#:

```csharp
var calls = ResourceLoader.Load<NamedCalls>("res://resources/buy_calls.tres");
calls.Run(null);
```

## CallableButton without a script

- `CallableButton` is a `Button` with `calls`. A press at runtime runs `calls.run(self)`.
- In the editor nothing runs.
- The configuration warnings tell about no calls, a call without a name and a name that is not declared.

![Configuration warning on a CallableButton](images/Callable-Server/configuration-warning.png)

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

## Connect NamedCalls.run to a signal

- Connect `run` directly to a signal without arguments. For a signal with arguments, drop them with `unbind()`: `line_edit.text_submitted.connect(calls.run.unbind(1))`.

GDScript:

```gdscript
$Timer.timeout.connect(calls.run)
```

C#:

```csharp
GetNode<Timer>("Timer").Timeout += () => calls.Run(null);
```

## Declared names setting

- `application/callable_server/declared_call_names` (PackedStringArray, Project Settings: Application > Callable Server > Declared Call Names) lists the call names of the project, for example `shop/buy`. A call name is the text you pass to `call_named()` or set in `NamedCall.call_name`.
- The list is optional and only helps the editor: calls work the same without it.
- Projects of earlier builds: the old key `application/callable_server/names` moves into `declared_call_names` when the project loads, and the old key is removed.
- The Inspector suggests them, and a name outside the list gives a configuration warning.
- Empty means no suggestions and no warning.

## Threads

- Calls from worker threads are allowed. The target callable must be thread-safe.
- Callables run outside the server lock, so a callable may register or unregister.
- The server has no `await`.

## Platforms

- Windows, Linux, macOS, Android, iOS and Web.
- No threads and no file access are needed.

## Measurements

Machine: Ryzen 9 9900X, Windows 11, editor build: Mono (`godot.windows.editor.x86_64.mono.console.exe`), headless; other agent builds ran in parallel, so the ratio is noisy.
Script: `callable-server/scripts/gd/Measure.gd` (100000 calls each).

| Case | Expected | Measured |
|---|---|---|
| call_named vs callv, 100k calls (`bench/add`, args [1, 2]) | <= 1.3x callv | 1.12x (38.0 vs 33.8 ms), 1.10x (35.8 vs 32.7 ms), 1.08x (33.7 vs 31.1 ms) in 3 runs; call_named copies only the first live callable, no result Array |
| call_all_named with 3 callables vs callv, 100k calls | <= 3.5x callv | not measured |
| register + unregister, 10k times | < 20 ms | not measured |
