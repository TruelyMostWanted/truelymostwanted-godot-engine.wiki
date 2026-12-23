# ResourceSaveResult

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#70](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/70) [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The result of a resource save: the error code and the saver's message.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [error](#error)<br>
&emsp;3.2\. [error_message](#error_message)<br>
&emsp;3.3\. [ok](#ok)<br>
&emsp;3.4\. [path](#path)<br>
4\. [C# additions](#c-additions)<br>
&emsp;4.1\. [ResourceSaver.TrySave](#resourcesavertrysave)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

A `ResourceSaveResult` is returned by [`ResourceSaver.save_result()`](Class-ResourceSaver#save_result). Unlike [`ResourceSaver.save()`](Class-ResourceSaver#save), which returns only an `Error` code, it also holds the message the saver printed, so the caller can show or log *why* a save failed. It is read-only after creation.


In C#, `ResourceSaver.TrySave(resource, path, out Error error)` offers the usual `Try` pattern.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `Error` | [error](#error) | `3` |
| 0.1.0 | `String` | [error_message](#error_message) | `""` |
| 0.1.0 | `bool` | [ok](#ok) | `false` |
| 0.1.0 | `String` | [path](#path) | `""` |

## Property Descriptions

### error
`Error` **error** = `3`
- `Error get_error()`

`OK` if the save succeeded. Otherwise the code of the saver, for example `ERR_CANT_CREATE` or `ERR_FILE_CANT_WRITE` for a path that cannot be written, `ERR_FILE_UNRECOGNIZED` if no saver handles the resource or the extension, or `ERR_INVALID_PARAMETER` for a `null` resource or an empty path. With `application/run/specific_errors` on, the exact cause: `ERR_FILE_DISK_FULL`, `ERR_FILE_IS_DIRECTORY`, `ERR_FILE_NO_PERMISSION` or `ERR_FILE_ALREADY_IN_USE`.

### error_message
`String` **error_message** = `""`
- `String get_error_message()`

Empty if the save succeeded. Otherwise the errors printed while saving, one per line and oldest first (at most 16 lines). If nothing was printed, it is the name of `error` followed by the path.

### ok
`bool` **ok** = `false`
- `bool is_ok()`

`true` if the save succeeded; the same as `error == OK`.

### path
`String` **path** = `""`
- `String get_path()`

The path the resource was saved to: the path given to [`ResourceSaver.save_result()`](Class-ResourceSaver#save_result), or `Resource.resource_path` if that was empty.

## C# additions

### ResourceSaver.TrySave

`bool` **TrySave**(resource: `Resource`, path: `string`, out error: `Error`)

Hand-written C# method (not generated) on the static class `ResourceSaver`. Saves like `ResourceSaver.Save()` and returns `true` on success; `error` is the code of the saver. Use `SaveResult()` to get the message as well.

```csharp
if (!ResourceSaver.TrySave(settings, "user://settings.tres", out Error error))
{
    GD.PushError($"Settings not saved: {error}");
}
```

## Example

**GDScript**
```gdscript
var result := ResourceSaver.save_result(save_game, "user://save_1.tres")
if not result.ok:
	push_error("Saving failed: %s" % result.error_message)
```

**C#**
```csharp
ResourceSaveResult result = ResourceSaver.SaveResult(saveGame, "user://save_1.tres");
if (!result.Ok)
{
    GD.PushError($"Saving failed: {result.ErrorMessage}");
}
```

**C++ (GDExtension)**
```cpp
Ref<ResourceSaveResult> result = ResourceSaver::get_singleton()->save_result(save_game, "user://save_1.tres");
if (!result->is_ok()) {
	UtilityFunctions::push_error("Saving failed: ", result->get_error_message());
}
```

## Guides

- [Guide: Load-Results](Load-Results)
