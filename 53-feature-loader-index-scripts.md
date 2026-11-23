# Indexing script, C#, GDExtension and binary loaders

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Which loaders are indexed](#which-loaders-are-indexed)<br>
5\. [Writing an indexed custom loader](#writing-an-indexed-custom-loader)<br>
6\. [Changing the extensions at runtime](#changing-the-extensions-at-runtime)<br>
7\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

[34-feature-loader-extension-index](34-feature-loader-extension-index) finds the engine's C++ loaders through an **index by extension**. Loaders written in GDScript, C# or a GDExtension, and the binary loader (`.res`, `.scn`, …), were still asked for every path, so 100 script loaders roughly doubled the cost of `ResourceLoader.exists()`.

This feature extends the index to them:

- A loader that implements `_get_recognized_extensions()` but **not** `_recognize_path()` is indexed. Its list is read once, when the loader is added.
- The binary loader is indexed. Its list comes from `ClassDB` and is read again automatically when new resource classes register their extensions (for example when a GDExtension is loaded).
- `get_resource_type()` and `get_resource_script_class()` use the index too: they only ask the loaders that may recognize the path.
- The new method `ResourceLoader.refresh_format_index()` reads all lists again, for loaders that change their extensions at runtime.

The choice of the loader stays exactly as before: loaders are asked in registration order (a loader added with `at_front = true` still wins), and each candidate still decides with its own `recognize_path()` and the type hint.

## References

- [Class-ResourceLoader](Class-ResourceLoader), [Class-ResourceFormatLoader](Class-ResourceFormatLoader)
- Issue: [#53](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/53), based on [#34](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/34) and the concept [#6](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/6)
- Checks: [`53-feature-loader-index-scripts/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/53-feature-loader-index-scripts) in godot-custom-build-project

## What is not covered

- The importer (`ResourceFormatImporter`) is still asked for every path: it recognizes a path by its `<path>.import` file.
- No index for savers.
- `get_resource_uid()` and `get_recognized_extensions_for_type()` still ask every loader.
- Lists of script loaders are never re-read implicitly. A loader that changes its list calls `refresh_format_index()`.

## Which loaders are indexed

| Loader | Indexed | Notes |
|---|---|---|
| Built-in C++ loaders with a fixed list (text, shaders, scripts, JSON, images, …) | ✔ | Since [#34](34-feature-loader-extension-index). |
| `ResourceFormatLoaderBinary` (`.res`, `.scn`, …) | ✔ | Re-read automatically when `ClassDB` registers a new resource extension. |
| Formats from `ResourceLoader.register_extension()` | ✔ | See [35-feature-simple-resource-format](35-feature-simple-resource-format). |
| GDScript, C# or GDExtension loader that implements only `_get_recognized_extensions()` | ✔ | List read when the loader is added and by `refresh_format_index()`. |
| GDScript, C# or GDExtension loader that implements `_recognize_path()` | ✘ | May accept any path, so it is asked for every path. |
| `ResourceFormatImporter` | ✘ | Recognizes paths by their `.import` file. |

## Writing an indexed custom loader

Implement `_get_recognized_extensions()` and leave `_recognize_path()` out. The default `_recognize_path()` compares the path with your list (case-insensitively) and checks the type hint with `_handles_type()`.

**GDScript**
```gdscript
class_name MyLoader
extends ResourceFormatLoader

func _get_recognized_extensions() -> PackedStringArray:
	return PackedStringArray(["mydata"])

func _handles_type(type: StringName) -> bool:
	return type == &"Resource"

func _get_resource_type(path: String) -> String:
	return "Resource" if path.get_extension().to_lower() == "mydata" else ""

func _load(path: String, original_path: String, use_sub_threads: bool, cache_mode: int) -> Variant:
	return Resource.new()
```

```gdscript
ResourceLoader.add_resource_format_loader(MyLoader.new())
```

**C#**
```csharp
[GlobalClass]
public partial class MyLoader : ResourceFormatLoader
{
    public override string[] _GetRecognizedExtensions() => ["mydata"];
    public override bool _HandlesType(StringName type) => type == "Resource";
    public override string _GetResourceType(string path) => path.GetExtension().ToLowerInvariant() == "mydata" ? "Resource" : "";
    public override Variant _Load(string path, string originalPath, bool useSubThreads, int cacheMode) => new Resource();
}
```

```csharp
ResourceLoader.AddResourceFormatLoader(new MyLoader());
```

**C++ (GDExtension)**
```cpp
// godot-cpp
class MyLoader : public ResourceFormatLoader {
	GDCLASS(MyLoader, ResourceFormatLoader);

protected:
	static void _bind_methods() {}

public:
	PackedStringArray _get_recognized_extensions() const override { return PackedStringArray({ "mydata" }); }
	bool _handles_type(const StringName &p_type) const override { return p_type == StringName("Resource"); }
	String _get_resource_type(const String &p_path) const override { return p_path.get_extension().to_lower() == "mydata" ? "Resource" : ""; }
	Variant _load(const String &p_path, const String &p_original_path, bool p_use_sub_threads, int32_t p_cache_mode) const override {
		return memnew(Resource);
	}
};
```

```cpp
ResourceLoader::get_singleton()->add_resource_format_loader(memnew(MyLoader));
```

`_get_resource_type()` and `_get_resource_script_class()` are only asked for paths whose extension the loader declares. Implement `_recognize_path()` only if the extension is not enough to decide (for example a loader for every file whose name ends with `_level.json`); such a loader is asked for every path.

## Changing the extensions at runtime

The list is read when the loader is added. If your loader returns a different list later, or its script changes, call `refresh_format_index()`. Until then, paths with a new extension do not reach the loader; paths with a removed extension are rejected by the default `_recognize_path()`, so there are no false matches. Removing and adding the loader again has the same effect.

**GDScript**
```gdscript
my_loader.extensions = PackedStringArray(["mydata", "mydata2"])
ResourceLoader.refresh_format_index()
print(ResourceLoader.exists("res://level.mydata2")) # Asks my_loader.
```

**C#**
```csharp
myLoader.Extensions = ["mydata", "mydata2"];
ResourceLoader.RefreshFormatIndex();
GD.Print(ResourceLoader.Exists("res://level.mydata2")); // Asks myLoader.
```

**C++ (GDExtension)**
```cpp
my_loader->extensions.push_back("mydata2");
ResourceLoader::get_singleton()->refresh_format_index();
```

`refresh_format_index()` calls `_get_recognized_extensions()` of every registered loader once and rebuilds the index. It is thread-safe and does not hold a lock while script code runs. Call it after a change, not per frame.

## Limitations

| Platform | Works | Notes |
|---|---|---|
| Windows | ✔ | |
| Linux | ✔ | |
| macOS | ✔ | |
| Android | ✔ | |
| iOS | ✔ | |
| Web | ✔ | Core code only; works in the single-threaded export. |

- Measurement (10,000 paths, editor build, desktop PC, µs per path): see the check `53-feature-loader-index-scripts` (prints the numbers for the built-in loaders, 100 indexed script loaders and 100 always-asked script loaders). Before this feature, 100 GDScript loaders raised `exists()` from about 47 to 103 µs and `get_resource_type()` from about 120 to 148 µs per path ([#34](34-feature-loader-extension-index)).
- Whether a loader implements `_recognize_path()` is decided when it is added (or by `refresh_format_index()`). A loader whose script is replaced afterwards keeps its old classification until then.
- `get_resource_type()` no longer reports a type for a binary resource file whose extension is not a registered resource extension (for example `data.res.bak`). `load()` and `exists()` never accepted such files.
- An extension with dots (`tar.gz`) is indexed under its last part (`gz`); the loader still checks the full suffix.
