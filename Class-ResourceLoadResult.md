# ResourceLoadResult

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#70](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/70)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The result of a resource load: the resource, or the error code and the loader's message.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [error](#error)<br>
&emsp;3.2\. [error_message](#error_message)<br>
&emsp;3.3\. [ok](#ok)<br>
&emsp;3.4\. [path](#path)<br>
&emsp;3.5\. [resource](#resource)<br>
4\. [C# additions](#c-additions)<br>
&emsp;4.1\. [ResourceLoader.TryLoad&lt;T&gt;](#resourceloadertryloadlttgt)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

A `ResourceLoadResult` is returned by [`ResourceLoader.load_result()`](Class-ResourceLoader#load_result) and [`ResourceLoader.load_threaded_get_result()`](Class-ResourceLoader#load_threaded_get_result). Unlike [`ResourceLoader.load()`](Class-ResourceLoader#load), which returns `null` on failure and only prints the reason, it tells the caller *why* a load failed: `error` is the `Error` code and `error_message` is the message the loader printed. It is read-only after creation.

It is a [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) and not a struct because the binding layer (GDScript, C#, GDExtension) cannot expose C++ structs; like a value, it is freed automatically when no longer used.


In C#, `ResourceLoader.TryLoad<T>(path, out T resource)` and `ResourceLoader.TryLoad<T>(path, out T resource, out Error error)` wrap this class in the usual `Try` pattern.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `Error` | [error](#error) | `3` |
| 0.1.0 | `String` | [error_message](#error_message) | `""` |
| 0.1.0 | `bool` | [ok](#ok) | `false` |
| 0.1.0 | `String` | [path](#path) | `""` |
| 0.1.0 | `Resource` | [resource](#resource) |  |

## Property Descriptions

### error
`Error` **error** = `3`
- `Error get_error()`

`OK` if the load succeeded. Otherwise `ERR_FILE_NOT_FOUND` if there is no file at `path`, `ERR_INVALID_DATA` if the loaded resource is not of the requested type hint, `ERR_INVALID_PARAMETER` if [`ResourceLoader.load_threaded_get_result()`](Class-ResourceLoader#load_threaded_get_result) was called without a request, or the code returned by the loader, for example `ERR_FILE_CORRUPT` or `ERR_PARSE_ERROR`.

### error_message
`String` **error_message** = `""`
- `String get_error_message()`

Empty if the load succeeded. Otherwise the errors printed while the resource and its dependencies were loaded, one per line and oldest first (at most 16 lines), including those printed on worker threads of a threaded load. If nothing was printed, for example because a loader only returned an `Error` code, it is the name of `error` followed by the path.

### ok
`bool` **ok** = `false`
- `bool is_ok()`

`true` if the load succeeded and `resource` holds the resource; the same as `error == OK`.

### path
`String` **path** = `""`
- `String get_path()`

The path that was loaded, resolved as [ResourceLoader](Class-ResourceLoader) resolves it: a `uid://` path becomes the path of its file, a relative path is prefixed with `res://`, and a path inside the project is localized.

### resource
`Resource` **resource**
- `Resource get_resource()`

The loaded resource, the same (cached) instance that [`ResourceLoader.load()`](Class-ResourceLoader#load) returns. `null` if the load failed.

## C# additions

Hand-written C# methods (not generated) on the static class `ResourceLoader` that use this class.

### ResourceLoader.TryLoad&lt;T&gt;

`bool` **TryLoad&lt;T&gt;**(path: `string`, out resource: `T?`) where `T : class`<br>
`bool` **TryLoad&lt;T&gt;**(path: `string`, out resource: `T?`, out error: `Error`) where `T : class`

Loads like `GD.Load<T>()`, but returns `false` instead of throwing or returning `null` when the file is missing, cannot be loaded, or is not a `T`. `error` is `Error.FileNotFound`, `Error.InvalidData` (not a `T`) or the code of the loader. `resource` is annotated with `[NotNullWhen(true)]`.

```csharp
if (ResourceLoader.TryLoad<Texture2D>("res://icon.svg", out Texture2D? icon, out Error error))
{
    GD.Print(icon.GetSize());
}
else
{
    GD.PushError($"No icon: {error}");
}
```

## Example

**GDScript**
```gdscript
var result := ResourceLoader.load_result("res://levels/level_1.tres", "PackedScene")
if result.ok:
	add_child(result.resource.instantiate())
elif result.error == ERR_FILE_NOT_FOUND:
	print("No such level: ", result.path)
else:
	push_error(result.error_message)
```

**C#**
```csharp
ResourceLoadResult result = ResourceLoader.LoadResult("res://levels/level_1.tres", "PackedScene");
if (result.Ok)
{
    AddChild(((PackedScene)result.Resource).Instantiate());
}
else if (result.Error == Error.FileNotFound)
{
    GD.Print("No such level: ", result.Path);
}
else
{
    GD.PushError(result.ErrorMessage);
}
```

**C++ (GDExtension)**
```cpp
Ref<ResourceLoadResult> result = ResourceLoader::get_singleton()->load_result("res://levels/level_1.tscn", "PackedScene");
if (result->is_ok()) {
	Ref<PackedScene> scene = result->get_resource();
	add_child(scene->instantiate());
} else {
	UtilityFunctions::push_error(result->get_error_message());
}
```

## Guides

- [Guide: Load-Results](Load-Results)
