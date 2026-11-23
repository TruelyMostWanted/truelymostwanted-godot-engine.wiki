# ResourceFormatLoader

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Loads a specific resource type from a file.

> This page lists only what this engine changes in `ResourceFormatLoader`. Everything else is described in the official [ResourceFormatLoader](https://docs.godotengine.org/en/stable/classes/class_resourceformatloader.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [_get_recognized_extensions](#_get_recognized_extensions)<br>
&emsp;4.2\. [_get_resource_script_class](#_get_resource_script_class)<br>
&emsp;4.3\. [_get_resource_type](#_get_resource_type)<br>
&emsp;4.4\. [_recognize_path](#_recognize_path)
<!-- /toc -->

## Description

`ResourceLoader` finds loaders through an index by extension (see [34-feature-loader-extension-index](34-feature-loader-extension-index)). A loader is only asked for paths with one of the extensions from `_get_recognized_extensions()`. This includes loaders in GDScript, C# and GDExtension (see [53-feature-loader-index-scripts](53-feature-loader-index-scripts)): their list is read when they are added, and `ResourceLoader.refresh_format_index()` reads it again. A loader that implements `_recognize_path()` is asked for every path, as in upstream Godot. There are no limits on the number of loaders (see [02-refactoring-resource-format-limits](02-refactoring-resource-format-limits)).

## Tutorials

- [Guide: 34-feature-loader-extension-index](34-feature-loader-extension-index)
- [Guide: 53-feature-loader-index-scripts](53-feature-loader-index-scripts)
- [Guide: 02-refactoring-resource-format-limits](02-refactoring-resource-format-limits)

## Methods

| Return | Signature |
|---|---|
| `PackedStringArray` | [_get_recognized_extensions](#_get_recognized_extensions)() *virtual const (changed: read once, indexed)* |
| `String` | [_get_resource_script_class](#_get_resource_script_class)(path: `String`) *virtual const (changed: only for recognized extensions)* |
| `String` | [_get_resource_type](#_get_resource_type)(path: `String`) *virtual const (changed: only for recognized extensions)* |
| `bool` | [_recognize_path](#_recognize_path)(path: `String`, type: `StringName`) *virtual const (changed: note on lookups)* |

## Method Descriptions

### _get_recognized_extensions

`PackedStringArray` **_get_recognized_extensions**() *virtual const*

Gets the list of extensions for files this loader is able to read.

**Note:** `ResourceLoader` finds loaders through an index by extension. The list returned by this method is read once, when the loader is added with `ResourceLoader.add_resource_format_loader()`. If the list changes later, call `ResourceLoader.refresh_format_index()` (or remove and add the loader again); until then, paths with a new extension do not reach this loader. Extensions are matched case-insensitively, and an extension with dots like `"tar.gz"` is indexed by its last part.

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
