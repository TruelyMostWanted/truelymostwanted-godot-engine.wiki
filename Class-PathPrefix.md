# PathPrefix

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The logic of one path prefix for [PathPrefixServer](Class-PathPrefixServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [_globalize](#_globalize)<br>
&emsp;4.2\. [_is_available](#_is_available)<br>
&emsp;4.3\. [_is_read_only](#_is_read_only)<br>
&emsp;4.4\. [_localize](#_localize)
<!-- /toc -->

## Description

Extend this class to define how a path prefix such as `mods://` is turned into a real path on the current platform, and back. Register an instance with `PathPrefixServer.register_prefix()`.

The methods can be called from any thread, for example from `ResourceLoader` threads. They must be thread-safe and must not touch the scene tree. `_globalize()` may return a path with another prefix (`user://...`); the server resolves it as well.

**GDScript**
```gdscript
class_name ModsPrefix
extends PathPrefix

func _globalize(path: String) -> String:
	return "user://mods/" + path.trim_prefix("mods://")

func _localize(global_path: String) -> String:
	var root := ProjectSettings.globalize_path("user://mods")
	return "mods://" + global_path.substr(root.length() + 1) if global_path.begins_with(root + "/") else ""
```

**C#**
```csharp
public partial class ModsPrefix : PathPrefix
{
    public override string _Globalize(string path)
    {
        return "user://mods/" + path.TrimPrefix("mods://");
    }

    public override string _Localize(string globalPath)
    {
        string root = ProjectSettings.GlobalizePath("user://mods");
        return globalPath.StartsWith(root + "/") ? "mods://" + globalPath.Substring(root.Length + 1) : "";
    }
}
```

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

## Tutorials

- [Guide: 03-feature-path-prefix-server](03-feature-path-prefix-server)

## Methods

| Return | Signature |
|---|---|
| `String` | [_globalize](#_globalize)(path: `String`) virtual const |
| `bool` | [_is_available](#_is_available)() virtual const |
| `bool` | [_is_read_only](#_is_read_only)() virtual const |
| `String` | [_localize](#_localize)(global_path: `String`) virtual const |

## Method Descriptions

### _globalize
`String` **_globalize**(path: `String`) virtual const

Returns the real path for `path`. `path` is the canonical prefixed path, for example `mods://a/b.txt`. Required.

### _is_available
`bool` **_is_available**() virtual const

Returns `false` if the prefix does not work on this platform or in this build. Optional, `true` by default.

### _is_read_only
`bool` **_is_read_only**() virtual const

Returns `true` if paths with this prefix cannot be written to. Optional, `false` by default.

### _localize
`String` **_localize**(global_path: `String`) virtual const

Returns the canonical prefixed path for the real path `global_path`, or an empty string if it does not belong to this prefix. Optional; without it `PathPrefixServer.localize()` does not map paths to this prefix.
