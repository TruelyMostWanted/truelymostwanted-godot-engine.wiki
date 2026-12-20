# Load results

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#70](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/70) [!108](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/108)

When a file fails to load, `load()` returns `null` and the reason only appears in the log. This engine adds calls that return a small result object with the error code and the message, so a game can tell the player why a save game didn't load, or fall back to a new game when the file is simply missing.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Tell the player why a save game didn't load](#tell-the-player-why-a-save-game-didnt-load)<br>
3\. [Check that a file was saved](#check-that-a-file-was-saved)<br>
4\. [Get the error of a background load](#get-the-error-of-a-background-load)<br>
5\. [Give callers a message from your own loader](#give-callers-a-message-from-your-own-loader)<br>
6\. [Reference](#reference)<br>
7\. [Further](#further)<br>
&emsp;7.1\. [Platforms](#platforms)<br>
&emsp;7.2\. [Limitations](#limitations)<br>
&emsp;7.3\. [Related](#related)
<!-- /toc -->

## How it works

`ResourceLoader.load_result()` loads like `load()` and returns a `ResourceLoadResult` with `ok`, `resource`, `error`, `error_message` and `path`. `ResourceSaver.save_result()` does the same for saving. `error_message` collects what the loader or saver printed during this call, also on worker threads, at most 16 lines; when nothing was printed, it names the error code and the path. A missing file always gives `ERR_FILE_NOT_FOUND`, and a resource of the wrong type gives `ERR_INVALID_DATA`. `load()` and `save()` don't change. C# also gets `TryLoad<T>()` and `TrySave()`.

Full API: [ResourceLoadResult](Class-ResourceLoadResult), [ResourceSaveResult](Class-ResourceSaveResult), [ResourceLoader](Class-ResourceLoader), [ResourceSaver](Class-ResourceSaver).

## Tell the player why a save game didn't load

**GDScript**
```gdscript
var result := ResourceLoader.load_result("user://saves/slot_1.tres", "SaveGame")
if result.ok:
	apply_save(result.resource)
elif result.error == ERR_FILE_NOT_FOUND:
	start_new_game()
else:
	$ErrorDialog.dialog_text = "The save game is broken:\n" + result.error_message
	$ErrorDialog.popup_centered()
```

**C#**
```csharp
if (ResourceLoader.TryLoad<SaveGame>("user://saves/slot_1.tres", out SaveGame? save, out Error error))
{
    ApplySave(save);
}
else if (error == Error.FileNotFound)
{
    StartNewGame();
}
else
{
    ResourceLoadResult result = ResourceLoader.LoadResult("user://saves/slot_1.tres", "SaveGame");
    GetNode<AcceptDialog>("ErrorDialog").DialogText = "The save game is broken:\n" + result.ErrorMessage;
    GetNode<AcceptDialog>("ErrorDialog").PopupCentered();
}
```

**C++ (GDExtension)**
```cpp
Ref<ResourceLoadResult> result = ResourceLoader::get_singleton()->load_result("user://saves/slot_1.tres", "SaveGame");
if (result->is_ok()) {
	apply_save(result->get_resource());
} else if (result->get_error() == ERR_FILE_NOT_FOUND) {
	start_new_game();
} else {
	error_dialog->set_text("The save game is broken:\n" + result->get_error_message());
	error_dialog->popup_centered();
}
```

`TryLoad<T>()` checks the type after loading; use `LoadResult(path, typeHint)` when a loader needs the hint.

![Editor Output panel: existing save loads (ok true), missing file gives File not found, wrong-type file gives Invalid data, save ok true; the load errors are red](images/Load-Results/save-game-errors.png)

## Check that a file was saved

**GDScript**
```gdscript
var saved := ResourceSaver.save_result(settings, "user://settings.tres")
if not saved.ok:
	push_error(saved.error_message)
```

A path in a folder that doesn't exist, or a path without a resource extension, gives `ERR_CANT_OPEN`.

**C#**
```csharp
if (!ResourceSaver.TrySave(settings, "user://settings.tres", out Error error))
{
    GD.PushError($"Settings not saved: {error}");
}
```

**C++ (GDExtension)**
```cpp
Ref<ResourceSaveResult> saved = ResourceSaver::get_singleton()->save_result(settings, "user://settings.tres");
if (!saved->is_ok()) {
	UtilityFunctions::push_error(saved->get_error_message());
}
```

## Get the error of a background load

Request the load as usual, wait until the status is no longer `THREAD_LOAD_IN_PROGRESS`, then collect the result with `load_threaded_get_result()` instead of `load_threaded_get()`.

**GDScript**
```gdscript
const LEVEL := "user://levels/custom.tscn"

func _ready() -> void:
	ResourceLoader.load_threaded_request(LEVEL)

func _process(_delta: float) -> void:
	if ResourceLoader.load_threaded_get_status(LEVEL) == ResourceLoader.THREAD_LOAD_IN_PROGRESS:
		return
	set_process(false)
	var result := ResourceLoader.load_threaded_get_result(LEVEL)
	if result.ok:
		add_child((result.resource as PackedScene).instantiate())
	else:
		$Status.text = result.error_message
```

**C#**
```csharp
private const string Level = "user://levels/custom.tscn";

public override void _Ready() => ResourceLoader.LoadThreadedRequest(Level);

public override void _Process(double delta)
{
    if (ResourceLoader.LoadThreadedGetStatus(Level) == ResourceLoader.ThreadLoadStatus.InProgress)
    {
        return;
    }
    SetProcess(false);
    ResourceLoadResult result = ResourceLoader.LoadThreadedGetResult(Level);
    if (result.Ok)
    {
        AddChild(((PackedScene)result.Resource).Instantiate());
    }
    else
    {
        GetNode<Label>("Status").Text = result.ErrorMessage;
    }
}
```

**C++ (GDExtension)**
```cpp
void LevelLoader::_process(double p_delta) {
	ResourceLoader *loader = ResourceLoader::get_singleton();
	if (loader->load_threaded_get_status(LEVEL) == ResourceLoader::THREAD_LOAD_IN_PROGRESS) {
		return;
	}
	set_process(false);
	Ref<ResourceLoadResult> result = loader->load_threaded_get_result(LEVEL);
	if (result->is_ok()) {
		Ref<PackedScene> scene = result->get_resource();
		add_child(scene->instantiate());
	} else {
		status->set_text(result->get_error_message());
	}
}
```

Without a request, or after the result was collected, `error` is `ERR_INVALID_PARAMETER`.

## Give callers a message from your own loader

`ResourceFormatLoader._load()` still returns the resource or an `Error` code. Print the reason with `push_error()` before returning the code; it ends up in `error_message`.

**GDScript**
```gdscript
func _load(path: String, original_path: String, use_sub_threads: bool, cache_mode: int) -> Variant:
	var text := FileAccess.get_file_as_string(path)
	if text.is_empty():
		push_error("'%s' is empty." % path)
		return ERR_FILE_CORRUPT
	var quiz := QuizSet.new()
	quiz.questions = text.split("\n", false)
	return quiz
```

**C#**
```csharp
public override Variant _Load(string path, string originalPath, bool useSubThreads, int cacheMode)
{
    string text = FileAccess.GetFileAsString(path);
    if (text.Length == 0)
    {
        GD.PushError($"'{path}' is empty.");
        return (int)Error.FileCorrupt;
    }
    return new QuizSet { Questions = text.Split('\n', System.StringSplitOptions.RemoveEmptyEntries) };
}
```

**C++ (GDExtension)**
```cpp
Variant QuizLoader::_load(const String &p_path, const String &p_original_path, bool p_use_sub_threads, int32_t p_cache_mode) const {
	String text = FileAccess::get_file_as_string(p_path);
	if (text.is_empty()) {
		UtilityFunctions::push_error("'", p_path, "' is empty.");
		return ERR_FILE_CORRUPT;
	}
	Ref<QuizSet> quiz;
	quiz.instantiate();
	quiz->set_questions(text.split("\n", false));
	return quiz;
}
```

For an empty `user://empty.quiz` (with the format registered as in [Simple Resource Formats](Simple-Resource-Formats)), `load_result()` returns `error` = `ERR_FILE_CORRUPT` and this `error_message`, oldest line first:

```text
'user://empty.quiz' is empty.
Can't load 'user://empty.quiz' with the resource extension 'quiz': File corrupt.
Failed loading resource: user://empty.quiz.
```

## Reference

| Call | Does |
|---|---|
| `ResourceLoader.load_result(path, type_hint, cache_mode)` | `ResourceLoadResult`: `ok`, `resource`, `error`, `error_message`, `path`. |
| `ResourceLoader.load_threaded_get_result(path)` | Same for a background load. |
| `ResourceSaver.save_result(resource, path, flags)` | `ResourceSaveResult` with the same members. |

## Further

### Platforms

All platforms. In the single-threaded Web export, background loads run on the main thread; the message is collected the same way.

### Limitations

- Errors are still printed; the result only collects them. Warnings are not collected.
- Errors printed on a thread that a loader starts itself are not collected.
- When two callers load the same path at the same time, both get the message of the one load that ran.

### Related

- [ResourceLoadResult](Class-ResourceLoadResult), [ResourceSaveResult](Class-ResourceSaveResult), [Simple Resource Formats](Simple-Resource-Formats), [Loader Index](Loader-Index).

Issue: #70
