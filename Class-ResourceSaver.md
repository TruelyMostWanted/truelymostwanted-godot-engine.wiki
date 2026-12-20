# ResourceSaver

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#35](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/35) [#70](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/70) [#95](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/95)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A singleton for saving resource files.

> This page lists only what this engine adds to or changes in `ResourceSaver`. Everything else is described in the official [ResourceSaver](https://docs.godotengine.org/en/stable/classes/class_resourcesaver.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum SaverFlags (bitfield)](#enum-saverflags-bitfield)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [add_resource_format_saver](#add_resource_format_saver)<br>
&emsp;4.2\. [has_extension_saver](#has_extension_saver)<br>
&emsp;4.3\. [register_extension_saver](#register_extension_saver)<br>
&emsp;4.4\. [remove_resource_format_saver](#remove_resource_format_saver)<br>
&emsp;4.5\. [save](#save)<br>
&emsp;4.6\. [save_result](#save_result)<br>
&emsp;4.7\. [save_threaded_request](#save_threaded_request)<br>
&emsp;4.8\. [set_uid](#set_uid)<br>
&emsp;4.9\. [unregister_extension_saver](#unregister_extension_saver)<br>
5\. [C# additions](#c-additions)<br>
&emsp;5.1\. [TrySave](#trysave)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

`ResourceSaver` saves resources with the registered `ResourceFormatSaver`s. In this engine there is no limit on the number of registered savers (upstream Godot allows 64). The order stays the same: a saver added with `at_front = true` is asked first, otherwise the first matching saver wins. Savers can be added and removed while other threads save resources. Simple formats can be registered with one call (`register_extension_saver()`, `unregister_extension_saver()`, `has_extension_saver()`, see [Simple-Resource-Formats](Simple-Resource-Formats)). `save_result()` and C# `TrySave()` report why a save failed (see [Load-Results](Load-Results)). It also saves `ImageTexture`/`Image` (PNG, JPEG, WebP, EXR, DDS), `AudioStreamWAV` (WAV) and `PackedScene` (glTF, GLB). It is available as `ResourceSaver` in GDScript, as the static class `ResourceSaver` in C# (instance type `ResourceSaverInstance`) and through `ResourceSaver::get_singleton()` in GDExtension.

## Methods

| Version | Return | Signature |
|---|---|---|
| Godot | `void` | [add_resource_format_saver](#add_resource_format_saver)(format_saver: `ResourceFormatSaver`, at_front: `bool` = false) *(changed: no limit)* |
| 0.1.0 | `bool` | [has_extension_saver](#has_extension_saver)(extension: `String`) |
| 0.1.0 | `Error` | [register_extension_saver](#register_extension_saver)(extension: `String`, save: `Callable`, type: `StringName` = &"Resource", at_front: `bool` = false) |
| Godot | `void` | [remove_resource_format_saver](#remove_resource_format_saver)(format_saver: `ResourceFormatSaver`) *(changed: thread-safe)* |
| Godot | `Error` | [save](#save)(resource: `Resource`, path: `String` = `""`, flags: `SaverFlags` = `0`) |
| 0.1.0 | `ResourceSaveResult` | [save_result](#save_result)(resource: `Resource`, path: `String` = "", flags: `BitField[SaverFlags]` = 0) |
| 0.1.0 | `SaveRequest` | [save_threaded_request](#save_threaded_request)(resource: `Resource`, path: `String` = `""`, flags: `SaverFlags` = `0`) |
| Godot | `Error` | [set_uid](#set_uid)(resource: `String`, uid: `int`) |
| 0.1.0 | `Error` | [unregister_extension_saver](#unregister_extension_saver)(extension: `String`) |

## Enumerations

### enum SaverFlags (bitfield)

| Version | Constant | Value | Description |
|---|---|---|---|
| Godot | `FLAG_CHANGE_PATH` | 4 | Sets `Resource.resource_path` of the saved resource to its new location while the [ResourceFormatSaver](Class-ResourceFormatSaver) writes it, so that references to the resource itself are stored relative to that location. After a successful save, the previous path is restored. If another loaded resource holds the new path, the path is not taken over: an error is printed, the resource is saved without a path, and its previous path is restored afterwards. |

## Method Descriptions

### add_resource_format_saver

`void` **add_resource_format_saver**(format_saver: `ResourceFormatSaver`, at_front: `bool` = false)

Registers a new `ResourceFormatSaver`. There is no upper bound on the number of savers. With `at_front = true` the saver is asked before all savers registered earlier.

**Note:** Thread-safe. A save that is already running keeps using the list of savers it started with.

### has_extension_saver

`bool` **has_extension_saver**(extension: `String`)

Returns `true` if a save `Callable` is registered for `extension` with `register_extension_saver()`. The extension is compared without the leading dot and case-insensitively.

**GDScript**
```gdscript
print(ResourceSaver.has_extension_saver("quiz"))
```

**C#**
```csharp
GD.Print(ResourceSaver.HasExtensionSaver("quiz"));
```

**C++ (GDExtension)**
```cpp
UtilityFunctions::print(ResourceSaver::get_singleton()->has_extension_saver("quiz"));
```

### register_extension_saver

`Error` **register_extension_saver**(extension: `String`, save: `Callable`, type: `StringName` = &"Resource", at_front: `bool` = false)

Registers a simple resource format with one call: resources saved to a path ending with `extension` are written by calling `save`, without writing a `ResourceFormatSaver`. Use `ResourceLoader.register_extension_loader()` to load files of the same format.

- `extension` is given without the leading dot and is compared case-insensitively; it may contain dots, for example `"quiz.json"`.
- `save` receives the resource and the path, `func(resource: Resource, path: String)`, and returns an `Error` code; a function without a return value counts as `OK`.
- `type` is the class of the resources this format saves: a `Resource` class or a global script class (`class_name`) that extends `Resource`. Only resources of that class or of a class that inherits it are saved with this format; for other resources `ResourceSaver.save()` returns `ERR_FILE_UNRECOGNIZED`.
- With `at_front = true` the format is asked before all other savers.

Registering an extension again replaces the previous `Callable`. Returns `OK`, or `ERR_INVALID_PARAMETER` if the extension, the callable or the type is not valid.

**GDScript**
```gdscript
func _ready():
    ResourceSaver.register_extension_saver("quiz", _save_quiz, &"QuizSet")
    ResourceSaver.save(my_quiz, "user://questions.quiz")

static func _save_quiz(quiz: QuizSet, path: String) -> Error:
    var file := FileAccess.open(path, FileAccess.WRITE)
    if file == null:
        return FileAccess.get_open_error()
    file.store_string("\n".join(quiz.questions))
    return OK
```

**C#**
```csharp
public override void _Ready()
{
    ResourceSaver.RegisterExtensionSaver("quiz", Callable.From<Resource, string, int>(SaveQuiz), "QuizSet");
    ResourceSaver.Save(_myQuiz, "user://questions.quiz");
}

private static int SaveQuiz(Resource resource, string path)
{
    using var file = FileAccess.Open(path, FileAccess.ModeFlags.Write);
    if (file == null)
    {
        return (int)FileAccess.GetOpenError();
    }
    file.StoreString(string.Join('\n', ((QuizSet)resource).Questions));
    return (int)Error.Ok;
}
```

**C++ (GDExtension)**
```cpp
static Error save_quiz(const Ref<Resource> &p_resource, const String &p_path) {
    Ref<QuizSet> quiz = p_resource;
    Ref<FileAccess> file = FileAccess::open(p_path, FileAccess::WRITE);
    if (quiz.is_null() || file.is_null()) {
        return ERR_CANT_CREATE;
    }
    file->store_string(String("\n").join(quiz->get_questions()));
    return OK;
}

ResourceSaver::get_singleton()->register_extension_saver("quiz", callable_mp_static(&save_quiz), "QuizSet");
```

**Note:** `save` is called on the thread that calls `ResourceSaver.save()`, with no engine lock held. If the object that `save` is bound to is freed, saving fails with an error. All registrations are removed when the engine shuts down.

### remove_resource_format_saver

`void` **remove_resource_format_saver**(format_saver: `ResourceFormatSaver`)

Unregisters the given `ResourceFormatSaver`. Prints an error if it was not registered.

**Note:** Thread-safe. A save that is already running finishes with the list of savers it started with.

### save
`Error` **save**(resource: `Resource`, path: `String` = `""`, flags: `SaverFlags` = `0`)

Saves a resource to disk to the given path, using a [ResourceFormatSaver](https://docs.godotengine.org/en/stable/classes/class_resourceformatsaver.html) that recognizes the resource object. If `path` is empty, `ResourceSaver` will try to use `Resource.resource_path`.

The `flags` bitmask can be specified to customize the save behavior.

Returns `OK` on success. Use `save_result()` to get the saver's message as well.

**Note:** When the project is running, any generated UID associated with the resource will not be saved as the required code is only executed in editor mode.

### save_result

`ResourceSaveResult` **save_result**(resource: `Resource`, path: `String` = "", flags: `BitField[SaverFlags]` = 0)

Saves a resource like `save()` and reports why it failed: the returned [ResourceSaveResult](Class-ResourceSaveResult) holds the `Error` code and the message the saver printed (or, if nothing was printed, the name of the error code and the path). `path` of the result is `path`, or `resource.resource_path` if `path` is empty. A `null` resource gives `ERR_INVALID_PARAMETER`. The errors are still printed as with `save()`.

**GDScript**
```gdscript
var result := ResourceSaver.save_result(settings, "user://settings.tres")
if not result.ok:
    push_error(result.error_message)
```

**C#**
```csharp
ResourceSaveResult result = ResourceSaver.SaveResult(settings, "user://settings.tres");
if (!result.Ok)
{
    GD.PushError(result.ErrorMessage);
}
```

**C++ (GDExtension)**
```cpp
Ref<ResourceSaveResult> result = ResourceSaver::get_singleton()->save_result(settings, "user://settings.tres");
if (!result->is_ok()) {
	UtilityFunctions::push_error(result->get_error_message());
}
```

### save_threaded_request
`SaveRequest` **save_threaded_request**(resource: `Resource`, path: `String` = `""`, flags: `SaverFlags` = `0`)

Saves a resource like `save()`, but writes the file on a thread of the WorkerThreadPool. Returns a `SaveRequest` that is already running; it is never `null`. Connect to `SaveRequest.finished` and `SaveRequest.failed`: one of them arrives on the main thread, never inside this call. If `path` is empty, `Resource.resource_path` is used.

Serializing the resource still runs on the calling thread, so the game can change the resource right after the call. Only compressing, writing `<path>.tmp` and replacing `path` with it leave the frame. A failed, canceled or killed save leaves the old file at `path` unchanged.

Only the binary (`.res`, `.scn`) and text (`.tres`, `.tscn`) formats serialize into memory. Savers that write several files must use `save()`. `save()` and `save_result()` wait until a threaded save to the same path has written its file.

Call on the main thread only. From another thread it returns a request that already failed with `ERR_UNAVAILABLE`. On the Web without threads, the file is written inside this call. See [Threaded Saving](Threaded-Saving) and [SaveRequest](Class-SaveRequest).

### set_uid
`Error` **set_uid**(resource: `String`, uid: `int`)

Sets the UID of the given `resource` path to `uid`. You can generate a new UID using `ResourceUID.create_id()`.

Since resources will normally get a UID automatically, this method is only useful in very specific cases.

### unregister_extension_saver

`Error` **unregister_extension_saver**(extension: `String`)

Removes the format registered for `extension` with `register_extension_saver()`. Returns `OK`, or `ERR_DOES_NOT_EXIST` if no save `Callable` is registered for `extension`.

**GDScript**
```gdscript
ResourceSaver.unregister_extension_saver("quiz")
```

**C#**
```csharp
ResourceSaver.UnregisterExtensionSaver("quiz");
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->unregister_extension_saver("quiz");
```

## C# additions

### TrySave

`bool` **TrySave**(resource: `Resource`, path: `string`, out error: `Error`)

Hand-written C# method (not generated) on the static class `ResourceSaver`. Saves like `Save()` and returns `true` on success; `error` is the code of the saver. If `path` is empty, `resource.ResourcePath` is used.

```csharp
if (!ResourceSaver.TrySave(settings, "user://settings.tres", out Error error))
{
    GD.PushError($"Settings not saved: {error}");
}
```

## Example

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

## Guides

- [Guide: Image-Files](Image-Files), [Audio-Files](Audio-Files), [Scene-Formats](Scene-Formats): runtime savers for PNG, JPEG, WebP, EXR, DDS, WAV and glTF/GLB
- [Guide: Resource-Format-Limits](Resource-Format-Limits)
- [Guide: Simple-Resource-Formats](Simple-Resource-Formats)
- [Guide: Load-Results](Load-Results)
- [Guide: Threaded-Saving](Threaded-Saving)
- [Files, formats and loading](Files-Formats-And-Loading)
- [Font files](Font-Files)
- [Resource paths](Resource-Paths)
