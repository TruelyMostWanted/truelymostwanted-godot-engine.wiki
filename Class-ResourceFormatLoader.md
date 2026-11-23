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
&emsp;4.1\. [_get_recognized_extensions](#_get_recognized_extensions)
<!-- /toc -->

## Description

`ResourceLoader` finds loaders through an index by extension (see [34-feature-loader-extension-index](34-feature-loader-extension-index)). Built-in C++ loaders with a fixed list of extensions are indexed and only asked for paths with one of their extensions. A loader that implements `_get_recognized_extensions()` or `_recognize_path()` in GDScript, C# or a GDExtension is asked for every path, as in upstream Godot. There are no limits on the number of loaders (see [02-refactoring-resource-format-limits](02-refactoring-resource-format-limits)).

## Tutorials

- [Guide: 34-feature-loader-extension-index](34-feature-loader-extension-index)
- [Guide: 02-refactoring-resource-format-limits](02-refactoring-resource-format-limits)

## Methods

| Return | Signature |
|---|---|
| `PackedStringArray` | [_get_recognized_extensions](#_get_recognized_extensions)() *virtual const (changed: note on lookups)* |

## Method Descriptions

### _get_recognized_extensions

`PackedStringArray` **_get_recognized_extensions**() *virtual const*

Gets the list of extensions for files this loader is able to read.

**Note:** The engine's built-in loaders with a fixed list of extensions are found through an index by extension. A loader that implements this method or `_recognize_path()` in a script, in C# or in a GDExtension can return a different answer on every call, so it is asked for every path that is loaded or checked.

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

**C++ (engine module only):** the C++ virtual `bool recognizes_path_by_extension() const` (not exposed to scripts) decides whether a C++ loader is indexed. It returns `true` unless a script or GDExtension implements `_get_recognized_extensions()` or `_recognize_path()`; `ResourceFormatImporter` and `ResourceFormatLoaderBinary` return `false`.
