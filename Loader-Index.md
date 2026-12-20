# Loader index

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#34](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/34) [#53](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/53) [!54](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/54) [!81](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/81)

To load a file, `ResourceLoader` has to find the loader that recognizes the path. Upstream Godot asks every loader in turn; this engine looks the extension up in an index and asks only the loaders registered for it. Loading gets faster as more loaders are registered, and nothing changes for your code.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Write a loader that the index finds](#write-a-loader-that-the-index-finds)<br>
3\. [Change the extensions of a loader at runtime](#change-the-extensions-of-a-loader-at-runtime)<br>
4\. [Load runtime files next to imported ones](#load-runtime-files-next-to-imported-ones)<br>
5\. [Further](#further)<br>
&emsp;5.1\. [Platforms](#platforms)<br>
&emsp;5.2\. [Limitations](#limitations)<br>
&emsp;5.3\. [Related](#related)
<!-- /toc -->

## How it works

When a loader is added, its recognized extensions go into the index. A lookup asks the loaders of the path's extension plus the few loaders that must see every path (a script loader with its own `_recognize_path()`, and the importer, which decides by the `.import` file). The order and the result are the same as before: `at_front = true` still wins, each loader still decides with `recognize_path()` and the type hint, and a failing loader still falls through to the next. `load()`, `exists()`, `load_threaded_request()`, `get_dependencies()` and `get_resource_type()` use the index by themselves.

Full API: [ResourceLoader](Class-ResourceLoader), [ResourceFormatLoader](Class-ResourceFormatLoader).

## Write a loader that the index finds

Implement `_get_recognized_extensions()` and leave `_recognize_path()` out. The built-in `_recognize_path()` compares the extension (case-insensitively) and checks the type hint with `_handles_type()`.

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

Implement `_recognize_path()` only when the extension is not enough to decide; such a loader is asked for every path. Formats registered with [Simple Resource Formats](Simple-Resource-Formats) and all built-in loaders with a fixed extension list are indexed.

## Change the extensions of a loader at runtime

The list is read when the loader is added. If your own loader (here with an `extensions` list it keeps itself) returns other extensions later, rebuild the index once (not every frame).

**GDScript**
```gdscript
my_loader.extensions = PackedStringArray(["mydata", "mydata2"])
ResourceLoader.rebuild_extension_index()
print(ResourceLoader.exists("res://level.mydata2"))
```

**C#**
```csharp
myLoader.Extensions = ["mydata", "mydata2"];
ResourceLoader.RebuildExtensionIndex();
GD.Print(ResourceLoader.Exists("res://level.mydata2"));
```

**C++ (GDExtension)**
```cpp
my_loader->extensions.push_back("mydata2");
ResourceLoader::get_singleton()->rebuild_extension_index();
```

![Editor Output panel: exists for level.mydata true and level.mydata2 false before the rebuild, both true after rebuild_extension_index()](images/Loader-Index/rebuild-extension-index.png)

## Load runtime files next to imported ones

The runtime loaders for [images](Image-Files), [audio](Audio-Files), [video](Video-Files), [scenes](Scene-Formats) and [fonts](Font-Files) follow one rule, so a mod folder and the project's own files never get in each other's way:

- Files **without an import** load raw: `user://`, absolute paths, path prefixes, raw files in a PCK, and `res://` files without a `.import` file.
- Files with the import mode **Keep File (exported as is)**, **CSV Dataset** (the default for data `.csv` files) or **Skip File** load raw as well. Keep File is the way to ship a raw file in `res://` with an export.
- Files that the editor **imports** stay with their importer and load as the imported resource, as before.

In the editor, a `res://` file without a `.import` file is left to the editor's import system.

## Further

### Platforms

All platforms; core code only. Works in the single-threaded Web export.

### Limitations

- Savers have no index; they are chosen by the resource, not by the extension.
- An extension with dots (`tar.gz`) is indexed under its last part (`gz`); the loader still checks the full suffix.
- A binary resource with an unregistered extension (`data.res.bak`) no longer reports a type in `get_resource_type()`; `load()` never accepted it.
- Measured on a desktop PC with 10,000 paths and 100 extra C++ loaders at the front: 344 ms without the index, 91 ms with it.

### Related

- [ResourceLoader](Class-ResourceLoader), [ResourceFormatLoader](Class-ResourceFormatLoader), [Load Results](Load-Results), [Simple Resource Formats](Simple-Resource-Formats).
- Test project: [`loader-index`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/loader-index)

Issues: #34, #53
