# Load results

`ResourceLoader.load()` returns `null` when a load fails, and `ResourceSaver.save()` returns an `Error` without the message. This engine adds `ResourceLoader.load_result()`, `ResourceLoader.load_threaded_get_result()` and `ResourceSaver.save_result()`. They return a small result object with `ok`, `error`, `error_message` and `path` (and `resource` for loads). `error_message` is what the loader or saver printed during the call, also on worker threads. C# also gets `TryLoad<T>()` and `TrySave()`. `load()`, `save()` and `ResourceFormatLoader._load()` are unchanged.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
3\. [Why loaders return a Variant](#why-loaders-return-a-variant)<br>
4\. [Platforms](#platforms)<br>
5\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

**GDScript**
```gdscript
var result := ResourceLoader.load_result("user://saves/slot_1.tres", "SaveGame")
if result.ok:
    apply_save(result.resource)
elif result.error == ERR_FILE_NOT_FOUND:
    start_new_game()
else:
    push_error("Save game is broken: %s" % result.error_message)

var saved := ResourceSaver.save_result(settings, "user://settings.tres")
if not saved.ok:
    push_error(saved.error_message)
```

**C#**
```csharp
if (ResourceLoader.TryLoad<Texture2D>("res://icon.svg", out Texture2D? icon, out Error error))
{
    GD.Print(icon.GetSize());
}
else
{
    GD.PushError($"No icon: {error}");
}

ResourceLoadResult result = ResourceLoader.LoadResult("user://saves/slot_1.tres", "SaveGame");
if (!result.Ok)
{
    GD.PushError(result.ErrorMessage);
}

if (!ResourceSaver.TrySave(settings, "user://settings.tres", out Error saveError))
{
    GD.PushError($"Settings not saved: {saveError}");
}
```

**C++ (GDExtension)**
```cpp
Ref<ResourceLoadResult> result = ResourceLoader::get_singleton()->load_result("user://saves/slot_1.tres", "SaveGame");
if (result->is_ok()) {
	apply_save(result->get_resource());
} else {
	UtilityFunctions::push_error("Save game is broken: ", result->get_error_message());
}
```

Threaded loads: call `load_threaded_request()`, wait until `load_threaded_get_status()` is no longer `THREAD_LOAD_IN_PROGRESS`, then call `load_threaded_get_result(path)` instead of `load_threaded_get(path)`. Without a request (or after the result was collected), `error` is `ERR_INVALID_PARAMETER`.

## Reference

| Member | Purpose |
|---|---|
| `ResourceLoader.load_result(path, type_hint = "", cache_mode = CACHE_MODE_REUSE)` | Like `load()`, returns a [ResourceLoadResult](Class-ResourceLoadResult). |
| `ResourceLoader.load_threaded_get_result(path)` | Like `load_threaded_get()`, returns a [ResourceLoadResult](Class-ResourceLoadResult). |
| `ResourceSaver.save_result(resource, path = "", flags = 0)` | Like `save()`, returns a [ResourceSaveResult](Class-ResourceSaveResult). `null` gives `ERR_INVALID_PARAMETER`. |
| C# `ResourceLoader.TryLoad<T>(path, out T resource[, out Error error])` | Hand-written. `false` for a missing file, a broken file or a resource that is not a `T`. |
| C# `ResourceSaver.TrySave(resource, path, out Error error)` | Hand-written. `false` on failure. |

`error_message` holds the printed errors one per line, oldest first, at most 16 lines. If nothing was printed, it is the name of the error code and the path.

| `error` of `load_result()` | When |
|---|---|
| `ERR_FILE_NOT_FOUND` | There is no file at the path, whatever code the loader returned. |
| `ERR_INVALID_DATA` | The loaded resource is not a `type_hint` (a native class or a global script class). |
| any other code | The code of the loader, for example `ERR_FILE_CORRUPT` or `ERR_PARSE_ERROR`. |

## Why loaders return a Variant

`ResourceFormatLoader._load()` returns a `Variant`: the `Resource` or an `Error` code as `int`. GDScript has no out parameters and no generics, and the binding layer (GDScript, C#, GDExtension) cannot expose a C++ struct, so this is the only form that works in every language. Changing it would break every existing loader and the GDExtension ABI. The result objects solve the problem for callers instead.

To give callers a useful message, print the reason with `push_error()` before returning the code:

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

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS, Android, iOS | ✔ | |
| Web | ✔ | No platform-specific code. In the single-threaded export, threaded loads run on the main thread; the message is captured the same way. |

## Limitations

- Errors are still printed as before; the result only collects them. Warnings are not part of `error_message`.
- Errors printed on a thread that a loader starts itself are not captured.
- If two callers load the same path at the same time, both get the message of the one load that ran.
- `TryLoad<T>()` passes no type hint to loaders; it checks the type afterwards. Use `LoadResult(path, typeHint)` if a loader needs the hint.
- When nothing fails, the cost is two pointer writes per load and one string copy.

Classes: [ResourceLoader](Class-ResourceLoader), [ResourceSaver](Class-ResourceSaver), [ResourceFormatLoader](Class-ResourceFormatLoader), [ResourceLoadResult](Class-ResourceLoadResult), [ResourceSaveResult](Class-ResourceSaveResult). See also [Simple-Resource-Formats](Simple-Resource-Formats).
Issue: #70
