# ResourceSaver

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A singleton for saving resource files.

> This page lists only what this engine changes in `ResourceSaver`. Everything else is described in the official [ResourceSaver](https://docs.godotengine.org/en/stable/classes/class_resourcesaver.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [add_resource_format_saver](#add_resource_format_saver)<br>
&emsp;4.2\. [remove_resource_format_saver](#remove_resource_format_saver)
<!-- /toc -->

## Description

`ResourceSaver` saves resources with the registered `ResourceFormatSaver`s. In this engine there is no limit on the number of registered savers (upstream Godot allows 64). The order stays the same: a saver added with `at_front = true` is asked first, otherwise the first matching saver wins. Savers can be added and removed while other threads save resources. It is available as `ResourceSaver` in GDScript, as the static class `ResourceSaver` in C# (instance type `ResourceSaverInstance`) and through `ResourceSaver::get_singleton()` in GDExtension.

**GDScript**
```gdscript
ResourceSaver.add_resource_format_saver(MySaver.new())
```

**C#**
```csharp
ResourceSaver.AddResourceFormatSaver(new MySaver());
```

**C++ (GDExtension)**
```cpp
Ref<MySaver> saver;
saver.instantiate();
ResourceSaver::get_singleton()->add_resource_format_saver(saver);
```

## Tutorials

- [Guide: 02-refactoring-resource-format-limits](02-refactoring-resource-format-limits)

## Methods

Changed behavior, same signatures:

| Return | Signature |
|---|---|
| `void` | [add_resource_format_saver](#add_resource_format_saver)(format_saver: `ResourceFormatSaver`, at_front: `bool` = false) |
| `void` | [remove_resource_format_saver](#remove_resource_format_saver)(format_saver: `ResourceFormatSaver`) |

## Method Descriptions

### add_resource_format_saver

`void` **add_resource_format_saver**(format_saver: `ResourceFormatSaver`, at_front: `bool` = false)

Registers a new `ResourceFormatSaver`. There is no upper bound on the number of savers. With `at_front = true` the saver is asked before all savers registered earlier.

**Note:** Thread-safe. A save that is already running keeps using the list of savers it started with.

### remove_resource_format_saver

`void` **remove_resource_format_saver**(format_saver: `ResourceFormatSaver`)

Unregisters the given `ResourceFormatSaver`. Prints an error if it was not registered.

**Note:** Thread-safe. A save that is already running finishes with the list of savers it started with.
