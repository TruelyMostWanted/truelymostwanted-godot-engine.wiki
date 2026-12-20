# PathPrefix

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#3](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The logic of one path prefix for [PathPrefixServer](Class-PathPrefixServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [_globalize](#_globalize)<br>
&emsp;3.2\. [_is_available](#_is_available)<br>
&emsp;3.3\. [_is_read_only](#_is_read_only)<br>
&emsp;3.4\. [_localize](#_localize)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

Extend this class to define how a path prefix such as `mods://` is turned into a real path on the current platform, and back. Register an instance with [`PathPrefixServer.register_prefix()`](Class-PathPrefixServer#register_prefix).

The methods can be called from any thread, for example from [ResourceLoader](Class-ResourceLoader) threads. They must be thread-safe and must not touch the scene tree.


**C++ (GDExtension)**
```cpp
class ModsPrefix : public PathPrefix {
	GDCLASS(ModsPrefix, PathPrefix);

protected:
	static void _bind_methods() {}

public:
	String _globalize(const String &p_path) const override {
		return "user://mods/" + p_path.trim_prefix("mods://");
	}
};
```

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `String` | [_globalize](#_globalize)(path: `String`) virtual const |
| 0.1.0 | `bool` | [_is_available](#_is_available)() virtual const |
| 0.1.0 | `bool` | [_is_read_only](#_is_read_only)() virtual const |
| 0.1.0 | `String` | [_localize](#_localize)(global_path: `String`) virtual const |

## Method Descriptions

### _globalize
`String` **_globalize**(path: `String`) virtual const

Returns the real path for `path`. `path` is the canonical prefixed path, for example `mods://a/b.txt`. Required.

### _is_available
`bool` **_is_available**() virtual const

Returns `false` if the prefix does not work on this platform or in this build. Optional, `true` by default.

### _is_read_only
`bool` **_is_read_only**() virtual const

Returns `true` if paths with this prefix cannot be written to. Optional, `false` by default. `FileAccess.open()` in a write mode and the [DirAccess](Class-DirAccess) `*_absolute` methods that change files refuse such paths with `ERR_FILE_NO_PERMISSION`.

### _localize
`String` **_localize**(global_path: `String`) virtual const

Returns the canonical prefixed path for the real path `global_path`, or an empty string if it does not belong to this prefix. Optional; without it [`PathPrefixServer.localize()`](Class-PathPrefixServer#localize) does not map paths to this prefix.

## Example

**GDScript**
```gdscript
class_name ModsPrefix
extends PathPrefix

func _globalize(path: String) -> String:
	return OS.get_executable_path().get_base_dir().path_join("mods").path_join(path.trim_prefix("mods://"))
```

**C#**
```csharp
using Godot;

public partial class ModsPrefix : PathPrefix
{
    public override string _Globalize(string path)
    {
        return OS.GetExecutablePath().GetBaseDir().PathJoin("mods").PathJoin(path.TrimPrefix("mods://"));
    }
}
```

## Guides

- [Guide: Path-Prefixes](Path-Prefixes)
