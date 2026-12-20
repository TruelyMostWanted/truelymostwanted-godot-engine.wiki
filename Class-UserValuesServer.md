# UserValuesServer

> [!IMPORTANT]
> **CREATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#759](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/759) [!776](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/776)

Inherits: Object

Engine singleton that keeps small values of a game between runs, like "tutorial seen" or the last save slot. See [User Values](User-Values) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
4\. [Project settings](#project-settings)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

- Holds the values by key (`String`). A value can be every `Variant` type without objects.
- Refuses objects and resources, `RID`, `Callable` and `Signal`, also inside arrays and dictionaries. The file is read without objects, so a changed file cannot load code.
- Saves one binary file, `user://user_values.bin`. It is written whole to `user_values.bin.tmp`, which then replaces the old file; a failed write leaves the old file.
- A file that fails to load (wrong key, damaged or cut off, holds objects, over `max_size_kb`) is renamed to `user_values.bin.bad` (an older one is replaced) with an error, and the values start empty. It is never overwritten.
- Saves at the end of a frame with changes, at most once per second, and on quit. `save()` saves at once.
- Loads the values on the first call, or at the start of a running game, before the autoloads.
- While a game runs from the editor, the debugger shows the values in the **User Values** tab (read-only).
- Main thread only.

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.1 | `Error` | `set_value(key: String, value: Variant)` |
| 0.3.1 | `Variant` | `get_value(key: String, default: Variant = null)` |
| 0.3.1 | `bool` | `has_value(key: String)` |
| 0.3.1 | `void` | `erase(key: String)` |
| 0.3.1 | `PackedStringArray` | `get_keys()` |
| 0.3.1 | `void` | `clear()` |
| 0.3.1 | `Error` | `save()` |
| 0.3.1 | `UserValues` | `get_values()` |

- `set_value`: stores `value` under `key` and emits `value_changed`. A value equal to the stored one (same type and content) changes nothing and emits nothing. Returns `ERR_INVALID_PARAMETER` for an empty key or a value that is or holds an `Object`, `RID`, `Callable` or `Signal`, and `ERR_OUT_OF_MEMORY` if the values would grow over `application/user_values/max_size_kb`. On an error nothing changes.
- `get_value`: returns the value of `key`, or `default`. Arrays and dictionaries are copies.
- `has_value`: `true` if a value is stored for `key`.
- `erase`: removes the value of `key`. Emits `value_changed` with `null` if there was one.
- `get_keys`: returns the keys in the order they were first set.
- `clear`: removes all values. Emits `value_changed` with `null` for every removed key.
- `save`: writes the file now. Returns `ERR_FILE_CANT_WRITE` if it could not be written; the old file stays.
- `get_values`: returns a copy of all values as a [UserValues](Class-UserValues) resource. Changing it does not change the stored values.

## Signals

- `value_changed(key: String, value: Variant)`: the value of `key` was set, erased or cleared. `value` is the new value, or `null` after `erase()` and `clear()`.

## Project settings

| Setting | Default | Description |
|---|---|---|
| `application/user_values/max_size_kb` | `2048` | Largest encoded size of all values in KB (1 KB = 1024 bytes). A growing `set_value()` over it fails and changes nothing. |
| `application/user_values/encryption_key` | `""` | Encrypts the file with `FileAccessEncrypted`. Against simple editing, not against cheating. A file with another key does not load and is renamed to `user_values.bin.bad`. |

## Example

**GDScript**
```gdscript
if not UserValuesServer.get_value("tutorial_seen", false):
	UserValuesServer.set_value("tutorial_seen", true)
UserValuesServer.value_changed.connect(_on_value_changed)
```

**C#**
```csharp
if (!UserValuesServer.GetValue("tutorial_seen", false).AsBool())
{
	UserValuesServer.SetValue("tutorial_seen", true);
}
UserValuesServer.ValueChanged += OnValueChanged;
```

**C++ (GDExtension)**
```cpp
UserValuesServer *user_values = UserValuesServer::get_singleton();
if (!bool(user_values->get_value("tutorial_seen", false))) {
	user_values->set_value("tutorial_seen", true);
}
user_values->connect("value_changed", callable_mp(this, &MyNode::_on_value_changed));
```

## Guides
- [User values](User-Values)
