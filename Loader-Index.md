# Loader index

To load a file, `ResourceLoader` has to find the `ResourceFormatLoader` that recognizes the path. Upstream asks every loader in turn. This engine keeps an **index by extension**: a lookup only asks the loaders registered for the path's extension, plus the few that must be asked for every path. The result is the same as before: registration order (`at_front = true` wins), each candidate decides with its own `recognize_path()` and the type hint, and a failing loader falls through to the next one.

There is nothing to call: `load()`, `exists()`, `load_threaded_request()`, `get_dependencies()`, `get_resource_type()` and `get_resource_script_class()` use the index automatically. Only `rebuild_extension_index()` is new.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Which loaders are indexed](#which-loaders-are-indexed)<br>
3\. [Changing the extensions at runtime](#changing-the-extensions-at-runtime)<br>
4\. [Reference](#reference)<br>
5\. [Platforms](#platforms)<br>
6\. [Runtime loaders and imported files](#runtime-loaders-and-imported-files)<br>
7\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

Implement `_get_recognized_extensions()` and leave `_recognize_path()` out. The default compares the path with your list (case-insensitively) and checks the type hint with `_handles_type()`.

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

Implement `_recognize_path()` only if the extension is not enough to decide; such a loader is asked for every path. Inside the engine (C++ module), override `recognizes_path_by_extension()` and return `false` if `recognize_path()` does more than compare extensions.

## Which loaders are indexed

| Loader | Indexed | Notes |
|---|---|---|
| Built-in C++ loaders with a fixed list (text, shaders, scripts, JSON, images, …) | ✔ | |
| `ResourceFormatLoaderBinary` (`.res`, `.scn`, …) | ✔ | Re-read automatically when `ClassDB` registers a new resource extension. |
| Formats from `ResourceLoader.register_extension_loader()` and `ResourceSaver.register_extension_saver()` | ✔ | See [Simple-Resource-Formats](Simple-Resource-Formats). |
| GDScript, C# or GDExtension loader that implements only `_get_recognized_extensions()` | ✔ | List read when the loader is added and by `rebuild_extension_index()`. |
| Script loader that implements `_recognize_path()` | ✘ | May accept any path, so it is asked for every path. |
| `ResourceFormatImporter` | ✘ | Recognizes paths by their `.import` file. |

## Changing the extensions at runtime

The list is read when the loader is added. If it changes later, call `rebuild_extension_index()` (it reads `_get_recognized_extensions()` of every loader once and rebuilds the index; thread-safe, no lock while script code runs; do not call it per frame). Until then, new extensions do not reach the loader; removed ones are rejected by the default `_recognize_path()`.

**GDScript**
```gdscript
my_loader.extensions = PackedStringArray(["mydata", "mydata2"])
ResourceLoader.rebuild_extension_index()
print(ResourceLoader.exists("res://level.mydata2")) # Asks my_loader.
```

**C#**
```csharp
myLoader.Extensions = ["mydata", "mydata2"];
ResourceLoader.RebuildExtensionIndex();
GD.Print(ResourceLoader.Exists("res://level.mydata2")); // Asks myLoader.
```

**C++ (GDExtension)**
```cpp
my_loader->extensions.push_back("mydata2");
ResourceLoader::get_singleton()->rebuild_extension_index();
```

## Reference

| Method | Purpose |
|---|---|
| `ResourceLoader.rebuild_extension_index()` | Re-read the extension lists of all loaders and rebuild the index. |

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS, Android, iOS | ✔ | |
| Web | ✔ | Core code only; works in the single-threaded export. |

## Runtime loaders and imported files

The runtime loaders for image, audio, video and scene files ([Image-Files](Image-Files), [Audio-Files](Audio-Files), [Video-Files](Video-Files), [Scene-Formats](Scene-Formats)) all follow one rule:

- They take files **without import**: `user://`, absolute paths, path prefixes, raw files in a PCK, and `res://` files without a `.import` file. They also take files whose `.import` uses import mode "Keep File" or "Skip File".
- Files that are **imported** (a `.import` file with an importer) stay with the importer and load as the imported resource.
- In the editor, `res://` files without a `.import` file are left to the editor's import system and are not loaded raw.

## Limitations

- No index for savers (they choose by resource instance). `get_resource_uid()` and `get_recognized_extensions_for_type()` still ask every loader.
- Whether a loader implements `_recognize_path()` is decided when it is added (or by `rebuild_extension_index()`).
- `get_resource_type()` no longer reports a type for a binary resource file with an unregistered extension (for example `data.res.bak`). `load()` and `exists()` never accepted such files.
- An extension with dots (`tar.gz`) is indexed under its last part (`gz`); the loader still checks the full suffix.
- Measured with 10,000 paths on a desktop PC (editor build, time to find the first matching loader):

  | Loaders | Paths | Asking every loader | Extension index |
  |---|---|---|---|
  | 19 built-in | recognized | 141 ms | 97 ms |
  | 19 built-in | unrecognized | 215 ms | 162 ms |
  | 19 built-in + 100 C++ loaders at the front | recognized | 344 ms | 91 ms |
  | 19 built-in + 100 C++ loaders at the front | unrecognized | 438 ms | 147 ms |

  100 GDScript loaders raised `exists()` from about 47 to 103 µs and `get_resource_type()` from about 120 to 148 µs per path before the script loaders were indexed.

Classes: [ResourceLoader](Class-ResourceLoader), [ResourceFormatLoader](Class-ResourceFormatLoader). See also [Resource-Format-Limits](Resource-Format-Limits).
Issue: #34, #53
