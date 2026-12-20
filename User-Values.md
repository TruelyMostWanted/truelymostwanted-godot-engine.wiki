# User values

> [!IMPORTANT]
> **VERSION:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#759](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/759) [!776](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/776)

Keep small values of a game between runs: "tutorial seen", the last save slot, a high score, the last chosen character. `UserValuesServer` stores them in one small file in `user://` and saves on its own, like Unity's PlayerPrefs.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Store and read a value](#store-and-read-a-value)<br>
3\. [Values of every type](#values-of-every-type)<br>
4\. [React to changes](#react-to-changes)<br>
5\. [All values as a resource](#all-values-as-a-resource)<br>
6\. [Save now](#save-now)<br>
7\. [Remove values](#remove-values)<br>
8\. [Refused values](#refused-values)<br>
9\. [Size limit and encryption](#size-limit-and-encryption)<br>
10\. [Debugger view](#debugger-view)<br>
11\. [Further](#further)<br>
&emsp;11.1\. [Reference](#reference)<br>
&emsp;11.2\. [Platforms](#platforms)<br>
&emsp;11.3\. [Measurements](#measurements)
<!-- /toc -->

## How it works

- `UserValuesServer` is an engine singleton. It holds the values by key (`String`) and saves them in `user://user_values.bin`.
- Options the player sees belong in a settings server ([Settings Servers](Settings-Servers)), large game states in save files.
- The values load on the first call, or at the start of a running game, before the autoloads.
- A change marks the file dirty. The server saves at the end of that frame, at most once per second, and when the game quits.
- The file is written whole to `user_values.bin.tmp`, which then replaces the old file. A failed write leaves the old file.
- A file that fails to load (wrong `encryption_key`, damaged or cut off, holds objects, over `max_size_kb`) is never overwritten: an error names it, it is renamed to `user_values.bin.bad` (an older one is replaced) and the values start empty.
- Call it from the main thread.

## Store and read a value

`get_value()` returns the default when the key has no value.

**GDScript**
```gdscript
if not UserValuesServer.get_value("tutorial_seen", false):
	UserValuesServer.set_value("tutorial_seen", true)
print("Tutorial seen: ", UserValuesServer.get_value("tutorial_seen"))
```

**C#**
```csharp
if (!UserValuesServer.GetValue("tutorial_seen", false).AsBool())
{
	UserValuesServer.SetValue("tutorial_seen", true);
}
GD.Print("Tutorial seen: ", UserValuesServer.GetValue("tutorial_seen"));
```

**C++ (GDExtension)**
```cpp
UserValuesServer *user_values = UserValuesServer::get_singleton();
if (!bool(user_values->get_value("tutorial_seen", false))) {
	user_values->set_value("tutorial_seen", true);
}
UtilityFunctions::print("Tutorial seen: ", user_values->get_value("tutorial_seen"));
```

## Values of every type

A value can be every `Variant` type without objects: `bool`, `int`, `float`, `String`, `StringName`, vectors, `Color`, arrays, dictionaries and packed arrays. The type stays the same after a restart.

**GDScript**
```gdscript
UserValuesServer.set_value("high_score", 1200)
UserValuesServer.set_value("last_character", &"knight")
UserValuesServer.set_value("unlocked_levels", [1, 2, 3])
print("Keys: ", UserValuesServer.get_keys())
```

**C#**
```csharp
UserValuesServer.SetValue("high_score", 1200);
UserValuesServer.SetValue("last_character", new StringName("knight"));
UserValuesServer.SetValue("unlocked_levels", new Godot.Collections.Array { 1, 2, 3 });
GD.Print("Keys: ", string.Join(", ", UserValuesServer.GetKeys()));
```

**C++ (GDExtension)**
```cpp
user_values->set_value("high_score", 1200);
user_values->set_value("last_character", StringName("knight"));
user_values->set_value("unlocked_levels", Array::make(1, 2, 3));
UtilityFunctions::print("Keys: ", user_values->get_keys());
```

Arrays and dictionaries are stored and returned as copies. A typed and an untyped array with the same content are different values. Changing a returned array does not change the stored value: set it again with `set_value()`.

## React to changes

`value_changed(key, value)` is emitted for every change. Setting an equal value (same type and content) emits nothing. After `erase()` and `clear()` the value is `null`.

**GDScript**
```gdscript
UserValuesServer.value_changed.connect(func(key: String, value: Variant) -> void: print(key, " changed to ", value))
UserValuesServer.set_value("last_slot", 2)
```

**C#**
```csharp
UserValuesServer.ValueChanged += (key, value) => GD.Print(key, " changed to ", value);
UserValuesServer.SetValue("last_slot", 2);
```

**C++ (GDExtension)**
```cpp
user_values->connect("value_changed", callable_mp(this, &MyNode::_on_value_changed));
user_values->set_value("last_slot", 2);
```

## All values as a resource

`get_values()` returns a copy of all values as a `UserValues` resource with the property `values` (`Dictionary[String, Variant]`). Changing the copy does not change the stored values.

**GDScript**
```gdscript
var all_values: UserValues = UserValuesServer.get_values()
print("All values: ", all_values.values)
```

**C#**
```csharp
UserValues allValues = UserValuesServer.GetValues();
GD.Print("All values: ", allValues.Values);
```

**C++ (GDExtension)**
```cpp
Ref<UserValues> all_values = user_values->get_values();
UtilityFunctions::print("All values: ", all_values->get_values());
```

## Save now

The server saves on its own at the end of a frame with changes (at most once per second) and on quit. `save()` writes the file at once, for example before a risky step. It returns `ERR_FILE_CANT_WRITE` if the file cannot be written; the old file then stays.

**GDScript**
```gdscript
var result: Error = UserValuesServer.save()
print("Saved: ", result == OK)
```

**C#**
```csharp
Error result = UserValuesServer.Save();
GD.Print("Saved: ", result == Error.Ok);
```

**C++ (GDExtension)**
```cpp
Error result = user_values->save();
UtilityFunctions::print("Saved: ", result == OK);
```

## Remove values

**GDScript**
```gdscript
UserValuesServer.erase("last_slot")
print("Has last_slot: ", UserValuesServer.has_value("last_slot"))
UserValuesServer.clear()
print("Keys after clear: ", UserValuesServer.get_keys())
```

**C#**
```csharp
UserValuesServer.Erase("last_slot");
GD.Print("Has last_slot: ", UserValuesServer.HasValue("last_slot"));
UserValuesServer.Clear();
GD.Print("Keys after clear: ", UserValuesServer.GetKeys().Length);
```

**C++ (GDExtension)**
```cpp
user_values->erase("last_slot");
UtilityFunctions::print("Has last_slot: ", user_values->has_value("last_slot"));
user_values->clear();
UtilityFunctions::print("Keys after clear: ", user_values->get_keys());
```

## Refused values

`set_value()` refuses a value that is or holds an `Object` (also a `Resource` or a `Node`), an `RID`, a `Callable` or a `Signal`, also inside arrays and dictionaries. It prints an error, returns `ERR_INVALID_PARAMETER` and changes nothing. An empty key is refused the same way.

The file is read without objects (`allow_objects = false`), so a changed file cannot load code. A file that holds an object does not load at all; it is renamed to `user_values.bin.bad`.

Store the path or the id of a resource instead of the resource.

## Size limit and encryption

| Project setting | Default | Description |
|---|---|---|
| `application/user_values/max_size_kb` | `2048` | Largest size of all values together in KB (1 KB = 1024 bytes), measured as their encoded size. A `set_value()` that would grow the values over it fails with `ERR_OUT_OF_MEMORY` and changes nothing. A smaller value always fits. A file over it does not load and is renamed to `user_values.bin.bad`. |
| `application/user_values/encryption_key` | `""` | If set, the file is encrypted with this key (`FileAccessEncrypted`). |

![Project Settings, Application > User Values](images/User-Values/ps-application-user-values.png)

The encryption protects the values against simple editing, not against cheating: the key is part of the exported game. A file written with another key, or without a key, does not load: an error names it, it is renamed to `user_values.bin.bad` and the values start empty. The next save writes a fresh file with the current key; the old values stay in the `.bad` file.

## Debugger view

While a game runs from the editor, the debugger has a **User Values** tab. It shows key, type and value of every value, read-only. The game sends the values at its start and after changes, at most twice per second.

![Debugger, User Values tab while a scene runs: player/name "Anna", player/level 7, ui/volume 0.8](images/User-Values/debugger-user-values.png)

## Further

### Reference

- Class pages: [UserValuesServer](Class-UserValuesServer), [UserValues](Class-UserValues).
- Issue [#759](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/759).
- Engine files: `servers/user_values/user_values_server.cpp`, `servers/user_values/user_values.cpp`, `editor/debugger/user_values_debugger_plugin.cpp`, hooks in `main/main.cpp`. Unit test `tests/servers/test_user_values_server.cpp`. Test project: `unit-test-projects/user-values`, `minimal-test-projects/user-values`.

### Platforms

- All platforms: one small file in `user://`, no threads.
- Web: `user://` is stored in the browser (IndexedDB), synced after each write. A change in the same frame in which the tab is closed can be lost.

### Measurements

baseline first: no measurement yet. The values are small and saved at most once per frame with changes.
