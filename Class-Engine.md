# Engine

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#265](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/265)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Provides access to engine properties.

> This page lists only what this engine adds to `Engine`. Everything else is described in the official [Engine](https://docs.godotengine.org/en/stable/classes/class_engine.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [get_version_info](#get_version_info)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

`get_version_info()` returns the Godot version the engine is based on. This engine adds its own version, **Truely v&lt;MAJOR.MINOR.PATCH&gt;** from `truely/version.txt`, as five more keys of the same `Dictionary`. All Godot keys stay as they are.

## Methods

| Version | Return | Signature |
|---|---|---|
| Godot | `Dictionary` | [get_version_info](#get_version_info)() *const* |

## Method Descriptions

### get_version_info

`Dictionary` **get_version_info**() *const*

Returns the current engine version information. Next to Godot's keys (`major`, `minor`, `patch`, `hex`, `status`, `build`, `hash`, `timestamp`, `string`), it contains the version of this engine:

| Key | Type | Meaning |
|---|---|---|
| `truely_major` | `int` | Truely major version. Raised for a new Godot major or minor base version and for breaking API changes. |
| `truely_minor` | `int` | Truely minor version. Raised for new features. |
| `truely_patch` | `int` | Truely patch version. Raised for fixes only. |
| `truely_hex` | `int` | Truely version with one byte per number, like `hex`: `0.1.0` is `0x000100`. |
| `truely_version` | `String` | Truely version, always with three numbers, e.g. `"0.1.0"`. |

Compare versions with `truely_hex`:

```gdscript
if Engine.get_version_info().truely_hex >= 0x000200:
	pass # Truely 0.2.0 or newer.
```

The values are compiled into the engine and are the same in the editor and in exported games on every platform.

## Example

**GDScript**
```gdscript
var info := Engine.get_version_info()
print("Truely v%s, Godot %d.%d %s" % [info.truely_version, info.major, info.minor, info.status])
```

**C#**
```csharp
Godot.Collections.Dictionary info = Engine.GetVersionInfo();
GD.Print($"Truely v{(string)info["truely_version"]}, Godot {(int)info["major"]}.{(int)info["minor"]} {(string)info["status"]}");
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

Dictionary info = Engine::get_singleton()->get_version_info();
UtilityFunctions::print("Truely v", info["truely_version"], ", Godot ", info["major"], ".", info["minor"], " ", info["status"]);
```

## Guides

- [Guide: Releases](Releases)
