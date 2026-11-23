# Finding resource loaders by extension

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Which loaders are indexed](#which-loaders-are-indexed)<br>
5\. [Writing a fast custom loader](#writing-a-fast-custom-loader)<br>
6\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

To load a file, or to check that it exists, `ResourceLoader` has to find the `ResourceFormatLoader` that recognizes the path. Upstream Godot asks every registered loader in turn, so every extra loader makes every lookup a little slower.

This engine keeps an **index by extension** next to the list of loaders (the copy-on-write snapshot of [02-refactoring-resource-format-limits](02-refactoring-resource-format-limits)). A lookup only asks the loaders registered for the path's extension, plus the few loaders that must be asked for every path. The result is exactly the same as before:

- the loaders are still asked **in registration order** (a loader added with `at_front = true` still wins),
- each candidate still decides with its own `recognize_path()` and the type hint,
- if a loader fails to load, the next matching loader is tried, as before.

There is nothing to call: `load()`, `exists()`, `load_threaded_request()`, `get_dependencies()` and the other path-based methods use the index automatically.

## References

- [Class-ResourceLoader](Class-ResourceLoader), [Class-ResourceFormatLoader](Class-ResourceFormatLoader)
- Issue: [#34](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/34), concept [#6](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/6), follow-up [#53](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/53)
- Checks: [`34-feature-loader-extension-index/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/34-feature-loader-extension-index) in godot-custom-build-project

## What is not covered

- No new script API.
- No index for savers: savers choose by resource instance (`_recognize()`), not only by path.
- `get_resource_type()`, `get_resource_script_class()` and `get_resource_uid()` still ask every loader, because loaders may answer them for paths they do not recognize.
- Since [#53](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/53), loaders in scripts, C# and GDExtension that only override `_get_recognized_extensions()` and the binary loader are indexed too; see [53 Loader index for scripts](53-feature-loader-index-scripts).

## Which loaders are indexed

A loader is indexed when its `recognize_path()` only compares the path with the extensions from `get_recognized_extensions()` and that list never changes. These loaders are asked for every path:

| Loader | Why |
|---|---|
| `ResourceFormatImporter` | Recognizes a path by its `<path>.import` file, not by extension. |
| `ResourceFormatLoaderBinary` (`.res`, `.scn`, …) | Its extensions come from `ClassDB` and grow when classes register. |
| Loaders in GDScript, C# or GDExtension that implement `_get_recognized_extensions()` or `_recognize_path()` | The script may return a different answer on every call. |

All other built-in loaders (text scenes and resources, shaders, scripts, JSON, images, translations, compressed textures, …) are indexed.

## Writing a fast custom loader

A custom loader does not need any change. For the lowest cost per lookup, register custom formats in C++ (engine module): a C++ loader with a fixed list of extensions is indexed and is never asked for other extensions.

**GDScript**
```gdscript
# Works as before; asked for every path because the script implements _get_recognized_extensions().
class_name MyLoader
extends ResourceFormatLoader

func _get_recognized_extensions() -> PackedStringArray:
	return PackedStringArray(["mydata"])

func _handles_type(type: StringName) -> bool:
	return type == &"Resource"

func _load(path: String, original_path: String, use_sub_threads: bool, cache_mode: int) -> Variant:
	return Resource.new()
```

**C#**
```csharp
// Works as before; asked for every path because it implements _GetRecognizedExtensions().
[GlobalClass]
public partial class MyLoader : ResourceFormatLoader
{
    public override string[] _GetRecognizedExtensions() => new[] { "mydata" };
    public override bool _HandlesType(StringName type) => type == "Resource";
    public override Variant _Load(string path, string originalPath, bool useSubThreads, int cacheMode) => new Resource();
}
```

**C++ (GDExtension)**
```cpp
// godot-cpp: implements the virtual _get_recognized_extensions(), so it is asked for every path.
class MyLoader : public ResourceFormatLoader {
	GDCLASS(MyLoader, ResourceFormatLoader);

protected:
	static void _bind_methods() {}

public:
	PackedStringArray _get_recognized_extensions() const override { return PackedStringArray({ "mydata" }); }
	bool _handles_type(const StringName &p_type) const override { return p_type == StringName("Resource"); }
	Variant _load(const String &p_path, const String &p_original_path, bool p_use_sub_threads, int32_t p_cache_mode) const override {
		return memnew(Resource);
	}
};
```

Inside the engine (C++ module), override `recognizes_path_by_extension()` and return `false` if your loader's `recognize_path()` does more than compare extensions; the default is `true` for C++ loaders.

## Limitations

| Platform | Works | Notes |
|---|---|---|
| Windows | ✔ | |
| Linux | ✔ | |
| macOS | ✔ | |
| Android | ✔ | |
| iOS | ✔ | |
| Web | ✔ | Core code only; works in the single-threaded export. |

- Measured with 10,000 paths on a desktop PC (editor build, time to find the first matching loader):

  | Loaders | Paths | Asking every loader | Extension index |
  |---|---|---|---|
  | 19 built-in | recognized | 141 ms | 97 ms |
  | 19 built-in | unrecognized | 215 ms | 162 ms |
  | 19 built-in + 100 C++ loaders at the front | recognized | 344 ms | 91 ms |
  | 19 built-in + 100 C++ loaders at the front | unrecognized | 438 ms | 147 ms |

  The remaining ~10–16 µs per path are the always-asked binary loader and the importer's file check.
- 100 extra GDScript loaders were not indexed before [#53](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/53); now they are (measurements on the page [53 Loader index for scripts](53-feature-loader-index-scripts)).
- An extension with dots (`tar.gz`) is indexed under its last part (`gz`); the loader still checks the full suffix.
- The index is rebuilt whenever a loader is added or removed. Loads that are already running keep the list and index they started with.
