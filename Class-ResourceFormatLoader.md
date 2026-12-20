# ResourceFormatLoader

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#34](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/34) [#53](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/53) [#70](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/70)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Loads a specific resource type from a file.

> This page lists only what this engine changes in `ResourceFormatLoader`. Everything else is described in the official [ResourceFormatLoader](https://docs.godotengine.org/en/stable/classes/class_resourceformatloader.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum CacheMode](#enum-cachemode)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [_get_recognized_extensions](#_get_recognized_extensions)<br>
&emsp;4.2\. [_get_resource_script_class](#_get_resource_script_class)<br>
&emsp;4.3\. [_get_resource_type](#_get_resource_type)<br>
&emsp;4.4\. [_load](#_load)<br>
&emsp;4.5\. [_recognize_path](#_recognize_path)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

`ResourceLoader` finds loaders through an index by extension (see [Loader-Index](Loader-Index)). A loader is only asked for paths with one of the extensions from `_get_recognized_extensions()`. This includes loaders in GDScript, C# and GDExtension (see [Loader-Index](Loader-Index)): their list is read when they are added, and `ResourceLoader.rebuild_extension_index()` reads it again. A loader that implements `_recognize_path()` is asked for every path, as in upstream Godot. There are no limits on the number of loaders (see [Resource-Format-Limits](Resource-Format-Limits)).

## Methods

| Version | Return | Signature |
|---|---|---|
| Godot | `PackedStringArray` | [_get_recognized_extensions](#_get_recognized_extensions)() *virtual const (changed: read once, indexed)* |
| Godot | `String` | [_get_resource_script_class](#_get_resource_script_class)(path: `String`) *virtual const (changed: only for recognized extensions)* |
| Godot | `String` | [_get_resource_type](#_get_resource_type)(path: `String`) *virtual const (changed: only for recognized extensions)* |
| Godot | `Variant` | [_load](#_load)(path: `String`, original_path: `String`, use_sub_threads: `bool`, cache_mode: `int`) *virtual required const (changed: note on the return type and messages)* |
| Godot | `bool` | [_recognize_path](#_recognize_path)(path: `String`, type: `StringName`) *virtual const (changed: note on lookups)* |

## Enumerations

### enum CacheMode

| Version | Constant | Value | Description |
|---|---|---|---|
| Godot | `CACHE_MODE_IGNORE` | 0 | Neither the main resource (the one requested to be loaded) nor any of its subresources are retrieved from cache nor stored into it. Dependencies (external resources) are loaded with `CACHE_MODE_REUSE`. The returned resource reports the loaded path in `Resource.resource_path` (set with `Resource.set_path_cache()`), but it is not stored in the cache: a resource already cached for the same path stays cached, and the next load with `CACHE_MODE_REUSE` returns that one. |
| Godot | `CACHE_MODE_REUSE` | 1 | The main resource (the one requested to be loaded), its subresources, and its dependencies (external resources) are retrieved from cache if present, instead of loaded. Those not cached are loaded and then stored into the cache. The same rules are propagated recursively down the tree of dependencies (external resources). A newly loaded main resource gets `Resource.resource_path` set to the loaded path and is stored in the cache. |
| Godot | `CACHE_MODE_REPLACE` | 2 | Like `CACHE_MODE_REUSE`, but the cache is checked for the main resource (the one requested to be loaded) as well as for each of its subresources. Those already in the cache, as long as the loaded and cached types match, have their data refreshed from storage into the already existing instances. Otherwise, they are recreated as completely new objects. If the main resource is already cached, the cached instance is updated in place (its stored properties are copied from the loaded file) and returned: it keeps its `Resource.resource_path`, and every reference to it sees the new data. If it is not cached yet, the new resource gets the path and is cached like with `CACHE_MODE_REUSE`. |

## Method Descriptions

### _get_recognized_extensions

`PackedStringArray` **_get_recognized_extensions**() *virtual const*

Gets the list of extensions for files this loader is able to read.

**Note:** `ResourceLoader` finds loaders through an index by extension. The list returned by this method is read once, when the loader is added with `ResourceLoader.add_resource_format_loader()`. If the list changes later, call `ResourceLoader.rebuild_extension_index()` (or remove and add the loader again); until then, paths with a new extension do not reach this loader. Extensions are matched case-insensitively, and an extension with dots like `"tar.gz"` is indexed by its last part.

**GDScript**
```gdscript
func _get_recognized_extensions() -> PackedStringArray:
	return PackedStringArray(["mydata"])
```

**C#**
```csharp
public override string[] _GetRecognizedExtensions() => new[] { "mydata" };
```

**C++ (GDExtension)**
```cpp
PackedStringArray MyLoader::_get_recognized_extensions() const {
	return PackedStringArray({ "mydata" });
}
```

**C++ (engine module only):** the C++ virtual `bool recognizes_path_by_extension() const` (not exposed to scripts) decides whether a C++ loader is indexed. It returns `true` unless a script, C# or GDExtension implements `_recognize_path()`; `ResourceFormatImporter` returns `false`. The binary loader is indexed; its list (from `ClassDB`) is read again when `ClassDB::get_resource_base_extensions_version()` changes.

### _get_resource_script_class

`String` **_get_resource_script_class**(path: `String`) *virtual const*

Returns the script class name associated with the `Resource` under the given `path`. If the resource has no script or the script isn't a named class, it should return `""`.

**Note:** Like `_get_resource_type()`, this is only asked for paths whose extension this loader recognizes, unless it implements `_recognize_path()`.

### _get_resource_type

`String` **_get_resource_type**(path: `String`) *virtual const*

Gets the class name of the resource associated with the given path. If the loader cannot handle it, it should return `""`.

**Note:** `ResourceLoader.get_resource_type()` only asks loaders whose `_get_recognized_extensions()` contain the path's extension, and loaders that implement `_recognize_path()`.

**GDScript**
```gdscript
func _get_resource_type(path: String) -> String:
	return "Resource" if path.get_extension().to_lower() == "mydata" else ""
```

**C#**
```csharp
public override string _GetResourceType(string path) => path.GetExtension().ToLowerInvariant() == "mydata" ? "Resource" : "";
```

**C++ (GDExtension)**
```cpp
String MyLoader::_get_resource_type(const String &p_path) const {
	return p_path.get_extension().to_lower() == "mydata" ? "Resource" : "";
}
```

### _load

`Variant` **_load**(path: `String`, original_path: `String`, use_sub_threads: `bool`, cache_mode: `int`) *virtual required const*

Loads a resource when the engine finds this loader to be compatible. If the loaded resource is the result of an import, `original_path` targets the source file. Returns a `Resource` on success, or an `Error` constant in case of failure. `cache_mode` defines whether and how the cache should be used or updated when loading the resource.

**Why the return type is `Variant`:** one script function has to return "a resource *or* an error". GDScript has no out parameters and no generics, and the binding layer (GDScript, C#, GDExtension) cannot expose a C++ struct, so a `Variant` holding either a `Resource` or an `Error` code as `int` is the only form that works in every language. Changing it to `Resource` would break every existing loader written in GDScript, C# or GDExtension (and the GDExtension ABI), so it stays as it is. Callers get the code and the message through `ResourceLoader.load_result()` (see [Load-Results](Load-Results)).

Print the reason with `push_error()` before returning the code: `load_result()` passes that message on in `ResourceLoadResult.error_message`; otherwise the caller only gets the name of the code.

**GDScript**
```gdscript
func _load(path: String, original_path: String, use_sub_threads: bool, cache_mode: int) -> Variant:
    var file := FileAccess.open(path, FileAccess.READ)
    if file == null:
        return FileAccess.get_open_error()
    if file.get_length() == 0:
        push_error("'%s' is empty." % path)
        return ERR_FILE_CORRUPT
    var quiz := QuizSet.new()
    quiz.questions = file.get_as_text().split("\n", false)
    return quiz
```

**C#**
```csharp
public override Variant _Load(string path, string originalPath, bool useSubThreads, int cacheMode)
{
    using FileAccess file = FileAccess.Open(path, FileAccess.ModeFlags.Read);
    if (file == null)
    {
        return (int)FileAccess.GetOpenError();
    }
    if (file.GetLength() == 0)
    {
        GD.PushError($"'{path}' is empty.");
        return (int)Error.FileCorrupt;
    }
    return new QuizSet { Questions = file.GetAsText().Split('\n', StringSplitOptions.RemoveEmptyEntries) };
}
```

**C++ (GDExtension)**
```cpp
Variant QuizLoader::_load(const String &p_path, const String &p_original_path, bool p_use_sub_threads, int32_t p_cache_mode) const {
	Ref<FileAccess> file = FileAccess::open(p_path, FileAccess::READ);
	if (file.is_null()) {
		return FileAccess::get_open_error();
	}
	if (file->get_length() == 0) {
		UtilityFunctions::push_error("'", p_path, "' is empty.");
		return ERR_FILE_CORRUPT;
	}
	Ref<QuizSet> quiz;
	quiz.instantiate();
	quiz->set_questions(file->get_as_text().split("\n", false));
	return quiz;
}
```

### _recognize_path

`bool` **_recognize_path**(path: `String`, type: `StringName`) *virtual const*

Tells whether or not this loader should load a resource from its resource path for a given type.

If it is not implemented, the default behavior returns whether the path's extension is within the ones provided by `_get_recognized_extensions()`, and if the type is within the ones provided by `_get_resource_type()`.

**Note:** A loader that implements this method can accept any path, so `ResourceLoader` asks it for every path that is loaded, checked or typed, which is slower with many loaders. Implement only `_get_recognized_extensions()` when the extension is enough to decide.

**GDScript**
```gdscript
func _recognize_path(path: String, type: StringName) -> bool:
	return path.ends_with("_level.json")
```

**C#**
```csharp
public override bool _RecognizePath(string path, StringName type) => path.EndsWith("_level.json");
```

**C++ (GDExtension)**
```cpp
bool MyLoader::_recognize_path(const String &p_path, const StringName &p_type) const {
	return p_path.ends_with("_level.json");
}
```

## Guides

- [Guide: Loader-Index](Loader-Index)
- [Guide: Resource-Format-Limits](Resource-Format-Limits)
- [Guide: Load-Results](Load-Results)
- [Resource paths](Resource-Paths)
